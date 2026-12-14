# Paseo (getpaseo/paseo) 코드 레벨 분석

- 원본: https://github.com/getpaseo/paseo (로컬 클론: `ade/paseo`)
- 분석 기준 커밋: `e3b759f925aa827668edb386699ad9f2e04b3e9a` (2026-12-14), 루트 `package.json` 버전 `0.21.3`
- 인용 형식: `ade/paseo/<path>:<line>`. 직접 열어 본 코드만 인용했다. 코드로 확인하지 못한 부분은 "추정"으로 표시했다.
- 관련 문서: 같은 폴더 `deep/analysis/ade/` 아래의 다른 ADE 분석 문서와 비교해서 읽으면 된다.

---

## 1. 개요

### 1.1 목적

Paseo는 로컬 데몬 하나가 Claude Code·Codex·Copilot·OpenCode·Pi 같은 **외부 코딩 에이전트 CLI를 자식 프로세스로 띄우고 관리**하는 ADE(Agentic Development Environment)다. 데스크톱(Electron), 모바일(iOS/Android, Expo), 웹, CLI 클라이언트가 같은 WebSocket 프로토콜로 데몬에 붙는다.

- README: "One interface for Claude Code, Codex, Copilot, OpenCode, Pi, Antigravity, and Muse Code agents" / "Run many agents at once, each in its own worktree" / "Agents in Paseo can create worktrees, launch other agents, and talk to them, across providers" (`ade/paseo/README.md`)
- 루트 `package.json`의 description: "voice-controlled development environment for local AI coding agents" (`ade/paseo/package.json:5`). 음성(STT/TTS) 기능도 들어 있다.
- 자체 LLM 에이전트 루프는 없다. 데몬은 **오케스트레이터 겸 상태 저장소** 역할만 하고, 추론과 도구 실행 루프는 각 벤더의 CLI(혹은 SDK가 띄우는 CLI)가 맡는다. 예외적으로 음성 기능이 `openai`, `sherpa-onnx-node`를 직접 쓴다(`ade/paseo/packages/server/package.json:149`, `:159`).

### 1.2 라이선스

- Apache License 2.0. 서드파티 컴포넌트는 각자의 라이선스를 따른다(`ade/paseo/LICENSE:1-9`, `ade/paseo/package.json:14`).

### 1.3 언어·규모 (테스트 제외)

`git ls-files` 기준. `.test.`/`.spec.`/`e2e`/`__tests__`/`test(s)/` 경로는 뺐다.

| 언어 | 파일 수 | LOC | 비고 |
|---|---:|---:|---|
| TypeScript (.ts) | 3,038 | 630,743 | 데몬, 프로토콜, CLI, 클라이언트 SDK |
| TSX (.tsx) | 1,028 | 212,477 | Expo 앱 UI, 웹사이트 |
| Kotlin (.kt) | 295 | 32,230 | 257개는 vendored `react-native-enriched-markdown`의 Android 코드, 앱 자체 Expo 네이티브 모듈은 38개(4,915 LOC) |
| Obj-C/C++/H (.m/.mm/.h/.cpp) | 389 | 65,185 | 대부분 vendored markdown 렌더러(iOS) |
| Swift | 16 | 2,338 | 앱 iOS 네이티브 모듈 |
| JS/MJS | 189 | 24,824 | 빌드 스크립트, OpenCode 브리지 플러그인 등 |

- TS+TSX 합계는 4,066파일 / 약 84.3만 LOC다. vendored markdown 패키지와 `protocol/src/generated`(약 2.2만 LOC)를 빼면 **약 3,969파일 / 82.8만 LOC**다.
- 테스트 TS/TSX는 2,680파일 / 약 94만 LOC로, 본 코드보다 많다.
- 전체 추적 파일 수는 9,186개다.

패키지별 규모 (테스트 제외, 모든 확장자):

| 패키지 | 파일 | LOC |
|---|---:|---:|
| packages/app | 2,380 | 420,617 |
| packages/server | 780 | 274,378 |
| packages/react-native-enriched-markdown (vendored fork) | 797 | 113,714 |
| packages/protocol | 107 | 23,467 |
| packages/website | 215 | 23,703 |
| packages/desktop | 123 | 23,668 |
| packages/cli | 159 | 18,226 |
| packages/client | 46 | 16,866 |
| plugins/ | 81 | 12,474 |
| packages/plugin | 46 | 11,134 |
| packages/workflows | 11 | 7,049 |
| packages/highlight | 32 | 3,339 |
| packages/expo-two-way-audio | 24 | 3,069 |
| packages/relay | 13 | 2,948 |

단일 파일로 큰 것들: `agent-manager.ts` 9,513줄, `session.ts` 11,624줄, `codex-app-server-agent.ts` 9,401줄, `claude/agent.ts` 8,301줄, `daemon-client-core.ts` 9,433줄, `protocol/src/messages.ts` 9,458줄.

### 1.4 엔트리포인트

| 실행 단위 | 엔트리 | 근거 |
|---|---|---|
| 데몬 supervisor | `packages/server/scripts/supervisor-entrypoint.ts` (`npm start` → `dist/scripts/supervisor-entrypoint.js`) | `ade/paseo/packages/server/package.json:90`, `ade/paseo/packages/server/scripts/supervisor-entrypoint.ts:19` (`process.title = "Paseo Supervisor"`) |
| 데몬 worker | supervisor가 `daemon-worker.js`를 `fork()`한다 | `ade/paseo/packages/server/scripts/supervisor-entrypoint.ts:46-61`, `ade/paseo/packages/server/scripts/supervisor.ts:349-355` |
| 데몬 조립 | `createPaseoDaemon()` | `ade/paseo/packages/server/src/server/daemon-worker.ts:370`, `ade/paseo/packages/server/src/server/bootstrap.ts:611` |
| CLI | `bin/paseo` → `dist/index.js`, Commander 명령 manifest | `ade/paseo/packages/cli/package.json:11-13`, `ade/paseo/packages/cli/bin/paseo:1-2`, `ade/paseo/packages/cli/src/cli.ts:23` |
| 데스크톱 | Electron `dist/main.js`, `createWindow()` | `ade/paseo/packages/desktop/src/main.ts:859`, `:885` |
| 모바일/웹 | Expo Router `packages/app/src/app/*` | `ade/paseo/packages/app/src/app/_layout.tsx` |

기본 리슨 주소는 `127.0.0.1:6767`(TCP)이다(`ade/paseo/packages/server/src/server/config.ts:40`, `:503-513`). 데이터 루트는 `$PASEO_HOME`이고 기본값은 `~/.paseo`다(`ade/paseo/packages/server/src/server/paseo-home.ts:15`).

### 1.5 모노레포 구성

npm workspaces다(`ade/paseo/package.json:22-37`). 워크스페이스는 `plugins`, `expo-two-way-audio`, `react-native-enriched-markdown`, `highlight`, `plugin`, `protocol`, `workflows`, `client`, `server`, `app`, `relay`, `website`, `desktop`, `cli`이다.

의존 방향은 대략 이렇다.

```
protocol  <-- client  <-- app / cli / desktop(renderer)
   ^           ^
   |           +-- server(host-operations 원격 호출용)
   +-- server  <-- desktop(main: daemon 관리) / cli(daemon 제어)
relay  <-- server(daemon side secure channel), client(client side secure channel)
plugin <-- server(plugin runtime), plugins/*
```

---

## 2. 아키텍처 한 장 그림

```
 +----------------------------- user's machine (daemon host) ------------------------------+
 |                                                                                          |
 |  Electron desktop (main)                                                                 |
 |   - startDesktopDaemon(): ELECTRON_RUN_AS_NODE=1 로 supervisor 실행                       |
 |   - BrowserWindow(renderer = packages/app web build, app:// scheme)                       |
 |        |                                                                                 |
 |        | WebSocket /ws (local transport, localCredential)                                |
 |        v                                                                                 |
 |  +----------------------+  fork(ipc)  +---------------------------------------------+   |
 |  | Paseo Supervisor     |-----------> | daemon-worker (Node.js)                     |   |
 |  | (restart, pid lock)  |             |  HTTP(express) + WebSocketServer(path=/ws)  |   |
 |  +----------------------+             |  VoiceAssistantWebSocketServer / Session    |   |
 |                                       |  AgentManager  <-> ProviderRegistry         |   |
 |  paseo CLI ---- WebSocket /ws ------> |  AgentStorage(JSON) / paseo.db(SQLite WAL)  |   |
 |  (Commander)   (localCredential)      |  Worktree service (git worktree add/remove) |   |
 |                                       |  /mcp/agents  (MCP StreamableHTTP)          |   |
 |                                       |  RelayRuntime (outbound to relay)           |   |
 |                                       +----+----------------+--------------+------+   |
 |                                            | spawn(stdio)   | spawn        | 127.0.0.1:0|
 |                                            v                v              v (MCP HTTP)|
 |   agent processes (each cwd = workspace or ~/.paseo/worktrees/<hash>/<slug>)            |
 |   +-------------------+ +-------------------+ +----------------+ +------------------+    |
 |   | claude (Claude    | | codex app-server  | | copilot --acp  | | opencode serve   |    |
 |   | Agent SDK spawns  | | JSON-RPC / JSONL  | | cursor-agent   | | --port N (HTTP + |    |
 |   | CLI, stream-json) | | over stdio        | | acp (ACP ndjson)| | SSE, @opencode) |    |
 |   +-------------------+ +-------------------+ +----------------+ +------------------+    |
 |   | pi --mode rpc / omp (JSONL RPC) | plugin providers (muse, antigravity, ...)      |    |
 |   +---------------------------------+-----------------------------------------------+    |
 |       ^  each agent gets MCP server "paseo" -> http://127.0.0.1:<port>/mcp/agents      |
 |       |  (Bearer per-agent token)  => create_agent / send_agent_prompt / ...           |
 |                                                                                          |
 |   terminal worker (detached, node-pty)  <-- survives daemon restart                      |
 +------------------------------------------+-----------------------------------------------+
                                            | outbound WSS (control: role=server,
                                            |              data: role=server&connectionId)
                                            v
                         +------------------------------------------+
                         | Relay (relay.paseo.sh:443, Elixir 서비스, |
                         |  이 repo엔 legacy Cloudflare DO 구현만)   |
                         |  ciphertext만 라우팅 (zero-knowledge)     |
                         +------------------------------------------+
                                            ^ WSS role=client
                                            |  Noise_NK_25519_ChaChaPoly_SHA256
                                            |  (daemon static pubkey = QR/link)
                         +------------------------------------------+
                         | Mobile app (Expo RN: iOS/Android)        |
                         | Web app (app.paseo.sh / self-hosted UI)  |
                         +------------------------------------------+
```

