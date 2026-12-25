<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> が開発するモジュラーインフラ、エージェントメッシュ、デバイス・ブラウザ自動化、ネイティブ音声合成、映像制作プラットフォーム。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <b>日本語</b> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## コアプロジェクト

| プロジェクト | 分野 | 技術スタック | 概要 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | エージェントメッシュ | Rust · Iroh QUIC · MCP | AI コーディングエージェントが稼働するあらゆるマシンを1つの名前付き A2A メッシュに統合する単一 Rust バイナリ。ポート開放・VPN 不要。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | デバイス自動化 | Rust · ADB · 30 MCP Tools | 純粋な Rust 製 ADB クライアント＆画面ミラーリング（`box-mirror`）。構造化 UI ツリーと直接 UTF-8 入力により最大 **823× 高速化**。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | ブラウザ自動化 | Go · Direct CDP · 61 MCP Tools | Direct CDP 上に構築された高速 Go ブラウザ自動化コア＆61ツール MCP サーバー — E2E **3.99× 高速**（読み取り **37.30× 高速**）、ステルス＆`--human-input` 搭載。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 制御レイヤー | *Coming Soon* | `box-*` 自動化エコシステム向けのコンパニオン制御コンポーネント。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | ネイティブ音声 / TTS | *Coming Soon* · C++17/ggml · GGUF v3 | サードパーティ製モデルアダプターに依存しない独立型マルチスピーカー TTS エンジン。ベトナム語6声調と対話音声に最適化。 |
| **`creator-studio`** | 制作スタジオ | *Coming Soon* · React 19 · TypeScript | アニメーション・映像制作管理ツール（キャラクター、世界観、脚本、絵コンテ、タイムライン、レンダー管理、レビュー、公開）。 |
| **`meta-engine`** | 動的データ & スキーマ | *Coming Soon* · Go · PostgreSQL · React | 既存 DB 同期（`metasync`）、即時 OpenAPI 3.1 生成、安全なマイグレーション、きめ細かな RBAC を備えたヘッドレス動的スキーマエンジン。 |

---

## プロジェクト詳細

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents メッシュ
ノート PC、デスクトップ、サーバー上のすべての AI コーディングエージェントを1つの名前付きメッシュに統合します。
- **1つのプロトコル、多様なバックエンド**: OpenCode、Antigravity、Claude Code、Codex、Gemini、汎用 stdio MCP クライアントを単一の A2A エンドポイントで接続。
- **ゼロコンフィグ P2P ネットワーク**: NAT 越え対応の Iroh P2P QUIC（LAN、SSH トンネル、Tailscale、WireGuard/Headscale、Cloudflare Tunnel もサポート）。
- **セキュリティ優先**: ピアごとの Bearer トークン、ソルト付き呼び出し元 ID、権限モード（`plan` / `safe-auto` / `yolo`）、`0600` 構造化監査ログ。

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — 純 Rust 製 ADB & デバイス自動化
Rust で再実装された ADB ツールキット — Rust ライブラリ、ホスト CLI、**30個の MCP ツールサーバー**、`box-mirror` 画面ミラーリングを提供。
- **最大 823× 高速**: USB 経由で 720p キャッシュスクリーンショット 1.51 ms、UI ツリースナップショット 3.82 ms を実現。
- **AI エージェント最適化**: 構造化 UI ツリー取得、ノード指定のタップ・スワイプ、UTF-8 直接注入（ベトナム語声調記号や絵文字の文字化けなし）。

![box-adb — We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite) — 高速 Go ブラウザ自動化 & 61 ツール MCP サーバー
単一の静的 Go バイナリが **WebSocket または Pipe CDP** で Chromium と直接通信 — Node.js ランタイム不要、盲目的なスリープ不要（`npx -y @bizbox/kite-mcp`）。
- **Rust / Node.js スタックを上回る速度**: 実 GitHub 15 ページで BrowserOS neo (Rust) 比 E2E **3.99× 高速**（ページ読み取り **37.30× 高速**、中央値 **45 ms** vs **1,642 ms**）。Go 側スナップショットキャッシュと `EvalBatch` により実現。
- **アンチディテクト & `--human-input` 標準搭載**: `Runtime` ドメインはデフォルト無効（`Runtime.enable` 検出回避）、UA-CH と `navigator.platform` の整合性維持、プロキシ時の WebRTC リーク対策、Fail-Closed な `kite-profile.json`、三次イージング擬人マウス軌道に対応。
- **推測なしの DOM 安定待機 & 61 MCP ツール**: ページ内 Mutation カウンターによる安定検知、単一コールの `act`、ページネーション `read`/`snapshot`、Shadow DOM/iframe 参照、`os.Root` による厳格なパス閉じ込めを搭載。

