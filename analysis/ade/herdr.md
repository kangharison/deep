# herdr 코드 레벨 분석 — AI 코딩 에이전트용 터미널 멀티플렉서

> 대상: `ade/herdr` (clone origin `https://github.com/ogulcancelik/herdr.git`, HEAD `fc0f99a5`, 2026-12-05, 커밋 1,889개, 버전 `0.9.5`)
> 모든 근거는 `ade/herdr/<path>:<line>` 형식. 코드에서 직접 확인하지 못한 부분은 **(추정)** 또는 **(커널 배경지식)** 으로 표시.
> 관련 문서: [[nvme-io-path]] 계열의 PTY/프로세스 그룹 개념은 커널 tty 계층 공부와 연결된다.

---

## 1. 개요

### 1.1 목적
- README의 한 줄 소개: "the runtime your coding agents live on". Claude Code·Codex·Cursor·OpenCode 등 **기존 CLI 에이전트를 감싸거나 대체하지 않고, 그들이 도는 터미널(PTY)을 소유**하는 tmux형 멀티플렉서다 (`ade/herdr/README.md`의 기능 목록 "herdr doesn't wrap or replace them; it owns their terminals").
- 핵심 가치 3가지:
  1. **detach해도 작업이 계속됨** — 백그라운드 서버 프로세스가 PTY를 계속 보유.
  2. **각 pane이 working / blocked / idle 로 표시됨** — 화면 패턴 + 프로세스 + 훅/OSC 신호로 에이전트 상태 추정.
  3. **agent-native** — CLI와 JSON 소켓 API로 에이전트가 다른 pane을 만들고, 프롬프트를 보내고, "진짜로 blocked 될 때까지" 기다릴 수 있음.
- Cargo 패키지 설명: `"terminal workspace manager for AI coding agents"` (`ade/herdr/Cargo.toml:6`).

### 1.2 라이선스 — "AGPL/상용 이중"은 **과거 상태**
| 시점 | 커밋 | 내용 |
|---|---|---|
| 2026-05-26 | `cfffe659 docs: clarify dual licensing` | LICENSE에 "1. Open source: AGPL-3.0-or-later / 2. Commercial: commercial licenses are available…" 추가 (git show로 확인) |
| 2026-07-22 | `cd5ea1be chore: relicense herdr under apache-2.0` | LICENSE 전체를 Apache-2.0으로 교체, Cargo.toml/README/nix 패키지 갱신 |
| 현재 HEAD | — | `license = "Apache-2.0"` (`ade/herdr/Cargo.toml:7`), `ade/herdr/LICENSE:1-3` "Apache License Version 2.0" |

→ **현재 코드는 Apache-2.0 단일 라이선스**. AGPL+상용 이중 라이선스는 0.x 초기(대략 5~7월) 버전에만 해당한다. README의 "enterprise / partnership: hey@herdr.dev"는 남아 있지만 라이선스 조항은 아니다.

### 1.3 언어·규모 (테스트 제외)
| 항목 | 값 | 비고 |
|---|---|---|
| 주 언어 | Rust 2021 edition, toolchain `1.96.1` | `ade/herdr/Cargo.toml:4`, `ade/herdr/rust-toolchain.toml` |
| 비테스트 `.rs` 파일 수 (`src/` + `crates/`) | **361개** | `/tests/` 디렉터리, `tests.rs`, `*_tests.rs`, `test_*` 파일 제외 |
| 위 파일들의 총 라인 | 257,723 | 인라인 `#[cfg(test)] mod … {}` 포함 |
| 인라인 테스트 모듈 라인(추정치) | 약 86,600 | `#[cfg(test)]` 다음 줄이 `mod x {`인 블록부터 파일 끝까지 집계 |
| **순수 제품 코드(추정)** | **약 17만 라인** | 257,723 − 86,626 |
| 별도 테스트 | `src/**/tests/` 등 47,449 라인 + 통합테스트 `tests/` 22,518 라인 | 제외 대상 |
| 벤더 코드 | `vendor/libghostty-vt` Zig 약 35.6만 라인(그 중 `src/terminal` 17.6만), `vendor/portable-pty` Rust 3,232 라인 | 분석 대상 아님, 단 VT 파서 구조는 §4.3에서 설명 |

### 1.4 엔트리포인트 — 단일 바이너리 다중 역할
`main()`은 `ade/herdr/src/main.rs:511` 하나뿐이고, argv[1]로 역할을 분기한다.

```
herdr                       → server::autodetect::auto_detect_launch()      main.rs:802
                               (서버 없으면 daemon spawn → client 실행)
herdr server                → server::headless::run_server()                main.rs:569
herdr client   (hidden)     → client::run_client()                          main.rs:574
herdr remote-client-bridge  → remote::run_remote_client_bridge()            main.rs:565  (SSH 원격측)
herdr remote-api-bridge     → remote::run_remote_api_bridge()               main.rs:560
herdr --remote <ssh-target> → remote::run_remote()                          main.rs:786-788
herdr pane|agent|tab|…      → cli::maybe_run(&args)  (JSON 소켓 API 클라이언트)  main.rs:558
herdr --machine <id> <cmd>  → cli::maybe_run_machine()                      main.rs:524
herdr update [--handoff]    → update::self_update()  (live handoff 지원)
```

### 1.5 크레이트 구성
| 크레이트 | 위치 | 역할 |
|---|---|---|
| `herdr` (bin) | `src/` | 서버·클라이언트·CLI 전부 |
| `ghostty-vt` | `crates/ghostty-vt` | Ghostty의 Zig 터미널 코어(`libghostty-vt`)에 대한 FFI 바인딩. `build.rs`가 `zig build -Demit-lib-vt`로 정적 라이브러리를 빌드 (`ade/herdr/crates/ghostty-vt/build.rs:72-80`) |
| `portable-pty` (patched) | `vendor/portable-pty` | wezterm의 PTY 크레이트 0.9.0을 벤더링 + 로컬 패치(주로 Windows ConPTY DLL 로딩 보안) — `[patch.crates-io]` (`ade/herdr/Cargo.toml:58`), 패치 사유 `ade/herdr/vendor/portable-pty.patches.md` |

워크스페이스 정의: `ade/herdr/Cargo.toml:23-25`. 주요 외부 의존성: `tokio`(멀티스레드 런타임), `interprocess`(Unix 소켓/Windows named pipe 추상화), `bincode`(클라이언트 프로토콜), `ratatui`/`crossterm`(TUI), `zbus`(Linux logind 종료 지연), `regex`(감지 규칙).

---

## 2. 아키텍처 한 장 그림

```
 ┌───────────────────────── 사용자 터미널 (xterm/kitty/ghostty, SSH 세션 등) ─────────────────────────┐
 │  /dev/pts/N  (사용자 쉘의 controlling tty)                                                         │
 │   ▲ stdout(ANSI)   │ stdin(raw keys)                                                               │
 │   │                ▼                                                                               │
 │ ┌────────────────────────────────────┐   herdr client (thin client, ratatui 렌더링)               │
 │ │ herdr  (= `herdr client`)          │   - raw mode: ratatui::init()  client/terminal_setup.rs:48 │
 │ │  · 사이드바/탭바/팝업 = 클라가 그림 │   - prefix(ctrl+b) 키 해석, detach(prefix+q)               │
 │ │  · pane 내용 = 서버가 보낸 surface │   - SIGWINCH → Resize                                       │
 │ └──────────────┬─────────────────────┘                                                             │
 └────────────────│───────────────────────────────────────────────────────────────────────────────────┘
                  │ AF_UNIX  ~/.config/herdr/herdr-client.sock (0600)
                  │ [u32 LE 길이][bincode payload]  — EndpointControl(JSON hello) / PaneSurface / Input
                  ▼
 ┌──────────────────────── herdr server (daemon: setsid, stdio=/dev/null, SIGHUP 무시) ───────────────┐
 │  스레드: herdr-client-accept / herdr-client-conn×N / herdr-client-writer / herdr-api-accept / …     │
 │  tokio multi-thread runtime:  HeadlessServer::run() 이벤트 루프  server/headless.rs:412             │
 │   ┌──────────────── App / AppState ───────────────────┐     ┌── JSON API (herdr.sock, 0600) ──┐     │
 │   │ workspaces[] → tabs[] → TileLayout(BSP) → PaneId │◀────│ 한 줄 JSON 요청/응답, 구독 스트림 │◀─┐  │
 │   │ terminals{TerminalId → TerminalState}            │     └──────────────────────────────────┘  │  │
 │   │ TerminalRuntimeRegistry{TerminalId→Runtime}      │                                           │  │
 │   └──────────┬───────────────────────────────────────┘                                           │  │
 │              │ pane 1개당                                                                         │  │
 │   ┌──────────▼───────────────────────────────────────────────────────┐                          │  │
 │   │ PaneRuntime                                                       │                          │  │
 │   │  · PtyIoActor 스레드 "herdr-pty-<id>": poll(master_fd, wake_pipe) │                          │  │
 │   │      read → on_read → libghostty-vt Terminal.write() (VT 파싱)    │                          │  │
 │   │  · 감지 task (tokio): 300/500ms tick, /proc + 화면 규칙 + OSC     │                          │  │
 │   │  · child watcher task: pidfd_open → readable → PaneDied           │                          │  │
 │   └──────────┬──────────────────────────────────────────────────────┘                          │  │
 └──────────────│──────────────────────────────────────────────────────────────────────────────────┘  │
                │ master fd (/dev/ptmx)          ⟷  커널 n_tty line discipline  ⟷   slave /dev/pts/M   │
                ▼                                                                                     │
 ┌────────────── pane의 세션 (setsid + TIOCSCTTY, ctty=/dev/pts/M) ──────────────────────────────┐    │
 │  $SHELL (session leader, pgrp A)                                                               │    │
 │    └─ claude / codex / opencode …  (foreground pgrp B = tcgetpgrp)                              │    │
 │         └─ 에이전트 훅 스크립트 ─ python3 socket.AF_UNIX → $HERDR_SOCKET_PATH ───────────────────┼────┘
 │  env: TERM=xterm-256color, HERDR_ENV=1, HERDR_PANE_ID, HERDR_SOCKET_PATH, HERDR_BIN_PATH        │
 └────────────────────────────────────────────────────────────────────────────────────────────────┘
```

