# OpenClaw (openclaw/openclaw) 코드 레벨 분석

- 출처: https://github.com/openclaw/openclaw (로컬 blobless 클론 `ade/openclaw`, 브랜치 `main`)
- 분석 기준 커밋: `b904633816ddf58fe76b760f617ebfabf6a202ce` (2026-12-14, "fix: keep the cleanup path type local to pass dependency checks (#222360)")
- 분석 범위: 워킹 트리만 봤다. `git log -p`나 과거 커밋 checkout은 하지 않았다.
- 표기 규칙: 코드 인용은 `ade/openclaw/<경로>:<라인>` 형식이다. 코드에서 직접 확인하지 못했거나 코드로부터 미루어 판단한 내용에는 **(추정)** 을 붙였다.
- 관련 문서: [[nanobot]] · [[hermes-agent]] · [[openbot]] · [[herdr]]

---

## 1. 개요

### 1.1 목적

package.json의 설명은 "Multi-channel AI gateway with extensible messaging integrations"이다 (`ade/openclaw/package.json:24`). OpenClaw는 사용자 소유 머신에서 **상주 프로세스 하나(Gateway)** 로 돈다. 이 Gateway가 다음을 모두 맡는다.

- 메신저 채널 연결: Telegram, WhatsApp, Slack, Discord, Signal, iMessage 등 25개 채널 플러그인
- 에이전트 세션과 LLM 호출, 도구 실행
- 승인 흐름(approval)
- 클라이언트 접속 처리: Control UI(웹), CLI/TUI, macOS·iOS·Android·Linux/Windows 네이티브 앱

즉 "내 채팅 앱 안에 사는 개인 비서"이자 **에이전트 게이트웨이**다.

핵심 루프는 두 겹이다.
1. 자체 TypeScript LLM·도구 루프(`packages/agent-core`). Pi(pi-mono)에서 일부를 차용했다.
2. 플러그인으로 붙이는 외부 에이전트 하네스: Codex app-server, Claude Code CLI, ACP 에이전트 등. 자세한 내용은 §5.5.

### 1.2 라이선스 / 언어 / 버전

| 항목 | 값 | 근거 |
|---|---|---|
| 패키지 / 버전 | `openclaw` 2026.12.10 (CalVer) | `ade/openclaw/package.json:2-3` |
| 라이선스 | MIT (Copyright 2026 OpenClaw Foundation) | `ade/openclaw/package.json:30`, `ade/openclaw/LICENSE:1-3` |
| 런타임 | Node `>=24.16.0 <25 \|\| >=26.1.0`. 내장 `node:sqlite` 사용 | `ade/openclaw/package.json:2625-2627`, `ade/openclaw/node-sqlite.mjs:21` |
| 패키지 매니저 | pnpm 12 workspace | `ade/openclaw/package.json:2628`, `ade/openclaw/pnpm-workspace.yaml:1-7` |
| 주 언어 | TypeScript(ESM). UI는 TSX(Solid 2) | `ade/openclaw/ui/package.json:56` |
| 네이티브 | Swift(macOS/iOS/watchOS), Kotlin(Android), Rust(Tauri 데스크톱, iroh 터널, 노드 호스트) | `ade/openclaw/apps/macos/Package.swift:7-15`, `ade/openclaw/crates/*/Cargo.toml` |
| 차용 코드 | Pi / pi-mono (Mario Zechner, MIT)에서 일부 차용. `@earendil-works/pi-tui`에 의존 | `ade/openclaw/THIRD_PARTY_NOTICES.md:111-119` |

### 1.3 규모 (테스트 제외, `git ls-files` + `wc -l` 실측)

| 영역 | 파일 수 | LOC | 측정 기준 |
|---|---|---|---|
| TS/TSX 전체(비테스트) | 28,163 | 5,351,461 | `.test.`, `.spec.`, `.e2e.`, `/test/`, `test-support`, `test-helpers`, `.d.ts` 제외 |
| └ 제품 코드만 (src+extensions+packages+ui) | 25,672 | 4,647,221 | 위 기준에 더해 `test-utils`, `harness`, `.suite.`, `fixture`, `mocks`, `generated` 제외 |
| 　└ `src/` (코어) | 14,917 | 2,779,920 | |
| 　　└ `src/gateway` | 2,419 | 528,939 | |
| 　　└ `src/agents` | 2,508 | 508,349 | |
| 　　└ `src/infra` | 1,792 | 326,931 | |
| 　　└ `src/config` | 1,293 | 221,024 | |
| 　　└ `src/plugins` | 914 | 156,657 | |
| 　　└ `src/auto-reply` | 528 | 98,316 | |
| 　└ `extensions/` (189개 플러그인 디렉토리) | 6,318 | 1,088,067 | |
| 　└ `packages/` (25개 내부 패키지) | 963 | 127,121 | |
| 　└ `ui/` (Control UI) | 3,474 | 652,113 | |
| Swift (Tests, ThirdParty 제외) | 1,255 | 336,462 | `apps/macos`, `apps/ios`, `apps/shared`, `apps/swabble` |
| Kotlin (비테스트) | 325 | 약 126k | `apps/android` |
| Rust | 87 | 63,814 | `crates/`, `apps/linux/src-tauri` |
| (참고) TS 테스트 파일 | 23,929 | — | `.test.`/`.spec.`/`.e2e.` |

`git ls-files` 전체는 69,435개다. 제품 코드만 450만 줄이 넘는 **초대형 모노레포**이며, 이번 분석은 핵심 경로만 깊게 읽었다.

### 1.4 엔트리포인트

```
openclaw (bin)                                  ade/openclaw/package.json:36-37
 └ openclaw.mjs  ── tryImport("./dist/entry.js")  ade/openclaw/openclaw.mjs:736
    └ src/entry.ts: runMainOrRootHelp()            ade/openclaw/src/entry.ts:352
       └ import("./cli/run-main.js").runCli()     (commander 기반 CLI, src/cli/** 662개 파일)
          └ `openclaw gateway` → gateway-cli/run.ts → startGatewayServer(port, …)
                                                   ade/openclaw/src/cli/gateway-cli/run.ts:762
             └ startGatewayServer(port = 18789)    ade/openclaw/src/gateway/server.ts:66-67
                └ startGatewayServerLive → lock 획득, SQLite 초기화   ade/openclaw/src/gateway/server.ts:73
                   └ startGatewayServerCore        ade/openclaw/src/gateway/server-start.ts:21
                      ├ createGatewayKernel(...)    ade/openclaw/src/gateway/server-start.ts:46
                      └ createGatewayHttpTransport  ade/openclaw/src/gateway/server-start.ts:66
                         └ new WebSocketServer({noServer:true,...})
                                                   ade/openclaw/src/gateway/server-runtime-state.ts:309
```

그 밖의 엔트리:
- `openclaw acp`: Gateway를 ACP 에이전트로 노출하는 stdio 서버 (`ade/openclaw/src/acp/server.ts:1-12`)
- `openclaw mcp ...`: 아래 두 서버 (`ade/openclaw/src/cli/program/core-command-descriptors.ts:69`)
  - 채널 브리지 MCP 서버 (`ade/openclaw/src/mcp/channel-server.ts:40`)
  - 도구 stdio MCP 서버 (`ade/openclaw/src/mcp/tools-stdio-server.ts:21`)
- 노드 호스트(원격 실행 단말): `src/node-host/**`
- 네이티브 앱: `apps/*`

### 1.5 모노레포 패키지 구성

`pnpm-workspace.yaml`에 등록된 패키지는 `.`(루트 `openclaw`), `ui`, `packages/*`, `extensions/*`, `examples/*`, `tools/solid-lint`이다 (`ade/openclaw/pnpm-workspace.yaml:1-7`).

| 그룹 | 내용 |
|---|---|
| 루트 `openclaw` (`src/`) | Gateway, 에이전트 런타임, 채널 코어, 플러그인 로더, 설정, 상태 DB, CLI |
| `packages/*` (25) | 재사용 코어. 핵심 네 개는 다음과 같다. `agent-core`: LLM·도구 루프. `ai`: 프로바이더 어댑터와 스트리밍. `llm-core`: 메시지·모델 타입. `gateway-protocol`: WS 프로토콜 TypeBox 스키마. 나머지는 `gateway-client`, `acp-core`, `plugin-sdk`, `sdk`, `memory-host-sdk`, `tool-call-repair`, `net-policy`, `terminal-core`, `worker-runtime`, `model-catalog-core`, `media-*`, `markdown-core` 등 |
| `extensions/*` (189) | 번들 플러그인. manifest 186개의 카테고리를 세면 models 68, channels 25, voice 16, web 10, infrastructure 10, developer-tools 10, agent-runtimes 5, memory 6 등이다 (`extensions/*/openclaw.plugin.json` 집계) |
| `ui` | Control UI (Solid 2 + Vite) |
| `apps/*` | `macos`, `ios`(+Watch/위젯/공유 확장), `android`(+wear), `linux`(Tauri v2, Windows 겸용), `shared/OpenClawKit`, `swabble`(macOS 웨이크워드 데몬), `macos-mlx-tts` |
| `crates/*` | `openclaw-gateway-client`, `openclaw-node-host`, `openclaw-iroh-node`, `openclaw-iroh-ffi` (Rust) |
| `skills/` | 번들 스킬 52개 (`SKILL.md`) |

---

## 2. 아키텍처 한 장 그림

