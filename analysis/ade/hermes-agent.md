# hermes-agent 코드 분석 (NousResearch)

- 대상: `ade/hermes-agent` (NousResearch/hermes-agent), HEAD `d569a99e` (2026-12-14 커밋)
- 분석일: 2026-12-14
- 범위: 핵심 경로(에이전트 루프, LLM 연동, 학습 루프, 도구 실행, 영속화)는 코드 레벨로 읽었고, 나머지는 디렉토리 표로 정리했다.
- 표기: 모든 근거는 `ade/hermes-agent/<path>:<line>` 형식이다. 코드에서 직접 확인하지 못한 내용은 **(추정)** 으로 표시했다.

---

## 1. 개요

| 항목 | 내용 |
|---|---|
| 목적 | Nous Research의 "self-improving" 개인 AI 에이전트. 하나의 에이전트 코어(`AIAgent`)를 CLI, TUI, Electron 데스크톱, 웹 대시보드, ACP 에디터, 메시징 게이트웨이가 공유한다 (`ade/hermes-agent/AGENTS.md:12`). README는 이것을 "built-in learning loop"(경험에서 스킬 생성, 사용 중 개선, 메모리 넛지, 세션 검색)가 있는 에이전트로 소개한다 (`ade/hermes-agent/README.md:19`). |
| 라이선스 | MIT, Copyright (c) 2025 Nous Research (`ade/hermes-agent/LICENSE:1-3`, `ade/hermes-agent/pyproject.toml:17`) |
| 언어 | Python ≥3.11,<3.15 (`ade/hermes-agent/pyproject.toml:15`) 코어 + TypeScript/TSX(Electron 데스크톱, Ink TUI, Vite 웹 대시보드) + 소량의 Rust(Tauri 부트스트랩 인스톨러 `apps/bootstrap-installer/src-tauri`) |
| 규모 (테스트 제외) | 8,468 파일 / 약 2.37M 라인. Python 3,919 파일 1.286M, TS 3,026 파일 658K, TSX 1,102 파일 306K, JS 242 파일 60K, CSS 98 파일 39K, Shell 68 파일 12K, Rust 13 파일 8K. (`tests/`, `tests-js/`, `test_*.py`, `*.test.ts(x)`, `node_modules` 제외하고 라인 수 집계. 데스크톱 i18n 사전 파일만 80K 라인이고 `apps/desktop/electron/main.ts` 한 파일이 17,429 라인이다.) |
| 테스트 규모 | 참고로 테스트 파일은 약 13.4K개, 2.8M 라인으로 본 코드보다 크다 (동일 스크립트로 집계). |
| 엔트리포인트 | `hermes = hermes_cli.main:main`, `hermes-agent = agent.legacy_cli:main`, `hermes-acp = acp_adapter.entry:main` (`ade/hermes-agent/pyproject.toml:610-613`). 그 외 `run_agent.py:main` (`ade/hermes-agent/run_agent.py:1549`), 연구용 `batch_runner.py`, `trajectory_compressor.py`(fire CLI). |
| 구성 | (1) 에이전트 코어 `run_agent.py` + `agent/`, (2) 도구 `tools/` + 실행 백엔드 `terminal_backends/` + 승인 `approval/`, (3) CLI `cli.py` + `hermes_cli/`, (4) 메시징 게이트웨이 `gateway/` + `plugins/platforms/*`, (5) TUI(Ink) `ui-tui/` + JSON-RPC 백엔드 `tui_gateway/`, (6) 데스크톱 `apps/desktop`(Electron 44, React 19; `ade/hermes-agent/apps/desktop/package.json:149,195`), (7) 웹 대시보드 `web/`(Vite+React), (8) ACP 서버 `acp_adapter/`, (9) 영속화 `persistence/`(SQLite), (10) cron/kanban, (11) 연구용 trajectory 파이프라인. |

설계 철학 두 가지가 코드 전반을 지배한다 (`ade/hermes-agent/AGENTS.md:18-24`).
- **대화 단위 프롬프트 캐싱은 신성불가침**: 과거 컨텍스트 변경, 툴셋 교체, 메모리 재로딩, 시스템 프롬프트 재빌드를 대화 도중 하지 않는다. 유일한 예외는 컨텍스트 압축이다.
- **코어는 좁은 허리**: 모든 모델 도구가 매 API 호출에 실리므로 코어 도구 추가 기준이 높다. 새 기능은 CLI 명령+스킬, 서비스 게이트 도구, 플러그인으로 들어온다.

---

## 2. 아키텍처 한 장 그림

```
 ┌──────────────────────────── 클라이언트 / 채널 ─────────────────────────────┐
 │ hermes (prompt_toolkit CLI)  hermes --tui (Ink/Node)  Desktop (Electron)     │
 │ cli.py HermesCLI             ui-tui/  ──WS JSON-RPC─┐  apps/desktop ──┐      │
 │      │                       web/ dashboard /chat ──┤                 │      │
 │      │                       ACP editors (stdio JSON-RPC) acp_adapter/│      │
 │      │                       Telegram/Discord/Slack/... plugins/platforms/*  │
 │      │                       OpenAI 호환 HTTP gateway/platforms/api_server*  │
 └──────┼──────────────────────────────┬───────────────────────────────────────┘
        │                              ▼
        │                 gateway/ (GatewayRunner, 세션 권한자)
        │                 tui_gateway/ (JSON-RPC 메서드/이벤트)
        ▼                              │
 ┌─────────────────────── 에이전트 코어 (동기 루프) ──────────────────────────┐
 │ run_agent.py: AIAgent (믹스인 조립)  →  agent/conversation_loop.py          │
 │   build_turn_context → [begin_iteration → assemble_api_request →            │
 │    build_api_request → perform_api_call → check_api_response →              │
 │    normalize_model_response → run_tool_round | finish_text_response]* →     │
 │   finalize_turn → (background review 스레드: 스킬/메모리 학습)             │
 │                                                                             │
 │ 시스템 프롬프트 agent/system_prompt.py (stable/context/volatile 3 tier)    │
 │ 압축 agent/context_compressor*.py (보조 LLM 요약)                           │
 └───────┬───────────────────────────────┬─────────────────────────┬──────────┘
         ▼                               ▼                         ▼
 ┌─ LLM 연동 ───────────────┐  ┌─ 도구 ─────────────────────┐ ┌─ 상태/학습 저장 ───────┐
 │ chat_completion_helpers  │  │ agent/tool_executor.py      │ │ persistence/sqlite     │
 │ transports/{chat_compl., │  │  INLINE(todo,memory) /      │ │  state.db (sessions,   │
 │  anthropic,codex,bedrock}│  │  delegate / context-engine /│ │  messages, FTS5)       │
 │ providers/ + plugins/    │  │  memory-provider / registry │ │ ~/.hermes/memories/    │
 │  model-providers/* (37)  │  │ tools/calls.py → registry   │ │  MEMORY.md, USER.md    │
 │ OpenRouter, Nous Portal, │  │ tools/* (terminal,file,     │ │ ~/.hermes/skills/      │
 │ Anthropic, Codex, Bedrock│  │  browser,web,mcp__*,...)    │ │  <cat>/<skill>/SKILL.md│
 │ + 외부 ACP/codex 런타임  │  │ approval/ (gate, smart LLM) │ │  .usage.json, ledger   │
 └──────────────────────────┘  │ terminal_backends/ (local,  │ │ trajectory_samples.jsonl│
                               │  docker,ssh,modal,daytona,  │ └────────────────────────┘
                               │  vercel_sandbox,device)     │
                               └─────────────────────────────┘
 확장: hermes_cli/plugins*.py (hooks/ctx), skills/ + optional-skills/, MCP 클라이언트 tools/mcp/
 연구: batch_runner.py → AIAgent(save_trajectories) → JSONL → trajectory_compressor.py
```

---

## 3. 디렉토리/모듈 표

라인 수는 테스트 제외 소스(py/ts/tsx/js/css/sh/rs) 기준.

