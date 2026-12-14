# ADE 7종 공통점·차이점과 사내 ADE 개발 참조 가이드

- 작성: 2026-12-14
- 소스: `company/ade/` 7개 저장소 (커밋은 [[README]] §1 표)
- 관련: [[ade-fundamentals]] (먼저 읽을 것) · [[README]] · [[paseo]] [[herdr]] [[orca]] [[openbot]] [[nanobot]] [[hermes-agent]] [[openclaw]]
- 코드 인용은 `ade/<repo>/<path>:<line>` 형식이다. 이 문서의 인용은 저장소별 문서에서 가져왔으며, 작성 시 파일 존재와 라인 범위를 다시 확인했다.
- 표기: **(판단)** 은 코드 사실이 아니라 이 문서의 설계 권고다. **(추정)** 은 코드로 확인하지 못한 내용이다.
- 이 문서는 법률 자문이 아니다. 라이선스·약관 항목은 사내 법무 확인이 필요하다.

---

## 0. 요약

- **공통점:** 7개 모두 "데몬이 상태를 갖고, 얇은 클라이언트가 붙고, SQLite에 저장하고, MCP로 확장하고, OS 샌드박스는 기본으로 꺼 둔다."
- **가장 큰 차이 3가지:**
  1. LLM 루프를 직접 갖는가(A형), 남의 CLI를 감싸는가(B형).
  2. 감싸는 방식이 PTY인가, 구조화 프로토콜인가.
  3. 승인을 누가 하는가: 사람, 정책, LLM, 자동.
- **사내 ADE를 만든다면 (판단):**
  - 뼈대는 **paseo**를 참조한다. 구조화 프로토콜 어댑터, 승인 중계, worktree, 에이전트 간 MCP가 가장 깔끔하다.
  - 터미널 지속성과 PTY 기초는 **herdr**를 참조한다.
  - 격리·승인·비밀 정책은 **hermes-agent**와 **openclaw**의 설계를 참조한다.
  - 7개 모두 약한 **OS 샌드박스 기본 적용, 중앙 정책, 감사 로그, 사내 인증**은 직접 채워야 한다.
  - openbot은 PolyForm Noncommercial이라 회사 업무 용도로는 코드를 쓰지 않는다. 아이디어 수준 참고에 그친다.

---

## 1. 공통점

| # | 공통점 | 의미 | 예외·편차 |
|---|---|---|---|
| 1 | **데몬 ↔ 얇은 클라이언트 분리** | 상태(프로세스, PTY, 세션)는 오래 사는 데몬이 쥐고, UI는 붙었다 떨어진다. 앱을 닫아도 에이전트가 계속 돈다 | (A)형은 데몬 대신 "게이트웨이"라 부른다 |
| 2 | **에이전트는 별도 자식 프로세스** | (B)형은 Claude Code·Codex 등을 자식으로 띄운다. (A)형도 셸 도구는 자식 프로세스로 실행한다 | — |
| 3 | **SQLite가 저장소 표준** | WAL 모드, FTS5 검색. 장기 기억은 `MEMORY.md`·`SKILL.md` 같은 Markdown | herdr는 DB 없이 `session.json` + 살아 있는 PTY |
| 4 | **git worktree가 병렬 작업 단위** | 에이전트마다 디렉토리와 브랜치를 나눈다 | (A)형은 worktree 개념이 약하다 |
| 5 | **MCP 양방향** | 사용자 MCP 서버를 에이전트에 주입하고, 도구 자신도 MCP 서버(또는 CLI/소켓 API)가 되어 에이전트가 다른 에이전트를 부른다 | herdr는 MCP 대신 JSON 소켓 API, orca는 CLI + 스킬 |
| 6 | **OS 샌드박스 기본 꺼짐** | 격리는 worktree(보안 경계 아님)와 각 CLI 자체 샌드박스에 맡긴다 | nanobot(bwrap/seatbelt), openclaw(docker), hermes(docker 등)는 **선택** 옵션으로 제공 |
| 7 | **원격·모바일을 1급으로** | 폰에서 승인 버튼을 누르는 시나리오를 모두 지원한다 | 방식은 제각각(§2 축7) |
| 8 | **훅·스킬로 에이전트를 "교육"** | 각 CLI의 hook 설정에 상태 보고 스크립트를 걸고, `SKILL.md`로 "이 ADE를 이렇게 써라"를 가르친다 | — |

---

## 2. 차이점 — 설계 축별 비교

### 축1. LLM 루프 소유

| 유형 | 도구 | 특징 |
|---|---|---|
| 자체 루프만 | nanobot, hermes-agent | 프로바이더 추상화·프롬프트·컨텍스트 압축을 직접 구현 |
| 자체 + 외부 하네스 | openclaw | `AgentHarness` 계약 뒤에 builtin 루프·Codex·Claude CLI·ACP를 런마다 고른다 (`ade/openclaw/src/agents/harness/types.ts:657-677`, `ade/openclaw/src/agents/harness/selection.ts:257-272`) |
| 외부 CLI만 | paseo, openbot, orca, herdr | 루프는 Claude Code·Codex 안에 있다 |

