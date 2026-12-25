<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/logo-mono-light.svg" />
    <img alt="BizBox — Built on solid ground." src="../assets/logo-horizontal.svg" height="48" />
  </picture>
</p>

<h3 align="center">Built on solid ground.</h3>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a>의 모듈형 인프라, 에이전트 메시, 디바이스 및 브라우저 자동화, 네이티브 음성 합성 및 영상 제작 플랫폼.
</p>

<p align="center">
  <a href="./README.md">English</a> · <a href="./README.vi.md">Tiếng Việt</a> · <a href="./README.zh-CN.md">简体中文</a> · <a href="./README.zh-HK.md">繁體中文 (香港)</a> · <a href="./README.ja.md">日本語</a> · <b>한국어</b> · <a href="./README.ru.md">Русский</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português</a> · <a href="./README.id.md">Bahasa Indonesia</a> · <a href="./README.fr.md">Français</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.hi.md">हिन्दी</a> · <a href="./README.ar.md">العربية</a> · <a href="./README.th.md">ไทย</a>
</p>

---

## 핵심 프로젝트

| 프로젝트 | 분야 | 기술 스택 | 요약 |
| :--- | :--- | :--- | :--- |
| **[`a2a`](https://github.com/bizbox-asia/a2a)** | 에이전트 메시 | Rust · Iroh QUIC · MCP | AI 코딩 에이전트가 실행되는 모든 머신을 하나의 명명된 A2A 메시로 연결하는 단일 Rust 바이너리 — 포트 개방 및 VPN 불필요. |
| **[`box-adb`](https://github.com/bizbox-asia/box-adb)** | 디바이스 자동화 | Rust · ADB · 30 MCP Tools | 순수 Rust로 재작성한 ADB 클라이언트 및 화면 미러링(`box-mirror`). 구조화된 UI 트리와 직접 UTF-8 입력으로 최대 **823× 고속화**. |
| **[`kite`](https://github.com/bizbox-asia/kite)** | 브라우저 자동화 | Go · Direct CDP · 61 MCP Tools | Direct CDP 기반 고성능 Go 브라우저 자동화 코어 및 61개 도구 MCP 서버 — E2E **3.99× 빠름**(페이지 읽기 **37.30× 빠름**), 안티 디텍트 & `--human-input` 내장. |
| **[`box-control`](https://github.com/bizbox-asia/box-control)** | 제어 레이어 | *Coming Soon* | `box-*` 자동화 생태계를 위한 컴패니언 제어 컴포넌트. |
| **[`biz-voice`](https://github.com/bizbox-asia/biz-voice)** | 네이티브 음성 / TTS | *Coming Soon* · C++17/ggml · GGUF v3 | 서드파티 모델 어댑터 없는 독립형 멀티 스피커 TTS 엔진. 베트남어 6성조 및 다자간 대화에 최적화. |
| **`creator-studio`** | 프로덕션 스튜디오 | *Coming Soon* · React 19 · TypeScript | 애니메이션·영상 제작 관리 도구 — 캐릭터, 세계관, 대본, 스토리보드, 타임라인, 렌더 작업, 리뷰 및 퍼블리싱. |
| **`meta-engine`** | 동적 데이터 & 스키마 | *Coming Soon* · Go · PostgreSQL · React | 기존 DB 실시간 동기화(`metasync`), 즉각적인 OpenAPI 3.1 생성, 안전한 마이그레이션, 세밀한 RBAC를 지원하는 헤드리스 동적 스키마 엔진. |

---

## 프로젝트 상세

### [`a2a`](https://github.com/bizbox-asia/a2a) — Agents-to-Agents 메시
노트북, 데스크톱, 서버에서 실행 중인 모든 AI 코딩 에이전트를 하나의 명명된 메시로 연결합니다.
- **단일 프로토콜, 다중 백엔드**: OpenCode, Antigravity, Claude Code, Codex, Gemini 및 범용 stdio MCP 클라이언트를 하나의 A2A 엔드포인트로 통합.
- **무설정 P2P 네트워킹**: NAT 통과를 지원하는 Iroh P2P QUIC 기반(LAN, SSH 터널, Tailscale, WireGuard/Headscale, Cloudflare Tunnel 지원).
- **보안 우선**: 피어별 Bearer 토큰, 솔트 처리된 호출자 식별, 권한 모드(`plan` / `safe-auto` / `yolo`), `0600` 구조화 감사 로그.

### [`box-adb`](https://github.com/bizbox-asia/box-adb) — 순수 Rust ADB & 디바이스 자동화
Rust로 재작성된 ADB 툴킷 — Rust 라이브러리, 호스트 CLI, **30개 MCP 도구 서버**, `box-mirror` 화면 미러링 제공.
- **최대 823× 고속**: USB 환경에서 720p 캐시 스크린샷 1.51 ms, UI 트리 스냅샷 3.82 ms 달성.
- **AI 에이전트 최적화**: 구조화된 UI 트리 스냅샷, 노드 기반 탭/스와이프, 직접 UTF-8 텍스트 입력(베트남어 성조 및 이모지 깨짐 방지).

![box-adb — We Rewrote ADB in Rust. Up to 823× Faster.](../assets/box-adb-pr-1-benchmark_en.png)

### [`kite`](https://github.com/bizbox-asia/kite) — 고성능 Go 브라우저 자동화 & 61개 도구 MCP 서버
단일 정적 Go 바이너리가 **WebSocket 또는 Pipe CDP**로 Chromium과 직접 통신합니다 — Node.js 런타임 제로, 맹목적인 sleep 제로(`npx -y @bizbox/kite-mcp`).
- **Rust 및 Node.js 스택보다 빠른 속도**: 실제 GitHub 15개 페이지에서 BrowserOS neo (Rust) 대비 E2E **3.99× 빠름**(페이지 읽기 **37.30× 빠름**, 중앙값 **45 ms** vs **1,642 ms**). Go 측 스냅샷 캐싱과 배치 `EvalBatch` 기반.
- **내장 안티 디텍트 & `--human-input`**: `Runtime` 도메인 기본 비활성화(`Runtime.enable` 탐지 회피), UA-CH 및 `navigator.platform` 일관성 유지, 프록시 WebRTC 유출 방지, Fail-Closed `kite-profile.json`, 3차 이징 마우스 궤적 지원.
- **추측 없는 DOM 안정 대기 & 61개 MCP 도구**: 페이지 내 Mutation 카운터로 DOM 정지를 감지하고 단일 호출 `act`, 페이지네이션 `read`/`snapshot`, Shadow DOM/iframe 참조, `os.Root` 경로 격리를 제공합니다.

![Kite (Go) vs BrowserOS neo (Rust) 벤치마크](../assets/kite-vs-browseros.jpg)

### [`box-control`](https://github.com/bizbox-asia/box-control) — *Coming Soon*
`box-*` 생태계를 위한 컴패니언 제어 레이어입니다. 저장소가 초기화되었으며 세부 정보 및 릴리스는 곧 공개될 예정입니다.

### [`biz-voice`](https://github.com/bizbox-asia/biz-voice) — 네이티브 멀티 스피커 TTS 엔진 (*Coming Soon*)
**서드파티 모델 어댑터 없이** 프로덕션 환경에서 PyTorch/Triton을 제거한 독립형 순수 네이티브 TTS 엔진으로, 통합 **`BizVoice AR-CALM-Vocos`** GGUF v3 아키텍처(`Lite` ~114M & `Pro` ~400M–500M)를 기반으로 구축되었습니다.
- **모든 하드웨어 지원**: **2 GB RAM 사무용 CPU**(VNNI 없는 `AVX2`)와 **Pascal GPU(`GTX 1080 Ti`)**부터 최신 GPU까지 C++17/`ggml` 워커 및 HTTP + WebSocket 스트리밍으로 동작.
- **베트남어 우선 & 방송급 DSP**: 베트남어 6성조, 영-베 코드 스위칭, 다중 화자 대화(`stereo_split`, `-1.0 dBTP` 트루 피크 리미터로 클리핑 0 보장)에 최적화.
- **상업적 안전성 내장**: Fail-Closed `bundle_manifest.json` 검증 및 13개 하드 가드레일을 통해 Apache 2.0 / MIT / CC0 자산만 허용.

> 🎬 **5분 멀티 스피커 음성 데모 (9:16):** [`bizvoice-demo-5min.mp4` 보기](../assets/bizvoice-demo-5min.mp4) ([직접 다운로드](https://github.com/bizbox-asia/.github/raw/main/assets/bizvoice-demo-5min.mp4))

### `creator-studio` — 애니메이션 & 영상 제작 스튜디오 (*Coming Soon*)
**React 19, Vite 8, TypeScript, Tailwind CSS v4**로 구축된 엔드투엔드 프로덕션 관리 워크스페이스(`@bizbox/creator-studio`).
- **통합 제작 파이프라인**: VSA 아키텍처 기반으로 브리프, 대본, 캐릭터, 세계관, 무드보드, 스토리보드, 에셋, 타임라인, 렌더 작업, 리뷰, 퍼블리싱을 모두 지원.
- **디자인 시스템 & AI 연동**: `@bizbox/design-system`(8개 프리셋 × 2개 모드 WCAG AA 대비 감사 완료), `@tanstack/react-router`, `creator-svc` 백엔드 AI 어시스턴트 통합.

### `meta-engine` — 헤드리스 동적 스키마 & 데이터 엔진 (*Coming Soon*)
**Go, PostgreSQL, React**로 구축된 독립형 메타데이터 및 동적 데이터 플랫폼.
- **플러그형 DataSource & `metasync`**: 기존 테이블 구조 변경을 강제하지 않고 PostgreSQL 데이터베이스에 직접 연결해 REST API 및 OpenAPI 3.1을 즉시 생성.
- **안전한 스키마 버전 관리**: `Draft → Diff → Safe Migration Preview → Publish → Rollback` 워크플로우, 이중 인증, 필드/행 단위 RBAC, 트랜잭션 Outbox 웹훅 지원.

---

## 기타 오픈소스 & 도구

- **[`store`](https://github.com/bizbox-asia/store)** — 제네릭 리포지토리 패턴을 제공하는 Go 다중 프로바이더 SQL 추상화 계층(PostgreSQL, MySQL, SQL Server, BadgerKV).
- **[`plane-mcp`](https://github.com/bizbox-asia/plane-mcp)** — Plane REST API용 고속 단일 바이너리 Go MCP 서버.
- **[`boxscan`](https://github.com/bizbox-asia/boxscan)** — Go로 작성된 고속 크로스 플랫폼 디스크 사용량 분석기 및 인터랙티브 터미널 파일 탐색기(macOS `getdirentries64` 기반 최대 **372k ops/sec**).

---

<p align="center">
  <img src="../assets/mascot-with-logo.svg" alt="Biz — BizBox Agent 마스코트" height="64" />
</p>

<p align="center">
  <a href="https://bizbox.asia">bizbox.asia</a> · Built on solid ground.
</p>