경계는 다음과 같다.

1. **데몬 프로세스 경계**: supervisor와 worker가 분리돼 있다. supervisor는 worker를 `fork(..., { detached, stdio: ["ignore","pipe","pipe","ipc"] })`로 띄우고 재시작 의도(`paseo:restart`)를 IPC로 주고받는다(`ade/paseo/packages/server/scripts/supervisor.ts:1`, `:32`, `:337-355`).
2. **에이전트 프로세스 경계**: 프로바이더마다 별도 자식 프로세스다. 데몬은 stdio 파이프(Claude/Codex/ACP/Pi)나 로컬 HTTP(OpenCode)로 통신한다(4장).
3. **터미널 경계**: PTY는 데몬 안에 있지 않다. detached terminal worker가 `node-pty`로 띄운다(`ade/paseo/packages/server/src/terminal/terminal.ts:1`, `:770`). 데몬이 재시작돼도 살아남도록 설계됐다(`ade/paseo/docs/architecture.md`).
4. **원격 경계**: 원격 클라이언트는 relay를 거친다. relay는 암호문만 중계하고, E2EE는 daemon과 client 사이에서 맺어진다(6장).

---

## 3. 디렉토리/패키지 표

| 경로 | 역할 | 핵심 파일 |
|---|---|---|
| `packages/server/src/server/` | 데몬 본체: 부트스트랩, WS 서버, 세션, 워크스페이스/워크트리, relay, push, 스케줄, 플러그인 | `bootstrap.ts`, `websocket-server.ts`, `session.ts`, `relay-transport.ts`, `worktree-core.ts` |
| `packages/server/src/server/agent/` | 에이전트 생명주기, 프로바이더 레지스트리, 타임라인, 권한, MCP 도구 카탈로그 | `agent-manager.ts`, `provider-registry.ts`, `agent-sdk-types.ts`, `mcp-server.ts`, `tools/paseo-tools.ts` |
| `packages/server/src/server/agent/providers/` | 프로바이더 어댑터 | `claude/agent.ts`, `claude/query.ts`, `codex-app-server-agent.ts`, `codex/app-server-transport.ts`, `acp-agent.ts`, `opencode/server-manager.ts`, `pi/`, `omp/` |
| `packages/server/src/terminal/` | terminal worker(PTY), 에이전트 hook 기반 활동 표시 | `terminal.ts`, `terminal-worker-*.ts`, `agent-hooks/` |
| `packages/server/src/utils/worktree.ts` | `git worktree add/remove/prune` 원시 연산, 경로 계산, setup/teardown | 3,336줄 |
| `packages/server/scripts/` | supervisor, dev runner, MCP stdio-socket 브리지 | `supervisor.ts`, `mcp-stdio-socket-bridge-cli.mjs` |
| `packages/protocol/` | Zod 와이어 스키마(WS 메시지), 바이너리 프레임 코덱, 엔드포인트 파서 | `src/messages.ts`, `src/binary-frames/`, `src/daemon-endpoints.ts` |
| `packages/client/` | `DaemonClient`(저수준 WS 드라이버) + `PaseoClient` SDK, relay E2EE 클라이언트 측 전송 | `daemon-client-core.ts`, `daemon-client-relay-e2ee-transport.ts` |
| `packages/relay/` | E2EE: Noise NK 구현, protected record framing, legacy NaCl box, legacy Cloudflare DO relay | `secure-channel.ts`, `noise/`, `protected-records.ts`, `crypto.ts`, `cloudflare-adapter.ts` |
| `packages/app/` | Expo(React Native 0.86 + react-native-web) 앱: iOS/Android/Web, 데스크톱 renderer 공용 | `src/app/`(Expo Router), `src/runtime/host-runtime.ts`, `src/agent-stream/view.tsx`, `modules/paseo-*`(Kotlin/Swift) |
| `packages/desktop/` | Electron 44 래퍼: 데몬 관리, 멀티윈도우, in-app 브라우저, SSH 프록시 | `src/main.ts`, `src/daemon/daemon-manager.ts` |
| `packages/cli/` | Docker 스타일 CLI(`paseo run/ls/logs/wait`, `daemon`, `worktree`, `permit` 등) | `src/cli.ts`, `src/commands/*` |
| `packages/plugin/` | 플러그인 SDK(서버/클라이언트) | `server/provider`, `server/acp` 하위 경로 |
| `packages/workflows/` | 상태 머신/IR/DSL/YAML 컴파일러 | `src/ir.ts`, `src/dsl.ts`, `src/yaml.ts` |
| `plugins/` | 번들 플러그인: provider(muse, antigravity, goose, hermes, fx, hoplite), usage source, 터널(cloudflared, tailscale-funnel), worktree-include | `*/paseo-plugin.json`, `*/index.server.ts` |
| `skills/` | 에이전트에 설치되는 오케스트레이션 스킬(`paseo`, `paseo-committee`, `paseo-handoff` 등) | `skills/*/SKILL.md` |
| `docs/` | 내부 설계 문서(정본) | `architecture.md`, `permissions.md`, `relay-endpoint-security.md` |
| `docker/` | 데몬+웹 UI 컨테이너 배포 예시 | `Dockerfile.agents.example`, `docker-compose.example.yml` |

---

## 4. 에이전트 구동

### 4.1 공통 추상화: `AgentClient` / `AgentSession`

데몬은 모든 프로바이더를 두 인터페이스 뒤에 숨긴다.

- `AgentClient`: 프로바이더 단위 팩토리다. `createSession()`과 `resumeSession()`을 가진다(`ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:1030`, `:1050`, `:1056`).
- `AgentSession`: 실행 중인 대화 하나에 해당한다. `startTurn`, `steerActiveTurn`, `subscribe(callback)`, `streamHistory`, `setMode`, `getPendingPermissions`, `respondToPermission`, `describePersistence`, `interrupt`가 있다(`ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:856-900`).
- 프로바이더는 모든 출력을 정규화된 `AgentStreamEvent`로 바꿔 내보낸다(`ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:456`). 종류는 `thread_started`, `turn_started/completed/failed/canceled`, `timeline`, `permission_requested/resolved`, `mode_changed`, `model_changed`, `usage_updated`, `background_work`, `provider_subagent`, `attention_required` 등이다.
- `timeline` 이벤트의 item은 `user_message | assistant_message | reasoning | tool_call | todo | error | notification | compaction | plugin | provider_switch`다(`ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:440-454`).
- 세션 재개용 핸들 `AgentPersistenceHandle { provider, sessionId, nativeHandle }`이 있다. 주석상 Codex thread id나 Claude resume token을 담는다(`ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:216-222`).

프로바이더 레지스트리는 다음과 같다(`ade/paseo/packages/server/src/server/agent/provider-registry.ts:178-217`).

| provider id | 클래스 | 구동 방식 |
|---|---|---|
| `claude` | `ClaudeAgentClient` | `@anthropic-ai/claude-agent-sdk`의 `query()`. SDK가 `claude` CLI를 자식 프로세스로 띄우는데, Paseo가 spawn 함수를 직접 주입한다 |
| `codex` | `CodexAppServerAgentClient` | `codex app-server`를 spawn하고 stdio로 줄 단위 JSON-RPC를 주고받는다 |
| `copilot` | `CopilotACPAgentClient` | `copilot --acp`, ACP(Agent Client Protocol) ndjson (`ade/paseo/packages/server/src/server/agent/providers/copilot-acp-agent.ts:110`) |
| `cursor` | `CursorACPAgentClient` | `cursor-agent acp` (`ade/paseo/packages/server/src/server/agent/provider-registry.ts:230`) |
| `opencode` | `OpenCodeRuntimeClient` | `opencode serve --port N`을 띄우고 `@opencode-ai/sdk` HTTP 클라이언트와 이벤트 스트림으로 붙는다 |
| `pi` | `PiRpcAgentClient` | `pi --mode rpc` + JSONL RPC |
| `omp` | `OmpAgentClient` | `omp` CLI RPC (`ade/paseo/packages/server/src/server/agent/providers/omp/cli-runtime.ts:53`) |
| 사용자 정의 `extends: "acp"` | `GenericACPAgentClient`, Kimi/Kiro/Trae ACP | config의 명령으로 임의 ACP 에이전트를 띄운다(`ade/paseo/packages/server/src/server/agent/provider-registry.ts:876-922`) |
| 플러그인 provider | 예: `plugins/muse-provider` | 플러그인 서버 코드가 `spawnProcess`로 띄운다(`ade/paseo/plugins/muse-provider/server/connection.ts:53`) |

