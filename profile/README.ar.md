<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  بنية تحتية معيارية، شبكات وكلاء، أتمتة أجهزة ومتصفحات، تركيب صوتي أصيل، واستوديوهات إنتاج من <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <b>العربية</b> · <a href="./README.th.md">ไทย</a>
</p>

---

## المشاريع الأساسية

| المشروع | المجال | التقنية | الملخص |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | ملف Rust تنفيذي واحد يربط أجهزة وكلاء البرمجة بالذكاء الاصطناعي في شبكة A2A موحدة — دون منافذ مفتوحة أو VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | عميل ADB وعكس شاشة (`box-mirror`) بلغة Rust خالصة، أسرع حتى **823×** مع شجرة UI وإدخال UTF-8 مباشر. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | نواة أتمتة متصفحات فائقة السرعة بلغة Go وخادم MCP يضم 61 أداة عبر CDP مباشر — أسرع **3.99×** من البداية للنهاية (**37.30×** في قراءة الصفحات)، مع التخفي و`--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *قريباً* | طبقة تحكم مرافقة ضمن منظومة أتمتة `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *قريباً* · C++17/ggml · GGUF v3 | محرك TTS أصيل مستقل متعدد المتحدثين (دون محولات خارجية)، محسّن للغة الفيتنامية ذات 6 نغمات والحوارات. |
| **`creator-studio`** | Production Studio | *قريباً* · React 19 · TypeScript | منصة إدارة إنتاج الرسوم المتحركة والأفلام — الشخصيات، العوالم، النصوص، القصص المصورة، الجداول الزمنية والنشر. |
| **`meta-engine`** | Dynamic Data & Schema | *قريباً* · Go · PostgreSQL · React | محرك مخططات وبيانات ديناميكية مع مزامنة PostgreSQL (`metasync`) وOpenAPI 3.1 فوري وترحيلات آمنة وRBAC. |

---

## نظرة عامة على المشاريع

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents Mesh
ملف Rust تنفيذي واحد يربط أجهزة وكلاء البرمجة بالذكاء الاصطناعي في شبكة A2A موحدة — دون منافذ مفتوحة أو VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — Pure-Rust ADB & Device Automation
عميل ADB وعكس شاشة (`box-mirror`) بلغة Rust خالصة، أسرع حتى **823×** مع شجرة UI وإدخال UTF-8 مباشر.

![box-adb](../assets/box-adb-pr-1-benchmark_ar.png)

### [`kite`](https://github.com/bizbox-asia/kite) — Go Browser Automation & 61-Tool MCP Server
ملف Go تنفيذي ثابت واحد يتواصل مباشرة مع Chromium عبر **WebSocket أو Pipe CDP** دون Node.js أو انتظار عشوائي — أسرع **3.99×** من البداية للنهاية (**37.30×** في قراءة الصفحات)، مع حماية مدمجة ضد الكشف، و`--human-input`، واستقرار DOM ذكي، و61 أداة MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *قريباً*
طبقة تحكم مرافقة ضمن منظومة أتمتة `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — Native Multi-Speaker TTS Engine (*قريباً*)
محرك TTS أصيل مستقل متعدد المتحدثين (دون محولات خارجية)، محسّن للغة الفيتنامية ذات 6 نغمات والحوارات.

🎬 **عرض صوتي متعدد المتحدثين لمدة 5 دقائق (9:16):** [مشاهدة `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([رابط مباشر](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — Animation & Film Production Studio (*قريباً*)
منصة إدارة إنتاج الرسوم المتحركة والأفلام — الشخصيات، العوالم، النصوص، القصص المصورة، الجداول الزمنية والنشر.

### `meta-engine` — Headless Dynamic Schema & Data Engine (*قريباً*)
محرك مخططات وبيانات ديناميكية مع مزامنة PostgreSQL (`metasync`) وOpenAPI 3.1 فوري وترحيلات آمنة وRBAC.

---

## أدوات ومشاريع مفتوحة المصدر أخرى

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