| 디렉토리 | 파일 | LOC | 역할 |
|---|---:|---:|---|
| `run_agent.py` 등 루트 .py | 37 | 15.9K | `AIAgent` 파사드(`run_agent.py`), `cli.py`(HermesCLI), `batch_runner.py`, `trajectory_compressor.py`, `toolset_distributions.py`, 호환 shim(`model_tools.py`, `hermes_state.py`, `toolsets.py`) |
| `agent/` | 538 | 186K | 에이전트 코어. 턴 루프(`conversation_loop.py`, `turn_*.py` 40여 개), 프롬프트(`system_prompt.py`, `prompt_builder.py`), 트랜스포트(`transports/`), 압축(`context_compressor*.py`, `conversation_compression*.py`), 학습(`background_review.py`, `curator.py`, `learning_*.py`), 메모리 매니저, 크리덴셜 풀, 리댁션(`redact*.py`), 서브에이전트(`subagents/`) |
| `tools/` | 287 | 88.7K | 모델 도구. `registry.py`(등록/디스패치), `calls.py`(한 번의 툴콜 경로), `schemas.py`(tools[] 생성), `toolsets.py`, 각종 도구(terminal, file, browser, web, skills, memory, session_search, delegate, code_execution, mcp/) |
| `terminal_backends/` | 51 | 19K | terminal 도구 실행 환경: local, docker, ssh, modal, managed_modal, daytona, vercel_sandbox, device + 프로세스 레지스트리 |
| `approval/` | 42 | 10.8K | 위험 명령 승인 게이트, smart(보조 LLM) 판정, 스킬/메모리 write approval, 위협 패턴 |
| `persistence/` | 182 | 57.9K | 백엔드 중립 저장 계약(Protocol) + `sqlite/` 구현(`state.db`) |
| `session_rules/` | 18 | 5.3K | 앱/스토리지 공통 순수 세션 규칙 |
| `providers/` | 3 | 2.3K | `ProviderProfile` ABC + 레지스트리 (프로필 자체는 `plugins/model-providers/`) |
| `plugins/` | 308 | 83.7K | 번들 플러그인: `model-providers/`(37), `platforms/`(21 메신저), browser, memory(로더), context_engine, kanban, image_gen 등 |
| `plugin-catalog/` | 3,067 yaml | - | 외부 플러그인 카탈로그 매니페스트 |
| `gateway/` | 458 | 158K | 메시징 게이트웨이 `GatewayRunner`, 플랫폼 어댑터 베이스, OpenAI 호환 api_server, 세션/전달/페어링/권한 |
| `tui_gateway/` | 139 | 56.3K | TUI/데스크톱/대시보드가 쓰는 JSON-RPC 백엔드(WS/stdio) |
| `ui-tui/` | 405 | 87.8K | Ink(React for CLI) 기반 TUI 렌더러 |
| `apps/desktop/` | 3,603 | 850K | Electron 데스크톱 앱 (i18n 사전 80K 포함) |
| `apps/shared/`, `apps/docs/`, `apps/bootstrap-installer/` | 58/74/31 | 17.8K/6.4K/9.8K | 공유 TS(게이트웨이 계약 OpenRPC), Fumadocs 문서, Tauri 인스톨러 |
| `web/` | 196 | 59K | 웹 대시보드(Vite+React) |
| `acp_adapter/` | 22 | 7K | ACP(Agent Client Protocol) 서버 — 에디터 연동 |
| `hermes_cli/` | 1,005 | 382K | `hermes` 서브커맨드 전체: 설정, 모델/인증, 플러그인 로더, 게이트웨이 관리, 대시보드 서버, CLI 믹스인, kanban DB, 업데이트 |
| `cron/` | 70 | 24.2K | 스케줄러(`tick()`), 작업 저장소, kanban 디스패처 |
| `skills/` / `optional-skills/` | 50 / 189 | 8.6K / 66.2K | 번들 스킬(SKILL.md 43개) / 설치형 선택 스킬 (두 곳 합쳐 SKILL.md 185개) |
| `browser/` | 16 | 5.8K | Chromium/Lightpanda 런처, CDP 세션, 실 프로필 |
| `speech/` | 45 | 14K | TTS/STT, 음성 모드, wake word |
| `bots/` | 21 | 5.9K | Bot Mode DM 체인/릴레이 |
| `pm/` | 60 | 20.3K | 자체 패키지 매니저(venv, node_modules, 툴 바이너리 락) |
| `evals/` | 187 | 25.7K | 라이브 모델 A/B, 프로브 하니스 |
| `scripts/` | 316 | 87.2K | `check`, 테스트 러너, code_health, CI 스크립트 |
| `hermes_platform/`, `utils/`, `hermes_agent/` | 19/10/7 | 2.7K/2.4K/0.7K | 호스트 사실/실행파일 리졸버, 공용 유틸, 호환 import finder |
| `docker/`, `nix/` | 9 | 1.4K | 컨테이너/Nix 패키징 |

---

## 4. 핵심 실행 흐름

### 4.1 진입점별 호출 체인

```
[CLI]  hermes → hermes_cli.main:main (hermes_cli/main.py:3155)
         → cmd_chat (hermes_cli/main.py:1460) → cli.HermesCLI (cli.py:893, 19개 믹스인)
         → CLIAgentSetupMixin: self.agent = AIAgent(...) (hermes_cli/cli_agent_setup_mixin.py:701)
         → CLIChatTurnMixin: self.agent.run_conversation(user_message=..., conversation_history=...,
                                stream_callback=..., task_id=self.session_id) (hermes_cli/cli_chat_turn_mixin.py:567)

[Gateway] 플랫폼 어댑터(plugins/platforms/<name>) → BasePlatformAdapter.handle_message
         (gateway/platforms/base.py:1755, :3780)
         → GatewayInboundMixin._handle_message (gateway/run_inbound.py:1363)
         → TurnRunner (gateway/run_turn_runner.py:312) → agent.run_conversation(api_message, **kwargs)
           (gateway/run_turn_runner.py:1234)

[TUI/Desktop/Dashboard] Ink/Electron ──WS /api/ws JSON-RPC── 프로필의 gateway owner
         (tui_gateway/AGENTS.md:7-30) → 세션 권한자 → AIAgent.run_conversation
```

### 4.2 AIAgent 구성

- `AIAgent`는 14개 믹스인을 합친 파사드다: `ClientLifecycleMixin, StreamDeliveryMixin, ... TurnFacadeMixin, VisionMessagePrepMixin, ReasoningParamsMixin` (`ade/hermes-agent/run_agent.py:216-220`).
- 생성자는 ~60개 키워드(크리덴셜, 라우팅, 콜백 20여 종, 세션 컨텍스트, 예산, 크리덴셜 풀 등)를 받아 그대로 `agent.agent_init.init_agent`에 위임한다 (`ade/hermes-agent/run_agent.py:238-295`). `max_iterations` 기본값은 `sys.maxsize`(무제한, 서브에이전트와 공유) (`ade/hermes-agent/run_agent.py:243`).
- 여러 메서드는 `_forward("모듈", "함수")`로 분리된 모듈에 지연 위임된다. 예: `_interruptible_api_call`, `_interruptible_streaming_api_call` → `agent.chat_completion_helpers` (`ade/hermes-agent/run_agent.py:1294-1295`).
- `chat(message)`는 `run_conversation(...)["final_response"]`만 돌려주는 단순 인터페이스다 (`ade/hermes-agent/agent/turn_facade.py:251-253`).

### 4.3 한 턴의 함수 호출 체인

```
AIAgent.run_conversation                          agent/turn_facade.py:42
 ├─ cancel_background_review_for_live_turn()      (진행 중 리뷰 포크를 펜스/취소, :65)
 ├─ admit_durable_turn_lease()                    (세션 턴 리스, agent/turn_facade_lease.py)
 └─ conversation_loop.run_conversation            agent/conversation_loop.py:1819
     └─ _run_conversation_turn                    agent/conversation_loop.py:1658
         ├─ build_turn_context(...)               agent/turn_context.py:1260  (:1711에서 호출)
         │    ├─ 시스템 프롬프트 복원/빌드 (_restore_or_build_system_prompt, conversation_loop.py:814)
         │    ├─ 메모리 넛지 카운터 tick → should_review_memory (turn_context.py:1374)
         │    └─ 사용자 메시지 영속화, pre_llm_call 플러그인 훅
         ├─ _turn_without_loop()                  :1624 (pre_llm_call veto / codex_app_server 런타임)
         ├─ play_prelude()                        agent/turn_scripted_prelude.py:57
         └─ while allows_another_model_call():    :1763  (agent/iteration_budget.py:60)
              begin_iteration                     agent/turn_iteration_prep.py:354
              prepare_iteration                   agent/turn_iteration_prep.py:144 (skill 넛지 카운터 +1, :166)
              route_change_offload                agent/turn_proactive_prune.py:60
              assemble_api_request                agent/turn_request_assembly.py:133
              run_preflight_gate                  agent/turn_preflight_gate.py:20 (압축 필요 시 continue)
              _run_api_retry_loop                 :1584
                 ├ nous_rate_limit_guard
                 ├ build_api_request              agent/turn_api_request.py:186
                 ├ perform_api_call               agent/turn_api_call.py:72
                 │   └ run_llm_execution_middleware → (stream) _interruptible_streaming_api_call
                 │                                  또는 relay_llm.execute(_interruptible_api_call)
                 ├ check_api_response             agent/turn_response_check.py:94
                 └ except → handle_api_error      agent/turn_api_error.py:54 (재시도/폴백/압축)
              apply_retry_restarts                agent/turn_iteration_prep.py:442
              normalize_model_response            agent/turn_response_intake.py:170
              if tool_calls: run_tool_round       agent/turn_tool_round.py:50
              else:          finish_text_response agent/turn_final_response.py:179
         └─ _finalize_from_state → finalize_turn  agent/turn_finalizer.py:684
              ├─ trajectory 저장 (save_trajectories일 때, :770-771)
              ├─ skill_review_due 평가 (:823)
              └─ _mirror_turn_to_memory (:636) → 외부 메모리 sync → _spawn_background_review
```

- 각 페이즈는 `_run_phase`가 페이즈 함수 시그니처를 `inspect`로 읽어 `_LoopState`에서 이름이 같은 필드만 주입하고, 반환된 verdict dataclass의 필드를 다시 state에 복사하는 방식으로 연결된다. `action`(`return`/`break`/`continue`/`fallthrough`)으로 제어 흐름을 결정한다 (`ade/hermes-agent/agent/conversation_loop.py:1563-1581`). 즉, 한 함수 안의 거대한 while 루프를 페이즈 파일 40여 개로 쪼개면서도 지역 변수 공유 의미를 유지한다.
- 루프는 전부 동기식이며 인터럽트 체크, 예산, 1회 grace 호출을 가진다 (`ade/hermes-agent/agent/AGENTS.md:23-38` 의사코드).
- 메시지는 OpenAI 포맷(`role: system|user|assistant|tool`)이고 reasoning은 `assistant_msg["reasoning"]`에 저장된다 (`ade/hermes-agent/agent/AGENTS.md:48-49`).

### 4.4 도구 라운드 (run_tool_round)

