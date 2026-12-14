# ADE 기본 틀 — 에이전트 런타임과 ADE는 어떻게 동작하는가 (스터디 입문)

- 작성: 2026-12-14
- 소스: `company/ade/` 7개 저장소 (커밋은 [[README]] §1 표)
- 관련: [[README]] [[herdr]] [[paseo]] [[nanobot]] [[hermes-agent]] [[openclaw]] [[orca]] [[openbot]]
- 목적: 저장소별 문서를 읽기 전에, 7개 도구가 공통으로 가진 **골격**을 한 번에 잡는다. 코드 인용은 `ade/<repo>/<path>:<line>` 형식이고, 이 문서에서 처음 인용한 라인은 작성 시 직접 열어 확인했다.
- 표기: **(비유)** 는 커널/NVMe 지식에 빗댄 설명이라 정확한 대응이 아니다. **(추정)** 은 코드로 확인하지 못한 내용이다.

---

## 1. 한 문장 정의

- **에이전트(agent)**: LLM에게 "도구 목록"을 주고, LLM이 도구 호출을 요청하면 실행해서 결과를 다시 넣어 주는 **while 루프**다. Claude Code, Codex CLI가 이것이다.
- **ADE(Agentic Development Environment)**: 이 에이전트 프로세스를 **여러 개 띄우고, 상태를 보고, 승인을 중계하고, 작업 디렉토리를 분리하고, 원격에서 붙게 해 주는 관리 계층**이다. paseo, orca, openbot, herdr가 이것이다.

즉 ADE는 LLM을 직접 부르지 않는다. **LLM을 부르는 프로그램을 관리한다.** 이 구분이 이 분야를 이해하는 첫 번째 축이다.

---

## 2. 3계층 모델

```
 ┌──────────────────────────────────────────────────────────────────────────────┐
 │ L3. 클라이언트      Electron 앱 · 모바일 · 웹 · TUI · CLI · 메신저(Slack/Telegram…) │
 │                    "사람이 보는 화면" — 상태 표시, 프롬프트 입력, 승인 버튼          │
 └───────────────▲──────────────────────────────────────────────┬───────────────┘
                 │ 이벤트 스트림 (WebSocket/IPC/소켓)               │ 명령 (프롬프트·승인·중단)
 ┌───────────────┴──────────────────────────────────────────────▼───────────────┐
 │ L2. 오케스트레이터 = ADE 데몬                                                     │
 │   프로세스 관리 · 출력 정규화 · 상태 감지 · 승인 중계 · worktree · 저장/재개 · 원격    │
 │   (paseo daemon, orca main process, openbot server, herdr server)             │
 └───────────────▲──────────────────────────────────────────────┬───────────────┘
                 │ stdout/PTY 바이트 or 구조화 이벤트                 │ stdin/PTY 입력 or RPC
 ┌───────────────┴──────────────────────────────────────────────▼───────────────┐
 │ L1. 에이전트 프로세스 = 자체 LLM 루프 (agent loop)                                  │
 │   claude · codex · opencode · copilot --acp · (A형 도구는 자기 안에 이 루프를 가짐)   │
 │        while(true){ LLM 호출 → 도구 호출 요청? → 실행 → 결과 append }              │
 └───────────────▲──────────────────────────────────────────────┬───────────────┘
                 │ 응답(텍스트·tool_use)                            │ HTTPS 요청(messages+tools)
 ┌───────────────┴──────────────────────────────────────────────▼───────────────┐
 │ L0. LLM API         Anthropic · OpenAI · OpenRouter · 로컬 모델 …               │
 └──────────────────────────────────────────────────────────────────────────────┘
```

7개 도구를 이 그림에 놓으면 다음과 같다.

| 도구 | 갖고 있는 계층 | 분류 |
|---|---|---|
| nanobot, hermes-agent | L1(자체 루프) + L3(메신저/웹) | (A) 개인 비서형 런타임 |
| openclaw | L1(자체 루프) + L2(외부 에이전트 하네스도 가능) + L3 | (A) + 일부 (B) |
| paseo, openbot, orca | L2 + L3 (L1은 남의 CLI) | (B) ADE |
| herdr | L2(터미널 멀티플렉서) + L3(TUI) | (B) ADE의 최소형 |

(A)형은 "L1을 직접 만든 것", (B)형은 "남이 만든 L1을 L2로 감싼 것"이다. Claude Code 자체는 L1이고, Claude Desktop의 Code 탭은 공개 기능 범주로 보면 L2+L3에 해당한다([[README]] §5).