PTY 기반 화면 긁기 방식은 쓰지 않는다. 모든 내장 프로바이더가 구조화된 프로토콜(SDK stream-json, JSON-RPC, ACP, HTTP+SSE, JSONL RPC)을 쓴다. 터미널에서 사람이 직접 띄운 CLI 에이전트는 별도 경로로 처리한다. 이 경우 각 CLI의 hook 설정 파일에 Paseo hook을 설치해서 `running/idle/needs-input` 상태만 받는다(`ade/paseo/packages/server/src/terminal/agent-hooks/agent-hook-installer.ts`의 `AgentHookActivityState`).

### 4.2 Claude Code: Agent SDK + spawn 주입

호출 체인:

```
Session.handleCreateAgentRequest                    session.ts:5390
  -> createAgent (create-agent/create.ts:184)
  -> AgentManager.createAgent                       agent-manager.ts:2414
     -> createAgentSession                          agent-manager.ts:2476
        -> prepareSessionConfig (MCP "paseo" 주입)   agent-manager.ts:9094
        -> buildLaunchContext (plugin hook: env/wrap/mcpServers) agent-manager.ts:9178
        -> ClaudeAgentClient.createSession          agent-manager.ts:2539 / claude/agent.ts:1878
        -> registerSession -> subscribeToSession    agent-manager.ts:6949 / :7418

Session.handleSendAgentMessageRequest               session.ts:10758
  -> agent-prompt.ts:159 agentManager.streamAgent   agent-manager.ts:5311
     -> startPendingForegroundTurn                  agent-manager.ts:5122
        -> session.startTurn(prompt)                agent-manager.ts:5141
           = ClaudeAgentSession.startTurn           claude/agent.ts:2902
             -> ensureQuery -> launchQuery          claude/agent.ts:4116 / :4155
                -> buildOptions(permissionMode)     claude/agent.ts:4409
                -> claudeQuery({prompt: input.iterable, options})  claude/agent.ts:4187
                   -> SDK query() + spawnClaudeCodeProcess override claude/query.ts:99-141
                -> runQueryPump: for await (msg of query)        claude/agent.ts:4945/4985
             -> this.input.push(sdkMessage)  (streaming input)    claude/agent.ts:2983
```

핵심 포인트:

- **SDK import는 한 모듈로 격리했다**: `query()`는 `claude/query.ts`에서만 import한다. 주석상 이유는 Windows `.cmd/.bat` 처리를 프로덕션과 테스트에서 똑같이 유지하기 위해서다(`ade/paseo/packages/server/src/server/agent/providers/claude/query.ts:2`, `:11-13`).
- **spawn 가로채기**: `spawnClaudeCodeProcess`를 주입해 SDK가 CLI를 띄우는 순간을 잡는다. 하는 일은 네 가지다. (a) 사용자 runtime 설정의 명령 override(append/replace)를 적용한다. (b) SDK가 `node`/`bun`을 요청하면 데몬 자신의 Node 실행 파일로 바꾼다. (c) `wrap` 접두어(플러그인 샌드박스 래퍼)를 붙인다. (d) Windows에서 inline JSON이 깨지지 않도록 `shell: false`로 띄운다(`ade/paseo/packages/server/src/server/agent/providers/claude/query.ts:99-141`).
- **옵션**(`ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:4442-4485`):
  - `includePartialMessages: true`로 스트리밍 델타를 받는다.
  - `canUseTool: this.handlePermissionRequest`로 권한 콜백을 단다(9장).
  - `allowDangerouslySkipPermissions: true`는 항상 켠다. 쿼리가 재생성된 뒤에도 bypass 모드로 전환할 수 있게 하려는 것이다(`:4446-4449`).
  - `systemPrompt: { type: "preset", preset: "claude_code", append }`로 Claude Code 기본 프롬프트에 Paseo 프롬프트를 덧붙인다. `settingSources`로 CLAUDE.md도 읽는다.
  - `enableFileCheckpointing: true`는 `/rewind` 지원용이다.
  - 재개는 `resume: claudeSessionId`로 한다.
  - hooks에는 `Stop` hook과 subagent effort hook을 단다.
  - `env`에 `CLAUDE_CODE_EMIT_SESSION_STATE_EVENTS=1`을 넣어 idle 상태 이벤트를 안전망으로 쓴다(`:4395-4407`).
  - `mcpServers`는 `mcpServersDelivery: "initialize"`로 전달한다(`:4487-4500`).
- **출력 파싱**: `runQueryPump`가 SDK의 `SDKMessage` async iterator를 돌면서 `routeSdkMessageFromPump`로 넘긴다(`ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:4945-5010`). `consumeAssistantMessage`(`:1346`), `consumeStreamEvent`(`:1382`), `consumeDeltaContent`(`:1450`)가 이를 `timeline` 이벤트(assistant_message/reasoning/tool_call)로 바꾼다. 도구 호출 매핑은 `tool-call-mapper.ts`와 `tool-call-detail-parser.ts`가 맡는다.
- **프로세스 종료 감지**: `onChildProcess` 콜백으로 child를 잡고 `exit`에서 `handleRuntimeExit`를 호출한다(`ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:4195-4198`).

### 4.3 Codex: `codex app-server` JSON-RPC over stdio

```
CodexAppServerAgentClient.createSession
  -> prepareAppServerSpawn: args = [...prefix, "app-server", (--enable goals)]  codex-app-server-agent.ts:8911-8950
     -> processPort.spawn(stdio pipe, detached on POSIX)
  -> new CodexAppServerClient(child)               codex/app-server-transport.ts:224
     - stdout: ProviderLineReader로 LF 단위 분리 -> handleLine   :246-255
     - request(method, params): {id, method, params} + "\n" -> stdin  :323-338
     - notify(): id 없는 notification                                :349-354
  -> client.request("thread/start" | "thread/resume")  codex-app-server-agent.ts:6556 / :4763
  -> client.request("turn/start", ...)                 codex-app-server-agent.ts:5151
  -> setNotificationHandler -> handleNotification      codex-app-server-agent.ts:4157 / :6698
  -> setRequestHandler(서버 -> 클라이언트 요청 = 승인)   codex-app-server-agent.ts:4568-4587
       item/commandExecution/requestApproval, item/fileChange/requestApproval,
       item/tool/requestUserInput, mcpServer/elicitation/request, tool/requestUserInput(legacy)
  -> 중단: client.request("turn/interrupt", {threadId, turnId})  codex-app-server-agent.ts:6057
```

- Codex의 승인·샌드박스 정책은 Paseo 모드 프리셋으로 대응시킨다. `read-only`는 on-request/read-only, `auto`는 on-request/workspace-write, `auto-review`는 workspace-write에 `approvalsReviewer: "auto_review"`, `full-access`는 never/danger-full-access다(`ade/paseo/packages/server/src/server/agent/providers/codex-app-server-agent.ts:389-410`). 즉 OS 수준 샌드박스는 Codex 자체 샌드박스에 맡긴다.
- 그 밖에 `thread/fork`, `thread/rollback`을 써서 rewind와 fork를 지원한다(`ade/paseo/packages/server/src/server/agent/providers/codex/app-server-transport.ts:341-347`).

### 4.4 ACP 계열 (Copilot, Cursor, Kimi, Kiro, Trae, 사용자 정의)

```
ACPAgentClient.spawnTransport                     acp-agent.ts:1731
  -> spawnProcess(command, args, stdio pipe)      :1738
  -> createLoggedNdJsonStream(stdin, stdout)      :1766
  -> new ClientSideConnection(() => client, stream)  (@agentclientprotocol/sdk)  :1779
  -> connection.newSession(...) / .prompt({...})  :2220 / :2392
  <- client.sessionUpdate(SessionNotification)    :3315   (스트림 -> timeline 변환)
  <- client.requestPermission(params)             :3267   (권한 요청)
```

- `@agentclientprotocol/sdk`의 `ClientSideConnection`을 그대로 쓴다(`ade/paseo/packages/server/src/server/agent/providers/acp-agent.ts:27-72`).
- `requestPermission`의 동작: auto-accept 설정이 켜져 있고 선택형(chooser) 요청이 아니면 allow 옵션을 즉시 고른다. 그 외에는 Zed 구현(`acp.rs`)과 같은 방식으로 pending map에 넣고 `permission_requested`를 올린다(`ade/paseo/packages/server/src/server/agent/providers/acp-agent.ts:3267-3312`).

### 4.5 OpenCode: 로컬 HTTP 서버 + SDK

- `opencode serve --port <할당 포트>`를 `cwd = 중립 홈 디렉토리`로 띄운다. 사용자 홈을 cwd로 주면 홈 전체를 인덱싱하기 때문이다(`ade/paseo/packages/server/src/server/agent/providers/opencode/server-manager.ts:401-437`).
- `OPENCODE_CONFIG_CONTENT`에 브리지 플러그인 env를 덧입혀 OpenCode 안에 Paseo bridge 플러그인을 심는다(`:416-429`, `opencode/bridge-plugin.mjs`).
- 이벤트는 `@opencode-ai/sdk/v2/client` 기반 `OpenCodeEventConsumer`가 구독한다(`ade/paseo/packages/server/src/server/agent/providers/opencode/event-consumer.ts:5`, `:111`). 권한 응답은 `client.permission.reply({ sessionID, decision })`로 보낸다(`ade/paseo/packages/server/src/server/agent/providers/opencode/v2/permissions.ts:97-100`).
- 서버 프로세스는 `ManagedProcessRegistry`에 기록해 고아 프로세스를 정리한다(`ade/paseo/packages/server/src/server/agent/providers/opencode/server-manager.ts:647-652`).