### 축2. 외부 에이전트 연결 방식

| 방식 | 도구 | 구현 |
|---|---|---|
| **구조화 프로토콜, 공통 인터페이스로 정규화** | paseo | `AgentClient`/`AgentSession` 인터페이스 + 프로바이더별 어댑터 (`ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:856-896`, `ade/paseo/packages/server/src/server/agent/provider-registry.ts:178-217`) |
| **구조화 프로토콜, Codex app-server를 공통어로** | openbot | 모든 프로바이더가 `thread/start`·`turn/start` 같은 Codex 메서드를 받아 각자 번역한다 (`ade/openbot/src/backend/agent-client.ts:32-111`, `ade/openbot/src/backend/claude-client.ts:1385-1440`) |
| **PTY 셸에 명령을 타이핑** | orca | 로그인 셸을 PTY에 띄운 뒤 `claude ... -- '<prompt>'`를 bracketed paste로 입력한다 (`ade/orca/src/shared/agent-launch/startup/tui-agent-startup.ts:124-131`). Chat 모드만 Agent SDK |
| **PTY 직접 + 감지** | herdr | `openpty` + `setsid` + `TIOCSCTTY`, 사용자가 pane에서 직접 실행 (`ade/herdr/vendor/portable-pty/src/unix.rs:257`, `:271`) |
| **CLI stream-json 직접** | openclaw | `claude --session-id/--resume` + stream-json (`ade/openclaw/extensions/anthropic/cli-backend.ts:185-260`) |

두 정규화 전략의 차이:
- **paseo식 자체 인터페이스:** 위(데몬)가 프로바이더를 전혀 모른다. 대신 인터페이스를 직접 설계·유지해야 한다.
- **openbot식 "가장 풍부한 프로토콜을 공통어로":** 설계 비용이 적다. 대신 Codex 프로토콜이 바뀌면 전체가 흔들린다.

### 축3. 상태 감지

| 도구 | 1순위 | 보조 | 정확도 |
|---|---|---|---|
| paseo, openbot | 프로토콜 이벤트 (`turn_started`, `permission_requested`) | Claude `CLAUDE_CODE_EMIT_SESSION_STATE_EVENTS` 등 | 높음 |
| orca | 루프백 HTTP 훅 서버 (127.0.0.1 + UUID 토큰) (`ade/orca/src/main/agent-hooks/server/server-lifecycle.ts:210`) | OSC 7501, 터미널 타이틀 글리프 | 중상 |
| herdr | OSC 7501 → 훅 → `/proc` tpgid + 화면 패턴 manifest (`ade/herdr/src/platform/linux.rs:654-663`) | 원격 manifest 갱신 | 중 (추정 기반) |

### 축4. 승인 모델 — 기본값이 가장 크게 갈린다

| 도구 | 누가 판단하나 | 기본값 | 근거 |
|---|---|---|---|
| paseo | 정책 → 사람(UI 카드·CLI·부모 에이전트) | 프로바이더 모드에 따름 | `ade/paseo/packages/server/src/server/agent/agent-manager.ts:8298` |
| orca, herdr | 사람이 터미널에서 CLI 프롬프트에 직접 답함 | CLI 기본값 | — |
| hermes-agent | 바닥 규칙 → allowlist → 위험 패턴 → 사람 또는 **보조 LLM 판정** | `approvals.mode: smart` | `ade/hermes-agent/approval/gate.py:1478`, `ade/hermes-agent/hermes_cli/config_defaults.py:1604-1620` |
| openclaw | exec 정책 (`deny/allowlist/full` × `ask off/on-miss/always`) | **`security=full`, `ask=off`** | `ade/openclaw/src/infra/exec-approvals-config.ts:102-104` |
| openbot | 자동 승인 레지스트리 | **access `full` + auto-approve `true`** | `ade/openbot/packages/contracts/src/ipc-agents.ts:36-38`, `ade/openbot/packages/contracts/src/ipc-approvals.ts:78-81` |
| nanobot | 도구 호출별 승인 없음, 사전 정책만 | 워크스페이스 제한(새 프로필) | `ade/nanobot/nanobot/agent/hook.py:128` |

### 축5. 격리

| 도구 | 기본 | 선택 가능한 강한 격리 |
|---|---|---|
| paseo | worktree | 플러그인 `wrap` 접두어, Docker 배포 (`ade/paseo/packages/server/src/server/agent/providers/claude/query.ts:99-141`) |
| orca | worktree | SSH 호스트, 워크스페이스별 VM |
| herdr | 없음 (worktree 선택) | — |
| openbot | 없음 | Codex/Claude 자체 샌드박스, macOS `sandbox-exec`만 (`ade/openbot/src/backend/claude-workspace-sandbox.ts:14-28`) |
| nanobot | 없음 | bwrap/seatbelt — 네트워크는 열림 (`ade/nanobot/nanobot/execution/sandbox.py:38-76`) |
| openclaw | `off` | docker/podman/ssh 백엔드 (`ade/openclaw/src/agents/sandbox/config.ts:243`) |
| hermes-agent | `local` | docker(`--cap-drop ALL`, `no-new-privileges`), modal, daytona, ssh (`ade/hermes-agent/terminal_backends/docker.py:423`) |