경계 요약:
- **client ↔ server**: 사용자 터미널을 붙잡는 thin client와, PTY를 소유한 데몬이 서로 다른 프로세스. 둘은 오직 `herdr-client.sock`(바이너리 bincode 프로토콜)로 통신.
- **server ↔ PTY**: 서버는 pane마다 PTY master fd 하나를 가진다. 자식 프로세스는 slave 쪽을 stdin/stdout/stderr + controlling tty로 쓴다.
- **agent processes ↔ server**: 에이전트는 herdr를 모른다. herdr가 화면·프로세스를 관찰해 상태를 추정하고, 선택적으로 에이전트의 hook/plugin이 `herdr.sock`(JSON)으로 상태를 보고한다.

---

## 3. 모듈 표

라인 수는 비테스트 파일 기준이며 인라인 `#[cfg(test)]` 블록은 포함된 값이다.

| 모듈 | 라인 | 실행 위치 | 역할 / 핵심 진입점 |
|---|---:|---|---|
| `main.rs` | 889 | 모두 | argv 분기, 기본 config 문자열, nested 실행 차단(`HERDR_ENV=1`) `main.rs:452-479` |
| `server/` | 18,286 | server | `headless.rs`(이벤트 루프 `run()` :412), `autodetect.rs`(데몬 spawn), `socket_paths.rs`, `client_transport.rs`(클라 연결별 스레드), `handoff.rs`(live update fd 전달), `render_stream.rs` |
| `pty/` | 3,240 | server | `backend/unix.rs`(openpty+spawn), `backend/linux.rs`(pidfd wait), `actor/unix.rs`(pane별 I/O 스레드), `fd.rs`(poll/wake pipe/TIOCSWINSZ) |
| `pane.rs` + `pane/` | 19,701 | server | PaneRuntime 생성, 환경변수 주입, 감지 task, 종료 시그널 escalation, OSC 수집(`pane/osc.rs`), 키/마우스 인코딩(`pane/input.rs`) |
| `terminal/` | 9,420 | server | `TerminalId`/`TerminalState`(공유 메타데이터), `runtime.rs`(감지 권한 동기화), `runtime_registry.rs` |
| `detect/` | 4,819 (+TOML 1,814) | server | 에이전트 식별(프로세스명/argv), 화면 규칙 엔진(`manifest.rs`), 원격 manifest 갱신(`manifest_update.rs`), 번들 manifest 22개 |
| `platform/` | 16,508 | 모두 | OS 추상화. Linux: `/proc` 파싱, `tcgetpgrp`, `SO_PEERCRED`, logind inhibitor. macOS/Windows(ConPTY, named pipe) 별도 |
| `ipc.rs` | 481 | 모두 | 로컬 소켓 bind/connect, stale 소켓 정리, 0600 chmod |
| `protocol/` | 8,927 | 양쪽 | `wire.rs`(ClientMessage/ServerMessage, 길이 prefix framing), `endpoint.rs`(endpoint generation 1 코덱), `render_ansi.rs`(diff 기반 ANSI blit), `surface_delta.rs` |
| `client/` | 43,993 | client | thin client 루프, 터미널 셋업, 핸드셰이크, 클라이언트측 셸 UI(`client/shell/`), 다중 endpoint(로컬+SSH 머신 federation) |
| `api/` | 7,691 | server/CLI | JSON API 서버(`server.rs`), 스키마(`schema/`, 102개 메서드), 이벤트 허브, wait/prompt |
| `app/` | 38,304 | server | `App` 상태머신, API 핸들러(`app/api/*.rs`), 플러그인 런타임, worktree, agent resume |
| `cli/` | 11,714 | CLI | `herdr pane …` 등 서브커맨드 → JSON API 호출 |
| `config/` | 8,474 | 양쪽 | `config.toml` 모델(`model.rs:313`), 키바인딩, 테마 |
| `persist/` | 5,222 | server | `session.json` 스냅샷/복원, plugin registry |
| `remote/` | 7,691 | client | `--remote` SSH 브리지, 원격 herdr 설치/업데이트 |
| `integration/` | 6,723 (+assets) | CLI | 18개 에이전트용 hook/plugin 설치기(Claude settings.json hooks 편집 등) |
| `workspace.rs`, `workspace/`, `layout.rs` | 4,691 + 1,348 | server | Workspace/Tab/BSP 레이아웃 |
| `ui/`, `kitty_graphics/`, `raw_input.rs`, `update.rs` | 3,899 / 3,568 / 3,801 / 4,314 | 다수 | 렌더 위젯, Kitty 그래픽 프로토콜, 원시 입력 파서, 자가 업데이트 |
| `crates/ghostty-vt` | 11,757 | server | libghostty-vt FFI (`Terminal::new/write/resize`, KeyEncoder, MouseEncoder, RenderState) |

---

## 4. 터미널 멀티플렉싱

### 4.1 PTY 생성 — `openpty(3)` + `setsid(2)` + `TIOCSCTTY`
herdr 자체는 `forkpty`를 쓰지 않고, 벤더링한 `portable-pty`의 **`openpty` → `std::process::Command` + `pre_exec`** 조합을 쓴다.

호출 체인:
```
App (pane 생성 API/키) → PaneRuntime::spawn…                       ade/herdr/src/pane.rs:2759~
   ├─ ghostty::Terminal::new(cols, rows, scrollback)                pane.rs:2777
   ├─ crate::pty::backend::spawn_with_portable_pty(rows,cols,cmd)  pane.rs:2798
   │     └─ native_pty_system().openpty(PtySize{rows,cols,..})     pty/backend/unix.rs:17-25
   │          └─ libc::openpty(&master,&slave,NULL,NULL,&winsize)  vendor/portable-pty/src/unix.rs:36
   │          └─ cloexec(master), cloexec(slave)                   vendor/portable-pty/src/unix.rs:64-65
   │     └─ fd::duplicate_cloexec_fd(master_fd)  → actor용 OwnedFd pty/backend/unix.rs:30
   │     └─ pair.slave.spawn_command(cmd)                          pty/backend/unix.rs:32-35
   │          └─ UnixSlavePty::spawn_command                       vendor/portable-pty/src/unix.rs:228
   │               stdin/stdout/stderr = slave.as_stdio()  (dup)
   │               pre_exec (fork 후 exec 전, 자식 프로세스에서):
   │                 · SIGCHLD/HUP/INT/QUIT/TERM/ALRM → SIG_DFL     :241-251
   │                 · sigprocmask(SIG_SETMASK, ∅)                  :254
   │                 · setsid()   → 새 세션·새 프로세스 그룹 리더     :257
   │                 · ioctl(0, TIOCSCTTY, 0) → slave를 ctty로       :271
   │                 · close_random_fds() (/dev/fd 열거해 fd>2 close) :152, :276
   │     └─ drop(pair)  → 부모의 slave fd, 원본 master fd 닫힘       pty/backend/unix.rs:36
   └─ PtyIoActor::spawn(master_fd …)                                pane.rs:2906
```

OS 레벨 해설:
- **`openpty`** (glibc): `/dev/ptmx`를 열어 master를 얻고 `grantpt/unlockpt/ptsname` 후 slave(`/dev/pts/N`)를 연다. 초기 `winsize`를 함께 넘겨 slave의 `TIOCGWINSZ`가 첫 `rows×cols`를 반환하도록 한다. **(커널 배경지식)** glibc는 slave를 `O_NOCTTY`로 열고, 커널 `tty_open()`은 PTY master open 시 ctty를 붙이지 않으므로, setsid된 서버(§5.1)가 pane PTY를 열어도 서버가 그 tty를 ctty로 얻지 않는다.
- **`setsid()`가 자식에서 필요한 이유**: 자식은 fork 직후 서버와 같은 세션이다. 새 세션 리더가 되어야만 ① controlling tty를 새로 가질 수 있고(`TIOCSCTTY`는 세션 리더만 가능) ② 쉘이 job control(`tcsetpgrp`)을 할 수 있으며 ③ pane 닫힐 때 커널이 세션 단위로 SIGHUP을 보낼 수 있다.
- **`TIOCSCTTY`**: Rust std는 `pre_exec` 클로저를 **stdio dup2 이후**에 호출하므로 fd 0은 이미 slave다. 주석대로 이걸 안 하면 resize 시 `SIGWINCH`가 전달되지 않는다 (`vendor/portable-pty/src/unix.rs:265-270`).
- **시그널 디스포지션 리셋**: 서버는 SIGHUP을 무시/핸들링하고(§5.1) tokio가 시그널 마스크를 만질 수 있으므로, 자식이 그 상태를 상속하지 않도록 기본값으로 되돌린다. 서버 측 SIGHUP은 `SIG_IGN`이 아니라 **핸들러**로 등록돼 있어 exec 시 자동으로 `SIG_DFL`로 리셋된다는 점도 의도된 설계다 (`ade/herdr/src/platform/unix_common.rs:353-356` 주석).
- **fd 누수 방지 이중장치**: master/slave에 `FD_CLOEXEC`, 그리고 exec 직전 `close_random_fds()`로 3번 이상 fd 일괄 close. 다른 pane의 master fd나 API 소켓이 에이전트 프로세스로 새는 것을 막는다.

pane 자식 환경 구성 (`ade/herdr/src/pane.rs:103-136`, `:187-223`):
- `TERM=xterm-256color`(`crates/ghostty-vt/src/lib.rs:34`, `pane.rs:75,108`), `COLORTERM=truecolor`, `TERM_PROGRAM=herdr`.
- 외부 터미널 식별자(`TMUX`, `TMUX_PANE`, `STY`, `ZELLIJ*`, `KITTY_WINDOW_ID`, `WEZTERM_PANE`, `ITERM_SESSION_ID` …) 제거 — 바깥 터미널 identity가 새면 SSH 너머 terminfo 불일치로 redraw가 깨지기 때문.
- 상위 에이전트 세션 표식(`CLAUDECODE`, `CLAUDE_CODE_SESSION_ID`, `CODEX_THREAD_ID` …) 제거 — 서버를 띄운 프로세스의 "자식 에이전트"로 오인되지 않게.
- `HERDR_ENV=1`, `HERDR_WORKSPACE_ID/TAB_ID/PANE_ID`, `HERDR_SOCKET_PATH`(=JSON API 소켓), `HERDR_BIN_PATH` 주입 (`ade/herdr/src/integration/env.rs:28-33`).

