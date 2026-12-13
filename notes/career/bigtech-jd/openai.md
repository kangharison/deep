# OpenAI — AI 가속기·시스템 스택 관련 공개 JD 추출

- **출처(공식 채용 페이지)**: https://openai.com/careers
- **데이터 소스**: Ashby 공개 posting API (`api.ashbyhq.com/posting-api/job-board/openai`)
- **확인 날짜**: 2026-12-13
- **본문 수록 공고**: 63건
- **회사·조직 메모**: Scaling 조직(Hardware/Compute/Fleet/Runtime/Inference/Supercomputing)이 자체 가속기와 GPU 슈퍼컴퓨터 스택을 만든다. "Host Systems Software Engineer"가 Linux 커널 드라이버·RDMA·PCIe/DMA·SR-IOV·IOMMU·dma-buf를 요구해 사용자 공부 축과 가장 가깝다. 서울 공고 13건은 전부 영업·GTM·FDE·마케팅이라 제외.
- **범위·추출 방법**: 보드 전체 904건을 부서·팀 단위로 훑고 모호한 약 25건은 본문을 읽어 65건을 포함, 지역 중복 2건을 합쳐 63건 전부 본문 수록(상한 미만). 연차를 명시한 공고는 15건뿐이다. 제거한 공통 문구: "About OpenAI" 이하(회사 소개·EEO·배경조사·장애 편의·개인정보), 일부 공고의 Compensation Range 섹션. 직무별 수출통제 문구는 남겼다. Ashby는 공고별 API가 없어 API URL은 보드 URL이다.
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로다. 같은 회사 공고의 40% 이상에 글자 그대로 반복되는 섹션(회사 소개·EEO·복리후생 등)만 §1에 한 번 싣고 각 공고에서는 생략했다.
- 관련 문서: [[README]] (빅테크 인덱스), 한국 NPU 회사 JD는 [[npu-company-jd/README]], 레이어별 공통 요구는 [[common-stack-requirements]]

## 1. 공통 안내 (여러 공고에 동일하게 반복되는 섹션)

