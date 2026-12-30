<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Nền tảng vững. Tăng trưởng bền." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Nền tảng vững. Tăng trưởng bền.</h3>

<p align="center">
  Công cụ hạ tầng, mạng lưới agent, tự động hóa thiết bị và trình duyệt, tổng hợp giọng nói thuần bản địa và studio quản lý sản xuất phim/hoạt hình từ <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <b>Tiếng Việt</b> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Các dự án cốt lõi

| Dự án | Lĩnh vực | Công nghệ | Tóm tắt |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Mạng lưới Agent | Rust · Iroh QUIC · MCP | Binary Rust đơn nhất nối mọi máy chạy AI coding agent thành một mạng lưới A2A định danh, không cần mở port hay VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Tự động hóa thiết bị | Rust · ADB · 30 MCP Tools | ADB client và `box-mirror` viết bằng Rust, nhanh hơn tới **823×**, có UI tree cấu trúc và nhập UTF-8 trực tiếp. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Tự động hóa trình duyệt | Go · Direct CDP · 61 MCP Tools | Lõi tự động hóa trình duyệt bằng Go và MCP server 61 tool qua CDP trực tiếp, nhanh hơn **3,99×** toàn trình (**37,30×** đọc trang), có anti-detect và `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Lớp điều khiển | *Sắp ra mắt* | Thành phần điều khiển đồng hành cho bộ công cụ `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Giọng nói / TTS | *Sắp ra mắt* · Rust · C++17 · GGUF v3 | Native TTS Engine bằng Rust và C++17 (`v0.3.3`, **92.1 MB** GGUF v3) cho Tiếng Việt 6 thanh điệu, hội thoại đa vai, WebGPU/WASM và GTX 1080 Ti `sm_61`. |
| **`creator-studio`** | Studio sản xuất | *Sắp ra mắt* · React 19 · TypeScript | Quản lý sản xuất phim và hoạt hình: kịch bản, nhân vật, thế giới, storyboard, timeline, job render, duyệt bài và xuất bản. |
| **`meta-engine`** | Dữ liệu & Schema động | *Sắp ra mắt* · Go · PostgreSQL · React | Headless schema và data engine hỗ trợ đồng bộ DB trực tiếp (`metasync`), sinh OpenAPI 3.1, migration an toàn và RBAC theo trường/dòng. |

---

## Chi tiết các dự án

### [`a2a`](https://github.com/bizbox-asia/a2a): Mạng lưới Agents-to-Agents
Kết nối các AI coding agent trên laptop, máy bàn và server thành một mạng lưới ngang hàng định danh.
- **Client hỗ trợ**: OpenCode, Antigravity, Claude Code, Codex, Gemini và mọi stdio MCP client qua một điểm cuối A2A chung.
- **Mạng ngang hàng**: Dựa trên Iroh QUIC xuyên NAT, hỗ trợ thêm LAN, SSH tunnel, Tailscale, WireGuard/Headscale và Cloudflare Tunnel.
- **Phân quyền và audit**: Bearer token riêng theo từng peer, định danh caller có salt, chế độ quyền (`plan`, `safe-auto`, `yolo`) và audit log chuẩn `0600`.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB & Tự động hóa thiết bị thuần Rust
ADB viết lại bằng Rust, phát hành dưới dạng crate Rust, CLI, **MCP server 30 công cụ** và trình chiếu màn hình `box-mirror`.
- **Độ trễ thực đo**: Chụp màn hình 720p cached 1.51 ms và chụp UI tree 3.82 ms qua USB (nhanh hơn tới **823×** so với `adb` gốc).
- **Thiết kế cho AI Agent**: Snapshot UI tree có cấu trúc, tap/swipe theo node, nhập trực tiếp tiếng Việt có dấu và emoji qua UTF-8 không bị lỗi Telex.

![box-adb: Viết lại ADB bằng Rust. Nhanh hơn tới 823×.](../assets/box-adb-pr-1-benchmark_vi.png)

### [`kite`](https://github.com/bizbox-asia/kite): Tự động hóa trình duyệt bằng Go & MCP Server 61 Tool
Binary Go tĩnh giao tiếp **WebSocket hoặc Pipe CDP** trực tiếp với Chromium, không cần Node.js runtime hay `sleep` cố định (`npx -y @bizbox/kite-mcp`).
- **Hiệu năng thực đo**: Nhanh hơn **3,99×** toàn trình (**37,30×** ở bước đọc trang, median **45 ms** vs **1.642 ms**) so với BrowserOS neo (Rust) trên 15 repository GitHub thật nhờ snapshot cache phía Go và `EvalBatch`.
- **Cô lập dấu vân tay và thao tác người dùng**: Tắt `Runtime` domain mặc định (tránh lộ `Runtime.enable`), đồng bộ UA-CH và `navigator.platform`, chặn rò rỉ WebRTC qua proxy, profile `kite-profile.json` fail-closed và quỹ đạo chuột cubic-eased.
- **Chờ DOM theo mutation và 61 MCP tool**: Theo dõi mutation counter ngay trong trang thay cho `sleep()` mù, kết hợp `act` một call, `read`/`snapshot` phân trang, ref xuyên Shadow DOM/iframe và giới hạn đường dẫn bằng `os.Root`.

