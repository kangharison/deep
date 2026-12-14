# Orca (stablyai) 코드 레벨 분석

- 출처: https://github.com/stablyai/orca (로컬 클론 `ade/orca`)
- 분석 기준 커밋: `04e85bdf354ca5512f566542f93cf59dfadde50d` (2026-12-14, "fix(sparse-presets): drop Electron's IPC wrapper from preset load, save, and remove errors (#68178)"), `package.json` 버전 1.4.214
- 표기 규칙: 코드 인용은 `ade/orca/<경로>:<라인>`. 직접 확인하지 못했거나 코드에서 미루어 판단한 내용은 **(추정)** 으로 표시한다.
- 관련 문서: [[nanobot]] (같은 `ade/` 계열 비교 대상)

---

## 1. 개요

### 1.1 목적
- 패키지 설명은 "Next-gen IDE for parallel agentic development"다 (`ade/orca/package.json:4`).
- 이른바 ADE(Agentic Development Environment)다. 자체 LLM 루프를 돌리지 않는다. 사용자가 설치한 Claude Code, Codex, Gemini 등 **외부 CLI 에이전트를 각자의 git worktree 안 터미널(PTY)에서 병렬로 띄우고** 상태를 감시·조율한다.
- README가 내세우는 기능 축은 다음과 같다.
  - Orca Bots: Slack, Linear, GitHub에서 봇에게 요청하면 사용자의 Claude Code나 Codex로 실행돼 PR이 돌아온다 (`ade/orca/README.md:36-38`).
  - Chat UI와 raw CLI 사이의 전환 (`:50-52`).
  - 오케스트레이션 (`:64-66`).
  - SSH, 원격 서버, 클라우드 VM 실행 (`:78-80`).
  - 병렬 Worktree (`:134-136`).
  - Design Mode (`:148-150`).
- 이 커밋 시점의 Orca는 "worktree + 터미널 멀티플렉서"를 넘어선 거대한 제품이다. 봇, 오케스트레이션, 모바일 앱, 클라우드 릴레이, 플러그인, MCP 관리, 브라우저 자동화, computer-use가 모두 들어 있다.

### 1.2 라이선스 / 언어 / 런타임
| 항목 | 값 | 근거 |
|---|---|---|
| 라이선스 | MIT, Copyright (c) 2026 Lovecast Inc. | `ade/orca/LICENSE:1-3` |
| 데스크톱 런타임 | Electron 45.6.1 + electron-vite | `ade/orca/package.json:322`, `:325` |
| UI | React ~19.2, zustand 5, xterm.js 6.1 beta, monaco-editor | `ade/orca/package.json:358`, `:394`, `:312`, `:343` |
| 터미널 | node-pty ^1.1.0, 자체 Rust PTY 호스트(`native/orca-terminal-host`) | `ade/orca/package.json:246`, `ade/orca/native/orca-terminal-host/README.md:9-14` |
| SSH | ssh2 ^1.17.0 (+ 시스템 OpenSSH fallback) | `ade/orca/package.json:249` |
| 에이전트 SDK | `@anthropic-ai/claude-agent-sdk` 0.3.330, `@modelcontextprotocol/sdk` 1.32.2 | `ade/orca/package.json:241`, `:265` |
| 모바일 | Expo ~58 / React Native 0.88.1 | `ade/orca/mobile/package.json:39`, `:72` |
| 네이티브 | Rust 약 16k LOC, Swift 약 13k LOC(macOS computer-use, iOS 모듈), Kotlin(Android 모듈) | `wc -l` 실측 |

### 1.3 규모 (테스트 제외, `git ls-files` + `wc -l` 실측)
- 제외 기준: `*.test.*`, `*.spec.*`, `__tests__/`, `tests/`, `test-support/`, `__mocks__/`, `__fixtures__/`.
- LOC는 주석과 공백을 포함한 원시 줄 수다.

| 영역 | 파일 수 | LOC |
|---|---|---|
| `src/main` (Electron main process + daemon + orcad 등) | 14,147 | 1,926,514 |
| `src/renderer` (React UI) | 13,116 | 1,693,356 |
| `src/shared` (main/renderer/CLI/mobile 공용) | 4,658 | 470,581 |
| `src/preload` | 268 | 23,775 |
| `src/cli` (`orca` CLI) | 590 | 78,594 |
| `src/packages` (`process-host` 워크스페이스 패키지) | 29 | 3,232 |
| `src/wsl-guest` | 53 | 7,190 |
| `mobile/` (Expo 앱) | 3,606 | 445,241 |
| `cloud/` (릴레이·푸시 서버) | 270 | 51,554 |
| `native/` (Rust/Swift/C++ 애드온) | 100 | 31,110 |
| `config/` (빌드·린트·래칫 스크립트) | 704 | 120,737 |
| **합계** | **37,542** | **약 4.85M** |
| (참고) 테스트 TS/TSX | 7,062 | 약 1.2M |

- 전체 tracked 파일은 46,786개이고 그중 `.ts` 38,128개, `.tsx` 5,684개다.
- 파일 하나가 평균 130줄 정도로 매우 잘게 쪼개져 있다. `config/`에는 파일당 줄 수와 모호한 모듈명을 막는 "래칫" 정적 분석이 수십 개 있다 (`ade/orca/package.json`의 `check:*-ratchet` 스크립트들).

### 1.4 엔트리포인트와 앱 구성 (Electron: main / preload / renderer)
- **main**: `"main": "./out/main/index.js"` (`ade/orca/package.json:10`). 소스는 `ade/orca/src/main/index.ts`이고 Rollup 입력 `index`로 지정된다 (`ade/orca/config/build-plugins/main-build-entry-points.ts:7`).
- main 빌드는 별도 프로세스와 워커 엔트리도 함께 만든다 (`ade/orca/config/build-plugins/main-build-entry-points.ts:6-60`).
  - `daemon-entry`: 터미널 데몬 (`:15`)
  - `plugin-host-entry` (`:17`)
  - `computer-sidecar` (`:21`)
  - `journal-sql-worker-entry` (`:38-40`)
  - `bots-db-worker-entry` (`:45`)
  - 그 밖의 워커들
- **preload**: `ade/orca/src/preload/index.ts`. `window.api` 하나만 노출한다 (`:232-240`).
- **renderer**: HTML 엔트리가 4개다 (`ade/orca/electron.vite.config.ts:306-311`).
  - `index.html`: 메인 창
  - `popout.html`: 대시보드 팝아웃
  - `space.html`
  - `web-index.html`: "Orca Web". 브라우저에서 원격 런타임에 붙는 웹 클라이언트로, `src/web/main.tsx`를 로드한다.
- **CLI**: `"bin": { "orca": "./out/cli/index.js" }` (`ade/orca/package.json:7-8`). 소스 `ade/orca/src/cli/index.ts:10-22`는 `mcp stdio-bridge`가 아니면 `cli-main.js`로 위임한다.
- **orcad**: 헤드리스 Orca 런타임. 원격 SSH 호스트나 `orca serve`에서 실행된다 (`ade/orca/src/main/orcad/main.ts`).
- **mobile**: `ade/orca/mobile/` (Expo Router 앱, `mobile/app/*.tsx`).
- **cloud**: `ade/orca/cloud/apps/{relay,relay-edge,relay-ingress,push,connector-wake,relay-fence-broker}`.

---

## 2. 아키텍처 한 장 그림