---

## 3. L1: 에이전트 루프 — 모든 것의 원자

ADE를 이해하려면 먼저 감싸지는 대상이 어떻게 생겼는지 알아야 한다. 가장 작은 자체 루프 구현인 nanobot의 `AgentRunner`가 교과서적이다.

```
AgentRunner._run_core                                          ade/nanobot/nanobot/agent/runner.py:502
  while iteration+1 < max_iterations ...                       ade/nanobot/nanobot/agent/runner.py:614
    response = _request_model(messages, tools=registry.defs)   ← L0 호출 (스트리밍)
    if response.should_execute_tools:                          ade/nanobot/nanobot/agent/runner.py:682
        messages.append(assistant{tool_calls})
        results = execute_tool_calls(tools, response.tool_calls)  ade/nanobot/nanobot/agent/runner.py:774
        messages.append(tool{result} ...)                      ← 결과를 대화에 다시 넣음
        continue                                               ← 다시 LLM에게
    else:
        return final_text                                      ← 도구 호출이 없으면 한 "턴" 끝
```

핵심 개념 4개:

| 용어 | 뜻 |
|---|---|
| **턴(turn)** | 사용자 메시지 하나가 들어와서 LLM이 도구 호출 없이 최종 답을 낼 때까지. 안에서 루프가 수십 번 돌 수 있다 |
| **도구(tool)** | JSON Schema로 정의된 함수. `bash`, `read_file`, `edit`, MCP 서버가 제공하는 도구 등 |
| **승인(permission)** | 도구를 실행하기 **직전**에 "이거 실행해도 되나?"를 묻는 지점. 루프 안의 훅 하나다 |
| **세션(session/thread)** | 턴들이 쌓인 대화 기록. 이걸 저장해 두면 나중에 같은 맥락으로 이어서(resume) 할 수 있다 |

**(비유)** 에이전트 루프는 "LLM이 시스템 콜을 요청하는 프로세스"다. LLM은 직접 아무것도 못 하고 `tool_use`라는 요청만 낸다. 루프가 그 요청을 받아 실제 실행(커널 역할)을 하고 결과를 돌려준다. **승인은 syscall 진입 직전에 사용자 공간 감시자에게 판단을 묻는 seccomp user-notify와 비슷한 위치**에 있다.

ADE가 하는 일은 결국 이 루프의 **입구(프롬프트), 출구(이벤트), 중간 정지점(승인)** 을 바깥에서 잡는 것이다.

---

## 4. L2: ADE가 하는 7가지 일

모든 (B)형 도구는 아래 7가지를 구현한다. 도구마다 다른 것은 "어떤 방식으로"뿐이다.

```
          ① 구동        ② 정규화/감지      ③ 승인 중계      ④ 격리        ⑤ 저장/재개     ⑥ 접속        ⑦ 에이전트→에이전트
          spawn         events/state      permission       worktree      persist        clients       MCP 역주입
paseo     SDK·RPC·ACP   AgentStreamEvent  pending map      git worktree  SQLite+handle  WS+E2EE relay /mcp/agents
herdr     PTY           /proc+화면+OSC    (사람이 PTY에서)   선택          PTY 유지 데몬   소켓+SSH      JSON 소켓 API
orca      PTY(+SDK)     hook+OSC 7501     (사람이 PTY에서)   git worktree  sqlite        Electron IPC  CLI+스킬
openbot   SDK·RPC·ACP   Codex 이벤트형     자동(full)        worktree      SQLite 이벤트   WebRTC        자기 MCP 서버
```

### ① 구동: 에이전트 프로세스를 어떻게 띄우고 말을 거는가

두 가지 방식이 있고, 이것이 ADE 설계의 **가장 큰 분기점**이다.

```
 (가) PTY 방식 — "사람 대신 터미널을 쥔다"            (나) 구조화 프로토콜 방식 — "API로 말한다"
 ┌──────────┐  master fd   ┌──────────────┐       ┌──────────┐  stdin  ┌──────────────────┐
 │ ADE 데몬  │◄───────────►│ /dev/pts/N   │       │ ADE 데몬  │────────►│ codex app-server │
 │          │  바이트 스트림 │  └ shell     │       │          │ JSON-RPC│ claude (SDK)     │
 │ 화면 파싱 │  (ANSI 포함) │     └ claude │       │ 이벤트 수신│◄────────│ copilot --acp    │
 └──────────┘              └──────────────┘       └──────────┘  stdout └──────────────────┘
   herdr, orca(기본)                                 paseo, openbot, orca Chat 모드
```

