# AI 에이전트 런타임·ADE 7종 코드 분석 — 비교와 인덱스

- 작성: 2026-12-14
- 소스: `company/ade/` (각 저장소 2026-12-13~14 clone, 커밋은 아래 표)
- 관련: [[nanobot]] [[openbot]] [[openclaw]] [[hermes-agent]] [[paseo]] [[herdr]] [[orca]]
- 각 문서의 코드 인용은 `ade/<repo>/<path>:<line>` 형식이다. 2026-12-14에 1,080개 인용 전부에 대해 파일 존재와 라인 범위를 스크립트로 확인했고(불일치 0건), 일부는 내용까지 대조했다. 코드로 확인 못 한 내용은 각 문서에 "추정"으로 표시돼 있다.

---

## 1. 대상과 출처

| 디렉토리 | 저장소 | 분석 커밋 | 라이선스 (LICENSE 파일 확인) | 문서 |
|---|---|---|---|---|
| `nanobot` | https://github.com/HKUDS/nanobot | `9723d5f` | MIT | [[nanobot]] |
| `openbot` | https://github.com/nightly-labs/openbot (openbot.run) | `c205df6` | **PolyForm Noncommercial 1.0.0** | [[openbot]] |
| `openclaw` | https://github.com/openclaw/openclaw | `b904633` | MIT | [[openclaw]] |
| `hermes-agent` | https://github.com/NousResearch/hermes-agent | `d569a99` | MIT | [[hermes-agent]] |
| `paseo` | https://github.com/getpaseo/paseo | `e3b759f` | Apache-2.0 (서드파티 제외) | [[paseo]] |
| `herdr` | https://github.com/ogulcancelik/herdr | `fc0f99a` | Apache-2.0 (2026-07에 AGPL+상용 이중에서 변경) | [[herdr]] |
| `orca` | https://github.com/stablyai/orca | `04e85bd` | MIT | [[orca]] |

- `openclaw`는 디스크 부족으로 blobless clone(`--filter=blob:none`)이다. 작업 트리는 완전하고, 옛 커밋 내용은 필요할 때 네트워크로 받는다.
- 웹 검색 결과에는 paseo가 AGPL-3.0으로 나왔으나, 실제 `ade/paseo/LICENSE`와 `package.json`은 Apache-2.0이다.

## 2. 두 갈래로 나뉜다

```
 (A) 자체 LLM 루프를 가진 "개인 비서/에이전트 런타임"        (B) 남의 CLI 에이전트를 띄우고 관리하는 "ADE/오케스트레이터"
 ┌──────────────────────────────────────────┐          ┌──────────────────────────────────────────────┐
 │ 메신저·웹·앱 ─► Gateway/데몬 ─► 에이전트 루프 │          │ 데스크톱·모바일·CLI ─► 데몬/앱 ─► Claude Code │
 │                     │        (LLM ↔ 도구)   │          │                          │   Codex, ACP 등 │
 │                     ▼                      │          │                          ▼  (각자 LLM 루프) │
 │                 LLM API 직접 호출            │          │     worktree · 상태 감지 · 승인 중계 · 원격 접속 │
 └──────────────────────────────────────────┘          └──────────────────────────────────────────────┘
   nanobot, openclaw, hermes-agent                          paseo, orca, openbot, herdr
   (openclaw·hermes는 외부 에이전트도 하네스로 구동 가능)        (herdr는 GUI 없는 터미널 멀티플렉서)
```

## 3. 한 표 비교