```
 ┌──────────────────────────── 사용자 데스크톱 ─────────────────────────────────────────────┐
 │                                                                                          │
 │  Renderer (Chromium, sandbox:true, contextIsolation)   index.html / popout / space        │
 │   React + zustand store, xterm.js, monaco, <webview> 브라우저 / 플러그인 패널            │
 │        │ window.api.*  (preload contextBridge, ~110 그룹)                               │
 │        │ ipcRenderer.invoke('pty:spawn' | 'worktrees:create' | 'runtime:call' ...)       │
 │        ▼                                     ▲ webContents.send('pty:data', 'agentStatus:set')
 │  Main process (Electron/Node)                │                                          │
 │   ├ ipc/*  (~344 ipcMain.handle + lazy group)│                                          │
 │   ├ runtime/rpc  OrcaRuntimeRpcServer  ◄──── 'runtime:call' 터널 (zod 검증 ~1351 method)│
 │   │      ├ unix socket / named pipe (NDJSON) ◄─── orca CLI (에이전트도 호출)            │
 │   │      └ WebSocket ws://:6768 (E2EE v2)   ◄─── 모바일(LAN) / Orca Web                │
 │   ├ agent-hooks HTTP 서버 127.0.0.1:<랜덤>  ◄─── 에이전트 hook 스크립트(curl POST)       │
 │   ├ git/ (git CLI exec), github/ (gh CLI), linear/ (GraphQL fetch)                      │
 │   ├ persistence/ → profile-state.db (node:sqlite)                                       │
 │   ├ browser/ (CDP webContents.debugger, Design Mode grab)                               │
 │   └ managed-server/ ssh/ (ssh2 / system ssh)                                           │
 │        │ unix socket RPC 'createOrAttach'                                               │
 │        ▼                                                                               │
 │  Terminal daemon (detached, ELECTRON_RUN_AS_NODE=1)   ← 앱 재시작에도 생존              │
 │   @xterm/headless 스크롤백, terminal-history/ 디스크 기록                               │
 │        │ framed RPC (pty-host-v1.sock, 0600)                                            │
 │        ▼                                                                               │
 │  orca-terminal-host (Rust)  openpty+fork  [fallback: node-pty in daemon]                │
 │        │                                                                               │
 │        ▼  login shell ──(daemon이 "claude ... -- '<prompt>'\r" 타이핑)──►               │
 │  ┌──────────── Agent processes (worktree마다 cwd 분리) ──────────────┐                  │
 │  │ claude / codex / gemini / opencode / ... (47종 TUI 카탈로그)      │                  │
 │  │ env: ORCA_PANE_KEY, ORCA_WORKTREE_ID, ORCA_AGENT_HOOK_PORT/TOKEN  │                  │
 │  │ ~/.claude/settings.json hooks → curl → main hook 서버            │                  │
 │  │ `orca ...` CLI 호출 → 오케스트레이션/워커 생성                      │                  │
 │  └──────────────────────────────────────────────────────────────────┘                  │
 │  (별도) Native chat 모드: Claude Agent SDK query() / ACP 프로세스                       │
 └──────────────────────────────────────────────────────────────────────────────────────────┘
        │ SSH (ssh2 forwardOut / ssh -L / exec stdio bridge)
        ▼
 ┌──────── SSH 원격 호스트 ───────────┐        ┌──────── Orca Cloud (cloud/) ───────────┐
 │ orcad (헤드리스 Orca 런타임,        │        │ relay director/cell (Node, Cloud Run)  │
 │  127.0.0.1 바인드, pinned Node)     │        │ relay-edge (Cloudflare Worker + DO)    │
 │  같은 RPC 서버 + node-pty + git     │        │ push (APNs/FCM)                        │
 └─────────────────────────────────────┘        └───────────▲────────────────────────────┘
                                                            │ WSS (E2EE 프레임만 splice)
                                      ┌─────────────────────┴───────────┐
                                      │ Mobile companion (Expo RN)       │
                                      │ QR orca://pair → LAN ws 또는 Relay│
                                      └──────────────────────────────────┘
```

경계별 근거:
- renderer↔main: `contextBridge.exposeInMainWorld('api', api)` (`ade/orca/src/preload/index.ts:234`).
- main→daemon fork: `ade/orca/src/main/daemon/launch/daemon-launched-child-spawn.ts:166-189`.
- daemon→Rust host: `ade/orca/native/orca-terminal-host/README.md:9-14`.
- hook 서버: `ade/orca/src/main/agent-hooks/server/server-lifecycle.ts:210-214`.
- orcad 루프백 바인드: `ade/orca/src/main/managed-server/lifecycle/orcad-managed-runtime-context.ts:35`.
- 릴레이: `ade/orca/cloud/README.md:3-6`.

---

## 3. 디렉토리 / 패키지 표

| 경로 | 역할 | 비고 |
|---|---|---|
| `src/main/index.ts` | Electron main 엔트리. preflight, 단일 인스턴스, deep link, 창 열기 | 333줄 |
| `src/main/startup/` | preflight, IPC bootstrap(`main-process-ipc-bootstrap.ts`), ready, quit | |
| `src/main/window/` | BrowserWindow 생성, 보안 정책, 창 레지스트리 | §11 |
| `src/main/ipc/` (933 파일) | 도메인별 IPC 핸들러: pty, worktrees, filesystem, browser, repos, ssh … | §6 |
| `src/main/runtime/` (3,137 파일, main 최대) | `OrcaRuntimeRpcServer`, RPC method들(agent.launch, terminal.send, worktree.create …), 오케스트레이션 DB, 워크스페이스 생성 | CLI, 모바일, renderer가 공통으로 쓰는 RPC 코어 |
| `src/main/daemon/` | 분리된 터미널 데몬: 세션, 히스토리, 스트림, 핸드오버 | §4, §9 |
| `src/main/pty/`, `src/main/providers/` | PTY 백엔드 선택(Rust host vs node-pty), local/ssh provider | |
| `src/main/agent-launch/`, `src/shared/agent-launch/` | 에이전트 런치 플랜 빌드(47종 TUI 카탈로그), resume argv | §4 |
| `src/main/agent-hooks/`, `src/main/claude/`, `src/main/codex/` … | 에이전트별 hook 설치와 hook HTTP 서버. 에이전트별 디렉토리가 30여 개 | §4 |
| `src/main/native-chat/`, `src/main/acp/` | 구조화된 "Chat UI" 모드: Claude Agent SDK, ACP, 세션 저널 | |
| `src/main/git/`, `src/main/workspaces/`, `src/main/workspace-hooks/` | git CLI 실행, worktree 생성/삭제, `orca.yaml` hooks | §5 |
| `src/main/persistence/`, `src/main/sqlite/`, `src/main/orca-profiles/` | 프로필별 SQLite 상태 저장 | §9 |
| `src/main/github/`, `gitlab/`, `linear/`, `jira/`, `bitbucket/`, `gitea/`, `azure-devops/` | 코드 호스트·이슈 트래커 통합 | §7 |
| `src/main/browser/` (844 파일) | 내장 브라우저: CDP, element grab(Design Mode), 프로필/쿠키, 확장 | §7 |
| `src/main/ssh/`, `src/main/managed-server/`, `src/main/orcad/` | SSH 연결, orcad 원격 배포와 터널 | §8 |
| `src/main/mcp-servers/`, `src/main/mcp-skills/`, `src/main/skills/`, `src/main/plugins/` | MCP 서버 관리·중계, 스킬 설치, 플러그인 호스트 | §10 |
| `src/main/bots/`, `automations/`, `webhooks/`, `telegram/`, `imessage/`, `lark/` | Orca Bots와 자동화(메신저 트리거) | |
| `src/main/credentials/`, `macos-keychain/`, `windows-dpapi/`, `linux-secret-service/` | 비밀 저장, 타 앱 자격증명 읽기 | §11 |
| `src/main/computer/`, `emulator/`, `ephemeral-vm/`, `environment-providers/` | computer-use, 모바일 에뮬레이터, 워크스페이스별 VM | |
| `src/preload/` | `window.api` 브리지, 브라우저 게스트·플러그인 프레임 preload | §6 |
| `src/renderer/src/` | React UI. `components/`(103개 하위), `store/`(zustand slices), `lib/` | native-chat 1,161, settings 1,042, terminal-pane 810 파일 |
| `src/shared/` | 타입, 계약, zod 스키마(`rpc-contract`), E2EE, 페어링, 에이전트 상태 머신 | main, renderer, CLI, mobile 공용 |
| `src/cli/` | `orca` CLI. worktree, terminal, agent, orchestration, browser, mcp … | §8 |
| `src/packages/process-host` | 프로세스 spawn 추상화(`@orca/process-host`) | |
| `src/wsl-guest/` | WSL 게스트 쪽 hook 릴레이·브라우저 네트워크 릴레이 | |
| `native/orca-terminal-host` | Rust PTY 호스트: PTY master FD 보유, 데몬 업그레이드 핸드오버 | |
| `native/computer-use-*`, `native/*-macos`, `native/windows-*` | OS 네이티브 애드온과 헬퍼(Swift, C++, Rust) | |
| `mobile/` | Expo/React Native 컴패니언 앱(`app/pair-scan.tsx` 등) | |
| `cloud/` | 모바일↔데스크톱 릴레이, 푸시, 커넥터 wake | 운영 Terraform은 비공개 저장소 |
| `skills/` | 에이전트용 SKILL.md: orca-cli, orchestration, orca-linear … | §10 |
| `config/` | electron-builder, 린트 래칫, 빌드 플러그인 | |
| `docs/site/content/docs/` | 사용자 문서(mdx). ssh.mdx, mobile.mdx 등 | |

---

## 4. 에이전트 구동

### 4.1 핵심 결론
- Orca는 **에이전트 프로세스를 직접 `spawn`하지 않는다.**
- 데몬이 PTY 안에 사용자의 로그인 셸을 띄우고, 셸 준비가 끝나면 **에이전트 명령줄을 셸에 "타이핑"한다.**
- 따라서 사용자가 터미널에서 직접 `claude`를 실행한 것과 같은 환경이 된다. 셸 rc, PATH, nvm 등이 그대로 적용된다.

### 4.2 런치 명령 생성
- `buildAgentStartupPlan()` (`ade/orca/src/shared/agent-launch/startup/tui-agent-startup.ts:56`)이 `{launchCommand, expectedProcess, followupPrompt, env, startupCommandDelivery}`를 만든다.
- 에이전트 카탈로그는 `TUI_AGENT_CONFIG` (`ade/orca/src/shared/agent-launch/catalog/tui-agent-config.ts:351`)에 있고 **47종**이 정의되어 있다.
  - claude, codex, gemini, opencode, aider, goose, amp, cursor, copilot, kiro, cline, qwen-code, devin 등.
