<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> が開発するインフラツール、エージェントメッシュ、デバイス・ブラウザ自動化、ネイティブ音声合成、映像制作プラットフォーム。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <b>日本語</b> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## コアプロジェクト

| プロジェクト | 分野 | 技術スタック | 概要 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | エージェントメッシュ | Rust · Iroh QUIC · MCP | AI コーディングエージェントが稼働するマシンを1つの名前付き A2A メッシュに接続する単一 Rust バイナリ。ポート開放や VPN 不要。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | デバイス自動化 | Rust · ADB · 30 MCP Tools | 純粋な Rust 製 ADB クライアントと `box-mirror` 画面ミラーリング。構造化 UI ツリーと直接 UTF-8 入力で最大 **823× 高速化**。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | ブラウザ自動化 | Go · Direct CDP · 61 MCP Tools | Direct CDP ベースの Go ブラウザ自動化コアと 61 ツール MCP サーバー。E2E **3.99× 高速**（読み取り **37.30× 高速**）、ステルスと `--human-input` 対応。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 制御レイヤー | *Coming Soon* | `box-*` 自動化ツール向けのコンパニオン制御コンポーネント。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | ネイティブ音声 / TTS | *Coming Soon* · Rust · C++17 · GGUF v3 | 純 Rust と C++17 製ネイティブ TTS エンジン（`v0.3.3`、**92.1 MB** GGUF v3）。ベトナム語6声調、複数話者対話、WebGPU/WASM、GTX 1080 Ti `sm_61` に対応。 |
| **`creator-studio`** | 制作スタジオ | *Coming Soon* · React 19 · TypeScript | アニメーション・映像制作管理ツール：脚本、キャラクター、世界観、絵コンテ、タイムライン、レンダー管理、レビュー、公開。 |
| **`meta-engine`** | 動的データ & スキーマ | *Coming Soon* · Go · PostgreSQL · React | 既存 DB 同期（`metasync`）、OpenAPI 3.1 生成、段階的マイグレーション、項目・行レベル RBAC を備えたヘッドレス動的スキーマエンジン。 |

---

## プロジェクト詳細

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents メッシュ
ノート PC、デスクトップ、サーバー上の AI コーディングエージェントを1つの名前付き P2P メッシュに接続します。
- **対応クライアント**: OpenCode、Antigravity、Claude Code、Codex、Gemini、汎用 stdio MCP クライアントを単一の A2A エンドポイントで統合。
- **P2P ネットワーキング**: NAT 越え対応の Iroh QUIC ベースで、LAN、SSH トンネル、Tailscale、WireGuard/Headscale、Cloudflare Tunnel に対応。
- **アクセス制御と監査**: ピアごとの Bearer トークン、ソルト付き呼び出し元 ID、権限モード（`plan`、`safe-auto`、`yolo`）、`0600` 構造化監査ログ。

### [`box-adb`](https://github.com/bizbox-asia/box-adb): 純 Rust 製 ADB & デバイス自動化
Rust で再実装された ADB ツールキット。Rust クレート、CLI、**30個の MCP ツールサーバー**、`box-mirror` 画面ミラーリングを提供します。
- **実測レイテンシ**: USB 経由で 720p キャッシュスクリーンショット 1.51 ms、UI ツリースナップショット 3.82 ms（従来の `adb` 比で最大 **823× 高速**）。
- **エージェント向け設計**: 構造化 UI ツリースナップショット、ノード指定のタップ・スワイプ、ベトナム語声調記号や絵文字に対応した直接 UTF-8 入力。

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go ブラウザ自動化 & 61 ツール MCP サーバー
単一の静的 Go バイナリが **WebSocket または Pipe CDP** で Chromium と直接通信し、Node.js ランタイムや固定スリープを使いません（`npx -y @bizbox/kite-mcp`）。
- **実測スループット**: 実 GitHub 15 ページで BrowserOS neo (Rust) 比 E2E **3.99× 高速**（ページ読み取り **37.30× 高速**、中央値 **45 ms** vs **1,642 ms**）。Go 側スナップショットキャッシュと `EvalBatch` で実現。
- **フィンガープリント分離と人間入力**: `Runtime` ドメインはデフォルト無効（`Runtime.enable` 検出回避）、UA-CH と `navigator.platform` の整合性維持、プロキシ時の WebRTC リーク対策、Fail-Closed な `kite-profile.json`、三次イージングマウス軌道。
- **Mutation ベースの DOM 安定待機と 61 MCP ツール**: ページ内 Mutation カウンターによる安定検知、単一コールの `act`、ページネーション `read`/`snapshot`、Shadow DOM/iframe 参照、`os.Root` パス隔離を搭載。

