# NPU 회사 공통 스택 레이어별 요구사항 종합 (11개사 297건)

- 작성일: 2026-12-13
- 근거: 이 폴더에 추출해 둔 11개사 공개 채용공고 297건 원문([[README]], [[furiosaai]], [[rebellions]], [[deepx]], [[mobilint]], [[hyperaccel]], [[mangoboost]], [[panmnesia]], [[xcena]], [[dnotitia]], [[openedges]], [[bos-semiconductors]])
- 목적: 회사별이 아니라 **스택 레이어별로 공통 요구사항을 묶어**, 한 번 준비하면 여러 회사 지원에 그대로 쓸 수 있는 대비 목록을 만든다.
- 관련: [[tistory-career-roadmap]], 국내외(빅테크 8개사) 36개 세부 레이어 비교는 [[stack-layers-kr-vs-bigtech]]

## 0. 읽는 법

- **"n건/m개사"**: 해당 레이어 공고 중 그 요구가 등장한 공고 수 / 회사 수. 공고 분류는 README §3의 직무 분류(K·SYS·FW·NET·RT·CMP·INFRA·AI·QA·ARCH·RTL·DV·BRD·FAE)를 레이어에 매핑했고, 키워드는 정규식으로 셌다. 그래서 숫자는 "얼마나 흔한가"를 보여 주는 지표일 뿐 정밀 통계는 아니다.
- **"원문 표현"**: JD에 실제로 쓰인 표현을 짧게 옮겼다. 전체 원문은 회사별 파일에 있다.
- **"대비"**: 그 요구를 면접·포트폴리오에서 증명하려면 무엇을 해 두면 되는지 적었다.
- 영업·마케팅·경영지원(BIZ 63건)과 테스트/생산(TP 12건)은 스택 레이어가 아니라서 이 문서에서 뺐다.

### 0.1 NPU 소프트웨어·하드웨어 스택 지도

```
 ┌───────────────────────────────────────────────────────────────────────────┐
 │ L7 서빙·플랫폼·인프라   vLLM/SGLang 서빙, K8s, 클러스터 운영, 관리 플랫폼 (19건/9개사) │
 │ L6 AI 모델·알고리즘     양자화·경량화, 모델 포팅, LLM/VLM, 정확도 검증 (14건/5개사)    │
 ├───────────────────────────────────────────────────────────────────────────┤
 │ L5 컴파일러             PyTorch→IR→스케줄링→코드생성 (TVM/MLIR/LLVM) (8건/6개사)     │
 │ L4 런타임·SDK·연산커널  graph executor, 메모리/스트림, BLAS/attention 커널 (18건/9개사)│
 │ L3 통신·인터커넥트 SW   CCL(all-reduce), RDMA/RoCE, Scale-up Ethernet (8건/3개사)    │
 ├──────────────────────── user space ↑ / kernel ↓ ─────────────────────────────┤
 │ L2 커널 드라이버·시스템SW PCIe 드라이버, DMA/IOMMU/MSI-X, SR-IOV, BSP (26건/8개사)   │
 ├──────────────────────── host ↑ / device ↓ ───────────────────────────────────┤
 │ L1 펌웨어·부트·BSP      ROM/TF-A/U-Boot, RTOS, Command Processor, PCIe EP FW (10건/6개사)│
 ├───────────────────────────────────────────────────────────────────────────┤
 │ L0 하드웨어             아키텍처(13) · RTL/IP/PD(41) · DV/밸리데이션(19) · 보드/SI-PI/랙(12)│
 └───────────────────────────────────────────────────────────────────────────┘
   횡단: QA·시스템 테스트(13건/5개사) · FAE/솔루션(21건/8개사)
```

데이터와 명령은 위에서 아래로 내려간다. PyTorch 모델이 컴파일러(L5)에서 NPU 명령 스트림으로 바뀌고, 런타임(L4)이 디바이스 메모리를 잡고 명령을 제출한다. 드라이버(L2)는 그 제출을 PCIe BAR 쓰기(doorbell)와 DMA로 바꾸고, 디바이스 안의 Command Processor 펌웨어(L1)가 명령을 해석해 연산 코어(L0)에 나눠 준다. 완료는 MSI-X 인터럽트로 거꾸로 올라온다. 칩이 여러 장이면 L3 통신 계층이 칩 사이 데이터를 옮긴다.

**사용자 관심 영역(L1~L3)이 이 스택의 "허리"다.** 위로는 런타임, 아래로는 HW와 맞물리는 계약(레지스터 맵, 큐, DMA descriptor, 인터럽트)을 정의하는 자리라서, 회사마다 표현만 다르고 요구 내용은 거의 같다. 아래 §1과 §11이 그 공통분모다.

---

## 1. 모든 레이어에 공통인 기반 역량

SW 계열 공고 116건(11개사) 기준이다. 괄호는 전체 297건 기준.

| 역량 | 빈도 (SW 116건) | 원문에서 요구하는 수준 | 왜 모든 레이어에서 요구하나 | 대비 |
|---|---|---|---|---|
| **C** | 65건/10개사 (109/10) | "Strong proficiency in C/C++ for embedded systems", "C를 포함해 Rust, Python 등 두 가지 이상의 언어" | 드라이버·펌웨어·런타임 핵심이 C. 레지스터 접근(volatile, 비트필드), 메모리 배치, ABI까지 다룬다 | 커널 모듈·SPDK 코드를 직접 읽고 고친 경험을 포인터 산술·메모리 배리어 수준으로 설명할 수 있게 |
| **C++ (Modern C++17+)** | 60건/10개사 (91/10) | "Advanced proficiency in modern C++", "대규모 C++ 코드 베이스의 설계 및 유지보수" | 런타임·컴파일러·시뮬레이터·SDK가 C++. RAII, 템플릿, move, 멀티스레드 메모리 모델 | 런타임/SDK 지원 시 C++17 수준 코드 샘플 1개 준비 (예: 비동기 큐, 메모리 풀) |
| **Python** | 58건/11개사 (106/11) | "Python 또는 Shell 스크립트로 시험·장치 제어·로그 수집을 자동화" | 모든 레이어의 테스트 자동화·로그 파싱·CI·도구 언어 | 실험 자동화 스크립트(fio/드라이버 테스트 하네스) 정리 |
| **Rust** | 17건/6개사 (21/6) | "Rust-based embedded firmware", "Rust-for-Linux", Furiosa 모델 스택·도구 전부 Rust | Furiosa(펌웨어·도구·모델 스택), Rebellions(드라이버), XCENA(분석 엔진)에서 신규 코드를 Rust로 짠다 | 우대 수준이 대부분. Rust로 작은 CLI·드라이버 도구 하나 |
| **Linux 개발 환경** | 62건/10개사 | "Linux 환경에서의 개발 경험", "strace/gdb/valgrind" | 거의 모든 공고의 기본 전제 | 이미 충분. "어떤 도구로 무엇을 잡았는지" 사례로 말하기 |
| **컴퓨터 구조** | 46건/8개사 (78/11) | "메모리 계층 구조(Cache, DRAM), DMA, MMIO 등 컴퓨터 아키텍처 기본 원리", "ISA, SIMD, and memory hierarchies" | NPU 회사는 모든 직군이 HW 특성(대역폭, 캐시, 스크래치패드)을 의식해야 한다 | 캐시 일관성, TLB, DMA와 캐시 coherence, roofline 모델을 설명할 수 있게 |
| **성능 분석·프로파일링** | 98건/11개사 (207/11) | "perf, ftrace, Sanitizer(ASan, TSan)", "roofline analysis", "Nsight/VTune/eBPF" | 가속기 회사의 모든 SW는 "HW 성능을 얼마나 끌어내나"로 평가된다 | perf/ftrace/eBPF(telemetryd)로 병목을 찾은 사례를 숫자로 |
| **동시성·동기화** | 14건/6개사 | "Mutual Exclusion, Atomicity, Memory Visibility 및 Memory Ordering", "AB-BA locking, refcount, RCU" | 드라이버(인터럽트 vs 프로세스 컨텍스트), 런타임(멀티스레드 제출), 펌웨어(RTOS SMP) 공통 | 커널 락 종류별 사용처, 메모리 배리어, lock-free ring buffer 설명 준비 |
| **CUDA/GPU 프로그래밍 모델** | 64건/9개사 | "CUDA memory management internals", "CUDA, OpenCL, ROCm 등 GPGPU Programming Model" | 모든 NPU SW 스택이 CUDA 생태계(stream/event, cudaMalloc, NCCL, GPUDirect)를 기준으로 설계·비교된다 | GPU 프로그래밍 모델을 "NPU 런타임 설계의 레퍼런스"로 설명할 수 있게 (gpgpu-sim, BaM 경험 활용) |
| **LLM·Transformer 기본** | 54건/8개사 (133/8) | "Transformer-based models, KV cache optimizations", "LLM과 KV 캐시에 대한 기본적인 이해" | 현재 모든 회사의 제품 목표가 LLM 추론. 드라이버·펌웨어 직군도 워크로드 특성을 알아야 한다 | attention, KV cache, prefill/decode, tensor parallel을 시스템 관점(메모리·통신량)으로 설명 |
| **CI/CD·Git** | 29건/8개사 | "CI 회귀 검증", "GitHub Actions, Buildkite", "HW-free emulation + CI lab" | HW가 늦게 나오므로 시뮬레이터/에뮬레이터 기반 CI가 필수 | 커널 모듈 + QEMU 기반 자동 테스트 파이프라인 예시 |
| **영어 기술 문서·커뮤니케이션** | 14건/9개사 (78/11) | "Excellent English communication skills", "한·영 문서 작성" | Furiosa·MangoBoost·Rebellions는 공고 자체가 영어이고 글로벌 팀 | 영어 설계 문서 1편 (예: 분석 노트 영문 요약) |
| **AI 코딩 도구 활용** | Furiosa·Rebellions·MangoBoost·Dnotitia | "Active use of AI tools (LLMs, coding agents)… verify their output against evidence", "AI Harness Engineering" | 2026년 공고에서 새로 등장한 요구. 결과를 근거로 검증하는 능력까지 본다 | Claude Code로 분석·주석 작업한 워크플로를 "검증 방법 포함"해서 설명 |

**경력·학위 분포 (SW 116건)**: 석사 이상 우대·필수가 31건/7개사. Rebellions는 컴파일러·런타임 커널·CCL 직무에서 석사를 필수(Key Qualifications)로 둔다. 연차는 "신입/경력 무관"(HyperAccel·XCENA·Panmnesia), "3년 이상"(DEEPX·XCENA·MangoBoost·Mobilint), "5년 이상"(Rebellions 드라이버/런타임, Mobilint), "10년 이상 리드급"(Rebellions FW/Connectivity 파트장, Furiosa BIST FW, Dnotitia SoC FW)의 세 층으로 나뉜다.

---

> 범위 메모: 범위: 서빙·인프라(19건)+AI 모델(14건) 33건과 QA(13건)+FAE(21건) 34건 공고를 대상으로 했다. 회사 수는 회사 단위로 셌으며, 같은 회사의 공고가 여럿이어도 1로 계산했다. 두 파일에는 OPENEDGES 공고가 없다. XCENA의 `DQA Validation & HW FA Engineer`와 `Junior Product Engineer`는 본문이 비어 있어 제목과 경력만 반영했다. 필수/우대 구분이 회사마다 다른 항목은 괄호 안에 표시했다.

## 2. L7 서빙·플랫폼·인프라

**대상 공고**: FuriosaAI Production Engineer(LLM Serving), Build Systems & Release Infrastructure, SRE · Rebellions LLM Serving Ecosystem Engineer · HyperAccel LLMOps Engineer · MangoBoost AI Software Engineer(LLMBoost), Cloud Platform SW Engineer, Infrastructure Engineer(DC Ops), Full-stack(Growth) · DEEPX DevOps Engineer, AI Agent Integration · XCENA 테스트 자동화 및 CI/CD · Dnotitia Infra & AI Platform Engineer, LLM Engineer(Inference & Serving 파트). IT/보안 직군은 마지막 소절에서 간단히 다룬다.

**한 줄 정의**: 자사 NPU를 vLLM·llm-d·Kubernetes 생태계에 붙여 실제 LLM 서비스로 돌리는 레이어다. 그 아래의 클러스터·CI·빌드/릴리스·데이터센터 운영까지 포함한다.

### 공통 필수 요구사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| Kubernetes·컨테이너 운영 | Kubernetes(FuriosaAI), 컨테이너·K8s 빌드·배포·디버깅(Rebellions), 온프레미스·베어메탈 멀티노드 K8s 실서비스 3년+(HyperAccel), Docker·Kubernetes·KVM(MangoBoost), Docker(DEEPX), Slurm/K8s·Docker(Dnotitia) | 6 | 이 레이어의 공통 기반이다. 배포에서 끝나지 않고 장애 대응과 디버깅까지 요구한다. |
| CI/CD·빌드·릴리스 | Git·CI, Cargo·CMake·Make·Bazel(FuriosaAI), CI/CD 파이프라인(Rebellions), Jenkins·GitHub Actions(DEEPX), Helm·GitOps(Argo CD)(HyperAccel), Docker·Git·CI/CD·테스트 자동화(Dnotitia), Jenkins·GitLab CI·GitHub Actions(XCENA) | 6 | 드라이버·런타임·서빙 컴포넌트의 버전 조합을 자동 검증해서 릴리스하는 일이 핵심이다. |
| 범용 언어 | Rust/C++/Python/Go(FuriosaAI), Python·Shell(Rebellions, FuriosaAI Build의 Bash), Go/Python/Java(MangoBoost), Python·JavaScript(DEEPX), C++/CUDA/Python/Rust(Dnotitia) | 5 | Python과 Shell은 공통이다. FuriosaAI는 Rust 비중이 높다. |
| LLM 서빙 내부 구조 | prefill/decode·batching·KV-cache·request scheduling(FuriosaAI), LLM 추론 서빙 또는 클러스터 인프라 깊은 이해(Rebellions), PD 분리 KV 캐시 전송: vLLM KV connector·NIXL·LMCache·Mooncake(HyperAccel), Production 서빙 배포·운영(Dnotitia) | 4 | TTFT, inter-token latency, 처리량이 어디서 결정되는지 설명할 수 있어야 한다. |
| Linux·네트워크 기초 | Linux·containers·networking·concurrency(FuriosaAI), Linux(Rebellions), Linux 개발 환경·L2/L3(MangoBoost), TCP/UDP·Linux(Dnotitia) | 4 | — |
| 측정 기반 원인 추적 | 텔레메트리로 tail latency 병목 분석(FuriosaAI), 변인 통제로 재현 가능하게 좁히기(Rebellions), "Speak with measurements"(MangoBoost) | 3 | 회귀를 컴포넌트·버전·하드웨어·설정 단위로 좁히는 능력이다. |
| Observability | metrics·logs·traces 시스템 구축(FuriosaAI), OpenTelemetry(MangoBoost) | 2 | — |
| 분산 시스템 신뢰성·장애 대응 | on-call·RCA·runbook(FuriosaAI), 대규모 분산 시스템 신뢰성 또는 K8s 장애 대응(MangoBoost) | 2 | — |
| 베어메탈 서버·BMC/IPMI | BMC/IPMI·RAID·전원 이중화(MangoBoost Infra), BIOS/UEFI·BMC/IPMI 설정과 물리 서버 조립·Linux 설치(Dnotitia Infra) | 2 | 데이터센터 운영형 포지션에서 필수다. |
| AI coding agent 활용 | Claude Code·Codex(Rebellions), AI coding agents(MangoBoost Full-stack) | 2 | 산출물을 직접 검증할 수 있어야 한다는 조건이 붙는다. |