![Kite (Go) vs BrowserOS neo (Rust): Benchmark thực tế qua MCP](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Sắp ra mắt*)
Lớp điều khiển đồng hành cho hệ sinh thái `box-*`. Kho mã nguồn đã được khởi tạo; chi tiết và bản phát hành sẽ cập nhật tại đây.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Sắp ra mắt*, `v0.3.3`)
TTS Engine thuần Rust và C++17/`ggml` (`Formula C-Flow v2`), không dùng adapter model bên thứ ba và không phụ thuộc PyTorch hay Triton ở production ([voice.bizbox.asia](https://voice.bizbox.asia)).
- **Gói GGUF v3 gọn nhẹ và tốc độ thực đo**: Một file GGUF v3 **92.1 MB** (`50` giọng Tiếng Việt, backbone `I2_S` 1.58-bit + `Q4_K_M`, decoder FP32 Stateful 320 ms Vocos 24 kHz với sai số tái tạo `0.00000000`). Nạp model trên CPU mất **0.45 s** (so với 6.87 s ZipVoice-Dialog, 8.21 s Dia2-1B, 13.37 s OmniVoice), đạt **0.087 RTF** (**11.5x** real-time) trên NVIDIA GTX 1080 Ti (`sm_61` FP32 / `__dp4a` MMQ) và kernel AVX2 `I2_S` nhanh hơn tới **6.00×** bản scalar.
- **Rust workspace và runtime trình duyệt**: Gồm `bizvoice-rs` (đọc GGUF, chuẩn hóa Tiếng Việt, FFI), `bizvoice-server` (Axum HTTP + WebSocket `/v1/tts/stream` hỗ trợ barge-in cancel + endpoint chuẩn OpenAI + Prometheus `/metrics`), `bizvoice-mcp` (`normalize_vietnamese`, `synthesize_speech`) và `bizvoice-wasm` (WASM SIMD128 + WebGPU tự cân chỉnh preset cho máy yếu).
- **Tiếng Việt 6 thanh điệu, DSP phát sóng và bản quyền**: Hỗ trợ EN-VI code-switching, hội thoại đa vai (`stereo_split` WAV, phụ đề SRT/VTT, timeline JSON), bộ giới hạn true-peak `-1.0 dBTP` (`0` clipping) và kiểm toán SHA-256 qua `bundle_manifest.json` chỉ nhận tài sản Apache 2.0, MIT và CC0.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice Benchmark 92.1 MB Native Vietnamese TTS" width="360" />
</p>

> **Video Demo Giọng Đọc Đa Vai 5 Phút (9:16):** [Xem `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Tải trực tiếp](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Studio Quản lý Sản xuất Phim & Hoạt hình (*Sắp ra mắt*)
Không gian quản lý sản xuất (`@bizbox/creator-studio`) xây dựng với **React 19, Vite 8, TypeScript và Tailwind CSS v4**.
- **Các phân hệ sản xuất**: Module tách lớp theo VSA cho brief, kịch bản, nhân vật, thế giới, moodboard, storyboard, tài nguyên, timeline, job render, review và xuất bản.
- **Hệ thống thiết kế và trợ lý**: Dùng `@bizbox/design-system` (kiểm tra tương phản WCAG AA trên 8 preset và 2 mode), `@tanstack/react-router` cùng backend `creator-svc`.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Sắp ra mắt*)
Nền tảng metadata và dữ liệu động xây dựng với **Go, PostgreSQL và React**.
- **Pluggable DataSource và `metasync`**: Kết nối trực tiếp cơ sở dữ liệu PostgreSQL có sẵn mà không ép sửa schema cũ, tự sinh REST API và OpenAPI 3.1.
- **Quản lý phiên bản Schema**: Luồng `Draft -> Diff -> Safe Migration Preview -> Publish -> Rollback`, xác thực kép, RBAC theo từng trường/dòng và webhook outbox.

---

## Công cụ & Mã nguồn mở khác

- **[`store`](https://github.com/bizbox-asia/store)**: Lớp trừu tượng SQL đa hệ quản trị cho Go (PostgreSQL, MySQL, SQL Server, BadgerKV) theo mẫu repository tổng quát.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Go MCP server đơn binary cho Plane REST API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Công cụ phân tích dung lượng ổ đĩa đa nền tảng và trình duyệt file trên terminal viết bằng Go (đạt tới **372k ops/sec** trên macOS qua `getdirentries64`).

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, linh vật BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Nền tảng vững. Tăng trưởng bền.
</p>