```
run_tool_round                                    agent/turn_tool_round.py:50
 ├ validate_tool_calls (agent/turn_tool_validation.py)   잘못된 이름/잘린 인자 처리
 ├ expand_local_tool_batches, _cap_delegate_task_calls, _deduplicate_tool_calls (:94-100)
 ├ 무효 이름 툴콜에는 에러 tool 결과를 붙이고 실행에서 제외 (:127-139)
 ├ _flush_messages_to_session_db(...)  ← "persist-before-execute" (:141-163)
 │     실패 시 툴을 실행하지 않고 턴 종료(session_persistence_failed)
 ├ maybe_prepare(...)  다음 압축 요약을 툴 실행 중 미리 작성 (:179-180)
 └ agent._execute_tool_calls(...)                 (:182) → run_agent.py:1367
      ├ 1개: _execute_tool_calls_sequential
      └ N개: _plan_tool_batch_segments → parallel-safe 구간은 병렬, 나머지는 순차 (run_agent.py:1377-1391)
           → agent/tool_executor.py
               _resolve_sequential_dispatch (:1703) 우선순위:
                 1) INLINE_TOOL_EXECUTORS (todo, memory 등 에이전트 상태가 필요한 도구, :1710)
                 2) delegate_task → agent._dispatch_delegate_task
                 3) context-engine 도구 → context_compressor.handle_tool_call
                 4) memory-provider 도구 → _memory_manager.handle_tool_call
                 5) 그 외 → tools.calls.handle_function_call (:1748, tools/calls.py:388)
               _dispatch_authorized_once (:684)  공통 정책:
                 hosted_tool_refusal → toolset scope → plugin pre_tool_call(veto/modify)
                 → 압축 마커가 섞인 인자 차단 → tool_guardrails.before_call → 실행
```

- "persist-before-execute": 파괴적 도구가 Hermes를 재시작시켜도 재개 시 실행된 블록이 보이도록, 툴콜 assistant 행을 DB에 먼저 쓰고 나서 도구를 실행한다 (`ade/hermes-agent/agent/turn_tool_round.py:57-60, 141-163`).
- `handle_function_call`은 인자 coercion → 레거시 별칭 → hosted 거부 → Tool Search 브리지(`tool_search`/`tool_describe` 인라인, `tool_call` 언랩) → 미들웨어 → `registry.dispatch` 순서다 (`ade/hermes-agent/tools/calls.py:388-428`).
- `registry.dispatch`는 비동기 핸들러를 `run_async()`로 브리지하고 모든 예외를 `{"error": ...}` JSON으로 바꾼다 (`ade/hermes-agent/tools/registry.py:1014-1030`).

---

## 5. LLM 연동

### 5.1 프로바이더 추상화 (2계층)

1. **ProviderProfile (무엇에 연결하나)** — `providers/base.py`의 dataclass. `name`, `api_mode`(기본 `chat_completions`), `env_vars`, `base_url`, `auth_type`(`api_key|oauth_device_code|oauth_external|external_process|aws_sdk|plugin-defined`), `supports_streaming`, `auth_handler`, `refresh_credential`, `classify_api_error`, 비전 지원 등 (`ade/hermes-agent/providers/base.py:206-260`). 훅 메서드 `prepare_messages`, `build_extra_body`, `build_api_kwargs_extras`, `default_reasoning_config`를 오버라이드한다 (`ade/hermes-agent/providers/base.py:440-467`).
   - 프로필 자체는 플러그인이다: `plugins/model-providers/<name>/` (번들 37개: openrouter, nous, anthropic, openai-codex, bedrock, vertex, deepseek, xai, ollama-cloud, lmstudio, custom 등) + 사용자 `$HERMES_HOME/plugins/model-providers/` (`ade/hermes-agent/providers/README.md:20-26`).
   - 레지스트리: `register_provider` (`ade/hermes-agent/providers/__init__.py:159`), `get_provider_profile` (`:252`), 번들/엔트리포인트 디스커버리 (`:811`, `:965`, `:1004`).
   - **Nous Portal**: `NousProfile`, `base_url="https://inference-api.nousresearch.com/v1"`, `auth_type="oauth_device_code"` (`ade/hermes-agent/plugins/model-providers/nous/__init__.py:11, 75, 84`).
   - **OpenRouter**: `OpenRouterProfile` — 세션 기반 sticky 라우팅 키, OpenAI 속도 티어(`-fast`/`-flex`)를 `provider.only` 엔드포인트 핀으로 변환, Anthropic 모델의 thinking 비활성 가능 여부 테이블 등 (`ade/hermes-agent/plugins/model-providers/openrouter/__init__.py:18-60, 217`).
2. **ProviderTransport (어떤 wire 포맷인가)** — api_mode 하나의 데이터 경로(`convert_messages → convert_tools → build_kwargs → normalize_response`)만 담당한다. 클라이언트 생성, 스트리밍, 크리덴셜, 캐싱, 인터럽트, 재시도는 AIAgent 쪽 책임이다 (`ade/hermes-agent/agent/transports/base.py:1-4, 12-41`).
   - 등록된 api_mode: `chat_completions` (`ade/hermes-agent/agent/transports/chat_completions.py:723`), `anthropic_messages` (`ade/hermes-agent/agent/transports/anthropic.py:144`), `codex_responses` (`ade/hermes-agent/agent/transports/codex.py:1044`), `bedrock_converse` (`ade/hermes-agent/agent/transports/bedrock.py:90`). 플러그인도 `register_transport`로 자체 방언을 추가할 수 있다 (`ade/hermes-agent/agent/transports/__init__.py:21-54`).
   - AIAgent는 `_get_transport()`로 모드별 트랜스포트를 캐시한다 (`ade/hermes-agent/agent/vision_message_prep.py:178-187`).

추가로 **외부 에이전트를 모델처럼 쓰는 경로**가 있다.
- `ACPClient`: 외부 에이전트 CLI와 짧은 ACP 세션을 열어 대화 전체를 한 프롬프트로 보내고 텍스트 청크를 모아 OpenAI 클라이언트 모양으로 돌려준다. `external_process` 프로바이더의 베이스다 (`ade/hermes-agent/agent/acp_client.py:1-12`).
- `codex_app_server` api_mode: 턴 전체를 `codex app-server` 서브프로세스(JSON-RPC over stdio)가 돌리고 Hermes 도구 일부를 stdio MCP 서버로 노출한다 (`ade/hermes-agent/agent/conversation_loop.py:1624-1655`, `ade/hermes-agent/agent/transports/codex_app_server.py:1-5`, `ade/hermes-agent/agent/transports/hermes_tools_mcp_server.py:1-5`). 기본 경로는 아니고 opt-in이다.

### 5.2 요청 빌드와 툴콜 포맷

- `_build_api_kwargs_for_mode`가 api_mode에 따라 `_build_anthropic_kwargs` / `_build_bedrock_kwargs` / `_build_codex_kwargs` / `_build_chat_completions_kwargs`로 분기한다 (`ade/hermes-agent/agent/chat_completion_helpers.py:1494-1511`).
- 내부 표준은 OpenAI function calling이다. 도구 스키마는 `{"name","description","parameters"}`로 등록되고 (`ade/hermes-agent/tools/registry.py:778-799`, 스키마 검증), Anthropic은 `convert_tools_to_anthropic`로 `input_schema`로 변환한다 (`ade/hermes-agent/agent/transports/anthropic.py:56-59`).
- 응답은 모두 `NormalizedResponse(content, tool_calls: list[ToolCall], finish_reason, reasoning, usage, provider_data)`로 정규화된다. `ToolCall`은 `id, name, arguments(JSON 문자열), provider_data`이고, 기존 코드 호환을 위해 `tc.function.name` 접근을 property로 흉내낸다 (`ade/hermes-agent/agent/transports/types.py:16-43, 62-88`). Codex `call_id`/`response_item_id`, Gemini `thought_signature` 같은 재생(replay) 데이터는 `provider_data`에 들어간다.
- 툴 결과는 `{"role":"tool","name":..,"tool_call_id":..,"content":..}` 행으로 붙는다 (`ade/hermes-agent/agent/turn_tool_round.py:128-136`). 모든 핸들러는 JSON 문자열을 반환하며, 이미지를 넘기는 도구만 `{"_multimodal": True, ...}` 봉투를 쓴다 (`ade/hermes-agent/tools/AGENTS.md:18-22`).
- 도구 노출: `get_tool_definitions(enabled_toolsets, disabled_toolsets, ...)` (`ade/hermes-agent/tools/schemas.py:102`). 기본 묶음 `_HERMES_CORE_TOOLS`(web_search, terminal, read_file, patch, skills_*, browser_exec, memory, session_search, execute_code, delegate_task, cronjob_manage, kanban_* 등) (`ade/hermes-agent/tools/toolsets.py:33-53`)와 `TOOLSETS` 딕셔너리 (`ade/hermes-agent/tools/toolsets.py:91`). 도구가 아주 많을 때는 Tool Search 브리지(`tool_search`/`tool_describe`/`tool_call`)로 지연 노출한다 (`ade/hermes-agent/hermes_cli/config_defaults.py:1928-1931`, `ade/hermes-agent/tools/calls.py:423-428`).

### 5.3 스트리밍