| 항목 | (가) PTY | (나) 구조화 프로토콜 |
|---|---|---|
| 입력 | 키 입력을 흉내 낸다 (텍스트 쓰고 잠시 뒤 Enter) | `turn/start` 같은 RPC 호출 |
| 출력 | ANSI 화면 바이트 → 터미널 에뮬레이터로 렌더링 | `assistant_message`, `tool_call` 같은 이벤트 |
| 상태 알기 | 화면 패턴·프로세스 트리·훅으로 **추정** | 이벤트로 **정확히** 안다 |
| 승인 | 에이전트 TUI가 직접 묻는다 (사람이 터미널에서 답함) | 승인 요청이 이벤트로 온다 → ADE가 UI에 띄운다 |
| 장점 | 어떤 CLI든 붙는다. 사람이 쓰는 화면 그대로 | 모바일 등 다른 UI로 재구성 가능, 상태가 정확 |
| 단점 | 상태 추정이 깨지기 쉽다 | 프로토콜을 지원하는 에이전트만 붙는다 |

**(가) PTY의 OS 바닥** — herdr가 가장 정석이다.

```
openpty()                         master/slave 쌍 생성 (/dev/ptmx → /dev/pts/N)
fork → (자식, exec 전 pre_exec)
   setsid()                       새 세션 리더가 됨        ade/herdr/vendor/portable-pty/src/unix.rs:257
   ioctl(0, TIOCSCTTY, 0)         slave를 controlling tty로  ade/herdr/vendor/portable-pty/src/unix.rs:271
   exec(shell)                    → 사용자가/ADE가 shell에서 claude 실행
부모: master fd로 poll(2) 루프 — read하면 화면 바이트, write하면 키 입력  ([[herdr]] §4.2)
```

**(나) 구조화 프로토콜의 바닥**도 결국 **자식 프로세스 + stdio 파이프**다. 다만 바이트 대신 줄 단위 JSON이 흐른다. paseo의 Codex 클라이언트가 가장 짧게 보여 준다.

```ts
// ade/paseo/packages/server/src/server/agent/providers/codex/app-server-transport.ts:323-338
request(method, params) {
  const id = this.nextId++;
  this.child.stdin.write(`${JSON.stringify({ id, method, params })}\n`);   // 요청 = 한 줄 JSON
  return new Promise(...)  // stdout에서 같은 id의 응답 줄이 오면 resolve
}
```

**(비유)** NVMe를 아는 사람에게는 (나)가 익숙하다. 프롬프트 제출은 **SQ에 커맨드를 넣는 것**, stdout으로 올라오는 이벤트는 **CQ 엔트리**, `id`는 **CID(command identifier)** 로 요청과 완료를 짝짓는 것이다. 차이점은 완료가 한 번이 아니라 스트리밍 이벤트 여러 개로 온다는 것, 그리고 "승인 요청"처럼 **에이전트가 거꾸로 ADE에게 요청을 보내는** 방향이 있다는 것이다.

### ①-1. 구조화 프로토콜 3종

현재 사실상 표준은 셋이다([[README]] §4). 셋 다 "자식 프로세스 + stdio + JSON"이라는 바닥은 같다.

| 프로토콜 | 누가 정의 | 형태 | ADE 쪽 주요 호출 | 승인이 오는 방식 | 코드 예 |
|---|---|---|---|---|---|
| **Claude Agent SDK** | Anthropic | SDK가 `claude` CLI를 자식으로 띄우고 stream-json으로 통신. 앱은 `query()`의 async iterator만 본다 | `query({prompt, options})` | `canUseTool(tool, input)` **콜백**을 SDK가 호출 | `ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:4451` |
| **codex app-server** | OpenAI | 줄 단위 JSON-RPC over stdio | `thread/start`, `turn/start`, `turn/interrupt` | `item/commandExecution/requestApproval` 등 **서버→클라이언트 요청** | `ade/paseo/packages/server/src/server/agent/providers/codex-app-server-agent.ts:4568-4587` |
| **ACP** (Agent Client Protocol) | Zed 주도 공개 표준 | ndjson JSON-RPC over stdio | `newSession`, `prompt` | `requestPermission` 요청 | `ade/paseo/packages/server/src/server/agent/providers/acp-agent.ts:1779`, `:3267` |

