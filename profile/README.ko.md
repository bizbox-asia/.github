<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a>의 개발자 도구, 에이전트 네트워크, 디바이스 및 브라우저 자동화, 음성 합성, 영상 제작 플랫폼.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <b>한국어</b> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 핵심 프로젝트

| 프로젝트 | 분야 | 기술 스택 | 요약 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | 에이전트 네트워크 | Rust · Iroh · MCP | 여러 머신에서 실행 중인 AI 코딩 에이전트를 포트 개방이나 VPN 없이 하나의 공유 네트워크로 연결합니다. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | 디바이스 자동화 | Rust · ADB · MCP | Rust와 AI 에이전트에서 Android 기기를 제어하고 화면을 미러링하며, 기존 `adb` 대비 최대 **823×** 빠릅니다. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | 브라우저 자동화 | Go · CDP · MCP | Go 기반 브라우저 자동화 코어와 61개 도구 MCP 서버로 E2E **3.99×** 빠른 속도와 탐지 방지 기능을 제공합니다. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 제어 레이어 | *Coming Soon* | `box-*` 디바이스 자동화 도구를 위한 컴패니언 제어 레이어. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 음성 합성 / TTS | *Coming Soon* · Rust · C++17 · WebGPU | 자연스러운 베트남어 6성조와 다자간 대화를 지원하는 경량(**92.1 MB**) 오프라인·서버 TTS 엔진. |
| **`creator-studio`** | 프로덕션 스튜디오 | *Coming Soon* · React · TypeScript | 대본, 스토리보드부터 렌더링, 퍼블리싱까지 관리하는 애니메이션·영상 제작 워크스페이스. |
| **`meta-engine`** | 동적 데이터 & 스키마 | *Coming Soon* · Go · PostgreSQL · React | 기존 PostgreSQL 데이터베이스에 연결해 REST API와 접근 제어를 자동 생성하는 데이터 엔진. |

---

## 프로젝트 상세

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents 메시
노트북, 데스크톱, 서버에서 실행 중인 AI 코딩 에이전트를 하나의 공유 네트워크로 연결합니다.
- **다양한 도구 지원**: OpenCode, Antigravity, Claude Code, Codex, Gemini 및 표준 MCP 클라이언트를 단일 엔드포인트로 연결합니다.
- **어디서나 동작**: 포트 포워딩이나 VPN 없이 머신 간 직접 통신하며 권한 관리와 감사 로그를 제공합니다.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): 순수 Rust ADB & 디바이스 자동화
Rust 라이브러리, CLI, **30개 MCP 도구 서버**, `box-mirror` 화면 미러링을 제공하는 Android 자동화 도구입니다.
- **빠른 캡처**: USB로 720p 스크린샷 1.51 ms, UI 스냅샷 3.82 ms(기존 `adb` 대비 최대 **823× 고속**).
- **정확한 제어**: 화면 요소 읽기, 대상 지정 탭/스와이프, 베트남어 성조와 이모지 직접 입력을 지원합니다.

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go 브라우저 자동화 & 61개 도구 MCP 서버
스크립트와 AI 에이전트를 위해 Chromium을 직접 제어하는 단일 Go 바이너리입니다(`npx -y @bizbox/kite-mcp`).
- **높은 속도**: BrowserOS neo 대비 E2E 작업 **3.99×** 빠름(페이지 읽기 **37.30×** 빠름).
- **실제 웹 환경 대응**: 탐지 방지, 자연스러운 마우스·키보드 입력, 스마트 페이지 대기, 61개 MCP 도구를 포함합니다.

![Kite (Go) vs BrowserOS neo (Rust) Benchmark](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Coming Soon*)
`box-*` 자동화 도구를 위한 컴패니언 제어 레이어입니다. 세부 정보와 릴리스는 곧 공개될 예정입니다.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): 네이티브 멀티 스피커 TTS 엔진 (*Coming Soon*)
Rust와 C++17로 구축된 경량(**92.1 MB**) 음성 합성 엔진으로, 프로덕션 환경에서 Python이나 PyTorch가 필요하지 않습니다([voice.bizbox.asia](https://voice.bizbox.asia)).
- **자연스러운 베트남어와 대화**: 베트남어 6성조, 영-베 혼용, 다중 화자 대본을 지원하며 오디오와 자막을 함께 내보냅니다.
- **일반 하드웨어에서 원활한 실행**: CPU에서 **0.45 s** 만에 로드되고 GTX 1080 Ti에서 **11.5x** 실시간 속도를 내며 WebGPU·WebAssembly로 브라우저에서도 로컬 실행됩니다.
- **앱 및 에이전트 연동**: OpenAI 호환 REST API, 실시간 WebSocket 스트리밍, MCP 서버를 포함하며 상업적으로 안전한 오픈 에셋만 사용합니다.

![BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark](../assets/bizvoice-pr-benchmark.png)

> **5분 멀티 스피커 음성 데모 (9:16):** [`bizvoice-demo-5min.mp4` 보기](../assets/bizvoice-demo-5min.mp4) ([직접 다운로드](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: 애니메이션 & 영상 제작 스튜디오 (*Coming Soon*)
애니메이션과 영상 제작 팀이 브리프, 대본, 캐릭터, 스토리보드, 타임라인, 렌더 작업, 리뷰, 퍼블리싱을 한곳에서 관리할 수 있는 워크스페이스입니다.

### `meta-engine`: 헤드리스 동적 스키마 & 데이터 엔진 (*Coming Soon*)
기존 테이블을 수정하지 않고 PostgreSQL 데이터베이스에 직접 연결해 REST API, OpenAPI 문서, 안전한 스키마 변경, 역할 기반 접근 제어를 생성합니다.

---

## 기타 오픈소스 & 도구

- **[`store`](https://github.com/bizbox-asia/store)**: PostgreSQL, MySQL, SQL Server, BadgerKV를 지원하는 Go 통합 데이터베이스 계층.
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: API로 Plane 워크스페이스와 이슈를 관리하는 단일 바이너리 Go MCP 서버.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Go로 작성된 크로스 플랫폼 디스크 사용량 분석기 및 터미널 파일 탐색기.

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent 마스코트" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
