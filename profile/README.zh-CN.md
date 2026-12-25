<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  来自 <a href="https://bizbox.asia">bizbox.asia</a> 的模块化基础设施、Agent 网格、设备与浏览器自动化、原生语音合成与影视动画制作平台。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <b>简体中文</b> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 核心项目

| 项目 | 领域 | 技术栈 | 简介 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent 网格 | Rust · Iroh QUIC · MCP | 单一 Rust 二进制文件，将运行 AI 编程助手的所有机器连接为一个命名 A2A 网格——无需开放端口，无需 VPN。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | 设备自动化 | Rust · ADB · 30 MCP Tools | 纯 Rust 重写的 ADB 客户端与投屏工具（`box-mirror`），速度最高提升 **823×**，支持结构化 UI 树与 UTF-8 直接输入。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | 浏览器自动化 | Go · Direct CDP · 61 MCP Tools | 基于直连 CDP 的高性能 Go 浏览器自动化核心与 61 工具 MCP 服务器 —— 端到端快 **3.99×**（页面读取快 **37.30×**），内置反检测与 `--human-input`。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 控制层 | *即将推出* | `box-*` 自动化生态的配套控制组件。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 原生语音 / TTS | *即将推出* · C++17/ggml · GGUF v3 | 独立原生多角色 TTS 引擎（零第三方模型适配器），针对越南语六声调与多角色对话深度优化。 |
| **`creator-studio`** | 制作工作台 | *即将推出* · React 19 · TypeScript | 动画与影视制作管理平台——涵盖角色、世界观、剧本、分镜、时间轴、渲染任务、审核与发布。 |
| **`meta-engine`** | 动态数据与 Schema | *即将推出* · Go · PostgreSQL · React | 无头动态 Schema 与数据引擎，支持现有库实时同步（`metasync`）、即时生成 OpenAPI 3.1、安全迁移与细粒度 RBAC。 |

---

## 项目详情

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents 网格
将笔记本、台式机和服务器上的所有 AI 编程助手连接为一个统一的命名网格。
- **统一协议，多后端支持**：OpenCode、Antigravity、Claude Code、Codex、Gemini 以及通用 stdio MCP 客户端共享同一 A2A 端点。
- **零配置 P2P 网络**：基于 Iroh P2P QUIC 实现 NAT 穿透（同时支持局域网、SSH 隧道、Tailscale、WireGuard/Headscale 和 Cloudflare Tunnel）。
- **安全优先**：每节点独立 Bearer Token、加盐调用方身份标识、权限模式（`plan` / `safe-auto` / `yolo`）与 `0600` 结构化审计日志。

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — 纯 Rust ADB 与设备自动化
用 Rust 重写的 ADB 工具链——提供 Rust 库、CLI、**30 个 MCP 工具服务器**以及 `box-mirror` 屏幕镜像。
- **最高提速 823×**：USB 下 720p 缓存截图低至 1.51 ms，UI 树快照仅需 3.82 ms。
- **专为 AI Agent 设计**：结构化 UI 树快照、按节点精确点击/滑动，以及 UTF-8 直接注入（完整保留越南语变音符号与 Emoji）。

![box-adb — We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite) — 高性能 Go 浏览器自动化与 61 工具 MCP 服务器
单一静态 Go 二进制文件，通过 **WebSocket 或 Pipe CDP** 直接与 Chromium 通信 —— 零 Node.js 运行时开销，零盲目等待（`npx -y @bizbox/kite-mcp`）。
- **快于 Rust 与 Node.js 技术栈**：在 15 个真实 GitHub 页面上端到端比 BrowserOS neo (Rust) 快 **3.99×**（页面读取快 **37.30×**，中位耗时 **45 ms** vs **1,642 ms**），由 Go 端快照缓存与批量 `EvalBatch` 驱动。
- **内置反检测与 `--human-input`**：默认关闭 `Runtime` 域（避免 `Runtime.enable` 泄露），对齐 UA-CH 与 `navigator.platform`，代理 WebRTC 防泄露策略，Fail-Closed 的 `kite-profile.json` 及三次缓动拟人鼠标轨迹。
- **零猜测 DOM 稳定等待与 61 个 MCP 工具**：通过页面内 Mutation 计数器感知 DOM 静止，配合单次调用 `act`、分页 `read`/`snapshot`、Shadow DOM/iframe 引用及严格 `os.Root` 路径沙箱。

![Kite (Go) vs BrowserOS neo (Rust) — 真实 MCP 基准测试](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *即将推出*
`box-*` 生态系统的配套控制层。仓库已初始化，详细信息与发布版本即将推出。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — 原生多角色 TTS 引擎（*即将推出*）
独立的纯原生 TTS 引擎，**零第三方模型适配器**，生产环境无需 PyTorch/Triton，基于统一的 **`BizVoice AR-CALM-Vocos`** GGUF v3 核心架构（`Lite` ~114M 与 `Pro` ~400M–500M）。
- **全硬件覆盖**：从 **2 GB 内存办公 CPU**（无 VNNI 的 `AVX2`）和 **Pascal GPU（`GTX 1080 Ti`）**到现代 GPU 均可流畅运行，提供 C++17/`ggml` 工作进程及 HTTP + WebSocket 流式服务。
- **越南语优先与广播级音质**：专为越南语六声调、英越混读及多角色对话优化（`stereo_split`，`-1.0 dBTP` 真峰值限幅器确保零削波）。
- **天生商用合规**：Fail-Closed 的 `bundle_manifest.json` 校验与 13 项硬性护栏，仅允许 Apache 2.0 / MIT / CC0 资产。

> 🎬 **5 分钟多角色语音演示视频 (9:16)：** [观看 `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4)（[直接下载](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio` — 动画与影视制作工作台（*即将推出*）
基于 **React 19、Vite 8、TypeScript 与 Tailwind CSS v4** 构建的一站式制作管理工作区（`@bizbox/creator-studio`）。
- **完整制作管线**：采用 VSA 垂直切片架构，覆盖创意简报、剧本、角色、世界观、情绪板、分镜、资产、时间轴、渲染任务、审核与发布。
- **设计系统与 AI 集成**：由 `@bizbox/design-system`（8 套预设 × 2 种模式通过 WCAG AA 对比度审计）、`@tanstack/react-router` 驱动，并通过 `creator-svc` 接入后端 AI 助手。

### `meta-engine` — 无头动态 Schema 与数据引擎（*即将推出*）
基于 **Go、PostgreSQL 与 React** 构建的独立元数据与动态数据平台。
- **可插拔数据源与 `metasync`**：直连现有 PostgreSQL 数据库而无需改写旧表结构，即时生成 REST API 与 OpenAPI 3.1 文档。
- **安全 Schema 版本管理**：支持 `Draft → Diff → Safe Migration Preview → Publish → Rollback` 全流程，配备双重认证、字段/行级 RBAC 与事务型 Outbox Webhook。

---

## 更多开源项目与工具

- **[`store`](https://github.com/bizbox-asia/store)** — Go 多数据库 SQL 抽象层（PostgreSQL、MySQL、SQL Server、BadgerKV），提供泛型仓储模式。
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)** — 面向 Plane REST API 的高性能单二进制 Go MCP 服务器。
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)** — 基于 Go 开发的高速跨平台磁盘空间分析器与交互式终端文件浏览器（macOS 下通过 `getdirentries64` 可达 **372k ops/sec**）。

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz — BizBox Agent 吉祥物" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
