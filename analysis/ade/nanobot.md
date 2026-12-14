# nanobot (HKUDS) 코드 레벨 분석

- 출처: https://github.com/HKUDS/nanobot (로컬 클론 `ade/nanobot`)
- 분석 기준 커밋: `9723d5f8bd6cebbb20eaabd743426a8683e05fa1` (2026-12-14, "fix(agent): prompt once when the same shell command returns the same result")
- 표기 규칙: 코드 인용은 `ade/nanobot/<경로>:<라인>`. 직접 확인하지 못했거나 코드로부터 미루어 판단한 내용은 **(추정)** 으로 표시한다.

---

## 1. 개요

### 1.1 목적
"A lightweight personal AI assistant framework" (`ade/nanobot/pyproject.toml:4`). 개인이 자기 머신/서버에 띄워 두고 CLI·TUI·WebUI·메신저(Telegram, Discord, Slack, WhatsApp, 이메일 등)로 대화하는 **상주형(self-hosted) 개인 AI 에이전트 런타임**이다. 핵심은 Python으로 작성된 **자체 LLM 도구 호출 루프**(AgentLoop + AgentRunner)이며, 외부 코딩 에이전트 CLI(Claude Code, Codex CLI 등)를 하위 프로세스로 구동하는 구조가 아니다.

초기 nanobot은 "수천 줄짜리 초경량 에이전트"로 알려졌으나, 이 커밋 기준으로는 업데이터·WebUI 백엔드·19개 채널·원격 페어링까지 포함한 **대형 제품**으로 성장해 있다(아래 규모 참고).

### 1.2 라이선스 / 언어 / 버전
| 항목 | 값 | 근거 |
|---|---|---|
| 패키지명/버전 | `nanobot-ai` 0.5.0 | `ade/nanobot/pyproject.toml:2-3` |
| 라이선스 | MIT (Copyright 2025-present Xubin Ren and the nanobot contributors) | `ade/nanobot/pyproject.toml:7`, `ade/nanobot/LICENSE:1-3` |
| Python | >= 3.11 | `ade/nanobot/pyproject.toml:6` |
| 주요 의존성 | `anthropic`, `openai`, `mcp`, `agent-client-protocol`, `websockets`, `httpx`, `pydantic-settings`, `dulwich`(메모리 git), `sigstore`(업데이트 서명 검증), `typer` | `ade/nanobot/pyproject.toml:25-74` |
| WebUI | React + Vite + Radix UI (TypeScript/TSX) | `ade/nanobot/webui/package.json:1-40` |
| TUI | Bun + `@opentui/core` (TypeScript) | `ade/nanobot/tui/package.json:1-25` |

### 1.3 규모 (테스트 제외, `wc -l` 실측)
| 영역 | 파일 수 | LOC | 측정 기준 |
|---|---|---|---|
| Python 패키지 `nanobot/` | 526 | 148,293 | `*/tests/*`, `test_*` 제외 |
| └ `channels/` | 104 | 32,595 | |
| └ `webui/` (WebUI 백엔드, Python) | 87 | 27,802 | |
| └ `agent/` | 71 | 24,778 | |
| └ `providers/` | 43 | 17,283 | |
| └ `cli/` | 24 | 8,471 | |
| └ `session/` | 28 | 7,293 | |
| WebUI 프론트 `webui/src` | 493 | 104,726 | `*.test.*`, `tests/` 제외 |
| 채널별 WebUI 설정 UI (`nanobot/channels/*/webui`) | - | 3,359 | |
| TUI `tui/src` | 74 | 19,039 | `*.test.*` 제외 |
| 공유 이벤트 타입 `packages/client-events` | 7 | 599 | |
| (참고) 루트 `tests/` | - | 164,189 | 제외 대상, 비교용 |

→ Python ~148K + TS ~127K ≈ **27만 LOC**. "nano"라는 이름과 달리 실제 규모는 대형이다.

### 1.4 엔트리포인트
| 진입점 | 위치 | 설명 |
|---|---|---|
| `nanobot` 콘솔 스크립트 | `ade/nanobot/pyproject.toml:128-130` → `nanobot.cli.entry:main` | 설치 lease 획득 후 dispatch |
| `main()` | `ade/nanobot/nanobot/cli/entry.py:85` | `installation_access()` 락 안에서 `_dispatch()` 호출 (업데이트 중 실행 차단) |
| `_dispatch()` | `ade/nanobot/nanobot/cli/entry.py:107` | 인자 없으면 데스크톱 타깃/네이티브 TUI, `agent`면 `_run_agent`, 그 외 Typer `app()` |
| `nanobot agent` | `ade/nanobot/nanobot/cli/agent.py:58` | `-m`/`--classic` 없으면 네이티브 TUI(`agent.py:104`), 있으면 in-process 클래식 모드 |
| `nanobot gateway` | `ade/nanobot/nanobot/cli/commands.py:437-450` → `ade/nanobot/nanobot/cli/gateway_runtime.py:385,455` | 상주 게이트웨이(채널+WebUI+cron+에이전트 루프) |
| `nanobot webui` | `ade/nanobot/nanobot/cli/commands.py:434` | 게이트웨이 기동 후 브라우저 오픈 |
| `nanobot acp` | `ade/nanobot/nanobot/cli/commands.py:171-200` | Agent Client Protocol(stdio) 서버 — 에디터가 nanobot을 구동 |
| Python SDK `Nanobot` | `ade/nanobot/nanobot/nanobot.py:67` | `run()`/`run_streamed()`/`stream()` |
| `python -m nanobot` | `ade/nanobot/nanobot/__main__.py:1-4` | `entry.main` 재사용 |

---

## 2. 아키텍처 한 장 그림

```
 ┌──────────────────────────── 클라이언트 / 채널 ─────────────────────────────┐
 │ WebUI(React, webui/src)   TUI(Bun, tui/src)   Telegram  Discord  Slack ...  │
 │      │ ws://127.0.0.1:8765     │ ws + HTTP        │ polling/webhook, SDK     │
 │      ▼                          ▼                  ▼                         │
 │ WebSocketChannel(channels/websocket/runtime.py)   <Channel>Channel(runtime)  │
 │      └──────── BaseChannel._handle_message() ── is_allowed()/pairing ───────┘
 │                         (channels/base.py:316,367)                          │
 └──────────────────────────────────┬──────────────────────────────────────────┘
                                    │ InboundMessage (bus/events.py:35)
                                    ▼
                    ┌────────── MessageBus (bus/queue.py:18) ──────────┐
                    │ inbound: asyncio.Queue   outbound: asyncio.Queue │
                    └───────┬───────────────────────────────▲──────────┘
                            │ consume_inbound               │ publish_outbound
                            ▼                               │ (TurnDelivery)
   ┌──────────────── AgentLoop (agent/loop.py:223) ─────────┴─────────────┐
   │ run() → _dispatch_inbound → 세션별 FIFO 워커 → _dispatch_one          │
   │ _process_message: restore → compact → command → build → run → save   │
   │       │ ContextBuilder(agent/context.py:76): system prompt 조립       │
   │       │   identity.md + AGENTS/SOUL/USER.md + MEMORY.md + skills + MCP│
   │       ▼                                                              │
   │ ┌──── AgentRunner (agent/runner.py:307) ─────────────────────────┐   │
   │ │ while iteration < max_tool_iterations(기본 200):               │   │
   │ │   _request_model → LLMProvider.chat_stream_with_retry ─────────┼───┼──► LLM API
   │ │   if should_execute_tools: execute_tool_calls() ───┐           │   │   (Anthropic/OpenAI/
   │ │   else: finalize → return                           │           │   │    Bedrock/Azure/
   │ └─────────────────────────────────────────────────────┼───────────┘   │    Codex/Copilot/
   └───────┬────────────────────────────────────────────────┼─────────────┘    OpenAI-compat 40+)
           │ 상태 저장                                      ▼
           │                         ToolRegistry (agent/tools/registry.py:29)
           ▼                          ├ read_file/write_file/apply_patch/grep/rg ── execution/files.py
  SessionManager ─ SQLite(WAL)        │                                (workspace_policy)
  ~/.nanobot/sessions/<ws-id>/        ├ exec/exec_session ── shell.py ── (선택) bwrap/seatbelt
     sessions.sqlite3                 ├ web_search/web_fetch ── security/network.py (SSRF)
  MemoryStore: <ws>/memory/           ├ message/cron/subagent/local_trigger/generate_image
     MEMORY.md, history.jsonl,        ├ tool_search/call_tool ── MCP 도구 지연 노출
     wiki/ (+dulwich git)             └ mcp_<server>_<tool> ── MCPProvider (stdio/SSE/HTTP)
  Dream(cron 2h): history→MEMORY 정리

 게이트웨이 프로세스(cli/gateway_runtime.py:455)가 위 전부를 하나의 asyncio 루프에서 소유:
   agent loop task / channels.start_all / cron / local triggers / config watcher / health(18790)
```

