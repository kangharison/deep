# Nitro형 클라우드 I/O 스택 직무 — 세부 층별 JD 분석과 학습 로드맵

- 작성: 2026-12-15
- 대상 공고: 2026-12 수집분 중 I/O 가상화 스택에 해당하는 본문 있는 공고 155건 (빅테크 144건, 국내 11건)
- 원자료: [[amazon]] · [[nvidia]] · [[microsoft]] · [[google]] · [[openai]] (`deep/notes/career/bigtech-jd/`), 국내는 `deep/notes/career/npu-company-jd/`
- 매일 진행: `deep/notes/career/amazon-prep/` ([[README]] 운영 방식, [[daily-log]] 기록)
- 관련: [[stack-layers-kr-vs-bigtech]] (전체 36개 층 지도), [[tistory-career-roadmap]] (블로그·결과물 계획), [[curriculum-io-flow-1year]] (기초 커리큘럼), [[nvme-sriov-qemu-vs-kernel]], [[vssd-vs-vfio-user-sim]], [[15_spdk_vs_kernel_comparison]]

---

## 0. 한 장 요약

**표적 직무**: 고객 VM에 NVMe·NIC 같은 표준 장치를 보여 주고, 그 뒤의 I/O를 카드(DPU)나 소프트웨어가 대신 처리하는 계층을 만드는 일. AWS Nitro, Azure Boost, Google Titanium, NVIDIA BlueField/DOCA, 국내 MangoBoost가 같은 구조다.

**JD가 반복해서 요구하는 것** (§3·§4 근거):

1. C로 커널·드라이버·펌웨어 수준 코드를 쓴 **실무 경력**. 여기에 Rust가 빠르게 붙고 있다(전체 33%, 카드 SW 층 73%).
2. **HW/SW 경계 지식**: PCIe, DMA, IOMMU, 인터럽트, SR-IOV. 장치 가상화 층(N1)에서는 PCIe와 SR-IOV가 각각 73%, 73%로 사실상 필수다.
3. **가상화 스택 실습 경험**: KVM, QEMU, VFIO, 장치 에뮬레이션.
4. **측정과 디버깅**: IOPS·tail latency 측정, 프로파일링, 크래시 덤프 분석, 운영 중 문제의 근본 원인 추적.
5. **공개 이력**: 업스트림 커널·오픈소스 기여(하이퍼바이저 층 35%, 네트워크 층 31%).

**지금 가진 것과 빈 곳** (§5 근거):

| 강한 곳 | 빈 곳 |
|---|---|
| NVMe 스펙, 커널 nvme·blk-mq 경로, PCIe·DMA·MSI-X 추적 | KVM 내부, virtio/vhost |
| QEMU NVMe 에뮬레이션 직접 수정(multi-PF SR-IOV, NSSR) | NVMe-oF, 원격 백엔드, 장애 처리 |
| SPDK 코드 읽기(주석 작업), drgn·eBPF 관측 도구 | Rust |
| | 업스트림 제출 이력, 공개된 측정 보고서 |

**로드맵** (§6, 주 12~15시간 기준 약 12개월):

| 단계 | 기간 | 내용 | 끝나면 남는 것 |
|---|---|---|---|
| P0 | 2주 | 측정 기준선과 실험 틀 | 한 줄로 재현되는 fio 실험 세트 |
| P1 | 6~8주 | KVM과 I/O 가상화 뼈대, Rust 시작 | VM exit 분석 문서, Rust 미니 VMM |
| P2 | 8~10주 | 장치 가상화 4경로 비교, vfio-user NVMe | 4경로 측정 보고서, 직접 만든 vfio-user NVMe 장치 |
| P3 | 6~8주 | NVMe-oF 백엔드, "미니 EBS", 장애 주입 | 원격 백엔드 구조와 복구 시간 보고서 |
| P4 | P2부터 병행 | 업스트림 제출 | 직접 다시 구현한 qemu-devel 패치, 커널 RFC |
| P5 | 6~8주 | 지연 분해, 튜닝, 크래시 디버깅, 설계 문서 | 구간별 지연 분해 보고서, 영문 설계 문서 |
| P6 | 선택 | SSD FW / 네트워크 / 카드 SW / 기밀 컴퓨팅 | 표적 층에 맞춘 추가 결과물 |

가장 먼저 할 일 세 가지: **(1) P0 측정 틀 만들기, (2) QEMU NSSR 에뮬레이션을 직접 다시 구현(QEMU는 AI 생성 코드를 받지 않는다, §6.6), (3) Rust로 KVM ioctl을 직접 불러 보는 미니 VMM 시작.**

---

## 1. 대상과 방법

### 1.1 무엇을 골랐나

수집해 둔 본문 있는 공고 1,196건(빅테크 981, 국내 215)에서 다음 조건으로 골랐다.

- 실리콘 설계·검증, 보드, 모델·컴파일러, 영업, 매니저 직군은 뺐다.
- 제목·팀·본문에 I/O 가상화 스택 키워드(Nitro, DPU, BlueField, DOCA, NVMe, hypervisor, KVM, virtio, SR-IOV, VFIO, SPDK, EBS, block storage, IOMMU, DPDK 등)가 2종 이상 나오거나, [[stack-layers-kr-vs-bigtech]]에서 L3.2(스토리지 I/O)·L3.3(가상화)·L3.4(커널 코어)·L4.2(NIC·DPU)·L8.3(분산 스토리지)으로 분류된 공고.
- 소비자 기기 OS(Apple Core OS, OpenAI Consumer Devices), 위성 단말(Starlink), EDA용 스토리지 운영처럼 클라우드 I/O 스택과 무관한 공고는 손으로 뺐다.

결과는 155건이다. 이것을 I/O가 흐르는 순서에 맞춰 9개 층(N1~N9)으로 나눴다. 분류는 회사별 제목·팀 규칙으로 했고, 전체 목록을 한 번 훑어 잘못 들어간 것을 고쳤다.

### 1.2 읽을 때 주의할 점

- **건수는 채용 규모가 아니다.** 빅테크는 회사당 본문 150건 안에서 SW 층을 먼저 실었고, Amazon은 Nitro 검색어를 따로 돌려서 Amazon 비중이 크다. 건수보다 "층 안에서 무엇을 요구하는가"를 봐야 한다.
- **Meta, Tesla, Alibaba, Oracle은 없다.** 접근 제한이나 수집 범위 밖이었다.
- **키워드 비율은 본문 전체에서 센 값이다.** 필수와 우대를 구분하지 않았고, 회사 소개 문구에 걸린 것도 포함된다. 그래서 "펌웨어", "보안", "운영" 같은 넓은 단어는 표에서 뺐거나 좁은 표현으로만 셌다.
- **연차는 공고에 숫자가 적힌 경우만 셌다.** Amazon의 Kernel/Hypervisor 공고처럼 연차를 적지 않은 공고가 많은 층(N2)은 표본이 절반 이하다.
- 공고는 2026-12 수집 시점 기준이다. 일부는 이미 마감됐을 수 있다.

---

## 2. 스택 지도

I/O 한 건이 지나가는 순서대로 그렸다. 오른쪽은 같은 역할을 하는 오픈소스와, 그 코드를 볼 수 있는 내 저장소 위치다.

```
┌────────────────────────────────────────────────────────────────────────────┐
│ 고객 VM (게스트)                                                            │
│   앱 → 파일시스템 → blk-mq → nvme 드라이버 ──┐   net 스택 → ENA/virtio-net ─┐│   [N4] 게스트 드라이버
└──────────────────────────────────────────────┼──────────────────────────────┼┘        linux-study/drivers/nvme
        BAR0·doorbell·SQ/CQ (게스트 메모리)     │                              │
┌──────────────────────────────────────────────┼──────────────────────────────┼┐
│ [N2] 하이퍼바이저·VMM                         │                              ││  KVM, QEMU accel/kvm,
│   vCPU·메모리(EPT)·VM exit·irq 주입           │                              ││  Firecracker, rust-vmm
│   장치는 직접 처리하지 않고 넘겨준다 ─────────┼──────────────────────────────┼┤
└──────────────────────────────────────────────┼──────────────────────────────┼┘
┌──────────────────────────────────────────────▼──────────────┐ ┌─────────────▼┐
│ [N1] 장치 가상화 프런트엔드                                  │ │ [N7] 네트워크 │  QEMU hw/nvme,
│   NVMe 컨트롤러 흉내: 레지스터, 큐, PRP→게스트 메모리, MSI-X │ │  데이터 플레인│  SPDK lib/nvmf/vfio_user.c,
│   SR-IOV VF, VFIO passthrough, virtio/vhost                 │ │  vSwitch,    │  lib/vhost, hw/vfio-user
│   (Nitro LibNVMe, BlueField SNAP, vGPU)                     │ │  RDMA, DPDK  │  qemu-debug/qemu-11.1.2
└──────────────────────────────┬──────────────────────────────┘ └──────┬───────┘
┌──────────────────────────────▼─────────────────────────────────────────▼─────┐
│ [N3] 카드·DPU 시스템 SW                                                       │  임베디드 Linux, U-Boot/TF-A,
│   카드 위 임베디드 Linux, 드라이버, bring-up, 무중단 업데이트, 수명주기 관리  │  DOCA, Yocto
└──────────────┬────────────────────────────────────────────┬──────────────────┘
┌──────────────▼──────────────┐              ┌──────────────▼──────────────────┐
│ [N5] SSD 펌웨어              │              │ [N6] 스토리지 백엔드·블록 서비스 │  SPDK nvmf target, bdev,
│   로컬 디스크: FTL, GC, NAND │              │   원격 볼륨: NVMe-oF, 복제, 복구 │  커널 nvmet / nvme-tcp, Ceph
└─────────────────────────────┘              └─────────────────────────────────┘

  [N8] 플랫폼 bring-up·운영: 새 서버 검증, 플릿 장애 분석      [N9] 보안·신뢰 체인: secure boot, attestation
```