### 공통 우대사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| 서빙 프레임워크 운영·upstream | llm-d·vLLM·SGLang·TensorRT-LLM(FuriosaAI), vLLM·llm-d upstream(Rebellions), vLLM·llm-d 통합과 upstream(HyperAccel), vLLM·SGLang·TensorRT-LLM 내부 수정(Dnotitia) | 4 | NPU 회사는 자사 백엔드를 vLLM/llm-d에 "통합"하는 사람을 찾는다. |
| 추론 최적화 기법 | continuous batching·prefix KV-cache reuse·speculative decoding(FuriosaAI), PD disaggregation·KV cache offloading(Rebellions), 노드 간 KV 캐시 전송·오프로딩(HyperAccel), Speculative Decoding·Prefix Caching(Dnotitia) | 4 | 분산 서빙의 성능 회귀를 분석하는 것이 공통 업무다. |
| IaC·GitOps·자동화 | Istio·IaC·GitOps(FuriosaAI), Helm·Argo CD(HyperAccel), Terraform·Ansible·GitOps(Dnotitia), PXE·Redfish·Ansible(MangoBoost) | 4 | — |
| GPU/NPU 가속기 운영 | GPU/NPU 워크로드 운영(FuriosaAI), 가속기 테스트 인프라(Rebellions), GPU 활용률·대규모 장애(MangoBoost), GPU/HPC·모델 서빙(Dnotitia) | 4 | — |
| 오픈소스 기여 | 빌드/CI upstream(FuriosaAI), Rebellions, HyperAccel, MangoBoost, Dnotitia | 5 | — |
| 요청 라우팅·오토스케일링 | routing·LB·autoscaling(FuriosaAI), llm-d inference scheduler·Gateway API Inference Extension·SGLang router·NVIDIA Dynamo(HyperAccel), API Gateway·Multi-model Routing·Rate Limiting(Dnotitia 업무) | 3 | prefix cache, 대기열, KV 사용률 가중치를 튜닝하는 일이다. |
| RDMA·고성능 네트워크 | RDMA(RoCE/InfiniBand)·SR-IOV·NCCL(HyperAccel 필수), RDMA·분산 스토리지(Rebellions), network·I/O 병목(MangoBoost) | 3 | — |
| 재현 가능한 벤치마크 | 부하 테스트·capacity 계획(FuriosaAI), 재현·비교 가능한 벤치마크(Rebellions), MLPerf(MangoBoost) | 3 | — |
| 멀티노드 모델 배포 | LeaderWorkerSet·Ray·텐서/파이프라인 병렬(HyperAccel), multi-node GPU training·inference(MangoBoost) | 2 | — |
| CI 고도화 | self-hosted runner(Rebellions), GitHub Actions 캐싱·matrix(FuriosaAI) | 2 | — |
| 퍼블릭 클라우드 | AWS/GCP(Dnotitia), GCP·AWS(MangoBoost) | 2 | — |
| ISMS-P·ISO 27001 | MangoBoost Infra, Dnotitia Infra | 2 | — |

### IT·보안 직군(간략)
Rebellions Security Platform, DEEPX 정보보안·포렌식, DEEPX IT Administrator, Mobilint Product Cybersecurity, XCENA IT 운영·정보보안, Dnotitia Information Security Manager와 Penetration Test, BOS 정보보호 엔지니어가 여기에 해당한다. 공통 요구는 다음과 같다.
- ISO 27001·ISMS-P·TISAX·SOC 2 등 인증 대응(4개사: Rebellions·DEEPX·Dnotitia·BOS)
- SIEM·EDR·DLP 운영(5개사)
- IAM·SSO·MFA·ZTNA(4개사)
- 생성형 AI 도구 사용 통제(DEEPX·Dnotitia·BOS)

Mobilint만 칩 제품 보안(IEC 62443, ISO/SAE 21434, Secure Boot, RoT)을 다룬다.

### 경력 분포
- 2~5년: Dnotitia Infra(2년 이상 5년 미만)
- 3년+: FuriosaAI Production Eng·Build, MangoBoost Infra·Full-stack, DEEPX DevOps(3~20), XCENA CI/CD
- 5년+: MangoBoost AI SW(석사는 2년으로 인정), DEEPX AI Agent Integration
- 6년+: HyperAccel LLMOps(6~12년, 그중 K8s 실운영 3년+)
- 미표기: FuriosaAI SRE, Rebellions, MangoBoost Cloud Platform
- 보안 직군은 대부분 5년+(BOS 5~11년, Mobilint는 3년+)

### 회사별 특이 요구
- **FuriosaAI**: RNGD 서빙 SLI/SLO·error budget, Istio, Rust. Build 포지션은 PyPI wheel·manylinux·PyO3/pybind11·APT/RPM·Docker 서명과 다중 패키지 릴리스를 맡는다.
- **Rebellions**: 컴포넌트 버전 조합 CI, flaky test 관리. 반복 작업은 AI agent에 맡기고 사람은 검증 설계에 집중하는 방식으로 일한다.
- **HyperAccel**: LPU용 vLLM KV connector 개발, Multus·SR-IOV Network Operator·RDMA device plugin, Device Plugin·DRA·CDI 오퍼레이터, GitHub 영어 커뮤니케이션 필수.
- **MangoBoost**: DPU 기반 GPUaaS/LLMaaS CSP, 멀티테넌시 격리·과금(billing), AMD·NVIDIA 양쪽 벤치마크, 15kW+ 랙·DLC 수랭.
- **DEEPX**: Model Zoo 관리 시스템, Django/React 웹 대시보드, MySQL.
- **Dnotitia**: OpenStack·Proxmox·DGX, FortiGate, CKA·CCNA 자격증.

### 하위 레이어와 맞닿는 요구
- FuriosaAI Production Eng: GPU/NPU 워크로드 문제를 "drivers, runtime, orchestration, applications" 전반에서 진단(우대). NPU utilization 메트릭.
- FuriosaAI Build: GPU·가속기용 소프트웨어 릴리스와 하드웨어 의존 build/test 파이프라인, native extension, Ubuntu·CentOS/RHEL 멀티 배포판, OS·플랫폼별 빌드 이슈를 upstream에 수정.
- HyperAccel: RDMA(RoCE)·SR-IOV 구성, NIXL/RDMA KV 캐시 전송, 가속기 장치 플러그인·오퍼레이터·헬스체크, Device Plugin/DRA/CDI, 베어메탈 구축, 리눅스 시스템·네트워크.
- Rebellions: NPU 다중 노드 클러스터 CI. 회귀를 "하드웨어·설정" 단위까지 좁히는 진단 체계, 클러스터 인프라(네트워크, 스토리지, 가상화).
- MangoBoost: KVM 가상화 레이어(GPUaaS), GPU/DPU 클러스터 리소스 격리, network·I/O 병목, BMC/IPMI·RAID·PXE·Redfish, 드라이브·RAM·PSU·메인보드 교체.
- Dnotitia: BIOS/UEFI·BMC/IPMI, 서버 사양·부품 호환성 검토, Block/File/Object Storage. PenTest 포지션은 어플라이언스 펌웨어·업데이트 경로 점검, 리버스 엔지니어링, 컨테이너 탈출 경로 점검을 다룬다.
- Mobilint 제품 보안: Secure Boot, Root of Trust, 디버그·메모리 접근 보호, TrustZone.

**관심 영역과의 거리**: 중간이다. 서빙 레이어 자체는 K8s·vLLM 운영 직무라서 거리가 있지만, HyperAccel LLMOps(RDMA·SR-IOV Network Operator·Device Plugin/DRA)와 FuriosaAI Production Engineer("drivers, runtime, orchestration" 전반 진단)는 드라이버 지식을 직접 요구한다. 가속기 디바이스 플러그인이 커널 드라이버의 /dev 노드·sysfs를 어떻게 노출하는지 정도는 알아 두면 좋다.

---

## 3. L6 AI 모델·알고리즘

**대상 공고**: FuriosaAI AI Research Engineer(+Intern), ML Engineer(Agentic AI), Agent System Developer · DEEPX DNN Model Optimization Engineer(신입/경력), Generative AI Engineer, Application Technology Development(신입/경력) · Mobilint Deep Learning Research Engineer, Applied AI Engineer(Senior) · Dnotitia LLM Engineer

**한 줄 정의**: 자사 NPU에서 돌릴 모델을 연구·경량화·포팅하는 레이어다. 양자화·컴파일 과정의 정확도 저하를 잡고, 자체 LLM post-training까지 맡는다.

### 공통 필수 요구사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| DL 프레임워크 기반 학습·실험 | PyTorch, TensorFlow, JAX | 3 (FuriosaAI, DEEPX, Mobilint) | 데이터 준비 → 설계 → 학습 → 평가의 전 과정을 직접 돌려 본 경험을 본다(Mobilint). 연구 결과를 코드로 옮기는 기본기다. |
| 모델 경량화·양자화 | quantization·pruning·KD 중 1개 이상(DEEPX), Quantization·Pruning 연구와 양자화·컴파일 오류·정확도 저하 추적(Mobilint), FP8/INT4·AWQ/GPTQ(Dnotitia 업무) | 3 (DEEPX, Mobilint, Dnotitia) | NPU는 저정밀 연산이 전제이므로 회사별 핵심 업무다. 기법을 적용하는 데서 끝나지 않고, 정확도가 왜 떨어졌는지 원인을 좁혀야 한다. |
| LLM/추론 프레임워크 실사용 | PyTorch Native·vLLM·PyTorch Export·Llama.cpp·ExecuTorch(DEEPX), vLLM·llama.cpp·ONNX Runtime·TensorRT·GStreamer(Mobilint), vLLM/SGLang/TensorRT-LLM(Dnotitia) | 3 (DEEPX, Mobilint, Dnotitia) | 오픈소스 추론 스택을 자사 NPU로 "포팅·연동"하는 것이 업무다. 사용하는 수준을 넘어 백엔드 연결 지점을 이해해야 한다. |
| Python + C/C++ | Python, C/C++(DEEPX·Mobilint), C++/CUDA/Python/Rust(Dnotitia), Python/Go/C++(FuriosaAI Agent System) | 4 (FuriosaAI, DEEPX, Mobilint, Dnotitia) | 모델 코드는 Python으로, 프레임워크·컴파일러 연동은 C/C++로 작성한다(DEEPX GenAI의 표현). |
| 최신 모델 구조 이해 | LLM·VLM·VLA, object detection, diffusion(DEEPX), Transformer 추론 구조·실시간 비전 파이프라인(Mobilint) | 2 (DEEPX, Mobilint) | 연산 구조를 알아야 NPU에서 병목이 될 연산을 미리 짚을 수 있다. |
| 컴파일러·런타임 연계 이해 | LLVM, MLIR(DEEPX), 컴파일러·런타임 코드를 읽어 원인 좁히기(Mobilint) | 2 (DEEPX, Mobilint) | 모델이 하드웨어 명령으로 바뀌는 경로를 알아야 포팅 실패를 디버깅할 수 있다. |
| LLM post-training | SFT·RL·preference optimization(FuriosaAI 우대·연구 축), SFT/RLHF/RLVR 필수, DPO·GRPO·TRL/NeMo/DeepSpeed(Dnotitia) | 2 (FuriosaAI, Dnotitia) | 두 회사 모두 자체 LLM을 만든다. FuriosaAI는 RL rollout 추론을 자사 NPU로 돌리는 비동기 RL pipeline을 목표로 한다. |
| 석사 이상 | 석사 또는 이에 준하는 경험(FuriosaAI Research, Dnotitia) | 2 (FuriosaAI, Dnotitia) | 연구형 포지션은 학위나 그에 준하는 연구 실적을 요구한다. |

### 공통 우대사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| Top-tier 논문 | ML/CV/NLP Top-Tier(FuriosaAI), NeurIPS·CVPR·AAAI·EMNLP(DEEPX), 경량화 논문 실적(Mobilint), 주요 학회(Dnotitia) | 4 (전원) | 연구 역량을 판단하는 기준이다. |
| 오픈소스 기여 | AI 오픈소스(FuriosaAI·DEEPX), Hugging Face Hub 모델 배포(Mobilint), Inference Framework upstream(Dnotitia) | 4 (전원) | 포팅 결과를 Model Zoo나 오픈소스로 공개하는 업무와 맞닿아 있다. |
| GPU 커널·CUDA | CUDA·Triton 커널 최적화, CUDA·cuDNN(DEEPX), CUDA Driver·Runtime·cuDNN·NCCL(Mobilint), C++/CUDA GPU Kernel(Dnotitia) | 3 (DEEPX, Mobilint, Dnotitia) | GPU 기준 성능을 알아야 NPU와 비교하고 최적화할 수 있다. |
| 엣지/온디바이스 배포 | edge devices or NPUs(DEEPX), 온디바이스·엣지(Mobilint), NPU·모바일·임베디드(Dnotitia) | 3 | 엣지 NPU 회사(DEEPX, Mobilint)에서는 사실상 핵심 역량이다. |
| 추론 최적화 기법 | inference optimization(FuriosaAI), LLM 서빙·컴파일러 최적화(Mobilint), Speculative Decoding·PD Disaggregation·Prefix Caching(Dnotitia) | 3 | 모델 레이어와 서빙 레이어가 겹치는 영역이다. |
| 석·박사 | 석/박사(FuriosaAI), Master's/Ph.D.(DEEPX), 박사(Dnotitia) | 3 | — |
| PoC·데모·고객 대응 | PoC·데모(DEEPX), 고객 PoC 정량 평가(Mobilint), B2B PoC부터 상용화까지(Dnotitia) | 3 | 모델 엔지니어도 고객 PoC에 투입된다. |
| 영어 | 해외 기관 소통(FuriosaAI), 영어(Mobilint), 영문 기술 문서·해외 고객(Dnotitia) | 3 | — |
| 분산 학습 | distributed training(FuriosaAI 우대), H200/B200 16장 이상 멀티노드 분산 학습과 Slurm/K8s(Dnotitia 필수) | 2 | — |
| Agentic AI | tool use·planning·multi-agent, LangGraph·AutoGen·Google ADK(FuriosaAI), Tool Use·Multi-step Reasoning(Dnotitia 업무) | 2 | — |
| GStreamer·미디어 파이프라인 | GStreamer(DEEPX 우대, Mobilint 필수) | 2 | 비전 데모의 end-to-end 파이프라인을 구성할 때 쓴다. |
| 로봇·자율주행 응용 | 자율주행·로보틱스·스마트시티(DEEPX), VLA·World Model·로봇 시뮬레이터(Mobilint) | 2 | Physical AI 방향을 반영한다. |