---

## 3. 디렉토리/모듈 표

| 디렉토리 | 역할 | 대표 파일 |
|---|---|---|
| `nanobot/cli/` | Typer CLI, 게이트웨이 조립(composition root), TUI 런처, 원격 페어링 CLI | `entry.py`, `commands.py`, `agent.py`, `gateway_runtime.py`, `tui_launcher.py`, `remote.py` |
| `nanobot/bus/` | 채널↔에이전트 디커플링 비동기 큐, 이벤트 타입 | `queue.py:18`, `events.py:35,70` |
| `nanobot/agent/` | 에이전트 코어: 턴 오케스트레이션(loop), 모델/도구 루프(runner), 컨텍스트 조립, 메모리/Dream, 스킬, 서브에이전트, 훅, 플러그인 | `loop.py`, `runner.py`, `context.py`, `memory.py`, `dream.py`, `skills.py`, `plugins.py`, `subagent.py`, `hook.py` |
| `nanobot/agent/tools/` | 내장 도구(파일·셸·웹·MCP·cron·메시지·세션·서브에이전트), 로더/레지스트리/실행기 | `base.py`, `loader.py`, `registry.py`, `execution.py`, `shell.py`, `filesystem.py`, `mcp.py`, `tool_search.py` |
| `nanobot/providers/` | LLM 프로바이더 추상화와 구현(OpenAI-compat, Anthropic, Bedrock, Azure, Codex, xAI, Copilot), 라우팅, 폴백, Responses API 백엔드 | `base.py:395`, `registry.py:53,268`, `factory.py`, `routing.py`, `fallback_provider.py`, `openai_responses/` |
| `nanobot/session/` | SQLite 세션 저장소, 히스토리/디스플레이 히스토리, 복구, WebUI 턴 조율 | `sqlite_store.py`, `state.py`, `manager.py:507`, `location.py`, `recovery.py` |
| `nanobot/channels/` | 채널 패키지 19종(각자 `manifest.py`+`runtime.py`+`webui/`), 디스커버리, 매니저 | `base.py:30`, `registry.py`, `manager.py:99`, `websocket/runtime.py` |
| `nanobot/webui/` | WebUI 백엔드(HTTP/WS 라우트, 설정 API, MCP 프리셋, 원격 인스턴스, 토큰) | `inbound_commands.py`, `gateway_tokens.py`, `settings_*.py`, `remote_*.py`, `mcp.py` |
| `nanobot/execution/` | 실제 부작용 실행: 파일 IO, 프로세스 트리, 샌드박스 argv, 보호된 HTTP GET | `files.py:482`, `processes.py`, `sandbox.py:264`, `http.py` |
| `nanobot/security/` | 워크스페이스 접근 정책, SSRF 가드, 샌드박스 런처 해석 | `workspace_access.py`, `workspace_policy.py`, `network.py`, `sandbox_launcher.py` |
| `nanobot/config/` | pydantic-settings 스키마, 로더(`${VAR}` 치환), 경로 | `schema.py:535`, `loader.py`, `paths.py`, `home.py` |
| `nanobot/command/` | 슬래시 명령 라우터와 내장 명령(`/stop`, `/pairing`, `/dream-restore` 등), 사용자 셸(`!`) | `router.py`, `builtin.py`, `user_shell.py` |
| `nanobot/cron/`, `triggers/`, `goal/` | 예약 작업(jobs.json), 로컬 트리거 큐, 지속 목표(sustained goal) | `cron/service.py:189`, `triggers/local_runner.py`, `goal/assembly.py` |
| `nanobot/gateway/` | 게이트웨이 프로세스 수명(백그라운드/온디맨드), systemd/launchd 서비스 설치 | `runtime.py:251`, `service.py:42` |
| `nanobot/acp/` | Agent Client Protocol 서버(v1/v2) | `server.py:22`, `agent.py:56` |
| `nanobot/sdk/`, `nanobot.py` | Python SDK 파사드 | `nanobot.py:67` |
| `nanobot/pairing/` | 미승인 DM 발신자 페어링 코드 발급/승인 | `store.py`, `command.py` |
| `nanobot/skills/` | 번들 스킬(SKILL.md): clawhub, github, image-generation, memory, nanobot-document, skill-creator, summarize, tmux, weather | `skills/*/SKILL.md` |
| `nanobot/templates/` | 시스템 프롬프트 Jinja 템플릿, 워크스페이스 부트스트랩 파일(SOUL/USER/AGENTS/HEARTBEAT.md) | `templates/agent/identity.md` 등 |
| `nanobot/apps/cli/` | "CLI Apps" 카탈로그 설치/실행(예: gimp, obsidian CLI 래퍼) | `service.py`, `agent/tools/cli_apps.py` |
| `nanobot/update*.py`, `release*.py` | 자체 업데이터(서명된 릴리스 피드, sigstore 검증, 백업/복구) | `release_trust.py:15` |
| `webui/` | React WebUI 소스(빌드 결과는 `nanobot/web/dist/`로 휠에 포함) | `src/lib/nanobot-client.ts` |
| `tui/` | Bun 기반 네이티브 터미널 UI | `src/client/nanobot-client.ts` |
| `packages/client-events/` | WebUI/TUI 공용 와이어 이벤트 타입 | `*.ts` |

---

## 4. 핵심 실행 흐름

### 4.1 게이트웨이 조립 (composition root)
`_run_claimed_gateway()` (`ade/nanobot/nanobot/cli/gateway_runtime.py:455`)가 모든 런타임 객체를 만든다.

```
_run_claimed_gateway()
 ├ sync_workspace_templates(workspace)                     gateway_runtime.py:557
 ├ bus = MessageBus()                                      :558
 ├ provider_snapshot = build_provider_snapshot(config)     :585 부근 (providers/factory.py:263)
 ├ session_manager = SessionManager(workspace)             :588
 ├ cron = CronService(<ws>/cron/jobs.json)                 :602-603
 ├ tools = ToolRegistry(); MCPProvider.from_config(...)    :613,615
 ├ agent = AgentLoop.from_config(config, bus, ...,
 │          tool_registry=tools, context_builder=build_context_builder(config))   :624
 │     └ __init__ → _register_default_tools() → ToolLoader().load(ctx, tools)    loop.py:397,556,587
 ├ message_tool.set_send_callback(deliver_to_channel)      :654
 ├ channels = ChannelManager(...)                          :794
 └ run():                                                  :997
     ├ register_nanobot_op_tools (WebUI 켜진 경우)          :1014
     ├ await recovery.scan()  ← 중단된 턴 복구 먼저         :1021
     ├ task: _run_agent() = mcp_provider.connect(); agent.run()   :1027-1031,1055
     ├ task: channels.start_all()                          :1062
     └ task: local trigger 큐, config watcher, archive 유지보수, health server …
```

### 4.2 사용자 입력 → 응답 함수 체인 (WebUI 예)