### 축6. 실행 모델 — "무엇이 일의 단위인가"

| 모델 | 도구 | 설명 |
|---|---|---|
| **세션 중심** | paseo | 에이전트 = 세션. 프롬프트를 보내면 턴이 돈다 |
| **메일박스 중심** | openbot | 에이전트 = 영속 메일박스 + 교체 가능한 CLI 세션. 사용자·다른 에이전트·루틴 입력이 모두 큐로 들어가고 `DrainScheduler`가 lane별로 턴을 시작한다 (`ade/openbot/src/backend/agent/drain-scheduler.ts:842-851`) |
| **pane 중심** | herdr, orca | 에이전트 = 터미널 pane. 사람이 쓰는 화면이 곧 단위 |
| **채널 메시지 중심** | nanobot, openclaw, hermes | 메신저 메시지 1건 = 턴 |

### 축7. 원격 접속

| 도구 | 방식 | 보안 포인트 |
|---|---|---|
| paseo | 아웃바운드 WSS → 릴레이 → 클라이언트, Noise_NK E2EE | 릴레이는 암호문만 본다. 다만 비밀번호가 없으면 로컬 데몬이 무인증 owner로 받는다 ([[paseo]] §11) |
| openbot | WebRTC (Cloudflare는 계정·티켓만) | — |
| orca | SSH 위에 `orcad` 배포 | 원격 호스트에서도 같은 런타임 |
| herdr | SSH stdio 브리지 | 기존 SSH 인증을 그대로 쓴다 |
| openclaw | WS + ed25519 기기 서명 페어링 | 위험 바인딩 설정을 감사 도구로 경고 |

### 축8. 규모와 복잡도

| 도구 | 비테스트 코드 (대략) | 사내 참조 난이도 |
|---|---|---|
| herdr | ~17만 줄 | 낮음 (Rust 단일 바이너리) |
| nanobot | ~27만 줄 | 낮음 |
| paseo | ~84만 줄 | 중간 |
| openbot | ~154만~265만 줄 | 높음 (단일 파일 5~9천 줄) |
| hermes-agent | ~230만 줄 | 높음 |
| orca | ~485만 줄 | 매우 높음 |
| openclaw | ~535만 줄 | 매우 높음 |

### 한 표 요약

| 축 | paseo | orca | openbot | herdr | nanobot | hermes | openclaw |
|---|---|---|---|---|---|---|---|
| 루프 | 외부 | 외부 | 외부 | 외부 | 자체 | 자체 | 자체+외부 |
| 연결 | 프로토콜 | PTY 타이핑 | 프로토콜(Codex 공통어) | PTY | — | ACP·codex 옵션 | stream-json·ACP·app-server |
| 상태 | 이벤트 | 훅+OSC | 이벤트 | /proc+OSC | — | — | — |
| 승인 기본 | 모드별 | CLI | **자동** | CLI | 없음 | LLM 판정 | **전권** |
| 격리 기본 | worktree | worktree | 없음 | 없음 | 없음 | 없음 | 없음 |
| 실행 단위 | 세션 | pane | 메일박스 | pane | 채널 메시지 | 채널 메시지 | 채널 메시지 |
| 라이선스 | Apache-2.0 | MIT | **PolyForm NC** | Apache-2.0 | MIT | MIT | MIT |

---

## 3. 도구별 한 줄 성격과 배울 점

| 도구 | 한 줄 성격 | 사내 ADE에서 배울 점 | 따라 하지 말 것 |
|---|---|---|---|
| **paseo** | 구조화 프로토콜 기반 로컬 데몬 ADE | 프로바이더 어댑터 인터페이스, 승인 라운드트립, worktree 수명주기, 에이전트별 토큰 MCP, 권한 상승 방지, E2EE 릴레이 | 무비밀번호 기본 모드 |
| **herdr** | 에이전트 인식 터미널 멀티플렉서 | PTY 생성의 OS 정석, pane별 poll 스레드, 데몬 detach/attach, OSC 7501, fd 누수 방지 | 화면 패턴 추정에만 기대기 |
| **orca** | 47종 CLI를 PTY로 감싸는 거대 Electron ADE | Rust PTY 호스트 live handover(앱 업데이트 중에도 세션 유지), worktree 명명 규칙, `orca.yaml` setup 훅, 루프백 훅 서버 | 사용자 `~/.claude/settings.json` 직접 수정, CSP 없는 renderer, 셸 타이핑 |
| **openbot** | 메일박스 기반 멀티에이전트 사무실 | 메일박스·lane 실행 모델, 도구 노출 3경로(dynamicTools / in-process MCP / 루프백 MCP) — **아이디어만** | 기본 전권+자동 승인, 승인 없는 에이전트 간 위임 |
| **nanobot** | 작은 자체 루프 개인 비서 | 에이전트 루프 교과서, bwrap 구성(설정 디렉토리 tmpfs로 가리기), SSRF 가드 | 네트워크 열린 샌드박스 |
| **hermes-agent** | 자기개선형 개인 에이전트 | **명문화된 신뢰 모델**("유일한 경계는 OS"), 다층 승인 게이트, 자식 프로세스 env에서 비밀 제거, docker 하드닝 | LLM 판정 승인을 경계로 여기기, 기본 자동 학습 반영 |
| **openclaw** | 메신저 게이트웨이 + 하네스 플랫폼 | 하네스 추상화(자체 루프와 외부 CLI 혼용), exec 정책 축 설계, 보안 감사 명령 | 기본 `security=full`, 구독 인증 재사용 |

