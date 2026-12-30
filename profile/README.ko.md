<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox: Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a>의 인프라 도구, 에이전트 메시, 디바이스 및 브라우저 자동화, 네이티브 음성 합성, 영상 제작 플랫폼.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <b>한국어</b> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 핵심 프로젝트

| 프로젝트 | 분야 | 기술 스택 | 요약 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | 에이전트 메시 | Rust · Iroh QUIC · MCP | AI 코딩 에이전트가 실행되는 머신들을 포트 개방이나 VPN 없이 하나의 이름 지정 A2A 메시로 연결하는 단일 Rust 바이너리. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | 디바이스 자동화 | Rust · ADB · 30 MCP Tools | 순수 Rust ADB 클라이언트와 `box-mirror` 화면 미러링. 구조화된 UI 트리와 직접 UTF-8 입력으로 최대 **823× 고속화**. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | 브라우저 자동화 | Go · Direct CDP · 61 MCP Tools | Direct CDP 기반 Go 브라우저 자동화 코어와 61개 도구 MCP 서버. E2E **3.99× 빠름**(페이지 읽기 **37.30× 빠름**), 스텔스와 `--human-input` 내장. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 제어 레이어 | *Coming Soon* | `box-*` 자동화 도구를 위한 컴패니언 제어 레이어. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 네이티브 음성 / TTS | *Coming Soon* · Rust · C++17 · GGUF v3 | 순수 Rust 및 C++17 네이티브 TTS 엔진(`v0.3.3`, **92.1 MB** GGUF v3). 베트남어 6성조, 멀티 스피커 대화, WebGPU/WASM, GTX 1080 Ti `sm_61` 지원. |
| **`creator-studio`** | 프로덕션 스튜디오 | *Coming Soon* · React 19 · TypeScript | 애니메이션·영상 제작 관리 워크스페이스: 대본, 캐릭터, 세계관, 스토리보드, 타임라인, 렌더 작업, 리뷰, 퍼블리싱. |
| **`meta-engine`** | 동적 데이터 & 스키마 | *Coming Soon* · Go · PostgreSQL · React | 기존 DB 동기화(`metasync`), OpenAPI 3.1 생성, 단계별 마이그레이션, 필드/행 단위 RBAC를 제공하는 헤드리스 동적 스키마 엔진. |

---

## 프로젝트 상세

### [`a2a`](https://github.com/bizbox-asia/a2a): Agents-to-Agents 메시
노트북, 데스크톱, 서버에서 실행 중인 AI 코딩 에이전트를 하나의 이름 지정 P2P 메시로 연결합니다.
- **지원 클라이언트**: OpenCode, Antigravity, Claude Code, Codex, Gemini 및 일반 stdio MCP 클라이언트를 단일 A2A 엔드포인트로 통합.
- **P2P 네트워킹**: NAT 통과를 지원하는 Iroh QUIC 기반이며 LAN, SSH 터널, Tailscale, WireGuard/Headscale, Cloudflare Tunnel을 지원.
- **접근 제어 및 감사**: 피어별 Bearer 토큰, 솔트 처리된 호출자 ID, 권한 모드(`plan`, `safe-auto`, `yolo`), `0600` 구조화 감사 로그.

### [`box-adb`](https://github.com/bizbox-asia/box-adb): 순수 Rust ADB & 디바이스 자동화
Rust로 재작성된 ADB 툴킷으로 Rust 크레이트, CLI, **30개 MCP 도구 서버**, `box-mirror` 화면 미러링을 제공합니다.
- **실측 지연 시간**: USB 환경에서 720p 캐시 스크린샷 1.51 ms, UI 트리 스냅샷 3.82 ms(기존 `adb` 대비 최대 **823× 고속**).
- **에이전트용 기능**: 구조화된 UI 트리 스냅샷, 노드 기반 탭·스와이프, 베트남어 성조와 이모지를 지원하는 직접 UTF-8 텍스트 입력.

![box-adb: We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite): Go 브라우저 자동화 & 61개 도구 MCP 서버
단일 정적 Go 바이너리가 **WebSocket 또는 Pipe CDP**로 Chromium과 직접 통신하며 Node.js 런타임이나 고정 `sleep` 없이 동작합니다(`npx -y @bizbox/kite-mcp`).
- **실측 처리량**: 실제 GitHub 15개 페이지에서 BrowserOS neo (Rust) 대비 E2E **3.99× 빠름**(페이지 읽기 **37.30× 빠름**, 중앙값 **45 ms** vs **1,642 ms**). Go 스냅샷 캐싱과 `EvalBatch` 기반.
- **핑거프린트 격리 및 인간 입력**: `Runtime` 도메인 기본 비활성화(`Runtime.enable` 탐지 회피), UA-CH 및 `navigator.platform` 일관성 유지, 프록시 WebRTC 유출 방지, Fail-Closed `kite-profile.json`, 3차 이징 마우스 궤적.
- **Mutation 기반 DOM 대기 및 61개 MCP 도구**: 페이지 내 Mutation 카운터로 DOM 안정을 감지하고 단일 호출 `act`, 페이지네이션 `read`/`snapshot`, Shadow DOM/iframe 참조, `os.Root` 경로 격리를 제공.

