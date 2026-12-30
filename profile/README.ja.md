<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> が提供する開発者ツール、エージェントネットワーク、デバイス・ブラウザ自動化、音声合成、映像制作プラットフォーム。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <b>日本語</b> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## コアプロジェクト

| プロジェクト | 分野 | 技術スタック | 概要 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | エージェントネットワーク | Rust · Iroh · MCP | 複数マシンの AI コーディングエージェントをポート開放や VPN なしで 1 つの共有ネットワークに接続します。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | デバイス自動化 | Rust · ADB · MCP | Rust と AI エージェントから Android 端末を操作・ミラーリング。標準 `adb` 比で最大 **823× 高速**、UTF-8 直接入力に対応。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | ブラウザ自動化 | Go · CDP · MCP | Go 製ブラウザ自動化コアと 61 ツール MCP サーバー。E2E で **3.99× 高速**、検出回避機能を搭載。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 制御レイヤー | *Coming Soon* | `box-*` デバイス自動化ツール向けのコンパニオン制御レイヤー。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 音声合成 / TTS | *Coming Soon* · Rust · C++17 · WebGPU | 軽量（**92.1 MB**）なオフライン＆サーバー向け TTS エンジン。ベトナム語 6 声調と複数話者対話に対応。 |
| **`creator-studio`** | 制作スタジオ | *Coming Soon* · React · TypeScript | 脚本、絵コンテ、レンダー、公開までを管理するアニメ・映像制作ワークスペース。 |
| **`meta-engine`** | 動的データ & スキーマ | *Coming Soon* · Go · PostgreSQL · React | 既存の PostgreSQL に接続し、REST API とアクセス制御を自動生成するデータエンジン。 |

---

## プロジェクト詳細

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents メッシュ
ノート PC、デスクトップ、サーバー上の AI コーディングエージェントを 1 つの共有ネットワークに接続します。
- **主要ツールに対応**: OpenCode、Antigravity、Claude Code、Codex、Gemini、標準 MCP クライアントを単一エンドポイントで利用可能。
- **どこからでも接続**: ポート転送や VPN 不要でマシン間を直接接続し、権限管理と監査ログを備えています。

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Rust 製 ADB & デバイス自動化
Rust ライブラリ、CLI、**30 個の MCP ツールサーバー**、`box-mirror` 画面ミラーリングを提供します。
- **高速キャプチャ**: USB 経由で 720p スクリーンショット 1.51 ms、UI スナップショット 3.82 ms（標準 `adb` 比で最大 **823× 高速**）。
- **確実な操作**: 画面要素の読み取り、対象指定のタップ・スワイプ、ベトナム語や絵文字の直接入力が可能です。

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go ブラウザ自動化 & 61 ツール MCP サーバー
スクリプトや AI エージェント向けに Chromium を直接制御する単一の Go バイナリです（`npx -y @bizbox/kite-mcp`）。
- **高速実行**: E2E タスクを BrowserOS neo より **3.99× 高速**（ページ読み取りは **37.30× 高速**）に処理します。
- **実サイト対応**: 検出回避、自然なマウス・キーボード操作、スマートな読み込み待機、61 個の MCP ツールを搭載。

![Kite (Go) vs BrowserOS neo (Rust) Benchmark](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Coming Soon*)
`box-*` 自動化ツール向けのコンパニオン制御レイヤーです。詳細とリリースは近日公開予定です。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): ネイティブ・マルチスピーカー TTS エンジン (*Coming Soon*)
Rust と C++17 で構築されたコンパクト（**92.1 MB**）な音声合成エンジンで、本番環境に Python や PyTorch は不要です（[voice.bizbox.asia](https://voice.bizbox.asia)）。
- **自然なベトナム語と対話**: ベトナム語 6 声調、英越混在、複数話者の台本に対応し、音声と字幕を出力できます。
- **一般的な環境で動作**: CPU で **0.45 s** で起動、GTX 1080 Ti で **11.5x** リアルタイムを達成し、WebGPU・WebAssembly でブラウザ上でもローカル実行できます。
- **アプリやエージェントに統合可能**: OpenAI 互換 REST API、リアルタイム WebSocket ストリーミング、MCP サーバーを備え、商用利用可能なオープンアセットのみを採用しています。

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

> **5分間マルチスピーカー音声デモ (9:16):** [`bizvoice-demo-5min.mp4` を視聴](../assets/bizvoice-demo-5min.mp4)（[直接ダウンロード](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio`: アニメーション・映像制作スタジオ (*Coming Soon*)
企画、脚本、キャラクター、絵コンテ、タイムライン、レンダー管理、レビュー、公開を一元管理できる制作ワークスペースです。

### `meta-engine`: ヘッドレス動的スキーマ & データエンジン (*Coming Soon*)
既存テーブルを書き換えることなく PostgreSQL に直接接続し、REST API、OpenAPI ドキュメント、安全なスキーマ更新、ロールベースアクセス制御を提供します。

---

## その他のオープンソース・ツール

- **[`store`](https://github.com/bizbox-asia/store)**: PostgreSQL、MySQL、SQL Server、BadgerKV に対応した Go 向け統合データベースレイヤー。
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: API 経由で Plane のワークスペースや課題を管理する単一バイナリの Go MCP サーバー。
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Go 製の高速クロスプラットフォーム・ディスク使用量アナライザー兼ターミナルファイルエクスプローラー。

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent マスコット" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