### 4.6 Pi / OMP: JSONL RPC

- Pi는 argv에 `--mode rpc|rpc-ui`를 붙여 띄우고(`ade/paseo/packages/server/src/server/agent/providers/pi/runtime.ts:124-129`), `JsonlRpcProcess`로 통신한다(`ade/paseo/packages/server/src/server/agent/providers/pi/cli-runtime.ts:80`, `ade/paseo/packages/server/src/server/agent/providers/jsonl-rpc-process.ts:85`).

### 4.7 AgentManager 쪽 이벤트 처리

- 세션 구독: `agent.session.subscribe(event => enqueueSessionEvent(...))`(`ade/paseo/packages/server/src/server/agent/agent-manager.ts:7418-7427`).
- 이벤트 디스패치: `dispatchStreamEventByType`가 switch로 분기한다(`ade/paseo/packages/server/src/server/agent/agent-manager.ts:8018-8100`). 예를 들어 `usage_updated`는 `lastUsage`를 갱신하고, `mode_changed`는 현재 모드를 반영하고, `timeline`은 타임라인에 저장한다. `permission_requested`는 pending에 넣는다.
- 클라이언트 전달: `Session`이 AgentManager 이벤트를 받아 `agent_stream`으로 내보낸다. permission이면 `agent_permission_request`도 함께 보낸다(`ade/paseo/packages/server/src/server/session.ts:2570-2595`).

---

## 5. worktree와 병렬 실행

### 5.1 워크스페이스 격리 단위

에이전트 생성 도구의 격리 옵션은 세 가지다(`ade/paseo/packages/server/src/server/agent/host-operations/index.ts:599-646`).

- `local`: 기존 디렉토리에서 바로 실행한다.
- `worktree`: 새 git worktree를 만든다. 모드는 `branch-off`(새 브랜치)와 `checkout`(기존 브랜치나 PR)이다.
- `managed`: 데몬이 관리하는 디렉토리를 쓴다.

### 5.2 worktree 생성

```
createWorktreeCore                         worktree-core.ts:80
  -> runWithGitCommandPriority("high")     :84
  -> resolveWorktreeRepoRoot -> runWithRepositoryRoot (repo 단위 직렬화)  :91-95
  -> resolveForge + resolveWorktreeCreationIntent  (branch-off / checkout-branch /
       checkout-change-request / checkout-github-pr)                     :108-137
  -> resolveDefaultWorktreePath                                          :139
       = $PASEO_HOME/worktrees/<projectHash>/<slug>
         (utils/worktree.ts:966-998: resolvePaseoWorktreesBaseRoot -> "worktrees",
          getPaseoWorktreesRoot -> deriveWorktreeProjectHash(cwd))
  -> lifecycle.before("worktree.create.before", request)  (plugin 훅)    :154-156
  -> tryCreateWithWorktreeManager (플러그인 worktree manager 우선)       :165
  -> createWorktree (utils/worktree.ts:1910)
       -> git worktree add <path> ...  (timeout 120s)                    utils/worktree.ts:1957
       -> writePaseoWorktreeMetadata, seedPaseoConfigFile                 :1965-1974
  -> 신뢰할 수 없는 출처면 setPaseoWorktreeUntrustedSource                worktree-core.ts:181-189
```

- **setup 스크립트**: 저장소 루트의 `paseo.json`에 `worktree.setup` 명령 배열을 적는다. 이 repo 자신의 예는 `npm ci`, `npm run build:server` 등이다(`ade/paseo/paseo.json:2-9`). `runWorktreeSetupCommands`가 이를 실행하고(`ade/paseo/packages/server/src/utils/worktree.ts:728`), `PASEO_WORKTREE_PATH`와 `PASEO_BRANCH_NAME` 환경 변수를 넘긴다(`:834-835`).
- **포트 격리**: 같은 앱을 여러 worktree에서 동시에 띄울 수 있도록 서비스 스크립트마다 `PASEO_PORT`, `PASEO_SERVICE_<NAME>_PORT/URL`을 따로 할당한다(`ade/paseo/packages/server/src/server/workspace-service-env.ts:36-43`).
- **PR worktree 보호**: 포크 PR처럼 외부 출처인 worktree는 `untrustedSource`로 표시한다. 그러면 setup 같은 스크립트 실행이 `WorkspaceAutomationBlockedError`로 막힌다(`ade/paseo/packages/server/src/server/workspace-automation-gate.ts:5-28`). 사용자가 명시적으로 setup을 실행해야 해제된다.

### 5.3 worktree 정리

- 워크스페이스 archive 시 teardown 명령을 실행한 뒤 `deletePaseoWorktree`를 호출한다(`ade/paseo/packages/server/src/server/workspace-archive-service.ts:12-15`, `ade/paseo/packages/server/src/utils/worktree.ts:1518`).
- 실제 삭제는 `git worktree remove [--force]`이고, 정리 단계에서 `git worktree prune`을 돈다(`ade/paseo/packages/server/src/utils/worktree.ts:1599`, `:1635`, `:1658`, `:1703`).
- PR이 머지되면 자동 archive하는 모듈이 별도로 있다(`ade/paseo/packages/server/src/server/auto-archive-on-merge/archive-if-safe.ts`).

### 5.4 에이전트가 에이전트를 띄우고 대화하는 구조

```
 parent agent (e.g. Claude)                                daemon
   |  MCP tools/call create_agent {provider, initialPrompt, isolation:"worktree", ...}
   |  POST http://127.0.0.1:<p>/mcp/agents  Authorization: Bearer <per-agent token>
   +----------------------------------------------------->  resolveAgentMcpCaller -> callerAgentId
                                                          createAgentMcpServer(catalog)
                                                          host-operations: create_workspace(+worktree)
                                                          AgentManager.createAgent(child,
                                                             labels paseo.parent-agent-id=parent)
                                                          finish-subscription(parent <- child)
   <-- tool result {agentId, ...}                         ...
   |  (부모 턴 종료)
                                     child finishes / errors / needs permission
                                     FinishSubscriptions.deliver
                                       -> messages.enqueue({recipientId: parent, text})
   <-- 부모에게 새 user message로 주입                      (SQLite agent message queue)
   |  "...needs permission ... respond_to_permission ..."
   |  MCP respond_to_permission / send_agent_prompt / get_agent_activity ...
```

- **도구 노출**: 데몬은 `/mcp/agents` 라우트를 연다(`ade/paseo/packages/server/src/server/bootstrap.ts:1832`). 에이전트 세션 설정에 `paseo`라는 이름의 HTTP MCP 서버를 자동으로 끼워 넣는데, URL은 이 라우트이고 헤더는 `Authorization: Bearer <token>`이다(`ade/paseo/packages/server/src/server/agent/runtime-mcp-config.ts:34-60`). 토큰은 에이전트마다 `randomBytes(32)`로 발급한다(`ade/paseo/packages/server/src/server/agent/agent-manager.ts:9109-9120`, `ade/paseo/packages/server/src/server/agent/mcp-token-registry.ts:22-28`).
- **도구 목록**: 메타데이터 표에 그룹, 스코프, 요구 권한이 정의돼 있다(`ade/paseo/packages/server/src/server/agent/tools/tool-metadata.ts:29-108`).
  - orchestration: `create_workspace`, `list_workspaces`, `create_agent`, `send_agent_prompt`, `get_agent_status`, `get_agent_activity`, `list_agents`, `cancel_agent`, `archive_agent`, `kill_agent`, `set_agent_mode`, `list_pending_permissions`, `respond_to_permission`, `list_providers/models/profiles`, 터미널·스크립트 도구
  - schedules: `create_schedule`, `create_heartbeat` 등
  - browser(데스크톱 in-app 브라우저 자동화): `browser_*`
  - voice: `speak`
- **부모-자식 연결**: 자식 agent의 labels에 `paseo.parent-agent-id`와 `paseo.parent-server-id`를 붙인다(`ade/paseo/packages/protocol/src/agent-labels.ts:2-3`, `:52`).
- **완료 알림**: 자식이 끝나거나 에러가 나거나 권한이 필요해지면 `FinishSubscriptions.deliver`가 부모 agent를 수신자로 메시지를 enqueue한다(`ade/paseo/packages/server/src/server/agent/finish-subscriptions/index.ts:371-400`). 본문은 `formatFinishNotificationBody`가 만든다. 권한 대기면 `<permission-request>` JSON 블록과 함께 "`respond_to_permission`으로 응답하라"는 지시를 넣는다(`ade/paseo/packages/server/src/server/agent/finish-subscriptions/internal/notification.ts:52-91`). 그래서 **부모 에이전트가 자식의 권한 요청을 대신 승인**할 수 있다.
- **권한 상승 방지**:
  - `checkModeCeiling`은 자식에게 caller보다 더 관대한 모드(예: bypass)를 주지 못하게 한다(`ade/paseo/packages/server/src/server/agent/create-agent-mode.ts:229-254`).
  - tool policy가 "unmatched=deny"인 부모의 자식은 그 거부 정책을 상속한다. 승인 목록은 상속하지 않는다(`ade/paseo/packages/server/src/server/agent/tool-policy.ts:19-34`).
