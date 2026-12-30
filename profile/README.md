<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Infrastructure tools, agent meshes, device and browser automation, native speech synthesis, and production studios from <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <b>English</b> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Core Projects

| Project | Domain | Stack | Summary |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Single binary linking machines running AI coding agents into one named A2A mesh without open ports or a VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Pure-Rust ADB client and `box-mirror` screen mirror, up to **823× faster**, with structured UI trees and direct UTF-8 input. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Go browser automation core and 61-tool MCP server over direct CDP, **3.99× faster** end-to-end (**37.30×** faster page read) with stealth and `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Coming Soon* | Companion control layer for the `box-*` automation tools. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Coming Soon* · Rust · C++17 · GGUF v3 | Pure Rust and C++17 native TTS engine (`v0.3.3`, **92.1 MB** GGUF v3) for 6-tone Vietnamese, multi-speaker dialogue, WebGPU/WASM, and GTX 1080 Ti `sm_61`. |
| **`creator-studio`** | Production Studio | *Coming Soon* · React 19 · TypeScript | Film and animation production workspace for scripts, characters, worlds, storyboards, timelines, render jobs, reviews, and publishing. |
| **`meta-engine`** | Dynamic Data & Schema | *Coming Soon* · Go · PostgreSQL · React | Headless schema and data engine with live DB sync (`metasync`), OpenAPI 3.1 generation, staged migrations, and field/row RBAC. |

---

## Projects Overview

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
Connect AI coding agents across laptops, desktops, and servers into one named peer-to-peer mesh.
- **Supported clients**: OpenCode, Antigravity, Claude Code, Codex, Gemini, and generic stdio MCP clients behind one A2A endpoint.
- **Peer-to-peer networking**: Built on Iroh QUIC with NAT traversal, with support for LAN, SSH tunnels, Tailscale, WireGuard/Headscale, and Cloudflare Tunnel.
- **Access control and audit**: Per-peer bearer tokens, salted caller identity, permission modes (`plan`, `safe-auto`, `yolo`), and `0600` structured audit logs.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
ADB rewritten in Rust, shipping as a Rust crate, CLI, **30-tool MCP server**, and `box-mirror` screen mirror.
- **Measured latency**: 1.51 ms cached 720p screenshots and 3.82 ms UI tree snapshots over USB (up to **823× faster** than baseline `adb`).
- **Built for agents**: Structured UI tree snapshots, node-targeted taps and swipes, and direct UTF-8 text input for Vietnamese diacritics and emoji.

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
Static Go binary talking **WebSocket or Pipe CDP** directly to Chromium with no Node.js runtime and no fixed sleeps (`npx -y @bizbox/kite-mcp`).
- **Measured throughput**: **3.99× faster** end-to-end (**37.30× faster** page read at **45 ms** median vs **1,642 ms**) against BrowserOS neo (Rust) across 15 live GitHub repos using Go snapshot caching and batched `EvalBatch`.
- **Fingerprint isolation and human input**: `Runtime` domain off by default (no `Runtime.enable` leak), coherent UA-CH and `navigator.platform`, WebRTC proxy leak protection, fail-closed `kite-profile.json`, and cubic-eased mouse paths.
- **Mutation-based DOM settle and 61 MCP tools**: Tracks in-page mutation counters instead of blind sleeps, paired with single-call `act`, paginated `read` and `snapshot`, Shadow DOM and iframe refs, and `os.Root` path confinement.

![Kite (Go) vs BrowserOS neo (Rust) Real-World MCP Benchmark](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Coming Soon*)
Companion control layer for the `box-*` ecosystem. Repository initialized; details and releases will be published here.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Coming Soon*, `v0.3.3`)
Pure Rust and C++17/`ggml` TTS engine (`Formula C-Flow v2`) with no third-party model adapters and no PyTorch or Triton in production ([voice.bizbox.asia](https://voice.bizbox.asia)).
- **Compact GGUF v3 and measured speed**: Single **92.1 MB** GGUF v3 bundle (`50` Vietnamese speakers, `I2_S` 1.58-bit + `Q4_K_M` backbone, FP32 Stateful 320 ms Vocos 24 kHz decoder with `0.00000000` reconstruction error). Loads in **0.45 s** on CPU (vs 6.87 s ZipVoice-Dialog, 8.21 s Dia2-1B, 13.37 s OmniVoice) and runs at **0.087 RTF** (**11.5x** real-time) on NVIDIA GTX 1080 Ti (`sm_61` FP32 / `__dp4a` MMQ) with AVX2 `I2_S` kernels up to **6.00×** faster than scalar.
- **Rust workspace and browser runtime**: Ships `bizvoice-rs` (GGUF loader, Vietnamese normalizer, FFI), `bizvoice-server` (Axum HTTP + WebSocket `/v1/tts/stream` with barge-in cancel + OpenAI-compatible endpoints + Prometheus `/metrics`), `bizvoice-mcp` (`normalize_vietnamese`, `synthesize_speech`), and `bizvoice-wasm` (WASM SIMD128 + WebGPU with auto-tuned presets).
- **6-tone Vietnamese, broadcast DSP, and licensing**: Built-in EN-VI code-switching, `stereo_split` multi-speaker dialogue (`WAV`, `SRT`, `VTT`, timeline JSON), `-1.0 dBTP` lookahead true-peak limiter (`0` clipping), and `bundle_manifest.json` SHA-256 verification enforcing Apache 2.0, MIT, and CC0 assets.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

> **5-Minute Multi-Speaker Voice Demo (9:16):** [Watch `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Direct Raw](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Film & Animation Production Studio (*Coming Soon*)
Production management workspace (`@bizbox/creator-studio`) built with **React 19, Vite 8, TypeScript, and Tailwind CSS v4**.
- **Production modules**: Vertical-slice modules for briefs, scripts, characters, worlds, moodboards, storyboards, assets, timelines, render jobs, reviews, and publishing.
- **Design system and assistant**: Built on `@bizbox/design-system` (WCAG AA checked across 8 presets and 2 modes), `@tanstack/react-router`, and `creator-svc`.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Coming Soon*)
Metadata and dynamic data platform built with **Go, PostgreSQL, and React**.
- **Pluggable DataSource and `metasync`**: Connects to existing PostgreSQL databases without schema rewrites and generates REST endpoints with OpenAPI 3.1.
- **Staged schema versioning**: `Draft -> Diff -> Safe Migration Preview -> Publish -> Rollback`, dual auth, field and row-level RBAC, and transactional outbox webhooks.

---

## More Open Source & Tools

- **[`store`](https://github.com/bizbox-asia/store)**: Multi-provider SQL abstraction layer for Go (PostgreSQL, MySQL, SQL Server, BadgerKV) using a generic repository pattern.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Single-binary Go MCP server for the Plane REST API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Cross-platform disk usage analyzer and terminal file explorer written in Go (up to **372k ops/sec** on macOS via `getdirentries64`).

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, the BizBox Agent mascot" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