| 층 | 이름 | 공고 | 회사별 | 연차 중앙값 (범위, 연차 적힌 공고 수) |
|---|---|---|---|---|
| N1 | 장치 가상화 프런트엔드 | 11 | NVIDIA 4, Amazon 3, Microsoft 2, 리벨리온 1, 디노티시아 1 | 8년 (3~15, 11건) |
| N2 | 하이퍼바이저·VMM | 31 | Amazon 16, Google 5, NVIDIA 4, Microsoft 3, Apple 2, OpenAI 1 | 8년 (3~12, 14건) |
| N3 | 카드·DPU 시스템 SW | 22 | Amazon 20, 리벨리온 1, 망고부스트 1 | 3년 (2~10, 22건) |
| N4 | 호스트 커널·OS·드라이버 | 18 | Amazon 4, NVIDIA 4, Google 2, Microsoft 2, xAI 2, 퓨리오사AI 1, 리벨리온 1, 하이퍼엑셀 1, OpenAI 1 | 5년 (1~12, 13건) |
| N5 | SSD 펌웨어 | 4 | Amazon 3, 엑시나 1 | 3년 (3~5, 4건) |
| N6 | 스토리지 백엔드·블록 서비스 | 25 | Microsoft 11, NVIDIA 9, Amazon 2, Google 1, OpenAI 1, xAI 1 | 5년 (2~18, 23건) |
| N7 | 네트워크 데이터 플레인 | 35 | Amazon 18, NVIDIA 11, Microsoft 3, 망고부스트 2, 리벨리온 1 | 5년 (3~12, 32건) |
| N8 | 플랫폼 bring-up·운영 | 7 | Amazon 6, Microsoft 1 | 2년 (2~3, 7건) |
| N9 | 보안·신뢰 체인 | 2 | Amazon 1, Google 1 | 6년 (4~8, 2건) |

---

## 3. 층별 JD 분석

각 층은 **하는 일 → 반복되는 요건 → 우대 요건 → 대표 공고 → 내 현재 위치와 갭** 순서로 적었다. 요건은 공고 원문을 옮긴 것이고, 괄호 안은 출처 회사다.

### N1. 장치 가상화 프런트엔드 — 1순위 표적

**하는 일.** 게스트가 진짜 하드웨어라고 믿는 장치를 만들어 준다. NVMe라면 컨트롤러 레지스터(CC, CSTS), admin·I/O 큐, doorbell, PRP/SGL 해석, MSI-X 인터럽트까지 흉내 내고, 받은 명령을 뒤쪽 백엔드로 넘긴다. GPU·NIC라면 SR-IOV VF나 mediated device로 한 장치를 여러 VM에 나눠 준다.

**공고.** 11건. Amazon LibNVMe 2건과 Local Instance Store, NVIDIA vGPU·GPU Virtualization·Virtualization and Linux Kernel·Networking and Virtualization, Microsoft AI 인프라 2건, 국내는 리벨리온 System Software Architect와 디노티시아 System Architect. 연차 중앙값 8년으로 9개 층 중 가장 높은 축이다. 3년 공고는 LibNVMe SDE 하나뿐이다.

**반복되는 요건.**

- NVMe 스펙과 I/O 경로를 깊이 알 것. "Build deep knowledge of the NVMe specification and the I/O path" (Amazon LibNVMe)
- 커널 수준 C/C++와 HW 인터페이스: "C or C++ on embedded, firmware, or kernel-level systems (PCIe, DMA, interrupts, SR-IOV)" (Amazon), "Linux kernel drivers (PCIe, DMA, IOMMU)" (리벨리온)
- 가상화 스택 실습: "Hands-on development experience with KVM, QEMU, VFIO, IOMMU or PCIe SR-IOV" (NVIDIA), "device assignment, PCIe SR-IOV, memory management and virtual-device lifecycle" (NVIDIA), "PCIe, SR-IOV, PF/VF or device virtualisation" (Microsoft), "SR-IOV, IOMMU, VFIO" (디노티시아)
- HW/SW 인터페이스를 직접 정의한 경험: "tightly define the HW/SW interface, including control/status registers and error handling" (Amazon LibNVMe Sr)
- 성능 측정: "measuring and optimizing I/O performance (IOPS, throughput, tail latency) on multicore systems" (Amazon)
- 시스템 디버깅: "kernel debuggers, crash dumps, tracing, profiling" (NVIDIA vGPU)

**우대 요건.**

- NVMe-oF, SCSI와 호스트 OS 스토리지 드라이버 (Amazon)
- 스토리지 암호화, 암호 하드웨어, FIPS 140 (Amazon)
- Rust와 Rust-for-Linux 기여, 업스트림 커널 작업 (NVIDIA: Nova 드라이버의 vGPU 지원)
- 장치 에뮬레이션, 가상 장치 마이그레이션 (NVIDIA)
- ATS/PRI, IDE/TDISP 같은 PCIe 보안·주소 변환 확장 (리벨리온)

**대표 공고.**