### 4.2 입출력 루프 — pane당 전용 OS 스레드 + `poll(2)`
`PtyIoActor`는 tokio task가 아니라 **pane마다 하나의 std 스레드 `herdr-pty-<id>`** (`ade/herdr/src/pty/actor/unix.rs:433-436`).

```
PtyIoActor::spawn_inner                                   pty/actor/unix.rs:386
  ├─ set_cloexec(master), set_nonblocking(master)         :390-391
  ├─ create_wake_pipe()  (pipe(2), 양끝 O_NONBLOCK|CLOEXEC) pty/fd.rs:86
  └─ thread "herdr-pty-N" → PtyIoActorRunner::run()        :512
        loop {
          drain_commands()          // control(std mpsc) + data(tokio mpsc) 채널
          apply_pending_controls()  // resize 등
          flush_pending_writes_once()   // 사용자 입력 → write(master)
          poll([master: POLLIN|(POLLOUT if 쓰기대기)], [wake_pipe: POLLIN], timeout)
                                    pty/actor/unix.rs:541 → pty/fd.rs:137-218
          wake_ready  → drain wake pipe, continue (새 명령 도착)
          read_ready  → read_once(): read(master, 8KiB)       :823
                         0 / EIO 계열 → 루프 종료(자식 측 slave 모두 닫힘)
                         n>0 → on_read(&buf[..n])  // VT 파싱 + 감지 신호
                               → terminal_responses(DA/DSR 응답 등)를 다시 master에 write 큐잉
          write_ready → 남은 pending write flush
        }
```

설계 포인트:
- **self-pipe 트릭**: 다른 스레드가 입력/resize/shutdown 명령을 채널로 보낸 뒤 `WakeWriter.wake()`로 pipe에 1바이트를 쓰면 `poll`이 즉시 깬다. 블로킹 `read` + 별도 writer 스레드 대신 단일 스레드에서 read/write 양방향 backpressure를 다룬다 (`pty/fd.rs:53-79`, `:137`).
- `POLLHUP`도 read-ready로 취급 (`pty/fd.rs:210-214`) — slave 쪽이 전부 닫히면 master `read`가 `EIO`(Linux) 또는 0을 반환하고 액터가 종료된다.
- **resize**: `ioctl(master, TIOCSWINSZ, winsize)` (`pty/fd.rs:220-240`). **(커널 배경지식)** 커널 `tty_do_resize()`가 winsize가 바뀌면 slave의 foreground pgrp에 `SIGWINCH`를 보낸다. herdr는 픽셀 크기(`ws_xpixel/ypixel = cols×cell_width`)까지 채워 Kitty 그래픽/픽셀 마우스를 지원한다.
- **nudge**: handoff 직후 TUI가 다시 그리도록 일부러 `rows-1`로 줄였다가 30ms 뒤 원복해 SIGWINCH 두 번을 유도 (`pty/actor/unix.rs:983-1027`).
- **프롬프트 전송**: `queue_user_input_submission`(`pty/actor/unix.rs:148`)은 텍스트를 먼저 쓰고, 지연 후 Enter를 별도로 쓰는 `SubmissionPhase{WritingText → WaitingUntil → WritingEnter}` 상태 머신 (`:487-491`). 에이전트 TUI가 붙여넣기와 엔터를 한 덩어리로 받으면 엔터를 무시하는 문제를 피하기 위한 것 **(추정)**.
- **자식 종료 감지**: `pidfd_open(2)`(`SYS_pidfd_open`)로 pidfd를 얻어 tokio `AsyncFd`로 readable을 기다린 뒤 `try_wait()`(=`waitpid(WNOHANG)`)로 reap (`ade/herdr/src/pty/backend/linux.rs:7-43`). pidfd 미지원 커널(5.3 미만)이면 `spawn_blocking` + 블로킹 wait로 폴백 (`:22-33`). 종료 시 `AppEvent::PaneDied`를 앱 채널로 보냄 (`pane.rs:2817-2838`).

### 4.3 터미널 에뮬레이션 — 자체 파서 없음, **libghostty-vt(Zig)** 를 FFI로 사용
- PTY에서 읽은 바이트는 `on_read` 콜백 → `PaneTerminal::process_pty_bytes()` (`pane.rs:2865`, `ade/herdr/src/pane/terminal.rs:1430`) → `core.terminal.write(bytes)` (`pane/terminal.rs:1602-1650`) → `ffi::ghostty_terminal_vt_write(raw, ptr, len)` (`crates/ghostty-vt/src/lib.rs:973-978`).
- 벤더 `libghostty-vt`의 파서는 **Paul Williams의 DEC ANSI 파서 상태기계**(vt100.net) 구현: `ground / escape / csi_entry / csi_param / dcs_* / osc_string / sos_pm_apc_string` 상태 (`vendor/libghostty-vt/src/terminal/Parser.zig:1-30`). 화면 모델(PageList, scrollback, 그래핌 클러스터, Kitty graphics, OSC 8 하이퍼링크)도 Ghostty 코어가 담당.
- `Terminal::new`가 설정하는 옵션 (`crates/ghostty-vt/src/lib.rs:860-970`): terminfo 이름 `xterm-256color`, scrollback 최대 바이트, grapheme cluster 모드 기본 on, Kitty 이미지 저장 한도 0(기본 off, 명시 opt-in), 콜백 trampolines(SIZE 질의, BELL, PWD 변경(OSC 7), CLIPBOARD_WRITE(OSC 52), COLOR_SCHEME).
- herdr가 **바이트 스트림을 Ghostty에 넘기기 전에** 자체적으로 가로채는 OSC들 (`ade/herdr/src/pane/osc.rs:520-548`):
  - `OSC 0/2` 타이틀, `OSC 9` progress → 에이전트 감지 입력(§6.3)
  - `OSC 7501` → herdr 전용 "프로그램 상태 보고" 프로토콜(§7.3)
- 터미널 응답(DA, DSR, XTGETTCAP 등)은 Ghostty가 생성하고 PTY actor가 master에 다시 써 준다(`terminal_responses` 경로, `pty/actor/unix.rs:836-855`).
- 키/마우스 **인코딩도 Ghostty**: 클라이언트는 의미적 키 이벤트(`ClientPaneInputEvent`)를 보내고, 서버가 pane의 현재 모드(kitty keyboard flags, DECCKM 등)에 맞춰 `KeyEncoder`/`MouseEncoder`로 바이트를 만든다 (`ade/herdr/src/pane/input.rs:9,97,214`, `ade/herdr/src/server/pane_input.rs:229-330`). tmux가 자체 key 테이블로 하는 일을 터미널 코어에 위임한 셈.
- 압축: 유휴 pane은 `TerminalCompressionTask`가 Ghostty의 incremental compress를 호출 (`pane.rs:73-74, 2793`; 동시 4개 semaphore `pane.rs:82-88`).

### 4.4 렌더링 — "서버가 pane surface, 클라이언트가 크롬"
두 가지 모드가 있다.

| 모드 | 핸드셰이크 | 누가 무엇을 그리나 |
|---|---|---|
| **Client-shell (기본 `herdr`)** | `ClientMessage::EndpointControl{kind:"endpoint.hello.v1", data: JSON}` (`ade/herdr/src/client/handshake.rs:191-220`, `ade/herdr/src/protocol/endpoint.rs:15-24`) | 서버: pane별 `PaneSurfaceFrame`/patch(행 단위 delta·scroll 재사용) 전송 (`protocol/wire.rs:1469`). 클라이언트: ratatui로 사이드바·탭바·오버레이를 직접 그리고 pane surface를 합성 |
| **Direct terminal attach** (`herdr session attach`, 터미널 attach) | `ClientMessage::TerminalHello{version:PROTOCOL_VERSION(22),cols,rows,…}` (`handshake.rs:221-229`, `wire.rs:20`) | 서버가 완성 프레임을 `ServerMessage::Terminal(TerminalFrame)`로 보냄 (`wire.rs:1397`), 클라는 diff blit |

- 클라측 ANSI blit 전략: 첫 프레임 전체, 이후 이전 프레임과 diff한 셀만, **synchronized output(DECSET 2026)** 으로 감싸고 커서 숨김 후 최종 위치 복원 (`ade/herdr/src/protocol/render_ansi.rs:1-20`).
- 서버 렌더 루프는 `render_dirty` 코얼레싱 신호를 보고 필요할 때만 렌더 (`ade/herdr/src/server/headless.rs:460-465`). `AGENTS.md`의 "Multiplicative performance paths" 규칙은 per-byte × pane × client 곱셈 경로에서 할당·`/proc` 접근을 금지한다 (`ade/herdr/AGENTS.md:38-64`).
- **다중 클라이언트**: 여러 클라이언트가 동시에 attach 가능하며 마지막 활동 클라이언트가 "foreground client"가 되어 공유 런타임 크기를 결정 (`server/headless.rs:896-918`). tmux의 "가장 작은 클라이언트 크기" 정책과 다르다. 클라이언트가 하나도 없으면 `[server] headless_cols/rows`(기본 120×40) 가상 크기 사용 (`ade/herdr/src/main.rs:231` 기본 config 주석).

---

## 5. detach / attach · 세션 지속

### 5.1 서버 프로세스 모델 (데몬화)
```
$ herdr
 main() → auto_detect_launch()                         server/autodetect.rs:305
   ├─ terminal_grid_size() 확인 (tty 아니면 거부)       :308-313
   ├─ is_server_listening(): connect(herdr-client.sock)
   │     성공 → 서버 있음 / ECONNREFUSED → stale 소켓     :49-99
   ├─ 없으면 spawn_server_daemon()                       :204
   │     Command::new(current_exe()).arg("server")
   │       .stdin/stdout/stderr(null)                    :225-233
   │       .env(HERDR_STARTUP_CWD = 현재 cwd)
   │     platform::detach_server_daemon_command:
   │       pre_exec(|| setsid())                         platform/mod.rs:411-424
   │     launch_server_daemon_command → command.spawn()  platform/mod.rs:374-376
   ├─ wait_for_server_socket(15s, 50ms 폴링)              autodetect.rs:262
   └─ client::run_client()                               :344
```

