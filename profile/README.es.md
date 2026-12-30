<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Herramientas para desarrolladores, redes de agentes, automatización de dispositivos y navegadores, síntesis de voz y estudios de producción de <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <b>Español</b> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Proyectos principales

| Proyecto | Dominio | Stack | Resumen |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Red de Agentes | Rust · Iroh · MCP | Conecta agentes de programación AI entre tus equipos en una red compartida sin abrir puertos ni usar VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Automatización Móvil | Rust · ADB · MCP | Controla y refleja dispositivos Android desde Rust o agentes AI, hasta **823× más rápido** que `adb`, con entrada UTF-8 directa. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Automatización Web | Go · CDP · MCP | Motor en Go y servidor MCP de 61 herramientas para controlar Chromium, **3,99× más rápido** con antidetect integrado. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Capa de Control | *Próximamente* | Capa de control complementaria para las herramientas `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Voz Nativa / TTS | *Próximamente* · Rust · C++17 · WebGPU | Motor TTS ligero (**92.1 MB**) para uso local y en servidor, optimizado para vietnamita de 6 tonos y diálogos. |
| **`creator-studio`** | Estudio de Producción | *Próximamente* · React · TypeScript | Espacio de gestión para equipos de cine y animación: guiones, storyboards, renders y publicación. |
| **`meta-engine`** | Datos y Esquemas | *Próximamente* · Go · PostgreSQL · React | Se conecta a bases PostgreSQL existentes para generar APIs REST, documentación y control de acceso. |

---

## Detalle de proyectos

### [`a2a`](https://github.com/bizbox-asia/a2a): Red Agents-to-Agents
Conecta agentes de programación AI entre portátiles, escritorios y servidores en una red compartida. Compatible con OpenCode, Antigravity, Claude Code, Codex, Gemini y clientes MCP estándar sin abrir puertos ni VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB y Automatización en Rust
Incluye biblioteca Rust, CLI, **servidor MCP con 30 herramientas** y espejo de pantalla `box-mirror`. Captura pantalla 720p en 1.51 ms y árbol UI en 3.82 ms (hasta **823× más rápido**), con toques por elemento y texto UTF-8 directo.

![box-adb](../assets/box-adb-pr-1-benchmark_es.png)

### [`kite`](https://github.com/bizbox-asia/kite): Automatización Web en Go y 61 Herramientas MCP
Binario único en Go que controla Chromium directamente (`npx -y @bizbox/kite-mcp`). Es **3,99× más rápido** de principio a fin (**37,30×** leyendo páginas) que BrowserOS neo, con antidetect, entrada natural y 61 herramientas MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Próximamente*)
Capa de control complementaria para el ecosistema `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Motor TTS Nativo Multi-Locutor (*Próximamente*)
Motor de texto a voz compacto (**92.1 MB**) escrito en Rust y C++17 sin necesidad de Python ni PyTorch en producción ([voice.bizbox.asia](https://voice.bizbox.asia)). Soporta vietnamita de 6 tonos, mezcla inglés-vietnamita y diálogos con exportación de audio y subtítulos. Carga en **0.45 s** en CPU, alcanza **11.5x** en tiempo real en GTX 1080 Ti y funciona en navegadores con WebGPU y WebAssembly, además de incluir API REST compatible con OpenAI, WebSocket y servidor MCP.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**Demo de voz multi-locutor de 5 min (9:16):** [Ver `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Descarga directa](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Estudio de Producción de Cine y Animación (*Próximamente*)
Espacio único para gestionar guiones, personajes, storyboards, líneas de tiempo, renders, revisiones y publicación.

### `meta-engine`: Motor Dinámico de Datos y Esquemas (*Próximamente*)
Se conecta a bases de datos PostgreSQL existentes sin reescribir tablas para generar APIs REST, documentación OpenAPI, migraciones seguras y control de acceso por roles.

---

## Más herramientas y código abierto

- **[`store`](https://github.com/bizbox-asia/store)**: Capa unificada de acceso SQL para Go compatible con PostgreSQL, MySQL, SQL Server y BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Servidor MCP en Go de un solo binario para gestionar proyectos e incidencias en Plane vía API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Analizador de uso de disco multiplataforma y explorador de archivos en terminal escrito en Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, mascota de BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