### 경력 분포
- 신입/무관: DEEPX DNN Opt(신입/경력), GenAI, App Tech(신입), FuriosaAI Intern
- 2~3년 이상: FuriosaAI AI Research(2년+), DEEPX App Tech(3년+)
- 5년 이상: Mobilint Applied AI(Senior), DL Research
- 미표기: FuriosaAI ML Engineer·Agent System, Dnotitia LLM Engineer(석사 이상 또는 준하는 실무)

### 회사별 특이 요구
- **FuriosaAI**: Coding·tool-use agentic LLM 자체 개발, LLM-as-a-judge 평가 시스템, NPU 기반 비동기 RL pipeline. "NPU 경험보다 연구 역량"을 명시했다. 해외 출장에 결격 사유가 없어야 한다.
- **DEEPX**: 엣지 생성형 AI(LLM·VLM·VLA) 프로파일링, LLVM/MLIR 기반 아키텍처 최적화, OpenVINO·AIMET, DXNN SDK(DX-STREAM, DX-APP, DX-ModelZoo).
- **Mobilint**: ARIES·REGULUS 칩 기반 데모와 장시간 안정 구동 검증, Compiler·Quantizer·Runtime 엔지니어와 협업, GPU·경쟁 디바이스 대비 비교, React/TypeScript 성능 시각화, AI 코딩 도구 산출물 검증.
- **Dnotitia**: RL(PPO/GRPO), Hallucination 저감, Synthetic Dataset 파이프라인. 같은 공고에 서빙(API Gateway, Rate Limiting)까지 포함돼 있다.

### 하위 레이어(드라이버/펌웨어/PCIe/Linux)와 맞닿는 요구
- DEEPX GenAI: "NPU 또는 AI 가속기 하드웨어 특성에 대한 기본 이해"와 "DEEPX 하드웨어에서의 system-level 최적화"
- Mobilint Applied AI: Linux·Git 환경에서 빌드·디버깅·프로파일링, CUDA Driver·Runtime 최적화, GPU·NPU 서버 하드웨어·인프라 운영, ARM·Windows 빌드
- DEEPX DNN Opt: CPU·GPU·FPGA 등 다양한 하드웨어 배포
- Dnotitia: 멀티노드 GPU(H200/B200) 클러스터
- 정리: 이 레이어는 커널/PCIe를 직접 요구하지 않는다. 다만 런타임·컴파일러 코드를 읽고 하드웨어 특성을 이해하라는 요구가 접점이다.

**관심 영역과의 거리**: 멀다. 연구·양자화 직무라서 대비 대상이 아니다. 다만 "양자화(INT8/FP8)가 메모리 대역폭·KV cache 크기를 얼마나 줄이는가"는 런타임·드라이버 면접에서도 나오는 상식이다.

---

## 4. L5 컴파일러

**한 줄 정의**: PyTorch/ONNX 모델을 받아 NPU가 실행할 명령 스트림·바이너리로 바꾼다. 그래프 최적화, 타일링, 스크래치패드 메모리 배치, 스케줄링, 코드 생성까지.

**해당 공고 (8건/6개사)**: Furiosa Compiler Front-end·Middle-end·AX, Rebellions NPU SW Compiler, DEEPX NPU (DL) Compiler, HyperAccel Compiler(Legato), Mobilint NPU Compiler, XCENA Compiler(LLVM/RISC-V). L4의 Furiosa Kernel Programming Model, Dnotitia SDK(컴파일러 트랙)도 같은 역량을 요구한다.

### 공통 필수

| 요구사항 | 원문 표현 | 요구 회사 | 설명·대비 |
|---|---|---|---|
| 컴파일러 파이프라인 전반 | "transformation passes, high/mid/low-level optimization and scheduling techniques, scratchpad and buffer memory allocation, and backend code generation", "Parsing부터 IR 최적화, Code Generation에 이르는 컴파일러 파이프라인 전반" | Rebellions, DEEPX, XCENA, HyperAccel, Furiosa, Mobilint (6) | 프론트엔드(그래프 수집) → 미들엔드(IR 변환·융합·스케줄링) → 백엔드(명령 선택·레지스터/버퍼 할당) 각 단계에서 무엇을 하는지 설명할 수 있어야 한다 |
| 스크래치패드/SRAM 메모리 최적화 | "Experience in SRAM/shared/scratchpad memory optimization", "tiling, memory optimization, operation fusion" | DEEPX, Rebellions, Furiosa(Middle-end) | NPU는 캐시 대신 소프트웨어가 관리하는 온칩 SRAM을 쓴다. 타일 크기 결정, double buffering, DMA와 연산 겹치기가 핵심. GPU shared memory 타일링과 같은 문제 |
| C++ + Python | "Proficiency in C++ and Python", "Python and at least one systems programming language such as Rust or C++" | 6개사 전부 | 컴파일러 본체는 C++/Rust, 프론트엔드·테스트는 Python |
| DL 프레임워크 모델 표현 | "Understanding of deep learning frameworks such as PyTorch, TensorFlow, and ONNX — and their model representations" | Furiosa, DEEPX, HyperAccel | FX Graph, torch.export, ONNX 그래프 구조를 알아야 프론트엔드를 짠다 |
| 컴퓨터 구조·OS 기초 | "Solid understanding of compiler fundamentals, OS, and computer architecture" | DEEPX, HyperAccel, XCENA | 스케줄링·메모리 할당 결정이 HW 모델에서 나온다 |

### 공통 우대

- **TVM/XLA/Glow** (4개사: DEEPX, Mobilint, HyperAccel, Furiosa), **MLIR/LLVM** (Furiosa, HyperAccel, XCENA, Rebellions 런타임) — 오픈소스 DL 컴파일러 하나를 내부 구조 수준으로 아는 것이 사실상 표준 우대 조건이다.
- **torch.compile/TorchDynamo/FX** (Furiosa Front-end, Rebellions Runtime) — PyTorch 2.x 컴파일 경로에 NPU 백엔드를 붙이는 것이 업계 흐름이다.
- **Triton/커널 DSL 설계** (Furiosa, HyperAccel, Dnotitia) — 사용자에게 노출하는 커널 언어(Furiosa Virtual ISA·TCL, HyperAccel Legato)를 설계한다.
- **CUDA/OpenCL, SIMD(NEON/AVX)** (DEEPX, Rebellions, XCENA)
- **수학적 최적화(ILP, SMT, DP)로 스케줄링·자원 할당** (Furiosa Middle-end)
- **LLM 추론 메모리 관리** (Rebellions: "advanced memory management and high-throughput generation techniques")
- **석·박사(PL/컴파일러/아키텍처)** — Rebellions는 석사 필수, Furiosa·XCENA는 우대

### 경력 분포
신입/무관(HyperAccel) · 2년+(Mobilint) · 3년+(DEEPX, XCENA, Furiosa AX) · 연차 미기재 대신 석사 필수(Rebellions).

### 회사별 특이 요구
- Furiosa Middle-end: race detector, alias 분석 등 **컴파일러 정합성 검증** + HW 차세대 설계 평가(co-design).
- XCENA: 대상이 NPU가 아니라 **RISC-V many-core + Custom Extension**. LLVM 백엔드(Instruction Selection, RA)와 Clang LibTooling 경험을 필수로 요구한다.
- HyperAccel: 자체 언어 Legato의 언어 기능 설계까지 맡는다.
- Furiosa AX Engineer: 컴파일러 팀 안의 "AI 코딩 도구 도입 담당"이라는 새로운 직무.

**관심 영역과의 거리**: 멀다. 다만 런타임·드라이버 직무 면접에서 "컴파일러가 만든 명령 스트림이 어떤 형태로 드라이버에 내려오는가"는 반드시 묻는다. TVM의 relay→TIR→codegen 흐름 정도는 개념으로 알아 두면 충분하다.

---

## 5. L4 런타임·SDK·연산 커널

**한 줄 정의**: 컴파일된 모델을 실제 디바이스에서 돌리는 user-space 계층이다. 디바이스 메모리 할당, 명령 제출과 동기화(stream/event), 멀티 디바이스 스케줄링, PyTorch/vLLM 연동, BLAS·attention 같은 연산 커널 라이브러리를 맡는다.

**해당 공고 (18건/9개사)**: Rebellions Runtime·SDK·Kernel, Furiosa Kernel Programming·Kernel Programming Model, DEEPX NPU Runtime, HyperAccel Runtime·Simulator·Sr. Compute Library, Mobilint NPU SDK·DevEx, XCENA Device Runtime & SDK(L2 분류)·KV Cache Infra·Vector Search·Data Analytics, Dnotitia SDK·Vector Library, OPENEDGES NoC SW, MangoBoost Design Automation.

### 공통 필수

| 요구사항 | 원문 표현 | 요구 회사 | 설명·대비 |
|---|---|---|---|
| C/C++ 시스템 프로그래밍 | "고성능·저지연 시스템 소프트웨어 설계 및 구현 능력", "C++ 기반의 시스템 프로그래밍 역량", "Strong proficiency in C++ and Python" | 8개사 | 런타임은 C++ 코어 + Python 바인딩(pybind11) 구조가 표준 |
| 컴퓨터 구조 + Linux 메모리 | "메모리 계층 구조(Cache, DRAM), DMA, MMIO", "Physical/Virtual Memory 관리, Memory Footprint 최적화" (HyperAccel) | HyperAccel, Rebellions, Furiosa, Dnotitia, XCENA (6) | 런타임은 pinned/host 메모리, 디바이스 메모리, 가상 주소 통합(UVM 유사)을 다룬다. 드라이버의 DMA 매핑과 바로 맞닿는 부분 |
| 동시성·병렬 프로그래밍 | "Multi-threading 환경에서의 동기화… Memory Ordering", "병렬 프로그래밍에 대한 이해도가 높은 분" | HyperAccel, Mobilint, Rebellions, DEEPX (5) | 비동기 제출 큐, 완료 콜백 스레드, 멀티 디바이스 스케줄러 |
| LLM 추론 구조 | "Transformer-based models… KV cache optimizations, memory-efficient execution", "LLM과 KV 캐시에 대한 기본적인 이해" | Rebellions, XCENA, HyperAccel, Dnotitia (7) | prefill/decode, paged attention, continuous batching이 런타임의 메모리·스케줄링 요구를 결정한다 |
| 자료구조·알고리즘·OS | "자료구조, 알고리즘, 운영체제에 대한 탄탄한 이해" | Dnotitia(2건), Mobilint, HyperAccel | 코딩 테스트가 있는 회사(DEEPX, Dnotitia 신입)는 여기서 거른다 |

### 공통 우대

- **vLLM/SGLang/TensorRT-LLM 내부 구조** (7건/5개사) — NPU 회사들은 vLLM 플러그인(백엔드)을 만들어 서빙한다. Rebellions Runtime·SDK, XCENA KV Cache, HyperAccel Compute Library, Dnotitia SDK.
- **PyTorch 내부(ATen op, torch.library, torch.compile)** (Rebellions, HyperAccel, Furiosa)
- **CUDA 런타임 API·GPU 메모리 최적화** (XCENA, Rebellions, DEEPX, Dnotitia) — "Practical experience with AI accelerator runtimes and driver APIs (e.g., GPUs)"
- **Triton/TVMScript/Pallas 커널 DSL, GPU 커널 최적화(타일링, 벡터화)** (HyperAccel, Furiosa, Rebellions)
- **SIMD(ARM NEON/SVE, RISC-V V, AVX)** (DEEPX, Rebellions)
- **멀티 디바이스 스케줄링·Fault Recovery, HAL 설계** (HyperAccel)
- **Sanitizer(ASan/TSan), perf, ftrace** (HyperAccel)
- **CXL·RDMA 고성능 메모리/네트워크** (XCENA)
- **오픈소스 기여** (Rebellions SDK, XCENA, Dnotitia)

### 경력 분포
신입/무관(HyperAccel 3건, XCENA KV Cache, Dnotitia) · 2~3년+(DEEPX, Mobilint, XCENA, OPENEDGES) · 5년+(Rebellions Runtime·SDK, Mobilint DevEx) · 8년+(HyperAccel Sr. Compute Library).

### 회사별 특이 요구
- **HyperAccel Runtime**은 자격요건을 ①C/C++ 시스템 프로그래밍 ②컴퓨터 구조·Linux ③동시성 세 축으로 정리했다. NPU 런타임 직무의 공통 요구를 가장 깔끔하게 보여 주는 공고다.
- **HyperAccel Simulator**: 칩 동작을 C++로 사이클 단위 모델링하고 전력 모델까지 만든다. gpgpu-sim 같은 아키텍처 시뮬레이터 경험이 직접 우대된다.
- **Furiosa Kernel Programming**: Rust 모델 스택(furiosa-opt-models), Virtual ISA/TCL로 TCP 아키텍처 커널 작성, roofline 분석.
- **XCENA/Dnotitia**는 "런타임"이 NPU 런타임이 아니라 **CXL 메모리 기반 KV 캐시·벡터 검색·데이터 분석 엔진**이다. 회사 제품(CXL 연산 메모리, VDPU)에 맞춘 응용 런타임.
- **Rebellions SDK**: CI/CD(GitHub Actions, Buildkite, Airflow), Kubernetes, 문서화 파이프라인까지 맡는 SDK 엔지니어링.

**관심 영역과의 거리**: 가깝다. 런타임은 드라이버 바로 위라서 "user-space 드라이버 API ↔ 커널 드라이버" 경계를 아는 사람을 원한다(Rebellions "Familiarity with system software components, including compilers, runtimes, drivers, and firmware"). BaM/GIDS(GPU가 직접 NVMe를 구동), mini-vllm·mflashkv(KV cache) 스터디가 그대로 이 레이어의 우대 경험이 된다.

