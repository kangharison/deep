# Amazon 이직 준비 — 매일 기록

- 운영 방식: [[README]] (`deep/notes/career/amazon-prep/README.md`)
- 계획의 근거: [[nitro-io-stack-jd-roadmap]]
- 항목 형식: **계획 → 한 일 → 증거 → 막힌 곳 → 이월**. 증거가 없으면 "한 일"에 적지 않는다.

---

## 현재 위치

| 항목 | 값 |
|---|---|
| 단계 | 환경 정비 + 첫 업스트림 과제 준비 (로드맵 P0·P4의 앞부분) |
| 주차 | 1주차 (2026-12-15 ~ 12-20) |
| 가장 급한 막힘 | 작업 호스트에 KVM이 없다 ([[README]] §6). 풀리기 전에는 측정과 KVM 실습을 못 한다 |
| 다음 큰 결과물 | NSSR 에뮬레이션을 직접 다시 구현한 브랜치와 검증 로그 |

## 먼저 알아 둘 것: QEMU는 AI가 만든 코드를 받지 않는다

`qemu-debug/qemu-11.1.2/docs/devel/code-provenance.rst:288`의 정책이다. QEMU 프로젝트는 AI가 생성했거나 거기서 파생된 것으로 보이는 기여를 거절한다. 조사, 정적 분석, 디버깅에 AI를 쓰는 것은 결과물이 패치에 들어가지 않는 한 괜찮다고 적혀 있다.

지금 로컬에 있는 QEMU 패치 두 개(`43e5e6baec` NSSR, `045e8fd98f` multi-PF SR-IOV)는 커밋에 `Co-Authored-By: Claude`가 붙어 있다. **이 상태로는 qemu-devel에 보낼 수 없다.**

그래서 이렇게 한다.

- **공개 증거로 쓸 코드는 직접 쓴다.** Claude는 스펙과 기존 코드 설명, 리뷰, 디버깅, 환경 준비만 맡는다. 면접에서 설명해야 할 코드이므로 실력 면에서도 이쪽이 맞다.
- QEMU에 낼 패치는 깨끗한 브랜치에서 스펙을 보고 직접 구현한다. 기존 AI 작성 패치를 본 적이 있으므로 "파생"으로 볼지는 메인테이너 판단에 달려 있다. 제출할 때 경위를 숨기지 않고 밝힌다.
- 리눅스 커널은 정책이 다르다. `qemu-debug/linux-7.2/Documentation/process/coding-assistants.rst`에 따르면 AI 도움을 받은 기여는 `Assisted-by:` 태그를 달고, 사람이 `Signed-off-by`로 책임진다.
- SPDK의 정책은 아직 확인하지 않았다. 제출 전에 확인한다.

---

## 1주차 계획 (2026-12-15 화 ~ 12-20 일)

| 날짜 | 주 과제 (80분) | 완료 기준 |
|---|---|---|
| 12-15 화 | ① 실습 장비 결정: VirtualBox 중첩 가상화를 켤지, 실물 리눅스 장비를 쓸지. ② NVMe Base 스펙에서 NVM Subsystem Reset 부분 읽기(CAP.NSSRS, NSSR 레지스터, CSTS.NSSRO, 리셋 범위) | 장비 결정을 이 문서에 적었다. NSSR 동작을 내 말로 10줄 안팎으로 적었다 |
| 12-16 수 | QEMU `hw/nvme/ctrl.c`의 리셋 경로를 직접 추적: BAR 쓰기 → `CC.EN` 변화 → 컨트롤러 리셋. NSSR 레지스터 쓰기가 지금 어떻게 처리되는지 확인. upstream master에 NSSR 지원이 이미 들어갔는지 확인 | 호출 순서를 그림으로 그렸다. upstream 상태를 확인했다 |
| 12-17 목 | upstream master 기준의 새 브랜치에서 NSSR 지원을 직접 구현 시작: 속성 추가, CAP 비트, NSSR 쓰기 처리 | 빌드가 되고, 게스트에서 `nvme subsystem-reset`이 "not supported" 대신 동작한다 |
| 12-18 금 | 면접 축: C로 문제 1개(연결 리스트 기반 LRU 캐시), Leadership Principles 사례 1개 초안(Dive Deep: 직접 원인을 끝까지 추적한 일), 주간 정리 | 코드가 컴파일되고 테스트를 통과한다. 사례를 STAR 형식 영어 8~10문장으로 썼다 |
| 12-19 토 | NSSR 구현 마무리: CSTS.NSSRO 유지와 clear, 서브시스템의 모든 컨트롤러 리셋. 게스트 검증 절차와 로그 정리. `checkpatch.pl` 통과 | 검증 로그가 있다. checkpatch 경고가 없다 |
| 12-20 일 | 쉼. 원하면 주간 회고 | — |

