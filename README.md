# 明和水産 サイトプラグイン（Siki）

Siki で [明和水産](https://www.meiwasuisan.com/) のスレッドを閲覧し、レスの書き込みとスレッドの作成（画像の添付・削除キーも）を行うためのサイトプラグインです。

> **注意**: サイトプラグインは Siki 本体と同じ権限で動作します。このプラグインが通信する先は `meiwasuisan.com` とそのサブドメインだけです。ファイル操作や子プロセスの起動はしません（添付する画像は Siki が読み、中身だけをプラグインに渡します）。

## 導入

Siki の「設定 › プラグイン › サイトプラグイン」の「登録一覧」から「明和水産」を導入します。

以前の Siki に内蔵されていた明和水産の対応は、このプラグインに置き換わりました。板とスレッドのキーは以前と同じため、内蔵の対応で保存したログはそのまま開けます。

閲覧にも書き込みにもログインは必須ではありません。固定ハンドルを使う場合は、スレッドのログインメニューから `https://kote.meiwasuisan.com/login.php` を開いてログインします。

## 書き込むもの

書き込みは、利用者が Siki で書き込みの操作をしたときだけ行います。明和水産ではレス・スレッド作成ともに削除キー（半角英数 4〜12 文字）が必須のため、投稿フォームまたはスレッド作成画面の鍵アイコンから設定してください。

| 操作 | 送る先 | 送る項目 |
| --- | --- | --- |
| レス | `GET https://<板ホスト>/<板>/<スレッド番号>/` で `passkey` と `time` を取得後、`POST https://<板ホスト>/bin/bbs.php`（multipart/form-data） | `bbs`、`key`、`passkey`、`time`、`FROM`（名前）、`mail`、`delkey`（削除キー）、`MESSAGE`（本文）、`sage`、画像添付時は `media=image` と `file` |
| スレッドの作成 | `POST https://<板ホスト>/bin/bbs.php`（`bbs=<板>&new=thread`）で `passkey` と `time` を取得後、`POST https://<板ホスト>/bin/bbs.php`（multipart/form-data） | `bbs`、`passkey`、`time`、`newthread=1`、`duration=0`、`subtitle`、`subject`（題名）、`FROM`（名前）、`mail`、`delkey`（削除キー）、`MESSAGE`（本文）、必要に応じて `force_id=on`、画像添付時は `media=image` と `file` |

- 画像は JPEG、PNG、GIF、WebP で 8,388,608 バイト（8MB）まで添付できます。
- サイトが返したエラーは、その文を Siki のエラーとして表示します。

## 対応する URL

| URL | 開くもの |
| --- | --- |
| `https://<板ホスト>/<板>/`（例 `https://bbs68.meiwasuisan.com/news/`） | 板のスレッド一覧 |
| `https://<板ホスト>/<板>/<スレッド番号>/` | スレッド |
| `https://<板ホスト>/<板>/<スレッド番号>/#R<レス番号>`、`<レス番号>` | 指定したレス |

## 動作

- 板情報は `<板>/SETTING.TXT`、スレッド一覧は `<板>/subject.txt` を読み、サムネイル・レス数（1 番を含む）・作成時刻・最終更新時刻を表示します。
- スレッドは `<板>/<スレッド番号>/` を読みます。欠番のレスは削除済みとして位置を保ちます。
- 本文中の画像リンク・サムネイルは元画像の URL に、YouTube 埋め込みリンクと外部リダイレクタ（`link2.in/jump?...`）は通常の URL に整形します。
- 時刻は日本時間として読みます。

## 開発

Node.js 20 以降が必要です。

| コマンド | 内容 |
| --- | --- |
| `npm test` | `test/` の試験を実行します。サイトと同じ形のページを試験の中で作り、ネットワークには接続しません。 |
| `npm run typecheck` | TypeScript の型を検査します。 |
| `npm run build` | `dist/index.js` を作ります。 |
| `npm run validate` | ビルドしたうえで、package.json と `dist/index.js` を Siki と同じ規則で検査します。 |
| `npm run pack` | 配布用の `release/meiwasuisan-<version>.siki-site.zip` を作り、SHA-256 を表示します。 |

`v1.0.0` のようなタグを push すると、GitHub Actions（`release.yml`）が zip を作って Release に添付します。新しい版は、登録一覧（[sikiapp/siki-site-plugins](https://github.com/sikiapp/siki-site-plugins)）の `index.json` の `versions` に追加します。書き込みの宣言（`siki.post`）を変えたときは、登録一覧の `post` も合わせます。

SDK は npm の [`@romtenma/siki-site-plugin-sdk`](https://www.npmjs.com/package/@romtenma/siki-site-plugin-sdk) を使います。プラグインが SDK から使うのは型だけで、`dist/index.js` には `src/index.ts` のコードだけが入ります。

## ライセンス

MIT