```
[WebUI 브라우저] webui/src/lib/nanobot-client.ts  socket.send({type:"message", ...})
   │ WebSocket
   ▼
WebSocketChannel._connection_loop()                  channels/websocket/runtime.py:836
 → _dispatch_envelope() → WebUICommandRouter.dispatch()                 :899, :417
 → webui/inbound_commands.py: … → transport.webui_dispatch_message()   inbound_commands.py:368
 → WebSocketChannel.webui_dispatch_message()          websocket/runtime.py:462
 → BaseChannel._handle_message()                      channels/base.py:367
     ├ is_allowed(sender) 실패 → DM이면 페어링 코드 발송, False 반환   base.py:394-404
     └ bus.publish_inbound(InboundMessage)             base.py:423 → bus/queue.py:38
   ▼
AgentLoop.run()                                       agent/loop.py:1345
 → bus.consume_inbound() (1초 타임아웃 폴링, 유휴 시 만료 세션 압축)    :1355-1360
 → _dispatch_inbound(msg)                             :1389
     ├ 우선순위 명령(/stop 등)은 큐를 거치지 않고 inline 처리          :1401-1403
     └ _enqueue_session_message() → SessionInbox(세션키별 FIFO)       :1483
 → _run_session_queue(session_key) (세션별 워커 task)  :1491
 → _dispatch_one(msg)                                 :1539
     ├ 세션 락 + 동시성 게이트 획득                     :1577-1578
     ├ delivery = turn_delivery_factory.create(..., enable_stream=True)  :1590
     └ _process_message(msg, delivery=…)              :1777
         ├ stage "restore"  _restore_turn            :1875
         ├ stage "compact"  _compact_session         :1876
         ├ stage "command"  _dispatch_command (슬래시 명령이면 여기서 종료) :1877
         ├ scope = workspace_scopes.for_turn(...)   (restricted/full, 프로젝트 경로) :1880
         ├ stage "build"    _build_turn            :1887 → loop.py:2118
         │     runtime 선택, 히스토리 로드, 사용자 메시지 조기 persist
         ├ stage "run"      _run_turn              :1889 → loop.py:2226
         │     └ _run_agent_loop()                 :1091
         │          ├ RequestContext/WorkspaceScope ContextVar 바인딩       :1166-1172
         │          ├ transcript_builder = partial(context.build_transcript)  :1173
         │          └ self.runner.run(AgentRunSpec(max_iterations=200, concurrent_tools=True,…)) :1242
         ├ stage "save"     _persist_turn          :1899
         └ stage "respond"  _prepare_outbound      :1900
     └ delivery.complete(response) → bus.publish_outbound()  turn_delivery.py:330,366
   ▼
ChannelManager._dispatch_outbound_loop()             channels/manager.py:941
 → 진행/추론 이벤트 필터링 → _queue_outbound → channel.send()/send_delta()
   ▼
[WebUI] 스트리밍 delta / turn_end 이벤트 수신
```

스트리밍 delta는 최종 메시지와 별도로 `TurnDelivery._publish_event` → `bus.publish_event`로 흘러간다(`ade/nanobot/nanobot/agent/turn_delivery.py:434,466`).

### 4.3 AgentRunner 루프 (모델 ↔ 도구)

```
AgentRunner.run(spec)                                 agent/runner.py:404
 ├ messages = _initial_transcript_and_compaction(spec)   :416  (system + history + 현재 입력)
 ├ hook.before_run
 └ _run_core(spec, hook, messages, compaction)           :419,502
     while iteration+1 < max_iterations or followup or continuation:   :614
       ├ drain_inputs("before model call")  ← 턴 도중 들어온 사용자 메시지 주입  :630
       ├ repeated_command_notice (같은 셸 명령 반복 감지 시 내부 안내 주입)     :634
       ├ response = _request_model(...)                    :651
       │    └ _prepare_model_request(tools=spec.tools.get_definitions())
       │    └ kwargs.update(on_content_delta, on_thinking_delta, on_tool_call_delta) :1321
       │    └ _invoke_model → provider.chat_stream_with_retry(**kwargs)  :1334,1166
       ├ extract_reasoning → hook.emit_reasoning
       ├ if response.should_execute_tools:                 :682
       │    ├ assistant(tool_calls) 메시지 append, checkpoint("awaiting_tools")  :697
       │    ├ execute_tool_calls(spec.tools, response.tool_calls, concurrent=True) :774
       │    │     (agent/tools/execution.py:53)
       │    │     ├ _partition_tool_batches: concurrency_safe 도구만 묶어 gather   :330-354
       │    │     └ _execute_tool_call_inner:
       │    │          registry.prepare_call(JSON Schema 검증)  registry.py:126
       │    │          hook.before_execute_tool → tool.execute(**params)   execution.py:210
       │    │          에러면 with_tool_error_hint, SSRF/워크스페이스 위반 분류
       │    ├ settle_tool_results: role=tool 메시지 append + context_governor 정규화
       │    └ checkpoint("tools_completed") → continue
       └ else: finalize_content → 빈 응답이면 재시도, 아니면 최종 답변 반환   :800
     max_iterations 도달 시 _try_finalize_after_max_iterations (도구 없이 요약 요청) :1499
```

`should_execute_tools`는 tool_calls가 있고 `finish_reason`이 `tool_calls|function_call|stop`일 때만 참이다. `refusal`/`content_filter`/`error`로 끝난 응답에 붙은 tool call은 실행하지 않는다(`ade/nanobot/nanobot/providers/base.py:384-389`).

### 4.4 다른 진입 경로
| 경로 | 체인 |
|---|---|
| 네이티브 TUI | `agent()`(`cli/agent.py:104`) → `launch_tui()`(`cli/tui_launcher.py:76`) → `_ensure_gateway()`(`:426`)로 로컬 게이트웨이를 온디맨드 기동 → Bun TUI를 `subprocess.Popen`(`:152`)하고 `NANOBOT_TUI_API_URL`/`BOOTSTRAP_URL` 환경변수(`:120-125`)로 접속 정보 전달 → TUI는 WebUI와 같은 WS 프로토콜 사용 |
| 클래식 CLI(`-m`, `--classic`) | `_run_classic`(`cli/agent.py:210`) → 프로세스 내 `MessageBus()`(`:255`) + `AgentLoop.from_config`(`:271`) → `agent_loop.process_direct()`(`:351`, `agent/loop.py:2518`) |
| Python SDK | `Nanobot.run()/run_streamed()`(`nanobot.py:182,227`) → `self._loop.process_direct(...)`(`nanobot.py:179`) |
| ACP | `nanobot acp` → `serve()`(`acp/server.py:22`) → `NanobotAgent._turn()`(`acp/agent.py:158`) → `bot.run_streamed()`(`acp/agent.py:161`) |
| Cron/Heartbeat/Dream | `on_cron_job()`(`cli/gateway_runtime.py:656`): `job.id=="dream"`이면 `run_dream`(`:663-666`), `"heartbeat"`면 `HEARTBEAT.md`를 읽어 활성 작업이 있으면 에이전트 턴 실행(`:677-699`) |

---

## 5. LLM 연동

### 5.1 프로바이더 추상화
```
LLMProvider (ABC)                                   providers/base.py:395
  ├ chat(...)                @abstractmethod         :737-738
  ├ chat_stream(...)         기본구현 = chat() 후 단일 delta     :1075-1115
  ├ chat_stream_with_retry(...)  재시도/스트림 복구 래퍼          :1205
  ├ 재시도 정책: _CHAT_RETRY_DELAYS=(1,2,4), 429/5xx/timeout 마커,
  │   quota 소진(insufficient_quota 등) 429는 재시도 안 함        :398-451
  └ can_resume_conversation_state / supports_native_compaction  :612-624
LLMResponse.should_execute_tools                     :384
ToolCallRequest.to_openai_tool_call                  :117
```
에이전트 코어는 **OpenAI Chat Completions 형식의 메시지/도구 스키마**를 내부 표준으로 쓰고(`Tool.to_schema()` → `{"type":"function","function":{...}}`, `ade/nanobot/nanobot/agent/tools/base.py:150-159`), 각 프로바이더가 자기 API 형식으로 변환한다(예: Anthropic `_convert_messages`, `_convert_tools` — `ade/nanobot/nanobot/providers/anthropic_provider.py:132,437`).

