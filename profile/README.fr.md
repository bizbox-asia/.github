<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Outils d'infrastructure, maillages d'agents, automatisation d'appareils et de navigateurs, synthèse vocale native et studios de production par <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <b>Français</b> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Projets principaux

| Projet | Domaine | Stack | Résumé |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Agent Mesh | Rust · Iroh QUIC · MCP | Binaire Rust unique reliant vos machines d'agents AI en un maillage A2A nommé, sans ports ouverts ni VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Device Automation | Rust · ADB · 30 MCP Tools | Client ADB et miroir (`box-mirror`) en Rust pur, jusqu'à **823× plus rapide**, avec arbre UI structuré et UTF-8 direct. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Browser Automation | Go · Direct CDP · 61 MCP Tools | Cœur d'automatisation navigateur en Go et serveur MCP 61 outils sur CDP direct, **3,99× plus rapide** de bout en bout (**37,30×** en lecture), avec anti-détection et `--human-input`. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Control Layer | *Bientôt disponible* | Couche de contrôle compagnon pour les outils `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Native Speech / TTS | *Bientôt disponible* · Rust · C++17 · GGUF v3 | Moteur TTS natif en Rust et C++17 (`v0.3.3`, **92.1 MB** GGUF v3) pour le vietnamien à 6 tons, les dialogues, WebGPU/WASM et GTX 1080 Ti `sm_61`. |
| **`creator-studio`** | Production Studio | *Bientôt disponible* · React 19 · TypeScript | Gestion de production d'animation et de film : scripts, personnages, mondes, storyboards, timelines, rendus et publication. |
| **`meta-engine`** | Dynamic Data & Schema | *Bientôt disponible* · Go · PostgreSQL · React | Moteur headless de schémas et données dynamiques avec `metasync`, OpenAPI 3.1, migrations sûres et RBAC. |

---

## Présentation des projets

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents Mesh
Binaire Rust unique reliant vos machines d'agents AI en un maillage A2A nommé, sans ports ouverts ni VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): Pure-Rust ADB & Device Automation
Client ADB et miroir (`box-mirror`) en Rust pur, jusqu'à **823× plus rapide**, avec arbre UI structuré et UTF-8 direct.

![box-adb](../assets/box-adb-pr-1-benchmark_fr.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go Browser Automation & 61-Tool MCP Server
Binaire Go statique unique dialoguant en **WebSocket ou Pipe CDP** directement avec Chromium sans Node.js ni attentes fixes, **3,99× plus rapide** de bout en bout (**37,30×** en lecture de page), avec anti-détection intégrée, `--human-input`, attente DOM par mutations et 61 outils MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Bientôt disponible*)
Couche de contrôle compagnon pour l'écosystème `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Native Multi-Speaker TTS Engine (*Bientôt disponible*, `v0.3.3`)
Moteur TTS natif en Rust et C++17/`ggml` (`Formula C-Flow v2`) sans adaptateur tiers ni PyTorch ou Triton en production ([voice.bizbox.asia](https://voice.bizbox.asia)). Regroupe 50 voix dans un fichier GGUF v3 de **92.1 MB** avec décodeur FP32 Stateful 320 ms Vocos 24 kHz (erreur `0.00000000`), charge à froid sur CPU en **0.45 s**, atteint **0.087 RTF** (**11.5x** temps réel) sur GTX 1080 Ti (`sm_61`) et des noyaux AVX2 `I2_S` jusqu'à **6.00×** plus rapides. Inclut `bizvoice-rs`, `bizvoice-server` (Axum HTTP + WS `/v1/tts/stream` avec annulation barge-in), `bizvoice-mcp` et `bizvoice-wasm` (WASM SIMD128 + WebGPU), limiteur `-1.0 dBTP` (0 écrêtage) et vérification SHA-256 via `bundle_manifest.json`.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

**Démo vocale multi-locuteurs 5 min (9:16) :** [Voir `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Lien direct](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Animation & Film Production Studio (*Bientôt disponible*)
Gestion de production d'animation et de film : scripts, personnages, mondes, storyboards, timelines, rendus et publication.

### `meta-engine`: Headless Dynamic Schema & Data Engine (*Bientôt disponible*)
Moteur headless de schémas et données dynamiques avec `metasync`, OpenAPI 3.1, migrations sûres et RBAC.

---

## Autres outils et open source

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
