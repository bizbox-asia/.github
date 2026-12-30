<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  来自 <a href="https://bizbox.asia">bizbox.asia</a> 的基础设施工具、Agent 网格、设备与浏览器自动化、原生语音合成与影视制作平台。
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <b>简体中文</b> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 核心项目

| 项目 | 领域 | 技术栈 | 简介 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent 网格 | Rust · Iroh QUIC · MCP | 单一 Rust 二进制文件，将运行 AI 编程助手的机器连接为命名 A2A 网格，无需开放端口或 VPN。 |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | 设备自动化 | Rust · ADB · 30 MCP Tools | 纯 Rust ADB 客户端与投屏工具（`box-mirror`），最高提速 **823×**，支持结构化 UI 树与 UTF-8 直接输入。 |
| **[`kite`](https://github.com/bizbox-asia/kite)** | 浏览器自动化 | Go · Direct CDP · 61 MCP Tools | 基于直连 CDP 的 Go 浏览器自动化核心与 61 工具 MCP 服务器，端到端快 **3.99×**（页面读取快 **37.30×**），内置反检测与 `--human-input`。 |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 控制层 | *即将推出* | `box-*` 自动化工具的配套控制组件。 |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 原生语音 / TTS | *即将推出* · Rust · C++17 · GGUF v3 | 纯 Rust 与 C++17 原生 TTS 引擎（`v0.3.3`，**92.1 MB** GGUF v3），支持越南语六声调、多角色对话、WebGPU/WASM 与 GTX 1080 Ti `sm_61`。 |
| **`creator-studio`** | 制作工作台 | *即将推出* · React 19 · TypeScript | 动画与影视制作管理平台：剧本、角色、世界观、分镜、时间轴、渲染任务、审核与发布。 |
| **`meta-engine`** | 动态数据与 Schema | *即将推出* · Go · PostgreSQL · React | 无头动态 Schema 与数据引擎，支持现有库实时同步（`metasync`）、OpenAPI 3.1 生成、分阶段迁移与字段/行级 RBAC。 |

---

## 项目详情

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents 网格
将笔记本、台式机和服务器上的 AI 编程助手连接为一个统一的命名对等网络。
- **支持客户端**：OpenCode、Antigravity、Claude Code、Codex、Gemini 以及通用 stdio MCP 客户端共享同一 A2A 端点。
- **对等网络**：基于支持 NAT 穿透的 Iroh P2P QUIC，兼容局域网、SSH 隧道、Tailscale、WireGuard/Headscale 与 Cloudflare Tunnel。
- **访问控制与审计**：每节点独立 Bearer Token、加盐调用方身份标识、权限模式（`plan`、`safe-auto`、`yolo`）与 `0600` 结构化审计日志。

### [`box-adb`](https://github.com/bizbox-asia/box-adb): 纯 Rust ADB 与设备自动化
用 Rust 重写的 ADB 工具链，提供 Rust crate、CLI、**30 个 MCP 工具服务器**与 `box-mirror` 屏幕镜像。
- **实测延迟**：USB 下 720p 缓存截图 1.51 ms，UI 树快照 3.82 ms（最高比原生 `adb` 快 **823×**）。
- **面向 Agent 设计**：结构化 UI 树快照、按节点点击与滑动，以及 UTF-8 直接输入（完整保留越南语变音符号与 Emoji）。

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go 浏览器自动化与 61 工具 MCP 服务器
单一静态 Go 二进制文件，通过 **WebSocket 或 Pipe CDP** 直接与 Chromium 通信，无需 Node.js 运行时或固定 `sleep`（`npx -y @bizbox/kite-mcp`）。
- **实测吞吐**：在 15 个真实 GitHub 页面上端到端比 BrowserOS neo (Rust) 快 **3.99×**（页面读取快 **37.30×**，中位耗时 **45 ms** vs **1,642 ms**），依靠 Go 端快照缓存与批量 `EvalBatch`。
- **指纹隔离与拟人输入**：默认关闭 `Runtime` 域（避免 `Runtime.enable` 泄露），对齐 UA-CH 与 `navigator.platform`，阻止代理 WebRTC 泄露，Fail-Closed 的 `kite-profile.json` 及三次缓动鼠标轨迹。
- **基于 Mutation 的 DOM 等待与 61 个 MCP 工具**：通过页内 Mutation 计数器判定页面稳定，配合单次调用 `act`、分页 `read`/`snapshot`、Shadow DOM/iframe 引用及 `os.Root` 路径隔离。

![Kite (Go) vs BrowserOS neo (Rust) 真实 MCP 基准测试](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*即将推出*)
`box-*` 生态系统的配套控制层。仓库已初始化，详细信息与发布版本将在此更新。

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): 原生多角色 TTS 引擎 (*即将推出*, `v0.3.3`)
纯 Rust 与 C++17/`ggml` TTS 引擎（`Formula C-Flow v2`），不使用第三方模型适配器，生产环境不依赖 PyTorch 或 Triton（[voice.bizbox.asia](https://voice.bizbox.asia)）。
- **紧凑 GGUF v3 与实测性能**：单一 **92.1 MB** GGUF v3 权重包（`50` 个越南语说话人、`I2_S` 1.58-bit + `Q4_K_M` 主干、FP32 Stateful 320 ms Vocos 24 kHz 解码器，重建误差 `0.00000000`）。CPU 冷加载仅 **0.45 s**（对比 ZipVoice-Dialog 6.87 s、Dia2-1B 8.21 s、OmniVoice 13.37 s），在 NVIDIA GTX 1080 Ti（`sm_61` FP32 / `__dp4a` MMQ）上达到 **0.087 RTF**（**11.5x** 实时速度），AVX2 `I2_S` 内核比标量版本快最高 **6.00×**。
- **Rust 工作区与浏览器运行时**：包含 `bizvoice-rs`（GGUF 加载器、越南语文本规范化、FFI）、`bizvoice-server`（Axum HTTP + 支持 barge-in 取消的 WebSocket `/v1/tts/stream` + OpenAI 兼容接口 + Prometheus `/metrics`）、`bizvoice-mcp`（`normalize_vietnamese`、`synthesize_speech`）以及 `bizvoice-wasm`（WASM SIMD128 + WebGPU 自动调优预设）。
- **越南语六声调、广播级 DSP 与许可校验**：支持英越混读、`stereo_split` 多角色对话（WAV、SRT/VTT、timeline JSON）、`-1.0 dBTP` 真峰值限幅器（`0` 削波），并通过 `bundle_manifest.json` SHA-256 校验确保仅使用 Apache 2.0、MIT 与 CC0 资产。

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

> **5 分钟多角色语音演示 (9:16)：** [观看 `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4)（[直接下载](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4)）

### `creator-studio`: 动画与影视制作工作台 (*即将推出*)
基于 **React 19、Vite 8、TypeScript 与 Tailwind CSS v4** 构建的制作管理工作区（`@bizbox/creator-studio`）。
- **制作模块**：采用 VSA 垂直切片架构，覆盖创意简报、剧本、角色、世界观、情绪板、分镜、资产、时间轴、渲染任务、审核与发布。
- **设计系统与助手**：基于 `@bizbox/design-system`（8 套预设与 2 种模式通过 WCAG AA 对比度检查）、`@tanstack/react-router` 及 `creator-svc`。

### `meta-engine`: 无头动态 Schema 与数据引擎 (*即将推出*)
基于 **Go、PostgreSQL 与 React** 构建的元数据与动态数据平台。
- **可插拔数据源与 `metasync`**：直连现有 PostgreSQL 数据库而无需改写旧表结构，自动生成 REST API 与 OpenAPI 3.1 文档。
- **分阶段 Schema 版本管理**：`Draft -> Diff -> Safe Migration Preview -> Publish -> Rollback` 流程，配备双重认证、字段/行级 RBAC 与事务型 Outbox Webhook。

---

## 更多开源项目与工具

- **[`store`](https://github.com/bizbox-asia/store)**：Go 多数据库 SQL 抽象层（PostgreSQL、MySQL、SQL Server、BadgerKV），采用泛型仓储模式。
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**：面向 Plane REST API 的单二进制 Go MCP 服务器。
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**：基于 Go 开发的跨平台磁盘空间分析器与终端文件浏览器（macOS 下通过 `getdirentries64` 可达 **372k ops/sec**）。

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz，BizBox Agent 吉祥物" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
