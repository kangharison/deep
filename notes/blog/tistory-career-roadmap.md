# 티스토리(kkikyul) 전공 블로그 재가동 & 커리어 개발 로드맵

- 작성: 2026-12-13
- 블로그: https://kkikyul.tistory.com/ (2019~2022.11 기록, 약 100여 편)
- 관련: [[curriculum-io-flow-1year]], [[12_e2e_boot_to_first_io]], [[nvme-sriov-qemu-vs-kernel]], [[15_spdk_vs_kernel_comparison]], [[nitro-io-stack-jd-roadmap]] (표적 직무 JD 분석과 실습 로드맵)

---

## 0. 방향 (결정 사항)

| 항목 | 결정 |
|---|---|
| 플랫폼 | 기존 티스토리 블로그를 이어서 씀 (GitHub Pages 새로 만들지 않음) |
| 공개 범위 | 전공(리눅스·커널·스토리지·가상화·임베디드)과 AI → 공개. 이커머스 → 비공개 |
| 본문 작성 | **사용자가 직접 씀.** 자동 생성 노트·강의 캡처를 그대로 붙이지 않는다 |
| Claude의 역할 | 글마다 소스 위치·자료 목록 정리, 실습 재현 환경 준비, 초안 사실 검증(코드·라인 대조), 질문 답변 |
| 커리어 축 | "공부 글 → 직접 만든 것" 순서로 이어지게 한다. 시리즈마다 끝에 **개발 결과물 글**이 붙는다 |

핵심 메시지(블로그 About에 들어갈 한 줄 후보):
> 전원 ON부터 NVMe SSD의 첫 I/O까지, 리눅스 커널 · SPDK · QEMU/하이퍼바이저를 코드와 실습으로 따라가며 직접 고쳐 보는 기록.

---

## 1. 시리즈 구조 한눈에

```
                 ┌──────────────────────────────────────────────┐
                 │ [Boot] 전원 ON → start_kernel → PCIe 열거     │  ← 척추 (모든 시리즈의 출발점)
                 └───────────────┬──────────────────────────────┘
                                 │ nvme_probe() 이후
         ┌───────────────────────┼─────────────────────────┐
         ▼                       ▼                         ▼
 [Kernel] blk-mq/NVMe       [SPDK] 커널 우회          [QEMU] 디바이스 측
  I/O 경로·인터럽트·DMA      user-space 드라이버        NVMe 에뮬레이션
         │                       │                         │
         └───────────────┬───────┴─────────────────────────┘
                         ▼
             [Hypervisor] KVM · VFIO · SR-IOV
                         │
                         ▼
             [Dev Log] 내가 고친 것 / 만든 것
       (QEMU NVMe 패치, 커널 SR-IOV, telemetryd, tracer)
```

글 제목 형식(기존 블로그와 통일): `[분류][시리즈] N. 제목`
예) `[Linux Boot][전원 ON부터 첫 I/O까지] 3. PCIe 열거 — 커널은 SSD를 어떻게 찾는가`

---

## 2. 시리즈별 글 목록

각 글의 "자료"는 **읽고 직접 다시 쓰기 위한 참고용**이다. 경로는 `company/` 기준.

### 2.1 [Linux Boot] 전원 ON부터 첫 I/O까지 (8편) — 1순위