---

## 4. 사내 ADE를 목표로 할 때

### 4.1 먼저 정해야 할 설계 결정

| 결정 | 선택지 | 권고 (판단) |
|---|---|---|
| ① 루프를 만들 것인가 | 자체 루프 / 외부 CLI 구동 / 혼합 | **외부 CLI 구동**(B형). 루프 품질 경쟁은 벤더가 한다. 사내 가치는 관리·정책·통합에 있다 |
| ② 연결 방식 | PTY / 구조화 프로토콜 | **구조화 프로토콜 우선**(Agent SDK, codex app-server, ACP). PTY는 "아무 CLI나 띄우는 터미널 pane" 기능으로만 |
| ③ 실행 위치 | 개발자 로컬 / 사내 원격 dev VM / 컨테이너 풀 | 사내라면 **원격 dev VM 또는 컨테이너** 쪽이 격리·감사·비밀 관리에 유리. 로컬은 MVP용 |
| ④ 격리 수준 | worktree / OS 샌드박스 / 컨테이너 / VM | **worktree + 컨테이너(또는 bwrap) + 네트워크 egress 제한**을 기본값으로 |
| ⑤ 승인 정책의 주인 | 개인 / 팀 / 회사 | 회사 정책(deny 목록·허용 도메인) → 팀 → 개인 순의 **계층형** |
| ⑥ LLM 접속 경로 | 개인 구독 / 회사 API 키 / 클라우드(Bedrock·Vertex) / 사내 게이트웨이 | **회사 계약 경로 + 사내 LLM 게이트웨이**. 개인 구독 재사용은 피한다 (§5) |
| ⑦ 데이터 보관 | 로컬만 / 중앙 수집 | 프롬프트·도구 호출·승인 기록은 **중앙 감사 로그**로 |

### 4.2 권장 레퍼런스 아키텍처 (판단)

```
 ┌───────────── 클라이언트 ─────────────┐
 │ 웹 UI · 데스크톱 · IDE 확장 · CLI · 모바일 │   ← 사내 SSO(OIDC) 로그인
 └──────────────────┬──────────────────┘
                    │ WSS (세션 토큰, RBAC)
 ┌──────────────────▼─────────────────────────────────────────────────────────┐
 │ ADE 컨트롤 플레인 (사내 서버)                                                   │
 │  · 사용자/팀/프로젝트 · 정책 저장소(승인 규칙, 허용 도구, egress 목록)               │
 │  · 감사 로그(OTel) · 비용/쿼터 · 워커 스케줄러                                     │
 └──────────────────┬─────────────────────────────────────────────────────────┘
                    │ mTLS
 ┌──────────────────▼─────────────────────────────────────────────────────────┐
 │ ADE 워커 데몬 (개발자 VM 또는 컨테이너 호스트마다 1개)   ← paseo 데몬 구조 참조      │
 │  AgentManager ── ProviderAdapter ─┬─ ClaudeAdapter (Agent SDK query + canUseTool)│
 │      │                            ├─ CodexAdapter  (app-server JSON-RPC)        │
 │      │                            └─ ACPAdapter    (ACP ndjson)                 │
 │  PolicyEngine: 컨트롤 플레인 정책 → 자동 허용/거부 → 나머지만 사람에게              │
 │  WorkspaceService: git worktree + setup 스크립트 + 포트 할당 + untrusted PR 차단  │
 │  SandboxLauncher: 에이전트 프로세스를 bwrap/컨테이너로 감싸 spawn (spawn 주입 지점)  │
 │  SessionStore: SQLite(타임라인·핸들) · TerminalHost: PTY 유지(herdr/orca 참조)      │
 │  MCP 엔드포인트: 에이전트별 토큰, 상위 모드 상속 제한 (paseo §5.4 참조)              │
 └──────────────────┬─────────────────────────────────────────────────────────┘
                    │ spawn (stdio)          egress 프록시 → 허용 도메인만
 ┌──────────────────▼──────────────┐   ┌──────────────────────────────────────┐
 │ claude / codex / ACP 에이전트      │──►│ 사내 LLM 게이트웨이 → Anthropic·OpenAI·  │
 │ (worktree cwd, 샌드박스 안)        │   │ Bedrock·Vertex·사내 모델                │
 └─────────────────────────────────┘   └──────────────────────────────────────┘
```

