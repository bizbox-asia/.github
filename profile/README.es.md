<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Infraestructura modular, mallas de agentes, automatización de dispositivos y navegadores, voz nativa y estudios de producción de <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <b>Español</b> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Proyectos principales

| Proyecto | Dominio | Stack | Resumen |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Binario único en Rust que conecta tus máquinas con agentes AI en una malla A2A con nombre — sin puertos abiertos ni VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Cliente ADB y espejo (`box-mirror`) en Rust puro, hasta **823× más rápido**, con árbol UI estructurado y UTF-8 directo. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Núcleo de automatización de navegadores en Go y servidor MCP de 61 herramientas sobre CDP directo — **3,99× más rápido** de extremo a extremo (**37,30×** leyendo páginas), con anti-detect y `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Próximamente* | Capa de control complementaria para el ecosistema `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Próximamente* · C++17/ggml · GGUF v3 | Motor TTS nativo independiente (cero adaptadores de terceros), optimizado para vietnamita de 6 tonos y diálogos. |
| **`creator-studio`** | Production Studio | *Próximamente* · React 19 · TypeScript | Gestión de producción de animación y cine: personajes, mundos, guiones, storyboards, líneas de tiempo, renders y publicación. |
| **`meta-engine`** | Dynamic Data & Schema | *Próximamente* · Go · PostgreSQL · React | Motor headless de esquemas y datos dinámicos con sincronización (`metasync`), OpenAPI 3.1 instantáneo y RBAC granular. |

---

## Detalle de proyectos

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents Mesh
Binario único en Rust que conecta tus máquinas con agentes AI en una malla A2A con nombre — sin puertos abiertos ni VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — Pure-Rust ADB & Device Automation
Cliente ADB y espejo (`box-mirror`) en Rust puro, hasta **823× más rápido**, con árbol UI estructurado y UTF-8 directo.

![box-adb](../assets/box-adb-pr-1-benchmark_es.png)

### [`kite`](https://github.com/bizbox-asia/kite) — Go Browser Automation & 61-Tool MCP Server
Binario estático único en Go que habla **WebSocket o Pipe CDP** directamente con Chromium sin Node.js ni esperas ciegas — **3,99× más rápido** de extremo a extremo (**37,30×** al leer páginas), con anti-detect integrado, `--human-input`, espera DOM adaptativa y 61 herramientas MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Próximamente*
Capa de control complementaria para el ecosistema `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — Native Multi-Speaker TTS Engine (*Próximamente*)
Motor TTS nativo independiente (cero adaptadores de terceros), optimizado para vietnamita de 6 tonos y diálogos.

🎬 **Demo de voz multi-locutor de 5 min (9:16):** [Ver `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Descarga directa](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — Animation & Film Production Studio (*Próximamente*)
Gestión de producción de animación y cine: personajes, mundos, guiones, storyboards, líneas de tiempo, renders y publicación.

### `meta-engine` — Headless Dynamic Schema & Data Engine (*Próximamente*)
Motor headless de esquemas y datos dinámicos con sincronización (`metasync`), OpenAPI 3.1 instantáneo y RBAC granular.

---

## Más herramientas y código abierto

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