- 프롬프트 주입 방식은 `promptInjectionMode`로 에이전트마다 다르다.
  - Claude: `promptInjectionMode: 'argv'`, `argvPromptSeparator: '--'`, 초안 입력용 `draftPromptFlag: '--prefill'` (`ade/orca/src/shared/agent-launch/catalog/tui-agent-config.ts:18-25`). 주석은 `--` 구분자가 필요한 이유를 "a trailing `--disallowedTools Agent` … would take the prompt as its value (#48072)"라고 설명한다.
  - argv 모드 결과는 `` `${launchCommand}${promptSeparator} ${quotedPrompt}` ``이다 (`ade/orca/src/shared/agent-launch/startup/tui-agent-startup.ts:124-131`). 즉 `claude <args> -- '<prompt>'` 형태다.
  - 그 밖의 모드: Gemini 등의 `--prompt-interactive`/`-i` 플래그 방식, 그리고 에이전트가 기동한 뒤 붙여넣는 `stdin-after-start`(`followupPrompt`) 방식이 있다 (에이전트 보고 기준 `tui-agent-startup.ts:179-209`).
- 셸에 쓰는 문자열은 `buildStartupCommandSubmission()`이 만든다 (`ade/orca/src/shared/shell/launch/startup-command-submission.ts:42-55`).
  - 여러 줄 명령은 bracketed paste(`\x1b[200~ … \x1b[201~`)로 감싸고 끝에 CR을 붙인다.
  - bracketed paste를 못 쓰는 경우 내부 개행을 CR로 바꾼다.

### 4.3 PTY 계층 (3단)
1. **Main**: `ipcMain.handle('pty:spawn', …)` (`ade/orca/src/main/ipc/pty/ipc/spawn.ts:14`) → `runPtyIpcSpawn` (`ade/orca/src/main/ipc/pty/ipc/spawn-run.ts:61`) → `ctx.provider.spawn(ctx.spawnOptions)` (`ade/orca/src/main/ipc/pty/spawn/spawn-execute.ts:129`).
2. **Terminal daemon**: main이 fork하는 분리 프로세스다.
   - fork 옵션은 `ELECTRON_RUN_AS_NODE: '1'`, `detached: true`, `stdio: ['ignore','ignore','pipe','ipc']`, `cwd: userDataPath`다 (`ade/orca/src/main/daemon/launch/daemon-launched-child-spawn.ts:166-189`).
   - 주석: "Use durable cwd: detached daemons outlive their dev worktrees."
   - main은 Unix 소켓 RPC `'createOrAttach'`로 데몬에 요청한다 (`ade/orca/src/main/daemon/providers/adapter/daemon-pty-spawn-request.ts:208`). 데몬 라우터가 이를 받는다 (`ade/orca/src/main/daemon/server/daemon-request-router.ts:94-95`).
3. **PTY 백엔드**: `spawnUnifiedPty()` (`ade/orca/src/main/pty/rust-pty-host/pty-backend.ts:286-304`)가 고른다.
   - Rust 호스트가 있으면 `rustHost.spawnPty(...)`, 없으면 `spawnNodePtyFallback` → `nodePty.spawn(file, args, …)` (`ade/orca/src/main/pty/rust-pty-host/node-pty-fallback.ts:49`).
   - 기본값은 Rust 호스트다. `ORCA_USE_RUST_PTY_HOST=0`이면 node-pty를 쓴다 (`ade/orca/src/main/pty/rust-pty-host/rust-pty-binary-path.ts:90`, `ade/orca/native/orca-terminal-host/README.md:55`).
   - Rust 쪽 Unix spawn은 `spawn_unix_pty` (`ade/orca/native/orca-terminal-host/src/unix_pty.rs:436`)다.
   - Rust 호스트의 역할 (`ade/orca/native/orca-terminal-host/README.md:9-14`):
     - `0o600` Unix 소켓 `pty-host-v1.sock`에서 대기하고 peer UID를 검증한다.
     - PTY master FD와 `waitpid` 소유권을 쥔 채로 JS 데몬 업그레이드를 넘긴다(live handover).
- 셸이 준비되면 데몬이 `session.writeStartupCommand(buildStartupCommandSubmission(...))`로 런치 명령을 쓴다 (`ade/orca/src/main/daemon/terminal-host/terminal-host-session-publish.ts:233-236`).
- PTY 환경변수:
  - `ORCA_PANE_KEY`, `ORCA_TAB_ID`, `ORCA_WORKTREE_ID` (`ade/orca/src/main/ipc/pty/host-env/spawn-pane-env.ts:57-66`)
  - `ORCA_TERMINAL_HANDLE` (`ade/orca/src/main/ipc/pty/runtime/spawn-preflight.ts:142`)
  - hook 좌표 `ORCA_AGENT_HOOK_PORT/TOKEN/…` (에이전트 보고 기준 `ade/orca/src/main/agent-hooks/server/server-runtime-env.ts:13-29`)
- 출력 경로:
  - Rust host → daemon → main `slot.webContents.send('pty:data', payload)` (`ade/orca/src/main/ipc/pty/delivery/payload.ts:142`). 보낸 문자 수와 ack 문자 수로 backpressure를 계산한다.
  - preload `ipcRenderer.on('pty:data', …)` (`ade/orca/src/preload/api/terminal/pty-bridge-stream-and-serialization.ts:77`) → renderer `pty-dispatcher` (`ade/orca/src/renderer/src/components/terminal-pane/pty-transport/delivery/pty-dispatcher.ts:93`) → xterm `Terminal`.

### 4.4 상태 감지 (hook 우선, OSC 보조)
- `ade/orca/src/main/agent-hooks/README.md:3-18`에 따르면 채널은 두 개다.
  - ① 에이전트별 **관리형 hook, 플러그인, 확장**: 루프백 hook 서버로 POST한다.
  - ② **OSC 7501 Program Status Protocol**: 에이전트가 터미널 스트림에 상태를 쓴다.
  - 원칙은 "hooks win, and OSC 7501 fills in wherever they don't speak"이다.
- **hook 설치**: Orca가 에이전트 자신의 설정 파일을 수정한다.
  - Claude: `CLAUDE_HOOK_SETTINGS = { configDirName: '.claude', … }` (`ade/orca/src/main/claude/hooks/hook-settings.ts:47-48`), 경로는 `join(configDir, 'settings.json')` (`:62-63`).
  - `ClaudeHookService.install()` (`ade/orca/src/main/claude/hook-service.ts:191`) → `writeHooksJson(configPath, nextConfig)` (`:235`).
  - 레지스트리는 claude, openclaude, codex 등을 등록한다 (`ade/orca/src/main/agent-hooks/installation/managed-agent-hook-registry.ts:58-60`).
- **hook 스크립트**: 생성된 `/bin/sh` 스크립트가 curl로 `http://127.0.0.1:${ORCA_AGENT_HOOK_PORT}/hook/<source>`에 POST한다 (`ade/orca/src/main/agent-hooks/installation/scripts/hook-post-command.ts:106`).
  - 에이전트 보고에 따르면 스크립트는 엔드포인트 파일을 다시 읽는다. 그래서 Orca가 재시작된 뒤에도 살아남은 PTY가 새 포트를 찾는다 (`ade/orca/src/main/claude/hooks/hook-script.ts:101-104`).
- **hook 서버**: main의 `createServer(...)` (`ade/orca/src/main/agent-hooks/server/server-lifecycle.ts:210`)다.
  - 포트는 0(랜덤)이고 127.0.0.1에만 바인드한다 (`:212-214`).
  - 토큰은 `randomUUID()` (`:56`)이고 `x-orca-agent-hook-token` 헤더로 검증한다 (`:75`).
- **상태 값**: `AGENT_STATUS_STATES = ['working', 'blocked', 'waiting', 'done']` (`ade/orca/src/shared/agent-status/contracts/agent-status-types.ts:31`). renderer에는 `agentStatus:set` / `agentStatus:clear`로 전달된다 (`ade/orca/src/main/runtime/client/events/window-relay-guard.ts:126-127`).
- **보조 채널**:
  - OSC 7501 스캐너 (`ade/orca/src/shared/program-status/osc-scanner.ts:58`)
  - 터미널 타이틀 글리프 분류. 예: Claude의 `✳` (에이전트 보고 기준 `ade/orca/src/main/runtime/terminal/output/terminal-title-tracker.ts:20`)
- Claude의 PreToolUse hook은 Orca의 결정을 기다리는 블로킹 hook으로도 쓰여 권한 승인 UI와 연결된다 (에이전트 보고 기준 `ade/orca/src/main/agent-hooks/README.md:100-106`, 추정).

### 4.5 비-PTY "Chat UI" 모드
- Claude Agent SDK의 `query()`를 쓴다 (`ade/orca/src/main/claude/claude-stream-json-connection.ts:105-122`).
  - 옵션으로 `pathToClaudeCodeExecutable`과 `spawnClaudeCodeProcess: spawner.spawn`을 넘긴다. 즉 SDK도 **사용자가 설치한 claude CLI**를 Orca가 제어하는 spawn으로 실행한다.
  - 번들 CLI를 일부러 제외한다: `ignoredOptionalDependencies`의 주석 "Orca resolves the user’s Claude CLI via pathToClaudeCodeExecutable" (`ade/orca/pnpm-workspace.yaml:30`).
- ACP(Agent Client Protocol)는 저장소 안에서 생성한 프로토콜 코드로 쓴다 (`ade/orca/src/main/acp/generated/acp-protocol.generated.ts`).
- 세션은 SQLite 저널에 쌓인다 (§9).