paseo의 spawn 주입 지점(`spawnClaudeCodeProcess`, `ade/paseo/packages/server/src/server/agent/providers/claude/query.ts:99-141`)이 핵심이다. SDK가 CLI를 띄우는 순간을 가로채므로, 여기서 샌드박스 래퍼(bwrap·컨테이너)를 씌울 수 있다. paseo는 이미 플러그인 `wrap` 접두어로 같은 일을 한다.

### 4.3 구성요소별 참조 표

| 구성요소 | 1차 참조 | 코드 위치 | 왜 이걸 보나 | 주의 |
|---|---|---|---|---|
| 프로바이더 어댑터 인터페이스 | paseo | `ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:856-896`, `:1030` | 입구·출구·정지점을 메서드로 분리한 최소 인터페이스 | 이벤트 타입(`:456`)이 풍부하니 MVP에서는 축소 |
| Claude 구동 | paseo (+ orca Chat 모드) | `ade/paseo/packages/server/src/server/agent/providers/claude/query.ts:99-141`, `ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:4451` | spawn 주입, `canUseTool`, resume | `allowDangerouslySkipPermissions` 상시 on은 그대로 따르지 말 것 |
| Codex 구동 | paseo | `ade/paseo/packages/server/src/server/agent/providers/codex/app-server-transport.ts:323-338` | 줄 단위 JSON-RPC 최소 구현, 서버→클라이언트 승인 요청 | Codex 샌드박스 프리셋 매핑(`ade/paseo/packages/server/src/server/agent/providers/codex-app-server-agent.ts:389-410`) 참고 |
| ACP 구동 | paseo | `ade/paseo/packages/server/src/server/agent/providers/acp-agent.ts:1779`, `:3267` | 공식 `@agentclientprotocol/sdk` 사용 예 | auto-accept 분기 |
| 승인 라운드트립 | paseo | `ade/paseo/packages/server/src/server/agent/agent-manager.ts:8298` | 정책 선판단 → pending map → UI → resolve | 중복 제출 방지(inFlight) 포함 |
| 승인 정책 축 설계 | openclaw, hermes | `ade/openclaw/src/infra/exec-approvals-core.ts:15-18`, `ade/hermes-agent/approval/gate.py:1478` | `security × ask` 2축, "바닥 규칙은 설정으로도 못 끈다" | LLM 판정(smart)은 보조로만 |
| worktree 서비스 | paseo, orca | `ade/paseo/packages/server/src/utils/worktree.ts:1957`, `ade/orca/src/main/git/worktrees/creation/worktree-add.ts:233-247` | repo 단위 직렬화, `--no-track -b`, 이름 충돌 처리, archive | — |
| 외부 PR 보호 | paseo | `ade/paseo/packages/server/src/server/workspace-automation-gate.ts:5-28` | 포크 PR worktree에서 setup 스크립트 자동 실행 차단 | 사내에서도 외부 기여 저장소면 필수 |
| 에이전트 간 호출 | paseo | `ade/paseo/packages/server/src/server/agent/runtime-mcp-config.ts:34-60`, `ade/paseo/packages/server/src/server/agent/create-agent-mode.ts:229-254` | 에이전트별 토큰 MCP, 자식 권한 상한 | 무한 위임·비용 폭주 제한은 직접 추가 |
| PTY·터미널 지속 | herdr, orca | `ade/herdr/vendor/portable-pty/src/unix.rs:228-280`, `ade/orca/src/main/pty/rust-pty-host/pty-backend.ts:286-304` | setsid/TIOCSCTTY/cloexec 정석, 데몬 재시작에도 PTY 유지 | — |
| 상태 보고 표준 | herdr, orca | `ade/herdr/src/pane/osc.rs:540-544` | OSC 7501은 소켓 없이 SSH 너머에서도 동작 | 사내 래퍼 CLI가 직접 내보내게 하면 정확도가 오른다 |
| 비밀 스크러빙 | hermes | `ade/hermes-agent/terminal_backends/local_env_policy.py:30-47` | 셸·MCP 자식에 넘기는 env에서 API 키·토큰 제거 | — |
| 컨테이너 하드닝 | hermes | `ade/hermes-agent/terminal_backends/docker.py:423` | cap-drop ALL, no-new-privileges, 자원 제한 | — |
| bwrap 구성 | nanobot | `ade/nanobot/nanobot/execution/sandbox.py:38-76` | 설정 디렉토리를 tmpfs로 가리기, 워크스페이스만 rw | 네트워크 격리(`--unshare-net` + 프록시)는 추가해야 함 |
| 로컬 RPC 보호 | paseo, orca | `ade/paseo/packages/server/src/server/agent/mcp-token-registry.ts:22-28` | 랜덤 토큰, 해시 저장, 0600 소켓, peer UID 검증 | — |
| 실행 모델(큐) | openbot (아이디어만) | `ade/openbot/src/backend/agent/drain-scheduler.ts:842-851` | 에이전트 입력을 영속 큐로 받아 lane별 직렬 처리 | **코드 사용 금지**(§4.6) |

