<div align="center">

<img src="apps/web/public/favicon.svg" width="72" height="72" alt="QuickSlot ロゴ" />

# QuickSlot

**必要なツールを、ブラウザですぐに。**

あなたの端末の中で動く、日常・開発ツール集。<br />
インストールも登録も不要で、特に表示のあるツールを除き、ファイルがパソコンの外に出ることはありません。

**[QuickSlot をすぐ使う → quickslot.wollu.dev](https://quickslot.wollu.dev)** · または [Docker でセルフホスト](#docker-でセルフホスト)

[![CI](https://github.com/wollu-dev/quick-slot/actions/workflows/ci.yml/badge.svg)](https://github.com/wollu-dev/quick-slot/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Astro](https://img.shields.io/badge/Astro-7-BC52EE?logo=astro&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)

[English](README.md) · [한국어](README.ko.md) · **日本語**

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/home-ja-dark.png" />
  <img alt="ツール一覧とクイックスロットのドックが表示された QuickSlot のホーム画面" src="docs/assets/home-ja-light.png" width="860" />
</picture>

</div>

## なぜ QuickSlot？

ファイル名をまとめて変える、写真からGPS情報を消す、JSONを整形する。そんな小さな作業のために、怪しいサイトを探して他人のサーバーにファイルをアップロードしていませんか。

- **🔒 プライバシー重視の設計**：ツールは基本的にブラウザ内で動作し、ファイルは端末内で処理されます。サーバーが必要な一部のツールはその旨を表示し、送信されたファイルは処理後すぐに削除します。
- **⚡ すぐ使える**：インストールも登録も不要。ツールを開いてファイルをドロップするだけ。
- **⭐ クイックスロット**：よく使うツールを macOS 風のドックに最大9個まで固定し、<kbd>Alt</kbd>+<kbd>1</kbd>–<kbd>9</kbd> ですぐに開けます。
- **🔗 マイツール**：よく使うWebサイト（例: AIチャット）をツールとして追加できます。検索やドックにも表示され、アップロード・ライセンス・個人情報についての短い案内のあと新しいタブで開きます。
- **🌏 多言語**：韓国語・英語・日本語に対応、ライト・ダーク・自動の外観モード。

## ツール

| ツール | できること |
|---|---|
| **ファイル形式の変換** | 画像・音声・動画・データファイルを実際に変換（JPG、PNG、WebP、AVIF、HEIC、MP3、MP4、WebM、JSON、YAML、CSV、XML など） |
| **濁点・ハングル分離の修正** | Mac から来たファイル名の濁点やハングルの分離を NFC で修正、フォルダで直接・ZIP で保存・テキスト変換 |
| **ファイル一括整理** | 複数のファイルを変換・メタデータ削除・名前変更・分離の修正・日付指定・SHA-256 一覧まで一度に処理し、フォルダ構成のまま ZIP に |
| **ファイル名の一括変更** | 連番、検索と置換、正規表現、大文字・小文字変換 |
| **ファイル日付の変更** | 作成日・更新日を変えたファイルをZIPで保存、または PowerShell / Bash スクリプトで適用 |
| **PDF結合** | 複数の PDF を好きな順番で結合、ファイルごとに必要なページだけ選択（例: 1-3, 5, 8-） |
| **PDF分割** | サムネイルを見ながらページの選択・削除・回転・並べ替えをして保存、選択ページの抽出、N ページごとや範囲で分割 |
| **画像 → PDF** | A4・Letter・A5 または画像サイズのページに1枚ずつ、向きと余白を指定、JPEG・PNG は再圧縮せずそのまま |
| **動画 → GIF** | 好きな区間を切り出してアニメーション GIF に、幅・フレームレート・速度・画質を指定 |
| **画面録画** | 画面・ウィンドウ・タブを画面の音やマイクと一緒に録画、一時停止・再開、MP4 または WebM で保存 |
| **動画ダウンローダー**（サーバー使用） | 動画ページのアドレスから MP4 または MP3・M4A で保存（API で yt-dlp を使用、送った直後に削除）。権利のある動画のみ |
| **メタデータの削除・編集** | JPEG / PNG / WebP のGPSや撮影機器の情報を画質そのままで削除、JPEG の撮影日時（指定、または複数枚まとめて時刻をずらす）・位置・作成者・著作権・タイトルを編集 |
| **ハッシュ・チェックサム** | ファイルや文章の MD5・SHA-1・SHA-256・SHA-512・CRC32 を計算、公開されたハッシュ値の検証、ファイル内容の比較 |
| **ZIP圧縮・解凍** | ファイルやフォルダを UTF-8 の名前で圧縮、ZIP の中身を見て1つだけ保存またはフォルダにまとめて解凍、文字化けした韓国語・日本語の名前を修復 |
| **画像圧縮** | MozJPEG・OxiPNG・WebP・AVIF エンコーダーで JPEG・PNG・WebP・AVIF・HEIC を軽量化、圧縮前後の比較 |
| **画像リサイズ** | ピクセル・割合・長辺を基準に複数の画像をまとめてサイズ変更、指定サイズに切り抜き（位置を指定） |
| **QRコード** | リンク・テキスト・Wi-Fi・連絡先・メール・電話・SMS の QR を作成（PNG・SVG、色指定）、画像やカメラで読み取り |
| **文字数カウント** | 空白あり・なし、単語、バイト数、原稿用紙の枚数 |
| **韓英キー入力の変換** | 韓/英モードを間違えて打った文字を直す（dkssud → 안녕、ㅗ디ㅣㅐ → hello） |
| **テキスト比較** | 2つの文章を行・単語・文字単位で比較し、変わった単語を強調、diff でコピー |
| **JSONフォーマッター** | 整形、圧縮、エラーの行・文字位置を表示 |
| **Base64 エンコード・デコード** | テキストとファイル、URLセーフ・data URL 形式 |
| **UNIXタイムスタンプ** | タイムスタンプ ↔ 日付の変換、単位を自動判定 |
| **UUID生成** | UUID v4 / v7 をまとめて生成 |
| **パスワード生成** | 長さと文字の種類を選んで作るランダムパスワード、強度表示つき |
| **JWTデコーダー** | トークンのヘッダー・ペイロードと有効期限の状態、読みやすい日時を表示（署名は検証しない） |
| **カラー変換** | 色を選ぶか貼り付けると HEX、RGB、HSL、Unity、Unreal（Linear）、Godot のコードでコピー、WCAG コントラストも確認 |
| **進数変換** | 2・8・10・16進数と 2〜36進数を同時に、どんなに大きな数も正確に、8〜64ビットの2の補数とビットのクリック編集 |
| **ノーマルマップG反転** | DirectX ↔ OpenGL のノーマルマップを値そのままで変換（8・16ビット PNG、TGA、アルファ保持）、ライティングのプレビューと _DX / _GL のリネーム |
| **日付計算** | 2つの日付の間の日数（D-day、平日数）、満年齢と干支、日・週・月・平日の加算・減算 |
| **単位変換** | 長さ、重さ、面積（坪を含む）、体積、温度、速さ、データ量をすべての単位で一度に |
| **サーバー時刻確認**（サーバー使用） | サイトのサーバー時計を0.01秒単位で（Date ヘッダーを API が代わりに取得）、チケット予約・履修登録用のカウントダウンと音の通知 |
| **抽選ゲーム** | ルーレット・あみだくじ・ピンボールで公平に抽選（ブラウザの暗号学的乱数を使用） |
| **割り勘計算** | 均等に、または人ごとの追加金額を入れて分け、10・100円単位にそろえて精算内容をコピー |

<details>
<summary><b>準備中</b>（1個）</summary>

| カテゴリ | ツール |
|---|---|
| PDF・文書 | Office → PDF |

</details>

## 機能

- **Spotlight のような検索**：<kbd>Ctrl</kbd>+<kbd>K</kbd>（または <kbd>/</kbd>）でツールを検索。他の言語のツール名でも見つかります。
- **クイックスロットのドック**：位置は下・左・右、サイズは3段階から選べます。使用中のツールは、起動中のアプリのようにドットで表示されます。
- **設定シート**：外観モード、ドックの位置・サイズ、言語をひとまとめに。画面を描く前に適用されるので、ちらつきません。
- **言語の提案**：ブラウザの言語がページと違う場合、自動で移動させずに切り替えを提案します。そのため、すべての言語のページが検索エンジンに収集されます。
- **安全なファイル変換**：本当の形式は拡張子ではなくファイルの中身から判定します。形式が同じなら再圧縮せずに名前だけを変え、変換できない組み合わせは、拡張子と中身が食い違うファイルを作らずに拒否します。音声・動画には ffmpeg.wasm（約30MB、初回だけダウンロード）を使います。
- **必要なところは無劣化**：メタデータ削除は再圧縮せずにバイトを直接書き換え、オフにしない限り回転情報とカラープロファイルは残します。

## はじめかた

**必要なもの:** Node.js 24 以上と npm。コードを触るときだけ必要です。QuickSlot を使うだけなら[ウェブサイト](https://quickslot.wollu.dev)を開くか、[Docker イメージを実行](#docker-でセルフホスト)してください。

```bash
git clone https://github.com/wollu-dev/quick-slot.git
cd quick-slot
npm install
npm run dev
```

<http://localhost:4321> を開いてください。

| コマンド | 説明 |
|---|---|
| `npm run dev` | 開発サーバーを起動（`localhost:4321`） |
| `npm run build` | 静的サイトを `apps/web/dist` にビルド |
| `npm run preview` | ビルド結果をローカルで表示 |
| `npm run dev:api` | API サーバーを `localhost:8787` で起動（サーバーツールにだけ必要。開発サーバーが `/api` を転送） |
| `npm test` | API のテストを実行 |
| `npm run check` | プロジェクト全体の型チェック |

## 設定

サイトのURLはコードに書きません。URLと表示するツールは、サイトをビルドまたは実行する場所で指定します。

| 変数 | 用途 | 未設定の場合 |
|---|---|---|
| `SITE_URL` | サイトの完全なURL（例: `https://example.com`）。`hreflang`・`canonical` リンクに使用 | 相対URLで代用（開発には十分） |
| `HIDE_TOOLS` | 非表示にするツール、カンマ区切り: ツールの slug（`registry.ts` の名前、例: `video-downloader`）またはカテゴリ（`file`, `pdf`, `image`, `media`, `text`, `dev`, `life`） | すべてのツールを表示 |
| `SHOW_TOOLS` | これだけを表示するツールやカテゴリ、同じ形式（例: `pdf,image,qr-code`） | すべてのツールを表示 |

- **ローカル:** `apps/web/.env.example` を `apps/web/.env` にコピー（git には含まれません）
- **Docker:** コンテナの環境変数で指定（[Docker でセルフホスト](#docker-でセルフホスト)を参照）。値が変わるとサイトをビルドし直します。

非表示のツールはページが作られず、一覧・検索・クイックスロットにも出ません。API も非表示のサーバーツールのルートを止めます。

API（`apps/api`、`apps/api/.env.example` を参照）の設定:

| 変数 | 用途 | 既定値 |
|---|---|---|
| `PORT` | サーバーが待ち受けるポート | `8787`。イメージでは `8080` |
| `TRUST_PROXY` | クライアントのアドレスを `X-Forwarded-For` から読む（自分で置いたリバースプロキシの背後でだけ `true`） | `false` |
| `RATE_LIMIT_PER_MINUTE` | クライアントのアドレスごとの1分あたりの許可リクエスト数 | `60` |
| `LOG_REQUESTS` | リクエストごとに1行記録: メソッド、クエリを除いたパス、ステータス、時間 | `true` |
| `SERVER_TIME_PER_MINUTE` | クライアントのアドレスごとの1分あたりのサーバー時刻確認回数（1回でサイトに約20回リクエスト） | `6` |
| `VIDEO_MAX_MB` | 動画ダウンローダーが作るファイルの最大サイズ（MB） | `1024` |
| `VIDEO_MAX_MINUTES` | 受け付ける動画の最大の長さ（分） | `120` |
| `VIDEO_CONCURRENT` | サーバーで同時に行う動画ダウンロード数 | `2` |
| `VIDEO_PER_HOUR` | クライアントのアドレスごとの1時間あたりの動画ダウンロード回数 | `10` |
| `VIDEO_WORK_DIR` | 送るまでファイルを置くフォルダー（送った直後に削除） | システムの一時フォルダー、イメージでは `/work` |
| `YTDLP_PATH` | yt-dlp コマンド | `yt-dlp` |
| `HIDE_TOOLS`, `SHOW_TOOLS` | サイトと同じリスト。非表示のサーバーツールのルートは 404 を返す | すべてのツールが有効 |
| `SITE_DIR` | API と一緒に配信するビルド済みサイト（`apps/web/dist`） | `/api` だけを配信。イメージでは `/app/apps/web/dist` |
| `APP_VERSION` | `/api/health` が返すバージョン（公開イメージに設定済み） | パッケージのバージョン |

## プロジェクト構成

```
quick-slot/
├─ apps/api/                 # 一部のサーバーツール用 API（Node 24 上の Hono）
├─ apps/web/                 # ウェブサイト（Astro + React islands + Tailwind CSS）
│  ├─ src/
│  │  ├─ tools/registry.ts   # ★ ツール一覧（ホーム・検索・ドックはすべてここを参照）
│  │  ├─ tools/<カテゴリ>/   # ツールごとに React コンポーネントを1つ
│  │  ├─ i18n/               # 辞書: ko.ts（型の基準）、en.ts、ja.ts
│  │  ├─ views/              # すべての言語で共有するページテンプレート
│  │  ├─ pages/              # ルート: 韓国語は /…、英語・日本語は /[lang]/…
│  │  ├─ components/         # 検索、設定シート、ドック、共通UI
│  │  ├─ lib/                # ファイル・ZIP、メタデータ削除、スロット、テーマ、ドック設定
│  │  └─ styles/global.css   # デザイントークンとガラスのデザインシステム
│  └─ public/
├─ deploy/entrypoint.sh      # コンテナの起動: 設定が変わっていればサイトをビルドし直し、サーバーを起動
├─ Dockerfile                # イメージ: API とサイトを一緒に配信する Node サーバー
├─ docker-compose.yml        # 公開イメージを起動
├─ docs/assets/              # README 用スクリーンショット
└─ AGENTS.md                 # 人とAIエージェントのための貢献ルール
```

## ツールの追加

1. `apps/web/src/tools/registry.ts` に項目を追加
2. `apps/web/src/i18n/ko.ts`、`en.ts`、`ja.ts` の `tools` に名前と説明を追加（キーが欠けると型エラー）
   `status: 'soon'` ならここまでです。3言語の「準備中」ページが自動で作られます。
3. `apps/web/src/tools/<カテゴリ>/MyTool.tsx` にコンポーネントを作成
   UIの文言はすべて辞書に入れて `useT()` で読み、`export default withI18n(MyTool)` でエクスポートします。
4. `apps/web/src/views/ToolPage.astro` の「Tool component wiring」ブロックに接続:
   ```astro
   {slug === 'my-tool' && <MyTool client:load lang={lang} />}
   ```
   最初の表示が現在時刻・乱数・ブラウザの情報に依存する場合は `client:only="react"` を使います。
5. ツールの `status` を `'ready'` に変更

## 多言語対応

| 言語 | URL |
|---|---|
| 한국어（韓国語） | `/` |
| English（英語） | `/en/` |
| 日本語 | `/ja/` |

言語ごとに別々の静的ページを生成し、`hreflang` リンクでつなぎます。ブラウザの言語による自動リダイレクトはしません。そうすると、主に英語でアクセスする検索エンジンのクローラーが韓国語・日本語のページを見られなくなるためです。代わりに提案バナーを表示し、ユーザーが言語を選んだ後にだけ移動します。

## Docker でセルフホスト

QuickSlot は **1つの Docker イメージ**（`ghcr.io/wollu-dev/quick-slot`）で配布され、`linux/amd64` と `linux/arm64` に対応しています。中の Node サーバー1つが `/api` に応答し、ウェブサイトもポート 8080 で配信します。何も保存しないので、バックアップするデータベースやデータフォルダーはありません。

### すぐに動かす

```bash
docker run -d --name quickslot -p 8080:8080 --restart unless-stopped ghcr.io/wollu-dev/quick-slot:latest
```

<http://localhost:8080> を開けば完了です。自分のパソコンで試すにはこれで十分です。

### バージョンを選ぶ

GitHub リリースごとに、イメージがいくつかのタグで公開されます。`main` へのマージでは何も公開されないので、サーバーは新しいバージョンを取得したときだけ変わります。

| タグ | 受け取るもの |
|---|---|
| `1.2.0` | そのリリースそのもの。別のタグを選ぶまで変わらない |
| `1.2` | 最新の `1.2.x`。バグ修正は受け取り、次の機能リリースには進まない |
| `latest` | 最新のリリース |

新しいバージョンを知るには、GitHub リポジトリで **Watch → Custom → Releases** をオンにしてください。

### 設定

設定は環境変数（`-e 名前=値`）で渡します。よく使うもの:

| 変数 | 例 | 役割 |
|---|---|---|
| `SITE_URL` | `https://tools.example.com` | 公開アドレス。`canonical` と言語リンクに使用。自分のパソコンだけで使うなら省略可 |
| `HIDE_TOOLS` | `video-downloader,server-time` | 外すツールやカテゴリ |
| `SHOW_TOOLS` | `pdf,image,qr-code` | または残すものだけ |
| `TRUST_PROXY` | `true` | 訪問者のアドレスを `X-Forwarded-For` から読む。自分で置いたリバースプロキシの背後でだけ |

すべての変数は[設定](#設定)にあります。`SITE_URL`・`HIDE_TOOLS`・`SHOW_TOOLS` が既定と違うと、コンテナは起動時にサイトをビルドし（30秒ほど、ログに `site built`）、値が変わったときだけビルドし直します。

### Docker Compose

[`docker-compose.yml`](docker-compose.yml) を取得し、隣に `.env` ファイルを作ります:

```bash
QUICKSLOT_VERSION=latest         # またはバージョンタグ（「バージョンを選ぶ」を参照）
QUICKSLOT_PORT=8080
SITE_URL=https://tools.example.com
HIDE_TOOLS=video-downloader
```

```bash
docker compose up -d
```

### HTTPS とリバースプロキシ

ほかの端末からも使うなら HTTPS の背後に置いてください。ブラウザーは画面録画、カメラ（QR の読み取り）、クリップボードを HTTPS のページか `localhost` でしか許可しません。ポート 8080 の前に好きなリバースプロキシを置き、コンテナには `TRUST_PROXY=true` を指定します。

QuickSlot は `X-Forwarded-For` の**最初の**アドレスでリクエスト数を制限します。そのためプロキシは、訪問者が送った値に追記するのではなく、このヘッダーを訪問者のアドレスに**置き換えて**渡す必要があります。

Caddy（証明書を自動で取得し、既定でヘッダーを置き換える）:

```
tools.example.com {
    reverse_proxy localhost:8080
}
```

nginx:

```nginx
location / {
    proxy_pass http://127.0.0.1:8080;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $remote_addr;   # 追記する $proxy_add_x_forwarded_for ではなく置き換える
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_buffering off;                             # 動画のダウンロードをため込まずに流す
    proxy_read_timeout 300s;
}
```

プロキシの前に Cloudflare などの CDN がある場合は、CDN が知らせるアドレス（Cloudflare は `CF-Connecting-IP`）を渡してください。たとえば Caddy では `header_up X-Forwarded-For {http.request.header.CF-Connecting-IP}` を使い、CDN からの接続だけを受け付けるようにします。

プロキシも Docker で動かすなら、2つのコンテナを同じネットワークにつなぎ、`-p` は外します。プロキシはコンテナ名で `quickslot:8080` に接続し、ホストにはポートが開きません。

### 更新

```bash
docker compose pull && docker compose up -d      # Compose の場合
docker image prune -f                            # 古いイメージを削除
```

固定のバージョンタグを使うなら、先に `QUICKSLOT_VERSION` を変えてください。`docker run` で起動した場合は、新しいイメージを取得し、コンテナを削除して同じオプションで起動し直します。決まった時刻に自動で更新するには、cron やシステムのタスクスケジューラーで上の Compose コマンドを実行します。`1.2` のようなタグなら、バグ修正だけが自動で入ります。コンテナが再起動する数秒間はサイトにアクセスできず、`SITE_URL` やツールの設定を指定している場合はビルドし直す時間も加わります。

### 必要なもの

- Linux の Docker（`amd64` または `arm64`）か Docker Desktop。32ビット ARM には対応していません。
- ダウンロードサイズは約 300 MB です。起動時のサイトのビルドにはメモリーをそれなりに使うため、`SITE_URL` やツールの設定を指定すると、とても小さな機器（メモリー 1 GB 前後）では厳しいことがあります。
- 動画ダウンローダーは、各ファイルを送るまでの間だけ `/work`（`docker-compose.yml` のボリューム）に置きます。

### イメージを自分でビルドする

```bash
git clone https://github.com/wollu-dev/quick-slot.git && cd quick-slot
docker compose build      # または: docker build -t quickslot .
```

### リリースを公開する（管理者）

1. バージョンタグでリリースを作ります: `gh release create v1.2.0 --generate-notes`（または GitHub の Releases から）。
2. Release ワークフロー（`.github/workflows/release.yml`）が `linux/amd64`・`linux/arm64` 用のイメージをビルドして公開します。プレリリースは自分のバージョンタグだけを受け取り、`latest` は付きません。実行が失敗したら、直してから同じタグで **Run workflow** を実行します。
3. 初回だけ、GitHub のプロフィール → Packages で `quick-slot` パッケージの公開範囲を public にすると、サーバーがログインなしで取得できます。

## コントリビュート

コントリビュート歓迎です！GitHub Flow に従います: `main` からブランチを作り、プルリクエストを開き、CI が通ったら squash merge します。

まず **[AGENTS.ja.md](AGENTS.ja.md)** をお読みください。コード・デザイン・多言語・コミット・プルリクエストのルールがあり、人にもAIコーディングエージェントにも適用されます。（原文: [AGENTS.md](AGENTS.md)、英語）

## ライセンス

[MIT](LICENSE) © 2026 Jaeyun Jung (WolLu)