환경 쪽 일(틈틈이):

- fio 설치 또는 `fio-study` 소스 빌드
- rustup 설치 (P1에서 필요)
- 디스크 정리 (여유 12 GB)

## 2주차 예고 (12-21 ~ 12-27)

- NSSR 패치의 커밋 메시지와 커버 레터를 영어로 쓰고, 제출 여부를 결정한다(경위 공개 포함).
- 장비가 준비되면 P0 측정 틀: fio 잡 6종과 수집 스크립트.
- Rust 시작: 소유권·수명·`unsafe` 기본, 작은 프로그램 하나.

---

## 기록

### 2026-12-15 (화) — 1일차

**계획.** ① 실습 장비 결정. ② NSSR 스펙 읽고 동작을 내 말로 정리.

**한 일.**

- (Claude) JD 분석과 로드맵 문서 작성: [[nitro-io-stack-jd-roadmap]], 커밋 `64248a8`.
- (Claude) 운영 방식과 이 기록 문서 작성.
- (Claude) 작업 호스트 점검: VirtualBox VM, vCPU 4, 메모리 3.9 GB, `/dev/kvm` 없음, 디스크 여유 12 GB, fio·Rust 없음.
- (Claude) QEMU의 AI 생성 코드 거절 정책 확인. 로드맵 §6.6을 여기에 맞게 고쳤다.
- (Claude) Nitro I/O 경로 분석 문서 작성: [[nitro-io-path]] (`deep/analysis/io-virt/nitro-io-path.md`). 공개 자료로 확인한 것과 추론을 구분해 적었다. §9의 질문 7개는 사용자가 답해 볼 것.

**증거.** deep 저장소의 오늘 커밋 4개: `64248a8`(로드맵), `83db246`(운영 방식·기록), `a44e3db`(블로그 로드맵의 정책 주의), `c0801d1`(Nitro I/O 경로 분석). 다른 저장소(qemu, linux, spdk, telemetryd, fio)에는 오늘 커밋이 없다(17:01 확인). 사용자 과제 ①②의 증거는 아직 없다.

**막힌 곳.** KVM 없음(17:01 재확인: `/dev/kvm` 없음, vCPU 4, 디스크 여유 12 GB). 실습 장비를 정해야 한다.

**이월.** 사용자 과제 ①②는 저녁 세션에서 한다.

**확인이 필요한 것.** 총 실무 연차와 현재 담당 분야(목표 직급을 정하는 데 필요).

### 2026-12-16 (수) — 2일차

**계획.**

- 이월(12-15): ① 실습 장비 결정을 한 줄로 적는다. ② NSSR 스펙을 읽고 동작을 내 말로 10줄 안팎으로 적는다. 어제 두 과제 모두 증거가 없어 오늘 앞부분(40분)에 둔다.
- 오늘: QEMU `hw/nvme/ctrl.c`의 리셋 경로를 **upstream `v11.1.2` 태그 기준**으로 직접 추적한다(40분). `nvme_mmio_write()` `:8667` → `nvme_write_bar()` `:8237` → `case NVME_REG_CC` `:8289` → `nvme_ctrl_reset()` `:8028`. NSSR 쓰기(`:8333`)와 NSSRO 지우기(`:8322`)가 지금 어떻게 처리되는지 확인한다. `qemu-dev` 브랜치의 같은 파일은 AI가 작성한 패치가 들어 있으므로 보지 않는다.
- 오늘: upstream master에 NSSR 지원이 이미 들어갔는지 확인한다(10분).
- 완료 기준: 호출 순서를 그림으로 그렸다. upstream 상태를 확인해 이 문서에 적었다.

**한 일.**

- (Claude, 17:01) 준비물 확인: `v11.1.2` 태그의 `hw/nvme/ctrl.c`·`nvme.h`, 호스트 쪽 커널 코드, SR-IOV 정리 문서가 모두 있다. NVMe 스펙 PDF는 로컬에 없다.
- (Claude, 17:01) 로컬에 있는 `origin/master` 참조(`a19f59a72d`, 2026-10-16)를 읽기 전용으로 확인: NSSR은 아직 미지원이다(`hw/nvme/ctrl.c:8364`에서 `pci_nvme_ub_mmiowr_ssreset_unsupported` 트레이스만 남긴다). `v11.1.2` 이후 `hw/nvme/` 커밋 10개 중 서브시스템 리셋 관련은 없다. **이 참조는 두 달 전 것이다. `git fetch origin master`로 지금 상태를 다시 확인해야 한다.**

