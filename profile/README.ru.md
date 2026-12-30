<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Инфраструктурные инструменты, mesh-сети агентов, автоматизация устройств и браузера, нативный синтез речи и студии продакшена от <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <b>Русский</b> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Ключевые проекты

| Проект | Область | Стек | Описание |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Единый Rust-бинарник, объединяющий машины с AI-агентами в именованную A2A-сеть без открытых портов и VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | ADB-клиент и зеркало экрана (`box-mirror`) на чистом Rust: до **823× быстрее**, структурированный UI и прямой UTF-8. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Ядро автоматизации браузера на Go и MCP-сервер (61 инструмент) поверх прямого CDP: в **3,99× быстрее** end-to-end (**37,30×** на чтении), с антидетектом и `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Скоро* | Сопутствующий слой управления для инструментов `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Скоро* · Rust · C++17 · GGUF v3 | Нативный TTS-движок на Rust и C++17 (`v0.3.3`, **92.1 MB** GGUF v3) для вьетнамского языка (6 тонов), диалогов, WebGPU/WASM и GTX 1080 Ti `sm_61`. |
| **`creator-studio`** | Production Studio | *Скоро* · React 19 · TypeScript | Платформа управления производством анимации и видео: сценарии, персонажи, миры, раскадровки, таймлайны и публикация. |
| **`meta-engine`** | Dynamic Data & Schema | *Скоро* · Go · PostgreSQL · React | Headless-движок динамических схем и данных с синхронизацией БД (`metasync`), OpenAPI 3.1, миграциями и RBAC. |

---

## Подробнее о проектах

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
Единый Rust-бинарник, объединяющий машины с AI-агентами в именованную A2A-сеть без открытых портов и VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
ADB-клиент и зеркало экрана (`box-mirror`) на чистом Rust: до **823× быстрее**, структурированный UI и прямой UTF-8.

![box-adb](../assets/box-adb-pr-1-benchmark_ru.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
Статический бинарник на Go, работающий с Chromium по **WebSocket или Pipe CDP** без Node.js и фиксированных `sleep`: в **3,99× быстрее** end-to-end (в **37,30× быстрее** на чтении страниц), со встроенным антидетектом, `--human-input`, адаптивным DOM settle и 61 MCP-инструментом.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Скоро*)
Сопутствующий слой управления в экосистеме автоматизации `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Скоро*, `v0.3.3`)
Нативный TTS-движок на Rust и C++17/`ggml` (`Formula C-Flow v2`) без сторонних адаптеров, PyTorch и Triton в продакшене ([voice.bizbox.asia](https://voice.bizbox.asia)). Один файл GGUF v3 (**92.1 MB**) включает 50 голосов и декодер FP32 Stateful 320 ms Vocos 24 kHz (ошибка `0.00000000`); холодная загрузка на CPU занимает **0.45 s**, на GTX 1080 Ti (`sm_61`) достигается **0.087 RTF** (**11.5x** real-time), а AVX2 `I2_S` ядра ускоряют инференс до **6.00×**. Включает `bizvoice-rs`, `bizvoice-server` (Axum HTTP + WS `/v1/tts/stream` с barge-in), `bizvoice-mcp` и `bizvoice-wasm` (WASM SIMD128 + WebGPU), лимитер `-1.0 dBTP` (0 клиппинга) и проверку `bundle_manifest.json` по SHA-256.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**5-минутное демо голосов (9:16):** [Смотреть `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Прямая ссылка](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Animation & Film Production Studio (*Скоро*)
Платформа управления производством анимации и видео: сценарии, персонажи, миры, раскадровки, таймлайны и публикация.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Скоро*)
Headless-движок динамических схем и данных с синхронизацией БД (`metasync`), OpenAPI 3.1, миграциями и RBAC.

---

## Другие проекты и инструменты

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
