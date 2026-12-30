<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Инструменты для разработчиков, сети агентов, автоматизация устройств и браузера, синтез речи и продакшен-платформы от <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <b>Русский</b> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Ключевые проекты

| Проект | Область | Стек | Описание |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Сеть агентов | Rust · Iroh · MCP | Объединяет AI-агентов на разных машинах в единую сеть без открытых портов и VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Автоматизация устройств | Rust · ADB · MCP | Управление и зеркалирование Android на Rust для скриптов и AI-агентов, до **823× быстрее** обычного `adb`. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Автоматизация браузера | Go · CDP · MCP | Движок автоматизации браузера на Go и MCP-сервер (61 инструмент), в **3,99× быстрее** со встроенной защитой от детекта. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Слой управления | *Скоро* | Сопутствующий слой управления для инструментов `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Синтез речи / TTS | *Скоро* · Rust · C++17 · WebGPU | Компактный (**92.1 MB**) TTS-движок для офлайна и серверов с поддержкой вьетнамского языка и диалогов. |
| **`creator-studio`** | Продакшен-студия | *Скоро* · React · TypeScript | Рабочее пространство для студий анимации и кино: от сценария и раскадровки до рендера и публикации. |
| **`meta-engine`** | Данные и схемы | *Скоро* · Go · PostgreSQL · React | Подключается к существующим БД PostgreSQL и автоматически создаёт REST API, документацию и права доступа. |

---

## Подробнее о проектах

### [`a2a`](https://github.com/bizbox-asia/a2a): Сеть Agents-to-Agents
Объединяет AI-агентов на ноутбуках, десктопах и серверах в общую сеть. Поддерживает OpenCode, Antigravity, Claude Code, Codex, Gemini и стандартные MCP-клиенты без проброса портов и VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB и автоматизация Android на Rust
Клиент, CLI, **MCP-сервер на 30 инструментов** и зеркало экрана `box-mirror`. Снимает скриншоты 720p за 1.51 ms и дерево UI за 3.82 ms (до **823× быстрее**), поддерживает нажатия по элементам и прямой ввод UTF-8.

![box-adb](../assets/box-adb-pr-1-benchmark_ru.png)

### [`kite`](https://github.com/bizbox-asia/kite): Автоматизация браузера на Go и 61 MCP-инструмент
Единый бинарный файл на Go, управляющий Chromium напрямую (`npx -y @bizbox/kite-mcp`). Выполняет задачи в **3,99× быстрее** BrowserOS neo (чтение страниц в **37,30× быстрее**), включает защиту от обнаружения и естественный ввод.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Скоро*)
Сопутствующий слой управления для инструментов автоматизации `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Нативный многоголосый TTS-движок (*Скоро*)
Компактный (**92.1 MB**) движок синтеза речи на Rust и C++17 без Python и PyTorch в продакшене ([voice.bizbox.asia](https://voice.bizbox.asia)). Поддерживает 6-тоновый вьетнамский язык, смешанную англо-вьетнамскую речь и многоголосые диалоги с экспортом аудио и субтитров. Загружается на CPU за **0.45 s**, работает в **11.5x** реального времени на GTX 1080 Ti и запускается в браузере через WebGPU/WASM, предоставляя OpenAI-совместимый REST API, WebSocket-стриминг и MCP-сервер.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**5-минутное демо голосов (9:16):** [Смотреть `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Прямая ссылка](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Студия производства кино и анимации (*Скоро*)
Единое рабочее пространство для управления сценариями, персонажами, раскадровками, таймлайнами, задачами рендера, проверкой и публикацией.

### `meta-engine`: Движок динамических схем и данных (*Скоро*)
Подключается к готовым базам PostgreSQL без переписывания таблиц, автоматически создавая REST API, OpenAPI-документацию, безопасные миграции и ролевой доступ.

---

## Другие проекты и инструменты

- **[`store`](https://github.com/bizbox-asia/store)**: Единый SQL-слой для Go с поддержкой PostgreSQL, MySQL, SQL Server и BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: MCP-сервер на Go для управления задачами и проектами в Plane через API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Быстрый кроссплатформенный анализатор занятого места и файловый менеджер для терминала на Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, маскот BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