`herdr server` 측 (`ade/herdr/src/server/headless/bootstrap.rs:4-104`):
1. `ignore_server_hangup()` — SIGHUP에 **핸들러**(기록만) 설치 (`platform/unix_common.rs:357-364`). 이벤트 루프에서는 tokio signal로 SIGHUP을 받아 "ignoring SIGHUP; server keeps running" 로그만 남김 (`:390-397`). SIGINT/SIGTERM만 종료 요청으로 연결 (`:367-388`).
2. JSON API 소켓 시작 → tokio 멀티스레드 런타임 생성 → `App::try_new()`(세션 복원 포함) → `HeadlessServer::new()`(클라이언트 소켓 bind) → `server.run()`.
3. 시작 cwd(`HERDR_STARTUP_CWD`)로 첫 workspace 생성, 이미 복원된 workspace가 있으면 무시 (`bootstrap.rs:107-133`).

OS 레벨 해설 — 왜 터미널을 닫아도 서버가 살아남나:
- **`setsid()`**: 데몬은 새 세션의 리더가 되고 controlling tty가 없다. 사용자가 터미널 창을 닫거나 SSH가 끊기면 커널은 **그 tty의 세션**(사용자 쉘 세션)에 SIGHUP을 보내는데, 서버는 다른 세션이므로 대상이 아니다.
- **stdio를 `/dev/null`로**: 끊긴 tty에 write해서 `EIO`/`SIGPIPE`를 받는 일이 없다.
- **double-fork 안 함**: 서버는 `herdr` 클라이언트 프로세스의 자식으로 spawn되고, `Child` 핸들은 즉시 drop된다(`platform/mod.rs:375`). 클라이언트가 종료하면 서버는 init(또는 subreaper)로 reparent된다. setsid를 했으므로 세션 리더지만 tty를 열 때 `O_NOCTTY`/PTY master라서 ctty를 재획득하지 않는다 **(커널 배경지식)**. 만약 서버가 클라이언트보다 먼저 죽으면 클라이언트 종료 전까지 짧게 좀비로 남을 수 있다 **(추정)**.
- `current_process_is_detached_server_daemon()`은 `getsid(0) == getpid()`로 자기가 세션 리더인지 확인해 API capability로 노출 (`platform/mod.rs:428-430`, `api/server.rs:73`).
- macOS는 launchd job으로 띄워 터미널 앱 종료와 분리 (`platform/mod.rs:378-391`). Linux는 logind `Inhibit("shutdown", …, "delay")`로 호스트 종료 직전 세션 저장 시간을 확보 (`ade/herdr/src/platform/linux/shutdown.rs:49-57`).

### 5.2 소켓 경로
| 소켓 | 경로 | 포맷 | 정의 |
|---|---|---|---|
| JSON API | `$XDG_CONFIG_HOME/herdr/herdr.sock` (없으면 `~/.config/herdr/`) | 줄 단위 JSON | `ade/herdr/src/session.rs:171-173` |
| 클라이언트 | 같은 디렉터리 `herdr-client.sock` | `[u32 LE len][bincode]` | `session.rs:185-187` |
| named session | `~/.config/herdr/sessions/<name>/herdr{,-client}.sock` | 동일 | `session.rs:163-169` |
| live handoff | `<data_dir>/herdr-handoff-<pid>.sock` | 줄 JSON + SCM_RIGHTS | `ade/herdr/src/server/handoff.rs:64-66` |
| remote bridge(로컬측) | `$TMPDIR/herdr-remote-<pid>-<target>-<session>.sock` (sun_path 길면 해시 축약) | 클라 프로토콜 중계 | `ade/herdr/src/remote/attach.rs:3633-3642` |

- 디렉터리 결정: `config_dir()` = `$XDG_CONFIG_HOME/herdr` → `~/.config/herdr` (debug 빌드는 `herdr-dev`) (`ade/herdr/src/config/io.rs:22-35`, `:60-67`). 즉 **`$XDG_RUNTIME_DIR`(/run/user/UID, tmpfs)가 아니라 홈 디렉터리 아래**에 소켓을 둔다.
- 우선순위: `--session` > `HERDR_SOCKET_PATH`(`herdr.sock`→`herdr-client.sock` 파생) > `HERDR_CLIENT_SOCKET_PATH` > 기본 (`ade/herdr/src/server/socket_paths.rs:14-58`).
- bind 절차 (`ade/herdr/src/ipc.rs:128-155`): 부모 디렉터리 생성 → 파일이 있으면 `connect()` 시도 → 성공하면 `AddrInUse`(이미 서버 실행 중) / `ECONNREFUSED`·`ENOENT`면 stale로 보고 `unlink` → `bind()` (`interprocess` `reclaim_name(false)`, `ipc.rs:99-110`) → `chmod 0600` (`ipc.rs:362-366`, `socket_paths.rs:11`). 종료 시에는 `(st_dev, st_ino)`가 자기가 만든 소켓과 같을 때만 unlink (`ipc.rs:317-349`) — 새 서버가 같은 경로를 재사용한 경우를 지우지 않기 위함.

### 5.3 클라이언트 프로토콜 (`herdr-client.sock`)
- framing: `write_message` = bincode(standard config) 직렬화 → `u32` little-endian 길이 → payload (`ade/herdr/src/protocol/wire.rs:1656-1672`). `read_message`는 길이 상한(`MAX_FRAME_SIZE`=2MiB, 그래픽 32MiB) 초과 시 할당 전에 거부하고, 디코드 후 잔여 바이트가 있으면 에러 (`wire.rs:1679-1712`, `:24-29`).
- 주요 `ClientMessage` (`wire.rs:464-616`): `TerminalHello`, `Input{data}`, `Resize`, **`Detach`**, `AttachTerminal{terminal_id,takeover}`, `ObserveTerminal`, `ControlTerminal`, `ClientShellPaneInput{pane_id, events}`, `ClientShellResize`, `EndpointControl{kind,data}`.
- 주요 `ServerMessage` (`wire.rs:1384~`): `Welcome`, `Terminal(TerminalFrame)`, `ServerShutdown`, `Notify`, `Clipboard`(OSC 52 중계), `WindowTitle`, `ClientShellSnapshot`, `PaneSurface`.
- 서버측 스레드: 비블로킹 accept 후 연결마다 `herdr-client-conn` 리더 스레드 + `herdr-client-writer` 스레드 (`ade/herdr/src/server/client_accept.rs:34`, `ade/herdr/src/server/client_transport.rs:1008`). 리더 스레드는 메시지를 `ServerEvent`로 바꿔 이벤트 루프 채널에 넣는다.

### 5.4 detach / attach 흐름
```
[detach]  사용자 prefix(ctrl+b) + q                     main.rs:144,149 (기본 키)
   client: finish_client_shell_input → outcome.detach
           write_to_server(ClientMessage::Detach)       client/shell_runtime.rs:754-756
           → 터미널 복원(TerminalGuard drop) 후 프로세스 종료
   server: client_transport 리더 스레드
           ClientMessage::Detach → ServerEvent::ClientDetach, 루프 break   server/client_transport.rs:1511-1514
           HeadlessServer::handle_server_event
             → remove_client_and_resize_if_needed()      server/headless.rs:2640-2645, :1028
   ※ PTY·자식 프로세스·감지 task는 전혀 건드리지 않음 → 에이전트 계속 실행

[연결 끊김] SSH 끊김/터미널 종료 → 클라 프로세스가 SIGHUP으로 죽음 → 소켓 EOF
           → ServerEvent::ClientDisconnected → 같은 정리 경로   headless.rs:2646-2650

[attach]  herdr 재실행 → is_server_listening()=true → (프로토콜 호환 확인) → run_client()
           → 핸드셰이크 → 서버가 ClientShellSnapshot + 현재 PaneSurface 전송
```

### 5.5 SSH 위 재접속
두 가지 방식이 있다.
1. **원격 머신에서 그냥 `herdr`** — tmux와 동일. SSH가 끊겨도 원격 서버 데몬은 setsid 덕에 살아 있고, 재접속 후 `herdr`로 attach.
2. **로컬에서 `herdr --remote user@host`** — 로컬 클라이언트가 SSH stdio를 통해 원격 서버에 붙는다.
```
local: run_remote()                                          remote/attach.rs:54
  ├─ prepare_remote_herdr(): 원격 플랫폼 감지, 원격 herdr 바이너리 탐색/설치 승인   :1486
  ├─ ensure_remote_server_ready()
  ├─ SshStdioBridge::start(...)                               :3004
  │     ssh -C [-F managed_config -S control_path -o ControlMaster=auto -o ControlPersist=600]
  │         <target> herdr [--session S] remote-client-bridge [--idle-timeout-v1]
  │     로컬 소켓(local_forward_socket_path) ⟷ ssh stdin/stdout 중계
  └─ run_client_process(): current_exe() client  (HERDR_CLIENT_SOCKET_PATH=로컬 브리지 소켓) :3577-3609
remote: run_remote_client_bridge()                            remote/host.rs:6
  ├─ ensure_remote_server_running(): 없으면 spawn_server_daemon()   :40-63
  └─ connect(herdr-client.sock) ⟷ forward_remote_bridge_stdio(stdin/stdout)
```
- 즉 SSH 채널 위로 **동일한 bincode 클라이언트 프로토콜**을 그대로 흘린다(tmux를 ssh로 실행하는 것과 달리, 렌더링은 로컬 클라이언트가 담당).
- ControlMaster/ControlPersist=600으로 SSH 연결을 재사용해 재접속 비용을 줄이고 (`remote/attach.rs:1420-1441`), 저장된 머신(`herdr machine`)은 strict host-key checking을 요구 (`ade/herdr/src/remote.rs:41-50` 힌트 메시지).
- 여러 머신을 한 창에 묶는 "endpoint federation"(로컬 + 저장된 SSH 머신 동시 연결)은 `client/endpoint/` 에서 처리.