![Kite (Go) vs BrowserOS neo (Rust) ベンチマーク](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Coming Soon*)
`box-*` エコシステム向けのコンパニオン制御レイヤー。リポジトリ作成済みで、詳細とリリースは今後公開予定です。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): ネイティブ・マルチスピーカー TTS エンジン (*Coming Soon*, `v0.3.3`)
純 Rust と C++17/`ggml` で構築した TTS エンジン（`Formula C-Flow v2`）。サードパーティ製モデルアダプターを使わず、本番環境に PyTorch や Triton を必要としません（[voice.bizbox.asia](https://voice.bizbox.asia)）。
- **軽量な GGUF v3 と実測速度**: 単一 **92.1 MB** GGUF v3 バンドル（ベトナム語 50 話者、`I2_S` 1.58-bit + `Q4_K_M` バックボーン、再構成誤差 `0.00000000` の FP32 Stateful 320 ms Vocos 24 kHz デコーダ）。CPU コールドロード **0.45 s**（ZipVoice-Dialog 6.87 s、Dia2-1B 8.21 s、OmniVoice 13.37 s 比）、NVIDIA GTX 1080 Ti（`sm_61` FP32 / `__dp4a` MMQ）で **0.087 RTF**（**11.5x** リアルタイム）、AVX2 `I2_S` カーネルはスカラー比最大 **6.00×** 高速。
- **Rust ワークスペースとブラウザランタイム**: `bizvoice-rs`（GGUF ローダー、ベトナム語正規化、FFI）、`bizvoice-server`（Axum HTTP、barge-in キャンセル対応 WebSocket `/v1/tts/stream`、OpenAI 互換 API、Prometheus `/metrics`）、`bizvoice-mcp`（`normalize_vietnamese`、`synthesize_speech`）、`bizvoice-wasm`（WASM SIMD128 + WebGPU 自動チューニングプリセット）を同梱。
- **ベトナム語6声調・放送品質 DSP・ライセンス検証**: 英越コードスイッチング、`stereo_split` 複数話者対話（WAV、SRT/VTT、タイムライン JSON）、`-1.0 dBTP` トゥルーピークリミッター（クリッピング 0）、`bundle_manifest.json` SHA-256 検証による Apache 2.0 / MIT / CC0 資産限定に対応。

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

> **5分間マルチスピーカー音声デモ (9:16):** [`bizvoice-demo-5min.mp4` を視聴](../assets/bizvoice-demo-5min.mp4)（[直接ダウンロード](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio`: アニメーション・映像制作スタジオ (*Coming Soon*)
**React 19、Vite 8、TypeScript、Tailwind CSS v4** で構築された制作管理ワークスペース（`@bizbox/creator-studio`）。
- **制作モジュール**: VSA 構成により、ブリーフ、脚本、キャラクター、世界観、ムードボード、絵コンテ、アセット、タイムライン、レンダーキュー、レビュー、公開を提供。
- **デザインシステムとアシスタント**: `@bizbox/design-system`（8 プリセット × 2 モードの WCAG AA コントラスト検証済み）、`@tanstack/react-router`、`creator-svc` を採用。

### `meta-engine`: ヘッドレス動的スキーマ & データエンジン (*Coming Soon*)
**Go、PostgreSQL、React** で構築されたメタデータ・動的データ基盤。
- **プラガブル DataSource と `metasync`**: 既存テーブル構造の書き換えを強制せず PostgreSQL データベースに直接接続し、REST API と OpenAPI 3.1 を生成。
- **段階的スキーマバージョニング**: `Draft -> Diff -> Safe Migration Preview -> Publish -> Rollback` フロー、デュアル認証、項目・行レベル RBAC、トランザクション Outbox Webhook を搭載。

---

## その他のオープンソース・ツール

- **[`store`](https://github.com/bizbox-asia/store)**: ジェネリックリポジトリパターンを備えた Go 向けマルチプロバイダー SQL 抽象化レイヤー（PostgreSQL、MySQL、SQL Server、BadgerKV）。
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Plane REST API 向けの単一バイナリ Go MCP サーバー。
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Go 製のクロスプラットフォーム・ディスク使用量アナライザー兼ターミナルファイルエクスプローラー（macOS の `getdirentries64` で最大 **372k ops/sec**）。

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent マスコット" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