- **크로스 호스트**: `create_agent` 같은 host 도구는 `serverId`로 다른 연결된 데몬을 가리킬 수 있다. 이때는 `DaemonClient`로 원격 데몬에 접속해 실행한다(`ade/paseo/packages/server/src/server/agent/host-operations/index.ts:180-196`, `ade/paseo/packages/server/src/server/agent/tools/paseo-tools.ts:884-905`).
- **스킬로 패턴화**: `skills/paseo-committee`는 "서로 다른 프로바이더 계열의 고추론 에이전트 둘을 `create_agent`로 띄워 병렬로 계획을 세우게 한다"는 절차를 지시한다(`ade/paseo/skills/paseo-committee/SKILL.md:1-20`). 데몬은 이 스킬들을 `~/.agents/skills`, `~/.claude/skills`, `~/.gemini/config/skills`, `~/.codex/skills`에 설치한다(`ade/paseo/packages/server/src/server/orchestration-skills/internal/paths.ts:17-27`).

---

## 6. 데몬 <-> 클라이언트 프로토콜

### 6.1 전송 계층

- WebSocket 경로는 `/ws`다. `maxPayload`가 걸려 있고 업그레이드 시 `verifyClient`로 Host와 Origin을 검사한다(`ade/paseo/packages/server/src/server/websocket-server.ts:1206-1225`, `:1269-1295`).
- 전송 경로는 세 가지다. 로컬 TCP/Unix socket/Windows pipe, 데스크톱이 소유한 로컬 transport(SSH 터널 포함), 그리고 relay다.
- 프로토콜 버전 상수는 `WS_PROTOCOL_VERSION = 1`이다(`ade/paseo/packages/server/src/server/websocket-server.ts:633`). 기능 호환성은 버전 번호를 올리지 않고 hello의 `capabilities` 플래그로 협상한다(`ade/paseo/packages/protocol/src/messages.ts:9321-9350`).

### 6.2 메시지 형식 (JSON 텍스트 프레임)

봉투(envelope)는 다음과 같다(`ade/paseo/packages/protocol/src/messages.ts:9287-9413`).

```
Inbound  = ping | hello | tunnel_hello | recording_state | {type:"session", message: SessionInbound}
Outbound = pong | {type:"session", message: SessionOutbound} | hello.rejected

hello = { type:"hello", clientId, clientType, protocolVersion,
          auth?: {kind:"password", password} | {kind:"localCredential", token},
          sessionPermissions?, appVersion?, clientInfo?, capabilities?{...}, routed?, hostLink? }
```

- `SessionInboundMessageSchema`는 discriminated union으로 256개 변형이 있다(`ade/paseo/packages/protocol/src/messages.ts:4002-4262`). `SessionOutboundMessageSchema`는 285개다(`:8475-8764`).
- 이름 규칙은 두 가지가 섞여 있다. 레거시는 `create_agent_request`, `send_agent_message_request`, `fetch_agent_timeline_request` 식이고, 신규는 `agent.timeline.search.request` 같은 dotted namespace다(`ade/paseo/packages/protocol/src/messages.ts:1726`, `:2115`, `:2321`, `:2336`; `ade/paseo/docs/rpc-namespacing.md`).
- 주요 서버 푸시 메시지:
  - `agent_update`: `upsert/remove`, `generation`, `seq` (`ade/paseo/packages/protocol/src/messages.ts:5124-5143`)
  - `agent_stream`: `agentId`, `event`, `timestamp`, `seq`, `epoch` (`:5145-5156`)
  - `agent_permission_request` / `agent_permission_resolved` (`:6411-6429`)
- 수신 검증은 Zod 스키마를 AOT 컴파일한 코덱으로 한다(`ade/paseo/packages/protocol/src/generated`, `ade/paseo/packages/client/src/daemon-protocol-codec-strict.ts`, `ade/paseo/packages/client/src/daemon-protocol-codec-lean.ts`).

### 6.3 바이너리 프레임

첫 바이트 opcode로 종류를 구분한다. diff, host_route, terminal(Output/Input/Resize/Snapshot/Replay*/Restore), file_transfer(Begin/Chunk/End), plugin(Event/Output/Input)이 있다(`ade/paseo/packages/protocol/src/binary-frames/demux.ts:15-60`). 터미널 I/O처럼 대역폭이 큰 트래픽은 JSON 대신 이 경로로 보낸다.

### 6.4 hello / 세션 재개

```
attachAuthenticatedSocket (헤더 bearer 레거시 처리)       websocket-server.ts:1301
  -> hello 수신 -> handleHelloSafely -> handleHello       :2250
     - protocolVersion < 1 -> hello.rejected(incompatible_protocol)    :2257-2268
     - admitPendingHello -> resolveSessionAdmission (password/localCredential)  :2375
     - applySessionPermissionCeiling(admission, hello.sessionPermissions)       :2298
     - sessionKey = (principalId, clientId, authMethod)                         :2304
       기존 세션 있으면 resumeSession (재연결 시 상태 유지)                     :2310-2312
       없으면 createSessionConnection -> sendHelloResponse                       :2317-2335
```

### 6.5 상태 동기화 모델

- **디렉토리(프로젝트/워크스페이스/에이전트 목록)**: 엔티티 종류마다 독립된 단조 증가 `seq`를 두고, 데몬 단위로 하나의 `generation`(UUID)을 둔다(`ade/paseo/packages/server/src/server/directory-sync/index.ts:43-55`). 이벤트 로그는 남기지 않는다. 엔티티별 최신 projection과 tombstone만 보관하고, cursor가 오래됐거나 generation이 다르면 전체 스냅샷을 보낸다(`ade/paseo/docs/architecture.md`의 directory sync 절).
- **타임라인**: 실시간 `agent_stream`은 즉시성을 위한 경로이고, 정본은 `fetch_agent_timeline_request`다. 이 요청은 `direction: tail|before|after`, `cursor`, `limit`, `projection`으로 페이지 단위 따라잡기를 한다(`ade/paseo/packages/protocol/src/messages.ts:2321-2333`, `ade/paseo/packages/server/src/server/session.ts:3619`, `:9817`). 클라이언트는 `seq`/`epoch`로 중복을 걸러 내고 빈 구간을 감지한다.
- **권한/인가**: 세션마다 `authorization.allowsInbound(msg)`로 메시지 타입별 권한을 검사한다(`ade/paseo/packages/server/src/server/session.ts:2848-2858`). 권한 종류는 `daemon.read/manage`, `workspace.read/write/manage`, `automation.manage`, `tunnel.manage`, `access.manage`, `hub.execute`다(`ade/paseo/docs/permissions.md`).

### 6.6 E2EE relay

**토폴로지** (`ade/paseo/packages/server/src/server/relay-transport.ts`, `ade/paseo/packages/protocol/src/daemon-endpoints.ts:255-277`):

```
daemon --WSS--> relay  /ws?serverId=S&role=server&v=..                 (control, 1개)
relay  --ctrl--> daemon {type:"connected", connectionId:C} / sync / disconnected
daemon --WSS--> relay  /ws?serverId=S&role=server&connectionId=C        (data, 연결마다 1개)
client --WSS--> relay  /ws?serverId=S&role=client                        (relay가 C를 배정)
         [client] <==== Noise NK 핸드셰이크 + 암호 레코드 ====> [daemon data socket]
```

- control 소켓: `ade/paseo/packages/server/src/server/relay-transport.ts:159-169`
- 연결별 data 소켓 생성과 `attachSocket(socket, {transport:"relay", relayConnectionId})`: `:342-379`
- 기본 relay는 `relay.paseo.sh:443`(TLS)이다(`ade/paseo/packages/server/src/server/pairing-offer.ts:36-38`). 운영 relay는 별도 저장소의 Elixir 서비스이고, 이 repo의 `cloudflare-adapter.ts`(Durable Object)는 레거시다(`ade/paseo/packages/relay/src/cloudflare-adapter.ts:121-127`, `ade/paseo/docs/architecture.md`).

**암호 방식** (`ade/paseo/packages/relay/src/secure-channel.ts:1-23`):

| 모드 | 구성 | 특징 |
|---|---|---|
| `protected` (기본) | `Noise_NK_25519_ChaChaPoly_SHA256` (Noise rev 34). 구현은 `@noble/curves` x25519, `@noble/ciphers` chacha20poly1305, `@noble/hashes` sha256/hmac (`ade/paseo/packages/relay/src/noise/index.ts:2`, `:15`, `:26`; `noise/cipher-state.ts:1`; `noise/symmetric-state.ts:1-2`) | 응답자(daemon)의 정적 키를 initiator가 미리 안다(NK). prologue는 `"paseo-relay-e2ee/1"`(`secure-channel.ts:114`). 핸드셰이크 메시지는 기존 `e2ee_hello`/`e2ee_ready` JSON 봉투 안에 base64로 실어 보낸다. 레코드마다 카운터가 있어 재전송 공격에 대응한다 |
| `legacy` | NaCl `box`: Curve25519 + XSalsa20-Poly1305, 무작위 24B nonce (`ade/paseo/packages/relay/src/crypto.ts:3-6`, `:156-176`) | 재전송 방지가 없다. 상대가 `protected` 필드를 보내지 않는 구버전일 때만 쓴다. `protected` 필드가 있는데 잘못된 값이면 legacy로 떨어지지 않는다 |