- `_should_stream`: 디스플레이 소비자가 없어도 liveness를 위해 기본적으로 스트리밍한다. `acp://` base_url, 프로필 `supports_streaming=False`, opt-in하지 않은 external_process 프로바이더는 비스트리밍 (`ade/hermes-agent/agent/turn_api_call.py:46-69`).
- `interruptible_streaming_api_call`: codex_responses → codex 패스스루, bedrock → `_BedrockStream`, 그 외 → 크로스턴 stale-stream 서킷브레이커 확인 후 `_StreamingCall(...).run()` (`ade/hermes-agent/agent/chat_completion_helpers.py:3893-3906`).
- `_StreamingCall._call_chat_completions`: content/reasoning/refusal/reasoning_details 파트를 따로 누적하고, 툴콜 델타는 `_ToolCallAccumulator`가 모은다. 폭주(runaway) 스트림 감시, llama.cpp 프롬프트 진행률, httpx 세부 타임아웃(connect/read/write/pool)을 적용한다 (`ade/hermes-agent/agent/chat_completion_helpers.py:2934-2990`). 툴콜이 섞인 턴에서는 텍스트 델타 콜백을 억제한다 (`ade/hermes-agent/agent/chat_completion_helpers.py:3894-3896`).
- 비스트리밍 호출은 별도 워치독(stale timeout)을 가진 `interruptible_api_call`이다 (`ade/hermes-agent/agent/chat_completion_helpers.py:1253`).
- 모델 응답과 사용자의 `/steer`/redirect가 경합하면, 응답을 버리고 교정된 메시지로 재시작한다 (`ade/hermes-agent/agent/turn_api_call.py:154-163`).

### 5.4 프롬프트 구성

- `build_system_prompt_parts`가 3개 캐시 tier로 조립한다 (`ade/hermes-agent/agent/system_prompt.py:774-837`).
  - **stable**: 정체성(SOUL.md 또는 기본 identity), 도움말 가이던스, 모델별 가이던스, 자동 로드(pinned) 스킬, 코딩 브리프
  - **context**: 호출자 `system_message`, 프로젝트 컨텍스트 파일(AGENTS.md, `.hermes.md`/`HERMES.md`, `.cursorrules` 등), 워크스페이스 스냅샷
  - **volatile**: 스킬 인덱스, MEMORY.md/USER.md 블록, 외부 메모리 프로바이더 블록, 플러그인 섹션, 활성 프로필 줄, 타임스탬프, 런타임 환경 힌트
  - 순서를 stable → context → volatile로 두어 longest-prefix 캐시가 변하지 않는 앞부분을 재사용하게 한다. 프롬프트는 `agent._cached_system_prompt`에 캐시되고 압축 후에만 다시 빌드된다 (`ade/hermes-agent/agent/system_prompt.py:840-849`).
- 컨텍스트 파일은 시작 시 CWD에서만 읽고 크기를 제한한다 (`CONTEXT_FILE_MAX_CHARS = 20_000`, `ade/hermes-agent/agent/prompt_builder.py:1043`). 프롬프트 인젝션 패턴이 걸리면 내용 대신 `[BLOCKED: ...]`로 바꾼다. 단, 사용자 본인 HERMES_HOME의 SOUL.md는 경고만 한다 (`ade/hermes-agent/agent/prompt_builder.py:87-113`).
- 대화 중 주입이 필요한 내용(스킬 슬래시 명령, 하위 디렉토리 AGENTS.md 힌트)은 시스템 프롬프트가 아닌 user 메시지나 tool 결과로 넣는다. 역할 교대(role alternation)를 엄격히 지키며 `/steer`만 tool 결과 뒤 user 행으로 허용된다 (`ade/hermes-agent/agent/AGENTS.md:57-71`).
- 프롬프트 캐시 마커 배치는 공백 정규화, 고아 툴콜 정리, 서로게이트 제거 뒤에 해야 행 바이트가 턴마다 같아진다. 그래서 `assemble_api_request`의 "ORDER IS LOAD-BEARING" 주석이 있다 (`ade/hermes-agent/agent/turn_request_assembly.py:138-140`, 마커 구현 `ade/hermes-agent/agent/prompt_caching.py:59-121`).
- 컨텍스트 압축: 보조(auxiliary) 모델이 중간 턴을 요약하고 head/tail은 보호한다. 툴 출력 가지치기를 먼저 해 LLM 호출 없이 줄인다 (`ade/hermes-agent/agent/context_compressor.py:1-2`). 에이전트 압축 임계는 50%(설정 가능), 게이트웨이 세션 위생 임계는 85% (`ade/hermes-agent/agent/AGENTS.md:83-84`).

---

## 6. 학습 루프 (스킬·메모리 자기 개선)

README가 말하는 "closed learning loop"의 실제 구현은 **턴 종료 후 백그라운드 리뷰 포크**, **skill_manage 도구**, **유휴 시 curator**, **시스템 프롬프트의 스킬 인덱스/메모리 블록** 네 부분으로 이루어진다. 별도 학습 모델이나 가중치 업데이트는 없다. 학습 결과물은 전부 파일(SKILL.md, MEMORY.md, USER.md)이다.

### 6.1 트리거 (언제)

두 개의 카운터가 있다 (`ade/hermes-agent/agent/review_signals.py:1-10`).

| 카운터 | 증가 지점 | 임계 | 리셋 |
|---|---|---|---|
| `_turns_since_memory` (사용자 턴 수) | 턴 시작 시 `_tick_memory_nudge` (`ade/hermes-agent/agent/turn_context.py:873-882`, 호출 `:1374`) | `memory.nudge_interval` 기본 10 (`ade/hermes-agent/agent/agent_init.py:1117, 1151`, `ade/hermes-agent/hermes_cli/config_defaults.py:1265`) | 임계 도달 시, 또는 `memory` 도구 사용 시 (`ade/hermes-agent/agent/tool_executor.py:742-743`) |
| `_iters_since_skill` (툴 호출 반복 수) | 매 반복 `prepare_iteration` (`ade/hermes-agent/agent/turn_iteration_prep.py:165-167`) | `skills.creation_nudge_interval` 기본 10 (`ade/hermes-agent/agent/agent_init.py:1189-1193`) | `skill_manage` 사용 시 (`ade/hermes-agent/agent/tool_executor.py:744-745`), 리뷰 발동 후 (`ade/hermes-agent/agent/turn_finalizer.py:929-930`) |

- 스킬 리뷰 판정: `skill_review_due` = 간격>0, 카운터≥간격, `skill_manage`가 사용 가능 (`ade/hermes-agent/agent/review_signals.py:33-40`). finalizer가 턴마다 한 번 평가한다 (`ade/hermes-agent/agent/turn_finalizer.py:823`).
- 발동 조건: 최종 응답이 있고, 인터럽트되지 않았고, `skip_background_review`가 아니며(cron은 True, `ade/hermes-agent/cron/scheduler.py:2378`), 메모리/스킬 중 하나가 due일 때. 응답 전달 **후에** 실행해 사용자 작업과 경쟁하지 않는다 (`ade/hermes-agent/agent/turn_finalizer.py:636-662`).
- `_spawn_background_review`: 위임된 자식 에이전트(`_delegate_depth>0`)는 자동 리뷰 안 함, `auxiliary.background_review.enabled` 확인, 메시지 구조 복제, 관리형 로컬 llama-server면 유휴 큐로 연기 (`ade/hermes-agent/run_agent.py:793-829`). 실제 스레드는 `daemon=True, name="bg-review"` (`ade/hermes-agent/run_agent.py:866`).
- 사용자가 `/refine [focus]`로 명시적으로 돌릴 수도 있다 (`explicit=True`, `ade/hermes-agent/run_agent.py:798-800`).

### 6.2 리뷰 포크 (무엇을, 어떻게)

```
finalize_turn → _mirror_turn_to_memory → AIAgent._spawn_background_review (run_agent.py:793)
  → _spawn_background_review_now (:831) → threading.Thread("bg-review")
     → _run_review_in_thread (agent/background_review.py:1369)
        → _run_review_fork (:1297)
            ├ build_cache_parity_fork (:1068)  ← 부모와 동일 런타임/크리덴셜/시스템프롬프트/tools[]
            ├ _review_tool_whitelist (:1223)   ← skills(+memory) 툴셋 + read_file/search_files만 허용
            ├ set_thread_tool_whitelist(...)   ← 디스패치 단계에서 차단 (tools[] 광고는 그대로)
            └ review_agent.run_conversation(user_message=<리뷰 프롬프트>,
                                            conversation_history=<부모 메시지 스냅샷 또는 digest>) (:1336-1343)
```

- **캐시 패리티 포크**: 같은 모델이면 부모의 `_cached_system_prompt`를 바이트 그대로 상속하고 같은 `session_id`를 써서 부모가 데워 놓은 prefix 캐시를 읽는다. 코드 주석은 이를 Sonnet 4.5에서 ~26% 비용 절감으로 설명한다 (`ade/hermes-agent/agent/background_review.py:1127-1135`). 다른 모델로 라우팅되면 캐시가 어차피 차가우므로 대화 digest(마지막 24개 등)만 넘긴다 (`ade/hermes-agent/agent/background_review.py:408, 1342`).
- **영속화 격리**: 포크는 `_persist_disabled=True`, `_session_db=None`, 넛지 간격 0, MCP refresh 생략. 부모와 session_id를 공유하므로 포크의 하네스 턴이 실제 세션에 기록되면 다음 라이브 턴이 이를 지시로 읽는 문제("curator-takeover")가 생기는데, 이를 막기 위한 장치다 (`ade/hermes-agent/agent/background_review.py:1112-1122`).
- **반복 한도**: `_REVIEW_MAX_ITERATIONS = 16`, 입력 토큰 예산 상한 600K (`ade/hermes-agent/agent/background_review.py:249-258`).
- **승인 콜백**: 포크 안에서 위험 명령 가드에 걸리면 `input()` 대신 자동 deny한다 (`ade/hermes-agent/agent/background_review.py:1174-1180`).
- **프롬프트 (학습 정책 그 자체)**:
  - 메모리: USER.md(사용자 페르소나/선호) vs MEMORY.md(환경 사실, 툴 특이점, 프로젝트 관례)를 구분하고, 대화에 근거가 있는 사실만 저장하며 일회성 요청을 상시 선호로 바꾸지 말라고 지시한다 (`ade/hermes-agent/agent/background_review.py:446-471`).
  - 스킬: "Be ACTIVE — most sessions produce at least one skill update". 우선순위는 (1) 현재 로드된 스킬 패치 → (2) 기존 umbrella 스킬 패치 → (3) `references/`·`templates/`·`scripts/` 지원 파일 추가 → (4) 클래스 수준 새 umbrella 스킬 생성. 사용자 교정/불만은 1급 신호로 본다 (`ade/hermes-agent/agent/background_review.py:532-603`).
  - 하지 말 것: 환경 의존 실패, "도구 X는 안 된다" 같은 부정 주장, 일시적 오류, 일회성 서사, 해결 안 된 실패를 "검증된 워크플로"로 포장하는 것 (`ade/hermes-agent/agent/background_review.py:507-530`).
  - 스킬 작성 형태: 절차 우선, pitfall은 "일반화 규칙 + 한 줄 WHY", PR 번호/날짜 금지, 중복 규칙 병합, 틀린 문장은 제자리 수정 (`ade/hermes-agent/agent/background_review.py:477-505`).
  - Read-before-write 강제: 기존 SKILL.md를 패치하려면 이번 리뷰 안에서 `skill_view`를 먼저 불러야 하며 `skill_manage`가 이를 거부로 강제한다 (`ade/hermes-agent/agent/background_review.py:578-584`, 가드 import `ade/hermes-agent/tools/skill_manager_tool.py:35-38`).