---

## 6. L3 통신·인터커넥트 SW

**한 줄 정의**: 칩·카드·노드 사이의 데이터 이동을 맡는다. CCL(Collective Communication Library: all-reduce 등), RDMA(RoCEv2) 드라이버와 라이브러리, PCIe P2P, Scale-up Ethernet 패브릭, 랙 단위 인터커넥트가 여기에 속한다.

**해당 공고 (8건/3개사)**: Rebellions CCL Engineer·Connectivity Part Lead, Furiosa Scale-Up Ethernet ×2·Rack Interconnect ×2(물리 케이블링, L0d 성격), MangoBoost RDMA and AI Networking·AI Network OS(SONiC). L2의 Rebellions Scalable Solution, HyperAccel System SW(통신 런타임)도 같은 역량을 요구한다.

### 공통 필수

| 요구사항 | 원문 표현 | 요구 회사 | 설명·대비 |
|---|---|---|---|
| RDMA (RoCEv2/IB) | "RDMA(RoCEv2 또는 InfiniBand)… verbs API, QP/CQ/MR 동작, 흐름 제어(PFC, DCQCN/ECN)에 대한 구현 수준 이해", "3+ years… developing or validating RDMA systems" | Rebellions, MangoBoost, Furiosa (3사 전부) | verbs(post_send/post_recv), QP 상태 전이, MR 등록이 IOMMU·pinning과 어떻게 엮이는지. NVMe SQ/CQ 구조와 매우 닮아서 사용자에게 유리하다 |
| Collective 알고리즘 | "Solid understanding of collective communication algorithms (e.g., All-Reduce, All-Gather, Reduce-Scatter)", "ring/tree 알고리즘, 프로토콜 선택, multi-rail" | Rebellions(2), Furiosa, (HyperAccel·MangoBoost 우대) | ring all-reduce의 대역폭 비용 2(n-1)/n, tree 지연, tensor parallel에서 어떤 collective가 쓰이는지 |
| Linux 시스템·커널 경계 디버깅 | "debug and analyze performance across user space, kernel, and hardware interactions", "Linux 커널 드라이버(netdev, RDMA 드라이버, DMA) 또는 고성능 유저스페이스 데이터 경로" | MangoBoost, Rebellions, Furiosa | kernel bypass 데이터 경로(SPDK/DPDK와 같은 구조)와 커널 드라이버 제어 경로를 구분해 설명 |
| PCIe 시스템 레벨 | "P2P, ACS/ATS/IOMMU, PCIe 스위치, AER·TLP 분석, SR-IOV" | Rebellions Connectivity, (Furiosa PCIe 드라이버 우대) | P2P가 ACS 때문에 루트 포트로 우회되는 이유, ATS로 IOMMU 변환을 디바이스가 캐시하는 구조 |
| 근거 기반 원인 분리 | "로그·카운터·패킷 같은 근거로 가설을 세우고, 재현 실험으로 원인을 좁혀", "isolate them to the hardware, driver, or workload layer" | Furiosa, MangoBoost | 장애를 HW/FW/드라이버/패브릭 중 어디인지 좁히는 방법론 자체를 본다 |
| Python/Shell 자동화 | "automate test execution, device control, and log collection" | Furiosa, MangoBoost | 멀티 노드 클러스터 검증 자동화 |

### 공통 우대

- **NCCL/RCCL/MPI 내부 구조 또는 기여** (Rebellions 2건, MangoBoost, HyperAccel)
- **NIXL/UCX/Mooncake: KV cache 전송과 Prefill/Decode 분리 서빙** (Rebellions, MangoBoost) — 2026년 공고의 새 키워드다. disaggregated inference에서 prefill 노드가 만든 KV cache를 decode 노드로 RDMA 전송한다.
- **GPUDirect RDMA/Storage, P2PDMA, dma-buf** (Rebellions) — "NVMe에서 NPU로의 직접 데이터 경로(P2PDMA, dma-buf)"
- **device-initiated networking (GPUDirect Async, NVSHMEM/IBGDA)** (Rebellions)
- **NIC 드라이버 내부(mlx5, bnxt_re), NIC 펌웨어 bring-up** (Rebellions)
- **Lossless Ethernet 튜닝(PFC, ECN, 버퍼/큐), Broadcom Tomahawk, SONiC/SAI** (Furiosa, MangoBoost)
- **NVMe-oF, SPDK** (MangoBoost RDMA)
- **QEMU 디바이스 모델, ZeBu 에뮬레이션 기반 pre-silicon 검증** (Rebellions)
- **OpenBMC/Redfish/PLDM/MCTP, 랙 매니저** (Furiosa)
- **Scale-up 표준: UALink, UEC(LLR, CBFC), OCP ESUN** (Furiosa)

### 경력 분포
3년+(MangoBoost RDMA) · 5년+석사(Rebellions CCL) · 10년+리드(Rebellions Connectivity) · 미기재(Furiosa, MangoBoost SONiC "junior to senior").

### 회사별 특이 요구
- **Rebellions Connectivity Part Lead**는 L2·L3를 한 공고로 묶은 공고다. RDMA + CCL + PCIe P2P + NVMe P2PDMA + SR-IOV VF P2P + QEMU 디바이스 모델 + Linux upstream. 사용자 관심 영역과 겹치는 범위가 가장 넓다(단 10년+ 리드급).
- **Furiosa Scale-Up Ethernet**: SoC 안 Ethernet 컨트롤러 IP 검증(AXI·DMA·인터럽트)부터 랙 매니저까지. "AI 에이전트가 랩 장비를 함께 쓰는 기반"(장비 예약·락·원격 제어 API)을 만드는 독특한 요구가 있다.
- **MangoBoost**: 자사 RoCEv2 NIC(DPU)의 커널 드라이버·유저 라이브러리. NVMe-oF·SPDK 우대가 붙어 스토리지 경험이 직접 쓰인다.

**관심 영역과의 거리**: 중간~가깝다. RDMA는 "NVMe 큐 모델 + 네트워크"라서 NVMe/SPDK 경험이 개념적으로 바로 옮겨 간다. 갭은 verbs API 실습과 collective 알고리즘이다.

---

## 7. L2 커널 드라이버·시스템 SW ★ 핵심 관심 레이어

**한 줄 정의**: 호스트 OS(Linux) 안에서 NPU 카드를 PCIe 디바이스로 다루는 계층이다. 프로브·BAR 매핑, DMA·IOMMU, MSI-X 인터럽트, 명령 제출/완료 큐, 디바이스 메모리 관리, 가상화(SR-IOV/VFIO), 관리 인터페이스를 맡는다. 엣지 NPU 회사에서는 SoC 위 Linux BSP(디바이스 트리, U-Boot, 플랫폼 드라이버)도 이 레이어다.

**해당 공고 (26건/8개사)**:
- 데이터센터 PCIe 카드형: Furiosa PCIe Device Driver·NPU Management Interface, Rebellions Linux Device Driver·NPU Kernel Driver·System SW Architect·Scalable Solution·Server Solution Tools, HyperAccel Device Driver·System SW, MangoBoost Platform Device Driver·Full-Stack Platform SW, XCENA Device Runtime & SDK·CXL Security·Perf & Dev Tools·SW 신입, Panmnesia System SW(경력·신입)
- 엣지 SoC형: DEEPX SoC Platform SW·PCIe Engineer·Linux BSP·System SW·Linux ISP·Android Framework·SW 신입, Mobilint ARM Architecture·Android System

### 7.1 공통 필수

| 요구사항 | 원문 표현 | 빈도·회사 | 설명 | 대비 |
|---|---|---|---|---|
| **Linux 커널 디바이스 드라이버 개발** | "Linux 디바이스 드라이버 개발 경험이 있고 PCIe, DMA와 인터럽트 동작을 다룰 수 있는 분", "kernel mm/concurrency/MMIO/interrupt/DMA" | 13건/8개사 (device driver 12/8) | probe/remove, file_operations/ioctl(UAPI), 모듈 생명주기, sysfs/debugfs. 가속기 드라이버는 대부분 char device + ioctl 또는 DRM/accel 서브시스템 | NVMe 드라이버(pci.c) 분석을 "가속기 드라이버 설계의 레퍼런스"로 재구성해 설명. 작은 PCIe 가상 디바이스(QEMU edu 또는 자체 모델) 드라이버를 처음부터 작성 |
| **PCIe 디바이스 모델** | "BAR/MMIO, command submission/completion, MSI-X, DMA engine" (HyperAccel), "DMA/IOMMU/interrupt/BAR" (Furiosa) | PCIe 15건/6개사 | config space, BAR, capability(MSI-X, PCIe cap, AER, SR-IOV), 링크 트레이닝, TLP 종류(MRd/MWr/Cpl) | MSI-X→LAPIC 실측, NVMe PRP 분석이 이미 있다. 설명 자료로 정리 |
| **DMA·IOMMU·메모리 관리** | "IOMMU/SMMU, dma-mapping/dma-buf/SG", "zero-copy", "NUMA/hugepage/pinned", "device memory mgmt, H2D/D2H/D2D" | memory mgmt 10/7, DMA 8/6, IOMMU 4/3 | dma_map_sg, coherent vs streaming DMA, IOMMU 도메인, pin_user_pages로 user buffer zero-copy, dma-buf로 디바이스 간 버퍼 공유 | 블록 레이어 bio→sg→PRP 경로를 DMA API 관점에서 정리, dma-buf/P2PDMA 커널 코드 읽기 |
| **인터럽트·완료 처리** | "MSI/MSI-X", "interrupt/MSI-X" | 8건/6개사 | MSI-X 벡터 할당, affinity, threaded IRQ, polling vs interrupt, 완료 큐 처리 | NVMe 큐별 MSI-X와 blk-mq hctx 매핑 분석이 그대로 답이 된다 |
| **커널 동시성·디버깅** | "locking AB-BA, refcount, RCU, workqueues/kthreads, deadlock/UAF debug; KASAN/coredump" (Rebellions), "gdb/ftrace/perf" (Furiosa) | concurrency 6/4, debug tools 6/5 | spinlock vs mutex 사용 컨텍스트, kref, RCU, lockdep, KASAN/KCSAN, 커널 크래시 덤프 분석 | drgn 라이브 디버깅 경험 + lockdep/KASAN 켠 커널로 일부러 버그를 만들어 잡는 실습 |
| **C (커널) + C++/Python** | "C/C++/Rust", "C/C++ + Python/Bash" | C 22/8, C++ 18/8 | 커널은 C, 사용자 도구·테스트는 C++/Python | — |
| **ARM 플랫폼·BSP** (엣지형) | "U-Boot, device tree, kernel/rootfs; C/Assembly; Yocto/Buildroot" (DEEPX), "U-Boot/BSP/device tree; DVFS" (Mobilint) | ARM 11/6, BSP/DT 8/5 | 엣지 NPU(DEEPX·Mobilint)와 카드 내부 SoC(HyperAccel·MangoBoost)는 ARM Linux 플랫폼 드라이버가 필수 | 갭. QEMU virt 보드로 U-Boot→커널→디바이스 트리 부팅 실습 |

### 7.2 공통 우대 (회사 수 순)

- **SR-IOV/VFIO/가상화(KVM)** — Rebellions(Linux DD, Architect), HyperAccel("VFIO/IOMMU/virtualization"), MangoBoost(VFIO), DEEPX PCIe(SR-IOV), Dnotitia Host IF/SW Architect(L0a). 가속기를 클라우드에 팔려면 VF 단위 분할이 필수라서 거의 모든 데이터센터형 회사가 우대한다.
- **QEMU 기반 개발·검증** — HyperAccel("QEMU+vfio-user off-target env"), MangoBoost("QEMU device modeling", "HW-free emulation + CI lab"), Rebellions Connectivity("QEMU 디바이스 모델"). 실리콘 전에 드라이버를 개발하려고 QEMU에 가짜 NPU 디바이스를 만든다. 사용자의 qemu-debug(QEMU 11.1 + linux 7.2 SR-IOV co-dev)와 정확히 맞는다.
- **Mainline/upstream 기여** — Furiosa, Rebellions, MangoBoost("mainline contributions")
- **PCIe 에러·리셋·전원 관리** — MangoBoost("AER/FLR/SBR/hot-plug/Runtime PM"), DEEPX("link bring-up/recovery, ASPM"), Rebellions FW("SR-IOV VF reset")
- **Linux 서브시스템 통합** — MangoBoost("netdev/ethtool/devlink/hwmon/auxiliary bus"), Rebellions("DRM", "Rust-for-Linux"), DEEPX(V4L2)
- **GPUDirect Storage 유사 경로** — Rebellions NPU Kernel Driver("RDS ≈ GPUDirect Storage"), Rebellions Connectivity(P2PDMA/dma-buf), Furiosa("RDMA/DPDK/SPDK"). BaM/GIDS 스터디가 직접 근거가 된다.
- **CUDA 메모리 관리 내부(UVM, pinned, cudaMallocAsync)** — Rebellions NPU Kernel Driver, XCENA Runtime
- **성능 도구 perf/ftrace/eBPF** — MangoBoost, XCENA Perf & Dev Tools, Furiosa. telemetryd(eBPF) 경험과 맞는다.
- **관리 인터페이스: MCTP/PLDM over SMBus/I3C/PCIe VDM, OpenBMC/Redfish/IPMI** — Furiosa NPU MI, Rebellions Server Tools, MangoBoost(BMC/IPMI lab)
- **Yocto/Buildroot, 펌웨어(RTOS/bare-metal, I2C/SMBus/SPI/UART)** — HyperAccel, MangoBoost, DEEPX
- **CXL(devdax/DKMS, NUMA allocator), 보안(IDE, TEE, RoT)** — XCENA, Panmnesia

### 7.3 경력 분포
신입(DEEPX 신입, XCENA 신입, Panmnesia 신입, HyperAccel 신입/경력) · 2~3년+(DEEPX 대부분, HyperAccel DD 3년, MangoBoost 3년, Panmnesia 3년, XCENA) · 5년+(Rebellions DD·Kernel Driver·Scalable, Mobilint, XCENA Security, DEEPX BSP) · 6~15년+석박사(Rebellions Architect).

### 7.4 회사별 특이 요구 (드라이버 직무 비교)

