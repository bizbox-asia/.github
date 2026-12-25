<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Modulare Infrastruktur, Agent-Meshes, Geräte- & Browserautomatisierung, native Sprachsynthese und Produktionsstudios von <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <b>Deutsch</b> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Kernprojekte

| Projekt | Bereich | Stack | Überblick |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Einzelne Rust-Binary, die alle Maschinen Ihrer AI-Coding-Agenten zu einem benannten A2A-Mesh verbindet — ohne offene Ports oder VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Reiner Rust-ADB-Client & Screen-Mirror (`box-mirror`), bis zu **823× schneller** mit UI-Baum und direktem UTF-8. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Hochperformanter Go-Browser-Automatisierungs-Core & 61-Tool-MCP-Server über direktes CDP — **3,99× schneller** End-to-End (**37,30×** beim Lesen), mit Anti-Detect & `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Demnächst* | Begleitende Steuerungsschicht für das `box-*`-Automatisierungsökosystem. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Demnächst* · C++17/ggml · GGUF v3 | Unabhängige native Multi-Speaker-TTS-Engine (keine Drittanbieter-Adapter), optimiert für 6-Ton-Vietnamesisch. |
| **`creator-studio`** | Production Studio | *Demnächst* · React 19 · TypeScript | Animations- & Filmproduktions-Plattform — Charaktere, Welten, Skripte, Storyboards, Timelines, Jobs und Publishing. |
| **`meta-engine`** | Dynamic Data & Schema | *Demnächst* · Go · PostgreSQL · React | Headless Dynamic Schema & Data Engine mit Live-DB-Sync (`metasync`), OpenAPI 3.1, sicheren Migrationen und RBAC. |

---

## Projektübersicht

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents Mesh
Einzelne Rust-Binary, die alle Maschinen Ihrer AI-Coding-Agenten zu einem benannten A2A-Mesh verbindet — ohne offene Ports oder VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — Pure-Rust ADB & Device Automation
Reiner Rust-ADB-Client & Screen-Mirror (`box-mirror`), bis zu **823× schneller** mit UI-Baum und direktem UTF-8.

![box-adb](../assets/box-adb-pr-1-benchmark_de.png)

### [`kite`](https://github.com/bizbox-asia/kite) — Go Browser Automation & 61-Tool MCP Server
Statisches Go-Binary, das über **WebSocket oder Pipe CDP** direkt mit Chromium spricht — ohne Node.js und ohne blinde Sleeps: **3,99× schneller** End-to-End (**37,30×** beim Seitenlesen), inklusive Anti-Detect, `--human-input`, adaptivem DOM-Settle und 61 MCP-Tools.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Demnächst*
Begleitende Steuerungsschicht für das `box-*`-Automatisierungsökosystem.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — Native Multi-Speaker TTS Engine (*Demnächst*)
Unabhängige native Multi-Speaker-TTS-Engine (keine Drittanbieter-Adapter), optimiert für 6-Ton-Vietnamesisch.

🎬 **5-Minuten Multi-Speaker Sprachdemo (9:16):** [`bizvoice-demo-5min.mp4` ansehen](../assets/bizvoice-demo-5min.mp4) ([Direktlink](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — Animation & Film Production Studio (*Demnächst*)
Animations- & Filmproduktions-Plattform — Charaktere, Welten, Skripte, Storyboards, Timelines, Jobs und Publishing.

### `meta-engine` — Headless Dynamic Schema & Data Engine (*Demnächst*)
Headless Dynamic Schema & Data Engine mit Live-DB-Sync (`metasync`), OpenAPI 3.1, sicheren Migrationen und RBAC.

---

## Weitere Open-Source-Tools

- **[`store`](https://github.com/bizbox-asia/store)** — Multi-provider SQL abstraction layer for Go (PostgreSQL, MySQL, SQL Server, BadgerKV).
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)** — Fast, single-binary Go MCP server for the Plane REST API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)** — Scanning utility in the `bizbox-asia` toolbox.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz — BizBox Agent Mascot" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
