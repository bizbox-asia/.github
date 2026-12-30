<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  來自 <a href="https://bizbox.asia">bizbox.asia</a> 的基礎設施工具、Agent 網格、裝置與瀏覽器自動化、原生語音合成與影視製作平台。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <b>繁體中文 (香港)</b> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 核心項目

| 項目 | 領域 | 技術棧 | 簡介 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | 單一 Rust 二進位檔，將運行 AI 程式助手的機器連接為命名 A2A 網格，無需開放連接埠或 VPN。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | 純 Rust ADB 用戶端與投屏工具（`box-mirror`），最高提速 **823×**，支援結構化 UI 樹與 UTF-8 直接輸入。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | 基於直連 CDP 的 Go 瀏覽器自動化核心與 61 工具 MCP 伺服器，端到端快 **3.99×**（頁面讀取快 **37.30×**），內建反偵測與 `--human-input`。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *即將推出* | `box-*` 自動化工具的配套控制組件。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *即將推出* · Rust · C++17 · GGUF v3 | 純 Rust 與 C++17 原生 TTS 引擎（`v0.3.3`，**92.1 MB** GGUF v3），支援越南文六聲調、多角色對話、WebGPU/WASM 與 GTX 1080 Ti `sm_61`。 |
| **`creator-studio`** | Production Studio | *即將推出* · React 19 · TypeScript | 動畫與影視製作管理平台：劇本、角色、世界觀、分鏡、時間軸、渲染任務、審核與發佈。 |
| **`meta-engine`** | Dynamic Data & Schema | *即將推出* · Go · PostgreSQL · React | 無頭動態 Schema 與資料引擎，支援現有資料庫即時同步（`metasync`）、OpenAPI 3.1 生成、安全遷移與細粒度 RBAC。 |

---

## 項目詳情

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
單一 Rust 二進位檔，將運行 AI 程式助手的機器連接為命名 A2A 網格，無需開放連接埠或 VPN。

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
純 Rust ADB 用戶端與投屏工具（`box-mirror`），最高提速 **823×**，支援結構化 UI 樹與 UTF-8 直接輸入。

![box-adb](../assets/box-adb-pr-1-benchmark_hk.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
單一靜態 Go 二進位檔，透過 **WebSocket 或 Pipe CDP** 直接與 Chromium 通訊（無 Node.js 開銷或固定等待），端到端快 **3.99×**（頁面讀取快 **37.30×**），內建反偵測、`--human-input`、DOM 穩定偵測與 61 個 MCP 工具。

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*即將推出*)
`box-*` 自動化生態的配套控制組件。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*即將推出*, `v0.3.3`)
純 Rust 與 C++17/`ggml` TTS 引擎（`Formula C-Flow v2`），無第三方模型配接器，生產環境不依賴 PyTorch 或 Triton（[voice.bizbox.asia](https://voice.bizbox.asia)）。單一 **92.1 MB** GGUF v3 權重檔支援 50 位越南語說話人與 FP32 Stateful 320 ms Vocos 24 kHz 解碼器（重建誤差 `0.00000000`），CPU 冷載入僅 **0.45 s**，GTX 1080 Ti（`sm_61`）達 **0.087 RTF**（**11.5x** 即時），AVX2 `I2_S` 核最高提速 **6.00×**，包含 `bizvoice-rs`、`bizvoice-server`、`bizvoice-mcp` 與 `bizvoice-wasm`（WASM SIMD128 + WebGPU），並配備 `-1.0 dBTP` 限幅器（0 削波）及 `bundle_manifest.json` SHA-256 授權驗證。

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**5 分鐘多角色語音示範 (9:16)：** [觀看 `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4)（[直接下載](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio`: Animation & Film Production Studio (*即將推出*)
動畫與影視製作管理平台：劇本、角色、世界觀、分鏡、時間軸、渲染任務、審核與發佈。

### `meta-engine`: Headless Dynamic Schema & Data Engine (*即將推出*)
無頭動態 Schema 與資料引擎，支援現有資料庫即時同步（`metasync`）、OpenAPI 3.1 生成、安全遷移與細粒度 RBAC。

---

## 更多開源項目與工具

- **[`store`](https://github.com/bizbox-asia/store)**: Multi-provider SQL abstraction layer for Go (PostgreSQL, MySQL, SQL Server, BadgerKV).
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Single-binary Go MCP server for the Plane REST API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Cross-platform disk usage analyzer and terminal file explorer in Go (up to **372k ops/sec** on macOS via `getdirentries64`).

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent Mascot" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