| 회사·공고 | 드라이버 성격 | 특이점 |
|---|---|---|
| Furiosa PCIe Device Driver | 데이터센터 카드(RNGD) 호스트 드라이버 | zero-copy, NUMA/hugepage, RDMA/DPDK/SPDK 우대, upstream |
| Rebellions Linux Device Driver (5년) | 카드 드라이버 + 가상화 | SR-IOV, IOMMU/SMMU, dma-buf, RCU, KASAN, Rust-for-Linux, DRM |
| Rebellions NPU Kernel Driver (5년) | 메모리·스토리지 경로 | GPUDirect Storage 유사(RDS), CUDA 메모리 관리 내부 |
| HyperAccel Device Driver (3년) | 호스트 PCIe 드라이버 + 카드 내 ARM 플랫폼 드라이버 | stream/event 스케줄링, firmware-direct 모델, QEMU+vfio-user, 테스트 자동화 |
| MangoBoost Platform Device Driver (3년) | FPGA/SoC 카드 드라이버 + 펌웨어 | AER/FLR/hot-plug, netdev/devlink, HAL, HW-free 에뮬레이션 CI, UAPI 설계 |
| DEEPX PCIe Engineer (3년) | PCIe 컨트롤러 FW + Linux 드라이버 양쪽 | DesignWare PCIe IP, ATU, ASPM, 컴플라이언스 |
| DEEPX/Mobilint BSP | ARM SoC Linux BSP | U-Boot, 디바이스 트리, Yocto, CoreSight/GIC 드라이버, TrustZone |
| XCENA Device Runtime & SDK | CXL 메모리 디바이스 user-space + devdax | NUMA/CXL allocator, pybind11, DKMS |

**관심 영역과의 거리**: 정중앙이다. 사용자가 이미 가진 NVMe/blk-mq/PCIe/MSI-X/SR-IOV/QEMU 분석은 "NVMe 드라이버"라는 표현만 "NPU 드라이버"로 바꾸면 이 레이어의 공통 필수 거의 전부를 덮는다. 남는 갭은 (1) 가속기 전용 메모리 관리(디바이스 메모리 할당자, user buffer pinning, dma-buf), (2) ARM 플랫폼 BSP(디바이스 트리, U-Boot), (3) 처음부터 직접 쓴 드라이버 코드다.

---

## 8. L1 펌웨어·부트·BSP ★ 관심 레이어

**한 줄 정의**: NPU 칩 안의 CPU(Cortex-M/A, RISC-V)에서 돈다. ROM 부트, 부트 체인(TF-A/U-Boot), 칩 초기화(DDR/HBM/PCIe bring-up), 호스트 명령을 받아 연산 코어에 나눠 주는 Command Processor, 전력·열 관리, 보안 부팅을 맡는다.

**해당 공고 (10건/6개사)**: Furiosa BIST FW·SoC Firmware, Rebellions Command Processor FW·System FW Part Lead, DEEPX Firmware, HyperAccel SoC FW, XCENA InfiniteMemory FW·PCIe/CXL FW·System FW, Dnotitia SoC FW. L2의 DEEPX SoC Platform SW·System SW, Mobilint ARM Architecture도 이 역량이 핵심이다.

### 8.1 공통 필수

| 요구사항 | 원문 표현 | 빈도·회사 | 설명 | 대비 |
|---|---|---|---|---|
| **임베디드 C/C++** | "Strong proficiency in C/C++ for embedded systems", "C 또는 C++를 활용하여 하드웨어를 직접 제어하는 소프트웨어" | 7건/5개사 | volatile 레지스터 접근, 링커 스크립트, 스택/힙 없는 초기 부팅 코드, 인라인 어셈블리 | 베어메탈 ARM(QEMU virt) 위에서 UART·타이머·GIC를 직접 다루는 코드 |
| **부트 체인: ROM→부트로더→OS** | "In-depth understanding of ROM code, bootloaders, and early boot flows", "Arm 기반 SoC 부팅 흐름인 Trusted Firmware, U-Boot, Linux와 베어메탈 프로그래밍" | bootloader 7/6, TF-A 4/3 | BL1(ROM)→BL2→BL31(EL3 런타임, PSCI)→BL33(U-Boot)→Linux. Exception Level, secure world, 이미지 서명 검증 | **최대 갭**. TF-A + U-Boot + Linux를 QEMU virt(arm64)에서 빌드·부팅하고 각 단계를 gdb로 따라가기 |
| **ARM 아키텍처** | "ARMv8-A/M architecture, MMU, cache subsystem", "TF-A(BL1/BL2/BL31), PSCI, Exception Level·secure world, MMU/캐시, GIC에 대한 구현 수준 이해" | ARM 7/5 | 페이지 테이블 형식(VMSAv8-64), 캐시 유지 명령(DC CIVAC), GICv3 인터럽트 라우팅, SMC 호출 | x86 중심 지식을 ARMv8로 옮기기. "x86 LAPIC/MSI ↔ ARM GIC/ITS" 대응표 작성 |
| **SoC bring-up** | "SoC bring-up 경험 — DRAM/HBM, PCIe, 전원·클럭 등 하나 이상의 서브시스템을 실리콘에서 초기화·안정화" | bring-up 7/5 | 첫 실리콘에서 클럭·리셋·DDR 트레이닝·PCIe 링크를 순서대로 살리는 과정. 레지스터 맵과 회로도 읽기 | 실제 실리콘 경험은 입사 후에만 가능하다. FPGA/QEMU 수준이라도 "레지스터 맵을 보고 블록을 살린" 사례 |
| **Pre-silicon (FPGA/에뮬레이터)** | "FPGA prototype 혹은 emulator 환경에서 칩 bring-up용 Firmware 및 Bootloader개발", "ZeBu, VDK" | 6건/6개사 (전 회사) | 칩이 나오기 전 FPGA·Palladium·ZeBu·QEMU/Renode 위에서 펌웨어를 먼저 만든다 | QEMU 디바이스 모델링 경험이 그대로 우대 근거가 된다 |
| **저수준 디버깅 도구** | "JTAG, Trace32, Logic Analyzer, ARM Trace Tool", "JTAG, Lauterbach, serial consoles" | JTAG 7/5 | Trace32로 정지·메모리 덤프·ETM 트레이스. "재현율이 낮은 간헐 불량의 근본 원인 단정 경험" | 장비가 없으면 QEMU gdbstub + OpenOCD로 개념을 익히고 경험으로 서술 |
| **RTOS** | "Zephyr 또는 동급 RTOS", "FreeRTOS, Zephyr, ThreadX 등 기반 SMP 환경… 스케줄러, 인터럽트 처리, 동기화 프리미티브" | 5건/4개사 | Command Processor·System FW는 RTOS 위에서 돈다. 태스크/ISR 분리, 우선순위 역전, SMP 락 | Zephyr를 QEMU(cortex-a53/m3)로 돌리고 디바이스 드라이버 하나 작성 |
| **HW 인터페이스 이해** | "프로세서, 메모리, 인터럽트, DMA 및 메모리 맵 기반 I/O 등 시스템 동작 원리", "칩 사양·레지스터 맵과 보드 회로도… PMBus·I2C와 리셋 신호" | — | 펌웨어는 HW 문서(레지스터 맵, 회로도)를 직접 읽고 구현한다 | — |

### 8.2 공통 우대

- **Host-Device Interface 설계: Command/Completion Queue, DMA, Doorbell, Interrupt** — Rebellions CP FW, Rebellions System FW("PCIe Endpoint 펌웨어… mailbox 프로토콜"), HyperAccel SoC FW("Driver(PCIe/Platform)와 HW(DMA/Memory)와 상호작용"), XCENA PCIe/CXL FW. **호스트 쪽 NVMe 드라이버를 아는 사람이 디바이스 쪽 큐 펌웨어로 넘어가기 가장 쉽다**. XCENA는 공고에 "Host 측에서 PCIe Device Driver 개발자도 가능", "NVMe Host Interface 개발자 – 유사분야로 차세대 인터페이스인 CXL로 확장 가능"이라고 직접 적었다.
- **고속 IP: PCIe, DDR/HBM/LPDDR, UCIe** (PCIe 7/6, DDR/HBM 3/3, UCIe 3/3) — 멀티 칩렛 SoC가 늘면서 UCIe(die-to-die)가 새로 등장했다.
- **Secure Boot·RoT·Attestation(SPDM/DICE)·FIPS 140-3·OP-TEE** — Furiosa SoC FW, Rebellions System FW, XCENA System FW
- **전력·열 관리: DVFS/AVS, PMIC(PMBus/AVSBus), PVT 센서, PROCHOT 스로틀링** — Rebellions, Furiosa BIST, DEEPX
- **SR-IOV PF/VF reset 시퀀스, PCIe EP FW** — Rebellions System FW
- **Linux 디바이스 드라이버(PCIe) 경험** — Dnotitia SoC FW, Furiosa BIST FW, XCENA System FW. 펌웨어 직무가 호스트 드라이버 경험을 우대하는 경우가 많다.
- **Yocto/OpenEmbedded BSP, Embedded Linux** — HyperAccel, XCENA, Rebellions CP(Embedded Linux)
- **Rust 임베디드** — Furiosa SoC FW·BIST
- **FTL·NVMe 디바이스 펌웨어** — XCENA InfiniteMemory(CXL+SSD: Mapping/GC/WL를 CXL 메모리 관점으로)
- **CI 회귀·FW 단위 테스트(ceedling), 관측성(crash dump, sysdump)** — Rebellions
- **양산·필드 대응(margin screening, provisioning, ATE/SLT)** — Rebellions, Furiosa BIST, Dnotitia

### 8.3 경력 분포
펌웨어는 시니어 편중이 가장 심하다. 신입/무관(HyperAccel) · 3년+(DEEPX, XCENA ×2) · 5년+(XCENA PCIe/CXL FW) · 10년+(Furiosa BIST, Rebellions ×2, Dnotitia). 10건 중 4건이 10년 이상이다.

### 8.4 회사별 특이 요구
- **Rebellions System FW Part Lead**: 멀티 칩렛 부트 체인(BL1/BL2/BL31, 칩렛 병렬 부팅, QSPI NOR·GPT), cold/hard/soft/chiplet/VF reset, Runtime FW Loading(호스트가 스테이징), Cortex-M7 offload. 현대 데이터센터 NPU 시스템 펌웨어가 다루는 범위를 그대로 나열한 공고라서 학습 목차로 쓰기 좋다.
- **Rebellions CP FW**: ARM SVE로 NN 연산 구현, 하드웨어 훅으로 성능 지표 수집.
- **Furiosa BIST FW**: 칩 검증용 스트레스 펌웨어. 저전압·고온 마진 측정, PVT 센서, PCIe P2P/스위치/IOMMU, 호스트 Linux 드라이버까지 수정.
- **XCENA InfiniteMemory**: SSD FTL 알고리즘(Mapping, GC, Wear-Leveling)을 CXL 메모리 계층 관리에 적용. PoseidonOS·SSD 관련 스터디와 직결된다.

**관심 영역과의 거리**: 부트·BSP 축은 사용자의 가장 큰 갭이고, Host-Device IF 축은 가장 큰 강점이다. 펌웨어 직무에 지원한다면 "호스트 큐 드라이버를 알기 때문에 디바이스 쪽 큐 펌웨어를 설계할 수 있다"를 주 메시지로 잡고, 부트 체인(TF-A/U-Boot)과 RTOS는 실습으로 메운다.

---

## 9. L0 하드웨어 (아키텍처 · RTL/IP/PD · 검증 · 보드/랙)

하드웨어 공고 85건이 대상이다. 회사 수는 해당 하위 레이어 공고만 세었다. 여러 계층에 걸치는 공고(예: DEEPX DDR Subsystem, OPENEDGES Post-Silicon Validation)는 관련 계층마다 넣었다. 사용자 관심 영역 밖이지만, 드라이버·펌웨어 직무 면접에서 HW 팀과 겹치는 부분(레지스터 맵, bring-up, 검증용 펌웨어)이 자주 나와서 정리해 둔다. 각 소절 끝의 "SW 직무와 맞닿는 지점"이 SW 지원자가 챙길 부분이다.

### 9.1 SoC / NPU / 시스템 아키텍처 (13건)

**한 줄 정의**: AI 워크로드와 제품·플랫폼 요구를 정량 모델로 분석한다. 그 결과를 NPU 코어, SoC, 호스트 인터페이스, 전력 구조의 스펙으로 확정하고 설계·SW 조직과 합의한다.
(해당 공고: Furiosa AI Chip Architect / Rebellions PCIe·CXL, Scale-Up/Out, Power Architect / DEEPX NPU Architect / Mobilint NPU Core Architect, AI SoC Product Architect / XCENA HW SW Co-design Architect / Dnotitia SoC·Host IF·SW Architect)

**공통 필수**

| 요구사항 | 구체 내용 | 요구 회사 | 설명 |
|---|---|---|---|
| 성능·PPA 정량 모델링 | C++/SystemC/Python 성능·기능 모델, microprocessor simulator, SystemC 아키텍처 모델, PPA estimation, analytical model | 5 (Furiosa, DEEPX, Mobilint, XCENA, Dnotitia) | RTL이 나오기 전에 아키텍처 후보를 숫자로 비교하는 것이 이 직무의 핵심이다 |
| 시스템 요구를 실리콘 스펙으로 변환 | server-level 요구(latency, bandwidth, RAS) → SoC interconnect/IO, platform 요구 → PCIe controller·PHY 구조, System Requirement → Chip Specification | 4 (Rebellions, Mobilint, XCENA, Dnotitia) | 상위 요구를 IP 선택, 링크 구성, 메모리 계층, 전력·클럭 전략으로 내린다 |
| 워크로드 기반 병목 분석 | AI network 성능 예측, Pipeline·Memory Bandwidth·연산 활용률, Vector DB·RAG 프로파일링 | 4 (DEEPX, Mobilint, XCENA, Dnotitia) | 연산·대역폭·호스트 IF·동기화 중 어디가 병목인지 데이터로 밝힌다 |
| 스펙 작성과 조직 간 합의 | arch/microarch spec, HW/SW Interface 계약(레지스터 맵·커맨드 프로토콜·메모리 모델, XCENA), 스펙 게이트(Dnotitia) | 4 (Furiosa, Mobilint, XCENA, Dnotitia) | 스펙 문서가 결과물이다 |
| 컴퓨터 구조 전반 | CPU·memory·bus, CPU·GPU·가속기·인터커넥트, SoC Subsystem | 3 (DEEPX, Dnotitia, Mobilint) | — |
| 석사 이상 | MS 필수(Furiosa, Rebellions 3건), 석사 이상(Dnotitia) | 3 | 아키텍트는 학위 요건이 가장 높다 |

**공통 우대**: PCIe Gen5/6·CXL·UCIe 호스트 IF(4개사) · 가상화/보안 아키텍처 SR-IOV·ATS/PRI·IDE/TDISP·IOMMU/VFIO·RoT(Rebellions, Dnotitia, Mobilint) · ML·컴파일러 co-optimization(4개사) · IP 벤더 평가·선정(3개사) · Tape-out·bring-up(3개사) · AI 도구 활용(Mobilint, Dnotitia).