### 6.3 저장 (skill_manage / memory)

- **스킬 = 절차적 메모리**, MEMORY.md/USER.md = 선언적 메모리. 새 스킬은 `~/.hermes/skills/`(또는 `skills.create_dir`)에 `<skills>/[category/]<skill>/SKILL.md` + 선택적 `references/ templates/ scripts/ assets/` 구조로 생성된다 (`ade/hermes-agent/tools/skill_manager_tool.py:1-8`).
- `skill_manage(action=create|edit|patch|delete|write_file|remove_file, ...)` 또는 원자적 `operations` 배치 (`ade/hermes-agent/tools/skill_manager_tool.py:820-871`, 등록 `:982-989`).
  1. 백그라운드 리뷰 preflight 가드
  2. write approval 게이트(`skills.write_approval`, 기본 False): 켜면 항상 staging 후 `/skills approve <id>`로 반영 (`ade/hermes-agent/tools/skill_manager_tool.py:704-737`, `ade/hermes-agent/hermes_cli/config_defaults.py:1420-1424`)
  3. 스킬 이름 단위 파일 락 → 감사 ledger 사전 캡처 → 액션 핸들러
  4. 성공 시 `_record_success`: ledger 기록, 스킬 프롬프트 캐시 무효화, 사용 텔레메트리(`record_created(agent_created=is_background_review())`, `bump_patch`) (`ade/hermes-agent/tools/skill_manager_tool.py:783-817`)
- `_create_skill`: 이름/카테고리/frontmatter/크기 검증, 동명 스킬 거부, 심볼릭 링크 등 기존 경로 채택 거부, `_guarded_write`로 기록 (`ade/hermes-agent/tools/skill_manager_tool.py:500-538`).
- 보안 스캔: 포그라운드 작성은 opt-in(`skills.guard_agent_created`), **백그라운드 리뷰 포크 작성은 항상 스캔** (`ade/hermes-agent/tools/skill_manager_tool.py:59-84`).
- 사용 텔레메트리: `~/.hermes/skills/.usage.json` (`use_count, view_count, patch_count, last_activity_at, state active/stale/archived, pinned`) (`ade/hermes-agent/skills/AGENTS.md:70-72`), API `bump_view/bump_use/bump_patch/record_created` (`ade/hermes-agent/tools/skill_usage.py:506-535`).
- 메모리: 단일 `memory` 도구(add/patch/remove/batch), MEMORY.md = 에이전트 노트, USER.md = 사용자 프로필. 두 파일은 세션 시작 시 **frozen snapshot**으로 시스템 프롬프트에 들어가고, 세션 중 쓰기는 디스크에만 반영된다 (prefix 캐시 보호) (`ade/hermes-agent/tools/memory_tool.py:1-5`). 문자 수 상한은 2,200 / 1,375 (`ade/hermes-agent/tools/memory_tool_store.py:187`, `ade/hermes-agent/hermes_cli/config_defaults.py:1262-1263`). 위치는 `get_hermes_home()/"memories"` (`ade/hermes-agent/tools/memory_tool.py:38-40`).
- 외부 메모리 프로바이더(Honcho, mem0 등): `MemoryProvider` ABC (`system_prompt_block`, `prefetch`, `sync_turn`, `get_tool_schemas`, `handle_tool_call`, `on_session_end`) (`ade/hermes-agent/agent/memory_provider.py:84-204`). 트리 내 프로바이더는 동결되어 카탈로그 플러그인으로 옮겨졌다 (`ade/hermes-agent/plugins/AGENTS.md:19-29`).

### 6.4 재사용

- **스킬 인덱스**: 스킬 도구가 있으면 `build_skills_system_prompt`가 카테고리별 "이름: 설명(≤60자)" 인덱스를 만들어 volatile tier 맨 앞에 넣는다 (`ade/hermes-agent/agent/system_prompt.py:316-329, 823`, `ade/hermes-agent/agent/prompt_builder.py:1245-1255`). 우선순위는 project > local > create_dir > external_dirs다. stable tier에는 "비자명한 워크플로를 찾으면 skill_manage로 기록하라"는 가이던스가 들어간다 (`ade/hermes-agent/agent/prompt_builder.py:264`).
- **로딩**: 모델이 `skill_view(name)`로 전문을 읽거나 (`ade/hermes-agent/tools/skills_tool.py:994-996`, 뷰 카운트 증가), 사용자가 `/skill-name` 슬래시로 user 메시지로 주입한다 (`ade/hermes-agent/agent/skill_commands.py:1`). `skills.auto_load`에 지정한 스킬은 매 세션 stable tier에 전문이 들어간다 (`ade/hermes-agent/hermes_cli/config_defaults.py:1402-1405`).
- **반영 시점**: 시스템 프롬프트는 대화 중 재빌드되지 않으므로, 리뷰가 만든 새 스킬과 메모리는 **다음 세션(또는 압축 후 재빌드)** 부터 인덱스와 스냅샷에 보인다 (`ade/hermes-agent/agent/system_prompt.py:840-843`, `ade/hermes-agent/tools/memory_tool.py:2-4`). 현재 세션에서는 `skill_view`로만 접근 가능하다 **(추정: 인덱스 캐시 무효화 `clear_skills_system_prompt_cache`는 다음 빌드에 영향)**.
- **세션 회상**: `session_search` 도구가 SQLite FTS5로 과거 대화를 찾는다(DISCOVERY/SCROLL/SEARCH-IN-SESSION/READ/BROWSE). 코드 docstring은 "No LLM calls"라고 명시한다 (`ade/hermes-agent/tools/session_search_tool.py:1-11`). README의 "FTS5 session search with LLM summarization" (`ade/hermes-agent/README.md:26`)과 다르다. 현재 코드에서 이 도구는 요약 없이 실제 DB 메시지를 반환한다.

### 6.5 Curator (스킬 수명주기 관리)

- 크론 데몬 없이 비활성(idle) 트리거로 동작한다. 에이전트가 유휴이고 마지막 실행이 `interval_hours` 이전이면 `maybe_run_curator()`가 활동 타임스탬프로 상태를 자동 전이(active→stale→archived)하고, 선택적으로 AIAgent를 포크해 `skill_manage`로 pin/archive/consolidate/patch를 수행한다 (`ade/hermes-agent/agent/curator.py:1-7, 210, 932, 1206-1211`). 호출처는 플러그인 유휴 태스크다 (`ade/hermes-agent/hermes_cli/plugins_idle_tasks.py:345`).
- 불변식: `created_by: "agent"` 스킬만 건드림, 삭제 없이 archive가 최대(복구 가능), pinned는 모든 자동 전이에서 제외 (`ade/hermes-agent/skills/AGENTS.md:75-81`). 실행 전 tar.gz 백업은 `agent/curator_backup.py`.
- 데스크톱용 "learning made visible" 그래프: 학습된 스킬과 MEMORY/USER 청크를 노드로, `related_skills`와 어휘 중첩으로 링크를 만든다 (`ade/hermes-agent/agent/learning_graph.py:1-7`).

```
[학습 루프 요약]
 사용자 턴 ×N ──► _turns_since_memory ≥ 10 ─┐
 툴 반복  ×N ──► _iters_since_skill  ≥ 10 ─┤
                                             ▼
                 finalize_turn: 응답 전달 후 bg-review 스레드
                 (캐시 패리티 포크, 화이트리스트: skills(+memory)+read_file/search_files)
                                             │ skill_manage / memory
                                             ▼
          ~/.hermes/skills/<cat>/<skill>/SKILL.md (+references/templates/scripts)
          ~/.hermes/memories/{MEMORY,USER}.md,  .usage.json, curator ledger
                                             │ 다음 세션 시스템 프롬프트 빌드
                                             ▼
          스킬 인덱스(volatile tier) + 메모리 스냅샷 → skill_view 로 전문 로드 → 재사용
                                             │ 유휴 시
                                             ▼
          curator: stale/archive 전이, LLM consolidation (archive만, 삭제 없음)
```

---

## 7. 도구 실행

### 7.1 정의·등록