- 클라이언트 측: `openClientSecureChannel`이 legacy용 임시 키쌍과 Noise initiator(`remoteStatic = daemonPublicKey`)를 동시에 준비해 `e2ee_hello`를 보낸다(`ade/paseo/packages/relay/src/secure-channel.ts:153-190`, `:165`).
- 데몬 측: `openDaemonSecureChannel`이 `createNoiseResponder({ localStatic: daemonKeyPair, prologue })`로 응답한다(`ade/paseo/packages/relay/src/secure-channel.ts:412`, `:488`). relay ingress는 `minimumMode`를 `requireProtectedMode()`에 따라 정하고, 거부할 때는 close code 1008을 쓴다(`ade/paseo/packages/server/src/server/websocket/secure-relay-ingress.ts:76-79`, `ade/paseo/packages/relay/src/secure-channel.ts:99-100`).
- **레코드 프레이밍**: 애플리케이션 프레임 하나가 wire 레코드 하나가 된다. 청크 평문은 `kind(1)||flags(FIRST/FINAL)(1)||totalLength(u32 BE)||data`이고, wire는 `len(u16 BE)||ciphertext`의 반복이다. 메타데이터까지 인증되므로 relay가 레코드를 병합·분할·절단·재청크하면 인증 실패가 난다(`ade/paseo/packages/relay/src/protected-records.ts:1-35`). 텍스트와 바이너리 프레임 종류도 보존된다.
- 데몬 정적 키는 `$PASEO_HOME/daemon-keypair.json`에 private 파일 모드로 원자적으로 쓴다(`ade/paseo/packages/server/src/server/daemon-keypair.ts:25`, `:65-77`). 키 생성은 tweetnacl `box.keyPair()`(Curve25519)이고, 같은 키를 Noise x25519 정적 키로도 쓴다(`ade/paseo/packages/relay/src/crypto.ts:98-101`).

**페어링**:

```
paseo daemon pair  (CLI)
 -> generateLocalPairingOffer                        pairing-offer.ts:14
    - serverId (server-id 파일), daemonKeyPair.publicKeyB64
    - createConnectionOfferV2 { v:2, serverId, daemonPublicKeyB64,
        relay:{endpoint, useTls}, minimumSecurityMode:"protected"(기본) }   pairing-offer.ts:43-50
    - encodeOfferToFragmentUrl -> https://app.paseo.sh/#offer=<base64url(JSON)>  connection-offer.ts:45-51
    - renderPairingQr(url) -> QR                      pairing-qr.ts:7
 -> 앱이 QR/링크를 열면 fragment(#)에서 공개키를 꺼낸다. fragment는 HTTP 요청에 실리지 않으므로 웹서버로 가지 않는다
```

- 신뢰 앵커는 QR이나 링크에 담긴 데몬 공개키다. SECURITY.md는 "Treat it like a password"라고 적고 있다(`ade/paseo/SECURITY.md:43-47`).
- 비밀번호를 설정하면 relay 클라이언트도 암호화된 `hello` 안에 비밀번호를 넣어 보내야 입장할 수 있다(`ade/paseo/SECURITY.md:47`).

---

## 7. 상태·세션 저장

`$PASEO_HOME` (기본 `~/.paseo`) 레이아웃 (코드에서 확인한 경로만):

| 경로 | 내용 | 형식 | 근거 |
|---|---|---|---|
| `config.json` | 데몬 설정(listen, auth.password 해시, relay, mcp, providers, plugins) | JSON | `ade/paseo/packages/server/src/server/persisted-config.ts:432`, `:456` |
| `agents/<projectDir>/<agentId>.json` | 에이전트 레코드(config, labels, persistence handle, 상태) | JSON, 원자적 쓰기 | `ade/paseo/packages/server/src/server/config.ts:711`, `ade/paseo/packages/server/src/server/agent/agent-storage.ts:709-712` |
| `projects/projects.json`, `projects/workspaces.v2.json` | 프로젝트/워크스페이스 레지스트리 | JSON | `ade/paseo/packages/server/src/server/bootstrap.ts:1013-1020`, `ade/paseo/packages/server/src/server/workspace-registry-storage.ts:20-28` |
| `paseo.db` (+WAL) | 에이전트 타임라인(정본 대화 기록), 에이전트 메시지 큐 | SQLite(`node:sqlite`), WAL, private mode | `ade/paseo/packages/server/src/server/bootstrap.ts:633-639`, `ade/paseo/packages/server/src/server/database/internal/daemon-database.ts:1`, `:104-120` |
| `worktrees/<projectHash>/<slug>` | Paseo가 관리하는 git worktree | 디렉토리 | `ade/paseo/packages/server/src/utils/worktree.ts:966-998` |
| `daemon-keypair.json`, `server-id`, `local-credential` | relay 정적 키, 서버 ID, 로컬 클라이언트 자격(실행마다 새로 생성, 0600) | 파일 | `ade/paseo/packages/server/src/server/daemon-keypair.ts:25`, `ade/paseo/packages/server/src/server/server-id.ts:13`, `ade/paseo/packages/server/src/server/local-credential.ts:10`, `ade/paseo/SECURITY.md:61` |
| `daemon.log` | 데몬 로그 | 텍스트 | `ade/paseo/packages/server/src/server/daemon-worker.ts:59` |

- **원자적 쓰기**: 임시 파일 `.<name>.<pid>.<ts>.<uuid>.tmp`에 쓰고 `fsync`(`handle.sync()`)한 뒤 rename한다. Windows에서는 rename을 재시도한다(`ade/paseo/packages/server/src/server/atomic-file.ts:45-79`, `:83`).
- **타임라인 스키마**: `timeline_scopes`(agent_id, subagent_id), `timeline_rows`(seq_start/seq_end), `timeline_text`, `timeline_source_ranges`, `timeline_retirements`(rewind로 무효화된 범위), `timeline_retired_keys` (`ade/paseo/packages/server/src/server/agent/timeline/internal/sqlite-backend.ts:56-128`). 예전의 `agent-timelines/` 디렉토리는 부팅 때 지운다(`ade/paseo/packages/server/src/server/bootstrap.ts:625-631`).
- **프로바이더 네이티브 세션**: 대화의 실제 컨텍스트는 각 CLI의 저장소에 남는다. 예를 들어 Claude는 `~/.claude/projects/<encoded cwd>`에 둔다(`ade/paseo/packages/server/src/server/agent/providers/claude/project-dir.ts:7`, `:23-24`). Paseo는 `AgentPersistenceHandle`(sessionId/nativeHandle)만 저장해 두었다가 `resumeSession`(Claude는 `resume: sessionId`, Codex는 `thread/resume`)으로 다시 붙는다(`ade/paseo/packages/server/src/server/agent/agent-manager.ts:2664`, `ade/paseo/packages/server/src/server/agent/providers/codex-app-server-agent.ts:4763`). 기존 프로바이더 세션을 가져오는 기능(`listImportableProviderSessions`, `importProviderSession`)도 있다(`ade/paseo/packages/server/src/server/agent/import-sessions.ts:136`, `:207`).
- **클라이언트 캐시**: 앱은 `runtime/replica-cache`에 디렉토리와 타임라인 replica를 영속화한다. 오프라인일 때 캐시를 먼저 그리고 연결되면 네트워크로 재조정한다(`ade/paseo/docs/architecture.md`의 app 절. 구체 저장 엔진은 추정상 플랫폼별 KV/SQLite).

---

## 8. 클라이언트

| 클라이언트 | 기술 | 데몬 연결 | 특징 |
|---|---|---|---|
| 모바일 (iOS/Android) | Expo 57 / React Native 0.86 / React 19 / Expo Router (`ade/paseo/packages/app/package.json:88`, `:107`, `:125`, `:129`) | 직접 WS 또는 relay(E2EE) | 다중 호스트를 `HostRuntimeController`가 관리한다(`ade/paseo/packages/app/src/runtime/host-runtime.ts:786`). 푸시 알림은 Expo push(`https://exp.host/--/api/v2/push/send`)로 받는다(`ade/paseo/packages/server/src/server/push/push-service.ts:25`) |
| Android 네이티브(Kotlin) | Expo Modules API로 만든 자체 모듈: `paseo-terminal`(네이티브 터미널 뷰/입력), `paseo-hardware-keyboard`, `paseo-scroll`, `paseo-native-trace`, `paseo-compression` 등 | - | 예: `PaseoTerminalModule`이 `PaseoTerminalView`/`PaseoTerminalInputView`와 `onTerminalInput` 이벤트를 노출한다(`ade/paseo/packages/app/modules/paseo-terminal/android/src/main/java/sh/paseo/terminal/PaseoTerminalModule.kt:6-29`). Kotlin의 대부분(257파일)은 vendored markdown 렌더러다 |
| 웹 | 같은 `packages/app`을 react-native-web(0.21)으로 빌드 (`ade/paseo/packages/app/package.json:141`) | `app.paseo.sh` 또는 데몬이 직접 서빙하는 웹 UI(`ade/paseo/packages/server/src/server/web-ui.ts`) | 터미널은 `@xterm/xterm`(`ade/paseo/packages/app/package.json:85`) |
| 데스크톱 | Electron 44 (`ade/paseo/packages/desktop/package.json:45`) | 내장 데몬을 직접 관리한다. 로컬 transport와 SSH 터널(`ade/paseo/packages/desktop/src/daemon/ssh-proxy.ts:91`)을 쓴다 | `startDesktopDaemon`은 `ELECTRON_RUN_AS_NODE=1`로 Electron 바이너리를 Node처럼 실행해 supervisor를 띄운다(`ade/paseo/packages/desktop/src/daemon/daemon-manager.ts:311-330`, `ade/paseo/packages/desktop/src/daemon/node-entrypoint-launcher.ts:25-34`). 앱 버전과 데몬 버전이 다르면 데몬을 재시작한다(`daemon-manager.ts:300-305`). 렌더러 설정은 `contextIsolation: true`, `nodeIntegration: false`이고(`ade/paseo/packages/desktop/src/main.ts:903-904`), `app://` 스킴으로 로드한다(`:1050`, `:1206`). in-app 브라우저(webview)는 에이전트 `browser_*` 도구의 대상이 된다 |
| CLI | Commander, `paseo` bin | 같은 WS 프로토콜. `local-credential`로 인증 | 명령: `ls`, `run`, `import`, `agent`, `daemon`, `worktree`, `workspace`, `terminal`, `script`, `schedule`, `heartbeat`, `permit`, `provider`, `plugin`, `hub`, `host`, `speech`, `usage` (`ade/paseo/packages/cli/src/cli.ts:23-60`, `ade/paseo/packages/cli/src/commands/*/index.ts`) |
| SDK | `@getpaseo/client` (`DaemonClient` → `PaseoClient`) | 앱, CLI, 플러그인 서브프로세스가 공용으로 쓴다 | hello 송신(`ade/paseo/packages/client/src/daemon-client-core.ts:8494`), relay E2EE 전송(`ade/paseo/packages/client/src/daemon-client-relay-e2ee-transport.ts:161`) |