**경력**: 2년+(Furiosa MS 필수, Dnotitia SoC) · 3년+(Mobilint) · 5년+(Rebellions 3건, Dnotitia Host IF) · 7년+(XCENA) · 10년+(DEEPX, Dnotitia SW Architect). 핵심 구간은 5년 이상이다.

**회사별 특이**: Furiosa 아키텍트는 RTL 직접 구현과 timing closure까지 맡고 Chisel·RISC-V를 우대한다. Rebellions Power Architect는 always-on/retention 도메인·DVFS·PMIC 연동을 정의한다. Mobilint Product Architect는 MRD/PRD와 IP 라이선스까지 맡는다. Dnotitia는 ISCA/MICRO 주저자 논문·gem5를 우대하고 "RTL Freeze 이전에 성능 카운터·디버그 가시성 요구 정의"를 명시한다. XCENA는 가속기 runtime·driver(CUDA, OpenCL) 경험을 우대한다.

**SW 직무와 맞닿는 지점**: **Dnotitia Host IF Architect·SW Architect, Rebellions PCIe/CXL Architect**는 SR-IOV·IOMMU·VFIO, descriptor/notification 구조, 레지스터 맵을 정의한다. 드라이버 경험이 깊은 사람이 아키텍트로 갈 수 있는 경로다(§11.1, §11.4).

### 9.2 RTL / IP 설계 · Physical Design · Analog/PHY (41건)

**한 줄 정의**: NPU 코어, 인터커넥트, 고속 I/F, 시스템 IP를 Verilog/SystemVerilog로 구현해 SoC에 통합한다. 합성·STA·P&R·sign-off를 거쳐 GDS로 tape-out하며, PHY·아날로그 회로도 포함된다.

**공통 필수**

| 요구사항 | 구체 내용 | 요구 회사 | 설명 |
|---|---|---|---|
| Verilog/SystemVerilog RTL | Verilog/SV, 일부 VHDL·SystemC | 10개사 | 블록을 처음부터 끝까지 소유한 경험(Rebellions "Block Ownership") |
| Front-end 품질 flow | Lint, CDC, RDC, Synthesis, STA, SDC, DFT | 10개사 (CDC는 7개사 명시) | 멀티 클럭·멀티 전원 도메인 RTL을 sign-off 품질로 |
| AMBA 버스 | AXI4/AXI4-Lite/AHB/APB, ACE, CHI | 5개사 | IP는 거의 다 AXI 계열로 SoC에 붙는다 |
| EDA 툴 | VCS, Xcelium, Verdi / Design Compiler, Genus, PrimeTime | 5개사 | — |
| 고속 I/F IP 통합 | PCIe Gen4/5, CXL, Ethernet, HBM/DDR/LPDDR, UCIe/D2D, MIPI, SerDes | 9개사 (필수 4 + 우대 5) | 3rd-party controller/PHY를 configuration하고 wrapper를 설계 |
| 스크립트 자동화 | Tcl, Perl, Python, Shell | 다수 | flow 자동화, QoR 분석 |
| PD RTL-to-GDS | Floorplan, CTS, Route, IR-drop/EM, DRC/LVS, ICC2/Innovus | 4 (Rebellions, DEEPX, OPENEDGES, Panmnesia) | — |

**공통 우대**: Tape-out·양산(6개사) · Silicon bring-up·디버그(5개사) · FPGA prototyping(6개사) · 저전력 UPF/CPF(6개사) · Formal/LEC·ECO(5개사) · Clock/Reset/Power 제어 유닛(3개사) · MMU/코히어런시·IOMMU/SMMU(3개사) · SerDes/PHY mixed-signal(4개사) · Advanced node·칩렛 패키지(4개사) · ISO 26262(DEEPX, OPENEDGES).

**경력**: 신입·2년+(Panmnesia, BOS, OPENEDGES, XCENA) · 3년+(DEEPX 대다수, Rebellions IP, MangoBoost) · 5년+(HyperAccel, Dnotitia, DEEPX GPU/CPU/PHY) · 6~10년+(Rebellions RTL 6+/PD·DFT 8+/SoC 10+, OPENEDGES Senior 8+, DEEPX PD 10+). RTL은 3~5년, PD·시니어 아날로그는 8년 이상이 중심이다.

**회사별 특이**: Rebellions D2D RTL(UCIe·CHI C2C·RDI/FDI, retry/replay·CRC·FEC), DEEPX 엣지 SoC 주변 IP(Arteris NoC, Mali GPU, MIPI CSI-2+ISP, TrustZone), MangoBoost HLS·SSD controller IP·Versal/Agilex FPGA, OPENEDGES PDK·LP5/6·GDDR6/7 PHY·DFI, Panmnesia CXL 인터커넥트 ASIC.

**SW 직무와 맞닿는 지점**: SW는 RTL을 쓰지 않지만 "Verilog를 읽을 수 있음"(DEEPX SoC Platform SW), "RTL 레벨까지 함께 추적"(Furiosa Scale-Up Ethernet)을 요구하는 공고가 있다. AXI 트랜잭션, Clock/Reset 시퀀스, PCIe controller(DesignWare) 레지스터 구조 정도는 읽을 수 있어야 한다.

### 9.3 설계 검증(DV) · Silicon Validation · DFT (19건)

**한 줄 정의**: pre-silicon에서는 UVM 시뮬레이션, emulation, FPGA로 IP/SoC 기능·성능을 sign-off한다. post-silicon에서는 bare-metal 펌웨어와 계측 장비로 실리콘을 bring-up하고 마진·양산성을 검증한다.

**공통 필수**

| 요구사항 | 구체 내용 | 요구 회사 | 설명 |
|---|---|---|---|
| SystemVerilog/UVM 테스트벤치 | UVM 환경 구축, scoreboard, assertion, in-house VIP | 8개사 | DV의 사실상 표준이다 |
| 검증 계획 → 커버리지 → sign-off | functional/code coverage, constrained random, DV Signoff | 8개사 | 검증 사이클 전체를 책임진다 |
| 버스·인터커넥트 검증 | AMBA·NoC·ACE/CHI·QoS | 5개사 | 대역폭 집약적 NPU SoC의 핵심 |
| 스크립트·EDA 자동화 | Python, TCL, Perl, CI/CD | 4+개사 | 회귀 자동화 |
| **Embedded C/C++ 테스트 펌웨어 (Validation)** | Rust/C bare-metal(Furiosa), bare-metal/RTOS 테스트·D2D FW(Rebellions), C/C++(XCENA), DDR init/training FW(DEEPX) | 4개사 | post-silicon·emulation에서는 SW로 IP를 구동해 검증한다 |
| **Silicon bring-up·계측** | 1st Silicon bring-up, D2D link bring-up, DDR bring-up·오실로스코프·프로토콜 분석기, EVB 검증 | 5개사 | HW/FW 경계 이슈를 JTAG/Trace32와 계측기로 추적한다 |

**공통 우대**: 고속 I/F·메모리 검증(7개사) · Emulator Palladium/ZeBu/Veloce(5개사) · 성능 검증(6개사) · Formal·SVA(5개사) · SystemC/C++ 레퍼런스 모델(3개사) · CPU 서브시스템·부트 시퀀스 검증(3개사) · Post-silicon 마진(Shmoo, eye, Vref; 4개사) · GLS/X-prop · DFT/DFD · 양산 불량 분석 ATE/SLT/RMA · AI 기반 검증 효율화(3개사).

**경력**: 2년+(MangoBoost, Rebellions D2D, XCENA SiVal) · 3~5년(Furiosa, DEEPX, XCENA, Dnotitia, Panmnesia, HyperAccel, Rebellions IP-DV) · 6년+(OPENEDGES PSV, Rebellions SoC-DV 7+/DFT 8+/Design Validation 15+, HyperAccel Sr 10+). IP-DV는 3~5년, SoC-DV·리드는 7년 이상이 중심이다.

**회사별 특이**: Furiosa Silicon Validation(Rust bare-metal, cocotb, UALink, LVCC), Rebellions IP-DV 순환 근무·Design Validation 15년+ LLM workload 성능, HyperAccel HWACG/HWAPG 저전력 검증, MangoBoost DPU 시스템 검증·NVMe 프로토콜, DEEPX DDR CA/DQ training 알고리즘 포팅·DRAM 벤더 공동 분석.

**SW 직무와 맞닿는 지점**: **Silicon Validation은 SW 엔지니어가 HW 쪽으로 넘어갈 수 있는 가장 가까운 문이다.** Furiosa Silicon Validation은 bare-metal 테스트 펌웨어, JTAG/Trace32, Linux 커널·드라이버 이해를 요구한다. Rebellions D2D validation은 RTOS 테스트 펌웨어를 요구한다. L1 펌웨어 역량(§8)과 같은 준비로 대응할 수 있다.

### 9.4 보드 / SI-PI / 랙 / 시스템 HW (12건)

**한 줄 정의**: NPU 칩을 EVB, PCIe 카드, 서버 보드, 랙으로 제품화한다. 고속·고전력 회로와 PCB를 설계하고 SI/PI·열·기구·인증·양산을 책임진다.
(해당 공고: Furiosa Sr HW System, SI/PI, Rack Power, Rack System Architect / DEEPX SI/PI, System HW / HyperAccel HW System / Mobilint HW System Design / XCENA HW 보드 / Dnotitia PKG·Board / Panmnesia PCB)

**공통 필수**: 회로·PCB 설계와 layout 리뷰(7개사) · 고속 I/F 보드 설계 DDR/LPDDR·PCIe·MIPI(7개사) · SI/PI 이해와 적용(7개사) · 계측 장비 디버깅 Oscilloscope·VNA·TDR(7개사) · PCB CAD Allegro(5개사) · 보드 bring-up(6개사) · 100W+ 고전력 VRM 설계(5개사).

**공통 우대**: SI/PI 시뮬레이션 SIwave·HFSS·ADS·Sigrity(7개사) · 열·기구 협업(6개사) · 양산·인증 PCIe CEM·EMI/EMC·PCIe Electrical Compliance(6개사) · 서버 폼팩터 PCIe CEM·M.2·OCP(4개사) · Stack-up·패키지 co-design(4개사) · Python/C 테스트 자동화(3개사) · Advanced packaging SI/PI(2개사) · 영어(3개사).

**경력**: 3년+(Panmnesia) · 5년+(DEEPX, HyperAccel) · 7년+(XCENA, Dnotitia) · 8~10년+(Furiosa SI/PI·Sr HW System, Mobilint). 중앙값 7년 안팎으로 레이어 중 연차 요구가 가장 높다.

**회사별 특이**: Furiosa는 칩 회사 중 유일하게 랙 직군을 뽑는다(100kW+ 랙, 48V busbar, OCP ORv3/ORW, liquid cooling, CM/ODM SOW). DEEPX는 MAC array 동시 스위칭 di/dt 대응과 CPM 기반 co-sim, XCENA는 PCIe 6.0·DDR5 RDIMM AIC 카드(CXL 메모리), HyperAccel은 SMBus/PMBus 서버 관리 버스를 요구한다.

**SW 직무와 맞닿는 지점**: 보드 bring-up은 "F/W팀과 보드 bring-up"(HyperAccel)처럼 펌웨어와 함께 한다. 펌웨어 직무(Furiosa BIST, Rebellions System FW)가 요구하는 PMBus/I2C, 전원 레일, 리셋 신호, PVT 센서가 이 레이어와 맞닿는 지점이다.

### 9.5 HW 계층을 가로지르는 공통 신호

- **"설계자도 bring-up을 한다"**: 9개사가 설계·검증 직군에 silicon bring-up과 양산 경험을 요구하거나 우대한다.
- **AI 도구 활용 명시**: Mobilint(AI Agent로 Spec→GDS harness), Dnotitia, Rebellions(AI 기반 검증), OPENEDGES, BOS 등 5개사.
- **gem5/SystemC 성능 모델**이 DEEPX(NoC), Dnotitia(아키텍처), OPENEDGES(Memory Controller)에서 서로 다른 계층에 걸쳐 나온다. HyperAccel Simulator(§5), OPENEDGES NoC SW(TLM 2.0)도 같은 역량이다.
- 참고: XCENA "HW 보드 개발" 공고는 요구사항이 원문에서 `[비전과 미션]` 섹션 아래에 들어가 있어 정상 요구사항으로 반영했다.

---

## 10. 횡단 레이어: QA·테스트 / FAE·솔루션

두 직군은 특정 레이어에 속하지 않고 스택 전체를 대상으로 일한다. 그래서 하위 레이어(드라이버·PCIe·Linux) 요구가 오히려 많이 나온다.

### 10.1 QA·테스트·검증 SW

**대상 공고**: FuriosaAI Software Engineer(Test Framework and Test Case), Software QA Engineer(Data Analysis and Test Operation), Server Compatibility and Integration, Hardware QA Engineer(System Level), Production Operation Engineer · DEEPX System SoC SW Test Engineer, SQA Engineer, Safety Manager(ISO 26262) · Mobilint Quality Engineer(Test/Server), Software QA Engineer · XCENA 소프트웨어 품질보증 엔지니어 · Dnotitia QA Engineer(Lead)

**한 줄 정의**: NPU 보드부터 FW·Driver·Runtime·SDK·서빙까지의 스택을 서버·OS·Kernel 조합별로 검증하고, 회귀·성능·장시간 안정성을 판정해 릴리스와 출하를 결정하는 레이어다.