```
 ┌───────────────────────────── 외부 메신저 / 사용자 단말 ─────────────────────────────┐
 │ Telegram(grammY) WhatsApp(Baileys) Slack(Bolt) Discord Signal(signal-cli) iMessage(imsg)│
 │ Matrix Teams LINE IRC Nostr Feishu Zalo … (channels 플러그인 25)                       │
 └──────────────┬──────────────────────────────────────────────────────────────────────┘
                │ 각 채널 SDK의 polling/webhook/socket (플러그인 내부)
 ╔══════════════▼═══════════════════════ GATEWAY (Node 24 단일 상주 프로세스) ═══════════╗
 ║  [Channel 계층]  extensions/<channel>  ── ChannelPlugin 어댑터 (config/security/       ║
 ║                   gateway.startAccount/outbound/pairing/…)                             ║
 ║        │ inbound 정규화(MsgContext) + 라우팅(resolveAgentRoute → sessionKey)           ║
 ║        ▼                                                                               ║
 ║  [Channel Turn / Auto-reply]  src/channels/turn/*  →  src/auto-reply/reply/*           ║
 ║        (durable ingress, 큐/steer, 명령 처리, 응답 디스패처, 전달 정산)                ║
 ║        ▼                                                                               ║
 ║  [Agent Runtime]  src/agents/embedded-agent-runner/*                                   ║
 ║        모델 fallback / 재시도 루프 → 하네스 선택 ─┬─ builtin "openclaw" 하네스          ║
 ║                                                  │     └ packages/agent-core 루프       ║
 ║                                                  │        └ packages/ai (provider SDK)  ║──▶ LLM API
 ║                                                  ├─ codex app-server (stdio JSON-RPC)   ║──▶ codex CLI
 ║                                                  ├─ ACP 에이전트 (acpx: opencode, pi…)  ║──▶ ACP CLI들
 ║                                                  └─ CLI backend (claude -p stream-json) ║──▶ claude CLI
 ║        도구: exec/process/read/write/edit/apply_patch/browser/web/memory/sessions/...   ║
 ║        실행 위치: host(gateway) │ sandbox(docker/podman/ssh/openshell/crabbox) │ node   ║
 ║                                                                                        ║
 ║  [Plugin Host] src/plugins (jiti 로더) ── providers/channels/tools/hooks/harness/...  ║
 ║  [State]  ~/.openclaw/state/openclaw.sqlite + agents/<id>/agent/openclaw-agent.sqlite  ║
 ║  [Control plane] HTTP + WebSocket :18789 (기본 127.0.0.1)  ── 프로토콜 v4 req/res/event ║
 ╚═════════════▲════════════════════▲══════════════════════▲═════════════════════════════╝
               │ WS (operator)      │ WS (role: node)      │ stdio (ACP / MCP)
   ┌───────────┴──────┐  ┌──────────┴──────────────┐  ┌────┴───────────────────────┐
   │ Control UI (Solid)│  │ macOS 앱(Swift): 메뉴바, │  │ IDE(ACP 클라이언트),         │
   │ CLI / TUI         │  │ Gateway 프로세스 관리,   │  │ Claude Code 등 MCP 클라이언트│
   │ Linux/Win(Tauri)  │  │ Node 모드(canvas/camera/ │  └────────────────────────────┘
   └───────────────────┘  │ screen/system.run)       │
                          │ iOS/Android(node), 헤드리스│
                          │ node-host(src/node-host)  │
                          └──────────────────────────┘
```

**경계 요약**
- **Gateway**는 `src/gateway`가 맡는다. HTTP/WS 서버, 인증·페어링, RPC 메서드(약 540개), 이벤트 브로드캐스트, 채널 수명주기를 다룬다.
- **Agent runtime**은 `src/agents`, `src/auto-reply`, `packages/agent-core`, `packages/ai`이다.
- **Channels**는 `src/channels`(코어 계약)와 `extensions/<channel>`(전송 구현)로 나뉜다.
- **Native apps**는 `apps/*`이다. 같은 WS 프로토콜로 operator 또는 node 역할로 붙는다.

Swift와 Kotlin 프로토콜 모델은 TypeBox 스키마에서 코드 생성한다 (`ade/openclaw/scripts/protocol-gen-swift.ts:18`, `ade/openclaw/package.json:2139-2141`).

---

## 3. 디렉토리 / 패키지 표

### 3.1 루트

| 경로 | 역할 |
|---|---|
| `openclaw.mjs`, `*.mjs` (루트) | 배포용 런처. Node 버전과 SQLite 능력을 검사하고 compile cache, 재기동(respawn) 처리를 한 뒤 `dist/entry.js`로 넘긴다 |
| `src/` | 코어 (아래 3.2) |
| `packages/` | 재사용 내부 패키지 (아래 3.3) |
| `extensions/` | 번들 플러그인 189개. 채널, 모델 프로바이더, 하네스, 샌드박스, 메모리, 음성, 웹검색 등 |
| `ui/` | Control UI (Solid + Vite, 3,474 파일) |
| `apps/` | macos / ios / android / linux(Tauri) / shared(OpenClawKit) / swabble |
| `crates/` | Rust: Gateway 클라이언트, 노드 호스트, iroh(P2P QUIC) 터널 바인딩 |
| `skills/` | 번들 스킬 52개 (예: `coding-agent`, `github`, `tmux`, `obsidian`) |
| `docs/` | Mintlify 문서. `concepts/architecture.md`, `gateway/protocol` 등 |
| `scripts/`, `test/`, `qa/` | 빌드·벤치·프로토콜 생성 스크립트, 통합 테스트, QA 시나리오 |
| `Dockerfile`, `docker-compose.yml`, `fly.toml`, `render.yaml`, `deploy/` | 컨테이너와 PaaS 배포 |

### 3.2 `src/` 주요 하위 디렉토리 (괄호는 비테스트 파일 수)

| 디렉토리 | 역할 |
|---|---|
| `gateway/` (2,419) | WS/HTTP 서버, 인증(`auth*.ts`), 페어링, 코어 RPC 디스크립터·핸들러(`methods/`, `server-methods/`), 채널 매니저(`server-channels.ts`), exec 승인 매니저, Control UI 서빙, cron 스트림, GitHub publication |
| `agents/` (2,508) | 에이전트 런타임 전반. 다음을 포함한다: embedded runner(`embedded-agent-runner/`), 하네스(`harness/`), 세션 SDK(`sessions/`), 도구(`tools/`, `bash-tools.*`, `apply-patch*`), 샌드박스(`sandbox/`), MCP 클라이언트(`mcp-*`), 시스템 프롬프트(`system-prompt*`), 서브에이전트, auth profile |
| `auto-reply/` (528) | 채널 메시지에서 응답이 나오기까지의 파이프라인. `dispatch.ts`, `reply/dispatch-from-config*.ts`, `reply/get-reply*.ts`, `reply/agent-runner*.ts` |
| `channels/` (285) | 채널 플러그인 계약(`plugins/types.*.ts`), 채널 턴 라이프사이클(`turn/`), durable ingress(`message/ingress-*`) |
| `plugins/` (914), `plugin-sdk/` (481) | 플러그인 discovery, manifest, 로더(jiti), 레지스트리, 훅 타입. 플러그인용 공개 SDK 서브패스 `openclaw/plugin-sdk/*` |
| `config/` (1,293) | `openclaw.json` 스키마, 검증, 마이그레이션, 세션 스토어 접근자 |
| `state/` (476) | SQLite(+Postgres) 스키마와 워커. `openclaw-state-schema.sql`, `openclaw-agent-schema.sql` |
| `infra/` (1,792) | 공용 인프라. exec 승인 정책, 디바이스 아이덴티티(ed25519), 업데이트, 프로세스, 네트워크 |
| `routing/` | 채널, 계정, 피어를 agentId와 sessionKey로 바꾸는 라우팅 (`resolve-route.ts`, `session-key.ts`) |
| `secrets/` (121) | SecretRef 해석(env/file/exec/store), 시크릿 스토어, 감사 |
| `security/` (46) | `openclaw security audit`, 위험 설정 플래그, 외부 콘텐츠 래핑 |
| `pairing/` | DM 페어링 코드와 셋업 코드 |
| `skills/` (139) | 스킬 discovery, 로딩, 우선순위, 프롬프트 카탈로그 |
| `mcp/` | OpenClaw를 MCP **서버**로 노출 (채널 브리지, 도구 서버) |
| `acp/` (90) | OpenClaw를 ACP **에이전트 서버**로 노출 (`server.ts`, `translator*.ts`) |
| `node-host/` (114) | 원격 노드(헤드리스 단말)에서 `system.run` 등 명령 실행 |
| `cron/` (331), `hooks/`, `flows/`, `boards/`, `decisions/` | 자동화(스케줄·이벤트), 내부 훅, 대시보드 위젯 등 |
| `context-engine/`, `memory/`, `memory-host-sdk/` | 컨텍스트 조립과 컴팩션 플러그인 접점, 메모리 호스트 |
| `cli/` (575), `commands/` (719), `tui/`, `wizard/`, `daemon/` | CLI 명령, TUI(pi-tui), 온보딩 마법사, launchd/systemd 서비스 설치 |
| `llm/`, `provider-runtime/`, `model-catalog/` | 모델 런타임 바인딩, 프로바이더 런타임, 모델 카탈로그 |
| `media*/`, `tts/`, `talk/`, `realtime-transcription/` | 미디어 이해·생성, 음성(Talk) |
| `worker/` (77) | 워커 환경(원격 배치)에서 에이전트 실행 **(추정)** |

### 3.3 `packages/` 핵심

| 패키지 | 역할 | 근거 |
|---|---|---|
| `@openclaw/agent-core` | `Agent` 클래스와 `runAgentLoop`. 스트리밍 응답, 도구 호출 실행(병렬/순차), steering, 반복 가드 | `ade/openclaw/packages/agent-core/src/agent-loop.ts:84`, `ade/openclaw/packages/agent-core/src/agent.ts:109` |
| `@openclaw/ai` | "Reusable model provider adapters and streaming runtime". API별 provider 레지스트리 | `ade/openclaw/packages/ai/package.json` description, `ade/openclaw/packages/ai/src/api-registry.ts:41` |
| `@openclaw/llm-core` | `Model`, `Context`, `AssistantMessageEvent`, `StreamFunction` 타입 | `ade/openclaw/packages/llm-core/src/types.ts:16-28`, `ade/openclaw/packages/llm-core/src/types.ts:461-477` |
| `@openclaw/gateway-protocol` | WS 프로토콜 v4 TypeBox 스키마와 검증기 | `ade/openclaw/packages/gateway-protocol/src/version.ts:1-4` |
| `@openclaw/gateway-client` | "Reference WebSocket client for the OpenClaw Gateway protocol" | `ade/openclaw/packages/gateway-client/package.json` |
| `@openclaw/acp-core` | ACP 세션 스토어와 타입 | `ade/openclaw/src/acp/server.ts:13-14` |

---

## 4. 핵심 실행 흐름: 채널 메시지에서 응답까지

Telegram DM 한 통이 들어와 답장이 나가기까지를 따라간다. 이 코드베이스는 단계마다 "admission / authority / lease"를 검사하는 래퍼가 겹겹이 있다. 아래 체인은 그 래퍼를 걷어내고 **실질 호출 경로만** 남긴 것이다.

### 4.1 호출 체인 (ASCII)