### 5.2 백엔드와 지원 API
`_make_provider_core()`(`ade/nanobot/nanobot/providers/factory.py:52`)가 `ProviderSpec.backend` 값으로 구현 클래스를 고른다.

| backend | 클래스 | 근거 |
|---|---|---|
| `openai_codex` | `OpenAICodexProvider` (ChatGPT OAuth, Responses API + WebSocket) | `factory.py:71-79` |
| `xai_grok` | `XAIGrokProvider` (OAuth) | `factory.py:81-88` |
| `azure_openai` | `AzureOpenAIProvider` | `factory.py:90-99` |
| `github_copilot` | `GitHubCopilotProvider` (OAuth, `oauth_cli_kit`) | `factory.py:101-106` |
| `anthropic` | `AnthropicProvider` (`AsyncAnthropic`) | `factory.py:108-124`, `anthropic_provider.py:93,108` |
| `bedrock` | `BedrockProvider` (boto3, extra 의존성) | `factory.py:126-136` |
| 그 외 | `OpenAICompatProvider` (OpenAI SDK, Chat Completions/Responses 자동 선택) | `factory.py:137-150` |

- 지원 요청 형식: `chat_completions`, `responses`, `anthropic_messages`, `bedrock_converse`, `transcription` (`ade/nanobot/nanobot/providers/model_api.py:7-10`).
- 레지스트리 `PROVIDERS`에 **47개** 스펙 등록(`ade/nanobot/nanobot/providers/registry.py:268`, `name="…"` 47건 grep). OpenRouter/AiHubMix 같은 게이트웨이, OpenAI/Anthropic/Gemini/DeepSeek/Mistral/Groq/Zhipu/DashScope/Moonshot/MiniMax 등 호스티드, vLLM/Ollama/LM Studio/OVMS 같은 로컬 백엔드를 포함. 메타데이터 필드: `keywords`(모델명 매칭), `env_key`, `request_apis`, `is_gateway`, `is_local`, `detect_by_base_keyword`, `is_oauth`, `strip_model_prefix` 등(`registry.py:53-93`).
- 기본 모델: `anthropic/claude-opus-4-5`, 컨텍스트 윈도우 200,000 토큰, `max_tool_iterations=200`, `max_tool_result_chars=16,000` (`ade/nanobot/nanobot/config/schema.py:200,206,209,211`).
- **폴백**: `agents.defaults.fallback_models`가 있으면 `FallbackProvider`로 감싸 주 모델 실패 시 순차 대체(`ade/nanobot/nanobot/providers/factory.py:180-192`).

### 5.3 스트리밍
- 러너가 `on_content_delta`/`on_thinking_delta`/`on_tool_call_delta`/`on_stream_recover` 콜백을 kwargs에 주입(`ade/nanobot/nanobot/agent/runner.py:1292-1325`) → 훅(`hook.on_stream`) → `TurnDelivery` → 버스 이벤트 → 채널 `send_delta`.
- OpenAI-compat: `kwargs["stream"]=True`, `stream_options={"include_usage":True}`, 청크마다 idle timeout `asyncio.wait_for`(`ade/nanobot/nanobot/providers/openai_compat_provider.py:1672-1689`). reasoning 모델은 Responses API 스트림 경로 우선(`:1637-1651`).
- Anthropic: `self._client.messages.stream(**kwargs)`를 원시 이벤트 단위로 드레인(확장 thinking 중 text_stream 정지 대비), 최종 `get_final_message()`(`ade/nanobot/nanobot/providers/anthropic_provider.py:730-812`). 비스트림 호출이 "streaming is required"로 거절되면 스트림 경로로 자동 전환(`:689-719`).
- 스트림을 지원하지 않는 채널은 최종 메시지만 받는다. `BaseChannel.supports_streaming`은 설정 `streaming`이 켜져 있고 `send_delta`를 오버라이드한 경우만 참(`ade/nanobot/nanobot/channels/base.py:305-314`).

### 5.4 프롬프트 구성
`ContextBuilder.build_system_prompt()` (`ade/nanobot/nanobot/agent/context.py:102-158`)는 다음 조각을 `\n\n---\n\n`으로 이어 붙인다.

```
1. identity.md (워크스페이스 경로, OS/Python 런타임, platform_policy, 채널별 reply_format)  context.py:160-178
2. 부트스트랩 파일: <project>/AGENTS.md, <agent-ws>/SOUL.md, USER.md              :191-218
   (번들 템플릿과 동일하면 생략 → 토큰 절약)                                     :220-225
3. tool_contract.md (도구 사용 규약)                                              :119-121
4. "# Current Project" (프로젝트 경로가 에이전트 워크스페이스와 다를 때)            :123-129
5. memory/MEMORY.md (장기 기억, include_memory일 때)                              :131-137
6. "# Active Skills" (always=true 스킬 전문) + skills_section.md(나머지 스킬 요약)   :139-149
7. mcp_servers.md (연결된 MCP 서버 디렉터리)                                       :151-152
8. [Archived Context Summary] (세션 압축 요약)                                     :154-155
```
- `build_transcript()`는 `[system, *history, current]` 구조로 메시지를 만든다(`context.py:274-316`). 현재 사용자 메시지에는 런타임 컨텍스트 블록(시각, 워크스페이스 접근 모드 등)과 `$skill` 명시 호출 스킬 본문을 덧붙인다(`context.py:331-359`).
- Anthropic 경로는 system/마지막 메시지/도구 정의에 `cache_control` 마커를 넣어 프롬프트 캐싱을 쓴다(`anthropic_provider.py:476-505`). OpenAI-compat도 `_apply_cache_control`을 가진다(`openai_compat_provider.py:589-622`, 적용 조건은 스펙별 — 추정).
- 컨텍스트 초과 시 러너가 이미 본 히스토리를 요약(`consolidate_history` → `Consolidator.summarize_history`, `ade/nanobot/nanobot/agent/loop.py:1268-1274`, `ade/nanobot/nanobot/agent/memory.py:1174`)하고, 그래도 넘치면 읽지 않은 큰 도구 결과만 "더 작은 범위로 읽어라" 오류로 치환한다(`docs/architecture.md` "Context Budgets" 설명; 구현은 `agent/context_governance.py` — 세부 라인 미확인).

---

## 6. 도구 실행

### 6.1 도구 정의와 등록
- 계약: `Tool` ABC — `name`, `description`, `parameters`(JSON Schema), `execute(**kwargs)`, `read_only`, `exclusive`, `concurrency_safe = read_only and not exclusive`, `_scopes`(core/subagent), `enabled(ctx)`, `create(ctx)` (`ade/nanobot/nanobot/agent/tools/base.py:75-159`). 실패는 `ToolResult.error(...)`(str 하위 클래스, `is_error` 플래그) (`base.py:58-72`).
- 등록: `ToolLoader.load()`가 ① `nanobot/agent/tools/` 패키지의 모든 모듈을 `pkgutil.iter_modules`로 import해 `Tool` 하위 클래스를 자동 수집(`ade/nanobot/nanobot/agent/tools/loader.py:34-64`), ② `importlib.metadata.entry_points(group="nanobot.tools")` 외부 플러그인을 로드(`loader.py:66-87`). 내장 도구와 이름이 겹치는 플러그인은 건너뛴다(`loader.py:110-116`). `rg`가 있으면 `grep`/`find_files`를 제거(`loader.py:127-132`).
- 내장 도구 이름(각 `name` 프로퍼티 grep): `read_file`, `write_file`, `list_dir`, `apply_patch`, `grep`, `find_files`, `rg`, `exec`, `exec_session`, `list_exec_sessions`, `web_search`, `web_fetch`, `message`, `cron`, `subagent`, `generate_image`, `learn_about_runtime`, `local_trigger`, `run_cli_app`, `search_sessions`, `read_session`, `send_session_message`, `tool_search`, `call_tool` + MCP 래퍼 `mcp_<server>_<tool>`.
- 호출 전 검증: `ToolRegistry.prepare_call()`이 이름 조회(오타면 유사 이름 제안), JSON Schema 검증(강제 형변환 없음) 후 오류 문자열을 모델에 돌려준다(`ade/nanobot/nanobot/agent/tools/registry.py:126-164`).
- **MCP 도구 지연 노출**: 실행 시 `tool_view()`가 MCP 도구가 있으면 `_RunTools`로 감싸, MCP 도구 스키마를 직접 노출하지 않고 `tool_search`/`call_tool` 두 게이트웨이 도구로만 접근하게 한다(`ade/nanobot/nanobot/agent/tools/tool_search.py:23-28,100-130`). 도구가 많은 MCP 서버를 붙여도 프롬프트 크기가 커지지 않는다.