#### 공통 필수 요구사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| Linux에서 로그·프로세스·장치 상태 분석 | 프로세스·파일·권한·장치 상태·로그(FuriosaAI), Linux dev/debug(DEEPX), Ubuntu·RedHat(Mobilint), Linux 시스템 프로그래밍(XCENA), Linux 커널·디바이스 드라이버 구조, dmesg·syslog·덤프 분석(Dnotitia) | 5 (전원) | 실패가 제품·환경·테스트 코드 중 어디서 왔는지 Linux 상에서 가려내는 일이 기본이다. |
| 테스트 설계·판정 기준 | 정상·예외·경계 조건, Pass/Fail(FuriosaAI), test plan·unit/integration/system test(DEEPX), 시스템 테스트(Mobilint 업무), 테스트 전략·커버리지·품질 메트릭(XCENA), TC 표준화·Defect Lifecycle·Exit Criteria(Dnotitia) | 5 | 요구사항을 재현 가능한 시나리오와 판정 로직으로 바꾸는 능력이다. |
| SW 스택 계층 이해 | SDK·Runtime·Driver·FW 역할과 상호작용(FuriosaAI), Compiler·Runtime·SDK 테스트(DEEPX), Driver·SDK·Runtime 설치·환경 구축(Mobilint), SDK·드라이버·펌웨어·응용 SW 통합 테스트(XCENA), PCIe 디바이스 드라이버·호스트 SDK·API(Dnotitia) | 5 | 계층 간 연동 버그를 잡으려면 각 계층의 책임 경계를 알아야 한다. |
| Python + C/C++ | Python·Shell(FuriosaAI), Python·C/C++(DEEPX, XCENA, Dnotitia) | 4 | 테스트 프레임워크는 주로 Python으로 짜지만, 장치 제어 도구와의 연동에는 C/C++이 필요하다. |
| HW-SW 통합 테스트 | API 호출·모델 실행·장치 제어 조합(FuriosaAI), HW·FW 엔지니어 협업(DEEPX), HW·SW 통합 성능·신뢰성·호환성(Mobilint), HW·SW 통합 테스트 필수(XCENA) | 4 | — |
| 서버 HW 구성·OS 설치 | 서버 HW 구성·OS 설치·Troubleshooting(Mobilint), CPU·메모리·PCIe 구성과 BIOS·BMC 이해(FuriosaAI Server Compat) | 2 | — |
| Git·Jira | Git·코드 리뷰(FuriosaAI), Git·Jira(XCENA) | 2 | — |

#### 공통 우대사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| 테스트 자동화·CI | pytest·CI/CD 회귀(FuriosaAI), pytest·Robot Framework·Jenkins(DEEPX), Jenkins·GitLab CI와 HW 타깃·HIL(Dnotitia), Jenkins·pytest(XCENA 필수) | 4 | 하드웨어가 물린 CI가 공통 지향점이다. |
| AI 가속기 SW 검증 경험 | NPU·GPU SDK·Driver·FW(FuriosaAI), NPU·GPU·DSP(DEEPX), AI Accelerator·GPU·NPU(Mobilint), FPGA·ASIC·GPU(Dnotitia) | 4 | — |
| 성능 벤치마크 | vLLM·추론 벤치마크(FuriosaAI), performance benchmarking(DEEPX), SPEC·TPC-H(XCENA), Throughput·Latency·IOPS 측정(Dnotitia 업무) | 4 | 버전별 성능 회귀와 보드별 편차를 구분해야 한다(FuriosaAI). |
| PCIe·플랫폼 지식 | PCIe·Power·Thermal, BIOS·BMC·IPMI, PCIe·NUMA·쓰로틀링(FuriosaAI), PCIe/CXL(XCENA), PCIe BAR·인터럽트·DMA·가상화(Dnotitia 필수) | 3 | — |
| FW·드라이버 개발 배경 | C·C++·Rust 장치 제어 도구(FuriosaAI), FW 테스트·Embedded Linux·Bootloader·드라이버 개발(XCENA), 개발에서 QA로 전환한 사람·가속기 FW 경력(Dnotitia) | 3 | 개발자 출신 QA를 명시적으로 환영한다. |
| 장시간 스트레스·Burn-in | Power Cycling·Burn-in·RDT·ORT(FuriosaAI), Aging/Burn-in·F/T·SLT(Mobilint), Aging(Dnotitia) | 3 | — |
| 보드·반도체 불량 분석 | PCB·PCBA FA, X-ray·SAT·X-section(FuriosaAI), 보드 불량 분석·RMA(Mobilint) | 2 | — |
| DL 프레임워크 기본 이해 | PyTorch·TensorFlow(DEEPX, Mobilint) | 2 | — |
| 해외 커뮤니케이션 | 해외 제조 협력사(FuriosaAI), 영어·중국어(Mobilint) | 2 | — |

#### 경력 분포
- 신입: Mobilint SW QA
- 3~5년: FuriosaAI HW QA(3년+), Production Operation(3~5), XCENA SQA(3년+)
- 5년+: DEEPX SoC SW Test, DEEPX SQA(헤더는 3년~, 본문은 5년+), Mobilint Quality Engineer
- 7년+: Dnotitia QA Lead
- 10년+: DEEPX Safety Manager
- 미표기: FuriosaAI Test Framework·SW QA·Server Compat

#### 회사별 특이 요구
- **FuriosaAI**: 역할을 잘게 나눴다. 평가(QA), 프레임워크 개발(SWE), 서버 호환성, HW 신뢰성(JEDEC·IPC·IEC), 생산 운영으로 구분된다. 결과는 JSON·CSV 등 데이터 형식으로 남기고 BIST FW와 연동한다. Grafana·Superset·Metabase와 SQL도 다룬다.
- **DEEPX**: Compiler·Runtime·SDK 검증. Safety Manager는 ISO 26262 ASIL B 이상, FMEDA, HARA를 요구한다.
- **Mobilint**: PCIe AI 카드 양산 Aging/Burn-in 프로그램 운영, 고객 RMA 분석, Windows/Linux 데모 앱 테스트.
- **XCENA**: CXL 3.0, 메모리 풀링, Intel Xeon·AMD EPYC 호환성, 벡터DB·LLM·Graph DB 가속 검증, Spark·Presto·PostgreSQL.
- **Dnotitia**: 0→1 QA 체계 구축, 최종 출하 승인 권한, DMA·링 버퍼 데이터 무결성과 BER 측정. 공고 본문에 Driver·Firmware·Runtime·HAL 개발 총괄과 Chip Bring-up까지 함께 적혀 있다.

#### 하위 레이어와 맞닿는 요구 (가장 많음)
- **Dnotitia QA Lead**: PCIe 디바이스 드라이버(Linux 커널 모듈) 검증, DMA·링 버퍼 무결성, 메모리 누수·레이스 컨디션·커널 크래시 분석, dmesg·syslog·덤프, PCIe 아키텍처(BAR, 인터럽트, DMA, 가상화), Valgrind·gdb·ftrace·perf, HIL, FPGA 프로토타입·SoC Bring-up
- **FuriosaAI Server Compat**: CPU·메모리·스토리지·PCIe 구성, NPU 슬롯 수, OS·Kernel, BIOS·UEFI, BMC·IPMI, PCIe 스위치·주변 장치 FW, Linux 장치 인식, 다중 가속기 PCIe 토폴로지·NUMA, Out-of-Band 관리, Power Cycle
- **FuriosaAI Test Framework**: SDK API부터 Runtime·Driver·FW 연동까지 검증, BIST FW 연동, BIOS·BMC·IPMI·PCIe·전원·온도 정보 수집과 장치 제어
- **FuriosaAI SW QA**: 보드·서버·OS·Kernel 버전 조건 관리, PCIe·NUMA·온도·클럭·쓰로틀링이 성능에 미치는 영향
- **FuriosaAI HW QA**: PCIe·Power·Thermal 인터페이스 문제 분석, Linux·Python·Shell로 HW 디버깅
- **XCENA SQA**: Linux 시스템 프로그래밍, NVMe SSD·DRAM 테스트, DDR4/DDR5 메모리 컨트롤러, PCIe/CXL 프로토콜, 펌웨어·Embedded Linux·Bootloader·드라이버 테스트
- **Mobilint QE**: PCIe AI 카드의 서버 장착, Driver·Runtime 설치, Linux 임베디드 HW/SW
- **DEEPX SoC SW Test**: HW·FW 엔지니어와 이슈 해결

**관심 영역과의 거리**: 매우 가깝다. Dnotitia QA Lead(PCIe 드라이버 검증, DMA·링 버퍼 무결성, 커널 크래시 분석, ftrace/perf), XCENA SQA(NVMe SSD·CXL·펌웨어·드라이버 테스트), FuriosaAI Test Framework·Server Compatibility(PCIe 토폴로지·NUMA·BMC)는 NVMe/PCIe 분석과 SSD 검증 경험이 그대로 강점이 된다. 개발자 출신 QA를 명시적으로 환영하는 공고도 있다(Dnotitia).

### 10.2 FAE·솔루션·제품 엔지니어

**대상 공고**: FuriosaAI Solution Architect(APAC, Junior, Senior) · DEEPX FAE(Korea/US/Japan/China 신입), Senior FAE(Global), HW/SW FAE · HyperAccel FAE · Mobilint NPU FAE, Hardware Application Engineer · MangoBoost FAE, Forward Deployed Engineer · XCENA Product Engineer(Senior, 신입. Junior와 DQA는 본문 없음) · Dnotitia AI Field Engineer, Field Sales · Panmnesia Application Engineer, 테크니컬 엔지니어

**한 줄 정의**: 고객 서버나 보드에 NPU와 SDK를 설치·통합하고, PoC와 벤치마크로 성능을 증명하며, 현장 이슈를 개발팀에 넘기는 레이어다. XCENA PE는 이름과 달리 PCIe/CXL 제품의 평가·양산 테스트 직무여서 3번 레이어와 겹친다.

#### 공통 필수 요구사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| 고객 커뮤니케이션·기술 문서화 | 교육 자료(DEEPX), 활용 가이드(FuriosaAI), 매뉴얼·설치·Troubleshooting Guide(HyperAccel), FAQ·runbook(MangoBoost), 기술제안서(Dnotitia), 평가 결과·판단 근거(XCENA), 기술 문서(Mobilint, Panmnesia) | 8 (전원) | 사실과 가설을 나누고 재현 조건을 정리해 개발팀에 넘기는 능력이다. |
| Linux 개발·디버깅·서버 운영 | Linux dev/debug(DEEPX), Ubuntu·Rocky Linux(HyperAccel), Linux·드라이버·API·SDK(Mobilint), Linux 서버·Linux device drivers(MangoBoost), Linux 테스트·디버깅(XCENA). FuriosaAI·Panmnesia는 우대 | 5 (+우대 2) | 고객 현장 1차 트러블슈팅은 대부분 Linux 서버에서 이뤄진다. |
| 프로그래밍(Python/C/C++) | C/C++·Python(DEEPX, XCENA), Python(FuriosaAI SA), Python 통합 코드(MangoBoost FDE), C/C++·Python·Verilog/VHDL(Panmnesia 신입) | 5 | SA는 데모·추론 코드를 직접 작성하고, FAE는 검증 스크립트를 돌린다. |
| 임베디드·SoC·HW/SW 시스템 | embedded system SW(DEEPX), 임베디드·반도체·SoC HW/SW 지원과 보드 HW 설계 3년+(Mobilint), HW/SW 시스템 수준 문제 해결·디버깅(Panmnesia) | 3 | 엣지 NPU와 링크 솔루션 회사의 FAE는 보드 수준까지 내려간다. |
| 서버 HW·데이터센터 아키텍처 | CPU·GPU/NPU·Memory·SSD·PCIe·NIC(HyperAccel), server hardware architecture(MangoBoost), data center architectures·HPC(FuriosaAI APAC) | 3 | 데이터센터 NPU 회사의 FAE에게 필요한 기본기다. |
| LLM 추론·AI 시스템 이해 | server LLMs·MLPerf·vLLM Benchmarking(FuriosaAI APAC), serving frameworks·throughput/latency tuning·GPU sizing(MangoBoost FDE), LLM·Vector DB·RAG·MCP(Dnotitia) | 3 | — |
| 영어 및 현지어 | Business English·일본어/중국어 원어민 수준(DEEPX), fluent English(FuriosaAI APAC), business English(MangoBoost) | 3 | — |
| 네트워크 | TCP/IP·Ethernet(HyperAccel), L2/L3·RoCE v2/RDMA(MangoBoost) | 2 | — |
| 출장·온사이트 | 국내외 현장 지원(HyperAccel), 해외 출장(Mobilint) | 2 | — |

#### 공통 우대사항
| 요구사항 | 구체 내용 | 요구 회사 수 | 설명 |
|---|---|---|---|
| FAE·기술지원·프리세일즈 경력 | TSE/FAE(DEEPX), GPU/NPU FAE(HyperAccel), FAE·고객 대응(Panmnesia), 프리세일즈·B2B 기술지원(FuriosaAI), 기술 영업(Mobilint), consumption 기반 인프라 판매(MangoBoost) | 6 | — |
| NPU/AI 가속기 경험 | NPU·AI accelerators(DEEPX), GPU/NPU(HyperAccel), AI 가속기·GPU·NPU·DSP·FPGA(Mobilint), GPGPU·AI Accelerators 필수(FuriosaAI APAC) | 4 | — |
| LLM 서빙 도구 | vLLM·SGLang·TensorRT-LLM(FuriosaAI SA), vLLM·SGLang·LLMBoost(MangoBoost FDE), AI 추론·LLM 서버(HyperAccel), LLMOps·MLOps·RAG/Agent(Dnotitia) | 4 | 데이터센터 회사 SA·FAE는 vLLM 기반 벤치마크를 다룬다. |
| PCIe·서버 플랫폼·인터페이스 디버깅 | PCIe·BIOS·BMC·SSH(HyperAccel), PCIe/NVMe/CXL·PCIe Protocol Analyzer(XCENA), 인터페이스/프로토콜 디버깅(Panmnesia), PCIe·DDR·MIPI(Mobilint HW AE 필수) | 4 | — |
| Docker·Kubernetes | Docker·K8s(FuriosaAI SA), K8s(MangoBoost FAE), 클라우드·온프레미스 K8s(Dnotitia 필수) | 3 | — |
| 계측 장비 | 오실로스코프·로직·프로토콜 애널라이저(Mobilint 필수), PCIe Protocol Analyzer·오실로스코프(XCENA) | 2 | — |
| 대규모 GPU/NPU 클러스터 | GPU/NPU/HPC 클러스터·Mellanox ConnectX·100G+(MangoBoost), HPC·distributed systems(FuriosaAI APAC) | 2 | — |
| 벤치마크 설계·정확도 평가 | 벤치마크 설계·모델 정확도·GPU 대비 차이(FuriosaAI SA), 벤치마크 비교(MangoBoost FDE) | 2 | — |
| HW/SW 통합 | HW·SW integration(DEEPX), HW/SW 통합 시스템(Panmnesia) | 2 | — |
| 양산 전환·부품 | NPI·EOL 대체 부품(Mobilint HW AE), 양산 Test·Qualification(XCENA) | 2 | — |
| 클라우드 | AWS·Azure·GCP(Dnotitia), enterprise·cloud(FuriosaAI APAC) | 2 | — |

#### 경력 분포
- 신입: DEEPX FAE(국가별 4건), Panmnesia 테크니컬 엔지니어, XCENA PE 신입(2년 미만), HyperAccel FAE(신입/경력)
- 3년+: Mobilint NPU FAE·HW AE, MangoBoost FAE, Panmnesia AE, DEEPX HW/SW FAE(3~20), XCENA Junior PE(3~6)
- 5년+: DEEPX Senior FAE(5~20), MangoBoost FDE(PhD 대체 가능), Dnotitia AI Field·Field Sales
- 7년+: XCENA Senior PE·DQA
- 미표기: FuriosaAI SA Junior·Senior(통합 모집, 학업·오픈소스 경험도 인정), FuriosaAI APAC(리더십 경험 필요)