```
[0] Gateway 기동 시 채널 계정 시작
    server-channels.ts: plugin.gateway.startAccount(...)        ade/openclaw/src/gateway/server-channels.ts:371,719
      └ telegram channel.ts: gateway.startAccount               ade/openclaw/extensions/telegram/src/channel.ts:679
          └ grammY bot 생성, 핸들러 등록
             bot.on(["message","edited_message",...], pipeline.handle)
                                                                ade/openclaw/extensions/telegram/src/bot-handlers.inbound-pipeline.ts:522

[1] 수신·인가·라우팅 (채널 플러그인 내부)
    pipeline.handle → handleMessage → authorizeInboundMessage(dmPolicy/allowlist/pairing)
                                                                ade/openclaw/extensions/telegram/src/bot-handlers.inbound-pipeline.ts:157
      └ resolveTelegramConversationRoute → resolveAgentRoute({cfg, channel, accountId, peer…})
                                                                ade/openclaw/extensions/telegram/src/conversation-route.ts:77
          └ (core) resolveAgentRoute → bindings 매칭 → buildAgentSessionKey
                                                                ade/openclaw/src/routing/resolve-route.ts:462-516
      └ dispatchTelegramMessage(...)                            ade/openclaw/extensions/telegram/src/bot-message.ts:215
                                                                ade/openclaw/extensions/telegram/src/bot-message-dispatch.ts:130

[2] 코어 채널 턴 (plugin-sdk → src/channels/turn)
    runChannelInboundEvent({adapter:{ingest, resolveTurn}, …})  ade/openclaw/extensions/telegram/src/bot-message-dispatch-turn.ts:95
      └ plugin-sdk/channel-inbound.ts: runChannelInboundEvent  ade/openclaw/src/plugin-sdk/channel-inbound.ts:269
         └ runChannelTurn: ingest → classify → preflight → resolveTurn → dispatch
                                                                ade/openclaw/src/channels/turn/run-channel-turn.ts:142-281
            └ dispatchRoutedChannelTurn                         ade/openclaw/src/channels/turn/lifecycle.ts:713
               └ dispatchChannelTurnWithDeliveryOwner           ade/openclaw/src/channels/turn/lifecycle.ts:370
                  ├ recordInboundSession(세션 기록)             ade/openclaw/src/channels/turn/lifecycle.ts:599
                  └ runDispatch → dispatchInboundMessageWithRoutedChannelDispatcher
                                                                ade/openclaw/src/channels/turn/lifecycle.ts:626
                     └ (auto-reply/dispatch.ts) dispatchReplyFromConfig
                                                                ade/openclaw/src/auto-reply/dispatch.ts:242

[3] Auto-reply 파이프라인
    dispatchReplyFromConfig                                     ade/openclaw/src/auto-reply/reply/dispatch-from-config.ts:42
      └ gather → prepareDelivery → prepareOperationContext → prepareOperation
        → chooseDispatchRoute → prepareDispatchExecution → executeDispatch
                                                                ade/openclaw/src/auto-reply/reply/dispatch-from-config.ts:100-139
         └ replyResolver(ctx, opts) = getReplyFromConfig        ade/openclaw/src/auto-reply/reply/dispatch-from-config.execute.ts:168
                                                                ade/openclaw/src/auto-reply/reply/dispatch-from-config.prepare-execution.ts:311-317
            └ getReplyFromConfig → resolveReplyFromConfig       ade/openclaw/src/auto-reply/reply/get-reply.ts:96
               ├ resolveReplyAgentScope (agentId/sessionKey 확정) ade/openclaw/src/auto-reply/reply/get-reply.ts:158
               ├ (슬래시 명령·디렉티브 처리, 세션 준비)
               └ runPreparedReply                               ade/openclaw/src/auto-reply/reply/get-reply.ts:955
                  └ … runReplyAgent (lazy import)               ade/openclaw/src/auto-reply/reply/get-reply-run-admission.ts:474
                     └ runReplyAgent: 세션 컨트롤러 큐 투입, abort 신호 결합
                                                                ade/openclaw/src/auto-reply/reply/agent-runner-run.ts:81-126
                        └ executePreparedReplyAgentRun          ade/openclaw/src/auto-reply/reply/agent-runner-run.ts:562
                           └ executeAgentTurn                   ade/openclaw/src/auto-reply/reply/agent-runner-execution.ts:731
                              └ runAgentFallbackCandidates(모델 fallback 사이클)
                                                                ade/openclaw/src/auto-reply/reply/agent-runner-execution.ts:434
                                 └ runEmbeddedAgentEntry → runEmbeddedFallbackCandidate
                                                                ade/openclaw/src/auto-reply/reply/agent-runner-fallback-candidate.ts:124,403
                                    └ runEmbeddedAgent(params)  ade/openclaw/src/auto-reply/reply/agent-runner-embedded-candidate.ts:380

[4] 에이전트 런타임
    runEmbeddedAgent                                            ade/openclaw/src/agents/embedded-agent-runner/run-orchestrator.ts:110
      ├ runEmbeddedAgentViaCliBackendIfEligible  (Claude CLI 등 구독 인증 경로면 여기서 종료)
      │                                                         ade/openclaw/src/agents/embedded-agent-runner/run-orchestrator.ts:240
      └ runPreparedEmbeddedLoop: while(true){ 재시도 예산, failover, auth 갱신 }
                                                                ade/openclaw/src/agents/embedded-agent-runner/run-loop.ts:74,237
         └ prepareAndDispatchEmbeddedRunAttempt                 ade/openclaw/src/agents/embedded-agent-runner/run-loop.ts:334
            └ runEmbeddedAttemptWithBackend                     ade/openclaw/src/agents/embedded-agent-runner/run/run-attempt-dispatch.ts:765
               └ runAgentHarnessAttempt: 하네스 선택(selectAgentHarnessDecision)
                                                                ade/openclaw/src/agents/harness/selection.ts:222-272
                  └ [builtin openclaw 하네스] runEmbeddedAttempt ade/openclaw/src/agents/harness/builtin-openclaw.ts:94
                     ├ 시스템 프롬프트 조립 buildConfiguredAgentSystemPrompt
                     │                                          ade/openclaw/src/agents/embedded-agent-runner/run/attempt-system-prompt.ts:36
                     ├ createAgentSession(...) → new Agent({streamFn, …})
                     │                                          ade/openclaw/src/agents/embedded-agent-runner/run/attempt-session-prepare.ts:137
                     │                                          ade/openclaw/src/agents/sessions/sdk.ts:104,138
                     └ runEmbeddedAttemptExecutionPhase → activeSession.prompt(prompt)
                                                                ade/openclaw/src/agents/embedded-agent-runner/run/attempt.ts:529
                                                                ade/openclaw/src/agents/embedded-agent-runner/run/attempt-execution-phase.ts:138

[5] LLM·도구 루프 (packages/agent-core)
    Agent.prompt → runAgentLoop(messages, {systemPrompt, messages, tools}, config)
                                                                ade/openclaw/packages/agent-core/src/agent.ts:387
      └ runLoop: while(true){ while(hasMoreToolCalls || pendingMessages) {…} }
                                                                ade/openclaw/packages/agent-core/src/agent-loop.ts:138,195-198
         ├ steering/pending 메시지 주입                         ade/openclaw/packages/agent-core/src/agent-loop.ts:246-264
         ├ streamAgentResponse(context, …, executeToolCalls)    ade/openclaw/packages/agent-core/src/agent-loop.ts:268
         │   └ streamFn = createSessionStreamFn(...)            ade/openclaw/packages/agent-core/src/agent-stream-response.ts:208
         │       └ getApiKeyAndHeaders → llmRuntime.streamSimple(model, context, opts)
         │                                                      ade/openclaw/src/agents/sessions/session-stream.ts:44-82
         │           └ api-registry: model.api별 provider.streamSimple
         │               (anthropic-messages / openai-responses / openai-completions /
         │                google-* / mistral / azure / openai-chatgpt-responses …)
         │                                                      ade/openclaw/packages/ai/src/providers/register-builtins.ts:71-135
         ├ executeToolCalls → guardToolRepeatBatch → (병렬|순차) 그룹 실행
         │                                                      ade/openclaw/packages/agent-core/src/agent-loop.ts:452-516
         │   └ prepareToolCall → validate(스키마) → config.beforeToolCall(block 가능)
         │                                                      ade/openclaw/packages/agent-core/src/agent-loop.ts:806-828
         │   └ tool.execute(toolCallId, args, signal, onUpdate) ade/openclaw/packages/agent-core/src/agent-loop-tool-execution.ts:271
         └ hasMoreToolCalls = continuationRequired || (stop && endTurn===false) || (도구 배치 실행됨 && !terminate)
                                                                ade/openclaw/packages/agent-core/src/agent-loop.ts:325-331

[6] 응답 전달
    agent 이벤트(text_delta, tool 진행, final) → reply dispatcher의 dispatcherOptions.deliver
      → lifecycle.deliverReply                                  ade/openclaw/src/channels/turn/lifecycle.ts:453
        → Telegram delivery.deliverWithProviderMessageSending → deliverReply(turn, payload)
                                                                ade/openclaw/extensions/telegram/src/bot-message-dispatch-turn.ts:129-130
        → (일반 경로) ChannelOutboundAdapter.sendText/sendMedia/sendPayload
                                                                ade/openclaw/src/channels/plugins/outbound.types.ts:208-215
      → 트랜스크립트는 SessionManager.appendMessageAsync로만 기록
                                                                ade/openclaw/src/agents/sessions/session-manager-append.ts:607
```

### 4.2 단계별 요점

1. **수신(Ingress).**
   - 채널 SDK 이벤트는 플러그인 안에서 정규화되어 `MsgContext`(`ctxPayload`)가 된다. 주요 필드는 `Body`, `BodyForAgent`, `CommandBody`, `MessageSid` 등이다.
   - 코어의 durable ingress(`src/channels/message/ingress-*.ts`)는 claim, lease, 재시도 정책으로 재기동 후에도 메시지를 다시 처리한다. 채널 AGENTS.md가 이 계약을 규정한다 (`ade/openclaw/src/channels/AGENTS.md`의 "Durable Ingress").
2. **라우팅.**
   - `resolveAgentRoute`가 `bindings` 설정과 channel, accountId, peer, guild, team, role을 매칭해 `agentId`를 고른다.
   - 이어서 `dmScope`(`main`/`per-peer`/`per-channel-peer`/`per-account-channel-peer`)에 따라 세션 키를 만든다 (`ade/openclaw/src/routing/resolve-route.ts:470-499`, `ade/openclaw/src/routing/session-key.ts:184`).
   - 키 형태는 `agent:<agentId>:<channel>:<accountId>:direct:<peerId>` 등이다 (`ade/openclaw/src/routing/session-key.ts:206-230`).
   - 기본 `dmScope`는 `"main"`이다 (`ade/openclaw/src/routing/resolve-route.ts:470`). 따라서 기본 설정에서는 모든 DM이 에이전트의 메인 세션 하나로 모인다.
3. **채널 턴.** `runChannelTurn`은 `ingest → classify → preflight → resolveTurn → dispatch → onFinalize` 단계를 거치고 단계마다 로그 이벤트를 남긴다. preflight에서 drop/handled 판정이 나면 기록만 하고 종료한다 (`ade/openclaw/src/channels/turn/run-channel-turn.ts:155-205`).
4. **Auto-reply.** 슬래시 명령, 큐잉/steer(실행 중인 런에 메시지 주입), 세션 준비를 처리한 뒤 에이전트 실행으로 넘긴다. 모델 fallback 후보를 차례로 시도한다.
5. **에이전트 런타임.** 다음 세 가지가 겹친다.
   - 재시도·failover 루프 (`run-loop.ts`)
   - 하네스 선택: builtin과 플러그인 하네스 중 고른다
   - attempt: 실제 세션 프롬프트 실행
