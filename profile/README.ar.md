<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  أدوات للمطورين، شبكات وكلاء، أتمتة الأجهزة والمتصفحات، تركيب صوتي، وبرامج إدارة إنتاج من <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <b>العربية</b> · <a href="./README.th.md">ไทย</a>
</p>

---

## المشاريع الأساسية

| المشروع | المجال | التقنية | الملخص |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | شبكة الوكلاء | Rust · Iroh · MCP | يربط وكلاء البرمجة بالذكاء الاصطناعي عبر أجهزتك في شبكة مشتركة دون فتح منافذ أو VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | أتمتة الأجهزة | Rust · ADB · MCP | يتحكم بأجهزة Android ويعكس شاشتها من Rust والوكلاء، أسرع حتى **823×** من `adb` مع إدخال UTF-8 مباشر. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | أتمتة المتصفح | Go · CDP · MCP | نواة أتمتة متصفحات بلغة Go وخادم MCP يضم 61 أداة، أسرع **3.99×** مع حماية مدمجة ضد الكشف. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | طبقة التحكم | *قريباً* | طبقة تحكم مرافقة لأدوات أتمتة `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | الصوت / TTS | *قريباً* · Rust · C++17 · WebGPU | محرك تحويل نص إلى كلام مدمج (**92.1 MB**) للعمل محلياً وعلى الخوادم باللغة الفيتنامية والحوارات. |
| **`creator-studio`** | استوديو الإنتاج | *قريباً* · React · TypeScript | مساحة عمل لإدارة إنتاج الأفلام والرسوم المتحركة من النصوص والقصص المصورة حتى التصيير والنشر. |
| **`meta-engine`** | البيانات والمخططات | *قريباً* · Go · PostgreSQL · React | يتصل بقواعد PostgreSQL الحالية لتوليد واجهات REST ووثائق وصلاحيات وصول تلقائياً. |

---

## نظرة عامة على المشاريع

### [`a2a`](https://github.com/bizbox-asia/a2a): شبكة Agents-to-Agents
يربط وكلاء البرمجة على الحواسيب المحمولة والمكتبية والخوادم في شبكة واحدة. يدعم OpenCode وAntigravity وClaude Code وCodex وGemini وعملاء MCP القياسيين دون توجيه منافذ أو VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): أتمتة Android بلغة Rust
يوفر مكتبة Rust وواجهة سطر أوامر وخادم **MCP يضم 30 أداة** وعكس الشاشة `box-mirror`. يلتقط شاشة 720p خلال 1.51 ms وبنية الواجهة خلال 3.82 ms (أسرع حتى **823×**)، مع نقر دقيق وإدخال UTF-8 مباشر.

![box-adb](../assets/box-adb-pr-1-benchmark_ar.png)

### [`kite`](https://github.com/bizbox-asia/kite): أتمتة المتصفح بلغة Go و61 أداة MCP
ملف تنفيذي واحد بلغة Go يتحكم في Chromium مباشرة للسكربتات ووكلاء الذكاء الاصطناعي (`npx -y @bizbox/kite-mcp`). أسرع **3.99×** إجمالاً (**37.30×** في قراءة الصفحات) من BrowserOS neo، مع مقاومة الكشف وإدخال طبيعي و61 أداة MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*قريباً*)
طبقة تحكم مرافقة لمنظومة أتمتة `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): محرك TTS متعدد المتحدثين (*قريباً*)
محرك تحويل نص إلى كلام مدمج (**92.1 MB**) مبني بلغة Rust وC++17 دون الحاجة إلى Python أو PyTorch في الإنتاج ([voice.bizbox.asia](https://voice.bizbox.asia)). يدعم اللغة الفيتنامية ذات 6 نغمات والمزج مع الإنجليزية والحوارات مع تصدير الصوت والترجمة، ويبدأ على المعالج خلال **0.45 s** ويصل إلى **11.5x** بالزمن الحقيقي على GTX 1080 Ti ويعمل في المتصفح عبر WebGPU وWebAssembly مع API متوافق مع OpenAI وWebSocket وخادم MCP.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**عرض صوتي متعدد المتحدثين لمدة 5 دقائق (9:16):** [مشاهدة `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([رابط مباشر](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: استوديو إنتاج الأفلام والرسوم المتحركة (*قريباً*)
مساحة موحدة لإدارة النصوص والشخصيات والقصص المصورة والجداول الزمنية ومهام التصيير والمراجعة والنشر.

### `meta-engine`: محرك البيانات والمخططات الديناميكية (*قريباً*)
يتصل مباشرة بقواعد PostgreSQL القائمة دون إعادة كتابة الجداول لتوليد واجهات REST ووثائق OpenAPI والترحيلات الآمنة والتحكم في الصلاحيات.

---

## أدوات ومشاريع مفتوحة المصدر أخرى

- **[`store`](https://github.com/bizbox-asia/store)**: طبقة SQL موحدة للغة Go تدعم PostgreSQL وMySQL وSQL Server وBadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: خادم MCP بلغة Go لإدارة مشاريع ومهام Plane عبر API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: أداة لتحليل مساحة القرص وتصفح الملفات في الطرفية بلغة Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz، تميمة BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