반복 섹션 없음 — 각 공고 본문을 그대로 실었다.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [Embedded Systems Software Engineer, Linux Kernel & BSP \| Consumer Devices](https://jobs.ashbyhq.com/openai/20f525b7-f958-4c95-a055-f914ab3adb95) | 커널·디바이스 드라이버·가상화 | Consumer Devices / Software | 명시 없음 | San Francisco | S |
| 2 | [Host Systems Software Engineer](https://jobs.ashbyhq.com/openai/87e5f8c3-3337-480a-9db2-e4cef5db909b) | 커널·디바이스 드라이버·가상화 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) | S |
| 3 | [Operating Systems Engineer \| Consumer Devices](https://jobs.ashbyhq.com/openai/efed424b-e025-400f-8ac3-73e962b85751) | 커널·디바이스 드라이버·가상화 | Consumer Devices / Software | 명시 없음 | San Francisco | S |
| 4 | [Operating Systems Engineer, Linux Kernel \| Consumer Devices](https://jobs.ashbyhq.com/openai/f0529a1d-fb6a-4229-a590-8caff1785bb3) | 커널·디바이스 드라이버·가상화 | Consumer Devices / Software | 명시 없음 | San Francisco | S |
| 5 | [Software Engineer, Research Sandboxing](https://jobs.ashbyhq.com/openai/c1316397-25bb-4add-9e9d-0e3ea8ba929a) | 커널·디바이스 드라이버·가상화 | Scaling / Compute | 명시 없음 | San Francisco; New York City; London, UK | S |
| 6 | [ASIC Firmware Engineer, Modeling](https://jobs.ashbyhq.com/openai/e4ef18a1-f2f7-4920-a53c-aeadd184d124) | 펌웨어·부트·BSP·BMC | Scaling / Hardware | 5+ years of experience working in embedded SW space | San Francisco | A |
| 7 | [Firmware Engineer, RTOS, Consumer Devices](https://jobs.ashbyhq.com/openai/2710d0c7-8f1c-4e1a-bf7a-4000fc5a8d68) | 펌웨어·부트·BSP·BMC | Consumer Devices / Software | Have deep experience shipping embedded systems (around 10+ years) | San Francisco (Hybrid) | A |
| 8 | [Firmware Engineer, Robotics](https://jobs.ashbyhq.com/openai/3f99bfef-5b1a-48ea-aed0-2dbd57b12722) | 펌웨어·부트·BSP·BMC | Robotics / Robotics | 명시 없음 | San Francisco (OnSite) | A |
| 9 | [Systems Software Engineer, BMC & Management Plane](https://jobs.ashbyhq.com/openai/21229750-8bd1-4134-a20e-2a8922b88806) | 펌웨어·부트·BSP·BMC | Scaling / Hardware | 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in low-level system software, embedded software, firmware... | San Francisco (Hybrid) | A |
| 10 | [Security Engineer, Host Assurance](https://jobs.ashbyhq.com/openai/c7ac8c42-5718-492b-9e6e-bb6a05ee917a) | 시스템SW·플랫폼SW | Security / Security | 명시 없음 | San Francisco (Hybrid) | A |
| 11 | [Software Engineer, Compute - Storage](https://jobs.ashbyhq.com/openai/7649205e-20dc-4bb4-9358-69474a851132) | 시스템SW·플랫폼SW | Scaling / Compute | 명시 없음 | San Francisco; Seattle; London, UK (Hybrid) | S |
| 12 | [Software Engineer, Compute Foundations Systems](https://jobs.ashbyhq.com/openai/770d5c3f-4e72-4b49-aec4-d444e8ad7a64) | 시스템SW·플랫폼SW | Scaling / Supercomputing | 명시 없음 | San Francisco | A |
| 13 | [Software Engineer, Host Assurance](https://jobs.ashbyhq.com/openai/0b9e565a-ae5f-40fc-8350-b59f71f76df1) | 시스템SW·플랫폼SW | Security / Security | 명시 없음 | San Francisco (Hybrid) | A |
| 14 | [Software Engineer, Platform Systems](https://jobs.ashbyhq.com/openai/4349f80b-3518-4e4d-b9eb-3e5e9b490cc7) | 시스템SW·플랫폼SW | Scaling / Systems | 명시 없음 | London, UK; San Francisco | A |
| 15 | [Software Security Architect, Operating Systems \| Consumer Devices](https://jobs.ashbyhq.com/openai/c15d4e1b-adcf-4809-91d5-17ba6b789092) | 시스템SW·플랫폼SW | Consumer Devices / Software | 명시 없음 | San Francisco; Seattle | A |
| 16 | [System Performance Engineer, Consumer Devices](https://jobs.ashbyhq.com/openai/3fe77c71-1f20-45b5-8291-62f0d2104989) | 시스템SW·플랫폼SW | Consumer Devices / Software | 명시 없음 | San Francisco (Hybrid) | A |
| 17 | [Systems Software Engineer, Security, First Party Hardware](https://jobs.ashbyhq.com/openai/1c48f39f-60ea-4636-87ed-8b4b4f5243e5) | 시스템SW·플랫폼SW | Scaling / Hardware | 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in hardware security, embedded security, firmware securit... | San Francisco (Hybrid) | A |
| 18 | [Connectivity Software Engineer, Consumer Devices](https://jobs.ashbyhq.com/openai/9b2c68f2-5ce8-44f9-a30c-d8016ac66d86) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Consumer Devices / Software | 명시 없음 | San Francisco (Hybrid) | A |
| 19 | [Network Infrastructure Engineer, Global Network Infra (WAN)](https://jobs.ashbyhq.com/openai/9f7371c4-e306-4a45-a400-aa2843fabd85) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Scaling / Compute | 명시 없음 | San Francisco (Hybrid) | A |
| 20 | [Network Operations Engineer, AI Networking](https://jobs.ashbyhq.com/openai/bbad4315-1f13-4b2f-b595-cf1287274f2f) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Scaling / Compute | 5+ years of experience operating large-scale data center, cloud, AI, or HPC network infrastructure | San Francisco | A |
| 21 | [Networking Operating System Firmware Engineer](https://jobs.ashbyhq.com/openai/f6b9903c-9034-436b-a4ec-4c8643a6d0dd) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) | A |
| 22 | [Software Engineer, Collective Communication](https://jobs.ashbyhq.com/openai/340c0c22-8d8f-4232-b17e-f642b64c25c3) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Scaling / Systems | 명시 없음 | San Francisco | A |
| 23 | [Software Engineer, Core Network Engineering](https://jobs.ashbyhq.com/openai/1fec5ecd-5b7b-45bc-bc8c-ac7184565551) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Scaling / Compute | 명시 없음 | San Francisco | A |
| 24 | [Software Engineer, AI accelerator Runtime](https://jobs.ashbyhq.com/openai/9248eab6-74e0-4940-98eb-ca09b17da532) | 런타임·SDK·연산커널 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) | B |
| 25 | [Software Engineer, Model Runtime](https://jobs.ashbyhq.com/openai/ec317080-e2d2-4a73-93e6-e0a9ae6fdf96) | 런타임·SDK·연산커널 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) | B |
| 26 | [Technical Lead - Training Runtime, Data(set) Movement](https://jobs.ashbyhq.com/openai/4cbbf0b1-7c0b-4c42-bf38-48377f847e91) | 런타임·SDK·연산커널 | Scaling / Runtime | 명시 없음 | San Francisco (Hybrid) | B |
| 27 | [Training - Runtime Foundations Engineer](https://jobs.ashbyhq.com/openai/0fc4742f-21f9-40a3-925e-adeb0a6920c1) | 런타임·SDK·연산커널 | Scaling / Runtime | 명시 없음 | San Francisco (Hybrid) | B |
| 28 | [Software Engineer, TPU Compilers](https://jobs.ashbyhq.com/openai/0a6f6736-8743-4528-b17c-4e1f4f8ea45c) | ML 컴파일러 | Scaling / Workload | 명시 없음 | San Francisco (Hybrid) |  |
| 29 | [EDA Cloud & Developer Infrastructure Engineer](https://jobs.ashbyhq.com/openai/4f2d9849-ad00-48d5-a22f-0cb943723999) | ML 시스템 성능·인프라 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) | B |
| 30 | [Forward Deployed Engineer (FDE) - AI Infra - SF](https://jobs.ashbyhq.com/openai/7472e486-0aa6-4f9d-86da-2105a42b2dce) | ML 시스템 성능·인프라 | Scaling / Hardware | Bring 5+ years of engineering or technical deployment experience that includes customer-facing work | San Francisco (Hybrid) | B |
| 31 | [Principal Software Engineer, Model Serving Platform (Performance)](https://jobs.ashbyhq.com/openai/afbb911e-31db-4cfc-959a-87bbe8912f09) | ML 시스템 성능·인프라 | Core Product & Platform / Core Product & Platform \| API | 명시 없음 | San Francisco (Hybrid) | B |
| 32 | [Software Engineer, CI/CD & ML Infrastructure](https://jobs.ashbyhq.com/openai/a5dd77a2-9ab1-4165-98aa-c7bb0260985b) | ML 시스템 성능·인프라 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) | B |
| 33 | [Software Engineer, Compute Foundations](https://jobs.ashbyhq.com/openai/40f2f959-20f8-40ca-8b8c-154b6774193a) | ML 시스템 성능·인프라 | Scaling / Supercomputing | 명시 없음 | San Francisco | B |
| 34 | [Software Engineer, Compute Infrastructure](https://jobs.ashbyhq.com/openai/ca300a6d-a2a7-4580-aad7-323fbdfee7b1) | ML 시스템 성능·인프라 | Scaling / Compute | 명시 없음 | San Francisco; New York City; Seattle; London, UK (Hybrid) | B |
| 35 | [Software Engineer, Developer Productivity - Inference Runtime](https://jobs.ashbyhq.com/openai/9d48e2e6-41a9-4a90-8b3b-6cc960e95c2f) | ML 시스템 성능·인프라 | Scaling / Runtime | 명시 없음 | San Francisco; Seattle (Hybrid) | B |
| 36 | [Software Engineer, Fleet Infrastructure](https://jobs.ashbyhq.com/openai/a58add97-1968-4d5c-b504-ab62bea12df3) | ML 시스템 성능·인프라 | Scaling / Fleet Clusters | 명시 없음 | San Francisco; New York City | B |
| 37 | [Software Engineer, Fleet Management](https://jobs.ashbyhq.com/openai/7809102e-e82a-4678-bf7c-221de8acc0d6) | ML 시스템 성능·인프라 | Scaling / Fleet Clusters | 명시 없음 | San Francisco; New York City | B |
| 38 | [Software Engineer, Frontier Systems - Power Management](https://jobs.ashbyhq.com/openai/633d5574-92e4-4327-9783-7ea831223dea) | ML 시스템 성능·인프라 | Scaling / Frontiers Clusters | 7+ years of software engineering experience with a focus on solving large-scale, system-level challenges | San Francisco | B |
| 39 | [Software Engineer, GPU Infrastructure - HPC](https://jobs.ashbyhq.com/openai/f58cb1eb-9642-4a4d-a14d-d7a57d583a11) | ML 시스템 성능·인프라 | Scaling / Fleet Clusters | 명시 없음 | San Francisco; New York City | B |
| 40 | [Software Engineer, Inference Services - Multicloud](https://jobs.ashbyhq.com/openai/1fcff8ac-eb85-47f9-9206-62937dcb1f3b) | ML 시스템 성능·인프라 | Scaling / Inference | 명시 없음 | San Francisco | B |
| 41 | [Tech Lead, Deployment & Operations — Custom Infrastructure](https://jobs.ashbyhq.com/openai/7b05d54f-c4ef-4677-bb05-f69288f585d8) | ML 시스템 성능·인프라 | Scaling / Hardware | 8+ years of engineering experience in hardware systems, infrastructure, data center deployment, production operations, systems engineering, silicon bring-up,... | San Francisco (Hybrid) | B |
| 42 | [Training Performance Engineer](https://jobs.ashbyhq.com/openai/6eb386ac-9056-4795-aa79-a27e105faf5c) | ML 시스템 성능·인프라 | Scaling / Runtime | 명시 없음 | San Francisco (Hybrid) | B |
| 43 | [Electrical Engineer, PCBA Test Infrastructure, Robotics](https://jobs.ashbyhq.com/openai/83939922-2a95-4cc0-b8ff-e1b15ed5254b) | 실리콘/시스템 검증·테스트 | Robotics / Robotics | 명시 없음 | San Francisco (OnSite) | B |
| 44 | [Hardware Engineer, Test](https://jobs.ashbyhq.com/openai/d33eec12-e0c3-48a0-bb54-35d1e7aa9ee1) | 실리콘/시스템 검증·테스트 | Scaling / Scaling | Have at least 10 years of industry experience, including experience testing or supporting hardware design teams for datacenter applications | San Francisco (Hybrid) | B |
| 45 | [Hardware Operations Engineer](https://jobs.ashbyhq.com/openai/b9a4a809-a965-4dbe-aeef-6ce1593903dd) | 실리콘/시스템 검증·테스트 | Scaling / Compute | 8+ years of experience supporting large-scale datacenter hardware infrastructure, with experience in a senior technician, sustaining engineering, or hardware... | San Francisco; Seattle; US - Remote (Hybrid) | B |
| 46 | [Manufacturing Test Engineer](https://jobs.ashbyhq.com/openai/94172ebc-2219-40b4-ae04-c10be0fd2158) | 실리콘/시스템 검증·테스트 | Scaling / Hardware | 5+ years of experience in manufacturing test engineering, product test, NPI test development, or related hardware test roles | Singapore (Hybrid) | B |
| 47 | [Software Engineer, Hardware Health](https://jobs.ashbyhq.com/openai/d7efc55b-2fde-4d3f-ae34-2e467f02a57c) | 실리콘/시스템 검증·테스트 | Scaling / Frontiers Clusters | 7+ years of industry experience in software or infrastructure engineering | San Francisco | B |
| 48 | [Software Engineer, Manufacturing Infrastructure](https://jobs.ashbyhq.com/openai/3b08148d-085e-4835-9934-1b7f60e0fdce) | 실리콘/시스템 검증·테스트 | Scaling / Hardware | 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in system software, platform software, hardware diagnosti... | San Francisco (Hybrid) | B |
| 49 | [Software Engineer, Workload Validation](https://jobs.ashbyhq.com/openai/e9cf36bb-7663-4dd7-a3a4-f18628bb4703) | 실리콘/시스템 검증·테스트 | Scaling / Workload | 명시 없음 | San Francisco (Hybrid) | B |
| 50 | [Systems Test Engineer, End-to-End Validation \| Consumer Devices](https://jobs.ashbyhq.com/openai/393b88d7-1fbc-466a-9108-a7c1bafeb8d8) | 실리콘/시스템 검증·테스트 | Consumer Devices / Software | 명시 없음 | San Francisco | B |
| 51 | [Hardware Design Engineer, AI for Chip Design](https://jobs.ashbyhq.com/openai/5d258f2f-6031-477d-b49c-aabd9e4ca443) | 칩·시스템 아키텍처 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) |  |
| 52 | [ML Silicon Performance Lead](https://jobs.ashbyhq.com/openai/67c8b37d-f856-4edf-adb7-1a5b0d07f6b3) | 칩·시스템 아키텍처 | Scaling / Hardware | 명시 없음 | San Francisco |  |
| 53 | [Performance Modeling Engineer](https://jobs.ashbyhq.com/openai/19fc3e36-3bf3-4a7c-b65f-498d89220436) | 칩·시스템 아키텍처 | Scaling / Compute | 명시 없음 | San Francisco; Seattle (Hybrid) |  |
| 54 | [Performance Modeling Lead](https://jobs.ashbyhq.com/openai/f2293c9f-d036-4198-a268-3dad738c8d19) | 칩·시스템 아키텍처 | Scaling / Compute | 명시 없음 | San Francisco; Seattle (Hybrid) |  |
| 55 | [Research Engineer, AI for Chip Design](https://jobs.ashbyhq.com/openai/bd2b8228-bb0f-42e0-94bd-c853cdd56140) | 칩·시스템 아키텍처 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) |  |
| 56 | [Software Engineer, AI for Chip Design](https://jobs.ashbyhq.com/openai/56d541d3-02b5-44d8-b40b-4df72cdd0405) | 칩·시스템 아키텍처 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) |  |
| 57 | [RTL Design Engineer – Interconnect & Network Datapath](https://jobs.ashbyhq.com/openai/6cf91ff5-a811-435c-bf93-f3d958896599) | RTL·IP 설계 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) |  |
| 58 | [RTL Design Engineer, Networking / NoC](https://jobs.ashbyhq.com/openai/ead83ff6-7a58-43dd-b7da-b85e7ddd679c) | RTL·IP 설계 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) |  |
| 59 | [Silicon Design Lead](https://jobs.ashbyhq.com/openai/5692fcec-bd48-40b4-9cd3-2c881faf176c) | RTL·IP 설계 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) |  |
| 60 | [SoC Engineer](https://jobs.ashbyhq.com/openai/e8e7fd72-bc4e-4717-8a67-81e4798372c7) | RTL·IP 설계 | Scaling / Hardware | 명시 없음 | San Francisco (Hybrid) |  |
| 61 | [Signal Integrity Engineer](https://jobs.ashbyhq.com/openai/97507b0b-1d56-4801-ab20-4f22fe221593) | DFT·PD·아날로그/PHY | Scaling / Hardware | Have at least 10 years of industry experience, including experience design hardware system and SerDes testing for data center applications | San Francisco |  |
| 62 | [Compute Electrical Engineer, Robotics](https://jobs.ashbyhq.com/openai/eb112d35-cd7e-45a4-8633-5d7ade298a39) | 보드·서버 HW·SI/PI | Robotics / Robotics | Have 5+ years of experience developing compute hardware or similarly complex high-speed electronics, with demonstrated ownership of complete designs | San Francisco |  |
| 63 | [Engineering Manager, Robotics Embedded Systems](https://jobs.ashbyhq.com/openai/70cfa7de-bf97-41e3-9784-8e123439a1d8) | 엔지니어링 매니저 | Robotics / Robotics | 명시 없음 | San Francisco (Hybrid) |  |

관심매칭: S = 커널/드라이버/PCIe·NVMe/가상화/부트·스토리지 축과 직접 일치, A = 펌웨어·시스템SW·인터커넥트로 인접, B = 검증·런타임·성능 인프라로 진입 가능. 자동 규칙이며 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 Embedded Systems Software Engineer, Linux Kernel & BSP | Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Embedded Systems Software Engineer, Linux Kernel & BSP \| Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2025-12-16 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.ashbyhq.com/openai/20f525b7-f958-4c95-a055-f914ab3adb95 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Location: San Francisco, CA (Hybrid: 4 days onsite/week). Relocation assistance available.

##### About the Team:

We build foundational platform software that enables reliable, secure, and performant products. The team works across system layers and partners closely with adjacent engineering groups to deliver robust capabilities from concept through launch.

##### About the Role:

We’re seeking an Embedded Systems Software Engineer to design, implement, and debug core platform components and the pipelines that build and update system images. You’ll work across operating system layers, focusing on performance, security, and deep system debugging to ship production‑grade systems.

##### In this role, you will:

- Design, implement, and debug system‑level components and services across kernel and user space.
- Configure and maintain OS platform services (init, services, networking, security policies) and related tooling.
- Build and operate image and update pipelines, ensuring reliability, reproducibility, and rollback safety.
- Instrument and analyze performance using profiling and tracing; optimize CPU, memory, I/O, and power usage.
- Own platform observability and reliability: logging, crash capture, watchdogs, and diagnostics.
- Collaborate with cross‑functional teams to define interfaces and deliver end‑to‑end features.
- Establish strong engineering practices: code review, CI, reproducible builds, and release management.
- Partner with external suppliers to support builds and deployments.

##### You might thrive in this role if you:

- Have shipped production systems software on modern operating systems.
- Are proficient in C/C++ and a scripting language, and comfortable with OS internals (concurrency, memory management, filesystems, networking, power management).
- Bring strong systems debugging skills using debuggers, tracers, profilers, and logs across kernel/user‑space boundaries.
- Understand configuration of platform services and interfaces, and can translate requirements into stable, well‑documented APIs.
- Are fluent in user‑space foundations (service management, IPC, networking, packaging, automation).
- Have experience building platform images and designing update mechanisms for reliability and security.

##### Preferred Qualifications:

- Exposure to platform security (secure boot, sandboxing, mandatory access controls, attestation).
- Experience with graphics/media, hardware acceleration, or high‑throughput data paths.
- Familiarity with connectivity stacks and network configuration.
- Observability and diagnostics in distributed or resource‑constrained environments.
- Work on open‑source platforms or contributions to systems projects.

### 3.2 Host Systems Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Host Systems Software Engineer |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-06-03 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.ashbyhq.com/openai/87e5f8c3-3337-480a-9db2-e4cef5db909b |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We’re looking for an experienced systems software engineer to help define and build the host software stack for our custom next-generation AI systems. You will work close to the hardware on performance-critical software, including Linux kernel drivers, high-throughput I/O paths, and system-scale networking and RDMA.

This role spans architecture, implementation, platform bring-up, debugging, and performance optimization. You will work across hardware and software boundaries to make new systems usable end to end, from low-level device interfaces through userspace tooling and production validation.

##### In this role you will:

- Design, implement, and debug host-side systems software for AI infrastructure, including Linux kernel drivers and supporting userspace components.
- Build and optimize software paths for high-throughput, low-latency communication, including RDMA and related networking functionality.
- Develop software around PCIe, DMA, NICs, accelerators, memory movement, and device interaction.
- Bring up new hardware platforms and diagnose complex issues across kernel, firmware, networking, and hardware boundaries.
- Build tooling for integration, testing, diagnostics, observability, qualification, and performance characterization.
- Collaborate with hardware, networking, and platform teams to define interfaces and integrate new capabilities.
- Work with external vendors where needed to integrate technologies and drive issues to resolution.
- Contribute across the systems software stack as the platform and team evolve.
- Help shape the technical direction and engineering practices for a growing systems software stack.

##### You might thrive in this role if you have:

- Experience building low-level or performance-critical systems software.
- Strong programming skills in C or C++, with proficiency using Python and Linux tooling for automation and debugging.
- Strong Linux systems fundamentals and the ability to debug across hardware and software boundaries.
- Hands-on experience in at least one relevant area, such as Linux kernel drivers, kernel networking, RDMA, PCIe, DMA, NIC software, accelerator software, or high-performance I/O.
- Experience owning complex software projects from design through implementation, bring-up, and validation.
- Ability to thrive in ambiguity, work across subsystem boundaries, and build systems from scratch.
- Strong cross-functional communication skills.

##### Preferred Qualifications

- Experience developing Linux kernel drivers or other OS-level performance-critical components.
- Familiarity with RDMA or RoCE, ibverbs, kernel networking, or congestion-control concepts such as ECN and DCQCN.
- Experience with PCIe, DMA, peer-to-peer communication, SR-IOV, IOMMU, dma-buf, or related accelerator and I/O subsystems.
- Experience bringing up accelerators, NICs, SoCs, or custom hardware platforms.
- Experience profiling and optimizing high-throughput, low-latency systems.
- Familiarity with Rust or experience using Rust for systems programming.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.3 Operating Systems Engineer | Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Operating Systems Engineer \| Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-19 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.ashbyhq.com/openai/efed424b-e025-400f-8ac3-73e962b85751 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Consumer Devices team at OpenAI builds end-to-end hardware and software systems that bring AI into the physical world. We work at the intersection of custom silicon, embedded systems, operating systems, and cloud services to deliver reliable, production-ready devices at scale.

##### About the role

We are looking for an Operating Systems Engineer to build and harden the OS foundations for OpenAI products. We are especially interested in experienced, passionate, and innovative operating systems developers who thrive on building foundational platform software and solving hard problems in security, privacy, performance, power, and reliability. You will work across the OS kernel, core OS services, security and privacy primitives, performance and power, and the frameworks that connect applications and UI to the system. This role emphasizes deep debugging and systems ownership from development through production.

You will collaborate closely with embedded, firmware, hardware, application, and product engineering teams. Experience with hardware bring-up is a plus, but not required.

##### What you will do

- Work on end-to-end OS capabilities spanning the OS kernel, userspace services, application frameworks, UI toolkits, and application-facing APIs.
- Develop, integrate, and maintain OS components, both kernel-bound and in userspace, including scheduling, memory management, filesystems, drivers, IPC/RPC mechanisms, and security-relevant subsystems.
- Build and maintain core OS services and daemons (init, service management, device discovery, networking primitives, time, logging, update hooks, crash handling, and so on).
- Design and implement security and privacy mechanisms:

  - Secure boot and measured boot integration points (where applicable).
  - Mandatory access control and sandboxing.
  - Secrets management, secure storage, key handling, and least-privilege service design.
  - Privacy-preserving telemetry, data minimization, and user-consent oriented system behaviors.
- Establish a performance and power discipline:

  - Instrumentation, profiling, and regression detection for boot time, latency, throughput, and memory.
  - Power measurement workflows, battery and thermal aware tuning, and energy regression prevention.
- Build first-class debugging and observability for the OS:

  - Tracing and profiling using tools such as ftrace, perf, eBPF, BPFtrace, LTTng, systemtap, flamegraphs.

    - Crash triage and root cause analysis across kernel and userspace, including postmortem tooling and symbolication.
- Provide stable, well-documented platform interfaces for application frameworks and UI frameworks:

  - Windowing/compositing primitives (e.g., Wayland), input pipelines, graphics stack integration (e.g., DRM/KMS), and UI performance.
  - System APIs for permissions, notifications, background execution, storage, device access, and lifecycle management.
- Contribute to reliability and release readiness:

  - Production hardening, incident response participation, and cross-team debugging.
  - Test strategy across unit, integration, and hardware-in-the-loop environments; improve coverage and reduce flakiness.

##### Required qualifications

- Strong experience with systems programming (such as with Linux, BSD, etc), including meaningful work in the kernel (drivers, core subsystems, or platform enablement) and operating systems.
- Professional proficiency in **C, C++** for low-level systems development.
- Experience building or maintaining **core OS services** and platform software (system services, daemons, init/service management, device management, logging/telemetry pipelines).
- Track record of debugging complex issues across kernel/userspace boundaries using tracing, profiling, and structured root cause analysis.
- Familiarity with security fundamentals in OS design: isolation boundaries, privilege separation, secure IPC, attack surface reduction, and vulnerability mitigation practices.

##### Strongly preferred

- Production experience with **Rust** in systems contexts (kernel-adjacent tooling, userspace services, security-sensitive components, or performance-critical libraries).
- Experience with OS security hardening: SELinux/AppArmor policy, sandboxing, seccomp, namespaces/cgroups, secure boot chains, exploit mitigations.
- Experience setting up and operationalizing observability: eBPF-based tooling, perf pipelines, automated regression detection.
- Performance and power optimization experience, including measurement methodology (power rails, battery instrumentation, thermal constraints) and closed-loop tuning.
- Experience supporting application or UI frameworks at the OS boundary (Wayland/compositors, graphics pipeline performance, input latency, lifecycle/permission models).

##### Nice to have

- Hardware bring-up exposure (bootloader/early boot debugging, device tree/ACPI, board revisions, peripheral enablement), even if not your primary background.
- Experience with OTA/update systems, partitioning strategies, rollback/health checks, and update security (signing, provenance).
- Experience contributing to upstream open source projects (Linux kernel, system components) and managing long-lived downstream patches responsibly.

##### What success looks like

- The OS is secure by default, privacy-preserving, and designed for least privilege.
- Performance and power characteristics are measurable, repeatable, and continuously improved with low regression rates.
- Debugging is fast: tracing, logs, crash artifacts, and metrics make issues diagnosable in development and in the field.
- Application and UI teams have stable, well-documented system interfaces that enable high-quality product experiences.

##### Working style

- You take ownership across boundaries: kernel, services, tooling, and the interfaces that applications rely on.
- You are comfortable making careful tradeoffs between security, privacy, performance, power, and developer velocity.
- You communicate clearly with partner teams and can translate low-level findings into actionable changes.

### 3.4 Operating Systems Engineer, Linux Kernel | Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Operating Systems Engineer, Linux Kernel \| Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-19 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.ashbyhq.com/openai/f0529a1d-fb6a-4229-a590-8caff1785bb3 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI Consumer Devices is building the next generation of products that bring powerful AI into people’s everyday lives. Guided by OpenAI’s mission to ensure AGI benefits all of humanity, our team combines world-class researchers, engineers, designers, and operators who care deeply about creating useful, intuitive, and responsible technology. You’ll have the opportunity to work alongside exceptional people on ambitious, zero-to-one challenges at the intersection of hardware, software, and AI. This is a chance to help define an entirely new category of products—and shape how people experience AI in the future.

Our team works across custom silicon, embedded systems, operating systems, and cloud services to build reliable consumer devices and the platforms behind them. We connect kernel development with the broader software stack to deliver complete product capabilities.

##### About the Role

As an Operating Systems Engineer focused on the Linux kernel, you will design, develop, and maintain the kernel capabilities that underpin OpenAI’s consumer devices. You’ll bring deep expertise in one or more Linux kernel subsystems and carry solutions through the higher-level software stack.

Your ownership will extend into the userspace services, libraries, tools, and interfaces needed to deliver complete product features. You’ll shape the boundaries between kernel and userspace, make design decisions across the stack, and see your work through development, integration, and production.

##### In this role, you will:

- ## Build kernel capabilities:

  Design, implement, and maintain Linux kernel subsystem changes that support device capabilities and product requirements.
- ## Own features across the stack:

  Choose appropriate kernel and userspace boundaries, and build the interfaces and supporting components needed to deliver reliable features in shipped products.
- ## Debug complex system behavior:

  Use tracing, profiling, instrumentation, and diagnostic tools to resolve correctness, concurrency, performance, power, and reliability issues in development and production.
- ## Measure and validate improvements:

  Develop tests and representative workloads to demonstrate repeatable performance, power, and reliability gains and detect regressions across kernel and userspace.
- ## Partner across disciplines:

  Work with hardware, firmware, platform, and application engineers to turn system requirements into understandable, maintainable solutions.
- ## Contribute sustainable kernel changes:

  Prepare reviewable patches, incorporate feedback, and contribute fixes and improvements upstream where appropriate. Maintain product-specific changes responsibly as the kernel evolves.

##### Minimum Qualifications

- Substantial hands-on experience designing, developing, and debugging one or more Linux kernel subsystems, such as memory management, storage, networking, high-speed peripherals, power management, scheduling, or virtualization.
- Proficiency in C for kernel and low-level systems development.
- Strong understanding of kernel concurrency, synchronization, memory ownership, and resource lifetimes.
- Experience delivering systems capabilities across kernel and userspace, including designing interfaces and diagnosing problems that cross that boundary.
- Understanding of Linux kernel development principles and practices: maintainable designs, appropriate abstractions, reviewable patches, compatibility awareness, and careful validation to prevent regressions.

##### You might thrive in this role if you:

- Are proficient in Rust for systems programming, with experience developing Linux kernel code in Rust alongside C.
- Participate in the Linux community through patches, code review, testing, bug reports, technical discussions, or collaboration with subsystem maintainers.

- Take ownership of complete solutions and follow problems across system boundaries.
- Make careful tradeoffs among functionality, security, performance, power, and maintainability, and explain your decisions with evidence.
- Work constructively through technical review and communicate clearly with teammates across disciplines.

### 3.5 Software Engineer, Research Sandboxing

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Research Sandboxing |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco; New York City; London, UK |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2025-05-30 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.ashbyhq.com/openai/c1316397-25bb-4add-9e9d-0e3ea8ba929a |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

AI models need more than training compute: they need environments where they can run code, use tools, interact with software, and learn from the results. Our team builds the sandboxed compute platform that makes this possible across OpenAI’s research.

We work closely with researchers to build and scale the execution environments behind reinforcement learning, evaluations, and synthetic data generation. These environments range from a single code execution sandbox to complex sessions spanning multiple VMs across different hardware platforms. Their performance, reliability, and isolation directly affect the experiments researchers can run and the capabilities models can learn.

Our focus is research environments and the core compute platform. We also develop the underlying sandboxing technology that OpenAI’s Applied teams use to power products such as ChatGPT and Codex; those teams own the product environments and integrations built on that foundation.

The work brings together distributed systems, operating systems, virtualization, storage, networking, and security. We need to start and manage vast numbers of sandboxes efficiently across heterogeneous compute fleets, move data without making it the bottleneck, and maintain strong isolation as models become increasingly capable of testing the boundaries of their environments.

##### About the Role

On this team, you’ll build the systems that make frontier research faster, more reliable, and more secure. You’ll work across the stack, from runtime behavior and resource isolation on a single machine to scheduling and orchestration across large fleets.

You’ll partner directly with researchers to understand emerging workloads, turn experimental requirements into reusable platform capabilities, and take those capabilities from initial implementation through operation at scale. Some projects will unlock entirely new kinds of experiments; others will improve the throughput, efficiency, or reliability of workloads already central to model development.

We’re looking for engineers with strong systems fundamentals, a track record of solving difficult infrastructure problems, and the curiosity to understand how their work affects research. Prior experience with machine learning infrastructure is valuable, but not required.

This role is based in San Francisco, CA, New York City, NY, or London, UK. We use a hybrid work model of three days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- Build and scale the orchestration systems behind our sandboxed compute platform, including scheduling, resource allocation, quotas, and load management for rapidly changing research workloads.
- Improve container and virtual machine runtimes, reducing startup latency and overhead while strengthening isolation across operating systems and hardware platforms.
- Develop snapshotting, caching, and data access capabilities that let large numbers of sandboxes efficiently reuse environments, dependencies, and datasets.
- Build secure ways for sandboxes to access tools, data, and services, and work with security partners to test and strengthen containment across runtime and network boundaries.
- Work directly with researchers to bring up new workloads, diagnose performance bottlenecks, and build capabilities for training, evaluation, and synthetic data generation.
- Own the reliability of the systems you build, including observability, realistic testing, safe rollouts, incident response, and improvements informed by researchers’ experience.
- Collaborate with Fleet, Storage, Networking, Security, and Applied engineering teams on the infrastructure and shared components that support the platform.

##### You might thrive in this role if you:

- Have built and operated complex distributed systems or infrastructure where performance, reliability, and correctness matter.
- Have experience building infrastructure for machine learning research and working closely with researchers to translate evolving experimental needs into reliable, scalable systems.
- Bring depth in one or more of distributed scheduling, container runtimes, virtualization, Linux systems, storage, networking, or infrastructure security.
- Enjoy debugging across abstraction boundaries and using measurements to understand bottlenecks in CPU, memory, storage, and network behavior.
- Can move quickly on ambiguous problems while making thoughtful tradeoffs between capability, efficiency, security, and operational simplicity.
- Take responsibility for systems beyond the initial implementation, and turn operational lessons into lasting engineering improvements.
- Communicate clearly and enjoy working closely with researchers and engineers whose needs evolve as they discover what is possible.

### 3.6 ASIC Firmware Engineer, Modeling

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | ASIC Firmware Engineer, Modeling |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco |
| 경력 요건 | 5+ years of experience working in embedded SW space |
| 고용형태 | FullTime |
| 게시일 | 2026-02-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/e4ef18a1-f2f7-4920-a53c-aeadd184d124 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We are looking for an embedded engineer to help build firmware and associated modeling software for OpenAI’s in house AI accelerator. This role involves designing and developing drivers and functional models for a large array of HW components, writing high throughput and low latency firmware code, investigating bring-up and production issues.

##### Responsibilities

- Design and implement drivers for hardware peripherals, including those related to AI chips.
- Design and implement functional software models to simulate SoC uncore logic and enable FW testing against the model
- Design and implement low-latency and high throughput embedded SW to manage HW resources.
- Work with adjacent software and hardware teams to implement requirements, debug issues and shape future generations of the hardware.
- Collaborate with vendors to integrate their technologies within our systems.
- Bring up and debug firmware/driver on new platforms.
- Come up with processes and debug issues raised in the field.
- Set up monitoring, integration testing and diagnostics tools.

##### Qualifications

- 5+ years of experience working in embedded SW space.
- Ability to thrive in ambiguity and learn new technologies.
- Strong programming skills in C/C++ and/or Rust.
- Experience developing high throughput, low latency and multi-threaded code.
- Experience working with real time operating systems (RTOS).
- Experience developing hardware drivers and working with hardware
- Experience with HW/SW co-design
- Knowledge of common embedded protocols, e.g. UART, I2C, SPI, etc.
- Knowledge of microprocessor and common ARM architectures (e.g. AMBA) is a plus.
- Knowledge of PCIe, ethernet and other high BW communication protocols is a plus.
- Experience with GPUs or other compute hardware is a plus.
- Experience deploying large compute clusters is a plus.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.7 Firmware Engineer, RTOS, Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Firmware Engineer, RTOS, Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | Have deep experience shipping embedded systems (around 10+ years) |
| 고용형태 | FullTime |
| 게시일 | 2025-12-16 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/2710d0c7-8f1c-4e1a-bf7a-4000fc5a8d68 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The **Software Engineering** **Firmware** team builds reliable, high-performance systems on custom hardware. We work closely with hardware engineers to design, optimize, and ship software that bridges cutting-edge devices and real-world constraints like memory, power, and latency. Our work spans early prototyping through product launch, ensuring that our embedded platforms are robust, efficient, and production-ready.

##### About the Role

As a **Firmware Engineer**, you will design, implement, and debug software for embedded devices. You’ll own low-level bring-up, write production C/C++ code, and partner closely with hardware teams to deliver reliable, high-performance systems.

We’re looking for engineers with deep embedded expertise, strong debugging skills, and a passion for building systems that perform under real-world conditions.

This role is based in **San Francisco, CA**. We use a **hybrid work model** of four days in the office per week and offer **relocation assistance** to new employees.

##### In this role, you will:

- Design, implement, and debug software for embedded devices.
- Contribute to defining software requirements, interfaces, and test plans.
- Bring up and debug new boards.
- Analyze performance, memory, and power profiles and implement optimizations.
- Investigate field issues, perform root-cause analysis, and deliver robust fixes.
- Foster good software engineering practices.

##### You might thrive in this role if you:

- Have deep experience shipping embedded systems (around 10+ years).
- Are proficient in C and C++.
- Are familiar with embedded toolchains, operating systems, and debugging tools.
- Have experience with both rapid prototyping and scalable product development.
- (Nice to have) Have experience with Zephyr RTOS.
- (Nice to have) Have worked with networking/wireless stacks (BLE, Wi-Fi).
- (Nice to have) Have experience with Linux kernel development.

### 3.8 Firmware Engineer, Robotics

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Firmware Engineer, Robotics |
| 팀/조직 | Robotics / Robotics |
| 근무지 | San Francisco (OnSite) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-12 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/3f99bfef-5b1a-48ea-aed0-2dbd57b12722 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

We are building general-purpose robotics. In the short term, we are focused on robots to support skilled workers to build our future infrastructure. In the long term, we imagine everyone having a personal robot doing anything they need. Progress is rapid, and based on a foundation of co-design between robotics hardware and ML research.

##### About the Role

As a Firmware Engineer, you will define and drive the architecture of embedded systems for next-generation hardware products. You will own foundational firmware decisions across real-time execution, device bring-up, hardware interfaces, fault handling, safety mechanisms, and production readiness.

We’re looking for someone with deep experience building safety-critical or high-consequence systems, where failures can have meaningful consequences. You should be comfortable reasoning about risk, designing for diagnosability and graceful degradation, and creating engineering practices that raise the reliability bar for the entire team.

You should also be unusually good at moving fast. Sometimes the right answer is a carefully reviewed architecture that will endure for years; sometimes it is getting a rough-but-useful prototype working by the end of the afternoon so the team can learn something concrete tomorrow. We value engineers who know the difference, make that call well, and can operate credibly in both modes.

You will be both a technical leader and a hands-on builder: setting direction, reviewing critical designs, unblocking the hardest problems, and writing production firmware when it matters most.

Our embedded stack uses a lot of Rust. Extensive experience in the language is a big help!

##### In this role, you will:

- Rapidly bring up new hardware and set execution pace for the team.
- Lead firmware architecture for embedded systems spanning boot, RTOS/runtime behavior, peripheral control, power management, communications, and field diagnostics.
- Define engineering standards for reliability, fault tolerance, observability, and maintainability across the firmware stack.
- Design and review safety-critical mechanisms, including fault detection, recovery paths, watchdog strategies, redundancy where appropriate, and safe-state behavior.
- Build quick, scrappy prototypes when speed of learning matters, then harden the right ideas into production-quality systems.
- Partner closely with engineers in hardware, software, and AI research from early prototype through production.
- Build rigorous bring-up, validation, and release processes for embedded platforms.
- Establish testing strategies across unit, hardware-in-the-loop, integration, stress, and failure-injection testing.
- Drive root-cause analysis for subtle hardware, firmware, and system interactions.
- Make clear tradeoffs across performance, memory, power, schedule, and safety.
- Mentor firmware engineers and help shape a culture of urgency, technical rigor, practical judgment, and high-quality execution.

##### You might thrive in this role if you:

- Have extensive experience developing firmware in an iterative environment.
- Get a thrill from bringing up new hardware and taking end-to-end ownership over ensuring it works.
- Have led architecture and delivery for complex embedded products that shipped to real users or operated in demanding production environments.
- Are deeply fluent in low-level languages (we use Rust!) and comfortable working close to hardware under real-time constraints.
- Understand embedded systems from first principles, including interrupts, scheduling, memory layout, buses, DMA, timing behavior, and failure modes.
- Have strong instincts for defensive design, fault containment, validation depth, and post-deployment diagnosability.
- Know when to build the durable system and when to produce the fastest credible artifact that unlocks the next decision.
- Communicate clearly across disciplines and can turn ambiguity into sound technical direction.
- Care about building systems that are not only fast and capable, but also trustworthy.
- Make heavy use of Codex, Claude Code, or similar AI-assisted coding systems to accelerate implementation, prototyping, debugging, and iteration.

##### Nice to have:

- Experience with Rust in embedded environments.
- Experience with Embassy or other async embedded Rust frameworks.
- Familiarity with mixed-language firmware architectures, including introducing Rust incrementally into existing C/C++ systems.
- Experience with ARM Cortex-M or Cortex-R platforms, RTOSes, and low-power embedded designs.
- Experience building firmware for sensor-rich, latency-sensitive, or tightly integrated electromechanical products.

### 3.9 Systems Software Engineer, BMC & Management Plane

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Systems Software Engineer, BMC & Management Plane |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in low-level system software, embedded software, firmware... |
| 고용형태 | FullTime |
| 게시일 | 2026-05-07 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/21229750-8bd1-4134-a20e-2a8922b88806 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We're seeking a Systems Software Engineer to join our First-Party Hardware team, with a focus on BMC software and embedded Linux services for server and accelerator manageability. You will personally design, build, integrate, and validate software that monitors hardware health, exposes inventory and telemetry, controls power, and manages firmware updates and recovery across OpenAI’s first-party AI hardware systems.

You will work across BMC, Linux, firmware interfaces, automation infrastructure, boot and recovery, hardware diagnostics, telemetry, host and platform drivers, network software interfaces, and manufacturing and fleet readiness. A major part of this role is owning the acceptance path for partner-delivered system software: defining requirements, reviewing code and artifacts, reproducing builds, building tests, pushing fixes, and producing the evidence needed for launch decisions.

This role is hands-on and high-ownership. You will write and review low-level software, debug issues across hardware and software boundaries, build infrastructure and automation to test and manage devices in the lab, guide partner deliverables, build validation evidence, and help carry platforms from bring-up through production deployment.

##### Location:

San Francisco, CA (Hybrid: 3 days/week onsite)

Relocation assistance available.

##### In this role, you will:

- Design, develop, and maintain low-level firmware and system software for first-party AI hardware manageability, with an emphasis on BMC software and embedded Linux services, including Redfish services, gNMI telemetry, firmware update and recovery flows, BIOS/UEFI interactions, platform drivers, and hardware diagnostics.
- Build system health monitoring, telemetry, remote diagnostics, and recovery paths that make hardware failures diagnosable in the lab, at manufacturing partners, and in production data centers.
- Own integration and acceptance of partner and vendor software releases, including requirements, code and artifact review, reproducible builds, CI, regression monitoring, version tracking, acceptance criteria, and launch-readiness evidence.
- Build and maintain automation and CI infrastructure for testing and managing systems in our lab.
- Define and debug hardware management protocols across accelerators, host systems, management controllers, firmware, and platform services, including interfaces such as I2C, SMBus, PMBus, PCIe, Ethernet, GPIO, UART, and JTAG.
- Develop validation and test automation for board bring-up, rack bring-up, qualification, manufacturing readiness, deployment readiness, and long-term reliability.
- Convert engineering releases into manufacturing-ready software recipes: images, versions, logs, limits, remediation mapping, provisioning hooks, secure artifact handling, and traceable data export.
- Debug complex production issues spanning hardware signals, BMC firmware, BIOS/UEFI, kernel drivers, platform services, network topology, PCIe behavior, power, thermals, boot, provisioning, and manufacturing test.
- Partner with hardware, firmware, security, networking, infrastructure, manufacturing, operations, and external engineering teams to define software contracts, unblock bring-up, and drive issues to closure.
- Produce durable architecture notes, runbooks, validation records, and decision documents that help OpenAI and partner teams reproduce, operate, and improve the platform.

##### You might thrive in this role if you have:

- Strong programming skills in C, C++, Rust or similar systems languages, with experience building reliable software for real hardware.
- Hands-on embedded Linux development experience, including personally implementing and debugging user-space services or daemons that interact with hardware and firmware. Relevant supporting experience includes Redfish, BMCWeb, IPMI, BIOS/UEFI, bootloaders, firmware update systems, kernel drivers, RTOS, or fleet management software.
- Experience developing BMC or OpenBMC or comparable hardware-management software for servers, accelerators, storage, or networking platforms is preferred. Prior BMC experience is not required for candidates with strong programming skills and hands-on embedded Linux development experience. Production data-center manageability experience is strongly preferred.
- 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in low-level system software, embedded software, firmware, BMC software, platform software, device drivers, or hardware diagnostics.
- Strong knowledge of hardware/software interfaces such as I2C, SMBus, PMBus, SPI, PCIe, Ethernet, USB, UART, GPIO, JTAG, power controllers, board-level debug tools, or protocol analyzers.
- Demonstrated ability to debug live hardware using logs, packet captures, firmware traces, bus captures, lab hosts, BMC journals, Linux tooling, and carefully controlled experiments.
- Experience with hardware bring-up, manufacturing or qualification testing, system diagnostics, release validation, or deployment of high-performance compute, accelerator, server, networking, storage, or embedded platforms.
- Ability to reason across software, firmware, hardware, manufacturing, and operations boundaries, and to turn ambiguous problems into clear requirements, designs, tests, and decisions.
- Proven track record working with external vendors, manufacturing partners, or partner engineering teams to define deliverables, review technical work, and drive issues to closure.
- Familiarity with platform security topics such as secure boot, firmware signing, device provisioning, attestation, certificate handling, trusted update flows, or access-control design is a plus.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.10 Security Engineer, Host Assurance

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Security Engineer, Host Assurance |
| 팀/조직 | Security / Security |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-12-10 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/c7ac8c42-5718-492b-9e6e-bb6a05ee917a |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Security is foundational to OpenAI’s mission to ensure that artificial general intelligence benefits all of humanity.

The Security organization protects OpenAI’s technology, people, and products by building and operating deeply technical systems that must work reliably at massive scale. Our work underpins OpenAI’s commitments around safety, privacy, and security across research, products, and emerging platforms.

The Host Assurance team exists to make bare metal a dependable, scalable foundation for OpenAI: secure by default, verifiable in practice, and resilient across providers and operating models. We operate at the trust boundary between physical hardware and cloud-scale orchestration, ensuring that hosts are eligible to safely run workloads with predictable security properties and audibility.

**About the Role**

OpenAI is seeking a **Security Engineer, Host Assurance** to help build the trust foundations for bare-metal platforms across OpenAI’s global infrastructure. This is a deeply hands-on engineering role for a builder who can design, implement, and operate the core security infrastructure that establishes trust in hardware platforms before they are eligible to run workloads.

Success in this role requires strong technical judgment, the ability to work comfortably at low levels of the stack, and a practical mindset for building systems that are secure, reliable, and usable in fast-moving production environments. The systems you build will sit on the critical path of OpenAI’s frontier infrastructure investments and will directly shape how large amounts of compute are brought online - securely, responsibly, and at global scale - underpinning long-lived commitments around privacy, security, and reliability.

You will partner closely with infrastructure, research, and confidential computing initiatives—including novel hardware platforms and emerging deployment models– to make the secure path the easiest path. This role is well suited for engineers who enjoy working across trust services, operating systems, hardware and firmware validation, and infrastructure security, and who are excited by ambiguous, high-impact problems at the boundary of hardware and large-scale systems.

##### In this role, you will:

- Design, build, and operate components of the Host Assurance platform that establish trust in bare-metal hosts before they are eligible for production use.
- Help ensure hosts are verifiably trustworthy from delivery and installation through secure bootstrap and readiness to join orchestration systems.
- Build and improve systems such as machine identity, certificate issuance and enrollment, HSM-backed or key-management-backed trust services, host attestation, measurement, and baseline verification tooling.
- Validate delivered hardware and firmware against vendor claims and continuously detect and manage drift over time.
- Eliminate insecure bootstrap patterns while preserving deployment throughput and operational reliability. Partner with provisioning, fleet, and orchestration teams to deliver paved paths where the secure approach is the easiest approach.
- Contribute code, reviews, operational improvements, and design guidance for foundational trust services that must be dependable at scale.
- Help define observable, testable security properties for host platforms and improve the telemetry and validation needed to enforce them in practice.
- Participate in incident response, debugging, and post-incident improvements for security-critical infrastructure.
- Work across different deployment models and provider boundaries while maintaining a consistent bar for host trust outcomes.

##### You might thrive in this role if you:

- Have strong software engineering experience building and operating reliable production systems at scale.
- Have deep expertise in at least one relevant domain such as PKI, HSMs, machine identity, applied cryptography, secure boot, firmware or hardware security, host attestation, or low-level platform security.
- Are comfortable working across systems boundaries, from services and APIs down to host, boot, firmware, or hardware-adjacent trust mechanisms.
- Can write production quality code and reason clearly about failure modes, operational safety, and long-term maintainability.
- Have experience replacing fragile or manual security mechanisms with durable, paved-path infrastructure.
- Balance rigor with pragmatism, and care about making strong security controls deployable in real-world environments.
- Are self-directed, low ego, and willing to work across disciplines to solve the most important problems.
- Enjoy building in ambiguous spaces where the architecture is still emerging, stakes are at all time high, and the future is being built.

##### Workplace & Location

- This role is preferably based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

### 3.11 Software Engineer, Compute - Storage

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Compute - Storage |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco; Seattle; London, UK (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2024-12-10 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://jobs.ashbyhq.com/openai/7649205e-20dc-4bb4-9358-69474a851132 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Storage Infrastructure team builds and operates the storage foundation behind OpenAI’s most demanding workloads. We work directly with research to design storage systems for rapidly evolving experiments, while also powering production at scale. We own the platform end to end: backend systems, user-facing services and APIs, and the control planes that manage how data is placed, moved, and retained over time.

Our stack spans cloud and in-house object stores across very different workload profiles, from GPU-attached systems to dedicated storage hardware. We also build the federation layer that unifies these backends behind a simple interface and routes each workload to the right storage solution.

##### About the Role

You will help build the storage platform that powers OpenAI’s research and production systems. This is a hands-on infrastructure role for engineers who want to work on deeply technical systems at scale and own them in production.

You’ll work across object storage, cross-region data movement, lifecycle management, and the federation layer that provides a unified interface across multiple backends. Much of our stack runs on Kubernetes, and we primarily build services in Rust.

In this role, you will:

- Build and operate storage services that underpin OpenAI’s research infrastructure
- Develop object storage systems across cloud and in-house environments
- Build systems for cross-region data movement, replication, and recovery
- Design lifecycle management capabilities that keep data durable, available, and cost-effective
- Evolve the federation layer that unifies multiple backend systems behind a simple interface
- Improve performance, reliability, and operational excellence across the platform
- Collaborate closely with researchers and infrastructure teams to support rapidly evolving workloads

You might thrive in this role if you:

- Have experience building or operating distributed systems in production
- Have worked on storage infrastructure, object stores, distributed filesystems, or other data-intensive backend systems
- Enjoy owning infrastructure end to end, including debugging and long-term reliability improvements
- Write strong production code, ideally in Rust or another systems-oriented language
- Are comfortable working with Kubernetes-based systems
- Have experience with tools such as Terraform, Grafana, or similar infrastructure and observability tooling

### 3.12 Software Engineer, Compute Foundations Systems

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Compute Foundations Systems |
| 팀/조직 | Scaling / Supercomputing |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-07-21 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/770d5c3f-4e72-4b49-aec4-d444e8ad7a64 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Frontier Systems Foundations, part of Compute Foundations at OpenAI, builds the systems software foundation that turns new compute infrastructure into reliable, usable capacity for frontier model training.

Our mission is to make some of the world's largest GPU clusters work reliably for frontier training. We bring new platforms and clusters online, safely maintain installed fleets, and partner with hardware, infrastructure, and research teams to resolve the system-level issues that keep jobs from running.

That means building and maintaining the software closest to the machine: Linux and Ubuntu operating-system images, kernels and modules, drivers, packages and repositories, disks and boot configuration, firmware integration, provisioning, and system-level validation. We make these components reproducible, compatible, and safe to operate across heterogeneous fleets.

##### About the Role

We are looking for systems software engineers with deep Linux and host-systems experience to build, qualify, and maintain the operating-system foundation for OpenAI's frontier compute fleet. Relevant backgrounds include kernel and module development, Linux distribution or image engineering, package management, firmware and driver integration, disks and boot, and bare-metal provisioning.

You'll work closely with hardware engineers, vendors, and infrastructure teams to bring up new platforms, integrate system components, and debug failures across firmware, disks, boot, operating systems, kernels, drivers, and workload interactions. Your work will directly influence how quickly new capacity becomes usable and how reliably large GPU fleets operate.

You should be comfortable writing and maintaining production-quality systems software and automation, but we do not expect expertise across every layer. This is an opportunity to go deep on challenging systems problems while building the image, package, qualification, and recovery paths that power the next generation of frontier models.

##### In this role, you will:

- Build and maintain the Linux host software stack for large GPU clusters, including Ubuntu and OS images, kernel configuration and modules, drivers, packages, disks and storage configuration, and machine configuration.
- Design reproducible OS-image builds, package and repository workflows, and system configuration for heterogeneous bare-metal and cloud compute fleets.
- Integrate, test, and qualify kernels, modules, drivers, packages, and firmware across new and existing hardware platforms; build safe canary, rollback, and recovery paths for system changes.
- Bring up new hardware platforms and compute SKUs, working with hardware engineers and vendors to resolve firmware, driver, operating-system, and compatibility issues.
- Debug complex system failures across boot and provisioning, firmware, disks, kernels and drivers, and workload interactions; turn recurring failure modes into durable fixes, tests, and automation.
- Improve provisioning, repave, maintenance, and recovery correctness by eliminating manual host-by-host intervention and making system behavior predictable at fleet scale.
- Build focused systems tooling and diagnostics that make the host software stack easier to validate, troubleshoot, and operate across the installed fleet.

##### You might thrive in this role if you:

- Have significant experience building, integrating, or operating production Linux systems, particularly Ubuntu, Debian, or another major Linux distribution.
- Have deep experience in one or more of: Linux kernels, modules, or device drivers; Linux distribution, package, repository, or OS-image engineering; boot, provisioning, disks, or machine configuration; firmware and driver integration, qualification, or rollout.
- Can write, debug, and maintain production-quality systems software and automation using appropriate systems languages, scripting, and Linux tooling.
- Understand how to build, test, package, qualify, and safely deliver system-level changes, including compatibility testing, staged rollout, rollback, and recovery.
- Can systematically debug failures that cross hardware, firmware, boot, operating-system, kernel, and driver boundaries, and collaborate effectively with hardware and software partners.
- Enjoy investigating difficult system behavior, identifying underlying failure modes, and building pragmatic fixes that make production systems more reliable.

##### Bonus points if you:

- Have built bare-metal provisioning, machine-bootstrap, OS-reprovisioning, or system-lifecycle tooling.
- Have worked with GPU systems, AI infrastructure, HPC clusters, accelerators, or other heterogeneous and performance-sensitive compute environments.
- Have experience bringing up new server platforms or working directly with hardware and software vendors on firmware, driver, or operating-system compatibility issues.
- Have contributed to Linux, kernel subsystems or modules, distributions, package ecosystems, drivers, firmware tooling, or other open-source systems software.
- Have delivered or supported system-software changes across large production compute fleets.

### 3.13 Software Engineer, Host Assurance

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Host Assurance |
| 팀/조직 | Security / Security |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-09-05 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/0b9e565a-ae5f-40fc-8350-b59f71f76df1 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Security is foundational to OpenAI’s mission to ensure that artificial general intelligence benefits all of humanity.

The Security organization protects OpenAI’s technology, people, and products by building and operating deeply technical systems that must work reliably at massive scale. Our work underpins OpenAI’s commitments around safety, privacy, and security across research, products, and emerging platforms.

The Host Assurance team exists to make bare metal and VMs dependable & scalable foundations for OpenAI: secure by default, verifiable in practice, and resilient across providers and operating models. We operate at the trust boundary between hardware and cloud-scale orchestration, ensuring that hosts are eligible to safely run workloads with predictable security properties and auditability.

##### About the Role

OpenAI is seeking a Software Engineer, Host Assurance to build and operate the services, APIs, and host software that establish and maintain trust in our compute infrastructure. You will own production software from design and implementation through testing, rollout, observability, and operation. Your work will support capabilities such as machine identity, certificate issuance and enrollment, secure bootstrap, and host attestation across bare-metal and VM environments.

Success in this role requires strong technical judgment, the ability to reason across software and host-system boundaries and learn unfamiliar parts of the stack, and a practical mindset for building systems that are secure, reliable, and usable in fast-moving production environments. The systems you build will sit on the critical path of OpenAI’s frontier infrastructure investments and will directly shape how large amounts of compute are brought online - securely, responsibly, and at global scale - underpinning long-lived commitments around privacy, security, and reliability.

You will partner closely with infrastructure, research, and confidential computing initiatives—including novel hardware platforms and emerging deployment models– to make the secure path the easiest path. This role is well suited for engineers who enjoy working across trust services, operating systems, hardware and firmware validation, and infrastructure security, and who are excited by ambiguous, high-impact problems at the boundary of hardware and large-scale systems.

##### In this role, you will:

- Design, build, and operate components of the Host Assurance platform that establish trust in both bare-metal & VM hosts before they are eligible for production use.
- Help ensure hosts are verifiably trustworthy from delivery and installation through secure bootstrap and readiness to join orchestration systems.
- Build and improve systems such as machine identity, certificate issuance and enrollment, HSM-backed or key-management-backed trust services, host attestation, measurement, and baseline verification tooling.
- Validate delivered hardware and firmware against vendor claims and continuously detect and manage drift over time.
- Eliminate insecure bootstrap patterns while preserving deployment throughput and operational reliability. Partner with provisioning, fleet, and orchestration teams to deliver paved paths where the secure approach is the easiest approach.
- Own software components through implementation, operational readiness, launch, and ongoing operation. Define readiness criteria, validate behavior under load and failure, establish monitoring and actionable alerts, plan staged rollouts and tested recovery procedures, and maintain runbooks. Use production experience to improve reliability and reduce operational burden.
- Participate in production support via oncall rotation.
- Help define observable, testable security properties for host platforms and improve the telemetry and validation needed to enforce them in practice.
- Work across different deployment models and provider boundaries while maintaining a consistent bar for host trust outcomes.

##### You might thrive in this role if you:

- Have strong software engineering experience building and operating reliable production systems at scale.
- Bring depth in distributed systems, backend or platform engineering, operating systems, or infrastructure security. Experience with PKI, HSMs, machine identity, attestation, secure boot, or hardware security is valuable but not required.
- Can reason across services, APIs, and host software, and learn the boot, firmware, and hardware trust mechanisms relevant to your work. Apply sound judgment to trust boundaries, correctness, and safe failure behavior.
- Have experience writing production quality code and ability to reason clearly about failure modes, operational safety, and long-term maintainability.
- Have experience supporting critical production systems at scale, such as being on-call.
- Balance rigor with pragmatism, and care about making strong security controls deployable in real-world environments.
- Are self-directed, low ego, and willing to work across disciplines to solve the most important problems.
- Enjoy building in ambiguous spaces where the architecture is still emerging, stakes are at all time high, and the future is being built.

### 3.14 Software Engineer, Platform Systems

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Platform Systems |
| 팀/조직 | Scaling / Systems |
| 근무지 | London, UK; San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-01-23 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/4349f80b-3518-4e4d-b9eb-3e5e9b490cc7 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Platform Systems team at OpenAI operates at the intersection of cutting-edge AI and large-scale distributed systems. We build the engineering and research infrastructure required to train OpenAI’s flagship models on some of the world’s largest, custom-built supercomputers.

Our team develops core model training software and works deep in the stack - spanning collective communication, compute efficiency, parallelism strategies, fault tolerance, failure detection, and observability. The systems we build are foundational to OpenAI’s research velocity, enabling reliable, efficient training at frontier scale.

We collaborate closely with researchers across the organization, continuously incorporating learnings from across OpenAI into the evolution of our training platform.

##### About the Role

As a Software Engineer, Platform Systems, you will design and build distributed systems that provide visibility into large-scale training workloads and help operate them reliably at scale.

You’ll work on failure detection, tracing, and observability systems that identify slow or faulty nodes, surface performance bottlenecks, and help engineers understand and optimize massive distributed training jobs. This infrastructure is critical to operating OpenAI’s training stack and is actively evolving to support new use cases and increasingly complex workloads.

This role sits at the core of our training infrastructure, blending systems engineering, performance analysis, and large-scale debugging.

##### In This Role, You Will

- Design and build distributed failure detection, tracing, and profiling systems for large-scale AI training jobs
- Develop tooling to identify slow, faulty, or misbehaving nodes and provide actionable visibility into system behavior
- Improve observability, reliability, and performance across OpenAI’s training platform
- Debug and resolve issues in complex, high-throughput distributed systems
- Collaborate with systems, infrastructure, and research teams to evolve platform capabilities
- Extend and adapt failure detection systems or tracing systems to support new training paradigms and workloads

##### You Might Thrive in This Role If You

- Care deeply about performance, stability, and observability in distributed systems
- Enjoy finding and fixing issues in large-scale systems and automating operational workflows
- Have experience writing low-level software where system details matter
- Understand hardware, operating systems, networking, concurrency, and distributed systems
- Have a background in high-performance computing or low-level systems engineering
- Are excited to work on critical infrastructure that powers frontier AI research

### 3.15 Software Security Architect, Operating Systems | Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Security Architect, Operating Systems \| Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco; Seattle |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-19 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/c15d4e1b-adcf-4809-91d5-17ba6b789092 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI Consumer Devices is building the next generation of products that bring powerful AI into people’s everyday lives. Guided by OpenAI’s mission to ensure AGI benefits all of humanity, our team combines world-class researchers, engineers, designers, and operators who care deeply about creating useful, intuitive, and responsible technology. You’ll have the opportunity to work alongside exceptional people on ambitious, zero-to-one challenges at the intersection of hardware, software, and AI. This is a chance to help define an entirely new category of products—and shape how people experience AI in the future.

The **Operating Systems team** is critical in this mission, turning sophisticated hardware and AI capabilities into a reliable, trusted platform. Security is central to that work: we define trust boundaries, integrate hardware-backed protections, isolate sensitive context, and establish the guardrails that let AI applications and agents act safely, privately, and under user control.

##### About the Role

We’re looking for a **Software Security Architect** to define the security architecture for OpenAI’s next-generation operating system. You’ll work alongside hardware security architects and partner with operating system, silicon, firmware, privacy, and product teams to protect users, their devices, and their data.

This is a senior, hands-on role for someone who can connect operating system internals, hardware-backed security, and real-world product constraints. Your work will shape the platform’s trust model, protect sensitive information, and set the technical foundations for AI that is safe, private, and under user control.

##### In this role, you will:

- Define the operating system’s security architecture, trust boundaries, privilege model, and protections for sensitive user data.
- Partner with hardware security architects to integrate roots of trust, secure elements, trusted execution environments, and processor security capabilities into the operating system.
- Design foundational platform defenses, including secure boot, code signing, attestation, secure updates, key protection, and device recovery.
- Establish isolation and access controls across the kernel, applications, system services, and AI workloads.
- Define guardrails for how AI applications and agents access information, use sensors and tools, retain context, and act on a user’s behalf.
- Lead threat modeling and architecture reviews across the platform, translating emerging threats into practical, enforceable requirements.
- Prototype solutions, review security-critical systems code, and guide engineering teams through complex technical and product tradeoffs.

##### Minimum Qualifications:

- Deep experience designing or securing operating systems, kernels, embedded platforms, hypervisors, or other privileged systems software.
- Complex understanding of operating system internals, including memory protection, process isolation, executable loading, device drivers, and privilege boundaries.
- Experience building security architectures that span hardware, firmware, operating systems, applications, and cloud services.

##### You might thrive in this role if you:

- Bring practical expertise in secure boot, code signing, device identity, attestation, trusted execution, and hardware-backed key protection.
- Can write or review systems code in C, C++, Rust, or comparable languages, with a strong grasp of secure development and exploit mitigation.
- Build rigorous threat models, influence cross-functional engineering teams, and communicate security tradeoffs clearly.
- Care deeply about user privacy, personal agency, and building systems that earn trust through their design.

##### Helpful experience:

- Shipping security technologies for consumer operating systems, mobile platforms, or connected devices.
- Kernel hardening, memory-safety mitigations, virtualization-based security, or secure enclave integration.
- Security architecture for AI agents, sensitive-context isolation, permissioned tool use, or prompt-injection resistance.
- Device provisioning, manufacturing security, secure recovery, or lifecycle security for hardware products.

### 3.16 System Performance Engineer, Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | System Performance Engineer, Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-06-15 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/3fe77c71-1f20-45b5-8291-62f0d2104989 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI's mission is to ensure that artificial general intelligence benefits all of humanity. The Consumer Devices team is building a new generation of AI-powered products that seamlessly integrate hardware and software to create intuitive, transformative experiences. We bring together experts across embedded systems, machine learning, hardware, design, and product engineering to develop products at the intersection of AI and consumer technology.

##### About the Role

OpenAI is seeking a **System Performance Engineer** to profile, benchmark, and optimize performance across our embedded hardware products. In this role, you will work across operating systems, applications, camera and vision, graphics, and platform teams to define product KPIs, build performance tooling, and drive optimizations from early lab characterization through product launch and real-world usage. You will help establish the performance standards that shape the user experience of our products, ensuring they remain responsive, efficient, and reliable throughout their lifecycle.

This role requires deep expertise in embedded or high-performance systems, strong operating systems fundamentals, and hands-on experience debugging under tight latency, power, and memory constraints.

This role is based in San Francisco, CA. We use a hybrid work model of four days per week in the office and one day working remotely. Relocation assistance is available for new hires.

##### In this role, you will:

- Develop system performance benchmarks, methodologies, and policies to evaluate end-to-end product behavior.
- Profile and analyze performance across key product use cases and workloads using custom and industry-standard profiling tools.
- Partner closely with engineering teams to identify bottlenecks and drive performance optimizations across the software stack.
- Define high-level product KPIs and establish measurement frameworks to measure launch readiness and monitor performance throughout the product lifecycle.
- Measure, report, and track metrics including system responsiveness, memory utilization, cold boot performance, long-term stability, and behavior under constrained conditions such as thermal limits and low battery states.
- Investigate field performance regressions and drive issues to resolution using data-driven analysis.

##### You might thrive in this role if you have:

- Deep experience shipping embedded or high-performance systems on Linux, Android, or iOS devices.
- Strong proficiency in C/C++, Python, or Rust, with exceptional operating systems fundamentals, including process management, IPC, drivers, interrupts, power management, media frameworks, graphics, filesystems, and networking.
- A proven track record shipping real-time systems operating under tight latency, power, and memory constraints.
- Expertise with profiling and debugging tools such as Perfetto, GDB, LLDB, perf, ftrace, or Instruments.
- Experience building instrumentation, analytics, and performance tuning frameworks.

##### Preferred Qualifications

- Familiarity with statistics, experimentation methodologies, or data science concepts.
- Experience collaborating cross-functionally with embedded software, systems, camera and vision, audio, graphics, applications, and hardware teams.
- Experience defining product KPIs, benchmarking methodologies, and launch readiness metrics for hardware products.
- Experience investigating field performance regressions and driving fixes through cross-functional collaboration.

### 3.17 Systems Software Engineer, Security, First Party Hardware

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Systems Software Engineer, Security, First Party Hardware |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in hardware security, embedded security, firmware securit... |
| 고용형태 | FullTime |
| 게시일 | 2026-06-08 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/1c48f39f-60ea-4636-87ed-8b4b4f5243e5 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We're seeking a Security Engineer to join our First-Party Hardware team. In this role, you will own the end-to-end security foundation for OpenAI's first-party AI hardware systems, working across hardware security, embedded security, system security, and practical deployment at data center scale.

You will partner with silicon, hardware, firmware, infrastructure, manufacturing, operations, and security teams to define and deliver system-level device trust. This includes boot integrity, device identity, provisioning, attestation, management-plane security, storage encryption, debug controls, firmware update and recovery, RMA, and decommissioning. You will be accountable for turning threat models into requirements, requirements into implementation, and implementation into validation evidence that can support launch decisions.

Location: San Francisco, CA (Hybrid: 3 days/week onsite)

Relocation assistance available.

##### In this role, you will:

- Own security requirements, threat models, validation strategy, and launch-readiness evidence for first-party hardware platforms from early design through production deployment.
- Design and review secure boot, measured boot, roots of trust, platform firmware resilience, firmware signing, recovery, and anti-rollback strategies across heterogeneous devices.
- Own device identity, provisioning, enrollment, attestation, certificate lifecycle, and key-management requirements across manufacturing and data center bring-up.
- Harden management interfaces and operational access paths across BMCs, hosts, accelerators, switches, and service tooling, including TLS/mTLS, Redfish, gNMI, SSH, syslog, and break-glass workflows.
- Drive security requirements for manufacturing, supply chain, firmware/image signing, storage encryption, RMA, repair, and decommissioning processes.
- Build and drive validation for security-critical hardware and firmware behavior, including debug lockout, lifecycle transitions, update paths, attestation evidence, and recovery flows.
- Partner with vendors and contract manufacturers to turn security requirements into concrete deliverables, test evidence, and launch gates.
- Drive end-to-end closure across design, implementation, manufacturing readiness, deployment readiness, fleet operations, and incident response when security issues arise.
- Investigate hardware and firmware security issues, assess exploitability and operational risk, and drive durable fixes with engineering owners.

##### You might thrive in this role if you have:

- 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in hardware security, embedded security, firmware security, platform security, or low-level systems security.
- Experience shipping or securing real hardware platforms, embedded devices, servers, accelerators, networking systems, BMCs, bootloaders, BIOS/UEFI, RTOS, kernels, or firmware update systems.
- Deep familiarity with secure boot, measured boot, TPMs, hardware roots of trust, device attestation, key provisioning, debug interfaces, firmware signing, recovery, or lifecycle-state design.
- Strong applied-cryptography judgment for secure boot, attestation, TLS/mTLS, key storage, certificate lifecycle, storage encryption, and long-range transitions such as post-quantum readiness.
- Ability to read and write systems code in C, C++, or Rust and to use that skill to review, prototype, test, or debug security-critical behavior.
- Comfort with hardware-software interfaces such as SPI, I2C, SMBus, PCIe, UART, JTAG, SWD, GPIOs, TPMs, and board-level debug tools.
- Proven track record driving security improvements with hardware, firmware, infrastructure, manufacturing, operations, and partner teams.
- Experience owning broad, ambiguous security programs end to end, including translating risk into technical requirements, validation plans, and accountable engineering decisions.
- Clear written and verbal communication, with the ability to turn ambiguous security risks into actionable requirements, design reviews, tests, and decisions.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.18 Connectivity Software Engineer, Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Connectivity Software Engineer, Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2025-10-16 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/9b2c68f2-5ce8-44f9-a30c-d8016ac66d86 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The **Connectivity Software Engineering** team is responsible for enabling seamless, secure, and high-performance wireless connectivity across OpenAI’s products. We design and optimize Bluetooth, BLE, Wi-Fi, and emerging wireless technologies to ensure robust device pairing, network performance, and interoperability. Our work spans kernel drivers, system services, and user-level tools, with a focus on real-world performance, scalability, and reliability.

##### About the Role

OpenAI is seeking a **Connectivity Software Engineer** to design, implement, and optimize wireless connectivity features across our product ecosystem. You’ll work at the intersection of systems software, wireless standards, and hardware integration—building robust pairing and provisioning flows, debugging low-level protocols, and driving performance under real-world RF constraints. You will also support certification, field interoperability, and fleet-scale connectivity infrastructure.

This role is based in **San Francisco, CA**. We use a **hybrid work model of 4 days in the office per week** and offer **relocation assistance** to new employees.

##### In this role, you will:

- Design, implement, and debug Bluetooth/BLE and Wi-Fi features across kernel drivers, BlueZ/wpa\_supplicant/hostapd, and systemd/D-Bus services
- Deliver robust pairing, bonding, and provisioning flows (GATT/GAP, LE Audio/LC3, WPA3/802.1X, captive portals, NAN)
- Optimize link performance: throughput, latency, jitter, roaming, coexistence (BT↔Wi-Fi), and power modes (TWT, WoWLAN)
- Build reliable network management using NetworkManager/nmcli, nl80211/cfg80211/mac80211, DNS/DHCP/mDNS, P2P/SoftAP
- Instrument and analyze with packet captures and tooling (btmon/hcidump, Wireshark, iperf, eBPF/perf, spectrum sniffers)
- Drive interoperability and certification readiness (Bluetooth SIG, Wi-Fi Alliance) and resolve field issues with root-cause fixes
- Contribute to OTA-safe configuration, telemetry, and diagnostics for fleet-scale operation

##### You might thrive in this role if you:

- Have deep experience shipping wireless features on Linux-based products
- Are highly proficient in C/C++ with scripting experience (Python or shell) and systems debugging (gdb, strace, logs, packet traces)
- Possess deep knowledge of Bluetooth Classic/BLE (HCI, L2CAP, GATT/GAP, profiles) and Wi-Fi (802.11 a/b/g/n/ac/ax, WPA2/3, nl80211, NAN)
- Bring hands-on experience with BlueZ, wpa\_supplicant/hostapd, NetworkManager, and driver bring-up on ARM64 or x86 platforms
- Have a proven track record of improving real-world performance and reliability under RF constraints

##### Preferred qualifications:

- Experience with LE Audio (LC3), BLE Mesh, advanced roaming (802.11k/v/r), QoS/WMM, multicast/IGMP
- Coexistence tuning across radios (BT/Wi-Fi/UWB/mmWave) and antenna/RF fundamentals with test equipment workflows
- Familiarity with UWB (IEEE 802.15.4z, FiRa) ranging/integration; mmWave/Wi-Gig (802.11ad/ay)
- Experience with security and provisioning at scale (EAP-TLS, device identity, secure boot, disk/network hardening)
- Background in building factory test, interoperability, and certification test plans; upstream/open-source contributions

### 3.19 Network Infrastructure Engineer, Global Network Infra (WAN)

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Network Infrastructure Engineer, Global Network Infra (WAN) |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-10-29 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/9f7371c4-e306-4a45-a400-aa2843fabd85 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI's Global Network Infrastructure team is responsible for building and operating the global network backbone that connects our rapidly expanding compute infrastructure. Our work enables reliable, high-performance connectivity across data centers, cloud service providers, and network points of presence (PoPs), supporting the infrastructure behind OpenAI's research and products.

As OpenAI continues to scale its compute footprint globally, we are expanding our network infrastructure to meet increasing demands for capacity, reliability, and operational efficiency. Our team works across physical network design, carrier connectivity, network deployment, and operational troubleshooting to deliver resilient infrastructure at exceptional scale.

##### About the Role

We are looking for a hands-on Network Infrastructure Engineer to help design, deploy, activate, and operate OpenAI's global wide area network (WAN) infrastructure.

In this role, you will take direct ownership of bringing new network connectivity online, working closely with fiber providers, cloud service providers, and internal infrastructure teams to establish reliable connectivity across our global backbone.

You will be involved in everything from physical network design and circuit provisioning to troubleshooting complex connectivity issues across Layer 1, Layer 2, and Layer 3. You will play a critical role in expanding our network footprint, bringing new PoPs online, and ensuring that our infrastructure operates reliably as OpenAI continues to grow.

We're looking for engineers who enjoy working close to the infrastructure, thrive on solving difficult networking problems, and bring an automation-first mindset to scaling network operations.

##### In This Role, You Will:

- Design, deploy, and support WAN infrastructure across data centers, network PoPs, and cloud connectivity environments.
- Own the end-to-end activation and turn-up of network circuits, working directly with fiber carriers and cloud service providers to establish and validate connectivity.
- Troubleshoot complex network issues across physical, Layer 2, and Layer 3 infrastructure, including optical signal problems, FEC errors, routing issues, and connectivity failures.
- Diagnose and isolate network failures across carrier, cloud provider, and internal infrastructure boundaries, driving issues through resolution.
- Contribute to physical network infrastructure design, including port mappings, fiber and cable layouts, optical distribution frames (ODFs), and connectivity planning.
- Monitor network health, circuit utilization, and performance to proactively identify capacity constraints and reliability risks.
- Build automation and tooling to streamline network provisioning, deployment validation, troubleshooting, and operational workflows.
- Collaborate with network engineering, data center infrastructure, and external service providers to support the expansion of OpenAI's global backbone.
- Participate in an on-call rotation to maintain the reliability and availability of critical network infrastructure.

##### You Might Thrive in This Role If You:

- Have hands-on experience deploying, activating, and troubleshooting WAN circuits with telecommunications carriers, fiber providers, or cloud service providers.
- Have a strong understanding of networking fundamentals, including optical networking, Ethernet, TCP/IP, BGP, and Layer 2/3 connectivity.
- Are comfortable debugging network issues across multiple layers, from physical fiber connectivity and optical errors to routing and traffic forwarding.
- Have experience working with data center networking, carrier infrastructure, cloud interconnects, or large-scale WAN environments.
- Understand physical network infrastructure concepts such as fiber cabling, port mappings, optical distribution frames, and network equipment connectivity.
- Can independently investigate ambiguous connectivity problems, isolate root causes, and work across internal and external teams to restore service.
- Have experience with scripting or automation tools and are motivated to reduce manual work through repeatable, scalable processes.
- Enjoy working directly with infrastructure and take pride in owning technical problems from initial deployment through operational resolution.
- Thrive in a fast-moving environment where infrastructure requirements evolve rapidly and engineering decisions have a direct impact on global scale.

##### Nice to Have

- Experience building or operating large-scale backbone networks, hyperscale data center networks, or cloud provider interconnect infrastructure.
- Familiarity with optical transport technologies, network telemetry, and advanced troubleshooting of physical network links.
- Experience automating network operations using Python, Go, or infrastructure automation frameworks.
- Experience deploying new network PoPs or supporting large-scale network expansion projects.
- Experience collaborating with carriers, colocation providers, and cloud networking teams on complex connectivity deployments.

##### Why This Role Matters

OpenAI's ability to advance AI research and deliver products at global scale depends on reliable, high-performance infrastructure.

As a member of the Global Network Infrastructure team, you will help build the connectivity foundation supporting some of the world's most demanding compute environments. Your work will directly contribute to expanding OpenAI's global network footprint, bringing critical infrastructure online, and ensuring the reliability of the systems powering frontier AI.

This is an opportunity to work on challenging infrastructure problems, take meaningful ownership of global network deployments, and help shape the next generation of OpenAI's network backbone.

### 3.20 Network Operations Engineer, AI Networking

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Network Operations Engineer, AI Networking |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco |
| 경력 요건 | 5+ years of experience operating large-scale data center, cloud, AI, or HPC network infrastructure |
| 고용형태 | FullTime |
| 게시일 | 2026-09-15 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/bbad4315-1f13-4b2f-b595-cf1287274f2f |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Infrastructure Operations team is responsible for the availability, reliability, and operational excellence of one of the world’s largest AI infrastructure networks. The team owns day-to-day operations of production AI networks across Industrial Compute's data centers, working with colocation providers, deployment teams, and hardware vendors to deliver highly available GPU infrastructure for AI training and inference workloads.

##### About the Role

We are seeking an Infrastructure Operations Engineer to operate and improve the large-scale Ethernet fabrics that support GPU clusters, storage systems, and management infrastructure. This role combines hands-on production operations with automation, observability, and incident response across a global AI network.

The ideal candidate has experience operating high-availability data center, cloud, AI, or HPC networks and can move comfortably from physical-layer troubleshooting to routing and fabric behavior, change execution, and root-cause analysis. You will partner closely with network architecture, systems engineering, GPU engineering, storage engineering, security, deployment, site operations, service providers, colocation partners, and hardware vendors to raise reliability and reduce operational toil.

##### Key Responsibilities

- Own the operational health, availability, and reliability of production AI network infrastructure across Industrial Compute's data centers.
- Monitor, troubleshoot, and resolve network incidents while meeting service-level objectives (SLOs), reducing Mean Time to Detect (MTTD), and minimizing Mean Time to Recovery (MTTR).
- Operate and maintain large-scale Ethernet fabrics supporting GPU compute, storage, and management networks.
- Execute production network changes, maintenance windows, and capacity expansions with minimal customer impact.
- Manage the hardware lifecycle, including switch and optics replacements, RMA coordination, software upgrades, and preventive maintenance.
- Support new AI cluster deployments, data center expansions, and infrastructure migrations in partnership with deployment and engineering teams.
- Partner with cloud service providers (CSPs), colocation providers, Smart Hands teams, and hardware vendors to maintain production infrastructure.
- Perform root-cause analysis (RCA) for production incidents and drive permanent corrective actions that eliminate recurring issues.
- Build and maintain monitoring, telemetry, dashboards, and alerting to improve network observability and proactive issue detection.
- Develop and improve operational runbooks, playbooks, troubleshooting documentation, and standard operating procedures.
- Automate repetitive operational tasks using Python and infrastructure automation frameworks to reduce toil and improve efficiency.
- Continuously identify opportunities to improve service reliability, scalability, operational maturity, and engineering efficiency.

##### Qualifications

- Bachelor’s degree in Computer Science, Network Engineering, or a related discipline, or equivalent practical experience.
- 5+ years of experience operating large-scale data center, cloud, AI, or HPC network infrastructure.
- Experience supporting production network environments with high-availability requirements.
- Hands-on experience with one or more of the following platforms: Cisco NX-OS, Arista EOS, NVIDIA Spectrum / Cumulus Linux, or Juniper JunOS.
- Strong knowledge of Layer 2 and Layer 3 networking, BGP, OSPF, ECMP, MLAG, LACP, VRFs, and VLANs.
- Experience troubleshooting physical infrastructure, including fiber optics, transceivers, DAC/AOC cables, and high-speed Ethernet links.
- Experience performing software upgrades, hardware maintenance, and production change management.
- Excellent analytical and troubleshooting skills, with the ability to communicate technical risk clearly across teams.

##### Preferred Skills

- Experience operating AI or High-Performance Computing (HPC) network environments.
- Experience with NVIDIA AI networking technologies and GPU infrastructure.
- Experience supporting RoCE v2 or RDMA-based Ethernet fabrics, with a strong understanding of Priority Flow Control (PFC), Explicit Congestion Notification (ECN), Data Center Quantized Congestion Notification (DCQCN), Quality of Service (QoS), and lossless Ethernet networking.
- Experience supporting 100G, 200G, 400G, and 800G Ethernet networks.
- Experience with GPU platforms including NVIDIA HGX, DGX, GB200, or equivalent AI infrastructure.
- Experience supporting distributed storage environments such as VAST, DDN, or similar technologies.
- Experience working with cloud service providers such as AWS, Azure, or Google Cloud, and with third-party colocation providers.
- Experience with network monitoring and telemetry technologies, including Prometheus, Grafana, gNMI, streaming telemetry, SNMP, or similar tools.
- Experience developing automation using Python, Git, REST APIs, Terraform, or similar automation frameworks.

##### Work Environment and On-Call

- Participate in a 24x7 on-call rotation supporting mission-critical AI infrastructure.
- Support time-sensitive production incidents, maintenance windows, capacity expansions, and network changes with a focus on service availability and minimal customer impact.
- This role requires up to 30% travel to data center locations for new turnups and acceptance activities, as needed.

### 3.21 Networking Operating System Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Networking Operating System Firmware Engineer |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-05-06 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/f6b9903c-9034-436b-a4ec-4c8643a6d0dd |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### Role summary

We are seeking a Networking Operating System Firmware Engineer to help bootstrap and scale the switching layer of our AI supercomputers. In this role, you will build and maintain custom NOS images from scratch, using open source components from SONiC, SAI, FRR, and related networking stacks while working across the Linux kernel, switch ASIC SAI/SDKs, platform drivers, control-plane services, and orchestration layers.

This is a software engineering role that requires a deep understanding of networking, NOS internals, switch hardware, and production systems. You will design, implement, test, and debug production NOS software across platform drivers, routing and control-plane state, ASIC programming, observability, and fleet integration. The engineer in this role should be able to work through ambiguous, open-ended technical problems and drive feature development across software, hardware, and vendor boundaries.

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

##### In this role, you will

- Design, develop, and maintain custom NOS images for large-scale AI fabrics, using open source components from SONiC, FRR, and related networking stacks.
- Integrate, build and configure Linux kernel components, device drivers, switch ASIC SDKs, and SAI layers.
- Bring up new switch platforms, including thermal and fan control, power monitoring, transceiver management, watchdogs, OSFP CMIS, LEDs, CPLDs, and board-specific platform logic.
- Extend and customize NOS services for routing, telemetry, control-plane state, and distributed automation.
- Implement and debug route, neighbor, next-hop, and ECMP programming flows from control-plane intent through ASIC hardware state.
- Build software mechanisms that distinguish control-plane acceptance, SAI/SDK acceptance, and explicit hardware programming acknowledgement.
- Work with hardware teams to validate ASIC configurations, link bring-up, SerDes tuning, buffer profiles, and performance baselines.
- Evaluate switch silicon SDK releases, track vendor deliverables, and validate platform requirements with vendors and ASIC partners.
- Debug complex issues spanning kernel drivers, platform monitoring, NOS services, routing agents, orchestration services, hardware signals, ASIC state, and network topology.
- Integrate switches into fleet-wide monitoring, remote diagnostics, telemetry pipelines, and automated lifecycle workflows.
- Develop robust CI/build pipelines for reproducible NOS builds and controlled rollout across the fleet.
- Support factory bring-up and qualification all the way through mass deployment.
- Collaborate on networking protocols and technologies that improve performance and reliability at AI factory scale.

##### You might thrive in this role if you have

- Proven experience working with SONiC or comparable NOS stacks such as FBOSS, Cumulus Linux, Arista EOS, Junos PFE-level integration, or equivalent platform software.
- Strong software engineering fundamentals: clear interfaces, data models, state-machine design, error handling, testing, observability, performance debugging, and maintainable C/C++, Python, Go or Rust code.
- Experience with Linux kernel internals, network device drivers, platform drivers, hwmon, I2C/SMBus, CPLDs, or board-level platform software.
- Experience integrating or debugging Broadcom, Marvell, NVIDIA, Intel, or comparable switch ASIC SDKs and SAI implementations.
- Understanding of L2/L3 forwarding, ECMP, RoCE, BGP, QoS, PFC, buffer tuning, and telemetry.
- Experience with platform bring-up and board-level debugging across thermal, fan, power, transceiver, LED, watchdog, CPLD, or OSFP CMIS flows.
- Experience with OpenConfig gNMI interfaces, YANG data models, or structured telemetry is helpful.
- Familiarity with CI/CD pipelines, distributed config and state management, reproducible builds, and large-scale automation.
- Ability to independently drive ambiguous NOS or platform feature development from problem definition through implementation, validation, rollout, and debugging across software, hardware, and vendor boundaries.
- Familiarity with Rust or Go is a plus.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.22 Software Engineer, Collective Communication

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Collective Communication |
| 팀/조직 | Scaling / Systems |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2024-04-20 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/340c0c22-8d8f-4232-b17e-f642b64c25c3 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Workload Networking team is responsible for the collective communication stack used in our largest training jobs. Using a combination of C++ and CUDA we work on novel collective communication techniques that enable efficient training of our flagship models on our largest custom built supercomputers.

The models we train are key ingredients to the AI research progress at OpenAI and the field as a whole, and we continually incorporate learnings from our entire research org into our training platform.

##### About the Role

As a Software Engineer, Networking you will design and implement custom networking collectives that are tightly integrated into our training stack.

We’re looking for people who have a background in low level performance critical software. Experience with collective communication is a bonus.

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- Collaborate closely with ML researchers to design and implement efficient collective operations in C++ and CUDA.
- Ensure that our largest training jobs take full advantage of the different network transports used in our supercomputers.
- Work on simulations to inform our future supercomputer network designs.

##### You might thrive in this role if you:

- Have written distributed algorithms using RDMA in the past.
- Are comfortable writing low level performance sensitive CPU and/or GPU code.
- Are familiar with network simulation techniques.

### 3.23 Software Engineer, Core Network Engineering

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Core Network Engineering |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-05-06 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.ashbyhq.com/openai/1fec5ecd-5b7b-45bc-bc8c-ac7184565551 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Core Network Engineering team owns the end-to-end networking stack that connects OpenAI’s compute infrastructure — spanning global WAN/edge connectivity, data-center networking, and high-performance host/xPU networking used for large-scale training and inference workloads.

This team is responsible for ensuring networking is never the bottleneck to model training efficiency, cluster reliability, or fleet expansion. They design and operate the systems that provide predictable, high-throughput, low-latency connectivity across some of the world’s most advanced AI infrastructure.

##### About the Role

We’re looking for engineers to help build and operate the networking foundation behind OpenAI’s frontier AI systems.

Depending on your background and area of focus, you may work across host networking, datacenter fabrics, or global WAN infrastructure. The problems span low-level systems software, distributed infrastructure, protocol readiness, observability, performance engineering, automation, and large-scale network operations.

You’ll work on systems where microseconds of latency, tail performance, and network reliability directly impact model training efficiency and production serving performance.

This role is ideal for engineers who enjoy operating close to the hardware/software boundary and solving performance-critical infrastructure problems at massive scale.

##### In this role, you will:

- Design, build, and operate networking systems that support large-scale AI training and inference infrastructure
- Improve performance, reliability, and scalability across host networking, datacenter fabrics, and WAN systems
- Develop automation for provisioning, configuration management, validation, upgrades, and lifecycle management of networking infrastructure
- Build tooling and observability systems for network health, performance analysis, debugging, and automated remediation
- Optimize network performance across technologies such as RDMA, RoCE, InfiniBand, Ethernet, and high-performance GPU interconnects
- Define and operationalize networking protocols, readiness criteria, and continuous validation systems
- Partner closely with compute, storage, hardware, and infrastructure teams to ensure networking scales predictably with fleet growth
- Contribute to architecture decisions around topology design, capacity planning, failure domains, and network reliability
- Diagnose complex distributed systems and networking issues across large heterogeneous compute environments

##### You might thrive in this role if you:

- Have experience building or operating large-scale networking or distributed systems infrastructure
- Are comfortable working close to the hardware/software boundary
- Have experience with Linux networking, kernel systems, NICs, RDMA, or performance-sensitive infrastructure software
- Have worked with high-performance networking technologies such as InfiniBand, RoCE, DPDK, or large-scale Ethernet fabrics
- Have experience with datacenter networking, WAN systems, or host networking stacks
- Enjoy debugging complex systems and performance bottlenecks across multiple layers of the stack
- Are comfortable writing production software in languages such as C++, Python, or Go
- Have strong systems fundamentals across networking, operating systems, distributed systems, or infrastructure engineering
- Are motivated by building infrastructure that directly accelerates frontier AI research and deployment

### 3.24 Software Engineer, AI accelerator Runtime

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, AI accelerator Runtime |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-08-24 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/9248eab6-74e0-4940-98eb-ca09b17da532 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

You will build the low-level device runtime that turns compiled programs into efficient, functional and performant execution on OpenAI’s custom AI accelerator. This software will schedule kernel launches, manage device memory and address spaces, coordinate synchronization, and expose reliable abstractions to higher-level runtimes and frameworks.

You will work at the boundary of software and hardware, partnering with compiler, kernel, architecture, verification, and silicon teams to define interfaces and validate behavior. You will also use and improve event-based, cycle-accurate simulation to develop runtime capabilities before silicon is available, diagnose performance and correctness issues, and guide hardware-software co-design.

##### In this role, you will:

- Design and implement the low-level device runtime for OpenAI custom silicon.
- Build kernel-launch scheduling, command submission, queueing, dependency tracking, and completion handling.
- Manage device memory spaces, allocation, virtual-to-physical mappings, data movement, and lifetime across concurrent workloads.
- Implement synchronization primitives, events, barriers, streams, and ordering guarantees that are correct and efficient.
- Define clean interfaces between the runtime, drivers, firmware, compiler-generated code, kernels, and higher-level execution systems.
- Use event-based, cycle-accurate simulators to develop, validate, debug, and performance-tune runtime behavior before and after silicon availability.
- Diagnose concurrency, memory-ordering, deadlock, race, correctness, and performance issues across software and hardware boundaries.
- Build tests, tracing, profiling, observability, and reproducible workloads for runtime correctness and performance.
- Partner with architecture and silicon teams to turn workload and simulator insights into hardware-software interface improvements.

##### You might thrive in this role if you:

- Have strong low-level systems programming experience in C, C++, Rust, or comparable environments.
- Have built runtimes, drivers, firmware, operating-system components, accelerator software, or adjacent systems infrastructure.
- Understand concurrency, synchronization, asynchronous execution, queues, events, and memory-ordering semantics.
- Understand memory management, address spaces, DMA, caching, coherency, and hardware-software interfaces.
- Have hands-on experience with event-based, cycle-accurate simulators or closely related architectural and performance models.
- Can reason quantitatively about scheduling, latency, throughput, utilization, contention, and resource tradeoffs.
- Are skilled at debugging failures that span software abstractions, device interfaces, and hardware behavior.
- Work effectively across compiler, kernel, architecture, verification, firmware, and silicon teams.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.25 Software Engineer, Model Runtime

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Model Runtime |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-08-24 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/ec317080-e2d2-4a73-93e6-e0a9ae6fdf96 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

You will build the model runtime within the inference engine that executes complex, frontier models at scale on OpenAI’s custom silicon. The runtime will sit between models running on the hardware and the upper layers of the cluster serving software stack, translating demanding inference workloads into efficient execution while optimizing for throughput, latency, utilization, and reliability.

You will work across model architecture, distributed systems, compilers, kernels, and silicon to design a production-grade runtime comparable in ambition to systems such as vLLM and SGLang, but customized and optimized for OpenAI’s AI accelerator. Your work will shape how new model capabilities map onto the platform and how quickly custom silicon can deliver meaningful performance in production.

##### In this role, you will:

- Design and implement the LLM inference runtime for frontier models running on custom silicon.
- Build scheduling, continuous batching, memory management, KV-cache management, and execution orchestration for high-performance inference.
- Develop distributed execution strategies across chips, hosts, and racks, including model partitioning, communication, and synchronization.
- Optimize end-to-end latency, throughput, memory efficiency, and hardware utilization across diverse model architectures and serving workloads.
- Partner with kernel, compiler, architecture, and silicon teams to co-design interfaces and remove performance bottlenecks across the stack.
- Enable new model features, execution patterns, numerical formats, and hardware capabilities in a reliable production runtime.
- Create profiling, observability, benchmarking, and performance-modeling tools that make runtime behavior measurable and actionable.
- Debug complex correctness, performance, and reliability issues spanning model code, runtime software, communication layers, and hardware.
- Turn workload insights into clear requirements for future generations of silicon and system architecture.

##### You might thrive in this role if:

- Have strong systems programming experience in C++, Rust, Python, or comparable performance-oriented environments.
- Have built or optimized runtimes, distributed systems, compilers, kernels, model-serving infrastructure, or adjacent systems software.
- Understand modern LLM inference, including prefill and decode behavior, batching, KV-cache tradeoffs, and model parallelism.
- Can reason quantitatively about latency, throughput, compute intensity, memory bandwidth, communication, and utilization.
- Are comfortable profiling and debugging performance across multiple layers of a hardware-software stack.
- Can design clean abstractions while retaining the low-level control needed to extract performance from specialized hardware.
- Work effectively across model, systems, compiler, kernel, and hardware teams to drive ambiguous technical problems to closure.
- Care about production quality, including correctness, observability, reliability, maintainability, and graceful behavior at scale.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.26 Technical Lead - Training Runtime, Data(set) Movement

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Technical Lead - Training Runtime, Data(set) Movement |
| 팀/조직 | Scaling / Runtime |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-06-08 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/4cbbf0b1-7c0b-4c42-bf38-48377f847e91 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Training Runtime builds the distributed systems that power OpenAI's largest model training runs - most recently GPT-5.5! The Data Movement area owns the infrastructure that keeps training jobs supplied with the right data at the right time, and keeps model state moving safely and efficiently across large clusters.

Our work spans machine learning systems, distributed storage, high-throughput data loading, reliability engineering, and developer experience. Success means researchers can move quickly while training runs remain fast, reproducible, debuggable, and resilient at scale.

##### About the Role

We are looking for a deeply hands-on Technical Lead to own datasets throughout our training infrastructure. This person will set the direction for how training jobs read data: the APIs, storage contracts, versioning model, benchmarks, debugging tools, and reliability guarantees that make data access consistent across current and future training frameworks.

You will begin as the primary technical owner for dataset reads, working directly in the code while aligning researchers, training framework owners, storage teams, and infrastructure partners around a durable platform. The problem is deceptively hard at frontier scale: make enormous, heterogeneous datasets easy to consume, correct across distributed workers, observable when something goes wrong, and flexible enough to support pretraining, reinforcement learning, and multimodal training.

##### In this role, you will

- Design and build a unified dataset read platform for multiple current and future training frameworks.
- Define dataset APIs, storage-format expectations, registration/versioning, and migration paths that make data access reproducible and maintainable.
- Build reliability into the read path, including stateful iteration, caching, fast restart, recovery, and clear operational contracts.
- Build terminal and web-based visualizers that let teams inspect text, multimodal, and reinforcement learning data late in the pipeline, where bugs are most visible.
- Write and review production code in core data loading, service, caching, and reliability paths.
- Partner with teams working on training frameworks, reinforcement learning, multimodal models, storage, runtime, and cluster infrastructure.

##### Over Time

The long-term goal is a team that owns fast, correct, scalable, and reliable in-cluster data movement for training: data that comes in, data that goes out, and data that moves around inside the cluster. After ramping on datasets, this role will expand to ownership for broader data movement systems, including checkpoint loads/saves and snapshot transfers, while partnering closely with existing technical leads and adjacent infrastructure teams.

##### You might thrive in this role if you:

- Have built or owned dataset, data loading, storage, or distributed training infrastructure at large scale (e.g. [torch.utils.data](http://torch.utils.data))
- Care equally about API design, debugging ergonomics, performance, and bit-level correctness.
- Understand the failure modes of large distributed training jobs and know how data systems can create or prevent them.
- Have experience with stateful iterators, checkpoint/restart semantics, caching, remote services, or high-throughput storage reads.
- Are comfortable working across Python and lower-level systems code; Rust or C++ experience is useful but not required.
- Have worked with multimodal, video, reinforcement learning, or pretraining data pipelines where small data bugs are expensive and hard to diagnose.
- Obsess over developer experience by eliminating friction, such as manual preprocessing scripts and niche cluster-specific bugs, ensuring a reliable and efficient experience for researchers.

### 3.27 Training - Runtime Foundations Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Training - Runtime Foundations Engineer |
| 팀/조직 | Scaling / Runtime |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-03-09 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/0fc4742f-21f9-40a3-925e-adeb0a6920c1 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Training Runtime designs the core distributed runtime that powers everything from early research experiments to frontier-scale model runs. We build robust, scalable, high performance components to support our distributed training workloads. Our priorities are to maximize the productivity of our researchers and our hardware, accelerating progress towards AGI.

Within Training Runtime, the **Runtime Foundations** team develops the distributed OS responsible for orchestrating the large numbers of processes that make up modern training workloads and providing all necessary observability and resilience to operate in frontier scale environments. Our runtime sits beneath training frameworks and on top of research infrastructure, ensuring jobs run reliably across massive clusters while maintaining performance, stability, and observability.

Success for us is measured by both system reliability and researcher velocity - enabling ideas to scale from experiments to production training runs.

##### About the Role

As a **Training Runtime: Runtime Foundations Engineer**, you will work on the software that ties thousands of computers together and exposes them as a unified system.

This system has to serve individual researchers running multiple parallel experiments, as well as our largest training runs spanning 100’s of thousands and even millions of machines and accelerators. This requires easy to use, introspectable systems that can promote a fast debugging and development cycle, as well as relentless optimization for scale while maintaining stability and performance throughout.

You will work primarily in **Codex + Rust**, building high-performance asynchronous systems with a strong emphasis on performance, correctness, resilience, and scalability.

Working at this scale and at the frontier of AI development poses novel challenges. We support many different types of research, and the problems you will be working on are highly ambiguous and require a superb ability to jump into novel domains, understand user problems, and demonstrate both strong design judgment and proficient execution to advance our programs.

We’re looking for people who love optimizing an end-to-end platform, understanding high-performance architectures to maximize both local and distributed performance across our supercomputers. We’re looking for engineers excited by the rapid pace of responding to the dynamic and evolving needs of our training runtime and compute stack.

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- Work across our Python and Rust stack
- Design, build, and maintain software to orchestrate and monitor machine learning workloads on our largest supercomputers
- Profile and optimize our software stack to support computation orchestration at frontier scale
- Improve reliability, observability, and fault tolerance for long-running jobs
- Debug complex distributed systems issues across large clusters
- Respond to the changing shapes and needs of the ML systems to enable our researchers

##### You might thrive in this role if you:

- Have experience developing distributed systems
- Enjoy understanding how large systems behave and fail at scale
- Love being both a developer and an operator
- Care deeply about performance, correctness, and reliability
- Have strong software engineering skills and are proficient in Rust or another systems programming language (e.g. C++)
- Have solid Linux knowledge, and are comfortable with systems-level debugging, performance analysis, and memory profiling
- Are comfortable and experienced in developing asynchronous and concurrent systems
- Like high-ownership environments with light process and strong engineering agency

### 3.28 Software Engineer, TPU Compilers

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, TPU Compilers |
| 팀/조직 | Scaling / Workload |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-10-20 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://jobs.ashbyhq.com/openai/0a6f6736-8743-4528-b17c-4e1f4f8ea45c |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Our Inference team brings OpenAI’s most capable research and technology to the world through our products. We empower consumers, enterprises and developers alike to use and access our state-of-the-art AI models, allowing them to do things that they’ve never been able to before. We focus on performant and efficient model inference, as well as accelerating research progression via model inference.

##### About the Role

We’re looking for an engineer to lead the optimization of OpenAI’s state-of-the-art frontier models on TPUs. You will own performance across the full forward pass, from model code through kernels to execution on the hardware.

You’ll have broad technical ownership: identifying performance bottlenecks, choosing the most impactful improvements, and carrying them through implementation and validation. We welcome experience gained through either training or inference, with a strong foundation in optimizing real workloads on TPUs.

##### In this role, you will:

- Optimize model execution on TPUs, improving performance across the complete forward pass and the interactions between model code, kernels, and hardware.
- Profile workloads, identify bottlenecks, and implement improvements to latency, throughput, and hardware utilization.
- Develop and optimize kernels, using an understanding of the surrounding model to guide implementation choices.
- Explore techniques such as quantization to improve inference efficiency while preserving model quality.
- Build benchmarks and tools to measure performance, validate correctness, and guide optimization work.
- Partner with researchers and engineers to support new model architectures and bring performance improvements into production.

##### You might thrive in this role if you:

- Have practical experience optimizing machine learning workloads on TPUs, through training, inference, or both.
- Understand modern model architectures and how their computation maps onto accelerator hardware.
- Can connect detailed kernel behavior to the performance of a complete model and work across these layers of the stack.
- Bring strong software engineering skills and a systematic approach to profiling, debugging, and validating performance improvements.
- Take ownership of open-ended technical problems and can identify priorities, make design decisions, and deliver working solutions.
- Enjoys collaborating with researchers and engineers, learning unfamiliar parts of a system, and communicating technical tradeoffs.
- Have experience with quantization or attention kernels, which would be especially useful in this role.

### 3.29 EDA Cloud & Developer Infrastructure Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | EDA Cloud & Developer Infrastructure Engineer |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-03 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/4f2d9849-ad00-48d5-a22f-0cb943723999 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, our custom silicon program, the team works across silicon architecture, RTL design, verification, physical design, systems software, and infrastructure to deliver highly performant, efficient, and scalable hardware solutions.

The Silicon & Systems team brings together hardware and software engineers to co-design and build the next generation of AI infrastructure. We operate at the intersection of silicon, systems, and software, tackling complex technical challenges across the full hardware development lifecycle, from early architecture and design through validation, deployment, and production.

##### About the Role

We’re looking for an Infrastructure Software Engineer to build and scale the infrastructure and developer workflows that power OpenAI’s custom silicon development. You’ll work closely with engineering teams across design verification, physical design, emulation, formal verification, and systems software to develop reliable, automated, and efficient workflows that accelerate hardware development.

In this role, you'll own and improve the cloud infrastructure, high-performance computing (HPC) environments, CI/CD pipelines, regression systems, and data platforms that support our silicon engineering teams. You'll translate complex hardware development requirements into scalable infrastructure solutions, reducing manual overhead, improving reliability, and enabling engineers to iterate faster.

This is a highly collaborative, hands-on role with opportunities to drive improvements across the entire hardware development lifecycle. We're looking for engineers who bring deep expertise in one or more infrastructure domains, strong software engineering fundamentals, and an interest in expanding their impact across the broader platform.

##### In this role, you will:

- Build developer tools and workflows: Partner with hardware engineering teams to understand their development processes, identify bottlenecks, and build tooling, services, and APIs that automate workflows and accelerate engineering productivity.
- Develop and scale regression infrastructure: Design, implement, and operate large-scale regression systems spanning job scheduling, execution, results collection, triage, and reporting, with a focus on performance, reliability, and reproducibility.
- Own CI/CD infrastructure: Build and maintain automated pipelines for infrastructure, developer tooling, and cluster configurations, enabling safe deployments, testing, and continuous improvement.
- Scale cloud and HPC environments: Design, provision, and operate cloud infrastructure and high-performance compute clusters, optimizing scheduling, capacity, reliability, and cost efficiency to support demanding silicon development workloads.
- Build data infrastructure and observability: Develop data pipelines, databases, and monitoring systems that provide visibility into regression results, infrastructure health, resource utilization, and engineering efficiency.
- Drive platform reliability and operational excellence: Troubleshoot complex infrastructure issues, improve monitoring and alerting, automate recovery processes, and build systems that are resilient, maintainable, and scalable.
- Collaborate across hardware and software teams: Work directly with engineers across RTL, verification, physical design, emulation, and software to continuously improve the infrastructure supporting OpenAI's silicon development.

##### You might thrive in this role if you:

- Have strong software engineering fundamentals, with proficiency in Python or a similar programming language and experience building reliable automation, tools, or infrastructure services.
- Bring deep technical expertise in at least one area of infrastructure engineering, such as Linux/HPC environments, cloud infrastructure, CI/CD systems, storage, networking, or EDA development workflows.
- Have experience designing, deploying, and operating cloud infrastructure, preferably Azure, with familiarity in infrastructure-as-code tools such as Terraform or Bicep.
- Have strong Linux systems knowledge, including processes, filesystems, networking, permissions, performance troubleshooting, and system administration.
- Have experience building and maintaining CI/CD pipelines using tools such as Jenkins, Buildkite, GitHub Actions, or similar platforms.
- Are comfortable debugging complex distributed infrastructure problems, identifying root causes, and implementing durable solutions.
- Enjoy working closely with engineering teams to understand technical requirements and translate them into scalable, practical infrastructure solutions.
- Take ownership of systems end to end, from initial design and implementation through deployment, monitoring, and ongoing operational improvements.
- Bring strong technical judgment, clear communication, and a collaborative approach to solving ambiguous engineering challenges.
- Are curious about hardware development and excited to expand your technical expertise across infrastructure, silicon design workflows, and developer productivity.

##### Bonus Qualifications

- Experience supporting ASIC or semiconductor development environments, including EDA workflows, design verification, physical design, emulation, or formal verification.
- Experience operating large-scale HPC clusters or workload schedulers such as Slurm.
- Familiarity with compute farms, regression frameworks, build systems, and hardware development toolchains.
- Experience with enterprise identity and authentication systems, such as Entra ID, OpenLDAP, FreeIPA, or SSSD.
- Experience designing and operating relational databases such as PostgreSQL or MySQL, including schema design, migrations, query optimization, and backups.
- Familiarity with distributed systems components, including message queues, caching layers, artifact storage, and backend services.
- Experience with high-performance storage systems, data movement optimization, or large-scale compute infrastructure.
- Experience managing EDA license servers, license utilization, or other shared infrastructure resources in hardware development environments.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.30 Forward Deployed Engineer (FDE) - AI Infra - SF

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Forward Deployed Engineer (FDE) - AI Infra - SF |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | Bring 5+ years of engineering or technical deployment experience that includes customer-facing work |
| 고용형태 | FullTime |
| 게시일 | 2026-12-02 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/7472e486-0aa6-4f9d-86da-2105a42b2dce |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the team

OpenAI’s Forward Deployed Engineering team partners with customers to turn research breakthroughs into production systems. We embed deeply with users to solve high-leverage problems. We move quickly from prototype to deployment and surface patterns that shape the platform. We operate at the intersection of customer delivery and core development. We work closely with Product, Research, and Go-To-Market (GTM).

##### About the role

Forward Deployed Engineers lead complex deployments of frontier models in production. You will embed with customers where model performance matters, delivery is urgent, and ambiguity is the default. You will use this to map their problems, structure delivery, and ship fast.

As a Forward Deployed Engineer for Infra Optimize, you will work directly with customer engineers, researchers and product engineers on optimization problems across semiconductors and Infra Optimizestructure. You will write and debug software, run experiments against real workloads and hardware, and improve the tools and product used across engagements.

You will help define the problem and success criteria, build the software needed to test an approach, and stay with the work through validation and deployment. Work may include inference performance and chip-design optimization. Success means producing results that stand up to correctness and performance checks, and contributing improvements that other engagements can use.

Success in this role means owning the delivery state across workstreams. You will hold the bar on quality and pace and help OpenAI learn through execution.

This role is based in San Francisco. We use a hybrid work model of 3 days in the office per week. We offer relocation assistance. Travel up to 50% is required.

##### In this role you will

- ## Own technical delivery

  for agreed semiconductor and AI-infrastructure workstreams, from initial scoping and prototypes through validation, production deployment and adoption.
- ## Work closely with customer engineers

  to understand their workflows and constraints, define workloads, baselines and success criteria, and help what you build become part of how they work.
- ## Scope and sequence delivery

  , identify dependencies and blockers early, and make practical trade-offs between scope, speed and quality as the work develops.
- ## Personally build and debug production-quality software

  , including harnesses, integrations and product features that apply frontier models to problems in chip design, verification, inference and performance engineering.
- ## Design reproducible experiments, evaluations, graders and benchmarks

  to test approaches, validate correctness and performance, and establish whether improvements hold up in real engineering environments.
- ## Investigate model behavior and failure modes alongside researchers

  , contributing evaluation or training data and targeted experiments where they can improve the underlying capability.
- ## Contribute directly to core product development

  , working with product engineers to resolve tooling gaps, ship useful improvements and bring field learning into product decisions.
- ## Lead technical discussions and maintain alignment

  across customer, Product and Research teams. Build the domain and product fluency to explain capabilities, limitations and results, and keep ownership, risks and next steps clear.
- ## Turn successful approaches into reusable software, tools and playbooks

  , reducing the effort needed for future engagements and helping customer teams operate what has been built.

##### You might thrive in this role if you

- Bring 5+ years of engineering or technical deployment experience that includes customer-facing work
- Have scoped and delivered complex systems in fast-moving or ambiguous environments
- Write and review production-grade software, and debug unfamiliar systems across code, integrations and runtime behavior.
- Have built or deployed systems powered by LLMs or generative models and understand how model behaviour affects product experience
- Simplify complexity and make fast, sound decisions under pressure
- Communicate clearly with engineers, product teams, and customer stakeholders
- Spot risks early and adjust without slowing down
- Model calm and judgment when the stakes are high
- Have a strong product sense and have contributed towards productizing efforts
- Have hands-on experience with applied machine learning, model evaluation, data quality, experimentation, or model-behavior analysis
- Can turn an ambiguous technical problem into a clear evaluation, a credible baseline, and a reproducible experiment
- Are comfortable learning unfamiliar technical domains and working closely with researchers, product engineers and customer engineers. Experience in semiconductor development, data-center systems or inference engineering is helpful.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.31 Principal Software Engineer, Model Serving Platform (Performance)

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Principal Software Engineer, Model Serving Platform (Performance) |
| 팀/조직 | Core Product & Platform / Core Product & Platform \| API |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-12-09 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/afbb911e-31db-4cfc-959a-87bbe8912f09 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Model Serving Platform team builds the foundational infrastructure that powers AI inference across OpenAI's products, including ChatGPT, Codex, and the OpenAI API.

Our mission is to make model serving exceptionally reliable, fast, and cost-efficient at scale. We own critical infrastructure spanning API services, model serving, request routing, capacity management, and GPU fleet efficiency. We are building a unified platform that abstracts away the complexity of managing model lifecycles, serving inference, and operating infrastructure, allowing product teams to focus on building transformative AI experiences.

Our work sits at the intersection of large-scale distributed systems, performance engineering, and AI infrastructure. Every improvement we make has the potential to meaningfully improve the experiences of billions of users and businesses around the world.

##### About the Role

We're looking for a software engineer to improve performance across the full inference path, from the moment a request reaches the API gateway, through routing and model execution, to the tokens streamed back to the caller. You'll join the Model Serving Platform team and partner with engineers across OpenAI who build and operate each part of that path.

The Responses API is a major focus of this work. Developers and products like Codex depend on it to return the first token quickly and keep the stream responsive. Meeting those expectations means understanding where a request spends time across API services, networking, routing, and inference, including the time it spends waiting between services.

You'll trace slow requests in production, profile Rust services, and work with the teams that own the bottlenecks to design and ship fixes. You'll measure the impact end to end so you can see whether a change gets users their first token sooner, keeps tokens flowing, or brings down tail latency under load.

##### What You'll Do

- ## Drive end-to-end latency improvements:

  Partner with the teams that own the API gateway, API services, networking, request routing, and inference serving to reduce latency along the full request path. Trace requests from ingress through model execution and back to the caller, then ship and measure fixes that shorten time to first token, reduce tail latency, and keep tokens streaming smoothly.
- ## Optimize Rust-based infrastructure:

  Profile, debug, and improve our Rust services, focusing on CPU efficiency, memory usage, concurrency, asynchronous I/O, and networking performance.
- ## Find and eliminate performance bottlenecks:

  Use distributed tracing, profiling, benchmarking, and production telemetry to pinpoint sources of latency across application, middleware, networking, and inference-serving layers.
- ## Make performance measurable:

  Develop benchmarks, instrumentation, and automated regression detection to ensure improvements are sustained as our systems evolve.
- ## Lead performance work across teams:

  Build trust with engineers across product, inference, and infrastructure. Communicate latency, reliability, and cost tradeoffs clearly so you can influence decisions without formal authority. Give teams a shared framework for complex changes by agreeing on a latency target, breaking the work into testable steps, and naming owners to verify gains in production and catch regressions.
- ## Influence architecture:

  Help shape the next generation of OpenAI's model serving infrastructure, ensuring performance and efficiency are first-class design considerations.

##### You Might Thrive in This Role If You

- Have significant experience building, operating, and optimizing high-throughput, low-latency distributed systems in production.
- ## Have strong proficiency in Rust

  , including asynchronous programming, concurrency, memory management, and performance profiling.
- Have a deep understanding of systems fundamentals, including networking, operating systems, CPU scheduling, memory allocation, and I/O.
- Are experienced with performance profiling, distributed tracing, benchmarking, and diagnosing complex latency issues in production.
- Understand tail latency, queueing, caching, backpressure, and the performance implications of distributed-system design decisions.
- Have demonstrated the ability to drive measurable performance improvements, not just identify bottlenecks.
- Enjoy hands-on engineering and are comfortable working across multiple layers of a complex production stack.
- Thrive in ambiguous environments and can independently identify the highest-leverage opportunities for improvement.

##### Bonus Points

- Experience building or optimizing high-performance HTTP servers, API gateways, proxies, or RPC frameworks.
- Experience with Tokio, async Rust, Linux performance tooling, eBPF, or flame graphs.
- Familiarity with AI inference-serving infrastructure and metrics such as time to first token and tokens per second.
- Experience optimizing infrastructure serving millions of users or latency-sensitive enterprise workloads.

### 3.32 Software Engineer, CI/CD & ML Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, CI/CD & ML Infrastructure |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-10-19 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/a5dd77a2-9ab1-4165-98aa-c7bb0260985b |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

You will define and build the CI/CD systems that qualify frontier models and the software stack running on OpenAI’s custom AI accelerators. Your work will make correctness, performance, and stability measurable on every change, from individual commits through production releases.

This role spans model workloads, accelerator software, systems infrastructure, and developer productivity. You will establish scalable CI/CD, GitOps, and monorepo practices; design trustworthy regression and benchmarking pipelines; and partner with model, compiler, kernel, runtime, firmware, and hardware teams to shorten feedback loops without compromising production readiness.

##### In this role, you will:

- Define the model CI strategy for frontier models running on OpenAI custom silicon and integrated accelerator systems.
- Build production CI/CD pipelines for functional regression, performance benchmarking, software stability, and release qualification.
- Design representative test matrices across models, configurations, hardware generations, software components, and deployment environments.
- Create reliable performance baselines, regression detection, bisect and triage workflows, and clear ownership for failures.
- Establish GitOps practices for reproducible configuration, promotion, rollback, auditability, and environment consistency.
- Shape monorepo architecture, dependency management, build and test boundaries, change validation, and developer workflows at scale.
- Develop scalable orchestration, artifact management, caching, scheduling, observability, and capacity controls for accelerator-backed CI.
- Partner with model, compiler, kernel, runtime, firmware, validation, and hardware teams to translate release risks into automated gates.
- Improve CI reliability, speed, debuggability, and cost efficiency while maintaining high confidence in production software.

##### You might thrive in this role if:

- Have built or operated large-scale CI/CD, developer infrastructure, test automation, or production engineering systems.
- Understand modern software delivery practices, including GitOps, release promotion, rollback, reproducibility, and policy-driven automation.
- Have experience designing monorepos, build systems, dependency graphs, test selection, or change-impact analysis.
- Can design regression and performance-benchmarking systems with stable baselines, useful metrics, and actionable failure diagnosis.
- Are proficient in Python, Go, Rust, C++, or another language used to build reliable infrastructure and automation.
- Have worked with distributed systems, schedulers, containers, clusters, or heterogeneous compute infrastructure.
- Can collaborate with model and systems engineers to turn complex accelerator workloads into repeatable production qualification.
- Care deeply about reliability, observability, developer experience, and reducing time from code change to trustworthy signal.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.33 Software Engineer, Compute Foundations

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Compute Foundations |
| 팀/조직 | Scaling / Supercomputing |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-09-16 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/40f2f959-20f8-40ca-8b8c-154b6774193a |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Compute Foundations builds the software that manages OpenAI’s GPU compute infrastructure across sites, data centers, and infrastructure providers, supporting model training and inference. Our systems turn large, heterogeneous fleets of machines into dependable compute for research and products.

We build Kubernetes-based control planes, controllers, services, and APIs that coordinate the lifecycle of machines and clusters. We connect global infrastructure management with the realities of bare-metal systems, giving clients consistent interfaces across differences in hardware, topology, and provider behavior.

##### About the Role

You will build distributed systems that provision, configure, and manage compute throughout its lifecycle. Your work will connect global services and Kubernetes controllers with the systems that bring machines online, update them safely, and recover them when something goes wrong.

This role combines software architecture with an understanding of how machines and data centers work. You might design a lifecycle API, improve controller performance under high concurrency and provider rate limits, or trace a provisioning failure from an API through reconciliation to network boot or host configuration. You will help these systems remain reliable as the fleet expands across sites and generations of GPU hardware.

We value depth in relevant systems and the ability to connect layers. You do not need to arrive as an expert in every component of the stack.

##### In this role, you will:

- Design, build, and operate Kubernetes-based controllers and distributed services that coordinate infrastructure across sites, isolate failures, and scale as GPU capacity grows.
- Define APIs and resource models that let clients request and track lifecycle operations through consistent interfaces across hardware platforms and providers.
- Build provisioning and configuration services that coordinate network boot, hardware management interfaces, and the deployment of firmware, operating-system images, drivers, and host configuration.
- Develop lifecycle management for discovery, allocation, provisioning, upgrades, maintenance, recovery, and decommissioning, integrating with health and validation systems.
- Design reliable reconciliation and recovery through concurrent changes, interrupted operations, and partial failures, with staged rollouts that limit disruption across nodes, racks, and clusters.
- Improve control-plane throughput, API latency, and the time infrastructure takes to reach its desired state, while respecting the limits of site systems and provider APIs.
- Build the software integrations that bring new sites and GPU hardware generations into the platform, partnering with hardware, networking, data-center, and other infrastructure teams.

##### You might thrive in this role if you:

- Have strong software engineering fundamentals and experience designing, implementing, and owning production distributed systems or infrastructure services.
- Have experience developing infrastructure systems that use Kubernetes APIs and reconciliation to manage resources.
- Understand how a bare-metal node moves from power-on to a configured, workload-ready system, with depth in one or more areas such as PXE, DHCP/DNS, baseboard management controllers (BMCs), firmware, Linux, drivers, images, or configuration management.
- Can design reliable APIs and asynchronous workflows, reasoning about concurrency, consistency, idempotency, and failures across service and provider boundaries.
- Can diagnose reliability and performance problems across service, operating-system, and machine boundaries, turning production evidence into lasting software improvements.
- Work effectively across engineering specialties and communicate system behavior and technical tradeoffs clearly.

##### Bonus points if you:

- Have built infrastructure control planes that coordinate operations across multiple sites or regions.
- Have worked with GPU or HPC infrastructure, including topology and shared dependencies across machines, racks, or clusters.
- Have integrated multiple hardware platforms or infrastructure providers into a common service or resource model.

### 3.34 Software Engineer, Compute Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Compute Infrastructure |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco; New York City; Seattle; London, UK (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-08-14 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/ca300a6d-a2a7-4580-aad7-323fbdfee7b1 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team:

Compute Infrastructure builds the platform that turns enormous amounts of compute into a reliable engine for frontier AI. We design, provision, schedule, operate, and optimize the systems that connect accelerators, CPUs, networks, storage, data centers, orchestration software, agent infrastructure, developer tools, and observability into one coherent experience for researchers and product teams.

Our work spans the entire stack: capacity planning and cluster lifecycle, bare-metal automation, distributed systems, Kubernetes and scheduling, deep system optimization, high-performance networking, storage, fleet health, reliability, workload profiling, benchmarking, and the developer experience that lets teams use enormous compute systems with confidence. At this scale, small improvements to communication, scheduling, hardware efficiency, or debugging workflows can compound into meaningful research velocity. We are hiring across Compute Infrastructure rather than for a single narrow team, and we use this opening to match strong engineers to the problems where they can have the most leverage.

##### About the Role

We are looking for engineers who want to build the compute platform behind OpenAI's research and products. You may not be the strongest in low-level systems, high-performance computing, distributed infrastructure, reliability, CaaS, agent infrastructure, developer platforms, tooling, or the user experience around infrastructure. What matters is that you can reason carefully about complex systems, write durable software, and raise the quality and velocity of the people around you.

Depending on your background and interests, you might work close to hardware, close to users, on CaaS and agent infrastructure, or on the control planes and data planes in between. You could help bring new supercomputing capacity online, optimize training workloads from profiler traces and benchmarks, improve NCCL and collective communication behavior, reason about GPUs, NICs, topology, firmware, thermals, and failure modes, or design abstractions that make heterogeneous clusters feel like one coherent platform.

We do not expect every candidate to have worked at every layer. Some engineers will go deep on systems performance, kernel or runtime behavior, large-scale networking protocols, RDMA, NCCL, GPU hardware behavior, benchmarking, scheduling, or hardware reliability; others will make the platform more usable through APIs, tools, workflows, and developer experience. The common thread is strong engineering judgment and excitement about making enormous compute systems faster, more reliable, and easier to use.

This is a general opening for Compute Infrastructure. We will consider candidates for teams across Compute Infrastructure and match you based on your strengths, the problems that motivate you, and where the infrastructure needs are highest.

##### Where you might work

- ## Compute Foundations:

  Build the low-level platform primitives that make heterogeneous hardware, providers, and data centers repeatable, automatable, and operable at scale.
- ## Fleet / Orchestration:

  Turn raw capacity into reliable, efficient clusters and scheduling systems that researchers and product teams can use with minimal friction and great experience.
- ## Core Network Engineering:

  Build and operate the high-performance networking fabrics, protocols, and observability needed for the largest training and serving workloads.
- ## Hardware Health and Observability:

  Detect, diagnose, remediate, and prevent hardware and fleet-health issues so usable compute stays high across providers and accelerator generations.
- ## Storage:

  Build scalable, performant, durable storage abstractions that keep data movement and storage access from becoming a bottleneck to research or products.
- ## Agent Infrastructure:

  Build sandboxed execution infrastructure for agentic workloads across research and production, with strong isolation, reliability, and scale.

##### In this role, you will:

- Build and deeply optimize reliable system software for large-scale compute systems that run some of the world's most demanding AI workloads
- Design and operate infrastructure across accelerators, CPUs, NICs, switches, networking protocols, storage, data centers, cluster orchestration, scheduling, and fleet health
- Profile, benchmark, and optimize training workloads across compute, memory, storage, networking, NCCL and collective communication, and cluster scheduling bottlenecks
- Create hardware-aware automation that makes provisioning, firmware and driver upgrades, incident response, and day-to-day operations faster and less error-prone
- Build CaaS, agent infrastructure, profiling, observability, benchmarking, and platform tools that help researchers, product engineers, and operators launch, debug, and optimize workloads with less friction
- Turn operational lessons into better systems, stronger abstractions, and clearer ownership boundaries across teams
- Collaborate across research, engineering, security, networking, hardware, and data center teams to make compute capacity more capable and easier to use

##### You might thrive in this role if you:

- Have built or operated distributed systems, infrastructure platforms, high-performance computing environments, large-scale networking systems, Kubernetes clusters, developer tools, or production systems with demanding reliability requirements
- Enjoy working across layers of the stack and are comfortable moving between software, hardware, networking, systems performance, reliability, and user needs
- Care about making complex infrastructure understandable, observable, and usable for the people depending on it
- Can diagnose hard problems under real operational pressure while still investing in long-term engineering quality
- Like building leverage for others, whether through APIs, automation, debugging tools, CaaS and agent infrastructure primitives, workflow improvements, or better platform abstractions
- Are motivated by scale, efficiency, reliability, and disciplined measurement through benchmarks, profiles, and production evidence
- Communicate clearly, take ownership, and work well with teams whose constraints and goals differ from your own

##### Qualifications

- Strong software engineering skills and experience building, operating, or improving production infrastructure systems
- Experience in one or more relevant areas such as distributed systems, operating systems, networking protocols, RDMA, NCCL or collective communication, storage, Kubernetes, scheduling, observability, reliability engineering, high-performance computing, GPU infrastructure, CaaS, agent infrastructure, hardware-aware performance optimization, benchmarking, developer experience, or infrastructure tooling
- Ability to debug complex system behavior across software, hardware, networking, and workload layers, then turn findings into robust improvements
- Comfort with ambiguity, strong ownership, and a bias toward practical, durable solutions
- Interest in working on infrastructure that directly enables frontier AI research and product impact

### 3.35 Software Engineer, Developer Productivity - Inference Runtime

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Developer Productivity - Inference Runtime |
| 팀/조직 | Scaling / Runtime |
| 근무지 | San Francisco; Seattle (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-05-10 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/9d48e2e6-41a9-4a90-8b3b-6cc960e95c2f |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

We’re hiring a Developer Productivity engineer to support OpenAI’s Inference Runtime teams. These teams own the systems responsible for serving models reliably, efficiently, and safely across Codex, ChatGPT, API, and internal research workloads. We’re hiring a Developer Productivity Engineer to help scale the engineering systems, safeguards, and developer workflows that enable our teams to move quickly without compromising reliability or performance.

This role sits at the intersection of developer experience, CI/CD infrastructure, release engineering, production readiness, and inference systems reliability. You’ll work on the tooling and operational foundations that support model launches, inference optimizations, cloud provider integrations, and large-scale deployments across a rapidly evolving inference stack.

##### About the Role

We’re looking for an autonomous, high-ownership engineer who cares deeply about making other engineers faster, safer, and more confident.

A major focus of this role will be improving the tooling and infrastructure around deploy gates for inference engine images. These systems help ensure that every image released to production and research is correct, numerically sound, free of regressions, and performant across key metrics like time-to-first-token (TTFT) and time-between-tokens (TBT).

You’ll help harden the systems that catch issues before they reach production, reduce noise from flaky or infrastructure-related test failures, and improve automation around triage, ownership, debugging, and escalation when failures occur. You’ll also work on improving observability, rollout safety, release automation, and developer self-service tooling across a rapidly evolving inference stack.

This is not generic internal tools work. The systems you build directly impact OpenAI’s ability to support new model launches, safely ship inference optimizations to the world, onboard new infrastructure providers, and operate one of the largest and most performance-sensitive inference platforms in the world.

In this role, you will:

- Improve systems that ensure inference engine releases are correct, performant, and regression-free by evolving tooling and infrastructure for deploy gate validation
- Bring rigor to release, validation, branching, and deployment processes across the inference stack
- Improve canary, async, and large-scale validation workflows for inference systems
- Harden CI, testing, and validation infrastructure so failures are actionable and trustworthy
- Reduce noisy or flaky failures caused by infrastructure instability, GPU scheduling, or test environment issues
- Build automation for failure triage, ownership detection, debugging, and escalation
- Partner closely with inference teams, research developer productivity, engine acceleration, and infrastructure teams to improve release quality and rollout safety
- Reduce developer friction in testing, debugging, and release workflows so engineers can move faster with confidence

##### You might thrive in this role if:

- You have strong experience with CI/CD systems, testing infrastructure, release tooling, developer productivity, or large-scale build and validation systems
- You are excited by high-impact infrastructure where small regressions in correctness, latency, or reliability meaningfully affect production systems
- You care about building systems engineers can trust, not just systems that technically function
- You have strong developer empathy and enjoy improving workflows, reducing friction, and making engineers more effective
- You demonstrate high ownership and proactively identify problems, drive improvements, and follow issues through resolution
- You are comfortable working in Python-heavy environments and debugging complex distributed systems
- You enjoy building automation that reduces manual triage, improves signal quality, and scales operational effectiveness
- You are comfortable operating in ambiguous areas without a fully predefined roadmap
- You enjoy partnering closely with engineers to understand workflows, pain points, and operational challenges
- You are pragmatic, collaborative, and motivated by helping teams move faster with more confidence
- You are excited to learn about large-scale inference systems, even if you have not worked directly on inference before

Python experience is highly relevant, as much of the current deploy gate and validation infrastructure is Python-based. C++ experience is helpful, especially for working near inference engine code, CI build issues, or performance-sensitive systems, but it is not required.

Prior inference experience is not required.

The ideal candidate is someone with strong instincts around developer productivity, testing, release engineering, and automation who is excited to apply those skills in a deeply impactful inference environment. We’re looking for someone who is technically curious, comfortable navigating ambiguous, cross-functional operational problems, and is motivated to improve the reliability, safety, and developer experience of large-scale production infrastructure.

### 3.36 Software Engineer, Fleet Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Fleet Infrastructure |
| 팀/조직 | Scaling / Fleet Clusters |
| 근무지 | San Francisco; New York City |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2025-02-13 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/a58add97-1968-4d5c-b504-ab62bea12df3 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

This role will support the fleet infrastructure team at OpenAI. The fleet team focuses on running the world’s largest, most reliable, and frictionless GPU fleet to support OpenAI’s general purpose model training and deployment. Work on this team ranges from

- Maximizing GPUs doing useful work by building user-friendly scheduling and quota systems
- Running a reliable and low maintenance platform by building push-button automation for kubernetes cluster provisioning and upgrades
- Supporting research workflows with service frameworks and deployment systems
- Ensuring fast model startup times though high performance snapshot delivery across blob storage down to hardware caching
- Much more!

##### About the Role

As an engineer within Fleet infrastructure, you will design, write, deploy, and operate infrastructure systems for model deployment and training on one of the world’s largest GPU fleet. The scale is immense, the timelines are tight, and the organization is moving fast; this is an opportunity to shape a critical system in support of OpenAI's mission to advance AI capabilities responsibly.

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- Design, implement and operate components of our compute fleet including job scheduling, cluster management, snapshot delivery, and CI/CD systems.
- Interface with researchers and product teams to understand workload requirements
- Collaborate with hardware, infrastructure, and business teams to provide a high utilization and high reliability service

##### You might thrive in this role if you:

- Have experience with hyperscale compute systems
- Possess strong programming skills
- Have experience working in public clouds (especially Azure)
- Have experience working in Kubernetes
- Execution focused mentality paired with a rigorous focus on user requirements
- As a bonus, have an understanding of AI/ML workloads

### 3.37 Software Engineer, Fleet Management

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Fleet Management |
| 팀/조직 | Scaling / Fleet Clusters |
| 근무지 | San Francisco; New York City |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2025-11-19 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/7809102e-e82a-4678-bf7c-221de8acc0d6 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

The Fleet team at OpenAI supports the computing environment that powers our cutting-edge research and product development. We oversee large-scale systems that span data centers, GPUs, networking, and more, ensuring high availability, performance, and efficiency. Our work enables OpenAI’s models to operate seamlessly at scale, supporting both internal research and external products like ChatGPT. We prioritize safety, reliability, and responsible AI deployment over unchecked growth.

##### About the Role

The Software Engineer, Operating Systems & Orchestration will focus on building systems to manage hardware, configurations, vendors, and the people interacting with our infrastructure. You will design and develop solutions that integrate individual nodes and servers into unified clusters, directly contributing to advancing AI research by streamlining the overall research user experience. This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- Design and build systems to manage both cloud and bare-metal fleets at scale.
- Develop tools that integrate low-level hardware metrics with high-level job scheduling and cluster management algorithms.
- Leverage LLMs to coordinate vendor operations and optimize infrastructure workflows.
- Automate infrastructure processes, reducing repetitive toil and improving system reliability.
- Collaborate with hardware, infrastructure, and research teams to ensure seamless integration across the stack.
- Continuously improve tools, automation, processes, and documentation to enhance operational efficiency.

##### You might thrive in this role if you:

- Have strong software engineering skills with experience in large-scale infrastructure environments.
- Possess broad knowledge of cluster-level systems (e.g., Kubernetes, CI/CD pipelines, Terraform, cloud providers).
- Have deep expertise in server-level systems (e.g., systems, containerization, Chef, Linux kernels, firmware management, host routing).
- Are passionate about optimizing the performance and reliability of large compute fleets.
- Thrive in dynamic environments and are eager to solve complex infrastructure challenges.
- Value automation, efficiency, and continuous improvement in everything you build.

### 3.38 Software Engineer, Frontier Systems - Power Management

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Frontier Systems - Power Management |
| 팀/조직 | Scaling / Frontiers Clusters |
| 근무지 | San Francisco |
| 경력 요건 | 7+ years of software engineering experience with a focus on solving large-scale, system-level challenges |
| 고용형태 | FullTime |
| 게시일 | 2024-10-31 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/633d5574-92e4-4327-9783-7ea831223dea |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Frontier Systems team at OpenAI builds, launches, and supports the largest supercomputers in the world that OpenAI uses for its most cutting edge model training.

We take data center designs, turn them into real, working systems and build any software needed for running large-scale frontier model trainings.

Our mission is to bring up, stabilize and keep these hyperscale supercomputers reliable and efficient during the training of the frontier models.

##### About the Role

As a Software Engineer on the Frontier Systems team focused on power management, you will work on critical infrastructure to support cutting-edge research. With large-scale supercomputers consuming substantial amounts of power, managing this efficiently is key to maximizing computational capacity.  This role is critical to ensuring that our cutting-edge research supercomputing infrastructure runs smoothly, while maintaining reliability and grid-level power stability.

Our team empowers strong engineers with a high degree of autonomy and ownership, as well as ability to effect change. This role will require a keen focus on system-level comprehensive investigations and the development of automated solutions. We want people who go deep on problems, investigate as thoroughly as possible, and build automation for detection and remediation at scale.

##### In this role, you will:

- Develop and implement system-level and software-level solutions to optimize power usage in large-scale supercomputers, ensuring efficient and reliable operations.
- Build automation to monitor power consumption patterns during training workloads and design algorithms to stabilize these fluctuations, preventing issues with grid reliability.
- Work with researchers and engineers to design tools for real-time monitoring, detection, and remediation of power-related hardware and system faults.
- Collaborate cross-functionally to translate complex electrical system requirements into code, while driving continuous improvements in power management solutions.
- Drive the development of power throttling mechanisms at the IT system level to dynamically adjust power usage based on workload demands and infrastructure limitations.
- Collaborate with hardware design teams to integrate system-level power control requirements into IT hardware design, ensuring seamless coordination between software-driven power management and hardware capabilities.

##### You might thrive in this role if you have:

- 7+ years of software engineering experience with a focus on solving large-scale, system-level challenges.
- Strong proficiency in Python and familiarity with automation and scripting tools (e.g., shell scripting).
- Experience with distributed systems to efficiently aggregate and analyze streaming data.
- Knowledge of electrical engineering concepts including digital signal processing, power systems, Fast Fourier Transforms, or related areas.
- Experience in system-level investigations and development of automated solutions to address power management, fault detection, and remediation.
- Strong analytical skills and the ability to dig into noisy data (experience with SQL, PromQL, Pandas, etc.).
- Comfort working with both hardware and software teams to solve multidisciplinary problems.

##### Bonus points if you have:

- Deep expertise with the power characteristics of synchronous workloads (as seen in supercomputing or model training environments).
- Knowledge of power control requirements in IT hardware design, with the ability to drive cross-functional collaboration to integrate power management features into hardware systems effectively.
- Working knowledge of control system fundamentals and how physical systems respond to control strategies.

### 3.39 Software Engineer, GPU Infrastructure - HPC

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, GPU Infrastructure - HPC |
| 팀/조직 | Scaling / Fleet Clusters |
| 근무지 | San Francisco; New York City |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-02-05 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/f58cb1eb-9642-4a4d-a14d-d7a57d583a11 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the team

The Fleet team at OpenAI supports the computing environment that powers our cutting-edge research and product development. We oversee large-scale systems that span data centers, GPUs, networking, and more, ensuring high availability, performance, and efficiency. Our work enables OpenAI’s models to operate seamlessly at scale, supporting both internal research and external products like ChatGPT. We prioritize safety, reliability, and responsible AI deployment over unchecked growth.

##### About the role

As a software engineer on the Fleet High Performance Computing (HPC) team, you will be responsible for the reliability and uptime of all of OpenAI’s compute fleet.  Minimizing hardware failure is key to research training progress and stable services, as even a single hardware hiccup can cause significant disruptions. With increasingly large supercomputers, the stakes continue to rise.

Being at the forefront of technology means that we are often the pioneers in troubleshooting these state-of-the-art systems at scale. This is a unique opportunity to work with cutting-edge technologies and devise innovative solutions to maintain the health and efficiency of our supercomputing infrastructure.

Our team empowers strong engineers with a high degree of autonomy and ownership, as well as ability to effect change. This role will require a keen focus on system-level comprehensive investigations and the development of automated solutions. We want people who go deep on problems, investigate as thoroughly as possible, and build automation for detection and remediation at scale.

##### In this role, you will:

- Build and maintain automation systems for provisioning and managing server fleets.
- Develop tools to monitor server health, performance, and lifecycle events.
- Collaborate with clusters, networking, and infrastructure teams.
- Partner with external operators to ensure a high level of quality.
- Identify and fix performance bottlenecks and inefficiencies.
- Continuously improve automation to reduce manual work.

##### You might thrive in this role if you have:

- Experience managing large-scale server environments.
- A balance of strengths in building and operationalizing.
- Proficiency in Python, Go, or similar languages.
- Strong Linux, networking, and server hardware knowledge.
- Comfort digging into noisy data with SQL, PromQL, and Pandas or any other tool.

**Prior hardware expertise is not required for this role.**

##### Bonus Skills:

- Experience with low level details of hardware components, protocols, and associated Linux tooling (e.g., PCIe, Infiniband, networking, power management, kernel perf tuning)
- Knowledge of hardware management protocols (e.g., IPMI, Redfish).
- High-performance computing (HPC) or distributed systems experience.
- Prior experience developing, managing, or designing hardware.
- Familiarity with monitoring tools (e.g., Prometheus, Grafana).

### 3.40 Software Engineer, Inference Services - Multicloud

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Inference Services - Multicloud |
| 팀/조직 | Scaling / Inference |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-12-03 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/1fcff8ac-eb85-47f9-9206-62937dcb1f3b |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Our Inference team brings OpenAI’s most capable research and technology to the world through our products. We empower consumers, enterprise and developers alike to use and access our state-of-the-art AI models, allowing them to do things that they’ve never been able to before.

Within Inference Services, our team brings OpenAI models to customers on third-party clouds, including AWS and Google Cloud. We focus on making inference fast, efficient, and reliable as we scale across cloud environments.

##### About the Role

We are looking for an infrastructure engineer with deep expertise in both distributed systems and performance engineering who enjoys solving problems across complex production environments. You’ll work across the inference stack and partner closely with internal teams and cloud providers to deliver high-performance, highly available model serving.

Large-scale infrastructure experience is essential. Direct experience with LLM inference, AWS, or Google Cloud is valuable, but not required. Direct experience with Trainiums and TPUs is also valuable, but not required.

##### In this role, you will:

- Build and improve the infrastructure that serves OpenAI models across multiple cloud environments.
- Investigate performance and reliability issues across cluster networking, GPU capacity, load balancing, and inference engines.
- Work directly with cloud partners and internal stakeholders to define problems, make technical decisions, and drive solutions to production.
- Develop new systems that improve latency, throughput, efficiency, and availability.
- Build observability and debugging tools to identify bottlenecks, understand system behavior, and address sources of instability.
- Help systems scale reliably as demand grows, balancing immediate operational needs with longer-term engineering improvements.

##### You might thrive in this role if you:

- Have deep experience designing, building, and debugging distributed systems, including reasoning about correctness, failure modes, and scaling under load.
- Can coordinate technical work across teams, vendors, and stakeholders, communicating clearly and keeping complex efforts moving.
- Have strong performance engineering skills, including isolating bottlenecks, measuring latency and throughput, and evaluating the tradeoffs of optimizations.
- Own problems end-to-end and are willing to learn unfamiliar parts of the stack to get the job done.
- Thrive in ambiguity, independently identifying important problems and developing solutions from first principles.
- Have experience evolving production systems through significant growth in scale and complexity.
- Are comfortable investigating issues that cross software, networking, and hardware boundaries.
- Have experience with model inference, GPU infrastructure, AWS, or Google Cloud—or are excited to develop that expertise.
- Experience developing, optimizing, or operating workloads on AWS Trainium or Google TPUs is a plus, but not required.
- Have a humble attitude, an eagerness to help your colleagues, and a desire to make the team succeed.

### 3.41 Tech Lead, Deployment & Operations — Custom Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Tech Lead, Deployment & Operations — Custom Infrastructure |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 8+ years of engineering experience in hardware systems, infrastructure, data center deployment, production operations, systems engineering, silicon bring-up,... |
| 고용형태 | FullTime |
| 게시일 | 2026-05-16 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/7b05d54f-c4ef-4677-bb05-f69288f585d8 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We are seeking a Technical Lead to lead deployment and operations for OpenAI’s Silicon & Systems team. This person will become the Directly-Responsible Individual responsible for bringing OpenAI’s custom silicon and associated systems into data center environments, ensuring successful deployment, bring-up, validation, operational readiness, and ongoing reliability at scale.

This role sits at the intersection of silicon, systems, infrastructure, data center operations, and software. You will lead a team focused on taking new hardware platforms from lab validation into production data center deployment. You will be responsible for building the operational processes, technical workflows, tooling, and cross-functional alignment required to deploy and operate custom AI hardware reliably in OpenAI’s supercomputing infrastructure.

The ideal candidate is both a strong leader and a deeply technical operator. You should be comfortable staying close to the technical details of hardware bring-up, fleet deployment, debugging, system validation, data center integration, and production operations. This role requires strong execution, excellent cross-functional judgment, and the ability to drive clarity in ambiguous, fast-moving environments.

##### In this role, you will:

- Lead a team responsible for deployment and operations of OpenAI’s custom silicon and systems in data center environments
- Own the path from hardware bring-up and validation through production deployment, operational readiness, and sustained fleet support
- Partner closely with silicon, systems, software, infrastructure, networking, data center, supply chain, and external partner teams to ensure successful deployment at scale
- Define deployment processes, operational playbooks, technical readiness criteria, escalation paths, and reliability practices for new hardware platforms
- Drive cross-functional execution across lab bring-up, rack/system integration, data center deployment, fleet monitoring, debugging, and issue resolution
- Stay hands-on technically through architecture reviews, deployment planning, failure analysis, operational debugging, and critical system-level decision-making
- Identify gaps in tooling, observability, automation, validation coverage, and operational processes, and build plans to close them
- Establish clear metrics for deployment readiness, reliability, performance, maintainability, and operational health
- Build a strong engineering culture grounded in ownership, technical rigor, operational excellence, and high-velocity execution
- Ensure OpenAI’s custom hardware platforms can be deployed and operated reliably, repeatably, and safely at scale
- Be a contributor and technical driver for the architecture and design of future ML systems

##### You might thrive in this role if you:

- Enjoy mentoring and developing engineers while staying deeply engaged in technical execution
- Are excited by the challenge of bringing new custom hardware platforms into real-world production data center environments
- Can operate across silicon, systems, software, infrastructure, and data center operations
- Are comfortable leading through ambiguity, especially when the hardware, tooling, and operational model are still being built
- Have strong judgment around deployment sequencing, technical risk, operational readiness, and when to escalate
- Communicate clearly across technical and operational teams, and can align stakeholders through complex deployment and production issues
- Care deeply about building practical systems, tools, and processes that work reliably at scale
- Have a bias toward ownership and are comfortable jumping into urgent technical issues when needed

##### Qualifications

- 8+ years of engineering experience in hardware systems, infrastructure, data center deployment, production operations, systems engineering, silicon bring-up, or related technical domains
- Strong technical depth in one or more of: hardware deployment, data center operations, rack-scale systems, silicon bring-up, systems validation, fleet operations, reliability engineering, infrastructure automation, or hardware/software integration
- Experience bringing complex hardware systems from development or validation into production environments
- Experience working closely with silicon, systems, software, infrastructure, networking, or data center teams
- Experience with deployment planning, operational readiness, incident response, debugging, and root-cause analysis for production systems
- Experience building tooling, automation, observability, or operational processes that improve deployment quality and fleet reliability
- Demonstrated ability to hire, develop, and lead senior technical talent
- Ability to move fluidly between people leadership, technical strategy, and hands-on operational problem solving
- Strong written and verbal communication skills, especially in high-urgency, cross-functional technical environments
- Experience working in fast-moving environments

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.42 Training Performance Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Training Performance Engineer |
| 팀/조직 | Scaling / Runtime |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2025-10-16 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/6eb386ac-9056-4795-aa79-a27e105faf5c |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Training Runtime designs the core distributed machine-learning training runtime that powers everything from early research experiments to frontier-scale model runs. With a dual mandate to accelerate researchers and enable frontier scale, we’re building a unified, modular runtime that meets researchers where they are and moves with them up the scaling curve.

Our work focuses on three pillars: high-performance, asynchronous, zero-copy tensor and optimizer-state-aware data movement; performant, high-uptime, fault-tolerant training frameworks (training loop, state management, resilient checkpointing, deterministic orchestration, and observability); and distributed process management for long-lived, job-specific and user-provided processes.

We integrate proven large-scale capabilities into a composable, developer-facing runtime so teams can iterate quickly and run reliably at any scale, partnering closely with model-stack, research, and platform teams. Success for us is measured by raising both training throughput (how fast models train) and researcher throughput (how fast ideas become experiments and products).

##### About the Role

As a Training Performance Engineer, you’ll drive efficiency improvements across our distributed training stack. You’ll analyze large-scale training runs, identify utilization gaps, and design optimizations that push the boundaries of throughput and uptime. This role blends deep systems understanding with practical performance engineering — analyzing GPU kernel performance, collective communication throughput, investigating I/O bottlenecks, and sharding our models so we can train them at massive scale.

You’ll help ensure that our clusters are running at peak performance, enabling OpenAI to train larger, more capable models with the same compute budget.

This role is based in San Francisco, CA. We use a hybrid work model of three days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- Profile end-to-end training runs to identify performance bottlenecks across compute, communication, and storage.
- Optimize GPU utilization and throughput for large-scale distributed model training.
- Collaborate with runtime and systems engineers to improve kernel efficiency, scheduling, and collective communication performance.
- Implement model graph transforms to improve end to end throughput.
- Build tooling to monitor and visualize MFU, throughput, and uptime across clusters.
- Partner with researchers to ensure new model architectures scale efficiently during pre-training.
- Contribute to infrastructure decisions that improve reliability and efficiency of large training jobs.

##### You might thrive in this role if you:

- Love optimizing performance and digging into systems to understand how every layer interacts.
- Have strong programming skills in Python and C++ (Rust or CUDA a plus).
- Have experience running distributed training jobs on multi-GPU systems or HPC clusters.
- Enjoy debugging complex distributed systems and measuring efficiency rigorously.
- Have exposure to frameworks like PyTorch, JAX, or TensorFlow and an understanding of how large-scale training loops are built.
- Are comfortable collaborating across teams and translating raw profiling data into practical engineering improvements.

##### Nice to have:

- Familiarity with NCCL, MPI, or UCX communication libraries.
- Experience with large-scale data loading and checkpointing systems.
- Prior work on training runtime, distributed scheduling, or ML compiler optimization.

### 3.43 Electrical Engineer, PCBA Test Infrastructure, Robotics

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Electrical Engineer, PCBA Test Infrastructure, Robotics |
| 팀/조직 | Robotics / Robotics |
| 근무지 | San Francisco (OnSite) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-10-22 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/83939922-2a95-4cc0-b8ff-e1b15ed5254b |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Our Robotics team is focused on unlocking general-purpose robotics and pushing towards AGI-level intelligence in dynamic, real-world settings. Working across the entire model stack, we integrate cutting-edge hardware and software to explore a broad range of robotic form factors. We strive to seamlessly blend high-level AI capabilities with the constraints of physical systems to improve peoples’ lives.

##### About the Role

We are seeking an Electrical Engineer for a senior individual-contributor role leading printed circuit board assembly (PCBA) test infrastructure for advanced robotic systems. You will independently turn evolving requirements into working test stations, make technical tradeoffs, and own delivery from architecture and circuit design through validation, deployment, and reliable operation.

This role combines development-lab work with deployment at contract manufacturers. You will develop electrical test systems for board bring-up, programming, functional test, and characterization, partnering with mechanical, firmware, software, manufacturing, and reliability teams to carry validated stations from prototypes into repeat builds.

This role is based in San Francisco, CA, and requires in-person presence 4 days a week. Travel to contract-manufacturer sites is part of the role, with timing based on build and deployment needs.

##### In this role, you will:

- Own PCBA test-station architecture, including device-under-test interfaces, programmable power, electronic loads, signal routing, instrumentation, and protection.
- Translate board requirements and likely failure modes into test coverage, measurement methods, and pass/fail criteria. Partner with board designers on design for test, test-point access, programming interfaces, and diagnostics.
- Design and bring up fixture interface boards, switching circuits, harnesses, and connectors. Release schematics, PCB layouts, wiring diagrams, bills of materials, and interface definitions.
- Integrate oscilloscopes, meters, power supplies, loads, and data acquisition hardware; validate calibration, timing, accuracy, and repeatability across stations and board revisions.
- Develop and debug programming and communications interfaces such as JTAG/SWD, UART, SPI, I²C, CAN, and Ethernet as required by the board. Diagnose power, signal-integrity, grounding, and contact problems.
- Design and validate current limiting, power sequencing, ESD protection, interlocks, and fault recovery appropriate to the hardware under test.
- Partner with mechanical engineers on probe access, connector mating, board support, cooling, and serviceability. Work with firmware and software partners to define interfaces and integrate test stations with shared software.
- Write, debug, and maintain test code for instrument control, board programming, automated sequences, diagnostics, and result logging. Collaborate with software partners on reusable frameworks, code reviews, and reliable releases.
- Establish station commissioning, calibration, maintenance, and configuration control. Track board identity and revision, firmware version, test limits, and station configuration with each result.
- Use reference boards, independent measurements, and deliberate fault checks to distinguish board failures from fixture or software errors. Improve test coverage, false-failure rate, cycle time, and station uptime.
- Own test-station deployment and acceptance at contract manufacturers, including station correlation, build support, operator training, and troubleshooting. Release configurations and documentation that keep lab and factory results consistent.

##### You might thrive in this role if you:

- Have strong intuition for analog and digital circuits, power delivery, electronics debugging, and reliable measurement.
- Move comfortably from architecture and circuit design to soldering, probing, scripting, and troubleshooting in the lab.
- Care about grounding, shielding, contact quality, calibration, and evidence that a test detects the faults it is intended to find.
- Take ownership from prototype through reliable daily operation, balancing rapid iteration with clear documentation and maintainable test systems.

##### Required qualifications

- Demonstrated ability to independently deliver significant electronics test-system projects from ambiguous requirements through working hardware, validation, and sustained use.
- Hands-on capability in circuit and fixture-interface design, schematic interpretation, board bring-up, power delivery, signal switching, and instrument integration.
- Ability to independently debug PCBAs and test hardware using oscilloscopes, meters, logic analyzers, and systematic root-cause investigation.
- Ability to write, debug, and maintain code that interfaces with real hardware in Python or a comparable language, including instrument control, sequencing, error handling, and structured result logging.
- Practical understanding of grounding, signal integrity, calibration, measurement uncertainty, ESD controls, power sequencing, and electrical protection.
- Ability to release clear test and hardware documentation, coordinate across engineering disciplines, and support hands-on deployment and troubleshooting at contract manufacturers.

##### Preferred qualifications

- Degree in Electrical Engineering, Computer Engineering, Mechatronics, or a related field, or equivalent practical experience.
- Prior PCBA functional-test or automated-test-equipment experience, including design for test, test coverage, fixture correlation, and new-product builds at contract manufacturers.
- Experience with embedded programming, diagnostic firmware, and board interfaces such as JTAG/SWD, UART, SPI, I²C, CAN, or Ethernet.
- Experience with PCB design tools, shared test-automation frameworks, production data systems, or robotics hardware.

##### What success looks like

- Commission a reusable PCBA test station with documented coverage, acceptance criteria, and traceable results; deploy and validate a reproducible configuration at a contract manufacturer.
- Demonstrate measurement repeatability and intended fault detection using reference boards, independent measurements, and known-fault cases. Track false failures, cycle time, and uptime against agreed improvement targets.
- Release hardware documentation, versioned test code, commissioning checks, and troubleshooting procedures that enable lab and contract-manufacturer teams to reproduce, operate, and maintain the station

### 3.44 Hardware Engineer, Test

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Hardware Engineer, Test |
| 팀/조직 | Scaling / Scaling |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | Have at least 10 years of industry experience, including experience testing or supporting hardware design teams for datacenter applications |
| 고용형태 | FullTime |
| 게시일 | 2026-08-27 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/d33eec12-e0c3-48a0-bb54-35d1e7aa9ee1 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team:

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### In this role you will:

- As a Hardware Test Engineer, you will work on Machine Learning/AI hardware system projects to craft the solutions for current and future data center deployments.
- You will bring a strong understanding of hardware system testing, excellent project management skills, and the ability to collaborate across multiple teams to ensure efficient lab operations.
- You will be responsible for designing, implementing, and executing comprehensive test plans that ensure the reliability, performance, and scalability of our supercomputing hardware systems. You will develop detailed test plans and methodologies tailored to hardware components, including processors, memory modules, custom accelerators and interconnects.
- You will collaborate with hardware design, manufacturing, firmware teams and vendors to identify, analyze, and resolve issues affecting hardware, power, thermal and high-speed interconnects. You will perform in-depth debugging on the hardware system

  - Excellent analytical skills to diagnose hardware issues, troubleshoot problems, and propose solutions. Ability to interpret complex test data, identify trends, and draw meaningful conclusions.
  - High-speed links, with a focus on SerDes (Serializer/Deserializer) technology to assess signal integrity, error rates, and overall link performance.
- You will collaborate with the lab manager to maintain the equipment and hardware systems, including oscilloscopes, thermal test chambers, liquid cooling systems, and other measurement devices.
- You will utilize advanced diagnostic and measurement tools to capture performance metrics and analyze system behavior. You will develop and maintain automation scripts to streamline testing processes. Proficiency in Python, Bash and test automation frameworks to develop automated test scripts is highly desired.
- Effective communication to clearly document test results, report defects, and collaborate with cross-functional teams.

##### You might thrive in this role if you:

- Have at least 10 years of industry experience, including experience testing or supporting hardware design teams for datacenter applications
- Proven experience in hardware testing and validation, with hands-on experience with oscilloscopes, power supplies, analyzers, and other test instruments.
- Have a strong understanding of electrical, power and thermal testing methodologies.
- Have expertise with protocol of common interfaces such as SPI, I2C, USB, DDRx, and have experience characterizing and verifying compliance of Datacenter Ethernet interfaces.
- Hands-on experience with high-speed electrical and thermal test equipment such as oscilloscopes, VNA, TDR, thermal cameras, heat sinks, and test chambers.
- Experience in using Cadence Allegro and automation / scripting.
- Have a strong bias toward action, and won’t take no for an answer.
- Have experience and good knowledge of system testing from xPUs, board, rack level to data center level
- Have a strong intrinsic desire to learn and fill in missing skills; and an equally strong talent for sharing that information clearly and concisely with others.
- Are comfortable with ambiguity and rapidly changing conditions.
- Have excellent analytical, problem-solving, and troubleshooting skills.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.45 Hardware Operations Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Hardware Operations Engineer |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco; Seattle; US - Remote (Hybrid) |
| 경력 요건 | 8+ years of experience supporting large-scale datacenter hardware infrastructure, with experience in a senior technician, sustaining engineering, or hardware... |
| 고용형태 | FullTime |
| 게시일 | 2026-06-20 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/b9a4a809-a965-4dbe-aeef-6ce1593903dd |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI, in close collaboration with our capital partners, is building the world’s most advanced AI infrastructure ecosystem. Our Industrial Compute organization develops and deploys large-scale AI campuses designed to support the next generation of frontier model training and inference workloads.

The Hardware Operations team is responsible for ensuring the reliability, availability, and lifecycle health of OpenAI’s compute infrastructure. We partner closely with Data Center Operations, Fleet Health Engineering, Manufacturing, Network Infrastructure, Capacity Planning, and our infrastructure partners to maintain world-class operational performance across rapidly expanding AI environments.

As we scale globally, we are building the operational frameworks, reliability standards, and sustaining engineering practices required to support thousands of GPUs and servers across multiple campuses.

##### About the Role

We are seeking a Hardware Operations Engineer to serve as the technical authority for hardware reliability and fleet health at one of OpenAI’s flagship AI campuses.

This role operates at the intersection of hardware operations, sustaining engineering, and fleet reliability. You will partner closely with Cloud Service Provider operations teams, OpenAI fleet-health engineers, hardware engineering teams, and OEM vendors to identify, diagnose, and resolve hardware issues affecting production systems.

Beyond day-to-day operational support, you will drive root cause investigations, reliability improvement initiatives, lifecycle management programs, and operational readiness efforts. You will help establish hardware maintenance standards, operational procedures, and best practices that scale across future OpenAI infrastructure deployments.

The ideal candidate combines deep hands-on datacenter hardware expertise with strong troubleshooting, failure analysis, and cross-functional leadership skills.

**Candidates must be able to travel onsite to our data centers as needed.**

##### Key Responsibilities

- Drive technical triage and resolution of complex hardware failures impacting production systems.
- Partner with Fleet Health Engineering to investigate recurring hardware issues, identify failure patterns, and improve fleet reliability.
- Lead root cause analysis (RCA) efforts for critical hardware incidents and develop corrective and preventive action plans.
- Collaborate with Cloud Service Provider operations teams and OEM vendors to coordinate repairs, replacements, upgrades, and hardware lifecycle activities.
- Establish and continuously improve hardware maintenance procedures, operational runbooks, and troubleshooting standards.
- Analyze hardware failure trends and operational metrics to identify reliability risks and improvement opportunities.
- Support new hardware introductions, validation activities, and production readiness reviews.
- Coordinate spare parts strategy and inventory planning with supply chain and site teams.
- Partner with Hardware Engineering, Manufacturing, and Infrastructure teams to provide field feedback that improves future platform designs.
- Develop scalable operational standards and best practices that can be deployed across future Stargate campuses.
- Mentor on-site technicians and partner teams on advanced troubleshooting methodologies and hardware operational excellence.

##### Qualifications

- 8+ years of experience supporting large-scale datacenter hardware infrastructure, with experience in a senior technician, sustaining engineering, or hardware operations leadership role.
- Deep expertise with server platforms, GPU systems, storage infrastructure, rack integration, and datacenter hardware architecture.
- Strong experience diagnosing complex hardware failures and leading repair efforts in production environments.
- Experience conducting root cause analysis and driving long-term corrective actions.
- Strong understanding of hardware reliability engineering principles and fleet-health management.
- Proven ability to partner effectively across engineering, operations, manufacturing, and vendor organizations.
- Comfortable operating independently in high-priority production environments with significant operational responsibility.
- Excellent written and verbal communication skills with the ability to influence technical and operational decisions.
- Experience developing operational processes, maintenance standards, and technical documentation.
- Ability to travel occasionally to support new campus deployments and operational readiness activities.

##### Preferred Skills

- Experience supporting large-scale GPU clusters or AI/ML infrastructure environments.
- Familiarity with fleet health systems, telemetry platforms, and hardware monitoring tools.
- Ability to identify appropriate data and perform detailed analysis to support all elements of this role, including dashboard development
- Experience with failure analysis methodologies such as FRACAS, RCCA, 5-Why, Fishbone, or FMEA.
- Knowledge of Linux system administration and hardware validation workflows.
- Experience supporting hyperscale datacenter operations or HPC environments.
- Familiarity with server manufacturing, rack integration, and NPI-to-sustaining transitions.
- Industry certifications such as CompTIA Server+, OEM hardware certifications, or equivalent experience.
- Experience applying Environmental Health and Safety (EHS) practices in mission-critical datacenter environments.

### 3.46 Manufacturing Test Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Manufacturing Test Engineer |
| 팀/조직 | Scaling / Hardware |
| 근무지 | Singapore (Hybrid) |
| 경력 요건 | 5+ years of experience in manufacturing test engineering, product test, NPI test development, or related hardware test roles |
| 고용형태 | FullTime |
| 게시일 | 2026-06-05 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/94172ebc-2219-40b4-ae04-c10be0fd2158 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team:

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

**About the Role**

We are seeking a Manufacturing Test Engineer to own and drive manufacturing test strategy, development, and execution for complex AI hardware systems. This role will define and implement test coverage across the product lifecycle, including ICT, functional circuit test, tray-level functional test, and system manufacturing test.

You will work closely with hardware design engineering, diagnostic/software teams, manufacturing engineering, quality, and external system integrators and suppliers to translate product requirements into robust, scalable, and production-ready test solutions. You will also play a key role in reviewing test data, debugging failures, improving yield, and ensuring manufacturing test readiness from early development through volume production.

##### In This Role, You Will:

- Define and drive the manufacturing test strategy for boards, trays, and system-level hardware assemblies across EVT, DVT, PVT, and production ramp.
- Develop and manage test coverage for:

  - ICT / structural test
  - FCT / board-level functional test
  - Tray-level functional and integration test
  - System-level manufacturing and bring-up test
- Partner closely with electrical engineering, system engineering, and diagnostic/software teams to define test requirements, review manufacturing test scripts and diagnostics, validate failure isolation needs, debug hooks, logging, and production screening strategies.
- Translate engineering requirements into practical, scalable manufacturing test plans that balance coverage matrices; review and approve EVT/DVT/PVT and production test plans, pass/fail criteria and release gates while balancing coverage, test time, debug efficiency, cost, and production throughput.
- Collaborate with system integrators, JDMs, contract manufacturers, and equipment vendors to implement and qualify test stations, fixtures, automation, software, equipment configurations, calibration plans, operator procedures, golden-unit correlation and production workflows.
- Review and analyze manufacturing test results, test logs, diagnostic outputs, yield trends, failure paretos, false-failure rates, and station correlation data to identify gaps and drive corrective actions.
- Lead or support debug of manufacturing test failures, working cross-functionally to determine whether issues stem from design, process, fixture, software, component, or operator variation.
- Drive continuous improvement of test processes, including coverage expansion, cycle-time reduction, parallelization opportunities, power & cooling efficiency optimization, station reliability, data quality, and test escape prevention.
- Ensure manufacturing test readiness for new product introduction, including test specifications, validation plans, GR&R/correlation studies, station acceptance, and production release criteria.
- Help establish scalable standards and best practices for manufacturing test development across OpenAI’s rapidly growing hardware portfolio.

##### You Might Thrive in This Role If You:

- Have experience developing and deploying manufacturing test solutions for complex electronics, servers, networking systems, or high-performance compute hardware.
- Understand board-level and system-level test methodologies, including ICT, boundary scan, functional test, burn-in, stress test, and production diagnostics.
- Are comfortable working across both engineering development and factory execution, and can bridge the gap between design intent and production implementation.
- Have strong hands-on debugging skills and can use test data, BMC/Host logs, diagnostic logs, power & thermal telemetry, schematics, and lab measurements to identify root causes efficiently and drive corrective action.
- Communicate clearly with internal teams and external partners, especially when aligning on requirements, debugging ambiguous issues, and driving closure under schedule pressure.
- Enjoy operating in a fast-moving, high-ownership environment with significant ambiguity and high expectations for execution.

##### Qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Manufacturing Engineering, or a related technical field, or equivalent practical experience.
- 5+ years of experience in manufacturing test engineering, product test, NPI test development, or related hardware test roles.
- Experience with one or more of the following on servers and/or AI Accelerators:

  - ICT or structural board test
  - Board-level functional test development
  - Tray, chassis, or system-level manufacturing test
  - Production diagnostics and debug workflows
  - Test fixture, rack, or station development
- Experience working with contract manufacturers, JDMs, system integrators, or test equipment vendors to deploy and sustain production test solutions.
- Strong analytical and problem-solving skills, with experience reviewing test data, yield, failure trends, and manufacturing metrics.
- Ability to work cross-functionally with hardware engineering, diagnostics/software, manufacturing, quality, and supplier teams.

##### Preferred Qualifications

- Experience with server and AI accelerators plus networking, power, or data center hardware systems.
- Experience reviewing or developing manufacturing test automation, Python/Bash or similar scripts, Linux-based diagnostics, data pipelines, CI/release controls, and test software frameworks used in factory environments.
- Experience supporting high-volume production ramps and factory bring-up in Asia or other global manufacturing environments.
- Knowledge of DFT principles and how design decisions influence testability, debug, and production yield.
- Experience with failure analysis, root-cause investigations, and corrective action processes in a manufacturing environment.

### 3.47 Software Engineer, Hardware Health

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Hardware Health |
| 팀/조직 | Scaling / Frontiers Clusters |
| 근무지 | San Francisco |
| 경력 요건 | 7+ years of industry experience in software or infrastructure engineering |
| 고용형태 | FullTime |
| 게시일 | 2026-05-11 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/d7efc55b-2fde-4d3f-ae34-2e467f02a57c |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

The Hardware Health and Observability team owns the end-to-end health lifecycle of OpenAI’s global compute fleet.

Our mission is to maximize healthy, usable compute across accelerator vendors, generations, cloud providers, and regions through reliable health signals, automated remediation, and scalable operational tooling.

We build the systems that observe, detect, remediate, and verify hardware issues across GPUs, CPUs, networking, and platform infrastructure, enabling frontier model training and inference workloads to run reliably at hyperscale. We are the last line of defense for the success of OAI’s production and research workloads.

##### About the Role

On the Hardware Health and Observability team, you’ll build critical infrastructure that keeps OpenAI’s largest compute clusters healthy and operational at scale.

Even small numbers of unhealthy systems can impact large-scale training and inference workloads. This team focuses on minimizing downtime, improving fleet efficiency, and ensuring compute resources remain continuously available to researchers and product teams.

Engineers on this team own problems end-to-end, from defining health signals and debugging failures to building automated remediation systems that operate across millions of GPUs globally.

In this role, you will:

- Define and maintain health signals across GPUs, CPUs, networking, and platform infrastructure.
- Build and evolve health checks that detect, remediate, and verify failures at scale.
- Ensure critical health checks execute with minimal latency to maximize workload uptime.
- Investigate hardware failures and system-level issues across large-scale compute environments.
- Own node lifecycle workflows including drain, quarantine, repair, RMA, and return-to-service processes.
- Build automation and tooling that enables global cluster management with minimal manual intervention.
- Partner with workload, reliability, and provider teams to integrate health signals into training and inference systems.

##### You might thrive in this role if you have:

- 7+ years of industry experience in software or infrastructure engineering.
- Strong proficiency with Python and shell scripting.
- Experience building large-scale distributed systems or infrastructure platforms.
- Comfort digging into noisy operational data using SQL, PromQL, or similar tooling.
- Experience building reproducible analyses and operational tooling.
- Strong systems debugging and operational instincts with an ownership mindset.

##### Bonus if you have:

- Experience with low-level hardware systems and Linux tooling (e.g. PCIe, InfiniBand, RoCE, networking, power management, kernel performance tuning, FW/SW debugging).
- Experience operating or debugging large-scale GPU or accelerator clusters.
- Expertise in network operations, observability, or systems telemetry.
- Experience with automated remediation systems or fleet lifecycle management.
- Experience improving reliability, utilization, or workload uptime in distributed compute environments.

### 3.48 Software Engineer, Manufacturing Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Manufacturing Infrastructure |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in system software, platform software, hardware diagnosti... |
| 고용형태 | FullTime |
| 게시일 | 2026-09-16 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/3b08148d-085e-4835-9934-1b7f60e0fdce |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We're seeking a Software Engineer to join our First-Party Hardware team. In this role, you will design, build, integrate, and validate the software used to manufacture, qualify, and deliver our hardware from the factory.

You will work across the stack to create the infrastructure that runs internally and externally to coordinate all aspects of the production process. You will create the critical tools and procedures to execute, capture, process, and present the data resulting from the end to end assembly and validation of our hardware across multiple vendors and sites.

This role is hands-on and high-ownership. You will work closely across teams both internal and external to define the standards that will be used across our products to ensure the velocity and quality of our 1P hardware. You will own the implementation, deployment, and output of these systems as well their continued maintenance and SLAs.

Location: San Francisco, CA (Hybrid: 3 days/week onsite). Relocation assistance available.

##### In this role, you will:

- Design, develop, and maintain the software infrastructure for manufacturing process execution and data export.
- Own integration across internal customers and vendor systems and processes.
- Build and maintain the CI, release, and delivery pipeline of tooling to external partners.
- Build and maintain internal systems to ingest, process, deliver, and visualize critical data for internal teams and systems.
- Build system health monitoring, telemetry, remote diagnostics, and recovery paths that make manufacturing failures traceable and actionable.
- Develop automation frameworks and monitoring for board bring-up, rack bring-up, qualification, manufacturing readiness, deployment readiness, and long-term reliability.
- Package engineering releases into manufacturing-ready software recipes: images, versions, logs, limits, remediation mapping, provisioning hooks, secure artifact handling, and traceable data export.
- Debug complex production issues spanning hardware, firmware, kernel, services, networking, power, thermals, boot, provisioning, manufacturing, test, and cloud services.
- Partner with hardware, firmware, security, networking, infrastructure, manufacturing, operations, and external engineering teams to define software contracts, unblock bring-up, and drive issues to closure.
- Produce durable architecture notes, runbooks, validation records, and decision documents that help OpenAI and partner teams reproduce, operate, and improve the platform.

##### You might thrive in this role if you have:

- 7+ years of hands-on experience, or exceptional accomplishments demonstrating equivalent expertise, in system software, platform software, hardware diagnostics, and cloud infrastructure.
- Strong programming skills in C, C++, Rust or similar systems languages, with experience building reliable software for real hardware.
- Familiarity with scripting in languages such as shell and python as used in automation systems.
- Familiarity with Linux-based hardware platforms, OpenBMC, Redfish, firmware update systems, kernel drivers, and fleet management software.
- Demonstrated ability to debug live hardware using logs, packet captures, firmware traces, bus captures, lab hosts, BMC journals, Linux tooling, and carefully controlled experiments.
- Experience with hardware bring-up, manufacturing or qualification testing, system diagnostics, release validation, or deployment of high-performance compute, accelerator, server, networking, storage, or embedded platforms.
- Ability to reason across software, firmware, hardware, manufacturing, and operations boundaries, and to turn ambiguous problems into clear requirements, designs, tests, and decisions.
- Proven track record working with external vendors, manufacturing partners, or partner engineering teams to define deliverables, review technical work, and drive issues to closure.
- Familiarity with platform security topics such as secure boot, firmware signing, device provisioning, attestation, certificate handling, trusted update flows, or access-control design is a plus.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.49 Software Engineer, Workload Validation

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, Workload Validation |
| 팀/조직 | Scaling / Workload |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-12-02 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/e9cf36bb-7663-4dd7-a3a4-f18628bb4703 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Workload brings together world-class engineers building the software behind OpenAI’s frontier models. Our systems power training runs across hundreds of thousands of GPUs.

##### About the Role

Build the systems that let our training stack improve itself. You’ll work directly with some of OpenAI’s strongest systems engineers to make changes to deep learning code fast, verifiable, and increasingly autonomous.

This is a greenfield systems-building role. You’ll own the architecture connecting correctness checks, performance measurements, compute scheduling, and agents that investigate and repair failures. This feedback loop is a foundation for a recursively self-improving stack.

Getting deep learning code right is hard. Numerical changes, concurrency bugs, and noisy measurements can hide serious problems. We need someone who understands the whole system and cares deeply about the details that make its results trustworthy.

##### In this role, you will:

- Design and build a shared system for validating and improving frontier training software.
- Connect fast checks, async workloads, and frontier-scale validation into useful evidence about correctness and performance.
- Build agents that investigate failures, identify causes, verify fixes, and know when to escalate.
- Solve scheduling, compilation, and resource-allocation problems to get more useful work from every GPU.
- Turn failures and human investigations into reusable evaluations that make our agents better.
- Work closely with engineers, write code, and own the system from architecture through daily use.

##### You might thrive in this role if you:

- Have built and owned complex distributed systems that people rely on.
- Combine deep technical judgment with an instinct for what users actually need.
- Obsess over details: trace surprising results, question assumptions, and verify that a fix addresses the real problem.
- Understand performance bottlenecks and can reason carefully from noisy measurements.
- Use coding agents ambitiously while holding their work to a high standard.
- Can lead engineers across teams while remaining an active builder.

Experience with GPUs, ML systems, compilers, numerical correctness, or performance engineering is valuable. Strong experience in adjacent systems is welcome.

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

### 3.50 Systems Test Engineer, End-to-End Validation | Consumer Devices

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Systems Test Engineer, End-to-End Validation \| Consumer Devices |
| 팀/조직 | Consumer Devices / Software |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-19 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.ashbyhq.com/openai/393b88d7-1fbc-466a-9108-a7c1bafeb8d8 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI Consumer Devices is building the next generation of products that bring powerful AI into people’s everyday lives. Guided by OpenAI’s mission to ensure AGI benefits all of humanity, our team combines world-class researchers, engineers, designers, and operators who care deeply about creating useful, intuitive, and responsible technology. You’ll have the opportunity to work alongside exceptional people on ambitious, zero-to-one challenges at the intersection of hardware, software, and AI. This is a chance to help define an entirely new category of products—and shape how people experience AI in the future.

The Systems Integration team is critical in this mission, turning complex hardware-software development into reliable product signals. We validate complete device experiences across software, cloud services, connectivity, accessories, and real-world operating environments, combining hands-on system testing, structured test development, hardware-in-the-loop environments, diagnostics, and automation to uncover issues that component-level testing alone cannot reveal.

##### About the Role

As a **Systems Test Engineer, End-to-End Validation**, you will design and execute end-to-end testing for complex device experiences spanning hardware, software, connectivity, cloud services, and accessories. You’ll translate product behavior and real-world use cases into structured, reproducible test procedures and build test environments that allow failures to be reliably reproduced and diagnosed.

You’ll also identify opportunities to automate repetitive or high-value scenarios, working with engineers to turn complex manual workflows into scalable validation systems. Because this is a new category of devices, you’ll have the opportunity to build the end-to-end validation foundation early—shaping test coverage, environments, and workflows from prototype through launch.

We’re looking for someone who combines strong systems thinking, hands-on testing skills, technical curiosity, and a rigorous approach to reproducing and diagnosing failures across multiple components.

This role is based in San Francisco, CA. We use a hybrid work model of four days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- ## Design end-to-end test coverage:

  Develop structured test plans and reproducible procedures for user journeys, realistic usage patterns, edge cases, degraded conditions, and failure scenarios across devices, services, connectivity, and accessories.
- ## Build and operate complex test environments:

  Maintain setups involving devices, servers, networks, accounts, peripherals, accessories, and controlled environmental conditions; prepare devices and environments for release validation, execute test campaigns, track results, and communicate risks and blocking issues.
- ## Reproduce failures and diagnose systems:

  Reproduce complex failures, isolate contributing components, collect logs and telemetry, and provide engineers with clear reproduction steps and supporting evidence.
- ## Automate high-value scenarios:

  Identify repeatable manual workflows that benefit from automation and develop or partner on tooling for device control, setup, measurement, data collection, and test execution.
- ## Strengthen regression coverage:

  Convert field issues, production failures, and previously discovered bugs into repeatable regression tests and maintain coverage across product releases.
- ## Partner across teams:

  Work with embedded, systems, cloud, hardware, QA, and product teams to understand system behavior, improve testability, and close gaps in validation coverage.

##### Minimum Qualifications

- Experience with system-level, integration, end-to-end, or validation testing for complex hardware-software products.
- Skill in translating loosely defined product behavior into clear, repeatable, and measurable test procedures.
- Experience testing systems that span devices, networks, backend services, mobile applications, or connected accessories.

##### You might thrive in this role if you:

- Enjoy hands-on debugging and can methodically isolate failures across hardware, firmware, software, connectivity, and cloud services.
- Are comfortable working with logs, diagnostics, command-line tools, network tools, and device configuration utilities.
- Have experience automating tests or test setups using Python or similar scripting tools, while recognizing when manual testing provides better coverage.
- Understand how to create reliable test environments with controlled setup, configuration, preconditions, expected results, and recovery procedures.
- Are comfortable working across engineering disciplines and communicating complex failures with clear evidence and reproducible steps.

### 3.51 Hardware Design Engineer, AI for Chip Design

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Hardware Design Engineer, AI for Chip Design |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-12-04 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.ashbyhq.com/openai/5d258f2f-6031-477d-b49c-aabd9e4ca443 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Infra Optimize team brings chip designers and AI researchers together to help engineers build better chips and shorten design cycles. We work directly with semiconductor teams to understand where AI can make the biggest difference in chip design and verification.

We explore how models can help engineers compare design options, catch issues earlier, and improve power, performance, and area (PPA). We test these ideas on real designs using the same tools and checks that hardware teams rely on.

##### About the Role

We’re hiring a Hardware Design Engineer with hands-on experience in digital ASIC front-end design, SOC integration or architecture. You’ll work with external partners to understand their design constraints and with AI researchers to decide which problems our models should tackle next.

Your hardware judgment will shape both the experiment and the decision that follows. If a model finds a smaller implementation of a block, does it still meet timing once integrated? Would you recommend it to the team taking the chip to tape-out? You’ll bring the chip-design expertise and can learn the AI side alongside our researchers.

##### In this role, you will:

- Lead technical work with hardware partners, from choosing a block and defining success to reviewing results with the engineers who own the design.
- Turn design and architecture problems into experiments with clear baselines and tests that catch incorrect model outputs.
- Review model-generated RTL, investigate failures using simulation or formal checks, and assess whether PPA gains hold up in the partner’s design flow.
- Identify opportunities beyond RTL optimization, such as helping engineers find bugs or explore alternative microarchitectures.

##### You might thrive in this role if you:

- Have taken digital ASIC designs through multiple tape-outs, with direct responsibility for designing or architecting front-end logic.
- Can trace a block’s intended behavior from the specification to the RTL and explain how you’d test it for corner cases.
- Understand the broader ASIC flow and can spot when an improvement to one block creates a problem elsewhere in the chip.
- Enjoy working through design trade-offs with partner engineers and explaining them to researchers who are new to hardware.

##### Nice to Have

- Experience with microarchitecture, design verification, or system-on-chip (SoC) design.
- Familiarity with synthesis, place and route, timing analysis, or physical design.
- Experience leading a technical project with a semiconductor partner or customer.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.52 ML Silicon Performance Lead

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | ML Silicon Performance Lead |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-03 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.ashbyhq.com/openai/67c8b37d-f856-4edf-adb7-1a5b0d07f6b3 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team:

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role:

We’re looking for an ML Silicon Performance Lead to drive hardware/software co-design for our silicon architecture. You will work across models, kernels, compilers, and silicon to shape how ML workloads map to hardware—and how the hardware should evolve to support them. Your work will connect model and workload requirements with compute, memory, and specialized acceleration capabilities to maximize performance, efficiency, and scalability across current and future generations of AI silicon.

You’ll partner closely with ML research, compiler, and silicon architecture teams to jointly develop software approaches and hardware capabilities. From kernel mapping and quantization to new data structures and specialized IP, you’ll evaluate hardware and software tradeoffs to improve performance, efficiency, and utilization across large-scale AI workloads. Through performance modeling, simulation, and hands-on optimization, you’ll guide architectural decisions and validate improvements on representative workloads.

##### In this role, you will:

- Drive hardware/software co-design across ML research, compiler, and silicon teams, jointly shaping kernel implementations and hardware capabilities to meet workload performance and efficiency goals.
- Partner with ML research to translate model and workload needs into kernel performance targets and compute, memory capacity, and bandwidth requirements, feeding hardware constraints and opportunities back into model and algorithm choices.
- Map and optimize ML kernels for architecture, using insights from data movement, memory hierarchy, and execution efficiency to guide both software improvements and hardware design.
- Co-design support for new data structures and quantization formats across kernels, compilers, and silicon, balancing model quality, numerical behavior, performance, power, and implementation cost.
- Define and help develop specialized acceleration IP, working with compiler and silicon partners to determine the right division of functionality across software, instructions, and dedicated hardware.
- Drive ML performance modeling and simulation with the compiler team to compare hardware/software design options, expose bottlenecks, and quantify end-to-end benefits on representative workloads.
- Partner with the Silicon Architecture lead and silicon team to specify and validate new IP, using kernel and simulation results to refine requirements and prioritize architectural improvements.

##### You might thrive in this role if you:

- Have deep experience with ML accelerator architecture and how compute resources, memory systems, and data movement shape workload performance.
- Can translate model-level behavior into concrete kernel requirements and hardware design decisions.
- Have built or used accelerator performance models and simulators, and know how to validate their assumptions and interpret their limitations.
- Have hands-on experience optimizing ML kernels, including identifying bottlenecks and improving utilization, locality, and execution efficiency.
- Understand quantization and numerical formats, including their implications for model quality, memory bandwidth, compute efficiency, and hardware support.
- Have experience with hardware/software co-design and can reason about whether a capability belongs in a kernel, compiler, instruction set, or dedicated hardware.
- Work effectively across research, compiler, and silicon teams, bringing clarity to ambiguous requirements and building alignment through technical evidence.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.53 Performance Modeling Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Performance Modeling Engineer |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco; Seattle (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-04-20 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.ashbyhq.com/openai/19fc3e36-3bf3-4a7c-b65f-498d89220436 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops system and infrastructure solutions designed for the unique demands of advanced AI workloads. We work closely with architecture, infrastructure, and vendor teams to evaluate system performance and guide critical design decisions.

Our team focuses on building and applying performance modeling frameworks to understand system behavior, quantify tradeoffs, and inform next-generation infrastructure design.

##### About the Role

We are seeking Performance Modeling Engineers to develop and apply modeling tools that evaluate AI system performance and inform architectural decisions.

In this role, you will work closely with the Performance Modeling Lead and partner teams to analyze system behavior, run simulations or analytical models, and help quantify tradeoffs across compute, memory, networking, and storage. You will contribute to building modeling frameworks and applying them to real-world questions that impact system design and vendor decisions.

This role is well-suited for engineers with strong software or modeling backgrounds who are interested in developing deeper expertise in system architecture and AI infrastructure.

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance.

##### Key Responsibilities

- Develop and maintain performance modeling tools and frameworks.
- Build models to evaluate system behavior across:

  - compute, memory, and interconnect subsystems
  - distributed system scaling and bottlenecks.
- Run simulations and analytical models to support architectural tradeoff analysis.
- Collaborate with performance modeling lead and system architects to answer forward-looking design questions.
- Analyze and interpret modeling outputs, translating results into actionable insights.
- Validate models against real system measurements and workload behavior.
- Contribute to improving modeling fidelity, usability, and scalability.

##### Qualifications

- Strong software engineering or modeling background (e.g., simulation, systems modeling, or performance analysis).
- Familiarity with system architecture fundamentals (compute, memory, networking).
- Experience with programming and building technical tools or frameworks.
- Ability to reason about performance bottlenecks and scaling behavior.
- Strong analytical skills and comfort working with quantitative models.
- Ability to collaborate across teams and learn new system domains quickly.

##### Preferred Skills

- Exposure to AI/ML workloads or distributed systems.
- Experience with simulation tools, performance modeling, or systems analysis.
- Familiarity with data center infrastructure or large-scale systems.
- Experience working with performance data, benchmarking, or profiling tools.
- Interest in system architecture and hardware/software co-design.

### 3.54 Performance Modeling Lead

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Performance Modeling Lead |
| 팀/조직 | Scaling / Compute |
| 근무지 | San Francisco; Seattle (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-04-20 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.ashbyhq.com/openai/f2293c9f-d036-4198-a268-3dad738c8d19 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops system and infrastructure solutions designed for the unique demands of advanced AI workloads. We work closely with research, software, and external hardware partners to shape the next generation of AI systems, from silicon through full-scale deployments.

Our team focuses on understanding and optimizing performance across the full system stack—ensuring that architectural decisions are grounded in rigorous, quantitative analysis of real-world workloads.

##### About the Role

We are seeking a Performance Modeling Lead to build and lead a small, high-impact team responsible for answering forward-looking architectural questions across AI infrastructure systems.

You will develop modeling frameworks and methodologies to evaluate system-level tradeoffs and guide key design decisions. Your work will directly influence reference architectures, vendor designs, and long-term infrastructure strategy.

This role sits at the intersection of AI workloads, system architecture, and quantitative modeling, and requires strong technical judgment, ownership, and the ability to translate complex analysis into clear, actionable guidance.

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance.

##### Key Responsibilities

- Build and own a performance modeling framework/toolchain to evaluate AI systems across multiple levels of abstraction.
- Analyze and quantify architectural tradeoffs across compute, memory, networking, storage, and system topology.
- Develop performance models to guide decisions on:

  - scale-up vs. scale-out architectures
  - interconnect and network design
  - memory hierarchy and system balance.
- Translate modeling outputs into clear recommendations for internal teams and external hardware vendors.
- Influence reference designs and vendor roadmaps through data-driven insights.
- Partner closely with machine learning, systems, and hardware teams to understand workload characteristics and requirements.
- Lead and grow a small team (2–3 engineers), setting technical direction and maintaining high standards for modeling rigor.
- Continuously improve modeling fidelity by validating against real system behavior and measurements.

##### Qualifications

- Have experience owning or building performance modeling frameworks used to drive real system design decisions.
- Have deep knowledge of AI/ML workloads, including training and/or inference at scale.
- Understand system-level tradeoffs across compute, memory, and networking in large-scale distributed systems.
- Are comfortable working across abstraction layers—from workload behavior to hardware implementation.
- Have experience using modeling (analytical or simulation) to inform architectural decisions.
- Can operate in ambiguous problem spaces and turn open-ended questions into structured analysis.
- Communicate clearly and influence both internal teams and external partners.

##### Preferred Skills

- Experience working with hardware vendors (ODM/JDM, silicon, networking).
- Background in data center infrastructure or hyperscale systems.
- Familiarity with accelerators (GPUs/ASICs) and interconnects (e.g., NVLink, InfiniBand, Ethernet).
- Experience influencing hardware roadmaps or reference architectures.
- Prior experience leading or mentoring engineers.

### 3.55 Research Engineer, AI for Chip Design

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Research Engineer, AI for Chip Design |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-09-11 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.ashbyhq.com/openai/bd2b8228-bb0f-42e0-94bd-c853cdd56140 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI develops models that can reason through complex problems and hardware designed for the demands of advanced AI. AI for Chips connects these efforts: applying increasingly capable AI systems to the work of semiconductor engineering.

Our goal is to help engineers develop better chips and shorten design cycles. This work brings research, model training, and hardware expertise together to build tools that engineers can use on real designs, with correctness and measurable performance at the center.

##### About the Role

We’re hiring a Research Engineer to help OpenAI models solve chip-design problems through reinforcement learning, tool use, and evaluation.

You’ll own experiments from the initial idea through implementation and analysis. That means building environments and evaluations, running training, investigating failures, and using the results to decide what to try next. You’ll also build the software needed to make those experiments reliable and reproducible.

We value strong coding fundamentals, careful experimental judgment, and the ability to make progress independently. Prior chip-design experience is helpful, but you can learn the domain alongside the team’s hardware specialists.

##### In this role, you will:

- Build RL environments and evaluations for tasks such as RTL generation, design verification, and physical design optimization.
- Develop and test approaches that help models use chip-design tools and improve power, performance, and area while preserving correctness.
- Design experiments, establish baselines, and measure whether improvements hold up on new tasks and designs.
- Investigate failures across model behavior, rewards, evaluation tools, and experiment infrastructure.
- Improve iteration speed through better tooling, faster evaluations, and proxy rewards that reflect the outcomes we care about.
- Turn successful experiments into reusable research code and training workflows, working closely with researchers and engineers.

##### You might thrive in this role if you:

- Have strong programming and debugging skills and a track record of turning technical ideas into working software.
- Experience with reinforcement learning, model evaluations, post-training, or other applied ML research.
- Experience building tool-using agents, reward functions, or automated evaluation systems.
- Can form clear hypotheses, design useful experiments, and distinguish meaningful results from noise or evaluation errors.
- Work independently on ambiguous problems and make practical decisions about what to build or test next.
- Stay close to the implementation and can explain what you built, what failed, and what you learned.
- Communicate progress clearly and collaborate well with people across research, software, and hardware.
- Care about developing safe, beneficial AI.

##### Nice to have:

- Familiarity with experiment orchestration, distributed training, or research infrastructure.
- Experience with RTL, Verilog/SystemVerilog, EDA tools, formal verification, or chip-design automation.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.56 Software Engineer, AI for Chip Design

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Software Engineer, AI for Chip Design |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-09-08 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.ashbyhq.com/openai/56d541d3-02b5-44d8-b40b-4df72cdd0405 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI develops models that can reason through complex problems and hardware designed for the demands of advanced AI. AI for Chips connects these efforts: applying increasingly capable AI systems to the work of semiconductor engineering.

Our goal is to help engineers develop better chips and shorten design cycles. This work brings research, model training, and hardware expertise together to build tools that engineers can use on real designs, with correctness and measurable performance at the center.

##### About the Role

We’re hiring a Software Engineer to build the research infrastructure and tooling that help OpenAI models design silicon. You’ll turn chip-design workflows into reliable environments for reinforcement learning and evaluation, and make it easier for researchers to run experiments and iterate on new ideas.

You’ll move between software engineering, tool integration, and open research problems. We value strong coding fundamentals, clear technical judgment, and independent execution. Prior chip-design experience is helpful, but you can learn the domain alongside the team’s hardware specialists.

##### In this role, you will:

- Build and maintain infrastructure for reinforcement learning environments, evaluations, and long-running experiments.
- Integrate electronic design automation (EDA) tools into workflows for RTL generation, verification, and physical design optimization.
- Improve experiment reliability, reproducibility, observability, and performance; debug failures across tools, services, and infrastructure.
- Develop tooling and model harnesses that let researchers test ideas quickly and measure correctness and power, performance, and area (PPA).
- Collaborate with researchers and engineers to turn successful experiments into reusable systems and training workflows.
- Own ambiguous projects end to end, communicate progress, and use results to guide the next iteration.

##### You might thrive in this role if you:

- Have strong software engineering fundamentals, with experience designing, implementing, and debugging reliable systems.
- Can work across a stack, investigate unfamiliar failures, and make practical tradeoffs between speed, correctness, and maintainability.
- Have independently delivered substantial software projects and can explain your technical decisions and their impact.
- Are comfortable working with researchers on evolving requirements and turning open-ended problems into working software.
- Are interested in learning how reinforcement learning and chip-design tools fit together.
- Care about developing safe, beneficial AI.

##### Nice to have:

- Experience with research infrastructure, distributed systems, experiment orchestration, or ML tooling.
- Familiarity with reinforcement learning, model evaluations, or training workflows.
- Experience with Python, containerized tools, and reproducible development environments.
- Experience with RTL, Verilog/SystemVerilog, EDA tools, formal verification, or chip-design automation.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.57 RTL Design Engineer – Interconnect & Network Datapath

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | RTL Design Engineer – Interconnect & Network Datapath |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-12-09 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://jobs.ashbyhq.com/openai/6cf91ff5-a811-435c-bf93-f3d958896599 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We are looking for a highly experienced, hands-on RTL engineer with deep packet-networking and interconnect expertise to own critical on- and off-chip communication components for our custom AI accelerator platform.

You will drive the microarchitecture and RTL implementation of scalable on-chip fabrics connecting high-bandwidth compute, memory, and I/O subsystems, as well as purpose-built off-chip interfaces and protocols that enable custom computing at scale. The ideal candidate has recently owned production RTL for networking or packet-switched datapaths such as Ethernet switches, NICs, SmartNICs, network accelerators, RDMA/RoCE systems, NoCs, or custom scale-up/scale-out fabrics.

This is a senior engineering role with broad technical ownership and substantial direct RTL work. You will drive designs from requirements and performance analysis through microarchitecture, SystemVerilog implementation, verification closure, physical design convergence, silicon bring-up, and production readiness. You will also plan and oversee the work of junior engineers and help develop productive engineering relationships with external partners.

##### In this role, you will:

- Own the microarchitecture, RTL design, and delivery of major packet-based interconnect and networking components, including NoC fabrics, switches, routers, bridges, protocol adapters, arbiters, queues, schedulers, buffers, and traffic-management logic.
- Design mechanisms for routing, arbitration, ordering, flow control, congestion management, quality of service, packet scheduling, buffering, and performance monitoring.
- Develop on-chip and off-chip interfaces, protocol bridges, and custom networking protocols or protocol extensions for scale-up and scale-out systems.
- Perform substantial direct microarchitecture, SystemVerilog coding, simulation, and debug work.
- Collaborate with architecture and performance teams to analyze traffic patterns, identify bottlenecks, and optimize latency, bandwidth, fairness, and utilization under realistic workloads.
- Work with verification teams to develop coverage plans, assertions, stress scenarios, and debug strategies for highly concurrent packet and fabric behavior.
- Partner with physical design teams on floorplan-aware design, pipeline strategy, timing closure, power, area, and physical congestion.
- Collaborate with firmware, software, validation, and post-silicon teams through bring-up and production readiness.
- Drive third-party engagements involving networking, interface protocols, and silicon IP while maintaining design quality and execution accountability.
- Provide technical leadership through architecture and design reviews, documentation, mentoring, and reusable RTL methodologies.

##### You might thrive in this role if you have:

- Extensive industry experience with recent, hands-on ownership of complex networking, packet-processing, or packet-switched interconnect RTL.
- Demonstrated networking expertise in one or more of the following: Ethernet switching, NIC/SmartNIC/DPU datapaths, network accelerators, RDMA/RoCE, InfiniBand, traffic management, or custom scale-up/scale-out transports.
- Deep expertise in Verilog/SystemVerilog and the development of clean, parameterized, production-quality RTL.
- A strong record of owning major RTL blocks or SoC subsystems from requirements and microarchitecture through tape-out and silicon bring-up.
- Experience designing queues, arbiters, schedulers, buffers, routing logic, virtual channels, credit-based flow control, congestion management, quality of service, ordering, or deadlock-avoidance mechanisms.
- Experience with relevant on-chip, chip-to-chip, or host interfaces such as AXI, CHI, CXL, PCIe, or Ethernet, alongside deeper networking or packet-datapath expertise.
- Experience designing custom networking protocols, protocol extensions, or hardware datapaths for large-scale RDMA/RoCE, HPC, or AI systems.
- Strong familiarity with RTL development and signoff flows, including lint, CDC/RDC, synthesis, formal verification, static timing analysis, power analysis, and design-for-test considerations.
- Experience collaborating with architecture, verification, physical design, firmware, performance, and post-silicon teams to deliver complex silicon.
- Strong judgment when balancing performance, power, area, schedule, verification risk, and physical implementation constraints.
- The ability to provide technical direction, mentor engineers, and drive alignment while remaining actively involved in RTL design and debugging.
- A passion for reducing complexity and improving engineering leverage through automation and pragmatic design.

##### Preferred Qualifications

- Experience designing packet-switched interconnect or networking datapaths for AI accelerators, GPUs, CPUs, HPC systems, NICs/SmartNICs, switch ASICs, or large-scale datacenter silicon.
- Experience addressing virtualization, isolation, RAS, telemetry, security, or memory-consistency requirements within complex networking or interconnect subsystems.
- Experience with network or NoC performance modeling, traffic simulation, emulation, FPGA prototyping, or post-silicon traffic and performance analysis.
- Experience leading architecture or RTL delivery for first-generation networking or interconnect IP in rapidly evolving silicon programs.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.58 RTL Design Engineer, Networking / NoC

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | RTL Design Engineer, Networking / NoC |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-10 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://jobs.ashbyhq.com/openai/ead83ff6-7a58-43dd-b7da-b85e7ddd679c |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. The team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We’re looking for an RTL Design Engineer to help design and develop next-generation AI accelerator silicon. In this role, you'll work across architecture, microarchitecture, and RTL implementation, translating complex system and performance requirements into efficient, scalable hardware designs.

You'll collaborate closely with silicon architects, hardware and software engineers, verification, and physical design teams to co-design hardware solutions optimized for demanding AI workloads. This is a hands-on engineering role with opportunities to influence architectural decisions, drive microarchitecture development, and own RTL design from early concept through implementation and integration.

We're particularly interested in engineers with experience in Network-on-Chip (NoC), networking, interconnect architectures, or high-performance data movement, though the role encompasses broader RTL design and hardware co-design challenges.

##### In this role, you will:

- Design and implement high-performance RTL for next-generation AI accelerator silicon, from microarchitecture definition through implementation and integration.
- Collaborate with architecture and software teams to translate system-level requirements into efficient hardware microarchitectures.
- Drive hardware/software co-design efforts to optimize performance, power, area, and scalability for AI workloads.
- Develop and optimize RTL for complex datapaths, control logic, interconnects, and other critical silicon subsystems.
- Evaluate architectural and microarchitectural tradeoffs across bandwidth, latency, throughput, and resource utilization.
- Partner with design verification and formal verification teams to ensure functional correctness, develop verification strategies, and debug complex design issues.
- Work closely with physical design teams to optimize RTL for synthesis, timing closure, power, and area.
- Contribute to architecture reviews, design specifications, and cross-functional discussions to influence future silicon designs.
- Support block-level and SoC-level integration, debugging, and performance optimization.

##### You might thrive in this role if you:

- Have strong hands-on experience with ASIC RTL design and microarchitecture development using SystemVerilog or Verilog.
- Have experience designing and implementing complex digital hardware blocks, from architecture and specification through RTL development and verification.
- Understand hardware architecture and microarchitecture tradeoffs, including performance, power, area, latency, and throughput.
- Have experience collaborating across architecture, software, verification, and physical design teams to develop optimized hardware solutions.
- Can reason about complex hardware systems, identify performance bottlenecks, and translate architectural requirements into efficient RTL implementations.
- Have experience with synthesis, timing closure, and physical implementation considerations.
- Enjoy working on ambiguous, technically challenging problems and taking ownership of designs from concept through integration.
- Bring experience with Network-on-Chip (NoC), networking, interconnect fabrics, packet-based architectures, or high-bandwidth data movement systems.
- Experience with AI accelerators, high-performance computing, or hardware/software co-design is a plus.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.59 Silicon Design Lead

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Silicon Design Lead |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-04 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://jobs.ashbyhq.com/openai/5692fcec-bd48-40b4-9cd3-2c881faf176c |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We’re looking for a Silicon Design Lead to drive architecture, microarchitecture, and implementation of key IP and subsystems for our AI hardware platforms. You will translate functional, performance, and security requirements into efficient silicon designs, owning technical decisions from architectural definition through implementation and integration.

Part of this role will focus on hardware security implementation in close partnership with OpenAI’s Security team. While the Security team owns the overarching security architecture and requirements, you will translate those requirements into silicon microarchitecture and implementation, balancing security capabilities with performance, power, area, and design complexity. The other part of this role will focus on driving general silicon architecture/microarchitecture.

##### In this role, you will:

- Own architecture, microarchitecture, and implementation of silicon IP and subsystems, from requirements and design specifications through integration and validation.
- Define hardware interfaces, data flows, and microarchitectural tradeoffs to meet functional, performance, power, and area requirements.
- Partner closely with OpenAI’s Security team to translate security architecture, requirements, and threat models into implementable hardware capabilities.
- Design and integrate hardware security mechanisms, including encryption, key management, access controls, isolation, and data protection across silicon subsystems.
- Evaluate architectural and implementation tradeoffs to ensure security capabilities meet functional and performance requirements.
- Collaborate with silicon architects, RTL, verification, firmware, and software teams to drive subsystem design, integration, and validation.
- Review and contribute to RTL implementations, ensuring designs align with architectural intent and system requirements.
- Evaluate existing and third-party IP, identify architectural or implementation gaps, and drive solutions across subsystem boundaries.

##### You might thrive in this role if you:

- Have strong experience in silicon IP or subsystem-level architecture, microarchitecture, and implementation.
- Have owned hardware IP or subsystem designs from architectural definition through implementation and integration.
- Have experience implementing hardware security features such as memory encryption, key management, access controls, isolation, or secure boot.
- Understand how to translate functional and security requirements into hardware architectures, interfaces, and microarchitectural specifications.
- Have working knowledge of RTL design and coding proficiency in Verilog or SystemVerilog, with the ability to read, review, and contribute to RTL.
- Can evaluate performance, power, area, and complexity tradeoffs across silicon designs.
- Work effectively across security, silicon architecture, RTL, verification, firmware, and software teams to drive designs from concept through execution.
- Ideally, have broader SoC-level architecture or integration experience, though deep IP or subsystem-level expertise is sufficient.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.60 SoC Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | SoC Engineer |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-10-14 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://jobs.ashbyhq.com/openai/e8e7fd72-bc4e-4717-8a67-81e4798372c7 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops custom silicon and systems for advanced AI workloads. Our first-party accelerator team works across chip architecture, design, software, and systems to build the computing platforms that power frontier models. We are a small, dynamic team that values technical breadth, hands-on engineering, and creative approaches to building complex hardware.

##### About the Role

We’re looking for a SoC Engineer to help architect, design, and integrate OpenAI’s first-party AI accelerators. You will build the processor, interconnect, I/O, and platform infrastructure that connects our accelerator designs into complete, functional systems.

This role combines architectural judgment with hands-on implementation. You’ll work closely with design, architecture, verification, and software teams throughout development, from defining subsystem requirements and integrating IP to pre-silicon validation, silicon bring-up, and post-silicon debug. You should enjoy stretching across domains, rolling up your sleeves, and doing the work needed to make a complex system function end to end.

##### In this role, you will:

- Define and implement SoC architectures spanning embedded processors, AMBA interconnects, peripheral subsystems, PCI Express, Ethernet and die-to-die interfaces.
- Develop the microarchitecture and RTL design of subsystems supporting I/O and SoC functionality.
- Integrate Arm Cortex-M and Cortex-A processors, AXI/APB fabrics, and third-party controller IP, including the RTL and glue logic needed to connect these components.
- Develop reset and boot architectures, working with firmware and software teams to define sequencing, initialization, and survivability behavior.
- Incorporate debug, test, and security requirements into the SoC architecture and implementation, partnering with other silicon designers to make the silicon observable, testable, and secure.
- Drive PCIe and other I/O integration, including controller and PHY interfaces, high-speed SerDes, and die-to-die connectivity.
- Contribute to power management and security architecture and design.
- Work directly with third-party IP vendors to define technical requirements, evaluate IP capabilities, coordinate deliverables, and resolve issues from integration through silicon bring-up.
- Work across architecture, design, verification, physical design, and software teams to define interfaces, resolve integration issues, and carry designs through pre-silicon validation and post-silicon bring-up.
- Work closely with Firmware and Software teams to define boot, configuration and runtime behavior and functionality.
- Build and apply automation and AI-assisted tools to accelerate design, IP integration, consistency checking, and debugging while maintaining engineering quality.

##### You might thrive in this role if you:

- Have experience in SoC architecture, RTL design, and subsystem or full-chip integration, with hands-on ownership through implementation and silicon bring-up.
- Are familiar with Arm processor subsystems, including Cortex-M and Cortex-A, and AMBA protocols and interconnects such as AXI and APB.
- Understand PCIe protocols and have experience configuring, integrating, and debugging controller IP.
- Have experience integrating high-speed I/O, including SerDes/PHY interfaces and die-to-die links.
- Have experience working directly with third-party IP vendors to evaluate technical fit, communicate requirements, and drive integration and debug issues to resolution.
- Understand reset and boot architecture and the interactions between hardware, firmware, and software during initialization and recovery.
- Have experience designing for debug, test, and security, and can reason about how these requirements affect the broader system.
- Are comfortable writing and debugging Verilog/SystemVerilog and building scripts or tools to make integration work more efficient and reliable.
- Enjoy stretching into multiple domains, learning unfamiliar parts of a system, and rolling up your sleeves to build and debug.
- Enjoy working on a small, dynamic team where priorities evolve and engineers take broad ownership.
- Are excited about creatively applying automation and AI tools to hardware design and integration work.

*To comply with U.S. export control laws and regulations, candidates for this role may need to meet certain legal status requirements as provided in those laws and regulations.*

### 3.61 Signal Integrity Engineer

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Signal Integrity Engineer |
| 팀/조직 | Scaling / Hardware |
| 근무지 | San Francisco |
| 경력 요건 | Have at least 10 years of industry experience, including experience design hardware system and SerDes testing for data center applications |
| 고용형태 | FullTime |
| 게시일 | 2026-01-22 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://jobs.ashbyhq.com/openai/97507b0b-1d56-4801-ab20-4f22fe221593 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Hardware organization develops AI-native silicon and system-level solutions for the unique demands of advanced AI workloads. Building on efforts like Jalapeño, the team is developing future generations of AI-native silicon and tightly integrated systems to power the next generation of frontier models. By co-designing chips, systems, tools, and methodologies, the team helps deliver faster, more efficient, and production-ready hardware for OpenAI’s supercomputing platform.

##### About the Role

We’re looking for signal integrity (SI) system design engineers who have a deep expertise in the SI area, and hold strong system level design knowledge

This role is based in San Francisco, CA. We use a hybrid work model of 3 days in the office per week and offer relocation assistance to new employees.

##### In this role, you will:

- Lead system signal integrity (SI) design for AI supercomputer product in the data center application.
- Collaborate with chip, package, boards, rack and system engineers, design partners to drive system SI design and develop innovative interconnect and high-speed technologies
- Identify and evaluate new technologies and methodologies to improve signal and power integrity in product design, and contribute to the development of new products and technology by providing expertise in signal integrity
- Perform simulation and modeling to identify and troubleshoot signal integrity issues
- Lead system interconnect design, bring up and qualification
- As the scope of the role and team grows, understand and influence roadmaps for hardware partners for our datacenter networks, racks, and buildings.

##### You might thrive in this role if you:

- Have at least 10 years of industry experience, including experience design hardware system and SerDes testing for data center applications
- Have a strong bias toward action, and won’t take no for an answer.
- Have experience and good knowledge of system design experience in the SI areas, from chip, SerDes, board, rack level
- Have experience with PCB, connector and cable design
- Have a strong intrinsic desire to learn and fill in missing skills; and an equally strong talent for sharing that information clearly and concisely with others.
- Are comfortable with ambiguity and rapidly changing conditions.

### 3.62 Compute Electrical Engineer, Robotics

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Compute Electrical Engineer, Robotics |
| 팀/조직 | Robotics / Robotics |
| 근무지 | San Francisco |
| 경력 요건 | Have 5+ years of experience developing compute hardware or similarly complex high-speed electronics, with demonstrated ownership of complete designs |
| 고용형태 | FullTime |
| 게시일 | 2026-10-21 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://jobs.ashbyhq.com/openai/eb112d35-cd7e-45a4-8633-5d7ade298a39 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

Our Robotics team is focused on unlocking general-purpose robotics and advancing toward AGI-level intelligence in dynamic, real-world environments. Working across the full model and systems stack, we integrate cutting-edge hardware and software to explore a broad range of robotic form factors. We strive to seamlessly blend high-level AI capabilities with the physical constraints of real-world systems to improve people’s lives.

##### About the Role

We’re looking for an Electrical Engineer to develop the AI inference compute systems that power OpenAI’s humanoid robots. This role combines compute architecture, high-speed digital design, onboard power electronics, and compact HDI PCB development.

We’re looking for a self-driven engineer who takes ownership from concept through deployment. Above all, you should enjoy hands-on engineering: bringing up boards, characterizing interfaces, and tracking challenging failures to their root cause.

##### In this role, you will:

- Own compute hardware architecture and development, from component selection and schematic design through PCB layout, validation, and deployment.
- Design and integrate high-speed interfaces—including PCIe, DDR, Ethernet, MIPI, USB, and DisplayPort—balancing bandwidth, connectivity, power, and signal integrity.
- Develop onboard DC-to-DC conversion and power distribution to meet efficiency, transient-response, sequencing, and power-integrity requirements.
- Define HDI PCB stackups, dielectric materials, via structures, and routing strategies that balance electrical performance, manufacturability, reliability, and cost.
- Lead bench bring-up and validation, including test planning, high-speed interface characterization, power measurements, and debugging through verified resolution.
- Partner with thermal, mechanical, EMC, and software teams to integrate compute hardware into tightly constrained robotic systems.

##### You might thrive in this role if you:

- Have 5+ years of experience developing compute hardware or similarly complex high-speed electronics, with demonstrated ownership of complete designs.
- Bring strong hands-on measurement and debugging skills, including practical experience with oscilloscopes, probing techniques, and interface validation.
- Understand high-speed digital interfaces deeply enough to make architectural tradeoffs and diagnose issues across hardware and software boundaries.
- Have strong signal-integrity and power-integrity fundamentals, a solid foundation in power electronics, and practical experience designing complex HDI PCBs.
- Can use a Linux shell, write simple shell scripts, connect over SSH, and perform basic Ethernet and network troubleshooting.
- Take initiative, turn ambiguous requirements into concrete engineering plans, and follow through to deliver working systems.

##### Additional, preferred qualifications:

- Experience designing around AI inference SoCs or accelerators, including their power, memory, and communication architectures.
- Familiarity with how AI inference workloads map to silicon capabilities, including compute throughput (TOPS), DRAM bandwidth and capacity, and how workload requirements and DRAM technology choices affect achievable performance and performance per watt.
- Experience bringing compute hardware into production and resolving fabrication, assembly, or test issues with manufacturing partners.

### 3.63 Engineering Manager, Robotics Embedded Systems

| 항목 | 내용 |
|---|---|
| 회사 | OpenAI |
| 포지션명 | Engineering Manager, Robotics Embedded Systems |
| 팀/조직 | Robotics / Robotics |
| 근무지 | San Francisco (Hybrid) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | FullTime |
| 게시일 | 2026-11-20 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.ashbyhq.com/openai/70cfa7de-bf97-41e3-9784-8e123439a1d8 |
| API/원본 URL | https://api.ashbyhq.com/posting-api/job-board/openai?includeCompensation=false |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### About the Team

OpenAI’s Robotics team builds hardware and software for general-purpose robots. We work closely with AI researchers and use what we learn from testing on physical robots to guide the next design.

##### About the Role

We’re hiring an Engineering Manager to lead engineers working on firmware, low-level controls, and systems software for onboard compute. You’ll develop the people doing this work and shape the roadmap with technical leads and partners in hardware and research. You’ll stay close enough to the engineering to help the team make difficult calls, whether that means running one more experiment on the bench or deciding that a change is ready to ship.

##### In this role, you will:

- Hire and coach engineers, give them clear feedback, and help them grow. Give experienced engineers room to lead designs and create opportunities for others to take on technical ownership.
- Set priorities with technical leads and partners in hardware and research. Decide how to staff the work, communicate tradeoffs early, and resolve dependencies that could hold up a hardware milestone.
- Guide work on embedded systems, from board bring-up and device interfaces to actuator control. Invest in reusable systems software so other engineers can integrate hardware, command it, and understand how it responds.
- Set the bar for changes that ship to physical robots. Use design reviews, hardware-in-the-loop tests, and measurements of timing, tracking accuracy, and fault recovery to judge readiness.
- Bring the right people together when a problem crosses disciplines. If an actuator misses its target under load, help the team choose the measurement that will distinguish a controls problem from a firmware or mechanical one.

##### You might thrive in this role if you:

- Have managed a team that shipped and supported software on physical hardware. You can point to engineers you hired or coached who went on to lead significant work of their own.
- Bring depth in firmware, embedded operating systems, or real-time controls, and can reason across all three. Experience integrating custom hardware or off-the-shelf robotic platforms is valuable.
- Have taken a robotic or electromechanical system from prototype through repeated use. You know when a quick bench test will answer a design question and when reliability needs to be demonstrated under load.
- Have led work across teams with different priorities. You can make a clear decision as requirements change, explain it to partners, and give engineers the context and autonomy to carry it through.