6. **LLM·도구 루프.** Pi 계열의 전형적 tool-use 루프다. 스트리밍 도중 도구 호출이 확정되면 **스트림 중에 도구 실행을 시작**할 수 있다. `streamAgentResponse`가 `executeToolCalls` 콜백을 받는 구조이고, `streamed.executedIds`로 이미 실행된 호출은 제외한다 (`ade/openclaw/packages/agent-core/src/agent-loop.ts:268-303`).
7. **전달.**
   - "terminal reply"(최종 응답) 판정과 `NO_REPLY` 침묵 토큰 규칙은 `agent-run-terminal-reply.ts`가 소유한다 (`ade/openclaw/src/agents/AGENTS.md`의 "Source Reply Completion").
   - 채널별 청킹, 포맷, 미디어 처리는 `ChannelOutboundAdapter`가 맡는다.

### 4.3 다른 진입점

- **Control UI / 앱 채팅.** WS 요청 `chat.send`가 들어오면 `handleDirectExternalChatSend`가 처리하고 같은 auto-reply·에이전트 경로로 합류한다 (`ade/openclaw/src/gateway/server-methods/core-handlers.ts:36-39`, `ade/openclaw/src/gateway/methods/core-descriptors.ts:318`).
- **`agent` RPC / `openclaw agent` CLI.** `agentCommand`가 처리한다 (`ade/openclaw/src/agents/agent-command.ts:581`, `ade/openclaw/src/gateway/methods/core-descriptors.ts:310`).
- **cron / heartbeat / 훅.** `src/cron`과 `src/gateway/server-cron-*.ts`가 스케줄된 턴을 만든다.

---

## 5. LLM 연동

### 5.1 프로바이더 추상화 (3층)

```
 (1) API 프로토콜 계층: packages/ai  ── ApiRegistry: Map<api, {stream, streamSimple}>
       KnownApi = openai-completions | mistral-conversations | openai-responses |
                  azure-openai-responses | openai-chatgpt-responses | anthropic-messages |
                  bedrock-converse-stream | google-generative-ai | google-interactions | google-vertex
 (2) 프로바이더 플러그인: extensions/<provider>  ── api.registerProvider({...})
       (인증, 모델 카탈로그, baseUrl, thinking 프로파일, 요청 훅)  ※ manifest 기준 models 카테고리 68개
 (3) 런타임: ModelRegistry(auth profile → apiKey/headers) + session streamFn
```

- `KnownApi` 유니온은 `ade/openclaw/packages/llm-core/src/types.ts:16-28`에 있다. `Api = KnownApi | (string & {})`로 열려 있어 플러그인이 새 API를 추가할 수 있다.
- `createApiRegistry().registerApiProvider`는 `model.api`가 일치하는지 검사한 뒤 stream 함수를 감싼다 (`ade/openclaw/packages/ai/src/api-registry.ts:28-79`).
- 내장 등록은 9종이고 모두 lazy import이다 (`ade/openclaw/packages/ai/src/providers/register-builtins.ts:71-135`). `bedrock-converse-stream`은 내장 목록에 없으므로 `amazon-bedrock` 확장이 등록하는 것으로 보인다 **(추정)**.
- 프로바이더 확장은 Anthropic, OpenAI, Google, Bedrock, Azure/Foundry, OpenRouter, Ollama, LM Studio, vLLM, SGLang, llama.cpp, DeepSeek, Qwen, Moonshot/Kimi, Mistral, xAI, Groq, Cerebras, Together, Fireworks, Venice, Perplexity, GitHub Copilot, LiteLLM, Cloudflare AI Gateway, Vercel AI Gateway, MiniMax, Z.ai 등이다. `extensions/` 디렉토리명으로 확인했다. 예: `api.registerProvider` (`ade/openclaw/extensions/anthropic/register.runtime.ts:584`).
- **지원 모델 목록은 코드에 하드코딩하지 않는다.** 플러그인 manifest의 모델 행과 `openclaw/catalog`가 4시간마다 배포하는 카탈로그로 관리한다. 출처는 코드가 아니라 플러그인 AGENTS.md의 Model Listing 규칙이다 (`ade/openclaw/src/plugins/AGENTS.md`). 그래서 특정 모델 ID 목록은 이 문서에서 단정하지 않는다.

### 5.2 스트리밍

- 이벤트 모델은 `AssistantMessageEvent`이다. `start`, `text_*`, `thinking_*`, `toolcall_start/delta/end`, `done(stop|length|toolUse)`, `error(aborted|error)`로 구성된다 (`ade/openclaw/packages/llm-core/src/types.ts:461-477`).
- 세션 `streamFn`은 다음 순서로 동작한다 (`ade/openclaw/src/agents/sessions/session-stream.ts:44-82`).
  1. 매 호출마다 `modelRegistry.getApiKeyAndHeaders(model)`로 auth profile의 키와 헤더를 가져온다.
  2. 재시도와 타임아웃 설정, attribution 헤더를 합친다.
  3. `llmRuntime.streamSimple`을 호출한다.
- OpenAI Responses는 HTTP 외에 **WebSocket 전송**도 구현되어 있다 (`ade/openclaw/packages/ai/src/transports/openai-responses-websocket.ts`).
- 스트림 중 도구 실행과 steering은 §4.2-6에서 다뤘다.
- `before_provider_request`와 `after_provider_response` 플러그인 훅으로 페이로드를 가로챌 수 있다 (`ade/openclaw/src/agents/sessions/sdk.ts:146-172`).

### 5.3 모델 선택, fallback, 인증

- 모델 fallback 사이클은 `runAgentFallbackCandidates`가 돈다. 후보마다 `runEmbeddedFallbackCandidate`를 실행한다 (`ade/openclaw/src/auto-reply/reply/agent-runner-fallback-candidate.ts:54,403`). 범용 `runWithModelFallback`도 있다 (`ade/openclaw/src/agents/model-fallback-runner.ts:103`).
- attempt 루프 안에서는 재시도 예산이 소진되면 `resolveRunFailoverDecision`으로 fallback 여부를 판단한다 (`ade/openclaw/src/agents/embedded-agent-runner/run-loop.ts:253-288`).
- auth profile(API 키, OAuth)은 에이전트 DB의 `auth_profile_store`와 `auth_profile_state` 테이블에 저장한다 (`ade/openclaw/src/state/openclaw-agent-schema.sql:696-707`). 구현은 `src/agents/auth-profiles/`에 있다.

### 5.4 시스템 프롬프트 구성

- 진입점은 `buildAgentSystemPrompt`이다. 섹션 매니페스트를 `stable`, `dynamic`, `runtime` 영역으로 나눠 렌더하고, stable 접두부 뒤에 `SYSTEM_PROMPT_CACHE_BOUNDARY`를 삽입한다. 프롬프트 캐시 적중률을 위한 설계다 (`ade/openclaw/src/agents/system-prompt.ts:661-677`).
- 섹션 목록은 `ade/openclaw/src/agents/system-prompt-manifest.ts:13-287`에 있다.
  - stable: `identity`, `interaction_style`, `execution_bias`, `promised_work`, `provider_stable_prefix`, `runtime_context`, `workspace`, `bootstrap`, `reasoning_format`, `project_context`
  - dynamic: `tooling`, `tool_workflow`, `skills`, `memory`, `sandbox`, `exec_approval`, `authorized_senders`, `messaging`, `silent_replies`, `reactions`, `voice`, `conversation_context`, `provider_dynamic_suffix` 등
  - runtime: `runtime`
- 워크스페이스 부트스트랩 파일은 `AGENTS.md`, `SOUL.md`, `IDENTITY.md`, `USER.md`, `BOOTSTRAP.md`, 루트 메모리 파일(`MEMORY.md`)이다 (`ade/openclaw/src/agents/workspace-bootstrap-policy.ts:11-32`). 템플릿은 `docs/reference/templates/`에 있다.
- embedded attempt는 `buildConfiguredAgentSystemPrompt`로 기본 프롬프트를 만든다 (`ade/openclaw/src/agents/embedded-agent-runner/run/attempt-system-prompt.ts:34-36`).
- CLI 백엔드에는 `--append-system-prompt-file`로 덧붙여 전달한다 (`ade/openclaw/extensions/anthropic/cli-backend.ts:248`).

### 5.5 외부 CLI 에이전트 구동 여부: 한다 (하이브리드)

OpenClaw는 **자체 LLM 루프와 외부 에이전트 구동을 모두** 지원한다. 하네스는 `AgentHarness` 계약(V2/V3)으로 추상화되어 있다 (`ade/openclaw/src/agents/harness/types.ts:657-677`). 런마다 `selectAgentHarnessDecision`이 고른다 (`ade/openclaw/src/agents/harness/selection.ts:257-272`).

| 경로 | 방식 | 근거 |
|---|---|---|
| builtin `openclaw` 하네스 | 자체 `agent-core` 루프와 `packages/ai` 직접 API 호출 | `ade/openclaw/src/agents/harness/builtin-openclaw.ts:94` |
| Codex | `codex app-server --listen stdio://`를 자식 프로세스로 띄워 JSON-RPC로 대화 | `ade/openclaw/extensions/codex/index.ts:279`, `ade/openclaw/extensions/codex/src/app-server/config-options.ts:297` |
| Claude Code CLI ("CLI backend") | `claude` 바이너리를 `--session-id`, `--resume`, `--append-system-prompt-file`, stream-json 입출력으로 구동. MCP 번들(`bundleMcp`)로 OpenClaw 도구를 노출하고 `exec`/`process`는 호스트 소유. 구독 인증 디스패치를 지원 | `ade/openclaw/extensions/anthropic/cli-backend.ts:185-260`, `ade/openclaw/extensions/anthropic/cli-constants.ts:4`, `ade/openclaw/src/agents/embedded-agent-runner/cli-backend-dispatch.ts:31-36` |
| ACP 에이전트 (acpx) | `acpx`와 `@agentclientprotocol/claude-agent-acp`·`codex-acp`를 쓰는 ACP 클라이언트. 네이티브 에이전트 opencode, qwen, pi, kilocode, copilot, grok-build, qoder, antigravity를 하네스로 등록 | `ade/openclaw/extensions/acpx/package.json:11-14`, `ade/openclaw/extensions/acpx/src/config-schema.ts:4-13`, `ade/openclaw/extensions/acpx/index.ts:239-249` |
| 기타 하네스 | GitHub Copilot, OpenAI Agents API(`agentsapi`), Meta Muse Code CLI(`muse`) | `ade/openclaw/extensions/copilot/index.ts:45`, `ade/openclaw/extensions/agentsapi/index.ts:15`, `ade/openclaw/extensions/muse/index.ts:42` |
| 역방향: OpenClaw를 ACP **서버**로 | `openclaw acp`가 stdio ndjson으로 ACP 에이전트를 노출하고 내부적으로 Gateway WS 클라이언트로 붙는다 (IDE 연동) | `ade/openclaw/src/acp/server.ts:1-25,266` |
| 스킬 기반 위임 | `coding-agent` 스킬이 Codex, Claude Code, OpenCode를 백그라운드 워커로 위임하도록 지시 (프롬프트 수준) | `ade/openclaw/skills/coding-agent/SKILL.md:1-20` |