| 항목 | nanobot | openclaw | hermes-agent | openbot | paseo | orca | herdr |
|---|---|---|---|---|---|---|---|
| 분류 | 개인 비서 런타임 (24/7 gateway) | 개인 비서 Gateway + 네이티브 앱 플랫폼 | 자기개선형 개인 에이전트 | 멀티에이전트 데스크톱 워크스페이스 | 로컬 데몬형 ADE | Electron ADE | 에이전트용 터미널 멀티플렉서 |
| 주 언어 | Python + TS(WebUI) | TypeScript(Node 24) + Swift/Kotlin | Python + TS | TS(Electron·SolidJS·Effect·Bun) | TS(Node 데몬·Expo) | TS(Electron) + Rust PTY 호스트 | Rust + Zig(libghostty-vt) |
| 규모 (테스트 제외, 대략) | ~27만 줄 | ~535만 줄 | ~230만 줄 | ~154만~265만 줄 | ~84만 줄 | ~485만 줄 | ~17만 줄 |
| LLM 루프 | **자체** (`AgentLoop`→`AgentRunner`) | **자체 + 하네스** (pi 계열 agent-core, Codex/Claude Code/ACP 구동 가능) | **자체** (페이즈 분할 동기 루프), 옵션으로 ACP·codex | 외부 CLI만 (Codex app-server, Claude Agent SDK, ACP, pi) | 외부 CLI만 (Claude Agent SDK, codex app-server, ACP, opencode serve) | 외부 CLI만 (PTY 셸에 명령 입력, Chat 모드는 Agent SDK/ACP) | 외부 CLI만 (PTY), LLM 호출 없음 |
| 외부 에이전트 연결 방식 | — | stdio JSON-RPC·stream-json·ACP | ACP·codex app-server | 구조화 프로토콜 (Codex JSON-RPC를 공통어로) | 구조화 프로토콜 (화면 스크래핑 없음) | PTY + 훅(`~/.claude/settings.json` 등에 주입) + OSC 7501 | PTY + `/proc` 포그라운드 프로세스 + 화면 패턴 + 훅 + OSC 7501 |
| 격리 기본값 | 없음 (bwrap/seatbelt 선택, 네트워크는 열림) | 없음 (sandbox `off`, exec `security=full`) | 로컬 호스트 + LLM 판정 승인(smart) | 없음 (`full` + 자동 승인) | worktree만 (OS 샌드박스 없음) | worktree만 | 없음 (worktree 선택) |
| 세션 저장 | SQLite(WAL) + `MEMORY.md`·`history.jsonl`·wiki (git) | SQLite (append-only, zstd, FTS5), Postgres 선택 | SQLite `state.db`(FTS5) + `MEMORY.md`·`SKILL.md` | SQLite `openbot.db` (이벤트 로그) | `~/.paseo` JSON + `paseo.db` | `profile-state.db` + PTY 데몬 기록 | 데몬이 PTY 유지 + `session.json` |
| MCP | 클라이언트 | 양방향 | 양방향 | 양방향 (자기 자신을 MCP 서버로) | 양방향 (에이전트별 토큰 MCP 서버) | 사용자 MCP 중계 (자체 기능은 CLI+스킬) | 없음 (JSON 소켓 API 102개) |
| 클라이언트 | 채팅 19종, WebUI, TUI, ACP | 메신저 25종, 웹, macOS/iOS/Android, ACP | 메신저 21종, CLI/TUI, Electron, 웹, ACP | Electron, 웹, 모바일, 워치·차량 | Electron, 모바일, 웹, CLI, SDK | Electron, CLI, 모바일, 원격 `orcad` | TUI thin client, SSH 원격 |
| 원격 접속 | SSH 페어링 | WS + ed25519 기기 서명 | 게이트웨이 | WebRTC | E2EE 릴레이 (Noise_NK) | SSH 위 `orcad` 배포 | SSH stdio 브리지 |

## 4. 공통으로 보이는 패턴

1. **외부 에이전트를 붙이는 표준이 굳어지고 있다.** 화면을 긁는 대신 구조화 프로토콜을 쓴다.
   - Codex `app-server` JSON-RPC
   - Claude Agent SDK
   - ACP(Agent Client Protocol)
   - 상태 보고용 OSC 7501 (herdr·orca 공통)

   paseo·openbot은 PTY 스크래핑을 아예 쓰지 않는다.
