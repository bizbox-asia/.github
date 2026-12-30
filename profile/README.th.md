<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  เครื่องมือสำหรับนักพัฒนา, เครือข่ายเอเจนต์, ระบบอัตโนมัติสำหรับอุปกรณ์และเบราว์เซอร์, ระบบสังเคราะห์เสียง และสตูดิโอโปรดักชันจาก <a href="https://bizbox.asia">bizbox.asia</a>
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <b>ไทย</b>
</p>

---

## โปรเจกต์หลัก

| โปรเจกต์ | หมวดหมู่ | เทคโนโลยี | สรุป |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | เครือข่ายเอเจนต์ | Rust · Iroh · MCP | เชื่อม AI coding agent ข้ามเครื่องให้เป็นเครือข่ายเดียวกันโดยไม่ต้องเปิดพอร์ตหรือใช้ VPN |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | อัตโนมัติอุปกรณ์ | Rust · ADB · MCP | ควบคุมและ mirror หน้าจอ Android จาก Rust และ AI agent เร็วขึ้นสูงสุด **823×** พร้อมพิมพ์ UTF-8 ตรง |
| **[`kite`](https://github.com/bizbox-asia/kite)** | อัตโนมัติเบราว์เซอร์ | Go · CDP · MCP | แกนควบคุมเบราว์เซอร์ภาษา Go และ MCP server 61 เครื่องมือ เร็วขึ้น **3.99×** พร้อมระบบกันตรวจจับในตัว |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | เลเยอร์ควบคุม | *เร็วๆ นี้* | เลเยอร์ควบคุมเสริมสำหรับชุดเครื่องมืออัตโนมัติ `box-*` |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | เสียงพูด / TTS | *เร็วๆ นี้* · Rust · C++17 · WebGPU | เอนจิน TTS ขนาดกะทัดรัด (**92.1 MB**) สำหรับใช้งานทั้งออฟไลน์และเซิร์ฟเวอร์ รองรับภาษาเวียดนาม 6 วรรณยุกต์และบทสนทนา |
| **`creator-studio`** | สตูดิโอโปรดักชัน | *เร็วๆ นี้* · React · TypeScript | พื้นที่จัดการผลิตภาพยนตร์และแอนิเมชัน ตั้งแต่บทและสตอรีบอร์ดจนถึงงานเรนเดอร์และเผยแพร่ |
| **`meta-engine`** | ข้อมูลและสคีมา | *เร็วๆ นี้* · Go · PostgreSQL · React | เชื่อมต่อฐานข้อมูล PostgreSQL ที่มีอยู่เพื่อสร้าง REST API, เอกสาร และสิทธิ์การเข้าถึงอัตโนมัติ |

---

## รายละเอียดโปรเจกต์

### [`a2a`](https://github.com/bizbox-asia/a2a): เครือข่าย Agents-to-Agents
เชื่อม AI coding agent บนโน้ตบุ๊ก เดสก์ท็อป และเซิร์ฟเวอร์เข้าเป็นเครือข่ายเดียวกัน รองรับ OpenCode, Antigravity, Claude Code, Codex, Gemini และ MCP client มาตรฐานโดยไม่ต้องเปิดพอร์ตหรือตั้งค่า VPN

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB และระบบอัตโนมัติ Android ด้วย Rust
มาพร้อมไลบรารี Rust, CLI, **MCP server 30 เครื่องมือ** และ `box-mirror` สำหรับแชร์หน้าจอ ถ่ายภาพ 720p ใน 1.51 ms และดึง UI tree ใน 3.82 ms (เร็วขึ้นสูงสุด **823×**) พร้อมแตะตามปุ่มและพิมพ์ UTF-8 ได้โดยตรง

![box-adb](../assets/box-adb-pr-1-benchmark_th.png)

### [`kite`](https://github.com/bizbox-asia/kite): ควบคุมเบราว์เซอร์ด้วย Go และ 61 เครื่องมือ MCP
ไบนารี Go ตัวเดียวที่ควบคุม Chromium โดยตรงสำหรับสคริปต์และ AI agent (`npx -y @bizbox/kite-mcp`) ทำงานรวมเร็วกว่า BrowserOS neo **3.99×** (อ่านหน้าเว็บเร็วกว่า **37.30×**) พร้อมระบบกันตรวจจับ การพิมพ์/คลิกแบบธรรมชาติ และ 61 เครื่องมือ MCP

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*เร็วๆ นี้*)
เลเยอร์ควบคุมเสริมสำหรับระบบนิเวศอัตโนมัติ `box-*`

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): เอนจิน TTS หลายผู้พูด (*เร็วๆ นี้*)
เอนจินสังเคราะห์เสียงขนาดกะทัดรัด (**92.1 MB**) เขียนด้วย Rust และ C++17 โดยไม่ต้องใช้ Python หรือ PyTorch ใน production ([voice.bizbox.asia](https://voice.bizbox.asia)) รองรับภาษาเวียดนาม 6 วรรณยุกต์ การสลับภาษาอังกฤษ-เวียดนาม และบทสนทนาหลายตัวละครพร้อมส่งออกเสียงและคำบรรยาย โหลดบน CPU ใน **0.45 s**, ทำความเร็ว **11.5x** เรียลไทม์บน GTX 1080 Ti, รันบนเบราว์เซอร์ผ่าน WebGPU/WebAssembly ได้ และมีทั้ง OpenAI-compatible REST API, WebSocket และ MCP server

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**วิดีโอเดโมเสียงหลายผู้พูด 5 นาที (9:16):** [รับชม `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([ดาวน์โหลดตรง](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: สตูดิโอผลิตภาพยนตร์และแอนิเมชัน (*เร็วๆ นี้*)
พื้นที่ทำงานรวมสำหรับจัดการบท ตัวละคร สตอรีบอร์ด ไทม์ไลน์ งานเรนเดอร์ การตรวจงาน และเผยแพร่

### `meta-engine`: เอนจินข้อมูลและสคีมาแบบไดนามิก (*เร็วๆ นี้*)
เชื่อมต่อฐานข้อมูล PostgreSQL ที่มีอยู่ได้โดยไม่ต้องแก้ตารางเดิม เพื่อสร้าง REST API, เอกสาร OpenAPI, migration ที่ปลอดภัย และสิทธิ์การเข้าถึงตามบทบาท

---

## โอเพนซอร์สและเครื่องมืออื่นๆ

- **[`store`](https://github.com/bizbox-asia/store)**: เลเยอร์ฐานข้อมูล SQL สำหรับ Go รองรับ PostgreSQL, MySQL, SQL Server และ BadgerKV
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: MCP server ภาษา Go สำหรับจัดการโปรเจกต์และงานใน Plane ผ่าน API
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: เครื่องมือวิเคราะห์พื้นที่ดิสก์ข้ามแพลตฟอร์มและตัวจัดการไฟล์ในเทอร์มินัลเขียนด้วย Go

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz มาสคอต BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