| # | 글 | 자료 | 직접 찍을 실습 |
|---|---|---|---|
| 1 | 전체 지도: 전원 ON → 첫 NVMe I/O, 단계별 한 장 그림 | `deep/analysis/kernel/nvme-io-path/12_e2e_boot_to_first_io.md` §1 | QEMU 부팅 로그 한 장 |
| 2 | 펌웨어와 부트로더: BIOS/UEFI, GRUB, U-Boot는 커널에 무엇을 넘기나 | 12 §2, 인프런 BSP Part1(U-Boot) 노트 | QEMU `-bios`/OVMF, U-Boot `bootm` 인자 |
| 3 | 커널 압축 해제 → `start_kernel()` → initcall 순서 | 12 §3, `linux-7.2/init/main.c` | `-s -S` + gdb `b start_kernel`, `initcall_debug` |
| 4 | ACPI MCFG와 ECAM: Config Space가 메모리에 나타나는 법 | `09_pcie_config_space_and_ecam.md`, `10` §1.2 | `lspci -xxx`, `/sys/firmware/acpi/tables/MCFG` |
| 5 | PCIe 열거: 버스 스캔, BAR 할당, sysfs 등록 | `10_boot_pcie_enumeration.md` §2 | `dmesg \| grep pci`, gdb `pci_scan_device` |
| 6 | 드라이버 매칭과 `nvme_probe()` | `11_nvme_driver_init_probe.md`, 12 §5~6 | gdb `nvme_probe`, `nvme_pci_configure_admin_queue` |
| 7 | Admin Queue → Identify → I/O Queue 생성 → `/dev/nvme0n1` | 11, `02_nvme_driver_internals.md` | `nvme id-ctrl`, `/sys/block/nvme0n1/mq/` |
| 8 | initramfs와 rootfs 마운트, 그리고 첫 I/O | 12 §7, `qemu-debug/initramfs` | 직접 만든 initramfs로 부팅 |

### 2.2 [Linux Kernel] 블록 I/O 경로 해부 (8편)

| # | 글 | 자료 | 실습 |
|---|---|---|---|
| 1 | `read()` 한 번이 SSD까지 가는 길 (전체도) | `00_overview_and_full_path.md`, `07_end_to_end_app_to_device.md` | `perf trace`, bpftrace 콜체인 |
| 2 | bio와 request, 그리고 blk-mq의 SW/HW 큐 | `01_block_layer_blk_mq.md`, `notes/kernel/io_submit-to-nvme_queue_rq-flow.md` | drgn으로 hctx 덤프 |
| 3 | tagset·hctx·NVMe 큐의 연결 | `analysis/kernel/nvme-tagset-blkmq-flow.md`, `nvme-queue-init-request-queue-tagset-hctx.md` | `/sys/block/*/mq/*/cpu_list` |
| 4 | `nvme_queue_rq()`: SQE 작성과 Doorbell | `04_pcie_doorbell_and_completion.md`, `05_pcie_bar_mmio_connection.md` | QEMU trace `pci_nvme_mmio_doorbell_sq` |
| 5 | PRP/SGL과 DMA 매핑, IOMMU | `13_dma_and_iommu.md`, `drgn-live-blkmq-nvme-pcie-prp.md` | drgn으로 PRP 리스트 읽기 |
| 6 | MSI-X 인터럽트가 CPU에 도착하기까지 | `14_interrupt_and_completion.md`, `20_msix_interrupt_e2e_qemu_trace.md` | devmem MSI-X 테이블 + `info lapic` |
| 7 | io_uring vs libaio vs psync — fio로 보는 차이 | `03_fio_and_io_interfaces.md`, `fio-study` | fio 비교 표 (내 머신 수치) |
| 8 | 성능 튜닝: 큐 깊이, polling, irq affinity | `16_nvme_performance_tuning.md` | 같은 워크로드 A/B |

### 2.3 [SPDK] 커널을 우회하는 스토리지 (6편)

| # | 글 | 자료 | 실습 |
|---|---|---|---|
| 1 | 왜 커널을 우회하나: 인터럽트·컨텍스트 스위치·락 비용 | `15_spdk_vs_kernel_comparison.md` §1~2 | 커널 fio vs SPDK perf 수치 |
| 2 | VFIO/UIO로 디바이스를 유저공간에 넘기기 | 15 §2, `13_dma_and_iommu.md` | `scripts/setup.sh`, `/dev/vfio/*` 확인 |
| 3 | env/DPDK: hugepage와 물리 주소 | `notes/kernel/spdk.md`, `spdk-study/lib/env_dpdk` | `/proc/meminfo` Hugepages |
| 4 | `spdk_nvme_ns_cmd_read()` → `process_completions()` 코드 비교 | 15 §3~4, `spdk-study/lib/nvme/` | hello_world 분석 |
| 5 | reactor/poller/thread 모델과 bdev 계층 | 15 §8, `spdk-study/lib/thread`, `lib/bdev` | `spdk_tgt` + rpc.py |
| 6 | 언제 SPDK를 쓰고 언제 커널을 쓰나 (정리) | 15 §6~9, `notes/kernel/sq-mapping-comparison.md` | — |

