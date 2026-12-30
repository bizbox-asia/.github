<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Developer tools, agent networking, device and browser automation, native speech synthesis, and production software from <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <b>English</b> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Core Projects

| Project | Domain | Stack | Summary |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh · MCP | Connect AI coding agents across your machines into one shared network without open ports or a VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · MCP | Control and mirror Android devices from Rust and AI agents, up to **823× faster** than standard `adb`, with full UTF-8 input. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · CDP · MCP | Fast Go browser automation core and 61-tool MCP server for AI agents, **3.99× faster** end-to-end with anti-detection built in. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Coming Soon* | Companion control layer for the `box-*` device automation tools. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Coming Soon* · Rust · C++17 · WebGPU | Compact (**92.1 MB**) offline and server TTS engine for natural 6-tone Vietnamese and multi-speaker dialogue. |
| **`creator-studio`** | Production Studio | *Coming Soon* · React · TypeScript | Production workspace for film and animation teams, from script and storyboard to render and publishing. |
| **`meta-engine`** | Dynamic Data & Schema | *Coming Soon* · Go · PostgreSQL · React | Headless data and API engine that connects to existing PostgreSQL databases to generate REST APIs and access rules. |

---

## Projects Overview

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
Connects AI coding agents running across your laptops, desktops, and servers into one shared network.
- **Works with your tools**: Supports OpenCode, Antigravity, Claude Code, Codex, Gemini, and standard MCP clients through one endpoint.
- **Runs anywhere**: Connects machines directly without port forwarding or a VPN, with permission controls and audit logs.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
An Android automation client, CLI, **30-tool MCP server**, and `box-mirror` screen mirror written in Rust.
- **Fast capture**: Takes 720p screenshots in 1.51 ms and UI snapshots in 3.82 ms over USB (up to **823× faster** than standard `adb`).
- **Reliable control**: Reads on-screen elements, taps or swipes by target, and types Vietnamese text and emoji directly.

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
A single Go binary that drives Chromium directly for scripts and AI agents (`npx -y @bizbox/kite-mcp`).
- **High speed**: Finishes end-to-end tasks **3.99× faster** (**37.30× faster** page reads) than BrowserOS neo.
- **Built for real sites**: Includes anti-detection, natural mouse and keyboard input, smart page-load waiting, and 61 MCP tools.

![Kite (Go) vs BrowserOS neo (Rust) Benchmark](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Coming Soon*)
Companion control layer for the `box-*` automation tools. Details and releases will be published soon.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Coming Soon*)
A compact (**92.1 MB**) text-to-speech engine built in Rust and C++17 with no Python or PyTorch required in production ([voice.bizbox.asia](https://voice.bizbox.asia)).
- **Natural Vietnamese and dialogue**: Supports 6-tone Vietnamese, English-Vietnamese mixing, and multi-speaker scripts with audio and subtitle export.
- **Runs on everyday hardware**: Loads in **0.45 s** on CPU, hits **11.5x real-time** on GTX 1080 Ti, and runs locally in browsers via WebGPU and WebAssembly.
- **Ready for apps and agents**: Includes an OpenAI-compatible REST API, real-time WebSocket streaming, and an MCP server using commercially safe open assets.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

> **5-Minute Multi-Speaker Voice Demo (9:16):** [Watch `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Direct Raw](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Film & Animation Production Studio (*Coming Soon*)
A unified workspace for animation and film production teams to manage briefs, scripts, characters, storyboards, timelines, render jobs, reviews, and publishing.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Coming Soon*)
Connects directly to existing PostgreSQL databases without rewriting tables to generate REST APIs, OpenAPI docs, safe schema migrations, and role-based access control.

---

## More Open Source & Tools

- **[`store`](https://github.com/bizbox-asia/store)**: Unified Go database layer for PostgreSQL, MySQL, SQL Server, and BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Single-binary Go MCP server for managing Plane workspaces and issues.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Fast cross-platform disk usage analyzer and terminal file explorer in Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, the BizBox Agent mascot" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
