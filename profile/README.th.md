<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  เครื่องมือโครงสร้างพื้นฐาน, เครือข่ายเอเจนต์, ระบบอัตโนมัติสำหรับอุปกรณ์และเบราว์เซอร์, ระบบสังเคราะห์เสียงเนทีฟ และสตูดิโอโปรดักชันจาก <a href="https://bizbox.asia">bizbox.asia</a>
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <b>ไทย</b>
</p>

---

## โปรเจกต์หลัก

| โปรเจกต์ | หมวดหมู่ | เทคโนโลยี | สรุป |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | ไบนารี Rust ตัวเดียวที่เชื่อมเครื่องที่รัน AI coding agent ให้เป็นเครือข่าย A2A เดียวโดยไม่ต้องเปิดพอร์ตหรือใช้ VPN |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | ไคลเอนต์ ADB และ mirror หน้าจอ (`box-mirror`) เขียนด้วย Rust ล้วน เร็วขึ้นสูงสุด **823×** พร้อม UI tree และพิมพ์ UTF-8 ตรง |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | แกนอัตโนมัติเบราว์เซอร์ Go และ MCP server 61 เครื่องมือผ่าน CDP โดยตรง เร็วขึ้น **3.99×** แบบ end-to-end (**37.30×** ในการอ่านหน้าเว็บ) พร้อม anti-detect และ `--human-input` |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *เร็วๆ นี้* | เลเยอร์ควบคุมเสริมสำหรับเครื่องมือ `box-*` |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *เร็วๆ นี้* · Rust · C++17 · GGUF v3 | Native TTS Engine ด้วย Rust และ C++17 (`v0.3.3`, **92.1 MB** GGUF v3) สำหรับภาษาเวียดนาม 6 วรรณยุกต์, บทสนทนา, WebGPU/WASM และ GTX 1080 Ti `sm_61` |
| **`creator-studio`** | Production Studio | *เร็วๆ นี้* · React 19 · TypeScript | แพลตฟอร์มจัดการผลิตแอนิเมชันและภาพยนตร์: บท, ตัวละคร, โลก, สตอรีบอร์ด, ไทม์ไลน์, งานเรนเดอร์ และเผยแพร่ |
| **`meta-engine`** | Dynamic Data & Schema | *เร็วๆ นี้* · Go · PostgreSQL · React | Headless Dynamic Schema & Data Engine พร้อมซิงก์ฐานข้อมูล (`metasync`), สร้าง OpenAPI 3.1, migration ปลอดภัย และ RBAC |

---

## รายละเอียดโปรเจกต์

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
ไบนารี Rust ตัวเดียวที่เชื่อมเครื่องที่รัน AI coding agent ให้เป็นเครือข่าย A2A เดียวโดยไม่ต้องเปิดพอร์ตหรือใช้ VPN

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
ไคลเอนต์ ADB และ mirror หน้าจอ (`box-mirror`) เขียนด้วย Rust ล้วน เร็วขึ้นสูงสุด **823×** พร้อม UI tree และพิมพ์ UTF-8 ตรง

![box-adb](../assets/box-adb-pr-1-benchmark_th.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
ไบนารี Go แบบสแตติกตัวเดียวที่สื่อสารผ่าน **WebSocket หรือ Pipe CDP** กับ Chromium โดยตรงโดยไม่พึ่ง Node.js และไม่ใช้ sleep แบบตายตัว เร็วขึ้น **3.99×** แบบ end-to-end (**37.30×** ในการอ่านหน้าเว็บ) พร้อม anti-detect ในตัว, `--human-input`, การรอ DOM จากการเปลี่ยนแปลงจริง และ 61 เครื่องมือ MCP

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*เร็วๆ นี้*)
เลเยอร์ควบคุมเสริมสำหรับระบบนิเวศอัตโนมัติ `box-*`

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*เร็วๆ นี้*, `v0.3.3`)
Native TTS Engine ด้วย Rust และ C++17/`ggml` (`Formula C-Flow v2`) ไม่มีอะแดปเตอร์โมเดลภายนอก และไม่ใช้ PyTorch หรือ Triton ใน production ([voice.bizbox.asia](https://voice.bizbox.asia)) รวม 50 เสียงในไฟล์ GGUF v3 เดียวขนาด **92.1 MB** พร้อมตัวถอดรหัส FP32 Stateful 320 ms Vocos 24 kHz (ความคลาดเคลื่อน `0.00000000`), โหลดบน CPU ใน **0.45 s**, ทำความเร็ว **0.087 RTF** (**11.5x** เรียลไทม์) บน GTX 1080 Ti (`sm_61`) และเคอร์เนล AVX2 `I2_S` เร็วขึ้นสูงสุด **6.00×** มาพร้อม `bizvoice-rs`, `bizvoice-server` (Axum HTTP + WS `/v1/tts/stream` รองรับการตัดบท barge-in), `bizvoice-mcp`, `bizvoice-wasm` (WASM SIMD128 + WebGPU), ตัวจำกัด `-1.0 dBTP` (0 clipping) และการตรวจสอบ SHA-256 ผ่าน `bundle_manifest.json`

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**วิดีโอเดโมเสียงหลายผู้พูด 5 นาที (9:16):** [รับชม `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([ดาวน์โหลดตรง](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Animation & Film Production Studio (*เร็วๆ นี้*)
แพลตฟอร์มจัดการผลิตแอนิเมชันและภาพยนตร์: บท, ตัวละคร, โลก, สตอรีบอร์ด, ไทม์ไลน์, งานเรนเดอร์ และเผยแพร่

### `meta-engine`: Headless Dynamic Schema & Data Engine (*เร็วๆ นี้*)
Headless Dynamic Schema & Data Engine พร้อมซิงก์ฐานข้อมูล (`metasync`), สร้าง OpenAPI 3.1, migration ปลอดภัย และ RBAC

---

## โอเพนซอร์สและเครื่องมืออื่นๆ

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