### 2.4 [QEMU] 디바이스는 무엇을 하는가 (6편)

| # | 글 | 자료 | 실습 |
|---|---|---|---|
| 1 | QEMU 빌드와 커널 디버깅 환경 만들기 (내 랩 소개) | `qemu-debug/run-*.sh`, 메모리 노트 qemu-kernel-codev | 빌드·부팅·gdb 연결 |
| 2 | QOM과 디바이스 모델: `-device nvme`가 객체가 되기까지 | `08_qemu_pcie_nvme_connection.md` | `info qtree` |
| 3 | MemoryRegion과 BAR: 게스트 `writel()`이 QEMU 함수가 되는 길 | `05`, `06` §2~3 | gdb `nvme_mmio_write` |
| 4 | NVMe 커맨드 처리와 CQE·인터럽트 생성 | `06` §4~5 | `-trace pci_nvme_*` |
| 5 | Namespace·Subsystem 에뮬레이션 | `06` §7, `analysis/sriov/nvme-sriov-qemu-vs-kernel.md` | `nvme-subsys` + `nvme-ns` |
| 6 | 게스트↔QEMU 한 번에 추적하기 (MSI-X → LAPIC) | `20_msix_interrupt_e2e_qemu_trace.md` | 양쪽 gdb 동시 정지 |

### 2.5 [Hypervisor] 가상화의 세 축 (7편) — **새로 공부해야 하는 부분 있음**

| # | 글 | 자료 | 상태 |
|---|---|---|---|
| 1 | 가상화 개요: CPU / 메모리 / I/O 가상화 | — | 신규 공부 |
| 2 | KVM 구조: `/dev/kvm` ioctl과 `KVM_RUN` 루프, VM exit | `linux-7.2/virt/kvm`, `arch/x86/kvm`, QEMU `accel/kvm/kvm-all.c` | **신규 분석 필요** |
| 3 | 메모리 가상화: EPT와 shadow page table | `18_mmu_vs_iommu_fault_tracing.md` 일부 | 신규 분석 필요 |
| 4 | I/O 가상화 1: 에뮬레이션 vs virtio | `06`, QEMU `hw/virtio` | 신규 분석 필요 |
| 5 | I/O 가상화 2: VFIO 패스스루와 IOMMU | `13_dma_and_iommu.md`, `analysis/ssd-validation/vssd-vs-vfio-user-sim.md` | 자료 있음 |
| 6 | SR-IOV: PF/VF와 NVMe Virtualization Management | `analysis/sriov/nvme-sriov-qemu-vs-kernel.md`, `nvme-sriov-multipf-lifecycle.md` | 자료 있음 |
| 7 | SR-IOV 자원 동적 할당 설계 | `analysis/sriov/nvme-sriov-dynamic-resource-design.md` | 자료 있음 |

### 2.6 [Dev Log] 내가 고친 것 / 만든 것 — 커리어 핵심

| # | 결과물 | 현재 상태 | 위치 |
|---|---|---|---|
| D1 | QEMU NVMe: multi-PF SR-IOV (`ari-nextfn`, VF offset/stride) | 구현·검증 완료 | `qemu-debug/qemu-11.1.2` `045e8fd98f` |
| D2 | QEMU NVMe: NVM Subsystem Reset 에뮬레이션 (`nssrs`) | 구현·검증 완료 | `qemu-debug/qemu-11.1.2` `43e5e6baec` |
| D3 | 커널 nvme-pci: `sriov_configure` 자체 구현 (갭 K1) | 설계만 있음 | `nvme-sriov-qemu-vs-kernel.md` §6 |
| D4 | telemetryd: drgn/eBPF 기반 NVMe 텔레메트리 서비스 | 동작 | `company/telemetryd` |
| D5 | nvme-pcie-tracer: PCIe/NVMe 트레이서 | 진행 중 | `deep/projects/nvme-pcie-tracer` |
| D6 | nvmeval: 커스텀 NVMe 드라이버 검증 플랫폼 설계 | 설계 v0.5 | `deep/analysis/ssd-validation/nvme-verif-platform-design.md` |