### 4.6 호출 체인 (UI에서 에이전트 시작)
```
[Renderer] 에이전트·프롬프트 선택
  buildAgentStartupPlan()                    shared/agent-launch/startup/tui-agent-startup.ts:56
  store.createTab({pendingStartup:{command}}) renderer/src/lib/agent-session/launch/new-tab/launch-agent-in-new-tab.ts:251-259
  (터미널 pane 마운트) window.api.pty.spawn(...)
[Preload] ipcRenderer.invoke('pty:spawn')    preload/api/terminal/pty-bridge-session-control.ts:111
[Main]   ipcMain.handle('pty:spawn')         main/ipc/pty/ipc/spawn.ts:14
           runPtyIpcSpawn                    main/ipc/pty/ipc/spawn-run.ts:61
           ctx.provider.spawn                main/ipc/pty/spawn/spawn-execute.ts:129
           client.request('createOrAttach')  main/daemon/providers/adapter/daemon-pty-spawn-request.ts:208
              ── unix socket ──
[Daemon] router 'createOrAttach'             main/daemon/server/daemon-request-router.ts:94
           spawnNativeDaemonPty → spawnUnifiedPty   main/daemon/pty-subprocess/native-pty-spawn.ts:86
           rustHost.spawnPty | nodePty.spawn  main/pty/rust-pty-host/pty-backend.ts:297-303
[Rust]   spawn_unix_pty (openpty+fork 셸)      native/orca-terminal-host/src/unix_pty.rs:436
[Daemon] shell-ready → writeStartupCommand("claude … -- '<prompt>'\r")
                                              main/daemon/terminal-host/terminal-host-session-publish.ts:233
[Agent]  claude 실행 → hooks → curl POST 127.0.0.1:$ORCA_AGENT_HOOK_PORT/hook/claude
[Main]   hook 서버(server-lifecycle.ts:210) → 'agentStatus:set' → renderer 사이드바 상태 점
```
- CLI, 오케스트레이션, 자동화가 시작하는 경로도 있다. `agent.launch` RPC → `executeAgentLaunch` (`ade/orca/src/main/agent-launch/agent-launch-executor.ts:58`) → `surfaces.createTerminalAgent` (`:307`)로 이어지며, 결국 같은 터미널 생성 경로로 합류한다.

---

## 5. Worktree 관리

### 5.1 생성
- git 명령은 `performAddWorktree`가 조립한다 (`ade/orca/src/main/git/worktrees/creation/worktree-add.ts:233-247`).
  - 새 브랜치: `git worktree add --no-track -b <branch> <path> <base>`. 주석: "Avoid inheriting the base's upstream".
  - 기존 브랜치 재사용: `git worktree add <path> <branch>` (`:244`).
- 실행은 `gitExecFileAsync` (`ade/orca/src/main/git/command-runner/git-exec-file.ts:270`)가 맡고, 시스템 `git` 바이너리를 exec한다. libgit2/isomorphic-git은 쓰지 않는다.
- **디스크 위치**:
  - 기본 루트는 `~/orca/workspaces` (`ade/orca/src/shared/orca-profiles/constants.ts:44-47`).
  - `nestWorkspaces: true`가 기본값이다 (`ade/orca/src/shared/settings/default-global-settings.ts:43`). 이때 경로는 `<root>/<repoName>/<sanitizedName>`이다 (`ade/orca/src/main/ipc/worktrees/paths/worktree-logic.ts:57-61`).
  - 저장소별 `worktreeBasePath`로 루트를 덮어쓸 수 있다 (에이전트 보고 기준 `worktree-logic.ts:178-186`).
- **브랜치 규칙**:
  - `branchPrefix: 'git-username'`이 기본값이다 (`ade/orca/src/shared/settings/default-global-settings.ts:49`). 브랜치는 `${prefix}/${sanitizedName}`이 된다 (`ade/orca/src/main/ipc/worktrees/creation/worktree-branch-name.ts:24`, `:44`).
  - 이름 정제 (에이전트 보고 기준 `ade/orca/src/main/ipc/worktrees/paths/worktree-name-sanitization.ts:22-87`):
    - 유니코드 문자와 숫자 외에는 `-`로 바꾼다.
    - `..`, 끝의 `.lock`, Windows 장치명을 처리한다.
    - 이모지는 shortcode로 바꾼다.
  - 이름이 충돌하면 `name-2`, `name-3`… 식으로 최대 100회 시도한다. 한 번 쓰인 이름은 재사용하지 않는다(`retiredWorktreeNamesByRepo`) (에이전트 보고 기준 `ade/orca/src/main/workspaces/creation/worktree-create-candidates.ts:3-7`, `ade/orca/src/shared/orca-profiles/persisted-state-types.ts:77-78`).
  - `autoRenameBranchFromWork: true` (`ade/orca/src/shared/settings/default-global-settings.ts:47`)는 작업 내용에 맞춰 브랜치 이름을 나중에 자동으로 바꾸는 기능으로 보인다 (추정).
- **베이스 브랜치**: 요청값 → `repo.worktreeBaseRef` → `origin/HEAD` → main/master 순으로 정한다. 로컬에 없으면 `git fetch origin`을 실행한다 (에이전트 보고 기준 `ade/orca/src/main/ipc/worktrees/worktree-remote.ts:1126-1129`, `:1270-1273`).

### 5.2 호출 체인
```
renderer window.api.worktrees.create(args)
 └ preload ipcRenderer.invoke('worktrees:create')     preload/api/workspaces/worktrees-bridge.ts:30
   └ ipc.handle('worktrees:create')                   main/ipc/worktrees/create/register-worktree-create-handlers.ts:94-95
     ├ isFolderRepo → createFolderWorkspace (git 없음)   …:124-126
     ├ SSH 라우트 → SshHostNotServedError (원격은 orcad 쪽 RPC로) …:129-133
     └ createLocalWorktree                            …:135
       └ (정제/베이스/fetch/이름 루프)                  main/ipc/worktrees/worktree-remote.ts
         └ addWorktree(...)                           main/ipc/worktrees/worktree-remote.ts:1855
           └ performAddWorktree → args ['worktree','add',…]   main/git/worktrees/creation/worktree-add.ts:233
             └ gitExecFileAsync                       main/git/command-runner/git-exec-file.ts:270
```

### 5.3 전환, 정리, hook
- **전환**: git 명령 없이 renderer 상태만 바꾼다 (추정). worktree별 상태는 `WorkspaceSessionState`의 `tabsByWorktree`, `terminalLayoutsByTabId`, `openFilesByWorktree`, `browserTabsByWorktree` 등이다 (에이전트 보고 기준 `ade/orca/src/shared/workspace-session/workspace-session-state-types.ts:52-102`).
- **삭제**:
  - `['worktree','remove']`에 필요하면 `--force`를 붙인다 (`ade/orca/src/main/git/worktrees/removal/worktree-removal.ts:131-135`).
  - 브랜치는 `['branch','-D','--',branchName]`으로 지운다 (`ade/orca/src/main/git/worktrees/removal/worktree-branch-removal.ts:198`).
  - 순서는 archive hook을 먼저 실행한 뒤 remove다 (에이전트 보고 기준 `ade/orca/src/main/ipc/worktrees/removal/execute-worktree-removal.ts:265-271`).
  - `git worktree prune`은 쓰지 않는 것으로 보인다. 깨진 등록은 admin 디렉토리를 직접 정리한다 (추정).
- **Archive**: 체크아웃만 지우고 브랜치와 메타데이터는 남긴다. 나중에 복원할 수 있다 (에이전트 보고 기준 `ade/orca/src/main/runtime/workspaces/archive/runtime-workspace-archive.ts:54-80`).
- **`orca.yaml`**:
  - 경로는 `join(repoPath, 'orca.yaml')` (`ade/orca/src/main/workspace-hooks/hooks.ts:63-64`).
  - 스키마는 `scripts.{setup, initialize, refresh, archive}`, `defaultTabs`, `commands`, `worktree.{sharedDirectories, include}` (에이전트 보고 기준 `ade/orca/src/shared/workspace-setup/orca-yaml-hook-types.ts:15-37`).
  - Orca 저장소 자신은 `setup`에서 `pnpm install`을 실행한다 (`ade/orca/orca.yaml:1-4`).
- **Folder workspace**: git 저장소가 아닌 폴더에는 UUID 인스턴스 id만 발급한다. 모두 같은 폴더를 공유하므로 격리가 없다 (에이전트 보고 기준 `ade/orca/src/main/ipc/worktrees/create/folder-workspace-creation.ts:19-45`).

### 5.4 병렬 에이전트 격리 수준
- 격리 단위는 **worktree 디렉토리(cwd)와 브랜치**뿐이다. 프로세스 샌드박스, 컨테이너, 네트워크 격리는 기본 경로에 없다.
- 환경변수로 소속을 구분한다: `ORCA_WORKTREE_ID`, `ORCA_WORKSPACE_ID` 등 (§4.3).
- **포트 자동 할당은 없다.** `src/main/ports`는 리스닝 소켓을 스캔한 뒤, 프로세스의 cwd나 명령줄을 worktree 경로와 비교해 어느 워크스페이스 것인지 판별만 한다 (`ade/orca/src/main/ports/local-workspace-port-attribution.ts:87-94`).
- 더 강한 격리가 필요하면 SSH 호스트나 워크스페이스 전용 VM(`src/main/ephemeral-vm`, `src/main/environment-providers`)을 선택해야 한다 (README "give a worktree its own cloud VM", `ade/orca/README.md:80`).

---

## 6. IPC