**(비유)** LSP(Language Server Protocol)가 "에디터 ↔ 언어 서버"를 표준화했듯이, ACP는 "에디터/ADE ↔ 코딩 에이전트"를 표준화하려는 시도다. Agent SDK와 app-server는 벤더 전용 프로토콜이다.

ADE는 이 셋을 **하나의 내부 인터페이스로 감싼다.** paseo의 `AgentSession`이 대표적이다.

```ts
// ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:856-896 (발췌)
interface AgentSession {
  startTurn(prompt, options): Promise<{ turnId }>;              // :876  입구
  subscribe(callback: (event: AgentStreamEvent) => void);       // :878  출구
  respondToPermission(requestId, response);                     // :885  중간 정지점
  interrupt(): Promise<void>;                                   // :896  중단
}
// AgentClient = createSession()/resumeSession() 팩토리          // :1030
```

3절에서 말한 "입구, 출구, 중간 정지점"이 메서드 그대로 보인다. **(비유)** 커널 블록 계층의 `blk_mq_ops`처럼, 위(데몬)는 공통 인터페이스만 보고 아래(프로바이더 드라이버)가 프로토콜 차이를 흡수한다.

### ② 정규화와 상태 감지: 지금 에이전트가 뭘 하고 있나

ADE UI의 핵심은 사이드바의 "작업 중 / 입력 대기 / 완료" 표시다. 이걸 아는 방법도 둘로 갈린다.

**(나) 프로토콜 방식**: 각 프로바이더 출력을 공통 이벤트 타입으로 바꾼다.

```
AgentStreamEvent (ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:456)
  thread_started · turn_started · turn_completed/failed/canceled
  timeline { item: user_message | assistant_message | reasoning | tool_call | todo | error ... }
  permission_requested · permission_resolved · usage_updated · attention_required ...
```

`turn_started`가 오면 "작업 중", `permission_requested`면 "입력 대기", `turn_completed`면 "완료"다. 추정이 필요 없다.

**(가) PTY 방식**: 신호가 없으니 여러 단서를 우선순위대로 쓴다. herdr의 3단계가 정석이다([[herdr]] §6).

| 우선순위 | 단서 | 방법 |
|---|---|---|
| 1 | **OSC 7501** — 프로그램이 스스로 보고 | 에이전트(또는 래퍼)가 stdout에 `ESC ] 7501 ; state=working ESC \` 를 쓰면 ADE가 PTY 바이트에서 가로챈다 (`ade/herdr/src/pane/osc.rs:540-544`) |
| 2 | **훅(hook)** | Claude Code의 `SessionStart`/`Stop` 같은 훅에 스크립트를 걸어, 그 스크립트가 ADE 소켓에 상태를 보낸다. orca·herdr가 `~/.claude/settings.json`에 훅을 주입하는 이유 |
| 3 | **프로세스 + 화면** | `/proc/<shell_pid>/stat`의 tpgid로 지금 tty의 foreground 프로세스가 claude인지 보고(`ade/herdr/src/platform/linux.rs:654-663`), 화면 텍스트 패턴으로 "승인 프롬프트가 떠 있는지" 추정 |

**(비유)** 3번은 디바이스가 인터럽트를 안 주니 레지스터를 폴링해서 상태를 추정하는 것이고, 1번은 디바이스가 in-band로 상태 비트를 보내 주는 것이다. 그래서 1번이 있으면 나머지를 끈다.

### ③ 승인 중계: 루프의 정지점을 UI까지 끌어오기

에이전트가 위험한 도구를 쓰려 하면 루프가 **멈춰서 기다린다**. ADE는 그 대기를 원격 UI까지 연결한다. paseo 흐름([[paseo]] §9):

```
에이전트 루프                ADE 데몬                                    UI (데스크톱/모바일)
canUseTool("Bash",{cmd})  → pendingPermissions.set(id, {resolve})
   (Promise 대기 중)          emit permission_requested
                            AgentManager.onStreamPermissionRequested   ade/paseo/packages/server/src/server/agent/agent-manager.ts:8298
                              ├ 정책에 미리 허용? → 바로 allow (사람 안 거침)
                              └ 아니면 push 알림 + agent_permission_request → [허용] [거부] 카드
                                                                         ← 사용자가 누름
                            respondToPermission → resolve(Promise)
   ← {behavior:"allow"}      → 루프가 도구 실행 재개