---

## 6. 도구 실행

### 6.1 도구 정의와 등록

- **코어 도구 카탈로그**는 `CORE_TOOL_DEFINITIONS`이다. 섹션, 프로필(`minimal`/`coding`/`messaging`/`full`), 실행 위치(`placement`/`gateway`), 팩토리 패밀리를 선언한다 (`ade/openclaw/src/agents/core-tool-facts.ts:5,47-176`).

  | 섹션 | 도구 |
  |---|---|
  | fs | `ls`, `read`, `write`, `edit`, `apply_patch` |
  | runtime | `exec`, `process`, `code_execution`, `secrets` |
  | web | `web_search`, `web_fetch`, `x_search` |
  | memory | `memory_search`, `memory_get`, `personal_instructions` |
  | sessions | `sessions_*`, `subagents`, `agents_wait`, `conversations_*`, `session_status`, `presence` |
  | ui | `screen`, `theme`, `dashboard`, `terminal`, `portal`, `show_widget` |
  | messaging | `message` |
  | automation | `gateway`, `plugins`, `openclaw` |
  | nodes | `nodes`, `computer`, `mobile_ui` |
  | agents | `ask_user`, `skill_library`, `skills_search`/`skills_read`, goals, `progress_card` |
  | media | `view_image`, `image_generate`, `music_generate`, `video_generate`, `tts`, `pdf` |

- **구현 위치.**
  - `exec`: `ade/openclaw/src/agents/bash-tools.exec-run.ts:154`
  - `process`: `ade/openclaw/src/agents/bash-tools.process.ts:294`
  - `read`: `ade/openclaw/src/agents/sessions/tools/read.ts:453`
  - `write`: `ade/openclaw/src/agents/sessions/tools/write.ts:153`
  - `edit`: `ade/openclaw/src/agents/sessions/tools/edit.ts:118`
  - `apply_patch`: `ade/openclaw/src/agents/apply-patch.ts:102`
- **플러그인 도구.** `api.registerTool(factory, {name,…})`로 등록한다 (`ade/openclaw/src/plugins/plugin-api.types.ts:212`). 브라우저 도구가 그 예다 (`ade/openclaw/extensions/browser/plugin-registration.ts:441-453`).
- **조립 파이프라인.** `assembleOpenClawCodingTools`가 정책 필터를 차례로 통과시킨다. 필터는 메시지 프로바이더 정책, 모델 프로바이더 정책, Gateway 도구 정책, 클라이언트 capability 게이트, 참여(participation) 상한, tool search, 서브에이전트 allowlist 상속 등이다 (`ade/openclaw/src/agents/agent-tools.assembly.ts:1-84` import 목록). 구 API `createOpenClawCodingTools`는 deprecated이다 (`ade/openclaw/src/agents/agent-tools.ts:28-39`).

### 6.2 도구 호출 실행 메커니즘 (agent-core)

1. `executeToolCalls`가 먼저 `guardToolRepeatBatch`로 같은 호출의 반복 루프를 차단한다. 도구 중 하나라도 `executionMode === "sequential"`이거나 대기 중인 steering 입력이 있으면 순차 실행하고, 아니면 병렬 실행한다 (`ade/openclaw/packages/agent-core/src/agent-loop.ts:452-516`).
2. 인자를 스키마로 검증한 뒤 `config.beforeToolCall`을 호출한다. 이 훅이 `{block:true}`를 돌려주면 도구는 실행되지 않고 에러 결과로 대체된다 (`ade/openclaw/packages/agent-core/src/agent-loop.ts:806-828`).
3. `tool.execute(toolCallId, args, signal, onUpdate)`를 호출한다 (`ade/openclaw/packages/agent-core/src/agent-loop-tool-execution.ts:271`).
4. 플러그인 훅 `before_tool_call`, `after_tool_call`, `tool_result_persist`로 관찰하고 변형할 수 있다 (`ade/openclaw/src/plugins/hook-types.ts:657-760`).

### 6.3 셸 · 파일 · 브라우저

- **셸.** `exec`는 safeBin 프로파일, 승인 전송(approval transport), auto-reviewer(LLM 기반 명령 심사)를 거친다 (`ade/openclaw/src/agents/bash-tools.exec-run.ts:168-200`). `process`는 백그라운드 프로세스를 관리하며 launchd/systemd 기반 durable 프로세스까지 다룬다 (`src/agents/bash-process-*.ts`).
- **파일.** `read`/`write`/`edit`/`apply_patch`는 워크스페이스 기준으로 동작한다. 샌드박스 모드에서는 `sandbox/fs-bridge*.ts`를 거쳐 컨테이너나 원격 FS에 접근한다.
- **브라우저.** `extensions/browser` 플러그인이 `playwright-core`와 `chrome-devtools-mcp`로 Chrome을 CDP 제어한다 (`ade/openclaw/extensions/browser/package.json:10,12`). 샌드박스 브라우저는 컨테이너와 noVNC로 띄운다 (`ade/openclaw/src/agents/sandbox/types.ts:126-130`).

### 6.4 실행 위치: host / sandbox / node

`exec`의 대상은 `ExecHost = "sandbox" | "gateway" | "node"`이고, 설정값 `ExecTarget`에는 `"auto"`가 추가된다 (`ade/openclaw/src/infra/exec-approvals-core.ts:13-14`). `resolveExecTarget`의 규칙은 다음과 같다 (`ade/openclaw/src/agents/bash-tools.exec-target.ts:36-100`).

- `auto`는 샌드박스가 있으면 `sandbox`, 없으면 **`gateway`(호스트에서 직접 실행)** 로 해석된다 (`:94`).
- `elevated`(권한 상승) 요청은 sandbox를 건너뛰고 `gateway` 또는 `node`로 간다.
- 세션에 sandbox가 필수인데 런타임이 없으면 실행을 거부한다.

`node`는 페어링된 원격 단말(macOS 앱, 헤드리스 node-host)에 `system.run`을 위임하는 경로다 (`ade/openclaw/src/node-host/invoke.ts:617`).

### 6.5 샌드박스

- 모드는 `"off" | "non-main" | "all"`이고 **기본값은 `"off"`** 이다 (`ade/openclaw/src/agents/sandbox/types.ts:112`, `ade/openclaw/src/agents/sandbox/config.ts:243`). README도 "Tools run on the host for the main session unless you configure sandboxing"라고 적고 있다.
- 백엔드는 내장 `docker`(기본), `podman`, `ssh` 세 가지다 (`ade/openclaw/src/agents/sandbox/backend.ts:306-318`, `ade/openclaw/src/agents/sandbox/config.ts:281`). 플러그인으로 `openshell`(NVIDIA OpenShell CLI)과 `crabbox`(클라우드 워커)가 추가된다 (`ade/openclaw/extensions/openshell/index.ts:59`, `ade/openclaw/extensions/crabbox/index.ts:95`).
- scope(공유/에이전트별/세션별), `workspaceAccess`(기본 `none`), 네트워크 모드, 마운트 계획, 샌드박스용 도구 정책(`SandboxToolPolicy`)을 둔다 (`ade/openclaw/src/agents/sandbox/config.ts:236-245`).

### 6.6 권한 · 승인 모델

- **exec 정책 축.** `ExecSecurity = deny | allowlist | full`, `ExecAsk = off | on-miss | always`이고 합성 모드는 `deny | allowlist | ask | auto | full`이다 (`ade/openclaw/src/infra/exec-approvals-core.ts:15-18`).
- **기본값.** `DEFAULT_SECURITY = "full"`, `DEFAULT_ASK = "off"`, 승인 불가 시 fallback은 `"deny"`이다 (`ade/openclaw/src/infra/exec-approvals-config.ts:102-104`). 기본 상태에서 exec는 **무승인 전권**으로 동작한다는 뜻이다. 실제 유효값은 설정, 에이전트, 노드별 오버라이드로 바뀔 수 있다 **(추정: 온보딩에서 다른 값으로 설정할 수 있음)**.
- **승인 흐름.**
  1. 도구가 Gateway의 `ExecApprovalManager`에 요청을 등록한다 (`ade/openclaw/src/gateway/exec-approval-manager.ts:64-84`). 결정은 `allow-once`, `allow-always`, `deny` 중 하나다 (`ade/openclaw/src/infra/exec-approvals-core.ts:18-19`).
  2. 요청이 다음 경로로 전달된다.
     - 채팅 채널(`src/infra/exec-approval-forwarder.ts`)
     - Control UI, iOS 푸시(`src/gateway/exec-approval-ios-push.ts`)
     - macOS 앱의 로컬 유닉스 소켓 서버 (`ade/openclaw/apps/macos/Sources/OpenClaw/ExecApprovalsSocketServer.swift:6`, 상태 파일과 소켓명은 `ade/openclaw/src/infra/exec-approvals-config.ts:106-107`)
  3. RPC는 `exec.approvals.get/set`(operator.admin)과 `exec.approval.*`이다 (`ade/openclaw/src/gateway/methods/core-descriptors.ts:51-55`).
- **세션 권한 모드(제품 용어).** Read only, Ask me, Auto-review, Full access 네 가지다 (`ade/openclaw/GLOSSARY.md`의 permissions 행). Auto-review는 `exec-auto-reviewer.ts`가 LLM으로 명령을 심사하는 모드다.
- **Operator admission.** Gateway 쪽 모든 턴은 `decideOperatorAdmission`과 `TurnGrant`로 인가한다. 도구는 `grant.owner`를 읽어 owner 전용 도구를 게이트한다 (`ade/openclaw/src/gateway/AGENTS.md`의 "Operator Admission"). 코드 측 근거로 `resolveTurnToolSurface`를 import한다 (`ade/openclaw/src/agents/agent-tools.assembly.ts:38`).

---

## 7. 상태 · 메모리 · 세션 저장

### 7.1 저장 위치

| 대상 | 경로 / 형식 | 근거 |
|---|---|---|
| 상태 루트 | `~/.openclaw` (`OPENCLAW_STATE_DIR`로 오버라이드) | `ade/openclaw/src/config/state-dir.ts:24`, `ade/openclaw/src/infra/exec-approvals-config.ts:112` |
| 설정 | `openclaw.json` (JSON5 파서 사용) | `ade/openclaw/src/config/paths.ts:30` |
| 전역 상태 DB | `~/.openclaw/state/openclaw.sqlite` | `ade/openclaw/src/state/openclaw-state-db.paths.ts:41` |
| 에이전트별 DB | `~/.openclaw/agents/<id>/agent/openclaw-agent.sqlite` | `ade/openclaw/src/state/agent-database-path-discovery.ts:22` |
| 엔진 | SQLite(`node:sqlite`) 기본, Postgres 선택(state/agent/workboard/logbook/team-reports 패밀리) | `ade/openclaw/package.json:8-19`, `ade/openclaw/node-sqlite.mjs:21` |
| 스키마 | state 136개 테이블(2,735줄), agent 51개 테이블(960줄). 스키마 버전 state 42, agent 48 | `ade/openclaw/src/state/openclaw-state-schema.sql`, `ade/openclaw/src/state/openclaw-agent-schema.sql`, `ade/openclaw/package.json:20-22` |