- [Sr. Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10615061/sr-software-development-engineer-annapurna-labs-libnvme) — Amazon, 5년+
- [Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10614043/software-development-engineer-annapurna-labs-libnvme) — Amazon, 3년+
- [Software Development Engineer, EC2 Nitro, EC2 Local Instance Store](https://www.amazon.jobs/en/jobs/10534987/software-development-engineer-ec2-nitro-ec2-local-instance-store) — Amazon, 5년+
- [Senior Software Engineer, Virtualization and Linux Kernel](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Virtualization-and-Linux-Kernel_JR2028528) — NVIDIA, 12년+
- [Senior System Software Engineer - vGPU Team](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---vGPU-Team_JR2028408) — NVIDIA, 12년+
- [Senior Software Engineer- Networking and Virtualization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer--Networking-and-Virtualization_JR2023360-1) — NVIDIA, 5년+
- [Senior Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393557007507) — Microsoft, 8년+
- [System Software Architect](https://rebellions.career.greetinghr.com/ko/o/187240) — 리벨리온, 15년+
- [(Architecture) System Architect (Software)](https://dno.career.greetinghr.com/ko/o/242565) — 디노티시아, 10년+

**내 현재 위치.** 9개 층 중 가장 가깝다. 근거는 QEMU NVMe를 직접 고친 결과물 두 개(multi-PF SR-IOV `045e8fd98f`, NSSR `43e5e6baec`), SR-IOV 분석 문서 3편, `spdk-study/lib/nvmf/vfio_user.c` 주석 작업, [[vssd-vs-vfio-user-sim]] 설계다.

**갭.**

| 요건 | 지금 | 메울 방법 |
|---|---|---|
| VFIO·IOMMU로 실제 장치를 VM에 넘긴 경험 | 자료만 있음 | P2: 중첩 가상화에서 에뮬레이션 VF를 L2 게스트에 passthrough |
| vfio-user, vhost 경로를 직접 돌리고 측정 | 코드 읽기까지 | P2: 4경로 비교 실험 |
| HW/SW 인터페이스를 직접 정의 | QEMU 속성 추가 수준 | P2: 최소 NVMe 컨트롤러를 vfio-user 장치로 직접 작성 |
| NVMe-oF, 원격 백엔드 | 없음 | P3 |
| 에러 처리(타임아웃, abort, reset 경로) | NSSR 구현으로 일부 | P3: 장애 주입 |
| Rust | 저장소에서 결과물을 찾지 못함 | P1부터 |

### N2. 하이퍼바이저·VMM

**하는 일.** vCPU와 메모리를 나누고, VM exit를 처리하고, 인터럽트를 주입한다. Nitro Hypervisor처럼 장치 처리는 최대한 밖으로 밀어내는 방향이다. 새 CPU 세대(Intel, AMD, Graviton)를 인스턴스로 내놓는 일, 베어메탈 인스턴스, 기밀 VM, 마이크로VM(Firecracker)도 여기 속한다.

**공고.** 31건. Amazon이 16건(EC2 Core Compute, Firecracker, Nitro System)으로 절반이고, Google Compute Engine 5건, NVIDIA 4건, Microsoft 3건이다. 연차가 적힌 14건의 중앙값은 8년이다. Amazon Kernel/Hypervisor Engineer는 연차 대신 경력의 종류를 적는다.

**반복되는 요건.**

- 커널 실무: "Professional experience working on the Linux Kernel", "Professional experience in C programming" (Amazon, 3건)
- CPU 아키텍처 하나 이상: "Proficient in at least one CPU architecture such as x86 or ARM" (Amazon, 4건). 이 층은 x86 29%, ARM 32%로, 표본 10건 이상인 층 가운데 아키텍처 언급이 가장 많다.
- OS 내부 구조 이해 (Amazon), "OS kernels, hypervisors/virtualization stacks (e.g., KVM, Xen), high-performance networking drivers, storage stacks" 중 하나 이상 (Google)
- C 또는 Rust: "clean, optimized and scalable code using C or Rust" (Amazon Sr). Rust 언급 45%.

**우대 요건.**

- 실제 하이퍼바이저 경력: "Professional experience working on a hypervisor, such as kvm, xen or hyper-v" (Amazon, 3건)
- 커널의 성능 민감 영역 이해 (Amazon, 3건)
- 가상화 전반: "CPU and memory virtualization, IOMMU, device passthrough and emulation, PCIe" (Amazon Sr Principal은 이것이 필수)
- 업스트림: "Linux kernel as a contributor or maintainer, or sustaining a downstream kernel against upstream releases" (Amazon), Linux/KVM·EDK II 커뮤니티 활동 (Google)
- 기밀 컴퓨팅: 메모리 암호화, attestation, TEE (Amazon, Microsoft)
- 가상화 펌웨어: UEFI/EDK II, VM 부트 경로 (Google)
- C++에서 Rust로 옮기는 작업 (Google: VMM과 노드 인프라 코드를 Rust로 전환)

**대표 공고.**

- [Kernel/Hypervisor Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10590678/kernel-hypervisor-engineer-ec2-core-compute) — Amazon, 연차 미기재
- [Senior Principal Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10574722/senior-principal-engineer-ec2-core-compute) — Amazon, 연차 미기재
- [Principal Engineer, Nitro System, EC2](https://www.amazon.jobs/en/jobs/10488570/principal-engineer-nitro-system-ec2) — Amazon, 연차 미기재
- [Kernel / Hypervisor Engineer, Firecracker](https://www.amazon.jobs/en/jobs/10582827/kernel-hypervisor-engineer-firecracker) — Amazon, 연차 미기재
- [Software Development Engineer, EC2 Nitro High Memory and HPC team](https://www.amazon.jobs/en/jobs/10505642/software-development-engineer-ec2-nitro-high-memory-and-hpc-team) — Amazon, 3년+
- [Senior Staff Software Engineer, Systems and Virtualization, Google Compute Engine](https://www.google.com/about/careers/applications/jobs/results/105913869146170054-senior-staff-software-engineer-systems-and-virtualization-google-compute-engine) — Google, 8년+
- [Software Engineer, PhD, Google Compute Engine Node](https://www.google.com/about/careers/applications/jobs/results/109223381965906630-software-engineer-phd-google-compute-engine-node) — Google, 연차 미기재
- [Staff Software Engineer, Migration](https://www.google.com/about/careers/applications/jobs/results/84788943651775174-staff-software-engineer-migration) — Google, 8년+
- [Principal Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393557002355) — Microsoft, 6년+

**내 현재 위치.** QEMU 장치 쪽은 알지만 KVM 쪽은 비어 있다. [[tistory-career-roadmap]] §2.5에도 KVM 구조, EPT, virtio가 "신규 분석 필요"로 적혀 있다.

**갭.** KVM_RUN 루프와 VM exit 종류, EPT, ioeventfd/irqfd, posted interrupt, vIOMMU. P1에서 다룬다. 이 층을 주 표적으로 삼지 않더라도 N1 면접에서 "게스트의 doorbell write가 어디서 누구에게 전달되나"를 설명하려면 필요하다.

### N3. 카드·DPU 시스템 SW

**하는 일.** Nitro 카드나 DPU 위에서 도는 소프트웨어 전체. 임베디드 Linux, 카드 안 장치 드라이버, 새 칩·보드 bring-up, 무중단 업데이트(live update), 코어 덤프와 헬스 모니터링, 인스턴스 수명주기 관리.

**공고.** 22건 중 Amazon이 20건(EC2 Nitro 일반 SDE, Nitro Card, Nitro OS, NCS, 이스라엘 Annapurna 임베디드). 국내는 망고부스트 Platform Device Driver, 리벨리온 System Firmware Part Lead. 연차 중앙값 3년으로 **개발 직무 층 가운데 진입 연차가 가장 낮은 축**이다.

**반복되는 요건.**

- "expertise in C/C++ or Rust development in a Linux environment" (Amazon EC2 Nitro 일반 공고 8건). Rust 언급 73%로 전 층 최고.
- 커널 또는 임베디드 개발, 특히 Linux 커널 (Amazon)
- 컴퓨터 구조 기초: "memory hierarchy, caches, interrupts, DMA, bus protocols" (Amazon Tech Lead)
- 펌웨어·드라이버·bare-metal/RTOS 직접 개발 (Amazon, 망고부스트, 리벨리온)

**우대 요건.**

- SoC 개발 주기, 실리콘 bring-up (Amazon 이스라엘 공고 다수)
- 네트워크·스토리지·PCIe 장치 경험, 업스트림 기여, Rust (Amazon Linux Kernel 팀)
- 표준 커널 서브시스템으로 PCIe 장치 드라이버 작성(netdev, devlink, hwmon, auxiliary bus, VFIO), PCIe AER·FLR/SBR·hot-plug·Runtime PM 처리 (망고부스트)
- 임베디드 Linux BSP(Yocto), 여러 벤더 HW를 한 코드베이스로 지원 (망고부스트)
- 실시간 성능 프로파일링 (Amazon)

**대표 공고.**

- [Software Development Engineer,  Nitro Card, Annapurna Labs](https://www.amazon.jobs/en/jobs/10425966/software-development-engineer-nitro-card-annapurna-labs) — Amazon, 3년+
- [Kernel/OS Engineer, AWS EC2 Nitro Operating System](https://www.amazon.jobs/en/jobs/10574205/kernel-os-engineer-aws-ec2-nitro-operating-system) — Amazon, 3년+
- [Kernel/OS Engineer, EC2 Nitro Instance Lifecycle Management](https://www.amazon.jobs/en/jobs/10574724/kernel-os-engineer-ec2-nitro-instance-lifecycle-management) — Amazon, 3년+
- [Software Development Engineer, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10591621/software-development-engineer-aws-ec2-nitro-team) — Amazon, 3년+
- [Software Dev Engineer II, EC2 Nitro NCS](https://www.amazon.jobs/en/jobs/10617258/software-dev-engineer-ii-ec2-nitro-ncs) — Amazon, 3년+
- [Tech Lead Embedded Eng, Annapurna Labs](https://www.amazon.jobs/en/jobs/10528187/tech-lead-embedded-eng-annapurna-labs) — Amazon, 5년+
- [Platform Device Driver Engineer](https://mangoboost.career.greetinghr.com/ko/o/240265) — 망고부스트, 3년+
- [System Firmware Part Lead - NPU](https://rebellions.career.greetinghr.com/ko/o/246065) — 리벨리온, 10년+

**내 현재 위치.** 커널 드라이버 읽기와 부트 경로 분석([[12_e2e_boot_to_first_io]])은 있다. 임베디드 Linux 빌드, ARM64, U-Boot/TF-A 실습 근거는 저장소에 없다.

**갭.** ARM64 보드(또는 QEMU virt)에서 부트 체인을 직접 올려 본 경험, PCIe 에러 처리(AER, reset) 코드 경험. 선택 트랙 T-C에서 다룬다. N1과 요구 기반(C, 커널, PCIe)이 같아서, N1을 준비하면 이 층 공고의 기본 요건은 대부분 채워진다.

### N4. 호스트 커널·OS·드라이버

**하는 일.** 클라우드 서버나 게스트에서 도는 커널 자체와 장치 드라이버. 배포판 커널 유지(Amazon Linux, Azure Linux), 성능 회귀·크래시 분석, 가속기·NIC용 PCIe 드라이버. 국내 NPU 회사의 드라이버 직무가 이 층이다.

**공고.** 18건. Amazon Linux 3건과 EC2 Windows, NVIDIA 4건, xAI 2건, Google 2건, Microsoft 2건, OpenAI Host Systems, 국내 리벨리온·퓨리오사·하이퍼엑셀 드라이버. 연차 중앙값 5년.

**반복되는 요건.**

- 커널·드라이버 개발 이력: "A history of Linux kernel development, low level device driver development" (Amazon Linux, 3건), 디바이스 드라이버 언급 83%
- 업스트림에 낼 수 있는 수정: "develop Linux kernel code fixes suitable for upstream", "Interact with the upstream Linux kernel community" (Amazon Linux, 각 3건)
- 메모리 관리와 병렬 처리 이해 (Amazon), 커널 동시성: "locking and ordering (AB-BA), refcounting/object lifetime, RCU, workqueues" (리벨리온)
- PCIe·DMA·IOMMU: "Optimize PCIe subsystem behavior including DMA, IOMMU, interrupts, and BAR mapping" (퓨리오사), "SR-IOV / PCIe device virtualization, IOMMU/SMMU, and DMA (dma-mapping, dma-buf, scatter-gather)" (리벨리온), "PCIe, DMA, peer-to-peer, SR-IOV, IOMMU, dma-buf" (OpenAI)
- 디버깅 도구: "ftrace, perf, eBPF, gdb" (xAI), "GDB, kdump, and eBPF tracing to debug multiprocessor systems" (NVIDIA)

**우대 요건.**

- NUMA 토폴로지와 다중 CPU 성능 최적화 (NVIDIA)
- RDMA/DPDK/SPDK 같은 고성능 I/O 프레임워크 (퓨리오사)
- Rust-for-Linux (리벨리온)
- 새 하드웨어를 처음부터 올린 경험: JTAG, 커널·rootfs 부트스트랩 (xAI)

**대표 공고.**

- [Linux Kernel Engineer, Amazon Linux](https://www.amazon.jobs/en/jobs/10590675/linux-kernel-engineer-amazon-linux) — Amazon, 연차 미기재
- [Host Systems Software Engineer](https://jobs.ashbyhq.com/openai/87e5f8c3-3337-480a-9db2-e4cef5db909b) — OpenAI, 연차 미기재
- [Senior Linux Kernel Systems Software Engineer – CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Kernel-Systems-Software-Engineer---CSP-Engagements_JR2015287) — NVIDIA, 10년+
- [Sr. Software Engineer, Linux Kernel](https://boards.greenhouse.io/spacex/jobs/8946099002?gh_jid=8946099002) — xAI, 5년+
- [Staff Software Engineer, Linux Kernel](https://www.google.com/about/careers/applications/jobs/results/113715040510452422-staff-software-engineer-linux-kernel) — Google, 8년+
- [Linux Device Driver Engineer](https://rebellions.career.greetinghr.com/ko/o/225672) — 리벨리온, 5년+
- [Systems Software Engineer, PCIe Device Driver](https://furiosa.ai/careers?gh_jid=4005793201) — 퓨리오사AI, 연차 미기재
- [Device Driver Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/216666) — 하이퍼엑셀, 3년+

**내 현재 위치.** 가장 많이 쌓은 층이다. `deep/analysis/kernel/nvme-io-path/` 21편, drgn 실측, telemetryd(drgn/eBPF)가 근거다. 다만 대부분 **읽고 추적한 것**이고, 커널에 넣은 코드는 SR-IOV `sriov_configure` 설계(구현 전)뿐이다.

**갭.** 커널에 실제로 들어간(또는 메일링리스트에 올라간) 패치, 동시성 버그를 덤프로 잡아 본 사례. P4와 P5에서 다룬다.

### N5. SSD 펌웨어

**하는 일.** AWS가 직접 만드는 NAND SSD의 펌웨어. FTL, wear-leveling, GC, 신뢰성과 성능 사이의 설계 절충, 양산까지의 검증.

**공고.** 4건(Amazon Nitro SSD 3, 엑시나 InfiniteMemory 펌웨어 1). 연차 중앙값 3년이지만, 필수에 "3+ years of embedded firmware development experience"가 있고 우대에 "5+ years (Sr는 10+) of hands-on experience developing firmware for SSD"가 붙는다.

**요건.** SSD 하드웨어 구조와 wear-leveling·GC 이해(Amazon 3건), 블록 인터페이스 프로토콜 이해(Amazon 3건), 임베디드 C/C++, 외부 벤더와의 펌웨어 협업.

**대표 공고.**

- [Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10569355/software-development-engineer-nitro-ssd) — Amazon, 3년+
- [Sr. Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10396838/sr-software-development-engineer-nitro-ssd) — Amazon, 5년+
- [(SW) Firmware Engineer – InfiniteMemory(CXL+SSD)](https://xcena.career.greetinghr.com/ko/o/224152) — 엑시나, 3년+

**내 현재 위치와 갭.** 호스트 쪽 NVMe는 알지만 장치 안쪽(FTL)은 다루지 않았다. SSD 펌웨어 실무 연차를 직접 요구하므로 독학 결과물만으로는 들어가기 어렵다. SSD 회사 경력이 있거나 그쪽으로 갈 계획일 때만 선택 트랙 T-A를 권한다.

### N6. 스토리지 백엔드·블록 서비스

**하는 일.** 프런트엔드(N1) 뒤에서 실제 데이터를 저장하는 분산 시스템. EBS 같은 블록 서비스, 병렬 파일시스템, 객체 스토리지, DPU 위에서 도는 블록 스토리지 데이터 경로.

**공고.** 25건. Microsoft 11건(Azure Storage 10, AI 스토리지 인프라 1), NVIDIA 9건(DGX Cloud 중심), Amazon EBS 2건, Google·OpenAI·xAI 각 1건. 연차 중앙값 5년, 최고 18년.

**반복되는 요건.**

- 분산 시스템 설계·개발 경력 (NVIDIA, Microsoft). 분산 스토리지 언급 52%, 파일시스템 48%.
- 커널 스토리지·네트워크 스택: "block layer, RDMA / RoCE / InfiniBand, NVMe, page cache, VFS, multipath" (NVIDIA), "Linux block subsystem, File system and IO stack … especially NVMe" (NVIDIA)
- Host와 DPU 양쪽 환경의 블록 스토리지 서비스 (NVIDIA, 2건), "kernel development, embedded systems, hardware offloads, or virtualization" 6년+ (Microsoft, 2건)
- 운영 지표: 가용성·내구성·성능 SLO, 관측과 운영 일관성 (Microsoft 6건, NVIDIA). 텔레메트리·모니터링 언급 72%로 전 층 최고.
- 언어 폭이 넓다: C/C++ 외에 Go, Rust, Python (Python 52%).

**우대 요건.**

- 스토리지 프로토콜: NFS, iSCSI, S3, NVMe over Fabrics (NVIDIA)
- 복제와 erasure coding, 용량 계획 (NVIDIA)
- 오픈소스 기여: Lustre, SPDK, NVMe/NVMe-oF, Ceph (NVIDIA)
- "When a bug requires it, you read Lustre, NFS, kernel, NVMe-oF, or SPDK source code" (NVIDIA Distinguished)

**대표 공고.**

- [Sr. Software Dev Engineer, EBS](https://www.amazon.jobs/en/jobs/10497690/sr-software-dev-engineer-ebs) — Amazon, 5년+
- [Senior Software Engineer, AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10454191/senior-software-engineer-aws-elastic-block-store-ebs-performance) — Amazon, 5년+
- [Principal Block and File Storage Software Engineer, Linux - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Block-File-Storage-Software-Engineer--Linux---DGX-Cloud_JR2024421) — NVIDIA, 15년+
- [Senior Software Engineer, AI Storage Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Storage-Infrastructure_JR2031191) — NVIDIA, 5년+
- [Distinguished Engineer, Storage – AI Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Storage---AI-Cloud_JR2018037) — NVIDIA, 18년+
- [Senior Software Engineer - Azure Core](https://apply.careers.microsoft.com/careers/job/1970393557026909) — Microsoft, 4년+
- [Senior Software Engineer, AI Storage Infrastructure](https://www.google.com/about/careers/applications/jobs/results/84410790034973382-senior-software-engineer-ai-storage-infrastructure) — Google, 5년+
- [Software Engineer, Compute - Storage](https://jobs.ashbyhq.com/openai/7649205e-20dc-4bb4-9358-69474a851132) — OpenAI, 연차 미기재

**내 현재 위치.** SPDK bdev 계층 코드는 읽었다. NVMe-oF 실습과 분산 시스템(복제, 합의, 장애 복구) 경험은 저장소에 없다.

**갭.** NVMe-oF는 P3에서 메운다. 복제·합의 같은 분산 시스템 본체는 이 로드맵 범위 밖이다. 이 층을 주 표적으로 삼으려면 별도 계획(Ceph RBD 내부, Raft 구현 등)이 필요하다. N1 표적에는 "백엔드와 어떻게 맞물리는지 설명하고, 백엔드 장애가 게스트에 어떻게 보이는지 재현할 수 있는 수준"이면 충분하다.

### N7. 네트워크 데이터 플레인

**하는 일.** 고객 VM의 패킷을 카드에서 처리한다(VPC, 보안 정책, SDN). 게스트용 NIC 드라이버(ENA), HPC·AI용 RDMA(EFA), DPU SDK(DOCA)가 여기 속한다.

**공고.** 35건으로 가장 많다. Amazon 18건(Nitro Networking, Instance Networking, ENA, EFA), NVIDIA 11건(DOCA, RDMA, NIC 펌웨어, BlueField), Microsoft 3건, 망고부스트 2건, 리벨리온 1건. 연차 중앙값 5년.

**반복되는 요건.**

- 임베디드 C/C++ (Amazon 5건), "system performance, memory management, and parallel computing principles" (Amazon 7건)
- 네트워크 기초: TCP/IP 스택, 패킷 처리, SDN (Amazon). RDMA 언급 40%, OVS·SDN 34%, TCP/IP 26%.
- 여러 OS용 드라이버: Linux, Windows, DPDK, FreeBSD (Amazon ENA)
- 운영 문제의 근본 원인 추적 (Amazon 3건), 드라이버 테스트 자동화 (Amazon 2건)

**우대 요건.**

- 업스트림: 커널 RDMA 서브시스템과 rdma-core 기여 (Amazon EFA), 오픈소스·업스트림 커널 작업 (Amazon ENA 2건)
- DPDK kernel bypass, SR-IOV, HW offload, eBPF, PCIe·DMA (Amazon ENA)
- 스토리지와의 교차: "acceleration and offloading of storage (SPDK, NVMe-oF, VirtIO)", "full SPDK & NVMe-oF storage stack over high-speed RDMA transport" (NVIDIA Performance Research), "NVMe-oF, SPDK" (망고부스트 RDMA), "NVMe, P2PDMA, dma-buf, GPUDirect Storage" (리벨리온)
- ARM CPU 지식 (Amazon)

**대표 공고.**

- [Embedded Software Engineer - Networking drivers, ENA team](https://www.amazon.jobs/en/jobs/10375571/embedded-software-engineer-networking-drivers-ena-team) — Amazon, 3년+
- [Software Engineer - Linux kernel, EFA](https://www.amazon.jobs/en/jobs/10534007/software-engineer-linux-kernel-efa) — Amazon, 3년+
- [SDE II, EC2 Instance Networking, EC2 Nitro](https://www.amazon.jobs/en/jobs/10594870/sde-ii-ec2-instance-networking-ec2-nitro) — Amazon, 3년+
- [Software Development Engineer, EC2 Nitro Networking](https://www.amazon.jobs/en/jobs/10568398/software-development-engineer-ec2-nitro-networking) — Amazon, 3년+
- [Senior Performance Research and Analysis Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Research-and-Analysis-Engineer_JR2028611) — NVIDIA, 5년+
- [Senior Software Engineer, DOCA SDK](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Engineer--DOCA-SDK_JR2021322) — NVIDIA, 8년+
- [Software Technical Lead - BlueField Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/BlueField-Platform-Technical-Lead_JR2029293) — NVIDIA, 12년+
- [Senior Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393556992116) — Microsoft, 4년+
- [Software Engineer - RDMA and AI Networking](https://mangoboost.career.greetinghr.com/ko/o/224454) — 망고부스트, 3년+
- [Connectivity Part Lead - NPU / CCL, RDMA & PCIe](https://rebellions.career.greetinghr.com/ko/o/246817) — 리벨리온, 10년+

**내 현재 위치와 갭.** 네트워크 쪽 결과물은 없다. 다만 스토리지와 겹치는 지점(NVMe-oF over RDMA, SPDK, GPUDirect Storage)은 BaM·GIDS 분석과 SPDK 공부로 닿아 있다. NVIDIA Performance Research 공고는 "DOCA, SPDK, VirtIO, RDMA/RoCEv2, TCP/IP 중 2개 이상"을 요구하는데, SPDK와 VirtIO(P2)에 RDMA(T-B)를 더하면 맞출 수 있다.

### N8. 플랫폼 bring-up·운영

**하는 일.** 새 서버 플랫폼을 랩에서 양산까지 올리고(Nitro 펌웨어, OS, provisioning), 플릿에서 나는 장애를 분석해 줄인다. 빌드·배포 인프라 자동화도 포함한다.

**공고.** 7건(Amazon 6, Microsoft 1). 연차 중앙값 2년으로 가장 낮다. Core Platforms Engineering의 연봉대는 Seattle 기준 $129.2k–174.8k로, 같은 지역 SDE($143.7k–194.4k)보다 낮다.

**요건.** "systems engineering fundamentals (networking, storage, operating systems)" (5건), Python·Go·PowerShell 같은 스크립트 언어(5건), 펌웨어·OS·하드웨어를 가로지르는 bring-up과 검증(2건). 커널 수준 C 경험은 요구하지 않는다.

**대표 공고.**

- [Systems Development Engineer, EC2 Core Platforms Engineering](https://www.amazon.jobs/en/jobs/10574731/systems-development-engineer-ec2-core-platforms-engineering) — Amazon, 2년+
- [System Development Engineer II, AWS EC2 Nitro](https://www.amazon.jobs/en/jobs/10563021/system-development-engineer-ii-aws-ec2-nitro) — Amazon, 2년+

**내 현재 위치와 갭.** telemetryd와 추적 도구가 이 층의 요구(장애 분석, 자동화)와 맞는다. 개발 직무(SDE)가 아니라 시스템 개발 직무(SysDE)라서, I/O 스택 개발을 목표로 한다면 우회 진입로로만 본다.

### N9. 보안·신뢰 체인

**하는 일.** 펌웨어와 하이퍼바이저의 신뢰 경계를 설계하고 공격해 본다. secure boot 체인, hardware root of trust, attestation, 커널·하이퍼바이저 취약점 연구.

**공고.** 2건(Amazon Annapurna Security, Google Kernel Security). 표본이 작아 통계는 의미가 없다.

**요건.** 저수준 시스템 보안 연구와 취약점 테스트 4년+ (Amazon), 퍼징(AFL++, libFuzzer, Syzkaller), 가상화 보안, 펌웨어 리버스 엔지니어링.

**대표 공고.**

- [Software Security Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10531458/software-security-engineer-annapurna-labs) — Amazon, 4년+
- [Staff Software Engineer, Kernel Security](https://www.google.com/about/careers/applications/jobs/results/108376222215348934-staff-software-engineer-kernel-security) — Google, 8년+

**내 현재 위치와 갭.** 직접 표적은 아니다. 다만 N1·N2 공고가 isolation, 기밀 컴퓨팅, TDISP를 우대하므로 개념 수준은 선택 트랙 T-D에서 잡는다.

---

## 4. 층을 가로지르는 요구

### 4.1 기술 키워드 비율

본문에 해당 표현이 한 번이라도 나온 공고의 비율(%)이다. N5·N8·N9는 표본이 10건 미만이라 참고만 한다.

| 기술 | 전체 | N1 | N2 | N3 | N4 | N5 | N6 | N7 | N8 | N9 |
|---|---|---|---|---|---|---|---|---|---|---|
| C | 77 | 91 | 77 | 95 | 72 | 50 | 64 | 89 | 0 | 100 |
| C++ | 72 | 82 | 74 | 77 | 56 | 50 | 76 | 71 | 86 | 50 |
| Rust | 33 | 36 | 45 | 73 | 22 | 0 | 24 | 17 | 0 | 50 |
| Python | 28 | 9 | 13 | 14 | 28 | 0 | 52 | 29 | 100 | 50 |
| Linux 커널 | 37 | 27 | 48 | 32 | 72 | 0 | 28 | 31 | 0 | 50 |
| 디바이스 드라이버 | 32 | 82 | 26 | 18 | 83 | 0 | 8 | 31 | 14 | 0 |
| 업스트림·오픈소스 | 22 | 9 | 35 | 9 | 22 | 0 | 16 | 31 | 0 | 50 |
| 메모리 관리 | 21 | 27 | 16 | 9 | 44 | 0 | 16 | 26 | 0 | 50 |
| 동시성·멀티코어 | 35 | 45 | 19 | 55 | 33 | 0 | 44 | 29 | 57 | 50 |
| PCIe | 17 | 73 | 10 | 9 | 39 | 0 | 0 | 20 | 0 | 0 |
| DMA | 12 | 45 | 6 | 9 | 39 | 0 | 0 | 9 | 0 | 0 |
| IOMMU | 8 | 36 | 6 | 0 | 33 | 0 | 0 | 3 | 0 | 0 |
| 인터럽트 | 14 | 36 | 13 | 9 | 22 | 0 | 28 | 3 | 0 | 0 |
| SR-IOV | 10 | 73 | 0 | 5 | 11 | 0 | 0 | 11 | 0 | 0 |
| KVM | 13 | 36 | 42 | 5 | 0 | 0 | 4 | 0 | 0 | 50 |
| QEMU | 6 | 18 | 10 | 5 | 6 | 0 | 0 | 3 | 0 | 50 |
| Xen·Hyper-V·ESXi | 12 | 18 | 45 | 5 | 0 | 0 | 4 | 0 | 0 | 0 |
| VFIO·passthrough | 5 | 36 | 6 | 5 | 6 | 0 | 0 | 0 | 0 | 0 |
| virtio·vhost | 3 | 9 | 3 | 0 | 0 | 0 | 0 | 3 | 0 | 50 |
| 장치 에뮬레이션 | 6 | 18 | 13 | 5 | 6 | 0 | 0 | 3 | 0 | 50 |
| 기밀 컴퓨팅 | 6 | 9 | 10 | 5 | 11 | 0 | 0 | 3 | 0 | 100 |
| NVMe | 8 | 27 | 3 | 0 | 6 | 25 | 16 | 9 | 0 | 0 |
| NVMe-oF·SCSI | 4 | 9 | 3 | 0 | 0 | 0 | 8 | 6 | 0 | 0 |
| SPDK | 3 | 0 | 0 | 0 | 6 | 0 | 4 | 6 | 0 | 0 |
| 블록 스토리지 | 6 | 0 | 3 | 0 | 0 | 75 | 24 | 0 | 0 | 0 |
| 파일시스템 | 11 | 0 | 6 | 5 | 11 | 0 | 48 | 0 | 0 | 0 |
| SSD·FTL | 4 | 0 | 0 | 5 | 0 | 100 | 0 | 0 | 14 | 0 |
| 분산 스토리지 | 10 | 0 | 6 | 0 | 0 | 0 | 52 | 3 | 0 | 0 |
| DPDK | 5 | 9 | 0 | 5 | 6 | 0 | 0 | 11 | 0 | 0 |
| RDMA | 14 | 9 | 0 | 5 | 11 | 0 | 12 | 40 | 0 | 0 |
| TCP/IP | 8 | 0 | 0 | 14 | 0 | 0 | 0 | 26 | 0 | 0 |
| eBPF·XDP | 6 | 0 | 6 | 5 | 22 | 0 | 4 | 3 | 0 | 0 |
| OVS·SDN | 12 | 9 | 3 | 14 | 6 | 0 | 0 | 34 | 0 | 0 |
| RTOS·bare-metal | 15 | 9 | 23 | 41 | 22 | 0 | 0 | 9 | 0 | 0 |
| bring-up | 17 | 18 | 16 | 27 | 33 | 25 | 4 | 11 | 29 | 0 |
| SoC | 8 | 9 | 3 | 23 | 17 | 50 | 0 | 3 | 0 | 0 |
| x86 | 10 | 0 | 29 | 9 | 11 | 0 | 0 | 3 | 0 | 50 |
| ARM | 15 | 9 | 32 | 14 | 22 | 0 | 0 | 9 | 0 | 100 |
| 성능 최적화 | 35 | 36 | 35 | 32 | 50 | 75 | 32 | 37 | 0 | 0 |
| 지연·tail latency | 28 | 36 | 16 | 9 | 17 | 50 | 36 | 51 | 0 | 0 |
| 프로파일링 도구 | 14 | 27 | 10 | 18 | 28 | 0 | 4 | 17 | 0 | 0 |
| 텔레메트리·모니터링 | 32 | 27 | 10 | 23 | 28 | 50 | 72 | 34 | 14 | 0 |
| 디버깅·RCA | 49 | 73 | 52 | 14 | 61 | 0 | 52 | 60 | 43 | 50 |
| 설계 문서·리뷰 | 48 | 64 | 42 | 73 | 22 | 75 | 52 | 49 | 14 | 0 |
| 대규모·fleet | 51 | 27 | 52 | 59 | 33 | 50 | 76 | 34 | 100 | 50 |
| *공고 수* | 155 | 11 | 31 | 22 | 18 | 4 | 25 | 35 | 7 | 2 |

### 4.2 표에서 읽히는 것

1. **C는 바닥이고 Rust가 올라오고 있다.** C 77%, C++ 72%, Rust 33%. Rust는 카드 SW(N3) 73%, 하이퍼바이저(N2) 45%, 장치 가상화(N1) 36% 순이다. Amazon Nitro 공고 대부분이 "C/C++ or Rust"라고 적고, Google은 VMM을 Rust로 옮기는 직무를 따로 뽑으며, NVIDIA는 Rust로 쓴 업스트림 GPU 드라이버(Nova)의 vGPU 담당을 뽑는다.
2. **PCIe·DMA·IOMMU·SR-IOV는 N1과 N4에 몰려 있다.** N1에서 PCIe 73%, SR-IOV 73%, DMA 45%, IOMMU 36%. 나머지 일곱 층에서는 20% 이하다. 지금까지 공부한 축이 정확히 이 두 층의 요구다.
3. **KVM은 N2(42%)와 N1(36%)에서 요구한다.** Xen·Hyper-V·ESXi를 함께 적는 경우가 많아서(45%), 특정 하이퍼바이저보다 "실제 하이퍼바이저에서 일해 본 경험"을 본다.
4. **NVMe를 이름으로 적는 공고는 많지 않다**(전체 8%, N1 27%, N6 16%). SPDK는 3%, io_uring은 0건이다. 즉 NVMe 지식은 **적은 수의 공고에서 깊게** 요구된다. NVMe만으로는 지원할 곳이 좁고, 가상화(N1·N2)나 커널 일반(N4)과 묶어야 넓어진다.
5. **성능과 디버깅은 모든 층 공통이다.** 디버깅·근본 원인 분석 49%, 설계 문서·코드 리뷰 48%, 성능 최적화 35%, 지연·처리량 지표 28%. PCIe(17%)나 KVM(13%) 같은 개별 기술 키워드보다 빈도가 높다.
6. **업스트림 기여는 N2(35%)와 N7(31%)에서 특히 본다.** Amazon Linux, ENA, EFA 공고는 업스트림 커뮤니티와 직접 일하는 것을 업무로 적는다.
7. **대규모 운영을 전제로 한다.** 대규모·플릿 언급 51%. 독학으로 재현하기 가장 어려운 요건이다. 대신 "장애를 주입하고 복구를 측정한 기록"으로 일부 보일 수 있다(P3, P5).

### 4.3 필수 요건의 공통 형태

Amazon 공고의 필수 요건은 거의 같은 틀이다. 다른 회사도 표현만 다르다.

| 요건 | 예시 | 독학으로 채울 수 있나 |
|---|---|---|
| 비인턴 실무 개발 경력 N년 | SDE 3년+, Senior 5년+, 일부 7년+ | 불가. 현 직장 경력으로 채워야 한다 |
| 설계·아키텍처 경험 | "2+ years of design or architecture of new and existing systems" | 일부. 설계 문서와 공개 결과물로 보일 수 있다 |
| 시스템 언어 숙련 | "3+ years of professional software development in C or C++" | 실무 연차는 불가, 코드 품질은 공개 저장소로 보일 수 있다 |
| 커널·하이퍼바이저 실무 | "Professional experience working on the Linux Kernel" | 업스트림 패치가 가장 가까운 대체물이다 |
| CS 기초 | 자료구조, 알고리즘, 복잡도 분석 | 가능 |

**실무 연차는 공부로 대신할 수 없다.** 그래서 로드맵의 결과물은 "현 직장 경력 + 공개된 증거" 조합에서 증거 쪽을 채우는 용도다. 현 직장 업무가 이 스택과 얼마나 겹치는지에 따라 지원 시점이 달라진다(§7).

---

## 5. 현재 상태 진단

`company/` 아래 저장소와 `deep/` 문서에 남은 근거만으로 판단했다. 실제 수준과 다르면 이 표부터 고친다.

수준: **0** 근거 없음 · **1** 읽고 설명 · **2** 직접 돌려서 재현·측정 · **3** 직접 구현 · **4** 공개·업스트림

| 역량 | 요구하는 층 | 근거 | 지금 | 목표 |
|---|---|---|---|---|
| NVMe 스펙(큐, PRP, admin 명령, 리셋) | N1 N4 N5 N6 | `nvme-io-path` 02·04·11, NSSR 구현 | 3 | 4 |
| 커널 nvme-pci, blk-mq | N1 N4 N6 | `nvme-io-path` 01·02, drgn 실측 문서, tagset 분석 | 2 | 3 |
| PCIe config·BAR·MSI-X | N1 N3 N4 | 05·09·10·20, MSI-X→LAPIC 실측 | 2 | 3 |
| DMA, IOMMU | N1 N2 N4 | 13·17·18 | 2 | 2 |
| QEMU 장치 모델(hw/nvme) | N1 | multi-PF SR-IOV `045e8fd98f`, NSSR `43e5e6baec` | 3 | 4 |
| SR-IOV(PF/VF, 자원 관리) | N1 N4 | `analysis/sriov` 3편, QEMU 구현. 커널 쪽은 설계만 | 3 / 1 | 4 / 3 |
| VFIO passthrough | N1 N2 | 13, [[vssd-vs-vfio-user-sim]]에서 언급 | 1 | 2 |
| KVM(VM exit, EPT, irqfd) | N2 N1 | 없음. 블로그 계획에 "신규 분석 필요" | 0~1 | 2 |
| virtio, vhost | N1 N7 | 비교 문서에서 언급 수준 | 1 | 2 |
| SPDK lib/nvme, thread, bdev | N1 N6 N7 | `spdk-study` 주석, 15번 비교 문서 | 1~2 | 2 |
| SPDK nvmf, vfio-user | N1 N6 | `lib/nvmf/vfio_user.c` 주석 | 1 | 3 |
| NVMe-oF(TCP/RDMA), multipath | N1 N6 N7 | 커널 문서 번역 1편 | 0~1 | 2 |
| 성능 측정(fio, IOPS, tail latency) | 전 층 | `fio-study`, 16번 튜닝 문서 | 2 | 3 |
| 관측·추적(drgn, eBPF, ftrace, gdb) | 전 층 | telemetryd, drgn 스크립트, nvme-pcie-tracer | 3 | 3 |
| 크래시 덤프·동시성 버그 분석 | N1 N4 | `notes/kernel/kdump-custom-kernel.md` | 1 | 2 |
| Rust | N1 N2 N3 | 저장소에서 찾지 못함 | 0 | 2~3 |
| 업스트림 제출 | N2 N4 N7 | 없음. QEMU 패치 2개는 로컬에만 있고, AI 공동 작성이라 그대로는 QEMU에 낼 수 없음 | 0 | 4 |
| 영문 설계 문서 | 전 층 | 한국어 설계 문서 다수 | 1 | 3 |
| 임베디드 Linux, ARM64 부트 | N3 | 없음 | 0 | 선택 |
| FTL·NAND | N5 | 없음 | 0 | 선택 |
| RDMA, DPDK | N7 | BaM·mflashkv 분석에서 RDMA 영역 언급 | 0~1 | 선택 |
| 분산 스토리지(복제, 합의) | N6 | 없음 | 0 | 범위 밖 |

**요약.** 장치(QEMU)와 게스트 드라이버 양쪽 끝은 수준 2~3까지 와 있다. 그 **사이를 잇는 층(KVM, VFIO, vfio-user, vhost)과 뒤쪽(NVMe-oF)** 이 비어 있고, 이미 만든 것이 **밖에 공개되지 않았다**.

---

## 6. 로드맵

### 6.1 원칙

1. **단계마다 밖에서 볼 수 있는 결과물이 하나 이상 나온다.** 코드 저장소, 측정 보고서, 메일링리스트 패치, 블로그 글 중 하나.
2. **읽기보다 측정과 구현을 먼저 둔다.** 지금까지 쌓은 것이 대부분 읽기·추적 수준(1~2)이라, 3 이상으로 올리는 것이 목표다.
3. **모든 실험은 같은 측정 틀(P0)을 쓴다.** 그래야 경로 사이 비교가 된다.
4. **기존 계획과 겹치는 부분은 합친다.** 블로그 [Hypervisor] 시리즈와 Dev Log([[tistory-career-roadmap]] §2.5·§2.6)가 P1·P2·P4의 글쓰기 결과물이다.
5. 문서는 `deep/analysis/io-virt/`와 `deep/analysis/kvm/`에 쌓는다. 코드는 `company/` 아래 별도 저장소로 둔다.

기간은 주 12~15시간 기준이다. 시간이 절반이면 기간을 두 배로 잡는다.

### 6.2 P0. 측정 기준선 (2주)

**목표.** 이후 모든 실험이 쓸 측정 틀을 고정한다.

**할 일.**

- fio 잡 세트를 정한다: 4k randread QD1 / QD32 / QD128, 4k randwrite QD32, 128k seq read, 70:30 mixed. 실행 시간, ramp, numjobs, ioengine(io_uring)을 고정한다.
- 수집 스크립트를 만든다: IOPS, p50·p99·p99.9 지연, 게스트 CPU, 호스트 CPU(QEMU·SPDK 스레드별), VM exit 수(`perf kvm stat`).
- 결과를 한 형식(JSON 한 줄 + 요약 표)으로 남긴다.
- 실험 환경을 적는다: 호스트 CPU·메모리·SSD, 커널, QEMU, SPDK 버전, vCPU 고정 방법.
- 기준 경로로 QEMU 에뮬레이션 NVMe(`-device nvme`)를 먼저 잰다.

**결과물.** `deep/analysis/io-virt/00-lab-and-baseline.md`, 잡 파일과 스크립트.

**완료 기준.** 명령 한 줄로 같은 실험이 다시 돌아가고, 세 번 반복한 값의 편차를 적어 두었다.

**채우는 요건.** "measuring and optimizing I/O performance (IOPS, throughput, tail latency) on multicore systems" (LibNVMe Sr).

### 6.3 P1. KVM과 I/O 가상화의 뼈대, Rust 시작 (6~8주)

**목표.** 게스트의 레지스터 접근 한 번이 어떻게 장치 구현까지 가고, 완료 인터럽트가 어떻게 돌아오는지 KVM 수준에서 설명하고 측정할 수 있다. Rust로 시스템 코드를 쓰기 시작한다.

**읽을 것.**

- `qemu-debug/linux-7.2/virt/kvm/kvm_main.c`(vCPU ioctl, `KVM_RUN`), `arch/x86/kvm/vmx/vmx.c`(exit 처리), `arch/x86/kvm/mmu/`(EPT fault). `linux-study`에는 KVM 소스가 없어서 qemu-debug 쪽 커널 트리를 본다.
- 같은 트리의 `virt/kvm/eventfd.c`: ioeventfd(게스트 MMIO write를 eventfd로), irqfd(eventfd를 게스트 인터럽트로)
- `qemu-debug/qemu-11.1.2/accel/kvm/kvm-all.c`: `kvm_cpu_exec()` 루프, 메모리 슬롯 등록
- QEMU `hw/virtio/`, `hw/block/virtio-blk.c`: virtqueue, kick, iothread
- Firecracker의 `vmm`과 virtio block 장치, rust-vmm의 `kvm-ioctls`·`vm-memory`

**실습.**

1. 게스트에서 NVMe doorbell을 한 번 쓸 때 생기는 VM exit를 `trace-cmd`의 kvm 이벤트로 잡고, exit 이유와 QEMU `nvme_mmio_write`까지의 시간을 잰다. 기존 [[20_msix_interrupt_e2e_qemu_trace]]의 반대 방향(제출 쪽)이다.
2. 같은 워크로드에서 에뮬레이션 NVMe와 virtio-blk의 VM exit 수를 I/O 한 건당으로 비교한다. shadow doorbell을 켜고 끌 때 차이도 잰다.
3. **Rust 미니 VMM**: `kvm-ioctls`로 VM 하나, vCPU 하나를 만들고, 게스트 메모리를 올리고, 직접 만든 MMIO 장치(레지스터 몇 개)를 `KVM_EXIT_MMIO`로 처리한다. 다음 단계로 ioeventfd와 irqfd를 붙인다. 리눅스 부팅까지는 필수가 아니다.

**결과물.**

- `deep/analysis/kvm/` 문서 3~4편: KVM_RUN 루프와 VM exit, EPT와 메모리 슬롯, ioeventfd·irqfd, virtio-blk 경로
- 공개 저장소 `mini-vmm`(Rust)
- 블로그 [Hypervisor] 1~4편

**완료 기준.** "I/O 한 건당 VM exit가 경로별로 몇 번, 왜 나는지" 표를 직접 잰 값으로 채웠다. 미니 VMM에서 MMIO 장치 읽기·쓰기가 동작한다.

**채우는 요건.** "Professional experience working on a hypervisor, such as kvm" 의 지식 부분(N2), "CPU and memory virtualization, IOMMU, device passthrough and emulation" (N2), "C/C++ or Rust" (N1·N2·N3), "virtualization concepts, including … device virtualization, and I/O virtualization" (NVIDIA).

### 6.4 P2. 장치 가상화 4경로와 vfio-user NVMe (8~10주) — 로드맵의 중심

**목표.** 게스트에 블록 장치를 주는 네 가지 방법을 직접 구성하고, 같은 틀로 재고, 차이를 코드 수준에서 설명한다. 그리고 NVMe 컨트롤러를 vfio-user 장치로 직접 만든다.

**네 경로.**

| 경로 | 구성 | 게스트가 보는 것 | 데이터 경로 |
|---|---|---|---|
| A | QEMU `-device nvme` | NVMe | VM exit → QEMU 메인 루프/iothread → 호스트 파일·블록 |
| B | virtio-blk + iothread, 이어서 SPDK vhost-user-blk | virtio | virtqueue kick → iothread 또는 SPDK 폴링 |
| C | VFIO passthrough(PF 통째, SR-IOV VF) | NVMe(실물 또는 에뮬레이션 VF) | 게스트가 장치에 직접 접근, IOMMU가 격리 |
| D | SPDK vfio-user NVMe | NVMe | 게스트 메모리의 SQ를 SPDK가 직접 폴링 |

경로 C는 SR-IOV 지원 SSD가 없어도 된다. L1 게스트에 multi-PF SR-IOV 패치가 들어간 에뮬레이션 NVMe와 vIOMMU(`intel-iommu`)를 주고, 그 안에서 VF를 L2 게스트에 넘기면 된다. 이미 만든 `045e8fd98f`를 그대로 쓴다. 이 중첩 구성은 아직 돌려 보지 않았으므로 P2 첫 주에 되는지부터 확인한다. 안 되면 경로 C는 PF 통째 passthrough만 잰다.

**읽을 것.**

- `spdk-study/lib/nvmf/vfio_user.c`: 장치 생성(`vfio_user_dev_info_fill`), 게스트 메모리 매핑(`memory_region_add_cb`, `map_one`), BAR0(`access_bar0_fn`), 큐 매핑(`map_q`), doorbell(`handle_dbl_access`), 명령 처리(`nvmf_vfio_user_sq_poll` → `handle_cmd_req`), 완료(`post_completion`)
- `spdk-study/libvfio-user/`: 프로토콜 메시지(DMA map, region read/write, irq set)
- `qemu-debug/qemu-11.1.2/hw/vfio-user/`: 클라이언트 쪽 `proxy.c`, `pci.c`
- `linux-study/drivers/vfio/pci/`, `qemu-debug/linux-7.2/drivers/iommu/`: VFIO가 BAR와 인터럽트를 넘기는 방법, IOMMU 도메인
- `spdk-study/lib/vhost/`: vhost-user-blk와의 구조 비교

**실습.**

1. 네 경로를 P0 틀로 잰다. IOPS, p99.9, 호스트 CPU, I/O당 VM exit 수.
2. 경로 D에서 doorbell 처리 방식(MMIO trap, shadow doorbell 폴링)과 인터럽트 방식(MSI-X, 게스트 polling)을 바꿔 가며 잰다.
3. 경로별로 I/O 한 건의 함수 호출 순서를 그린다.

**구현 과제(핵심 결과물).** libvfio-user로 **최소 NVMe 컨트롤러**를 직접 만든다.

- 범위: PCI config, BAR0 레지스터(CAP, CC, CSTS, AQA, ASQ, ACQ), admin 명령(Identify, Create I/O SQ/CQ, Set Features 큐 수, Get Log Page 최소), I/O 명령(Read, Write, Flush), PRP 해석, MSI-X.
- 백엔드는 파일 하나(`pread`/`pwrite` 또는 io_uring).
- 리눅스 게스트의 nvme 드라이버가 수정 없이 붙어야 한다.
- 언어는 C로 먼저, 가능하면 Rust로 다시 쓴다(Rust 결과물이 하나 더 생긴다).
- 이것은 [[vssd-vs-vfio-user-sim]]과 nvmeval 설계([[nvme-verif-platform-design]])의 첫 구현이기도 하다.

**결과물.**

- `deep/analysis/io-virt/` 문서: 4경로 구조 비교, vfio-user NVMe 코드 분석, 측정 보고서
- 공개 저장소 `mini-nvme-vfio-user`
- 블로그 [Hypervisor] 5~7편, [SPDK] 시리즈 일부

**완료 기준.** 네 경로의 측정 표가 있고, 차이의 원인을 VM exit 수와 CPU 사용으로 설명한다. 직접 만든 컨트롤러에서 게스트가 `mkfs`와 fio를 오류 없이 돌린다.

**채우는 요건.** "NVMe specification and the I/O path" (LibNVMe), "PCIe, DMA, interrupts, SR-IOV" (LibNVMe Sr), "tightly define the HW/SW interface, including control/status registers and error handling" (LibNVMe Sr), "Hands-on development experience with KVM, QEMU, VFIO, IOMMU or PCIe SR-IOV" (NVIDIA), "SR-IOV, IOMMU, VFIO" (디노티시아), "at least two of DOCA, SPDK, VirtIO, RDMA/RoCEv2, TCP/IP" (NVIDIA Performance Research).

### 6.5 P3. 백엔드: NVMe-oF와 "미니 EBS" (6~8주)

**목표.** 프런트엔드 뒤를 원격 스토리지로 바꾸고, 백엔드 장애가 게스트에 어떻게 보이는지 재현한다.

**읽을 것.**

- NVMe over Fabrics 스펙의 TCP transport 부분: connect, 큐 생성, PDU, keep-alive
- `linux-study/drivers/nvme/host/tcp.c`, `fabrics.c`, `multipath.c`와 `drivers/nvme/target/`
- `spdk-study/lib/nvmf/tcp.c`, `ctrlr.c`, `subsystem.c`와 `module/bdev/nvme/`(initiator, 재연결, failover)

**실습.**

1. 커널끼리: nvmet(TCP) 타깃과 nvme-tcp 호스트. 연결, 재연결, ANA multipath.
2. SPDK끼리: `nvmf_tgt` TCP 타깃과 `bdev_nvme` initiator.
3. **미니 EBS**: 게스트 → vfio-user NVMe(SPDK) → `bdev_nvme` → NVMe/TCP → 원격 SPDK 타깃 → 실제 저장. 원격은 두 번째 VM이나 네트워크 네임스페이스로 둔다.
4. **장애 주입**: 타깃 프로세스 강제 종료, `tc netem`으로 지연·손실, 두 경로 중 하나 차단. 게스트에서 보이는 것(I/O 타임아웃, abort, 컨트롤러 reset, 멈춤 시간)과 복구까지 걸린 시간을 잰다.
5. 로컬 백엔드 대비 원격 백엔드의 지연 증가분을 P0 틀로 잰다.

**결과물.** `deep/analysis/io-virt/` 문서: NVMe/TCP 연결·I/O 흐름(커널과 SPDK 비교), 미니 EBS 구조와 측정, 장애 시나리오별 증상·복구 시간 표.

**완료 기준.** 타깃을 죽였다 살리는 동안 게스트 fio가 오류 없이 이어지는 설정과, 오류가 나는 설정의 차이를 타임아웃 값으로 설명한다.

**채우는 요건.** "NVMe-oF, SCSI … including host OS storage drivers" (LibNVMe Sr), "local storage (instance store) and remote storage (Amazon EBS) on Nitro Cards" (LibNVMe), "error handling" (LibNVMe Sr), "full SPDK & NVMe-oF storage stack" (NVIDIA), "block layer, NVMe, multipath" (NVIDIA DGX Storage), "NVMe-oF, SPDK" (망고부스트).

### 6.6 P4. 업스트림과 공개 이력 (P2와 병행, 이후 계속)

**목표.** 로컬에만 있는 결과물을 메일링리스트에 올린다. 표 4.3에서 "커널·하이퍼바이저 실무"를 대신할 수 있는 가장 가까운 증거다.

**먼저 확인한 제약 (2026-12-15 추가).** QEMU 프로젝트는 AI가 생성했거나 거기서 파생된 것으로 보이는 기여를 거절한다(`qemu-debug/qemu-11.1.2/docs/devel/code-provenance.rst:288`). 로컬의 QEMU 패치 두 개는 커밋에 `Co-Authored-By: Claude`가 붙어 있어서 **그대로는 보낼 수 없다.** 리눅스 커널은 `Assisted-by:` 태그를 달고 사람이 `Signed-off-by`로 책임지는 조건으로 AI 도움을 받은 기여를 받는다(`qemu-debug/linux-7.2/Documentation/process/coding-assistants.rst`). SPDK 정책은 제출 전에 확인한다. 그래서 공개 증거로 쓸 코드는 직접 쓰고, Claude는 설명·리뷰·디버깅만 맡는다.

**순서.** 작은 것부터 낸다.

1. **QEMU NSSR 에뮬레이션**: 범위가 작고 스펙 근거가 분명하다. 기존 패치(`43e5e6baec`)를 정리하는 것이 아니라, upstream 기준의 새 브랜치에서 스펙을 보고 **직접 다시 구현**한다. `scripts/checkpatch.pl`, 커밋 메시지, 테스트(qtest 또는 재현 절차)를 갖춘다. 기존 AI 작성 패치를 본 뒤의 재구현을 "파생"으로 볼지는 메인테이너 판단이므로, 제출할 때 경위를 밝힌다.
2. **QEMU multi-PF SR-IOV**: 같은 방식으로 직접 다시 구현하고 여러 패치로 쪼갠다. 리뷰가 길어질 수 있다.
3. **커널**: 먼저 nvme나 block 쪽의 작은 수정(문서, 정리, 사소한 버그)으로 절차를 익힌다. 그다음 `sriov_configure` 구현을 RFC로 낸다([[nvme-sriov-qemu-vs-kernel]] §6의 갭 K1).
4. **SPDK**: P2에서 vfio-user를 쓰다 발견한 문제나 문서 보완을 Gerrit에 올린다.

**결과물.** 메일링리스트 링크, 리뷰 대응 기록, 블로그 Dev Log D1~D3.

**완료 기준.** v1을 올리고 리뷰에 한 번 이상 대응했다. 머지는 내가 정할 수 없으므로 기준에 넣지 않는다.

**채우는 요건.** "develop Linux kernel code fixes suitable for upstream", "Interact with the upstream Linux kernel community" (Amazon Linux), "Contributions to open-source projects or upstream kernel work" (Amazon ENA), "Linux kernel as a contributor" (Amazon Sr Principal), "contributions to the mainline Linux kernel and open-source projects" (망고부스트).

### 6.7 P5. 성능 공학, 디버깅, 설계 문서 (6~8주)

**목표.** "느리다"를 구간별 숫자로 바꾸고, 고친 뒤 다시 잰다. 죽은 시스템을 덤프로 분석한다.

**할 일.**

1. **지연 분해.** 미니 EBS 경로의 I/O 한 건을 구간으로 나눈다: 게스트 blk-mq → 드라이버 제출 → doorbell 전달 → SPDK 폴링 대기 → 백엔드 왕복 → CQ 기록 → 인터럽트 주입 → 게스트 완료 처리. telemetryd와 eBPF(게스트 쪽), SPDK trace(호스트 쪽)로 구간별 히스토그램을 만든다.
2. **튜닝 실험.** vCPU·SPDK 코어 고정, NUMA 배치, hugepage, IRQ affinity, 게스트 polling(`io_poll`), SPDK 폴링 주기, 인터럽트 병합. 하나씩 바꾸고 p99.9 변화를 적는다.
3. **크래시 분석 연습.** 일부러 버그를 넣은 커널 모듈(lock 순서 역전, use-after-free, refcount 누수)을 만들고 lockdep, KASAN, kdump + drgn으로 원인을 찾는다. 리벨리온 공고가 적은 수준("AB-BA, refcounting/object lifetime, RCU … debug deadlocks and use-after-free")이 기준이다.
4. **영문 설계 문서 1편.** 주제 예: "vfio-user NVMe front-end with an NVMe/TCP backend: latency budget and failure handling". 배경, 목표와 비목표, 설계, 대안, 측정, 위험 순서로 쓴다.

**결과물.** 지연 분해 보고서, 튜닝 전후 표, 크래시 분석 노트 3건, 영문 설계 문서.

**완료 기준.** p99.9 지연의 60% 이상을 구간으로 설명할 수 있다. 튜닝 항목마다 전후 숫자가 있다.

**채우는 요건.** "Full-Stack Profiling … queue bottlenecks, and tail-latency outliers" (NVIDIA), "Diagnose performance regressions, crashes" (Amazon Linux), "GDB, kdump, and eBPF tracing to debug multiprocessor systems" (NVIDIA), "NUMA architectures … performance optimization" (NVIDIA), "profiling and optimizing … using tools such as perf, ftrace, or eBPF" (망고부스트), 설계 문서·리뷰(48%).

### 6.8 P6. 선택 트랙

표적 층이 정해지면 하나만 고른다.

| 트랙 | 대상 층 | 내용 | 권하는 경우 |
|---|---|---|---|
| T-A SSD 펌웨어 | N5 | FTL 시뮬레이터(page mapping, GC, wear-leveling)를 직접 만들고 WAF·지연을 잰다. FEMU로 확장 | SSD 회사 경력이 있거나 Nitro SSD가 표적일 때 |
| T-B 네트워크·RDMA | N7 | soft-RoCE(rxe)로 NVMe/RDMA, virtio-net·vhost-user-net, DPDK 기초, `qemu-debug/linux-7.2/drivers/net/ethernet/amazon/ena/` 읽기 | NVIDIA DOCA·Performance, ENA, 망고부스트 RDMA가 표적일 때 |
| T-C 카드 시스템 SW | N3 | QEMU `virt`(ARM64)에서 TF-A → U-Boot → 커널 부트, buildroot 또는 Yocto 이미지, PCIe AER·FLR 처리 코드, kexec 기반 무중단 업데이트 | Nitro Card, Nitro OS, 망고부스트 Platform Device가 표적일 때 |
| T-D 기밀 컴퓨팅 | N2 N9 | SEV-SNP·TDX 구조, attestation 흐름, PCIe IDE/TDISP 개념 정리 | Principal급 공고의 우대 항목을 채울 때 |

국내 표적(망고부스트, 리벨리온, 퓨리오사)을 함께 본다면 T-C와 T-B가 맞는다. [[stack-layers-kr-vs-bigtech]] §5에서 국내용으로 권한 부트 체인(TF-A·U-Boot)이 T-C다.

### 6.9 일정

| 월 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| P0 측정 틀 | ■ | | | | | | | | | | | |
| P1 KVM·Rust | ■ | ■ | ■ | | | | | | | | | |
| P2 4경로·vfio-user | | | ■ | ■ | ■ | | | | | | | |
| P3 NVMe-oF·미니 EBS | | | | | | ■ | ■ | | | | | |
| P4 업스트림 | | | ■ | ■ | ■ | ■ | ■ | ■ | ■ | ■ | ■ | ■ |
| P5 성능·디버깅·설계 문서 | | | | | | | | ■ | ■ | | | |
| P6 선택 트랙 | | | | | | | | | | ■ | ■ | ■ |

주간 배분은 읽기 30%, 측정·구현 50%, 쓰기 20%를 권한다. 지금까지는 읽기 비중이 높았다.

### 6.10 분기별 점검

| 시점 | 확인할 것 |
|---|---|
| 3개월 | 측정 틀이 돌아간다. VM exit 표가 있다. Rust 미니 VMM이 공개돼 있다. 직접 다시 구현한 NSSR 패치의 제출 여부를 정했다. |
| 6개월 | 4경로 측정 보고서가 있다. 직접 만든 vfio-user NVMe에 리눅스 게스트가 붙는다. multi-PF SR-IOV 패치를 보냈다. |
| 9개월 | 미니 EBS와 장애 주입 보고서가 있다. 지연 분해 보고서가 있다. 커널 쪽 패치를 하나 이상 보냈다. |
| 12개월 | 영문 설계 문서가 있다. 선택 트랙 결과물이 하나 있다. 이력서의 각 줄이 측정값이나 링크로 뒷받침된다. |

---

## 7. 지원 표적과 순서

| 순위 | 표적 | 왜 | 필요한 단계 |
|---|---|---|---|
| 1 | N1 장치 가상화: Amazon LibNVMe, Local Instance Store | 요건이 지금 공부 축과 가장 겹친다. SDE는 3년+ | P0~P3, P4의 QEMU 패치 |
| 2 | N3 카드 SW: EC2 Nitro SDE, Nitro Card, 망고부스트 Platform Device Driver | 공고 수가 많고 연차 중앙값이 3년으로 낮다. 요구 기반이 N1과 같다 | P1~P2 + T-C |
| 3 | N4 커널·드라이버: 국내 NPU 드라이버(리벨리온, 퓨리오사, 하이퍼엑셀), OpenAI Host Systems | PCIe·DMA·IOMMU·SR-IOV 요건이 직접 맞는다 | P2, P4의 커널 패치, P5 |
| 4 | N2 하이퍼바이저: EC2 Core Compute, Firecracker | KVM 실무 경력을 본다. 독학만으로는 필수 요건을 채우기 어렵다 | P1 + 업스트림 KVM 기여 |
| 5 | N7·N6 교차: NVIDIA DOCA 스토리지·Performance, DGX Storage | SPDK·NVMe-oF·VirtIO를 묶어 요구한다 | P2~P3 + T-B |

**함께 생각할 것.**

- **근무지.** Nitro 직무는 미국(Seattle, Santa Clara, Cupertino), 독일(Berlin), 이스라엘에 있고 한국 공고는 없다. NVIDIA DOCA·BlueField도 이스라엘과 중국 중심이다. 해외 이주가 전제다.
- **국내 경유.** 표 4.3의 실무 연차 요건은 공부로 채울 수 없다. 현 직장 업무가 이 스택과 멀다면, 국내 DPU·NPU 회사의 드라이버 직무(N3·N4)가 "커널·드라이버 실무 경력"을 쌓는 중간 단계가 될 수 있다. 망고부스트 Platform Device Driver는 요건(PCIe 장치 드라이버, VFIO, AER·FLR, perf·ftrace·eBPF)이 Nitro Card 공고와 거의 같다.
- **지원 시점.** P2의 결과물(4경로 보고서, vfio-user NVMe 구현)과 P4의 패치 v1이 나온 뒤가 첫 지원 시점으로 적당하다. 일정표로는 6개월 전후다.

---

## 8. 한계

- 분류는 제목·팀 규칙과 손 보정으로 했다. 경계에 걸친 공고(예: NVIDIA Performance Research는 네트워크와 스토리지 양쪽)는 한 층에만 넣었다.
- 키워드 비율은 필수·우대를 구분하지 않았다. 정확한 구분은 §3의 원문 인용을 본다.
- 표본이 10건 미만인 층(N5, N8, N9)의 숫자는 경향으로만 본다.
- §5의 수준 판정은 저장소에 남은 흔적만 본 것이다. 현 직장 업무와 저장소 밖 경험은 반영하지 못했다.
- 로드맵 기간은 가정(주 12~15시간)에 따른 추정이고, 업스트림 리뷰 기간은 예측할 수 없다.
- Meta, Tesla, Alibaba, Oracle 공고는 포함되지 않았다.
