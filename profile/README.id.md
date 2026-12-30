<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Perangkat pengembang, jaringan agen, otomasi perangkat & browser, sintesis suara, dan studio produksi dari <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <b>Bahasa Indonesia</b> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Proyek Utama

| Proyek | Domain | Stack | Ringkasan |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Jaringan Agen | Rust · Iroh · MCP | Menghubungkan agen pemrograman AI di berbagai mesin ke satu jaringan bersama tanpa buka port atau VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Otomasi Perangkat | Rust · ADB · MCP | Mengontrol dan mencerminkan layar Android dari Rust dan agen AI, hingga **823× lebih cepat** dari `adb`, dengan input UTF-8 langsung. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Otomasi Browser | Go · CDP · MCP | Core otomasi browser Go dan server MCP 61 tool untuk agen AI, **3,99× lebih cepat** dengan anti-deteksi bawaan. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Lapisan Kontrol | *Segera Hadir* | Lapisan kontrol pendamping untuk perangkat otomasi `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Suara / TTS | *Segera Hadir* · Rust · C++17 · WebGPU | Mesin TTS ringan (**92.1 MB**) untuk offline dan server, dioptimalkan untuk bahasa Vietnam 6 nada dan dialog. |
| **`creator-studio`** | Studio Produksi | *Segera Hadir* · React · TypeScript | Ruang kerja manajemen produksi film & animasi, dari naskah dan storyboard hingga render dan rilis. |
| **`meta-engine`** | Data & Skema | *Segera Hadir* · Go · PostgreSQL · React | Terhubung ke database PostgreSQL yang ada untuk menghasilkan REST API, dokumentasi, dan kontrol akses. |

---

## Ringkasan Proyek

### [`a2a`](https://github.com/bizbox-asia/a2a): Jaringan Agents-to-Agents
Menghubungkan agen pemrograman AI di laptop, desktop, dan server ke dalam satu jaringan bersama. Mendukung OpenCode, Antigravity, Claude Code, Codex, Gemini, dan klien MCP standar tanpa port forwarding atau VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB & Otomasi Android dalam Rust
Menyediakan library Rust, CLI, **server MCP 30 tool**, dan screen mirror `box-mirror`. Mengambil tangkapan layar 720p dalam 1.51 ms dan pohon UI dalam 3.82 ms (hingga **823× lebih cepat**), dengan ketukan berbasis elemen dan input UTF-8 langsung.

![box-adb](../assets/box-adb-pr-1-benchmark_id.png)

### [`kite`](https://github.com/bizbox-asia/kite): Otomasi Browser Go & 61 Tool MCP
Binary tunggal Go yang mengendalikan Chromium langsung untuk skrip dan agen AI (`npx -y @bizbox/kite-mcp`). **3,99× lebih cepat** end-to-end (**37,30×** baca halaman) dibanding BrowserOS neo, dengan anti-deteksi, input alami, dan 61 tool MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Segera Hadir*)
Lapisan kontrol pendamping dalam ekosistem otomasi `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Mesin TTS Multi-Pembicara (*Segera Hadir*)
Mesin text-to-speech ringkas (**92.1 MB**) dalam Rust dan C++17 tanpa Python atau PyTorch di produksi ([voice.bizbox.asia](https://voice.bizbox.asia)). Mendukung bahasa Vietnam 6 nada, campuran Inggris-Vietnam, dan dialog multi-pembicara dengan ekspor audio dan subtitle. Memuat di CPU dalam **0.45 s**, mencapai **11.5x** real-time di GTX 1080 Ti, dan berjalan di browser lewat WebGPU/WebAssembly serta menyediakan REST API kompatibel OpenAI, WebSocket, dan server MCP.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**Demo Suara Multi-Pembicara 5 Menit (9:16):** [Tonton `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Unduh Langsung](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Studio Produksi Film & Animasi (*Segera Hadir*)
Ruang kerja terpadu untuk mengelola naskah, karakter, storyboard, timeline, render job, review, dan rilis.

### `meta-engine`: Mesin Skema & Data Dinamis (*Segera Hadir*)
Terhubung langsung ke database PostgreSQL yang ada tanpa menulis ulang tabel untuk menghasilkan REST API, dokumentasi OpenAPI, migrasi aman, dan kontrol akses berbasis peran.

---

## Alat & Open Source Lainnya

- **[`store`](https://github.com/bizbox-asia/store)**: Lapisan SQL terpadu untuk Go yang mendukung PostgreSQL, MySQL, SQL Server, dan BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Server MCP Go biner tunggal untuk mengelola proyek dan tugas di Plane melalui API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Penganalisis penggunaan disk lintas platform dan penjelajah file terminal dalam Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, maskot BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
