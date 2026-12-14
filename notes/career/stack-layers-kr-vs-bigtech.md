# 국내외 AI 가속기·시스템 스택 세부 레이어 지도 — 국내 NPU 11개사 vs 빅테크 8개사

- **확인 날짜**: 2026-12-13 (공고 원문 수집일과 같음)
- **데이터**: 국내 NPU 스타트업 기술직 215건(본문 전부) + 빅테크 981건(본문) + 빅테크 2119건(제목·팀만 있는 목록). 사내 IT·영업·인재풀 공고는 뺐다.
- **원천 문서**: 국내 원문은 [[npu-company-jd/README]], 국내 레이어별 상세 요구는 [[common-stack-requirements]], 빅테크 원문·인덱스는 [[bigtech-jd/README]]. 각 공고 링크는 공식 채용 페이지다.
- **목적**: 회사별이 아니라 스택 레이어별로, 그 레이어를 국내와 해외가 각각 얼마나·어떤 요구로 뽑는지 한 장에 놓는다. 사용자 공부 축(Linux 커널 NVMe/blk-mq·PCIe·SR-IOV/QEMU·SPDK·GPU-NVMe 직접 I/O)에서 각 레이어까지의 거리와 대비 방법을 함께 적는다.
- **후속 문서**: 클라우드 I/O 가상화 스택(Nitro형)만 9개 층으로 다시 나눠 요건을 분석하고 학습 로드맵을 붙인 문서는 [[nitro-io-stack-jd-roadmap]].

## 0. 읽는 법

- 레이어는 10개 군(L8 서비스 → L0 시스템 HW, 횡단 X) 36개 세부 레이어로 나눴다. 기존 [[common-stack-requirements]]의 L0~L7 구분을 더 잘게 쪼갠 것이다. 번호가 클수록 사용자(모델·서비스)에 가깝고 작을수록 하드웨어에 가깝다.
- 각 공고는 제목 규칙으로 먼저 분류하고, 제목이 "Senior Software Engineer"처럼 일반적이면 팀명과 본문 키워드 점수로 정했다. 본문이 없는 빅테크 목록 공고는 제목·팀만으로 정했으므로 오차가 더 크다.
- **건수는 채용 규모가 아니다.** 빅테크는 회사당 본문 150건 상한 안에서 커널·드라이버·펌웨어·시스템SW를 먼저 실었다. 그래서 빅테크 실리콘(RTL·DV·PD) 직무는 대부분 "목록" 열에 있고, 모델 연구·웹 SWE는 수집 대상이 아니었다. 비교는 "같은 레이어 안에서 무엇을 요구하는가"에 쓰고, 레이어 간 크기 비교에는 쓰지 않는다.
- 키워드 표의 %는 그 레이어 본문 수록 공고 중 해당 키워드가 제목·본문에 한 번이라도 나온 비율이다. "신뢰성(reliab*)"·"보안(secur*)"은 회사 소개·EEO 문구에도 걸려 해외 쪽이 부풀려진다. 표에서는 빼고 서술에서만 참고했다.
- 관심 거리: ★★★ 공부 축과 직접 일치 / ★★ 인접(한 단계 확장) / ★ 거리 있음.

## 1. 전체 지도

```
            국내(본문)  해외(본문+목록)
── L8 서비스·플랫폼 ──────────────────────────────────
  L8.1  ★   추론 서빙·LLM 서빙 엔진                      3    36+16 
  L8.2  ★   클러스터·플릿·ML 인프라(K8s·스케줄러·SRE·HPC)     8    71+71 
  L8.3  ★★  분산 스토리지 서비스(블록·파일·오브젝트)              0    23+6  
── L7 모델·프레임워크 ────────────────────────────────
  L7.1  ★   AI 모델·알고리즘·경량화(양자화)                 13     6+39 
  L7.2  ★   학습 프레임워크·분산 학습·성능 엔지니어링              0    25+30 
── L6 컴파일러 ────────────────────────────────────────
  L6.1  ★   그래프·프론트엔드 컴파일러(MLIR·XLA·TVM)         8    25+36 
  L6.2  ★   백엔드 컴파일러·코드 생성(LLVM·ISA)             0     1+5  
── L5 런타임·라이브러리 ──────────────────────────────
  L5.1  ★★★ 디바이스 런타임·드라이버 유저스페이스                 4    16+16 
  L5.2  ★   연산 커널·수학 라이브러리(CUDA·Triton)          7     8+7  
  L5.3  ★   SDK·툴체인·프로파일러·개발자 도구                 8     2+5  
── L4 통신·네트워크 ──────────────────────────────────
  L4.1  ★★  집합 통신(NCCL·MPI·collective)           1     6+3  
  L4.2  ★★★ RDMA·NIC·DPU/SmartNIC 소프트웨어          2    33+15 
  L4.3  ★   네트워크 데이터 플레인·스위치 NOS·클라우드/위성 네트워크    1    64+45 
  L4.4  ★★  스케일업 패브릭·CXL·칩렛·광 인터커넥트              4    14+15 
── L3 커널·OS ──────────────────────────────────────
  L3.1  ★★★ 가속기·GPU 커널 드라이버(PCIe 디바이스)           7    17+4  
  L3.2  ★★★ 스토리지 I/O 스택(NVMe·블록·파일시스템·SSD SW)    1     9+9  
  L3.3  ★★★ 가상화·하이퍼바이저(KVM·VFIO·SR-IOV·vGPU)     0    60+40 
  L3.4  ★★  커널 코어·OS 플랫폼(Linux/RTOS OS)          2    39+6  
  L3.5  ★★  호스트 시스템SW·관리 평면·RAS·헬스              14    30+158
── L2 펌웨어 ──────────────────────────────────────────
  L2.1  ★★  부트·보안 부트·UEFI·신뢰 루트                  0     3+1  
  L2.2  ★★  SoC·디바이스 펌웨어·RTOS                    8    95+24 
  L2.3  ★★  플랫폼·BMC 펌웨어(Redfish·BIOS)            0     4+0  
  L2.4  ★   BSP·임베디드 Linux·차량/엣지 플랫폼             1    26+33 
── L1 실리콘 ──────────────────────────────────────────
  L1.1  ★   칩·시스템 아키텍처·성능 모델링                   11    52+189
  L1.2  ★   RTL·IP 설계(NPU·CPU·NoC)              26    40+173
  L1.3  ★   설계 검증(DV)·에뮬레이션                     13    23+266
  L1.4  ★   DFT·PD·STA·CAD·EDA                   5     6+255
  L1.5  ★   아날로그·SerDes·PHY·메모리 인터페이스           11    31+112
  L1.6  ★   패키징·소재·공정                            0     3+30 
── L0 시스템 HW ────────────────────────────────────
  L0.1  ★   보드·서버 HW·SI/PI                      10    38+175
  L0.2  ★   랙·전력·열·데이터센터 HW                      4     9+19 
── 횡단 ──────────────────────────────────────────────────
  X.1   ★★  포스트실리콘·시스템 검증·제조 테스트                 9    79+137
  X.2   ★   SW QA·테스트 자동화·CI                     9     7+34 
  X.3   ★   보안(HW·호스트·플랫폼)                       4    26+19 
  X.4   ★   FAE·솔루션 아키텍트·고객 엔지니어링               20     7+6  
  X.5   ★   엔지니어링 매니저·기술 PM                      1    47+120
```

데이터·명령 흐름으로 보면: L8 서빙·스토리지 서비스 → L7 프레임워크 → L6 컴파일러가 만든 명령 스트림 → L5 런타임이 큐에 넣음 → L3 커널 드라이버가 PCIe doorbell·DMA로 디바이스에 전달 → L2 디바이스 펌웨어가 연산 코어·DMA 엔진에 분배 → L1 실리콘 → L0 보드·랙. L4 통신·네트워크는 이 축을 칩 밖(카드·노드·랙 사이)으로 늘린 것이다. 사용자의 NVMe 공부는 L5(SPDK 유저스페이스 드라이버) ~ L3(커널 드라이버·블록 계층) ~ L2(디바이스 쪽 큐) 경계에 걸쳐 있다.

## 2. 레이어별 건수와 주 채용사

| 레이어 | 이름 | 관심 | 국내 | 국내 주 채용사 | 해외 본문 | 해외 목록 | 해외 주 채용사 | 연차 중앙값(국내/해외) |
|---|---|---|---|---|---|---|---|---|
| L8.1 | 추론 서빙·LLM 서빙 엔진 | ★ | 3 | FuriosaAI 1, Rebellions 1, Dnotitia 1 | 36 | 16 | Microsoft 10, NVIDIA 7, Amazon 6, Apple 4 | 3 / 4 |
| L8.2 | 클러스터·플릿·ML 인프라(K8s·스케줄러·SRE·HPC) | ★ | 8 | FuriosaAI 2, MangoBoost 2, DEEPX 1, HyperAccel 1 | 71 | 71 | Google 24, Microsoft 16, OpenAI 11, SpaceX 8 | 3 / 6 |
| L8.3 | 분산 스토리지 서비스(블록·파일·오브젝트) | ★★ | 0 | - | 23 | 6 | Microsoft 12, NVIDIA 7, Amazon 1, Google 1 | - / 5 |
| L7.1 | AI 모델·알고리즘·경량화(양자화) | ★ | 13 | DEEPX 6, FuriosaAI 4, Mobilint 2, MangoBoost 1 | 6 | 39 | NVIDIA 3, Microsoft 2, Google 1 | 3 / 4 |
| L7.2 | 학습 프레임워크·분산 학습·성능 엔지니어링 | ★ | 0 | - | 25 | 30 | Microsoft 9, Amazon 4, Google 3, Apple 3 | - / 5 |
| L6.1 | 그래프·프론트엔드 컴파일러(MLIR·XLA·TVM) | ★ | 8 | FuriosaAI 3, Rebellions 1, DEEPX 1, HyperAccel 1 | 25 | 36 | Google 7, Amazon 6, NVIDIA 6, Microsoft 4 | 3 / 5 |
| L6.2 | 백엔드 컴파일러·코드 생성(LLVM·ISA) | ★ | 0 | - | 1 | 5 | NVIDIA 1 | - / 4 |
| L5.1 | 디바이스 런타임·드라이버 유저스페이스 | ★★★ | 4 | Rebellions 1, DEEPX 1, HyperAccel 1, XCENA 1 | 16 | 16 | NVIDIA 6, OpenAI 5, Amazon 3, Google 1 | 4 / 5 |
| L5.2 | 연산 커널·수학 라이브러리(CUDA·Triton) | ★ | 7 | FuriosaAI 2, XCENA 2, Rebellions 1, HyperAccel 1 | 8 | 7 | Amazon 4, NVIDIA 2, xAI 2 | 3 / 5 |
| L5.3 | SDK·툴체인·프로파일러·개발자 도구 | ★ | 8 | Mobilint 2, Rebellions 1, HyperAccel 1, MangoBoost 1 | 2 | 5 | Amazon 1, NVIDIA 1 | 4 / 7.5 |
| L4.1 | 집합 통신(NCCL·MPI·collective) | ★★ | 1 | Rebellions 1 | 6 | 3 | Amazon 3, NVIDIA 1, Microsoft 1, OpenAI 1 | 5 / 3.5 |
| L4.2 | RDMA·NIC·DPU/SmartNIC 소프트웨어 | ★★★ | 2 | Rebellions 1, MangoBoost 1 | 33 | 15 | Amazon 18, NVIDIA 12, Microsoft 2, xAI 1 | 6.5 / 5 |
| L4.3 | 네트워크 데이터 플레인·스위치 NOS·클라우드/위성 네트워크 | ★ | 1 | MangoBoost 1 | 64 | 45 | SpaceX 21, Apple 11, Microsoft 10, Amazon 9 | - / 4 |
| L4.4 | 스케일업 패브릭·CXL·칩렛·광 인터커넥트 | ★★ | 4 | Rebellions 2, FuriosaAI 1, XCENA 1 | 14 | 15 | Amazon 4, Microsoft 4, SpaceX 3, NVIDIA 2 | 5 / 5 |
| L3.1 | 가속기·GPU 커널 드라이버(PCIe 디바이스) | ★★★ | 7 | Rebellions 2, DEEPX 2, FuriosaAI 1, HyperAccel 1 | 17 | 4 | Apple 8, NVIDIA 4, Google 2, Amazon 1 | 3 / 8 |
| L3.2 | 스토리지 I/O 스택(NVMe·블록·파일시스템·SSD SW) | ★★★ | 1 | XCENA 1 | 9 | 9 | Amazon 8, NVIDIA 1 | 3 / 5 |
| L3.3 | 가상화·하이퍼바이저(KVM·VFIO·SR-IOV·vGPU) | ★★★ | 0 | - | 60 | 40 | Amazon 42, NVIDIA 7, Google 4, Microsoft 4 | - / 5 |
| L3.4 | 커널 코어·OS 플랫폼(Linux/RTOS OS) | ★★ | 2 | DEEPX 1, Mobilint 1 | 39 | 6 | Apple 20, Microsoft 5, Amazon 3, NVIDIA 3 | 4 / 4.5 |
| L3.5 | 호스트 시스템SW·관리 평면·RAS·헬스 | ★★ | 14 | Rebellions 3, DEEPX 3, Panmnesia 2, FuriosaAI 1 | 30 | 158 | NVIDIA 8, Apple 8, Microsoft 5, Google 4 | 5 / 5 |
| L2.1 | 부트·보안 부트·UEFI·신뢰 루트 | ★★ | 0 | - | 3 | 1 | NVIDIA 2, Microsoft 1 | - / 12 |
| L2.2 | SoC·디바이스 펌웨어·RTOS | ★★ | 8 | FuriosaAI 2, Rebellions 2, DEEPX 1, HyperAccel 1 | 95 | 24 | Apple 29, Amazon 19, SpaceX 14, NVIDIA 11 | 10 / 4 |
| L2.3 | 플랫폼·BMC 펌웨어(Redfish·BIOS) | ★★ | 0 | - | 4 | 0 | Google 2, Apple 1, OpenAI 1 | - / 7 |
| L2.4 | BSP·임베디드 Linux·차량/엣지 플랫폼 | ★ | 1 | DEEPX 1 | 26 | 33 | SpaceX 17, NVIDIA 7, Microsoft 1, OpenAI 1 | 3 / 2 |
| L1.1 | 칩·시스템 아키텍처·성능 모델링 | ★ | 11 | FuriosaAI 3, Rebellions 2, Mobilint 2, Dnotitia 2 | 52 | 189 | NVIDIA 21, Microsoft 12, Google 11, Apple 4 | 3 / 8 |
| L1.2 | RTL·IP 설계(NPU·CPU·NoC) | ★ | 26 | DEEPX 10, Rebellions 4, XCENA 4, HyperAccel 2 | 40 | 173 | SpaceX 14, Microsoft 10, OpenAI 8, Google 6 | 3 / 4 |
| L1.3 | 설계 검증(DV)·에뮬레이션 | ★ | 13 | FuriosaAI 2, Rebellions 2, DEEPX 2, HyperAccel 2 | 23 | 266 | Microsoft 12, NVIDIA 5, Apple 4, SpaceX 2 | 3 / 3 |
| L1.4 | DFT·PD·STA·CAD·EDA | ★ | 5 | Rebellions 3, DEEPX 1, Panmnesia 1 | 6 | 255 | Google 2, SpaceX 2, NVIDIA 1, OpenAI 1 | 3 / 8 |
| L1.5 | 아날로그·SerDes·PHY·메모리 인터페이스 | ★ | 11 | OPENEDGES 7, DEEPX 2, XCENA 1, Panmnesia 1 | 31 | 112 | SpaceX 23, Apple 3, Google 2, Microsoft 2 | 5 / 5 |
| L1.6 | 패키징·소재·공정 | ★ | 0 | - | 3 | 30 | NVIDIA 1, Apple 1, SpaceX 1 | - / 5 |
| L0.1 | 보드·서버 HW·SI/PI | ★ | 10 | FuriosaAI 2, DEEPX 2, Panmnesia 2, HyperAccel 1 | 38 | 175 | Amazon 12, Microsoft 7, Google 5, SpaceX 5 | 5 / 4 |
| L0.2 | 랙·전력·열·데이터센터 HW | ★ | 4 | FuriosaAI 4 | 9 | 19 | Apple 8, Google 1 | - / 7.5 |
| X.1 | 포스트실리콘·시스템 검증·제조 테스트 | ★★ | 9 | FuriosaAI 6, Rebellions 1, DEEPX 1, XCENA 1 | 79 | 137 | SpaceX 31, Google 24, Apple 9, NVIDIA 7 | 5 / 4 |
| X.2 | SW QA·테스트 자동화·CI | ★ | 9 | FuriosaAI 3, Mobilint 2, XCENA 2, DEEPX 1 | 7 | 34 | Apple 7 | 5 / 5 |
| X.3 | 보안(HW·호스트·플랫폼) | ★ | 4 | Rebellions 1, Mobilint 1, XCENA 1, Dnotitia 1 | 26 | 19 | Apple 11, Google 3, Microsoft 3, OpenAI 3 | 3 / 5 |
| X.4 | FAE·솔루션 아키텍트·고객 엔지니어링 | ★ | 20 | DEEPX 6, FuriosaAI 3, XCENA 3, Mobilint 2 | 7 | 6 | NVIDIA 6, OpenAI 1 | 3 / 5 |
| X.5 | 엔지니어링 매니저·기술 PM | ★ | 1 | DEEPX 1 | 47 | 120 | Google 25, NVIDIA 8, Apple 8, Microsoft 3 | 3 / 8 |

## 3. 세부 레이어 상세

### 3.1 L8 서비스·플랫폼

#### L8.1 추론 서빙·LLM 서빙 엔진 ★

- **정의**: 학습된 LLM을 받아 요청을 배치·스케줄링하고 KV 캐시를 관리하며 토큰을 생성하는 서빙 엔진(vLLM·SGLang·TensorRT-LLM·Dynamo)과 그 플랫폼이다.
- **국내 (3건)**: FuriosaAI LLM Serving Production, Rebellions LLM Serving Ecosystem, Dnotitia LLM Engineer 3건. 자사 NPU를 vLLM 백엔드로 붙이고 고객 환경에 배포하는 일이 중심이다. Python·PyTorch·Kubernetes 기반에, NPU 런타임 API를 이해할 것을 요구한다.
- **해외 (본문 36건 + 목록 16건)**: Microsoft(CoreAI Inference & Serving), NVIDIA(Dynamo, Triton Inference Server), Amazon(Neuron Inference), Apple(Private Cloud Compute 파운데이션 모델 추론), Google(Gemini Inference, GKE AI 추론), xAI(RL Inference), OpenAI(Model Serving Platform) 36건. 키워드는 성능(97%), 대규모 운영(53%), CUDA/Triton 커널(44%), 분산 시스템이다.
- **차이**: 국내는 "우리 칩을 vLLM에 붙이기"이고 해외는 "수만 GPU 위에서 지연·비용 최적화"다. 해외는 disaggregated prefill/decode, KV 캐시 오프로드·전송, 멀티클라우드 라우팅까지 다룬다.
- **연차 중앙값**: 국내 3년 (1건 기준) · 해외 4년 (25건 기준)
- **사용자 관점**: KV 캐시가 GPU HBM → 호스트 DRAM → NVMe/스토리지로 내려가는 경로(NVIDIA Dynamo KV offload, "storage-backed KV caching")는 GPU-NVMe 직접 I/O 공부와 맞닿는다. 서빙 엔진 내부는 mini-vllm 수준으로 이해해 두면 충분하다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Python | 3 (100%) | 26 (72%) |
| CUDA/GPU | 3 (100%) | 28 (78%) |
| vLLM/serving | 3 (100%) | 31 (86%) |
| LLM | 3 (100%) | 31 (86%) |
| Kubernetes/Docker | 3 (100%) | 9 (25%) |
| performance/profiling | 1 (33%) | 35 (97%) |
| C++ | 2 (67%) | 30 (83%) |
| Rust | 2 (67%) | 11 (31%) |
| Linux | 2 (67%) | 2 (6%) |
| CI/CD | 2 (67%) | 4 (11%) |
| fleet/at scale | 0 (0%) | 19 (53%) |
| Triton/kernel DSL | 0 (0%) | 16 (44%) |