```

기억할 점:
- 승인 대기는 그냥 **resolve되지 않은 Promise**(또는 응답이 안 온 RPC)다. 그래서 사람이 몇 시간 뒤에 폰으로 눌러도 루프가 이어진다.
- 정책 단계가 앞에 있다. "이 도구는 항상 허용", "목록에 없으면 거부" 같은 규칙이 사람보다 먼저 판단한다.
- (A)형 개인 비서들은 이 단계를 아예 생략하거나 LLM이 판정하게 둔 경우가 많다. nanobot은 도구 호출별 승인이 없고 사전 정책(워크스페이스 경계, SSRF 차단)만 있다([[nanobot]] §6.4). 메신저 입력이 들어오는 구조에서 이게 위험한 이유는 [[README]] §4-3.

### ④ 격리: git worktree

에이전트 여러 개가 **같은 저장소를 동시에** 고치면 서로의 변경을 덮어쓴다. 거의 모든 ADE의 답은 `git worktree`다.

```
repo/.git  ─┬─ repo/                      (사용자 작업 트리, main)
            ├─ ~/.paseo/worktrees/<hash>/feat-a   (에이전트 1, branch feat-a)
            └─ ~/.paseo/worktrees/<hash>/fix-b    (에이전트 2, branch fix-b)
   ↑ .git 객체 DB는 하나를 공유, 작업 디렉토리와 브랜치만 분리