#### 회사별 특이 요구
- **FuriosaAI**: SA가 Furiosa SDK로 추론 프로그램을 직접 구현하고, SDK 업데이트나 GPU 대비 성능·정확도 차이를 분석한다. 지원서에 문제·접근·검증 과정을 서술해야 한다.
- **DEEPX**: 시장별(한·미·일·중) FAE를 따로 뽑으며 RTOS를 우대한다.
- **HyperAccel**: NPU 서버 설치와 초기 동작 검증.
- **Mobilint**: HW AE는 PMIC·전력 시퀀싱, EMC/ESD·SI, 부품 수급·생산 대응까지 맡는다.
- **MangoBoost**: DPU와 AMD GPU 서버, SI 파트너 BOM, SOW 기반 acceptance. FDE는 RFP와 보안 질의 대응도 한다.
- **XCENA**: Device·Host·System 관점 평가, 외부 Validation Lab 이관.
- **Dnotitia**: 공공·금융 DX/AX 구축 PM/PL, ERP·CRM 연동, PoC/BMT.
- **Panmnesia**: 고속 링크 솔루션을 고객 시스템에 적용한다.

#### 하위 레이어와 맞닿는 요구
- **MangoBoost FAE**: Linux device drivers·RoCE v2/RDMA 실무 이해(필수), hardware·Linux server·driver·networking 계층 1차 트러블슈팅, Mellanox ConnectX, 100G+
- **HyperAccel FAE**: 서버 HW(CPU, GPU/NPU, Memory, SSD, PCIe, NIC), PCIe·BIOS·BMC(우대)
- **Mobilint NPU FAE**: NPU SoC·SDK 통합(드라이버, API, HW 보드 연동). Linux와 드라이버 실무 경험
- **Mobilint HW AE**: PCIe·DDR·MIPI 고속 인터페이스 검증, 보드 Bring-up, 프로토콜 애널라이저
- **XCENA PE**: PCIe 기반 디바이스·SSD/Storage·메모리 평가(Senior 필수), PCIe/NVMe/CXL 검증·디버깅, PCIe Protocol Analyzer, Linux 데이터센터 호스트 환경에서 호환성 재현, Device·System Log, Firmware 변경에 따른 Regression. 신입에게도 PCIe/NVMe/CXL·SSD 프로젝트 경험을 우대한다.
- **Panmnesia**: 인터페이스/프로토콜 디버깅, HW-SW 연계 디버깅. 신입은 컴퓨터 구조·운영체제 기초, Verilog/VHDL
- **DEEPX FAE**: Linux 개발·디버깅, 임베디드 SW, RTOS
- 정리: FAE 레이어 중 MangoBoost·HyperAccel·XCENA·Mobilint는 드라이버·PCIe·NVMe·BMC를 직접 언급한다. Linux 커널·PCIe·NVMe 배경이 그대로 강점이 되는 영역이다.

---

## 11. 레이어 경계에서 반복되는 공통 주제 (한 번 준비로 여러 공고 대응)

회사와 레이어가 달라도 같은 주제가 계속 나온다. 아래 7개를 깊게 준비하면 L1~L4 공고 대부분의 기술 면접을 덮는다.

### 11.1 Host–Device 명령 인터페이스 (Command/Completion Queue, Doorbell, DMA, Interrupt)
- 등장: Rebellions CP FW("Host–Device Interface 설계 경험 (Command/Completion Queue, DMA, Doorbell, Interrupt 구조 등)"), HyperAccel Device Driver("command submission/completion, MSI-X, DMA engine… stream/event scheduling"), Dnotitia Host IF Architect("descriptor/notification"), Dnotitia SW Architect("register map/interrupt/DMA descriptor"), XCENA PCIe/CXL FW, MangoBoost Platform DD
- 왜 공통인가: NPU, GPU, NVMe SSD, RDMA NIC 모두 "호스트 메모리의 링 버퍼 + doorbell 레지스터 + DMA + 완료 인터럽트"라는 같은 패턴을 쓴다. 드라이버(L2)는 생산자, 펌웨어(L1)는 소비자, 런타임(L4)은 그 위 추상화(stream/event)다.
- 준비: NVMe SQ/CQ, phase bit, doorbell stride, 인터럽트 병합을 기준으로 삼고 GPU(channel/pushbuffer), RDMA(QP/CQ/doorbell), virtio(virtqueue)와 비교하는 표를 만든다. 면접에서 "NPU용 명령 큐를 직접 설계해 보라"는 질문에 바로 답할 수 있게.

### 11.2 PCIe 시스템 레벨
- 등장: PCIe 79건/11개사(전체), SW 33건/8개사. BAR/MMIO, MSI-X, ATU, ASPM, AER/TLP, ACS/ATS, P2P, 스위치, SR-IOV, hot-plug, FLR/SBR
- 준비: config space와 capability 체인, TLP 라우팅(주소/ID), P2P와 ACS, ATS/PRI, AER 처리 흐름(커널 pcie/aer), 리셋 종류(FLR/SBR/hot reset)와 드라이버의 reset_prepare/reset_done 콜백.

### 11.3 DMA와 메모리 관리 (호스트 ↔ 디바이스 ↔ 디바이스)
- 등장: DMA 19/8, memory mgmt 26/8, IOMMU, dma-buf, P2PDMA, pinned memory, NUMA, hugepage, CXL
- 준비: dma_map_* API, IOMMU 도메인과 VFIO, pin_user_pages/FOLL_LONGTERM, dma-buf export/import, P2PDMA(pci_p2pdma), CUDA UVM·GPUDirect 개념, CXL.mem/devdax. BaM/GIDS 분석이 이 주제의 실전 사례다.

### 11.4 가상화: SR-IOV / VFIO / IOMMU / KVM
- 등장: 12건/5개사. Rebellions(DD, Architect, System FW VF reset, Connectivity VF P2P), HyperAccel(VFIO/QEMU vfio-user), MangoBoost(VFIO), DEEPX PCIe, Dnotitia Host IF/SW Architect
- 준비: PF/VF 생성(sriov_configure), VF BAR, VF FLR, VFIO로 게스트에 넘기기, IOMMU 그룹, mdev/vfio-user. qemu-debug의 NVMe SR-IOV 실험을 "가속기 SR-IOV"로 일반화해 설명.

### 11.5 Pre-silicon 개발: QEMU / FPGA / 에뮬레이터
- 등장: pre-silicon/emulator/FPGA 53건/10개사(전체). 펌웨어 6/6, 드라이버(HyperAccel, MangoBoost), 통신(Rebellions Connectivity), 검증(DV)
- 왜 공통인가: 스타트업은 칩이 나오기 전에 드라이버·펌웨어·런타임을 완성해야 출시 일정을 맞춘다. 그래서 "HW 없이 개발·테스트하는 환경"을 만드는 능력을 높이 산다.
- 준비: QEMU PCIe 디바이스 모델(MMIO 핸들러, DMA, MSI-X 통지)을 직접 하나 작성하고, 그 위에서 자체 드라이버를 돌리는 CI까지 묶는다. **이 하나로 L1·L2·QA 공고의 우대 조건 여러 개를 동시에 충족한다.**

### 11.6 Bring-up과 저수준 디버깅
- 등장: bring-up 51건/10개사, JTAG/Trace32 14/7, gdb/ftrace/perf 10/7, KASAN/lockdep, crash dump
- 준비: "증상 → 가설 → 측정(로그·카운터·트레이스) → 재현 → 원인 단정" 사례 3개를 STAR 형식으로. drgn 라이브 디버깅, MSI-X/LAPIC 실측이 좋은 소재다.

### 11.7 신뢰성·RAS·관리 인터페이스
- 등장: AER/FLR/hot-plug(MangoBoost), reset 시퀀스(Rebellions), MCTP/PLDM/Redfish/OpenBMC(Furiosa MI, Furiosa 네트워크, Rebellions Server Tools), crash dump·health log(Rebellions), fault recovery(HyperAccel 런타임)
- 준비: PCIe 에러 복구 흐름(커널 pci_error_handlers), NVMe 컨트롤러 리셋 경로(nvme_reset_work) 분석을 일반화. MCTP/PLDM은 개념 수준(BMC가 카드 온도·FW 버전을 읽는 표준 프로토콜)으로.

---

## 12. 대비 로드맵: 사용자 자산 vs 공통 요구

### 12.1 이미 가진 자산 → 그대로 쓰이는 공통 요구

| 보유 자산 (company/ 스터디) | 덮는 공통 요구 | 해당 공고 예 |
|---|---|---|
| NVMe I/O 경로·blk-mq·tagset 분석, PRP/DMA (linux-study, deep/analysis/kernel) | 명령 큐, DMA 매핑, 완료 처리 (§11.1, §11.3) | 모든 L2 드라이버, Rebellions CP FW, XCENA PCIe/CXL FW |
| MSI-X→LAPIC 실측 | 인터럽트·MSI-X (§7.1) | Furiosa DD, HyperAccel DD, DEEPX PCIe |
| QEMU+커널 co-dev(qemu-debug), NVMe SR-IOV (deep/analysis/sriov) | SR-IOV/VFIO, QEMU 디바이스 모델, pre-silicon (§11.4, §11.5) | Rebellions DD·Connectivity, HyperAccel DD, MangoBoost DD |
| SPDK 스터디, fio | user-space 데이터 경로, 성능 측정 | Furiosa DD(SPDK 우대), MangoBoost RDMA(SPDK/NVMe-oF) |
| BaM·GIDS (GPU-직접 NVMe) | GPUDirect Storage 유사 경로, P2P, 디바이스 메모리 | Rebellions NPU Kernel Driver(RDS), Rebellions Connectivity(P2PDMA) |
| drgn 라이브 디버깅, telemetryd(eBPF) | 커널 디버깅·관측성·perf/ftrace/eBPF | Rebellions DD, MangoBoost DD, XCENA Perf Tools |
| gpgpu-sim 스터디 | GPU 아키텍처·시뮬레이터 | HyperAccel Simulator, 런타임 직무 전반 |
| mini-vllm, mflashkv 스터디 | vLLM·KV cache | Rebellions Runtime, XCENA KV Cache, Dnotitia SDK |
| PoseidonOS·SSD validation | FTL·스토리지 펌웨어 감각 | XCENA InfiniteMemory FW, XCENA SQA |

### 12.2 공통 갭 (우선순위 순)

1. **처음부터 직접 쓴 PCIe 드라이버 + QEMU 디바이스 모델 한 쌍** — 분석 경험을 "개발 경험"으로 바꾸는 가장 효율적인 한 수다. BAR/MMIO, DMA 엔진, MSI-X, 명령·완료 링을 가진 가짜 NPU를 QEMU에 만들고 Linux 드라이버 + user 라이브러리(ioctl/mmap) + CI 테스트까지. §11.1·11.3·11.5를 한 번에 증명한다.
2. **ARM 부트 체인** — QEMU virt(arm64)에서 TF-A(BL1/BL2/BL31) → U-Boot → Linux(디바이스 트리) 빌드·부팅, gdb로 EL3→EL2→EL1 전환 추적, PSCI CPU_ON 흐름. L1 전부와 엣지형 L2(DEEPX, Mobilint)의 필수 요구다.
3. **RTOS 한 개 (Zephyr 권장)** — Rebellions·HyperAccel·DEEPX·Dnotitia 펌웨어 공통. SMP 동기화, ISR/태스크 구조.
4. **가속기 메모리 관리** — dma-buf, P2PDMA, pin_user_pages, IOMMU/SVA, CUDA UVM 개념. Rebellions 드라이버 2건과 Connectivity가 집중적으로 요구한다.
5. **RDMA verbs + collective 기초** — rdma-core로 rxe(Soft-RoCE) 위 QP 예제, ring all-reduce 직접 구현. L3와 Rebellions·MangoBoost·HyperAccel 통신 직무.
6. **CXL 기초** — CXL.io/.mem/.cache, Type 3 디바이스, devdax/NUMA 노드. XCENA·Panmnesia 전 직무(QEMU에 CXL Type 3 에뮬레이션이 있다).
7. **관리·보안 개념** — MCTP/PLDM/Redfish, Secure Boot/RoT/SPDM. 개념 수준.
8. **영어 설계 문서와 Rust 기초** — Furiosa·MangoBoost 지원 시.

### 12.3 레이어별 "지원 적합도" 요약

| 레이어 | 적합도 | 근거 |
|---|---|---|
| L2 커널 드라이버·시스템 SW | ◎ 바로 지원 | 공통 필수 대부분 보유. 갭은 직접 작성한 드라이버 코드 |
| L3 통신(RDMA/CCL) | ○ 단기 보강 후 | 큐 모델은 같다. verbs·collective 실습 필요 |
| L1 펌웨어(Host IF/PCIe EP/CP) | ○ 단기 보강 후 | Host-Device IF는 강점, 부트 체인·RTOS가 갭 |
| L1 펌웨어(부트/BSP/보안) | △ 중기 | TF-A/U-Boot/디바이스 트리 실습이 필요 |
| L4 런타임 | ○ | 드라이버 경계·메모리 관리 강점, C++ 런타임 설계 사례 필요 |
| QA·시스템 검증 | ◎ | PCIe 드라이버 QA·SSD 검증 경험과 직결 (§10 참고) |
| L5 컴파일러, L6 AI, L0 HW | × 관심 밖 | 경계 지식만 갖추면 된다 |

---

## 13. 방법과 한계

- 분류·키워드 집계 스크립트: 세션 스크래치패드의 `bin/classify.py`, `bin/stats.py`, `bin/dump.py`. 공고 원문은 회사별 파일과 같다(README §6 재현 방법 참고).
- 직무 분류는 제목·본문 규칙 기반이라 경계 직무(예: Rebellions Connectivity = L2+L3, XCENA Device Runtime = L2+L4)는 한쪽에만 들어갔다. 본문에서는 관련 레이어에 함께 언급했다.
- 키워드 빈도는 정규식 매칭이라 "performance", "LLM"처럼 회사 소개 문구에 섞인 단어는 과대 집계된다. 표의 "공통 필수"는 숫자가 아니라 자격요건 원문을 직접 읽고 골랐다.
- L0 하드웨어와 L6/L7·QA·FAE 섹션은 같은 데이터를 서브에이전트가 1차 정리하고 본문에 합쳤다.
- 공고는 2026-12-13 기준 공개분이다. BOS 공식 페이지, Panmnesia 공식 도메인 등 "확인 못 함" 항목은 README §2에 있다.
