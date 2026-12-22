<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Modular infrastructure, agent meshes, device automation, native speech, and animation/film production studios from <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <b>English</b> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a>
</p>

---

## Core Projects

| Project | Domain | Stack | Summary |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Single binary turning every machine running your AI coding agents into one named A2A mesh — no open ports, no VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Pure-Rust ADB client & screen mirror (`box-mirror`), up to **823× faster** with structured UI trees and direct UTF-8 input. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Coming Soon* | Upcoming control companion in the `box-*` automation ecosystem. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Coming Soon* · C++17/ggml · GGUF v3 | Independent native multi-speaker TTS engine (zero third-party model adapters), optimized for 6-tone Vietnamese and dialogue. |
| **`creator-studio`** | Production Studio | *Coming Soon* · React 19 · TypeScript | Animation & film production management — characters, worlds, scripts, storyboards, timelines, jobs, reviews, and publishing. |
| **`meta-engine`** | Dynamic Data & Schema | *Coming Soon* · Go · PostgreSQL · React | Headless dynamic schema & data engine with live DB sync (`metasync`), instant OpenAPI 3.1, safe migrations, and fine-grained RBAC. |

---

## Projects Overview

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents Mesh
Connect every AI coding agent you run across laptops, desktops, and servers into one named mesh.
- **One protocol, many backends**: OpenCode, Antigravity, Claude Code, Codex, Gemini, and generic stdio MCP clients behind a unified A2A endpoint.
- **Zero-config P2P networking**: Powered by Iroh P2P QUIC with NAT traversal (plus LAN, SSH tunnels, Tailscale, WireGuard/Headscale, and Cloudflare Tunnel).
- **Security first**: Per-peer bearer tokens, salted caller identity, permission modes (`plan` / `safe-auto` / `yolo`), and `0600` structured audit logs.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — Pure-Rust ADB & Device Automation
ADB rewritten in Rust — shipping as a Rust library, host CLI, **30-tool MCP server**, and `box-mirror` screen mirror.
- **Up to 823× faster**: 1.51 ms cached 720p screenshots and 3.82 ms UI tree snapshots over USB.
- **Agent-native**: Structured UI tree snapshotting, node-targeted taps/swipes, and direct UTF-8 text injection (Vietnamese diacritics & emoji without keyboard mangling).

![box-adb — We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Coming Soon*
Companion control layer for the `box-*` ecosystem. Repository initialized — details and releases coming soon.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — Native Multi-Speaker TTS Engine (*Coming Soon*)
An independent, pure-native TTS engine with **zero third-party model adapters** and no PyTorch/Triton in production, built on a unified **`BizVoice AR-CALM-Vocos`** GGUF v3 architecture (`Lite` ~114M & `Pro` ~400M–500M).
- **Universal hardware reach**: Runs from **2 GB RAM office CPUs** (`AVX2` without VNNI) and **Pascal GPUs (`GTX 1080 Ti`)** to modern GPUs via C++17/`ggml` workers and HTTP + WebSocket streaming.
- **Vietnamese-first & broadcast-safe**: Tuned for 6-tone Vietnamese, EN-VI code-switching, and multi-speaker dialogue (`stereo_split`, `-1.0 dBTP` true-peak limiter with 0 clipping).
- **Commercial-safe by construction**: Fail-closed `bundle_manifest.json` verification and 13 hard guardrails enforcing Apache 2.0 / MIT / CC0 assets only.

> 🎬 **5-Minute Multi-Speaker Voice Demo (9:16):** [Watch `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Direct Raw](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — Animation & Film Production Studio (*Coming Soon*)
End-to-end production management workspace (`@bizbox/creator-studio`) built with **React 19, Vite 8, TypeScript, and Tailwind CSS v4**.
- **Full production pipeline**: Vertical-slice modules for briefs, scripts, characters, worlds, moodboards, storyboards, assets, timelines, render jobs, reviews, and publishing.
- **Design & AI ready**: Powered by `@bizbox/design-system` (WCAG AA audited across 8 presets × 2 modes), `@tanstack/react-router`, and backend AI assistant integration (`creator-svc`).

### `meta-engine` — Headless Dynamic Schema & Data Engine (*Coming Soon*)
Independent metadata and dynamic data platform built with **Go, PostgreSQL, and React**.
- **Pluggable DataSource & `metasync`**: Connect directly to existing PostgreSQL databases without forcing schema rewrites, and auto-generate REST + OpenAPI 3.1 endpoints.
- **Safe Schema Versioning**: `Draft → Diff → Safe Migration Preview → Publish → Rollback`, plus dual auth, field/row-level RBAC, and transactional outbox webhooks.

---

## More Open Source & Tools

- **[`store`](https://github.com/bizbox-asia/store)** — Multi-provider SQL abstraction layer for Go (PostgreSQL, MySQL, SQL Server, BadgerKV) with a generic repository pattern.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)** — Fast, single-binary Go MCP server for the Plane REST API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)** — High-speed, cross-platform disk usage analyzer and interactive terminal file explorer written in Go (up to **372k ops/sec** on macOS via `getdirentries64`).

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz — BizBox Agent Mascot" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built with precision in ASEAN
</p>