```

paseo는 `git worktree add`를 한 곳에서만 호출하고(`ade/paseo/packages/server/src/utils/worktree.ts:1957`), 만든 뒤 저장소의 `paseo.json`에 적힌 setup 명령(`npm ci` 등)을 돌리고 포트를 worktree별로 따로 준다([[paseo]] §5.2).

**주의 — worktree는 보안 격리가 아니다.** 단지 다른 디렉토리일 뿐이고, 에이전트 프로세스는 여전히 같은 사용자 권한으로 홈 디렉토리 전체, 네트워크, `~/.ssh`에 접근할 수 있다. **(비유)** mount namespace도 chroot도 아니다. 그냥 `cd`가 다른 것이다. 7개 도구 모두 OS 샌드박스(bwrap, seatbelt, 컨테이너)를 기본으로 켜지 않는다([[README]] §4-2). 실제 격리는 Codex·Claude Code 자체 샌드박스나 사용자가 씌우는 컨테이너/VM에 맡긴다.

### ⑤ 저장과 재개

두 층으로 저장한다.

| 층 | 누가 저장 | 무엇을 | 예 |
|---|---|---|---|
| **에이전트 네이티브 세션** | L1 (각 CLI) | 실제 LLM 대화 컨텍스트 전부 | Claude Code는 `~/.claude/projects/<cwd>/` |
| **ADE 메타데이터** | L2 | 에이전트 목록, worktree 경로, 상태, UI용 타임라인, **네이티브 세션 핸들** | paseo `~/.paseo/paseo.db`(SQLite WAL) + `agents/*.json` |

ADE는 대화 전체를 다시 만들지 않는다. **핸들(세션 ID)만 들고 있다가** 재시작 후 `resume: sessionId`(Claude)나 `thread/resume`(Codex)으로 다시 붙는다([[paseo]] §7). PTY 방식(herdr)은 아예 **데몬이 PTY를 계속 쥐고 살아 있어서** 클라이언트가 떨어져도 에이전트가 안 죽는다(tmux와 같은 원리, [[herdr]] §5).

(A)형 개인 비서들도 SQLite(WAL, FTS5 검색)에 대화를 넣고, 장기 기억은 사람이 읽을 수 있는 `MEMORY.md`·`SKILL.md` 같은 Markdown으로 둔다([[README]] §4-4).

### ⑥ 접속: 데몬과 클라이언트 분리

거의 모든 ADE가 **데몬(상태 보유) ↔ 얇은 클라이언트(화면)** 로 나뉜다. 그래야 데스크톱을 닫아도 에이전트가 계속 돌고, 폰에서 같은 에이전트에 붙을 수 있다.

| 도구 | 로컬 | 원격 |
|---|---|---|
| paseo | WebSocket `/ws` | 릴레이 서버 경유 E2EE (Noise_NK) — 릴레이는 암호문만 봄 |
| herdr | Unix 소켓 | SSH stdio 브리지 |
| orca | Electron IPC | SSH로 원격 호스트에 `orcad` 배포 |
| openbot | 내부 서버 | WebRTC |

**(비유)** 서버가 상태를 갖고 클라이언트는 렌더링만 하는 구조는 X11/tmux와 같다.

### ⑦ 에이전트가 에이전트를 부른다: MCP 역주입

(B)형 ADE의 최근 공통 패턴이다. ADE가 **자기 자신을 MCP 서버로 열고**, 띄우는 에이전트마다 그 MCP 서버를 설정에 끼워 넣는다. 그러면 에이전트가 MCP 도구 `create_agent`로 **다른 에이전트를 띄우고, 결과를 받고, 그 자식의 승인 요청에 대신 답할** 수 있다.

```ts
// ade/paseo/packages/server/src/server/agent/runtime-mcp-config.ts:34-60 (요약)
mcpServers: {
  paseo: { type: "http", url: "http://127.0.0.1:<port>/mcp/agents",
           headers: { Authorization: `Bearer ${perAgentToken}` } },   // 에이전트별 토큰 → 누가 불렀는지 식별
  ...userMcpServers
}
```

자식이 끝나거나 승인이 필요하면 데몬이 부모에게 **새 사용자 메시지로 알림을 넣는다**([[paseo]] §5.4). 권한 상승을 막기 위해 자식은 부모보다 관대한 모드를 받을 수 없다. herdr는 MCP 대신 JSON 소켓 API(`agent.prompt`, `agent.wait`)와 스킬 문서로 같은 일을 한다.

---

## 5. 한 작업의 전체 수명 (paseo 기준, 끝에서 끝까지)

사용자가 폰에서 "로그인 버그 고쳐 줘"를 새 worktree에서 Claude로 시킨다고 하자.

```
[폰 앱]                [릴레이]           [paseo 데몬]                                    [claude 프로세스]
 create agent ──E2EE──►  중계  ─────────► Session.handleCreateAgentRequest
                                          ├ ④ createWorktreeCore → git worktree add
                                          ├ ⑦ MCP "paseo" + 토큰 주입
                                          └ ① ClaudeAgentClient.createSession
                                               SDK query() → spawn ─────────────────────► claude (cwd=worktree)
 send prompt ─────────────────────────►    startTurn(prompt) ── stream-json stdin ──────► 루프 시작
                                                                                          LLM 호출, Read/Grep...
 ◄── ② agent_stream(timeline) ◄──────────  이벤트 정규화 ◄── stdout SDKMessage ◄─────────  tool_use 결과
                                                                                          Bash("npm test") 하려 함
 ◄── ③ 승인 카드 + push ◄────────────────  permission_requested ◄── canUseTool 콜백 ◄────  (Promise 대기)
 [허용] ──────────────────────────────►   respondToPermission → resolve ──────────────► 실행 재개
 ◄── turn_completed ◄────────────────────  ⑤ 타임라인 SQLite 저장, sessionId 보관 ◄─────── 최종 답변
 (다음 날) resume ─────────────────────►  resume: sessionId 로 다시 spawn ─────────────► 같은 맥락으로 계속
```

이 그림 한 장에 7가지 일이 다 들어 있다. 다른 도구는 칸마다 구현만 바뀐다.
- herdr: ①이 PTY, ②가 `/proc`·OSC, ③은 사람이 터미널에서 직접.
- orca: ①이 PTY + 훅 주입.
- openbot: ③이 기본 자동 승인.

---

## 6. (A)형 개인 비서 런타임은 어디가 다른가

(A)형(nanobot, hermes-agent, openclaw)은 L1 루프를 직접 갖고, 앞단에 **게이트웨이**를 둔다.

```
Telegram/Slack/Discord/웹 … ─► 채널 어댑터 ─► 메시지 버스 ─► 에이전트 루프(L1, 자체) ─► LLM API
                                                    │                  │
                                                    ▼                  ▼
                                             세션 SQLite        도구: 셸·파일·웹·MCP·cron
```

| 관점 | (A) 개인 비서 | (B) ADE |
|---|---|---|
| 주 사용자 시나리오 | 24시간 켜 두고 메신저로 일 시키기 | 코드 저장소에서 여러 에이전트 병렬 개발 |
| LLM 호출 | 직접 (프로바이더 추상화, 스트리밍, 프롬프트 구성까지 다 구현) | 안 함 (CLI가 함) |
| 핵심 난제 | 메모리·컨텍스트 압축·스킬 자기개선·채널 수십 종 | 프로세스 관리·상태 감지·승인 UI·worktree |
| 보안 위험 | 외부 메시지 → 셸 실행 (프롬프트 인젝션 → RCE) | 에이전트 자율성 + 약한 격리 |

openclaw·hermes는 (A)이면서 Codex/Claude Code를 하위 하네스로 띄울 수도 있어서 경계가 흐려지는 중이다.

---

## 7. 스터디 경로 (권장 순서)

커널·PCIe·NVMe 배경을 살린 순서다.

| 단계 | 목표 | 읽을 것 | 직접 해 볼 것 (선택) |
|---|---|---|---|
| 1 | L1 루프를 손에 익힌다 | 이 문서 §3, `ade/nanobot/nanobot/agent/runner.py:502-800` | 100줄 이하로 "LLM + bash 도구" 루프를 직접 짜 본다 |
| 2 | PTY 방식 (OS 바닥) | [[herdr]] §4·§6, `ade/herdr/vendor/portable-pty/src/unix.rs:228-280` | `script`/`tmux`로 claude를 띄우고 `/proc/<pid>/stat`의 tpgid 변화를 관찰 |
| 3 | 구조화 프로토콜 | [[paseo]] §4, `ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:856-896`, `ade/paseo/packages/server/src/server/agent/providers/codex/app-server-transport.ts:323-338` | Claude Agent SDK로 `query()` + `canUseTool`을 써서 승인 콜백을 찍어 본다 |
| 4 | 승인·격리·저장 | [[paseo]] §5·§7·§9 | `git worktree add`로 두 브랜치에서 에이전트 둘을 수동 병렬 실행 |
| 5 | (A)형 전체 | [[nanobot]] → [[hermes-agent]] → [[openclaw]] | — |
| 6 | 대형 Electron ADE | [[orca]], [[openbot]] | 훅 주입이 `~/.claude/settings.json`을 어떻게 바꾸는지 diff로 확인 |

각 단계에서 스스로 답해 볼 질문:
1. 루프는 언제 끝나는가? 도구 결과는 어떤 role로 대화에 들어가는가?
2. PTY 방식 ADE는 "에이전트가 승인을 기다리는 중"을 어떻게 아는가? 틀릴 수 있는 경우는?
3. 같은 승인 요청이 Agent SDK, app-server, ACP에서 각각 어떤 메시지로 오는가?
4. worktree가 막아 주는 것과 못 막는 것은?
5. 데몬이 재시작되면 실행 중이던 에이전트는 어떻게 되는가? (paseo vs herdr)

---

## 8. 용어집

| 용어 | 설명 |
|---|---|
| ADE | Agentic Development Environment. 코딩 에이전트 여러 개를 관리하는 개발 환경 |
| 에이전트 루프 / 하네스(harness) | LLM ↔ 도구 실행을 반복하는 루프. 외부 에이전트를 띄워 감싸는 코드를 하네스라고도 부른다 |
| 턴(turn) | 사용자 입력 하나 → 최종 답까지 |
| tool_use / tool call | LLM이 "이 도구를 이 인자로 실행해 달라"고 내는 구조화 출력 |
| MCP | Model Context Protocol. 도구·리소스를 에이전트에 제공하는 표준 프로토콜 (Anthropic 공개) |
| ACP | Agent Client Protocol. 에디터/ADE ↔ 코딩 에이전트 사이 표준 프로토콜 (Zed 주도) |
| Agent SDK | Claude Code를 라이브러리처럼 구동하는 Anthropic SDK (`@anthropic-ai/claude-agent-sdk`) |
| codex app-server | Codex CLI의 JSON-RPC 서버 모드 |
| PTY | pseudo terminal. master/slave 쌍. ADE가 master를 쥐고 에이전트 TUI는 slave에서 돈다 |
| OSC 7501 | 터미널 이스케이프 시퀀스로 에이전트 상태를 알리는 관례 (herdr·orca가 인식) |
| hook | 에이전트 CLI가 특정 시점(세션 시작, 도구 실행 전후, 종료)에 실행해 주는 사용자 스크립트 |
| worktree | `git worktree`. 저장소 하나에 작업 디렉토리 여러 개 |
| resume | 저장된 세션 ID로 이전 대화를 이어 가기 |