### 5.6 재부팅/업데이트 시 지속성
- **세션 스냅샷**: `~/.config/herdr/session.json` (+ 선택적 `session-history.json` 화면 히스토리) (`ade/herdr/src/persist.rs:1-5`, `ade/herdr/src/persist/io.rs:12,16`). 저장 내용: workspace(id, 이름, cwd, worktree 소속) → tab → `LayoutSnapshot`(BSP 트리, ratio) → pane(cwd, label, agent_name, agent_session, agent_resume argv, launch_argv) (`ade/herdr/src/persist/snapshot.rs:16-153`). **프로세스 자체는 저장되지 않는다** — README도 "the original processes do not survive".
- **에이전트 resume**: 공식 integration이 보고한 세션 ID로 재시작 시 `claude --resume <id>`, `codex resume <id>` 등을 실행 (`ade/herdr/src/agent_resume.rs:199-290`). 공식 소스 화이트리스트 `is_official_agent_source` (`:328-350`).
- **Live handoff (무중단 업데이트)** — tmux에 없는 기능:
```
old server (herdr update --handoff)
  ├─ 각 PtyIoActor quiesce → duplicate_for_handoff(): dup(master) (CLOEXEC)   pty/actor/unix.rs:293, 686-695
  ├─ spawn_handoff_import(): 새 바이너리 `herdr server --handoff-import <sock> <token>` (setsid)  server/handoff.rs:69-112
  ├─ accept → 토큰 줄 검증 → manifest(JSON: 스냅샷+pane 상태) 전송 → "validated"        :151-180
  └─ send_fds(): sendmsg(SCM_RIGHTS) 64개씩 배치 (리눅스 한도 253)                       :391-431, :25-29
new server
  ├─ recvmsg로 master fd 수신                                                            :440-536
  ├─ App::new_from_handoff() → Pane::from_handoff_fd()                                   bootstrap.rs:139-170, pane.rs:2567
  ├─ 옛 공개 소켓이 닫히길 기다린 뒤 API/클라 소켓 재bind
  └─ restored → ready → committed → owned 단계 핸드셰이크
```
  - 자식 프로세스 입장에서는 slave tty가 그대로이고 ctty·세션도 그대로이므로 **아무 일도 일어나지 않는다**. 커널 PTY는 master fd를 하나라도 누가 들고 있으면 유지된다.
  - 단, 새 서버는 그 자식들의 **부모가 아니다** → `waitpid`/pidfd로 종료 원인을 알 수 없다. 그래서 imported pane은 PTY 리더가 EOF를 만나면(`on_reader_exit`) `ChildExitReason::Handoff`로 PaneDied 처리 (`pane.rs:2694-2705`). 옛 서버가 종료하면 자식들은 init/subreaper로 reparent되어 그쪽에서 reap된다 **(커널 배경지식)**.

### 5.7 pane 종료 시 시그널 escalation
`shutdown_pane_processes` (`ade/herdr/src/pane.rs:1819-1860`):
1. `session_processes(child_pid)`: `/proc/*/stat`를 전부 훑어 **pane 쉘과 같은 session id(SID)** 인 PID 수집 (`ade/herdr/src/platform/linux.rs:801-824`, `process_session_id` `:1164`).
2. `SIGHUP` → 250ms 대기 → `SIGTERM` → 250ms → `SIGKILL` → 250ms (`signal_processes` `linux.rs:826`).
- 프로세스 그룹이 아닌 **세션 전체**를 대상으로 하므로, 쉘이 백그라운드로 돌린 job(다른 pgrp)까지 정리된다. 반대로 에이전트가 `setsid`로 빠져나간 데몬은 대상이 아니다.

---

## 6. 에이전트 감지

### 6.1 세 가지 "감지 권한(authority)"
`DetectionAuthority { Process, Hook, Program }` (`ade/herdr/src/pane.rs:685-689`). 어느 것이 활성인지는 `TerminalRuntime::sync_detection_authority` (`ade/herdr/src/terminal/runtime.rs:253-265`)가 정한다.

| 우선순위 | authority | 조건 | 감지 task 동작 |
|---|---|---|---|
| 1 | **Program** | pane 프로그램이 OSC 7501로 상태를 보고 중 (`program_status_active`) | 화면/프로세스 감지 완전히 skip (`pane.rs:3053-3055`) |
| 2 | **Hook** | full-lifecycle 훅 integration(pi, omp, mastracode, opencode, kilo, kimi)이 `pane.report_agent`로 보고 중 (`ade/herdr/src/detect/mod.rs:337-347`) | 정상 상태 프로세스 probe는 생략, 단 에이전트가 백그라운드로 밀렸으면 계속 probe (`pane.rs:691-701`) |
| 3 | **Process** (기본) | 그 외 | `/proc` 프로세스 식별 + 화면 manifest 규칙 |

### 6.2 포그라운드 프로세스 판별 (`/proc`, `tcgetpgrp`)
감지 task는 pane마다 tokio task로 돈다 (`pane.rs:2918-`). tick 간격: 미식별 500ms / 식별됨 300ms / release 대기 50ms / idle 확정 대기 100ms (`pane.rs:2925-2927`, `ade/herdr/src/pane/agent_detection.rs:5-6`).

```
감지 tick
  pid = child_pid (pane 쉘 PID)
  foreground_pgid = detect::foreground_process_group_id(pid)            pane.rs:3084-3088
     → platform::linux::foreground_process_group_id                     platform/linux.rs:654-663
        /proc/<pid>/stat 파싱: ')' 뒤 필드 state ppid pgrp session tty_nr **tpgid**
        tpgid(필드 8) > 0 이면 그 값  ← "이 tty의 현재 foreground 프로세스 그룹"
  (그룹 변경·재확인 주기 도달 시)
  job = detect::foreground_job(pid)                                     detect/mod.rs:365
     → platform::linux::foreground_job                                  linux.rs:351-358
        foreground_process_group_members():
          /proc/<pgid>/task/<tid>/children, /proc/<pid>/task/<tid>/children 를
          라운드로빈 BFS (pgrp 리더 쪽 + 쉘 쪽 각자 예산)                  linux.rs:458-520
          예산: 512 프로세스, task 2048, children 바이트 128KiB, pid 2048  linux.rs:36-57
          각 PID의 /proc/<pid>/stat 로 pgrp == foreground pgid 인 것만 멤버
        각 멤버 argv = /proc/<pid>/cmdline (NUL split)                     linux.rs:765-777
  identify_agent_process_in_job(job)                                    detect/mod.rs:261-299
     1) pgrp 리더 프로세스 이름이 에이전트면 즉시 채택
     2) 아니면 멤버들 중 process_priority 점수가 가장 높은 것
     이름 정규화: comm / argv0 / node·python·bun 런처 뒤 스크립트 경로,
       패키지 경로(@openai/codex 등), Windows cmd/powershell 인자까지 해석 detect/mod.rs:388-960
```

OS 레벨 해설:
- **tpgid**: `/proc/<pid>/stat`의 8번째 필드는 그 프로세스의 controlling tty의 foreground pgrp(`tty->pgrp`)다. pane 쉘 PID 하나만 알면 그 tty의 foreground job을 알 수 있다. 쉘이 `claude`를 실행하면 job control 쉘은 새 pgrp를 만들고 `tcsetpgrp(ttyfd, pgrp)`를 호출하므로 tpgid가 claude의 pgrp로 바뀐다. 사용자가 `Ctrl+Z`하면 쉘이 다시 자기 pgrp로 돌려놓아 tpgid가 쉘 pgrp가 된다 → herdr가 "에이전트가 백그라운드로 감"을 인지 (`AgentJobTracker` `ade/herdr/src/pane/background_agent.rs:33`, 전환 로그 `pane.rs:673-680`).
- **`tcgetpgrp(master_fd)`** 경로도 있다: PTY actor에 `ForegroundProcessGroup` 제어 명령을 보내면 `platform::foreground_process_group_id_for_tty_fd(master)` → `libc::tcgetpgrp(fd)` (`pty/actor/unix.rs:307-314, 696-700`, `platform/linux.rs:665-668`). **(커널 배경지식)** Linux에서 PTY master에 `TIOCGPGRP`를 하면 링크된 slave tty의 pgrp를 반환한다. 감지 tick은 주로 /proc 경로를, handoff·특정 API는 이 fd 경로를 쓴다.
- **`HERDR_PROCESS_DETECTION=child-groups`**: tpgid를 노출하지 않는 환경용 폴백. 쉘의 자식들 중 쉘과 다른 pgrp 중 가장 큰 값을 foreground로 간주 (`linux.rs:408-456`, `:279-299`). 주석대로 백그라운드 job과 구분 불가능하므로 명시적 opt-in.
- **WSL 버그 회피**: `/proc/<pid>/cmdline` 읽기는 커널 `access_remote_vm`을 타는데, WSL에서 종료 중인 멀티스레드 프로세스면 무한 블록될 수 있어 상태가 `D/Z/X`면 읽지 않고, WSL에서는 comm만으로 식별되면 cmdline을 건너뜀 (`linux.rs:378-386`, `:757-763`).
- **환경변수 힌트**: `/proc/<pid>/environ`에서 herdr 에이전트 identity 힌트를 읽기도 함 (`linux.rs:788-799`) — 래퍼 스크립트 뒤에 숨은 에이전트 식별용.

### 6.3 화면 패턴으로 상태 추정 — 선언적 manifest 규칙 엔진
상태 열거: `Idle / Working / Blocked / Unknown` (`detect/mod.rs:11-20`). API에는 여기에 `Done`이 추가되는데 이는 **"Idle인데 사용자가 아직 안 본 것"** 이다 (`ade/herdr/src/app/api_helpers.rs:96-107`). 즉 "완료" 상태는 별도 감지가 아니라 working→idle 전이 + 미확인 플래그.

