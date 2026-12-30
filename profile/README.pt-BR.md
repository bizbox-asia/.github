<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  Ferramentas para desenvolvedores, redes de agentes, automação de dispositivos e navegadores, síntese de voz e estúdios de produção da <a href="https://bizbox.asia">bizbox.asia</a>.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <b>Português</b> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## Projetos principais

| Projeto | Domínio | Stack | Resumo |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | Rede de Agentes | Rust · Iroh · MCP | Conecta agentes de programação AI entre suas máquinas em uma rede compartilhada sem abrir portas ou usar VPN. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | Automação Mobile | Rust · ADB · MCP | Controla e espelha dispositivos Android via Rust e agentes AI, até **823× mais rápido** que o `adb`, com entrada UTF-8 direta. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | Automação Web | Go · CDP · MCP | Motor em Go e servidor MCP de 61 ferramentas para controlar o Chromium, **3,99× mais rápido** com antidetecção nativa. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | Camada de Controle | *Em breve* | Camada de controle complementar para as ferramentas `box-*`. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | Voz Nativa / TTS | *Em breve* · Rust · C++17 · WebGPU | Motor TTS leve (**92.1 MB**) para uso local e servidor, otimizado para vietnamita de 6 tons e diálogos. |
| **`creator-studio`** | Estúdio de Produção | *Em breve* · React · TypeScript | Espaço de gestão para equipes de cinema e animação: roteiros, storyboards, renders e publicação. |
| **`meta-engine`** | Dados e Schemas | *Em breve* · Go · PostgreSQL · React | Conecta-se a bancos PostgreSQL existentes para gerar APIs REST, documentação e controle de acesso. |

---

## Visão detalhada

### [`a2a`](https://github.com/bizbox-asia/a2a): Rede Agents-to-Agents
Conecta agentes de programação AI entre notebooks, desktops e servidores em uma rede compartilhada. Compatível com OpenCode, Antigravity, Claude Code, Codex, Gemini e clientes MCP padrão sem abrir portas ou VPN.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): ADB e Automação em Rust
Inclui biblioteca Rust, CLI, **servidor MCP com 30 ferramentas** e espelhamento de tela `box-mirror`. Captura tela 720p em 1.51 ms e árvore UI em 3.82 ms (até **823× mais rápido**), com toques por elemento e texto UTF-8 direto.

![box-adb](../assets/box-adb-pr-1-benchmark_pt-BR.png)

### [`kite`](https://github.com/bizbox-asia/kite): Automação Web em Go e 61 Ferramentas MCP
Binário único em Go que controla o Chromium diretamente (`npx -y @bizbox/kite-mcp`). É **3,99× mais rápido** ponta a ponta (**37,30×** na leitura de páginas) que o BrowserOS neo, com antidetecção, entrada natural e 61 ferramentas MCP.

![kite](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Em breve*)
Camada de controle complementar para o ecossistema `box-*`.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): Motor TTS Nativo Multi-Locutor (*Em breve*)
Motor de texto para fala compacto (**92.1 MB**) feito em Rust e C++17 sem Python ou PyTorch em produção ([voice.bizbox.asia](https://voice.bizbox.asia)). Suporta vietnamita de 6 tons, mistura inglês-vietnamita e diálogos com exportação de áudio e legendas. Carrega em **0.45 s** na CPU, atinge **11.5x** em tempo real na GTX 1080 Ti e roda no navegador com WebGPU e WebAssembly, além de oferecer API REST compatível com OpenAI, WebSocket e servidor MCP.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

**Demo de voz multi-locutor de 5 min (9:16):** [Assistir `bizvoice-demo-5min.mp4`](../assets/bizvoice-demo-5min.mp4) ([Download direto](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: Estúdio de Produção de Cinema e Animação (*Em breve*)
Espaço único para gerenciar roteiros, personagens, storyboards, timelines, renders, revisões e publicação.

### `meta-engine`: Motor Dinâmico de Dados e Schemas (*Em breve*)
Conecta-se a bancos PostgreSQL existentes sem reescrever tabelas para gerar APIs REST, documentação OpenAPI, migrações seguras e controle de acesso por funções.

---

## Mais ferramentas e open source

- **[`store`](https://github.com/bizbox-asia/store)**: Camada SQL unificada para Go compatível com PostgreSQL, MySQL, SQL Server e BadgerKV.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Servidor MCP em Go de binário único para gerenciar projetos e tarefas no Plane via API.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Analisador de uso de disco multiplataforma e explorador de arquivos no terminal em Go.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, mascote do BizBox Agent" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