D1·D2는 **upstream(qemu-devel) 패치 제출**까지 가면 이력서에 가장 강한 한 줄이 된다. 단, QEMU는 AI가 생성한 코드를 받지 않으므로(`qemu-debug/qemu-11.1.2/docs/devel/code-provenance.rst:288`) 지금의 D1·D2 커밋(Claude 공동 작성)은 그대로 낼 수 없다. 직접 다시 구현해서 낸다 — [[daily-log]] 참고 (2026-12-15 추가). 블로그 글은 "왜 필요했나 → 스펙 근거 → 구현 → 검증 로그 → 메일링리스트 반응" 순으로 쓴다.

### 2.7 나중에 붙일 시리즈 (강의 노트 완료 후)

- [BSP] U-Boot·디바이스 트리·BSP 브링업 (인프런 BSP Part1·2) → 2.1의 2편과 연결
- [Debugging] TRACE32 / [CPU Architecture] RISC-V
- [AI] AI 에이전트·LLM 서빙 공부 (`analysis/mini-vllm`, `papers/ai-workload`)

---

## 2.8 블로그 정비안 (2026-12-13 전체 11페이지·66편 확인 기준)

### 비공개로 돌릴 후보

| 글 | 이유 |
|---|---|
| [평가] 2021 상반기 (/110) | 회사 인사평가 |
| [기타] 회사에서의 팁 (/118) | 회사 내부 이야기 |
| [레퍼런스체크] ㅇㄷㅇ (/16) | 내용 불명확한 메모, 개인 정보 가능성 |
| [신입사원교육] 배운 과목들 정리 (/9) | 회사 교육 내용 — 사내 자료 포함 여부 확인 후 결정 |
| [ENC] ENC LAB 생활 (/56) | 개인 기록 — 선택 |
| [LK5.0] 4일차 - 수업중 필기 (/95 또는 /96) | 같은 제목 2편 — 하나로 합치거나 하나 비공개 |
| [채용공고] 4편 (/55, /74, /75, /77) | 남의 공고 전문 복사 — 비공개 또는 "내가 본 커리어 방향" 한 편으로 통합 |

참고: 채용공고 4편(IBM 커널, 네이버클라우드 가상화, Amazon Kernel/Hypervisor, Facebook Storage HW)과
석사 논문 "하이퍼바이저가 NAND 플래시에 미치는 영향"은 지금 정한 방향(커널·스토리지·하이퍼바이저)과 그대로 이어진다.
About과 첫 재개 글에서 이 연속성을 드러내면 좋다.

### 카테고리 재편안 (티스토리 2단 카테고리 사용)

```
About
──────────
Linux Kernel        ← 기존 유지 ([LK5.0] 시리즈 포함)
  ├ Boot            ← 신규: [Linux Boot] 시리즈
  └ Block I/O       ← 신규: [Linux Kernel] 블록 I/O 시리즈
Operating System    ← 기존 유지
File System         ← 기존 유지
Device Driver       ← 기존 유지
──────────
Storage System      ← 기존 유지
NVMe                ← 기존 유지 (Spec 1.4 정리 등)
SPDK                ← 신규
──────────
Virtualization      ← 신규
  ├ QEMU
  └ Hypervisor      (KVM · VFIO · SR-IOV)
──────────
Dev Log             ← 신규: 패치·도구 개발기 (커리어 핵심)
──────────
Embedded            ← 신규(나중): BSP · TRACE32 · RISC-V, 기존 [임베디드OS개발프로젝트] 이동
AI                  ← 신규(나중)
──────────
Books & Lectures    ← "실습과그림으로배우는리눅스구조"를 하위로 이동
Seminar / Etc       ← Data Analysis · Job Description · Trend는 Etc로 합침
```