![Kite (Go) vs BrowserOS neo (Rust) 벤치마크](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) (*Coming Soon*)
`box-*` 생태계를 위한 컴패니언 제어 레이어입니다. 저장소가 초기화되었으며 세부 정보와 릴리스가 추후 공개됩니다.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice): 네이티브 멀티 스피커 TTS 엔진 (*Coming Soon*, `v0.3.3`)
순수 Rust와 C++17/`ggml`로 구현한 TTS 엔진(`Formula C-Flow v2`)으로, 서드파티 모델 어댑터나 프로덕션 PyTorch/Triton 의존성이 없습니다([voice.bizbox.asia](https://voice.bizbox.asia)).
- **경량 GGUF v3 및 실측 성능**: 단일 **92.1 MB** GGUF v3 번들(베트남어 화자 50명, `I2_S` 1.58-bit + `Q4_K_M` 백본, 재구성 오차 `0.00000000`의 FP32 Stateful 320 ms Vocos 24 kHz 디코더). CPU 콜드 로드 **0.45 s**(ZipVoice-Dialog 6.87 s, Dia2-1B 8.21 s, OmniVoice 13.37 s 대비), NVIDIA GTX 1080 Ti(`sm_61` FP32 / `__dp4a` MMQ)에서 **0.087 RTF**(**11.5x** 실시간), AVX2 `I2_S` 커널은 스칼라 대비 최대 **6.00×** 고속.
- **Rust 워크스페이스 및 브라우저 런타임**: `bizvoice-rs`(GGUF 로더, 베트남어 정규화, FFI), `bizvoice-server`(Axum HTTP, barge-in 취소 지원 WebSocket `/v1/tts/stream`, OpenAI 호환 엔드포인트, Prometheus `/metrics`), `bizvoice-mcp`(`normalize_vietnamese`, `synthesize_speech`), `bizvoice-wasm`(WASM SIMD128 + WebGPU 자동 튜닝 프리셋) 포함.
- **베트남어 6성조, 방송급 DSP, 라이선스 검증**: 영-베 코드 스위칭, `stereo_split` 다중 화자 대화(WAV, SRT/VTT, 타임라인 JSON), `-1.0 dBTP` 트루 피크 리미터(클리핑 0), `bundle_manifest.json` SHA-256 검증으로 Apache 2.0 / MIT / CC0 자산만 허용.

<p align="center">
  <img src="../assets/bizvoice-pr-benchmark.png" alt="BizBox x Biz Voice 92.1 MB Native Vietnamese TTS Benchmark" width="360" />
</p>

> **5분 멀티 스피커 음성 데모 (9:16):** [`bizvoice-demo-5min.mp4` 보기](../assets/bizvoice-demo-5min.mp4) ([직접 다운로드](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio`: 애니메이션 & 영상 제작 스튜디오 (*Coming Soon*)
**React 19, Vite 8, TypeScript, Tailwind CSS v4** 기반의 프로덕션 관리 워크스페이스(`@bizbox/creator-studio`).
- **제작 모듈**: VSA 구조로 브리프, 대본, 캐릭터, 세계관, 무드보드, 스토리보드, 에셋, 타임라인, 렌더 작업, 리뷰, 퍼블리싱을 제공합니다.
- **디자인 시스템 및 어시스턴트**: `@bizbox/design-system`(8개 프리셋과 2개 모드 WCAG AA 대비 검증 완료), `@tanstack/react-router`, `creator-svc` 연동.

### `meta-engine`: 헤드리스 동적 스키마 & 데이터 엔진 (*Coming Soon*)
**Go, PostgreSQL, React** 기반 메타데이터 및 동적 데이터 플랫폼.
- **플러그형 DataSource 및 `metasync`**: 기존 테이블 구조 변경을 강제하지 않고 PostgreSQL 데이터베이스에 직접 연결해 REST API와 OpenAPI 3.1을 생성합니다.
- **단계별 스키마 버전 관리**: `Draft -> Diff -> Safe Migration Preview -> Publish -> Rollback` 흐름, 이중 인증, 필드/행 단위 RBAC, 트랜잭션 Outbox 웹훅 지원.

---

## 기타 오픈소스 & 도구

- **[`store`](https://github.com/bizbox-asia/store)**: 제네릭 리포지토리 패턴을 갖춘 Go 다중 프로바이더 SQL 추상화 계층(PostgreSQL, MySQL, SQL Server, BadgerKV).
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)**: Plane REST API용 단일 바이너리 Go MCP 서버.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)**: Go로 작성된 크로스 플랫폼 디스크 사용량 분석기 및 터미널 파일 탐색기(macOS `getdirentries64` 기반 최대 **372k ops/sec**).

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz, BizBox Agent 마스코트" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