![Kite (Go) vs BrowserOS neo (Rust) ベンチマーク](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Coming Soon*
`box-*` エコシステム向けのコンパニオン制御レイヤー。リポジトリ作成済み — 詳細およびリリースは近日公開予定です。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — ネイティブ・マルチスピーカー TTS エンジン (*Coming Soon*)
**サードパーティ製モデルアダプターを一切使わず**、本番環境に PyTorch/Triton を不要とする独立型ピュアネイティブ TTS エンジン。統一コアアーキテクチャ **`BizVoice AR-CALM-Vocos`**（GGUF v3、`Lite` 約114M & `Pro` 約400M–500M）上に構築されています。
- **あらゆるハードウェアで動作**: **2 GB RAM のオフィス CPU**（VNNI なし `AVX2`）や **Pascal GPU（`GTX 1080 Ti`）**から最新 GPU まで、C++17/`ggml` ワーカーと HTTP + WebSocket ストリーミングで動作。
- **ベトナム語ファースト & 放送品質 DSP**: ベトナム語6声調、英越コードスイッチング、複数話者対話（`stereo_split`、`-1.0 dBTP` トゥルーピークリミッターでクリッピング 0）に最適化。
- **商用利用を前提とした安全設計**: Fail-Closed の `bundle_manifest.json` 検証と 13 項目の厳格なガードレールにより Apache 2.0 / MIT / CC0 アセットのみを許可。

> 🎬 **5分間マルチスピーカー音声デモ (9:16):** [`bizvoice-demo-5min.mp4` を視聴](../assets/bizvoice-demo-5min.mp4)（[直接ダウンロード](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio` — アニメーション・映像制作スタジオ (*Coming Soon*)
**React 19、Vite 8、TypeScript、Tailwind CSS v4** で構築された統合制作管理ワークスペース（`@bizbox/creator-studio`）。
- **一貫した制作パイプライン**: VSA（Vertical Slice Architecture）により、企画ブリーフ、脚本、キャラクター、世界観、ムードボード、絵コンテ、アセット、タイムライン、レンダーキュー、レビュー、公開までを統合管理。
- **デザインシステム & AI 連携**: `@bizbox/design-system`（8プリセット × 2モードで WCAG AA コントラスト監査済み）、`@tanstack/react-router`、および `creator-svc` 経由の AI アシスタント連携を搭載。

### `meta-engine` — ヘッドレス動的スキーマ & データエンジン (*Coming Soon*)
**Go、PostgreSQL、React** で構築された独立型メタデータ＆動的データ基盤。
- **プラガブル DataSource & `metasync`**: 既存テーブル構造の書き換えを強制せず PostgreSQL データベースに直接接続し、REST API と OpenAPI 3.1 を自動生成。
- **安全なスキーマバージョニング**: `Draft → Diff → Safe Migration Preview → Publish → Rollback` フローに加え、デュアル認証、フィールド／行レベル RBAC、トランザクション Outbox Webhook を搭載。

---

## その他のオープンソース・ツール

- **[`store`](https://github.com/bizbox-asia/store)** — ジェネリックリポジトリパターンを備えた Go 向けマルチプロバイダー SQL 抽象化レイヤー（PostgreSQL、MySQL、SQL Server、BadgerKV）。
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)** — Plane REST API 向けの高速・単一バイナリ Go MCP サーバー。
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)** — Go製の高速・クロスプラットフォームなディスク使用量アナライザー兼インタラクティブTUIファイルエクスプローラー（macOSの `getdirentries64` で最大 **372k ops/sec**）。

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz — BizBox Agent マスコット" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
