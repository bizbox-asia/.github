<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Модульная инфраструктура, mesh-сети агентов, автоматизация устройств и браузера, нативный синтез речи и студии продакшена от <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <b>Русский</b> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Ключевые проекты

| Проект | Область | Стек | Описание |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Единый Rust-бинарник, объединяющий машины с AI-агентами в именованную A2A-сеть — без открытых портов и VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | ADB-клиент и зеркало экрана (`box-mirror`) на чистом Rust — до **823× быстрее**, со структурированным UI и прямым UTF-8. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Высокоскоростное ядро автоматизации браузера на Go и MCP-сервер (61 инструмент) поверх прямого CDP — в **3,99× быстрее** end-to-end (**37,30×** на чтении), с антидетектом и `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Скоро* | Сопутствующий слой управления в экосистеме автоматизации `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Скоро* · C++17/ggml · GGUF v3 | Независимый нативный TTS-движок (без сторонних адаптеров), оптимизированный под 6 тонов вьетнамского и диалоги. |
| **`creator-studio`** | Production Studio | *Скоро* · React 19 · TypeScript | Платформа управления производством анимации и видео — персонажи, миры, сценарии, раскадровки, таймлайны и публикация. |
| **`meta-engine`** | Dynamic Data & Schema | *Скоро* · Go · PostgreSQL · React | Headless-движок динамических схем и данных с синхронизацией БД (`metasync`), OpenAPI 3.1, безопасными миграциями и RBAC. |

---

## Подробнее о проектах

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents Mesh
Единый Rust-бинарник, объединяющий машины с AI-агентами в именованную A2A-сеть — без открытых портов и VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — Pure-Rust ADB & Device Automation
ADB-клиент и зеркало экрана (`box-mirror`) на чистом Rust — до **823× быстрее**, со структурированным UI и прямым UTF-8.

![box-adb](../assets/box-adb-pr-1-benchmark_ru.png)

### [`kite`](https://github.com/bizbox-asia/kite) — Go Browser Automation & 61-Tool MCP Server
Единый статический бинарник на Go, общающийся с Chromium по **WebSocket или Pipe CDP** без Node.js и фиксированных `sleep` — в **3,99× быстрее** end-to-end (в **37,30× быстрее** на чтении страниц), со встроенным антидетектом, `--human-input`, адаптивным DOM settle и 61 MCP-инструментом.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Скоро*
Сопутствующий слой управления в экосистеме автоматизации `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — Native Multi-Speaker TTS Engine (*Скоро*)
Независимый нативный TTS-движок (без сторонних адаптеров), оптимизированный под 6 тонов вьетнамского и диалоги.

🎬 **5-минутное демо голосов (9:16):** [Смотреть `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Прямая ссылка](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — Animation & Film Production Studio (*Скоро*)
Платформа управления производством анимации и видео — персонажи, миры, сценарии, раскадровки, таймлайны и публикация.

### `meta-engine` — Headless Dynamic Schema & Data Engine (*Скоро*)
Headless-движок динамических схем и данных с синхронизацией БД (`metasync`), OpenAPI 3.1, безопасными миграциями и RBAC.

---

## Другие проекты и инструменты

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