---

## 9. 권한·승인

### 9.1 흐름

```
[provider]                                  [daemon]                                  [client]
Claude SDK canUseTool(tool,input,opts) ---> ClaudeAgentSession.handlePermissionRequest   claude/agent.ts:6136
Codex  item/*/requestApproval (JSON-RPC) -> handleCommandApprovalRequest 등   codex-app-server-agent.ts:8498
ACP    requestPermission(params)        ---> ACPAgentSession.requestPermission           acp-agent.ts:3267
OpenCode permission event               ---> v2/permissions.ts
      |  AgentPermissionRequest {id, provider, name, kind: tool|plan|question|mode|other,
      |   title, description, input, detail(ToolCallDetail), suggestions, actions}   agent-sdk-types.ts:575-588
      |  pendingPermissions.set(id, {resolve,...}); emit "permission_requested"
      v
AgentManager.onStreamPermissionRequested                               agent-manager.ts:8298
  - answerWithToolPolicy: preapproved면 allow, unmatched=deny면 deny (사람에게 안 감)  :8324, tool-policy.ts:9-17
  - agent.pendingPermissions.set ; broadcastAgentAttention("permission") -> push 알림  :8312-8316
      v
Session: agent_stream + agent_permission_request{agentId, request} ---------------->  session.ts:2580-2588
                                                                     PermissionRequestCard   app agent-stream/view.tsx:163-177, :1638
                                                                     (또는 CLI `paseo permit allow/deny`,
                                                                      또는 부모 agent의 MCP respond_to_permission)
      <------------------- {type:"agent_permission_response", agentId, requestId, response}
                           response = {behavior:"allow", updatedInput?, updatedPermissions?, selectedActionId?}
                                    | {behavior:"deny", message?, interrupt?}   agent-sdk-types.ts:590-603
Session.handleAgentPermissionResponse                                  session.ts:3745, :6294
  -> AgentManager.respondToPermission (중복 제출 방지 inFlight set)    agent-manager.ts:6094-6106
     -> session.respondToPermission -> 대기 중인 Promise resolve -> provider에 응답
  -> agent_permission_resolved 회신                                    session.ts:6309-6314
```

### 9.2 프로바이더별 세부

- **Claude**:
  - bypass 모드이고 Claude 자체 검사로 생긴 질문이면 UI를 띄우지 않고 바로 허용한다(`ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:6141-6144`). 다만 질문형 도구(AskUserQuestion), `matchedAskRule`, `requiresUserInteraction`, 설정된 ask 코드는 bypass에서도 사람에게 보낸다(`ade/paseo/packages/server/src/server/agent/providers/claude/bypass-approval.ts:29-43`).
  - `ExitPlanMode`는 `kind: "plan"`으로 분류한다. 승인되면 `acceptEdits`나 이전 모드로 전환한다(`ade/paseo/packages/server/src/server/agent/providers/claude/agent.ts:3447-3468`).
  - 요청이 abort되면 `permission_resolved(deny)`를 내보내고 거절한다(`:6213-6223`).
- **Codex**: 명령 실행 승인 요청을 `name: "CodexBash", kind: "tool"`로 바꾸고 명령과 cwd 미리보기를 붙인다(`ade/paseo/packages/server/src/server/agent/providers/codex-app-server-agent.ts:8498-8549`).
- **ACP**: auto-accept 설정 시 선택형이 아닌 요청은 allow 옵션을 바로 고른다(`ade/paseo/packages/server/src/server/agent/providers/acp-agent.ts:3268-3281`).
- **에이전트가 대리 승인**: MCP 도구 `list_pending_permissions`와 `respond_to_permission`이 있다(`ade/paseo/packages/server/src/server/agent/tools/tool-metadata.ts:74-75`). 자식의 권한 요청은 5.4절의 finish notification으로 부모에게 전달된다.

---

## 10. 확장 (MCP 등)

1. **Paseo 자체가 MCP 서버다**: `createAgentMcpServer`가 transport와 무관한 도구 카탈로그(`createPaseoToolCatalog`)를 `@modelcontextprotocol/server`의 `McpServer`에 등록하는 얇은 어댑터 역할을 한다(`ade/paseo/packages/server/src/server/agent/mcp-server.ts:44-73`). StreamableHTTP는 POST만 받는다(`ade/paseo/packages/server/src/server/bootstrap.ts:1930-1940`). stdio 전용 클라이언트를 위해 `mcp-stdio-socket-bridge-cli.mjs`도 있다(`ade/paseo/packages/server/scripts/mcp-stdio-socket-bridge-cli.mjs`). 설정 키는 `mcp.enabled`, `mcp.injectIntoAgents`다(`ade/paseo/packages/server/src/server/bootstrap.ts:2041-2049`).
2. **사용자 MCP 서버 주입**: 에이전트 config의 `mcpServers`는 `stdio | http | sse`를 지원한다(`ade/paseo/packages/server/src/server/agent/agent-sdk-types.ts:51-96`). Claude에는 SDK `mcpServers`로 그대로 넘긴다. MCP를 네이티브로 지원하지 않는 프로바이더(OMP, OpenCode v2 세션)에는 데몬이 MCP 클라이언트(`@modelcontextprotocol/sdk` Client + Stdio/SSE transport)가 되어 브리지한다(`ade/paseo/packages/server/src/server/agent/mcp-client-connection.ts:1-11`, `ade/paseo/packages/server/src/server/agent/providers/omp/mcp-bridge.ts:4`, `ade/paseo/packages/server/src/server/agent/providers/opencode/v2/session-mcp.ts:2`).
3. **플러그인**:
   - 구성: `index.server.ts`는 서브프로세스에서, `index.client.tsx`는 연결된 모든 앱에서 실행된다. **샌드박스가 없다**("Trust every plugin you add")(`ade/paseo/docs/plugins.md:1-8`).
   - lifecycle hook: `agent.create.before`, `agent.open.before`(env, appendSystemPrompt, mcpServers, tools, **wrap**), `workspace.create.before`, `terminal.create.before`, `command.run.before`, `worktree.create.before` (`ade/paseo/packages/server/src/server/plugins/lifecycle/index.ts:109-199`).
   - `wrap`은 절대경로 실행 파일로 시작하는 접두 argv다(`:109-110`). `applyLaunchWrap`이 `[...wrap, command, ...args]`로 조립한다(`ade/paseo/packages/server/src/utils/launch-wrap.ts:13-20`). **에이전트 프로세스를 bwrap이나 docker 같은 샌드박스 래퍼로 감싸는 확장 지점**이 바로 이것이다(어떤 래퍼를 쓸지는 플러그인 몫이고, 기본 번들에 샌드박스 플러그인은 없다는 것은 `plugins/` 목록 기준 추정).
   - provider 플러그인: muse, antigravity(ACP), goose, hermes, fx, hoplite (`ade/paseo/plugins/`).
4. **오케스트레이션 스킬**: `skills/`의 SKILL.md를 각 에이전트의 skills 디렉토리에 동기화한다(5.4절).
5. **스케줄/하트비트/루프**: cron 스케줄이 `agentManager.runAgent(agent.id, schedule.prompt)`를 호출한다(`ade/paseo/packages/server/src/server/schedule/service.ts:1133`, `ade/paseo/packages/server/src/server/schedule/cron.ts`). `packages/workflows`는 YAML/DSL로 작성한 상태 머신 IR을 제공한다.
6. **Hub**: 데몬이 바깥으로 Paseo Hub에 연결하는 관계다. relay와는 별개다(`ade/paseo/packages/server/src/server/hub/relationship-controller.ts`, `ade/paseo/docs/hub.md`).

---

## 11. 보안 관점