### About 갱신 때 넣을 것 (본문은 직접 작성)

- 지금 하는 것: 리눅스 커널 NVMe 스택, SPDK, QEMU/KVM·SR-IOV를 코드와 실습으로 분석하고 직접 고쳐 보는 중
- 블로그 지도: 위 카테고리별로 무엇이 있는지 한 줄씩
- 결과물 링크: GitHub, (제출하면) qemu-devel 패치 링크
- 비어 있는 Contact(E-mail·LinkedIn) 채우기

---

## 3. 글 하나의 틀 (템플릿)

```
[분류][시리즈] N. 제목

1. 왜 궁금했나          — 한두 문단. 이 글이 답하는 질문 하나.
2. 한 장 그림            — 직접 그린 흐름도 (손그림/draw.io/ASCII 모두 OK)
3. 코드 따라가기         — 함수 호출 체인. 커널 버전·파일:라인 명시 (예: v7.2 drivers/nvme/host/pci.c)
4. 내 환경에서 확인      — 명령어 + 실제 출력 (QEMU/실기). 숫자는 내가 찍은 것만.
5. 정리 · 헷갈렸던 점    — 3~5줄
6. 다음 글 / 참고        — 스펙 섹션, 커널 문서, 이전 글 링크
```

원칙: **"4. 내 환경에서 확인"이 없는 글은 올리지 않는다.** 남의 글 요약과 내 글을 가르는 기준이 된다.

---

## 4. 진행 방법 (글 하나당)

1. 사용자: 이번 글 주제 선택
2. Claude: 해당 글의 자료 묶음 정리 — 읽을 문서 구간, 소스 위치(v7.2 기준 라인), 실습 명령, 예상 출력
3. 사용자: QEMU 랩에서 실습 → 본문 직접 작성
4. Claude: 초안 사실 검증 — 함수명·라인·순서가 실제 코드와 맞는지, 빠진 단계 지적 (문장은 고치지 않고 지적만)
5. 사용자: 티스토리 업로드 (마크다운 모드)
6. 이 문서의 §5 진행 현황 갱신

## 5. 진행 현황

| 시리즈 | 계획 | 작성 | 발행 |
|---|---|---|---|
| 블로그 정비 (비공개 처리·카테고리·About) | 1 | 0 | 0 |
| [Linux Boot] | 8 | 0 | 0 |
| [Linux Kernel] | 8 | 0 | 0 |
| [SPDK] | 6 | 0 | 0 |
| [QEMU] | 6 | 0 (자료 1) | 0 |
| [Hypervisor] | 7 | 0 | 0 |
| [Dev Log] | 6 | 0 | 0 |

글별 자료 묶음: `notes/blog/posts/` — [QEMU] 1 → [[qemu-01-my-lab]] (자료 준비 완료, 본문 미작성)

## 6. 권장 순서 (처음 6주)

| 주 | 할 일 |
|---|---|
| 1 | 블로그 정비(비공개·카테고리·About) + [QEMU] 1 "내 랩 소개" — 이후 모든 실습의 기반 |
| 2 | [Linux Boot] 1, 2 |
| 3 | [Linux Boot] 3, 4 |
| 4 | [Linux Boot] 5, 6 + [Dev Log] D2 (NSSR) 초안 |
| 5 | [Linux Boot] 7, 8 |
| 6 | [Dev Log] D1 (multi-PF SR-IOV) + qemu-devel 패치 제출 준비 |

이후: Kernel → QEMU → SPDK → Hypervisor 순으로 주 1~2편. Hypervisor 2~4편은 KVM 분석을 먼저 `deep/analysis/kvm/`에 쌓은 뒤 쓴다.