- 각 `tools/*.py`가 import 시점에 `registry.register(name, toolset, schema, handler, check_fn, requires_env, is_async, ...)`를 호출한다 (`ade/hermes-agent/tools/registry.py:778-785`). 디스커버리는 `_TOOL_MODULES` 튜플(38개 모듈)을 순서대로 import한다 (`ade/hermes-agent/tools/registry.py:87-126`, `discover_builtin_tools` `:129`). 목록에 없는 등록 모듈은 `scripts/check_tool_discovery.py`가 실패시킨다 (`ade/hermes-agent/tools/AGENTS.md:9-14`).
- `check_fn`은 가용성(키 존재, opt-in)만 판단하며, `hermes_home_key()` 단위로 TTL 캐시된다. 프로필 멀티플렉싱 때문에 `os.getenv` 대신 `agent.secret_scope.get_secret`을 써야 한다 (`ade/hermes-agent/tools/AGENTS.md:58-66`).
- 에이전트 상태가 필요한 도구(`todo`, `memory`)는 `INLINE_TOOL_EXECUTORS` 테이블로 registry보다 먼저 가로챈다 (`ade/hermes-agent/agent/AGENTS.md:51-53`, `ade/hermes-agent/agent/tool_executor.py:1710-1714`).

### 7.2 주요 도구군

| 도구 | 구현 | 비고 |
|---|---|---|
| `terminal`, `process_manage` | `ade/hermes-agent/tools/terminal_tool.py:1677, 1978` | 승인 가드 `_run_approval_guards` (`:1289-1310`), 백엔드는 `terminal_backends/` |
| `read_file`/`write_file`/`patch`/`search_files` | `ade/hermes-agent/tools/builtin/files/tool.py:1582-1605` | 셸 계약 위에 구현되어 terminal 백엔드의 격리를 따른다 (`ade/hermes-agent/SECURITY.md:72-75`) |
| `browser_exec` (+`browser_cdp`, `browser_dialog`, `browser_vault`) | `tools/browser_use_cli.py`, `browser/` | CDP로 브라우저 구동. 소스 우선순위: 운영자 env > CDP override > hybrid sidecar > 클라우드 프로바이더 > 로컬(패키지 Chromium, 옵션 Lightpanda) (`ade/hermes-agent/tools/AGENTS.md:82-100`) |
| `execute_code` | `ade/hermes-agent/tools/code_execution_tool.py:1-11` | Programmatic Tool Calling: LLM이 쓴 Python 스크립트가 RPC로 Hermes 도구를 호출하고 stdout만 모델에 돌아간다. 로컬은 대화별 영속 커널(Unix 소켓) |
| `delegate_task` | `ade/hermes-agent/tools/delegate_task_tool.py:1-2`, `ade/hermes-agent/agent/subagents/spawn.py:203, 402, 609` | 자식 AIAgent 생성/실행. 반복 예산 공유 |
| `web_search`/`web_extract`, `vision_analyze`, `image_generate`, `text_to_speech`, `cronjob_manage`, `kanban_*`, `session_search`, `clarify` | `tools/*` | `_HERMES_CORE_TOOLS` (`ade/hermes-agent/tools/toolsets.py:33-53`) |
| MCP 도구 `mcp__<server>__<tool>` | `tools/mcp/` | §10 참조 |

### 7.3 실행 백엔드

- `_ENV_BUILDERS = {"local","docker","modal","daytona","vercel_sandbox","ssh","device"}`, 이름에 없으면 플러그인 env provider를 찾는다 (`ade/hermes-agent/terminal_backends/backends.py:286-288, 312`). README는 "6개 내장 백엔드"라고 하지만 코드 테이블에는 `device`까지 7개 키가 있다 (`ade/hermes-agent/README.md:29`). Singularity/Apptainer는 카탈로그 플러그인으로 빠졌다 (`ade/hermes-agent/plugins/AGENTS.md:31-33`).
- 공통 베이스 `BaseEnvironment(LongLivedProcessMixin, ABC)` (`ade/hermes-agent/terminal_backends/environment.py:209`). 셸 상태(cwd, env)는 스냅샷으로 유지한다 (`ade/hermes-agent/terminal_backends/environment.py:374-394`).
  - local: 호출마다 spawn + 세션 스냅샷, 샌드박스 없음 (`ade/hermes-agent/terminal_backends/local.py:1`)
  - ssh: ControlMaster 연결 재사용 (`ade/hermes-agent/terminal_backends/ssh.py:1`)
  - docker: `--cap-drop ALL`, `--security-opt no-new-privileges`, PID/CPU/메모리 제한, 옵션 `--network=none`, 바인드 마운트 소유권용 `--user uid:gid` (`ade/hermes-agent/terminal_backends/docker.py:3, 352, 423, 602-609, 853, 869`)
  - modal/daytona/vercel_sandbox: 서버리스 원격 샌드박스. Daytona/Modal은 유휴 시 hibernate (`ade/hermes-agent/README.md:29`)
- 기본값은 `terminal.backend: "local"` (`ade/hermes-agent/hermes_cli/config_defaults.py:280-281`). 즉 **기본 설치에서는 LLM이 낸 셸 명령이 호스트에서 그대로 실행된다.**

### 7.4 샌드박스/승인 모델

```
terminal_tool → _run_approval_guards (terminal_tool.py:1289)
  └ check_all_command_guards (approval/gate.py:1478) → _command_guards
      1) _floor_verdict (:1457): 어떤 설정도 못 바꾸는 바닥. 격리 컨테이너(호스트 마운트 없음)면
         운영자 deny 규칙만, 아니면 hardline/sudo-stdin floor 전체 적용
      2) 준비된 배치 판정 재사용 (agent/terminal_approval_batch)
      3) yolo 또는 approvals.mode == "off" → 승인 (단, 끝까지 스캔 못 한 명령은 차단) (:1503-1504)
      4) 영구 allowlist 일치 → 승인 (:1505-1506)
      5) CLI/게이트웨이/ask 흐름이 아니면(cron, 단일 쿼리, 무인) → 각 컨텍스트의 *_mode(기본 deny) (:1511-1518)
      6) 위험 패턴 탐지 → 세션 승인 범위 확인 → _human_decision (사람 프롬프트 or smart LLM)
```

- 모드: `manual | smart | off` (`ade/hermes-agent/approval/context.py:347`), 기본 `approvals.mode: "smart"`, 타임아웃 300초, `cron_mode`/`single_query_mode`/`unattended_mode` 기본 `deny` (`ade/hermes-agent/hermes_cli/config_defaults.py:1604-1620`).
- **smart**: 보조 LLM이 APPROVE/DENY/ESCALATE를 판정한다. 명령 텍스트를 신뢰할 수 없는 입력으로 취급해 셸 주석을 제거하고 `<command>` 구분자로 감싸며 내부 지시를 무시하라고 한다. 코드 주석은 OpenAI Codex의 Smart Approvals에서 착안했다고 밝힌다 (`ade/hermes-agent/approval/smart.py:1-30`).
- 위험 패턴 탐지는 `approval/detection/`의 25개 모듈(heredoc, 파이프 런처, git 옵션, fetch-exec, Windows hardline, 원격 VCS 쓰기 등)이다.
- 메모리/스킬 쓰기도 `approval/write_approval.py` 게이트를 탄다(옵트인).
- 게이트웨이에서는 승인 요청이 버튼/텍스트(`/approve`, `/deny`)로 플랫폼에 전달되고, 두 메시지 가드를 모두 우회해 인라인 처리돼야 한다 (`ade/hermes-agent/gateway/AGENTS.md:19-27`).

---

## 8. 상태·메모리·세션 저장, trajectory

### 8.1 세션 저장 (SQLite)

- `persistence/`는 백엔드 중립 계약(22개 repository protocol, 34개 Protocol 클래스)이며 DB 드라이버를 import하지 않는다 (`ade/hermes-agent/persistence/__init__.py:1-8`). 구현은 `persistence/sqlite/`로, 프로필마다 `state.db` 하나다 (`ade/hermes-agent/persistence/sqlite/_backend.py:4`).
- 주요 테이블: `sessions` (`ade/hermes-agent/persistence/sqlite/_schema_ddl.py:189`), `messages` (role, content, tool_call_id, tool_calls, reasoning*, codex_*_items, api_content, compacted 등; `:261-292`), `session_model_usage`, `session_turn_leases`, `compression_locks`, `gateway_routing`, `async_delegations`, `resumable_subagents` (`:294-482`), 전문 검색용 FTS5 가상 테이블 `messages_fts` 및 `messages_fts_trigram` (`:784, :904`).
- 레거시 `hermes_state` 모듈은 v0.27.0에서 제거될 호환 shim이다 (`ade/hermes-agent/hermes_state.py:1-7`).
- 모든 프로필 경로는 `get_hermes_home()`(기본 `~/.hermes`)를 거친다. 설정 `config.yaml`, 비밀 `.env` (`ade/hermes-agent/AGENTS.md:89-90`).
- 압축은 "in-place compaction"으로 session id를 유지하고, 압축 아카이브/체크포인트/워터마크는 `agent/conversation_compression_*.py`가 담당한다 (`ade/hermes-agent/agent/AGENTS.md:77-94`).

### 8.2 Trajectory 생성 (연구용)

```
batch_runner.py (BatchRunner, multiprocessing Pool)          batch_runner.py:1-7, :431
  └ toolset_distributions: 프롬프트마다 툴셋을 확률 샘플링      toolset_distributions.py:18-47
  └ AIAgent(save_trajectories=True, ...).run_conversation
       └ finalize_turn → agent._save_trajectory                agent/turn_finalizer.py:770-771
            └ SessionPersistenceMixin._save_trajectory        agent/session_persistence.py:609-615
                 ├ convert_to_trajectory_format               agent/agent_runtime_helpers.py:174
                 │   (ShareGPT {"from": system|human|gpt|tool, "value"}; 툴콜은 <tool_call>/<tool_response>
                 │    XML 안 JSON, reasoning scratchpad → <think>)
                 └ save_trajectory → trajectory_samples.jsonl / failed_trajectories.jsonl
                                                               agent/trajectory.py:93-114
trajectory_compressor.py (사후 압축)                          trajectory_compressor.py:1-12
```

