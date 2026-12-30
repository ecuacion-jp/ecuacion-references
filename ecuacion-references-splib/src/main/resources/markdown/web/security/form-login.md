`SplibWebSecurityConfig` and its variants are abstract classes your application extends to wire up
`HttpSecurity` — form login, logout, and role/authority-based `authorizeHttpRequests` rules —
without writing that boilerplate by hand.

## The four variants

| Class | Use case | Login URL prefix |
| --- | --- | --- |
| `SplibWebSecurityConfig` | The application's own end-user login (form login, optionally OAuth2 social login) | `/public/**` |
| `SplibWebSecurityConfigForNoLogin` | Same as above, but for an application with no login at all (`isLoginEnabled()` sealed to `false`) | `/public/**` |
| `SplibWebSecurityConfigForAdmin` | The application's own separate admin login, independent of the end-user login above | `/public/admin*/**`, `/admin/**` |
| `SplibWebSecurityConfigForSwitchUser` | Impersonation ("switch user") for an already-logged-in admin/support user, on top of whichever of the above is in use | (adds `/admin/switchUser`, `/account/exitUser`) |

All four are independent — an application typically extends one of the first two, and may add
`SplibWebSecurityConfigForAdmin` and/or `SplibWebSecurityConfigForSwitchUser` on top depending on
whether it needs a separate admin login and/or impersonation. None of them is registered
automatically; each is a plain `abstract class` your application subclasses and annotates with
`@Configuration` (and `@EnableWebSecurity` on whichever one first enables Spring Security).

## `SplibWebSecurityConfig`

```java
@Configuration
@EnableWebSecurity
public class AppSecurityConfig extends SplibWebSecurityConfig {

  @Override
  protected String getDefaultSuccessUrl() {
    return "/home/page";
  }

  @Override
  protected String getLoginNeededPage() {
    return "/public/login/page";
  }

  @Override
  protected String getAccessDeniedPage() {
    return "/public/login/page?accessDenied";
  }

  @Override
  protected List<AuthorizationBean> getRoleInfo() {
    return List.of(new AuthorizationBean("/admin/**", "ADMIN"));
  }

  @Override
  protected List<AuthorizationBean> getAuthorityInfo() {
    return List.of();
  }
}
```

Form login is wired to `POST /public/login/action` (username/password parameter names
`login.username` / `login.password`), and logout to `POST /public/logout`. `/public/**`,
`/ecuacion-splib/public/**`, and static resources are always `permitAll`; every other path is
`denyAll` unless it matches one of the `AuthorizationBean` entries returned by `getRoleInfo()` /
`getAuthorityInfo()`.

### The reserved `ACCOUNT_FULL_ACCESS` role

`/account/**` is automatically granted to a reserved role, `ACCOUNT_FULL_ACCESS`, in addition to
whatever `getRoleInfo()` returns — useful for a group administrator or power-user role that needs
full access to that area without listing every sub-path by hand.

### Naming the admin roles

Name every admin role so that it starts with `ADMIN` (the authority `ROLE_ADMIN...`, like
`ADMIN_FULL_ACCESS`). ecuacion-splib tells an admin from a general user by this prefix: a user
with such a role is treated as an admin, for example by the controller advice which narrows the
data an admin can see (the AdminScope filter), and by the switch user, which rejects switching to
an admin. An admin role named otherwise is treated as a general user's, so the AdminScope filter
is not applied to it, and its user may be able to see all the data. Conversely, don't give a role
starting with `ADMIN` to a general user.

### Destination when not logged in

When a page that requires login is accessed without login, the user is redirected to
`getAccessDeniedPage()` by default. To change the destination (for example, to the login page),
override `getAuthenticationEntryPoint()` and return your own `AuthenticationEntryPoint`. Spring
Security saves the original request to its `RequestCache` before calling the entry point, so even
with a replaced entry point, the user returns to the original page after OAuth2 login.

```java
@Override
protected AuthenticationEntryPoint getAuthenticationEntryPoint() {
  return (request, response, authException) -> response
      .sendRedirect(request.getContextPath() + "/public/login/page");
}
```

### Limiting wrong passwords

A login ID with too many wrong passwords can be rejected without checking the password, by the
following properties. The page is the same as other login failures.