### 6.1 이중 구조: Electron IPC 채널 + 타입드 RPC 터널
- **plain IPC**:
  - `src/main`에 리터럴 `ipcMain.handle(`이 344개 있다 (`grep` 실측). 래퍼를 통한 `.handle(` 등록까지 합치면 약 1,100개다 (에이전트 집계).
  - 이름 규칙은 `domain:action`이다. 예: `pty:spawn`, `worktrees:create`, `ui:…`, `gh:…`, `browser:…`.
  - 부트스트랩 채널은 `registerMainProcessIpcHandlers()`가 등록한다 (`ade/orca/src/main/startup/main-process-ipc-bootstrap.ts:20`).
  - 무거운 그룹은 lazy로 등록한다. 채널 이름만 먼저 등록하고, 처음 호출될 때 모듈을 import한다 (`registerLazyIpcHandleGroup`, `ade/orca/src/main/ipc/lazy-ipc-handle-group.ts:13`).
- **runtime RPC**:
  - `ipcMain.handle('runtime:call', …)` 하나가 `OrcaRuntimeRpcServer` dispatcher로 터널링한다 (`ade/orca/src/main/ipc/runtime.ts:147-173`).
  - 발신 프레임이 main frame인지 검사한다 (`:157`). `authToken: 'desktop-ipc'`로 dispatch한다.
  - 같은 dispatcher가 CLI(Unix 소켓), 모바일과 Web(WebSocket), 원격 orcad에도 쓰인다. 그래서 **renderer, CLI, 모바일이 같은 RPC 표면**(`agent.launch`, `terminal.send`, `worktree.create` …)을 공유한다.
  - 파라미터 스키마는 생성 파일 `RPC_PARAMS_BY_METHOD`에 있다. 메서드 약 1,351개가 zod 스키마에 매핑되고 (에이전트 보고 기준 `ade/orca/src/shared/rpc-contract/rpc-params-catalog.generated.ts:1280`), `safeParse`로 검증한다 (`ade/orca/src/main/runtime/rpc/dispatch/dispatcher-request-parsing.ts:19`).

### 6.2 Preload 노출 API
- `contextBridge.exposeInMainWorld('api', api)` (`ade/orca/src/preload/index.ts:234`)로 노출한다. contextIsolation이 꺼져 있으면 `window.api = api`로 대신한다 (`:238-239`).
- `api`는 약 110개 그룹이고 `satisfies PreloadApi`로 타입을 고정한다 (`ade/orca/src/preload/index.ts:116-226`).
  - 시스템: `pty`, `fs`, `git`, `shell`, `settings`, `runtime`, `ssh`, `mobile`, `session`, `ui`
  - 프로젝트와 통합: `repos`, `worktrees`, `gh`, `gl`, `linear`, `jira`, `plugins`, `skills`, `nativeChat`
  - 브라우저: `browser`, `browserPasswords`
  - 계정: `claudeAccounts`, `codexAccounts` 등
- 게스트 preload(브라우저 게스트, 플러그인 프레임)는 API 객체를 노출하지 않는다. `contextBridge.executeInMainWorld`로 코드만 주입한다 (에이전트 보고 기준 `ade/orca/src/preload/plugin-frame-guest.ts:73`).

### 6.3 main→renderer 푸시
- 기본은 `webContents.send`다. 대표 예:
  - `pty:data` (`ade/orca/src/main/ipc/pty/delivery/payload.ts:142`)
  - `agentStatus:set`
  - `ui:openMarkdownFiles` (`ade/orca/src/main/index.ts`의 `publishOsOpenedDocuments`)
- runtime 구독은 구독마다 채널 `runtime:subscription:${id}`를 쓴다 (에이전트 보고 기준 `ade/orca/src/main/ipc/runtime.ts:219`, `:230`).
- MessagePort는 backend document broker와 음성 오디오에만 쓴다 (에이전트 보고 기준 `ade/orca/src/main/backend-desktop/backend-document-port-broker.ts:248`).

### 6.4 발신자 검증
- 전역 래퍼는 없고 핸들러마다 다르다.
- `isFullTrustRendererSender()` (`ade/orca/src/main/ipc/renderer-requests/main-renderer-sender-trust.ts:7-23`):
  - `getType() === 'window'`이어야 한다.
  - 등록된 창의 `trust === 'full'`이어야 한다.
  - 패키지 빌드에서는 등록되지 않은 창을 거부한다.
- 하지만 `pty:spawn`(`_event` 미사용, `ade/orca/src/main/ipc/pty/ipc/spawn.ts:14`) 같은 강력한 채널에는 발신자 검사가 없다. §11에서 다시 다룬다.

---

## 7. 통합

### 7.1 GitHub: `gh` CLI 기반
- Octokit 의존성이 없다. 모든 호출은 `ghExecFileAsync` (`ade/orca/src/main/git/command-runner/hosted-cli/gh-exec-file.ts:103`)로 `gh`를 exec한다.
- **인증**: 사용자의 `gh auth` 로그인을 그대로 쓴다.
  - 계정이 여러 개면 `['auth', 'token', '--user', binding.user, '--hostname', binding.host]`로 토큰을 꺼낸다 (`ade/orca/src/main/github/accounts/gh-account-token.ts:190`).
  - 꺼낸 토큰은 자식 프로세스 환경변수에만 넣는다. 원칙: "Resolve bound credentials into child environments only; never mutate process-wide auth or log tokens." (`:1`)
- **기능** (에이전트 보고 기준):
  - PR 생성: `gh pr create … --body-file` (`ade/orca/src/main/github/client/create/create-github-pull-request.ts:100-120`)
  - 체크 조회: GraphQL, fallback으로 `gh pr checks --json` (`ade/orca/src/main/github/client/check/get-pr-checks.ts:55-59`)
  - 리뷰 코멘트 작성(`gh api -X POST …/pulls/{n}/comments`)과 스레드 resolve
  - merge, auto-merge
  - PR watch: CI 결과를 PR을 소유한 에이전트 채팅에 한 줄씩 넣는다 (`ade/orca/src/main/github/pr-watch/pr-watch-service.ts:3-4`)
- **이슈에서 워크스페이스로**:
  - 작업 항목을 `linkedIssue`, `linkedPR`, `linkedLinearIssue`, `linkedWorkItem`으로 worktree에 연결한다 (에이전트 보고 기준 `ade/orca/src/shared/worktree/create-types.ts:124-136`).
  - 프롬프트를 비워 두면 기본 템플릿 `'Complete {{artifact_url}}'`이 들어간다 (`ade/orca/src/renderer/src/lib/workspace/creation/new-workspace.ts:38-41`, 에이전트 보고 기준).
- GitLab은 `glab` CLI를 쓴다. Jira, Bitbucket, Gitea, Azure DevOps는 각자 디렉토리가 있고 REST 직접 호출로 보인다 (추정).

### 7.2 Linear: 자체 GraphQL 클라이언트
- `@linear/sdk`가 아니라 `https://api.linear.app/graphql`을 직접 fetch한다 (`ade/orca/src/main/linear/requests/linear-graphql-client.ts:14`).
- 인증은 두 가지다.
  - Personal API key: `Authorization: <key>` 헤더. 암호화해 저장한다.
  - Orca 클라우드 커넥터를 통한 OAuth: Bearer 토큰과 refresh (에이전트 보고 기준 `ade/orca/src/main/linear/accounts/linear-login-store.ts:2-3`).
- 에이전트는 `orca` CLI와 `skills/orca-linear` 스킬을 통해 Linear를 조작한다.

### 7.3 내장 브라우저
- Electron **`<webview>` 태그**를 쓴다: `document.createElement('webview')`, `setAttribute('partition', …)` (`ade/orca/src/renderer/src/components/browser-pane/host-guest/lifecycle/browser-page-webview.ts:52-53`).
  - 그래서 메인 창은 `webviewTag: true`다 (`ade/orca/src/main/window/createMainWindow.ts:147`).
- CDP는 `guest.debugger.attach('1.3')` (`ade/orca/src/main/browser/cdp/debugger/cdp-debugger-lifecycle.ts:46`)로 붙는다. screencast와 에이전트용 브라우저 자동화(`agent-browser` 패키지 브리지)에 쓰인다.
- 세션 파티션은 기본 `persist:orca-browser`다. repo나 worktree 단위의 관리형 프로필도 만들 수 있다 (에이전트 보고 기준 `ade/orca/src/shared/browser/browser-session-partition.ts:1`, `ade/orca/src/main/browser/sessions/profiles/browser-managed-session-profiles.ts:19-24`).

### 7.4 Design Mode: UI 요소를 에이전트에 보내는 방식
- 홍보 문구: "Click any UI element to send its HTML, CSS, and a cropped screenshot into your agent." (`ade/orca/src/shared/feature-education/explore/feature-wall-tiles.ts:109-111`). 코드에서는 **Grab / Annotate**라고 부른다.