- trajectory 시스템 프롬프트는 Hermes 계열 function-calling 포맷이다: `<tools>` XML 안에 함수 시그니처, 결과는 `<tool_response>` (`ade/hermes-agent/agent/agent_runtime_helpers.py:100-108`). 이미지가 든 툴 메시지는 text_summary로 교체해 base64를 넣지 않는다 (`:176-178`).
- 저장 직전에 중앙 리댁터로 비밀을 강제 마스킹하고(`redact_trajectory_value`), 게이트웨이와 배치 워커가 같은 파일에 append하므로 배타 락을 건다 (`ade/hermes-agent/agent/trajectory.py:98-112`).
- **압축기**: head(system, 첫 human/gpt/tool)와 마지막 N턴을 보호하고, 중간 턴 중 필요한 만큼만 요약해 human 요약 턴 하나로 바꾼다. `<tool_call>/<tool_response>` 쌍은 쪼개지 않는다 (`ade/hermes-agent/trajectory_compressor.py:1-12`). 기본값: 토크나이저 `moonshotai/Kimi-K2-Thinking`, 목표 15,250 토큰, 요약 750 토큰, 마지막 4턴 보호, 요약 모델 `google/gemini-3-flash-preview` via OpenRouter, 동시 요청 50 (`ade/hermes-agent/trajectory_compressor.py:107-134`).
- 배치 러너는 `--resume` 체크포인트, 배치별 `batch_N.jsonl`, 툴 사용 통계를 지원한다 (`ade/hermes-agent/batch_runner.py:1-7`).

---

## 9. 클라이언트/채널

| 클라이언트 | 구현 | 프로토콜 |
|---|---|---|
| 클래식 CLI | `cli.py` `HermesCLI`(prompt_toolkit, 19 믹스인) (`ade/hermes-agent/cli.py:893`) | 같은 프로세스에서 AIAgent 직접 호출 |
| TUI | `ui-tui/` (Ink, `@hermes/ink` 워크스페이스 패키지; `ade/hermes-agent/ui-tui/package.json:1-30`) | 개행 구분 JSON-RPC over WebSocket `/api/ws` (`hermes-gateway-v1`) 또는 stdio. 서버→클라이언트 request(`approval`, `clarify`, `sudo`, `secret` 등)는 `srq-<n>` id로 블로킹 (`ade/hermes-agent/tui_gateway/AGENTS.md:7-40`) |
| 데스크톱 | `apps/desktop` Electron 44 + React 19. Electron은 머신, 렌더러는 경험, 에이전트 백엔드는 작업을 소유 (`ade/hermes-agent/apps/desktop/AGENTS.md:13-25`) | tui_gateway JSON-RPC (게이트웨이 계약 `apps/shared/src/gateway-contract.openrpc.json`) |
| 웹 대시보드 | `web/` Vite+React, `hermes_cli/web_server.py` + `web_routers/`. `/chat`은 실제 TUI를 임베드 (`ade/hermes-agent/AGENTS.md:161`) | HTTP + WS |
| ACP 에디터 | `acp_adapter/` (`hermes acp`/`hermes-acp`; stdout은 ACP JSON-RPC 전용) (`ade/hermes-agent/acp_adapter/entry.py:1-8`) | Agent Client Protocol over stdio |
| 메시징 게이트웨이 | `gateway/run.py` `GatewayRunner` (`ade/hermes-agent/gateway/run.py:3105`), 어댑터 베이스 `BasePlatformAdapter` (`ade/hermes-agent/gateway/platforms/base.py:1755`) | 플랫폼별 API. 번들 플러그인 21개: a2a, bluebubbles, buzz, discord, email, google_chat, irc, line, matrix, mattermost, ntfy, photon, raft, signal, simplex, slack, sms, teams, telegram, whatsapp, whatsapp_cloud (`plugins/platforms/`) |
| OpenAI 호환 API | `gateway/platforms/api_server*.py` — `/v1/chat/completions`, `/v1/responses` + SSE (`ade/hermes-agent/gateway/platforms/api_server_openai_routes.py:4, 786`) | HTTP/SSE |
| cron | `cron/scheduler_tick.py:33` `tick()`; 게이트웨이가 60초마다 호출, 파일 락으로 단일 tick (`ade/hermes-agent/cron/scheduler.py:1-3`) | 결과를 아무 플랫폼으로 전달 |

- 게이트웨이 스트리밍 계약: "stream-is-the-message" 어댑터는 draft 프레임이 prefix-stable해야 하고, 최종본은 소비자가 선언하며, interim 전송은 `_interim_send` 표시, 조정은 edit로 한다 (`ade/hermes-agent/gateway/AGENTS.md:29-51`).
- 한 프로세스가 여러 프로필을 서비스한다(multiplex). 턴 밖 코드는 소유 프로필 스코프를 명시적으로 바인딩해야 한다 (`ade/hermes-agent/AGENTS.md:125-130`).

---

## 10. 확장 — 플러그인/스킬/MCP

### 10.1 플러그인

- 디스커버리: 디렉토리 매니페스트(번들 < 사용자 < 프로젝트 순으로 우선) + pip 엔트리포인트. **기본 opt-in이라 `plugins.enabled`가 없으면 아무것도 켜지지 않는다** (`ade/hermes-agent/hermes_cli/plugins.py:615-640`, 특히 `:627`).
- `ctx` API: `register_tool`, `register_command`, `register_cli_command`, `register_hook`, `register_middleware`, `register_memory_provider`, `register_context_engine`, `register_platform`, `register_system_prompt_section`, `register_auxiliary_task`, `register_redaction_patterns`, `register_image_gen_provider` 등 (`ade/hermes-agent/hermes_cli/plugins_context.py:302-942`), `register_skill` (`ade/hermes-agent/hermes_cli/plugins_content.py:32`).
- 훅(`VALID_HOOKS`): `pre_tool_call`, `post_tool_call`, `transform_tool_result`, `transform_llm_output`, `pre_llm_call`, `post_llm_call`, `on_stream_*`, `pre/post_api_request`, `pre/post_auxiliary_call`, `transform_api_error_classification`, `on_session_*`, `on_skill_lifecycle`, `subagent_start/stop`, `pre_gateway_dispatch`, `pre_approval_request`, `post_approval_response`, `kanban_task_*` 등 (`ade/hermes-agent/hermes_cli/plugins.py:114-175`).
- 정책: 플러그인은 코어 파일을 수정할 수 없고 `ctx`와 공개 API만 쓴다. 새 서드파티 제품 플러그인은 트리 밖 저장소로 간다 (`ade/hermes-agent/plugins/AGENTS.md:7-14, 54-60`). 카탈로그 매니페스트는 3,067개다(`plugin-catalog/*.yaml`).
- 모델 프로바이더, 메신저 플랫폼, 메모리 프로바이더, 컨텍스트 엔진, 이미지/비디오 생성, 브라우저 백엔드, 터미널 백엔드가 모두 플러그인 경계다.

### 10.2 스킬

- SKILL.md frontmatter: `name, description(≤60자), version, author, license, platforms, metadata.hermes.{tags,category,related_skills,config}` (`ade/hermes-agent/skills/AGENTS.md:16-22`). agentskills.io 표준과 호환된다고 README에서 주장한다 (`ade/hermes-agent/README.md:26`).
- 번들 `skills/`(기본 로드 가능), `optional-skills/`(`hermes skills install official/<cat>/<skill>`) (`ade/hermes-agent/skills/AGENTS.md:6-12`). 허브 설치 소스는 GitHub, ClawHub, skills.sh 등(`tools/skills_hub_*.py`)이며 설치 시 Skills Guard 정적 스캔을 강제한다 (`ade/hermes-agent/tools/skills_guard.py:1-7`).
- 프로젝트 스킬(`<repo>/.hermes/skills/`, `.agents/skills/`)은 `trusted_project_dirs`에 있을 때만 로드된다 (`ade/hermes-agent/hermes_cli/config_defaults.py:1397-1401`). SKILL.md 안의 `` !`cmd` `` 인라인 셸은 기본 꺼져 있다 (`:1408-1410`).

### 10.3 MCP

- **클라이언트**: `tools/mcp/` — stdio(OSV 사전검사, npx 캐시, 자식 PID 원장), Streamable HTTP / SSE(OAuth 2.1, 클라이언트 인증서), elicitation/sampling, 스키마 캐시를 통한 지연 등록 (`ade/hermes-agent/tools/mcp/__init__.py:1-11`, `ade/hermes-agent/tools/mcp/transport.py:1-3`).
- 서버 도구는 `mcp__<server>__<tool>`(64자 초과 시 해시 접미사)로 이름 붙여 툴셋 `mcp-<server>`에 등록된다. 내장 도구와 충돌하면 내장을 보존하고 건너뛴다 (`ade/hermes-agent/tools/mcp/schema.py:169, 182-192`, `ade/hermes-agent/tools/mcp/handlers.py:1298-1340`).
- 설정은 `mcp_servers`(정의)와 `mcp`(런타임 동작)로 나뉜다 (`ade/hermes-agent/hermes_cli/config_defaults.py:522`).
- **서버 역할**: (1) codex app-server 런타임용으로 Hermes 도구 부분집합을 stdio MCP로 노출 (`ade/hermes-agent/agent/transports/hermes_tools_mcp_server.py:1-5`), (2) 범용 `hermes mcp serve`는 코어에서 빠져 `hermes mcp-serve` 플러그인 명령이 됐다 (`ade/hermes-agent/plugins/AGENTS.md:43-44`).

