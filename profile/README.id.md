<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Perangkat infrastruktur, mesh agen, otomasi perangkat & browser, sintesis suara native, dan studio produksi dari <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <b>Bahasa Indonesia</b> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Proyek Utama

| Proyek | Domain | Stack | Ringkasan |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Biner Rust tunggal yang menghubungkan mesin agen AI menjadi satu mesh A2A bernama tanpa buka port atau VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Klien ADB & screen mirror (`box-mirror`) dalam Rust murni, hingga **823× lebih cepat** dengan pohon UI dan input UTF-8. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Core otomasi browser Go & server MCP 61 tool via CDP langsung, **3,99× lebih cepat** end-to-end (**37,30×** baca halaman), dengan anti-detect & `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Segera Hadir* | Lapisan kontrol pendamping untuk perangkat `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Segera Hadir* · Rust · C++17 · GGUF v3 | Mesin TTS native Rust & C++17 (`v0.3.3`, **92.1 MB** GGUF v3) untuk bahasa Vietnam 6 nada, dialog, WebGPU/WASM, dan GTX 1080 Ti `sm_61`. |
| **`creator-studio`** | Production Studio | *Segera Hadir* · React 19 · TypeScript | Manajemen produksi animasi & film: naskah, karakter, dunia, storyboard, timeline, render job, review, dan rilis. |
| **`meta-engine`** | Dynamic Data & Schema | *Segera Hadir* · Go · PostgreSQL · React | Mesin skema & data dinamis headless dengan sinkronisasi DB (`metasync`), OpenAPI 3.1, migrasi aman, dan RBAC. |

---

## Ringkasan Proyek

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
Biner Rust tunggal yang menghubungkan mesin agen AI menjadi satu mesh A2A bernama tanpa buka port atau VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
Klien ADB & screen mirror (`box-mirror`) dalam Rust murni, hingga **823× lebih cepat** dengan pohon UI dan input UTF-8.

![box-adb](../assets/box-adb-pr-1-benchmark_id.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
Binary Go statis tunggal yang berbicara **WebSocket atau Pipe CDP** langsung ke Chromium tanpa Node.js dan tanpa `sleep` tetap, **3,99× lebih cepat** end-to-end (**37,30×** membaca halaman), dilengkapi anti-detect, `--human-input`, DOM settle berbasis mutasi, dan 61 tool MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Segera Hadir*)
Lapisan kontrol pendamping dalam ekosistem otomasi `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Segera Hadir*, `v0.3.3`)
Mesin TTS native Rust & C++17/`ggml` (`Formula C-Flow v2`) tanpa adapter pihak ketiga dan tanpa PyTorch atau Triton di produksi ([voice.bizbox.asia](https://voice.bizbox.asia)). Mengemas 50 suara dalam satu berkas GGUF v3 **92.1 MB** dengan dekoder FP32 Stateful 320 ms Vocos 24 kHz (error `0.00000000`), cold load CPU **0.45 s**, mencapai **0.087 RTF** (**11.5x** real-time) di GTX 1080 Ti (`sm_61`), dan kernel AVX2 `I2_S` hingga **6.00×** lebih cepat. Mencakup `bizvoice-rs`, `bizvoice-server` (Axum HTTP + WS `/v1/tts/stream` dengan barge-in cancel), `bizvoice-mcp`, serta `bizvoice-wasm` (WASM SIMD128 + WebGPU), limiter `-1.0 dBTP` (0 clipping), dan verifikasi SHA-256 lewat `bundle_manifest.json`.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**Demo Suara Multi-Pembicara 5 Menit (9:16):** [Tonton `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Unduh Langsung](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Animation & Film Production Studio (*Segera Hadir*)
Manajemen produksi animasi & film: naskah, karakter, dunia, storyboard, timeline, render job, review, dan rilis.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Segera Hadir*)
Mesin skema & data dinamis headless dengan sinkronisasi DB (`metasync`), OpenAPI 3.1, migrasi aman, dan RBAC.

---

## Alat & Open Source Lainnya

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