프로젝트 규칙상 "State and caches use SQLite, not sidecar stores"이다 (`ade/openclaw/AGENTS.md` Cross-directory rules). 구버전 JSON 파일(예: `exec-approvals.json`)은 Doctor 마이그레이션으로 DB에 흡수한다 (`ade/openclaw/src/infra/state-migrations.exec-approvals.ts:56`).

### 7.2 세션과 트랜스크립트

- **세션 키.** `agent:<agentId>:...` 계층 문자열이다 (§4.2). 세션 행은 `session_nodes`, `session_windows`, `session_entry_snapshots` 등에 있다 (`ade/openclaw/src/state/openclaw-agent-schema.sql:12-183`).
- **트랜스크립트.**
  - `transcript_events(session_id, seq, event_json | event_zstd, navigation_*)`에 이벤트 단위 append-only로 쌓는다. 4MB 이하 zstd 압축을 지원한다 (`ade/openclaw/src/state/openclaw-agent-schema.sql:446-470`).
  - 콜드 아카이브 청크로 오래된 내용을 이관한다 (`:524-556`).
  - FTS5 전문검색 테이블은 `session_transcript_fts`다 (`:884`).
  - 쓰기는 반드시 `SessionManager.appendMessageAsync`를 거친다. 이 함수가 `parentId`를 부여해 트리 구조(branch/fork)를 유지한다 (`ade/openclaw/src/agents/sessions/session-manager-append.ts:607`, 규칙은 `ade/openclaw/src/agents/AGENTS.md`).
- **세션 SDK.** `createAgentSession`은 기존 트랜스크립트로 초기 컨텍스트를 복원한다. thinking level 변경 같은 메타데이터도 엔트리로 남긴다 (`ade/openclaw/src/agents/sessions/sdk.ts:122-220`).
- **컴팩션.** 오래된 대화를 요약해 컨텍스트 한도 안에 유지한다. 구현은 `src/agents/embedded-agent-runner/compact*.ts`이고, 플러그인 훅 `before_compaction`/`after_compaction`과 `registerContextEngine`(컨텍스트 엔진 교체)이 있다 (`ade/openclaw/src/plugins/hook-types.ts:657-760`).
- **incognito 세션.** 메모리에만 두고 24시간 후나 재기동 시 만료된다 (`ade/openclaw/GLOSSARY.md`).

### 7.3 메모리

- **파일 메모리.** 워크스페이스의 `MEMORY.md` 등 부트스트랩 파일이 시스템 프롬프트에 들어간다 (§5.4).
- **인덱스 메모리(`memory-core` 플러그인).**
  - `memory_search`와 `memory_get` 도구를 제공한다 (`ade/openclaw/extensions/memory-core/index.ts:311-312`).
  - 청크와 임베딩은 에이전트 DB `memory_index_chunks(text, embedding BLOB, model, …)`에 저장한다 (`ade/openclaw/src/state/openclaw-agent-schema.sql:723-735`). 임베딩 캐시는 `memory_embedding_cache`다 (`:771`).
  - 검색은 **하이브리드**다. 점수는 `vectorWeight * vectorScore + textWeight * keywordScore`이고 시간 감쇠(temporal decay)를 적용한다 (`ade/openclaw/extensions/memory-core/src/memory/hybrid.ts:78-79,152`).
- **대체·확장 메모리 플러그인.** `memory-lancedb`, `memory-wiki`, `active-memory`, `knowledge` (`extensions/` 목록). 플러그인 API로 `registerMemoryCapability`, `registerMemoryPromptSupplement` 등을 쓴다 (`ade/openclaw/src/plugins/plugin-api.types.ts:176` 이하).
- **standing intents**(지속 의도)는 FTS 인덱스를 갖는다 (`ade/openclaw/src/state/openclaw-agent-schema.sql:787,812`).

---

## 8. 채널 / 클라이언트

### 8.1 메시징 채널 어댑터 구조

`ChannelPlugin`은 **선택적 어댑터 묶음**이다 (`ade/openclaw/src/channels/plugins/types.plugin.ts:65-116`).

| 어댑터 키 | 역할 |
|---|---|
| `config`, `configSchema`, `setup`(상위 타입) | 계정과 설정 해석 |
| `gateway.startAccount/stopAccount`, `loginWithQrStart/Wait` | 채널 연결 수명주기와 QR 로그인(WhatsApp 등) (`ade/openclaw/src/channels/plugins/types.adapters.ts:221-237`) |
| `security`, `pairing`, `allowlist`, `groups`, `mentions` | DM과 그룹 접근 제어 |
| `outbound` | `deliveryMode`(direct/gateway/hybrid), chunker, `sendText/sendMedia/sendPayload/sendPoll` (`ade/openclaw/src/channels/plugins/outbound.types.ts:106-215`) |
| `streaming`, `threading`, `message`, `messaging`, `actions`, `directory`, `resolver` | 스트리밍 미리보기, 스레드, 메시지 액션, 디렉토리 |
| `agentPrompt`, `agentTools` | 채널별 시스템 프롬프트 기여와 채널 전용 도구 |
| `approvalCapability`, `commands`, `heartbeat`, `doctor`, `secrets` | 네이티브 승인 UI, 명령, 진단 |

**채널 플러그인 25개** (manifest `categories: channels`): buzz, clickclack, discord, feishu, googlechat, imessage, irc, line, matrix, mattermost, msteams, nextcloud-talk, nostr, raft, signal, slack, sms, synology-chat, telegram, tlon, twitch, whatsapp, x, zalo, zalouser.

주요 의존성:

| 채널 | 의존성 / 연결 방식 |
|---|---|
| Telegram | grammY |
| WhatsApp | Baileys |
| Slack | `@slack/bolt` |
| Discord | `@discordjs/voice` 등 |
| Matrix | `matrix-js-sdk` |
| Teams | `@microsoft/teams.apps` |
| Signal | 외부 `signal-cli` (`extensions/signal/src/accounts.ts`) |
| iMessage | 외부 `imsg` CLI (`ade/openclaw/extensions/imessage/src/channel.runtime.ts:90`) |

각 의존성의 근거는 `extensions/<채널>/package.json`이다.

**채널 플러그인 엔트리 예.** `defineBundledChannelEntry({id:"telegram", plugin:{specifier:"./channel-plugin-api.js"}, secrets, runtime, …})` 형태로 **lazy specifier**만 선언하고, 무거운 런타임은 필요할 때 로드한다 (`ade/openclaw/extensions/telegram/index.ts:5-30`).

### 8.2 Gateway 프로토콜 (WebSocket)

- **전송.** HTTP 서버 위에서 `ws`를 `noServer`로 업그레이드한다. preauth 단계에는 페이로드 상한과 연결 예산을 둔다 (`ade/openclaw/src/gateway/server-runtime-state.ts:309-315`).
- **버전.** `PROTOCOL_VERSION = 4`다. node 클라이언트와 프로브는 v3까지 허용한다 (`ade/openclaw/packages/gateway-protocol/src/version.ts:1-4`).
- **프레임.** `req{id,method,params}`, `res{id,ok,payload|error}`, `event{event,payload,seq,stateVersion}` (`ade/openclaw/packages/gateway-protocol/src/schema/frames.ts:168-197`).
- **핸드셰이크.**
  1. 서버가 `connect.challenge` 이벤트로 nonce를 보낸다 (`ade/openclaw/src/gateway/server/connection.ts:327-333`).
  2. 클라이언트가 `connect` 파라미터를 보낸다. 내용은 `minProtocol/maxProtocol`, `client{id,mode,platform,…}`, `role`, `scopes`, `caps`, `commands`, `device{id,publicKey,signature,nonce}`, `auth{token|password|deviceToken|bootstrapToken…}`다 (`ade/openclaw/packages/gateway-protocol/src/schema/frames.ts:34-93`).
  3. 서버가 `hello-ok`로 응답한다. 서버 정보, features(methods/events), snapshot, `auth{method, role, scopes, deviceToken}`, policy(maxPayload, tickInterval)를 담는다 (`:95-166`).
- **RPC 메서드.** 코어 디스크립터 표에 약 540행이 있다(정규식 카운트, **추정치**). 예: `agent`, `chat.send`, `sessions.list`, `exec.approvals.*`. 각 행은 핸들러 패밀리와 필요 scope(`operator.read`/`operator.write`/`operator.admin`/`operator.approvals` 등)를 선언한다 (`ade/openclaw/src/gateway/methods/core-descriptors.ts:51-55,208,310,318`). 핸들러 모듈은 lazy import한다 (`ade/openclaw/src/gateway/server-methods/core-handlers.ts:13-40`). 플러그인은 `registerGatewayMethod`로 메서드를 추가한다 (`ade/openclaw/extensions/acpx/index.ts:252`).
- **역할.** operator(Control UI, CLI, 앱)와 node(디바이스 명령 제공자)가 같은 WS 서버에 붙는다. node는 `role: "node"`와 caps/commands/permissions를 선언한다 (`ade/openclaw/docs/concepts/architecture.md:38-45`, 문서).

### 8.3 클라이언트별 역할

| 클라이언트 | 기술 | 역할 | 근거 |
|---|---|---|---|
| Control UI | Solid 2 + Vite, Gateway가 정적 서빙 | 채팅, 세션, 설정, 대시보드 위젯, 승인 | `ade/openclaw/ui/package.json:56,73`, `src/gateway/control-ui*.ts` |
| CLI / TUI | commander, pi-tui | `openclaw gateway/agent/sessions/doctor/mcp/...`, 터미널 채팅 | `ade/openclaw/src/cli/program/core-command-descriptors.ts`, `src/tui/` |
| **macOS 앱** | Swift(SwiftPM), Sparkle, Peekaboo, KeyboardShortcuts | (1) 메뉴바·대시보드 앱 (2) 로컬 Gateway 프로세스를 launchd LaunchAgent로 설치하고 관리 (`GatewayLaunchAgentManager.swift`, `GatewayProcessManager.swift`) (3) **Node 모드**에서 `canvas.present/hide/navigate`, `camera.snap/clip/list/ptz*`, `location.get`, `screen.record/snapshot`, `system.notify`, `computer.act` 명령 처리 (4) exec 승인 패널과 소켓 서버 (5) 음성(Talk), 웨이크워드(swabble) | `ade/openclaw/apps/macos/Package.swift:12-97`, `ade/openclaw/apps/macos/Sources/OpenClaw/NodeMode/MacNodeRuntime.swift:85-109` |
| iOS 앱 (+Watch, 위젯, 공유 확장) | Swift | Gateway에 `role: node`로 연결. 채팅, 음성, 승인, 공유, 기기 기반 자동화 | `ade/openclaw/apps/ios/README.md:3` |
| Android 앱 (+wear) | Kotlin | companion node. 채팅, 음성, 승인, 화면 | `ade/openclaw/apps/android/README.md:3` |
| Linux / Windows | Tauri v2(Rust) | Bonjour로 Gateway 발견, CLI 설치, `openclaw gateway`에 서비스 관리 위임, Control UI를 트레이에서 열기 | `ade/openclaw/apps/linux/README.md:3` |
| 공용 Swift 라이브러리 | `OpenClawKit` | `URLSessionWebSocketTask` 기반 Gateway 전송과 TLS pinning. 프로토콜 모델은 생성 코드 | `ade/openclaw/apps/shared/OpenClawKit/Sources/OpenClawKit/GatewayWebSocketTransport.swift:8-11`, `GatewayTLSPinning.swift` |
| 헤드리스 노드 | TS `src/node-host`, Rust `crates/openclaw-node-host` | 원격 머신에서 `system.run`, MCP, 브라우저 등을 실행 | `ade/openclaw/src/node-host/invoke.ts:617` |