| 항목 | 구현 | 평가 |
|---|---|---|
| 기본 바인딩 | `127.0.0.1:6767` (`config.ts:40`, `:503-513`) | 무난하다 |
| 무비밀번호 모드 | 비밀번호 해시가 없으면 모든 hello를 `principalId:"owner"`, `OWNER_PERMISSIONS`, `authMethod:"unprotected"`로 받아 준다 (`ade/paseo/packages/server/src/server/session-admission-auth.ts:34-41`) | **기본값에서는 루프백에 닿는 같은 머신의 다른 사용자나 포워딩 도구가 데몬을 완전히 제어할 수 있다.** SECURITY.md도 이를 인정한다(`ade/paseo/SECURITY.md:57`). relay도 마찬가지로, 비밀번호가 없으면 페어링 링크(공개키)를 가진 사람은 곧 owner다 |
| 비밀번호 | bcryptjs 해시, 시도 횟수 throttle (`session-admission-auth.ts:1`, `:50-53`; `websocket-server.ts:2432` "Too many password attempts") | 적절하다 |
| 로컬 자격 | 실행마다 `local-credential`(0600)을 새로 만들고 종료 시 지운다. CLI와 데스크톱이 이를 읽는다 (`SECURITY.md:61`) | 같은 사용자 권한의 프로세스는 읽을 수 있다. 모델상 의도된 한계다 |
| DNS rebinding / CSRF | WS 업그레이드에서 Host 허용 목록(`hostnames`/`allowedHosts`)과 Origin 허용 목록을 검사한다 (`websocket-server.ts:1269-1295`, `persisted-config.ts:281`) | 다층 방어다. 다만 origin 헤더가 **없는** 요청은 통과한다(`:1292`). 이는 비브라우저 클라이언트를 허용하기 위한 것이다 |
| Relay E2EE | Noise NK + 인증된 레코드 프레이밍 + 카운터. 페어링 오퍼에 `minimumSecurityMode:"protected"`가 기본으로 들어간다 (`pairing-offer.ts:47-49`). legacy box는 재전송 방지가 없다 | 설계가 좋다. relay는 serverId와 connectionId 같은 메타데이터와 트래픽 패턴만 본다 |
| 데몬 비밀 파일 보호 | 파일 미리보기/다운로드 등 클라이언트가 `local-credential`, `daemon-keypair.json`, `hub-*`, `hosts.json`, `terminal-worker/`를 읽지 못하게 막는다. owner도 예외가 아니다 (`ade/paseo/packages/server/src/server/daemon-state-guard.ts:30-58`) | 좋다. 다만 SECURITY와 permissions 문서에 따르면 파일 미리보기는 그 밖의 "데몬이 읽을 수 있는 모든 일반 파일"을 허용한다(`ade/paseo/docs/permissions.md`의 Resources 절) |
| 에이전트 MCP 인증 | 에이전트별 256-bit 토큰. sha256 해시로 저장하고 `timingSafeEqual`로 비교한다 (`mcp-token-registry.ts:1`, `:9`, `:57`). 비활성 에이전트의 토큰은 401을 받는다 (`bootstrap.ts:1902-1905`). 비루프백 리슨일 때는 내부 전용 `127.0.0.1:0` 엔드포인트를 따로 연다 (`loopback-agent-endpoint.ts:41-53`, `:186`) | 좋다. 다만 에이전트 프로세스의 환경과 설정에 토큰이 들어 있어, 같은 사용자의 다른 프로세스에서 볼 수 있다(추정) |
| 에이전트 실행 격리 | **기본은 사용자 권한 그대로 실행한다**("Agents run in your user context with your existing credentials", `ade/paseo/SECURITY.md:109`). 격리 수단은 (a) git worktree(파일시스템 분기일 뿐 보안 경계는 아님), (b) 각 CLI 자체 샌드박스(Codex `sandbox` 프리셋), (c) 플러그인 `wrap`, (d) Docker 배포 시 컨테이너("The container is the isolation boundary for agents", `ade/paseo/docs/docker.md:184`)이다 | 데몬은 OS 샌드박스를 제공하지 않는다 |
| 권한 상승 경로 | Claude 옵션에 `allowDangerouslySkipPermissions: true`가 항상 켜져 있다(`claude/agent.ts:4449`). 실제 bypass 여부는 모드로 정한다. 자식 에이전트는 `checkModeCeiling`과 deny 정책 상속으로 막는다 | 에이전트가 MCP `set_agent_mode`로 자기 모드를 올리는 것은 ceiling 검사 대상이다(`agent-caller-policy.ts`) |
| 신뢰할 수 없는 PR | 외부 PR worktree는 setup/스크립트 자동 실행을 막는다 (`workspace-automation-gate.ts`) | 공급망 공격 완화에 의미가 있다 |
| 플러그인 | 샌드박스 없이 데몬 사용자 권한으로 실행한다 (`docs/plugins.md:5`) | 사용자가 신뢰를 직접 판단해야 한다 |
| 데이터 파일 | `paseo.db`(모든 프롬프트와 응답)를 private 모드로 만들고 WAL sidecar 권한도 맞춘다 (`daemon-database.ts:108-115`) | 좋다 |
| 데스크톱 렌더러 | contextIsolation, nodeIntegration off, 게스트 webview는 sandbox (`desktop/src/main.ts:903-904`, `:1003-1009`) | 표준적인 하드닝이다 |

---

## 12. 특징·장단점

### 장점

1. **구조화 프로토콜 일원화**: Claude(Agent SDK stream-json), Codex(app-server JSON-RPC), ACP 계열, OpenCode(HTTP+이벤트), Pi(JSONL RPC)를 모두 `AgentSession`과 `AgentStreamEvent` 하나로 정규화한다. PTY 화면 긁기가 없어서 도구 호출, 권한, 사용량, rewind 같은 의미 정보가 손실 없이 UI까지 전달된다.
2. **진짜 원격 우선 설계**: Noise NK 기반 E2EE relay와 QR 페어링이 있고, 레코드 프레이밍까지 인증한다. 데몬이 바깥으로 연결하므로 포트를 열 필요가 없다. 모바일 앱이 "뷰어"가 아니라 전체 기능을 가진 클라이언트다.
3. **에이전트 간 오케스트레이션이 1급 기능이다**: per-agent 토큰 MCP로 `create_agent`/`send_agent_prompt`/`respond_to_permission`을 쓸 수 있다. 자식 완료와 권한 요청은 부모의 메시지 큐로 비동기 통지된다. 모드 ceiling과 deny 정책 상속으로 권한 상승을 막는다. 크로스 호스트 라우팅도 된다.
4. **worktree 운영 디테일**: repo 단위 직렬화, 프로젝트 해시별 디렉토리, setup/teardown, 서비스 포트 할당, 외부 PR 자동실행 차단, 머지 시 자동 archive까지 갖췄다.
5. **내구성**: supervisor/worker 분리, terminal worker 분리, 원자적 JSON 쓰기와 SQLite WAL, 재시작 복구(`restart-recovery`), 세션 재연결 시 `sessionKey` 기반 resume을 갖췄다.
6. **테스트 비중이 크다**: 테스트 LOC가 본 코드보다 많다(약 94만 대 84만).

### 단점·리스크

1. **규모와 복잡도**: 파일 하나가 9천~1.1만 줄인 경우가 여럿이다(`agent-manager.ts`, `session.ts`, `codex-app-server-agent.ts`). 프로토콜 메시지가 수백 종이고, `COMPAT(...)` 분기가 곳곳에 있다. 기여 진입 장벽이 높다.
2. **기본값이 무비밀번호 owner 입장이다**: 루프백이라도 멀티유저 머신이나 포워딩 환경에서는 위험하다. relay에서도 비밀번호가 없으면 페어링 링크가 곧 전권이다.
3. **보안 격리를 외부에 맡긴다**: 데몬 자체의 샌드박스는 없다. CLI 자체 샌드박스, 플러그인 wrap, Docker에 의존한다. 플러그인도 샌드박스가 없다.
4. **벤더 CLI 버전에 강하게 결합돼 있다**: Codex app-server 메서드명 변경(`tool/requestUserInput` legacy 유지), Claude SDK의 비공개 옵션 필드 접근 등으로 업스트림 변화를 따라가는 비용이 크다(코드 곳곳의 version probe와 COMPAT 처리로 볼 때 그렇게 추정).
5. **legacy 경로가 남아 있다**: NaCl box(재전송 방지 없음), Cloudflare DO relay, 헤더 bearer 인증(`COMPAT(headerAuth) ... remove after 2027-03-24`, `websocket-server.ts:1306`)이 아직 코드에 있다.

---

## 요약 표

| 항목 | 내용 |
|---|---|
| 분류 | 로컬 데몬형 ADE / 멀티 프로바이더 코딩 에이전트 오케스트레이터 (원격 모바일 제어 포함) |
| 주 언어 | TypeScript/TSX (약 84만 LOC, 테스트 제외), Kotlin/Swift는 Expo 네이티브 모듈 |
| 규모 | 테스트 제외 소스 약 4,960파일. TS/TSX 4,066파일 약 84.3만 LOC(vendored·generated 제외 시 약 82.8만). 테스트는 2,680파일 약 94만 LOC |
| 자체 LLM 루프 vs 외부 CLI | **외부 CLI 에이전트 구동**. Claude Agent SDK(spawn 주입), `codex app-server` JSON-RPC, ACP(`copilot --acp`, `cursor-agent acp` 등), `opencode serve` HTTP, `pi --mode rpc`. 자체 루프는 없다 |
| 격리 방식 | git worktree(`~/.paseo/worktrees/<hash>/<slug>`) + 포트 분리. OS 샌드박스는 없다(각 CLI 샌드박스, 플러그인 `wrap`, Docker에 위임) |
| 세션 저장 | `~/.paseo`: agents/*.json(원자적 쓰기), projects/*.json, `paseo.db` SQLite WAL(타임라인과 메시지 큐). 대화 원본은 각 CLI 네이티브 세션이고 resume 핸들로 재접속한다 |
| MCP 지원 | 있음. 데몬이 MCP 서버(`/mcp/agents`, 에이전트별 Bearer 토큰, 오케스트레이션·브라우저·스케줄 도구)를 제공하고, 사용자 stdio/http/sse MCP 주입과 비지원 프로바이더용 MCP 클라이언트 브리지도 있다 |
| 클라이언트 종류 | Electron 데스크톱, Expo 모바일(iOS/Android), 웹(react-native-web, 자체 서빙 가능), CLI(`paseo`), TS SDK(`@getpaseo/client`) |
| 라이선스 | Apache-2.0 |
