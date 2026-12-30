<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  來自 <a href="https://bizbox.asia">bizbox.asia</a> 的開發者工具、Agent 網路、裝置與瀏覽器自動化、語音合成與影視製作平台。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <b>繁體中文 (香港)</b> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 核心項目

| 項目 | 領域 | 技術棧 | 簡介 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent 網路 | Rust · Iroh · MCP | 將多部電腦上的 AI 程式助手連成同一個共享網路，無需開放連接埠或 VPN。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | 裝置自動化 | Rust · ADB · MCP | 用 Rust 控制 Android 裝置並即時投屏，最高比標準 `adb` 快 **823×**，支援直接輸入 UTF-8。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | 瀏覽器自動化 | Go · CDP · MCP | 基於 Go 的瀏覽器自動化核心與 61 工具 MCP 伺服器，端到端快 **3.99×**，內建防偵測。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 控制層 | *即將推出* | `box-*` 裝置自動化工具的配套控制組件。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 語音合成 / TTS | *即將推出* · Rust · C++17 · WebGPU | 輕量級（**92.1 MB**）離線與伺服器 TTS 引擎，支援自然越南語六聲調與多角色對話。 |
| **`creator-studio`** | 製作工作台 | *即將推出* · React · TypeScript | 面向動畫與影視團隊的製作管理工作區，涵蓋劇本、分鏡、渲染與發佈。 |
| **`meta-engine`** | 動態資料與 Schema | *即將推出* · Go · PostgreSQL · React | 直連現有 PostgreSQL 資料庫，自動生成 REST API 與權限控制的無頭資料引擎。 |

---

## 項目詳情

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents 網路
將筆電、桌機與伺服器上的 AI 程式助手連接為同一個共享網路，支援 OpenCode、Antigravity、Claude Code、Codex、Gemini 及標準 MCP 用戶端，無需連接埠轉發或 VPN。

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Rust ADB 與裝置自動化
提供 Rust 函式庫、CLI、**30 個 MCP 工具伺服器**及 `box-mirror` 投屏工具，USB 截圖 1.51 ms、UI 快照 3.82 ms（最高提速 **823×**），支援直接輸入越南文與 Emoji。

![box-adb](../assets/box-adb-pr-1-benchmark_hk.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go 瀏覽器自動化與 61 工具 MCP 伺服器
單一 Go 執行檔直接驅動 Chromium，端到端比 BrowserOS neo 快 **3.99×**（頁面讀取快 **37.30×**），內建防偵測、擬人輸入、智慧等待與 61 個 MCP 工具。

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*即將推出*)
`box-*` 自動化工具的配套控制層。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): 原生多角色 TTS 引擎 (*即將推出*)
基於 Rust 與 C++17 的獨立語音合成引擎（**92.1 MB**），無需 Python 或 PyTorch（[voice.bizbox.asia](https://voice.bizbox.asia)）。支援越南語六聲調、英越混讀與多角色劇本配音；CPU 載入僅 **0.45 s**，GTX 1080 Ti 達 **11.5x** 即時速度，亦可透過 WebGPU 與 WebAssembly 在瀏覽器本地運行，並提供 OpenAI 相容 API、WebSocket 串流與 MCP 伺服器。

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**5 分鐘多角色語音示範 (9:16)：** [觀看 `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4)（[直接下載](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio`: 動畫與影視製作工作台 (*即將推出*)
為影視與動畫團隊集中管理劇本、角色、分鏡、時間軸、渲染任務、審核與發佈流程。

### `meta-engine`: 無頭動態 Schema 與資料引擎 (*即將推出*)
無需重寫舊表即可直連現有 PostgreSQL 資料庫，自動產生 REST API、OpenAPI 文件、安全遷移與角色權限控制。

---

## 更多開源項目與工具

- **[`store`](https://github.com/bizbox-asia/store)**：面向 Go 的統一資料庫存取層，支援 PostgreSQL、MySQL、SQL Server 與 BadgerKV。
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**：單一二進位 Go MCP 伺服器，透過 API 管理 Plane 專案。
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**：使用 Go 開發的跨平台磁碟空間分析與終端機檔案瀏覽工具。

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent Mascot" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