```properties
jp.ecuacion.splib.web.login.attempt-limit.enabled=true
# optional (default: 10 times in 15 minutes)
jp.ecuacion.splib.web.login.password-failure.max-attempts=10
jp.ecuacion.splib.web.login.password-failure.window-minutes=15
```

- The count is removed when the login succeeds. Call
  `SplibLoginAttemptLimit#resetPasswordFailures(loginId)` after a password is set by a link sent
  by mail.
- The count is kept in memory: it's lost when the application restarts, and counted per server
  when the application runs on more than one server.
- Only the wrong passwords of the existing accounts are counted (it asks the application's
  `UserDetailsService`), so failing with many random login IDs doesn't fill the count and lock
  every account out.
- The admin login of `SplibWebSecurityConfigForAdmin` has its own limit, counted separately.

### Checking the sessions already logged in

Roles are kept in the session from the login, so invalidating an account or changing its role
doesn't affect the sessions already logged in by itself. The following property logs out, on the
next request, the sessions whose account has changed since the login.

```properties
jp.ecuacion.splib.web.login.session-check.enabled=true
```

The application implements `SplibLoginAccountProvider` and registers it as a bean. For an account
which can log in, return the values which log out the sessions when changed, joined into a string.
Return `null` when the account cannot log in. Always include the role.

```java
@Component
public class LoginAccountProviderImpl implements SplibLoginAccountProvider {

  private final AccRepository accRepo;

  public LoginAccountProviderImpl(AccRepository accRepo) {
    this.accRepo = accRepo;
  }

  @Override
  @Transactional(readOnly = true)
  public @Nullable String findStampSource(String loginId) {
    return accRepo.findByMailAddressAndIsValidTrue(loginId)
        .map(acc -> acc.getRole() + "\n" + acc.getHashedPassword()).orElse(null);
  }
}
```

- The requests to `/account/**` and `/public/**` are checked. After the logout, the user is
  redirected to the login page with a message. Override `getSessionInvalidatedPage()` to change
  the page.
- Call `SplibLoginSessionCheck#recordSessionStamp(request)` after a user changes the own password.
  The session goes on, and the other sessions of the user are logged out.
- It works with the social login too.
- The user switched to is not checked while switched to another user.
- The admin login of `SplibWebSecurityConfigForAdmin` has its own check
  (`jp.ecuacion.splib.web.admin-login.session-check.enabled`).

### Social login (Google / Apple)

To enable OAuth2 social login, extend `SplibOauth2WebSecurityConfig` instead of
`SplibWebSecurityConfig`, pass a `SplibOauth2AuthSuccessHandler`, a `SplibAppleClientSecretService`
(`null` when Apple is not used) and a `ClientRegistrationRepository` to its constructor, and
register a `SplibOauth2UserHandler` bean. The splib beans passed to the constructor
(`SplibOauth2AuthSuccessHandler` and `SplibAppleClientSecretService`) and
`SplibOauth2RegistrationConfirmService` are registered by `SplibOauth2WebSecurityConfig`, so
the `jp.ecuacion.splib.web.oauth2` package does not need to be component-scanned.
`SplibAppleClientSecretService` is registered only when `ecuacion.oauth2.apple.team-id` is set.
The client registrations themselves are then configured via Spring Security's own
`spring.security.oauth2.client.*` properties — `ecuacion-splib-web` adds
no properties of its own for this. Apple's authorization callback is a `POST`
(`response_mode=form_post`), so `SplibOauth2WebSecurityConfig` exempts `/login/oauth2/code/*`
from CSRF specifically for that callback; every other path keeps CSRF protection (see
[CSRF & Transaction Token](page?id=web/security/csrf-and-transaction-token&lang=en)).

```java
@Configuration
@EnableWebSecurity
public class AppSecurityConfig extends SplibOauth2WebSecurityConfig {

  public AppSecurityConfig(SplibOauth2AuthSuccessHandler oauth2SuccessHandler,
      @Nullable SplibAppleClientSecretService appleClientSecretService,
      ClientRegistrationRepository clientRegistrationRepository) {
    super(oauth2SuccessHandler, appleClientSecretService, clientRegistrationRepository);
  }

  // implement the same methods as SplibWebSecurityConfig, such as getDefaultSuccessUrl()
}
```

#### Behind a proxy

