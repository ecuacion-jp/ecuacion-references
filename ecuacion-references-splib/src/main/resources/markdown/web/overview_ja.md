`ecuacion-splib-web` は、サーバーサイドレンダリング（Thymeleaf）方式のWebアプリケーションを構築するためのecuacion-splibモジュールです。`ecuacion-splib-core` の上に、フォームベースのWebアプリに必要な要素、セッションベースの認証とロール／権限による認可、CSRF・二重送信対策、共通の例外ハンドラ、いくつかの組み込み運用機能を追加します。

> **このセクションの対象範囲。** このメニューの **web** 配下のページは、`ecuacion-splib-web` の内部挙動とセキュリティ機構、認証・CSRF・例外処理など、のみを扱います。UI側（コントローラー・フォーム・Thymeleaf/Bootstrapコンポーネント）を実際に触りながら学べるコンテンツは、Markdown記事集ではなくフレームワーク自体で構築された `ecuacion-splib-web` 専用のチュートリアルアプリ（別サイト）を参照してください。

## 提供する機能

| 機能 | 説明 |
| --- | --- |
| フォームログイン・アクセス制御 | セッションベースのフォームログイン、OAuth2（Google/Apple）ソーシャルログイン、ロール／権限ベースの `authorizeHttpRequests` ルールを、`SplibWebSecurityConfig`（またはログイン不要・管理者向け・なりすましログイン向けの各バリエーション）を継承することで構成できます。<br>[フォームログイン・アクセス制御](page?id=web/security/form-login&lang=ja) を参照。 |
| 組み込み管理者認証 | `ecuacion-splib` 自身が提供する `/ecuacion-splib/admin/**` 配下のページ（後述の運用エンドポイントなど）は、<br>アプリ自体のログインとは独立した、固定資格情報によるHTTP Basic 認証で保護されています。<br>[組み込み管理者認証](page?id=web/security/builtin-admin&lang=ja) を参照。 |
| CSRF・二重送信対策 | Spring Securityのセッションベースの標準CSRF保護がデフォルトで有効になっており、<br>その上にワンタイムのトランザクショントークンを重ねることで、Submitボタンの二重クリックのようなフォームの二重送信を検出します。<br>[CSRF・トランザクショントークン](page?id=web/security/csrf-and-transaction-token&lang=ja) を参照。 |
| オープンリダイレクト対策 | 「元のページに戻る」形でリダイレクトする例外ハンドラは、リダイレクト先を `Referer` ヘッダーから取り出しますが、<br>ブラウザを外部サイトへ送ることが絶対にないよう検証してから使用します。<br>[オープンリダイレクト対策](page?id=web/security/open-redirect-protection&lang=ja) を参照。 |
| 共通の例外処理 | `ViolationException`、`ConstraintViolationException`、その他の未捕捉の例外は、それぞれ異なる扱いでページ表示またはリダイレクトに変換されます。<br>[例外処理](page?id=web/exception-handling&lang=ja) を参照。 |
| 組み込み運用エンドポイント | プロパティキャッシュをクリアするアクションと、意図的にシステムエラーを発生させるアクションがあり、<br>いずれも上記の組み込み管理者認証の配下にあります。<br>[運用エンドポイント](page?id=web/operational-endpoints&lang=ja) を参照。 |
| セキュリティに配慮したロギング | すべてのリクエストがパラメータ付きでDEBUGログに出力されますが、パスワードらしきパラメータはマスクされ、<br>セッションIDは末尾8文字のみが記録されます。<br>[ロギング](page?id=web/logging&lang=ja) を参照。 |
| 監査ログ | 書き込みの操作・ログイン・ログアウト・代理ログインを、操作した人・接続元・結果とともに専用のログファイルへ1件1行で記録します。<br>既定では無効で、設定を足すだけで有効になります。<br>[監査ログ](page?id=core/audit/audit-log&lang=ja) を参照。 |

## フェイルクローズなデフォルト動作

`ecuacion-splib-web` は `spring-boot-starter-security` に無条件で依存しているため、これを取り込むアプリケーションはクラスパス上にSpring Securityを持つことになり、起動には何らかの `SecurityFilterChain` が必要です。2つの自動設定は、各アプリに明示的な選択を強いる代わりに、安全な挙動をデフォルトにしています。

- `SplibWebSecurityConfig` を継承したBeanが1つも登録されていない場合、`SplibWebSecurityAutoConfiguration` がすべてのリクエストを拒否する（`denyAll`）フォールバックのフィルタチェーンを提供し、INFOレベルでログに記録します。これが置き換わる本来の設定については [フォームログイン・アクセス制御](page?id=web/security/form-login&lang=ja) を参照してください。
- `SplibWebExceptionHandler` のBeanが登録されていない場合、`SplibWebExceptionHandlerAutoConfiguration` が `ViolationException` のみを処理する最小限のハンドラを提供します。これが置き換わる完全なハンドラについては [例外処理](page?id=web/exception-handling&lang=ja) を参照してください。

どちらも、何も起きない形で黙って通過させるのではなく、安全側・制限側の挙動にフォールバックします。そのため、設定が中途半端なアプリケーションは、無防備なページを黙って配信するのではなく、すべてのページがアクセス拒否になるという分かりやすい形で失敗します。

## Content Security Policy

`ecuacion-splib-web` は `Content-Security-Policy` ヘッダーを送らず、厳しいポリシーにもまだ対応していません。テンプレート（`page-base.html`、`components*.html`、`error.html` など）がインラインの `<script>` 要素やインラインのスタイルを使い、`page-base.html` が Bootstrap の JavaScript を `https://cdn.jsdelivr.net` から読み込むためです。`'unsafe-inline'` を許さない（または nonce を使う）ポリシーでは、これらが動きません。

それでもポリシーを付けたい場合（フレームへの埋め込み先やフォームの送信先を制限したい場合など）は、テンプレートが使うものを許したうえで、リバースプロキシかサーブレットフィルターでヘッダーを付けてください。次の例を出発点にしてください。アプリ自身のテンプレートでさらに許可が要ることもあるので、ブラウザのコンソールで確認してください。

```
default-src 'self'; script-src 'self' 'unsafe-inline' https://cdn.jsdelivr.net;
style-src 'self' 'unsafe-inline'; img-src 'self' data:; object-src 'none'; base-uri 'self';
form-action 'self'; frame-ancestors 'self'
```

`'unsafe-inline'` を許すので、このポリシーでは埋め込まれたインラインスクリプトは止められません。XSS 対策の中心は、引き続き出力のエスケープ（Thymeleaf の `th:text` など）です。

## 依存関係

`ecuacion-splib-web` は `ecuacion-splib-core`・`ecuacion-splib-ui`・`ecuacion-splib-webmvc` に依存し、`spring-boot-starter-webmvc`、`spring-boot-starter-security`、`spring-boot-starter-thymeleaf`（layout-dialectとSpring Security用Thymeleaf拡張を含む）を取り込みます。Tomcat自体は提供しないため、アプリケーション側で `spring-boot-starter-tomcat` を `provided` スコープで追加してください。`spring-boot-starter-oauth2-client` も取り込まないため、OAuth2ソーシャルログイン（[フォームログイン・アクセス制御](page?id=web/security/form-login&lang=ja)を参照）を使う場合は、アプリケーション側で依存に追加してください。
