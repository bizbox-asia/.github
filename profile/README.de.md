<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Entwickler-Tools, Agent-Netzwerke, Geräte- & Browserautomatisierung, Sprachsynthese und Produktionsstudios von <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <b>Deutsch</b> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Kernprojekte

| Projekt | Bereich | Stack | Überblick |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent-Netzwerk | Rust · Iroh · MCP | Verbindet AI-Coding-Agenten auf Ihren Rechnern zu einem gemeinsamen Netzwerk, ohne offene Ports oder VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Geräteautomatisierung | Rust · ADB · MCP | Steuert und spiegelt Android-Geräte aus Rust und AI-Agenten, bis zu **823× schneller** als `adb`, mit direkter UTF-8-Eingabe. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browserautomatisierung | Go · CDP · MCP | Go-Browser-Automatisierung und 61-Tool-MCP-Server für AI-Agenten, **3,99× schneller** mit integriertem Anti-Detect. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Steuerungsschicht | *Demnächst* | Begleitende Steuerungsschicht für die `box-*`-Tools. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Sprache / TTS | *Demnächst* · Rust · C++17 · WebGPU | Kompakte (**92.1 MB**) Offline- und Server-TTS-Engine für natürliches 6-Ton-Vietnamesisch und Dialoge. |
| **`creator-studio`** | Produktionsstudio | *Demnächst* · React · TypeScript | Produktions-Workspace für Film- und Animationsteams, vom Skript und Storyboard bis zum Rendering und Publishing. |
| **`meta-engine`** | Daten & Schemas | *Demnächst* · Go · PostgreSQL · React | Verbindet sich mit vorhandenen PostgreSQL-Datenbanken und generiert REST-APIs, Doku und Zugriffsregeln. |

---

## Projektübersicht

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents-Netzwerk
Verbindet AI-Coding-Agenten auf Laptops, Desktops und Servern in einem gemeinsamen Netzwerk. Unterstützt OpenCode, Antigravity, Claude Code, Codex, Gemini und Standard-MCP-Clients ohne Portweiterleitung oder VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB & Android-Automatisierung in Rust
Bietet eine Rust-Bibliothek, CLI, einen **30-Tool-MCP-Server** und das Screen-Mirroring `box-mirror`. Erfasst 720p-Screenshots in 1.51 ms und UI-Bäume in 3.82 ms (bis zu **823× schneller**), mit gezielten Aktionen und direkter UTF-8-Eingabe.

![box-adb](../assets/box-adb-pr-1-benchmark_de.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browserautomatisierung & 61 MCP-Tools
Einzelnes Go-Binary zur direkten Steuerung von Chromium für Skripte und AI-Agenten (`npx -y @bizbox/kite-mcp`). Erledigt Aufgaben **3,99× schneller** (**37,30×** beim Seitenlesen) als BrowserOS neo, inklusive Anti-Detect, natürlicher Eingabe und 61 MCP-Tools.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Demnächst*)
Begleitende Steuerungsschicht für das `box-*`-Automatisierungsökosystem.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS-Engine (*Demnächst*)
Kompakte (**92.1 MB**) Text-to-Speech-Engine in Rust und C++17 ohne Python oder PyTorch in Produktion ([voice.bizbox.asia](https://voice.bizbox.asia)). Unterstützt 6-Ton-Vietnamesisch, Englisch-Vietnamesisch-Mix und Dialoge mit Audio- und Untertitelexport. Lädt auf der CPU in **0.45 s**, erreicht **11.5x** Echtzeit auf der GTX 1080 Ti, läuft über WebGPU/WebAssembly im Browser und bietet eine OpenAI-kompatible REST-API, WebSocket-Streaming und einen MCP-Server.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**5-Minuten Multi-Speaker Sprachdemo (9:16):** [`bizvoice-demo-5min.mp4` ansehen](../assets/bizvoice-demo-5min.mp4) ([Direktlink](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Film- & Animationsproduktionsstudio (*Demnächst*)
Einheitlicher Workspace zur Verwaltung von Skripten, Charakteren, Storyboards, Timelines, Render-Jobs, Reviews und Publishing.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Demnächst*)
Verbindet sich direkt mit bestehenden PostgreSQL-Datenbanken ohne Tabellenumschreibung und erzeugt REST-APIs, OpenAPI-Dokumentation, sichere Migrationen und rollenbasierte Zugriffskontrolle.

---

## Weitere Open-Source-Tools

- **[`store`](https://github.com/bizbox-asia/store)**: Einheitliche SQL-Schicht für Go mit Unterstützung für PostgreSQL, MySQL, SQL Server und BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Einzelnes Go-MCP-Binary zur Verwaltung von Plane-Projekten und Issues per API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Plattformübergreifender Speicherplatz-Analyzer und Terminal-Dateiexplorer in Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent Maskottchen" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