### 4.4 7개 도구에 없거나 약해서 사내용으로 직접 만들어야 할 것

1. **OS 샌드박스 기본 적용 + 네트워크 egress 제어.** 7개 모두 기본 꺼짐이다. 컨테이너/bwrap에 `--unshare-net`을 걸고, 허용 도메인(사내 git, 패키지 미러, LLM 게이트웨이)만 프록시로 연다. hermes SECURITY.md의 "적대적 LLM에 대한 유일한 경계는 OS다"(`ade/hermes-agent/SECURITY.md:58-66`)를 설계 원칙으로 채택한다.
2. **중앙 정책 배포.** 회사 단위 deny 규칙, 허용 MCP 서버 목록, 모드 상한. 개인이 끌 수 없어야 한다. Claude Code는 관리형 설정(managed settings)으로 이를 지원한다(§5).
3. **감사 로그.** 누가 어떤 프롬프트로 어떤 명령을 실행했고 누가 승인했는지. paseo 타임라인 SQLite 스키마(`ade/paseo/packages/server/src/server/agent/timeline/internal/sqlite-backend.ts:56-128`)를 출발점으로, 중앙 수집(OpenTelemetry)을 붙인다.
4. **사내 인증·RBAC.** 7개 도구의 인증은 "개인 1명"이 전제다(비밀번호, 페어링 링크, SSH 키). SSO(OIDC)와 프로젝트별 권한이 필요하다.
5. **비밀 주입 방식.** 에이전트에 개발자 개인 자격증명(`~/.ssh`, 클라우드 키)이 그대로 보이지 않게 한다. 단기 토큰을 발급해 샌드박스 안에만 넣는다.
6. **비용·쿼터.** 에이전트가 에이전트를 부르는 구조(§3 paseo)는 비용이 폭증할 수 있다. 사용자·프로젝트별 상한, 재귀 깊이 제한이 필요하다.
7. **사용자 전역 설정 비침범.** 훅이 필요하면 사용자 `~/.claude/settings.json`을 고치지 말고(orca 반면교사), SDK 옵션이나 프로젝트/관리형 설정으로 주입한다.
8. **데이터 유출 경계.** 코드·프롬프트가 외부 LLM으로 나간다. 저장소 등급별로 허용 모델(외부 API / 사내 모델)을 정책으로 나눈다.

### 4.5 반면교사 목록

| 하지 말 것 | 출처 | 이유 |
|---|---|---|
| 기본 전권 + 자동 승인 | openbot, openclaw | 프롬프트 인젝션 한 번이면 RCE |
| LLM 판정 승인을 보안 경계로 취급 | hermes(smart) | 판정 LLM도 인젝션 대상이다. hermes 자신도 휴리스틱일 뿐이라고 명시 |
| 무인증 로컬 데몬 | paseo 기본 | 같은 머신의 다른 사용자·포워딩 도구가 owner가 된다 |
| 사용자 전역 설정 파일 수정 | orca, herdr(설치 시) | 다른 도구와 충돌, 언인스톨 후 잔재 |
| 셸에 명령 타이핑 | orca | 셸 준비 감지·이스케이프·타이밍 버그가 끝없이 나온다 |
| 승인 없는 에이전트 간 위임 | openbot | 한 에이전트 탈취가 전파된다 |
| CSP 없는 Electron renderer | orca | XSS가 곧 PTY spawn 권한 |
| 개인 구독 인증 재사용 | openclaw, openbot | 약관·과금·감사 문제 (§5) |
| 거대 단일 파일·전 벤더 우회 로직 누적 | openbot, orca | 지원 프로바이더를 2~3개로 좁혀 시작할 것 |

### 4.6 라이선스 — 코드를 가져올 수 있는가

| 저장소 | 라이선스 | 사내 사용·코드 차용 | 의무 |
|---|---|---|---|
| paseo | Apache-2.0 (서드파티 컴포넌트 제외, `ade/paseo/LICENSE:1-9`) | 가능 | 저작권·LICENSE 고지, 수정 파일 표시. 서드파티 디렉토리는 개별 확인 |
| herdr | Apache-2.0 (`ade/herdr/LICENSE:1-3`, 2026-07 AGPL+상용에서 변경) | 가능 | 위와 같음. **변경 이전 버전(AGPL)을 가져오지 않도록 커밋 확인** |
| orca, nanobot, hermes-agent, openclaw | MIT | 가능 | 저작권·허가 고지 유지 |
| openbot | **PolyForm Noncommercial 1.0.0** (`ade/openbot/LICENSE:1`) | **회사 업무 목적의 사용·차용 불가.** 허용 목적은 개인 학습·연구, 비영리 단체 등이다(`ade/openbot/LICENSE:31-37`). 상업 라이선스는 별도 문의 (`ade/openbot/LICENSE:77`) | 아이디어·아키텍처 개념만 참고하고 코드는 보지 않고 새로 작성하는 편이 안전 (판단, 법무 확인 필요) |