**증거.** deep 저장소의 오늘 커밋 `87e1451`(오늘 계획). 다른 저장소에는 오늘 커밋이 없다(17:01 확인). 사용자 과제(이월 ①②, 리셋 경로 그림, upstream 확인)의 증거는 아직 없다.

**막힌 곳.** KVM 없음(변동 없음). 오늘 과제에는 영향이 없다.

### 2026-12-17 (목) — 3일차

**계획.**

- 상황: 12-15·12-16의 사용자 과제 네 개(장비 결정, NSSR 10줄 정리, 리셋 경로 그림, upstream 확인)가 모두 증거 없이 남아 있다. 오늘은 이것들을 앞에 압축해 넣고, 구현은 **첫 조각(CAP 비트)까지만** 한다. NSSR 쓰기 처리는 12-19(토)로 넘긴다.
- 0단계(세션 첫 5분, 뒤에서 돌려 둔다): `git fetch origin master` → `origin/master`에서 새 작업 트리와 브랜치 생성 → configure → 빌드. 빌드는 vCPU 4개·메모리 3.9 GB에서 30분 넘게 걸리므로 먼저 걸어 두고 아래 1~3을 한다.
- 1단계(25분, 이월): ① 실습 장비 결정을 한 줄로 적는다. ② NVMe Base 스펙의 NVM Subsystem Reset 절과 CAP·CSTS·NSSR 레지스터 설명을 읽고 내 말로 10줄 안팎으로 적는다. 스펙 PDF는 로컬에 없다.
- 2단계(25분, 이월): 방금 받은 `origin/master`의 `hw/nvme/ctrl.c`에서 리셋 경로를 따라가 호출 순서를 그림으로 그린다. 로컬의 두 달 전 참조(`a19f59a72d`) 기준 위치는 `nvme_mmio_write()` `:8696` → `nvme_write_bar()` `:8266` → `case NVME_REG_CC` `:8318` → `nvme_ctrl_reset()` `:8057`, `case NVME_REG_CSTS` `:8351`, `case NVME_REG_NSSR` `:8362`이다. fetch 뒤에는 라인이 밀릴 수 있으니 함수 이름으로 찾는다. `qemu-dev` 브랜치는 보지 않는다.
- 3단계(10분, 이월): fetch한 master에 NSSR 지원이 들어갔는지 확인해 한 줄로 적는다.
- 4단계(40분, 오늘): 빌드가 끝나면 손대지 않은 master로 게스트를 띄워 `nvme subsystem-reset`이 거절되는 것을 먼저 재현한다. 그다음 속성 하나와 CAP.NSSRS 비트를 직접 구현한다. 볼 곳: `nvme_props[]` `:9777`, `nvme_init_ctrl()`의 CAP 설정 `:9397`~`:9404`, 매크로 `include/block/nvme.h:131`.
- 완료 기준: (a) 장비 결정 한 줄, NSSR 10줄, 호출 그림, upstream 상태가 기록돼 있다. (b) 새 브랜치가 빌드된다. (c) 게스트에서 속성을 켜면 CAP.NSSRS가 1로 보이고, 끄면 0이다.

**한 일.**

- (Claude) 면접 질문 모음 작성: [[interview-questions]], 커밋 `61608ad`.
- (Claude) Amazon 공고 구조 집계: [[amazon-posting-structure]], 커밋 `6846665`.
- (Claude) 빅테크 5곳 공고 비교와 리눅스 시스템 공고 목록: [[bigtech-posting-structure]], [[bigtech-linux-system-postings]], 커밋 `74bd851`.
- (Claude) 스토리지 공고 분석과 Amazon 스토리지 공고 83건 목록: [[bigtech-storage-postings]], 커밋 `4ed2a63`, `a6d134c`.
- (Claude, 17:01) 준비물 확인. 게스트 커널(`qemu-debug/linux-7.2/arch/x86/boot/bzImage`), `nvme` 도구가 든 initramfs(`qemu-debug/irfs.cpio.gz`), ninja·meson·gcc가 있다. 새 작업 트리 `qemu-debug/qemu-nssr`은 아직 없다. NVMe 스펙 PDF는 로컬에 없다.
- (Claude, 17:01) upstream 위치 확인(`git ls-remote`, 읽기 전용): 원격 `master`는 `7d4a0db378`이고 로컬 `origin/master`는 `a19f59a72d`(2026-10-16)에 머물러 있다. 원격이 앞서 있으며 그 커밋은 로컬에 없다. **`git fetch origin master`는 아직 실행되지 않았다.** 새 master에 NSSR 지원이 들어갔는지는 fetch한 뒤에야 확인할 수 있다.

