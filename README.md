# NESTON Games Hub

生徒が作ったWebゲームを集めるポータルサイト。公開ポータルはGitHub Pages、管理画面・APIはCloudflare(Pages/Workers/D1/Access)で動く。

仕様・アーキテクチャの詳細は `SPEC.md` を参照。AIエージェント向けの注意点(承認が必要な操作・コーディング規約)は `AGENTS.md` を参照。

## 使い方
### 公開ポータル(front)
- URL: https://nestonkids.github.io/games-hub/
- 誰でも閲覧できる。ゲームのカードをクリックするとモーダルで開いて遊べる。
- カード下の「💬」ボタンからコメントを書ける。投稿したコメントは「承認待ち」になり、管理画面で承認されるまでは自分以外には表示されない。
- 一覧は投稿が新しい順に表示される(並び順の変更はできない)。
- 画面の一番下の「© NESTON Kids STEAM School」の横に「バージョン: 日時 (コミットID)」が出る。更新したはずなのに古い画面が出ているとき(キャッシュ)は、この日時で最新かどうかを確認できる(ローカルでは `dev`)。
- タブレット・スマホでも遊べる。ゲームを開くと、対応している端末では自動で全画面表示になる(iPhoneのSafariは非対応)。
- **ブラウザのUI(アドレスバーなど)を完全に消したいとき**は、ホーム画面に追加して、そのアイコンから起動する。
  - iPad/iPhone(Safari): 共有ボタン →「ホーム画面に追加」
  - Android(Chrome): メニュー →「ホーム画面に追加」または「アプリをインストール」

### 管理画面(admin)
- URL: https://neston-games-hub-admin.pages.dev/
- Cloudflare Access(Zero Trust)で保護されている。`@nestonkids.com` のメールアドレスでアクセスし、メールに届く**One-time PIN**(確認コード)を入力してログインする。
- **ゲームの追加・編集**: 「＋ ゲームを追加」(または各ゲームの「編集」)からモーダルを開き、ゲームのURL・タイトル・作者・説明・サムネイルURLを入力して保存する。URLを入れた状態で「ゲーム情報を取得」を押すと、Scratch/TurboWarpの作品ならそちらから、それ以外のURLなら直下の`game.json`からタイトル・作者・サムネイル・説明を自動入力できる。
- **非公開/公開の切り替え・削除**: 各ゲームの操作ボタンから行う。
- **コメントの承認**: 「コメント」タブ(または各ゲームの「💬 コメント」ボタン)で、承認待ち/公開中のコメントを確認し、承認・非公開化・削除ができる。

## 開発
### 構成
- `src/front/` … 公開ポータル本体(GitHub Actionsで GitHub Pages に公開)
  - `index.html` / `css/style.css` / `js/app.js` / `js/config.js` / `js/version.js`(デプロイ時にActionsが上書きするので、中身は `dev` のままコミットする)
  - `manifest.json` / `assets/img/icon-*.png` … 「ホーム画面に追加」用(PWA)の設定とアイコン
  - `assets/thumbs/` … サムネイル画像を置く場所(管理画面でサムネイルURLに相対パス`assets/thumbs/xxx.png`を指定した場合用。4:3推奨)
- `src/admin/` … 管理画面(Cloudflare Pagesにのみデプロイ。GitHub Pagesには公開しない)
  - `index.html` / `css/admin.css` / `js/admin.js` / `js/config.js`
  - `functions/api/[[path]].js` … Pages Functions。Service Binding経由で管理APIに中継する
  - `wrangler.toml`
- `worker/front/` … 公開側API(Cloudflare Workers)。ゲーム一覧配信・コメント投稿、認証なし
- `worker/admin/` … 管理側API(Cloudflare Workers)。ゲーム編集・コメント承認。Cloudflare Accessで保護
- `worker/schema.sql` … D1データベース(`games` / `comments`)のテーブル定義
- `sample-web-game/` … 生徒がAIエージェントと一緒にゲームを作るときのルール(`AGENTS.md`)
  - デプロイ時に `https://nestonkids.github.io/games-hub/sample-web-game/AGENTS.md` として自動公開される(冒頭の `最終更新:` が日時入りになる)。生徒は自分のリポジトリで、AIに「AGENTS.mdを最新にして」と頼むと最新版を取得できる。内容を更新したら、`main` へのpushだけで配布される。リポジトリ上の `最終更新:` の行は `dev` のまま残す。