2. **격리는 대부분 "git worktree = 작업 디렉토리 분리"에서 멈춘다.** OS 수준 샌드박스를 기본으로 켜는 도구는 7개 중 하나도 없다. 실제 격리는 각 CLI(Codex·Claude Code)의 자체 샌드박스에 맡기거나, Docker/VM으로 감싸라고 문서에 적는 수준이다.
3. **기본값이 위험하다.** 다음 조합이 흔하다.
   - 채팅 채널로 들어온 메시지가 에이전트에 들어간다.
   - 에이전트는 호스트 셸을 쓸 수 있다.
   - 승인은 자동이거나 LLM이 판정한다.

   이 셋이 겹치면 프롬프트 인젝션이 원격 코드 실행으로 이어질 수 있다. nanobot·openclaw·hermes·openbot이 이 경우다.
4. **세션은 SQLite가 표준이다.** WAL과 FTS5를 쓰고, 장기 기억은 사람이 읽을 수 있는 Markdown(`MEMORY.md`, `SKILL.md`)으로 둔다.
5. **MCP는 양방향이다.** 사용자 MCP 서버를 각 에이전트에 주입하는 것에 더해, 오케스트레이터 자신이 MCP 서버가 된다. 에이전트가 MCP 도구로 다른 에이전트·worktree를 만든다(paseo·openbot).

## 5. Claude Code / Claude Desktop과의 관계 (공개 정보 기준)

Claude Desktop은 Anthropic의 비공개 소프트웨어라 앱 번들 디컴파일·추출(리버스 엔지니어링)은 하지 않았다. 아래는 공개 문서와 위 7개 저장소 코드에서 확인되는 사실만 정리한 것이다.

- **위치:** Claude Code는 (A)형이다. 자체 에이전트 루프, 도구 권한 모드, 훅, MCP 클라이언트, 서브에이전트, 스킬을 갖춘 CLI 에이전트다. Claude Desktop의 Code 탭은 그 위에 세션·worktree·병렬 세션 UI를 얹은 형태로, 기능 범주로는 (B)형 ADE와 겹친다.
- **(B)형 도구가 Claude Code를 붙이는 방식** (저장소 코드에서 확인):
  - paseo·openbot·orca Chat 모드: `@anthropic-ai/claude-agent-sdk`
  - openclaw: `claude` CLI stream-json
  - orca·herdr: PTY에 `claude`를 직접 실행
- **orca의 설정 주입:** 상태 감지를 위해 `~/.claude/settings.json` 같은 사용자 설정에 자기 훅을 주입한다. 함께 쓸 때는 설정 파일이 수정된다는 점을 알아 둘 것.
- **비교 포인트:**
  - 7개 도구가 직접 구현한 것: worktree 격리, 승인 중계, 원격 모바일 접속, 에이전트 간 메시지.
  - Claude Code 쪽에서 같은 문제를 다루는 방식: 권한 모드와 승인 프롬프트, 서브에이전트 / 세션 분리.
  - 구현을 코드로 비교할 수 있는 쪽은 공개된 7개 저장소뿐이다.

## 6. 읽는 순서 추천

0. [[ade-fundamentals]] — 먼저 공통 골격(3계층 모델, ADE가 하는 7가지 일, 한 작업의 전체 수명)을 잡는다.
   - 이어서 [[ade-comparison-and-inhouse-guide]] — 축별 공통점·차이점, 사내 ADE를 만들 때 구성요소별로 참조할 코드와 라이선스·Agent SDK 조건.
1. [[herdr]] — 가장 작고 OS 개념(PTY, setsid, `TIOCSCTTY`, `/proc` tpgid, `SCM_RIGHTS` fd 전달) 중심이라, 커널 공부와 바로 이어진다.
2. [[paseo]] — 외부 에이전트 구동 프로토콜(Agent SDK·app-server·ACP)과 E2EE 릴레이 구조가 가장 깔끔하다.
3. [[nanobot]] → [[hermes-agent]] → [[openclaw]] — 자체 LLM 루프 3종. 작은 것부터 큰 것 순.
4. [[orca]], [[openbot]] — 거대한 Electron 앱. 핵심 경로 위주로.