추가로, 각 저장소의 `package.json`/`Cargo.toml` 의존성 라이선스도 개별 확인 대상이다. 특히 Electron 앱은 서드파티 번들이 많다.

### 4.7 단계별 로드맵 (판단)

| 단계 | 범위 | 참조 |
|---|---|---|
| **MVP** (단일 개발자 머신) | 데몬 1개 + Claude(Agent SDK)·Codex(app-server) 어댑터 2개, worktree 생성/삭제, 승인 카드, SQLite 타임라인, 웹 UI | paseo §4·§5·§9 |
| **v1** (팀 파일럿) | 컨테이너/bwrap 샌드박스 기본, egress 프록시, 정책 엔진, 감사 로그, SSO, 사내 LLM 게이트웨이 | hermes 격리·비밀, openclaw 정책 축, §4.4 |
| **v2** (조직 확장) | 원격 dev VM 풀, 에이전트 간 MCP 위임(상한 포함), 모바일 승인, ACP 어댑터, PR 연동 | paseo §5.4·§6, orca SSH/VM, herdr 터미널 지속 |

### 4.8 프로토타입으로 먼저 해 볼 실험 (판단)

1. Agent SDK `query()` + `canUseTool`로 승인 콜백을 콘솔에 찍는 50줄 스크립트를 만든다. 승인 라운드트립을 몸으로 익힌다.
2. 같은 스크립트에서 SDK의 프로세스 spawn을 가로채 `bwrap --unshare-net ...`으로 감싸 본다. 네트워크가 막히면 어디가 깨지는지 확인한다(LLM 호출은 CLI가 하므로, 게이트웨이 경로만 여는 프록시가 필요해진다).
3. `codex app-server`를 직접 띄워 `thread/start` → `turn/start`를 손으로 보내고, `requestApproval` 요청이 오는 것을 본다.
4. 두 어댑터를 하나의 `AgentSession` 인터페이스 뒤로 합친다. 여기까지가 MVP의 심장이다.

---

## 5. Claude Agent SDK로 구동할 때 확인할 것

Anthropic 공식 문서를 2026-12-14에 확인한 내용이다. 문서는 자주 바뀌므로 구현 직전에 다시 확인한다. 세부 필드(`canUseTool` 시그니처, 훅 이벤트 전체 목록, SDK `sandbox` 옵션 필드)는 이번에 확인하지 못했다.

### 5.1 인증과 약관 — 가장 먼저 걸리는 부분

| 항목 | 내용 | 출처 |
|---|---|---|
| 인증 수단 | `ANTHROPIC_API_KEY`, 또는 클라우드 경로 `CLAUDE_CODE_USE_BEDROCK=1` / `CLAUDE_CODE_USE_VERTEX=1` / `CLAUDE_CODE_USE_FOUNDRY=1`. SDK는 `.env`를 자동으로 읽지 않으므로 실행 프로세스 환경에 넣는다 | https://code.claude.com/docs/en/agent-sdk/quickstart.md |
| **구독 로그인 재사용** | 사전 승인 없이는, 제3자 개발자가 Agent SDK로 만든 제품에서 claude.ai 로그인(Pro/Max)이나 그 rate limit을 제공하는 것을 Anthropic이 허용하지 않는다 | https://code.claude.com/docs/en/agent-sdk/overview.md |
| 약관 | Agent SDK 사용에는 Commercial Terms of Service가 적용된다. 개별 컴포넌트에 자체 LICENSE가 있으면 그것을 따른다 | 같은 페이지 "License and terms", https://www.anthropic.com/legal/commercial-terms |
| LLM 게이트웨이 | `ANTHROPIC_BASE_URL`로 사내 게이트웨이를 지정할 수 있다. 게이트웨이 자격증명을 쓰면 구독 한도가 아니라 게이트웨이 경로로 과금된다 | https://code.claude.com/docs/en/llm-gateway.md |

**사내 ADE 결론 (판단):**
- 개발자 개인 구독을 ADE가 대신 쓰는 구조는 만들지 않는다. openclaw의 `subscriptionAuthDispatch`(`ade/openclaw/extensions/anthropic/cli-backend.ts:231`)나 openbot의 "구독 로그인 재사용"은 따라 하지 않는다.
- 회사 API 키, Bedrock·Vertex, 또는 사내 LLM 게이트웨이(`ANTHROPIC_BASE_URL`)로 통일한다.
- 사내 전용 도구라도 사내 법무와 Anthropic 계약 담당에게 사용 형태를 확인한다.

### 5.2 권한 제어 — ADE 승인 중계 설계에 직접 영향

