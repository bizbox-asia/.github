<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Outils développeur, réseaux d'agents, automatisation mobile et navigateur, synthèse vocale et studios de production par <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <b>Français</b> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Projets principaux

| Projet | Domaine | Stack | Résumé |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Réseau d'Agents | Rust · Iroh · MCP | Relie vos agents de code AI entre plusieurs machines dans un réseau partagé sans ports ouverts ni VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Automatisation Mobile | Rust · ADB · MCP | Pilote et reflète des appareils Android depuis Rust et des agents AI, jusqu'à **823× plus rapide** qu'`adb`, avec saisie UTF-8 directe. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Automatisation Web | Go · CDP · MCP | Moteur Go et serveur MCP 61 outils pour piloter Chromium, **3,99× plus rapide** avec anti-détection intégrée. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Couche de Contrôle | *Bientôt disponible* | Couche de contrôle compagnon pour les outils `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Voix / TTS | *Bientôt disponible* · Rust · C++17 · WebGPU | Moteur TTS léger (**92.1 MB**) en local et sur serveur, optimisé pour le vietnamien à 6 tons et les dialogues. |
| **`creator-studio`** | Studio de Production | *Bientôt disponible* · React · TypeScript | Espace de gestion de production film et animation, du scénario et storyboard au rendu et à la publication. |
| **`meta-engine`** | Données & Schémas | *Bientôt disponible* · Go · PostgreSQL · React | Se connecte aux bases PostgreSQL existantes pour générer des API REST, de la documentation et des droits d'accès. |

---

## Présentation des projets

### [`a2a`](https://github.com/bizbox-asia/a2a): Réseau Agents-to-Agents
Relie vos agents de code AI sur portables, postes fixes et serveurs dans un réseau partagé. Compatible avec OpenCode, Antigravity, Claude Code, Codex, Gemini et les clients MCP standard sans redirection de ports ni VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB et Automatisation Android en Rust
Fournit une bibliothèque Rust, un CLI, un **serveur MCP de 30 outils** et le miroir d'écran `box-mirror`. Capture l'écran 720p en 1.51 ms et l'arbre UI en 3.82 ms (jusqu'à **823× plus rapide**), avec actions ciblées et saisie UTF-8 directe.

![box-adb](../assets/box-adb-pr-1-benchmark_fr.png)

### [`kite`](https://github.com/bizbox-asia/kite): Automatisation Web en Go et 61 Outils MCP
Binaire Go unique pilotant Chromium directement pour scripts et agents AI (`npx -y @bizbox/kite-mcp`). **3,99× plus rapide** de bout en bout (**37,30×** en lecture de page) que BrowserOS neo, avec anti-détection, saisie naturelle et 61 outils MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Bientôt disponible*)
Couche de contrôle compagnon pour l'écosystème `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Moteur TTS Multi-Locuteurs (*Bientôt disponible*)
Moteur de synthèse vocale compact (**92.1 MB**) en Rust et C++17 sans Python ni PyTorch en production ([voice.bizbox.asia](https://voice.bizbox.asia)). Prend en charge le vietnamien à 6 tons, l'alternance anglais-vietnamien et les dialogues multi-locuteurs avec export audio et sous-titres. Charge sur CPU en **0.45 s**, atteint **11.5x** le temps réel sur GTX 1080 Ti, fonctionne dans le navigateur via WebGPU/WebAssembly et expose une API REST compatible OpenAI, WebSocket et serveur MCP.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**Démo vocale multi-locuteurs 5 min (9:16) :** [Voir `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Lien direct](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Studio de Production Film & Animation (*Bientôt disponible*)
Espace unifié pour gérer scénarios, personnages, storyboards, timelines, rendus, validations et publication.

### `meta-engine`: Moteur de Schémas & Données Dynamiques (*Bientôt disponible*)
Se connecte directement aux bases PostgreSQL existantes sans réécrire les tables pour générer des API REST, une documentation OpenAPI, des migrations sûres et un contrôle d'accès par rôle.

---

## Autres outils et open source

- **[`store`](https://github.com/bizbox-asia/store)**: Couche SQL unifiée pour Go compatible PostgreSQL, MySQL, SQL Server et BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Serveur MCP Go en binaire unique pour gérer vos projets et tâches Plane par API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Analyseur d'espace disque multiplateforme et explorateur de fichiers terminal écrit en Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, mascotte BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
