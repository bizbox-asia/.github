<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Infraestrutura modular, malhas de agentes, automação de dispositivos e navegadores, voz nativa e estúdios de produção da <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <b>Português</b> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Projetos principais

| Projeto | Domínio | Stack | Resumo |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Binário único em Rust que une suas máquinas com agentes AI em uma malha A2A nomeada — sem portas abertas nem VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Cliente ADB e espelhamento (`box-mirror`) em Rust puro, até **823× mais rápido**, com árvore UI e UTF-8 direto. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Núcleo de automação de navegadores em Go e servidor MCP com 61 ferramentas sobre CDP direto — **3,99× mais rápido** ponta a ponta (**37,30×** na leitura), com anti-detect e `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Em breve* | Camada de controle complementar para o ecossistema `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Em breve* · C++17/ggml · GGUF v3 | Motor TTS nativo independente (zero adaptadores de terceiros), otimizado para vietnamita de 6 tons e diálogos. |
| **`creator-studio`** | Production Studio | *Em breve* · React 19 · TypeScript | Gestão de produção de animação e cinema: personagens, mundos, roteiros, storyboards, timelines, renders e publicação. |
| **`meta-engine`** | Dynamic Data & Schema | *Em breve* · Go · PostgreSQL · React | Motor headless de schemas e dados dinâmicos com `metasync`, OpenAPI 3.1 instantâneo, migrações seguras e RBAC. |

---

## Visão detalhada

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents Mesh
Binário único em Rust que une suas máquinas com agentes AI em uma malha A2A nomeada — sem portas abertas nem VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — Pure-Rust ADB & Device Automation
Cliente ADB e espelhamento (`box-mirror`) em Rust puro, até **823× mais rápido**, com árvore UI e UTF-8 direto.

![box-adb](../assets/box-adb-pr-1-benchmark_pt-BR.png)

### [`kite`](https://github.com/bizbox-asia/kite) — Go Browser Automation & 61-Tool MCP Server
Binário estático único em Go falando **WebSocket ou Pipe CDP** diretamente com o Chromium sem Node.js nem esperas cegas — **3,99× mais rápido** ponta a ponta (**37,30×** na leitura de páginas), com anti-detect nativo, `--human-input`, DOM settle adaptativo e 61 ferramentas MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Em breve*
Camada de controle complementar para o ecossistema `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — Native Multi-Speaker TTS Engine (*Em breve*)
Motor TTS nativo independente (zero adaptadores de terceiros), otimizado para vietnamita de 6 tons e diálogos.

🎬 **Demo de voz multi-locutor de 5 min (9:16):** [Assistir `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Download direto](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — Animation & Film Production Studio (*Em breve*)
Gestão de produção de animação e cinema: personagens, mundos, roteiros, storyboards, timelines, renders e publicação.

### `meta-engine` — Headless Dynamic Schema & Data Engine (*Em breve*)
Motor headless de schemas e dados dinâmicos com `metasync`, OpenAPI 3.1 instantâneo, migrações seguras e RBAC.

---

## Mais ferramentas e open source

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
