<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Ferramentas de infraestrutura, malhas de agentes, automação de dispositivos e navegadores, síntese de voz nativa e estúdios de produção da <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <b>Português</b> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Projetos principais

| Projeto | Domínio | Stack | Resumo |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Binário único em Rust que une máquinas com agentes AI em uma malha A2A nomeada, sem portas abertas nem VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Cliente ADB e espelhamento (`box-mirror`) em Rust puro, até **823× mais rápido**, com árvore UI e UTF-8 direto. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Núcleo de automação de navegadores em Go e servidor MCP com 61 ferramentas sobre CDP direto, **3,99× mais rápido** ponta a ponta (**37,30×** na leitura), com anti-detect e `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Em breve* | Camada de controle complementar para as ferramentas `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Em breve* · Rust · C++17 · GGUF v3 | Motor TTS nativo em Rust e C++17 (`v0.3.3`, **92.1 MB** GGUF v3) para vietnamita de 6 tons, diálogos, WebGPU/WASM e GTX 1080 Ti `sm_61`. |
| **`creator-studio`** | Production Studio | *Em breve* · React 19 · TypeScript | Gestão de produção de animação e cinema: roteiros, personagens, mundos, storyboards, timelines, renders e publicação. |
| **`meta-engine`** | Dynamic Data & Schema | *Em breve* · Go · PostgreSQL · React | Motor headless de schemas e dados dinâmicos com `metasync`, OpenAPI 3.1, migrações seguras e RBAC. |

---

## Visão detalhada

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
Binário único em Rust que une máquinas com agentes AI em uma malha A2A nomeada, sem portas abertas nem VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
Cliente ADB e espelhamento (`box-mirror`) em Rust puro, até **823× mais rápido**, com árvore UI e UTF-8 direto.

![box-adb](../assets/box-adb-pr-1-benchmark_pt-BR.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
Binário estático único em Go falando **WebSocket ou Pipe CDP** diretamente com o Chromium sem Node.js nem esperas fixas, **3,99× mais rápido** ponta a ponta (**37,30×** na leitura de páginas), com anti-detect nativo, `--human-input`, espera DOM por mutações e 61 ferramentas MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Em breve*)
Camada de controle complementar para o ecossistema `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Em breve*, `v0.3.3`)
Motor TTS nativo em Rust e C++17/`ggml` (`Formula C-Flow v2`) sem adaptadores de terceiros nem PyTorch ou Triton em produção ([voice.bizbox.asia](https://voice.bizbox.asia)). Empacota 50 vozes em um arquivo GGUF v3 de **92.1 MB** com decodificador FP32 Stateful 320 ms Vocos 24 kHz (`0.00000000` de erro), carrega em CPU em **0.45 s**, alcança **0.087 RTF** (**11.5x** em tempo real) na GTX 1080 Ti (`sm_61`) e kernels AVX2 `I2_S` até **6.00×** mais rápidos. Inclui `bizvoice-rs`, `bizvoice-server` (Axum HTTP + WS `/v1/tts/stream` com cancelamento barge-in), `bizvoice-mcp` e `bizvoice-wasm` (WASM SIMD128 + WebGPU), limitador `-1.0 dBTP` (0 clipping) e verificação SHA-256 via `bundle_manifest.json`.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**Demo de voz multi-locutor de 5 min (9:16):** [Assistir `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Download direto](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Animation & Film Production Studio (*Em breve*)
Gestão de produção de animação e cinema: roteiros, personagens, mundos, storyboards, timelines, renders e publicação.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Em breve*)
Motor headless de schemas e dados dinâmicos com `metasync`, OpenAPI 3.1, migrações seguras e RBAC.

---

## Mais ferramentas e open source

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