---

## 9. 확장: 플러그인 / 스킬 / MCP

### 9.1 플러그인

- **매니페스트.** `openclaw.plugin.json`에 `id`, `categories`, `activation.onStartup`, `channels`, `configSchema`, `contracts`, `doctorContract` 등을 적는다 (`ade/openclaw/extensions/telegram/openclaw.plugin.json:1-21`). 활성화, discovery, 설정 UI는 **매니페스트와 가벼운 export만으로** 계획하고, 런타임 코드는 실행할 때만 로드한다 (`ade/openclaw/src/plugins/AGENTS.md`).
- **출처(origin).** `"bundled" | "global" | "workspace" | "config"` (`ade/openclaw/src/plugins/plugin-origin.types.ts:1`).
- **로딩.** TS 소스를 jiti로 **Gateway 프로세스 안에서** import한다 (`ade/openclaw/src/plugins/plugin-instance-module-loader.ts:10,383`). 별도 프로세스나 VM 격리 코드는 확인하지 못했다. 플러그인은 Gateway와 같은 권한으로 실행된다 **(추정)**.
- **타 생태계 번들 호환.** `.codex-plugin/plugin.json`, `.claude-plugin/plugin.json`, `.cursor-plugin/plugin.json` 번들 매니페스트를 인식한다 (`ade/openclaw/src/plugins/bundle-manifest.ts:26-30`).
- **등록 API (`OpenClawPluginApi`).** 거의 모든 확장점이 열려 있다 (`ade/openclaw/src/plugins/plugin-api.types.ts:176` 이하).

  | 분류 | API |
  |---|---|
  | 도구·채널·HTTP | `registerTool`, `registerChannel`, `registerGatewayMethod`, `registerHttpRoute`, `registerHook`, `on` |
  | 모델·백엔드 | `registerProvider`, `registerCliBackend`, `registerAgentHarness`, `registerContextEngine` |
  | 메모리 | `registerMemoryCapability` 등 |
  | 미디어·검색 | `registerSpeechProvider`, `registerWebSearchProvider`, `registerImageGenerationProvider` 등 |
  | 운영·노드 | `registerService`, `registerCli`, `registerNodeHostCommand`, `registerSecurityAuditCollector`, `registerControlUiDescriptor` |

- **훅 이벤트.** 다음 이벤트를 지원한다 (`ade/openclaw/src/plugins/hook-types.ts:657-760`).

  | 분류 | 이벤트 |
  |---|---|
  | 턴 준비·모델 | `agent_turn_prepare`, `before_model_resolve`, `before_prompt_build`, `llm_input`, `llm_output`, `model_call_started/ended` |
  | 도구 | `before_tool_call`, `after_tool_call`, `tool_result_persist` |
  | 수신·디스패치 | `inbound_claim`, `before_dispatch`, `reply_payload_sending`, `channel_pairing_requested` |
  | 세션·서브에이전트 | `session_start/end`, `subagent_spawned/ended` |
  | 기타 | `before_compaction`, `gateway_start/stop`, `cron_changed`, `before_install`, `resolve_exec_env` 등 |

- **배포처.** ClawHub(clawhub.ai)에서 설치한다 (`src/cli/clawhub-install*.ts`). 설치 정책은 `src/security/install-policy.ts`가 맡는다.

### 9.2 스킬

- **형식.** 디렉토리 안의 `SKILL.md`(YAML frontmatter: `name`, `description`, `metadata.openclaw{emoji, requires{anyBins, config}, install[...]}`)다 (`ade/openclaw/skills/coding-agent/SKILL.md:1-20`). Anthropic Agent Skills와 같은 계열이다 **(추정)**.
- **소스와 우선순위.** bundled, managed, workspace(`<workspace>/skills`), 프로젝트 `.agents/skills`, personal, workshop, extra, plugin 스킬이 있다 (`ade/openclaw/src/skills/loading/source.ts:15-25`, `ade/openclaw/src/skills/loading/workspace-skill-roots.ts:51-62`). 이름이 충돌하면 우선순위로 해소하고 로그를 남긴다 (`ade/openclaw/src/skills/loading/skill-precedence.ts:11`).
- **런타임.** 시스템 프롬프트 `skills` 섹션에 카탈로그를 넣는다 (§5.4). 본문은 `skills_search`와 `skills_read` 도구로 지연 로드하고, `skill_library`로 관리한다 (`ade/openclaw/src/agents/core-tool-facts.ts` agents 섹션).

### 9.3 MCP

- **클라이언트 측.** `@modelcontextprotocol/sdk` 1.32.2를 쓴다 (`ade/openclaw/package.json:2498`).
  - 전송은 `stdio`, `sse`, `streamable-http`이다 (`ade/openclaw/src/agents/mcp-transport.ts:33-35`).
  - OAuth와 auth profile bearer 주입, elicitation, Docker로 띄우는 MCP 서버 관리(`mcp-docker-*.ts`), 도구 필터, MCP Apps UI 리소스를 지원한다. 모두 `src/agents/mcp-*.ts` 70여 파일에 있다.
  - 설정은 `mcp.servers`이고 `openclaw mcp`로 관리한다 (`ade/openclaw/src/cli/program/core-command-descriptors.ts:69`).
- **서버 측 (OpenClaw를 MCP 서버로 노출).**
  - **채널 브리지 서버** `serveOpenClawChannelMcp`는 Gateway에 WS로 붙는다. 그 위에서 `conversations_list`, `conversation_get`, `messages_read`, `attachments_fetch`, `events_poll/wait`, `messages_send`, `permissions_list_open/respond` 도구를 노출하고, Claude 전용 채널 알림(`notifications/claude/channel/permission_request`)을 처리한다 (`ade/openclaw/src/mcp/channel-server.ts:40-60,71-243`). Claude Code 같은 외부 에이전트가 OpenClaw 채널을 쓰도록 하는 다리다.
  - **도구 stdio 서버**(`ToolsMcpServer`)는 OpenClaw 도구를 CLI 백엔드(Claude CLI 등)에 MCP로 공급한다 (`ade/openclaw/src/mcp/tools-stdio-server.ts:21`, `ade/openclaw/extensions/anthropic/cli-backend.ts:203`의 `bundleMcp: true`).

---

## 10. 보안 관점

### 10.1 비밀 관리

- **SecretRef.** 설정에 평문 대신 `{source: "env" | "file" | "exec" | "store"}` 참조를 둘 수 있다 (`ade/openclaw/src/secrets/ref-contract.ts:3`).
- **시크릿 스토어.** 상태 DB의 `secret_store_entries(scope_kind, scope_id, name, value TEXT, kind, allowed_hosts, …)`에 저장한다 (`ade/openclaw/src/state/openclaw-state-schema.sql:2720-2730`).
  - `src/secrets/store/`에서 저장 시 암호화하는 코드는 찾지 못했다. **DB 파일 권한에 의존하는 평문 저장으로 보인다 (추정)**.
  - `allowed_hosts`로 시크릿을 쓸 수 있는 egress 호스트를 제한한다 **(추정, 컬럼명 기반)**.
- **에이전트에 대한 은닉.**
  - `secrets` 도구는 사람에게 값을 *요청*하거나 메타데이터를 나열·삭제만 할 수 있고, "requested values are never readable back"이다 (`ade/openclaw/src/agents/tools/secrets-tool.ts:40,52`).
  - 프로세스 수명 동안만 유효한 랜덤 키(AES-256-GCM)로 비밀을 `oc-sent-v2.…end` **sentinel 토큰**으로 치환하고, 로그 redaction 레지스트리에 등록한다 (`ade/openclaw/src/secrets/sentinel.ts:1-28`).
- **로그.** "Never log message or tool content. Redact logs at export."가 프로젝트 규칙이다 (`ade/openclaw/AGENTS.md`). 구현은 `src/logging/redact.ts`에 있다.

### 10.2 원격 접근

- **바인드.** 기본 `loopback`(127.0.0.1)이다. 컨테이너 환경에서는 `auto`가 기본이고 결과적으로 0.0.0.0이 될 수 있다 (`ade/openclaw/src/gateway/net.ts:230-260`). loopback이 아닌 주소에 바인드하면 경고를 출력한다 (`ade/openclaw/src/gateway/server-runtime-state.ts:297-302`).
- **Tailscale.** `serve`/`funnel` 모드를 지원한다 (`ade/openclaw/src/gateway/ingress-attribution.ts:24`). Serve에서는 Tailscale 신원 헤더 인증을 허용한다 (`ade/openclaw/src/gateway/auth-resolve.ts:73-75`). Funnel(공개 인터넷)에서 `auth.mode=none`이면 거부한다 (`ade/openclaw/src/gateway/auth.ts:586-592`).
- **trusted-proxy.** 리버스 프록시 신원 헤더를 쓰는 모드다. Cloudflare Access JWT도 지원한다 (`src/gateway/cloudflare-access-jwt.ts`).
- **OpenClaw ID 터널.** iroh(P2P QUIC) 기반 원격 연결이다 (`ade/openclaw/crates/openclaw-iroh-ffi/Cargo.toml`, `crates/openclaw-iroh-node`).
- **SSH 터널**과 클라이언트 측 TLS pinning (`GatewayTLSPinning.swift`).

### 10.3 페어링 / 인증

- **Gateway 인증 모드.**
  - 종류는 `none`, `token`, `password`, `tailscale`, `device-token`, `bootstrap-token`, `trusted-proxy`다 (`ade/openclaw/packages/gateway-protocol/src/schema/frames.ts:121-130`).
  - 설정이 없으면 password가 있을 때 `password`, 그 외에는 **`token`** 이 기본이다 (`ade/openclaw/src/gateway/auth-resolve.ts:57`).
  - 비교는 timing-safe인 `safeEqualSecret`을 쓴다 (`ade/openclaw/src/gateway/auth.ts:392`, `ade/openclaw/src/security/secret-equal.ts:12`). 실패 횟수는 레이트 리밋한다 (`src/gateway/auth-rate-limit.ts`).
