# Amazon Nitro I/O 스택 직무 — 면접 질문 모음

- 작성: 2026-12-17
- 운영 방식: [[README]] / 매일 기록: [[daily-log]]
- JD 근거: [[nitro-io-stack-jd-roadmap]] §3 / 배경 분석: [[nitro-io-path]]
- 용도: 점심 질문과 금요일 면접 연습의 재료. 답은 여기에 적지 않는다. 답을 확인할 소스 위치만 붙인다.

## 출처

| 번호 | 출처 | 확인 수준 |
|---|---|---|
| S1 | [Amazon — Software development interview topics](https://atoz.amazon/en-us/jobs/hiring-process/interview-prep/software-development-topics) | 전문 확인 |
| S2 | [Amazon — SDE II interview prep](https://atoz.amazon/en-us/jobs/hiring-process/interview-prep/software-development-engineer-ii) | 전문 확인 |
| S3 | [Amazon — SDE III interview prep](https://atoz.amazon/en-us/jobs/hiring-process/interview-prep/software-development-engineer-iii) | 전문 확인 |
| S4 | [Amazon — Leadership Principles](https://atoz.amazon/en-us/discover/leadership-principles) | 전문 확인 |
| S5 | [Glassdoor — Annapurna Labs 면접 후기](https://www.glassdoor.co.in/Interview/Annapurna-Labs-Interview-Questions-E3251411.htm) | 검색 요약만 |
| S6 | [Interview Query — Annapurna Labs Software Engineer 가이드](https://www.interviewquery.com/interview-guides/annapurna-labs-software-engineer) | 검색 요약만 |
| S7 | [Glassdoor — Amazon Kernel Developer 면접 후기](https://www.glassdoor.ca/Interview/Amazon-Kernel-Developer-Interview-Questions-EI_IE6036.0,6_KO7,23.htm) | 검색 요약만 |
| S8 | [Glassdoor — Amazon Embedded Developer 면접 후기](https://static-pc.glassdoor.fr/Interview/Amazon-Embedded-Developer-Interview-Questions-EI_IE6036.0,6_KO7,25.htm) | 검색 요약만 |
| S9 | [Glassdoor — Amazon 개별 후기 (C, 정렬 malloc)](https://www.glassdoor.com/Interview/Amazon-Interview-E6036-RVW33474782.htm) | 검색 요약만 |
| S10 | [Glassdoor — Amazon 개별 후기 (임베디드 C)](https://www.glassdoor.com/Interview/Amazon-Interview-E6036-RVW58453726.htm) | 검색 요약만 |
| S11 | [Blind — SDE2 kernel/hypervisor, EC2 Nitro 설계 라운드 문의](https://www.teamblind.com/post/system-design-help-kg2adfg2) | 검색 요약만 |
| S12 | [Blind — Annapurna Labs SWE II virtual onsite](https://www.teamblind.com/post/aws-annapurna-labs-software-engineer-ii-virtual-onsite-lv7v0u2d) | 검색 요약만 |
| S13 | [Blind — 블록 스토리지 시스템 설계](https://www.teamblind.com/post/system-design-block-storage-hfvtoxte) | 검색 요약만 |
| S14 | [Jointaro — Amazon Junior SDE, Madrid, 2025-09](https://www.jointaro.com/interviews/companies/amazon/work-experiences/junior-software-development-engineer-madrid-september-11-2025-5-f57f7ea9) | 검색 요약만 |
| S15 | [Glassdoor — kernel 면접 질문 검색 결과 (타사 포함)](https://static.glassdoor.it/Interview/kernel-interview-questions-SRCH_KO0,6_IP5.htm) | 검색 요약만 |
| S16 | [Interview Kickstart — Amazon embedded software engineer](https://interviewkickstart.com/interview-questions/amazon-embedded-software-engineer-interview) | 검색 요약만 |

## 근거 등급

| 표시 | 뜻 |
|---|---|
| [공식] | Amazon 공식 페이지에서 전문을 읽고 확인한 것 |
| [후기] | 익명 지원자가 올린 후기. 검색 요약으로만 확인했고 원문 페이지는 읽지 않았다 |
| [구성] | 공고의 요건 문장에서 내가 만든 질문. **실제로 출제됐다는 보고가 아니다** |

---

## 0. 요약

- **LibNVMe·Nitro 팀에 한정된 질문 후기는 사실상 찾지 못했다.** Blind에 질문만 있고 답이 없는 글이 대부분이다.
- Annapurna Labs와 Amazon 커널·임베디드 직무 후기에서 반복되는 것은 네 가지다: 시간 제한이 있는 C/C++ 코딩, 비트 조작과 자료구조, OS·장치 개념, Leadership Principles 행동 질문.
- 그래서 이 문서는 세 부분이다: 공식 절차(§1), 후기에 나온 질문(§2), 공고 요건에서 만든 질문(§3~§5). 양으로는 §3이 대부분이다.

## 1. 공식 절차 [공식]

### 1.1 단계

| 직급 | 사전 단계 | 본 면접 |
|---|---|---|
| SDE II | 온라인 평가: 기술 문제 2개에 90분, 시스템 설계 시나리오 20분, Work Style Survey 8분 | 55분짜리 면접 4개 |
| SDE III (Sr.) | 전화 면접 60분. 절반은 Leadership Principles, 절반은 코딩과 시스템 설계 | 55분짜리 면접 5개 |

- 면접관마다 행동 질문을 2~3개 한다 (S2, S3).
- 시스템 설계 질문이 적어도 하나 나온다. SDE III 자료는 고수준 설계와 저수준 설계를 모두 다룬다 (S3).
- 코드는 의사 코드가 아니라 문법이 맞는 코드로 쓴다. 경계 조건과 잘못된 입력을 확인한다 (S2, S3).
- 결과는 영업일 5일 안에 알려 준다고 적혀 있다.
- 퍼즐식 문제는 내지 않는다고 적혀 있다.

### 1.2 기술 주제 (S1)

프로그래밍 언어, 자료구조, 알고리즘, 코딩, 객체 지향 설계, 데이터베이스, 분산 컴퓨팅, 운영체제, 인터넷 주제, 머신러닝·AI 일반. 페이지는 외운 것이 아니라 적용 능력을 본다고 적는다. IDE 없이 코딩하는 연습을 권한다.

### 1.3 행동 질문 답하는 법 (S2, S3)

- STAR 형식으로 구조를 잡는다.
- 숫자나 데이터를 넣는다.
- 위험을 감수한 일, 성공, 실패, 성장한 사례를 준비한다.
- **공식 페이지에는 예시 행동 질문이 없다.** §5의 질문은 내가 만든 것이다.

### 1.4 Leadership Principles 16개 (S4)

1. Customer Obsession
2. Ownership
3. Invent and Simplify
4. Are Right, A Lot
5. Learn and Be Curious
6. Hire and Develop the Best
7. Insist on the Highest Standards
8. Think Big
9. Bias for Action
10. Frugality
11. Earn Trust
12. Dive Deep
13. Have Backbone; Disagree and Commit
14. Deliver Results
15. Strive to be Earth's Best Employer
16. Success and Scale Bring Broad Responsibility

## 2. 후기에 나온 질문 [후기]

원문을 옮기지 않고 요지만 적었다. 모두 익명 후기이고, 팀과 시기에 따라 다르다.

| 번호 | 직무 | 질문 요지 | 출처 |
|---|---|---|---|
| R1 | Annapurna Labs | 1.5시간 면접. AWS와 Annapurna 소개, 경력 질문 뒤에 C로 추상 자료형(ADT)을 구현하는 문제 | S5, S14 |
| R2 | Annapurna Labs | 외부 장치와 호스트 사이의 데이터 전송에 대한 질문 여러 개. 마지막 라운드는 저수준 설계와 자료구조·알고리즘 | S5 |
| R3 | Annapurna Labs | 시간 제한 C/C++ 코딩, 자료구조, 비트 조작, 행동 질문. 3~5 라운드 | S6 |
| R4 | Annapurna Labs SWE II | virtual onsite가 1시간짜리 면접 5개 | S12 |
| R5 | Amazon Kernel Developer (2024) | 60분: 행동 질문 15~20분, 컴파일러가 내부에서 어떻게 동작하는지, 코딩 1문제 | S7 |
| R6 | Amazon (Haifa, 2020) | 기본 `malloc`/`free`만 써서 32에 정렬된 주소를 돌려주는 `malloc_32`/`free_32` 구현 | S9 |
| R7 | Amazon Embedded (2026) | 워치독과 OS 스케줄링 문제 | S8 |
| R8 | Amazon Embedded | 전화 면접: 비트 조작, 연결 리스트, C 언어의 특이한 동작 | S10 |
| R9 | Amazon Embedded | 포인터, 메모리 할당, `sizeof` | S8 |
| R10 | Amazon Embedded | 조각난 패킷을 다루는 네트워크 드라이버용 저수준 데이터 복사 함수 구현 | S8 |
| R11 | AWS | 순수 C로 스레드 스케줄러 구현 | S8 |
| R12 | Amazon Embedded C | 첫 면접 45분에 C/C++ 코딩 2문제, 동작하는 코드를 요구 | S10 |
| R13 | EC2 Nitro SDE2 kernel/hypervisor | 루프에 시스템 설계 라운드가 있다. 저수준인지 고수준인지는 답이 없다 | S11 |
| R14 | 특정 회사 아님 | VM용 관리 디스크로 쓸 분산 블록 스토리지 설계. 오프셋과 길이를 받는 읽기·쓰기 API | S13 |
| R15 | 타사(장치 드라이버) | PCI 드라이버 probe와 바인딩, DMA 메모리(coherent와 streaming), 인터럽트 지연 처리(softirq, tasklet, workqueue), spinlock과 mutex, 원형 버퍼 동기화, MMU와 IOMMU | S15 |
| R16 | 커뮤니티 목록 | spinlock을 잡은 채 `kmalloc(GFP_KERNEL)`을 불러도 되는가 | S15 |

읽는 법:

- R1, R3, R6, R8~R12는 **C 코딩이 알고리즘 문제풀이보다 시스템 쪽에 가깝다**는 것을 보여 준다. 정렬 할당, 버퍼 복사, 스케줄러가 그 예다.
- R2는 LibNVMe 직무와 가장 가깝다. "장치와 호스트 사이 데이터 전송"은 DMA, 큐, 인터럽트 이야기다.
- R13은 시스템 설계 라운드가 있다는 것만 알려 준다. §3.7에 저수준 설계 질문을 따로 만들었다.

## 3. 공고 요건에서 만든 질문 [구성]

요건 문장은 [[nitro-io-stack-jd-roadmap]] §3에 옮겨 둔 공고 원문이다. 코드 위치는 이 세션에서 확인한 것만 적었다.

### 3.1 NVMe 스펙과 I/O 경로

요건: "Build deep knowledge of the NVMe specification and the I/O path" (Amazon LibNVMe)

| 번호 | 질문 | 확인할 곳 |
|---|---|---|
| Q1 | 호스트가 읽기 명령 하나를 내서 완료를 받을 때까지 호스트와 컨트롤러가 주고받는 것을 순서대로 말하라. 도어벨은 몇 번, 누가 쓰나? | `linux-study/drivers/nvme/host/pci.c:2222`(`nvme_queue_rq`), `:1369`, `:1346`, `:2490`(`nvme_irq`), `:2463` |
| Q2 | SQ 꼬리 도어벨을 명령마다 쓰지 않고 모아서 쓸 수 있는 이유와, 가상화 환경에서 그것이 특히 중요한 이유는? | `pci.c:1346`(`nvme_write_sq_db`), [[nitro-io-path]] §6 |
| Q3 | 컨트롤러가 CQ가 가득 찼는지 아는 방법은? 호스트가 CQ 머리 도어벨을 늦게 쓰면 어떻게 되나? | NVMe Base 스펙의 큐 설명, `pci.c:2463` |
| Q4 | PRP와 SGL의 차이, 그리고 장치 에뮬레이션 쪽에서 PRP 목록을 해석할 때 검증해야 하는 것은? | NVMe Base 스펙의 PRP 설명, `qemu-debug/qemu-11.1.2`의 `v11.1.2` 태그 `hw/nvme/ctrl.c` |
| Q5 | 컨트롤러 리셋(`CC.EN` 1→0)과 NVM Subsystem Reset의 범위 차이는? 진행 중이던 명령은 각각 어떻게 되나? | `v11.1.2` `hw/nvme/ctrl.c:8028`(`nvme_ctrl_reset`), `:8289`, `linux-study/.../pci.c:2595` |
| Q6 | 명령이 타임아웃되면 리눅스 드라이버는 무엇을 순서대로 시도하나? abort와 리셋 중 어느 것을 언제 고르나? | `pci.c:2828`(`nvme_timeout`), `:2756`(`nvme_should_reset`) |
| Q7 | EBS 볼륨이 게스트에 NVMe 장치로 보일 때, 물리 NVMe SSD와 달라지는 Identify 필드는 무엇인가? | [[nitro-io-path]] §2, `pci.c:5767`(Amazon ID 표) |

### 3.2 PCIe, DMA, 인터럽트, SR-IOV

요건: "C or C++ on embedded, firmware, or kernel-level systems (PCIe, DMA, interrupts, SR-IOV)" (Amazon)

| 번호 | 질문 | 확인할 곳 |
|---|---|---|
| Q8 | NVMe 드라이버는 MSI-X 벡터를 몇 개 요청하고 큐에 어떻게 나누나? CPU가 200개이고 벡터가 모자라면? | `pci.c:4071`(`nvme_setup_irqs`) |
| Q9 | DMA 마스크는 무엇이고 왜 버퍼를 매핑하기 전에 정해야 하나? Amazon NVMe 장치에 48비트 제한이 걸린 이유를 추측해 보라 | `pci.c:5142`, `:4446`(`nvme_pci_enable`) |
| Q10 | coherent DMA와 streaming DMA의 차이는? NVMe 드라이버에서 각각 무엇에 쓰나? | `qemu-debug/linux-7.2/Documentation/core-api/dma-api.rst` |
| Q11 | SR-IOV의 VF는 PF와 무엇을 공유하고 무엇을 따로 갖나? VF의 BAR와 config space는 누가 제공하나? | `deep/analysis/sriov/` 문서 3편 |
| Q12 | 장치를 예고 없이 뽑으면 커널에서 어떤 순서로 일이 일어나나? 진행 중이던 I/O는? | `qemu-debug/linux-7.2/drivers/pci/hotplug/pciehp_hpc.c:728`(`pciehp_ist`) |
| Q13 | 패킷 송신에서 헤더를 장치 메모리에 직접 밀어 넣는 방식(ENA의 LLQ)은 무엇을 줄이나? 대가는? | `qemu-debug/linux-7.2/drivers/net/ethernet/amazon/ena/ena_eth_com.c:47`, [[nitro-io-path]] §4 |

### 3.3 HW/SW 인터페이스 정의

요건: "tightly define the HW/SW interface, including control/status registers and error handling" (Amazon LibNVMe Sr)

| 번호 | 질문 | 확인할 곳 |
|---|---|---|
| Q14 | 새 기능을 레지스터로 노출할 때 "기능 비트 + 제어 레지스터 + 상태 비트" 구조를 쓰는 이유는? RW1C 비트는 언제 쓰나? | NVMe의 CAP.NSSRS / NSSR / CSTS.NSSRO, `v11.1.2` `hw/nvme/ctrl.c:8322`, `:8333` |
| Q15 | 호스트가 정의되지 않은 값을 레지스터에 쓰면 장치는 어떻게 해야 하나? 무시, 오류 상태, 치명 오류 중 고르는 기준은? | `v11.1.2` `hw/nvme/ctrl.c:8237`(`nvme_write_bar`) |
| Q16 | 장치가 명령을 처리하다가 복구할 수 없는 오류를 만나면 호스트에 어떻게 알리나? `CSTS.CFS`와 명령별 상태 코드의 역할 차이는? | NVMe Base 스펙, `pci.c:2756` |
| Q17 | 펌웨어를 바꿔도 예전 드라이버가 계속 동작하게 하려면 인터페이스를 어떻게 설계해야 하나? | 로컬 QEMU `origin/master`의 `hw/nvme/ctrl.c:9777`(`nvme_props[]`), `hw/core/machine.c`의 `hw_compat_*`(라인 미확인) |

### 3.4 성능 측정과 최적화

요건: "measuring and optimizing I/O performance (IOPS, throughput, tail latency) on multicore systems" (Amazon)

| 번호 | 질문 | 확인할 곳 |
|---|---|---|
| Q18 | 평균 지연은 좋은데 p99.9가 나쁘다. 어디부터 보나? 측정 도구와 순서를 말하라 | [[nitro-io-stack-jd-roadmap]] §6의 P0·P5 |
| Q19 | 인터럽트 방식과 폴링 방식의 지연·CPU 비용 차이는? 어느 부하에서 뒤집히나? | `pci.c:2490`, `:2463`, `spdk-study/lib/nvme/` |
| Q20 | 큐 수를 CPU 수만큼 늘리면 항상 좋아지나? NUMA가 있는 200코어 장비에서 무엇이 문제가 되나? | `pci.c:4071` |
| Q21 | 여러 사용자가 한 장치를 나눠 쓸 때 IOPS 상한을 어떻게 구현하나? 어디에 두는 것이 맞나? | `spdk-study/lib/bdev/bdev.c:5909`(`bdev_qos_rw_iops_queue`), [[nitro-io-path]] §7 |

### 3.5 가상화

요건: "CPU and memory virtualization, IOMMU, device passthrough and emulation, PCIe" (Amazon EC2 Core Compute), "Hands-on development experience with KVM, QEMU, VFIO, IOMMU or PCIe SR-IOV" (NVIDIA)

| 번호 | 질문 | 확인할 곳 |
|---|---|---|
| Q22 | 에뮬레이션 장치의 도어벨 쓰기는 왜 비싼가? 줄이는 방법 세 가지는? | [[nitro-io-path]] §5, §6 |
| Q23 | 장치를 VM에 직접 넘길 때 게스트 메모리를 고정(pin)해야 하는 이유는? | `qemu-debug/linux-7.2/drivers/vfio/vfio_iommu_type1.c:675`, `:1680` |
| Q24 | 넘겨준 장치의 인터럽트가 하이퍼바이저를 거치지 않고 게스트에 도착하려면 무엇이 필요한가? | `qemu-debug/linux-7.2/arch/x86/kvm/vmx/posted_intr.c:305` |
| Q25 | 장치 처리를 호스트 CPU가 아니라 별도 카드에서 하면 무엇이 좋아지고 무엇이 어려워지나? | [[nitro-io-path]] §5, §7 |
| Q26 | 넘겨준 장치가 있는 VM의 라이브 마이그레이션은 왜 어려운가? | [[nitro-io-path]] §6, §8 |

### 3.6 커널 C와 동시성

요건: "Professional experience working on the Linux Kernel", "Professional experience in C programming" (Amazon EC2 Core Compute)

| 번호 | 질문 | 확인할 곳 |
|---|---|---|
| Q27 | spinlock과 mutex를 고르는 기준은? 인터럽트 핸들러와 공유하는 데이터에는 무엇을 쓰나? | `qemu-debug/linux-7.2/Documentation/kernel-hacking/locking.rst` |
| Q28 | spinlock을 잡은 채 잠들 수 있는 할당을 하면 왜 안 되나? (R16) | 같은 문서 |
| Q29 | 인터럽트 처리를 뒤로 미루는 방법들의 차이와 NVMe 드라이버가 쓰는 방식은? (R15) | `pci.c:2490` 주변 |
| Q30 | 생산자 하나, 소비자 하나인 원형 버퍼를 락 없이 만들려면 무엇을 지켜야 하나? NVMe의 SQ/CQ와 무엇이 같은가? (R15) | NVMe Base 스펙의 큐 설명 |

### 3.7 저수준 시스템 설계

근거: R13, R14, 그리고 S3의 "low-level design".

| 번호 | 질문 | 준비 재료 |
|---|---|---|
| D1 | 원격 블록 볼륨을 게스트에 NVMe 장치로 보여 주는 카드를 설계하라. 레지스터 처리, 큐 처리, 네트워크 백엔드, 암호화를 어디에 둘지 정하라 | [[nitro-io-path]] §2 |
| D2 | VM용 분산 블록 스토리지를 설계하라. 오프셋과 길이를 받는 읽기·쓰기 API, 복제, 장애 처리 (R14) | [[nitro-io-path]] §2의 EBS 부분 |
| D3 | 한 장치를 수백 개의 VM이 나눠 쓸 때 시끄러운 이웃을 막는 방법을 설계하라 | Q21 |
| D4 | 서비스 중인 장치 에뮬레이션 소프트웨어를 게스트 I/O를 끊지 않고 교체하는 방법을 설계하라 | [[nitro-io-path]] §5의 live update |
| D5 | 백엔드가 5초간 응답하지 않을 때 게스트에 무엇을 보여 줄지 설계하라. 타임아웃, 재시도, 오류 보고 | Q6, Q16 |

## 4. C 코딩 문제 목록

후기에 나온 것과 같은 종류로 모았다. 금요일마다 하나씩 푼다.

| 번호 | 문제 | 근거 |
|---|---|---|
| C1 | 기본 `malloc`/`free`만 써서 N바이트 정렬 할당과 해제를 구현 | [후기] R6 |
| C2 | 조각난 버퍼 목록에서 연속 버퍼로 복사하는 함수 (오프셋, 길이, 경계 처리) | [후기] R10 |
| C3 | 연결 리스트로 추상 자료형 하나를 구현 (큐, 스택, LRU 캐시) | [후기] R1, R8 |
| C4 | 비트 조작: 비트 세기, 필드 추출과 삽입, 2의 거듭제곱 정렬, 엔디언 변환 | [후기] R3, R8 |
| C5 | 협조형 스레드 스케줄러 (준비 큐, 양보, 우선순위) | [후기] R11 |
| C6 | 워치독 타이머: 여러 작업의 마감 시간을 추적하고 넘기면 알림 | [후기] R7 |
| C7 | 생산자 하나·소비자 하나의 락 없는 원형 버퍼 | [구성] Q30 |
| C8 | 고정 크기 블록 할당기 (비트맵 또는 자유 목록) | [구성] |
| C9 | `memmove` 구현 (겹치는 영역 처리) | [구성] |
| C10 | 레지스터 쓰기 처리 함수: 읽기 전용, RW, RW1C 비트를 마스크로 구분해 반영 | [구성] Q14 |

## 5. Leadership Principles 질문 [구성]

공식 페이지에는 예시 질문이 없다. 아래는 원칙 이름(S4)에 맞춰 내가 만든 것이고, 시스템 소프트웨어 직무에서 사례를 찾기 쉬운 원칙을 골랐다. 답은 STAR 형식의 영어 8~10문장으로 쓰고 숫자를 넣는다.

| 번호 | 원칙 | 질문 |
|---|---|---|
| L1 | Dive Deep | 겉으로 보인 원인과 실제 원인이 달랐던 문제를 끝까지 추적한 일을 말하라 |
| L2 | Ownership | 내 담당 범위가 아닌 문제를 맡아 해결한 일을 말하라 |
| L3 | Insist on the Highest Standards | 일정이 급한데 품질 기준을 낮추지 않은 일을 말하라. 치른 대가는 무엇이었나 |
| L4 | Deliver Results | 장애물이 여럿 있었는데 기한 안에 결과를 낸 일을 말하라 |
| L5 | Have Backbone; Disagree and Commit | 기술 결정에 반대했던 일을 말하라. 어떻게 반대했고 결정 뒤에는 어떻게 했나 |
| L6 | Earn Trust | 내 실수로 문제가 생겼을 때 어떻게 알리고 수습했나 |
| L7 | Learn and Be Curious | 업무에 꼭 필요하지 않았지만 스스로 깊이 공부해 나중에 쓰인 것을 말하라 |
| L8 | Bias for Action | 정보가 부족한 상태에서 결정을 내려야 했던 일을 말하라 |
| L9 | Invent and Simplify | 복잡한 절차나 코드를 단순하게 바꾼 일을 말하라 |
| L10 | Customer Obsession | 사용자(내부 팀 포함)의 실제 필요가 요청과 달랐던 일을 말하라 |
| L11 | Are Right, A Lot | 내 판단이 틀렸음을 데이터로 확인하고 생각을 바꾼 일을 말하라 |

## 6. 쓰는 법

- 점심 질문은 그날 주제에 맞는 §3 질문에서 고른다.
- 금요일은 §4에서 하나, §5에서 하나를 한다.
- 답은 직접 쓴다. 쓴 답은 이 문서가 아니라 날짜별 기록이나 별도 파일에 둔다.
- 후기를 새로 찾으면 §2에 등급과 출처를 붙여 추가한다.

## 7. 한계

- §2의 후기는 원문 페이지를 읽지 않았다. Glassdoor와 Blind는 로그인을 요구하는 경우가 많고, 접근 제한을 우회하지 않았다.
- 후기는 익명이고 팀·지역·시기가 섞여 있다. LibNVMe나 Nitro 팀의 질문이라고 볼 근거는 없다.
- §3~§5는 내가 만든 질문이다. 실제 면접에 나온다는 보장이 없다. 공고 요건을 말로 설명할 수 있는지 확인하는 용도다.
- 절차(§1)는 2026-12-17에 읽은 내용이다. 실제 절차는 리크루터 안내를 따른다.