```
[Renderer] useGrabMode → IPC 'browser:setGrabMode' / 'browser:awaitGrabSelection'
                                         main/ipc/browser/browser-grab-ipc.ts:62-63,122-123
[Main]  frame.send(GRAB_EXECUTION_REQUEST, overlay/picker 스크립트)
                                         main/browser/element-grab/grab-guest-execution.ts:139
[Guest preload] isolated world에서 스크립트 실행 (페이지 코드가 개입 불가)
                                         preload/browser/element-grab/browser-guest-execution.ts:22-26
   → BrowserGrabTarget {selector, htmlSnippet, attributes, accessibility, rectViewport,
                        computedStyles(16개), reactComponents, sourceFile}
                                         shared/browser/element-grab/browser-grab-types.ts:55-73
[Main]  'browser:captureSelectionScreenshot' → guest.capturePage() 크롭 PNG
                                         main/browser/element-grab/grab-clean-page-capture.ts:169
[Renderer] 주석(annotation) 저장, 이미지는 임시 파일 경로로 바꿈
           formatBrowserAnnotationsAsMarkdown()   shared/browser/annotations/browser-annotation-output.ts:159
           "Send N notes" → sendMessageToAgent → sendPromptWithGuardedPasteAndEnter
           bracketed paste로 감싸 RPC 'terminal.send' (requireAgentStatus:'sendable')
                                         renderer/src/lib/agent-session/messaging/terminal/active-agent-note-send-delivery.ts:77-87
[Main]  terminal.send → PTY write → 에이전트 TUI 입력창에 마크다운이 붙여넣어짐 → Enter
```
- 결론: Design Mode는 MCP 도구가 아니다. 요소 정보를 **마크다운 텍스트로 만들어 에이전트 PTY에 bracketed paste로 주입**한다. 스크린샷은 임시 파일 경로로 전달된다.
- 주입 전에 에이전트 상태가 `sendable`인지 확인한다. 작업 중인 에이전트에 끼어들지 않기 위해서다.
- Chat UI 모드로 보낼 때는 `addQuoteToAgent`를 쓴다.

---

## 8. SSH 원격 실행, Orca CLI, 모바일 컴패니언

### 8.1 SSH 원격 실행
- **연결**:
  - 기본은 `ssh2` 라이브러리다 (`ade/orca/src/main/ssh/authentication/ssh2-module-load.ts:5`).
  - ProxyCommand, ProxyJump, FIDO2 `-sk` 키를 쓰거나 `ORCA_SSH_FORCE_SYSTEM_TRANSPORT=1`이면 시스템 OpenSSH로 전환한다 (`shouldUseSystemSshTransport`, `ade/orca/src/main/ssh/system-transport/ssh-transport-selection.ts:32`).
- **원격 런타임 배포**:
  - 처음 연결할 때 pinned Node 런타임과 **orcad 번들**을 SFTP(또는 exec-stdin)로 올린다 (에이전트 보고 기준 `ade/orca/src/main/managed-server/install/orcad-remote-deploy.ts:13`).
  - `nohup`/`setsid`로 띄운다.
  - orcad는 **데스크톱과 같은 `OrcaRuntimeRpcServer`**를 `enableWebSocket: true`로 실행한다 (`ade/orca/src/main/orcad/host-runtime/orcad-runtime-rpc.ts:19-22`).
  - 바인드는 `127.0.0.1`뿐이다 (`ade/orca/src/main/managed-server/lifecycle/orcad-managed-runtime-context.ts:35`).
- **터널**:
  - 1순위는 ssh2의 `client.forwardOut(...)` (`ade/orca/src/main/ssh/port-forwarding/ssh2-port-forward-provider.ts:32`), 2순위는 `ssh -L`이다.
  - 포워딩이 막혀 있으면 exec stdio bridge를 쓴다. Node `net.connect` 또는 bash `/dev/tcp` (에이전트 보고 기준 `ade/orca/src/main/managed-server/lifecycle/orcad-stdio-bridge-script.ts:25`, `:104`).
  - 데스크톱은 이 터널을 통해 orcad에 **페어링된 클라이언트**로 붙는다. E2EE WebSocket RPC를 쓴다.
- **원격 PTY와 git**: orcad 안에서 로컬과 같은 코드로 실행된다. 예: `await import('node-pty')` (`ade/orca/src/main/providers/local-pty/local-pty-runtime-spawn.ts:163`). 원격에서 런타임 메서드가 어떻게 라우팅되는지 세부는 추정이다.
- **레거시**: 1.4.224까지는 `relay.js --detached`와 JSON-RPC over SSH 채널 멀티플렉서를 썼다. 1.4.225부터는 모든 SSH 호스트가 orcad로 동작한다 (`ade/orca/src/main/ssh/legacy-relay/README.md:5-7`).
- **E2EE**:
  - v1: tweetnacl box (X25519 + XSalsa20-Poly1305).
  - v2: hello/ready 핸드셰이크 → HKDF-SHA256으로 96바이트를 만들어 `mobileToDesktopKey`, `desktopToMobileKey`, `sessionId`로 나눈다 (`ade/orca/src/shared/remote-runtime/e2ee/node/mobile-e2ee-v2-node-key-schedule.ts:23-30`).
  - 암호는 `'xsalsa20-poly1305' | 'aes-256-gcm'` 중에서 협상하고, 전송 경로는 `'direct' | 'relay'`로 구분한다 (`ade/orca/src/shared/remote-runtime/e2ee/mobile-e2ee-v2-contract.ts:4-6`).
  - WebSocket 자체는 평문 `ws://`다. 주석: "auth is per-device tokens, and E2EE runs above this layer" (`ade/orca/src/main/runtime/rpc/transports/websocket/ws-transport.ts:1`).

### 8.2 Orca CLI
- **발견(discovery)**:
  - userData의 `orca-runtime.json` (`ade/orca/src/shared/remote-runtime/bootstrap/runtime-bootstrap.ts:42`)을 읽는다.
  - 형태는 `{runtimeId, pid, transports[], authToken, startedAt}`이다 (`:17-23`).
- **전송**:
  - Unix 소켓 `o-<pid>-<suffix>.sock` 또는 Windows named pipe `\\.\pipe\orca-<pid>-<suffix>` (`ade/orca/src/main/runtime/rpc/server/runtime-rpc-socket-metadata.ts:65-75`).
  - "NDJSON, 1-MB frames, 32 connections, Unix mode 0600" (`ade/orca/src/main/runtime/rpc/transports/unix-socket-transport.ts:1`).
  - 토큰은 `randomBytes(24).toString('hex')` (`ade/orca/src/main/runtime/rpc/server/runtime-rpc-state.ts:87`).
- **명령군** (에이전트 보고 기준 `ade/orca/src/cli/discovery/root-help-text-primary.ts`):
  - project, repo, worktree, agent, chat, terminal, files
  - orchestration (run-create, send, ask, reply, dispatch, gate-create …)
  - browser tab 자동화, mcp, plugin, skills, linear, jira, computer, emulator, bot
- **에이전트가 쓰는 CLI다.**
  - PTY에 들어간 `ORCA_TERMINAL_HANDLE` (`ade/orca/src/main/ipc/pty/runtime/spawn-preflight.ts:142`)과 `ORCA_AGENT_SESSION_ID`로 호출자를 식별한다.
  - `skills/orchestration/SKILL.md`는 에이전트에게 다음을 지시한다: "Run work in separate Orca worker agents and get their results back … split, parallelize or fan out code changes across agents, worktrees or branches" (`ade/orca/skills/orchestration/SKILL.md:1-15`).
  - 즉 **코디네이터 에이전트가 `orca` CLI로 워커 에이전트와 worktree를 띄우는** 재귀 구조다.

### 8.3 모바일 컴패니언
- **페어링**:
  - QR에 `orca://pair?code=<base64url JSON>`을 담는다 (`ade/orca/src/shared/remote-runtime/pairing/pairing.ts:38`).
  - 오퍼에는 `endpoint`, `deviceToken`, 고정할 공개키 `publicKeyB64`, 선택적 `relay` 블록(초대 토큰, 최대 10분 만료)이 들어간다 (에이전트 보고 기준 `ade/orca/src/shared/remote-runtime/pairing/mobile-relay-pairing-offer.ts:47-85`).
  - 앱 화면은 `ade/orca/mobile/app/pair-scan.tsx`와 `pair-confirm.tsx`다.
- **전송 경로**:
  - ① LAN/Tailscale 직접 연결: `ws://`, 기본 포트 6768 (`ade/orca/docs/site/content/docs/mobile.mdx:190`).
  - ② **Orca Relay**: `relay.onorca.dev`와 `*.relay.onorca.dev`로 나가는 WSS (`:183-188`).
  - 로그인하지 않은 데스크톱은 LAN 전용이 기본이다 (`ade/orca/src/shared/remote-runtime/pairing/mobile-pairing-connection-mode.ts:3-9`).
  - 두 경로 모두 E2EE v2를 쓴다.
