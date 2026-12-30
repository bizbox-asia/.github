<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Nền tảng vững. Tăng trưởng bền." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Nền tảng vững. Tăng trưởng bền.</h3>

<p align="center">
  Công cụ hạ tầng, mạng lưới agent, tự động hóa thiết bị và trình duyệt, tổng hợp giọng nói và phần mềm quản lý sản xuất từ <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <b>Tiếng Việt</b> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Các dự án cốt lõi

| Dự án | Lĩnh vực | Công nghệ | Tóm tắt |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Mạng lưới Agent | Rust · Iroh · MCP | Kết nối các AI coding agent trên nhiều máy tính thành một mạng chung, không cần mở port hay VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Tự động hóa thiết bị | Rust · ADB · MCP | Điều khiển và chiếu màn hình Android bằng Rust cho lập trình viên và AI agent, nhanh hơn tới **823×** so với `adb` gốc. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Tự động hóa trình duyệt | Go · CDP · MCP | Công cụ điều khiển trình duyệt bằng Go và MCP server 61 công cụ cho AI agent, nhanh hơn **3,99×** toàn trình. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Lớp điều khiển | *Sắp ra mắt* | Lớp điều khiển đồng hành cho bộ công cụ tự động hóa `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Giọng nói / TTS | *Sắp ra mắt* · Rust · C++17 · WebGPU | Engine đọc văn bản gọn nhẹ (**92.1 MB**) chạy offline và server, tối ưu cho Tiếng Việt 6 thanh điệu và hội thoại nhiều người. |
| **`creator-studio`** | Studio sản xuất | *Sắp ra mắt* · React · TypeScript | Không gian quản lý sản xuất phim và hoạt hình, từ kịch bản, storyboard đến render và xuất bản. |
| **`meta-engine`** | Dữ liệu & Schema | *Sắp ra mắt* · Go · PostgreSQL · React | Nền tảng kết nối trực tiếp PostgreSQL sẵn có để tự tạo REST API, tài liệu OpenAPI và phân quyền chi tiết. |

---

## Chi tiết các dự án

### [`a2a`](https://github.com/bizbox-asia/a2a): Mạng lưới Agents-to-Agents
Kết nối các AI coding agent đang chạy trên laptop, máy bàn và server thành một mạng chung.
- **Tương thích nhiều công cụ**: Hỗ trợ OpenCode, Antigravity, Claude Code, Codex, Gemini và mọi MCP client qua một điểm kết nối duy nhất.
- **Chạy mọi nơi**: Các máy giao tiếp trực tiếp không cần mở port hay VPN, kèm cơ chế phân quyền và nhật ký kiểm tra.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Tự động hóa thiết bị Android bằng Rust
Bộ công cụ điều khiển Android gồm thư viện Rust, CLI, **MCP server 30 công cụ** và trình chiếu màn hình `box-mirror`.
- **Phản hồi cực nhanh**: Chụp màn hình 720p trong 1.51 ms và lấy cấu trúc giao diện trong 3.82 ms qua USB (nhanh hơn tới **823×**).
- **Thao tác chính xác**: Đọc thành phần màn hình, chạm/vuốt theo đúng nút và nhập trực tiếp tiếng Việt có dấu cùng emoji.

![box-adb: Viết lại ADB bằng Rust. Nhanh hơn tới 823×.](../assets/box-adb-pr-1-benchmark_vi.png)

### [`kite`](https://github.com/bizbox-asia/kite): Tự động hóa trình duyệt bằng Go & 61 công cụ MCP
Một file thực thi Go duy nhất điều khiển trực tiếp Chromium cho script và AI agent (`npx -y @bizbox/kite-mcp`).
- **Tốc độ cao**: Hoàn thành tác vụ toàn trình nhanh hơn **3,99×** (đọc trang nhanh hơn **37,30×**) so với BrowserOS neo.
- **Chạy ổn định trên web thực tế**: Tích hợp chống phát hiện bot, thao tác chuột phím tự nhiên, chờ trang tải thông minh và 61 công cụ MCP.

![Kite (Go) vs BrowserOS neo (Rust): Benchmark thực tế qua MCP](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Sắp ra mắt*)
Lớp điều khiển đồng hành cho hệ sinh thái tự động hóa `box-*`. Chi tiết và bản phát hành sẽ được cập nhật sớm.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Engine đọc văn bản đa giọng nói (*Sắp ra mắt*)
Engine TTS độc lập dung lượng chỉ **92.1 MB**, xây dựng bằng Rust và C++17, không cần Python hay PyTorch khi chạy thực tế ([voice.bizbox.asia](https://voice.bizbox.asia)).
- **Giọng Tiếng Việt tự nhiên và hội thoại**: Đọc chuẩn 6 thanh điệu, đọc xen kẽ Anh-Việt, dựng hội thoại nhiều vai kèm file âm thanh và phụ đề.
- **Chạy tốt trên phần cứng phổ thông**: Nạp model trên CPU chỉ mất **0.45 s**, đạt tốc độ **11.5x** thời gian thực trên GTX 1080 Ti và chạy trực tiếp trên trình duyệt qua WebGPU/WASM.
- **Sẵn sàng tích hợp**: Có sẵn REST API chuẩn OpenAI, WebSocket phát trực tiếp thời gian thực, MCP server và chỉ dùng tài nguyên mở an toàn cho thương mại.

![BizBox x Biz Voice Benchmark 92.1 MB Native Vietnamese TTS](../assets/bizvoice-pr-benchmark.png)

> **Video Demo Giọng Đọc Đa Vai 5 Phút (9:16):** [Xem `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Tải trực tiếp](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Studio Quản lý Sản xuất Phim & Hoạt hình (*Sắp ra mắt*)
Không gian làm việc cho đội ngũ sản xuất phim và hoạt hình để quản lý kịch bản, nhân vật, storyboard, timeline, tác vụ render, duyệt bài và xuất bản tập trung.

### `meta-engine`: Nền tảng API & Schema động (*Sắp ra mắt*)
Kết nối thẳng vào cơ sở dữ liệu PostgreSQL có sẵn mà không phải sửa bảng cũ, tự động tạo REST API, tài liệu OpenAPI, cập nhật schema an toàn và phân quyền chi tiết.

---

## Công cụ & Mã nguồn mở khác

- **[`store`](https://github.com/bizbox-asia/store)**: Thư viện truy vấn SQL thống nhất cho Go, hỗ trợ PostgreSQL, MySQL, SQL Server và BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: MCP server viết bằng Go giúp AI agent thao tác trực tiếp với Plane qua API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Công cụ phân tích dung lượng ổ đĩa và duyệt file trên terminal viết bằng Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, linh vật BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Nền tảng vững. Tăng trưởng bền.
</p>