The requests the server makes during login (exchanging the token, getting user information and getting the signing keys of the ID token) all use the [HTTP client](page?id=core/util/http-client&lang=en). Set the proxy and timeouts with `jp.ecuacion.splib.core.http-client.*` described there. With a proxy with credentials, add `httpclient5` to your app's dependencies (no startup option is needed).

If the proxy restricts destinations, allow the domains in the "From the server" column.

| Provider | From the server | From the user's browser |
| --- | --- | --- |
| Google | `www.googleapis.com` | `accounts.google.com` |
| Apple | `appleid.apple.com` | `appleid.apple.com` |

With `spring.security.oauth2.client.provider.*.issuer-uri`, Spring Security uses its own client to get the configuration, so these settings don't apply to it. Behind a proxy, specify `token-uri` and so on individually (Spring Security's defaults for Google already do so, so nothing is needed for Google).

#### Information received from the provider

The information received from the provider is passed to `SplibOauth2UserHandler` as `SplibOauth2UserInfo` (email address, name, provider and `sub`).

Identify the user with the pair of the provider and `sub` (an ID unique to each user within the provider and never passed to another person), not with the email address. An email address may be passed to another person (for example, a company address after the employee leaves), and identifying the user by it lets the new owner log in as the previous one. `sub` differs between providers even for the same person, so whether the Google and Apple accounts with the same email address are treated as the same user is up to your app.

When the provider has not verified the email address (`email_verified` is not `true`, including when it is not set), the login fails (the error code is `email_not_verified`). It also fails when no email address is returned (the error code is `email_not_provided`; caused by a missing `email` scope, for example). So the email address passed to your app is always a verified one.

#### When the login fails

When an OAuth2 login fails, the user is redirected to `getLoginNeededPage()` with `?oauth2Error`, and a message asks them to try again and to contact the administrator if the issue persists (the message ID is `jp.ecuacion.splib.web.login.message.oauth2Error`). It is separate from the message for a failed ID / password login (`?error`). To show your own contact information, for example, override it with the key without `.default`.

When the user cancels on the provider's page (`access_denied`, or `user_cancelled_authorize` from Apple), they return to the login page with no message.