- **cloud/**:
  - README: "Phones and desktops never talk to each other directly … the relay pairs the two sessions, and it splices frames between them" (`ade/orca/cloud/README.md:3-6`). 이 설명은 릴레이 경로에 한정된다.
  - `relay`: Node(hono, ws, pg) 서버로 director/cell 역할을 맡는다.
  - `relay-edge`: Cloudflare Worker와 Durable Objects `HostRelay`, `SpliceRelay`, `UserHosts` (`ade/orca/cloud/apps/relay-edge/wrangler.jsonc:19-22`).
  - `push`: APNs/FCM 푸시.
- **모바일이 할 수 있는 일**:
  - RPC allowlist가 곧 라우팅 테이블이다 (`ade/orca/src/main/runtime/rpc/server/runtime-rpc-mobile-method-allowlist.ts:4`).
  - `agent.launch/send/wait`, `terminal.create/read/send/subscribe`, `worktree.create`, git commit과 push, `orchestration.approvalAnswer`(승인 응답) 등 (에이전트 보고 기준 `runtime-rpc-mobile-method-routing.ts`).
  - 일부 UI는 데스크톱이 제공하는 웹 번들이다 (`mobileWeb.bundle.v1`).

---

## 9. 상태·세션 저장

| 저장소 | 내용 | 근거 |
|---|---|---|
| `userData/profiles/<id>/profile-state.db` | 메인 상태: repos, worktreeMeta, settings, workspaceSession, sshTargets, automations, bots … | `ade/orca/src/shared/orca-profiles/profile-state-storage-paths.ts:3-14` |
| `orca-data.json` | 레거시 JSON. 이제는 import, export, 복구용 | `ade/orca/src/shared/orca-profiles/profile-state-storage-paths.ts:9-11`, 에이전트 보고 `persistence/profile-state/legacy-json/README.md:3-5` |
| `agent-session-journal.db` 등 | Chat UI 모드의 구조화 세션 저널 | 에이전트 보고 `ade/orca/src/main/native-chat/agent-session-journal/database/journal-host-database.ts:17,24` |
| `userData/terminal-history/<sessionId>/` | 터미널 체크포인트, 출력 로그, 스크롤백(cold restore용) | 에이전트 보고 `ade/orca/src/main/daemon/history/storage/terminal-history-session-files.ts:9-14` |
| `orca-runtime.json` | CLI가 찾을 런타임 메타데이터와 토큰 | `ade/orca/src/shared/remote-runtime/bootstrap/runtime-bootstrap.ts:42` |
| `orca-e2ee-keypair.json` | 호스트 E2EE 키쌍 | 에이전트 보고 `ade/orca/src/shared/remote-runtime/host-store/runtime-e2ee-keypair-file.ts:5` |

- **엔진**: better-sqlite3가 아니라 Node 내장 `node:sqlite`의 `DatabaseSync`다. `process.getBuiltinModule('node:sqlite')`로 lazy 로드한다 (`ade/orca/src/main/sqlite/sync-database.ts:35-44`).
- **스키마**: 도메인마다 JSON payload 한 행을 둔다. 관계형 테이블보다 문서 저장소에 가깝다.
  - `PROFILE_STATE_DATABASE_SCHEMA_VERSION = 3`
  - `profile_state_documents(domain PK, payload TEXT, domain_version, revision, updated_at, content_hash)` (`ade/orca/src/main/persistence/profile-state/database/profile-state-database-schema.ts:8-23`)
  - 쓰기는 워커 스레드가 1초 debounce로 처리한다 (에이전트 보고 기준 `write-scheduling.ts:91`).
- **세션 복원은 3단**이다.
  1. **Warm reattach**: 데몬이 살아 있으면 renderer가 `sessionId`로 `attachOnly` 재접속한다. 에이전트 프로세스는 재시작 없이 계속 돈다 (§4.3의 detached 데몬).
  2. **Cold restore**: 데몬이 죽었으면 `terminal-history`에서 스크롤백을 재생한다.
  3. **에이전트 resume**: `sleepingAgentSessionsByPaneKey`에 저장된 provider 세션 id로 에이전트별 resume 명령을 다시 만든다 (`ade/orca/src/shared/agent-launch/startup/agent-resume-argv.ts:39-63`).
     - `claude --resume <id>`, `codex resume <id>`, `gemini --resume <id>`, `opencode --session <id>`, `cursor-agent --resume <id>` 등
     - 이 레코드가 실제 복원 경로에서 소비되는 흐름은 추정이다.

---

## 10. 확장: MCP, 스킬, 플러그인

### 10.1 MCP
- **Orca 자체 기능을 MCP 도구로 노출하지는 않는다.** 등록된 MCP 도구 핸들러는 없다. 유일한 자체 서버는 "an MCP server named orca that offers no tools"다 (`ade/orca/src/main/mcp-servers/agent-files/mcp-no-tools-server.ts:11-12`).
- 대신 Orca는 **사용자 MCP 서버의 중앙 관리자이자 중계기**다.
  - 지원 에이전트: claude, codex, opencode, copilot, pi, amp, grok, cursor, droid, antigravity (`ade/orca/src/shared/mcp-servers/mcp-servers.ts:55-66`).
  - Claude에는 `--mcp-config` 플래그로 주입한다 (`ade/orca/src/main/claude/cli-capabilities/claude-cli-flag-support.ts:25`, `ade/orca/src/main/claude/structured/launch/claude-structured-launch-flags.ts:131-139`).
  - 비밀이 필요한 서버는 "Orca's relay address plus a token"으로 바뀐다. 그래서 저장된 값이 CLI argv, env, config에 노출되지 않는다 (`ade/orca/src/main/mcp-servers/session-mcp-tools.ts:2-4`).
  - 자기 설정 파일만 읽는 에이전트에는 `orca mcp connect <id>` stdio 브리지 항목을 써 넣는다. 이것이 `src/cli/index.ts`의 `mcp stdio-bridge` 분기다 (`ade/orca/src/cli/index.ts:15-18`).
  - 각 에이전트 설정에 이미 있는 MCP 서버를 Orca로 import할 수 있다. 하나의 서버 프로세스를 여러 에이전트가 Streamable HTTP로 공유할 수도 있다 (에이전트 보고 기준 `ade/orca/src/main/mcp-servers/shared-process/shared-mcp-session.ts:1-6`).
- `src/main/mcp-skills`는 MCP skills 확장(`io.modelcontextprotocol/skills`)의 클라이언트다 (에이전트 보고 기준).

### 10.2 스킬
- 저장소의 `skills/` 아래 SKILL.md를 에이전트 스킬 폴더에 설치한다.
  - 공용 폴더 `<scope>/.agents/skills` (`ade/orca/src/main/skills/bundled-skill-install/bundled-skill-targets.ts:78`)
  - 에이전트별 폴더. 예: `.claude/skills`
- SKILL.md는 짧은 "discovery stub"이다. 본문은 에이전트가 `orca skills get <name>`을 실행해 CLI에 컴파일된 가이드로 받는다 (`ade/orca/src/cli/skills/bundled-skill-guides.ts`, 5,458줄).
- 결과적으로 **Orca가 에이전트에 기능을 제공하는 주 경로는 MCP가 아니라 "CLI + 스킬"**이다.

### 10.3 플러그인
- 매니페스트는 플러그인 루트의 `orca-plugin.json`이고 v1과 v2가 있다 (`ade/orca/src/shared/plugins/manifest/plugin-manifest.ts:45`).
- 실행 등급은 `data`, `declarative`, `sandboxed-ui`, `trusted-worker`다 (에이전트 보고 기준 `:163-176`).
- worker 코드는 fork된 Node 자식 프로세스에서 실행된다 (`ade/orca/src/main/plugins/workers/parent-process/plugin-host-process.ts:62`).
- UI 패널은 파티션이 분리된 `<webview>` 게스트(`orca-plugin-frame://`)에서 엄격한 CSP와 함께 실행된다.
- 기여점(contribution point)에 `mcpServers`가 있어 플러그인이 MCP 서버를 등록할 수 있다 (에이전트 보고 기준 `ade/orca/src/shared/plugins/contributions/plugin-contribution-points.ts:65-81`).

---

## 11. 보안 관점

### 11.1 Electron 창 설정
| 대상 | 설정 | 근거 |
|---|---|---|
| 메인 창 | `sandbox: true`, `webviewTag: true`. contextIsolation, nodeIntegration, webSecurity는 명시하지 않아 Electron 기본값(true/false/true)을 따름 | `ade/orca/src/main/window/createMainWindow.ts:144-157` |
| 팝아웃·컴패니언 창 | `sandbox: true`, 컴패니언은 `webviewTag: false`, 별도 partition | 에이전트 보고 `ade/orca/src/main/window/app-window-factory.ts:150-171` |
| 브라우저 `<webview>` 게스트 | `will-attach-webview`에서 강제: renderer가 지정한 preload 삭제 후 고정 preload 지정, `nodeIntegration=false`, `webSecurity=true`, `allowRunningInsecureContent=false`, `contextIsolation=true`, `sandbox=true` | `ade/orca/src/main/window/security/main-window-webview-security.ts:207-226` |
| 플러그인 프레임 | allowlist 방식으로 webPreferences를 지우고 sandbox, contextIsolation, `webviewTag:false`, `disablePopups` 고정 | 에이전트 보고 `main-window-webview-security.ts:308-337` |
| 내비게이션 | `setWindowOpenHandler`는 항상 deny하고 외부 URL은 `shell.openExternal`로 엶. `will-navigate`는 자기 문서 reload만 허용 | `ade/orca/src/main/window/security/privileged-window-navigation.ts:17-24` |
| 권한 요청 | 메인 세션은 `media`, `fullscreen`, `pointerLock`만 허용하고 플러그인 프레임 요청은 거부 | `ade/orca/src/main/window/attach-main-window-services.ts:210-226` |

### 11.2 약점·주의점
1. **CSP가 사실상 없다.** 앱 renderer의 CSP는 `img-src`만 지정한다 (`ade/orca/src/renderer/index.html:5-8`). `script-src`와 `default-src`가 없어서, XSS가 생기면 `window.api` 전체(PTY spawn, fs)에 접근할 수 있다. 플러그인 프레임과 문서 미리보기에는 엄격한 CSP 헤더가 있다.
2. **IPC 발신자 검증이 일부 채널에만 있다.** `isFullTrustRendererSender` 검사는 browser와 runtime 계열에 집중되어 있다. `pty:spawn`이나 `fs:*` 같은 고권한 채널은 "main preload를 받는 창은 앱 창뿐"이라는 전제에 기대고 있다. 컴패니언 창도 같은 preload를 받는다 (추정 위험).
3. **Electron Fuses를 쓰지 않는다.** `@electron/fuses` 설정이 없다. 데몬이 `ELECTRON_RUN_AS_NODE`를 쓰므로 (`ade/orca/src/main/daemon/launch/daemon-launched-child-spawn.ts:168`) RunAsNode fuse를 끌 수도 없다.
4. **Windows ASAR 무결성 비활성화.** `...(isWindowsBuild ? { disableAsarIntegrity: true } : {})`이고, SignPath 쿼터 때문에 "Temporary"라고 적혀 있다 (`ade/orca/config/electron-builder.config.cjs:350-354`).
5. **에이전트 설정 파일을 직접 수정한다.** Orca가 사용자의 `~/.claude/settings.json` 같은 전역 설정에 hook을 써 넣는다 (`ade/orca/src/main/claude/hook-service.ts:235`). 언인스톨 preflight(`runAgentHooksUninstallPreflight`, `ade/orca/src/main/index.ts:186`)가 따로 있다는 것은 이 변경이 Orca 밖에도 영향을 남긴다는 뜻이다.
6. **에이전트 권한 격리가 없다.** worktree 분리만 있고 샌드박스는 없다(§5.4). 에이전트는 사용자 셸 권한으로 실행된다.

### 11.3 비밀 관리
- **추상화**: `SecretStore`가 Electron `safeStorage`를 감싼다 (에이전트 보고 기준 `ade/orca/src/main/host/electron-secret-store.ts:5-16`).
  - 보호 수준은 `'os' | 'obfuscated' | 'unavailable'` 세 가지다 (`:34-35`).
  - 키체인을 쓸 수 없으면 실패하지 않고 "secrets are stored unencrypted"라는 gap을 보고한다 (`:48`, `:57`).
  - Linux `basic_text`는 `obfuscated`로 분류한다 (`:72-73`).
- **API 키 파일**(DeepSeek, MiniMax 등): safeStorage로 암호화한 뒤 base64로 저장한다. 파일 권한은 `0o600`이다 (`ade/orca/src/shared/secure-storage/secure-file.ts:181-183`).
- **GitHub 토큰은 저장하지 않는다.** 매번 `gh auth token`으로 꺼내 자식 환경변수에만 넣고 5분 캐시한다 (§7.1).
- **macOS keychain, Windows DPAPI, Linux Secret Service 모듈**: 주로 *다른 앱*의 자격증명을 읽는 데 쓴다. 예: Claude/Cursor 계정, 브라우저 쿠키 import (에이전트 보고 기준).
- **로컬 RPC 보호**:
  - CLI 토큰은 24바이트 난수다.
  - 소켓 권한은 0600이다.
  - hook 서버는 127.0.0.1 + UUID 토큰이다.
  - Rust PTY 호스트는 peer UID를 검증한다.
- **업데이트**:
  - electron-updater generic feed `https://github.com/stablyai/orca/releases/latest/download`를 쓴다 (`ade/orca/src/main/updater/lifecycle/updater-setup.ts:229-232`).
  - 주석은 서명 검증을 끄지 말라고 경고한다: "never re-add a verifyUpdateCodeSignature override".
  - macOS는 hardened runtime과 notarize를 쓴다 (에이전트 보고 기준 `electron-builder.config.cjs:956-958`).

---

## 12. 특징 · 장단점

### 12.1 특징
- **"에이전트를 만들지 않고 에이전트를 운영한다."**
  - LLM 호출 루프가 없다. 47종 TUI 에이전트 카탈로그와 에이전트별 hook 어댑터(30여 개 `src/main/<agent>/` 디렉토리)로 외부 CLI를 감싼다.
  - Chat UI 모드에서도 Claude Agent SDK에 사용자의 `claude` 바이너리 경로를 넘긴다.
- **터미널 영속성에 대한 투자가 크다.** Rust PTY 호스트(FD 보유와 live handover) → detached Node 데몬(headless xterm, 스크롤백) → main으로 이어지는 3단 구조다. 앱 재시작이나 업데이트 중에도 에이전트가 계속 돈다.
- **RPC 표면 하나로 클라이언트 여럿을 지원한다.** `OrcaRuntimeRpcServer`와 zod 스키마 약 1,351개가 desktop renderer, CLI, 모바일, Orca Web, 원격 orcad를 모두 받친다.
- **에이전트가 Orca를 조작한다.** `orca` CLI, 스킬, `ORCA_TERMINAL_HANDLE` 조합으로 코디네이터 에이전트가 워커 에이전트와 worktree를 재귀적으로 생성한다.
- **원격과 모바일이 1급 시민이다.** SSH 호스트에도 같은 런타임(orcad)을 배포한다. 모바일은 E2EE와 클라우드 릴레이로 붙는다.
- **기존 도구를 재사용한다.** git, gh, glab CLI를 exec한다. 사용자의 기존 인증과 설정을 그대로 쓰는 철학이다.

### 12.2 장점
- 사용자가 이미 쓰는 에이전트와 인증을 그대로 쓴다. 벤더 종속이 적다 (MIT, 47종 에이전트).
- PTY 세션이 매우 견고하다: 데몬 분리, cold restore, 에이전트별 resume argv.
- hook 기반 상태 감지가 정확하다. hook이 없는 환경에서도 OSC 7501과 타이틀로 보완한다.
- 로컬, SSH, VM, 모바일, Slack 봇까지 같은 모델(worktree + 터미널 + RPC)로 통일했다.
- 코드 품질 장치가 많다: 래칫 린트, 생성 스키마, AGENTS.md 규칙.

### 12.3 단점 / 리스크
- **규모와 복잡도가 극단적이다.** 비테스트 코드만 약 4.85M LOC, 3.7만 파일이다. 기능 대부분이 Orca Cloud 계정, 릴레이, 커넥터와 얽혀 있어 오픈소스만으로 모든 기능을 자체 호스팅하기 어렵다. 운영 인프라 설정은 비공개 저장소에 있다 (`ade/orca/cloud/README.md:66-69`, 에이전트 보고).
- **에이전트 격리가 얕다.** worktree와 env뿐이고, 포트 충돌, 공유 자원, 권한은 사용자 책임이다.
- **셸 타이핑 방식이 취약하다.** 셸 준비 감지, bracketed paste, Windows 인자 전달처럼 타이밍과 이스케이프 문제에 대응하는 코드가 많다. 소스 주석에 이슈 번호가 다수 남아 있다.
- **Electron 보안 하드닝이 불균형하다.** 게스트와 플러그인은 매우 엄격하다. 반면 앱 renderer는 CSP가 없고, IPC 발신자 검증이 선택적이며, fuses가 없고, Windows ASAR 무결성이 꺼져 있다.
- **사용자 전역 설정을 침범한다.** 에이전트 설정 파일에 hook을 설치하고, 에이전트 스킬 폴더에 SKILL.md를 설치한다.
- 상태 DB가 도메인 단위 JSON blob이라 질의와 마이그레이션이 애플리케이션 로직에 의존한다.

---

## 부록: 요약 표

| 항목 | 값 |
|---|---|
| 분류 | ADE 데스크톱 앱(Electron). 병렬 CLI 에이전트 오케스트레이터 + 터미널/worktree 관리자 |
| 주 언어 | TypeScript/TSX (+ Rust PTY 호스트, Swift/Kotlin 네이티브, React Native 모바일) |
| 규모 | 비테스트 약 37.5k 파일, 약 4.85M LOC (main 1.93M, renderer 1.69M, shared 0.47M, mobile 0.45M) |
| 자체 LLM 루프 vs 외부 CLI | 외부 CLI 에이전트 구동(47종). PTY 셸에 명령을 타이핑하는 방식. Chat 모드는 Claude Agent SDK와 ACP로 사용자 CLI를 구동 |
| 격리 방식 | 워크스페이스마다 git worktree + 브랜치(`~/orca/workspaces/<repo>/<name>`, `<user>/<name>`) + ORCA_* env. 샌드박스와 포트 할당 없음. 선택적으로 SSH 호스트나 VM |
| 세션 저장 | 프로필별 `profile-state.db`(node:sqlite, 도메인 JSON 문서), detached PTY 데몬 + terminal-history, 에이전트 resume id, Chat 세션 SQLite 저널 |
| MCP 지원 | 사용자 MCP 서버 관리·중계(10개 에이전트에 주입, 비밀은 relay 토큰화). Orca 자체 도구는 MCP가 아니라 CLI + 스킬로 제공 |
| 클라이언트 종류 | Electron 데스크톱(mac/win/linux), `orca` CLI, 모바일(iOS/Android, Expo), Orca Web(브라우저), Slack/Linear/GitHub 등 봇, 원격 orcad |
| 라이선스 | MIT (Lovecast Inc. d/b/a Stably AI) |
