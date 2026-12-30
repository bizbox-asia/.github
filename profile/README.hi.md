<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> की ओर से इन्फ्रास्ट्रक्चर टूल्स, एजेंट मेश, डिवाइस और ब्राउज़र ऑटोमेशन, नेटिव स्पीच सिंथेसिस और प्रोडक्शन स्टूडियो।
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <b>हिन्दी</b> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## मुख्य प्रोजेक्ट्स

| प्रोजेक्ट | डोमेन | स्टैक | सारांश |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | एकल Rust बाइनरी जो AI कोडिंग एजेंट्स की मशीनों को बिना ओपन पोर्ट या VPN के एक नेम्ड A2A मेश में जोड़ती है। |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | शुद्ध Rust ADB क्लाइंट व स्क्रीन मिरर (`box-mirror`), **823× तक तेज़**, स्ट्रक्चर्ड UI ट्री और सीधे UTF-8 इनपुट के साथ। |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | डायरेक्ट CDP पर Go ब्राउज़र ऑटोमेशन कोर और 61-टूल MCP सर्वर, एंड-टू-एंड **3.99× तेज़** (पेज रीड **37.30× तेज़**), एंटी-डिटेक्ट और `--human-input` सहित। |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *जल्द आ रहा है* | `box-*` टूल्स के लिए सहचर नियंत्रण लेयर। |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *जल्द आ रहा है* · Rust · C++17 · GGUF v3 | Rust और C++17 नेटिव TTS इंजन (`v0.3.3`, **92.1 MB** GGUF v3), 6-टोन वियतनामी, मल्टी-स्पीकर संवाद, WebGPU/WASM और GTX 1080 Ti `sm_61` के लिए। |
| **`creator-studio`** | Production Studio | *जल्द आ रहा है* · React 19 · TypeScript | एनिमेशन और फ़िल्म प्रोडक्शन प्रबंधन: स्क्रिप्ट, पात्र, संसार, स्टोरीबोर्ड, टाइमलाइन, रेंडर जॉब्स और पब्लिशिंग। |
| **`meta-engine`** | Dynamic Data & Schema | *जल्द आ रहा है* · Go · PostgreSQL · React | हेडलेस डायनामिक स्कीमा और डेटा इंजन (`metasync`, OpenAPI 3.1, सुरक्षित माइग्रेशन और RBAC)। |

---

## प्रोजेक्ट विवरण

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
एकल Rust बाइनरी जो AI कोडिंग एजेंट्स की मशीनों को बिना ओपन पोर्ट या VPN के एक नेम्ड A2A मेश में जोड़ती है।

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
शुद्ध Rust ADB क्लाइंट व स्क्रीन मिरर (`box-mirror`), **823× तक तेज़**, स्ट्रक्चर्ड UI ट्री और सीधे UTF-8 इनपुट के साथ।

![box-adb](../assets/box-adb-pr-1-benchmark_hi.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
एकल स्टैटिक Go बाइनरी जो Node.js या फिक्स्ड स्लीप के बिना **WebSocket या Pipe CDP** के ज़रिए सीधे Chromium से बात करता है, एंड-टू-एंड **3.99× तेज़** (पेज रीड **37.30× तेज़**), बिल्ट-इन एंटी-डिटेक्ट, `--human-input`, म्यूटेशन-आधारित DOM सेटल और 61 MCP टूल्स के साथ।

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*जल्द आ रहा है*)
`box-*` ऑटोमेशन इकोसिस्टम के लिए सहचर नियंत्रण लेयर।

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*जल्द आ रहा है*, `v0.3.3`)
Rust और C++17/`ggml` में बना नेटिव TTS इंजन (`Formula C-Flow v2`), जिसमें कोई थर्ड-पार्टी अडैप्टर या प्रोडक्शन में PyTorch/Triton नहीं है ([voice.bizbox.asia](https://voice.bizbox.asia))। सिंगल **92.1 MB** GGUF v3 बंडल में 50 वॉइस और FP32 Stateful 320 ms Vocos 24 kHz डिकोडर (`0.00000000` एरर) शामिल हैं; CPU पर **0.45 s** में लोड होता है, GTX 1080 Ti (`sm_61`) पर **0.087 RTF** (**11.5x** रियल-टाइम) देता है और AVX2 `I2_S` कर्नेल **6.00×** तक तेज़ हैं। इसमें `bizvoice-rs`, `bizvoice-server` (Axum HTTP + WS `/v1/tts/stream` barge-in कैंसल सहित), `bizvoice-mcp`, `bizvoice-wasm` (WASM SIMD128 + WebGPU), `-1.0 dBTP` लिमिटर (0 क्लिपिंग) और `bundle_manifest.json` SHA-256 सत्यापन शामिल हैं।

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**5-मिनट मल्टी-स्पीकर वॉइस डेमो (9:16):** [`bizvoice-demo-5min.mp4` देखें](../assets/bizvoice-demo-5min.mp4) ([सीधा डाउनलोड](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Animation & Film Production Studio (*जल्द आ रहा है*)
एनिमेशन और फ़िल्म प्रोडक्शन प्रबंधन: स्क्रिप्ट, पात्र, संसार, स्टोरीबोर्ड, टाइमलाइन, रेंडर जॉब्स और पब्लिशिंग।

### `meta-engine`: Headless Dynamic Schema & Data Engine (*जल्द आ रहा है*)
हेडलेस डायनामिक स्कीमा और डेटा इंजन (`metasync`, OpenAPI 3.1, सुरक्षित माइग्रेशन और RBAC)।

---

## अन्य ओपन सोर्स टूल्स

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