엔진 구조:
- 에이전트별 TOML manifest 22개를 바이너리에 `include_str!` (`ade/herdr/src/detect/manifest.rs:240-263`). 로드 우선순위: 로컬 override `~/.config/herdr/agent-detection/<agent>.toml` > 원격 캐시 > 번들 (`manifest.rs:589-686`, `:1119-1125`).
- 각 rule = `{id, state, priority, region, matcher(contains / regex / line_regex / any / not …), visible_idle|visible_blocker|visible_working, skip_state_update}`.
- `region` 종류 (`manifest.rs:1276-1314`): `osc_title`, `osc_progress`, `whole_recent`, `bottom_lines(N)`, `bottom_non_empty_lines(N)`, `top…`, `after_last_horizontal_rule`, `prompt_box_body`, `above_prompt_box`, `last_non_empty_above_prompt_box`, `after_last_prompt_marker` 등 — TUI 레이아웃(입력 박스, 구분선) 단위로 잘라 오탐을 줄인다.
- 평가: 모든 rule을 평가해 **매치된 것 중 priority 최대**를 채택 (`manifest.rs:431-470`). 아무것도 안 맞으면 식별된 에이전트면 `Idle`, 아니면 `Unknown` (fallback, `manifest.rs:519-560`).
- 복잡도 상한: rule 128개, gate 깊이 8, matcher 1024개, matcher 512자 (`manifest.rs:268-273`, 검증 `validate_manifest` `:915`). Rust `regex` 크레이트는 선형시간 엔진이라 원격 manifest로 ReDoS를 일으키기 어렵다 **(라이브러리 배경지식)**.

Claude Code manifest 예시 (`ade/herdr/src/detect/manifests/claude.toml`, rule 17개):
| rule | state | priority | region | 신호 |
|---|---|---:|---|---|
| `osc_title_working` (:8) | working | 1100 | osc_title | 타이틀이 Braille 스피너(U+2800–28FF) 또는 반원(◐◑◒◓)+공백으로 시작 |
| `transcript_viewer` (:65) | unknown + skip | 1000 | bottom 3줄 | 트랜스크립트 뷰어 화면이면 상태 갱신 안 함 |
| `live_blocked_form` (:80) | blocked | 980 | after_last_horizontal_rule | "esc to cancel" + "enter to confirm/select" |
| `live_turn_working` (:17) | working | 970 | bottom 12줄 | "esc to interrupt", `✻ … (12s` 형태 진행 줄 |
| `osc_title_idle` (:230) | idle | 250 | osc_title | 타이틀이 `✳ ` 로 시작 |
| `osc_progress_idle` (:238) | idle | 250 | osc_progress | OSC 9 `4;0` (progress 종료) |

상태 전이 안정화 (`ade/herdr/src/pane/agent_detection.rs`):
- **Working → 단순 Idle 히스테리시스**: 화면상 명시적 idle chrome(`visible_idle`)이나 blocker가 아니면, 100ms 간격 3회 확인 또는 최대 700ms까지 Working을 유지 (`agent_detection.rs:5-9, 39-78`). 스피너 프레임 사이 깜빡임으로 "완료" 알림이 튀는 것 방지.
- 에이전트 시작 직후 3초 grace (`:12-13`), 가시 신호 800ms마다 refresh (`:10-11`).
- 화면 읽기 최적화: 내용 시퀀스 번호(`detection_content_seq`)가 안 바뀌었고 idle이면 화면 스캔 생략 (`agent_detection.rs:81-108, 150-182`).
- 참고: `AgentDetection.visible_working` 주석은 "PTY activity is the normal working authority"라고 하지만 (`detect/mod.rs:42-45`), 현재 코드에서 PTY 출력량 기반 working 판정 로직은 찾지 못했다. 실제 working 판정은 manifest 규칙(스피너·"esc to interrupt")에 의존 **(추정: 과거 설계의 잔재 주석)**.

### 6.4 원격 manifest 자동 갱신
- 기본 카탈로그 `https://herdr.dev/agent-detection/index.toml` (`ade/herdr/src/detect/manifest_update.rs:16`), 백그라운드 스레드 `herdr-manifest-check` (`ade/herdr/src/app/mod.rs:614`).
- `curl -sfL --retry 2 --connect-timeout 5 --max-time 15 --max-filesize N`을 자식 프로세스로 실행 (`manifest_update.rs:509-557`). **서명 검증은 없고** 버전 단조 증가(다운그레이드·같은 버전 내용 변경 거부)만 검사 후 원자적 write (`:314-346`, `:439-471`).
- 에이전트 CLI가 UI 문구를 바꿔도 herdr 릴리스 없이 규칙만 갱신할 수 있게 하는 장치. `AGENTS.md:197-205`가 "manifest hot-reload loop"(`herdr server reload-agent-manifests`)로 라이브 스모크 테스트하는 개발 절차를 규정.

### 6.5 지원 에이전트 목록
`Agent` enum 24종 (`detect/mod.rs:50-75`, `ALL` `:77-102`):

| 에이전트 | 프로세스명 별칭 (`lookup_agent` `detect/mod.rs:205-238`) | 화면 manifest | integration(hook/plugin) |
|---|---|---|---|
| Claude Code | claude, claude-code | O | O (SessionStart → 세션 ID만) |
| Codex | codex | O | O (세션 ID) |
| Gemini | gemini | O | – |
| Cursor | cursor, cursor-agent | O | O |
| Devin | devin, devin-cli | O | O |
| Antigravity | agy, antigravity | O | O (세션 ID only) |
| Cline | cline | O | – |
| OMP | omp | **X** | O (full lifecycle) |
| Mastracode | mastracode, mastra-code | **X** | O (full lifecycle) |
| OpenCode | opencode, opencode2 | O | O (full lifecycle, JS plugin) |
| GitHub Copilot | copilot, ghcs | O | O |
| Kimi | kimi, kimi-code | O | O (full lifecycle) |
| Kiro | kiro, kiro-cli | O | – |
| Droid | droid | O | O |
| Amp | amp, amp-local | O | – |
| Grok | grok, grok-build | O | O |
| Hermes | hermes, hermes-agent | O | O (Python plugin, 세션 ID only) |
| Kilo | kilo, kilo-code | O | O (full lifecycle) |
| Qoder | qodercli, qoder | O | O |
| Qwen Code | qwen, qwen-code | O | O (세션 ID only) |
| Letta | letta, letta-code | O | O (세션 ID only) |
| Maki | maki | O | – |
| Muse | muse, muse-bin-<ver> | O | – |
| Pi | pi | O | O (full lifecycle, TS extension) |

(SCREEN_MANIFEST_AGENTS 22개 `detect/mod.rs:104-127`; integration asset 디렉터리 18개 `src/integration/assets/*`; full-lifecycle 집합 `detect/mod.rs:337-347`, 세션-ID-only 집합 `:349-357`.)

---

## 7. Socket API — 외부 통합이 상태를 보고하는 프로토콜

### 7.1 전송 계층
- `AF_UNIX SOCK_STREAM`, 경로 `herdr.sock`(0600). 별도 accept 스레드 `herdr-api-accept` + 연결마다 `herdr-api-conn` 스레드 (`ade/herdr/src/api/server.rs:122, 172-176`).
- **연결당 요청 1개**: 첫 줄(최대 1MiB, 5초 타임아웃)을 읽어 `serde_json::from_str::<Request>` → 응답 한 줄 쓰고 종료 (`api/server.rs:32-34, 328-376`). 예외는 `events.subscribe`/wait류로, 연결을 유지하며 이벤트를 줄 단위로 스트리밍 (`stream_subscriptions` `:811`).
- 요청 형식: `{"id":"<string>","method":"<name>","params":{…}}` — `#[serde(tag="method", content="params")]` (`ade/herdr/src/api/schema.rs:36-41`, `ade/herdr/src/api/schema/operations.rs:17`). 응답: `{"id":…,"result":{…}}` 또는 `{"id":…,"error":{"code":…,"message":…}}`.
- API 요청은 `api_tx`(tokio unbounded channel)로 앱 이벤트 루프에 전달되어 **단일 스레드(이벤트 루프)에서 직렬 처리** (`server/headless/bootstrap.rs:39-51`, `server/headless.rs:483-488`). 앱 응답 타임아웃 5초 (`api/server.rs:31`).
- JSON 스키마는 `schemars`로 자동 생성되어 `docs/next/api/herdr-api.schema.json`으로 배포 (`ade/herdr/Cargo.toml:16`).
- CLI(`herdr pane …`)는 이 소켓의 얇은 클라이언트 (`ade/herdr/src/api/client.rs:185-236`).

### 7.2 메서드 (102개, `ade/herdr/src/api/schema.rs:45-~150`)
그룹별 대표:
- `ping`, `server.stop`, `server.live_handoff`, `server.reload_config`, `server.reload_agent_manifests`
- `workspace.*`(create/list/focus/rename/move/close/report_metadata), `worktree.*`, `tab.*`
- `pane.split/swap/move/zoom/resize/close/read/send_text/send_keys/send_input/wait_for_output/process_info`
- `agent.list/get/read/explain/start/prompt/wait/send_keys/focus/rename`
- **상태 보고 계열**: `pane.report_agent`, `pane.report_agent_session`, `pane.report_metadata`, `pane.clear_agent_authority`, `pane.release_agent`
- `events.subscribe`, `events.wait` — 이벤트: `pane.agent_status_changed`, `pane.agent_detected`, `pane.output_matched`, `pane.exited`, `workspace.*`, `tab.*`, `layout.updated` … (`ade/herdr/src/api/schema/events.rs`)
- `integration.list/install/uninstall`, `plugin.*`

### 7.3 상태 보고 프로토콜 3종

**(A) `pane.report_agent` — full lifecycle 훅** (`ade/herdr/src/api/schema/panes.rs:405-422`)
```json
{"id":"herdr:opencode:…","method":"pane.report_agent",
 "params":{"pane_id":"$HERDR_PANE_ID","source":"herdr:opencode","agent":"opencode",
           "state":"working|idle|blocked|unknown","message":"…","seq":<u64 단조증가>,
           "agent_session_id":"…","agent_session_path":"…","resume_argv":["opencode","--session","…"]}}
```
- `seq`로 순서 역전된 늦은 보고를 버림 **(추정: 필드 의미)**. `source`+`agent` 쌍이 full-lifecycle 화이트리스트에 있으면 해당 pane의 감지 authority가 `Hook`이 된다.
- `resume_argv`는 재시작 후 실행될 명령이므로 검증: 첫 인자는 경로가 아닌 plain 명령 이름(`[A-Za-z0-9_.-]`), 제어문자·작은따옴표 금지, 개수·바이트 상한 (`ade/herdr/src/agent_resume.rs:58-89`).

