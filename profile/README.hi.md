<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> की ओर से डेवलपर टूल्स, एजेंट नेटवर्किंग, डिवाइस व ब्राउज़र ऑटोमेशन, स्पीच सिंथेसिस और प्रोडक्शन सॉफ्टवेयर।
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <b>हिन्दी</b> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## मुख्य प्रोजेक्ट्स

| प्रोजेक्ट | डोमेन | स्टैक | सारांश |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | एजेंट नेटवर्क | Rust · Iroh · MCP | बिना ओपन पोर्ट या VPN के विभिन्न मशीनों के AI कोडिंग एजेंट्स को एक साझा नेटवर्क में जोड़ता है। |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | डिवाइस ऑटोमेशन | Rust · ADB · MCP | Rust और AI एजेंट्स से Android डिवाइस को नियंत्रित और मिरर करें, मानक `adb` से **823× तक तेज़**, सीधे UTF-8 इनपुट के साथ। |
| **[`kite`](https://github.com/bizbox-asia/kite)** | ब्राउज़र ऑटोमेशन | Go · CDP · MCP | AI एजेंट्स के लिए Go ब्राउज़र ऑटोमेशन और 61-टूल MCP सर्वर, एंटी-डिटेक्शन सहित **3.99× तेज़**। |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | कंट्रोल लेयर | *जल्द आ रहा है* | `box-*` डिवाइस ऑटोमेशन टूल्स के लिए सहचर नियंत्रण लेयर। |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | स्पीच / TTS | *जल्द आ रहा है* · Rust · C++17 · WebGPU | ऑफलाइन और सर्वर उपयोग के लिए कॉम्पैक्ट (**92.1 MB**) TTS इंजन, 6-टोन वियतनामी और संवाद के लिए उपयुक्त। |
| **`creator-studio`** | प्रोडक्शन स्टूडियो | *जल्द आ रहा है* · React · TypeScript | फ़िल्म और एनिमेशन टीमों के लिए स्क्रिप्ट, स्टोरीबोर्ड से लेकर रेंडर और पब्लिशिंग तक का वर्कस्पेस। |
| **`meta-engine`** | डेटा और स्कीमा | *जल्द आ रहा है* · Go · PostgreSQL · React | मौजूदा PostgreSQL डेटाबेस से जुड़कर REST API, डॉक्यूमेंटेशन और एक्सेस नियम स्वतः तैयार करता है। |

---

## प्रोजेक्ट विवरण

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents नेटवर्क
लैपटॉप, डेस्कटॉप और सर्वर पर चल रहे AI कोडिंग एजेंट्स को एक साझा नेटवर्क में जोड़ता है। बिना पोर्ट फॉरवर्डिंग या VPN के OpenCode, Antigravity, Claude Code, Codex, Gemini और मानक MCP क्लाइंट्स को सपोर्ट करता है।

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Rust ADB और Android ऑटोमेशन
Rust लाइब्रेरी, CLI, **30-टूल MCP सर्वर** और `box-mirror` स्क्रीन मिरर प्रदान करता है। USB से 720p स्क्रीनशॉट 1.51 ms और UI स्नैपशॉट 3.82 ms में लेता है (**823× तक तेज़**), और सीधे UTF-8 टेक्स्ट टाइप करता है।

![box-adb](../assets/box-adb-pr-1-benchmark_hi.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go ब्राउज़र ऑटोमेशन और 61 MCP टूल्स
स्क्रिप्ट और AI एजेंट्स के लिए सीधे Chromium को नियंत्रित करने वाला एकल Go बाइनरी (`npx -y @bizbox/kite-mcp`)। BrowserOS neo की तुलना में एंड-टू-एंड **3.99× तेज़** (पेज रीड **37.30× तेज़**) है और इसमें एंटी-डिटेक्ट, स्वाभाविक इनपुट व 61 MCP टूल्स शामिल हैं।

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*जल्द आ रहा है*)
`box-*` ऑटोमेशन इकोसिस्टम के लिए सहचर नियंत्रण लेयर।

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): नेटिव मल्टी-स्पीकर TTS इंजन (*जल्द आ रहा है*)
Rust और C++17 में बना कॉम्पैक्ट (**92.1 MB**) टेक्स्ट-टू-स्पीच इंजन, जिसके लिए प्रोडक्शन में Python या PyTorch की आवश्यकता नहीं है ([voice.bizbox.asia](https://voice.bizbox.asia))। यह 6-टोन वियतनामी, अंग्रेज़ी-वियतनामी मिश्रण और मल्टी-स्पीकर संवाद के साथ ऑडियो और सबटाइटल एक्सपोर्ट करता है; CPU पर **0.45 s** में लोड होता है, GTX 1080 Ti पर **11.5x** रियल-टाइम गति देता है, WebGPU/WebAssembly से ब्राउज़र में चलता है तथा OpenAI-संगत REST API, WebSocket और MCP सर्वर उपलब्ध कराता है।

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**5-मिनट मल्टी-स्पीकर वॉइस डेमो (9:16):** [`bizvoice-demo-5min.mp4` देखें](../assets/bizvoice-demo-5min.mp4) ([सीधा डाउनलोड](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: फ़िल्म और एनिमेशन प्रोडक्शन स्टूडियो (*जल्द आ रहा है*)
स्क्रिप्ट, पात्र, स्टोरीबोर्ड, टाइमलाइन, रेंडर जॉब्स, रिव्यू और पब्लिशिंग को एक स्थान पर प्रबंधित करने का वर्कस्पेस।

### `meta-engine`: हेडलेस डायनामिक स्कीमा और डेटा इंजन (*जल्द आ रहा है*)
टेबल बदले बिना मौजूदा PostgreSQL डेटाबेस से जुड़कर REST API, OpenAPI दस्तावेज़, सुरक्षित माइग्रेशन और भूमिका-आधारित एक्सेस नियंत्रण प्रदान करता है।

---

## अन्य ओपन सोर्स टूल्स

- **[`store`](https://github.com/bizbox-asia/store)**: PostgreSQL, MySQL, SQL Server और BadgerKV के लिए Go की एकीकृत SQL लेयर।
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: API के माध्यम से Plane प्रोजेक्ट्स और कार्य प्रबंधित करने के लिए एकल-बाइनरी Go MCP सर्वर।
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Go में लिखा क्रॉस-प्लेटफ़ॉर्म डिस्क उपयोग विश्लेषक और टर्मिनल फ़ाइल एक्सप्लोरर।

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent शुभंकर" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