### 6.2 셸 실행 (`exec`)
```
ExecTool.execute(command, working_dir, timeout, shell, login, yield_time_ms, …)   agent/tools/shell.py:259
 └ _prepare_command()                                               :354
     ├ access = current_tool_workspace(restrict_to_workspace, sandbox…)   :362
     ├ restricted이면 working_dir이 워크스페이스 밖일 때 거부              :384-400
     ├ restricted이면 _guard_command(): allow/deny 정규식, 내부 URL, ../ 탐지  :402-409, :596
     ├ _build_env(): HOME/LANG/TERM/PYTHONUNBUFFERED + allowed_env_keys만 전달   :550-594
     └ sandbox 설정 시 build_sandbox_argv("bwrap"|"seatbelt", …)          :436-468
 └ _execute_session() → ExecSessionManager.start(…)  (yield 후 세션 유지 가능)  :298-331
       → execution/processes.py: start_new_session=True, 종료 시 os.killpg  processes.py:103,39
```
- 하드코딩 deny 패턴: `rm -rf`, `del /f`, `rmdir /s`, `format`, `mkfs/diskpart`, `dd if=`, `> /dev/sd`, `shutdown/reboot`, fork bomb, 그리고 `history.jsonl`/`.dream_cursor` 직접 쓰기 차단(`ade/nanobot/nanobot/agent/tools/shell.py:194-212`).
- **주의**: 이 deny/allow 검사는 `_guard_command` 안에 있고, `_guard_command`는 `access.restrict_to_workspace`일 때만 호출된다(`shell.py:402-409`). 즉 **Full Access 모드에서는 정규식 필터도 적용되지 않는다**("Full access is an explicit trust decision" 주석, `shell.py:399-401`).
- `exec`는 `exclusive=True`라서 병렬 배치에 섞이지 않는다(`shell.py:255-257`). 기본 최대 실행 3600초, 유휴 300초(`ade/nanobot/nanobot/agent/tools/shell_config.py:12-18`).

### 6.3 파일 접근
- 파일 도구 어댑터는 직접 경로를 열지 않고 `WorkspaceFiles`의 스코프된 연산을 요청한다(`ade/nanobot/nanobot/execution/files.py:482`). `_read_path()`는 `resolve_allowed_path(path, workspace, allowed_root, extra_allowed_roots=[media, extra_read_dirs, skill roots])`로 허용 루트를 검사(`files.py:533-549`), `edit_target()`은 쓰기 허용 루트/파일만 허용(`files.py:551-560`).
- 메모리 비공개 세션에서는 `exclude_file_paths(SOUL/USER/memory)`로 개인 기억 파일 접근을 막는다(`ade/nanobot/nanobot/agent/loop.py:1190-1195`, `context.py:96-100`).

### 6.4 샌드박스 / 권한 / 승인 모델
| 계층 | 내용 | 근거 |
|---|---|---|
| 워크스페이스 접근 모드 | 턴 단위 `WorkspaceScope.access_mode ∈ {restricted, full}` (WebUI 채팅별 선택 가능) | `ade/nanobot/nanobot/security/workspace_access.py:9,64-71` |
| 기본값 | 스키마 기본 `restrict_to_workspace=False`, 단 **새 프로필**은 `for_new_profile()`이 True로 설정 | `ade/nanobot/nanobot/config/schema.py:476,578-583` |
| OS 샌드박스(선택) | `tools.exec.sandbox = "bwrap"`(Linux) / `"seatbelt"`(macOS). 기본 빈 문자열 = 미사용 | `shell_config.py:21`, `ade/nanobot/nanobot/execution/sandbox.py:264` |
| bwrap 구성 | `--new-session --die-with-parent`, `/usr` 등 ro-bind, `--tmpfs /tmp`, **워크스페이스 부모 디렉터리를 tmpfs로 가려 config(~/.nanobot) 은닉**, 워크스페이스만 rw bind, media ro | `sandbox.py:38-76` (특히 `:61,68-71`) |
| 네트워크 | bwrap은 `--unshare-net` 미사용, seatbelt는 `(allow network*)` → **샌드박스 안에서도 네트워크 자유** | `sandbox.py:174-175,187` |
| Windows | 샌드박스 설정해도 경고 후 비샌드박스 실행 | `shell.py:436-441` |
| SSRF | 루프백/RFC1918/CGNAT/링크로컬(169.254 메타데이터) 차단, `tools.ssrfWhitelist`로만 예외 | `ade/nanobot/nanobot/security/network.py:14-19,54` |
| 도구 오류 분류 | SSRF·워크스페이스 위반은 "재시도 금지" 힌트로 바꿔 모델에 반환, 반복 위반 에스컬레이션 | `ade/nanobot/nanobot/agent/tools/execution.py:24-43,281-320` |
| **인간 승인(HITL)** | 도구 호출 단위 승인 프롬프트는 **없음**. `AgentHook.before_execute_tool` 확장점은 있으나 기본 승인 훅 없음. ACP 서버에서도 `request_permission` 사용처 없음(grep 0건) | `ade/nanobot/nanobot/agent/hook.py:128`, `acp/agent.py` |

즉 nanobot의 권한 모델은 **"사전 정책(워크스페이스 경계 + 선택적 OS 샌드박스 + 정규식 필터 + SSRF 가드)"** 이며, Claude Code/Codex CLI 류의 "도구 호출마다 사용자 승인" 모델이 아니다. 대신 채널 접근 자체를 allowlist/페어링으로 통제한다(§8, §10).

---

## 7. 상태·메모리·세션 저장

### 7.1 세션: SQLite
- 위치: `SessionLocation`이 `<runtime-dir>/sessions/<workspace-id>/`를 만든다. 세션 루트가 워크스페이스 안이면 거부(에이전트가 셸로 자기 세션 DB를 건드리지 못하도록), 디렉터리 권한 `0o700`(`ade/nanobot/nanobot/session/location.py:22-50`). 기본 홈은 `~/.nanobot`(`ade/nanobot/nanobot/config/home.py:18-19`).
- 파일: `sessions.sqlite3`(`ade/nanobot/nanobot/session/sqlite_store.py:172-173`), `PRAGMA journal_mode = WAL`(`:287`).
- 스키마(v1~v6 마이그레이션, `sqlite_store.py:60-135`):

| 테이블 | 용도 |
|---|---|
| `sessions` | key, metadata(JSON), `provider_state`(Responses API 이어쓰기 상태), revision, generation, title, preview |
| `messages` | (session_key, position) → record JSON — **모델 히스토리** |
| `checkpoints` | 진행 중 턴의 runtime checkpoint (게이트웨이 재시작 후 복구용) |
| `pending_inputs` | 턴 도중 도착한 후속 입력 |
| `history_heads`/`history_turns`/`history_entries` | **디스플레이 히스토리**(WebUI 표시용, 모델 컨텍스트와 분리) |
| `session_archives` | 보관된 세션 |