| 항목 | 내용 | 출처 |
|---|---|---|
| `permissionMode` | `default`, `acceptEdits`, `plan`, `bypassPermissions` 등 | https://code.claude.com/docs/en/agent-sdk/permissions.md |
| 평가 순서 | hooks → deny 규칙 → ask 규칙 → permission mode → allow 규칙 → `canUseTool` 콜백 | 같은 페이지 |
| deny 규칙 | `bypassPermissions`에서도 적용된다 | 같은 페이지 |
| `canUseTool` | **규칙으로 결정되지 않은 호출만** 콜백으로 온다. 자동 허용된 호출은 콜백을 거치지 않는다 | 같은 페이지 |

설계 함의 (판단):
- **승인 UI 중계는 `canUseTool` 하나로 끝나지만, 감사 로그를 `canUseTool`에서만 남기면 자동 허용된 호출이 빠진다.** 모든 도구 호출을 기록하려면 `PreToolUse`/`PostToolUse` 같은 훅에서 남긴다. paseo는 `canUseTool`로 승인을 받고(`ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:4451`) `Stop` 훅을 따로 단다.
- **회사 금지 규칙은 deny 규칙으로 넣는다.** bypass 모드에서도 적용되기 때문이다. `canUseTool`의 판단에만 맡기면 모드 전환으로 우회될 수 있다.

### 5.3 샌드박스 — "켜면 안전"이 아니다

| 항목 | 내용 | 출처 |
|---|---|---|
| 메커니즘 | Linux는 bubblewrap + socat(설치 필요), macOS는 내장 기능 | https://code.claude.com/docs/en/sandboxing.md, https://code.claude.com/docs/en/sandbox-setup.md |
| 기본값 | 꺼짐. `sandbox.enabled: true`로 켠다 | 같은 문서 |
| 적용 범위 | Bash 계열 명령에만 적용된다. Read/Edit/Write 도구, command 훅, 로컬 MCP 서버는 샌드박스 밖에서 실행된다 | sandboxing.md |
| 실패 시 | 샌드박스를 쓸 수 없으면 기본적으로 샌드박스 없이 실행된다. 막으려면 `sandbox.failIfUnavailable: true` | sandbox-setup.md |
| 성격 | 문서 스스로 완전한 보안 경계가 아니라고 밝힌다 | sandboxing.md |

openbot의 Claude 워크스페이스 샌드박스 설정에 `failIfUnavailable`, `allowUnsandboxedCommands: false`가 들어 있는 것이 이 문서와 맞물린다(`ade/openbot/src/backend/claude-workspace-sandbox.ts:14-28`).

설계 함의 (판단): CLI 내장 샌드박스는 **2차 방어선**으로 켜 둔다. 1차 경계는 ADE가 에이전트 프로세스 전체를 감싸는 컨테이너/bwrap(§4.2 SandboxLauncher)로 둔다. 파일 도구와 MCP 서버까지 같은 경계 안에 들어가야 하기 때문이다.

### 5.4 세션 재개

| 항목 | 내용 | 출처 |
|---|---|---|
| 옵션 (TS) | `continue: true`(가장 최근 세션), `resume: <session_id>`, `forkSession: true` | https://code.claude.com/docs/en/agent-sdk/sessions.md |
| 세션 ID | result 메시지의 `session_id` | 같은 페이지 |
| 저장 위치 | `~/.claude/projects/<cwd 인코딩>/*.jsonl` (`CLAUDE_CONFIG_DIR` 설정 시 그 아래). 대화만 저장하고 파일 변경은 저장하지 않는다(파일 되돌리기는 file checkpointing) | 같은 페이지 |
| 다중 호스트 | 세션 저장소 어댑터로 다른 호스트에서 재개 가능 | https://code.claude.com/docs/en/agent-sdk/session-storage |

paseo가 `resume: claudeSessionId`와 `enableFileCheckpointing: true`를 같이 쓰는 이유가 이것이다([[paseo]] §4.2). 원격 VM 풀(로드맵 v2)에서는 워커가 바뀌어도 재개되도록 `CLAUDE_CONFIG_DIR`을 워크스페이스별로 분리하거나 세션 저장소 어댑터를 쓴다 (판단).

### 5.5 엔터프라이즈 기능 — 직접 만들지 말고 먼저 쓸 것

| 기능 | 내용 | 출처 |
|---|---|---|
| 관리형 설정 | Linux `/etc/claude-code/managed-settings.json`(+ `managed-settings.d/`), MCP 허용 목록 `managed-mcp.json`. 사용자 설정보다 우선한다 | https://code.claude.com/docs/en/managed-settings.md |
| 모니터링 | `CLAUDE_CODE_ENABLE_TELEMETRY=1` + `OTEL_*` 환경 변수로 OpenTelemetry 메트릭·이벤트(비용, 토큰, 세션 수 등) 전송. SDK가 띄우는 프로세스 환경에 설정해야 한다 | https://code.claude.com/docs/en/monitoring-usage.md |

§4.4의 "중앙 정책"과 "감사 로그"는 Claude 쪽은 이 두 기능으로 상당 부분 해결된다. ADE는 여기에 Codex·ACP 에이전트까지 포함한 **프로바이더 공통 정책·감사 계층**을 얹는 역할을 맡는다 (판단).