- **디바이스 페어링.**
  - 모든 WS 클라이언트는 ed25519 디바이스 키를 갖는다 (`ade/openclaw/src/infra/device-identity-material.ts:63`).
  - challenge nonce에 서명하고, 서명 v3는 platform과 deviceFamily까지 묶는다 (`ade/openclaw/src/gateway/server/ws-connection/handshake-auth-helpers.ts:191-224`).
  - 새 디바이스는 승인을 받아야 하고, 이후 device token을 발급받는다. 로컬 loopback은 일부 scope를 자동 승인할 수 있다 (`ade/openclaw/src/gateway/server/ws-connection/connect-device-pairing.ts:283-292`).
- **DM 페어링 (채널 발신자).**
  - 채널 `dmPolicy` 기본값은 `"pairing"`이다. 선택지는 `pairing | allowlist | open | disabled`이고, 그룹은 `groupPolicy` 기본 `allowlist`다 (Discord 예: `ade/openclaw/src/config/bundled-channel-config-metadata.generated.ts:28`).
  - 모르는 발신자에게는 8자 코드를 발급한다. 알파벳은 혼동 문자를 제외한 32자, 생성은 `crypto.randomInt`, TTL 1시간, 계정당 대기 요청은 최대 3개다 (`ade/openclaw/src/pairing/pairing-store-model.ts:7-11,72`). 승인은 `openclaw pairing approve <channel> <code>`로 한다(README).

### 10.4 위험 지점

1. **기본값이 호스트 전권 실행이다.**
   - sandbox 기본값은 `off`다 (`ade/openclaw/src/agents/sandbox/config.ts:243`).
   - exec 기본 정책은 `security=full`, `ask=off`다 (`ade/openclaw/src/infra/exec-approvals-config.ts:102-103`).
   - `auto`는 샌드박스가 없으면 `gateway`로 해석된다 (`ade/openclaw/src/agents/bash-tools.exec-target.ts:94`).
   - 결과적으로 메인 세션의 에이전트는 Gateway 사용자 권한으로 셸을 자유롭게 실행한다. 이 상태에서 채널로 들어온 **프롬프트 인젝션**이 곧 RCE로 이어질 수 있다.
2. **완화책과 그 한계.**
   - DM pairing 기본값, 그룹 allowlist 기본값
   - 외부 콘텐츠를 `EXTERNAL_UNTRUSTED_CONTENT` 마커로 감싸기 (`ade/openclaw/src/security/external-content.ts:9-10,302`)
   - `non-main` 샌드박스 모드(그룹이나 타인 세션만 격리)
   - auto-review
   - 마커 래핑은 확률적 방어다.
3. **플러그인과 스킬 공급망.** 플러그인은 in-process로 jiti 로드되고(§9.1), 스킬 install 지시는 npm, brew 등 바이너리 설치를 수반한다. ClawHub 신뢰 검증과 설치 정책 코드가 있지만, 실행 격리는 확인하지 못했다.
4. **원격 노출.** `bind=lan/custom`, `auth.mode=none`, `dangerouslyAllowHostHeaderOriginFallback` 같은 위험 설정을 경고와 감사로 다룬다 (`ade/openclaw/src/gateway/server-runtime-state.ts:297-308`, `src/security/dangerous-config-flags*.ts`, `src/security/audit-gateway-bind.ts`). 다만 사용자가 그대로 켤 수 있다.
5. **node 원격 실행.** 페어링된 디바이스(macOS, 헤드리스 노드)에 `system.run`을 위임할 수 있다. 디바이스 페어링이 탈취되면 영향 범위가 여러 머신으로 넓어진다.
6. **외부 CLI 구독 인증.** Claude CLI를 `subscriptionAuthDispatch`로 구동하면 사용자의 구독 자격증명을 쓴다 (`ade/openclaw/extensions/anthropic/cli-backend.ts:231`). 약관과 과금 측면에서 주의가 필요하다 **(추정)**.
7. **복잡도 자체.** admission, lease, generation 검사가 여러 겹이다. 보안 불변식이 많은 곳에 분산되어 있어 검증과 감사가 어렵다. 대신 `openclaw security audit`(src/security/audit*.ts 30여 파일)으로 설정을 점검할 수 있다.

---

## 11. 특징 · 장단점 · 유사 도구와의 관계

### 11.1 특징

- **Gateway 중심 단일 프로세스.** 채널, 세션, 도구, 승인, 클라이언트를 한 데몬이 소유한다. 클라이언트는 모두 같은 WS 프로토콜(v4)로 붙는다.
- **하이브리드 에이전트 런타임.** 자체 루프(Pi 계열 agent-core)를 기본으로 쓰고, Codex app-server, Claude Code CLI, ACP 에이전트, Copilot 등을 하네스나 백엔드로 바꿔 끼운다.
- **"모든 것은 플러그인".** 채널 25개, 모델 프로바이더 68개를 포함한 189개 확장이 같은 SDK 계약을 쓴다. 매니페스트 기반 lazy 로딩으로 기동 비용을 관리한다.
- **디바이스 노드 모델.** Mac, iPhone, Android가 "손발"(카메라, 화면, 위치, canvas, `system.run`)로 등록된다.
- **SQLite 일원화.** 상태, 트랜스크립트, 메모리 인덱스, 승인, 페어링을 모두 SQLite(+옵션 Postgres)에 넣고 스키마 버전과 Doctor 마이그레이션으로 관리한다.

### 11.2 장점

- 채널 커버리지와 네이티브 앱 완성도가 매우 높다. 공식 스토어 배포까지 한다 (`apps/ios/README.md:7`).
- 프롬프트 캐시를 의식한 시스템 프롬프트 설계(stable/dynamic 경계), 프로바이더별 전송 최적화(Responses WS, Anthropic 캐시)가 들어 있다.
- 다층 보안 장치가 있다. DM pairing, 디바이스 서명 페어링, scope 기반 RPC 인가, exec 승인 다채널 전달, 보안 감사 명령.
- 강한 내구성을 지향한다. durable ingress, 트랜스크립트 append-only와 콜드 아카이브, 재기동 복구.

### 11.3 단점

- **규모와 복잡도가 극단적이다.** 제품 코드만 465만 줄이고, 한 요청 경로에 래퍼가 수십 단이다. 개인이 전체를 감사하거나 포크해 유지하기 어렵다.
- **보안 기본값이 공격적이다.** sandbox off, exec full/ask off. 안전성이 운영자 설정에 크게 의존한다.
- 플러그인 in-process 실행이라 서드파티 플러그인을 신뢰해야 한다.
- 빠른 릴리스(CalVer, 일 단위)와 deprecated API 병존으로 SDK 안정성 관리 비용이 있다 (`ade/openclaw/src/agents/agent-tools.ts:28`의 "Removal in the first January 2027 stable release").

### 11.4 유사 도구와의 관계 (코드로 확인되는 범위)

| 대상 | 관계 | 근거 |
|---|---|---|
| **Pi / pi-mono** (Mario Zechner) | OpenClaw 일부 코드를 차용했고 `pi-tui`에 의존한다. `agent-core`의 Agent/AgentSession/streamFn 구조가 Pi 계열이다 **(추정, 구조 유사성)**. 또 Pi는 acpx 네이티브 ACP 에이전트 목록에 있다 | `ade/openclaw/THIRD_PARTY_NOTICES.md:111-119`, `ade/openclaw/extensions/acpx/src/config-schema.ts:7` |
| **nanobot** (HKUDS) | OpenClaw 저장소에는 nanobot 언급이 없다(`git grep -i nanobot` 결과 0건). 반대로 nanobot 쪽 코드는 OpenClaw를 명시적으로 참조한다. (1) "These skills are adapted from OpenClaw's skill system… follow OpenClaw's conventions" (2) 스킬 메타데이터를 읽을 때 `metadata.nanobot`이 없으면 `metadata.openclaw`를 쓴다 (3) 스킬 마켓플레이스가 skills CLI의 "openclaw" 어댑터를 재사용한다. 즉 **nanobot은 OpenClaw 스킬 포맷 호환을 지향하는 경량 Python 대안**이다. nanobot은 Python 자체 루프, OpenClaw는 TS 자체 루프와 외부 하네스 하이브리드다 ([[nanobot]]) | `ade/nanobot/nanobot/skills/README.md:13`, `ade/nanobot/nanobot/agent/skills.py:348`, `ade/nanobot/nanobot/webui/skills_marketplace.py:53-54`, `ade/nanobot/pyproject.toml:2-4` |
| **Hermes Agent** | OpenClaw가 `migrate-hermes` 플러그인으로 `~/.hermes`의 설정, 메모리, 스킬, 자격증명을 가져온다. 경쟁 제품에서 이전하는 경로다 ([[hermes-agent]]) | `ade/openclaw/extensions/migrate-hermes/openclaw.plugin.json:7-8`, `ade/openclaw/extensions/migrate-hermes/source.ts:164-171` |
| **Claude Code / Claude Desktop** | (a) `migrate-claude`로 instructions, MCP 서버, 스킬을 가져온다. (b) CLI 백엔드로 `claude`를 구동한다. (c) MCP 채널 브리지로 Claude Code가 OpenClaw 채널을 쓰게 한다. (d) `.claude-plugin` 번들을 인식한다 | `ade/openclaw/extensions/migrate-claude/openclaw.plugin.json`, `ade/openclaw/extensions/anthropic/cli-backend.ts:185-260`, `ade/openclaw/src/mcp/channel-server.ts:58-60`, `ade/openclaw/src/plugins/bundle-manifest.ts:27` |
| **Codex CLI** | app-server 하네스, `codex-acp`, `.codex-plugin` 번들 호환을 제공한다. 개발 규칙상 Codex 하네스를 1급으로 취급한다 | `ade/openclaw/extensions/codex/index.ts:279`, `ade/openclaw/AGENTS.md`("Codex: personally inspect…") |
| 중국 메신저 생태계 | nanobot의 Weixin 채널이 Tencent의 `@tencent-weixin/openclaw-weixin` 프로토콜을 따른다고 적혀 있다. OpenClaw 플러그인 생태계가 제3자 채널 SDK의 기준이 되고 있다는 방증이다 **(추정)** | `ade/nanobot/nanobot/channels/weixin/runtime.py:7,47` |

### 11.5 한 줄 포지셔닝

OpenClaw는 **"채팅 앱 안의 개인 비서"를 대규모 플랫폼으로 만든 레퍼런스 구현**이다. Gateway 데몬 하나에 채널 25개, 프로바이더 68개, 네이티브 앱 4종을 붙였고, 자체 LLM 루프와 외부 코딩 에이전트(Codex, Claude Code, ACP)를 하네스로 교체할 수 있다. nanobot 같은 경량 대안은 OpenClaw의 스킬 포맷을 호환 대상으로 삼는다.