- 체크포인트: 러너가 `awaiting_tools`/`tools_completed` 단계마다 `_emit_checkpoint`(`ade/nanobot/nanobot/agent/runner.py:697-711,754-766`) → `AgentLoop._checkpoint_turn`(`loop.py:1041`)으로 저장. 게이트웨이 재기동 시 `RecoveryCoordinator.scan()`(`gateway_runtime.py:1021`)이 중단된 턴을 "Continue" 가능 상태로 재구성.

### 7.2 장기 기억: 워크스페이스 파일 + git
`MemoryStore`(`ade/nanobot/nanobot/agent/memory.py:70-100`):

```
<workspace>/
├ SOUL.md, USER.md, AGENTS.md, HEARTBEAT.md   ← 부트스트랩/정체성 (templates/에서 동기화)
└ memory/
   ├ MEMORY.md          ← 상주 기억: 매 시스템 프롬프트에 삽입 (context.py:131-137)
   ├ history.jsonl      ← 저널: 세션 압축 요약이 append (config/paths.py:8)
   ├ .cursor, .dream_cursor                     (config/paths.py:9-10)
   └ wiki/              ← 필요 시 읽는 위키 (utils/gitstore.py:24)
   + dulwich 기반 GitStore로 버전 관리 (memory.py:99, utils/gitstore.py:59)
```

흐름:
```
세션이 컨텍스트 예산 초과/유휴
 → Consolidator.archive_session / summarize_history      memory.py:1116,1174
 → MemoryArchiver.archive (LLM 요약)                      memory.py:774
 → MemoryStore.append_history(summary) → history.jsonl     memory.py:264
주기적(cron "dream", 기본 2시간: DreamConfig.interval_h=2, schema.py:76-77)
 → run_dream(loop)                                         agent/dream.py:25
     build_dream_prompt()로 미처리 저널 범위 수집
     loop.process_direct(prompt, ephemeral=True, tools=build_dream_tools())
        └ 제한된 도구: read_file + apply_patch/write_file (쓰기는 skills/, memory/wiki,
          MEMORY.md/SOUL.md/USER.md만)                     memory.py:539-577
     성공 시 dream cursor 전진, diff 있으면 git auto_commit  dream.py:53-70
```
`/dream-restore` 명령으로 git 기록에서 메모리를 되돌릴 수 있다(`ade/nanobot/nanobot/command/builtin.py:400-415` 부근).

### 7.3 기타 저장소
| 데이터 | 위치 | 근거 |
|---|---|---|
| 설정 | `~/.nanobot/config.json` (원자적 교체 저장, 기존 파일 모드 유지) | `ade/nanobot/nanobot/config/loader.py:164-196`, `ade/nanobot/nanobot/utils/file_io.py:14-35` |
| Cron 작업 | `<workspace>/cron/jobs.json` | `gateway_runtime.py:602` |
| 페어링 | `<data-dir>/pairing.json` (코드 TTL 600초) | `ade/nanobot/nanobot/pairing/store.py:3,26,30` |
| MCP OAuth 토큰 | `<data-dir>/auth/mcp.json` (chmod 600) | `ade/nanobot/nanobot/agent/tools/mcp_oauth.py:96-97,207` |
| Agent Plugin 활성 마커 | `_plugin_data_dir(...)/enabled` (chmod 600) | `ade/nanobot/nanobot/agent/plugins.py:475-500` |

---

## 8. 채널/클라이언트

### 8.1 채널 계약과 디스커버리
- 각 채널은 `nanobot/channels/<name>/` 자기완결 패키지: `manifest.py`(의존성 없는 `ChannelPlugin` 디스크립터 — `runtime="module:Class"` 문자열, 설정 스펙, WebUI 설정 UI 경로), `runtime.py`(`BaseChannel` 구현), `webui/`(설정 화면 TSX), `tests/` (`ade/nanobot/nanobot/channels/plugin.py:22-41`, 예: `ade/nanobot/nanobot/channels/telegram/manifest.py:7-40`).
- `discover_plugins()`가 `pkgutil.iter_modules`로 패키지를 훑고 디스크립터만 로드, 활성 채널만 실제 SDK를 import(`ade/nanobot/nanobot/channels/registry.py`의 `discover_plugins`/`discover_enabled`). 외부 entry point 채널 플러그인은 없음(entry point는 `nanobot.tools`만, grep 결과).
- `BaseChannel` 주요 메서드: `start/stop/send/send_delta/send_reasoning_delta/is_allowed/_handle_message` (`ade/nanobot/nanobot/channels/base.py:30-442`).
- `ChannelManager`: 채널 생성·시작(`start_all`, `manager.py:654`), 아웃바운드 디스패처(`_dispatch_outbound_loop`, `:941`), 스트림 delta 병합(`_coalesce_stream_deltas`, `:1099`), 재시도 송신(`_send_with_retry`, `:1152`).

### 8.2 채널 목록 (패키지 19개)
`dingtalk, discord, email, feishu, linear, matrix, mattermost, mochat, msteams, napcat, qq, signal, slack, telegram, websocket, wecom, weixin, whatsapp, whatsapp_agent`

| 채널 | 연결 방식 | 근거 |
|---|---|---|
| Telegram | `python-telegram-bot`, `mode: polling`(기본) 또는 `webhook`(127.0.0.1:8081) | `channels/telegram/runtime.py:16,455-471` |
| Discord | `discord.py` `discord.Client` (Gateway WS) | `channels/discord/runtime.py:30,85` |
| Slack | `slack_sdk` Socket Mode | `channels/slack/runtime.py:8-12` |
| WhatsApp | `neonize`(whatsmeow 바인딩) 직접 연결, 레거시 bridge 설정은 거부/이관 | `channels/whatsapp/runtime.py:48-53,69` |
| Signal | signal-cli 데몬 HTTP(JSON-RPC) 모드 | `channels/signal/runtime.py:299` |
| Email | `imaplib`/`smtplib` | `channels/email/runtime.py:3,6` |
| WebSocket(WebUI/TUI) | `websockets` 서버 + aiohttp 바이너리 HTTP | `channels/websocket/runtime.py:370,666` |

### 8.3 WebUI/TUI 프로토콜
- WebSocket 서버 기본: `host=127.0.0.1`, `port=8765`, `websocket_requires_token=True`, `allow_from=["*"]`, `streaming=True` (`ade/nanobot/nanobot/channels/websocket/runtime.py:194-207`). `0.0.0.0`/`::` 바인딩인데 token/tokenIssueSecret/trustedProxyAuth가 없으면 설정 검증 실패(`:298-311`).
- 인증: 정적 `token` 또는 `token_issue_path`에서 단기 토큰(기본 TTL 300초) 발급, 발급 요청은 `Authorization: Bearer <token_issue_secret>` 요구(`runtime.py:172-192`). 게이트웨이 프로세스별 토큰 저장소 `GatewayTokenStore`(`ade/nanobot/nanobot/webui/gateway_tokens.py:17`).
- 프레임: JSON envelope `{type: "message"|"new_chat"|"fork_chat"|"attach"|"set_workspace_scope"|"webui_request"|"transcribe_audio"|…}` (클라이언트 `ade/nanobot/webui/src/lib/nanobot-client.ts:731,871,882,974,1039`). 서버 → 클라이언트는 `event: "message"|"turn_end"|delta…` (`nanobot-client.ts:1171`). 공용 타입은 `packages/client-events/`.
- TUI는 별도 프로토콜 없이 같은 게이트웨이의 WebUI API/WS를 쓴다(`ade/nanobot/tui/src/client/nanobot-client.ts`, 런처가 `NANOBOT_TUI_API_URL`·`BOOTSTRAP_URL`·`BOOTSTRAP_SECRET` 전달, `cli/tui_launcher.py:120-142`).
- 원격 인스턴스: `nanobot remote pair`는 "No public WebUI or relay" — 시스템 SSH 클라이언트로 원격 nanobot에 접속, WebUI 자격증명만 읽음(`ade/nanobot/nanobot/cli/remote.py:16`, `ade/nanobot/nanobot/webui/remote_ssh.py:1-5`).
- 에디터 통합: ACP(stdio) — `--allow-client-mcp` 없으면 클라이언트가 보낸 MCP 서버를 거부(`ade/nanobot/nanobot/acp/agent.py:69`).
- 프로세스 간 통신 정리: 게이트웨이 ↔ 클라이언트 = WebSocket/HTTP(로컬 TCP 또는 `unix_socket_path`), 채널 ↔ 에이전트 = 같은 프로세스 내 `asyncio.Queue`(MessageBus). 별도 IPC 브로커 없음.

