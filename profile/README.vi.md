<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Nền tảng vững. Tăng trưởng bền." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Nền tảng vững. Tăng trưởng bền.</h3>

<p align="center">
  Hạ tầng mô-đun, mạng lưới agent, tự động hóa thiết bị & trình duyệt, tổng hợp giọng nói thuần bản địa và studio quản lý sản xuất phim/hoạt hình từ <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <b>Tiếng Việt</b> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Các dự án cốt lõi

| Dự án | Lĩnh vực | Công nghệ | Tóm tắt |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Mạng lưới Agent | Rust · Iroh QUIC · MCP | Binary Rust đơn nhất kết nối mọi máy chạy AI coding agent thành một mạng lưới định danh thống nhất — không cần mở port, không VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Tự động hóa thiết bị | Rust · ADB · 30 MCP Tools | ADB client & screen mirror (`box-mirror`) viết hoàn toàn bằng Rust, nhanh hơn tới **823×** với UI tree có cấu trúc và nhập UTF-8 trực tiếp. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Tự động hóa trình duyệt | Go · Direct CDP · 61 MCP Tools | Lõi tự động hóa trình duyệt bằng Go & MCP server 61 tool qua CDP trực tiếp — nhanh hơn **3,99×** toàn trình (**37,30×** đọc trang), tích hợp anti-detect & `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Lớp điều khiển | *Sắp ra mắt* | Thành phần điều khiển đồng hành trong hệ sinh thái tự động hóa `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Giọng nói / TTS | *Sắp ra mắt* · C++17/ggml · GGUF v3 | Native TTS Engine độc lập đa vai (không adapter model bên thứ ba), tối ưu cho Tiếng Việt 6 thanh điệu và hội thoại. |
| **`creator-studio`** | Studio sản xuất | *Sắp ra mắt* · React 19 · TypeScript | Quản lý sản xuất phim & hoạt hình — nhân vật, thế giới, kịch bản, storyboard, timeline, job render, duyệt bài và xuất bản. |
| **`meta-engine`** | Dữ liệu & Schema động | *Sắp ra mắt* · Go · PostgreSQL · React | Headless Dynamic Schema & Data Engine hỗ trợ đồng bộ DB trực tiếp (`metasync`), sinh OpenAPI 3.1 tức thì, migration an toàn và RBAC chi tiết. |

---

## Chi tiết các dự án

### [`a2a`](https://github.com/bizbox-asia/a2a) — Mạng lưới Agents-to-Agents
Kết nối mọi AI coding agent chạy trên laptop, máy bàn và server thành một mạng lưới định danh duy nhất.
- **Một giao thức, nhiều backend**: OpenCode, Antigravity, Claude Code, Codex, Gemini và mọi stdio MCP client qua chung một điểm cuối A2A.
- **Mạng P2P không cần cấu hình**: Dựa trên Iroh P2P QUIC xuyên NAT (hỗ trợ thêm LAN, SSH tunnel, Tailscale, WireGuard/Headscale và Cloudflare Tunnel).
- **Bảo mật trước tiên**: Bearer token riêng cho từng peer, định danh caller có salt, chế độ phân quyền (`plan` / `safe-auto` / `yolo`) và audit log chuẩn `0600`.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — ADB & Tự động hóa thiết bị thuần Rust
ADB viết lại bằng Rust — phát hành dưới dạng thư viện Rust, CLI, **MCP server 30 công cụ** và trình chiếu màn hình `box-mirror`.
- **Nhanh hơn tới 823×**: Chụp màn hình 720p cached 1.51 ms và chụp UI tree 3.82 ms qua USB.
- **Thiết kế cho AI Agent**: Snapshot UI tree có cấu trúc, thao tác tap/swipe theo node, nhập trực tiếp tiếng Việt có dấu và emoji qua UTF-8 không bị lỗi Telex.

![box-adb — Viết lại ADB bằng Rust. Nhanh hơn tới 823×.](../assets/box-adb-pr-1-benchmark_vi.png)