### 起動方式
`src/front/js/app.js` の `launchMode` 定数で固定(現在は `"modal"`)。切り替える場合はコードを直接編集する:
- `"modal"` … 全画面モーダル内にiframeを動的生成(閉じると削除)
- `"tab"` … 別タブで開く(トラブルが最も少ない)

### ローカル確認
- `src/front/`・`src/admin/` は `fetch` を使うため、`python -m http.server` などで起動して開くこと。
- Workerは `worker/front/`・`worker/admin/` それぞれで `npx wrangler dev` を実行する。D1を使う機能を確認する場合は、先にローカルDBへスキーマを当てる:
  ```powershell
  npx wrangler d1 execute neston-games-hub-db --local --persist-to ../.wrangler/state --file=../schema.sql
  ```

### 初回セットアップ(まだ存在しない環境を作る場合)
```powershell
npx wrangler login

# D1データベースを作成してスキーマを当てる
cd worker
npx wrangler d1 create neston-games-hub-db
npx wrangler d1 execute neston-games-hub-db --remote --file=schema.sql
```
1. `worker/front/wrangler.toml` と `worker/admin/wrangler.toml` の `[[d1_databases]]` に、作成したD1の `database_id` を入れる。
2. 両方の `wrangler.toml` の `[vars] ALLOWED_ORIGINS` に、ポータルの公開URL(GitHub PagesのURL)と管理画面のURL(Cloudflare PagesのURL)を入れる。
3. 両方のWorkerをデプロイ(次節「デプロイ」参照)し、表示された `workers.dev` のURLを控える。
4. `src/front/js/config.js` の `apiBase` に `worker/front` のURLを入れる。`src/admin/js/config.js` の `apiBase` は空文字のままにする(Pages Functions経由で呼ぶため、変更不要)。
5. `src/admin/wrangler.toml` の `[[services]]` の `service` に、`worker/admin` のWorker名(`name`)が入っていることを確認する。
6. 管理画面(Cloudflare Pages)をデプロイし、Cloudflare Access(Zero Trust)で保護する(「管理画面の公開先・保護」を参照)。

### デプロイ
このリポジトリには4つの独立したデプロイ対象がある。**変更したものだけ**デプロイすればよい(他の3つには影響しない)。リポジトリ直下から実行する場合のコマンド:

| 対象 | コマンド | トリガー |
|---|---|---|
| `worker/front`(公開API) | `cd worker/front; npx wrangler deploy` | 手動 |
| `worker/admin`(管理API) | `cd worker/admin; npx wrangler deploy` | 手動 |
| `src/admin`(管理画面, Cloudflare Pages) | `cd src/admin; npx wrangler pages deploy . --project-name neston-games-hub-admin --commit-dirty=true` | 手動 |
| `src/front`(公開ポータル, GitHub Pages) | `git push origin main` | pushで `.github/workflows/pages.yml` が自動デプロイ(`src/front/**` 以外の変更でも全体がpushされれば動く) |

補足:
- `wrangler deploy` がCloudflare側の一時的なエラー(例: 「binding DB of type d1 failed to generate」)で失敗することがある。設定(`wrangler.toml`)が正しいことを確認した上で、少し待って再試行すると直ることが多い。
- D1のスキーマを変更した場合は、両方のWorkerが同じデータベースを参照しているため、デプロイ前に一度だけ本番DBに対して `wrangler d1 execute neston-games-hub-db --remote --command "..."` でマイグレーションを実行する。

### 管理画面の公開先・保護(Cloudflare Pages + Zero Trust)
- 管理画面URL: `https://neston-games-hub-admin.pages.dev/`
- Cloudflare Pagesプロジェクト名: `neston-games-hub-admin`(`*.pages.dev` のドメイン名はプロジェクト名で決まり、後から変更できないので注意)
- Zero Trust team名: `nestonkids`(`nestonkids.cloudflareaccess.com`)
- ログイン方法: **One-time PIN**(メールにコードが届く方式。Settings → Authentication → Login methods で有効化が必要)
- Accessポリシー: 末尾が `@nestonkids.com` のメールのみ許可
- 管理画面(Pages)と管理API(`worker/admin`)は別ドメインだが、`src/admin` がPages Functions + Service Binding経由で管理APIを同一オリジンとして中継するため、**ログインは管理画面側の1回だけ**で済む(詳しい仕組みは `SPEC.md` 2.3節)。管理API Workerの `workers.dev` URLを直接開いた場合は、そちらのAccessアプリケーションで別途ログインが必要。