---

## 9. 확장 (플러그인/스킬/MCP)

| 확장 수단 | 구조 | 근거 |
|---|---|---|
| **MCP 클라이언트** | `tools.mcpServers.<name>` = `{type: stdio|sse|streamableHttp, command, args, env, cwd, url, headers, auth: "oauth", tool_timeout, enabled_tools}`. 타입 생략 시 `command`→stdio, URL이 `/sse`로 끝나면 sse, 아니면 streamableHttp 자동 판별 | `ade/nanobot/nanobot/config/schema.py:430-444`, `ade/nanobot/nanobot/agent/tools/mcp.py:1057-1068` |
| MCP 수명 | 애플리케이션 소유: `MCPProvider.from_config` → `connect()` → `aclose()` (루프 밖) | `mcp.py:1449,1474,1551`, `gateway_runtime.py:1027-1033` |
| MCP 노출 | 도구 `mcp_<server>_<tool>`, 리소스 `mcp_<server>_resource_<n>`, 프롬프트 `mcp_<server>_prompt_<n>` 래퍼. 실제 모델에는 `tool_search`/`call_tool`로 지연 노출 | `mcp.py:778,902,963`, `tool_search.py:100-130` |
| MCP 보안 | HTTP/SSE URL은 연결 전 `validate_url_target`(SSRF) 검사, 요청마다 재검증. OAuth 토큰은 설정 밖 저장 | `mcp.py:1073-1082`, `mcp_oauth.py:96-97` |
| MCP 서버 측 | 외부 리스너 없음. `register_nanobot_op_tools`가 "gateway operations" 네임스페이스(`rename_session`)를 내부 MCP 형식 도구로 등록할 뿐 | `ade/nanobot/nanobot/webui/mcp.py:1,112-113` |
| **Skills** | `SKILL.md`(YAML frontmatter: name, description, metadata.nanobot{always, requires.bins, os}) 디렉터리. 우선순위: 프로젝트 `.agents/skills` → 워크스페이스 `skills/` → 공유 `~/.agents/skills` → Agent Plugin → 내장 | `ade/nanobot/nanobot/agent/skill_sources.py:66-78`, 예 `ade/nanobot/nanobot/skills/tmux/SKILL.md:1-4` |
| 스킬 로딩 | `always=true`는 전문 삽입, 나머지는 요약만(점진적 공개), 메시지에 `$skill`로 명시하면 그 턴에 본문 주입 | `ade/nanobot/nanobot/agent/skills.py:370-384`, `context.py:139-149,346-352` |
| **Agent Plugin (v1)** | `<workspace>/plugins/<name>/plugin.json` (`$schema = agent-plugins.org/schemas/1.0.0/plugin.schema.json`), 스킬+MCP 서버 번들, `extensions."dev.nanobot"`(displayName, permissions 등) | `ade/nanobot/nanobot/agent/plugins.py:16-17,79-97,223-252` |
| 플러그인 무결성 | 활성화 시 패키지 전체의 SHA-256 fingerprint를 마커에 기록. 내용이 바뀌면 자동 비활성화 | `plugins.py:196-220,475-520` |
| 도구 플러그인 | `entry_points(group="nanobot.tools")` (레거시 "Error:" 접두 호환 래퍼) | `ade/nanobot/nanobot/agent/tools/loader.py:66-87,136` |
| 훅 | `AgentHook`: before/after_run, before_iteration, on_stream, before/after_execute_tool, on_execute_tool_error, finalize_content 등 | `ade/nanobot/nanobot/agent/hook.py:69-171` |
| 채널 | 패키지 추가 방식(내장 디렉터리에 패키지 기여) | `docs/channel-package-guide.md`, `channels/registry.py` |
| 프로바이더 | `ProviderSpec` 추가 + 스키마 필드, 필요 시 구현 클래스 | `providers/registry.py:53` |
| CLI Apps | 설치된 CLI 래퍼를 `run_cli_app` 도구로 호출, 설치기가 skills-only Agent Plugin 생성 | `ade/nanobot/nanobot/agent/tools/cli_apps.py:1-40`, `docs/architecture.md` Extension Points |
| 서브에이전트 | `subagent` 도구 → `SubagentManager.spawn`, `scope="subagent"` 도구 세트로 별도 런 | `ade/nanobot/nanobot/agent/subagent.py:214,593,672` |

---

## 10. 보안 관점

### 10.1 비밀 관리
- `config.json`에 API 키 평문 저장 가능. `ProviderConfig.api_key`는 `repr=False`(로그 노출 방지)뿐(`ade/nanobot/nanobot/config/schema.py:281`). 공식 문서도 "Plain Text Config"를 Known Limitation으로 명시(`ade/nanobot/SECURITY.md:247-253`).
- 완화책: `"apiKey": "${ANTHROPIC_API_KEY}"` 형식 환경변수 참조(`ade/nanobot/nanobot/config/loader.py:212,216-235`), `NANOBOT_` 접두 환경변수 + `__` 중첩 구분자로 전체 설정 주입(`schema.py:787-789`).
- OAuth 프로바이더(Codex, xAI) 자격증명은 별도 토큰 저장소에 두고 `save_config`가 키를 config에 쓰지 않도록 필터(`loader.py:176-190`).
- 셸 도구는 호스트 환경변수를 상속하지 않음(HOME/LANG/TERM + `allowed_env_keys`만) → 에이전트가 `env`로 API 키를 훔치기 어렵게 함(`shell.py:550-594`). 단 `login=True`면 사용자 프로파일이 로드될 수 있음(docstring `:551-557`).
- 업데이트: 릴리스 승인 서명을 sigstore로 검증(GitHub 워크플로 신원 정책)(`ade/nanobot/nanobot/release_trust.py:15-29`).

### 10.2 원격 접근
- 게이트웨이 health `127.0.0.1:18790`, WebUI `127.0.0.1:8765`가 기본(`schema.py:424-425`, `websocket/runtime.py:195-196`).
- 와일드카드 바인딩은 인증 없으면 기동 거부(`websocket/runtime.py:298-311`).
- Docker 부트스트랩은 `host=0.0.0.0` + 무작위 `token_issue_secret`(또는 `NANOBOT_WEB_TOKEN`)을 생성하고 콘솔에 출력(`ade/nanobot/nanobot/cli/docker_bootstrap.py:21-32`). compose는 `8765:8765`를 **모든 호스트 인터페이스**에 공개, health는 127.0.0.1로 제한(`ade/nanobot/docker-compose.yml`). 컨테이너는 `cap_drop: ALL` + `no-new-privileges`, 단 bwrap 사용 시 `SYS_ADMIN`·seccomp/apparmor unconfined 필요(`ade/nanobot/docker-compose.bwrap.yml`).
- 채널 접근 통제: `is_allowed` = `allowFrom`에 `*` → 전부 허용, 정확 일치 ID, 또는 페어링 승인(`ade/nanobot/nanobot/channels/base.py:316-332`). `allowFrom` 미설정 채널의 미승인 DM은 페어링 코드(TTL 600초)를 받음(`manager.py:393-408`, `pairing/store.py:26`).