---

## 11. 보안 관점

- **공식 신뢰 모델**: "적대적 LLM에 대한 유일한 보안 경계는 OS다." 승인 게이트, 출력 리댁션, 패턴 스캐너, 도구 allowlist는 모두 공격자 영향을 받은 문자열 위의 휴리스틱일 뿐 경계가 아니라고 명시한다 (`ade/hermes-agent/SECURITY.md:58-66`).
  - terminal 백엔드 격리(docker 등)는 셸과 파일 도구만 가둔다. `execute_code`(호스트 서브프로세스), MCP 서브프로세스, 플러그인, 훅은 가두지 않는다 (`ade/hermes-agent/SECURITY.md:70-84`).
  - 신뢰하지 않는 입력(오픈 웹, 이메일, 멀티유저 채널, 미검증 MCP)을 다루면 프로세스 전체 래핑(Hermes Docker 이미지, NVIDIA OpenShell)이 지원되는 자세다 (`ade/hermes-agent/SECURITY.md:90-118`).
- **기본값의 위험**: `terminal.backend: local` + `approvals.mode: smart` (`ade/hermes-agent/hermes_cli/config_defaults.py:281, 1615`). 즉 기본 설치는 호스트 셸에서 실행하고, 위험 명령 여부를 보조 LLM이 판단한다. 문서 스스로 셸 denylist는 "구조적으로 불완전"하다고 인정한다 (`ade/hermes-agent/SECURITY.md:142-146`).
- **크리덴셜 스코핑**: 셸, MCP, cron 스크립트, code-execution 자식에 넘기는 env에서 프로바이더 키와 게이트웨이 토큰을 기본 제거한다 (`ade/hermes-agent/SECURITY.md:121-129`, 블록리스트 `ade/hermes-agent/terminal_backends/local_env_policy.py:30-47`). 스킬이 선언한 변수만 passthrough한다 (`ade/hermes-agent/terminal_backends/env_passthrough.py:1-5`). 프로필 간 비밀 격리는 `secret_scope.get_secret`이 multiplex 모드에서 fail-closed로 처리한다 (`ade/hermes-agent/agent/AGENTS.md:136-141`).
- **프롬프트 인젝션 방어 (휴리스틱)**: 컨텍스트 파일 스캔 후 차단 (`ade/hermes-agent/agent/prompt_builder.py:87-113`), smart 승인 프롬프트의 인젝션 내성 설계 (`ade/hermes-agent/approval/smart.py:3-8`), 스킬 허브 설치 시 Skills Guard (`ade/hermes-agent/tools/skills_guard.py:1-7`).
- **자기 수정 위험 (학습 루프 고유)**: 백그라운드 리뷰는 사용자가 보지 않는 사이 SKILL.md/MEMORY.md에 쓴다. 이것이 다음 세션의 시스템 프롬프트와 스킬 인덱스로 들어가므로, 웹 페이지나 이메일에 심은 인젝션이 "학습"을 통해 **영속화**될 수 있는 경로다. 완화 장치는 (a) 포크 도구 화이트리스트(skills/memory + read_file/search_files만, 쓰기 셸 없음; `ade/hermes-agent/agent/background_review.py:1223-1238`), (b) 포크 작성 스킬은 항상 보안 스캔 (`ade/hermes-agent/tools/skill_manager_tool.py:59-62`), (c) 스킬 메모리 위협 패턴 (`ade/hermes-agent/approval/__init__.py:16-17`), (d) 옵트인 write approval 스테이징, (e) 감사 ledger와 롤백 (`ade/hermes-agent/hermes_cli/config_defaults.py:1425-1429`), (f) 스킬 넛지 리뷰에는 memory 도구를 주지 않아 무인 삭제 방지 (`ade/hermes-agent/agent/background_review.py:1229-1233`). 다만 write approval 기본값이 False라 **기본 설정에서는 자동 반영된다**.
- **플러그인/스킬 = 전권**: 플러그인과 스킬 Python은 에이전트 프로세스 권한으로 실행되며, 경계는 설치 전 운영자 검토뿐이다 (`ade/hermes-agent/SECURITY.md:137-169`).
- **게이트웨이 인증**: 모르는 사용자는 일회용 페어링 코드를 받고 소유자가 CLI로 승인한다. 8자, `secrets` 생성, 1시간 만료, 5회 실패 시 잠금, 0600 파일 (`ade/hermes-agent/gateway/pairing.py:1-8`). 플랫폼별 DM 정책과 bot loop guard (`ade/hermes-agent/gateway/authz_mixin.py:1-2`).
- **리댁션**: 로그와 툴 출력의 정규식 기반 비밀 마스킹 (`ade/hermes-agent/agent/redact.py:1-5`). trajectory와 실패 턴 메타데이터는 `force=True`로 강제 적용 (`ade/hermes-agent/agent/trajectory.py:98-101`, `ade/hermes-agent/agent/conversation_loop.py:1896-1900`).
- **Docker 하드닝**: cap-drop ALL, no-new-privileges, pids/cpu/mem 제한, 네트워크 끄기 옵션. 단, snap Docker 호환 모드에서는 no-new-privileges가 빠진다 (`ade/hermes-agent/terminal_backends/docker.py:423-430, 769`).

---

## 12. 특징·장단점

**특징**
- **진짜 "자체 LLM 루프"**: 외부 CLI 에이전트를 감싸지 않고 Python으로 직접 툴콜 루프를 돌린다. 옵션으로 ACP 에이전트나 codex app-server를 "모델"로 끼울 수도 있다(§5.1).
- **학습 루프 = 프롬프트 엔지니어링 + 파일 저장**: 카운터 기반 넛지 → 캐시를 공유하는 포크가 리뷰 → `skill_manage`/`memory`로 마크다운 갱신 → 다음 세션 프롬프트에 반영. 가중치 학습은 없다. 학습 품질은 사실상 §6.2의 리뷰 프롬프트 설계에 달려 있다.
- **프롬프트 캐시 최우선 설계**: 3-tier 시스템 프롬프트, frozen 메모리 스냅샷, 대화 중 툴셋 고정, 리뷰 포크의 바이트 동일 prefix 상속까지 모두 캐시 적중률을 위한 장치다.
- **연구 파이프라인 내장**: 툴셋 분포 샘플링 → 배치 실행 → ShareGPT trajectory → 토큰 예산 압축. Nous의 tool-calling 모델(Hermes 계열) 학습 데이터 생성 도구로 읽힌다.
- **광범위한 표면**: 프로바이더 37, 메신저 21+, 실행 백엔드 7, 클라이언트 6종 이상, 플러그인 카탈로그 3천여 개.

**장점**
- 페이즈 분할 루프(`_run_phase` + verdict)로 거대한 루프를 파일 단위로 나누고도 상태 의미를 보존한다. 각 페이즈가 ~600라인 이하라 변경 범위가 좁다.
- 내구성: persist-before-execute, 턴 리스, 압축 락/펜스, 리뷰 포크 영속화 격리 등 크래시·재시작·다중 프로세스 상황을 깊게 고려했다.
- 트랜스포트/프로필/플러그인 경계가 명확하다(narrow waist). 새 프로바이더·채널·백엔드를 코어 수정 없이 추가할 수 있다.
- 보안 문서가 솔직하다. 휴리스틱과 경계를 구분하고 권장 배포 자세를 명시한다.

**단점·리스크**
- **복잡도와 규모**: 테스트를 빼도 2.37M 라인이고, `hermes_cli/`만 382K, Electron `main.ts` 한 파일이 17K 라인이다. 한 턴 경로에 40여 개 페이즈 모듈, 수십 개의 `_forward` 지연 위임, 믹스인 14개(AIAgent)와 19개(HermesCLI)가 얽혀 정적 추적이 어렵다. 코드 주석과 AGENTS.md에 이슈 번호(#xxxxx)가 촘촘한 것은 회귀 방지용 패치가 누적된 결과로 보인다 **(추정)**.
- **기본 보안 자세가 느슨함**: 로컬 호스트 실행 + LLM 판정 승인 + 학습 결과 자동 반영(write_approval False). 인젝션이 메모리나 스킬로 영속화될 수 있는 경로가 열려 있다.
- **README와 코드 불일치**: 세션 검색 "LLM summarization"은 현재 도구 구현에서 확인되지 않는다(§6.4). 백엔드 개수 표기(6 vs 7)도 다르다.
- **학습 효과 검증 어려움**: 리뷰 프롬프트가 "Be ACTIVE"를 요구해 스킬이 비대해질 위험이 있다. 이를 curator의 archive/consolidation과 60자 description 제한으로 사후 관리하는 구조라 품질 보장은 휴리스틱에 의존한다.
- 리뷰 포크는 리뷰 1회에 ~30K 토큰을 쓴다고 코드 주석이 밝힌다 (`ade/hermes-agent/agent/turn_finalizer.py:648-649`). 캐시 공유로 줄였지만 추가 비용이 상시 발생한다.

---

### 부록: 분석에 쓴 규모 집계 방법

`os.walk`로 `node_modules, .git, dist, build, .venv, __pycache__, tests, test, __tests__, tests-js, e2e` 디렉토리와 `test_*`, `*_test.py`, `conftest.py`, `*.test|spec.(ts|tsx|js)` 파일을 제외하고 `.py .ts .tsx .js .mjs .mts .cjs .sh .rs .go .css`의 물리 라인 수를 셌다(빈 줄과 주석 포함).