### [`kite`](https://github.com/bizbox-asia/kite) — Tự động hóa trình duyệt bằng Go & MCP Server 61 Tool
Một binary Go tĩnh duy nhất giao tiếp **WebSocket hoặc Pipe CDP** trực tiếp với Chromium — không Node.js runtime, không chờ mù (`npx -y @bizbox/kite-mcp`).
- **Nhanh hơn cả stack Rust & Node.js**: Nhanh hơn **3,99×** toàn trình (**37,30×** ở bước đọc trang — median **45 ms** vs **1.642 ms**) so với BrowserOS neo (Rust) trên 15 repository GitHub thật, nhờ snapshot cache phía Go và `EvalBatch`.
- **Tích hợp sẵn Anti-detect & `--human-input`**: Tắt `Runtime` domain mặc định (không lộ `Runtime.enable`), đồng bộ UA-CH & `navigator.platform`, chặn rò rỉ WebRTC qua proxy, profile `kite-profile.json` fail-closed và quỹ đạo chuột cubic-eased.
- **Chờ DOM ổn định không đoán mò & 61 MCP tool**: Theo dõi mutation counter ngay trong trang thay cho `sleep()` cố định, kết hợp `act` một call, `read`/`snapshot` phân trang, ref xuyên Shadow DOM/iframe và cô lập đường dẫn bằng `os.Root`.

![Kite (Go) vs BrowserOS neo (Rust) — Benchmark thực tế qua MCP](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Sắp ra mắt*
Lớp điều khiển đồng hành cho hệ sinh thái `box-*`. Kho mã nguồn đã được khởi tạo — thông tin chi tiết và bản phát hành sẽ cập nhật sớm.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — Native Multi-Speaker TTS Engine (*Sắp ra mắt*)
Native TTS Engine độc lập, **không dùng adapter model bên thứ ba** và không cần PyTorch/Triton ở production, xây dựng trên một kiến trúc lõi thống nhất **`BizVoice AR-CALM-Vocos`** chuẩn GGUF v3 (2 cỡ `Lite` ~114M & `Pro` ~400M–500M).
- **Chạy xuyên suốt mọi phần cứng**: Từ **CPU văn phòng RAM 2 GB** (`AVX2` không VNNI) và **GPU Pascal (`GTX 1080 Ti`)** tới GPU hiện đại qua worker C++17/`ggml` cùng HTTP + WebSocket streaming.
- **Tiếng Việt 6 thanh điệu & chuẩn phát sóng**: Hỗ trợ EN-VI code-switching, hội thoại đa vai (`stereo_split`), và true-peak limiter `-1.0 dBTP` cam kết 0 clip.
- **100% sạch bản quyền thương mại**: Kiểm toán `bundle_manifest.json` fail-closed và 13 hard guardrails chỉ cho phép tài sản Apache 2.0 / MIT / CC0.

> 🎬 **Video Demo Giọng Đọc Đa Vai 5 Phút (9:16):** [Xem `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Tải trực tiếp](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — Studio Quản lý Sản xuất Phim & Hoạt hình (*Sắp ra mắt*)
Không gian quản lý sản xuất toàn diện (`@bizbox/creator-studio`) xây dựng với **React 19, Vite 8, TypeScript và Tailwind CSS v4**.
- **Quy trình sản xuất khép kín**: Các module theo kiến trúc VSA cho brief, kịch bản, nhân vật, thế giới, moodboard, storyboard, tài nguyên, timeline, job render, review và xuất bản.
- **Hệ thống thiết kế & AI**: Sử dụng `@bizbox/design-system` (kiểm định tương phản WCAG AA trên 8 preset × 2 mode), `@tanstack/react-router` và tích hợp trợ lý AI qua `creator-svc`.

### `meta-engine` — Headless Dynamic Schema & Data Engine (*Sắp ra mắt*)
Nền tảng metadata và dữ liệu động độc lập xây dựng với **Go, PostgreSQL và React**.
- **Pluggable DataSource & `metasync`**: Cắm trực tiếp vào cơ sở dữ liệu PostgreSQL sẵn có mà không ép sửa bảng cũ, tự động sinh REST API + OpenAPI 3.1.
- **Quản lý phiên bản Schema an toàn**: Luồng `Draft → Diff → Safe Migration Preview → Publish → Rollback`, xác thực kép, phân quyền RBAC tới từng trường/dòng và webhook outbox.

---

## Công cụ & Mã nguồn mở khác

- **[`store`](https://github.com/bizbox-asia/store)** — Lớp trừu tượng hóa SQL đa nhà cung cấp cho Go (PostgreSQL, MySQL, SQL Server, BadgerKV) theo mẫu repository tổng quát.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)** — Go MCP server đơn binary tốc độ cao cho Plane REST API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)** — Công cụ phân tích dung lượng ổ đĩa tốc độ cao đa nền tảng và trình duyệt file tương tác trên terminal viết bằng Go (đạt tới **372k ops/sec** trên macOS qua `getdirentries64`).

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz — Linh vật BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