**(B) `pane.report_agent_session` — 세션 identity만** (`panes.rs:427-443`)
- Claude/Codex 등 대부분의 hook은 상태가 아니라 **세션 ID(재개용)** 만 보고하고, 상태는 화면 감지에 맡긴다. Claude hook 스크립트 (`ade/herdr/src/integration/assets/claude/herdr-agent-state.sh`):
  - `HERDR_ENV=1`, `HERDR_SOCKET_PATH`, `HERDR_PANE_ID` 확인 → Claude가 stdin으로 주는 hook JSON을 `mktemp` 파일로 받음 → `hook_event_name == "SessionStart"`이고 서브에이전트(`agent_id`)가 아닐 때만 →
  - 내장 python3가 `socket.socket(AF_UNIX, SOCK_STREAM)`, `connect($HERDR_SOCKET_PATH)`, `sendall(json + "\n")`, `recv(4096)`, 0.5초 타임아웃 (`:88-99`). 실패는 전부 무시 — 에이전트 동작을 절대 막지 않는 fire-and-forget.
- 설치는 `herdr integration install claude`가 `~/.claude/settings.json`의 `hooks` 객체를 JSONC CST 편집으로 수정 (`ade/herdr/src/integration/claude_settings.rs:65-125`).

**(C) OSC 7501 — in-band 프로그램 상태 (소켓 불필요)**
- 프로그램이 자기 stdout에 `ESC ] 7501 ; state=working:app=claude ESC \` 같은 시퀀스를 쓰면, herdr가 PTY 바이트 스트림에서 가로챔 (`ade/herdr/src/pane/osc.rs:540-544`).
- 파서 (`osc.rs:592-623`): payload ≤ 4096−헤더, 제어문자 금지, `key=value` 를 `:`로 구분, `state ∈ {working, blocked, idle|done|error→Idle, clear}`, `app=<agent label>`, `id`는 현재 root만 허용. `ESC ] 7501 ; ? ST`는 지원 여부 질의.
- 이게 활성이면 authority `Program`이 되어 다른 감지를 모두 끈다(§6.1). 소켓·환경변수 없이 **SSH 너머 원격 프로세스도** 보고 가능하다는 것이 장점.

**(D) 대기·조율 API** — 에이전트가 다른 에이전트를 부리는 용도
- `agent.prompt{target,text,wait:{until:[blocked,done…],timeout_ms}}` → 텍스트+Enter 지연 전송(§4.2) 후 상태 도달까지 대기 (`ade/herdr/src/api/schema/agents.rs:201-206`, `ade/herdr/src/api/wait.rs`).
- `agent.wait{target,until,timeout_ms}` (`agents.rs:34-42`), `pane.wait_for_output`(정규식 출력 매치).
- `skills/herdr/SKILL.md`가 에이전트에게 "`HERDR_ENV=1`일 때만 herdr CLI로 이웃 pane을 조작하라"고 가르친다 (`ade/herdr/skills/herdr/SKILL.md:1-20`).

---

## 8. 워크스페이스 · 탭 · pane 모델

```
AppState                                         app/state.rs:898
 ├─ workspaces: Vec<Workspace>                    (사이드바의 행)
 │    Workspace {id, custom_name, identity_cwd,    workspace.rs:176-207
 │               git 캐시(branch, ahead/behind), worktree_space,
 │               public_pane_numbers, tabs: Vec<Tab>, active_tab}
 │      └─ Tab {custom_name, number, root_pane,    workspace/tab.rs:38-52
 │              layout: TileLayout, panes: HashMap<PaneId, PaneState>, zoomed}
 │            └─ TileLayout {root: Node, focus, prev_focus}   layout.rs:84-92
 │                 Node = Pane(PaneId) | Split{direction, ratio:f32, first, second}  layout.rs:73-81
 ├─ terminals: HashMap<TerminalId, TerminalState>   (pane에 붙은 터미널 메타: 에이전트, 상태, cwd…)
 └─ (서버) TerminalRuntimeRegistry{TerminalId → TerminalRuntime(PTY, 파서, 감지 task)}
                                                  terminal/runtime_registry.rs:11