**증거.** deep 저장소의 오늘 커밋 6개: `f8275ec`(오늘 계획), `61608ad`, `6846665`, `74bd851`, `4ed2a63`, `a6d134c`. 다른 저장소(qemu, qemu-debug/qemu-11.1.2, qemu-debug/linux-7.2, spdk-study, linux-study, telemetryd, fio-study)에는 오늘 커밋이 없다(17:01 확인). 사용자 과제(0~4단계)의 증거는 아직 없다. 오늘 Claude가 한 일은 모두 공고 조사이고, 로드맵의 구현 과제는 진행되지 않았다.

**막힌 곳.**

- KVM 없음(17:01 재확인: `/dev/kvm` 없음, vCPU 4, 메모리 3.9 GB, 디스크 여유 12 GB). 오늘 과제는 TCG로 가능하다. 새 빌드 디렉터리는 약 1.5 GB를 쓴다.
- fio와 Rust는 여전히 없다. 오늘 과제에는 필요 없다.
- `/home/harison/company/qemu` 주 작업 트리에 파일 삭제 11,480개가 스테이징돼 있다. 그 디렉터리에서 `git commit`을 하면 안 된다. fetch와 `worktree add`는 문제없다.

### 2026-12-18 (금) — 4일차

**계획.**

- 상황: 12-17 저녁 확인(17:01) 이후 어느 저장소에도 커밋이 없다(06:01 확인). 12-15~12-17의 사용자 과제(장비 결정, NSSR 10줄, 리셋 경로 그림, upstream 확인, CAP 비트)가 모두 증거 없이 남아 있다. QEMU `origin/master`는 여전히 `a19f59a72d`이고 `qemu-debug/qemu-nssr`은 없다.
- 이월 처리: 금요일은 면접 축(C·D)의 날이므로 그대로 둔다. 이월 과제 중 **0단계(fetch, 작업 트리, 빌드 걸기)만 오늘 세션 첫 5분에** 하고 뒤에서 돌려 둔다. 1~4단계(장비 결정, NSSR 10줄, 호출 그림, upstream 확인, CAP 비트)는 12-19(토)의 긴 세션으로 옮긴다. 그 결과 주차 계획의 토요일 과제(NSSR 쓰기 처리, NSSRO, checkpatch)는 2주차로 밀린다.
- 0단계(5분): `git fetch origin master` → `origin/master`에서 작업 트리 `qemu-debug/qemu-nssr` 생성 → configure → 빌드를 뒤에서 돌린다.
- 1단계(10분): 12-17 점심 질문 3개에 말로 답한다.
- 2단계(45분, 축 C): [[interview-questions]] §4의 C3. C로 고정 용량 LRU 캐시를 직접 구현한다. 이중 연결 리스트(최근 사용 순서)와 해시 테이블(키 찾기)을 함께 써서 조회와 삽입이 모두 O(1)이어야 한다. 키는 64비트 정수(LBA라고 생각한다), 값은 포인터. 용량이 차면 가장 오래 안 쓴 항목을 내보낸다. 참고로 읽을 곳: `qemu-debug/linux-7.2/include/linux/list.h:175`(`list_add`), `:258`(`list_del`), `:327`(`list_move`), `:653`(`list_last_entry`), `include/linux/container_of.h:19`, `include/linux/hashtable.h:60`(`hash_add`), `:165`(`hash_for_each_possible`), 커널의 실제 LRU 목록 `mm/list_lru.c:223`(`list_lru_add`).
- 3단계(40분, 축 D): [[interview-questions]] §5의 L1(Dive Deep). "겉으로 보인 원인과 실제 원인이 달랐던 문제를 끝까지 추적한 일"을 STAR 형식 영어 8~10문장으로 쓴다. 숫자를 최소 두 개 넣는다. 회사 기밀(제품명, 고객사, 미공개 수치)은 넣지 않는다.
- 4단계(20분): 주간 정리. [[nitro-io-stack-jd-roadmap]] §5(`deep/notes/career/nitro-io-stack-jd-roadmap.md:480`)의 수준 표에서 이번 주에 바뀐 칸이 있는지 본다. 다음 주에 하루 2시간을 실제로 어느 시간대에 둘지 정한다.
- 완료 기준: (a) LRU 캐시 코드가 `-Wall -Wextra -Werror`와 AddressSanitizer를 켠 채 컴파일되고, 직접 쓴 테스트(용량 초과 시 내보내기, 조회가 순서를 바꾸는지, 같은 키 덮어쓰기, 용량 1, 해제 뒤 누수 없음)를 통과한다. (b) Dive Deep 사례 영어 8~10문장이 파일로 있다. (c) QEMU 빌드가 걸려 있다.
