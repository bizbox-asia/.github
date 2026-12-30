<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Infrastruktur-Tools, Agent-Meshes, Geräte- & Browserautomatisierung, native Sprachsynthese und Produktionsstudios von <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <b>Deutsch</b> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Kernprojekte

| Projekt | Bereich | Stack | Überblick |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Einzelne Rust-Binary, die Maschinen mit AI-Coding-Agenten zu einem benannten A2A-Mesh verbindet, ohne offene Ports oder VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Reiner Rust-ADB-Client & Screen-Mirror (`box-mirror`), bis zu **823× schneller** mit UI-Baum und direktem UTF-8. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Go-Browser-Automatisierungs-Core & 61-Tool-MCP-Server über direktes CDP, **3,99× schneller** End-to-End (**37,30×** beim Lesen), mit Anti-Detect & `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Demnächst* | Begleitende Steuerungsschicht für die `box-*`-Tools. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Demnächst* · Rust · C++17 · GGUF v3 | Native TTS-Engine in Rust & C++17 (`v0.3.3`, **92.1 MB** GGUF v3) für 6-Ton-Vietnamesisch, Dialoge, WebGPU/WASM und GTX 1080 Ti `sm_61`. |
| **`creator-studio`** | Production Studio | *Demnächst* · React 19 · TypeScript | Animations- & Filmproduktions-Plattform: Skripte, Charaktere, Welten, Storyboards, Timelines, Jobs und Publishing. |
| **`meta-engine`** | Dynamic Data & Schema | *Demnächst* · Go · PostgreSQL · React | Headless Dynamic Schema & Data Engine mit Live-DB-Sync (`metasync`), OpenAPI 3.1, sicheren Migrationen und RBAC. |

---

## Projektübersicht

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
Einzelne Rust-Binary, die Maschinen mit AI-Coding-Agenten zu einem benannten A2A-Mesh verbindet, ohne offene Ports oder VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
Reiner Rust-ADB-Client & Screen-Mirror (`box-mirror`), bis zu **823× schneller** mit UI-Baum und direktem UTF-8.

![box-adb](../assets/box-adb-pr-1-benchmark_de.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
Statisches Go-Binary, das über **WebSocket oder Pipe CDP** direkt mit Chromium spricht (ohne Node.js und ohne feste Sleeps): **3,99× schneller** End-to-End (**37,30×** beim Seitenlesen), inklusive Anti-Detect, `--human-input`, mutationsbasiertem DOM-Settle und 61 MCP-Tools.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Demnächst*)
Begleitende Steuerungsschicht für das `box-*`-Automatisierungsökosystem.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Demnächst*, `v0.3.3`)
Native TTS-Engine in Rust und C++17/`ggml` (`Formula C-Flow v2`) ohne Drittanbieter-Adapter und ohne PyTorch oder Triton in Produktion ([voice.bizbox.asia](https://voice.bizbox.asia)). Bündelt 50 Stimmen in einer **92.1 MB** GGUF-v3-Datei mit FP32 Stateful 320 ms Vocos 24 kHz Decoder (`0.00000000` Fehler), lädt auf CPU in **0.45 s**, erreicht **0.087 RTF** (**11.5x** Echtzeit) auf GTX 1080 Ti (`sm_61`) und AVX2 `I2_S`-Kernels bis zu **6.00×** schneller. Enthält `bizvoice-rs`, `bizvoice-server` (Axum HTTP + WS `/v1/tts/stream` mit Barge-in-Abbruch), `bizvoice-mcp` und `bizvoice-wasm` (WASM SIMD128 + WebGPU), `-1.0 dBTP` Limiter (0 Clipping) und SHA-256-Prüfung via `bundle_manifest.json`.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**5-Minuten Multi-Speaker Sprachdemo (9:16):** [`bizvoice-demo-5min.mp4` ansehen](../assets/bizvoice-demo-5min.mp4) ([Direktlink](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Animation & Film Production Studio (*Demnächst*)
Animations- & Filmproduktions-Plattform: Skripte, Charaktere, Welten, Storyboards, Timelines, Jobs und Publishing.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Demnächst*)
Headless Dynamic Schema & Data Engine mit Live-DB-Sync (`metasync`), OpenAPI 3.1, sicheren Migrationen und RBAC.

---

## Weitere Open-Source-Tools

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