국내 공고: [FuriosaAI Production Engineer, LLM Serving](https://furiosa.ai/careers?gh_jid=4006969201); [Rebellions LLM Serving Ecosystem Engineer (NPU Software Stack)](https://rebellions.career.greetinghr.com/ko/o/242375); [Dnotitia (AI) LLM Engineer](https://dno.career.greetinghr.com/ko/o/245973)

해외 대표 공고: [Amazon Software Development Engineer, AI/ML, AWS Neuron, Model Inference](https://www.amazon.jobs/en/jobs/10627458/software-development-engineer-ai-ml-aws-neuron-model-inference); [NVIDIA Principal Architect, AI Inference Networking - NIXL and Dynamo](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Principal-Architect--AI-Inference-Networking---NIXL-and-Dynamo_JR2026235); [Google Principal Engineer, GKE Platform for AI Inference Workloads](https://www.google.com/about/careers/applications/jobs/results/95661198095065798-principal-engineer-gke-platform-for-ai-inference-workloads); [Microsoft Research Intern - AI Serving Systems and Hardware - Microsoft Research](https://apply.careers.microsoft.com/careers/job/1970393557076203); [Apple Engineering Manager, Private Cloud Compute Inference Routing](https://jobs.apple.com/en-us/details/200695783/engineering-manager-private-cloud-compute-inference-routing); [OpenAI Principal Software Engineer, Model Serving Platform (Performance)](https://jobs.ashbyhq.com/openai/afbb911e-31db-4cfc-959a-87bbe8912f09); [xAI Model Engineer, RL Inference](https://boards.greenhouse.io/spacex/jobs/8946296002?gh_jid=8946296002); [Amazon Software Engineer II - AI/ML, Neuron Inference, Neuron Inference](https://www.amazon.jobs/en/jobs/10588736/software-engineer-ii-ai-ml-neuron-inference-neuron-inference); [NVIDIA Software Engineering Intern, AI Inference Systems - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Software-Engineering-Intern--AI-Inference-Systems---Summer-2027_JR2030447); [Google Senior Software Engineer, Gemini Inference](https://www.google.com/about/careers/applications/jobs/results/138207750793372358-senior-software-engineer-gemini-inference) 외 26건

#### L8.2 클러스터·플릿·ML 인프라(K8s·스케줄러·SRE·HPC) ★

- **정의**: GPU/가속기 클러스터를 운영하는 소프트웨어다. 작업 스케줄러, Kubernetes 오퍼레이터, 플릿 관리, 장애 탐지·자동 복구, SRE, HPC 환경, 빌드·릴리스 인프라가 여기에 속한다.
- **국내**: 8건(FuriosaAI Build/Release·SRE, MangoBoost Cloud Platform·DC Operations, HyperAccel LLMOps, XCENA KV Cache Infra, Dnotitia Infra & AI Platform, DEEPX DevOps). 사내 개발·검증 인프라와 고객 PoC 클러스터 운영 비중이 크다.
- **해외**: 71건(본문)+71건(목록). Google 24(AI/ML 인프라·TPU 플릿), Microsoft 16(AI Infra·Azure HPC·Fleet Infrastructure), OpenAI 11(Fleet/Compute/Supercomputing), SpaceX 8. 신뢰성(83%), 대규모 운영(65%), 석·박사(56%), 설계 문서·협업(49%)이 두드러진다.
- **차이**: 해외는 하드웨어 상태(헬스)·전력·장애 데이터를 플릿 단위로 모아 자동으로 판단하는 소프트웨어를 따로 뽑는다(OpenAI Hardware Health, Google Pod Health, Microsoft HW/SW in Fleet Infrastructure). 국내는 이 규모가 아직 없다.
- **연차 중앙값**: 국내 3년 (5건 기준) · 해외 6년 (57건 기준)
- **사용자 관점**: telemetryd(eBPF 기반 관측) 경험을 "노드 단위 텔레메트리 → 플릿 단위 헬스"로 확장해 서술할 수 있다. Kubernetes 기초는 어느 쪽이든 기본기다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 4 (50%) | 55 (77%) |
| LLM | 6 (75%) | 7 (10%) |
| fleet/at scale | 0 (0%) | 46 (65%) |
| CUDA/GPU | 5 (62%) | 31 (44%) |
| Kubernetes/Docker | 5 (62%) | 23 (32%) |
| distributed systems | 2 (25%) | 40 (56%) |
| Ph.D./MS | 0 (0%) | 40 (56%) |
| C++ | 2 (25%) | 37 (52%) |
| Python | 4 (50%) | 37 (52%) |
| vLLM/serving | 4 (50%) | 13 (18%) |
| telemetry/observability | 4 (50%) | 34 (48%) |
| design doc/cross-team | 0 (0%) | 35 (49%) |

국내 공고: [FuriosaAI Software Engineer, Build Systems & Release Infrastructure](https://furiosa.ai/careers?gh_jid=4006986201); [FuriosaAI Software Engineer, Site Reliability Engineer](https://furiosa.ai/careers?gh_jid=4005786201); [DEEPX (SW) DevOps Engineer](https://deepx.career.greetinghr.com/ko/o/114808); [HyperAccel LLMOps Engineer](https://hyperaccel.career.greetinghr.com/ko/o/246128); [MangoBoost Cloud Platform Software Engineer(AI Infrastructure)](https://mangoboost.career.greetinghr.com/ko/o/225085); [MangoBoost Infrastructure Engineer(Data Center Operations)](https://mangoboost.career.greetinghr.com/ko/o/236376); [XCENA (SW) KV 캐시 인프라 소프트웨어 엔지니어 (Software Engineer, KV Cache Infrastructure)](https://xcena.career.greetinghr.com/ko/o/224146); [Dnotitia Infra & AI Platform Engineer](https://dno.career.greetinghr.com/ko/o/242924)

해외 대표 공고: [Amazon Senior Cloud Hardware Development Engineer, Network Product Development](https://www.amazon.jobs/en/jobs/10621677/senior-cloud-hardware-development-engineer-network-product-development); [Google Software Engineer III, Datapath, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/115717527136281286-software-engineer-iii-datapath-google-cloud); [Microsoft Principal Software Engineer - Cloud Infrastructure & AI Systems](https://apply.careers.microsoft.com/careers/job/1970393557053972); [Apple Cloud Network Platform Software Engineer](https://jobs.apple.com/en-us/details/200652884/cloud-network-platform-software-engineer); [OpenAI Software Engineer, CI/CD & ML Infrastructure](https://jobs.ashbyhq.com/openai/a5dd77a2-9ab1-4165-98aa-c7bb0260985b); [SpaceX Satellite Systems Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8751097002?gh_jid=8751097002); [xAI Sr. Software Engineer, Platform Infrastructure](https://boards.greenhouse.io/spacex/jobs/8946103002?gh_jid=8946103002); [Amazon Principal Engineer & Senior Principal Engineer, AWS Infrastructure Services](https://www.amazon.jobs/en/jobs/10579188/principal-engineer-senior-principal-engineer-aws-infrastructure-services); [Google Staff Software Engineer, Google Cloud Compute Infrastructure](https://www.google.com/about/careers/applications/jobs/results/127023710715421382-staff-software-engineer-google-cloud-compute-infrastructure); [Microsoft Principal Software Engineer - HW/SW in Fleet Infrastructure](https://apply.careers.microsoft.com/careers/job/1970393557046033) 외 61건

#### L8.3 분산 스토리지 서비스(블록·파일·오브젝트) ★★

- **정의**: 블록·파일·오브젝트 스토리지를 서비스로 제공하는 분산 시스템이다. 클라우드 블록 스토리지, 병렬 파일시스템(Lustre·WEKA·VAST), 오브젝트 스토어(S3급), 데이터 이동·복제·수명주기 관리, AI 학습/추론용 데이터 경로가 포함된다.
- **국내 (0건)**: 국내 NPU 11개사 공고에는 없다. (스토리지 서비스는 NPU 스타트업의 사업 범위 밖이다.)
- **해외**: 23건. NVIDIA DGX Cloud 스토리지(Distinguished Engineer, Principal Storage SW, Object Storage, Storage Production), Microsoft Azure Storage·Blob·Storage Infrastructure(12건), Google AI Storage Infrastructure, OpenAI Compute-Storage(Rust·Kubernetes), xAI Real-Time Storage, Amazon Annapurna Storage. 성능(91%), 신뢰성(83%), 관측성(78%), 블록·파일시스템(57%), on-call(35%).
- **차이**: 해외에만 있는 레이어다. 요구는 "분산 시스템 설계 + 스토리지 데이터패스 성능"이고, 일부(Microsoft "storage datapath performance, memory management, or device virtualization", NVIDIA "Linux kernel internals, Filesystem, Object storage")는 커널·디바이스 지식을 직접 적는다.
- **연차 중앙값**: 국내 명시 없음 · 해외 5년 (21건 기준)
- **사용자 관점**: NVMe/blk-mq 분석은 이 레이어의 "아래쪽 절반"이다. 위쪽 절반(복제·일관성·메타데이터·장애 복구)은 갭이므로 분산 스토리지 기본(Ceph·DAOS 구조, 오브젝트 스토어 설계)을 보충하면 NVIDIA·Microsoft 스토리지 공고의 서류 기준에 가까워진다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 0 (0%) | 21 (91%) |
| telemetry/observability | 0 (0%) | 18 (78%) |
| C++ | 0 (0%) | 17 (74%) |
| fleet/at scale | 0 (0%) | 17 (74%) |
| C | 0 (0%) | 15 (65%) |
| Ph.D./MS | 0 (0%) | 15 (65%) |
| Python | 0 (0%) | 14 (61%) |
| block/filesystem | 0 (0%) | 13 (57%) |
| distributed systems | 0 (0%) | 12 (52%) |
| design doc/cross-team | 0 (0%) | 10 (43%) |
| object storage | 0 (0%) | 9 (39%) |
| CUDA/GPU | 0 (0%) | 9 (39%) |

해외 대표 공고: [Amazon Software Development Engineer — Storage](https://www.amazon.jobs/en/jobs/10554947/software-development-engineer-storage); [NVIDIA Senior Software Engineer, AI Storage Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Storage-Infrastructure_JR2031191); [Google Senior Software Engineer, AI Storage Infrastructure](https://www.google.com/about/careers/applications/jobs/results/84410790034973382-senior-software-engineer-ai-storage-infrastructure); [Microsoft Senior Software Engineer - Azure Core](https://apply.careers.microsoft.com/careers/job/1970393557026909); [OpenAI Software Engineer, Compute - Storage](https://jobs.ashbyhq.com/openai/7649205e-20dc-4bb4-9358-69474a851132); [xAI Sr. Software Engineer, Real-Time Storage](https://boards.greenhouse.io/spacex/jobs/8946235002?gh_jid=8946235002); [NVIDIA Distinguished Engineer, Storage – AI Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Storage---AI-Cloud_JR2018037); [Microsoft Principal Software Engineer, Storage Infrastructure](https://apply.careers.microsoft.com/careers/job/1970393557024780); [NVIDIA Senior Storage Production Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Production-Engineer---DGX-Cloud_JR2019643); [Microsoft Software Engineer II](https://apply.careers.microsoft.com/careers/job/1970393557055807) 외 13건

### 3.2 L7 모델·프레임워크

#### L7.1 AI 모델·알고리즘·경량화(양자화) ★

- **정의**: 모델 자체를 다룬다. 모델 경량화·양자화, NPU용 모델 최적화, 에이전트·응용 개발, AI 연구가 여기에 속한다.
- **국내**: 13건(DEEPX 모델 최적화·응용 6, FuriosaAI AI Research·Agent 4, Mobilint 2, MangoBoost 1). 양자화(54%), LLM(85%), PyTorch(69%)가 중심이다. 엣지 NPU 회사는 "우리 칩에서 정확도 손실 없이 돌리기"가 핵심 과제다.
- **해외**: 본문 6건(Microsoft Maia Model Enablement, NVIDIA DLA·연구, Google ML 성능) + 목록 39건. 이번 수집은 모델 연구 직무를 일부러 뺐기 때문에 실제 채용 규모보다 훨씬 적게 잡혔다.
- **차이**: 국내는 양자화·컴파일러 친화 모델 변환이 직무 이름으로 따로 있고, 해외는 "새 칩에 모델 올리기(Model Enablement)"가 런타임·컴파일러 팀 안에 있다.
- **연차 중앙값**: 국내 3년 (9건 기준) · 해외 4년 (5건 기준)
- **사용자 관점**: 관심 축과 거리가 멀다. 런타임·드라이버 면접에서 "INT8/FP8 양자화가 메모리 대역폭 요구를 얼마나 줄이는가" 정도만 설명할 수 있으면 된다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| LLM | 11 (85%) | 2 (33%) |
| performance/profiling | 8 (62%) | 5 (83%) |
| PyTorch | 9 (69%) | 3 (50%) |
| Python | 8 (62%) | 4 (67%) |
| Ph.D./MS | 6 (46%) | 4 (67%) |
| vLLM/serving | 7 (54%) | 2 (33%) |
| quantization | 7 (54%) | 0 (0%) |
| C++ | 6 (46%) | 3 (50%) |
| CUDA/GPU | 6 (46%) | 2 (33%) |
| Linux | 2 (15%) | 2 (33%) |
| bring-up | 0 (0%) | 2 (33%) |
| post-silicon/validation | 0 (0%) | 2 (33%) |

국내 공고: [FuriosaAI Algorithm - AI Research Engineer](https://furiosa.ai/careers?gh_jid=4005770201); [FuriosaAI Algorithm - AI Research Engineer Intern](https://furiosa.ai/careers?gh_jid=4005768201); [FuriosaAI Software Engineer, Agent System Developer](https://furiosa.ai/careers?gh_jid=4005370201); [FuriosaAI Software Engineer, Machine Learning Engineer (Agentic AI)](https://furiosa.ai/careers?gh_jid=4005371201); [DEEPX (SW) AI Agent Intergration](https://deepx.career.greetinghr.com/ko/o/166870); [DEEPX (SW_Entry-Level) Application Technology Development](https://deepx.career.greetinghr.com/ko/o/144276); [DEEPX (SW) Application Technology Development](https://deepx.career.greetinghr.com/ko/o/144275); [DEEPX (SW_Entry-Level) DNN Model Optimization Engineer](https://deepx.career.greetinghr.com/ko/o/122790); [DEEPX (SW) Generative AI Engineer](https://deepx.career.greetinghr.com/ko/o/114811); [DEEPX (SW) DNN Model Optimization Engineer](https://deepx.career.greetinghr.com/ko/o/114810); [Mobilint Applied AI Engineer (Senior)](https://mobilinthire.career.greetinghr.com/ko/o/246066); [Mobilint Deep Learning Research Engineer](https://mobilinthire.career.greetinghr.com/ko/o/69889) 외 1건

해외 대표 공고: [NVIDIA PhD Researcher Intern, World Foundation Models](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/PhD-Researcher-Intern--World-Foundation-Models_JR2028487); [Google Machine Learning Engineer III, Performance](https://www.google.com/about/careers/applications/jobs/results/128404207693636294-machine-learning-engineer-iii-performance); [Microsoft Principal Software Engineer - Maia Model Enablement](https://apply.careers.microsoft.com/careers/job/1970393556999270); [NVIDIA AI Research Scientist](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/AI-Research-Scientist_JR2028318); [Microsoft Senior Software Engineer - Maia Model Enablement](https://apply.careers.microsoft.com/careers/job/1970393556999273); [NVIDIA Senior System Software Engineer, Deep Learning Accelerator ](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--Deep-Learning-Accelerator-_JR2014631)

#### L7.2 학습 프레임워크·분산 학습·성능 엔지니어링 ★

- **정의**: PyTorch·JAX 같은 학습 프레임워크의 백엔드, 분산 학습(데이터·텐서·파이프라인 병렬), 학습 성능 엔지니어링이다.
- **국내 (0건)**: 전용 공고는 없다. 국내 NPU는 대부분 추론 칩이라 학습 프레임워크 직무가 거의 없고, 런타임·컴파일러 공고에 PyTorch 연동 요구로 흩어져 있다.
- **해외**: 25건. Microsoft AI Frameworks(AIFX) 9건, Amazon Neuron Training·Distributed Training 4, OpenAI Training Performance·Platform Systems 3, Google 3, Apple Server ML Frameworks·OS 성능 3, xAI RL Training Framework 2. C++(83%), 성능(88%), PyTorch(62%), collective(38%), JAX(33%).
- **차이**: 학습용 자체 칩(Trainium, Maia, TPU)을 가진 빅테크만 이 레이어를 크게 뽑는다. 국내와 가장 차이가 큰 레이어 중 하나다.
- **연차 중앙값**: 국내 명시 없음 · 해외 5년 (17건 기준)
- **사용자 관점**: 관심 축과 거리가 있다. 다만 학습 데이터 로딩(데이터셋 → 스토리지 → GPU) 병목은 GIDS·BaM 주제와 겹친다(OpenAI "Training Runtime, Data(set) Movement").

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 0 (0%) | 21 (84%) |
| C++ | 0 (0%) | 20 (80%) |
| design doc/cross-team | 0 (0%) | 18 (72%) |
| Python | 0 (0%) | 15 (60%) |
| PyTorch | 0 (0%) | 15 (60%) |
| CUDA/GPU | 0 (0%) | 11 (44%) |
| computer architecture | 0 (0%) | 11 (44%) |
| telemetry/observability | 0 (0%) | 11 (44%) |
| Ph.D./MS | 0 (0%) | 10 (40%) |
| C | 0 (0%) | 9 (36%) |
| NCCL/MPI/collective | 0 (0%) | 9 (36%) |
| distributed systems | 0 (0%) | 9 (36%) |

해외 대표 공고: [Amazon Sr. Software Engineer- AI/ML, AWS Neuron Distributed Training](https://www.amazon.jobs/en/jobs/10609943/sr-software-engineer-ai-ml-aws-neuron-distributed-training); [NVIDIA Senior Deep Learning Framework Communications Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Framework-Communications-Engineer_JR2011908); [Google Software Engineer, Machine Learning, Edge TPU](https://www.google.com/about/careers/applications/jobs/results/113835512195621574-software-engineer-machine-learning-edge-tpu); [Microsoft Senior and/or Principal Software Engineer - AI Frameworks](https://apply.careers.microsoft.com/careers/job/1970393557131993); [Apple Software Engineer - Private Cloud Compute, On-Device Client Frameworks](https://jobs.apple.com/en-us/details/200670286/software-engineer-private-cloud-compute-on-device-client-frameworks); [OpenAI Software Engineer, Platform Systems](https://jobs.ashbyhq.com/openai/4349f80b-3518-4e4d-b9eb-3e5e9b490cc7); [xAI Model Engineer, RL Training Framework](https://boards.greenhouse.io/spacex/jobs/8946298002?gh_jid=8946298002); [Amazon Software Engineer- AI/ML, Amazon Neuron Training](https://www.amazon.jobs/en/jobs/10570613/software-engineer-ai-ml-amazon-neuron-training); [Google Staff Software Engineer, Google Distributed Cloud AI Storage](https://www.google.com/about/careers/applications/jobs/results/141444309298619078-staff-software-engineer-google-distributed-cloud-ai-storage); [Microsoft Senior Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393557079391) 외 15건

### 3.3 L6 컴파일러

#### L6.1 그래프·프론트엔드 컴파일러(MLIR·XLA·TVM) ★

- **정의**: 모델 그래프를 받아 연산 융합·타일링·메모리 배치·스케줄링을 하고 칩이 실행할 코드로 바꾸는 ML 컴파일러다(MLIR·XLA·TVM·Triton 컴파일러).
- **국내**: 8건/6개사(FuriosaAI Front/Middle-end·AX, Rebellions, DEEPX, HyperAccel, Mobilint, XCENA). 스크래치패드(SRAM) 메모리 최적화, 컴파일러 파이프라인 전반, TVM/XLA/MLIR 중 하나의 내부 구조를 요구한다. 석사 필수(Rebellions)·우대가 많다.
- **해외**: 25건. Google XLA/TPU 컴파일러 7, Amazon Neuron 컴파일러 6, NVIDIA GPU/Triton/Rust GPU 컴파일러 6, Microsoft AI Compilers·Compute Graph Compiler 4, OpenAI TPU Compilers, Apple On-Device ML Compiler. MLIR/LLVM(64%), 오픈소스·업스트림(60%), JAX(32%).
- **차이**: 요구 내용은 국내외가 거의 같다. 해외는 오픈소스 업스트림(XLA·Triton·MLIR) 기여를 더 자주 적고, 연차를 명시한다(중앙값 5년).
- **연차 중앙값**: 국내 3년 (4건 기준) · 해외 5년 (22건 기준)
- **사용자 관점**: 관심 축에서 멀다. 런타임·드라이버 면접 대비로 "컴파일러 출력(명령 스트림) → 런타임 → 드라이버 큐" 흐름만 정리해 두면 된다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 4 (50%) | 25 (100%) |
| C++ | 5 (62%) | 19 (76%) |
| MLIR/LLVM | 4 (50%) | 16 (64%) |
| Ph.D./MS | 5 (62%) | 15 (60%) |
| upstream/open source | 1 (12%) | 15 (60%) |
| CUDA/GPU | 4 (50%) | 14 (56%) |
| Python | 4 (50%) | 10 (40%) |
| XLA/TVM | 4 (50%) | 9 (36%) |
| vLLM/serving | 4 (50%) | 5 (20%) |
| LLM | 4 (50%) | 5 (20%) |
| PyTorch | 2 (25%) | 9 (36%) |
| JAX | 0 (0%) | 8 (32%) |

국내 공고: [FuriosaAI Software Engineer, Compiler (AX Engineer)](https://furiosa.ai/careers?gh_jid=4005376201); [FuriosaAI Software Engineer, Compiler (Front-end)](https://furiosa.ai/careers?gh_jid=4005784201); [FuriosaAI Software Engineer, Compiler (Middle-end)](https://furiosa.ai/careers?gh_jid=4005530201); [Rebellions NPU Software Engineer - Compiler](https://rebellions.career.greetinghr.com/ko/o/72835); [DEEPX (SW) NPU (DL) Compiler](https://deepx.career.greetinghr.com/ko/o/114809); [HyperAccel Compiler Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/217305); [Mobilint NPU Compiler Engineer](https://mobilinthire.career.greetinghr.com/ko/o/67145); [XCENA (SW) 컴파일러 엔지니어 (Compiler Engineer)](https://xcena.career.greetinghr.com/ko/o/235024)

해외 대표 공고: [Amazon Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10570615/sr-machine-learning-compiler-engineer-iii-aws-neuron-annapurna-labs); [NVIDIA Senior Applied Research Engineer - Accelerator Programming Model and Compiler](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Applied-Research-Engineer---Accelerator-Programming-Model-and-Compiler_JR2022416); [Google Senior Software Engineer, DeepMind](https://www.google.com/about/careers/applications/jobs/results/139353118713225926-senior-software-engineer-deepmind); [Microsoft Research Intern - Compiler and Runtime Optimization of LLM Inference](https://apply.careers.microsoft.com/careers/job/1970393557132582); [Apple On-Device ML Compiler Engineer, Model Compilation](https://jobs.apple.com/en-us/details/200696080/on-device-ml-compiler-engineer-model-compilation); [OpenAI Software Engineer, TPU Compilers](https://jobs.ashbyhq.com/openai/0a6f6736-8743-4528-b17c-4e1f4f8ea45c); [Amazon Senior ML Compiler Engineer, Neuron](https://www.amazon.jobs/en/jobs/10566149/senior-ml-compiler-engineer-neuron); [NVIDIA Senior Compiler Engineer – GPU Compute](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---GPU-Compute_JR2023068); [Google Software Engineer III, XLA GPU, AI/ML](https://www.google.com/about/careers/applications/jobs/results/73859623051764422-software-engineer-iii-xla-gpu-ai-ml); [Microsoft Principal Software Engineer - Compute Graph Compiler](https://apply.careers.microsoft.com/careers/job/1970393557070151) 외 15건

#### L6.2 백엔드 컴파일러·코드 생성(LLVM·ISA) ★

- **정의**: LLVM 백엔드, 명령 선택, 레지스터 할당, 새 ISA용 코드 생성이다.
- **국내 (0건)**: 전용 공고는 없다. XCENA 컴파일러(RISC-V many-core LLVM 백엔드)가 사실상 이 레이어지만 제목 기준으로 L6.1에 들어갔다.
- **해외**: 본문 1건(NVIDIA GPU Code Generation for ML Inference) + 목록 5건. GPU 코드 생성은 NVIDIA 내부에 따로 큰 조직이 있다.
- **차이**: 표본이 작아 비교가 어렵다.
- **연차 중앙값**: 국내 명시 없음 · 해외 4년 (1건 기준)
- **사용자 관점**: 관심 축 밖이다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C++ | 0 (0%) | 1 (100%) |
| Python | 0 (0%) | 1 (100%) |
| CUDA/GPU | 0 (0%) | 1 (100%) |
| Triton/kernel DSL | 0 (0%) | 1 (100%) |
| MLIR/LLVM | 0 (0%) | 1 (100%) |
| PyTorch | 0 (0%) | 1 (100%) |
| JAX | 0 (0%) | 1 (100%) |
| vLLM/serving | 0 (0%) | 1 (100%) |
| LLM | 0 (0%) | 1 (100%) |
| quantization | 0 (0%) | 1 (100%) |
| performance/profiling | 0 (0%) | 1 (100%) |
| concurrency/lock | 0 (0%) | 1 (100%) |

해외 대표 공고: [NVIDIA Senior Software Engineer, GPU Code Generation for Machine Learning Inference](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--GPU-Code-Generation-for-Machine-Learning-Inference_JR2028415)

### 3.4 L5 런타임·라이브러리

#### L5.1 디바이스 런타임·드라이버 유저스페이스 ★★★

- **정의**: 드라이버 바로 위의 유저스페이스 계층이다. 디바이스 메모리 할당, 명령 제출·큐잉·의존성 추적·완료 처리, 스트림·이벤트 동기화, 멀티 디바이스 스케줄링을 맡는다. CUDA 런타임/UMD(User Mode Driver)가 대표 예다.
- **국내**: 4건(Rebellions Runtime, DEEPX NPU Runtime, HyperAccel Runtime, XCENA Device Runtime & SDK). C++(100%), 디바이스 드라이버 이해(75%), 동시성(75%), 메모리 관리(75%), PyTorch 연동(100%). HyperAccel은 "C/C++ 시스템 프로그래밍 · 컴퓨터 구조·Linux · 동시성"으로 요구를 정리했다.
- **해외**: 16건. NVIDIA CUDA UMD(GPU Kernel Scheduling, Graphs and GPU Sharing, Unified Memory, CUDA Chips) 6, OpenAI AI accelerator Runtime·Model Runtime·Training Runtime 5, Amazon Neuron Runtime·도구 3, Google DSP/HTP, Apple ML System Software. 동시성(62%), 드라이버(50%), 메모리 관리(50%), 인터럽트(31%), Rust(31%).
- **차이**: 해외는 "사이클 정확 시뮬레이터로 실리콘 전 개발"(OpenAI), "멀티 클라이언트 하드웨어 중재·QoS·크래시 복구"(Apple), "레지스터·DMA·커맨드 큐 같은 SW-HW 인터페이스"(Apple)처럼 하드웨어 경계 쪽 요구를 구체적으로 적는다. 국내는 PyTorch·vLLM 연동 같은 위쪽 요구가 더 많다.
- **연차 중앙값**: 국내 4년 (2건 기준) · 해외 5년 (11건 기준)
- **사용자 관점**: NVMe 제출/완료 큐(SQ/CQ, doorbell, 인터럽트 vs 폴링)와 SPDK 유저스페이스 드라이버 구조가 그대로 대응한다. BaM(GPU 스레드가 NVMe 큐를 직접 다루는 구조)은 "런타임이 큐를 직접 소유하는 설계"의 사례로 설명할 수 있다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C++ | 4 (100%) | 15 (94%) |
| PyTorch | 4 (100%) | 2 (12%) |
| C | 3 (75%) | 7 (44%) |
| Python | 3 (75%) | 5 (31%) |
| device driver | 3 (75%) | 8 (50%) |
| concurrency/lock | 3 (75%) | 10 (62%) |
| memory mgmt | 3 (75%) | 8 (50%) |
| performance/profiling | 2 (50%) | 11 (69%) |
| Linux | 2 (50%) | 6 (38%) |
| CUDA/GPU | 2 (50%) | 7 (44%) |
| debug tools | 2 (50%) | 2 (12%) |
| telemetry/observability | 0 (0%) | 7 (44%) |

국내 공고: [Rebellions NPU Software Engineer - Runtime](https://rebellions.career.greetinghr.com/ko/o/105478); [DEEPX (SW) NPU Runtime SW Engineer](https://deepx.career.greetinghr.com/ko/o/114815); [HyperAccel Runtime Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/210112); [XCENA (SW) System Software Engineer, Device Runtime & SDK](https://xcena.career.greetinghr.com/ko/o/110622)

해외 대표 공고: [Amazon Software Development Engineer, Neuron Developer Experiences Team](https://www.amazon.jobs/en/jobs/10609666/software-development-engineer-neuron-developer-experiences-team); [NVIDIA Developer Technology Engineer - Simulation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Developer-Technology-Engineer---HPC_JR2020295); [Google Software Engineer III, AI/ML, DSP/HTP Optimisation](https://www.google.com/about/careers/applications/jobs/results/105458081579573958-software-engineer-iii-ai-ml-dsp-htp-optimisation); [Apple Machine Learning System Software Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200686167/machine-learning-system-software-engineer-m-f-d); [OpenAI Software Engineer, AI accelerator Runtime](https://jobs.ashbyhq.com/openai/9248eab6-74e0-4940-98eb-ca09b17da532); [Amazon Sr. Software Development Engineer, Neuron Explorer](https://www.amazon.jobs/en/jobs/10586993/sr-software-development-engineer-neuron-explorer); [NVIDIA Principal Engineer, CUDA UMD - GPU Kernel Scheduling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Engineer--CUDA-UMD---Kernel-Scheduling_JR2014055); [OpenAI Software Engineer, Model Runtime](https://jobs.ashbyhq.com/openai/ec317080-e2d2-4a73-93e6-e0a9ae6fdf96); [Amazon Neuron Runtime Software Development Engineer , Neuron Runtime](https://www.amazon.jobs/en/jobs/10473201/neuron-runtime-software-development-engineer-neuron-runtime); [NVIDIA Senior Software Engineer CUDA UMD - GPU Kernel Scheduling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer-CUDA-UMD---GPU-Kernel-Scheduling_JR2024920) 외 6건

#### L5.2 연산 커널·수학 라이브러리(CUDA·Triton) ★

- **정의**: GEMM·attention 같은 연산을 칩에 맞게 손으로 최적화하는 커널과 수학 라이브러리다(CUDA 커널, Triton, NKI(Neuron Kernel Interface), 벡터 검색 라이브러리).
- **국내**: 7건(FuriosaAI Kernel Programming·Programming Model, Rebellions NPU Kernel, HyperAccel Compute Library, XCENA Vector Search·Data Analytics, Dnotitia Vector Library). Rust(57%, FuriosaAI), CUDA(71%).
- **해외**: 8건(Amazon NKI·ML Kernel Performance 4, NVIDIA GPU Kernel Optimization·Agentic Kernel 2, xAI Kernels/CUDA 2). 성능(88%), Triton(62%), PyTorch(50%).
- **차이**: 국내는 "커널 프로그래밍 모델(언어) 설계"까지 같은 팀이 하고, 해외는 커널 성능 최적화 전문 직무로 분리돼 있다.
- **연차 중앙값**: 국내 3년 (3건 기준) · 해외 5년 (8건 기준)
- **사용자 관점**: 관심 축 밖이다. roofline(연산량 대비 메모리 대역폭) 사고법만 공유된다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 3 (43%) | 7 (88%) |
| CUDA/GPU | 5 (71%) | 6 (75%) |
| Triton/kernel DSL | 1 (14%) | 5 (62%) |
| C++ | 4 (57%) | 4 (50%) |
| Rust | 4 (57%) | 0 (0%) |
| PyTorch | 1 (14%) | 4 (50%) |
| vLLM/serving | 3 (43%) | 1 (12%) |
| LLM | 3 (43%) | 2 (25%) |
| Ph.D./MS | 3 (43%) | 1 (12%) |
| Linux kernel | 2 (29%) | 3 (38%) |
| NCCL/MPI/collective | 0 (0%) | 3 (38%) |
| MLIR/LLVM | 1 (14%) | 3 (38%) |

국내 공고: [FuriosaAI Software Engineer, Kernel Programming](https://furiosa.ai/careers?gh_jid=4005375201); [FuriosaAI Software Engineer, Kernel Programming Model](https://furiosa.ai/careers?gh_jid=4005790201); [Rebellions NPU Software Engineer - Kernel](https://rebellions.career.greetinghr.com/ko/o/101166); [HyperAccel Sr. Compute Library Engineer(경력)](https://hyperaccel.career.greetinghr.com/ko/o/243536); [XCENA (SW) Software Engineer, Vector Search](https://xcena.career.greetinghr.com/ko/o/167324); [XCENA (SW) 데이터 분석 엔진 소프트웨어 엔지니어 (Software Engineer, Data Analytics Engine)](https://xcena.career.greetinghr.com/ko/o/110619); [Dnotitia (SW) Vector Library Engineer](https://dno.career.greetinghr.com/ko/o/199727)

해외 대표 공고: [Amazon ML Compiler Engineer, Neuron Kernel Interface](https://www.amazon.jobs/en/jobs/10582059/ml-compiler-engineer-neuron-kernel-interface); [NVIDIA Senior System Software Engineer, Agentic Kernel Development](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Kernel-Development_JR2025621); [xAI Software Engineer, Kernels/CUDA (C++)](https://boards.greenhouse.io/spacex/jobs/8946226002?gh_jid=8946226002); [Amazon Senior ML Kernel Performance Engineer](https://www.amazon.jobs/en/jobs/10526701/senior-ml-kernel-performance-engineer); [NVIDIA Senior Inference Engineer, GPU Kernel Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Inference-Engineer--GPU-Kernel-Optimization_JR2021962); [xAI Sr. Software Engineer, Kernels/CUDA (C++)](https://boards.greenhouse.io/spacex/jobs/8946231002?gh_jid=8946231002); [Amazon ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10526702/ml-kernel-performance-engineer-aws-neuron-annapurna-labs); [Amazon Sr. ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10523913/sr-ml-kernel-performance-engineer-aws-neuron-annapurna-labs)

#### L5.3 SDK·툴체인·프로파일러·개발자 도구 ★

- **정의**: SDK 패키징, 툴체인, 프로파일러, 시뮬레이터, 개발자 경험(DevEx) 도구다.
- **국내**: 8건(Rebellions SDK, Mobilint SDK·DevEx, HyperAccel Simulator, MangoBoost Design Automation, XCENA 성능 분석·개발자 도구, Dnotitia SDK, OPENEDGES NoC SW). 국내는 이 레이어를 별도 직무로 많이 뽑는다. CI/CD(38%).
- **해외**: 본문 2건(NVIDIA GPU Performance Profiling, Amazon Neuron SDK 수석) + 목록 5건. 빅테크는 이 일을 런타임·성능 팀 안에서 한다.
- **차이**: 국내 스타트업은 고객이 직접 쓰는 SDK 품질이 사업에 직결돼 독립 직무가 많다.
- **연차 중앙값**: 국내 4년 (4건 기준) · 해외 7.5년 (2건 기준)
- **사용자 관점**: HyperAccel Simulator(사이클 단위 C++ 칩 모델)는 gpgpu-sim 분석 경험이 직접 우대 근거가 된다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C | 4 (50%) | 2 (100%) |
| C++ | 7 (88%) | 2 (100%) |
| CUDA/GPU | 6 (75%) | 2 (100%) |
| performance/profiling | 3 (38%) | 2 (100%) |
| Python | 5 (62%) | 1 (50%) |
| Assembly | 0 (0%) | 1 (50%) |
| Linux | 4 (50%) | 1 (50%) |
| device driver | 1 (12%) | 1 (50%) |
| NCCL/MPI/collective | 0 (0%) | 1 (50%) |
| XLA/TVM | 1 (12%) | 1 (50%) |
| PyTorch | 2 (25%) | 1 (50%) |
| JAX | 1 (12%) | 1 (50%) |

국내 공고: [Rebellions NPU Software Engineer - SDK](https://rebellions.career.greetinghr.com/ko/o/72876); [HyperAccel Simulator Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/226842); [Mobilint Developer Experience Engineer (Senior)](https://mobilinthire.career.greetinghr.com/ko/o/246014); [Mobilint Software Engineer (NPU SDK)](https://mobilinthire.career.greetinghr.com/ko/o/67144); [MangoBoost Design Automation SW Engineer](https://mangoboost.career.greetinghr.com/ko/o/241158); [XCENA (SW) 시스템 소프트웨어 엔지니어 – 성능 분석 및 개발자 도구 (System Software Engineer, Performance & Developer Tools)](https://xcena.career.greetinghr.com/ko/o/224149); [Dnotitia (SW) SDK Engineer](https://dno.career.greetinghr.com/ko/o/234925); [OPENEDGES (Network-on-Chip) Software Engineer](https://openedges.careers.team/job-descriptions/MV0amvw0ZB)

해외 대표 공고: [Amazon Principal Engineer:  Annapurna Labs Training and Inference , Annapurna Labs, AWS Neuron SDK](https://www.amazon.jobs/en/jobs/10579186/principal-engineer-annapurna-labs-training-and-inference-annapurna-labs-aws-neuron-sdk); [NVIDIA Senior System Software Engineer, GPU Performance Profiling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-System-Software-Engineer--GPU-Performance-Profiling_JR2013302)

### 3.5 L4 통신·네트워크

#### L4.1 집합 통신(NCCL·MPI·collective) ★★

- **정의**: 여러 가속기 사이에서 all-reduce·all-gather 같은 집합 통신을 구현하는 라이브러리다(NCCL·RCCL·MPI·자체 CCL).
- **국내**: 1건(Rebellions CCL Engineer, 5년+석사). 링·트리 알고리즘, RDMA, NVLink급 scale-up, CXL까지 요구한다.
- **해외**: 6건(Amazon Neuron Collectives·Elastic Collectives 3, OpenAI Collective Communication, NVIDIA GPU Performance, Microsoft Azure Core). "RDMA로 분산 알고리즘을 짜 본 경험"(OpenAI), C++·CUDA.
- **차이**: 요구는 같다. 해외는 슈퍼컴퓨터 네트워크 시뮬레이션까지 맡는다(OpenAI).
- **연차 중앙값**: 국내 5년 (1건 기준) · 해외 3.5년 (4건 기준)
- **사용자 관점**: RDMA verbs와 collective 비용 모델(링 all-reduce 2(n-1)/n)이 갭이다. NVMe 큐 모델 지식이 RDMA QP/CQ 이해로 옮겨 간다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C | 1 (100%) | 5 (83%) |
| C++ | 1 (100%) | 6 (100%) |
| CXL | 1 (100%) | 0 (0%) |
| NVLink/scale-up | 1 (100%) | 2 (33%) |
| RDMA/RoCE/IB | 1 (100%) | 3 (50%) |
| NCCL/MPI/collective | 1 (100%) | 6 (100%) |
| performance/profiling | 1 (100%) | 6 (100%) |
| computer architecture | 1 (100%) | 0 (0%) |
| Ph.D./MS | 1 (100%) | 4 (67%) |
| fleet/at scale | 0 (0%) | 4 (67%) |
| CUDA/GPU | 0 (0%) | 3 (50%) |
| distributed systems | 0 (0%) | 3 (50%) |

국내 공고: [Rebellions Collective Communication Library Engineer (Software)](https://rebellions.career.greetinghr.com/ko/o/197300)

해외 대표 공고: [Amazon Software Development Engineer, Neuron Collectives, Annapurna Labs](https://www.amazon.jobs/en/jobs/10587264/software-development-engineer-neuron-collectives-annapurna-labs); [NVIDIA Senior System Software Engineer - GPU Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Performance-Engineer_JR1997214); [Microsoft Senior Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393557025903); [OpenAI Software Engineer, Collective Communication](https://jobs.ashbyhq.com/openai/340c0c22-8d8f-4232-b17e-f642b64c25c3); [Amazon Software Development Engineer, Annapurna Labs, Elastic Collectives](https://www.amazon.jobs/en/jobs/10584034/software-development-engineer-annapurna-labs-elastic-collectives); [Amazon Sr Software Development Engineer, Neuron Collectives, Annapurna Labs](https://www.amazon.jobs/en/jobs/10433217/sr-software-development-engineer-neuron-collectives-annapurna-labs)

#### L4.2 RDMA·NIC·DPU/SmartNIC 소프트웨어 ★★★

- **정의**: NIC·DPU/SmartNIC의 커널 드라이버·펌웨어·유저 라이브러리다. RDMA(RoCE·InfiniBand·EFA), 오프로드, DOCA·SRD 같은 전송 계층을 맡는다.
- **국내**: 2건(Rebellions Connectivity Part Lead 10년+, MangoBoost RDMA and AI Networking). Rebellions는 RDMA+CCL+PCIe P2P+NVMe P2PDMA+SR-IOV+QEMU 디바이스 모델을 한 공고에 묶었다. MangoBoost는 자사 RoCEv2 DPU 드라이버이고 NVMe-oF·SPDK를 우대한다.
- **해외**: 33건. Amazon 18(EFA 커널 드라이버·펌웨어, ENA 드라이버·펌웨어, ML Network Stack, EC2 Nitro/Instance Networking), NVIDIA 12(DOCA SDK, NIC 펌웨어, RDMA·네트워킹 아키텍트), Microsoft 2(Azure Core), xAI 1. C(88%), 성능(91%), RDMA(36%). Amazon ENA는 "Linux·Windows·DPDK·FreeBSD·macOS 커널/유저 드라이버"를 함께 요구한다.
- **차이**: 해외 비중이 압도적이다. 클라우드 사업자는 자체 NIC(Nitro, Azure Boost)를 만들어 드라이버·펌웨어·호스트 데이터 경로 전체를 소유하기 때문이다. 국내는 MangoBoost(DPU)와 Rebellions(카드 간 통신) 정도다.
- **연차 중앙값**: 국내 6.5년 (2건 기준) · 해외 5년 (30건 기준)
- **사용자 관점**: 관심 축과 가장 가깝다. NVMe 드라이버와 NIC 드라이버는 같은 패턴(PCIe BAR, 디스크립터 링, doorbell, MSI-X, DMA 매핑)이고, SPDK와 DPDK도 같은 커널 우회 구조다. 갭은 netdev/ethtool 서브시스템과 RDMA verbs다. DPDK 분석을 SPDK와 나란히 정리하면 그대로 근거가 된다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Linux | 2 (100%) | 17 (52%) |
| NVMe | 2 (100%) | 1 (3%) |
| RDMA/RoCE/IB | 2 (100%) | 12 (36%) |
| Ethernet/NIC | 2 (100%) | 8 (24%) |
| NCCL/MPI/collective | 2 (100%) | 8 (24%) |
| CUDA/GPU | 2 (100%) | 10 (30%) |
| performance/profiling | 1 (50%) | 30 (91%) |
| C | 0 (0%) | 29 (88%) |
| C++ | 0 (0%) | 24 (73%) |
| Linux kernel | 1 (50%) | 7 (21%) |
| device driver | 1 (50%) | 9 (27%) |
| PCIe | 1 (50%) | 4 (12%) |

국내 공고: [Rebellions Connectivity Part Lead - NPU / CCL, RDMA & PCIe](https://rebellions.career.greetinghr.com/ko/o/246817); [MangoBoost Software Engineer - RDMA and AI Networking](https://mangoboost.career.greetinghr.com/ko/o/224454)

해외 대표 공고: [Amazon Software Engineer - Linux kernel, EFA](https://www.amazon.jobs/en/jobs/10534007/software-engineer-linux-kernel-efa); [NVIDIA Senior Technical Support Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-Technical-Support-Engineer_JR2030092-1); [Microsoft Principal Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393557039008); [xAI Software Engineer, Network Software & Services](https://boards.greenhouse.io/spacex/jobs/8946101002?gh_jid=8946101002); [Amazon Software Development Engineer II, EFA Network - Annapurna Labs](https://www.amazon.jobs/en/jobs/10592911/software-development-engineer-ii-efa-network-annapurna-labs); [NVIDIA Senior Software Engineer, DOCA SDK](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Engineer--DOCA-SDK_JR2021322); [Microsoft Senior Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393556956528); [Amazon Senior Software Engineer- ML Network Stack, ML Network Stack - Annapurna Labs](https://www.amazon.jobs/en/jobs/10576953/senior-software-engineer-ml-network-stack-ml-network-stack-annapurna-labs); [NVIDIA Senior Software Engineer, DOCA](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--DOCA_JR2028819); [Amazon Embedded Software Engineer , EFA Annapurna](https://www.amazon.jobs/en/jobs/10525878/embedded-software-engineer-efa-annapurna) 외 23건

#### L4.3 네트워크 데이터 플레인·스위치 NOS·클라우드/위성 네트워크 ★

- **정의**: 패킷 데이터 플레인, 스위치 NOS(SONiC 등), 데이터센터·클라우드 네트워크(VPC, 로드밸런서), 위성·무선 네트워크 소프트웨어다.
- **국내**: 1건(MangoBoost AI Network OS(SONiC)).
- **해외**: 64건. SpaceX 21(Starlink 위성망·Wi-Fi·RAN·레이저 메시 라우팅), Apple 11(Core Networking), Microsoft 10(AI 백엔드 네트워크, RoCE 혼잡 제어 ECN·PFC·DCQCN), Amazon 9(EC2 VPC·Hyperplane·Instance Networking, 분리형 추론 네트워킹), Google 7, OpenAI 4(AI Networking, NOS 펌웨어).
- **차이**: 해외는 L2/L3 프로토콜, 혼잡 제어, 스위치 실리콘(Tomahawk) 수준의 네트워크 전문성을 따로 뽑는다.
- **연차 중앙값**: 국내 명시 없음 · 해외 4년 (52건 기준)
- **사용자 관점**: 관심 축 밖이지만 RoCE 혼잡 제어(ECN·PFC·DCQCN)는 L4.2 RDMA 직무에서도 묻는다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C | 1 (100%) | 50 (78%) |
| C++ | 1 (100%) | 50 (78%) |
| Python | 1 (100%) | 19 (30%) |
| Go | 1 (100%) | 10 (16%) |
| Linux | 1 (100%) | 22 (34%) |
| PCIe | 1 (100%) | 4 (6%) |
| RDMA/RoCE/IB | 1 (100%) | 20 (31%) |
| DPU/SmartNIC | 1 (100%) | 5 (8%) |
| TCP/IP | 1 (100%) | 13 (20%) |
| CUDA/GPU | 1 (100%) | 13 (20%) |
| LLM | 1 (100%) | 7 (11%) |
| performance/profiling | 1 (100%) | 57 (89%) |

국내 공고: [MangoBoost Software Engineer-AI Network OS(SONiC)](https://mangoboost.career.greetinghr.com/ko/o/224432)

해외 대표 공고: [Amazon Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs](https://www.amazon.jobs/en/jobs/10618402/software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs); [NVIDIA Principal Architect, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Architect--AI-Networking_JR2016101); [Google Senior Staff Software Engineer, High Performance Networking, Platforms Infrastructure Engineering](https://www.google.com/about/careers/applications/jobs/results/102052084735451846-senior-staff-software-engineer-high-performance-networking-platforms-infrastructure-engineering); [Microsoft Senior AI Network Systems Engineer](https://apply.careers.microsoft.com/careers/job/1970393556938118); [Apple Embedded Networking Engineer](https://jobs.apple.com/en-us/details/200691243/embedded-networking-engineer); [OpenAI Network Infrastructure Engineer, Global Network Infra (WAN)](https://jobs.ashbyhq.com/openai/9f7371c4-e306-4a45-a400-aa2843fabd85); [SpaceX Sr. Wireless Firmware Engineer (Starlink Mobile)](https://boards.greenhouse.io/spacex/jobs/8965853002?gh_jid=8965853002); [xAI Software Engineer, Network (C++)](https://boards.greenhouse.io/spacex/jobs/8946079002?gh_jid=8946079002); [Amazon Sr. Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs](https://www.amazon.jobs/en/jobs/10611672/sr-software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs); [Google Software Engineer III, AI Infrastructure, Networking](https://www.google.com/about/careers/applications/jobs/results/96846064681657030-software-engineer-iii-ai-infrastructure-networking) 외 54건

#### L4.4 스케일업 패브릭·CXL·칩렛·광 인터커넥트 ★★

- **정의**: 칩·카드 사이를 묶는 스케일업 패브릭(NVLink·UALink·Scale-up Ethernet), CXL 메모리 확장, 칩렛 간 연결(UCIe·D2D), 광 인터커넥트다.
- **국내**: 4건(Rebellions D2D/UCIe Solution·PCIe/CXL Subsystem(아키텍처), FuriosaAI Scale-Up Ethernet, XCENA PCIe/CXL Firmware). 국내는 CXL(Panmnesia·XCENA)과 칩렛(Rebellions REBEL)이 강한 축이다. PCIe(75%), SerDes(75%), bring-up(75%).
- **해외**: 14건(Microsoft 광 인터커넥트·CXL Memory 인턴 4, Amazon Networking Interconnects·광 네트워크 4, SpaceX 광 트랜시버 3, NVIDIA NVLink·전기광학 보드 2, xAI High-Speed Interconnects). 이 레이어 안에서도 CXL은 7%뿐이다.
- **차이**: CXL은 국내(19%)가 해외(1%)보다 훨씬 많이 요구하는 유일한 인터커넥트 키워드다. 해외는 NVLink·광 링크 같은 물리 패브릭 쪽이다.
- **연차 중앙값**: 국내 5년 (3건 기준) · 해외 5년 (13건 기준)
- **사용자 관점**: CXL.io는 PCIe 위에 있으므로 PCIe 분석이 기반이 된다. XCENA는 "NVMe Host Interface 개발자 – CXL로 확장 가능"이라고 공고에 직접 적었다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 2 (50%) | 11 (79%) |
| Ph.D./MS | 3 (75%) | 11 (79%) |
| C | 3 (75%) | 4 (29%) |
| C++ | 3 (75%) | 4 (29%) |
| device driver | 3 (75%) | 4 (29%) |
| PCIe | 3 (75%) | 2 (14%) |
| bring-up | 3 (75%) | 3 (21%) |
| SerDes/PHY | 3 (75%) | 2 (14%) |
| post-silicon/validation | 2 (50%) | 9 (64%) |
| Python | 2 (50%) | 8 (57%) |
| fleet/at scale | 1 (25%) | 8 (57%) |
| DMA | 2 (50%) | 0 (0%) |

국내 공고: [FuriosaAI Scale-Up Ethernet Engineer](https://furiosa.ai/careers?gh_jid=4009630201); [Rebellions D2D/UCIe Solution Engineer](https://rebellions.career.greetinghr.com/ko/o/216550); [Rebellions PCIe/CXL Subsystem Architect](https://rebellions.career.greetinghr.com/ko/o/245714); [XCENA (SW) PCIe/CXL Firmware 개발](https://xcena.career.greetinghr.com/ko/o/110623)

해외 대표 공고: [Amazon Optical Network Dev Engineer, NPD](https://www.amazon.jobs/en/jobs/10611016/optical-network-dev-engineer-npd); [NVIDIA Senior HPC Support Engineer, InfiniBand - NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-HPC-Support-Engineer--InfiniBand---NVLink_JR2022632); [Microsoft Research Intern - CXL Memory](https://apply.careers.microsoft.com/careers/job/1970393557079445); [SpaceX Optical Transceiver Engineer - High Speed Links, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8677827002?gh_jid=8677827002); [xAI Sr. Network Engineer, High-Speed Interconnects (ML Infrastructure)](https://boards.greenhouse.io/spacex/jobs/8946224002?gh_jid=8946224002); [Amazon Cloud Hardware Development Engineer, AWS Networking Interconnects Team](https://www.amazon.jobs/en/jobs/10612057/cloud-hardware-development-engineer-aws-networking-interconnects-team); [NVIDIA Senior Board Design Engineer, Electro Optical](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Board-Design-Engineer--Electro-Optical_JR2022715); [Microsoft Senior Hardware Engineer-Interconnection](https://apply.careers.microsoft.com/careers/job/1970393556991387); [SpaceX Sr. Optical Transceiver Engineer - High Speed Links, Satelites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8826314002?gh_jid=8826314002); [Amazon Optical Network Dev Engineer, NPD Interconnect](https://www.amazon.jobs/en/jobs/10578190/optical-network-dev-engineer-npd-interconnect) 외 4건

### 3.6 L3 커널·OS

#### L3.1 가속기·GPU 커널 드라이버(PCIe 디바이스) ★★★

- **정의**: 호스트 OS 안에서 가속기·GPU를 PCIe 디바이스로 다루는 커널 드라이버다. probe·BAR 매핑, DMA·IOMMU, MSI-X, 명령 제출/완료 큐, 디바이스 메모리 관리, 리셋·복구를 맡는다.
- **국내**: 7건/5개사(FuriosaAI PCIe Device Driver, Rebellions Linux Device Driver·NPU Kernel Driver, DEEPX PCIe·Linux ISP, HyperAccel Device Driver, MangoBoost Platform Device Driver). Linux 커널(86%), PCIe(86%), DMA(71%), 인터럽트(57%), 메모리 관리(57%), IOMMU(43%), VFIO(29%). 연차 중앙값 3년. 국내에서 수요가 가장 뚜렷한 SW 직무다.
- **해외**: 17건. Apple 8(GPU·디스플레이 커널 드라이버, Linux Driver and Kernel Developer, SoC 드라이버), NVIDIA 4(CUDA Driver, Vulkan Driver), Google 2(Drivers and Systems Engineering, Pixel GPU), OpenAI Host Systems, Microsoft MAIA System Infrastructure, Amazon Neuron Runtime/Driver. 드라이버(100%), C++(82%), GPU(71%), bring-up(53%). 연차 중앙값 8년.
- **차이**: 국내는 "NPU 카드 PCIe 드라이버"를 3~5년차에게 맡기고, 해외는 GPU 드라이버 중심에 시니어(8년) 비중이 높다. 해외에서 국내 NPU 드라이버와 가장 비슷한 공고는 OpenAI Host Systems(PCIe·DMA·SR-IOV·IOMMU·dma-buf·RDMA), Microsoft MAIA System Infrastructure(PCIe DMA 제출/완료, reset/recovery), Amazon Neuron 드라이버다. Apple은 Linux 커널 내부(스케줄러·메모리·동시성·파일시스템)와 "HW 스펙을 bring-up/run/tear-down 시퀀스로 옮기기"를 적는다.
- **연차 중앙값**: 국내 3년 (6건 기준) · 해외 8년 (10건 기준)
- **사용자 관점**: 관심 축의 정중앙이다. NVMe 드라이버(pci.c) 분석, blk-mq hctx↔MSI-X 매핑, PRP/SGL DMA 매핑, MSI-X→LAPIC 실측이 공통 필수 대부분을 덮는다. 남은 갭은 (1) 직접 처음부터 쓴 PCIe 드라이버 코드(QEMU edu/자체 디바이스 모델), (2) dma-buf·P2PDMA·디바이스 메모리 할당자, (3) 리셋·AER 복구 경로다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Linux | 7 (100%) | 6 (35%) |
| device driver | 7 (100%) | 17 (100%) |
| C | 6 (86%) | 14 (82%) |
| Linux kernel | 6 (86%) | 2 (12%) |
| PCIe | 6 (86%) | 2 (12%) |
| performance/profiling | 6 (86%) | 11 (65%) |
| C++ | 4 (57%) | 14 (82%) |
| DMA | 5 (71%) | 2 (12%) |
| CUDA/GPU | 4 (57%) | 12 (71%) |
| interrupt/MSI-X | 4 (57%) | 2 (12%) |
| memory mgmt | 4 (57%) | 6 (35%) |
| bring-up | 2 (29%) | 9 (53%) |

국내 공고: [FuriosaAI Systems Software Engineer, PCIe Device Driver](https://furiosa.ai/careers?gh_jid=4005793201); [Rebellions Linux Device Driver Engineer](https://rebellions.career.greetinghr.com/ko/o/225672); [Rebellions NPU Kernel Driver Engineer](https://rebellions.career.greetinghr.com/ko/o/209806); [DEEPX (SW) PCIe Engineer](https://deepx.career.greetinghr.com/ko/o/148501); [DEEPX (SW) Linux ISP Engineer](https://deepx.career.greetinghr.com/ko/o/146733); [HyperAccel Device Driver Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/216666); [MangoBoost Platform Device Driver Engineer](https://mangoboost.career.greetinghr.com/ko/o/240265)

해외 대표 공고: [Amazon Runtime/Driver Software Development Engineer, Neuron Runtime](https://www.amazon.jobs/en/jobs/10448305/runtime-driver-software-development-engineer-neuron-runtime); [NVIDIA Principal System Software Engineer - CUDA Driver](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---CUDA-Driver_JR2027584); [Google Staff Software Engineer, Pixel Graphics GPU Software](https://www.google.com/about/careers/applications/jobs/results/77824301993992902-staff-software-engineer-pixel-graphics-gpu-software); [Microsoft Senior Software Engineer - MAIA System Infrastructure](https://apply.careers.microsoft.com/careers/job/1970393557053468); [Apple Kernel Driver Engineer - Graphics, Games, & ML](https://jobs.apple.com/en-us/details/200699346/kernel-driver-engineer-graphics-games-ml); [OpenAI Host Systems Software Engineer](https://jobs.ashbyhq.com/openai/87e5f8c3-3337-480a-9db2-e4cef5db909b); [NVIDIA Senior System Software Engineer, CUDA Driver for Windows](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--CUDA-Driver-for-Windows_JR2022474); [Google Staff Software Engineer, Drivers and Systems Engineering](https://www.google.com/about/careers/applications/jobs/results/77665290493534918-staff-software-engineer-drivers-and-systems-engineering); [Apple Graphics (GPU) Driver Development Engineer](https://jobs.apple.com/en-us/details/200698029-0157/graphics-gpu-driver-development-engineer); [NVIDIA Senior System Software Engineer, Performance - CUDA Driver](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Performance---CUDA-Driver_JR2009423) 외 7건

#### L3.2 스토리지 I/O 스택(NVMe·블록·파일시스템·SSD SW) ★★★

- **정의**: NVMe 드라이버, 블록 계층, 파일시스템, SSD 펌웨어와 호스트 라이브러리처럼 "한 노드 안의 스토리지 I/O 경로"다.
- **국내**: 1건(XCENA InfiniteMemory FW: CXL+SSD, FTL의 Mapping·GC·Wear-Leveling을 CXL 메모리 계층 관리에 적용). 국내 NPU 회사는 스토리지 I/O 스택 직무를 거의 뽑지 않는다. 다만 Rebellions NPU Kernel Driver(GPUDirect Storage 유사 RDS), FuriosaAI(SPDK 우대), MangoBoost(NVMe-oF·SPDK 우대)처럼 드라이버·통신 공고 안에 우대 항목으로 들어 있다.
- **해외**: 9건(+목록 9). Amazon 8(Annapurna LibNVMe ×2, Nitro SSD ×3, EC2 Local Instance Store, EBS, EBS Performance), NVIDIA Principal Block and File Storage SW(Linux, DGX Cloud). Nitro SSD는 "SSD 하드웨어 구조와 wear-leveling·GC", "PCIe·DMA·인터럽트·SR-IOV 위의 임베디드/커널 C"를 요구하고, NVIDIA는 "Linux 커널 내부(메모리 관리·스케줄링)"와 블록·파일 스토리지 분산 시스템을 요구한다.
- **차이**: 해외는 Amazon이 자체 SSD(Nitro SSD)와 유저스페이스 NVMe 라이브러리(LibNVMe)를 직접 만들기 때문에 NVMe 전문 직무가 독립돼 있다. 국내 NPU 업계에는 이 레이어 직무가 사실상 없고, 국내에서 이 경력을 살리려면 메모리·SSD 회사(삼성·SK하이닉스·FADU 등, 이번 표본 밖)나 CXL 회사(XCENA·Panmnesia)가 대상이다.
- **연차 중앙값**: 국내 3년 (1건 기준) · 해외 5년 (9건 기준)
- **사용자 관점**: 사용자 공부 축(NVMe 드라이버·blk-mq·SPDK·BaM/GIDS)과 정확히 같은 레이어다. Amazon LibNVMe는 SPDK형 유저스페이스 드라이버와 같은 범주이고, Nitro SSD·Local Instance Store는 SSD 펌웨어·가상화(SR-IOV)를 함께 본다. QEMU NVMe SR-IOV co-dev 경험이 그대로 근거가 된다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C | 1 (100%) | 4 (44%) |
| C++ | 1 (100%) | 5 (56%) |
| NVMe | 1 (100%) | 4 (44%) |
| SSD/NAND | 1 (100%) | 3 (33%) |
| CXL | 1 (100%) | 0 (0%) |
| performance/profiling | 0 (0%) | 9 (100%) |
| bring-up | 1 (100%) | 0 (0%) |
| Ph.D./MS | 1 (100%) | 1 (11%) |
| telemetry/observability | 0 (0%) | 4 (44%) |
| device driver | 0 (0%) | 3 (33%) |
| block/filesystem | 0 (0%) | 3 (33%) |
| distributed systems | 0 (0%) | 3 (33%) |

국내 공고: [XCENA (SW) Firmware Engineer – InfiniteMemory(CXL+SSD)](https://xcena.career.greetinghr.com/ko/o/224152)

해외 대표 공고: [Amazon Sr. Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10615061/sr-software-development-engineer-annapurna-labs-libnvme); [NVIDIA Principal Block and File Storage Software Engineer, Linux - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Block-File-Storage-Software-Engineer--Linux---DGX-Cloud_JR2024421); [Amazon Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10614043/software-development-engineer-annapurna-labs-libnvme); [Amazon Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10569355/software-development-engineer-nitro-ssd); [Amazon Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10557129/software-development-engineer-nitro-ssd); [Amazon Software Development Engineer, EC2 Nitro, EC2 Local Instance Store](https://www.amazon.jobs/en/jobs/10534987/software-development-engineer-ec2-nitro-ec2-local-instance-store); [Amazon Sr. Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10396838/sr-software-development-engineer-nitro-ssd); [Amazon Sr. Software Dev Engineer, EBS](https://www.amazon.jobs/en/jobs/10497690/sr-software-dev-engineer-ebs); [Amazon Senior Software Engineer, AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10454191/senior-software-engineer-aws-elastic-block-store-ebs-performance)

#### L3.3 가상화·하이퍼바이저(KVM·VFIO·SR-IOV·vGPU) ★★★

- **정의**: 하이퍼바이저·VMM(KVM·Hyper-V·Nitro·Firecracker), 디바이스 가상화(SR-IOV·VFIO·vGPU), 라이브 마이그레이션, 격리 샌드박스다.
- **국내 (0건)**: 전용 공고는 0건이다. 대신 SR-IOV/VFIO/KVM은 국내 드라이버 공고의 대표 우대 항목이다(Rebellions·HyperAccel·MangoBoost·DEEPX). 가속기를 클라우드에 팔려면 VF 단위 분할이 필요하기 때문이다.
- **해외**: 60건(+목록 40). Amazon 42(EC2 Nitro, Nitro Card, Firecracker, EC2 Core Compute Kernel/Hypervisor, Nitro OS), NVIDIA 7(vGPU, GPU Virtualization, Virtualization and Linux Kernel, Hypervisor and RTOS), Google 4(GCE Systems and Virtualization, Migration, Virtual Machines), Microsoft 4(Hyper-V, Windows Core), Apple 2(Virtualisation·인턴), OpenAI Research Sandboxing. 가상화(88%), Rust(53%), 신뢰성(73%), 보안(70%).
- **차이**: 국내외 격차가 가장 큰 SW 레이어다. 해외 L3(커널·OS) 본문 155건 중 60건(약 39%)으로 L3에서 가장 큰 세부 레이어이고, 그중 42건이 Amazon(Nitro·Firecracker·EC2)이다. Rust 비중(53%)이 특히 높다(Firecracker·Nitro 등 Amazon 공고).
- **연차 중앙값**: 국내 명시 없음 · 해외 5년 (43건 기준)
- **사용자 관점**: QEMU NVMe SR-IOV 공동 개발(qemu-debug) 경험이 해외 지원의 가장 강한 근거다. 갭은 KVM 내부(vCPU 실행 루프, EPT, VM exit 처리), virtio, VFIO 내부와 Rust다. Firecracker(Rust, 오픈소스)를 읽고 virtio-blk 경로를 NVMe 경로와 비교 정리하면 Amazon 공고에 바로 대응한다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| virtualization | 0 (0%) | 53 (88%) |
| performance/profiling | 0 (0%) | 52 (87%) |
| C | 0 (0%) | 47 (78%) |
| C++ | 0 (0%) | 47 (78%) |
| Linux | 0 (0%) | 46 (77%) |
| Rust | 0 (0%) | 32 (53%) |
| fleet/at scale | 0 (0%) | 22 (37%) |
| Linux kernel | 0 (0%) | 21 (35%) |
| design doc/cross-team | 0 (0%) | 17 (28%) |
| Python | 0 (0%) | 15 (25%) |
| device driver | 0 (0%) | 12 (20%) |
| KVM/QEMU | 0 (0%) | 12 (20%) |

해외 대표 공고: [Amazon Software Dev Engineer II, EC2 Nitro NCS](https://www.amazon.jobs/en/jobs/10617258/software-dev-engineer-ii-ec2-nitro-ncs); [NVIDIA Senior Software Engineer, Virtualization and Linux Kernel](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Virtualization-and-Linux-Kernel_JR2028528); [Google Software Engineer, PhD, Google Compute Engine Node](https://www.google.com/about/careers/applications/jobs/results/109223381965906630-software-engineer-phd-google-compute-engine-node); [Microsoft Principal Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393557002355); [Apple Virtualization Software Engineering Internship, CoreOS](https://jobs.apple.com/en-us/details/200694316/virtualization-software-engineering-internship-coreos); [OpenAI Software Engineer, Research Sandboxing](https://jobs.ashbyhq.com/openai/c1316397-25bb-4add-9e9d-0e3ea8ba929a); [Amazon Senior Software Development Engineer, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10591618/senior-software-development-engineer-aws-ec2-nitro-team); [NVIDIA Senior System Software Engineer - vGPU Team](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---vGPU-Team_JR2028408); [Google Senior Staff Software Engineer, Systems and Virtualization, Google Compute Engine](https://www.google.com/about/careers/applications/jobs/results/105913869146170054-senior-staff-software-engineer-systems-and-virtualization-google-compute-engine); [Microsoft Principal Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393556994902) 외 50건

#### L3.4 커널 코어·OS 플랫폼(Linux/RTOS OS) ★★

- **정의**: 커널 코어(스케줄러·메모리 관리·동시성), 배포판 커널 유지보수, 임베디드 OS·RTOS, OS 플랫폼 서비스다.
- **국내**: 2건(Mobilint ARM Architecture, DEEPX Android Framework). 국내는 커널 코어를 따로 뽑지 않는다.
- **해외**: 39건. Apple 20(Core OS: Separation Kernel, Darwin Runtime, 메모리 성능, USB4/Thunderbolt, Linux Kernel Engineer), Microsoft 5(Azure Linux, OS SW/HW 최적화), Amazon 3(Amazon Linux 커널), OpenAI 3(Consumer Devices Linux 커널·OS), xAI 2·SpaceX 1(Linux Kernel), NVIDIA·Google. 설계 문서(49%), Linux 커널(38%), bring-up(36%).
- **차이**: 해외는 배포판 커널 팀(Amazon Linux, Azure Linux), 자체 OS 팀(Apple Core OS), 업스트림 패치 역량(OpenAI "reviewable patches")을 따로 뽑는다.
- **연차 중앙값**: 국내 4년 (2건 기준) · 해외 4.5년 (16건 기준)
- **사용자 관점**: 커널 동시성·메모리 관리·스케줄러 지식은 드라이버 공부의 기반이라 이미 일부 갖췄다. Amazon Linux·Azure Linux 같은 배포판 커널 직무는 "백포트·회귀 분석·성능 튜닝"이 핵심이라 업스트림 패치 경험(작은 버그 수정 1~2건)이 있으면 좋다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C++ | 2 (100%) | 20 (51%) |
| device driver | 2 (100%) | 17 (44%) |
| debug tools | 2 (100%) | 12 (31%) |
| C | 1 (50%) | 30 (77%) |
| performance/profiling | 1 (50%) | 24 (62%) |
| Linux | 1 (50%) | 22 (56%) |
| RTOS | 1 (50%) | 3 (8%) |
| bootloader/U-Boot | 1 (50%) | 3 (8%) |
| TF-A/secure boot | 1 (50%) | 4 (10%) |
| BSP/device tree | 1 (50%) | 3 (8%) |
| JTAG/Trace32 | 1 (50%) | 4 (10%) |
| Ethernet/NIC | 1 (50%) | 5 (13%) |

국내 공고: [DEEPX (SW) Android Framework Development Engineer](https://deepx.career.greetinghr.com/ko/o/201433); [Mobilint ARM Architecture Engineer](https://mobilinthire.career.greetinghr.com/ko/o/171119)

해외 대표 공고: [Amazon Linux Kernel Engineer, Amazon Linux](https://www.amazon.jobs/en/jobs/10590675/linux-kernel-engineer-amazon-linux); [NVIDIA Senior Linux Kernel Systems Software Engineer – CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Kernel-Systems-Software-Engineer---CSP-Engagements_JR2015287); [Google Staff Software Engineer, Linux Kernel](https://www.google.com/about/careers/applications/jobs/results/113715040510452422-staff-software-engineer-linux-kernel); [Microsoft Software Engineer II](https://apply.careers.microsoft.com/careers/job/1970393556989680); [Apple Embedded OS Software Engineer, Separation Kernel, Core OS](https://jobs.apple.com/en-us/details/200695580/embedded-os-software-engineer-separation-kernel-core-os); [OpenAI Firmware Engineer, RTOS, Consumer Devices](https://jobs.ashbyhq.com/openai/2710d0c7-8f1c-4e1a-bf7a-4000fc5a8d68); [SpaceX Software Engineer, Linux Kernel (Starlink)](https://boards.greenhouse.io/spacex/jobs/8852114002?gh_jid=8852114002); [xAI Software Engineer, Linux Kernel](https://boards.greenhouse.io/spacex/jobs/8946077002?gh_jid=8946077002); [Amazon Linux Kernel Engineer, Amazon Linux](https://www.amazon.jobs/en/jobs/10590194/linux-kernel-engineer-amazon-linux); [NVIDIA Senior Linux Software Engineer - Chip System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Software-Engineer---Chip-System-Software_JR2023408) 외 29건

#### L3.5 호스트 시스템SW·관리 평면·RAS·헬스 ★★

- **정의**: 드라이버 위·주변의 시스템 소프트웨어다. 관리 인터페이스, 진단·헬스 모니터링, RAS, 텔레메트리, 하드웨어 추상화, 서버 통합 도구가 여기에 속한다.
- **국내**: 14건/9개사(FuriosaAI NPU Management Interface, Rebellions System SW Architect·Scalable Solution·Server Tools, DEEPX SoC Platform SW·System SW, HyperAccel System SW, Panmnesia System SW 2, MangoBoost Platform SW 등). PCIe(64%), C(79%), RTOS·부트로더·BSP(각 29%)가 함께 나온다. 국내에서는 "시스템 SW"가 드라이버·펌웨어·도구를 넓게 아우르는 직무명이다.
- **해외**: 30건(+목록 158). NVIDIA 8(GPU 시스템 SW, 데이터센터 GPU 진단, MODS), Apple 8, Microsoft 5(AI Infra 시스템 SW), Google 4(GPU System SW, AI/ML 진단 시스템), SpaceX 4(Starlink·Starshield 위성 시스템 SW). 신뢰성(57%), 텔레메트리(43%), 설계 문서(40%). "호스트 SW·드라이버·펌웨어·가속기를 가로지르는 진단"(Microsoft), "crash dump·디버거·트레이싱 도구 개발"이 반복된다.
- **차이**: 해외는 진단·헬스·RAS가 독립 직무군이고, 국내는 드라이버 팀이 함께 맡는다.
- **연차 중앙값**: 국내 5년 (9건 기준) · 해외 5년 (22건 기준)
- **사용자 관점**: drgn 라이브 커널 디버깅, eBPF 텔레메트리(telemetryd) 경험이 이 레이어의 우대 근거로 바로 쓰인다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C++ | 10 (71%) | 27 (90%) |
| C | 11 (79%) | 22 (73%) |
| performance/profiling | 7 (50%) | 20 (67%) |
| PCIe | 9 (64%) | 5 (17%) |
| device driver | 7 (50%) | 18 (60%) |
| Linux | 7 (50%) | 16 (53%) |
| Python | 7 (50%) | 15 (50%) |
| CUDA/GPU | 7 (50%) | 15 (50%) |
| computer architecture | 3 (21%) | 13 (43%) |
| telemetry/observability | 1 (7%) | 13 (43%) |
| design doc/cross-team | 0 (0%) | 12 (40%) |
| bring-up | 3 (21%) | 11 (37%) |

국내 공고: [FuriosaAI Systems Software Engineer, NPU Management Interface](https://furiosa.ai/careers?gh_jid=4005792201); [Rebellions System Software Architect](https://rebellions.career.greetinghr.com/ko/o/187240); [Rebellions System Software Engineer - Scalable Solution](https://rebellions.career.greetinghr.com/ko/o/212348); [Rebellions System Software Engineer - Server Solution Tools](https://rebellions.career.greetinghr.com/ko/o/161139); [DEEPX (HW/SW) SoC Platform SW Engineer](https://deepx.career.greetinghr.com/ko/o/208841); [DEEPX (SW) Entry-level Engineering (Bachelor’s/Master’s/PhD/전문연구요원)](https://deepx.career.greetinghr.com/ko/o/208096); [DEEPX (SW) System SW Engineer](https://deepx.career.greetinghr.com/ko/o/114813); [HyperAccel System Software Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/210116); [Mobilint Android System Engineer](https://mobilinthire.career.greetinghr.com/ko/o/212524); [MangoBoost Full-Stack & Platform SW Engineer](https://mangoboost.career.greetinghr.com/ko/o/241174); [XCENA (학/석사) SW 개발 신입 채용](https://xcena.career.greetinghr.com/ko/o/111727); [Dnotitia (Architecture) System Architect (Software)](https://dno.career.greetinghr.com/ko/o/242565) 외 2건

해외 대표 공고: [NVIDIA Senior System Software Engineer, Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer--Autonomous-Vehicles_JR2028549); [Google GPU System Software Engineer](https://www.google.com/about/careers/applications/jobs/results/120017373515129542-gpu-system-software-engineer); [Microsoft Principal Software Engineer](https://apply.careers.microsoft.com/careers/job/1970393557114438); [Apple Lab Systems Engineer, Silicon Bring-Up & Automation Platforms](https://jobs.apple.com/en-us/details/200678014/lab-systems-engineer-silicon-bring-up-automation-platforms); [OpenAI Connectivity Software Engineer, Consumer Devices](https://jobs.ashbyhq.com/openai/9b2c68f2-5ce8-44f9-a30c-d8016ac66d86); [SpaceX OS/Platform Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8752620002?gh_jid=8752620002); [NVIDIA Principal System Software Engineer - AV Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---AV-Platform_JR2018839); [Google Software Engineering Intern, PhD, Summer 2027](https://www.google.com/about/careers/applications/jobs/results/104551723757904582-software-engineering-intern-phd-summer-2027); [Microsoft Research Intern - Gray Systems Lab (GSL)](https://apply.careers.microsoft.com/careers/job/1970393557045445); [Apple HW/SW Interface Software Engineer](https://jobs.apple.com/en-us/details/200696349-0157/hw-sw-interface-software-engineer) 외 20건

### 3.7 L2 펌웨어

#### L2.1 부트·보안 부트·UEFI·신뢰 루트 ★★

- **정의**: ROM 부트 → 부트로더(TF-A·U-Boot·UEFI) → OS로 이어지는 부트 체인과 보안 부팅·신뢰 루트(RoT)·attestation이다.
- **국내 (0건)**: 전용 공고는 0건이다. 대신 펌웨어 공고의 공통 필수다(부트로더 62%, TF-A/secure boot 50%). Rebellions System FW는 멀티 칩렛 부트 체인(BL1/BL2/BL31, 칩렛 병렬 부팅)을 적었다.
- **해외**: 본문 3건(NVIDIA BlueField 플랫폼 2, Microsoft 하드웨어 RoT 인턴) + 목록 1건. UEFI는 서버 플랫폼 펌웨어·BMC 공고(L2.3)에 주로 나온다.
- **차이**: 국내는 SoC 부트(ARM TF-A·U-Boot), 해외는 서버 부트(UEFI/BIOS)와 DPU 부트에 무게가 있다.
- **연차 중앙값**: 국내 명시 없음 · 해외 12년 (2건 기준)
- **사용자 관점**: 사용자의 가장 큰 갭이다. QEMU virt(arm64)에서 TF-A → U-Boot → Linux를 빌드·부팅하고 각 단계를 gdb로 따라가는 실습이 국내 펌웨어 공고 전체의 공통 필수를 메운다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| TF-A/secure boot | 0 (0%) | 3 (100%) |
| pre-silicon/FPGA/emu | 0 (0%) | 3 (100%) |
| C | 0 (0%) | 2 (67%) |
| Linux | 0 (0%) | 2 (67%) |
| Linux kernel | 0 (0%) | 2 (67%) |
| bootloader/U-Boot | 0 (0%) | 2 (67%) |
| UEFI/BIOS | 0 (0%) | 2 (67%) |
| BSP/device tree | 0 (0%) | 2 (67%) |
| BMC/Redfish | 0 (0%) | 2 (67%) |
| PCIe | 0 (0%) | 2 (67%) |
| performance/profiling | 0 (0%) | 2 (67%) |
| ARM | 0 (0%) | 2 (67%) |

해외 대표 공고: [NVIDIA Senior Software Engineer, BlueField platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--BlueField-platform_JR2024932); [Microsoft Research Intern - Crypto Agility for Hardware Root of Trust](https://apply.careers.microsoft.com/careers/job/1970393557113294); [NVIDIA Software Technical Lead - BlueField Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/BlueField-Platform-Technical-Lead_JR2029293)

#### L2.2 SoC·디바이스 펌웨어·RTOS ★★

- **정의**: 칩 안 CPU(Cortex-M/R/A, RISC-V)에서 도는 펌웨어다. SoC 초기화, Command Processor, 전력·열 관리, RTOS, 디바이스 쪽 큐·mailbox 처리, HAL을 맡는다.
- **국내**: 8건/6개사(FuriosaAI BIST FW·SoC FW, Rebellions Command Processor FW·System FW Part Lead, DEEPX FW, HyperAccel SoC FW, XCENA System FW, Dnotitia SoC FW). JTAG/Trace32(88%), PCIe(75%), pre-silicon(75%), bring-up(75%), 부트로더(62%), RTOS(62%). 연차 중앙값 10년으로 시니어 편중이 가장 심하다.
- **해외**: 95건(+목록 24). Apple 29(임베디드·실시간 제어 펌웨어), Amazon 19(Annapurna 임베디드·ML 가속기 FW·Graviton·SoC HAL·CPLD/FPGA), SpaceX 14, NVIDIA 11(GPU 펌웨어, BlueField), Google 10, Microsoft 10(SCHIE SoC 펌웨어·HBM·보안 펌웨어). C(86%), C++(73%), 성능(73%), bring-up(45%). 연차 중앙값 4년.
- **차이**: 해외 펌웨어는 표본이 가장 큰 SW 레이어이고 연차 요구가 국내보다 낮다(중앙값 4년 vs 10년). 국내는 부트·JTAG·pre-silicon이 필수에 가깝고, 해외는 보안 펌웨어·플릿 관리성("fleet manageability")을 더 자주 적는다.
- **연차 중앙값**: 국내 10년 (5건 기준) · 해외 4년 (81건 기준)
- **사용자 관점**: "호스트 큐 드라이버를 알기 때문에 디바이스 쪽 큐 펌웨어를 설계할 수 있다"가 핵심 메시지다(Rebellions CP FW, XCENA PCIe/CXL FW). 갭은 부트 체인·RTOS·JTAG다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Linux | 7 (88%) | 40 (42%) |
| JTAG/Trace32 | 7 (88%) | 10 (11%) |
| C | 5 (62%) | 82 (86%) |
| PCIe | 6 (75%) | 18 (19%) |
| pre-silicon/FPGA/emu | 6 (75%) | 28 (29%) |
| bring-up | 6 (75%) | 43 (45%) |
| C++ | 5 (62%) | 69 (73%) |
| performance/profiling | 3 (38%) | 69 (73%) |
| device driver | 5 (62%) | 51 (54%) |
| RTOS | 5 (62%) | 27 (28%) |
| bootloader/U-Boot | 5 (62%) | 9 (9%) |
| ARM | 5 (62%) | 22 (23%) |

국내 공고: [FuriosaAI Firmware Engineer - BIST FW Development](https://furiosa.ai/careers?gh_jid=4008610201); [FuriosaAI Systems Software Engineer, SoC Firmware](https://furiosa.ai/careers?gh_jid=4005795201); [Rebellions NPU Firmware Engineer (Command Processor)](https://rebellions.career.greetinghr.com/ko/o/232563); [Rebellions System Firmware Part Lead - NPU](https://rebellions.career.greetinghr.com/ko/o/246065); [DEEPX (SW) Firmware Engineer](https://deepx.career.greetinghr.com/ko/o/149064); [HyperAccel SoC Firmware Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/229084); [XCENA (SW) System Firmware Engineer](https://xcena.career.greetinghr.com/ko/o/110624); [Dnotitia (SoC) SoC Firmware Engineer](https://dno.career.greetinghr.com/ko/o/214982)

해외 대표 공고: [Amazon Embedded Software Engineer, SRD Annapurna Labs](https://www.amazon.jobs/en/jobs/10618711/embedded-software-engineer-srd-annapurna-labs); [NVIDIA Senior System Software Engineer - GPU SW](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---GPU-SW_JR2026393-1); [Google Staff Embedded Software Engineer, Pixel Interfaces](https://www.google.com/about/careers/applications/jobs/results/127082422918357702-staff-embedded-software-engineer-pixel-interfaces); [Microsoft Principal Firmware Debug & Dev Engineer](https://apply.careers.microsoft.com/careers/job/1970393557043862); [Apple Senior Software Engineer, System Performance](https://jobs.apple.com/en-us/details/200695312/senior-software-engineer-system-performance); [OpenAI Firmware Engineer, Robotics](https://jobs.ashbyhq.com/openai/3f99bfef-5b1a-48ea-aed0-2dbd57b12722); [SpaceX DSP Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8972562002?gh_jid=8972562002); [Amazon Embedded Software Engineer, Annapurna Ml Software](https://www.amazon.jobs/en/jobs/10612795/embedded-software-engineer-annapurna-ml-software); [NVIDIA Senior System Software Engineer, GPU Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--GPU-Firmware_JR2028136); [Google Senior Software Engineer, Embedded Systems, Silicon](https://www.google.com/about/careers/applications/jobs/results/138425062179906246-senior-software-engineer-embedded-systems-silicon) 외 85건

#### L2.3 플랫폼·BMC 펌웨어(Redfish·BIOS) ★★

- **정의**: 서버 메인보드의 BMC(OpenBMC), Redfish·IPMI·PLDM·MCTP 관리 프로토콜, BIOS/UEFI, 펌웨어 업데이트·복구다.
- **국내 (0건)**: 전용 공고는 0건이다. FuriosaAI NPU Management Interface(MCTP/PLDM)·Rack 시스템, Rebellions Server Tools가 일부 요구를 포함한다.
- **해외**: 4건(Google BMC Software ×2, Apple Server BMC, OpenAI BMC & Management Plane). OpenBMC(IPMI·systemd·D-Bus·Redfish), Redfish·PLDM·MCTP, 보안(verified boot, 펌웨어 서명, RoT, SPDM), QEMU 하드웨어 에뮬레이션(Google). 연차 7년 이상.
- **차이**: 자체 서버를 설계하는 빅테크만 BMC 팀을 둔다.
- **연차 중앙값**: 국내 명시 없음 · 해외 7년 (4건 기준)
- **사용자 관점**: QEMU로 BMC(aspeed 보드)를 에뮬레이션할 수 있어 실습 진입 장벽이 낮다. Google은 "QEMU 하드웨어 에뮬레이션 경험"을 직접 적었다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C | 0 (0%) | 4 (100%) |
| C++ | 0 (0%) | 4 (100%) |
| Linux | 0 (0%) | 4 (100%) |
| BMC/Redfish | 0 (0%) | 4 (100%) |
| fleet/at scale | 0 (0%) | 4 (100%) |
| device driver | 0 (0%) | 3 (75%) |
| JTAG/Trace32 | 0 (0%) | 3 (75%) |
| PCIe | 0 (0%) | 3 (75%) |
| Ethernet/NIC | 0 (0%) | 3 (75%) |
| post-silicon/validation | 0 (0%) | 3 (75%) |
| telemetry/observability | 0 (0%) | 3 (75%) |
| upstream/open source | 0 (0%) | 3 (75%) |

해외 대표 공고: [Google Software Engineer, BMC software, Platforms, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/83114877068944070-software-engineer-bmc-software-platforms-google-cloud); [Apple Firmware Engineer - Server BMC](https://jobs.apple.com/en-us/details/200690553-0157/firmware-engineer-server-bmc); [OpenAI Systems Software Engineer, BMC & Management Plane](https://jobs.ashbyhq.com/openai/21229750-8bd1-4134-a20e-2a8922b88806); [Google Staff Software Engineer, BMC Software, Google Cloud Platforms](https://www.google.com/about/careers/applications/jobs/results/75103981377856198-staff-software-engineer-bmc-software-google-cloud-platforms)

#### L2.4 BSP·임베디드 Linux·차량/엣지 플랫폼 ★

- **정의**: ARM SoC 위 Linux BSP(디바이스 트리·U-Boot·Yocto), 차량용 OS(DRIVE OS·QNX), 항공·위성 비행 소프트웨어 같은 임베디드 플랫폼이다.
- **국내**: 1건(DEEPX Linux BSP). 엣지 NPU(DEEPX·Mobilint)는 BSP 역량을 드라이버·시스템SW 공고 안에서 요구한다(U-Boot·디바이스 트리·Yocto).
- **해외**: 26건(+목록 33). SpaceX 17(Starlink·Starship·Starshield 비행 SW, Linux 기반 우주 시스템), NVIDIA 7(DRIVE OS Linux/QNX, Tegra, Embedded Platform Middleware), OpenAI Consumer Devices BSP. C++(88%), Linux(73%). 연차 중앙값 2년으로 낮다(SpaceX 신입·저연차 채용).
- **차이**: 국내 엣지 NPU는 BSP를 "칩을 고객 보드에 올리는 일"로 보고, 해외는 차량·우주 같은 제품 플랫폼 단위로 뽑는다.
- **연차 중앙값**: 국내 3년 (1건 기준) · 해외 2년 (24건 기준)
- **사용자 관점**: 관심 축에서 한 걸음 떨어져 있다. L2.1 부트 체인 실습을 하면 함께 채워진다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| C | 1 (100%) | 22 (85%) |
| Assembly | 1 (100%) | 1 (4%) |
| Linux | 1 (100%) | 19 (73%) |
| Linux kernel | 1 (100%) | 5 (19%) |
| device driver | 1 (100%) | 7 (27%) |
| RTOS | 1 (100%) | 0 (0%) |
| bootloader/U-Boot | 1 (100%) | 0 (0%) |
| BSP/device tree | 1 (100%) | 2 (8%) |
| Yocto/Buildroot | 1 (100%) | 0 (0%) |
| block/filesystem | 1 (100%) | 1 (4%) |
| performance/profiling | 1 (100%) | 14 (54%) |
| ARM | 1 (100%) | 4 (15%) |

국내 공고: [DEEPX (SW) Linux BSP Engineer](https://deepx.career.greetinghr.com/ko/o/146732)

해외 대표 공고: [NVIDIA Senior System Software Engineer - Automotive](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer---Automotive_JR2017235); [Microsoft SoC Integration Engineer](https://apply.careers.microsoft.com/careers/job/1970393557135709); [OpenAI Embedded Systems Software Engineer, Linux Kernel & BSP \| Consumer Devices](https://jobs.ashbyhq.com/openai/20f525b7-f958-4c95-a055-f914ab3adb95); [SpaceX Aerospace Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8939698002?gh_jid=8939698002); [NVIDIA Senior System Software Engineer – Linux-Tegra Power Management and Performance Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Linux-Tegra-Power-Management-and-Performance-Optimization_JR2025923); [SpaceX Aerospace Sr. Embedded C/C++ Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8971576002?gh_jid=8971576002); [NVIDIA Senior System Software Engineer - Tegra MODS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer---Tegra-MODS_JR2028565); [SpaceX Aerospace Sr. Flight Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8971575002?gh_jid=8971575002); [NVIDIA Senior System Software Engineer - Tegra](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Tegra-Diagnostic-Software-Engineer_JR2011805); [SpaceX Aerospace Sr. Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8969380002?gh_jid=8969380002) 외 16건

### 3.8 L1 실리콘

#### L1.1 칩·시스템 아키텍처·성능 모델링 ★

- **정의**: 칩·SoC·시스템 아키텍처 정의와 성능·전력 모델링, 하드웨어-소프트웨어 공동 설계다.
- **국내**: 11건(FuriosaAI AI Chip·Rack System Architect, Rebellions Scale-Up/Out SoC·Power, DEEPX NPU, Mobilint NPU Core·Product, Dnotitia SoC·Host Interface, XCENA HW-SW Co-design). 성능(73%), CXL(27%).
- **해외**: 52건(+목록 189). NVIDIA 21, Microsoft 12, Google 11, OpenAI 4(ML Silicon Performance, Performance Modeling), Apple 4. 석·박사(58%), 연차 중앙값 8년.
- **차이**: 해외는 성능 모델링·워크로드 분석이 독립 직무가 많고 시니어 비중이 높다.
- **연차 중앙값**: 국내 3년 (7건 기준) · 해외 8년 (39건 기준)
- **사용자 관점**: Dnotitia System Architect(Host Interface)처럼 호스트 인터페이스 아키텍처를 따로 뽑는 경우는 PCIe/NVMe 지식이 직접 쓰인다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 8 (73%) | 49 (94%) |
| Ph.D./MS | 5 (45%) | 30 (58%) |
| CUDA/GPU | 4 (36%) | 22 (42%) |
| computer architecture | 1 (9%) | 21 (40%) |
| post-silicon/validation | 0 (0%) | 19 (37%) |
| design doc/cross-team | 1 (9%) | 19 (37%) |
| C++ | 4 (36%) | 18 (35%) |
| Ethernet/NIC | 1 (9%) | 18 (35%) |
| C | 1 (9%) | 16 (31%) |
| Linux | 0 (0%) | 15 (29%) |
| fleet/at scale | 0 (0%) | 15 (29%) |
| device driver | 1 (9%) | 14 (27%) |

국내 공고: [FuriosaAI Hardware - AI Chip Architect](https://furiosa.ai/careers?gh_jid=4005771201); [FuriosaAI Rack System Architect](https://furiosa.ai/careers?gh_jid=4008710201); [FuriosaAI Rack System Architect (Taiwan)](https://furiosa.ai/careers?gh_jid=4010102201); [Rebellions SoC Architect for Scale-Up and Scale-Out](https://rebellions.career.greetinghr.com/ko/o/200337); [Rebellions SoC Power Architecture Engineer](https://rebellions.career.greetinghr.com/ko/o/200338); [DEEPX (HW) NPU Architect](https://deepx.career.greetinghr.com/ko/o/114807); [Mobilint NPU Core Architect](https://mobilinthire.career.greetinghr.com/ko/o/212526); [Mobilint AI SoC Product Architect / Product Planning](https://mobilinthire.career.greetinghr.com/ko/o/238840); [XCENA (SW) HW SW Co-design Architect](https://xcena.career.greetinghr.com/ko/o/240539); [Dnotitia (Architecture) SoC Architect](https://dno.career.greetinghr.com/ko/o/206229); [Dnotitia (Architecture) System Architect (Host Interface)](https://dno.career.greetinghr.com/ko/o/245952)

해외 대표 공고: [NVIDIA Senior HPC Architect, Storage Management at Scale](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Architect--Storage-Management-at-Scale_JR2030470); [Google Networking Silicon Architect, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/113212449879925446-networking-silicon-architect-google-cloud); [Microsoft Principal Firmware Architect](https://apply.careers.microsoft.com/careers/job/1970393557079356); [Apple SoC QoS/Fabric Performance Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200691662/soc-qos-fabric-performance-engineer-platform-architecture); [OpenAI Software Security Architect, Operating Systems \| Consumer Devices](https://jobs.ashbyhq.com/openai/c15d4e1b-adcf-4809-91d5-17ba6b789092); [NVIDIA Senior High-Performance Storage Architect - NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Mumbai/Senior-High-Performance-Storage-Architect---NVIS_JR2024694); [Google Staff Software Engineer, Accelerators Systems Platforms Software Architect](https://www.google.com/about/careers/applications/jobs/results/105404257317855942-staff-software-engineer-accelerators-systems-platforms-software-architect); [Microsoft Principal Firmware Architect](https://apply.careers.microsoft.com/careers/job/1970393557053572); [Apple SoC QoS/Fabric Performance Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200691669-0157/soc-qos-fabric-performance-architect-platform-architecture); [OpenAI ML Silicon Performance Lead](https://jobs.ashbyhq.com/openai/67c8b37d-f856-4edf-adb7-1a5b0d07f6b3) 외 42건

#### L1.2 RTL·IP 설계(NPU·CPU·NoC) ★

- **정의**: RTL로 IP·서브시스템·SoC를 설계한다(NPU 코어, CPU/GPU 서브시스템, NoC, PCIe 컨트롤러, 메모리 컨트롤러).
- **국내**: 26건/9개사로 국내 기술직 중 가장 많다(DEEPX 10, Rebellions 4, XCENA 4 등). Verilog/SV(96%), FPGA/pre-silicon(62%), PCIe(54%), AMBA/AXI(54%), DDR/HBM(42%).
- **해외**: 40건(+목록 173). SpaceX 14(ASIC/RFIC), Microsoft 10(Maia·Cobalt·DPU), OpenAI 8(NoC·네트워크 데이터패스·SoC), Google 6. 이번 수집은 SW 우선이라 해외 RTL은 대부분 목록에만 있다.
- **차이**: 국내 NPU 회사는 설계 인력 수요가 SW보다 크다. 해외도 실리콘 직무가 전체 수집분에서 가장 많은 축이다.
- **연차 중앙값**: 국내 3년 (25건 기준) · 해외 4년 (27건 기준)
- **사용자 관점**: 관심 축 밖이다. 다만 PCIe 컨트롤러 IP(DEEPX PCIe Link Design)는 드라이버 관점의 PCIe 지식과 맞닿는다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Verilog/SV | 25 (96%) | 27 (68%) |
| performance/profiling | 15 (58%) | 37 (92%) |
| Python | 10 (38%) | 26 (65%) |
| pre-silicon/FPGA/emu | 16 (62%) | 14 (35%) |
| post-silicon/validation | 9 (35%) | 25 (62%) |
| PCIe | 14 (54%) | 13 (32%) |
| AMBA/AXI | 14 (54%) | 13 (32%) |
| LLM | 13 (50%) | 3 (8%) |
| computer architecture | 1 (4%) | 20 (50%) |
| STA/synthesis | 13 (50%) | 19 (48%) |
| Ph.D./MS | 13 (50%) | 18 (45%) |
| DDR/HBM | 11 (42%) | 5 (12%) |

국내 공고: [Rebellions IP Design Engineer](https://rebellions.career.greetinghr.com/ko/o/200336); [Rebellions RTL Engineer](https://rebellions.career.greetinghr.com/ko/o/229975); [Rebellions SoC/Subsystem Design Engineer](https://rebellions.career.greetinghr.com/ko/o/200334); [Rebellions SoC/Top Design Engineer](https://rebellions.career.greetinghr.com/ko/o/200328); [DEEPX (HW) NoC (Network-on-Chip) Design Engineer](https://deepx.career.greetinghr.com/ko/o/209721); [DEEPX (HW) GPU Subsystem Engineer](https://deepx.career.greetinghr.com/ko/o/209323); [DEEPX (HW) CPU Subsystem Engineer](https://deepx.career.greetinghr.com/ko/o/209320); [DEEPX (HW) SoC Design (Video Codec & Display Subsystem)](https://deepx.career.greetinghr.com/ko/o/208838); [DEEPX (HW) SoC Design (MIPI, ISP & DSC Subsystem)](https://deepx.career.greetinghr.com/ko/o/208799); [DEEPX (HW) Entry-level Engineering (Bachelor’s/Master’s/PhD/전문연구요원)](https://deepx.career.greetinghr.com/ko/o/208052); [DEEPX (HW) PCIE Link (Controller) Design Engineer](https://deepx.career.greetinghr.com/ko/o/184881); [DEEPX (HW) RTL Design Engineer (HW IP)](https://deepx.career.greetinghr.com/ko/o/114806) 외 14건

해외 대표 공고: [NVIDIA Senior ASIC Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer_JR2014886); [Google Senior SoC and IP Design Engineer, Networking, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/126361964703032006-senior-soc-and-ip-design-engineer-networking-google-cloud); [Microsoft Test Engineer (Silicon Engineering)](https://apply.careers.microsoft.com/careers/job/1970393557037863); [OpenAI ASIC Firmware Engineer, Modeling](https://jobs.ashbyhq.com/openai/e4ef18a1-f2f7-4920-a53c-aeadd184d124); [SpaceX Site Reliability Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8973113002?gh_jid=8973113002); [NVIDIA ASIC Design Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/ASIC-Design-Engineer---Hardware_JR2019840); [Google Silicon SoC RTL Design Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/101568427394507462-silicon-soc-rtl-design-lead-google-cloud); [Microsoft Senior Silicon Engineer](https://apply.careers.microsoft.com/careers/job/1970393557109844); [OpenAI RTL Design Engineer – Interconnect & Network Datapath](https://jobs.ashbyhq.com/openai/6cf91ff5-a811-435c-bf93-f3d958896599); [SpaceX ASIC/SOC DFT Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8686195002?gh_jid=8686195002) 외 30건

#### L1.3 설계 검증(DV)·에뮬레이션 ★

- **정의**: UVM 기반 설계 검증, 포멀 검증, 에뮬레이션(Palladium·ZeBu)이다.
- **국내**: 13건/8개사. UVM(85%), Verilog/SV(69%), PCIe(62%), UCIe/D2D(38%).
- **해외**: 23건(+목록 266, 해외 실리콘 수집분에서 가장 많음). Microsoft 12, NVIDIA 5, Apple 4. Python(87%), C(65%).
- **차이**: 해외 DV는 C/Python 비중이 높아 SW 역량을 더 본다.
- **연차 중앙값**: 국내 3년 (12건 기준) · 해외 3년 (17건 기준)
- **사용자 관점**: 관심 축 밖이다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Python | 5 (38%) | 20 (87%) |
| UVM | 11 (85%) | 17 (74%) |
| Verilog/SV | 9 (69%) | 16 (70%) |
| C | 0 (0%) | 15 (65%) |
| post-silicon/validation | 4 (31%) | 15 (65%) |
| PCIe | 8 (62%) | 11 (48%) |
| performance/profiling | 8 (62%) | 14 (61%) |
| pre-silicon/FPGA/emu | 8 (62%) | 13 (57%) |
| Ph.D./MS | 7 (54%) | 11 (48%) |
| C++ | 3 (23%) | 9 (39%) |
| CXL | 2 (15%) | 9 (39%) |
| design doc/cross-team | 3 (23%) | 9 (39%) |

국내 공고: [FuriosaAI Hardware - Design Verification Engineer](https://furiosa.ai/careers?gh_jid=4005782201); [FuriosaAI Hardware - Senior Design Verification Engineer](https://furiosa.ai/careers?gh_jid=4005781201); [Rebellions IP Design Verification Engineer](https://rebellions.career.greetinghr.com/ko/o/200326); [Rebellions SoC Design Verification Engineer](https://rebellions.career.greetinghr.com/ko/o/200325); [DEEPX (HW) SoC Bus Verification Engineer](https://deepx.career.greetinghr.com/ko/o/215736); [DEEPX (HW) Design Verification Engineer](https://deepx.career.greetinghr.com/ko/o/153990); [HyperAccel Jr. SoC Verification(경력)](https://hyperaccel.career.greetinghr.com/ko/o/227668); [HyperAccel Sr. SoC Verification(경력)](https://hyperaccel.career.greetinghr.com/ko/o/196727); [MangoBoost Design Verification Engineer](https://mangoboost.career.greetinghr.com/ko/o/110786); [XCENA (SoC) 디자인 검증 엔지니어 (SoC Design Verification Engineer)](https://xcena.career.greetinghr.com/ko/o/110601); [XCENA SoC 실리콘 검증 엔지니어 (SoC Silicon Validation Engineer)](https://xcena.career.greetinghr.com/ko/o/205740); [Dnotitia (SoC) Design Verification Engineer](https://dno.career.greetinghr.com/ko/o/196737) 외 1건

해외 대표 공고: [NVIDIA PCIe Design Verification Intern - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/PCIe-Design-Verification-Intern---Summer-2027_JR2026708); [Microsoft ASIC Design Verification Engineer](https://apply.careers.microsoft.com/careers/job/1970393557114290); [Apple Embedded Firmware Verification Engineer](https://jobs.apple.com/en-us/details/200684253/embedded-firmware-verification-engineer); [SpaceX Design Verification Engineer (Irvine)](https://boards.greenhouse.io/spacex/jobs/8971677002?gh_jid=8971677002); [NVIDIA Verification Engineer - PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---PCIE_JR2023400); [Microsoft Principal Design Verification Engineer](https://apply.careers.microsoft.com/careers/job/1970393557053182); [Apple 5G/4G Physical Layer Firmware Verification and Integration Engineer](https://jobs.apple.com/en-us/details/200698859/5g-4g-physical-layer-firmware-verification-and-integration-engineer); [SpaceX Sr. Full Chip Physical Verification Engineer (Silicon)](https://boards.greenhouse.io/spacex/jobs/8967880002?gh_jid=8967880002); [NVIDIA Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer--PCIE_JR2018537); [Microsoft Senior Design Verification Engineer - Fabric Interconnect](https://apply.careers.microsoft.com/careers/job/1970393557039425) 외 13건

#### L1.4 DFT·PD·STA·CAD·EDA ★

- **정의**: DFT(스캔·MBIST·ATPG), 물리 설계(PD), STA·타이밍 클로저, CAD/EDA 방법론이다.
- **국내**: 5건(Rebellions PD Frontend·Backend·DFT, DEEPX PD, Panmnesia PD).
- **해외**: 본문 6건 + 목록 255건(Apple·Google 실리콘). 본문은 거의 싣지 않았다.
- **차이**: 해외는 이 레이어 채용 규모가 매우 크다(목록 255건).
- **연차 중앙값**: 국내 3년 (2건 기준) · 해외 8년 (5건 기준)
- **사용자 관점**: 관심 축 밖이다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Python | 4 (80%) | 6 (100%) |
| performance/profiling | 1 (20%) | 6 (100%) |
| post-silicon/validation | 0 (0%) | 5 (83%) |
| STA/synthesis | 4 (80%) | 1 (17%) |
| DFT/scan/MBIST | 1 (20%) | 4 (67%) |
| C++ | 0 (0%) | 3 (50%) |
| CUDA/GPU | 0 (0%) | 3 (50%) |
| pre-silicon/FPGA/emu | 0 (0%) | 3 (50%) |
| bring-up | 0 (0%) | 3 (50%) |
| design doc/cross-team | 0 (0%) | 3 (50%) |
| Ph.D./MS | 0 (0%) | 3 (50%) |
| C | 0 (0%) | 2 (33%) |

국내 공고: [Rebellions Physical Design Engineer - Backend](https://rebellions.career.greetinghr.com/ko/o/200333); [Rebellions Physical Design Engineer - Frontend](https://rebellions.career.greetinghr.com/ko/o/200331); [Rebellions Physical Implementation Engineer - DFT](https://rebellions.career.greetinghr.com/ko/o/200332); [DEEPX (HW) SoC Physical Design Engineer](https://deepx.career.greetinghr.com/ko/o/172332); [Panmnesia Physical Design Engineer](https://www.panmnesia.com/careers_kr/apply/physical-design-engineer-exp/)

해외 대표 공고: [NVIDIA Senior HPC Storage Engineer - EDA Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Storage-Engineer_JR2014997); [Google Silicon Test and DFT Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/128113688589542086-silicon-test-and-dft-engineer-google-cloud); [OpenAI EDA Cloud & Developer Infrastructure Engineer](https://jobs.ashbyhq.com/openai/4f2d9849-ad00-48d5-a22f-0cb943723999); [SpaceX Sr. ASIC DFT Engineer (Silicon)](https://boards.greenhouse.io/spacex/jobs/8571283002?gh_jid=8571283002); [Google Silicon Test and DFT Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/101437199769051846-silicon-test-and-dft-engineer-google-cloud); [SpaceX Sr. SOC/ASIC Physical Design Engineer (Silicon)](https://boards.greenhouse.io/spacex/jobs/8977562002?gh_jid=8977562002)

#### L1.5 아날로그·SerDes·PHY·메모리 인터페이스 ★

- **정의**: 아날로그·혼성신호 회로, SerDes, DDR/HBM PHY, 고속 I/O, RF 회로다.
- **국내**: 11건(OPENEDGES DRAM PHY 7, DEEPX PHY·DDR, XCENA 고속 I/O, Panmnesia Analog). DDR/HBM(91%), SerDes/PHY(82%).
- **해외**: 31건(+목록 112). SpaceX 23(RFIC·전기광학 IC·위성 통신 회로), Apple·Google·Microsoft. PCB/회로도(55%).
- **차이**: 국내는 메모리 PHY IP 전문 회사(OPENEDGES)가 표본을 끌어올렸다.
- **연차 중앙값**: 국내 5년 (10건 기준) · 해외 5년 (31건 기준)
- **사용자 관점**: 관심 축 밖이다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| DDR/HBM | 10 (91%) | 1 (3%) |
| performance/profiling | 4 (36%) | 26 (84%) |
| SerDes/PHY | 9 (82%) | 8 (26%) |
| Ph.D./MS | 5 (45%) | 22 (71%) |
| Python | 6 (55%) | 21 (68%) |
| post-silicon/validation | 3 (27%) | 21 (68%) |
| STA/synthesis | 6 (55%) | 2 (6%) |
| PCB/schematic | 1 (9%) | 16 (52%) |
| Verilog/SV | 5 (45%) | 5 (16%) |
| PCIe | 4 (36%) | 3 (10%) |
| bring-up | 4 (36%) | 7 (23%) |
| C++ | 1 (9%) | 11 (35%) |

국내 공고: [DEEPX (HW) PHY Engineer](https://deepx.career.greetinghr.com/ko/o/207682); [DEEPX (HW) DDR Memory Subsystem SoC Engineer](https://deepx.career.greetinghr.com/ko/o/174453); [XCENA SoC 고속 인터페이스 설계 엔지니어 (SoC High Speed I/O Design Engineer)](https://xcena.career.greetinghr.com/ko/o/110621); [OPENEDGES (DRAM PHY) Senior Post-Silicon Validation Engineer](https://openedges.careers.team/job-descriptions/4bEmpNRzDM); [OPENEDGES (DRAM PHY) Physical Design Engineer](https://openedges.careers.team/job-descriptions/eB8qm418Kp); [OPENEDGES (DRAM PHY) Physical Implementation Engineer](https://openedges.careers.team/job-descriptions/xBEYMgaEgl); [OPENEDGES (DRAM PHY) Senior Digital Engineer](https://openedges.careers.team/job-descriptions/bqzoojeza4); [OPENEDGES (DRAM PHY) Junior Digital Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/pVEkqB60MB); [OPENEDGES (DRAM PHY) Senior Analog Engineer](https://openedges.careers.team/job-descriptions/V3z2dKd8MZ); [OPENEDGES (DRAM PHY) Junior Analog Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/5M0ng1Rz6G); [Panmnesia Analog Design Engineer](https://www.panmnesia.com/careers_kr/apply/analog-design-engineer-exp/)

해외 대표 공고: [NVIDIA Senior Digital Design Engineer - High-Speed I/O and Photonics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Digital-Design-Engineer---High-Speed-I-O-and-Photonics_JR2018150); [Google Senior SerDes Characterization Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/78939112295277254-senior-serdes-characterization-engineer-platforms); [Microsoft Principal SoC HW Analog/Functional Validation Engineer](https://apply.careers.microsoft.com/careers/job/1970393557039406); [Apple Senior High-Speed I/O Engineer](https://jobs.apple.com/en-us/details/200677121/senior-high-speed-i-o-engineer); [SpaceX RF Silicon Software Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8856971002?gh_jid=8856971002); [Google SerDes Characterization Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/75140986816078534-serdes-characterization-engineer-platforms); [Microsoft Senior SoC HW Analog/Functional Validation Engineer](https://apply.careers.microsoft.com/careers/job/1970393557039408); [Apple PHY Firmware Design & Development Engineer](https://jobs.apple.com/en-us/details/200696454-0881/phy-firmware-design-development-engineer); [SpaceX Sr. RF Silicon Software Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8842894002?gh_jid=8842894002); [Apple Mixed-Signal IP Firmware Engineer](https://jobs.apple.com/en-us/details/200629450/mixed-signal-ip-firmware-engineer) 외 21건

#### L1.6 패키징·소재·공정 ★

- **정의**: 반도체 패키징(FCBGA·2.5D/3D), 기판, 공정이다.
- **국내**: 0건.
- **해외**: 본문 3건(Apple 서울 Packaging Assembly Engineer 포함) + 목록 30건.
- **차이**: -
- **연차 중앙값**: 국내 명시 없음 · 해외 5년 (3건 기준)
- **사용자 관점**: 관심 축 밖이다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Python | 0 (0%) | 2 (67%) |
| Assembly | 0 (0%) | 2 (67%) |
| performance/profiling | 0 (0%) | 2 (67%) |
| design doc/cross-team | 0 (0%) | 2 (67%) |
| C | 0 (0%) | 1 (33%) |
| C++ | 0 (0%) | 1 (33%) |
| Linux | 0 (0%) | 1 (33%) |
| Linux kernel | 0 (0%) | 1 (33%) |
| device driver | 0 (0%) | 1 (33%) |
| Kubernetes/Docker | 0 (0%) | 1 (33%) |
| bring-up | 0 (0%) | 1 (33%) |
| post-silicon/validation | 0 (0%) | 1 (33%) |

해외 대표 공고: [NVIDIA Software Linux Engineer - Installation and Packaging](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Linux-Engineer---Installation-and-Packaging_JR2020906); [Apple Packaging Assembly Engineer](https://jobs.apple.com/en-us/details/200660418/packaging-assembly-engineer); [SpaceX Sr. IC Packaging Test Engineer, Silicon Technology (Starlink)](https://boards.greenhouse.io/spacex/jobs/8701719002?gh_jid=8701719002)

### 3.9 L0 시스템 HW

#### L0.1 보드·서버 HW·SI/PI ★

- **정의**: 가속기 카드·서버 보드 설계, 회로도·PCB, SI/PI(신호·전원 무결성), 고속 인터페이스 보드 검증이다.
- **국내**: 10건/7개사. SI/PI(90%), PCB(90%), DDR/HBM(70%), PCIe(60%).
- **해외**: 38건(+목록 175). Amazon 12(서버·Trainium 보드), Microsoft 7, Google 5, SpaceX 5, OpenAI 4. 신뢰성(84%).
- **차이**: 해외는 데이터센터 운영 신뢰성까지 보드 엔지니어에게 요구한다.
- **연차 중앙값**: 국내 5년 (9건 기준) · 해외 4년 (34건 기준)
- **사용자 관점**: 관심 축 밖이다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| SI/PI | 9 (90%) | 17 (45%) |
| PCB/schematic | 9 (90%) | 13 (34%) |
| performance/profiling | 3 (30%) | 27 (71%) |
| DDR/HBM | 7 (70%) | 10 (26%) |
| post-silicon/validation | 4 (40%) | 23 (61%) |
| PCIe | 6 (60%) | 7 (18%) |
| design doc/cross-team | 0 (0%) | 21 (55%) |
| bring-up | 5 (50%) | 13 (34%) |
| Ph.D./MS | 5 (50%) | 19 (50%) |
| fleet/at scale | 0 (0%) | 18 (47%) |
| Python | 4 (40%) | 16 (42%) |
| C | 3 (30%) | 7 (18%) |

국내 공고: [FuriosaAI Hardware - Senior HW System Engineer](https://furiosa.ai/careers?gh_jid=4005779201); [FuriosaAI Hardware - Signal/Power Integrity Engineer (On-/Off-Chip)](https://furiosa.ai/careers?gh_jid=4005774201); [DEEPX (HW) High-Speed Interface SI/PI Engineer](https://deepx.career.greetinghr.com/ko/o/207742); [DEEPX (HW) System HW Engineer](https://deepx.career.greetinghr.com/ko/o/114846); [HyperAccel HW System Engineer(경력)](https://hyperaccel.career.greetinghr.com/ko/o/190073); [Mobilint Hardware System Design Engineer (Senior)](https://mobilinthire.career.greetinghr.com/ko/o/239646); [XCENA HW 보드 개발](https://xcena.career.greetinghr.com/ko/o/237697); [Dnotitia (SoC) SoC PKG / Board HW Engineer](https://dno.career.greetinghr.com/ko/o/203022); [Panmnesia 하드웨어 엔지니어](https://www.panmnesia.com/careers_kr/apply/hardware-engineer-new/); [Panmnesia PCB Engineer](https://www.panmnesia.com/careers_kr/apply/pcb-engineer-exp/)

해외 대표 공고: [Amazon Senior Software Development Engineer - Linux Kernel, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10571464/senior-software-development-engineer-linux-kernel-aws-hardware-engineering); [NVIDIA Senior Signal and Power Integrity Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer---Hardware_JR2027748); [Google Senior SOC Hardware Engineer, Quality and Reliability, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/91106261797348038-senior-soc-hardware-engineer-quality-and-reliability-google-cloud); [Microsoft Principal Hardware Engineer - Networking](https://apply.careers.microsoft.com/careers/job/1970393557019464); [Apple iPhone Hardware Systems Engineer - SOC & System Performance](https://jobs.apple.com/en-us/details/200694588/iphone-hardware-systems-engineer-soc-system-performance); [OpenAI Signal Integrity Engineer](https://jobs.ashbyhq.com/openai/97507b0b-1d56-4801-ab20-4f22fe221593); [SpaceX Signal Integrity Engineer - Serdes, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8698729002?gh_jid=8698729002); [xAI Software Engineer, Super Intelligence](https://boards.greenhouse.io/spacex/jobs/8959567002?gh_jid=8959567002); [Amazon Sr. Cloud Hardware Engineer - Interconnects, Annapurna Labs](https://www.amazon.jobs/en/jobs/10611154/sr-cloud-hardware-engineer-interconnects-annapurna-labs); [NVIDIA Physical Design Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Power-Integrity-Engineer_JR2012889) 외 28건

#### L0.2 랙·전력·열·데이터센터 HW ★

- **정의**: 랙 단위 전력 공급·냉각(액체 냉각)·기구·데이터센터 하드웨어다.
- **국내**: 4건(FuriosaAI Rack Power·Rack Interconnect, 대만 포함). 국내는 FuriosaAI만 랙 단위 제품을 준비한다.
- **해외**: 9건(+목록 19). Apple 8(Private Cloud Compute 데이터센터 HW), Google 1.
- **차이**: -
- **연차 중앙값**: 국내 명시 없음 · 해외 7.5년 (6건 기준)
- **사용자 관점**: 관심 축 밖이다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| vLLM/serving | 4 (100%) | 1 (11%) |
| performance/profiling | 4 (100%) | 7 (78%) |
| design doc/cross-team | 0 (0%) | 9 (100%) |
| SI/PI | 4 (100%) | 3 (33%) |
| English | 4 (100%) | 1 (11%) |
| post-silicon/validation | 0 (0%) | 6 (67%) |
| fleet/at scale | 0 (0%) | 6 (67%) |
| bring-up | 0 (0%) | 5 (56%) |
| PCB/schematic | 0 (0%) | 5 (56%) |
| Ph.D./MS | 0 (0%) | 5 (56%) |
| Assembly | 2 (50%) | 0 (0%) |
| SerDes/PHY | 2 (50%) | 0 (0%) |

국내 공고: [FuriosaAI Rack Interconnect Engineer](https://furiosa.ai/careers?gh_jid=4008775201); [FuriosaAI Rack Interconnect Engineer (Taiwan)](https://furiosa.ai/careers?gh_jid=4010104201); [FuriosaAI Rack Power Engineer](https://furiosa.ai/careers?gh_jid=4008769201); [FuriosaAI Rack Power Engineer (Taiwan)](https://furiosa.ai/careers?gh_jid=4010103201)

해외 대표 공고: [Google Senior Rack Power Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/120211775546106566-senior-rack-power-engineer-platforms); [Apple Systems Debug Engineer – Data Center HWE](https://jobs.apple.com/en-us/details/200677784/systems-debug-engineer-data-center-hwe); [Apple Systems Electrical Engineer - Data Center Hardware](https://jobs.apple.com/en-us/details/200692842/systems-electrical-engineer-data-center-hardware); [Apple Data Center Hardware Engineering — Hardware System Integration Engineer](https://jobs.apple.com/en-us/details/200683623/data-center-hardware-engineering-hardware-system-integration-engineer); [Apple Senior Hardware Systems Engineer – Data Center HWE](https://jobs.apple.com/en-us/details/200680270/senior-hardware-systems-engineer-data-center-hwe); [Apple Data Center Hardware Engineering - Hardware System Integration Engineer](https://jobs.apple.com/en-us/details/200672785/data-center-hardware-engineering-hardware-system-integration-engineer); [Apple Systems Power Engineer](https://jobs.apple.com/en-us/details/200698281-0836/systems-power-engineer); [Apple Systems Power Engineer](https://jobs.apple.com/en-us/details/200681350/systems-power-engineer); [Apple Embedded Software Engineer - Thermal Management](https://jobs.apple.com/en-us/details/200698588/embedded-software-engineer-thermal-management)

### 3.10 횡단

#### X.1 포스트실리콘·시스템 검증·제조 테스트 ★★

- **정의**: 실리콘이 나온 뒤의 검증(포스트실리콘 밸리데이션), 시스템 통합 검증, 양산·제조 테스트(ATE·SLT), 하드웨어 진단이다.
- **국내**: 9건(FuriosaAI Silicon Validation·Productization·Server Compatibility 6, Rebellions Design Validation, DEEPX SoC SW Test, XCENA DQA). Python·Linux(각 78%), 드라이버(56%), AMBA/AXI(56%), bring-up(56%).
- **해외**: 79건(+목록 137). SpaceX 31, Google 24(TPU·Axion 실리콘·시스템 검증), Apple 9, NVIDIA 7. 신뢰성(68%), Python(72%), 석·박사(46%).
- **차이**: 국내 밸리데이션은 드라이버·테스트 코드를 직접 쓰는 SW 성격이 강하다(드라이버 56% vs 9%).
- **연차 중앙값**: 국내 5년 (4건 기준) · 해외 4년 (69건 기준)
- **사용자 관점**: 드라이버 지식으로 진입하기 쉬운 인접 직무다. FuriosaAI Silicon Validation처럼 "Linux 드라이버를 고치며 칩을 검증"하는 공고는 커널 경험이 그대로 쓰인다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Python | 7 (78%) | 57 (72%) |
| Linux | 7 (78%) | 18 (23%) |
| performance/profiling | 7 (78%) | 52 (66%) |
| post-silicon/validation | 7 (78%) | 37 (47%) |
| C | 6 (67%) | 28 (35%) |
| CUDA/GPU | 6 (67%) | 13 (16%) |
| vLLM/serving | 6 (67%) | 1 (1%) |
| device driver | 5 (56%) | 7 (9%) |
| AMBA/AXI | 5 (56%) | 1 (1%) |
| bring-up | 5 (56%) | 28 (35%) |
| Ph.D./MS | 0 (0%) | 36 (46%) |
| C++ | 4 (44%) | 30 (38%) |

국내 공고: [FuriosaAI Hardware QA Engineer - System Level Mechanical and Environmental Testing](https://furiosa.ai/careers?gh_jid=4008608201); [FuriosaAI Hardware - Silicon Validation Engineer (NPU SoC)](https://furiosa.ai/careers?gh_jid=4005772201); [FuriosaAI Hardware - Silicon Validation Team Lead (NPU SoC)](https://furiosa.ai/careers?gh_jid=4005773201); [FuriosaAI Productization & Validation Engineer (양산실장평가, 경력)](https://furiosa.ai/careers?gh_jid=4005776201); [FuriosaAI Scale-Up Ethernet Engineer (Network System Validation)](https://furiosa.ai/careers?gh_jid=4008681201); [FuriosaAI Server Compatibility and Integration](https://furiosa.ai/careers?gh_jid=4008612201); [Rebellions Design Validation Engineer](https://rebellions.career.greetinghr.com/ko/o/200327); [DEEPX (SW) System SoC SW Test Engineer](https://deepx.career.greetinghr.com/ko/o/171971); [XCENA (Solutions Development) DQA Validation & HW FA Engineer](https://xcena.career.greetinghr.com/ko/o/245888)

해외 대표 공고: [Amazon Senior Equipment Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10592136/senior-equipment-engineer-annapurna-labs); [NVIDIA Senior Site Reliability Engineering - Storage](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Site-Reliability-Engineering---Storage_JR2023556); [Google Senior Silicon Validation Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/120535930686579398-senior-silicon-validation-engineer-google-cloud); [Microsoft Senior Hardware Test Engineer](https://apply.careers.microsoft.com/careers/job/1970393557078619); [Apple Embedded Engineer for Networking Silicon Validation Team](https://jobs.apple.com/en-us/details/200676944-1451/embedded-engineer-for-networking-silicon-validation-team); [OpenAI Manufacturing Test Engineer](https://jobs.ashbyhq.com/openai/94172ebc-2219-40b4-ae04-c10be0fd2158); [SpaceX Site Reliability Engineer (High Performance Computing)](https://boards.greenhouse.io/spacex/jobs/8831632002?gh_jid=8831632002); [NVIDIA Senior PCIe Post-Silicon Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-PCIe-Post-Silicon-Validation-Engineer_JR2009405); [Google ATE Test Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/124242427333485254-ate-test-engineer-google-cloud); [Microsoft Senior SoC HW (Functional) Validation Engineer](https://apply.careers.microsoft.com/careers/job/1970393556942140) 외 69건

#### X.2 SW QA·테스트 자동화·CI ★

- **정의**: SW 품질 보증, 테스트 프레임워크, 테스트 자동화, CI/CD다.
- **국내**: 9건(FuriosaAI 3, Mobilint 2, XCENA 2, DEEPX, Dnotitia). Linux(67%), 드라이버(56%), PCIe(56%).
- **해외**: 본문 7건(Apple Core OS QE·Embedded QA) + 목록 34건.
- **차이**: 국내 QA는 드라이버·PCIe 수준까지 내려가는 경우가 많다.
- **연차 중앙값**: 국내 5년 (5건 기준) · 해외 5년 (5건 기준)
- **사용자 관점**: 인접 직무다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Python | 5 (56%) | 7 (100%) |
| design doc/cross-team | 1 (11%) | 6 (86%) |
| post-silicon/validation | 0 (0%) | 5 (71%) |
| Linux | 6 (67%) | 1 (14%) |
| device driver | 5 (56%) | 4 (57%) |
| PCIe | 5 (56%) | 0 (0%) |
| CUDA/GPU | 4 (44%) | 0 (0%) |
| LLM | 4 (44%) | 1 (14%) |
| CI/CD | 4 (44%) | 3 (43%) |
| C | 3 (33%) | 3 (43%) |
| performance/profiling | 3 (33%) | 3 (43%) |
| concurrency/lock | 0 (0%) | 3 (43%) |

국내 공고: [FuriosaAI Production Operation Engineer](https://furiosa.ai/careers?gh_jid=4008609201); [FuriosaAI Software Engineer - Test Framework and Test Case ](https://furiosa.ai/careers?gh_jid=4008597201); [FuriosaAI Software QA Engineer - Data Analysis and Test Operation](https://furiosa.ai/careers?gh_jid=4008598201); [DEEPX (SW) SQA (Software Quality Assurance) Engineer](https://deepx.career.greetinghr.com/ko/o/114818); [Mobilint Quality Engineer (Test/Server)](https://mobilinthire.career.greetinghr.com/ko/o/241887); [Mobilint Software QA Engineer](https://mobilinthire.career.greetinghr.com/ko/o/144484); [XCENA (SW) 소프트웨어 품질보증 엔지니어 (Software Quality Assurance Engineer)](https://xcena.career.greetinghr.com/ko/o/161103); [XCENA (SW) 테스트 자동화 및 CI/CD 엔지니어](https://xcena.career.greetinghr.com/ko/o/147042); [Dnotitia QA Engineer (Lead)](https://dno.career.greetinghr.com/ko/o/227362)

해외 대표 공고: [Apple Core Firmware Quality Engineer, Core OS](https://jobs.apple.com/en-us/details/200695579/core-firmware-quality-engineer-core-os); [Apple Senior Software Developer in Test - Embedded Sensors QE, Core OS](https://jobs.apple.com/en-us/details/200693977/senior-software-developer-in-test-embedded-sensors-qe-core-os); [Apple Embedded QA Engineer - Camera,  ISP FW & Driver](https://jobs.apple.com/en-us/details/200690499/embedded-qa-engineer-camera-isp-fw-driver); [Apple Embedded QA Engineering Lead - Camera,  ISP FW & Driver](https://jobs.apple.com/en-us/details/200699072/embedded-qa-engineering-lead-camera-isp-fw-driver); [Apple Software Development Engineer in Test - CoreOS Quality Engineer](https://jobs.apple.com/en-us/details/200678849/software-development-engineer-in-test-coreos-quality-engineer); [Apple Manager, Software Development Engineer in Test](https://jobs.apple.com/en-us/details/200697505/manager-software-development-engineer-in-test); [Apple Software Development Engineer in Test - Manager](https://jobs.apple.com/en-us/details/200693638/software-development-engineer-in-test-manager)

#### X.3 보안(HW·호스트·플랫폼) ★

- **정의**: 하드웨어·호스트·플랫폼 보안(보안 부팅, 신뢰 루트, attestation, 호스트 무결성, 기밀 컴퓨팅)이다. 사내 IT 보안 직무는 제외했다.
- **국내**: 4건(Rebellions Security Platform, Mobilint Product Cybersecurity, XCENA CXL Security Solution, Dnotitia 모의해킹).
- **해외**: 26건(+목록 19). Apple 11, Google·Microsoft·OpenAI(Host Assurance, First Party HW 보안) 각 3. secure boot(46%), C(62%).
- **차이**: 해외는 자체 하드웨어 보안(RoT·SPDM·호스트 보증)을 독립 직무로 크게 뽑는다.
- **연차 중앙값**: 국내 3년 (3건 기준) · 해외 5년 (13건 기준)
- **사용자 관점**: L2.1 부트 체인 학습과 함께 기초가 쌓인다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| Linux | 3 (75%) | 6 (23%) |
| C | 1 (25%) | 16 (62%) |
| C++ | 1 (25%) | 14 (54%) |
| Python | 2 (50%) | 11 (42%) |
| TF-A/secure boot | 2 (50%) | 12 (46%) |
| Kubernetes/Docker | 2 (50%) | 1 (4%) |
| fleet/at scale | 0 (0%) | 9 (35%) |
| design doc/cross-team | 0 (0%) | 9 (35%) |
| device driver | 0 (0%) | 8 (31%) |
| LLM | 1 (25%) | 7 (27%) |
| Rust | 1 (25%) | 6 (23%) |
| Go | 1 (25%) | 3 (12%) |

국내 공고: [Rebellions Security Platform Engineer (보안 플랫폼 개발)](https://rebellions.career.greetinghr.com/ko/o/243405); [Mobilint Product Cybersecurity Manager](https://mobilinthire.career.greetinghr.com/ko/o/246341); [XCENA (SW) CXL 보안 솔루션 엔지니어 (CXL Security Solution Engineer)](https://xcena.career.greetinghr.com/ko/o/147043); [Dnotitia Penetration Test Engineer (모의해킹 엔지니어)](https://dno.career.greetinghr.com/ko/o/246467)

해외 대표 공고: [Amazon Software Security Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10531458/software-security-engineer-annapurna-labs); [NVIDIA Senior Security Engineer, RTOS and Virtualization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Security-Engineer--RTOS-and-Virtualization_JR2023153); [Google Staff Software Engineer, Cloud Confidential Computing](https://www.google.com/about/careers/applications/jobs/results/101915577789883078-staff-software-engineer-cloud-confidential-computing); [Microsoft Senior Software Engineer - C++](https://apply.careers.microsoft.com/careers/job/1970393557045507); [Apple Software Development Engineer - Security, Core OS](https://jobs.apple.com/en-us/details/200689992/software-development-engineer-security-core-os); [OpenAI Security Engineer, Host Assurance](https://jobs.ashbyhq.com/openai/c7ac8c42-5718-492b-9e6e-bb6a05ee917a); [SpaceX Embedded Security Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8719857002?gh_jid=8719857002); [xAI Infrastructure Security Engineer, Bare Metal & Platform](https://boards.greenhouse.io/spacex/jobs/8946185002?gh_jid=8946185002); [NVIDIA Senior Product Security Lead – NVIDIA Jetson](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Security-Lead---NVIDIA-Jetson_JR2025433); [Google Staff Software Engineer, Kernel Security](https://www.google.com/about/careers/applications/jobs/results/108376222215348934-staff-software-engineer-kernel-security) 외 16건

#### X.4 FAE·솔루션 아키텍트·고객 엔지니어링 ★

- **정의**: FAE(Field Application Engineer), 솔루션 아키텍트, 고객 현장 엔지니어(FDE), 제품 엔지니어다.
- **국내**: 20건/8개사로 국내 기술직 중 RTL(L1.2) 다음으로 많다(DEEPX 6, FuriosaAI 3, XCENA 3). LLM(65%), Linux(75%), 영어(55%).
- **해외**: 7건(NVIDIA 서울 솔루션 아키텍트·DevTech 6, OpenAI FDE). 수집 범위 밖이라 적게 잡혔다.
- **차이**: 국내 스타트업은 고객 PoC를 직접 지원해야 해서 FAE 비중이 높다.
- **연차 중앙값**: 국내 3년 (15건 기준) · 해외 5년 (7건 기준)
- **사용자 관점**: 관심 축 밖이지만 한국 근무 빅테크 기술직(NVIDIA 서울)은 대부분 이 레이어다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| performance/profiling | 6 (30%) | 6 (86%) |
| Linux | 15 (75%) | 3 (43%) |
| CUDA/GPU | 7 (35%) | 5 (71%) |
| LLM | 13 (65%) | 1 (14%) |
| C | 11 (55%) | 1 (14%) |
| C++ | 11 (55%) | 1 (14%) |
| English | 11 (55%) | 3 (43%) |
| Python | 10 (50%) | 1 (14%) |
| PCIe | 5 (25%) | 3 (43%) |
| Ph.D./MS | 7 (35%) | 3 (43%) |
| BMC/Redfish | 1 (5%) | 2 (29%) |
| telemetry/observability | 0 (0%) | 2 (29%) |

국내 공고: [FuriosaAI Solution Architect - APAC](https://furiosa.ai/careers?gh_jid=4005946201); [FuriosaAI Solution Architect (Junior)](https://furiosa.ai/careers?gh_jid=4005964201); [FuriosaAI Solution Architect (Senior)](https://furiosa.ai/careers?gh_jid=4005953201); [DEEPX (SW_Entry-Level) Field Application Engineer for the Korea Market Clients](https://deepx.career.greetinghr.com/ko/o/244700); [DEEPX (SW_Entry-Level) Field Application Engineer for the US Market Clients](https://deepx.career.greetinghr.com/ko/o/244689); [DEEPX (SW_Entry-Level) Field Application Engineer for the Japan Market Clients](https://deepx.career.greetinghr.com/ko/o/243798); [DEEPX (SW_Entry-Level) Field Application Engineer for the China Market Clients](https://deepx.career.greetinghr.com/ko/o/236303); [DEEPX (Global CS) Senior Field Application Engineer – Global](https://deepx.career.greetinghr.com/ko/o/147563); [DEEPX (HW/SW) Field Application Engineer](https://deepx.career.greetinghr.com/ko/o/146372); [HyperAccel Field Application Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/194647); [Mobilint Hardware Application  Engineer](https://mobilinthire.career.greetinghr.com/ko/o/133040); [Mobilint NPU Field Application Engineer](https://mobilinthire.career.greetinghr.com/ko/o/171219) 외 8건

해외 대표 공고: [NVIDIA Solutions Architect, Pre-training and Post-training](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect--Post-Training_JR2010147); [OpenAI Forward Deployed Engineer (FDE) - AI Infra - SF](https://jobs.ashbyhq.com/openai/7472e486-0aa6-4f9d-86da-2105a42b2dce); [NVIDIA Solutions Architect - AI Factory](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Factory_JR2020985); [NVIDIA Solutions Architect - AI Technology Center for Physical AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Technology-Center-for-Physical-AI_JR2018374); [NVIDIA Senior Firmware Application Engineer - System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Firmware-Application-Engineer---System-Software_JR2029386); [NVIDIA Senior Networking PCIe Application Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Networking-PCIe-Application-Engineer_JR2012763); [NVIDIA Hardware Systems Application Engineer - CSP](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Systems-Application-Engineer---CSP_JR2013593)

#### X.5 엔지니어링 매니저·기술 PM ★

- **정의**: 엔지니어링 매니저, 테크 리드형 관리직, 기술 PM이다.
- **국내**: 1건(DEEPX 기능 안전 매니저). 국내는 "Part Lead"를 개별 레이어 공고로 낸다(Rebellions System FW·Connectivity Part Lead).
- **해외**: 47건(+목록 120). Google 25, NVIDIA 8, Apple 8. 연차 중앙값 8년.
- **차이**: -
- **연차 중앙값**: 국내 3년 (1건 기준) · 해외 8년 (44건 기준)
- **사용자 관점**: 현재 단계에서는 해당 없다.

| 키워드 | 국내 | 해외 |
|---|---|---|
| LLM | 1 (100%) | 5 (11%) |
| debug tools | 1 (100%) | 5 (11%) |
| English | 1 (100%) | 0 (0%) |
| performance/profiling | 0 (0%) | 36 (77%) |
| design doc/cross-team | 0 (0%) | 25 (53%) |
| Ph.D./MS | 0 (0%) | 23 (49%) |
| fleet/at scale | 0 (0%) | 22 (47%) |
| bring-up | 0 (0%) | 21 (45%) |
| C | 0 (0%) | 19 (40%) |
| C++ | 0 (0%) | 17 (36%) |
| post-silicon/validation | 0 (0%) | 17 (36%) |
| Linux | 0 (0%) | 14 (30%) |

국내 공고: [DEEPX (R&D) Safety Manager (ISO 26262)](https://deepx.career.greetinghr.com/ko/o/114836)

해외 대표 공고: [NVIDIA Senior Manager, Storage Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Engineering_JR2024280); [Google Software Engineering Manager, Kernel Development](https://www.google.com/about/careers/applications/jobs/results/137762597834236614-software-engineering-manager-kernel-development); [Microsoft Principal AI Optimization Software Engineering Manager](https://apply.careers.microsoft.com/careers/job/1970393557043540); [Apple Security Software Engineering Manager - Systems & Kernel](https://jobs.apple.com/en-us/details/200692562/security-software-engineering-manager-systems-kernel); [OpenAI Engineering Manager, Robotics Embedded Systems](https://jobs.ashbyhq.com/openai/70cfa7de-bf97-41e3-9784-8e123439a1d8); [SpaceX Electrical Test Engineering Manager](https://boards.greenhouse.io/spacex/jobs/8831208002?gh_jid=8831208002); [NVIDIA Senior Manager, Storage Production Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Production-Engineering_JR2021663); [Google Silicon Software Engineering Manager, Embedded Systems](https://www.google.com/about/careers/applications/jobs/results/72392324784497350-silicon-software-engineering-manager-embedded-systems); [Microsoft Principal Software Engineer Manager, Windows Hardware Security](https://apply.careers.microsoft.com/careers/job/1970393557055290); [Apple Software Engineering Manager, cloudOS Core Systems](https://jobs.apple.com/en-us/details/200694835/software-engineering-manager-cloudos-core-systems) 외 37건


## 4. 국내와 해외의 구조 차이 요약

| 레이어군 | 국내 NPU 스타트업 | 빅테크 | 의미 |
|---|---|---|---|
| L8 서비스·플랫폼 | 자사 칩을 vLLM에 붙이고 고객 PoC 클러스터를 운영한다. 스토리지 서비스 직무는 없다. | 추론 서빙·플릿 인프라·분산 스토리지가 각각 큰 직무군이다(스토리지만 23건). | 해외 스토리지 서비스(L8.3)는 NVMe 아래쪽 지식을 위로 확장할 수 있는 해외 전용 진입로다. |
| L7 모델·프레임워크 | 양자화·모델 최적화(엣지 NPU)가 독립 직무다. 학습 프레임워크는 없다. | 학습용 자체 칩(Trainium·Maia·TPU)을 가진 회사가 프레임워크·분산 학습 팀을 크게 둔다. | 국내 NPU는 추론 중심, 빅테크는 학습까지 포함한다. |
| L6 컴파일러 | 6개사가 각자 컴파일러를 만든다. 석사 우대·필수. | XLA·Neuron·Triton·MLIR 팀. 오픈소스 업스트림 기여를 자주 적는다. | 요구 내용은 거의 같다. |
| L5 런타임·라이브러리 | 런타임·SDK·커널 언어·시뮬레이터를 작은 팀이 나눠 맡고 SDK·DevEx가 독립 직무다. | CUDA UMD·Neuron Runtime·OpenAI 가속기 런타임처럼 HW 경계(커맨드 큐·메모리 매핑·시뮬레이터)를 깊게 판다. | NVMe 큐 모델 지식이 런타임 설계 설명에 그대로 쓰인다. |
| L4 통신·네트워크 | RDMA·CCL·CXL·칩렛(UCIe)·Scale-up Ethernet. CXL 요구가 해외보다 훨씬 많다(19% vs 1%). | 클라우드 자체 NIC(EFA·ENA·Nitro·DOCA)의 드라이버·펌웨어, 데이터센터·위성 네트워크. | NIC 드라이버는 NVMe 드라이버와 같은 패턴이라 해외 진입에 유리하다. |
| L3 커널·OS | PCIe 가속기 드라이버가 중심이다(국내 SW 직무 중 수요가 가장 뚜렷함). 가상화·커널 코어·스토리지 스택 전용 직무는 거의 없고 드라이버 공고의 우대 항목으로 들어 있다. | 가상화(60건, Amazon Nitro·Firecracker 중심), 커널 코어·자체 OS(Apple Core OS·Amazon Linux), NVMe/SSD(Amazon), GPU 드라이버(NVIDIA·Apple)가 각각 독립 직무다. | 국내외 격차가 가장 큰 군이다. 해외는 커널 직무를 세분해 뽑고 연차를 더 요구한다(드라이버 중앙값 국내 3년 vs 해외 8년). |
| L2 펌웨어 | SoC 부트·Command Processor·전력관리. 부트로더·TF-A·JTAG·pre-silicon이 필수에 가깝고 시니어(중앙값 10년) 편중. | 임베디드·SoC 펌웨어가 SW 중 표본이 가장 크고(95건) 연차 요구는 낮다(중앙값 4년). BMC·UEFI 같은 서버 플랫폼 펌웨어가 따로 있다. | 해외 펌웨어는 신입~중급 진입 기회가 상대적으로 넓다. |
| L1 실리콘 | 국내 기술직 중 비중이 가장 크다(RTL 26건이 단일 최대). | 수집분 중 목록 건수가 가장 많다(DV 266, PD/DFT 255, 아키텍처 189). | 양쪽 모두 실리콘 인력 수요가 SW보다 크다. |
| L0 시스템 HW | 카드·보드·SI/PI, FuriosaAI만 랙 단위. | 서버·랙·데이터센터 HW 전체. | - |
| 횡단 X | FAE·솔루션(20건)이 많고, 밸리데이션·QA가 드라이버 코드까지 내려간다. | 포스트실리콘·시스템 검증(79건)과 엔지니어링 매니저가 많다. | 국내 밸리데이션·QA는 드라이버 경력으로 들어가기 쉬운 인접 직무다. |

공통으로 보이는 흐름은 세 가지다.

1. **같은 "드라이버"라도 대상이 다르다.** 국내는 NPU 카드(PCIe 엔드포인트) 드라이버, 해외는 GPU 드라이버·NIC 드라이버·가상화 디바이스(Nitro)·SSD(Nitro SSD)로 나뉜다. 기술 패턴(BAR·디스크립터 큐·doorbell·MSI-X·DMA·IOMMU)은 모두 같다.
2. **해외는 "운영되는 시스템"을 전제로 쓴다.** 해외 공고는 설계 문서, 팀 간 협업, 대규모 운영(fleet), 텔레메트리, on-call을 반복해서 적는다. 국내 공고는 칩을 처음 살리는 일(bring-up, pre-silicon, 고객 PoC)을 적는다.
3. **가상화와 스토리지는 해외에서 독립 직무, 국내에서는 우대 항목이다.** SR-IOV/VFIO/QEMU와 NVMe/SPDK는 국내에서는 드라이버 공고의 가산점이고, 해외에서는 그 자체가 직무(EC2 Nitro, Firecracker, Nitro SSD, LibNVMe, DGX Cloud Storage)다.

## 5. 사용자 기준 우선순위 (SW 레이어)

| 레이어 | 관심 | 국내 수요 | 해외 수요 | 이미 가진 근거 | 주요 갭 | 다음 행동 |
|---|---|---|---|---|---|---|
| L3.1 가속기 커널 드라이버 | ★★★ | 높음(7건/5개사) | 중간(17건, GPU 중심) | NVMe pci.c 분석, blk-mq↔MSI-X 매핑, PRP/SGL DMA, MSI-X→LAPIC 실측, drgn 디버깅 | 직접 쓴 PCIe 드라이버, dma-buf/P2PDMA, AER·리셋 복구 | QEMU edu(또는 자체 모델) 디바이스용 드라이버를 probe→BAR→MSI-X→DMA→리셋까지 작성 |
| L3.2 스토리지 I/O 스택 | ★★★ | 거의 없음(XCENA CXL+SSD) | Amazon 중심(LibNVMe·Nitro SSD·EBS), NVIDIA | NVMe/blk-mq/SPDK 분석, BaM·GIDS, QEMU NVMe SR-IOV | SSD 내부(FTL·GC·WL) 서술, 유저스페이스 NVMe 라이브러리 설계 경험 | SPDK NVMe 드라이버 vs 커널 NVMe 드라이버 비교 문서를 "LibNVMe형 설계" 관점으로 재정리 |
| L3.3 가상화 | ★★★ | 우대 항목으로만 | 매우 높음(60건) | QEMU 11.1 + Linux 7.2 NVMe SR-IOV 공동 개발 환경 | KVM 내부(VM exit·EPT), virtio, VFIO 내부, Rust | Firecracker virtio-blk 경로를 NVMe 경로와 비교 정리, VFIO로 NVMe VF를 게스트에 패스스루해 IOMMU 매핑 추적 |
| L4.2 RDMA·NIC·DPU | ★★★ | 낮음(2건) | 높음(33건, Amazon·NVIDIA) | NVMe 큐 모델, SPDK(커널 우회) | netdev 서브시스템, RDMA verbs, DPDK | DPDK를 SPDK와 나란히 분석하고, rdma-core(soft-RoCE)로 QP/CQ 실습 |
| L5.1 디바이스 런타임 | ★★★ | 중간(4건) | 중간(16건) | SPDK 유저스페이스 큐, BaM GPU 측 큐 | 디바이스 메모리 할당자, 스트림/이벤트 의존성 추적 | NVMe 큐 모델과 CUDA 스트림/이벤트 모델 대응표 작성 |
| L2.2 SoC·디바이스 펌웨어 | ★★ | 중간(8건, 시니어) | 높음(95건, 중급) | 호스트 쪽 큐 드라이버 이해 | 부트 체인, RTOS, JTAG | Zephyr를 QEMU에서 돌리고 mailbox/큐 처리 펌웨어 작성 |
| L2.1 부트·보안 부트 | ★★ | 펌웨어 공고 공통 필수 | 낮음(서버는 UEFI) | - | TF-A·U-Boot·ARM EL | QEMU virt(arm64)에서 TF-A→U-Boot→Linux 부팅을 gdb로 추적 |
| L3.5 호스트 시스템SW·RAS | ★★ | 높음(14건, "시스템SW" 직무명) | 중간(30건+목록 158) | drgn, eBPF telemetryd | MCTP/PLDM·관리 인터페이스 | telemetryd에 PCIe AER·NVMe SMART 수집을 붙여 헬스 모니터 사례로 정리 |
| L8.3 분산 스토리지 서비스 | ★★ | 없음 | 중간(23건) | NVMe 아래쪽 경로 | 복제·일관성·메타데이터 | DAOS·Ceph 구조를 NVMe/SPDK 백엔드 관점으로 읽기 |
| L4.4 CXL·스케일업 | ★★ | 중간(4건+CXL 회사 우대) | 낮음 | PCIe 분석 | CXL.mem/CXL.cache 프로토콜 | Linux CXL 서브시스템(drivers/cxl)과 QEMU CXL 디바이스로 실습 |

정리하면 국내에서는 **L3.1 가속기 드라이버**가 주 표적이고 L2.2 펌웨어·L3.5 시스템SW·X.1 밸리데이션이 인접 표적이다. 해외에서는 **L3.3 가상화·L3.2 스토리지 I/O·L4.2 NIC**가 같은 기술로 들어갈 수 있는 직무다. 두 시장을 함께 노린다면 공통 기반(PCIe·DMA·IOMMU·큐 모델) 위에 국내용 부트 체인과 해외용 가상화(KVM/VFIO)를 하나씩 얹는 순서가 효율적이다.

## 6. 방법과 한계

- 분류 스크립트는 작업 세션 스크래치패드(`lay/classify.py`, `lay/stats.py`)에 있었다. 제목 정규식(약 50개 규칙, 우선순위 순) → 일반 제목이면 팀명·본문 키워드 점수(레이어별 정규식 일치 수가 2 이상인 최댓값) → 없으면 원래 수집 시 분류(국내 cat, 빅테크 bucket)로 정했다.
- 국내 공고 중 사내 IT·정보보안·영업·인재풀(Talent Pool) 공고는 뺐고, 일부(약 30건)는 제목만으로 애매해 수동으로 레이어를 정했다(예: FuriosaAI "Kernel Programming"은 OS 커널이 아니라 연산 커널이므로 L5.2).
- 빅테크 본문은 회사당 150건 상한 안에서 SW 레이어를 먼저 실었으므로, 빅테크의 실리콘·보드·모델 레이어 건수는 실제 비중보다 작다. 목록 공고는 본문이 없어 키워드 집계에 들어가지 않는다.
- Meta·Tesla는 채용 사이트가 자동 접근을 막아 포함하지 않았다([[bigtech-jd/README]] §2).
- 키워드 %는 공고 단위 등장 여부다. 같은 단어가 회사 소개에만 나와도 센다. 연차 중앙값은 경력 필드에서 "N years/N년" 중 가장 작은 수를 뽑아 계산했고, 연차를 적지 않은 공고는 빠진다(국내는 미기재가 많다).