```
- **BSP 타일링**: tmux와 같은 이진 분할 트리. `PaneId`는 전역 원자 카운터 (`layout.rs:11-24`). 스냅샷도 같은 트리 구조(`LayoutSnapshot`) (`persist/snapshot.rs:139-147`).
- **Workspace = 프로젝트 단위**: cwd 기반으로 이름·Git 상태를 자동 유도 (`workspace.rs:179-194`). tmux의 "session"에 해당하지만 하나의 서버 안에 여러 개.
- **Git worktree 통합**: `prefix+shift+g`로 현재 repo의 worktree를 만들어 새 workspace로 엶 — 에이전트마다 격리된 checkout을 주는 용도 (`ade/herdr/src/worktree.rs`, `worktree.*` API, `[worktrees] directory = "~/.herdr/worktrees"` `main.rs:234-235`). **이것이 herdr의 유일한 "격리" 수단이며 파일시스템/프로세스 샌드박스는 없다.**
- **Named session** (`herdr --session NAME`): 서버 인스턴스 자체를 분리(별도 데이터 디렉터리·소켓) (`session.rs:163-169`). tmux의 `-L socket`에 가까움.
- **Popup**: 탭 레이아웃을 바꾸지 않는 세션 모달 터미널 (`[[keys.command]] type="popup"`, `main.rs` 기본 config).
- 공유 상태 vs 프레젠테이션 상태 분리 원칙: workspace/tab/pane/agent 메타는 서버, 사이드바 레이아웃·선택·색은 클라이언트 (`AGENTS.md:66-81`).

---

## 9. 설정 · 확장

### 9.1 설정 파일
- `~/.config/herdr/config.toml` (`HERDR_CONFIG_PATH`로 override), `herdr --default-config`로 주석 달린 기본값 출력 (`main.rs:66-~240`).
- 최상위 섹션: `onboarding, theme, terminal, session, server, update, keys, ui, worktrees, advanced, experimental, remote` (`ade/herdr/src/config/model.rs:313-326`).
- 대표 키: `keys.prefix = "ctrl+b"`(tmux와 동일, `main.rs:144`), `terminal.default_shell`, `terminal.shell_mode(auto|login|non_login)`, `terminal.new_cwd(follow|home|current|경로)`, `terminal.kitty_graphics`, `update.channel(stable|preview)`, `update.manifest_check`, `server.headless_cols/rows`, `experimental.allow_nested`(기본 false — pane 안에서 herdr 재실행 차단 `model.rs:1077-1079`), `experimental.pane_history`.
- `[[keys.command]]` 사용자 명령: `type = "shell"`(백그라운드), `"pane"`(임시 pane), `"popup"`(모달) — 예: `prefix+alt+g`로 lazygit 팝업.
- `herdr server reload-config`로 실행 중 서버에 재적용.

### 9.2 확장 지점
| 확장 | 메커니즘 | 근거 |
|---|---|---|
| **에이전트 감지 규칙** | `~/.config/herdr/agent-detection/<agent>.toml` 로컬 override, 원격 카탈로그 | `detect/manifest.rs:1119-1125` |
| **에이전트 integration** | `herdr integration install <agent>` → 각 에이전트의 hook/plugin 설정 파일 편집 + `herdr-agent-state.{sh,ps1,js,ts,py}` 배치 | `src/integration/assets/*`, `integration/targets.rs` |
| **플러그인** | `herdr-plugin.toml` manifest: `build`, `startup`, `actions`, `events(on=…)`, `panes`, `link_handlers` — 전부 **임의 argv 명령** 실행 | `ade/herdr/src/app/api/plugins/manifest.rs:12-98`, `ade/herdr/src/plugin_installations.rs:271` |
| **소켓 API / CLI** | 외부 프로그램이 JSON으로 제어 | §7 |
| **OSC 7501** | 프로그램이 출력 스트림으로 상태 보고 | §7.3(C) |
| **Agent skill** | `herdr --skill`이 SKILL.md 출력 → 에이전트에게 herdr 사용법 주입 | `main.rs` `--skill`, `skills/herdr/SKILL.md` |

플러그인 실행: `herdr-plugin-command` 스레드에서 자식 프로세스로 실행, stdout/stderr 별도 스레드로 수집 (`ade/herdr/src/app/api/plugins/runtime.rs:121, 315, 322`). 환경변수 `HERDR_PLUGIN_ID/ROOT/STATE_DIR/CONFIG_DIR/CONTEXT_JSON` 주입.

**MCP**: herdr는 MCP 서버/클라이언트를 구현하지 않는다. 소스에서 `mcp` 문자열은 Claude manifest의 "MCP tasks still running" 감지 규칙과 Cursor hook 정리(`beforeMCPExecution`) 정도뿐이다 (`ade/herdr/src/integration/targets.rs:1290`). 에이전트 연동은 **CLI + Unix 소켓 JSON API + SKILL.md** 조합으로 대체한다.

---

## 10. 보안 관점

| # | 항목 | 관찰 | 영향/평가 |
|---|---|---|---|
| 1 | **소켓 접근 제어 = 파일 권한뿐** | 두 소켓 모두 bind 후 `chmod 0600` (`ipc.rs:362-366`, `api/server.rs:90-91`, `server/headless.rs:331-332`). `SO_PEERCRED`는 **로그용 peer 설명에만** 사용 (`platform/unix_common.rs:403-419`, `platform/linux.rs:714-727`) — UID 검사·인증 토큰 없음 | 같은 UID의 모든 프로세스가 전체 세션을 제어 가능(`pane.send_text`로 다른 pane에 명령 주입 등). tmux와 동일한 신뢰 모델 |
| 2 | bind→chmod 사이 경쟁 | `bind()` 직후 umask 권한으로 잠깐 존재. 소켓 위치가 `~/.config/herdr`(보통 0700/0755 홈 하위) | 실질 위험 낮음. `$XDG_RUNTIME_DIR` 대신 홈을 쓰므로 NFS 홈이면 다른 호스트와 경로 공유 문제 가능 **(추정)** |
| 3 | **pane 내부 프로세스에 제어권 상속** | 모든 pane에 `HERDR_SOCKET_PATH`, `HERDR_BIN_PATH` 주입 (`integration/env.rs:28-33`) | 에이전트가 실행한 신뢰되지 않은 코드(예: 악성 npm 스크립트)도 소켓에 접속해 **이웃 pane(권한 높은 쉘/다른 에이전트)에 입력을 보낼 수 있음** → 에이전트 샌드박스 우회 측면 채널. 에이전트 자체 샌드박스가 Unix 소켓 connect를 막지 않으면 유효 **(추정)** |
| 4 | **OSC 7501 / 타이틀 스푸핑** | 출력 스트림의 어떤 프로그램이든 상태를 주장 가능 (`pane/osc.rs:540-623`). `cat`한 파일 안의 이스케이프도 해당 | 상태 표시 위조(blocked를 idle로 등) 수준. 길이·제어문자 제한 있음. 권한 상승 없음 |
| 5 | OSC 52 클립보드 | pane의 OSC 52 쓰기를 `AppEvent::ClipboardWrite` → 클라이언트 → 호스트 터미널로 중계 (`pane.rs:2893-2900`, `ServerMessage::Clipboard`) | 원격/에이전트 출력이 사용자 클립보드를 덮어쓸 수 있는 일반적 터미널 위험 |
| 6 | 원격 감지 manifest | `curl`로 HTTPS 다운로드, **서명 없음**, 버전 단조성·복잡도 상한만 검사 (`detect/manifest_update.rs:239-346, 509`) | herdr.dev 탈취 시 감지 결과 조작 가능(코드 실행은 아님). `update.manifest_check=false`로 끌 수 있음 |
| 7 | `/proc` 읽기 | `/proc/<pid>/{stat,cmdline,environ,cwd,task/*/children}` 반복 읽기, 예산 제한 (`platform/linux.rs:36-57`) | 같은 UID 프로세스 환경변수(=API 키 포함 가능)를 읽지만 herdr 내부에서 identity 힌트 파싱에만 사용 (`linux.rs:788-799`) |
| 8 | 플러그인·integration | 플러그인 manifest 명령은 무제한 실행, integration은 `~/.claude/settings.json` 등 타 도구 설정을 수정해 훅 등록 | 설치 = 완전 신뢰. hook 스크립트는 `mktemp` + `trap rm`으로 임시파일 처리 |
| 9 | resume_argv | 소켓으로 받은 명령이 재시작 시 pane에서 실행되므로 plain command name·문자 제한 검증 (`agent_resume.rs:58-89`), 공식 source 화이트리스트 (`:328-350`) | 같은 UID 공격자에겐 의미 없는 경계지만 경로 실행/따옴표 주입은 차단 |
| 10 | Live handoff | 소켓 0600 + 랜덤 토큰 줄 검증 (`server/handoff.rs:151-167, 330-334`), SCM_RIGHTS fd 전달 | 같은 UID 내 경쟁자 차단용. 적절 |
| 11 | 프로토콜 파싱 | 길이 prefix 상한(2MiB/32MiB) 선검사, 잔여 바이트 거부 (`protocol/wire.rs:1679-1712`), API 첫 줄 1MiB/5s (`api/server.rs:32-34`) | DoS 방어 기본기 양호 |
| 12 | 원격 | `ssh -o ControlMaster=auto -o ControlPersist=600` (`remote/attach.rs:1430-1441`), 저장 머신은 strict host key, 원격에 herdr 바이너리 설치(승인 절차) | ControlPersist 동안 같은 UID 프로세스가 마스터 연결 재사용 가능 — 일반적 SSH 멀티플렉싱 위험 |
| 13 | 격리 | **프로세스/파일시스템/네트워크 샌드박스 없음**. 에이전트는 사용자 권한 그대로 실행. 격리는 git worktree(작업 디렉터리 분리) 수준 | herdr는 런타임/관찰자이지 보안 경계가 아님 |

---

## 11. 특징 · 장단점 · tmux와의 차이

### 11.1 특징 요약
1. **에이전트 상태 인지 멀티플렉서**: 프로세스(tpgid + /proc 트리) × 화면(manifest 규칙) × 훅(JSON) × in-band(OSC 7501)의 4중 신호를 authority 우선순위로 조정.
2. **Ghostty 터미널 코어 재사용**: VT 파싱·키 인코딩·Kitty 그래픽을 검증된 Zig 엔진에 위임 → 호환성 높음, 대신 빌드에 Zig 필요.
3. **thin client + 서버 렌더 surface**: 크롬은 클라이언트, pane 내용은 서버의 행 단위 delta. SSH 원격도 같은 프로토콜을 stdio로 중계.
4. **Live handoff**: SCM_RIGHTS로 PTY master fd를 새 바이너리에 넘겨 **에이전트를 죽이지 않고 서버 업그레이드**.
5. **에이전트 간 협업 API**: `agent.prompt --wait until=blocked` 같은 "다른 에이전트가 진짜로 멈출 때까지 대기" 프리미티브.

### 11.2 장점
- 기존 CLI 에이전트를 수정 없이 그대로 사용(래핑 아님) — 업스트림 업데이트를 따라가기 쉬움.
- 감지 규칙이 데이터(TOML)라서 에이전트 UI 변경에 릴리스 없이 대응(원격 manifest).
- pane당 전용 PTY 스레드 + poll + self-pipe로 단순하고 backpressure가 명확.
- 성능 규율이 문서화(`AGENTS.md` multiplicative paths, `/proc` 스캔 예산).
- 크로스플랫폼(Linux/macOS/Windows ConPTY), 마우스·키보드 동등 지원.

### 11.3 단점/한계
- 화면 스크래핑 기반 감지는 본질적으로 취약 — manifest 22개 × 에이전트 UI 변경 추적 부담(커밋 로그에 "tighten copilot blocker…" 류가 다수).
- 소켓 인증이 파일 권한뿐이고 pane 내부에 제어 소켓 경로를 노출 → 에이전트가 실행한 코드가 세션 전체를 조작할 수 있는 구조.
- 샌드박스 없음(격리는 git worktree 수준).
- 재부팅 시 프로세스는 사라지고 레이아웃 + 에이전트 resume 명령만 복원.
- 빌드 의존성 무거움(Zig 툴체인 + 35만 라인 벤더 코드), 코드베이스 대형(제품 코드 약 17만 라인).
- 소켓이 `$XDG_RUNTIME_DIR`가 아닌 `~/.config` 아래.

### 11.4 tmux와의 차이
| 관점 | tmux | herdr |
|---|---|---|
| 서버/클라 | 단일 바이너리, `fork()` 후 데몬 | 단일 바이너리, `herdr server`를 `setsid` 자식으로 spawn (`platform/mod.rs:411-424`) |
| 소켓 | `/tmp/tmux-UID/default` (디렉터리 0700) | `~/.config/herdr/herdr-client.sock` + JSON API `herdr.sock` 두 개 |
| 클라 프로토콜 | imsg 기반, 서버가 클라 tty에 직접 출력 | bincode 프레임, client-shell 모드는 **클라이언트가 UI를 그림** |
| VT 에뮬레이션 | 자체 `input.c` 파서 + grid | libghostty-vt (Zig) FFI |
| 크기 정책 | 기본 가장 작은 클라이언트(`window-size`) | foreground(최근 활동) 클라이언트 크기, 무클라 시 120×40 |
| 에이전트 상태 | 없음(`monitor-activity/silence` 정도) | working/blocked/idle/done + 알림 + `agent.wait` |
| 외부 제어 | `tmux send-keys`, control mode(`-CC`) | JSON 소켓 API 102개 메서드 + 이벤트 스트림 + OSC 7501 |
| 재부팅 지속성 | 없음(tmux-resurrect 플러그인) | 내장 `session.json` + 에이전트 resume |
| 무중단 업그레이드 | 불가(서버 재시작 필요) | live handoff (SCM_RIGHTS로 PTY fd 이관) |
| 원격 | ssh 안에서 tmux 실행 | `herdr --remote`: 로컬 렌더 + ssh stdio 브리지, 다중 머신 federation |
| 키 | prefix `C-b` | prefix `ctrl+b` 동일 + 마우스 1급 지원 |
| pane 종료 | 프로세스 그룹에 SIGHUP | **세션 전체**(`/proc` SID 스캔)에 HUP→TERM→KILL 250ms 간격 |
| 라이선스/언어 | ISC, C | Apache-2.0, Rust(+Zig 벤더) |

---

## 부록 A. 핵심 호출 체인 모음

```
[키 입력 → 에이전트]
 사용자 키 → client stdin(raw) → raw_input 파서 → ClientShellPaneInput{events}
  → (bincode) → server client_transport 리더 스레드 → ServerEvent
  → HeadlessServer 루프 → pane_input::apply_client_pane_input_events   server/pane_input.rs:211
  → runtime.encode_terminal_key (ghostty KeyEncoder)                    server/pane_input.rs:327
  → PaneRuntime → PtyIoActorHandle::try_write_user_input → data 채널 + wake
  → herdr-pty-N 스레드 poll → write(master_fd)
  → 커널 pty → n_tty line discipline(raw 모드면 그대로) → slave → claude read(0)

[에이전트 출력 → 화면]
 claude write(1) → slave → master readable → poll(POLLIN) → read_once(8KiB)  pty/actor/unix.rs:823
  → on_read → PaneTerminal::process_pty_bytes → OSC 0/2/9/7501 수집 → ghostty_terminal_vt_write
  → render_dirty.request_pty + render_notify                            pane.rs:2876-2880
  → HeadlessServer 루프 render → PaneSurface delta → client-writer 스레드 → 클라 합성 → 사용자 tty

[상태 감지]
 감지 task tick(300/500ms) → /proc/<shell>/stat tpgid → foreground job(/proc children BFS)
  → identify_agent_process_in_job → 화면 하단 텍스트 + OSC title/progress
  → manifest::detect_with_osc (priority max) → 히스테리시스 → AppEvent → API 이벤트
    pane.agent_status_changed → 사이드바/알림/agent.wait 해제
```

## 부록 B. 확인하지 못한/추정 사항
- `seq` 필드의 정확한 순서 판정 로직(같은 source 내 단조 증가 비교로 추정).
- PTY 출력량 기반 working 판정은 주석에만 존재하고 코드에서 확인되지 않음.
- 서버가 클라이언트보다 먼저 종료될 때의 좀비 잔존 여부(코드상 `Child` drop만 확인).
- NFS 홈 디렉터리에서의 소켓 동작.