### 10.3 위험 지점
| # | 위험 | 근거 / 비고 |
|---|---|---|
| R1 | **도구 호출 단위 사람 승인이 없다.** 채널에서 허용된 발신자는 곧 셸 실행 권한을 가진 사용자다. 메신저 계정 탈취나 프롬프트 인젝션(웹페이지·이메일·MCP 결과)이 곧바로 `exec`로 이어질 수 있다 | §6.4 |
| R2 | Full Access 모드에서는 deny 정규식조차 적용되지 않는다. restricted 모드의 정규식 필터도 문서상 "obvious dangerous patterns"만 막는 수준이다 | `shell.py:399-409`, `SECURITY.md:254` |
| R3 | OS 샌드박스는 opt-in이며 켜도 네트워크가 열려 있다(데이터 유출 경로). Windows는 샌드박스 미지원 | `sandbox.py:174-187`, `shell.py:436-441` |
| R4 | 스키마 기본값 `restrict_to_workspace=False`. 새 프로필만 True이므로, 구버전에서 이어온 설정이나 수작업 config는 무제한일 수 있다 | `schema.py:476,578-583` |
| R5 | WebSocket `allow_from=["*"]`가 기본이다. 인증은 토큰에 전적으로 의존한다 | `websocket/runtime.py:206` |
| R6 | `/pairing approve`를 처리하는 `cmd_pairing`에 별도의 관리자 권한 검사가 보이지 않는다. 이미 허용된 발신자라면 다른 발신자를 승인할 수 있을 가능성 **(추정: 라우터 수준 제한 코드를 찾지 못함)** | `ade/nanobot/nanobot/command/builtin.py:418-428`, `pairing/command.py:33-41` |
| R7 | WebUI "사용자 셸"(`_user_shell` 메타) 경로는 `ExecTool.execute_to_completion`으로 사용자가 직접 셸을 실행한다(모델 개입 없음). WebUI 토큰이 유출되면 원격 셸이 된다 | `ade/nanobot/nanobot/command/user_shell.py:18,50`, `shell.py:289` |
| R8 | stdio MCP 서버와 Agent Plugin의 MCP는 임의 로컬 명령 실행이다. SSRF 가드 대상이 아니다(`.agent/security.md` 명시). 플러그인은 fingerprint 고정으로 사후 변조만 감지한다 | `plugins.py:196-220` |
| R9 | 설정 파일 권한을 강제로 600으로 만들지 않는다(`write_text_atomic`은 기존 모드만 유지). 세션 디렉터리는 700으로 만든다 | `utils/file_io.py:14-26`, `session/location.py:36-37` |

긍정적인 방어도 꽤 많다. SSRF 가드는 DNS 피닝 transport로 매 리다이렉트마다 재검증한다(`security/network.py:250,337`). 세션 DB는 워크스페이스 밖에 두도록 강제한다. 에이전트가 메모리 저널을 직접 수정하지 못하게 deny 패턴을 둔다. 거절·필터링된 응답에 붙은 tool call은 실행하지 않는다(`base.py:384-389`). 설치 lease가 있어 업데이트 중에는 실행이 차단된다(`cli/entry.py:85-104`).

---

## 11. 특징·장단점, 다른 에이전트 도구와 구별되는 점

### 11.1 특징
1. **채널 중심 상주 런타임**: 하나의 게이트웨이 프로세스가 19개 메신저 채널, WebUI, TUI, cron, heartbeat, Dream을 asyncio 하나로 묶는다. "IDE 옆 코딩 에이전트"가 아니라 **24시간 떠 있는 개인 비서**에 가까운 설계다.
2. **자체 LLM 루프와 광범위한 프로바이더**: 외부 CLI 에이전트에 위임하지 않는다. AgentRunner가 직접 tool-calling 루프를 돌리고, 47개 프로바이더 스펙과 7개 백엔드, 폴백 체인을 지원한다.
3. **세션 내구성**: SQLite WAL, 단계별 checkpoint, 게이트웨이 재시작 후 RecoveryCoordinator로 이어가기, 턴 도중 들어온 메시지 주입(pending inputs)을 갖췄다.
4. **두 층 기억 구조**: 모델 히스토리와 표시용 히스토리를 분리한다. 장기 기억은 MEMORY.md(상주)·history.jsonl(저널)·wiki 세 갈래이며, Dream(주기적 LLM 정리)이 git 커밋으로 버전을 관리한다. `/dream-restore`로 되돌릴 수 있다.
5. **표준 기반 확장**: Agent Skills(SKILL.md, `.agents/skills`), Agent Plugins(agent-plugins.org 스키마), MCP(stdio/SSE/HTTP + OAuth), ACP(에디터 통합)를 모두 지원한다. MCP 도구는 `tool_search`/`call_tool`로 지연 노출해 프롬프트 팽창을 막는다.
6. **운영 기능**: 서명 검증 자체 업데이터, systemd/launchd 서비스 설치, SSH 기반 원격 인스턴스 페어링, LLM 사용량 기록, Langfuse 연동을 제공한다.

### 11.2 장점
- 채널 패키지가 manifest + runtime + 설정 UI + 테스트로 자기완결되어 있어 기여 단위가 명확하다.
- 정책·실행이 게이트웨이(Python)에 모여 있다. WebUI/TUI는 얇은 클라이언트로 유지된다(`AGENTS.md` "Keep execution and policy in the Python gateway").
- 보안 경계가 코드로 문서화되어 있다(`.agent/security.md`, `docs/architecture.md` Security Boundaries). SSRF 방어는 다른 개인 에이전트보다 정교한 편이다.

### 11.3 단점
- **"nano"와 거리가 먼 규모**(Python 148K + TS 127K LOC). 읽기 진입 장벽이 높고, 업데이터 관련 파일만 20개 이상이다(`nanobot/update_*.py`).
- 승인 기반 HITL이 없어 "허용된 사용자 = 셸 사용자"라는 신뢰 모델을 받아들여야 한다. 메신저 노출과 프롬프트 인젝션 조합의 위험이 크다.
- OS 샌드박스가 opt-in이고 네트워크를 격리하지 않는다. Windows에서는 격리가 없다.

### 11.4 다른 에이전트 도구와 비교
| 비교 축 | nanobot | Claude Code / Codex CLI 류 | OpenClaw 류 개인 비서 (추정 비교) |
|---|---|---|---|
| 주 사용 형태 | 상주 게이트웨이 + 메신저/WebUI | 터미널 세션 단위 코딩 | 상주 게이트웨이 + 메신저 |
| 루프 | 자체 Python AgentRunner | 자체 루프 | 자체 루프 |
| 승인 | 없음(정책 기반) | 도구별 승인/모드 | 다양 |
| 격리 | 워크스페이스 정책 + 선택적 bwrap/seatbelt(네트워크 개방) | OS 샌드박스(seatbelt/landlock 등) 기본 제공 경향 | 다양 |
| 기억 | MEMORY.md + 저널 + Dream(git) | 프로젝트 메모 파일 중심 | 파일/DB |
| 확장 | MCP·Skills·Agent Plugin·ACP | MCP·Skills·플러그인 | Skills/플러그인 |

(비교 열의 타 도구 정보는 이 저장소 코드에서 확인한 것이 아니므로 **추정**이다.)

---

### 부록: 핵심 함수 체인 요약 (한 줄)
```
Channel._handle_message → MessageBus.publish_inbound → AgentLoop.run → _dispatch_inbound
→ _run_session_queue → _dispatch_one → _process_message → (_build_turn → _run_turn → _run_agent_loop)
→ AgentRunner.run → _run_core → _request_model → LLMProvider.chat_stream_with_retry
→ execute_tool_calls → ToolRegistry.prepare_call → Tool.execute → (loop) → finalize
→ _persist_turn → TurnDelivery.complete → MessageBus.publish_outbound
→ ChannelManager._dispatch_outbound_loop → Channel.send / send_delta
```
