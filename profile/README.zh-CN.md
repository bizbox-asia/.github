<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  来自 <a href="https://bizbox.asia">bizbox.asia</a> 的开发者工具、Agent 网络、设备与浏览器自动化、语音合成与影视制作平台。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <b>简体中文</b> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 核心项目

| 项目 | 领域 | 技术栈 | 简介 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent 网络 | Rust · Iroh · MCP | 将多台电脑上的 AI 编程助手连成同一个共享网络，无需开放端口或配置 VPN。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | 设备自动化 | Rust · ADB · MCP | 用 Rust 控制 Android 设备并实时投屏，速度比标准 `adb` 快最高 **823×**，支持直接输入 UTF-8 文本。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | 浏览器自动化 | Go · CDP · MCP | 基于 Go 的浏览器自动化核心与 61 工具 MCP 服务器，端到端快 **3.99×**，内置防检测。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 控制层 | *即将推出* | `box-*` 设备自动化工具的配套控制组件。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 语音合成 / TTS | *即将推出* · Rust · C++17 · WebGPU | 轻量级（**92.1 MB**）离线与服务端 TTS 引擎，支持自然越南语六声调与多角色对话。 |
| **`creator-studio`** | 制作工作台 | *即将推出* · React · TypeScript | 面向动画与影视团队的制作管理工作区，覆盖剧本、分镜、渲染与发布全流程。 |
| **`meta-engine`** | 动态数据与 Schema | *即将推出* · Go · PostgreSQL · React | 直连现有 PostgreSQL 数据库，自动生成 REST API 与权限控制的无头数据引擎。 |

---

## 项目详情

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents 网络
将笔记本、台式机和服务器上的 AI 编程助手连接为同一个共享网络。
- **兼容主流工具**：通过统一端点支持 OpenCode、Antigravity、Claude Code、Codex、Gemini 与标准 MCP 客户端。
- **随时随地互联**：机器间直接通信，无需端口转发或 VPN，并内置权限控制与审计日志。

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Rust ADB 与设备自动化
提供 Rust 库、命令行工具、**30 个 MCP 工具服务器**以及 `box-mirror` 投屏工具。
- **极速响应**：USB 下 720p 截图仅 1.51 ms，UI 快照仅 3.82 ms（最高比原生 `adb` 快 **823×**）。
- **稳定操控**：读取界面元素、按目标点击或滑动，并直接输入带声调的越南语与 Emoji。

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go 浏览器自动化与 61 工具 MCP 服务器
单个 Go 二进制文件直接驱动 Chromium，适用于自动化脚本和 AI Agent（`npx -y @bizbox/kite-mcp`）。
- **高吞吐速度**：端到端任务比 BrowserOS neo 快 **3.99×**（页面读取快 **37.30×**）。
- **适配真实网站**：内置防检测、拟人鼠标键盘输入、智能页面加载等待以及 61 个 MCP 工具。

![Kite (Go) vs BrowserOS neo (Rust) Benchmark](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*即将推出*)
`box-*` 自动化工具的配套控制层，详细功能与版本即将公布。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): 原生多角色 TTS 引擎 (*即将推出*)
基于 Rust 与 C++17 构建的独立语音合成引擎，体积仅 **92.1 MB**，生产环境无需 Python 或 PyTorch（[voice.bizbox.asia](https://voice.bizbox.asia)）。
- **自然越南语与多角色对话**：支持越南语六声调、英越混读以及多角色剧本合成，可导出音频和字幕。
- **普通硬件即可流畅运行**：CPU 加载仅 **0.45 s**，在 GTX 1080 Ti 上达到 **11.5x** 实时速度，并可通过 WebGPU 与 WebAssembly 直接在浏览器本地运行。
- **开箱集成**：提供 OpenAI 兼容 REST API、实时 WebSocket 流式接口与 MCP 服务器，仅使用可商用开源资产。

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

> **5 分钟多角色语音演示 (9:16)：** [观看 `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4)（[直接下载](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio`: 动画与影视制作工作台 (*即将推出*)
为影视与动画团队提供统一工作区，集中管理创意简报、剧本、角色、分镜、时间轴、渲染任务、审核与发布。

### `meta-engine`: 无头动态 Schema 与数据引擎 (*即将推出*)
无需改写旧表即可直连现有 PostgreSQL 数据库，自动生成 REST API、OpenAPI 文档、安全迁移与基于角色的访问控制。

---

## 更多开源项目与工具

- **[`store`](https://github.com/bizbox-asia/store)**：面向 Go 的统一数据库访问层，支持 PostgreSQL、MySQL、SQL Server 与 BadgerKV。
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**：使用 Go 编写的单二进制 MCP 服务器，用于通过 API 管理 Plane 项目。
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**：使用 Go 编写的跨平台磁盘空间分析器与终端文件浏览器。

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz，BizBox Agent 吉祥物" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