The reason for the failure is logged with the registrationId, the error code, the description and the cause. The log level is `INFO` for cancellations, `authorization_request_not_found` (caused by an expired session or by accessing the callback URL without going through the login, for example) and `email_not_verified` (caused by the state of the user's account at the provider), and `WARN` for the others.

Exceptions thrown after the login (in `SplibOauth2UserHandler`, for example) are not included in these failures. To reject the login on the app's decision, see "Rejecting the login by the app" below.

#### Showing a confirm page before registration

`SplibOauth2UserHandler#findOrCreateUser` is expected to register the user on the spot when not
found. To show a confirm page (for example, to agree to the terms of use) before registering,
implement `SplibOauth2UserHandlerWithRegistrationConfirm` instead.

```java
@Component
public class Oauth2UserHandlerImpl implements SplibOauth2UserHandlerWithRegistrationConfirm {

  @Override
  public @Nullable UserDetails findUser(SplibOauth2UserInfo userInfo) {
    // finds by userInfo.provider() and userInfo.subject(),
    // and returns null when not found (doesn't register)
  }

  @Override
  public String getRegistrationConfirmPage() {
    return "/public/registrationConfirm/page";
  }
}
```

When `findUser` returns `null`, the user is **not** logged in. The information received from the
provider (the same `SplibOauth2UserInfo` as passed to `findUser`) is kept only in the session as
`SplibOauth2PendingRegistration`, and the user is redirected to `getRegistrationConfirmPage()`.
Apple returns the name only on the first authentication, and that name is kept as well. Since the
user is not logged in at this point, the confirm page must be accessible without login (for
example, under `/public/**`).

The confirm page and the following steps use `SplibOauth2RegistrationConfirmService`.

| Method | Purpose |
| --- | --- |
| `getPendingRegistration(request)` | Gets the kept information.<br>`null` if not exists, for example when the session has expired. |
| `discardPendingRegistration(request)` | Discards the kept information (for example, when the user cancels). |
| `loginAfterRegistration(request, response, userDetails)` | Call it after the app has registered the user to log the user in.<br>The kept information is discarded, and the session id is changed and the CSRF token is renewed, as with the regular login.<br>Returns the url to redirect to (the url saved before login, or `getDefaultSuccessUrl()` if not saved).<br>When `userDetails` is disabled, for example,<br>the login is rejected as with `rejectLogin` (the registered user remains). |
| `rejectLogin(request, response, reason)` | Call it instead of `loginAfterRegistration` to reject the login (for example, when the user cannot be registered).<br>The kept information is discarded, and the user is not logged in.<br>`reason` is written only to the log.<br>Returns the url to redirect to (`getLoginNeededPage()` with `?oauth2Rejected`). |

```java
@PostMapping("action")
public String register(HttpServletRequest request, HttpServletResponse response) {
  SplibOauth2PendingRegistration pending = service.getPendingRegistration(request);
  // if pending is null, go back to the login page

  UserDetails userDetails = // register the user with pending.userInfo() (save the provider and sub too)
  return "redirect:" + service.loginAfterRegistration(request, response, userDetails);
}
```

#### Rejecting the login by the app

Even after the authentication at the provider succeeds, the app can reject the login in either of the following ways.

- When the `UserDetails` returned by `findOrCreateUser` / `findUser` is locked (`isAccountNonLocked()` is `false`), disabled (`isEnabled()` is `false`) or expired (`isAccountNonExpired()` is `false`). These are the same items Spring Security checks on the ID / password login (`isCredentialsNonExpired()` is not checked since the OAuth2 login doesn't use passwords). To stop a user disabled by the administrator, return it with `.disabled(true)` on `User.builder()`.
- When `findOrCreateUser` / `findUser` throws `SplibOauth2LoginRejectedException`. Use it when the account cannot be created, for example. To reject in the registration on the confirm page, call `SplibOauth2RegistrationConfirmService#rejectLogin` instead of throwing the exception.

When the login is rejected, the user is not logged in (the OAuth2 authentication that Spring Security has saved to the session is also cleared), `afterLoginSuccess` is not called, and the user is redirected to `getLoginNeededPage()` with `?oauth2Rejected`, where a message tells that they cannot log in with this account and asks them to contact the administrator (the message ID is `jp.ecuacion.splib.web.login.message.oauth2Rejected`). The reason is not shown to the user. It is logged with `INFO` together with the provider and `sub` (which item it was rejected by for a disabled user, for example, or the message of the exception).

`findOrCreateUser` / `findUser` being called doesn't mean the login succeeds. Write what must be done only on a successful login, such as recording the login, in `afterLoginSuccess`.

If you override the template of the login page, add the message for `?oauth2Rejected` as well.

## `SplibWebSecurityConfigForNoLogin`

For an application with no login at all (this reference site is one), extend this instead —
`getDefaultSuccessUrl()` and `getLoginNeededPage()` are sealed `final` (never called), and only
`getAccessDeniedPage()` must be implemented (it defaults to the `jp.ecuacion.splib.web.home-page`
property's value if left unoverridden). `getRoleInfo()` / `getAuthorityInfo()` default to `null`
(no role-based access control) and may be overridden if the no-login application still needs some
role/authority-gated pages.

```java
@Configuration
@EnableWebSecurity
public class AppSecurityConfig extends SplibWebSecurityConfigForNoLogin {
}
```

## `SplibWebSecurityConfigForAdmin`

For an application that needs a second, independent login for its own admin area (distinct from
the built-in `ecuacion-splib` admin authentication — see
[Built-in Admin Authentication](page?id=web/security/builtin-admin&lang=en)). Registers its own
`SecurityFilterChain` at `@Order(21)` (matching only `/public/admin*/**` and `/admin/**`), with
form login at `POST /public/adminLogin/action` (`adminLogin.username` / `adminLogin.password`) and
logout at `POST /public/adminLogout`. Like the reserved `ACCOUNT_FULL_ACCESS` role above,
`/admin/**` is automatically granted to a reserved `ADMIN_FULL_ACCESS` role.

Both login pages share the application's `UserDetailsService`, so it must tell the admins from the
others by the path of the request (the admin login page is under `/public/adminLogin/`), and must
not return the admins on the login page of `SplibWebSecurityConfig`. Otherwise an admin could log
in on that page, which the protection of the admin login (the login code, the session check and
the limit of wrong passwords) doesn't cover. For the same reason, don't give the roles of the
admins access to the pages outside `/admin/**` through `SplibWebSecurityConfig#getRoleInfo()`:
the protection of the admin login applies to `/admin/**` only.

## `SplibWebSecurityConfigForSwitchUser`

Adds Spring Security's `SwitchUserFilter` for impersonation — e.g. a support admin logging in as a
specific end user to reproduce their issue. Both actions are `POST`-only, deliberately: this keeps
them CSRF-protected, and keeps the target username out of URLs, access logs, and `Referer`
headers.

```java
@Configuration
public class AppSwitchUserConfig extends SplibWebSecurityConfigForSwitchUser {

  public AppSwitchUserConfig(UserDetailsService userDetailsService) {
    super(userDetailsService);
  }

  @Override
  protected String getSwitchingUserDonePagePath() {
    return "/account/dashboard/page";
  }

  @Override
  protected String getSwitchingUserFailurePagePath() {
    return "/admin/dashboard/page";
  }

  @Override
  protected String getExitingUserDonePagePath() {
    return "/admin/dashboard/page";
  }
}
```

- `POST /admin/switchUser` (parameter `switchUser.username`) — starts impersonating the given
  user, redirecting to `getSwitchingUserDonePagePath()` on success or
  `getSwitchingUserFailurePagePath()` on failure.
- `POST /account/exitUser` — ends impersonation and returns to the original user, redirecting to
  `getExitingUserDonePagePath()`.

### Restricting the users to switch to

The user to switch to is found by the app's `UserDetailsService`, and then checked by
`canSwitchTo(admin, target)`. When it returns `false`, starting impersonation fails. By default,
it rejects a user with a role starting with `ROLE_ADMIN`, so that an admin cannot act as another
(maybe more privileged) admin.

Impersonation is started in a filter, so the data restrictions of the admin (like the AdminScope
filter) do not apply to finding the user. To restrict the users further, for example to the users
of the groups the admin can see, override `canSwitchTo`.

```java
@Override
protected boolean canSwitchTo(@Nullable Authentication admin, UserDetails target) {
  return super.canSwitchTo(admin, target) && isVisibleTo(admin, target.getUsername());
}
```

### Deciding the pages per request

To change the pages by where the impersonation is started from, override the methods of the same
names taking an `HttpServletRequest`. They are called on every request, and by default they call
the methods with no arguments.

| Method | Called when |
| --- | --- |
| `getSwitchingUserDonePagePath(request)` | Starting impersonation has succeeded |
| `getSwitchingUserFailurePagePath(request)` | Starting impersonation has failed |
| `getExitingUserDonePagePath(request)` | Impersonation has ended |
| `onSwitchingUserDone(request, response, authentication)` | Starting impersonation has succeeded (just before the redirect).<br>Does nothing by default. |
| `onExitingUserDone(request, response, authentication)` | Impersonation has ended (just before the redirect).<br>Does nothing by default. |

The exit request carries no information about where the impersonation was started from, so keep
the return path in the session when starting and read it when exiting (the session is kept from
start to exit). `onXxxDone` is called after the method deciding the path, so the session values
used to decide it can be removed there.

```java
@Override
protected String getSwitchingUserDonePagePath(HttpServletRequest request) {
  String id = request.getParameter("inquiryId");
  if (id == null || !id.matches("[0-9]+")) {
    return getSwitchingUserDonePagePath();
  }

  request.getSession().setAttribute("switchUserReturnPath", "/admin/inquiry/detail/page?id=" + id);
  return "/account/inquiry/detail/page?id=" + id;
}

@Override
protected String getExitingUserDonePagePath(HttpServletRequest request) {
  return request.getSession().getAttribute("switchUserReturnPath") instanceof String path ? path
      : getExitingUserDonePagePath();
}

@Override
protected void onExitingUserDone(HttpServletRequest request, HttpServletResponse response,
    Authentication authentication) {
  request.getSession().removeAttribute("switchUserReturnPath");
}
```

The returned path must be one in the app, starting with `/`. A path starting with `//` or `/\`
can be a url to another site, so it causes an `IllegalStateException`. When building the path from
request parameters, validate the values as in the example above.

### Making the switch user view-only

To keep an administrator from writing (registering, updating, deleting, etc.) as the switched
user, override `isReadOnlyWhileSwitched()` to return `true`. It returns `false` by default, which
restricts nothing.

```java
@Override
protected boolean isReadOnlyWhileSwitched() {
  return true;
}
```

When enabled, requests to controllers that change something are rejected while switched: the
user is sent back to the page the request was sent from, with the message "While switched to
another user, you can only view pages. Registering, updating, deleting and other operations are
not allowed." (message ID `jp.ecuacion.splib.web.switchUser.readOnly`). When the audit log is
enabled, a rejected request is recorded as `BUSINESS_ERROR`.

- Whether a request changes something is decided the same way as what the audit log records. By
  default, requests other than `GET`, `HEAD`, `OPTIONS` and `TRACE` change something. Put
  `@ReadOnlyOperation` on a `POST` that changes nothing (see "Changing what is recorded" in
  [Audit log](page?id=core/audit/audit-log&lang=en)). `ecuacion-splib`'s own `POST`s that change
  nothing (opening the detail page from a list, going back to the previous page, etc.) already
  carry it.
- Exiting the switch user (`POST /account/exitUser`) and logging out are never rejected.
- It applies to requests to all pages while switched (not narrowed by URL).

Pages can hide the buttons that cannot be used. `${@splibSwitchUserStatus.readOnly}` is `true`
when the view-only setting is enabled and the user is switched. `${@splibSwitchUserStatus.switchedUser}`
tells whether the user is switched. `ecuacion-splib`'s standard page parts (the save button of the
edit page, etc.) are not hidden automatically.

```html
<button th:unless="${@splibSwitchUserStatus.readOnly}" ...>Save</button>
```

### Telling whether the user is switched

In Java, use `SwitchUserUtil` (in `jp.ecuacion.splib.webmvc.util` of `ecuacion-splib-webmvc`) to
tell whether the current user is switched.

```java
boolean switched = SwitchUserUtil.isSwitchedUser();
// The original administrator's Authentication, null when not switched
Authentication admin = SwitchUserUtil.getSwitchUserSource();
```

While switched, Spring Security adds the `ROLE_PREVIOUS_ADMINISTRATOR` authority to the
`Authentication`, but not to the switched user's `UserDetails` (`@AuthenticationPrincipal
UserDetails`, etc.). Checking the authorities of the `UserDetails` always answers "not switched",
so use `SwitchUserUtil`. Thymeleaf's `sec:authorize="hasAuthority('ROLE_PREVIOUS_ADMINISTRATOR')"`
looks at the `Authentication`, so it answers correctly.

## Secure cookie attribute and TLS-terminating reverse proxies

`ecuacion-splib-web` does not set `server.servlet.session.cookie.secure=true`, nor register a
`ForwardedHeaderFilter` (or enable `server.request.header.forwarded.strategy`), on its own.

In the common deployment where TLS is terminated at a reverse proxy (nginx, an ALB, ...) and the
application itself only ever receives plain HTTP from that proxy, leaving both unset has two
consequences:

- The session cookie is issued without the `Secure` attribute, so nothing stops it from being sent
  over a plaintext connection if one is ever reached (SSL stripping, mixed content, a
  misconfigured client, ...).
- `HttpServletRequest#isSecure()` and redirect URL generation see the connection between the proxy
  and the application — which is plain HTTP — rather than the original client-to-proxy connection,
  even though that one was HTTPS.

If your application is deployed behind such a proxy, set both of the following yourself:

```properties
server.servlet.session.cookie.secure=true
server.request.header.forwarded.strategy=web-server
```

The reverse proxy must also be configured to set the `X-Forwarded-Proto` header (or equivalent) —
`server.request.header.forwarded.strategy` only has an effect once that header is actually present and
trusted.

Use `web-server`, not `framework`. `web-server` (Tomcat's `RemoteIpValve`) trusts the `X-Forwarded-*` headers only from the internal proxies, and takes the client address from the right of `X-Forwarded-For`. `framework` (`ForwardedHeaderFilter`) takes the left-most address from any caller, which the client can choose when the proxy appends to the header (like nginx's `$proxy_add_x_forwarded_for`). The client address is used by the audit log and by the rate limit of API keys of `ecuacion-splib-rest`, so with `framework` they can be forged. If the proxy's address is not a private one (Tomcat trusts private addresses such as `10.0.0.0/8` and `192.168.0.0/16` by default), set `server.tomcat.remoteip.internal-proxies` too.
