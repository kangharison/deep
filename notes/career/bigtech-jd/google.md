# Google — AI 가속기·시스템 스택 관련 공개 JD 추출

- **출처(공식 채용 페이지)**: https://www.google.com/about/careers/applications/jobs/results
- **데이터 소스**: Google Careers 공개 검색 결과 페이지(서버 렌더링 데이터)와 공고 상세 페이지
- **확인 날짜**: 2026-12-13
- **본문 수록 공고**: 150건 / 본문 없이 목록만 수록: 111건 (§4)
- **회사·조직 메모**: 무게중심은 실리콘이다: TPU·자체 CPU(Axion/gCPU)·SoC의 DV·PD·DFT·검증 공고가 매우 많다. 시스템 SW는 플랫폼 펌웨어/BMC와 커널·가상화 팀에 모여 있다. 사용자 관심과 가장 가까운 것은 GCE Node(UEFI·KVM·커널), Live Migration(블록 계층·device-mapper·eBPF), IPU/NIC 커널 드라이버, Persistent Disk·AI Storage·Datapath. 한국(서울)은 Edge TPU용 ML SWE(JAX 모델 압축·수치형) 1건.
- **범위·추출 방법**: 검색어(TPU, ML accelerator, silicon, ASIC, firmware, linux kernel, kernel, hypervisor, device driver, XLA, compiler, systems software, Axion, gVisor, BMC, physical design 등)로 고유 1,881건 → 관련 261건. 검색 결과 페이지에 본문이 포함돼 있어 그것을 그대로 옮겼다. 여러 단어 검색어는 OR처럼 매칭돼 검색어당 관련도 상위 300건까지만 봤다. 원본에 고용형태 필드가 없어 제목으로 추정(Intern/Full-time), 팀은 본문 조직명에서 뽑았다. DV·DFT/PD 전부와 RTL 대부분은 §4 목록. 모든 공고에 붙는 in-person interview 안내 한 줄은 뺐고 급여 범위는 남겼다. Quantum HW·WAN 구축은 제외, Raxium(microLED) 실리콘은 포함.
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로다. 같은 회사 공고의 40% 이상에 글자 그대로 반복되는 섹션(회사 소개·EEO·복리후생 등)만 §1에 한 번 싣고 각 공고에서는 생략했다.
- 관련 문서: [[README]] (빅테크 인덱스), 한국 NPU 회사 JD는 [[npu-company-jd/README]], 레이어별 공통 요구는 [[common-stack-requirements]]

## 1. 공통 안내 (여러 공고에 동일하게 반복되는 섹션)

반복 섹션 없음 — 각 공고 본문을 그대로 실었다.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [Senior Staff Software Engineer, Systems and Virtualization, Google Compute Engine](https://www.google.com/about/careers/applications/jobs/results/105913869146170054-senior-staff-software-engineer-systems-and-virtualization-google-compute-engine) | 커널·디바이스 드라이버·가상화 | Google Compute Engine / AI and Infrastructure (AI2) | 8 years of experience in systems software engineering | Seattle, WA, USA | S |
| 2 | [Software Engineer, PhD, Early Career, Networking, 2026 Start](https://www.google.com/about/careers/applications/jobs/results/126485952255140550-software-engineer-phd-early-career-networking-2026-start) | 커널·디바이스 드라이버·가상화 | 2026 Start | PhD degree in Computer Science, Electrical Engineering, or a related technical field. | Bengaluru, Karnataka, India | S |
| 3 | [Software Engineer, PhD, Google Compute Engine Node](https://www.google.com/about/careers/applications/jobs/results/109223381965906630-software-engineer-phd-google-compute-engine-node) | 커널·디바이스 드라이버·가상화 | Google Compute Engine Node / AI and Infrastructure (AI2) | PhD in Computer Science, Computer Engineering, Electrical Engineering, or a related technical field, or currently pursuing a PhD with formal thesis submission c | Hyderabad, Telangana, India | S |
| 4 | [Staff Software Engineer, AI and Infrastructure](https://www.google.com/about/careers/applications/jobs/results/132880153100329670-staff-software-engineer-ai-and-infrastructure) | 커널·디바이스 드라이버·가상화 | AI and Infrastructure / AI and Infrastructure (AI2) | 8 years of experience programming in C++ | Sunnyvale, CA, USA | S |
| 5 | [Staff Software Engineer, Cloud Confidential Computing](https://www.google.com/about/careers/applications/jobs/results/101915577789883078-staff-software-engineer-cloud-confidential-computing) | 커널·디바이스 드라이버·가상화 | Cloud Confidential Computing / Google Cloud | 8 years of experience in software development | Sunnyvale, CA, USA | S |
| 6 | [Staff Software Engineer, Drivers and Systems Engineering](https://www.google.com/about/careers/applications/jobs/results/77665290493534918-staff-software-engineer-drivers-and-systems-engineering) | 커널·디바이스 드라이버·가상화 | Drivers and Systems Engineering / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | S |
| 7 | [Staff Software Engineer, Kernel Security](https://www.google.com/about/careers/applications/jobs/results/108376222215348934-staff-software-engineer-kernel-security) | 커널·디바이스 드라이버·가상화 | Kernel Security / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | S |
| 8 | [Staff Software Engineer, Linux Kernel](https://www.google.com/about/careers/applications/jobs/results/113715040510452422-staff-software-engineer-linux-kernel) | 커널·디바이스 드라이버·가상화 | Linux Kernel / AI and Infrastructure (AI2) | 8 years of experience programming in C++ | Sunnyvale, CA, USA | S |
| 9 | [Staff Software Engineer, Migration](https://www.google.com/about/careers/applications/jobs/results/84788943651775174-staff-software-engineer-migration) | 커널·디바이스 드라이버·가상화 | Migration / Google Cloud | 8 years of experience in software development in C | Bengaluru, Karnataka, India | S |
| 10 | [Staff Software Engineer, Pixel Graphics GPU Software](https://www.google.com/about/careers/applications/jobs/results/77824301993992902-staff-software-engineer-pixel-graphics-gpu-software) | 커널·디바이스 드라이버·가상화 | Pixel Graphics GPU Software / Platforms & Devices | 8 years of experience in low level systems programming languages (e | Mountain View, CA, USA; San Diego, CA, USA | S |
| 11 | [Staff Software Engineer, Virtual Machines](https://www.google.com/about/careers/applications/jobs/results/80261150742061766-staff-software-engineer-virtual-machines) | 커널·디바이스 드라이버·가상화 | Virtual Machines / Google Cloud | 8 years of experience leading projects and designing | Sunnyvale, CA, USA | S |
| 12 | [Senior Software Engineer, Embedded Systems, Silicon](https://www.google.com/about/careers/applications/jobs/results/138425062179906246-senior-software-engineer-embedded-systems-silicon) | 펌웨어·부트·BSP·BMC | Silicon | 5 years of experience with software development in one or more programming languages (e | Mountain View, CA, USA | A |
| 13 | [Senior Software Engineer, Embedded Systems/Firmware, AI and Infrastructure](https://www.google.com/about/careers/applications/jobs/results/84054195811820230-senior-software-engineer-embedded-systems-firmware-ai-and-infrastructure) | 펌웨어·부트·BSP·BMC | AI and Infrastructure / AI and Infrastructure (AI2) | 5 years of experience in low level systems programming languages (e | Sunnyvale, CA, USA | A |
| 14 | [Senior Software Engineer, Embedded Systems/Firmware, Platforms Infrastructure Engineering](https://www.google.com/about/careers/applications/jobs/results/89197271123403462-senior-software-engineer-embedded-systems-firmware-platforms-infrastructure-engineering) | 펌웨어·부트·BSP·BMC | Platforms Infrastructure Engineering / AI and Infrastructure (AI2) | 5 years of experience in low level systems programming languages (e | Sunnyvale, CA, USA | A |
| 15 | [Senior Software Engineer, Embedded Systems/Firmware, Platforms and Devices](https://www.google.com/about/careers/applications/jobs/results/116477023383102150-senior-software-engineer-embedded-systems-firmware-platforms-and-devices) | 펌웨어·부트·BSP·BMC | Platforms and Devices / Platforms & Devices | 5 years of experience in low level systems programming languages (e | Mountain View, CA, USA; San Jose, CA, USA; Seattle, WA, USA; New York, NY, USA | A |
| 16 | [Senior Software Engineer, Embedded Systems/Firmware, Platforms and Devices](https://www.google.com/about/careers/applications/jobs/results/83493088667804358-senior-software-engineer-embedded-systems-firmware-platforms-and-devices) | 펌웨어·부트·BSP·BMC | Platforms and Devices / Google Cloud | 5 years of experience in low level systems programming languages (e | Mountain View, CA, USA | A |
| 17 | [Senior Staff Software Engineer, Embedded Systems, Firmware](https://www.google.com/about/careers/applications/jobs/results/128318806563922630-senior-staff-software-engineer-embedded-systems-firmware) | 펌웨어·부트·BSP·BMC | Firmware / Google Cloud | 8 years of experience in software development | Sunnyvale, CA, USA | A |
| 18 | [Software Engineer III, Embedded Systems/Firmware, AI and Infrastructure](https://www.google.com/about/careers/applications/jobs/results/74623136871391942-software-engineer-iii-embedded-systems-firmware-ai-and-infrastructure) | 펌웨어·부트·BSP·BMC | AI and Infrastructure / AI and Infrastructure (AI2) | 2 years of experience in low level systems programming languages (e | Sunnyvale, CA, USA | A |
| 19 | [Software Engineer III, Embedded Systems/Firmware, Platforms Infrastructure Engineering](https://www.google.com/about/careers/applications/jobs/results/80032402176385734-software-engineer-iii-embedded-systems-firmware-platforms-infrastructure-engineering) | 펌웨어·부트·BSP·BMC | Platforms Infrastructure Engineering / AI and Infrastructure (AI2) | 2 years of experience in low level systems programming languages (e | Sunnyvale, CA, USA | A |
| 20 | [Software Engineer, BMC software, Platforms, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/83114877068944070-software-engineer-bmc-software-platforms-google-cloud) | 펌웨어·부트·BSP·BMC | Google Cloud | 2 years of experience with software development in one or more programming languages (e | Taipei, Taiwan | A |
| 21 | [Staff Embedded Software Engineer, Pixel Interfaces](https://www.google.com/about/careers/applications/jobs/results/127082422918357702-staff-embedded-software-engineer-pixel-interfaces) | 펌웨어·부트·BSP·BMC | Pixel Interfaces | 8 years of experience working with embedded operating systems | Mountain View, CA, USA | A |
| 22 | [Staff Software Engineer, BMC Software, Google Cloud Platforms](https://www.google.com/about/careers/applications/jobs/results/75103981377856198-staff-software-engineer-bmc-software-google-cloud-platforms) | 펌웨어·부트·BSP·BMC | Google Cloud Platforms / AI and Infrastructure (AI2) | 8 years of experience in embedded systems or Linux driver development with one or more of the following programming languages (C | Taipei, Taiwan | A |
| 23 | [Staff Software Engineer, Embedded Systems/Firmware](https://www.google.com/about/careers/applications/jobs/results/104682552488272582-staff-software-engineer-embedded-systems-firmware) | 펌웨어·부트·BSP·BMC | Embedded Systems/Firmware / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | A |
| 24 | [GPU System Software Engineer](https://www.google.com/about/careers/applications/jobs/results/120017373515129542-gpu-system-software-engineer) | 시스템SW·플랫폼SW | AI and Infrastructure (AI2) | 8 years of experience in low level systems programming languages (e | Sunnyvale, CA, USA | A |
| 25 | [Platform Software Technical Lead](https://www.google.com/about/careers/applications/jobs/results/130842388686873286-platform-software-technical-lead) | 시스템SW·플랫폼SW | Google Cloud | 8 years of experience in software development | Sunnyvale, CA, USA | A |
| 26 | [Security Software Engineer, Emerging On-prem AI infrastructure](https://www.google.com/about/careers/applications/jobs/results/138293601820910278-security-software-engineer-emerging-on-prem-ai-infrastructure) | 시스템SW·플랫폼SW | Emerging On-prem AI infrastructure / AI and Infrastructure (AI2) | 2 years of experience developing large-scale infrastructure | Reston, VA, USA | A |
| 27 | [Senior Software Engineer, AI Storage Infrastructure](https://www.google.com/about/careers/applications/jobs/results/84410790034973382-senior-software-engineer-ai-storage-infrastructure) | 시스템SW·플랫폼SW | AI Storage Infrastructure | 5 years of experience designing | Mountain View, CA, USA | S |
| 28 | [Senior Staff Software Engineer, Performance and Reliability, AI and Compute Infrastructure](https://www.google.com/about/careers/applications/jobs/results/78908464482394822-senior-staff-software-engineer-performance-and-reliability-ai-and-compute-infrastructure) | 시스템SW·플랫폼SW | AI and Compute Infrastructure / AI and Infrastructure (AI2) | 8 years of experience programming in C++ | Kirkland, WA, USA | A |
| 29 | [Software Engineer III, AI Infrastructure](https://www.google.com/about/careers/applications/jobs/results/134729462938772166-software-engineer-iii-ai-infrastructure) | 시스템SW·플랫폼SW | AI Infrastructure / AI and Infrastructure (AI2) | 2 years of experience  in one or more general-purpose programming languages (e | Taipei, Taiwan | A |
| 30 | [Software Engineer III, Datapath, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/115717527136281286-software-engineer-iii-datapath-google-cloud) | 시스템SW·플랫폼SW | Google Cloud | 2 years of experience with software development in one or more programming languages | Tel Aviv, Israel | A |
| 31 | [Software Engineer, Systems Research, PhD, Early Career](https://www.google.com/about/careers/applications/jobs/results/76908711519363782-software-engineer-systems-research-phd-early-career) | 시스템SW·플랫폼SW | Early Career / AI and Infrastructure (AI2) | PhD degree in Computer Science, or a related technical field, or equivalent practical experience. | Sunnyvale, CA, USA; Seattle, WA, USA | A |
| 32 | [Software Engineering Intern, PhD, Summer 2027](https://www.google.com/about/careers/applications/jobs/results/104551723757904582-software-engineering-intern-phd-summer-2027) | 시스템SW·플랫폼SW | Summer 2027 | Currently enrolled in a PhD program with a focus on subjects in software development or other technical related fields. | Taipei, Taiwan; New Taipei, Banqiao District, New Taipei City, Taiwan | A |
| 33 | [Staff Software Engineer, Google Distributed Cloud AI Storage](https://www.google.com/about/careers/applications/jobs/results/141444309298619078-staff-software-engineer-google-distributed-cloud-ai-storage) | 시스템SW·플랫폼SW | Google Distributed Cloud AI Storage | 8 years of experience programming in C++ | Sunnyvale, CA, USA; Kirkland, WA, USA | S |
| 34 | [Staff Software Engineer, Google Distributed Cloud, Compute](https://www.google.com/about/careers/applications/jobs/results/85570429057409734-staff-software-engineer-google-distributed-cloud-compute) | 시스템SW·플랫폼SW | Compute / Google Cloud | 8 years of experience programming in C++ | Bengaluru, Karnataka, India | A |
| 35 | [Staff Software Engineer, Infrastructure](https://www.google.com/about/careers/applications/jobs/results/97225533632193222-staff-software-engineer-infrastructure) | 시스템SW·플랫폼SW | Infrastructure / AI and Infrastructure (AI2) | 8 years of experience programming in C++ | Sunnyvale, CA, USA | A |
| 36 | [Staff Software Engineer, Persistent Disk](https://www.google.com/about/careers/applications/jobs/results/114830937438462662-staff-software-engineer-persistent-disk) | 시스템SW·플랫폼SW | Persistent Disk / Technical Infrastructure | 8 years of experience in software development | Sunnyvale, CA, USA | A |
| 37 | [Staff Software Engineer, Server System Software, Platforms Infrastructure](https://www.google.com/about/careers/applications/jobs/results/97418334714110662-staff-software-engineer-server-system-software-platforms-infrastructure) | 시스템SW·플랫폼SW | Platforms Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | A |
| 38 | [Networking Silicon Architect, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/113212449879925446-networking-silicon-architect-google-cloud) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Google Cloud / AI and Infrastructure (AI2) | 15 years of experience experience architecting networking ASICs from specification to production | Haifa, Israel; Tel Aviv, Israel | A |
| 39 | [Senior SoC and IP Design Engineer, Networking, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/126361964703032006-senior-soc-and-ip-design-engineer-networking-google-cloud) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Google Cloud / AI and Infrastructure (AI2) | 8 years of experience with digital logic design principles | Tel Aviv, Israel; Haifa, Israel | A |
| 40 | [Senior Staff Software Engineer, High Performance Networking, Platforms Infrastructure Engineering](https://www.google.com/about/careers/applications/jobs/results/102052084735451846-senior-staff-software-engineer-high-performance-networking-platforms-infrastructure-engineering) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Platforms Infrastructure Engineering / AI and Infrastructure (AI2) | 8 years of experience programming in C++ | Sunnyvale, CA, USA; New York, NY, USA | A |
| 41 | [Software Engineer III, AI Infrastructure, Networking](https://www.google.com/about/careers/applications/jobs/results/96846064681657030-software-engineer-iii-ai-infrastructure-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Networking / AI and Infrastructure (AI2) | 2 years of experience in one or more general-purpose programming languages (e | Taipei, Taiwan | A |
| 42 | [Software Engineer III, Datacenter Networking, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/139822508172812998-software-engineer-iii-datacenter-networking-google-cloud) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Google Cloud | 2 years of experience coding in the development of embedded systems using C/C++ | Bengaluru, Karnataka, India | A |
| 43 | [Software Engineer, GDC Networking, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/133761892706329286-software-engineer-gdc-networking-google-cloud) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Google Cloud | 2 years of experience with software development or 1 year of experience with an advanced degree in an industry setting | Sunnyvale, CA, USA | A |
| 44 | [Staff Software Engineer, Global Networking Technology](https://www.google.com/about/careers/applications/jobs/results/124501792892297926-staff-software-engineer-global-networking-technology) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Global Networking Technology / AI and Infrastructure (AI2) | 8 years of experience programming in C++ | Sunnyvale, CA, USA | A |
| 45 | [Staff Software Engineer, Google Cloud Compute Infrastructure](https://www.google.com/about/careers/applications/jobs/results/127023710715421382-staff-software-engineer-google-cloud-compute-infrastructure) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Google Cloud Compute Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in software development | Seattle, WA, USA | A |
| 46 | [Staff Software Engineer, Networking](https://www.google.com/about/careers/applications/jobs/results/81112877921903302-staff-software-engineer-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Networking / Google Cloud | 8 years of experience with one or more general purpose programming languages | Bengaluru, Karnataka, India | A |
| 47 | [Software Engineer III, AI/ML, DSP/HTP Optimisation](https://www.google.com/about/careers/applications/jobs/results/105458081579573958-software-engineer-iii-ai-ml-dsp-htp-optimisation) | 런타임·SDK·연산커널 | DSP/HTP Optimisation / Platforms & Devices | 2 years of experience with software development in C++ or Python programming languages | Zürich, Switzerland | B |
| 48 | [Software Engineer, Machine Learning, Edge TPU](https://www.google.com/about/careers/applications/jobs/results/113835512195621574-software-engineer-machine-learning-edge-tpu) | 런타임·SDK·연산커널 | Edge TPU / Platforms & Devices | 5 years of experience with software development in one or more programming languages | Seoul, South Korea | B |
| 49 | [Senior Software Engineer, DeepMind](https://www.google.com/about/careers/applications/jobs/results/139353118713225926-senior-software-engineer-deepmind) | ML 컴파일러 | DeepMind / Google DeepMind | 5 years of experience with software development in one or more programming languages | Zürich, Switzerland; London, UK |  |
| 50 | [Senior Software Engineer, ML Compiler, Frameworks and Performance](https://www.google.com/about/careers/applications/jobs/results/141397531467621062-senior-software-engineer-ml-compiler-frameworks-and-performance) | ML 컴파일러 | Frameworks and Performance / Google Cloud | 5 years of experience with software development in C++ or Python programming languages | Bengaluru, Karnataka, India |  |
| 51 | [Software Engineer III, Machine Learning Compiler, TPU Scaling](https://www.google.com/about/careers/applications/jobs/results/107943431245832902-software-engineer-iii-machine-learning-compiler-tpu-scaling) | ML 컴파일러 | TPU Scaling / Google Cloud | 2 years of experience in low level systems programming languages (e | Sunnyvale, CA, USA |  |
| 52 | [Software Engineer III, XLA GPU, AI/ML](https://www.google.com/about/careers/applications/jobs/results/73859623051764422-software-engineer-iii-xla-gpu-ai-ml) | ML 컴파일러 | AI/ML / Google Cloud | 2 years of experience with software development in C++ programming language | Zürich, Switzerland |  |
| 53 | [Software Engineer, Compilers, Runtimes and Toolchains, Early Career](https://www.google.com/about/careers/applications/jobs/results/111182182432547526-software-engineer-compilers-runtimes-and-toolchains-early-career) | ML 컴파일러 | Early Career | 1 year of experience with data structures or algorithms | Mexico City, CDMX, Mexico |  |
| 54 | [Staff ML Compiler Engineer, TPU Performance Optimizations](https://www.google.com/about/careers/applications/jobs/results/83143356728648390-staff-ml-compiler-engineer-tpu-performance-optimizations) | ML 컴파일러 | TPU Performance Optimizations | 8 years of experience in software development | Bengaluru, Karnataka, India |  |
| 55 | [ML Systems Software Engineer, Cloud AI](https://www.google.com/about/careers/applications/jobs/results/123875894824444614-ml-systems-software-engineer-cloud-ai) | ML 시스템 성능·인프라 | Cloud AI | 2 years of experience in building and architecting ML systems and infrastructure (e | Kirkland, WA, USA; Seattle, WA, USA | B |
| 56 | [Machine Learning Engineer III, Performance](https://www.google.com/about/careers/applications/jobs/results/128404207693636294-machine-learning-engineer-iii-performance) | ML 시스템 성능·인프라 | Performance / AI and Infrastructure (AI2) | 2 years of experience with software development in one or more programming languages | Sunnyvale, CA, USA | B |
| 57 | [Principal Engineer, GKE Platform for AI Inference Workloads](https://www.google.com/about/careers/applications/jobs/results/95661198095065798-principal-engineer-gke-platform-for-ai-inference-workloads) | ML 시스템 성능·인프라 | GKE Platform for AI Inference Workloads / Google Cloud | 15 years of experience in software engineering | Seattle, WA, USA; Kirkland, WA, USA; Sunnyvale, CA, USA | B |
| 58 | [Senior GPU Performance Software Engineer, AI/ML](https://www.google.com/about/careers/applications/jobs/results/76584247225131718-senior-gpu-performance-software-engineer-ai-ml) | ML 시스템 성능·인프라 | AI/ML | 5 years of experience with software development in one or more programming languages | London, UK | B |
| 59 | [Senior Software Engineer, Cloud AI/ML Infrastructure](https://www.google.com/about/careers/applications/jobs/results/120081008824328902-senior-software-engineer-cloud-ai-ml-infrastructure) | ML 시스템 성능·인프라 | Cloud AI/ML Infrastructure / AI and Infrastructure (AI2) | 5 years of experience with software development in one or more programming languages | Taipei, Taiwan | B |
| 60 | [Senior Software Engineer, Cloud GPU](https://www.google.com/about/careers/applications/jobs/results/91206930462057158-senior-software-engineer-cloud-gpu) | ML 시스템 성능·인프라 | Cloud GPU | 5 years of experience with software development in one or more programming languages (e | Singapore | B |
| 61 | [Senior Software Engineer, Gemini Inference](https://www.google.com/about/careers/applications/jobs/results/138207750793372358-senior-software-engineer-gemini-inference) | ML 시스템 성능·인프라 | Gemini Inference / Google Cloud | 5 years of experience with software development in one or more programming languages | Sunnyvale, CA, USA | B |
| 62 | [Senior Staff Software Engineer, ML Performance, GPU](https://www.google.com/about/careers/applications/jobs/results/128831548349653702-senior-staff-software-engineer-ml-performance-gpu) | ML 시스템 성능·인프라 | GPU / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | B |
| 63 | [Software Engineer II, Emergent AI Infrastructure, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/94702841641214662-software-engineer-ii-emergent-ai-infrastructure-google-cloud) | ML 시스템 성능·인프라 | Google Cloud / AI and Infrastructure (AI2) | 1 year of experience with software development in one or more programming languages | Taipei, Taiwan | B |
| 64 | [Software Engineer III, Emergent AI Infrastructure, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/115099203243254470-software-engineer-iii-emergent-ai-infrastructure-google-cloud) | ML 시스템 성능·인프라 | Google Cloud / AI and Infrastructure (AI2) | 2 years of experience with software development or 1 year of experience with an advanced degree in an industry setting | Taipei, Taiwan | B |
| 65 | [Software Engineer III, Hardware/Software Co-Design](https://www.google.com/about/careers/applications/jobs/results/122897924597129926-software-engineer-iii-hardware-software-co-design) | ML 시스템 성능·인프라 | Hardware/Software Co-Design / Technical Infrastructure | 2 years of experience programming in C++ or Python | Sunnyvale, CA, USA | B |
| 66 | [Software Engineer, Accelerators Software/Hardware Co design, DeepMind](https://www.google.com/about/careers/applications/jobs/results/93392001784783558-software-engineer-accelerators-software-hardware-co-design-deepmind) | ML 시스템 성능·인프라 | DeepMind / Google DeepMind | Bachelor's degree in Computer Science, a related technical field, or equivalent practical experience. | Mountain View, CA, USA; San Francisco, CA, USA | B |
| 67 | [Software Engineer, ML Infrastructure, PhD, Early Career, 2027](https://www.google.com/about/careers/applications/jobs/results/139786798740972230-software-engineer-ml-infrastructure-phd-early-career-2027) | ML 시스템 성능·인프라 | 2027 / AI and Infrastructure (AI2) | PhD degree in Computer Science, Electrical Engineering, or a related technical field, or currently pursuing a PhD with formal thesis submission completed prior  | Bengaluru, Karnataka, India | B |
| 68 | [Staff Software Engineer (TL), AI/ML, Pod Health](https://www.google.com/about/careers/applications/jobs/results/132412173463757510-staff-software-engineer-tl-ai-ml-pod-health) | ML 시스템 성능·인프라 | Pod Health / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | B |
| 69 | [Staff Software Engineer, Accelerators Systems Platforms Software Architect](https://www.google.com/about/careers/applications/jobs/results/105404257317855942-staff-software-engineer-accelerators-systems-platforms-software-architect) | ML 시스템 성능·인프라 | Accelerators Systems Platforms Software Architect / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | B |
| 70 | [Staff Software Engineer, Google Cloud Compute, Performance](https://www.google.com/about/careers/applications/jobs/results/72746628447904454-staff-software-engineer-google-cloud-compute-performance) | ML 시스템 성능·인프라 | Performance / AI and Infrastructure (AI2) | 8 years of experience programming in C++ | Seattle, WA, USA | B |
| 71 | [Staff Software Engineer, TPU, Performance](https://www.google.com/about/careers/applications/jobs/results/77401101686448838-staff-software-engineer-tpu-performance) | ML 시스템 성능·인프라 | Performance / Google Cloud | 8 years of experience in software development | Sunnyvale, CA, USA; Kirkland, WA, USA | B |
| 72 | [ATE Test Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/124242427333485254-ate-test-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 4 years of experience in test engineering or product engineering | Sunnyvale, CA, USA | B |
| 73 | [Hardware Systems Test Engineer, Networking, Platforms Infrastructure Engineering](https://www.google.com/about/careers/applications/jobs/results/107682898529657542-hardware-systems-test-engineer-networking-platforms-infrastructure-engineering) | 실리콘/시스템 검증·테스트 | Platforms Infrastructure Engineering | 2 years of experience working in a hardware or data center technical environment | Sunnyvale, CA, USA | B |
| 74 | [Manufacturing Test Development Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/89560660907565766-manufacturing-test-development-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / Platforms Infrastructure Engineering | 5 years of experience in coding | Sunnyvale, CA, USA | B |
| 75 | [Platforms Test Engineer, Platforms Infrastructure Engineering](https://www.google.com/about/careers/applications/jobs/results/126170721620501190-platforms-test-engineer-platforms-infrastructure-engineering) | 실리콘/시스템 검증·테스트 | Platforms Infrastructure Engineering / Google Cloud | 3 years of experience in coding | Sunnyvale, CA, USA; Austin, TX, USA | B |
| 76 | [Product Engineer Lead, Silicon Product and Test Engineering](https://www.google.com/about/careers/applications/jobs/results/139817104030212806-product-engineer-lead-silicon-product-and-test-engineering) | 실리콘/시스템 검증·테스트 | Silicon Product and Test Engineering | 10 years of experience with VLSI technologies | Mountain View, CA, USA | B |
| 77 | [SOC Quality and Reliability Test Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/126457965812032198-soc-quality-and-reliability-test-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 8 years of experience in ATE Test Program development (Advantest V93000 or Teradyne UltraFLEX) or Post-Silicon Validation for SoCs | Haifa, Israel; Tel Aviv, Israel | B |
| 78 | [Senior ATE Test Engineer, AI and Infrastructure](https://www.google.com/about/careers/applications/jobs/results/100548364071772870-senior-ate-test-engineer-ai-and-infrastructure) | 실리콘/시스템 검증·테스트 | AI and Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in test engineering or product engineering | Sunnyvale, CA, USA | B |
| 79 | [Senior CPU Silicon Power Lab Engineer](https://www.google.com/about/careers/applications/jobs/results/115745891100304070-senior-cpu-silicon-power-lab-engineer) | 실리콘/시스템 검증·테스트 | - | 8 years of experience working in an electrical silicon lab using oscilloscopes | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA; Poughkeepsie, NY, USA | B |
| 80 | [Senior Hardware Performance Test Engineer, Engineering Labs, Platforms](https://www.google.com/about/careers/applications/jobs/results/123675243616051910-senior-hardware-performance-test-engineer-engineering-labs-platforms) | 실리콘/시스템 검증·테스트 | Platforms / Platforms Infrastructure Engineering | 4 years of experience working in product safety | Sunnyvale, CA, USA | B |
| 81 | [Senior Hardware Qualification Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/125180688709100230-senior-hardware-qualification-engineer-platforms) | 실리콘/시스템 검증·테스트 | Platforms / Platforms Infrastructure Engineering | 4 years of experience working in a Hardware Qualification technical environment | Sunnyvale, CA, USA | B |
| 82 | [Senior Manufacturing Test Development Lead, AI/ML Systems, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/124498742391775942-senior-manufacturing-test-development-lead-ai-ml-systems-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud | 8 years of experience in architecting the manufacturing test solutions or test engineering for consumer products or CPU/GPU/ML-accelerator based products | Taipei, Taiwan | B |
| 83 | [Senior Post-Silicon Validation Engineer, Networking](https://www.google.com/about/careers/applications/jobs/results/98822371334333126-senior-post-silicon-validation-engineer-networking) | 실리콘/시스템 검증·테스트 | Networking | 8 years of experience with functional tests for silicon validation (e | Tel Aviv, Israel; Haifa, Israel | B |
| 84 | [Senior SOC Hardware Engineer, Quality and Reliability, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/91106261797348038-senior-soc-hardware-engineer-quality-and-reliability-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 4 years of experience in hardware engineering | Haifa, Israel; Tel Aviv, Israel | B |
| 85 | [Senior SerDes Characterization Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/78939112295277254-senior-serdes-characterization-engineer-platforms) | 실리콘/시스템 검증·테스트 | Platforms / AI and Infrastructure (AI2) | 4 years of experience in high-speed electrical characterization | Sunnyvale, CA, USA | B |
| 86 | [Senior Silicon Product Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/73001191159538374-senior-silicon-product-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 8 years of experience with silicon product engineering | Bengaluru, Karnataka, India | B |
| 87 | [Senior Silicon Test Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/85584826861527750-senior-silicon-test-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 8 years of experience with semiconductor ATE test engineering | Bengaluru, Karnataka, India | B |
| 88 | [Senior Silicon Validation Engineer](https://www.google.com/about/careers/applications/jobs/results/102118038253249222-senior-silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | AI and Infrastructure (AI2) | 8 years of experience with hardware engineering | Sunnyvale, CA, USA | B |
| 89 | [Senior Silicon Validation Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/120535930686579398-senior-silicon-validation-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / Technical Infrastructure | 8 years of experience with experience with functional tests for silicon validation (e | Bengaluru, Karnataka, India | B |
| 90 | [Senior Staff Software Engineer, AI/ML Diagnostic Systems and Hardware Coverage](https://www.google.com/about/careers/applications/jobs/results/129777644819358406-senior-staff-software-engineer-ai-ml-diagnostic-systems-and-hardware-coverage) | 실리콘/시스템 검증·테스트 | AI/ML Diagnostic Systems and Hardware Coverage / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | B |
| 91 | [Senior Storage Qualification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/87927152774652614-senior-storage-qualification-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 4 years of experience working in storage and server system technical environments | Taipei, Taiwan | B |
| 92 | [Senior TPU Validation Engineer](https://www.google.com/about/careers/applications/jobs/results/112992800957440710-senior-tpu-validation-engineer) | 실리콘/시스템 검증·테스트 | - | 8 years of experience in SoC validation | Mountain View, CA, USA | B |
| 93 | [Senior Test Engineer, CMOS Backplane, Raxium](https://www.google.com/about/careers/applications/jobs/results/111347764058563270-senior-test-engineer-cmos-backplane-raxium) | 실리콘/시스템 검증·테스트 | Raxium | 4 years of experience with Silicon | Fremont, CA, USA | B |
| 94 | [Senior Test Engineer, Project Suncatcher, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/144065798422307526-senior-test-engineer-project-suncatcher-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud | 5 years of experience creating manufacturing test strategies that cover functional board level through to system tests | Sunnyvale, CA, USA | B |
| 95 | [SerDes Characterization Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/75140986816078534-serdes-characterization-engineer-platforms) | 실리콘/시스템 검증·테스트 | Platforms / Platforms Infrastructure Engineering | 2 years of experience in a hardware laboratory environment working with test instrumentation (oscilloscopes | Sunnyvale, CA, USA | B |
| 96 | [Silicon Product Engineering Manager, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/85820010680722118-silicon-product-engineering-manager-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 10 years of experience in silicon product engineering | Bengaluru, Karnataka, India | B |
| 97 | [Silicon Test and DFT Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/128113688589542086-silicon-test-and-dft-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 10 years of experience in test engineering | Haifa, Israel; Tel Aviv, Israel | B |
| 98 | [Silicon Test and DFT Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/101437199769051846-silicon-test-and-dft-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 10 years of experience in test engineering | Haifa, Israel; Tel Aviv, Israel | B |
| 99 | [Silicon Validation Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/111801896720573126-silicon-validation-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 3 years of experience with silicon design or with semiconductors (e | Sunnyvale, CA, USA | B |
| 100 | [Silicon Validation Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/94935603098854086-silicon-validation-lead-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 10 years of experience in bringing-up and validating SoCs | Bengaluru, Karnataka, India | B |
| 101 | [Silicon Validation Product Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/92264119482098374-silicon-validation-product-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 명시 없음 | Sunnyvale, CA, USA | B |
| 102 | [SoC Product Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/117688209529283270-soc-product-engineer-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 8 years of experience with industry-standard tools | Zhubei, Zhubei City, Hsinchu County, Taiwan; Taipei, Taiwan | B |
| 103 | [Software Engineer II, On-prem AI/TPU Infrastructure, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/74264784496665286-software-engineer-ii-on-prem-ai-tpu-infrastructure-google-cloud) | 실리콘/시스템 검증·테스트 | Google Cloud / AI and Infrastructure (AI2) | 1 year of experience with software development in one or more programming languages (e | Taipei, Taiwan | B |
| 104 | [Staff Manufacturing Test Development Engineer, Platforms Infrastructure](https://www.google.com/about/careers/applications/jobs/results/117946045005996742-staff-manufacturing-test-development-engineer-platforms-infrastructure) | 실리콘/시스템 검증·테스트 | Platforms Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in coding | Sunnyvale, CA, USA | B |
| 105 | [Staff Silicon Validation Engineer](https://www.google.com/about/careers/applications/jobs/results/127898875800232646-staff-silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | AI and Infrastructure (AI2) | 10 years of experience with hardware engineering | Sunnyvale, CA, USA | B |
| 106 | [CPU Performance Architect](https://www.google.com/about/careers/applications/jobs/results/110685761421877958-cpu-performance-architect) | 칩·시스템 아키텍처 | - | 8 years of experience with performance analysis | Mountain View, CA, USA |  |
| 107 | [ML Hardware Achitect](https://www.google.com/about/careers/applications/jobs/results/142197333029724870-ml-hardware-achitect) | 칩·시스템 아키텍처 | AI and Infrastructure (AI2) | 15 years of experience in computer architecture | Tel Aviv, Israel; Haifa, Israel |  |
| 108 | [Machine Learning Hardware Architect, Google Cloud Silicon](https://www.google.com/about/careers/applications/jobs/results/143335463929684678-machine-learning-hardware-architect-google-cloud-silicon) | 칩·시스템 아키텍처 | Google Cloud Silicon / AI and Infrastructure (AI2) | 10 years of experience in SoC engineering and architecture | Tel Aviv, Israel; Haifa, Israel |  |
| 109 | [Senior CPU Performance Architect](https://www.google.com/about/careers/applications/jobs/results/121715684114604742-senior-cpu-performance-architect) | 칩·시스템 아키텍처 | - | 8 years of experience with CPU microprocessor architecture or CPU micro-architecture | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA; Poughkeepsie, NY, USA |  |
| 110 | [Senior Software Engineer, XProf SOC Architect, Performance](https://www.google.com/about/careers/applications/jobs/results/75377129486721734-senior-software-engineer-xprof-soc-architect-performance) | 칩·시스템 아키텍처 | Performance / AI and Infrastructure (AI2) | 5 years of experience in software performance analysis and improvement | Sunnyvale, CA, USA |  |
| 111 | [Senior Staff CPU Microarchitecture Lead](https://www.google.com/about/careers/applications/jobs/results/102986058659963590-senior-staff-cpu-microarchitecture-lead) | 칩·시스템 아키텍처 | - | 15 years of experience with microprocessor architecture | Mountain View, CA, USA; Austin, TX, USA; Poughkeepsie, NY, USA |  |
| 112 | [Silicon AI/ML lead Hardware Architect, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/124753167664456390-silicon-ai-ml-lead-hardware-architect-google-cloud) | 칩·시스템 아키텍처 | Google Cloud / AI and Infrastructure (AI2) | 10 years of experience in architecture and micro-architecture design of graphics or Machine Learning (ML) or Ethernet/ROCE/UAL/NVlink scaleup/out fabrics or managing Low Precision/Mixed Precision Numerics/Vector processors/DSP processors or experience architecting networking ASICs | Bengaluru, Karnataka, India |  |
| 113 | [SoC Chip Architect, Google Cloud, Silicon](https://www.google.com/about/careers/applications/jobs/results/94363818397704902-soc-chip-architect-google-cloud-silicon) | 칩·시스템 아키텍처 | Silicon / AI and Infrastructure (AI2) | 10 years of experience leading the architectural definition of high-performance SoCs from concept through production | Tel Aviv, Israel; Haifa, Israel |  |
| 114 | [SoC Limits Management Lead](https://www.google.com/about/careers/applications/jobs/results/108321908058923718-soc-limits-management-lead) | 칩·시스템 아키텍처 | - | 15 years of industry experience in Power Management or Low-Power Design/Methodology | Mountain View, CA, USA; San Diego, CA, USA |  |
| 115 | [Staff CPU Architecture and Performance Architect](https://www.google.com/about/careers/applications/jobs/results/113322515933078214-staff-cpu-architecture-and-performance-architect) | 칩·시스템 아키텍처 | - | 10 years of experience with CPU architecture and performance modeling | Poughkeepsie, NY, USA; Austin, TX, USA; Mountain View, CA, USA; Portland, OR, USA |  |
| 116 | [Staff CPU Performance Architect](https://www.google.com/about/careers/applications/jobs/results/123299072126657222-staff-cpu-performance-architect) | 칩·시스템 아키텍처 | - | 10 years of experience with CPU microarchitecture design and performance modeling | Poughkeepsie, NY, USA; Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA |  |
| 117 | [RTL Design Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/131646372473381574-rtl-design-engineer-google-cloud) | RTL·IP 설계 | Google Cloud | 4 years of experience with digital logic design principles | Tel Aviv, Israel; Haifa, Israel |  |
| 118 | [Senior SOC and IP Design Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/86185143835730630-senior-soc-and-ip-design-engineer-google-cloud) | RTL·IP 설계 | Google Cloud / AI and Infrastructure (AI2) | 8 years of experience with digital reasoning design principles | Tel Aviv, Israel; Haifa, Israel |  |
| 119 | [Silicon Engineer, PhD, University Graduate, 2027 Start](https://www.google.com/about/careers/applications/jobs/results/127950560631366342-silicon-engineer-phd-university-graduate-2027-start) | RTL·IP 설계 | 2027 Start / AI and Infrastructure (AI2) | PhD degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience. | Sunnyvale, CA, USA |  |
| 120 | [Silicon Engineering Intern, PhD, Summer 2027](https://www.google.com/about/careers/applications/jobs/results/136529930677560006-silicon-engineering-intern-phd-summer-2027) | RTL·IP 설계 | Summer 2027 / Google Cloud | Currently pursuing a PhD degree in Electrical Engineering, Computer Engineering, Computer Science, or a related technical field. | Sunnyvale, CA, USA; Austin, TX, USA; Madison, WI, USA |  |
| 121 | [Silicon SoC RTL Design Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/101568427394507462-silicon-soc-rtl-design-lead-google-cloud) | RTL·IP 설계 | Google Cloud / Technical Infrastructure | 10 years of experience in RTL design cycle from IP to SoC | Bengaluru, Karnataka, India |  |
| 122 | [Staff Hardware Systems Design Engineer, Platforms Infrastructure](https://www.google.com/about/careers/applications/jobs/results/131301180314657478-staff-hardware-systems-design-engineer-platforms-infrastructure) | RTL·IP 설계 | Platforms Infrastructure / AI and Infrastructure (AI2) | 6 years of experience working in a hardware system design technical environment | Sunnyvale, CA, USA |  |
| 123 | [Hardware Engineering Intern, 2027](https://www.google.com/about/careers/applications/jobs/results/73308226560369350-hardware-engineering-intern-2027) | 보드·서버 HW·SI/PI | 2027 | Currently pursuing a Bachelor's, Master’s or PhD degree in Electrical Engineering, Computer Engineering, Computer Science, or related technical field. | Taipei, Taiwan; New Taipei, Banqiao District, New Taipei City, Taiwan |  |
| 124 | [Hardware Engineering Intern, PhD, Summer 2027](https://www.google.com/about/careers/applications/jobs/results/97352132356645574-hardware-engineering-intern-phd-summer-2027) | 보드·서버 HW·SI/PI | Summer 2027 / Platforms Infrastructure Engineering | Currently pursuing a PhD degree in Electrical Engineering, Mechanical Engineering, Computer Engineering, Computer Science, or a related technical field. | Mountain View, CA, USA; Ann Arbor, MI, USA; Atlanta, GA, USA; Austin, TX, USA; Boulder, CO, USA; Cambridge, MA, USA; Bellevue, WA, USA; Chicago, IL, USA; Irvine, CA, USA; Kirkland, WA, USA; Los Angeles, CA, USA; Madison, WI, USA; New York, NY, USA; Palo Alto, CA, USA; Portland, OR, USA; Pittsburgh, PA, USA; Raleigh, NC, USA; Durham, NC, USA; Reston, VA, USA; Redmond, WA, USA; Redwood City, CA, USA; San Diego, CA, USA; Goleta, CA, USA; San Bruno, CA, USA; Seattle, WA, USA; San Francisco, CA, USA; San Jose, CA, USA; Santa Cruz, CA, USA; South San Francisco, CA, USA; Sunnyvale, CA, USA; Washington D.C., DC, USA |  |
| 125 | [Senior Rack Power Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/120211775546106566-senior-rack-power-engineer-platforms) | 보드·서버 HW·SI/PI | Platforms / AI and Infrastructure (AI2) | 4 years of experience working in a power converter design technical environment including AC/DC | Sunnyvale, CA, USA |  |
| 126 | [Senior Specialized Hardware Engineer, Cloud Compute Hardware](https://www.google.com/about/careers/applications/jobs/results/89428046276108998-senior-specialized-hardware-engineer-cloud-compute-hardware) | 보드·서버 HW·SI/PI | Cloud Compute Hardware | 4 years of experience in hardware quality | Sunnyvale, CA, USA; Austin, TX, USA |  |
| 127 | [Design Team Manager, Servers, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/135752872041030342-design-team-manager-servers-google-cloud) | 엔지니어링 매니저 | Google Cloud / AI and Infrastructure (AI2) | 10 years of experience in RTL design cycle from IP to SoC | Tel Aviv, Israel; Haifa, Israel |  |
| 128 | [Embedded Engineering Manager, Laptops and Tablets Platform Bring-ups](https://www.google.com/about/careers/applications/jobs/results/128261027442631366-embedded-engineering-manager-laptops-and-tablets-platform-bring-ups) | 엔지니어링 매니저 | Laptops and Tablets Platform Bring-ups / Platforms & Devices | 8 years of experience in embedded or kernel software development | Bengaluru, Karnataka, India |  |
| 129 | [Engineering Manager, Infrastructure](https://www.google.com/about/careers/applications/jobs/results/129429816892891846-engineering-manager-infrastructure) | 엔지니어링 매니저 | Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA |  |
| 130 | [Engineering Manager, Node Performance Team](https://www.google.com/about/careers/applications/jobs/results/101795548486345414-engineering-manager-node-performance-team) | 엔지니어링 매니저 | Node Performance Team / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA |  |
| 131 | [Senior Engineering Manager, Cross Platform Test Infrastructure, Platforms and Infrastructure Engineering](https://www.google.com/about/careers/applications/jobs/results/92228325224653510-senior-engineering-manager-cross-platform-test-infrastructure-platforms-and-infrastructure-engineering) | 엔지니어링 매니저 | Platforms and Infrastructure Engineering / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA |  |
| 132 | [Senior Manager, Firmware Engineering, Modem Protocol Stack](https://www.google.com/about/careers/applications/jobs/results/94165415604691654-senior-manager-firmware-engineering-modem-protocol-stack) | 엔지니어링 매니저 | Modem Protocol Stack / Platforms & Devices (Pixel) | 12 years of experience in software engineering with cellular modem baseband or protocol stack software | New Taipei, Banqiao District, New Taipei City, Taiwan |  |
| 133 | [Silicon Software Engineering Manager, Embedded Systems](https://www.google.com/about/careers/applications/jobs/results/72392324784497350-silicon-software-engineering-manager-embedded-systems) | 엔지니어링 매니저 | Embedded Systems | 8 years of experience with interface protocols (e | Bengaluru, Karnataka, India |  |
| 134 | [Silicon Test Engineering Manager, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/123567962849190598-silicon-test-engineering-manager-google-cloud) | 엔지니어링 매니저 | Google Cloud / AI and Infrastructure (AI2) | 10 years of experience in semiconductor ATE test engineering | Bengaluru, Karnataka, India |  |
| 135 | [Software Engineer Manager II, Diagnostics Infrastructure](https://www.google.com/about/careers/applications/jobs/results/78213568838673094-software-engineer-manager-ii-diagnostics-infrastructure) | 엔지니어링 매니저 | Diagnostics Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA |  |
| 136 | [Software Engineer Manager II, Embedded Systems/Firmware](https://www.google.com/about/careers/applications/jobs/results/135054995690005190-software-engineer-manager-ii-embedded-systems-firmware) | 엔지니어링 매니저 | Embedded Systems/Firmware / Google Cloud | 8 years of experience in software development | Sunnyvale, CA, USA |  |
| 137 | [Software Engineer Manager II, Firmware Laptops and Tablets](https://www.google.com/about/careers/applications/jobs/results/139843712426353350-software-engineer-manager-ii-firmware-laptops-and-tablets) | 엔지니어링 매니저 | Firmware Laptops and Tablets | 8 years of experience in software development | Boulder, CO, USA |  |
| 138 | [Software Engineer Manager II, Node Platform Infrastructure](https://www.google.com/about/careers/applications/jobs/results/125313245358498502-software-engineer-manager-ii-node-platform-infrastructure) | 엔지니어링 매니저 | Node Platform Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in software development | San Francisco, CA, USA; Sunnyvale, CA, USA |  |
| 139 | [Software Engineer Manager, TPU Silicon Validation](https://www.google.com/about/careers/applications/jobs/results/116192177930805958-software-engineer-manager-tpu-silicon-validation) | 엔지니어링 매니저 | TPU Silicon Validation / AI and Infrastructure (AI2) | 8 years of experience in software development using C and C++ | Sunnyvale, CA, USA |  |
| 140 | [Software Engineering Manager, AI/ML Infrastructure and Performance Engineering](https://www.google.com/about/careers/applications/jobs/results/91752976497943238-software-engineering-manager-ai-ml-infrastructure-and-performance-engineering) | 엔지니어링 매니저 | AI/ML Infrastructure and Performance Engineering | 8 years of experience with software engineering | Bengaluru, Karnataka, India |  |
| 141 | [Software Engineering Manager, Cloud AI/ML Infrastructure](https://www.google.com/about/careers/applications/jobs/results/131418415741969094-software-engineering-manager-cloud-ai-ml-infrastructure) | 엔지니어링 매니저 | Cloud AI/ML Infrastructure | 8 years of experience in software development | Taipei, Taiwan |  |
| 142 | [Software Engineering Manager, Cloud Diagnostics](https://www.google.com/about/careers/applications/jobs/results/141689835399062214-software-engineering-manager-cloud-diagnostics) | 엔지니어링 매니저 | Cloud Diagnostics / AI and Infrastructure (AI2) | 8 years of experience in software development | Taipei, Taiwan |  |
| 143 | [Software Engineering Manager, Embedded Software](https://www.google.com/about/careers/applications/jobs/results/120299949077209798-software-engineering-manager-embedded-software) | 엔지니어링 매니저 | Embedded Software | 8 years of experience in software development in Embedded domain | New Taipei, Banqiao District, New Taipei City, Taiwan |  |
| 144 | [Software Engineering Manager, Fabric Infrastructure](https://www.google.com/about/careers/applications/jobs/results/132715851273904838-software-engineering-manager-fabric-infrastructure) | 엔지니어링 매니저 | Fabric Infrastructure / AI and Infrastructure (AI2) | 8 years of experience in software development | New York, NY, USA; Sunnyvale, CA, USA |  |
| 145 | [Software Engineering Manager, High Performance Networking](https://www.google.com/about/careers/applications/jobs/results/97769504125133510-software-engineering-manager-high-performance-networking) | 엔지니어링 매니저 | High Performance Networking / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA |  |
| 146 | [Software Engineering Manager, Kernel Development](https://www.google.com/about/careers/applications/jobs/results/137762597834236614-software-engineering-manager-kernel-development) | 엔지니어링 매니저 | Kernel Development / AI and Infrastructure (AI2) | 8 years of experience in software development | Sunnyvale, CA, USA | S |
| 147 | [Software Engineering Manager, Pixel Storage UFS](https://www.google.com/about/careers/applications/jobs/results/104651162719789766-software-engineering-manager-pixel-storage-ufs) | 엔지니어링 매니저 | Pixel Storage UFS | 8 years of experience in software development in embedded domain such as C and Kernel | New Taipei, Banqiao District, New Taipei City, Taiwan | S |
| 148 | [Software Engineering Manager, Server System, Cloud Platforms Infrastructure](https://www.google.com/about/careers/applications/jobs/results/140751814541615814-software-engineering-manager-server-system-cloud-platforms-infrastructure) | 엔지니어링 매니저 | Cloud Platforms Infrastructure / Google Cloud | 8 years of experience in software development | Taipei, Taiwan |  |
| 149 | [TPU Validation Manager](https://www.google.com/about/careers/applications/jobs/results/136388216889451206-tpu-validation-manager) | 엔지니어링 매니저 | - | 8 years of experience in SoC validation | Mountain View, CA, USA |  |
| 150 | [Validation Manager](https://www.google.com/about/careers/applications/jobs/results/80362112269853382-validation-manager) | 엔지니어링 매니저 | - | 10 years of experience in silicon bring-up | Tel Aviv, Israel; Haifa, Israel |  |

관심매칭: S = 커널/드라이버/PCIe·NVMe/가상화/부트·스토리지 축과 직접 일치, A = 펌웨어·시스템SW·인터커넥트로 인접, B = 검증·런타임·성능 인프라로 진입 가능. 자동 규칙이며 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 Senior Staff Software Engineer, Systems and Virtualization, Google Compute Engine

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Staff Software Engineer, Systems and Virtualization, Google Compute Engine |
| 팀/조직 | Google Compute Engine / AI and Infrastructure (AI2) |
| 근무지 | Seattle, WA, USA |
| 경력 요건 | 8 years of experience in systems software engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-12-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/105913869146170054-senior-staff-software-engineer-systems-and-virtualization-google-compute-engine |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in systems software engineering, software architecture, and low-level programming in C++ and Rust.
- 5 years of experience with design and architecture; and testing/launching software products.
- Experience architecting and shipping large-scale systems software (e.g., virtualization, hypervisors/VMMs, OS kernels, or cloud infrastructure).
- Experience leading cross-organizational technical strategy and mentoring senior engineers.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- Experience leading large-scale C++-to-Rust migrations, C++/Rust interoperability (FFI), and establishing idiomatic Rust standards across an organization.
- Experience applying AI/agentic coding workflows, LLM-assisted code translation, or automated refactoring tools to production systems.
- Experience with Linux/KVM, Virtual Machine Monitors, hardware virtualization, and security sandboxing.
- Expertise in functional verification for critical infrastructure, including differential fuzzing, property-based testing, or equivalence checking.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

As a Senior Staff Software Engineer on Google Compute Engine’s team, you will lead the technical strategy and execution to modernize Google Cloud’s foundational virtualization stack into memory-safe Rust. You will pioneer the use of agentic AI coding workflows, automated migration pipelines, and C++/Rust interoperability tooling to transform mission-critical, low-level C++ systems code into high-performance, standalone Rust. Beyond core virtualization, you will serve as a key technical catalyst driving Rust architecture, tooling standards, and engineering adoption across Google Compute Engine.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $262000 - $364000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects.
- Influence and coach a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Execute large-scale transformation of critical virtualization and host systems code (including Virtual Machine Monitor and node infrastructure components) into idiomatic, memory-safe Rust.
- Lead agentic coding techniques, AI-assisted migration workflows, and modern C++/Rust interoperability tooling to dramatically accelerate code conversion velocity while improving modularity and maintainability.

### 3.2 Software Engineer, PhD, Early Career, Networking, 2026 Start

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, PhD, Early Career, Networking, 2026 Start |
| 팀/조직 | 2026 Start |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | PhD degree in Computer Science, Electrical Engineering, or a related technical field. |
| 고용형태 | Full-time |
| 게시일 | 2025-12-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/126485952255140550-software-engineer-phd-early-career-networking-2026-start |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- PhD degree in Computer Science, Electrical Engineering, or a related technical field.
- Experience coding in one of the following programming languages including but not limited to: C, C++, Java or Golang.
- Experience in software development, with a focus on areas such as large-scale distributed systems and networking.
- Experience in algorithms, complexity analysis, and system design.

##### Preferred qualifications

- Experience working with SmartNIC technologies.
- Ability to act as a generalist software engineer blending technical execution with program management and process optimization.
- Ability to lead multiple workstreams with attention to detail.
- Ability to write and review code, ensuring adherence to best practices in style, accuracy, testability, and efficiency.
- Ability to investigate, diagnose, and resolve technical issues by analyzing root causes and impact.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

We seek innovative engineers with various expertise, including information retrieval, distributed computing, large-scale system design, networking, data storage, security and AI/ML. Within Google Cloud, the AI and Infrastructure(AI2) organization is at the forefront of creating groundbreaking AI/ML capabilities. We are responsible for designing and managing the software, hardware, and Machine Learning (ML) systems infrastructure that power essential Google services such as search and YouTube, as well as Google Cloud products.

As a PhD Software Engineer within AI2, your specialized research expertise will be instrumental in solving complex, real world problems on an unprecedented scale. You will engage in innovative projects spanning areas like AI/ML, networking, data storage, security, and distributed systems.

##### Responsibilities

- Develop kernel drivers for the various Infrastructure Processing Units (IPUs)/Network Interface Cards (NICs) in our portfolio, and ensuring that end-to-end systems built with these devices achieve the scale, reliability, performance expected of networking, and that such systems interact well within the Google Cloud ecosystem.

### 3.3 Software Engineer, PhD, Google Compute Engine Node

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, PhD, Google Compute Engine Node |
| 팀/조직 | Google Compute Engine Node / AI and Infrastructure (AI2) |
| 근무지 | Hyderabad, Telangana, India |
| 경력 요건 | PhD in Computer Science, Computer Engineering, Electrical Engineering, or a related technical field, or currently pursuing a PhD with formal thesis submission c |
| 고용형태 | Full-time |
| 게시일 | 2026-12-11 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/109223381965906630-software-engineer-phd-google-compute-engine-node |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- PhD in Computer Science, Computer Engineering, Electrical Engineering, or a related technical field, or currently pursuing a PhD with formal thesis submission completed prior to the start date.
- Experience programming in one or more systems languages (C, C++, Go, or Python).
- Research or engineering experience in computer systems, operating systems, virtualization, computer architecture, or distributed systems.

##### Preferred qualifications

- Experience with Linux kernel internals, hypervisor subsystems (KVM), or UEFI/EDK II firmware.
- Experience with hardware-software co-design across x86, Arm, or GPU and accelerator platforms.
- Experience designing low-level profiling tools, cloud benchmarks, or automated configuration-optimization and AI-assisted diagnostic pipelines.
- Track record of peer-reviewed publications in systems or architecture venues, or contributions to open-source systems projects.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
As a key member of a small and versatile team, you design, test, deploy and maintain software solutions.

We seek innovative engineers with various expertise, including information retrieval, distributed computing, large-scale system design, networking, data storage, security and AI/ML.  
  
Within Google Cloud, the AI and Infrastructure(AI2) organization is at the forefront of creating groundbreaking AI/ML capabilities. We are responsible for designing and managing the software, hardware, and Machine Learning (ML) systems infrastructure that power essential Google services such as Search and YouTube, as well as Google Cloud products.  
  
As a PhD Software Engineer within AI2, your specialized research expertise will be instrumental in solving complex, real-world problems on an unprecedented scale. You'll engage in innovative projects spanning areas like networking, data storage, security, and distributed systems.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Design, prototype from first principles, and deploy production systems software spanning virtualization firmware (UEFI/EDK II), Linux kernel and hypervisor interfaces, VM boot paths, or performance instrumentation across Google Compute Engine.
- Formulate and solve ambiguous systems optimization challenges—reducing tail latency and CPU jitter, advancing multi-objective workload configuration search, and automating regression diagnosis across CPU, GPU, and accelerator fleets.
- Collaborate across hardware, Google Cloud Titanium silicon offload, networking, storage, and guest OS teams to validate, benchmark, and bring up next-generation compute and AI platforms into production.
- Scope open-ended technical initiatives independently defining research questions, experimental methodology, and execution milestones without step-by-step direction—to drive measurable architectural outcomes.
- Engage with the systems research and open-source communities (Linux/KVM, UEFI/EDK II, PerfKit Benchmarker, and Google Cloud Cluster Toolkit) to translate research insights into cloud-scale impact.

### 3.4 Staff Software Engineer, AI and Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, AI and Infrastructure |
| 팀/조직 | AI and Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/132880153100329670-staff-software-engineer-ai-and-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 5 years of experience testing, and launching software products.
- 5 years of experience building and developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage, or hardware architecture.
- 3 years of experience with software design and architecture.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- Experience with Linux internals, cluster management, system architecture, virtualization, and security.
- Experience with system software, virtualization, distributed systems and complex multi-component software systems.
- Experience in developing and releasing system software products and C/C++ programming skills.
- Passion for reliability, efficiency, and scale.

##### About the job

Google Cloud’s mission is to make every business successful through AI by combining cutting-edge technology, infrastructure, and talent. AI/ML software engineers in Cloud bridge the gap between pioneering models and a massive product vehicle reaching billions. Our talent density and AI-powered tools drive rapid development, rooted in a culture of empowerment and a bias to action. In this role, you aren’t just building technology; you’re shaping the frontier of enterprise and driving the evolution of advanced models.

Our team develops Borglet which is Google’s “node agent”, responsible for managing the life cycle of all user processes that run on all our machines. The Borglet Infrastructure group in Borglet is a team of 30 Software Engineers (SWEs) (distributed between Sunnyvale and Warsaw) developing core pieces of Borglet (software architecture, runtime, machine management, storage) to deliver the container infrastructure that is scalable, extensible, efficient and secure. The team is focused on key large initiatives in MSCA like ML/AI Infrastructure (GPU/TPUs in cluster management system), security, capacity fungibility, warp space (TI VMs).

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Design, implement, and analyze computer systems and their interactions with the kernel and hardware.
- Collaborate with partner teams as well as users across Google (e.g., Compute Infrastructure team, Machine Learning (ML) teams, Hardware Platform teams, Site Reliability Engineering SRE teams, Google's internal and Cloud users).
- Solve ambiguous and high impact problems.
- Conduct strategic planning and tactical execution in complex projects. Cross-coordinate across partner teams in Warsaw.
- Develop junior engineers on the team.

### 3.5 Staff Software Engineer, Cloud Confidential Computing

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Cloud Confidential Computing |
| 팀/조직 | Cloud Confidential Computing / Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-20 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/101915577789883078-staff-software-engineer-cloud-confidential-computing |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience testing, and launching software products.
- 5 years of experience building software for data privacy or security (e.g., identity and access management).
- 3 years of experience with software design and architecture.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with hardware based system security, confidential computing and hardware security standards including end-to-end security bring-up and validation across custom or accelerator hardware platforms.
- Deep expertise in I/O virtualization subsystems and high-speed interconnects.
- Track record of resolving low-level security/performance issues at scale, and collaborating with external silicon partners.

##### About the job

Google Cloud's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google Cloud's needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. You will anticipate our customer needs and be empowered to act like an owner, take action and innovate. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects and Influence and coach a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Manage project priorities, deadlines, and deliverables.
- Design, develop, test, deploy, maintain, and enhance large-scale software solutions.
- Guide an engineering team spanning Linux kernel integration, boot integrity, device attestation, and link security while collaborating with external silicon vendors and internal system partners.

### 3.6 Staff Software Engineer, Drivers and Systems Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Drivers and Systems Engineering |
| 팀/조직 | Drivers and Systems Engineering / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/77665290493534918-staff-software-engineer-drivers-and-systems-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience testing, and launching software products.
- 5 years of experience working with embedded operating systems.
- 3 years of experience with software design and architecture.
- Experience in Kernel Drivers and GPU Drivers

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- People management experience in a technical environment.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects.
- Influence and coach a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Manage project priorities, deadlines, and deliverables.
- Design, develop, test, deploy, maintain, and enhance large-scale software solutions.

### 3.7 Staff Software Engineer, Kernel Security

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Kernel Security |
| 팀/조직 | Kernel Security / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/108376222215348934-staff-software-engineer-kernel-security |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience building software for data privacy or security (e.g., identity and access management).
- 5 years of experience testing, and launching software products.
- Experience developing and debugging Linux kernel code.
- Experience in low-level systems programming languages (e.g., C++ or C).

##### Preferred qualifications

- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience analyzing, defending against, or architecting systems resilient to automated threat discovery, AI-accelerated vulnerability identification, and machine-speed exploit synthesis.
- Experience with Confidential Computing and hardware-enforced isolation architectures (e.g., AMD SEV-SNP, Intel TDX, ARM CCA, or pKVM).
- Experience with advanced system vulnerability analysis, custom hypervisor fuzzing (e.g., syzkaller, AFL++), variant analysis, and exploit-primitive neutralization.
- Active upstream contributor to the Linux kernel (specifically KVM, memory management, or security subsystems) or open-source virtualization projects (e.g., Rust-VMM, Cloud Hypervisor, QEMU, crosvm).

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

The CoreOS Kernel Security team is responsible for the security of the Linux Kernel and virtualization stack at Google. One of our core responsibilities is the security and integrity of Google’s ProdKernel the Linux kernel running our global fleet. Operating within Platforms Infrastructure Engineering (PIE), our team researches, designs, and deploys host-level security mechanisms and hypervisor boundaries protecting Google's core compute infrastructure across Search, Cloud, YouTube, and Workspace. Because traditional reactive patching cannot keep pace with automated exploit cycles, our mission is to build resilient, structural isolation boundaries and exploit-neutralizing mitigation that withstand machine-speed adversary attacks.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Develop and deploy structural hardening features across the Linux kernel, KVM, and VMMs to eliminate whole classes of bugs (e.g., Address Space Isolation, secure hypercalls).
- Leverage hardware-assisted virtualization security (AMD SEV-SNP, Intel TDX, pKVM) to enforce strong isolation for untrusted workloads.
- Harden guest-to-host isolation boundaries (virtio, device models, VMM control planes) against breakout attempts and autonomous exploit primitives.
- Guide security decisions across PIE, reviewing new CPU, hardware, and OS features for isolation and microarchitectural flaws.
- Build automated tooling and pipelines to proactively discover vulnerabilities using AI models, autonomous agents, and continuous fuzzing, driving rapid triage and patching across the kernel and virtualization stack.

### 3.8 Staff Software Engineer, Linux Kernel

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Linux Kernel |
| 팀/조직 | Linux Kernel / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-10-30 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/113715040510452422-staff-software-engineer-linux-kernel |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 5 years of experience testing, and launching software products.
- 5 years of experience building and developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage, or hardware architecture.
- 3 years of experience with software design and architecture.
- Experience with computer architecture, operating system and Kernel programming.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with Linux Kernel, CPU scheduling, memory management and virtualization.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Google’s Kernel Resource Management team is hiring a Staff Software Engineer to shape the future of our compute infrastructure. In this role, you will drive the technical strategy and architecture for core Linux kernel subsystems, primarily focusing on memory management and CPU scheduling. Your work will directly impact Google's global fleet by maximizing efficiency, scaling throughput, and innovating in advanced areas like low-overhead virtualization, memory tiering, and kernel security hardening. If you are an expert in OS kernels and computer architecture with a track record of leading high-impact systems engineering initiatives, join us to solve complex, low-level software challenges at an unprecedented scale.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Drive the technical strategy and architecture for essential Linux kernel subsystems, including memory management, CPU scheduling, BPF, and filesystems.
- Own the scoping and strategy for critical systems engineering initiatives, guiding technical teams through ambiguous, low-level software challenges to meet the demands of Google's compute infrastructure.
- Partner with Tech Leads, Engineering Managers, and cross-functional leadership across Platform Infrastructure and Google Cloud to align project roadmaps and establish clear technical boundaries.
- Oversee end-to-end project execution to ensure teams successfully deliver on critical technical milestones.
- Advocate for testing methodologies, system optimizations, and performance profiling to eliminate code regressions, reduce failure rates, and uphold fleet efficiency and data integrity.

### 3.9 Staff Software Engineer, Migration

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Migration |
| 팀/조직 | Migration / Google Cloud |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience in software development in C |
| 고용형태 | Full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/84788943651775174-staff-software-engineer-migration |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development in C, C++, Go, or Rust.
- Experience building backup, replication, or migration agents for Linux, including making changes at the kernel level (for example, kernel modules, block layer, or device-mapper).
- Experience with Linux systems programming, especially storage, filesystems, and the block I/O path.
- Experience with public cloud platforms.

##### Preferred qualifications

- Experience leading projects and setting technical direction for a team.
- Experience with eBPF for tracing or I/O tracking.
- Experience supporting kernel modules across multiple distributions and kernel versions (packaging, DKMS, Secure Boot signing), or contributing upstream to the Linux kernel.
- Experience with virtualization technologies such as VMware, KVM, or QEMU, and VM disk formats like VMDK and QCOW2.
- Experience with disaster recovery products or large-scale data transfer systems.

##### About the job

Google Cloud's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google Cloud's needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. You will anticipate our customer needs and be empowered to act like an owner, take action and innovate. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

We replace manual migration toil with scalable, intelligent automation. Our team engineers specialized agentic AI products capable of deeply understanding legacy infrastructure, applications, and complex operational dependencies. We orchestrate the end-to-end cloud journey by autonomously modernizing infrastructure, designing target architectures, optimizing price/performance, and deploying on-premises or cross-cloud workloads into cloud-native paradigms. We co-innovate with cross-functional teams and partners to ensure these products scale, maintain rigorous enterprise security guardrails, and meet strict performance requirements. By fundamentally changing the economics and speed of cloud transformation, we accelerate workload transformation and time-to-value on Google Cloud.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Design and build the Linux components of our migration platform, including in-guest agents and kernel-level components for changed-block tracking (block layer, device-mapper, kernel modules, eBPF).
- Make sure migrations are reliable, consistent, and fast across the distributions our customers run, including RHEL, Rocky/Alma, SLES, Ubuntu, Debian, and Oracle Linux, and across a wide spread of kernel versions.
- Handle the storage setups customers actually use, such as ext4, XFS, LVM, and software RAID.
- Make sure migrated machines boot and run cleanly on Google Cloud (initramfs, drivers, networking).
- Own your area end to end, from design through launch and production support.

### 3.10 Staff Software Engineer, Pixel Graphics GPU Software

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Pixel Graphics GPU Software |
| 팀/조직 | Pixel Graphics GPU Software / Platforms & Devices |
| 근무지 | Mountain View, CA, USA; San Diego, CA, USA |
| 경력 요건 | 8 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/77824301993992902-staff-software-engineer-pixel-graphics-gpu-software |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in low level systems programming languages (e.g., C++ or C).
- 5 years of experience developing and maintaining device drivers that interface software with hardware.
- 3 years of experience with software design, architecture, and technical leadership.
- Experience with Graphics Processing Units (GPUs) and mobile GPUs.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- Experience specifically writing or contributing to graphics drivers.
- Experience analyzing and optimizing GPU-accelerated applications, such as high-end games, image processing, or GPU applications.
- Proficiency in C++, GPU Programming, and familiarity with Rust.
- Knowledge of Mobile GPU architectures and mobile-specific graphics optimization.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

As a member of Pixel's Graphics Processing Unit (GPU) driver team, you will share ownership of the kernel GPU driver and the user-space graphics driver stack. You will be involved in developing new features, devising performance improvements, bringing silicon up, debugging testing problems, and in identifying future requirements for both software and hardware in Pixel products.  
  
The Platforms and Devices team encompasses Google's various computing software platforms across environments, as well as our first party devices and services that combine the best of Google AI, software, and hardware. Teams across this area research, design, and develop new technologies to make our user's interact with computing faster and more seamless, building experiences for our users around the world.

The Platforms and Devices team encompasses Google's various computing software platforms across environments (desktop, mobile, applications), as well as our first party devices and services that combine the best of Google AI, software, and hardware. Teams across this area research, design, and develop new technologies to make our user's interaction with computing faster and more seamless, building innovative experiences for our users around the world.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on projects, advising Android, Pixel, and Silicon leadership on performance and feature opportunities in graphics hardware and software.
- Influence, coach, and lead a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Develop GPU graphics and compute technologies spanning the full GPU software and hardware stack.
- Evaluate and bring up devices, collaborating with product and engineering teams to define the role and requirements of the GPU in future product designs.

### 3.11 Staff Software Engineer, Virtual Machines

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Virtual Machines |
| 팀/조직 | Virtual Machines / Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience leading projects and designing |
| 고용형태 | Full-time |
| 게시일 | 2026-09-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/80261150742061766-staff-software-engineer-virtual-machines |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience leading projects and designing, analyzing, and troubleshooting distributed systems.
- 2 years of experience working with Kubernetes.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- 2 years of experience with Linux Kernel.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The Google Distributed Cloud (GDC) air-gapped Virtual Machine (VM) team is responsible for supporting a VM offering for both GDC Air-gapped. We provide an end-to-end, cloud-like experience for managing VMs in a secure private cloud (GDCag). Our product is built on kube-virt and provides well integrated storage, networking, and compute features for private cloud clusters.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects.
- Influence and coach a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Manage project priorities, deadlines, and deliverables.
- Design, develop, test, deploy, maintain, and enhance large-scale software solutions.

### 3.12 Senior Software Engineer, Embedded Systems, Silicon

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Embedded Systems, Silicon |
| 팀/조직 | Silicon |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 5 years of experience with software development in one or more programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-12-04 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/138425062179906246-senior-software-engineer-embedded-systems-silicon |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience with software development in one or more programming languages (e.g., C, C++).
- 3 years of experience working with embedded operating systems or embedded development for microcontrollers.
- Experience with Linux or Android device drivers.
- Experience with Linux Kernel.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- Experience developing and debugging Linux kernel software and device drivers.
- Experience in hardware-software co-design, influencing hardware architecture from a software perspective, and building hardware-software integration prototypes for mobile SoCs.
- Experience characterizing system-level power, thermal, and memory bandwidth metrics and profiling across Linux kernel, system software, and Android frameworks.
- Experience working with system components including CPU, GPU, TPU/NPU, memory subsystems, and PCIe.
- Experience with Android application development using Java or Kotlin and working across cross-functional teams to launch features.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
As a Senior Software Engineer, you will work closely with chip architects to design and test software for Google's future custom mobile processors (SoCs). In this role, you will build software prototypes that span from Android apps and frameworks down to the Linux kernel and hardware drivers, measure power, performance, and memory efficiency, and give hardware teams data-backed feedback to shape the next generation of silicon.Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Collaborate with hardware architects to define system software requirements and co-design specifications for future silicon generations.
- Develop and integrate system software across the stack from Android applications and frameworks to Linux kernel, Board Support Package (BSP), and hardware accelerators.
- Modify Android stack layers, including kernel, drivers, and frameworks, to enable new silicon capabilities and conduct comparative mobile SoC analyses.
- Build high-fidelity software prototypes, proof-of-concept systems, and experiments to validate proposed hardware-software architectural designs.
- Characterize model quality, power consumption, thermal behavior, and memory usage across custom SoC architectures.

### 3.13 Senior Software Engineer, Embedded Systems/Firmware, AI and Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Embedded Systems/Firmware, AI and Infrastructure |
| 팀/조직 | AI and Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 5 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-06-17 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/84054195811820230-senior-software-engineer-embedded-systems-firmware-ai-and-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience in low level systems programming languages (e.g. C++ or C)
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.
- 3 years of experience working with embedded operating systems.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 5 years of experience with data structures/algorithms.
- 1 year of experience in a technical leadership role.
- Experience developing accessible technologies.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

Behind everything our users see online is the architecture built by the Technical Infrastructure team to keep it running. From developing and maintaining our data centers to building the next generation of Google platforms, we make Google's product portfolio possible. We're proud to be our engineers' engineers and love voiding warranties by taking things apart so we can rebuild them. We keep our networks up and running, ensuring our users have the best and fastest experience possible.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $253000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Write and test product or system development code.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Contribute to existing documentation or educational content and adapt content based on product/program updates and user feedback.
- Triage product or system issues and debug/track/resolve by analyzing the sources of issues and the impact on hardware, network, or service operations and quality.
- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.

### 3.14 Senior Software Engineer, Embedded Systems/Firmware, Platforms Infrastructure Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Embedded Systems/Firmware, Platforms Infrastructure Engineering |
| 팀/조직 | Platforms Infrastructure Engineering / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 5 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2024-08-15 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/89197271123403462-senior-software-engineer-embedded-systems-firmware-platforms-infrastructure-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience in low level systems programming languages (e.g. C++ or C).
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.
- 3 years of experience working with embedded operating systems.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 5 years of experience with data structures/algorithms.
- 1 year of experience in a technical leadership role.
- Experience developing accessible technologies.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Write and test product or system development code.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Contribute to existing documentation or educational content and adapt content based on product/program updates and user feedback.
- Triage product or system issues and debug/track/resolve by analyzing the sources of issues and the impact on hardware, network, or service operations and quality.
- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.

### 3.15 Senior Software Engineer, Embedded Systems/Firmware, Platforms and Devices

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Embedded Systems/Firmware, Platforms and Devices |
| 팀/조직 | Platforms and Devices / Platforms & Devices |
| 근무지 | Mountain View, CA, USA; San Jose, CA, USA; Seattle, WA, USA; New York, NY, USA |
| 경력 요건 | 5 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-12-04 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/116477023383102150-senior-software-engineer-embedded-systems-firmware-platforms-and-devices |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience in low level systems programming languages (e.g., C++ or C).
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.
- 3 years of experience working with embedded operating systems.
- Experience developing, debugging, or maintaining device drivers.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- 5 years of experience with data structures and algorithms.
- 1 year of experience in a technical leadership role.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

The Platforms and Devices team encompasses Google's various computing software platforms across environments (desktop, mobile, applications), as well as our first party devices and services that combine the best of Google AI, software, and hardware. Teams across this area research, design, and develop new technologies to make our user's interaction with computing faster and more seamless, building innovative experiences for our users around the world.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Write and test product or system development code.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Contribute to existing documentation or educational content and adapt content based on product/program updates and user feedback.
- Triage product or system issues and debug/track/resolve by analyzing the sources of issues and the impact on hardware, network, or service operations and quality.
- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.

### 3.16 Senior Software Engineer, Embedded Systems/Firmware, Platforms and Devices

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Embedded Systems/Firmware, Platforms and Devices |
| 팀/조직 | Platforms and Devices / Google Cloud |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 5 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/83493088667804358-senior-software-engineer-embedded-systems-firmware-platforms-and-devices |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience in low level systems programming languages (e.g. C++ or C)
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.
- 3 years of experience working with embedded operating systems.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 5 years of experience with data structures/algorithms.
- 1 year of experience in a technical leadership role.
- Experience developing accessible technologies.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

Behind everything our users see online is the architecture built by the Technical Infrastructure team to keep it running. From developing and maintaining our data centers to building the next generation of Google platforms, we make Google's product portfolio possible. We're proud to be our engineers' engineers and love voiding warranties by taking things apart so we can rebuild them. We keep our networks up and running, ensuring our users have the best and fastest experience possible.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Write and test product or system development code.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Contribute to existing documentation or educational content and adapt content based on product/program updates and user feedback.
- Triage product or system issues and debug/track/resolve by analyzing the sources of issues and the impact on hardware, network, or service operations and quality.
- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.

### 3.17 Senior Staff Software Engineer, Embedded Systems, Firmware

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Staff Software Engineer, Embedded Systems, Firmware |
| 팀/조직 | Firmware / Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-12-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/128318806563922630-senior-staff-software-engineer-embedded-systems-firmware |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 7 years of experience working with embedded operating systems.
- 5 years of experience with design and architecture; and testing/launching software products.
- Experience with C or C++.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 5 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

As an ASIC-Software Firmware Architect, you will guide Google’s TPU firmware design across multiple chip generations. You will drive architecture for Security, Power Management, and Telemetry across microcontrollers in an embedded distributed system with real-time constraints and direct hardware interaction.

Bridging hardware and software, you will collaborate with silicon teams to co-engineer TPU capabilities and upper-layer software teams to build interfaces. You will ensure platform reliability, addressing system-level challenges through rigorous engineering.

Working with end-users, you will help shape the developer experience for ML practitioners. Google’s end-to-end integration from chip to data center offers a unique opportunity to impact the entire TPU system.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $262000 - $364000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Drive the long-term technical goal and architecture for Google’s next-generation TPU firmware, solving complex system-level issues across Security, Power Management, and Telemetry.
- Act as a technical multiplier and domain expert, mentoring executive engineers and fostering a culture of engineering, high reliability, and innovation across distributed ASIC-Software teams.
- Forge partnerships across organizational boundaries, bridging silicon design, software infrastructure, and data center deployment teams to co-engineer end-to-end TPU capabilities.
- Define and execute multi-year technical roadmaps for multi-generational chip programs, guiding complex firmware initiatives from initial silicon concept through to global data center deployment.
- Architect highly reliable, real-time on-chip systems and bare-metal microcontroller solutions that maximize AI accelerator performance and optimize the developer experience for platforms like Trillium and Ironwood.

### 3.18 Software Engineer III, Embedded Systems/Firmware, AI and Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, Embedded Systems/Firmware, AI and Infrastructure |
| 팀/조직 | AI and Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-05-18 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/74623136871391942-software-engineer-iii-embedded-systems-firmware-ai-and-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience in low level systems programming languages (e.g. C++ or C).
- 2 years of experience with working with embedded operating systems.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 2 years of experience with performance, large scale systems data analysis, visualization tools, or debugging.
- 2 years of experience with data structures and algorithms in either an academic or industry setting.
- Experience developing accessible technologies.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Proficiency in code and system health, diagnosis and resolution, and software test engineering.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

Behind everything our users see online is the architecture built by the Technical Infrastructure team to keep it running. From developing and maintaining our data centers to building the next generation of Google platforms, we make Google's product portfolio possible. We're proud to be our engineers' engineers and love voiding warranties by taking things apart so we can rebuild them. We keep our networks up and running, ensuring our users have the best and fastest experience possible.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $211000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Contribute to existing documentation or educational content and adapt content based on product/program updates and user feedback.
- Triage product or system issues and debug/track/resolve by analyzing the sources of issues and the impact on hardware, network, or service operations and quality.
- Write product or system development code.

### 3.19 Software Engineer III, Embedded Systems/Firmware, Platforms Infrastructure Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, Embedded Systems/Firmware, Platforms Infrastructure Engineering |
| 팀/조직 | Platforms Infrastructure Engineering / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2025-01-15 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/80032402176385734-software-engineer-iii-embedded-systems-firmware-platforms-infrastructure-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience in low level systems programming languages (e.g. C++ or C), or 1 year of experience with an advanced degree in an industry setting.
- 2 years of experience with working with embedded operating systems.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 2 years of experience with data structures or algorithms in either an academic or industry setting.
- 2 years of experience with performance, systems data analysis, visualization tools, or debugging.
- Experience developing accessible technologies.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Proficiency in code and system health, diagnosis and resolution, and software test engineering.

##### About the job

In this role, you will manage project priorities, deadlines, and deliverables. You will also design, develop, test, deploy, maintain, and enhance software solutions.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $210000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Contribute to existing documentation or educational content and adapt content based on product/program updates and user feedback.
- Triage product or system issues and debug/track/resolve by analyzing the sources of issues and the impact on hardware, network, or service operations and quality.
- Write product or system development code.

### 3.20 Software Engineer, BMC software, Platforms, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, BMC software, Platforms, Google Cloud |
| 팀/조직 | Google Cloud |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 2 years of experience with software development in one or more programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/83114877068944070-software-engineer-bmc-software-platforms-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience with software development in one or more programming languages (e.g., C++ or C).

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- Experience in embedded system or firmware environments.
- Experience in Linux kernel development.
- Experience with BMC, with contributions to the upstream community, and knowledge of standards like Redfish, Platform Level Data Model (PLDM), Management Component Transport Protocol (MCTP).
- Experience in using Quick Emulator (QEMU) for hardware emulation and system modeling.
- Knowledge of high-speed Input/Output Peripherals (e.g., Peripheral Component Interconnect Express (PCIe), USB, Ethernet, Embedded Multi-Media Card (eMMC)) or low-speed Input/Output Peripherals (e.g., Universal Asynchronous Receiver/Transmitter (UART), Serial Peripheral Interface (SPI), I2C, I3C, JTAG).

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

In this role, you will develop the next-generation technologies that change how users connect, explore, and interact with information and one another. You will bring fresh ideas from all areas, including information retrieval, distributed computing, system design, networking and data storage, security, and artificial intelligence. You will be bringing the newest industry technologies, maintain and enhance the Baseboard Management Controller (BMC) firmware and software stack built upon it, which manages every server in Google's production fleet. You will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and the business grow and evolve.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Collaborate with cross-functional teams to gather requirements. Write detailed specifications and design documents for software architecture and systems.
- Work with open-source software, develop and integrate server management software.
- Maintain and provide support for systems in the fleet.
- Develop, maintain and integrate software test infrastructure, unit tests and integration tests.
- Lead the vendors to achieve code quality.

### 3.21 Staff Embedded Software Engineer, Pixel Interfaces

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Embedded Software Engineer, Pixel Interfaces |
| 팀/조직 | Pixel Interfaces |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 8 years of experience working with embedded operating systems |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/127082422918357702-staff-embedded-software-engineer-pixel-interfaces |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience working with embedded operating systems.
- 3 years of experience with software design and architecture.
- Experience in embedded systems, Linux drivers, and C/C++.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of professional software development experience in Linux kernel development, bare-metal embedded systems.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- Experience reading hardware spec sheets to infer hardware capabilities.
- Experience designing and implementing device drivers and software architectures for low-speed peripheral buses: I2C, I3C, SPI, UART, I2S, Pinctrl/Pinmux, and GPIO, etc.
- Experience leading system architecture and post-silicon bring-up for complex SoCs.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Define and maintain the multi-generation software architecture for Low-Speed IO (LSIO) subsystems across Linux kernel (upstream/GKI and vendor modules) and bare-metal/Real-Time Operating System (RTOS) firmware environments.
- Lead pre-silicon validation strategies using Gem5, QEMU, and FPGA emulation platforms to enable day-one silicon bring-up and maximize pre-silicon driver coverage.
- Partner closely with Silicon Architecture, Digital Design, Board EE, and peripheral client teams (Camera, Audio, Touch, Sensors, Wireless) to ensure seamless connectivity with LSIO peripherals.
- Provide technical guidance, code reviews, and architectural mentorship to team members across global sites.

### 3.22 Staff Software Engineer, BMC Software, Google Cloud Platforms

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, BMC Software, Google Cloud Platforms |
| 팀/조직 | Google Cloud Platforms / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 8 years of experience in embedded systems or Linux driver development with one or more of the following programming languages (C |
| 고용형태 | Full-time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/75103981377856198-staff-software-engineer-bmc-software-google-cloud-platforms |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in embedded systems or Linux driver development with one or more of the following programming languages (C, C++, Python, or Bash).
- 3 years of experience in a technical leadership role, leading project teams.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- Experience with BMC, and familiarity with standards like Redfish, PLDM, MCTP. Experience in scripting in Bash or Python.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Expertise in robot framework and relative manufacturing testing.
- Expertise with server platform interfaces (USB, I2C/I3C, SPI, PCIe, UART, GPIO, PECI/APML, and networking).
- Familiarity with the manufacturing test process from contract manufacturer.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Platforms Engineering research, designs and develops the hardware, software and networking technologies that power all of Google's infrastructure and services. We constantly work on solutions not only to deliver the next generation compute, storage, ML, and networking products for the Google worldwide data centers, but also to counter the implications of Moore’s Law. Within the Platforms organization, the Baseboard Management Controller (BMC) Software team’s mission is to build server management solutions including root-of-trust, server network initialization, server configuration and management. We also maintain the systems deployed in the data centers with reliability monitoring services, firmware and driver upgrades and thermal control.

In this role, you will get a chance to impact the future server management technology and work with open-source server management communities, openBMC, DMTF, Yocto.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Take autonomous ownership of well-defined BMC components and drive the technical strategy and roadmap for their evolution.
- Lead image qualification and long-term upgrade compatibility testing for all released BMC firmware images. Oversee the validation of kernel drivers for key hardware interfaces, such as I2C and PCIe, ensuring system-level stability.
- Drive the BMC manufacturing testing strategy to ensure high-quality production standards and efficient factory throughput. Direct comprehensive hardware testing efforts across platforms, including x86 and ARM servers, as well as storage solutions.
- Lead vendor partners to achieve high code quality and adherence to industry standards while integrating open-source software and server management solutions.
- Collaborate with cross-functional teams to define requirements and author detailed technical specifications for firmware architecture and system health monitoring.

### 3.23 Staff Software Engineer, Embedded Systems/Firmware

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Embedded Systems/Firmware |
| 팀/조직 | Embedded Systems/Firmware / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-10-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/104682552488272582-staff-software-engineer-embedded-systems-firmware |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience testing, and launching software products.
- 5 years of experience working with embedded operating systems.
- 3 years of experience with software design and architecture.
- Experience with C++, Linux, Python, operating systems, bootloaders, firmware, leadership, reliability.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with continuous build, continuous deployment, continuous integration, GPU drivers, computer architecture.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Platforms Infrastructure Engineering (PIE) operates within the Google Cloud umbrella. We are not like other product areas that produce specific products, we provide the infrastructure that makes Google run.

PIE engineers design and build the software, hardware, computing platforms and networking technologies that power ALL of Google’s services. Google's computing platforms are the largest, most energy and cost-efficient distributed computing infrastructure in the world.

The Server Software team is responsible for designing and developing the firmware and software to bring up and run Google's custom designed Servers, Appliances, Switches and supporting these at scale in the fleet. We work closely with many partner teams within and outside of PIE. This is an opportunity to work at the frontier of AI/ML training on a truly unique initiative.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead high-impact, critical server software projects from design through deployment, managing technical priorities, schedules, and deliverables in a fast-paced environment.
- Design, develop, test, and enhance large-scale software solutions leveraging deep expertise across computer architecture, BIOS, firmware, and the kernel to power Google’s massive server fleet.
- Own early system board bring-up, troubleshooting, issue triage, and data center deployments by building advanced tools for automated diagnostics, performance evaluation, and reliability assurance.
- Influence, coach, and mentor a distributed team of engineers, elevating technical standards and driving engineering excellence across the broader organization.
- Foster clarity and alignment on goals, outcomes, and timelines by collaborating closely with internal and external partners to successfully execute complex engineering programs.

### 3.24 GPU System Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | GPU System Software Engineer |
| 팀/조직 | AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/120017373515129542-gpu-system-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in low level systems programming languages (e.g., C++ or C).
- Experience with existing documentation or educational content based on product/program updates and user feedback.

##### Preferred qualifications

- Master's degree or PhD in Computer Science, or a related technical field.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Write and test product or system development code.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).

### 3.25 Platform Software Technical Lead

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Platform Software Technical Lead |
| 팀/조직 | Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-18 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/130842388686873286-platform-software-technical-lead |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience in testing, and launching software products.
- 5 years of experience in working with embedded operating systems.
- 3 years of experience with software design and architecture.

##### Preferred qualifications

- Extensive experience in designing, developing, and deploying server solutions.
- Deep understanding of Arm server architecture, including ARMv8/AArch64/X86
- Strong understanding of operating systems, virtualization, and cloud computing concepts.
- Proven track record of leading and contributing to industry standardization efforts.
- Excellent communication, team-work, and leadership skills.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

We deliver platform software (SW) for Servers that's in the Google fleet. This is our compute servers that goes to Cloud, our shared fleet machines that server all our Google applications from Search to Colossus, our Machine Learning (ML) headnodes to powers Gemini.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead the software architecture, design, development and testing of Arm/X86-based server platforms.
- Drive innovation in server architecture and contribute to the development of industry standards.
- Collaborate with hardware, software, and system engineers to ensure seamless integration and optimization.
- Engage with cross organizational leads to co-develop roadmap
- Lead and mentor a team of engineers, providing technical guidance and fostering a culture of innovation. Engage with the Arm ecosystem and industry partners to drive adoption of Arm-based server solutions.

### 3.26 Security Software Engineer, Emerging On-prem AI infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Security Software Engineer, Emerging On-prem AI infrastructure |
| 팀/조직 | Emerging On-prem AI infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Reston, VA, USA |
| 경력 요건 | 2 years of experience developing large-scale infrastructure |
| 고용형태 | Full-time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/138293601820910278-security-software-engineer-emerging-on-prem-ai-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage or hardware architecture.
- 2 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 5 years of experience with data structures and algorithms.
- Experience developing accessible technologies.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Active Top Secret/Sensitive Compartmentalized Information (TS/SCI) security clearance.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

In this role, you will be ensuring security for the Alphabet, partners, and people around the world as our customers deliver their critical mission. You will have a Google-level impact on the future of AI.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $210000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Work closely with internal Security teams, as well as our partner and customer teams.
- Develop operating system and hardware security features for our product.
- Design security solutions within the scope of the broader area.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).

### 3.27 Senior Software Engineer, AI Storage Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, AI Storage Infrastructure |
| 팀/조직 | AI Storage Infrastructure |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 5 years of experience designing |
| 고용형태 | Full-time |
| 게시일 | 2026-11-12 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/84410790034973382-senior-software-engineer-ai-storage-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 5 years of experience designing, building, and operating large-scale distributed systems, with a focus on scalability, fault tolerance, and reliability.
- Experience with storage technology (e.g., block storage, object storage, file storage) and distributed file systems (e.g., Lustre used for AI workloads).
- Experience managing cloud storage solutions for data storage, retrieval, or AI/ML training data.
- Experience designing system architecture for enterprise computing environments supporting AI/ML workloads.

##### Preferred qualifications

- Experience in designing, building, and operating large-scale distributed systems, with a focus on scalability, fault tolerance, and reliability.
- Experience in compute technologies, storage, or hardware architecture.
- Experience with HPC systems hardware architecture, network interconnect technologies and topologies, and HPC storage file systems.
- Experience in relational Database Management System (RDBMS) kernel or RDBMS storage.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Design high-performance distributed storage systems optimized for large-scale AI training workloads.
- Optimize data pipelines and storage I/O throughput to eliminate bottlenecks in machine learning training.
- Implement scalable caching strategies to accelerate data access for deep learning frameworks.
- Develop robust system monitoring and telemetry tools to track storage performance and reliability metrics.
- Architect fault-tolerant storage architectures that ensure high availability and data durability.

### 3.28 Senior Staff Software Engineer, Performance and Reliability, AI and Compute Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Staff Software Engineer, Performance and Reliability, AI and Compute Infrastructure |
| 팀/조직 | AI and Compute Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Kirkland, WA, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/78908464482394822-senior-staff-software-engineer-performance-and-reliability-ai-and-compute-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 8 years of software development primarily on storage or networking products.
- 5 years of experience with design and architecture, testing/launching software products, and shipping infrastructure systems.
- Experience as technical lead of teams with software engineers.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures/algorithms.
- 5 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience programming in Rust.

##### About the job

Google Cloud's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google Cloud's needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. You will anticipate our customer needs and be empowered to act like an owner, take action and innovate. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Our team is working on high-performance storage and networking on a fast growing Google Cloud product along with a group of passionate, experienced, and supportive engineers.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $262000 - $364000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects.
- Influence and coach a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Manage project priorities, deadlines, and deliverables.
- Design, build, and ship high-performance storage and networking software products.

### 3.29 Software Engineer III, AI Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, AI Infrastructure |
| 팀/조직 | AI Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 2 years of experience  in one or more general-purpose programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/134729462938772166-software-engineer-iii-ai-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Science, a related technical field, or equivalent practical experience.
- 2 years of experience in one or more general-purpose programming languages (e.g., Java, Python, C++, or Go) and experience with large-scale software development.

##### Preferred qualifications

- Experience building Kubernetes controllers/operators, CRDs, or cluster lifecycle tooling (e.g., Cluster API, Helm, GitOps).
- Experience with bare-metal provisioning or infrastructure services (DHCP, DNS, BMC, or config servers).
- Experience with DCIM or infrastructure source-of-truth systems (e.g., NetBox, Nautobot, or Google-internal equivalents) and data modeling.
- Experience with workflow orchestration (e.g., Temporal) and distributed systems.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Familiarity with data center networking or accelerator (TPU/GPU) cluster deployments.

##### About the job

Google Cloud's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google Cloud's needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. You will anticipate our customer needs and be empowered to act like an owner, take action and innovate. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

In this role, you'll work on a vertically integrated stack where Data Center Infrastructure Management (DCIM) modeling, networking, and software come together. You'll see your work go from design to a live customer site. You'll work on a vertically integrated stack that combines Kubernetes, networking, data center modeling, and data center turnup. You'll get end-to-end experience with how AI infrastructure is brought up from the ground up.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Develop and maintain the data center services needed to bring a site online (e.g., provisioning, boot, config provisioning, DNS/DHCP, and monitoring), with a focus on reliability and easy deployment on various user sites.
- Build and evolve the DCIM model and source of truth for physical and logical infrastructure (racks, devices, ports, connectivity), and integrate it with automation workflows.
- Work closely with bare metal, platforms infrastructure engineering on hardware New Product Introduction (NPI).

### 3.30 Software Engineer III, Datapath, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, Datapath, Google Cloud |
| 팀/조직 | Google Cloud |
| 근무지 | Tel Aviv, Israel |
| 경력 요건 | 2 years of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-12-10 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/115717527136281286-software-engineer-iii-datapath-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience with software development in one or more programming languages.
- Experience designing, building, and operating large-scale distributed systems, with a focus on scalability, fault tolerance, and reliability.
- Experience in low-level systems programming languages (e.g., C++ or C).

##### Preferred qualifications

- Experience writing software in Rust, Go, C++, or Java.
- Experience building and optimizing data path modules and solutions.
- Experience developing software for machine learning workloads.
- Experience working with file systems and Linux kernel internals.
- Experience with distributed systems concepts, data replication, consistency models, and fault tolerance.
- Experience working with cloud computing platforms.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
With your technical expertise, you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.  
Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Design scalable and performant storage solutions while driving technical design decisions to optimize system efficiency and reliability.
- Deploy and implement high-complexity features to deliver robust, production-ready storage solutions addressing AI/ML workloads.
- Identify and resolve performance bottlenecks and intricate system issues at the intersection of storage and machine learning.
- Partner with product and engineering stakeholders across the storage domain to deliver high-complexity features and products.
- Develop new technical domains through rapid incubation and fast-paced software development cycles.

### 3.31 Software Engineer, Systems Research, PhD, Early Career

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, Systems Research, PhD, Early Career |
| 팀/조직 | Early Career / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA; Seattle, WA, USA |
| 경력 요건 | PhD degree in Computer Science, or a related technical field, or equivalent practical experience. |
| 고용형태 | Full-time |
| 게시일 | 2025-01-29 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/76908711519363782-software-engineer-systems-research-phd-early-career |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- PhD degree in Computer Science, or a related technical field, or equivalent practical experience.
- Experience coding in one of the following programming languages including but not limited to: C, C++, Java, JavaScript, Python, or Golang.
- Research experience in an area of computer systems design and implementation.

##### Preferred qualifications

- PhD degree in Computer Science, Computer Engineering, Electrical Engineering, or a related field.
- Experience in Research areas such as storage systems, memory systems, distributed systems and networks, novel I/O systems, computer architecture and accelerators, databases and analytics, cloud computing, sustainability, privacy, or other emerging technologies.
- Experience in authoring/co-authoring of papers in venues in the systems field (e.g., SOSP, OSDI, ISCA, ASPLOS, MICRO, ASPLOS, PLDI, SIGCOMM, NSDI, SIGMOD, etc.).
- Experience in systems for Machine Learning (ML).
- Experience designing and implementing an experimental system in a research or product development environment.

##### About the job

Researchers across Google are working to advance the state of the art in computing and build the next generation of intelligent systems for all Google products. To achieve this, we invest in foundational research and work on projects that utilize the latest computer science techniques developed by skilled software developers and research scientists. Whether we're shaping the future of sustainability, optimizing algorithms, or pioneering AI systems, our teams strive to continuously progress science, advance society, and improve the lives of billions of people.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $211000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Explore emerging technologies and systems as an individual contributor in the research and development team.
- Participate in team projects to carry out system design, analysis, and building of prototypes to demonstrate advantages and reveal challenges of these technologies for a broad range of applications in the data center and modern Cloud environments, including machine learning.
- Create strategies that will lead to innovative projects and follow-on products for the future.
- Operate across research and engineering teams in order to influence products or integrate research results into products.

### 3.32 Software Engineering Intern, PhD, Summer 2027

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Intern, PhD, Summer 2027 |
| 팀/조직 | Summer 2027 |
| 근무지 | Taipei, Taiwan; New Taipei, Banqiao District, New Taipei City, Taiwan |
| 경력 요건 | Currently enrolled in a PhD program with a focus on subjects in software development or other technical related fields. |
| 고용형태 | Intern |
| 게시일 | 2026-08-20 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/104551723757904582-software-engineering-intern-phd-summer-2027 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Currently enrolled in a PhD program with a focus on subjects in software development or other technical related fields.
- Experience in software development and coding in one or more of the following: Python or C++.
- Experience with data structures or algorithms gathered from inside or outside of school or work.

##### Preferred qualifications

- Currently attending a degree program in Taiwan and available to work full time for 12 weeks outside of university term time.
- Penultimate academic year or returning to a degree program after completion of the internship.
- Programming experience in one or more of the following: C/C++, Python, CUDA.
- Research experience in computer architecture, embedded systems, accelerators, artificial intelligence, computer vision, distributed systems, machine learning, data science, LLM, rule base or systems.
- Experience in computer science, with competencies in data structures, algorithms and software design.

##### About the job

Join us for a unique 10-12 week paid internship that offers personal and professional development, an executive speaker series, and community-building. The Software Engineering Internship program will give you an opportunity to work on complex computer science solutions, develop scalable, distributed software systems, and also collaborate on multitudes of smaller projects that have universal appeal.

As a Software Engineering intern, you will work on a specific project critical to Google’s needs.

**Software Engineering Intern:**

As a key member of a versatile team, you will work on a specific project critical to Google’s needs. We need our engineers to be versatile, and enthusiastic in addressing problems as we continue to push technology forward.

You will design, implement, and manage the hardware, software, and systems infrastructure for all Google services (Search, YouTube, etc.) and Google Cloud. Our end users are Googlers, cloud customers and the billions of people who use Google services around the world.

Google is and always will be an engineering company. We hire people with a broad set of technical skills who are ready to address some of technology's greatest challenges and make an impact on millions, if not billions, of users. At Google, engineers not only revolutionize search, they routinely work on massive scalability and storage solutions, large-scale applications and entirely new platforms for developers around the world. From Google Ads to Chrome, Android to YouTube, Social to Local, Google engineers are changing the world one technological achievement after another.

##### Responsibilities

- Develop software for Google Cloud’s infrastructure to empower Google service and external cloud customers, with hardware platforms including compute, storage, or AI-accelerators like TPUs and GPUs.
- Create and support a productive and innovative team including working with peers, managers, and teams.
- Analyze data and evaluate results to choose the best solution to effectively solve issues.
- Develop scripts or use AI to automate routine tasks and manual processes.
- Apply knowledge gained in computer science courses to real world issues.

### 3.33 Staff Software Engineer, Google Distributed Cloud AI Storage

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Google Distributed Cloud AI Storage |
| 팀/조직 | Google Distributed Cloud AI Storage |
| 근무지 | Sunnyvale, CA, USA; Kirkland, WA, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/141444309298619078-staff-software-engineer-google-distributed-cloud-ai-storage |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 5 years of experience testing, and launching software products.
- 5 years of experience building and developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage, or hardware architecture.
- 3 years of experience with software design and architecture.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience building and operating enterprise storage systems (File, Block, Object) and managing containerized workloads with Kubernetes.
- Experience designing and scaling distributed storage, with expertise in NFS protocols (NFSv4/pNFS), file/object systems (S3, scale-out NAS), Kubernetes CSI primitives, and Linux VFS internals.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The Google Distributed Cloud (GDC) Storage team provides the foundational data layer for secure, enterprise-grade file, block, and object storage across edge and on-premises environments. We balance the needs of AI pipelines, which require massively parallel throughput and low latency, with critical enterprise infrastructure built on proven Network Attached Storage (NAS) platforms and standard NFS workflows.

As a Systems/Software Engineer on this team, you will bridge cloud-native Kubernetes orchestration and enterprise scale-out NAS architectures. You will lead technical initiatives to standardize NFS protocol performance, integrate enterprise storage controllers, and automate tenant isolation and declarative volume provisioning across various on-premises deployments.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Design and implement scalable distributed files (NFS, SMB) and object (S3) storage systems to power demanding AI/ML workloads and critical enterprise applications.
- Lead technical integration of enterprise scale-out NAS and NFSv4 storage architectures into Google’s declarative Kubernetes control plane by building custom CSI drivers, operators, and controllers.
- Engineer high-throughput, ultra-low-latency storage solutions tailored for high-frequency model checkpointing, KV cache offloading, and accelerated database workloads.
- Partner across AI infrastructure, compute, and networking teams to profile performance and optimize data paths using high-speed RoCE and NVMe-oF fabrics.
- Maintain end-to-end operational ownership of core storage services, enforcing strict zero-trust security, robust encryption, and high availability across disconnected edge and air-gapped data centers.

### 3.34 Staff Software Engineer, Google Distributed Cloud, Compute

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Google Distributed Cloud, Compute |
| 팀/조직 | Compute / Google Cloud |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-10-30 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/85570429057409734-staff-software-engineer-google-distributed-cloud-compute |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 5 years of experience testing, and launching software products.
- 3 years leading technical architecture, cross-team roadmaps, and engineering teams as a Tech Lead or Staff Software Engineer.
- Experience managing enterprise hardware by Distributed Management Task Force (DMTF) Redfish REST APIs, Intelligent Platform Management Interface (IPMI), or OEM out-of-band interfaces (e.g., Dell iDRAC/RACADM).
- Experience with systems-level software development, bare-metal server bring-up, OS provisioning, or device drivers. Experience with platform security, including TPM 2.0 PCRs, UEFI Secure Boot, attestation, or cryptographic storage (e.g., TCG Opal SEDs).

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.

##### About the job

Google Cloud's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google Cloud's needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. You will anticipate our customer needs and be empowered to act like an owner, take action and innovate. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
GDC extends Google Cloud’s infrastructure, edge compute, and artificial intelligence to customer premises, edge deployments, and sovereign air-gapped environments. The GDC NPI team owns the end-to-end software enablement, bare-metal bring-up, hardware qualification lifecycle across server architectures in the fleet.  
  
In this role, you will guide hardware onboarding across high-density AI clusters powering Gemini on GGC using Dell XE9780 servers with NVIDIA HGX, core enterprise and retail fleets using Dell XR8K / XR11, Dell PowerEdge R670 compute nodes, and Supermicro (SMC) platforms and tactical edge form factors. You will bridge the gap between physical server silicon, host OS environments, out-of-band management fabrics, and distributed cloud control planes and architect bare-metal turnup, firmware ingestion and attestation pipelines, enterprise storage encryption abstractions and pre-boot platform security controls.Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Direct architectural governance to qualify server platforms, GPUs/accelerators (e.g., NVIDIA B200, B300, H200), high-speed NICs, and storage across Google Distributed Cloud Connected (GDCc), Google Global Cache (GGC), and tactical edge deployments.
- Architect bare-metal bootstrap workflows, including the RAM-resident GDC Bootstrapper Live OS, pre-turnup automation, host-to-BMC virtual USB network interfaces, and qualification suites.
- Build decoupled firmware delivery and validation engines for Basic Input/Output System (BIOS), Integrated Dell Remote Access Controller/Baseboard Management Controller (iDRAC/BMC), CPLD/FPGA, and GPU VBIOS/NVSwitch, using attestation to prevent bootstrap failures and verify N-1 downgrades.
- Manage node storage across Non-Volatile Memory Express (NVMe) namespaces, Self-Encrypting Drives (SED).
- Partner with FedSec and OS teams to enforce hardware security controls, including UEFI Secure Boot, LinuxBoot, TPM 2.0 PCR measurements, BMC credential rotation, and various pre-boot containment strategies.

### 3.35 Staff Software Engineer, Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Infrastructure |
| 팀/조직 | Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/97225533632193222-staff-software-engineer-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 5 years of experience testing, and launching software products.
- 5 years of experience building and developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage, or hardware architecture.
- 3 years of experience with software design and architecture.
- Experience in the following: C/C++, Kernel Drivers, Operating Systems and Kernel.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures/algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with storage system software stack and storage servers and familiarity with Embedded Systems, Firmware, and Solid State Disk Storage.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Platforms Storage is responsible for building storage solutions for all of Google's services (e.g., AI/ML Systems, Cloud, Search, Photos, YouTube etc.). The team designs and develops the platforms' software and solutions for NAND flash, SSDs, storage appliances, and next-generation disruptive storage technologies. We develop firmware, kernel drivers, system software, tools and security solutions optimized for Google’s services. We develop qualification frameworks, solutions, and processes working jointly with our vendors. We are responsible for maintaining and ensuring supply for all the flash in Google’s fleet.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Technical Leadership & Alignment: Lead high-impact storage projects, align cross-functional teams on goals and timelines, and guide a distributed engineering team while managing priorities and deliverables.
- Storage Architecture & Firmware: Design, develop, test, deploy, and maintain large-scale systems software, firmware, Linux drivers, and user-space interfaces tailored to Flash and non-volatile memory.
- Performance & Security: Drive end-to-end storage performance optimization, capacity efficiency, and software security across the storage stack.
- Next-Gen Storage: Pioneer innovative architectures for next-generation Flash devices, including disaggregated storage and NVMe over Fabrics.
- Lifecycle & Fleet Analytics: Build and maintain fleet-wide storage analytics, device management controls, and lifecycle tools for real-time monitoring, troubleshooting, and design insights.

### 3.36 Staff Software Engineer, Persistent Disk

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Persistent Disk |
| 팀/조직 | Persistent Disk / Technical Infrastructure |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-02 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/114830937438462662-staff-software-engineer-persistent-disk |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience working with embedded operating systems.
- 5 years of experience testing, and launching software products.
- 3 years of experience with software design and architecture.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in an organization involving cross-functional, or cross-business projects.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

Google Cloud's Persistent Disk team is shaping the future of cloud storage acceleration. As a Staff Software Engineer, you will lead the technical strategy and execution for our next-generation Infrastructure Processing Unit (IPU) platform.

In this role, you will take complete technical ownership from concept to production in a fast-paced, high-impact environment. You will build high-performance firmware, simulators, and software stacks entirely from scratch for IP blocks.

Behind everything our users see online is the architecture built by the Technical Infrastructure team to keep it running. From developing and maintaining our data centers to building the next generation of Google platforms, we make Google's product portfolio possible. We're proud to be our engineers' engineers and love voiding warranties by taking things apart so we can rebuild them. We keep our networks up and running, ensuring our users have the best and fastest experience possible.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects.
- Influence and coach a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Manage project priorities, deadlines, and deliverables.
- Design, develop, test, deploy, maintain, and enhance large scale software solutions.

### 3.37 Staff Software Engineer, Server System Software, Platforms Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Server System Software, Platforms Infrastructure |
| 팀/조직 | Platforms Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-18 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/97418334714110662-staff-software-engineer-server-system-software-platforms-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience testing, and launching software products.
- 5 years of experience working with embedded operating systems.
- 3 years of experience with software design and architecture.
- Experience with C++, Linux, Shell Scripting, Python, Operating Systems, Bootloaders, Firmware, Leadership, Reliability.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience in one or more of the following: Computer Architecture, Continuous Build, Continuous Deployment, Continuous Integration and GPU Drivers.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Platforms Infrastructure Engineering (PIE) operates within the Google Cloud umbrella. We provide the infrastructure that makes Google run.  
  
PIE engineers design and build the software, hardware, computing platforms and networking technologies that power all of Google’s services.   
  
The Server Software team is responsible for designing and developing the firmware and software to bring up and run Google's custom designed Servers, Appliances, Switches and supporting these at scale in the fleet. We work with many partner teams within and outside of PIE.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead critical, high-impact software initiatives in a fast-paced environment, overseeing project priorities, deadlines, and core deliverables.
- Apply deep expertise across computer architecture, BIOS, firmware, kernel, and full-stack software to power and scale fleet-level infrastructure.
- Lead early system board bring-up, troubleshooting, triage, and data center deployment by developing automated tools for diagnostics, reliability, and performance evaluation.
- Coach, mentor, and influence a distributed team of engineers to elevate code quality, versatility, and overall engineering excellence.
- Partner with internal and external stakeholders to align on goals, outcomes, and roadmaps, successfully executing engineering programs and driving continuous productivity improvements.

### 3.38 Networking Silicon Architect, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Networking Silicon Architect, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Haifa, Israel; Tel Aviv, Israel |
| 경력 요건 | 15 years of experience experience architecting networking ASICs from specification to production |
| 고용형태 | Full-time |
| 게시일 | 2026-11-27 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/113212449879925446-networking-silicon-architect-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 15 years of experience experience architecting networking ASICs from specification to production.
- Experience working with network architecture and system design principles for low latency, high throughput, security, and reliability.
- Experience developing RTL for ASIC subsystems.
- Experience in micro-architecture, design, verification, logic synthesis, and timing closure.
- Experience in architecting networking and ASIC IPs.

##### Preferred qualifications

- Experience working with software teams optimizing the hardware/software interface.
- Experience with scripting languages, particularly Python and shell.
- Mastery of TCP, IP and Ethernet protocols.
- Deep understanding of packet classification, processing, queueing, scheduling, switching, routing, traffic conditioning, and telemetry.
- Deep understanding of complex, large-scale ASIC and SoC architectures.
- Adept in estimating performance by analysis, modeling, and network simulation. Skilled in defining and driving performance test plans.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

As a part of the team, you will define solutions for high-performance network accelerators and interconnects in data centers. You will have dynamic, multi-faceted responsibilities in areas such as project definition, with close collaborations with data center systems and Software teams. You will participate in the design, architecture, documentation, and implementation of the next generation of data center networking infrastructure. You will be responsible for performance analysis for an end-to-end networking stack using your deep knowledge of high speed network infrastructure.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Evaluate different silicon solutions for executing Google’s data center networking roadmap, off-the-shelf components, vendor co-developments, custom designs, and advanced silicon integration technologies.
- Design high-performance hardware/software interfaces.
- Collaborate closely with system, software, verification, emulation, physical design, packaging, and silicon validation stakeholders to ensure that designs are complete, correct, and performant.
- Drive vendor execution in various engagements: standard component roadmaps, build to specification, and co-developments.
- Contribute to the evaluation of future ASIC designs and general architecture.

### 3.39 Senior SoC and IP Design Engineer, Networking, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior SoC and IP Design Engineer, Networking, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 8 years of experience with digital logic design principles |
| 고용형태 | Full-time |
| 게시일 | 2026-11-16 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/126361964703032006-senior-soc-and-ip-design-engineer-networking-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience with digital logic design principles, RTL design concepts, and languages such as Verilog or SystemVerilog.
- Experience with logic synthesis techniques to optimize RTL code, performance and power as well as low-power design techniques.
- Experience with design sign off and quality tools (e.g., Lint, CDC, etc.).
- Experience with SOC architecture.
- Experience in logic design.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- Knowledge in one of these areas: Peripheral Component Interconnect Express (PCIe), Universal Chiplet Interconnect Express (UCIe), Double Data Rate (DDR), Advanced Extensible Interface (AXI), or Advanced RISC Machines (ARM) processors family.
- Knowledge of high performance and low power design techniques.
- Knowledge of assertion-based formal verification.
- Excellent problem-solving and debugging skills.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

In this role, you will use your ASIC design experience to be part of a team that develops the ASIC SoC from Plan of Record (POR) to Production. You will be creating SoC Level micro architecture definitions, RTL coding and will do all RTL quality checks. You will also have the opportunity to contribute to design flow and methodologies. You will collaborate with members of architecture, software, verification, power, timing, synthesis DFT, etc. You will face technical tests and develop/define design options for performance, power and area.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Define the SoC/block level design document such as interface protocol, block diagram, transaction flow, pipeline, etc.
- Perform Register-Transfer Level (RTL) development (e.g., coding and debug in Verilog, System Verilog), function/performance simulation debug and Lint/Cyber Defense Center/Formal Verification/Unified Power Format checks.
- Participate in synthesis, timing/power closure, and Application-Specific Integrated Circuit (ASIC) silicon bring-up.
- Participate in test plan and coverage analysis of the block and SOC-level verification.
- Participate in architecture feedback.

### 3.40 Senior Staff Software Engineer, High Performance Networking, Platforms Infrastructure Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Staff Software Engineer, High Performance Networking, Platforms Infrastructure Engineering |
| 팀/조직 | Platforms Infrastructure Engineering / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA; New York, NY, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/102052084735451846-senior-staff-software-engineer-high-performance-networking-platforms-infrastructure-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 5 years of experience with design and architecture, and testing and launching software products.
- Experience with C, High Performance Computing, Remote Direct Memory Access, Storage Systems, System Design, and Kernel Drivers.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 5 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with Storage Systems or Machine Learning Infrastructure.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The High Performance Networking (HPN) team’s mission is to deliver scalable, state-of-the-art high-performance networking solutions to support a various range of high performance workloads for Google and Google Cloud .

TheHPN team is at the core of Google's AI infrastructure. We design, deliver, and sustain Google's end-to-end RDMA stack, comprising:

- Core IPU components and Linux kernel/Guest RDMA drivers.
- Industry-leading acceleration technologies such as TPUDirect, TPUDirect Storage (TDS), and GPUDirect Storage (GDS).

As a Senior Staff Software Engineer, you will lead the evolution of this stack. You will drive the integration of the high-performance networking layers with industry-leading Parallel File Systems (PFS) and storage servers. Your technical leadership will directly shape the efficiency, scalability, and performance of Google's hyperscaler platform for next-generation AI/ML training and inference workloads.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $262000 - $364000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Technical Leadership and Mentorship: Lead and coach a distributed engineering team, fostering innovation while aligning cross-functional groups on goals, priorities, and deliverables.
- Large-Scale and LLM Architecture: Design and deploy scalable software and advanced serving architectures, optimizing the LLM serving stack for efficiency and reliability.
- Performance and Network Engineering: Architect performant network transport across various NICs and platforms, tuning the communication stack to accelerate HPC, RDMA, and ML workloads.
- Strategic Roadmap and Trends: Partner with cross-organizational leaders to co-develop roadmaps bridging RDMA, storage, and AI/ML, staying ahead of training and inference advancements.
- Collaborative System Integration: Collaborate with hardware, software, and systems engineers to bridge communication gaps and ensure seamless hardware-software integration.

### 3.41 Software Engineer III, AI Infrastructure, Networking

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, AI Infrastructure, Networking |
| 팀/조직 | Networking / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 2 years of experience in one or more general-purpose programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/96846064681657030-software-engineer-iii-ai-infrastructure-networking |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Science, a related technical field, or equivalent practical experience.
- 2 years of experience in one or more general-purpose programming languages (e.g., Java, Python, C++, or Go) and experience with large-scale software development.

##### Preferred qualifications

- Experience with zero-touch provisioning and Day-0 automation (DHCP/HTTP boot, config templating, staged installs) on switches.
- Experience with fabric modeling and IPAM systems (e.g., NetBox, Nautobot, or Google-internal equivalents) and generating configs from a model. Experience deploying accelerator clusters (TPU, GPU, or HPC), including high-bandwidth back-end fabrics, OOB/management networks, or optical switching.
- Experience in customer-facing or on-premises deployments: integrating with customer networks, site acceptance testing, and coordinating vendors and contractors.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Experience designing, deploying, or operating data center networks (L2/L3, BGP, ECMP, spine-leaf/Clos).
- Familiarity with network telemetry, and validating physical layers (optics, fiber testing).

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

In this role, you'll own the networking side of customer sites from modeling to turnup end to end. You'll gather customer network requirements, design the data center topology, generate IP plans and cutsheets, and bring switches online automatically with zero-touch provisioning (ZTP), provide reference D2 telemetry monitoring.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Own network deployment from start to finish, from requirements and customer setup through turnup handoff.
- Design and maintain data center network topologies and reference architectures for high-performance AI clusters given user requirements.
- Define and drive deployment standards: IP address planning (IPAM), cutsheets and physical connectivity plans, and zero-touch provisioning (ZTP).
- Build automation and tooling that make every turnup repeatable and scalable, and steadily cut deployment time and manual effort.
- Partner with hardware, software partner teams, field operations, and customer teams to plan builds, resolve deployment issues, and build playbooks that work across sites.

### 3.42 Software Engineer III, Datacenter Networking, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, Datacenter Networking, Google Cloud |
| 팀/조직 | Google Cloud |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 2 years of experience coding in the development of embedded systems using C/C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/139822508172812998-software-engineer-iii-datacenter-networking-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience coding in the development of embedded systems using C/C++.
- 2 years of experience with working with Linux and embedded operating systems.
- Experience working with data center infrastructure and networking hardware.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- Experience with network operating systems used on high-performance switches (e.g., Cisco IOS-XR, Juniper JunOS).
- Knowledge of network hardware architectures and the interaction between software and Application-Specific Integrated Circuits/Field-Programmable Gate Arrays (ASICs/FPGAs).
- Proven track record of contributing to large-scale software projects, demonstrating strong collaboration and code quality.
- Demonstrated ability to learn new technologies quickly and adapt to a rapidly evolving networking landscape.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
The Switch Infrastructure team designs, develops, tests, and deploys the switch hardware and software for the networks inside Google's massive data centers and the private backbone connecting them worldwide. Our work enables and supports all major Google services, including Search, YouTube, Gmail, Google Cloud Platform (GCP), and the rapidly growing AI/ML infrastructure like Gemini.  
  
The Switchstack Development team creates the brains inside the custom-built network switches. We develop and maintain the Network Operating Systems (NOS) including the mature legacy stack and the next-generation Switch stack (based on SONiC) that power hundreds of thousands of switches across Google's global fleet. Our mission is to build industry-aligned switch software that advances Google's network infrastructure for scalability, agility, reliability, and innovation, with a strong focus on supporting AI/ML demands.Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Create scalable, modular, and high-performance software components for network switches, including control plane protocols, data plane forwarding, management interfaces and Switch Security.
- Develop and enhance switch platform, Optimize switch software and Quality of Service (QoS) mechanisms to ensure maximum performance within Google's massive infrastructure.
- Embed software development for data center devices.
- Develop robust testing frameworks, conduct analysis, and proactively address potential issues to maintain a highly available network.
- Work closely with network hardware engineers, system engineers, and Site Reliability Engineers (SREs) to seamlessly integrate software solutions into Google's global network.

### 3.43 Software Engineer, GDC Networking, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, GDC Networking, Google Cloud |
| 팀/조직 | Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience with software development or 1 year of experience with an advanced degree in an industry setting |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/133761892706329286-software-engineer-gdc-networking-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience with software development or 1 year of experience with an advanced degree in an industry setting.
- 2 years of experience with developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage or hardware architecture.
- Experience in one or more of the following programming languages: C, C++, Python, Go.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical fields.
- 2 years of experience with data structures and algorithms.
- Experience with Cloud environments, and overall strong product and customer focus, particularly around how large companies use the Cloud.
- Experience working with the open source community.
- Familiarity with IPv6 and Routing Protocols.
- Knowledge of networking components at kernel-level, and networking concepts (various layers of networking IPv4, IPv6, iptables, L4/L7 load balancing, DNS).

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Google Distributed Cloud (GDC) is a portfolio of fully managed hardware and software solutions which extends Google Cloud’s infrastructure and services to the edge and into your data centers. It is enabled by Anthos and is ideal for local data processing, edge computing, on-premises modernization, and meeting sovereignty, strict data security, and privacy requirements.  
  
Our team - Kubernetes Networking - is responsible for building networking solutions and networking abstractions for these environments and drive solutions integration and validation efforts collaborating with Partners and Customers.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $210000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Write product or system development code.
- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.
- Design and develop network connectivity solution for hybrid/multi cloud, involving data plane and control plane elements.
- Design and implement new networking features for GDC platforms along with other members of the team. Help external GDC customers who hit issues in production clusters.
- Design and develop network virtualization solutions for Container/Virtual Machines workloads running on kubernetes platforms.

### 3.44 Staff Software Engineer, Global Networking Technology

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Global Networking Technology |
| 팀/조직 | Global Networking Technology / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-10 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/124501792892297926-staff-software-engineer-global-networking-technology |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++, Java, Python, Kotlin or Go.
- 5 years of experience testing, and launching software products.
- 3 years of experience with software design and architecture.
- Experience integrating generative AI tools or LLM interfaces into workflows.
- Experience with design and delivery of network and routing software.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Be the Subject Matter Expert on features used for Google WAN in network operating systems.
- Drive open config adoption across the GNT platforms and across industry.
- Design and develop infrastructure for running network applications in a decentralized manner.
- Design and develop new and innovative network applications that will have direct and material impact on Google’s network behavior.
- Work with the broader ecosystem on validating features from vendors and delivering high quality solutions.

### 3.45 Staff Software Engineer, Google Cloud Compute Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Google Cloud Compute Infrastructure |
| 팀/조직 | Google Cloud Compute Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Seattle, WA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-12-01 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/127023710715421382-staff-software-engineer-google-cloud-compute-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience in testing, and launching software products.
- 3 years of experience with software design and architecture.
- 3 years of experience with Virtual Machines.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

Every Virtual Machine (VM) in the Cloud needs to connect to the world and other VM’s. Our team makes that happen by producing high performance networking devices and virtualizing the core connection between the in-guest driver and the host services and networking infrastructure.

In this role, you will work at the core of the networking code. This will allow you to make a large and unique impact on customers, partners and Google.

The customers run many different types of workloads. They range from simple websites to high performance workloads. All of these require fast and robust networking to be successful.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Influence and coach a distributed team of engineers.
- Manage project priorities, deadlines, and deliverables.
- Build high-performance networking devices and expose virtualize network for VMs.
- Develop next-generation SmartNIC for data paths, RDMA offloading and QoS.
- Optimize low-level hardware and system performance for various cloud customer workloads.

### 3.46 Staff Software Engineer, Networking

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Networking |
| 팀/조직 | Networking / Google Cloud |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience with one or more general purpose programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/81112877921903302-staff-software-engineer-networking |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Computer Science or a related technical field, or equivalent practical experience.
- 8 years of experience with one or more general purpose programming languages, including Java, C/C++, eBPF, etc.
- Experience in software development, and designing, implementing distributed systems or cloud-native infrastructure.

##### Preferred qualifications

- Experience with eBPF.
- Experience in-kernel networking, Layer 7 Load Balancer (L7LB) , data plane and control plane elements along with experience in managing a small team.

##### About the job

Google Container Engine (GKE) provides managed Kubernetes clusters on Google Cloud Platform. Its core component, Kubernetes, is an open-source platform for automating deployment, scaling, and operations of application containers across clusters of hosts, providing container-centric infrastructure. Some of the key focus areas of this initiative are to support IPAM, Gateway, Unified Network policies and enable Multi-NIC solutions for kubernetes workloads.

Anthos is a hybrid cloud software for application modernization, built on Kubernetes and Istio, configured, enterprise hardened, and delivered by Google. Some of the key focus areas of this initiative are to run Anthos on VMware environment, Anthos on third party clouds, Anthos in BareMetal environment.

Google Distributed Cloud (GDC) is a portfolio of fully managed hardware and software solutions which extends Google Cloud’s infrastructure and services to the edge and into your data centers. It's enabled by Anthos and is ideal for local data processing, edge computing, on-premises modernization, and meeting sovereignty, strict data security, and privacy requirements.

Our Team, Kubernetes Networking, is responsible for building networking solutions and networking abstractions for these environments and drive solutions integration and validation efforts collaborating with Partners and Customers. Additionally, our team is focusing building kubevirt networking solution, bootstrapping networking for new GDC platforms, enhance our feature-reach portfolio of security (Network Policies, Encryption) and connectivity services built on top of GDC Network Gateway, enabling Network Functional Optimizer program, consolidate Dataplane-v2 support among all environments where kubernetes runs.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Design and develop network connectivity solution for hybrid/multi cloud, involving data plane and control plane elements.
- Design and develop network virtualization solutions for Container/VM workloads running on kubernetes platforms.
- Engage with the open source community to help shape the direction of networking in Kubernetes.
- Help external GDC customers who hit issues in production clusters.
- Lead the technology you work on at Meetups/Forums/Slack and engage with consumers/community in public.

### 3.47 Software Engineer III, AI/ML, DSP/HTP Optimisation

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, AI/ML, DSP/HTP Optimisation |
| 팀/조직 | DSP/HTP Optimisation / Platforms & Devices |
| 근무지 | Zürich, Switzerland |
| 경력 요건 | 2 years of experience with software development in C++ or Python programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-06-08 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/105458081579573958-software-engineer-iii-ai-ml-dsp-htp-optimisation |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience with software development in C++ or Python programming languages, or 1 year of experience with an advanced degree.
- 1 year of experience with ML infrastructure (e.g., model deployment, model evaluation, data processing, debugging).

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical fields.
- Experience developing accessible technologies.
- Deep understanding of machine learning principles to ensure algorithms perform within strict power limits.
- Maintaining a current and thorough understanding of the latest developments in Digital Signal Processors (DSP), Hexagon Tensor Processors (HTP), and system-on-chip (SoC) architectures to effectively leverage hardware-specific features for maximum efficiency and thermal management.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
In this role, you will conduct rigorous power profiling and implement hardware-specific optimizations to ensure feature performance remains consistent across all use cases. You will work at the intersection of ML and system architecture, technical specialists will define the efficiency standards on next-generation hardware. You will optimize the end-to-end performance of ML models to ensure compliance with strict power and thermal constraints, as the scope of the role encompasses leveraging specialized expertise in Hexagon Tensor Processors (HTP) and Digital Signal Processors (DSP) architectures to accelerate machine learning models while maintaining system stability and device performance standards.The Platforms and Devices team encompasses Google's various computing software platforms across environments (desktop, mobile, applications), as well as our first-party devices and services that combine the best of Google AI, software, and hardware. Teams across this area research, design, and develop new technologies to make our user's interaction with computing faster and more seamless, building innovative experiences for our users around the world.

##### Responsibilities

- Utilise Digital Signal Processors (DSP) and Hexagon Tensor Processors (HTP) architectures to accelerate ML models while effectively minimizing thermal impact.
- Conduct rigorous power profiling and implement hardware-specific optimizations to maintain consistent feature performance across all use cases.
- Own the end-to-end performance optimization of models to operate within a strict power budget.
- Define the efficiency standards on next-generation hardware at the intersection of ML and system architecture.

### 3.48 Software Engineer, Machine Learning, Edge TPU

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, Machine Learning, Edge TPU |
| 팀/조직 | Edge TPU / Platforms & Devices |
| 근무지 | Seoul, South Korea |
| 경력 요건 | 5 years of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/113835512195621574-software-engineer-machine-learning-edge-tpu |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience with software development in one or more programming languages.
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.
- 3 years of experience with one or more of the following: speech/audio (e.g., technology duplicating and responding to the human voice), reinforcement learning (e.g., sequential decision making), ML infrastructure, or specialization in another ML field.
- 3 years of experience with end-to-end machine learning (e.g., model deployment, model evaluation, data processing, debugging).

##### Preferred qualifications

- Master’s degree or PhD in Computer Science or related field with an emphasis on machine learning/artificial intelligence.
- Experience in researching or developing AI model design or compression.
- Publications or research experience in deep learning.
- Experience in agentic workflow for research-oriented problems.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

As a Software Engineer you will be responsible for developing libraries and tools for model compression. You will collaborate with multiple teams who don’t own model compression framework or domain expertise, and help them to make compressed models for edge TPUs. By doing this, you will provide valuable insight and data for future hardware design. As models get bigger and bigger, effective and efficient model compression becomes more important, and you will play a critical role for deploying models for edge TPUs and other Jax models.

The Platforms and Devices team encompasses Google's various computing software platforms across environments (desktop, mobile, applications), as well as our first party devices and services that combine the best of Google AI, software, and hardware. Teams across this area research, design, and develop new technologies to make our user's interaction with computing faster and more seamless, building innovative experiences for our users around the world.

##### Responsibilities

- Work on developing Jax model compression (e.g., quantization, sparsification, etc) library and tools.
- Provide numerics and data types for future edge TPU architecture.
- Collaborate cross-team, cross-organizational collaboration on AI model compression.
- Develop and maintain AI agents for model compression for edge TPUs.
- Develop quantized/compressed kernels for edge TPUs.

### 3.49 Senior Software Engineer, DeepMind

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, DeepMind |
| 팀/조직 | DeepMind / Google DeepMind |
| 근무지 | Zürich, Switzerland; London, UK |
| 경력 요건 | 5 years of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-12-03 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/139353118713225926-senior-software-engineer-deepmind |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience with software development in one or more programming languages.
- 5 years of experience with one or more of the following: embedded system or lower level software stacks (e.g., networking, storage, etc.), ML infrastructure, compilers (e.g. XLA), or specialization in another ML field.
- 5 years of experience in one or more of the following: architecting or developing distributed systems or concurrency, multi-threading, synchronization.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- Experience with hardware/software co-design, designs of digital logic at the Register Transfer Level (RTL).
- Experience working with compiler technology, specifically LLVM/MLIR and HPC compilation.

##### About the job

At DeepMind our mission is to build the world's first general-purpose learning agent. Central to this mission is the complex task of measuring the intelligence of our prototypes. As a Software Engineer, you will be working with the cutting edge AI agents developed by our exceptional team of Machine Learning and Neuroscience research scientists. Your responsibilities will include everything from creating systems for agent testing using 2D and 3D games to developing test problems within physics simulators. You will create graphical visualization of results, build competitive agent leaderboards and test new algorithms on robots. To succeed in this role you will need to have a strong foundation in software engineering and enjoy working on a wide range of challenging problems within a mission-driven team.

We develop and apply AI methods and models to Chip Design and work closely with research and product teams across Google.

Our team is composed of research scientists, research engineers and software engineers that have already had a big impact on real products via research breakthroughs. We work closely with hardware engineers, architects, and ML model developers to bring ideas to products.

Our team focuses on the automation of chip design to significantly accelerate product development. We work to solve complex challenges in RTL optimization, system design, and physical implementation. By developing robust automation workflows, we aim to streamline the backend design process, improve efficiency, and reduce time-to-market for complex hardware designs.

At DeepMind we've built a unique culture and work environment where long-term ambitious research grounded in real problems can flourish.

Artificial intelligence will be one of humanity’s most transformative inventions. At DeepMind, we are a pioneering AI lab with exceptional interdisciplinary teams focused on advancing AI development to solve complex global challenges and accelerate high-quality product innovation for billions of users. We use our technologies for widespread public benefit and scientific discovery, ensuring safety and ethics are always our highest priority.

We are pushing the boundaries across multiple domains. Our global teams offer learning opportunities and varied career pathways for those driven to achieve exceptional results through collective effort.

##### Responsibilities

- Write and test product or system development code.
- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.
- Design, develop, and optimize RTL simulation tools.
- Design and implement MLIR-based compiler transformations to optimize the performance of RTL tools.
- Work with product engineering teams to bring the software tools we are developing to production quality and deploy them across product lines.

### 3.50 Senior Software Engineer, ML Compiler, Frameworks and Performance

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, ML Compiler, Frameworks and Performance |
| 팀/조직 | Frameworks and Performance / Google Cloud |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 5 years of experience with software development in C++ or Python programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-07-13 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/141397531467621062-senior-software-engineer-ml-compiler-frameworks-and-performance |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 5 years of experience with software development in C++ or Python programming languages.
- Experience in machine learning (ML) infrastructure development or ML performance engineering.

##### Preferred qualifications

- Experience with ML compilers and their internals, experience writing compiler optimization passes.
- Experience with accelerator HW architectures (TPUs/GPUs).
- Experience with ML Inference frameworks such as vLLM, SG Lang, Pathways.
- Experience with ML frameworks such as TensorFlow, JAX, PyTorch, Keras.

##### About the job

Google Cloud's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google Cloud's needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. You will anticipate our customer needs and be empowered to act like an owner, take action and innovate. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Build and improve the next generation of ML Infrastructure at Google. Our team is part of the Core ML organization which is the central machine learning organization that provides ML software tools and hardware infrastructure to all the Google product areas and is driving ML excellence for Google and the world. From ML frameworks to performance debugging and tooling, from ML efficiency to applied ML, our team is involved in various aspects of AI and infrastructure that is pushing the ML frontier across all of Google.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Focus around driving continuous improvements to the machine learning software/hardware stack for Google first-party teams, and for Google Cloud Platform customers.
- Develop an intuitive understanding of various parts of Google’s ML training and serving stack with deep introspection across Frameworks (JAX, PyTorch), Accelerated Linear Algebra (XLA) and runtime stack.
- Identify opportunities to improve the efficiency of the ML workloads through insightful performance debugging for workloads and custom kernels and build solutions to deliver those improvements.
- Partner with other teams that own various parts of the ML stack to understand performance optimization use cases. Work with OSS ML inference frameworks such as TorchTPU, vLLM, SGLang to provide insights into performance bottlenecks.
- Support new and exciting ML paradigms (such as horizontal scaling for upcoming TPU chips) by making contributions across the stack and performance analysis tools.

### 3.51 Software Engineer III, Machine Learning Compiler, TPU Scaling

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, Machine Learning Compiler, TPU Scaling |
| 팀/조직 | TPU Scaling / Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience in low level systems programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-13 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/107943431245832902-software-engineer-iii-machine-learning-compiler-tpu-scaling |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience in low level systems programming languages (e.g. C++ or C).
- 1 year of experience with one or more of the following: Speech/audio (e.g., technology duplicating and responding to the human voice), reinforcement learning (e.g., sequential decision making), ML infrastructure, or specialization in another ML field.
- 1 year of experience with end-to-end Machine Learning (e.g., model deployment, model evaluation, data processing, debugging).
- Experience in performance optimization and compiler development.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical fields.
- 2 years of experience with data structures and algorithms.
- Experience developing accessible technologies.
- Experience with Hardware Design, Hardware Architecture.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
Our team develops the ML Compiler (XLA) for running workloads on thousands of TPU, GPU or other accelerators. Accelerated Linear Algebra (XLA) powers all Google’s internal ML workloads and is a preferred choice for external foundational model producers and researchers for its advanced performance, usability and open source nature. As part of the team, you will be developing the compiler's ability to generate efficient communication on TPU. Your team will develop the compiler's horizontal scaling stack including collective op lowering, hiding communication latency, program sharding and more. Together these make it possible to train and serve the world's largest models efficiently on TPU.Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $210000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Execute solutions in one or more specialized ML areas, utilize ML infrastructure, and contribute to model optimization and data processing.
- Implement and optimize collective operations (e.g., all-reduce, all-gather, reduce-scatter, all-to-all) in the XLA TPU backend, from HLO-level transformations to low-level code generation.
- Improve compiler scheduling to overlap communication with computation, balancing latency, memory pressure and throughput.
- Analyze current and upcoming TPU architecture and interconnect features and use them to improve scaling performance.
- Work with ML performance and research teams to diagnose scaling bottlenecks and reach roofline performance on critical workloads.

### 3.52 Software Engineer III, XLA GPU, AI/ML

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, XLA GPU, AI/ML |
| 팀/조직 | AI/ML / Google Cloud |
| 근무지 | Zürich, Switzerland |
| 경력 요건 | 2 years of experience with software development in C++ programming language |
| 고용형태 | Full-time |
| 게시일 | 2026-11-27 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/73859623051764422-software-engineer-iii-xla-gpu-ai-ml |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience with software development in C++ programming language, or 1 year of experience with an advanced degree.
- 1 year of experience with one or more of the following: Speech/audio (e.g., technology duplicating and responding to the human voice), reinforcement learning (e.g., sequential decision making), ML infrastructure, or specialization in another ML field.
- 1 year of experience with end-to-end Machine Learning (e.g., model deployment, model evaluation, data processing, debugging).
- Experience with Machine Learning Compilers.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical fields.
- 2 years of experience with data structures and algorithms.
- Experience developing accessible technologies.
- Experience with System design and architecture.
- Experience with contributions to open source XLA.
- Experience with Machine Learning programming on Google Cloud Platform.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

A machine learning compiler transforms a graph of calculations and other operations representing a machine learning model into an optimized sequence of instructions tailored to the processor it will run on. Producing an optimized program is very challenging but results in a many-fold speedup and can make or break an ML application or its business-model.

Our organization consists of teams in Zurich, Munich, London, New York and Sunnyvale in addition to partners and customers in many locations.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Write product or system development code.
- Collaborate with peers and stakeholders through design and code reviews to ensure best practices amongst available technologies (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Enhance the GPU software stack so that it performs faster and more efficiently on ML workloads.
- Launch new GPU optimizations end-to-end, including performance and correctness testing.
- Foster deep collaboration between customers, partners (e.g., GPU manufacturers) and the GPU compiler team.

### 3.53 Software Engineer, Compilers, Runtimes and Toolchains, Early Career

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, Compilers, Runtimes and Toolchains, Early Career |
| 팀/조직 | Early Career |
| 근무지 | Mexico City, CDMX, Mexico |
| 경력 요건 | 1 year of experience with data structures or algorithms |
| 고용형태 | Full-time |
| 게시일 | 2025-05-06 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/111182182432547526-software-engineer-compilers-runtimes-and-toolchains-early-career |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 1 year of experience with data structures or algorithms.
- 1 year of experience with software development using C++ and Python.
- Ability to communicate in English fluently to interact with local stakeholders in this customer-facing role.
- Experience in writing and debugging software code
- Experience with one or more programming languages

##### Preferred qualifications

- Experience with compilers or toolchains.
- Experience with low level programming, Android, iOS, macOS, or operating systems development.
- Knowledge of LLVM.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

As a Software Engineer on the Compilers, Runtimes and Toolchains (CRT) team, you will work very closely with other senior SWEs on the team in developing features in the space of LLVM optimization and code generation that support (but not limited to) build scalability, toolchain velocity, peak performance and safety. The SWE will develop changes (to tools and processes) that help us deliver state-of-the-art C++ toolchain efficiently and always correct and efficient + make the necessary changes upstream in LLVM toolchain that aligns with Google's needs and interests.

The Core team builds the technical foundation behind Google’s flagship products. We are owners and advocates for the underlying design elements, developer platforms, product components, and infrastructure at Google. These are the essential building blocks for excellent, safe, and coherent experiences for our users and drive the pace of innovation for every developer. We look across Google’s products to build central solutions, break down technical barriers and strengthen existing systems. As the Core team, we have a mandate and a unique opportunity to impact important technical decisions across the company.

##### Responsibilities

- Collaborate with teams to improve LLVM and related technologies to provide google developers with state-of-the-art toolchain and releases.
- Work with other senior SWEs and TLs on the team developing features and improvements to LLVM that support Google long term needs.
- Participate in team OKR planning and roadmap definition.  
  Identify problems that need to be solved through direct exchange with our customers.
- Bring your best self to the team and foster a collaborative culture.

### 3.54 Staff ML Compiler Engineer, TPU Performance Optimizations

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff ML Compiler Engineer, TPU Performance Optimizations |
| 팀/조직 | TPU Performance Optimizations |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-07-14 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/83143356728648390-staff-ml-compiler-engineer-tpu-performance-optimizations |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience with software design and architecture.
- Experience with machine learning, compilers, computer architecture, GPU programming, C++, Python.

##### Preferred qualifications

- Experience in open-source software development, including experience in releasing and supporting open-source projects.
- Experience with ML compilers and their internals, experience writing compiler optimization passes.
- Experience with debugging correctness and performance issues at all levels of the ML Software (SW) stack.
- Experience with GPU or TPU performance analysis.
- Comfortable with accelerator Hardware (HW) architectures (TPUs/Graphics Processing Unit (GPUs)).
- Comfortable debugging correctness and performance issues at all levels of the stack.

##### About the job

Google Cloud's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google Cloud's needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. You will anticipate our customer needs and be empowered to act like an owner, take action and innovate. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
Our team is focused around driving continuous improvements to the machine learning software/hardware stack and TPU compiler for Google first-party teams, and for Google Cloud Platform (GCP) customers.  
  
In this role, you will build the infrastructure powering the world’s most advanced machine learning.You will drive the future of Tensor Processing Unit (TPU) performance. You will design and implement advanced compiler optimizations such as pipelining, prefetching, and fusions to maximize TPU efficiency. You will directly impact internal Alphabet initiatives, including Large Language Model (LLM) development and chip co-design, while empowering external cloud customers. You will collaborate across teams to integrate frameworks like PyTorch and ensure the hardware remains the industry’s premier Machine Learning (ML) platform.The Google Cloud AI Research team addresses AI challenges motivated by Google Cloud’s mission of bringing AI to tech, healthcare, finance, retail and many other industries. We work on a range of unique problems focused on research topics that maximize scientific and real-world impact, aiming to push the state-of-the-art in AI and share findings with the broader research community. We also collaborate with product teams to bring innovations to real-world impact that benefits our customers.

##### Responsibilities

- Learn and build an intuitive understanding of various parts of Google’s ML stack: Frameworks (e.g., JAX, PyTorch), XLA and runtime stack.
- Research and develop the novel compiler optimizations targeting ML workloads, and emerging architectures.
- Identify opportunities to improve the efficiency of the ML workloads through insightful performance debugging for ML workloads and custom kernels, and build compiler solutions to deliver those improvements.
- Provide technical leadership and mentorship as a Team Lead (TL), and explore strategic initiatives.

### 3.55 ML Systems Software Engineer, Cloud AI

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | ML Systems Software Engineer, Cloud AI |
| 팀/조직 | Cloud AI |
| 근무지 | Kirkland, WA, USA; Seattle, WA, USA |
| 경력 요건 | 2 years of experience in building and architecting ML systems and infrastructure (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/123875894824444614-ml-systems-software-engineer-cloud-ai |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience in building and architecting ML systems and infrastructure (e.g., for model training, evaluation, deployment, serving).
- Experience designing and operating distributed computing systems for AI/ML workloads and experience with compilers or machine learning compilers.
- Experience in software optimizations on hardware, accelerators, or mobile machine learning software development.
- Experience with GPU programming (e.g., CUDA, OpenCL) or optimization techniques.
- Experience developing or optimizing operating system kernels to support AI/ML workloads.

##### Preferred qualifications

- Experience in Machine Learning infrastructure (e.g., model deployment, model evaluation, data processing, debugging).
- Experience with machine learning principles and model architectures.
- Experience in software engineering, software infrastructure engineering, security, Big Data and analytics, or cloud networking.
- Experience with deep learning frameworks (e.g., PyTorch, TensorFlow, Jax, Ray).

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

As a Machine Learning Software Engineer on the JAX Training Experience team, you will help make distributed Large Language Model (LLM) training on Google Cloud fast, scalable, and easy to use. Our team owns MaxText, Google’s open-source library providing high-performance JAX implementations of state-of-the-art models.  
  
You will work across the stack at the intersection of applied machine learning, distributed systems, and performance optimization on TPUs, GPUs, and CPUs. In addition to implementing modern model architectures and scaling techniques, you will profile and tune workload performance, build simulation and optimization tooling, run benchmarks, and support customer proofs of concept and escalations.   
  
Application Instructions: In most instances, this position requires in-person interviews as part of the hiring process.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $210000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Design scalable machine learning infrastructure to support large-scale model training and inference.
- Develop high-performance systems software to optimize distributed training pipelines for cloud environments.
- Optimize the execution performance of machine learning workloads on specialized hardware accelerators like GPUs and TPUs.
- Create efficient data ingestion pipelines to process massive datasets for machine learning applications.
- Build reliable APIs and microservices to expose machine learning models to external client applications.

### 3.56 Machine Learning Engineer III, Performance

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Machine Learning Engineer III, Performance |
| 팀/조직 | Performance / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/128404207693636294-machine-learning-engineer-iii-performance |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience with software development in one or more programming languages.
- 2 years of experience with performance, large-scale systems data analysis, visualization tools, or debugging.
- 2 years of experience with computer architecture, performance analysis, and performance modeling.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical fields.
- Experience in large language models and simulation.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

MARC (ML Architecture Co-Design) team drives TPU adoption and engaged differentiation by ensuring real-world ML software has a high-confidence path to maximum performance.   
  
We take a holistic, end-to-end approach to system performance—spanning hardware accelerators, software stacks, and complex workload orchestration—to deliver impact across 1P and 3P ecosystems.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $210000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Explore and define future machine learning (ML) accelerator system and chip architecture with objective and data-driven ground truth.
- Enable the peak performance of future ML systems with full stack ML hardware-software (HW-SW) co-design.
- Optimize critical path code to reduce latency and CPU consumption across distributed services.
- Develop automated performance testing frameworks to detect regressions early in the deployment pipeline.
- Configure system-level parameters and kernel settings to maximize hardware efficiency and network throughput.

### 3.57 Principal Engineer, GKE Platform for AI Inference Workloads

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Principal Engineer, GKE Platform for AI Inference Workloads |
| 팀/조직 | GKE Platform for AI Inference Workloads / Google Cloud |
| 근무지 | Seattle, WA, USA; Kirkland, WA, USA; Sunnyvale, CA, USA |
| 경력 요건 | 15 years of experience in software engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-12-09 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/95661198095065798-principal-engineer-gke-platform-for-ai-inference-workloads |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Computer Science, a related technical field, or equivalent practical experience.
- 15 years of experience in software engineering, or 15 years of experience with an advanced degree.
- Experience building distributed systems and driving technical strategy for platform-level infrastructure.
- Experience with Kubernetes, container runtimes, and AI/ML infrastructure (e.g., inference serving, LLM, hardware accelerators).

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- Experience interacting with senior customer stakeholders (CTOs, chief architects) to represent the technical vision of the organization.
- Demonstrated track record of significant technical contributions to the Kubernetes open-source project or related CNCF AI/ML projects (e.g., Kueue).
- Demonstrated track record of influencing cross-functional teams (product, engineering, research) to deliver complex technical outcomes.
- Deep technical understanding of high-performance networking (RDMA, NCCL), storage/caching architectures for massive model weights, and accelerator virtualization/sharing mechanisms.

##### About the job

Google Kubernetes Engine (GKE) is the industry standard for container orchestration and the core of Google Cloud’s modernization strategy. We are now embarking on a mission to reinvent GKE and Kubernetes as the premier substrate for the next generation of computing: AI inference at massive scale. We believe that serving foundation models and large language models represents a paradigm shift in cloud computing. These workloads demand a fundamental rethink of orchestration, moving from CPU-bound microservices to accelerator-bound, memory-bandwidth intensive workloads that require specialized scheduling, heterogeneous compute pools, and ultra-high-speed networking.

As the Principal Engineer, you will lead the technical and architectural reinvention of GKE to become the inference engine for the world. This leader will provide critical LLM Debugger (llm-d) leadership, defining and driving the long-term strategic technical priorities for integrating high-scale AI Inference and the llm-d stack as a core competency into the GKE platform, while leading our contributions to the broader open-source ecosystem.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $307000 - $427000 (USD) + 30% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead the architectural direction for llm-d, ensuring a highly optimized, scalable foundation for distributed LLM and Reinforcement Learning (RL) serving across the GKE fleet.
- Define GKE's evolution to support massive-scale inference and RL, solving novel orchestration problems in dynamic resource allocation, multi-host TPU/GPU scheduling, and high-throughput networking.
- Partner with strategic AI model builders, DeepMind, and Vertex AI to co-develop an AI-first roadmap, leveraging Google's custom silicon to optimize throughput and compute density.
- Lead the broader Kubernetes ecosystem and Open Source Software (OSS) community, driving key upstream initiatives to establish industry standards for AI, RL, and accelerator orchestration.

### 3.58 Senior GPU Performance Software Engineer, AI/ML

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior GPU Performance Software Engineer, AI/ML |
| 팀/조직 | AI/ML |
| 근무지 | London, UK |
| 경력 요건 | 5 years of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-11-26 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/76584247225131718-senior-gpu-performance-software-engineer-ai-ml |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience with software development in one or more programming languages.
- 5 years of experience with data structures and algorithms.
- 5 years of experience with machine learning algorithms and tools, artificial intelligence, deep learning, or natural language processing.
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- 1 year of experience in a technical leadership role.
- Experience with hardware/compiler co-design or high-performance computing (HPC).
- Experience in performance analysis and debugging, improving performance of single-node or multi-node (distributed) systems.
- Experience in GPU programming using CUDA or Triton kernels (or Palace/Mosaic kernels).
- Experience in Compiler optimizations, or related fields.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The Machine Learning (ML)-Omega team is responsible for optimizing, modeling, and evaluating GPU systems for comparative analysis and benchmarking for Google’s internal ML workloads. We strive for extracting maximum efficiency in Google’s GPU fleet, evaluating current and future ML workloads to guide decision-making for the Cloud hardware teams.

##### Responsibilities

- Identify and maintain Large Language Model (LLM) training and serving benchmarks that are representative of Google production, industry, and the ML community, using them to identify performance opportunities, drive Accelerated Linear Algebra (XLA) Graphics Processing Unit (GPU)/Triton performance, and guide XLA releases.
- Engage with Google product teams like DeepMind to solve their ML model performance problems, such as onboarding new LLM models and products on GPU hardware and enabling LLMs to train and serve efficiently at a very large scale.
- Run architecture-level simulations on GPU designs and perform roofline analysis to guide internal teams.
- Analyze performance and efficiency metrics to identify bottlenecks, as well as design and implement solutions at Google fleet-wide scale.
- Run performance benchmarks on GPU hardware using internal and external tools.

### 3.59 Senior Software Engineer, Cloud AI/ML Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Cloud AI/ML Infrastructure |
| 팀/조직 | Cloud AI/ML Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 5 years of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-11-12 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/120081008824328902-senior-software-engineer-cloud-ai-ml-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience with software development in one or more programming languages.
- 3 years of experience with end-to-end Machine Learning (e.g., model deployment, model evaluation, data processing, debugging).

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- Experience with Generative AI, Large Language Models, or Machine Learning infrastructure, including model deployment, profiling, and performance tuning.
- Experience with distributed computing leveraging GPUs or TPUs.
- Experience in technical leadership aligning team objectives and timelines with multiple adjacent teams.
- Experience in customer-facing technical support and enablement for enterprise or cloud customers, driving deployment and optimization of AI/ML workloads. Ability to scope and solve undefined problems in an environment where AI technologies are advancing.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Optimize end-to-end performance on AI infrastructure across the full technical stack to ensure systems operate at peak capacity.
- Conduct in-depth performance profiling, debugging, and troubleshooting of complex AI/ML training and inference workloads.
- Build internal tools and software for AI/ML infrastructure to provide an exceptional developer experience.
- Partner with cross-functional, cross-regional teams to ensure infrastructure delivers maximum value and drives customer success.
- Deliver technical enablement and support for key cloud customers, driving successful deployment and optimization of AI/ML workloads.

### 3.60 Senior Software Engineer, Cloud GPU

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Cloud GPU |
| 팀/조직 | Cloud GPU |
| 근무지 | Singapore |
| 경력 요건 | 5 years of experience with software development in one or more programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/91206930462057158-senior-software-engineer-cloud-gpu |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Computer Science or equivalent practical experience.
- 5 years of experience with software development in one or more programming languages (e.g., Python, C, C++, Java, JavaScript).
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- 5 years of experience with data structures and algorithms.
- 1 year of experience in a technical leadership role, including a track record of coaching and mentoring junior engineers.
- Experience with large-scale Cloud Infrastructure, Cloud Services, or GPUs.
- Ability to communicate fluently in English and Mandarin to effectively support client management in the region.

##### About the job

The Cloud GPU team is central to Artificial Intelligence (AI) innovation, dedicated to building and maintaining an industry-leading Graphics Processing Unit (GPU) fleet and AI Platform. Our core mission is to empower Google Cloud's most sophisticated training and inference customers by providing unparalleled computational resources. We are responsible for the entire lifecycle of GPU offerings within Google Cloud, from the initial launch of new GPU families to ensuring their optimal reliability and operational excellence for AI workloads. The team works at the intersection of hardware, software, data science and applied AI, constantly pushing the boundaries of what's possible in accelerated computing. We collaborate closely with internal and external partners to deliver the foundational infrastructure that fuels advancements in artificial intelligence across industries.

As a Senior Software Engineer, you will develop the next-generation technologies that change how users connect, explore, and interact with information and one another. You will bring ideas from all areas, including distributed computing, large-scale system design, networking and data storage, artificial intelligence, etc. You will focus on delivering tangible growth in the AI infrastructure space.

##### Responsibilities

- Design and implement highly scalable software solutions and Machine learning (ML) infrastructure, supporting the integration of new GPUs in Google Compute Engine and scaling the existing Cloud GPU fleet.
- Write, test, and review complex product code and technical specifications, collaborating with peers through design and code reviews to ensure best practices in software architecture, accuracy, testability, and efficiency.
- Maintain and support existing accelerator solutions by actively triaging, debugging, and resolving complex production issues, analyzing their root causes and impact on hardware, network, and service operations.
- Engage with customers to troubleshoot and resolve issues promptly, ensuring optimal reliability and operational excellence for AI workloads.
- Contribute to technical documentation and adapt educational content based on product updates, system developments, and user feedback to ensure seamless knowledge sharing across the team.

### 3.61 Senior Software Engineer, Gemini Inference

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, Gemini Inference |
| 팀/조직 | Gemini Inference / Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 5 years of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-11-26 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/138207750793372358-senior-software-engineer-gemini-inference |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 5 years of experience with software development in one or more programming languages.
- 3 years of experience testing, maintaining, or launching software products, and 1 year of experience with software design and architecture.
- 3 years of experience with developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies or storage.
- Experience with distributed systems or backend infrastructure.
- Experience with Cloud infrastructure and AI platforms.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- Experience with one or more of C++, Go, Java, or Python.
- Inference experience.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.   
  
The AI Inference team builds and operates the stack that serves Gemini across GPU and TPU fleets, including air-gapped Google Distributed Cloud (GDC) environments. Our scope covers gateways and routing, the control plane, model servers, performance, hardware enablement, and release.  
  
The control plane team is responsible for how models are deployed, placed, scaled, and upgraded, and for how traffic and capacity are managed across the fleet. As model sizes, context lengths, and hardware options grow, many of the assumptions behind traditional scheduling, load balancing, and quota systems stop holding. A lot of our work is rethinking those systems for generative AI workloads.Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Write and test product or system development code.
- Participate in, or lead design reviews with peers and stakeholders to decide amongst available technologies.
- Review code developed by other developers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Contribute to existing documentation or educational content and adapt content based on product/program updates and user feedback.
- Triage product or system issues and debug/track/resolve by analyzing the sources of issues and the impact on hardware, network, or service operations and quality.

### 3.62 Senior Staff Software Engineer, ML Performance, GPU

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Staff Software Engineer, ML Performance, GPU |
| 팀/조직 | GPU / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-12-04 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/128831548349653702-senior-staff-software-engineer-ml-performance-gpu |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 7 years of experience leading technical project strategy, ML design and optimizing end-to-end Machine Learning (e.g., model deployment, model evaluation, data processing, debugging, fine tuning).
- Experience with modern GPU architectures, memory hierarchies, and performance bottlenecks.
- Experience with low-level GPU programming (CUDA, Triton, CUTLASS, etc.) and performance engineering techniques.
- Experience with modern LLMs and their deployment on AI accelerators.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 5 years of experience in a technical leadership role leading project teams and setting technical direction.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with machine learning algorithms and tools.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Google’s Core ML organization is seeking software engineers for the ML Performance team to drive GPU performance optimizations for Gemini models. Working in close partnership with DeepMind and XLA, the team also writes custom kernels in CUDA, Triton, and Pallas/Mosaic to achieve peak efficiency.

The ML Performance team focuses on performance analysis such as headroom/roofline analysis, benchmarking, and hill-climbing, along with advanced optimization techniques including sharding, compiler optimizations, quantization, custom kernels, and agentic optimizations. Beyond delivering immediate model-specific improvements, the team achieves scalable results by promoting these point optimizations into principled, stack-level enhancements across compilers and kernel libraries to boost out-of-the-box performance.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $262000 - $364000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Identify and maintain Large Language Model (LLM) training and serving benchmarks, use these to identify performance opportunities, drive XLA:GPU/Triton performance toward state-of-the-art, and guide XLA releases.
- Collaborate with DeepMind to solve their ML model performance challenges, such as onboarding new LLM models and products on GPU hardware and enabling LLMs to train and serve efficiently on a very large scale.
- Run architecture level simulations on GPU designs, perform roofline analysis to guide internal teams, and explore novel model/data efficiency techniques.
- Analyze performance and efficiency metrics to identify bottlenecks, design, and implement solutions at Google fleet-wide scale.
- Collaborate with tooling and fleet metrics sub-teams to build tools that track performance and efficiency and extract metrics from Google’s running workloads.

### 3.63 Software Engineer II, Emergent AI Infrastructure, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer II, Emergent AI Infrastructure, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 1 year of experience with software development in one or more programming languages |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/94702841641214662-software-engineer-ii-emergent-ai-infrastructure-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 1 year of experience with software development in one or more programming languages.
- 1 year of experience with data structures and algorithms.
- 1 year of experience building and developing large-scale infrastructure or distributed systems.

##### Preferred qualifications

- Master's degree in Computer Science, or a related technical field.
- 1 year of experience with software development in a large-scale cloud environment (including internships).
- Experience testing, maintaining, and launching software products/infrastructure.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Ability to grow in a fast-paced, dynamic environment, adapt to rapidly changing priorities. Exceptional problem-solving skills, bias for action and incremental delivery.
- Passion for building deep system skills such as low level system software, OS, firmware, low level networking understanding, or hardware, etc.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

As a Software Engineer, you will have exposure to fully integrated AI infrastructure systems (GPU and/or TPU), from hardware to software design and workload management, to developing large scale training and inference workloads, and optimizing performance.

You will use your experience in building large AI clusters using the latest technologies for AI acceleration and cluster interconnects and networking. We're building the AI infrastructure for the future, so if you are interested in building a brand new product in a fast-paced environment, rather than just evolving an existing one, this may be the role you are looking for.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Contribute to developing software, tools, infrastructure for the hybrid and on-prem AI infrastructure business.
- Work with peer engineers within Google teams to deliver well scoped projects, with good quality and documentation.
- Support the team in maintaining and enhancing product, engineering, operational, and support excellence to ensure reliable and high-performance operations.
- Work closely with cross-functional teams to ensure the timely delivery of new product features.
- Learn about Google's oncall best practices and participate in an oncall support rotation.

### 3.64 Software Engineer III, Emergent AI Infrastructure, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, Emergent AI Infrastructure, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 2 years of experience with software development or 1 year of experience with an advanced degree in an industry setting |
| 고용형태 | Full-time |
| 게시일 | 2026-11-20 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/115099203243254470-software-engineer-iii-emergent-ai-infrastructure-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 2 years of experience with software development or 1 year of experience with an advanced degree in an industry setting.
- 2 years of experience with software development in one or more programming languages.
- 2 years of experience building and developing large-scale infrastructure or distributed systems.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical fields.
- 3 years of experience in professional software engineering in a large-scale cloud environment with strong foundational knowledge in building and operating compute infrastructure.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Expertise with on-premises/hybrid products, potentially having led significant deployments and exceptional problem-solving and analytical skills, bias for action and incremental delivery.
- Strong understanding of cloud platforms, including architectural understanding and the ability to grow in a fast-paced, dynamic environment, adapt to rapidly changing priorities.
- Passion for working on infrastructure and tools in operations, reliability area.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

As a Software Engineer, you will have exposure to fully integrated AI infrastructure systems (GPU or TPU), from hardware to software design and workload management, to developing large-scale training and inference workloads, and optimizing performance. You will use your experience building large AI clusters using the latest technologies for AI acceleration and cluster interconnects and networking. We're building the AI infrastructure for the future, so if you are interested in building a brand new product in a fast paced environment, rather than just evolving an existing one, this may be the role you are looking for.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Contribute significantly to the strategic goal for the hybrid and on-prem infrastructure business by assisting in defining and delivering architecture and roadmap initiatives.
- Work with peer engineers and managers within Google teams and external partners to influence product and team roadmap.
- Support the team in maintaining and enhancing product, engineering, operational, and support excellence to ensure reliable and high-performance operations.
- Work closely with cross-functional teams to ensure the timely delivery of new product initiatives.
- Partner with internal cross-functional organizations and external vendors and partners and contribute to customer advocacy by understanding user needs and helping to deliver solutions that meet customer needs.

### 3.65 Software Engineer III, Hardware/Software Co-Design

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer III, Hardware/Software Co-Design |
| 팀/조직 | Hardware/Software Co-Design / Technical Infrastructure |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience programming in C++ or Python |
| 고용형태 | Full-time |
| 게시일 | 2026-10-07 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/122897924597129926-software-engineer-iii-hardware-software-co-design |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Computer Science, Electrical Engineering, or equivalent practical experience.
- 2 years of experience programming in C++ or Python.
- 2 years of experience developing compute/storage systems, software systems, or networks.

##### Preferred qualifications

- Master's degree or PhD in Computer Engineering, Electrical Engineering, or Computer Science.
- 2 years of experience with hardware design, and data structures or algorithms. Experience in Python and good understanding of Object Oriented Programming and Functional Programming.
- Experience with distributed systems, OS/kernel, network system design, and large-scale storage systems.
- Experience with non-x86 microarchitectures including low level performance analysis.
- Experience with interfacing to industry-standard HDL simulators, such as Register Transfer Level code in Verilog.
- Experience with silicon architecture and design with the ability to root cause performance bottlenecks in consumer devices.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

In this role, you will help solve complex problems including hardware acceleration, performance bottlenecks, computer architecture, automation, and machine learning. You will perform research, design, and development for the hardware, software, and networking technologies that power all of Google's products and services.

Behind everything our users see online is the architecture built by the Technical Infrastructure team to keep it running. From developing and maintaining our data centers to building the next generation of Google platforms, we make Google's product portfolio possible. We're proud to be our engineers' engineers and love voiding warranties by taking things apart so we can rebuild them. We keep our networks up and running, ensuring our users have the best and fastest experience possible.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $147000 - $210000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Design, develop, test, deploy, maintain, and improve software.
- Manage individual project priorities, deadlines, and deliverables.
- Provide end-to-end performance analysis for deployed platforms.
- Inform direction for research where engineering gaps are identified that merit improved solutions.

### 3.66 Software Engineer, Accelerators Software/Hardware Co design, DeepMind

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, Accelerators Software/Hardware Co design, DeepMind |
| 팀/조직 | DeepMind / Google DeepMind |
| 근무지 | Mountain View, CA, USA; San Francisco, CA, USA |
| 경력 요건 | Bachelor's degree in Computer Science, a related technical field, or equivalent practical experience. |
| 고용형태 | Full-time |
| 게시일 | 2026-10-20 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/93392001784783558-software-engineer-accelerators-software-hardware-co-design-deepmind |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Computer Science, a related technical field, or equivalent practical experience.
- Experience in software development using Python and C++.
- Experience with Machine Learning (ML) hardware accelerators and ML inference software.

##### Preferred qualifications

- PhD in Computer Engineering, Computer Science, or a related field.
- 2 years of experience with hardware accelerators, including architecture, software/hardware co-design, and performance optimization.
- 2 years of experience with collaborative, hyper-scaler software development and engineering best practices.
- Experience scoping, planning, and executing projects towards team goals in ambiguous environments.

##### About the job

We are building a next-generation compute platform for cutting-edge AI inference workloads, with an emphasis on innovative memory technologies, hardware acceleration, and software/hardware codesign.

At Google DeepMind you’ll be joining our team of scientists and engineers who are directly impacting the future of machine learning for Google and industry.

Artificial intelligence will be one of humanity’s most transformative inventions. At Google DeepMind, we are a pioneering AI lab with exceptional interdisciplinary teams focused on advancing AI development to solve complex global challenges and accelerate high-quality product innovation for billions of users. We use our technologies for widespread public benefit and scientific discovery, ensuring safety and ethics are always our highest priority.

We are pushing the boundaries across multiple domains. Our global teams offer diverse learning opportunities and varied career pathways for those driven to achieve exceptional results through collective effort.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Collaborate with product teams to design, implement, and prototype novel software algorithms.
- Oversee software/hardware codesign, kernel optimization, performance benchmarking and optimization.
- Collect insights to influence future software and hardware design and the technology roadmap.

### 3.67 Software Engineer, ML Infrastructure, PhD, Early Career, 2027

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer, ML Infrastructure, PhD, Early Career, 2027 |
| 팀/조직 | 2027 / AI and Infrastructure (AI2) |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | PhD degree in Computer Science, Electrical Engineering, or a related technical field, or currently pursuing a PhD with formal thesis submission completed prior  |
| 고용형태 | Full-time |
| 게시일 | 2026-12-09 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/139786798740972230-software-engineer-ml-infrastructure-phd-early-career-2027 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- PhD degree in Computer Science, Electrical Engineering, or a related technical field, or currently pursuing a PhD with formal thesis submission completed prior to the start date.
- Experience coding in one of the following programming languages including but not limited to: C, C++, Python Java or Golang.
- Experience in software development for large-scale distributed systems, machine learning infrastructure, compilers, or performance optimization.

##### Preferred qualifications

- Experience in Machine Learning model development and deployment frameworks (e.g., PyTorch, Tensorflow, Jax, Ray), AI accelerators (e.g., TPUs, GPUs), model architectures (e.g., encoders, decoders, transformers), or APIs.
- Research publications in peer-reviewed systems, computer architecture, or machine learning venues, or contributions to open-source ML systems.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Core ML is Google's central machine learning organization within [AI Infrastructure](https://aiinfra.google/). The organization builds the foundational ML software tools, frameworks, compilers, and performance infrastructure that power Google's AI models and Google Cloud customers globally.

Our team works across Google's vertically integrated AI stack, spanning custom silicon (e.g. Google Cloud TPUs), GPUs, CPUs, ML compilers (e.g. OpenXLA), frameworks (e.g., JAX, PyTorch, and TensorFlow), and ML performance profiling and diagnostic tools. We operate as software engineers with a research lens, solving ambiguous, long-horizon problems in large-scale ML training, serving, and fleet efficiency and landing those solutions directly in production.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Master the end-to-end machine learning training and serving infrastructure.
- Identify and implement optimizations to enhance the efficiency of machine learning systems.
- Drive ambiguous projects from rapid prototype evaluation to scalable, production-ready systems.
- Collaborate across teams to build and optimize efficient Machine Learning infrastructure solutions.

### 3.68 Staff Software Engineer (TL), AI/ML, Pod Health

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer (TL), AI/ML, Pod Health |
| 팀/조직 | Pod Health / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/132412173463757510-staff-software-engineer-tl-ai-ml-pod-health |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience building and developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage, or hardware architecture.
- Experience in technical leadership.
- Experience with containerization and orchestration frameworks (e.g., Kubernetes, Docker).
- Experience with Unix/Linux environments.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- Experience in Unix/Linux operating systems internals and administration.
- Experience in working with manageability stack, machine health, network health, etc.
- Experience with distributed systems, networks, or compute technologies.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

We’re seeking a highly experienced Software Engineer (IC) to drive software development for TPU system control planes. In this role, you will be responsible for designing and implementing health management systems that rely on hardware telemetry. Build analytics for detecting hardware problems and develop different health rules specializes in detecting ICI, OCS, EMD, Tross, and out of band entities failure modes. Build algorithm to generate correlated failures and suggest actions for repair workflows, integrating with both TPU cluster and cloud infrastructure. Also build the Diagnoser for the specialized health rules which will help the maintaining and operating these TPU clusters a lot easier.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects.
- Design, develop, test, deploy, maintain, and enhance large scale software solutions.
- Influence and coach a distributed team of engineers.
- Facilitate alignment and clarity across teams on goals, outcomes, and timelines.
- Manage project priorities, deadlines, and deliverables.

### 3.69 Staff Software Engineer, Accelerators Systems Platforms Software Architect

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Accelerators Systems Platforms Software Architect |
| 팀/조직 | Accelerators Systems Platforms Software Architect / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-05 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/105404257317855942-staff-software-engineer-accelerators-systems-platforms-software-architect |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience testing, and launching software products.
- 5 years of experience working with embedded operating systems.
- Experience in development within embedded systems/firmware design and in lower-level computer systems/architecture, embedded systems, and kernel development.
- Experience in PCI express and data center server.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction. 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with Linux kernel (building and configuring Linux kernels for embedded systems), and understanding of kernel internals: virtual memory, interrupt handling, device drivers etc.
- Experience in High Performance Computing and data center Networking.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

We co-design with hardware (HW) engineering, develop, test, help deploy and debug the software required to make accelerators work: board and chip firmware, Linux kernel drivers, hardware design simulators, integration within Google server and cluster configuration, monitoring and massive distributed systems. We are helping develop the software (SW) that power the AI hypercomputers of the AI and Machine Learning era for the Google Data Center that underpin Google Cloud offering and all Domain Specific Computation for Google internal workloads. We work on interesting systems that push the boundaries of computation -- Google servers/networks and the latest Accelerators (TPUs, GPUs, Video Transcoders and other Accelerators).

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Provide technical leadership on high-impact projects.
- Influence and coach a distributed team of engineers.
- Design, develop, test, deploy, maintain, and enhance large-scale software solutions.
- Serve as a TL, anchoring ownership of key systems software modules that underpin our Accelerators platforms including TPUs and other domain specific computations platforms. Be responsible for coordinating with the rest of the organization to drive the successful execution of NPI programs.
- Interface and drive industry ecosystem engagement related to help deliver at the Speed of Light of the externalization of our TPU Accelerators platforms.

### 3.70 Staff Software Engineer, Google Cloud Compute, Performance

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, Google Cloud Compute, Performance |
| 팀/조직 | Performance / AI and Infrastructure (AI2) |
| 근무지 | Seattle, WA, USA |
| 경력 요건 | 8 years of experience programming in C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-12-03 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/72746628447904454-staff-software-engineer-google-cloud-compute-performance |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience programming in C++.
- 5 years of experience building and developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage, or hardware architecture.
- Experience with CPU/memory architectures (e.g., x86, ARM) and modern server hardware performance characteristics.
- Experience as an architect or technical lead for multi-year infrastructure initiatives from conception to global deployment.
- Experience in one or more of the following domains: OS kernels, hypervisors/virtualization stacks (e.g., KVM, Xen), high-performance networking drivers, storage stacks.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- 3 years of experience in a technical leadership role leading project teams and setting technical direction.
- Experience collaborating directly with principal engineers at strategic enterprise client organizations to root-cause and resolve complex, large-scale system performance bottlenecks.
- Understanding of hardware/software boundaries, including performance profiling tools, microarchitectural optimization, and hardware acceleration techniques.
- Ability to navigate ambiguity and drive technical alignment across distinct organizational boundaries, including Product Management, Hardware Engineering, and foundational Software teams.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

As a Staff Software Engineer on the Google Cloud Compute (GCE) Performance team, you will provide technical leadership and drive the architectural direction for Google Cloud’s foundational Virtual Machine (VM) offerings.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Partner with Product Management and cross-functional engineering teams to define the roadmap for GCE’s next-generation VM offerings, translating high-level business goals into concrete technical execution plans.
- Design, architect, and develop scalable technical solutions that optimize VM performance, push the boundaries of hardware efficiency, and maximize infrastructure utilization.
- Lead complex, multi-functional initiatives across hardware, kernel, virtualization, and product teams to drive critical GCE performance initiatives from conception to production.
- Act as a trusted technical advisor to GCE’s most critical, high-profile customers. Analyze, benchmark, and optimize their massive-scale workloads to ensure performance exceeds expectations and unlocks business value.
- Shape the technical culture of the broader organization by mentoring junior and senior engineers, conducting design reviews, and establishing engineering best practices for performance analysis.

### 3.71 Staff Software Engineer, TPU, Performance

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Software Engineer, TPU, Performance |
| 팀/조직 | Performance / Google Cloud |
| 근무지 | Sunnyvale, CA, USA; Kirkland, WA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-12-01 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/77401101686448838-staff-software-engineer-tpu-performance |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience with one or more of the following: speech/audio (e.g., technology duplicating and responding to the human voice), reinforcement learning (e.g., sequential decision making), ML infrastructure, or specialization in another ML field.
- 5 years of experience with ML design and ML infrastructure (e.g., model deployment, model evaluation, data processing, debugging, fine tuning).
- 5 years of experience testing, and launching software products, and 3 years of experience with software design and architecture.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 8 years of experience with data structures and algorithms.
- Experience with machine learning, compiler optimization, code generation, and runtime systems for GPU architectures (OpenXLA, MLIR, Triton, etc.).
- Experience in tailoring algorithms and ML models to exploit ML accelerator architecture strengths and minimize weaknesses.
- Experience in low-level GPU programming (CUDA, OpenCL, etc.) and performance tuning techniques.
- Understanding of modern Graphics Processing Unit (GPU), TPU or other ML accelerator architectures, memory hierarchies, and performance bottlenecks.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Google’s Core Machine Learning (ML) organization is seeking software engineers to join the team known for pioneering work with Tensor Processing Units (TPUs). In this role, you will work on Gemini, as well as industry leading open-source models, to understand model architecture and optimize the performance of these Machine Learning (ML) models on TPU systems for both Just After eXecution (JAX) and PyTorch platforms. You will improve the performance of ever-evolving ML workloads, achieving results. These fundamental efforts will influence next-generation (next-gen) TPU architectures via partnerships, ensuring performance for Gemini and Open-Source Software (OSS) Machine Learning (ML) models.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Identify and maintain ML training and serving benchmarks that are representative to Google production and broader ML industry.
- Achieve performance for customer launches, and in case of third-party/Open-Source Software (3P/OSS) models, for engaged benchmark submissions ML commons, InferenceMAX, etc.).
- Use the benchmarks to identify performance opportunities and drive out-of-the-box performance toward improving the compiler, runtime, etc., in collaboration with those teams.
- Engage with Google Product teams and researchers to solve their performance problems (e.g., onboard new ML models and products on Google new TPU hardware, enabling larger models (giant models) to train efficiently on a very large-scale (i.e., thousands of TPUs).
- Analyze performance and efficiency metrics to identify bottlenecks, design, and implement solutions at Google fleet-wide scale.

### 3.72 ATE Test Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | ATE Test Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 4 years of experience in test engineering or product engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/124242427333485254-ate-test-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or in a related field, or equivalent practical experience.
- 4 years of experience in test engineering or product engineering.
- Experience with Automatic Test Equipment (ATE) (e.g., Advantest or Teradyne platforms).

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Mechanical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- 6 years of experience in test engineering or product engineering.
- Experience in ASIC or SoC test development, bring-up, or debug for prototypes or HVM.
- Experience with Scan/ATPG test development, especially SSN/Streaming Fabric techniques, or Memory BIST test development and repair scheme implementation, including BISR/BIRA.
- Experience in testing IP such as PLL, PVT sensors, Thermal Diodes, Process Monitor Ring Oscillator (PMRO), Droop Detector, Aging Sensor, and eFuse.
- Experience with PCIE, DDR and HBM testing.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

Google's custom-designed silicon hardware is at the core of our technical infrastructure, powering the world's most advanced data centers.

As a Silicon Infrastructure Engineer on this team, you will drive the development of comprehensive Automated Test Equipment (ATE) test solutions for the high-volume manufacturing of our custom SoCs. You will collaborate with cross-functional hardware and software teams to ensure optimal test coverage, validate performance, and screen for defects to deliver high-quality silicon at scale. Your work will span the entire product lifecycle, providing a unique opportunity to follow silicon from design and bring-up into the field. You'll apply your expertise in IC test flows, wafer processing, qualification, and failure analysis to close the feedback loop, directly influencing the next generation of Google's custom chips.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $138000 - $197000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Develop and drive implementation of Silicon Test requirements with internal design teams and external vendors.
- Drive SoC product bring-up, verification, and qualification from initial testing through production correlation.
- Leverage ATE test experience and expertise to drive quality improvements.
- Collaborate with design, DFT and quality teams to drive best practices for post silicon testing.
- Drive silicon production success through test optimization, data analysis, yield improvement, and failure analysis.

### 3.73 Hardware Systems Test Engineer, Networking, Platforms Infrastructure Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Hardware Systems Test Engineer, Networking, Platforms Infrastructure Engineering |
| 팀/조직 | Platforms Infrastructure Engineering |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience working in a hardware or data center technical environment |
| 고용형태 | Full-time |
| 게시일 | 2026-11-13 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/107682898529657542-hardware-systems-test-engineer-networking-platforms-infrastructure-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degreein Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 2 years of experience working in a hardware or data center technical environment.
- 2 years of experience with Linux, networking, network troubleshooting, failure analysis.
- Experience with diagnosis, data center server, debugging/troubleshooting.

##### Preferred qualifications

- Master's degree or Ph.D. in Electrical Engineering, Computer Engineering, or a related technical discipline.
- 5 years of validation engineering experience focused on hyperscale servers, high-performance computing, or data center platform infrastructure.
- Proven experience building automated hardware test suites and integrating test benches into continuous integration (CI/CD) pipelines.
- Strong cross-functional technical leadership skills with a proven track record of driving complex hardware anomalies to resolution.

##### About the job

Platforms Infrastructure Engineering (PIE) delivers high-performance compute, storage, and networking hardware infrastructure powering next-generation system platforms. As a Hardware Test Engineer within PIE, you will lead the validation, bring-up, and qualification of complex hardware systems from early design phase prototypes to deployment readiness.  
  
In this role, you will partner closely with silicon designers, system architects, and network test engineers. You will help drive rigorous validation plans, isolate, troubleshoot and debug board-level and system-level anomalies, and build automated testbeds to ensure our platform infrastructure meets high standards for performance, efficiency, and reliability.

Our Platforms Infrastructure Engineering team designs and builds the   
hardware and software technologies that power all of Google's services. Our computational challenges are complex and unique, enabled by cutting-edge custom hardware designed and made in-house. As a hardware engineer, you will design and build the systems that are the heart of the world's largest and most powerful computing infrastructure. You will see those systems from concept all the way through to high-volume manufacturing. Your work has the potential to shape the machinery that goes into our cutting-edge data centers, affecting millions of Google users.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $132000 - $189000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Help design and build complex system-level testbeds and maintain lab space, tools and infrastructure.
- Diagnose hardware, silicon, and system level issues using software tools to isolate root causes across hardware, firmware, and signal interfaces.
- Design and maintain automated test scripts and automation tools to enable continuous validation and regression coverage. Generate implementation plans and provide technical expertise and guidance during deployment activities.
- Collaborate with cross-functional teams to address hardware bugs, and ensure seamless resolution.
- Anticipate and resolve problems by applying knowledge and skills, escalating design, manufacturing and product test issues to other people within the organization when appropriate.

### 3.74 Manufacturing Test Development Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Manufacturing Test Development Engineer, Google Cloud |
| 팀/조직 | Google Cloud / Platforms Infrastructure Engineering |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 5 years of experience in coding |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/89560660907565766-manufacturing-test-development-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 5 years of experience in coding, developing test methodologies, writing test plans, creating test cases, and debugging.
- Experience in Python.
- Experience with Machine Learning.
- Experience with manufacturing test and factory bring-up.
- Experience in developing and implementing manufacturing test strategies and optimizing test processes.

##### Preferred qualifications

- 10 years of experience in manufacturing tests and software development.
- 3 years of experience working in a complex, matrixed organization.
- 2 years of experience providing technical leadership and leading projects (e.g., test, release, etc.).
- 1 year of experience working with executive leaders.
- Experience creating end-to-end manufacturing test strategies from structural through functional and system tests.
- Experience architecting manufacturing test solutions for high-performance compute-based products (i.e., GPUs).

##### About the job

At Google, our philosophy is build it, break it and then rebuild it better. That thinking is at the core of how we approach testing at Google. Unlike roles with similar names at the other companies, Test Engineers at Google aren't manual testers -- you write scripts to automate testing and create tools so developers can test their own code. As a Test Engineer, you navigate Google's massive codebase, identify weak spots and constantly design better and creative ways to break software and identify potential problems. You'll have a huge impact on the quality of Google's growing suite of products and services.Our Platforms Infrastructure Engineering team designs and builds the hardware and software technologies that power all of Google's services. Our computational challenges are complex and unique, enabled by cutting-edge custom hardware designed and made in-house. As a hardware engineer, you will design and build the systems that are the heart of the world's largest and most powerful computing infrastructure. You will see those systems from concept all the way through to high-volume manufacturing. Your work has the potential to shape the machinery that goes into our cutting-edge data centers, affecting millions of Google users.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $150000 - $217000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Define the Manufacturing Test Strategy for new products and work with partners to jointly develop required test solutions.
- Drive manufacturing test development for new and existing product designs, and architect and write test software to drive end-to-end test coverage based on product and quality requirements.
- Design, build, and deploy test platforms for Google's global manufacturing partners.
- Develop automated test scripts for functional and system tests, and manage software installation using Python.
- Analyze, troubleshoot, and root cause manufacturing yield issues and field escapes, driving issues to closure with preventive measures.

### 3.75 Platforms Test Engineer, Platforms Infrastructure Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Platforms Test Engineer, Platforms Infrastructure Engineering |
| 팀/조직 | Platforms Infrastructure Engineering / Google Cloud |
| 근무지 | Sunnyvale, CA, USA; Austin, TX, USA |
| 경력 요건 | 3 years of experience in coding |
| 고용형태 | Full-time |
| 게시일 | 2026-12-09 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/126170721620501190-platforms-test-engineer-platforms-infrastructure-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 3 years of experience in coding, developing test methodologies, writing test plans, creating test cases, and debugging.
- 2 years of experience in embedded systems.

##### Preferred qualifications

- Master's or PhD degree in Computer Science, Electrical Engineering, or a related field.
- 3 years of experience in specialized testing such as production testing, system integration testing, etc.
- 1 year of experience working in a complex, matrixed organization.

##### About the job

At Google, our philosophy is build it, break it and then rebuild it better. That thinking is at the core of how we approach testing at Google. Unlike roles with similar names at the other companies, Test Engineers at Google aren't manual testers -- you write scripts to automate testing and create tools so developers can test their own code. As a Test Engineer, you navigate Google's massive codebase, identify weak spots and constantly design better and creative ways to break software and identify potential problems. You'll have a huge impact on the quality of Google's growing suite of products and services.

The Core Systems and Capacity Assurance team in Platforms Infrastructure Engineering is responsible for delivering the tools and systems that manage the state of a machine throughout it's service lifetime while part of the Google Fleet. We are also responsible for the diagnostic tests, and repair strategies to ensure that a machine is healthy and ready to serve. This includes software installation, hardware health testing, and machine management.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $126000 - $180000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Utilize or develop automation tools or scripts to improve product and engineering health.
- Develop test plans based on Product Excellence/test strategy. Conduct test plan reviews with engineers within one or multiple teams.
- Define the test framework, test preconditions, and other test control and reporting functions to enable others to test functionality.
- Improve existing test infrastructure or create new test infrastructure to increase efficiency and productivity in test case development, scheduling, or deployment.
- Participate in product design review with product managers, software/hardware engineers, and other stakeholders to contribute to product design, testability, and implementation.

### 3.76 Product Engineer Lead, Silicon Product and Test Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Product Engineer Lead, Silicon Product and Test Engineering |
| 팀/조직 | Silicon Product and Test Engineering |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 10 years of experience with VLSI technologies |
| 고용형태 | Full-time |
| 게시일 | 2026-12-08 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/139817104030212806-product-engineer-lead-silicon-product-and-test-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Mechanical Engineering, Materials Science, Chemical Engineering, related degree or equivalent practical experience.
- 10 years of experience with VLSI technologies, product and test engineering, and semiconductor processing.
- 6 year of people management experience developing employees.
- Experience with Automated Test Equipment (ATE) or System-Level Test (SLT) development utilizing industry-standard systems (e.g., Advantest V93000 or Teradyne UltraFLEX).

##### Preferred qualifications

- PhD degree.
- Experience with spatial wafer map pattern recognition, Part Average Testing outlier algorithms, multivariate correlation, and ANOVA modeling.
- Experience with advanced multi-die and packaging configurations (e.g., 2.5D, TSMC InFO, or advanced multi-chip substrates).
- Experience developing products on advanced semiconductor technology nodes (e.g., 3nm, 2nm, A14 nodes).
- Experience executing silicon product qualification (ESD, Latch-Up, HTOL) and package-level reliability testing (MSL, uHAST, TC).
- Proficiency in advanced statistical analysis software (e.g., JMP, Tibco Spotfire, PDF Solutions/yieldXC, or Galaxy) and database management.

##### About the job

Our Silicon Product and Test Engineering team bridges the gap between pre-silicon design, first-silicon bring-up, and automated production testing. A strong understanding of IC flows, wafer processing, testing, qualification, and failure analysis is expected. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences, researching and developing new technologies to shape the future of computing.Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $192000 - $278000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead a high-performing team of product, test, and characterization engineers responsible for introducing and scaling flagship mobile SoC platforms across the entire post-silicon productization lifecycle from first-silicon bring-up through high-volume manufacturing ramp.
- Own all aspects of testing, driving advanced test methodologies, parametric characterization, yield economics, and comprehensive silicon product and package reliability qualification while developing cost-effective test solutions using Automatic Test Equipment and System-Level Test at global Fabricators and Outsourced Assembly and Test (OSATs) to validate performance, screen out defective devices, and ensure optimal production test coverage.
- Perform SoC (AI-centric) Product Specifications and DFT Architecture reviews to generate NPI characterization, testing, and manufacturing plans.
- Perform IDS, Vmin, and key KPI characterization and systems correlation.
- Support Test Hardware design (probe card, load board) requirements and ATE/SLT test program reviews.

### 3.77 SOC Quality and Reliability Test Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | SOC Quality and Reliability Test Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Haifa, Israel; Tel Aviv, Israel |
| 경력 요건 | 8 years of experience in ATE Test Program development (Advantest V93000 or Teradyne UltraFLEX) or Post-Silicon Validation for SoCs |
| 고용형태 | Full-time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/126457965812032198-soc-quality-and-reliability-test-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering or Computer Engineering, or equivalent practical experience.
- 8 years of experience in ATE Test Program development (Advantest V93000 or Teradyne UltraFLEX) or Post-Silicon Validation for SoCs.
- Experience in silicon bring-up, V/F/T margin characterization (Vmin, Fmax, Shmoo), scripting/automation (Python, JSL, C++), and silicon debug.
- Experience with test content types and implementations (such as SCAN, MBIST, Functional vectors, IDDQ, or High-Speed I/O) and on-chip thermal sensors (DTS, Thermal Diode [TD], LVTS).

##### Preferred qualifications

- Master's degree in Electrical Engineering or Computer Engineering.
- Experience defining and bringing up Design-for-Burn-In (DFBI), HTOL/Burn-In test programs, and High Voltage Stress (HVS) screening flows.
- Proven experience in Reject Validation (isolating Soft vs. Hard failures across ATE, Burn-In, and SLT) and collaborating with EFA/PFA failure analysis labs.
- Expertise in statistical silicon data analysis (JMP, Exensio, STDF parsing, outlier detection, ΔV(min) / ΔI(DDQ) degradation tracking, PAT/SBL/SYL) and Test Time Reduction (TTR).

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're behind Google's groundbreaking innovations, empowering the development of AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Partner with Architecture and DFT teams to define on-chip DFBI initiatives and implement stress content (SCAN, MBIST, Functional, IDDQ, HSIO/PHY, Analog IP) to expose early silicon weaknesses.
- Develop and execute modular test programs and reliability screens (HVS, Prod-BI, PAT, SBL/SYL) on ATE (Advantest V93000, Teradyne UltraFLEX) and Burn-In/HTOL systems.
- Lead ATE/lab implementation and 1-/2-point calibration of thermal sensors (DTS, TD, LVTS), characterizing Vmin, Fmax, IDDQ, and 2D Shmoo margins across PVT.
- Drive first-silicon bring-up, end-to-end Reject Validation (separating setup artifacts from true Soft/Hard fails), and EFA/PFA root-cause resolution.
- Build automated data pipelines (JMP, Exensio, Python, JSL, SQL) across global HVM lines to analyze post-stress parametric degradation, boost yield, and reduce Test Time (TTR).

### 3.78 Senior ATE Test Engineer, AI and Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior ATE Test Engineer, AI and Infrastructure |
| 팀/조직 | AI and Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in test engineering or product engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/100548364071772870-senior-ate-test-engineer-ai-and-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience in test engineering or product engineering.
- Experience with Automatic Test Equipment (ATE) (e.g., Advantest or Teradyne platforms)

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Mechanical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience with Scan/ATPG test development, especially with Streaming Scan Network (SSN)/Streaming Fabric techniques, or Memory BIST test development and repair scheme implementation, including BISR/BIRA.
- Experience in testing IP such as Phase-locked Loops (PLL), Process Voltage Temperature (PVT) sensors, Thermal Diodes, Process Monitor Ring Oscillator (PMRO), Droop Detector, Aging Sensor, and eFuse.
- Experience with PCIE, DDR and HBM testing.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

In this role, you will own the development and deployment of comprehensive Automatic Test Equipment (ATE) test solutions for the System-on-Chips (SoCs) that power Google's data centers. You will drive the ATE manufacturing test strategy from New Product Introduction (NPI) through High-Volume Manufacturing (HVM), collaborating with wafer fabs and Outsourced Assembly and Test (OSAT) partners to validate performance and ensure high-quality production.

Working with cross-functional design and product teams, you will develop cost-effective test programs, create automation methodologies, and support internal tools for test program generation and release. By analyzing data from production and in-field use, you will provide critical feedback that directly influences the design and test strategies for future silicon generations.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $163000 - $236000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Own IP-level test development for Design for testing (DFT) structural tests, functional tests, or eFuse programming.
- Support Chip-level DFT test development for Automatic Test Pattern Generation (ATPG) Scan, Memory Built-In Self Test (MBIST), logic and memory diagnostics, logic redundancy analysis, or memory repair.
- Develop and execute strategies for SoC Product NPI, bring-up, verification, characterization, and qualification support, including bench test, troubleshooting, test coverage optimization, new product Defective Parts per Million (DPPM) correlation, and product correlation between system and ATE.
- Participate in ATE test program development for High Volume Manufacturing and Characterization, working with ATE Vendors and internal cross-functional teams.
- Provide back-stop support for production, including test program upgrade and release, volume data analytics, test time reduction and yield improvement, and Return Materials/Merchandise Authorization (RMA) analysis.

### 3.79 Senior CPU Silicon Power Lab Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior CPU Silicon Power Lab Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA; Poughkeepsie, NY, USA |
| 경력 요건 | 8 years of experience working in an electrical silicon lab using oscilloscopes |
| 고용형태 | Full-time |
| 게시일 | 2026-12-11 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/115745891100304070-senior-cpu-silicon-power-lab-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience working in an electrical silicon lab using oscilloscopes, JTAG and power analyzers.
- Experience with Python-based automation and scripting (e.g., data analysis), Android and iOS.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering, or Computer Science, with an emphasis on computer architecture.
- Experience with iOS or Android system kernels.
- Experience with device calibration and trimming procedures.
- Experience with printed circuit board (PCB)-level mixed-signal validation or debugging on IPs (e.g., temperature sensors, current sensors, droop detectors, ADC, or Class-D amplifiers).
- Experience with PLLs, ADC, current sensors, or ring oscillators.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $163000 - $236000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Perform test chip validation and silicon power measurements while conducting in-depth performance and power analysis.
- Develop test patterns for power analysis, yield analysis, functionality testing, and speed testing.
- Own and drive Google CPU silicon activities in the Austin laboratory facility, including daily lab management, equipment oversight, and upgrades.
- Develop data science based methods to profile workloads for performance and power analysis and optimization.
- Perform teardown of devices (e.g. IFixit), soldering, scope, wiring, BGA extraction, and reworks.

### 3.80 Senior Hardware Performance Test Engineer, Engineering Labs, Platforms

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Hardware Performance Test Engineer, Engineering Labs, Platforms |
| 팀/조직 | Platforms / Platforms Infrastructure Engineering |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 4 years of experience working in product safety |
| 고용형태 | Full-time |
| 게시일 | 2026-11-13 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/123675243616051910-senior-hardware-performance-test-engineer-engineering-labs-platforms |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 4 years of experience working in product safety, or 3 years of experience with an advanced degree.
- 1 year of experience in technical leadership.
- Experience with test equipment such as oscilloscopes, hi-pot testers, electronic loads, etc.
- Experience with procedures related to obtaining international product safety approvals (CB, CE, NRTL/C, BIS CRS, KC, RCM, BSMI, CCC, etc.).

##### Preferred qualifications

- Experience with Linux or other Unix operating systems (Ubuntu or RHEL) and shell scripts.
- Demonstrated proficiency in more than one discipline related to hardware tests, hardware qualification, and manufacturing (e.g., signal integrity, power circuit testing, optical testing, network testing, scripting, and HW test execution automation using Python).
- Deep overall understanding of computer systems: physical, functional, logical, mechanical, electrical, software, thermal etc.
- Ability to read and understand technical drawings such as schematics, datasheets, and written work instructions.
- Effective written, verbal communication skills with the ability to coordinate and manage the needs of multiple lab users.

##### About the job

As a senior Hardware Test Engineer, you will be leading a team of cross-discipline test engineers to define, implement and execute tests of end-to-end highly complex ML system design involving CPU, DDR memory, storages, specialized ML ASICS and high-speed interconnects. You will also be responsible for liaison between Hardware engineering teams and the lab team to ensure lab resources are accounted for and to ensure we are ‘lab-ready’ for new products entering the Research and Development (R&D) labs or sustaining efforts. In addition you will help to manage lab budget, hiring, performance management, and the well-being of the team as well as ensuring the labs are well organized and providing a safe working environment.

Our Platforms Infrastructure Engineering team designs and builds the   
hardware and software technologies that power all of Google's services. Our computational challenges are complex and unique, enabled by cutting-edge custom hardware designed and made in-house. As a hardware engineer, you will design and build the systems that are the heart of the world's largest and most powerful computing infrastructure. You will see those systems from concept all the way through to high-volume manufacturing. Your work has the potential to shape the machinery that goes into our cutting-edge data centers, affecting millions of Google users.

  
Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $159000 - $230000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead end-to-end system integration testing by defining system configurations and drive the development of test automation to facilitate system performance, design reliability and failure reproduction.
- Design robust network, power and cooling infrastructure for end-to-end system testing.
- Drive development of test software and infrastructure required for managing fleet of test systems at scale to avoid manual configuration and test execution; Develop quality data collection systems and visualization of the data (e.g., measurements).
- Provide integrated Software to synchronize test execution on Device-under-Test (DUT) with external smart measurement instrumentation.
- Core contributer within a team of hardware/software designers, test engineers, on project planning within hardware development labs, ensuring adequate resources are met as required.

### 3.81 Senior Hardware Qualification Engineer, Platforms

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Hardware Qualification Engineer, Platforms |
| 팀/조직 | Platforms / Platforms Infrastructure Engineering |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 4 years of experience working in a Hardware Qualification technical environment |
| 고용형태 | Full-time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/125180688709100230-senior-hardware-qualification-engineer-platforms |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 4 years of experience working in a Hardware Qualification technical environment, or 3 years of experience with an advanced degree.
- Experience with testing requirements and algorithms for data center hardware or systems, and using scripting and automation to execute test algorithms and analyze results.
- Experience with lab equipment (e.g., scopes, analyzers) to collect traces.

##### Preferred qualifications

- Master's or PhD degree in Electrical Engineering, Computer Engineering, Physics, or a related field.
- 1 year of experience in technical leadership.
- Experience with scripting and automation to execute test algorithms, and then analyze results. Familiarity with lab equipment like scopes, BERTs and analyzers.
- Experience determining the appropriate data to collect to facilitate quick, accurate failure analysis from vendors.
- Experience with ML hardware components, memory systems, and interconnect technologies. Understanding of ML systems and how to test the interfaces.
- Understanding of signal integrity, high speed interfaces, and best practices to collect accurate Signal Integrity (SI) data.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

Our Platforms Infrastructure Engineering team designs and builds the   
hardware and software technologies that power all of Google's services. Our computational challenges are complex and unique, enabled by cutting-edge custom hardware designed and made in-house. As a hardware engineer, you will design and build the systems that are the heart of the world's largest and most powerful computing infrastructure. You will see those systems from concept all the way through to high-volume manufacturing. Your work has the potential to shape the machinery that goes into our cutting-edge data centers, affecting millions of Google users.

  
Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $159000 - $230000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Create test plans and coordinate resources across test environments.
- Perform electrical, functional, performance and reliability testing for Google's machine learning trays and solutions, and analyze results to ensure that they meet Google's requirements.
- Report bugs and drive corrective action where needed with external suppliers and internal Supplier Quality Engineers (SQEs), commodity teams and developers.
- Use scopes, protocol analyzers, Bit Error Rate Testers (BERTs) and other lab equipment to collect high precision data.
- Organize results, communicate findings and incorporate learnings to maintain and improve the qualification process.

### 3.82 Senior Manufacturing Test Development Lead, AI/ML Systems, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Manufacturing Test Development Lead, AI/ML Systems, Google Cloud |
| 팀/조직 | Google Cloud |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 8 years of experience in architecting the manufacturing test solutions or test engineering for consumer products or CPU/GPU/ML-accelerator based products |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/124498742391775942-senior-manufacturing-test-development-lead-ai-ml-systems-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Science, or equivalent practical experience.
- 8 years of experience in architecting the manufacturing test solutions or test engineering for consumer products or CPU/GPU/ML-accelerator based products.
- Experience in leading test development.

##### Preferred qualifications

- 10 years of experience in test engineering with expertise architecting manufacturing test solutions for CPU/GPU/ML-accelerator based products.
- Experience creating manufacturing test strategies spanning component/structural testing through functional and system-level tests.
- Experience leading test development teams and collaborating with contract manufacturers in high-volume production environments.
- Experience in Design for Testability, system calibration, Gauge R&R, and test correlation methodologies across hardware revisions.
- Ability to architect, develop, and conduct code reviews for Python-based manufacturing test scripts, diagnostic automation, and data analytics tools to prevent test escapes and line stops.
- Ability to travel 15% of the time, as needed.

##### About the job

In the Manufacturing Test Solutions team, we are proud to be our engineers' engineers. We grow on the challenge of solving complex test problems, ensuring that cutting-edge designs transition successfully into high-volume manufacturing, and making advanced technology work flawlessly at massive scale. Your contributions will directly impact the quality and reliability of the hardware powering Google's services.  
  
The ML Manufacturing Test Solutions team is responsible for the deployment of Machine Learning capacity in Google’s Fleet. We are leading cross-functional program planning and execution to deliver next generation Machine Learning systems from Concept to End of Life (EOL), with operational excellence and speed. As part of this team, your test solutions are fundamental to enabling the rapid and reliable scaling of Google's AI infrastructure.

##### Responsibilities

- Lead manufacturing test development teams through planning, development, and deployment of end-to-end test solutions to support volume manufacturing.
- Coordinate and execute board- and system-level test development activities, managing dependencies across internal engineering teams and external partners.
- Manage capacity, budget, schedule, and risks for manufacturing test development projects, ensuring tight alignment with NPI program milestones and schedules. Drive communication with key stakeholders regarding test development status via reviews and dashboards.
- Collaborate closely with Design Engineering teams on Design for Test (DFT) and manufacturability.
- Develop and maintain essential technical documentation, including product test strategies, test plans, procedures, and test process reports.

### 3.83 Senior Post-Silicon Validation Engineer, Networking

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Post-Silicon Validation Engineer, Networking |
| 팀/조직 | Networking |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 8 years of experience with functional tests for silicon validation (e |
| 고용형태 | Full-time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/98822371334333126-senior-post-silicon-validation-engineer-networking |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 8 years of experience with functional tests for silicon validation (e.g., writing in C, C++ or Python or related).
- 8 years of experience in silicon bring-up, functional validation, characterizing, and qualifying silicon.
- 8 years of experience in pre-silicon or post-silicon validation.

##### Preferred qualifications

- Ability to learn new systems quickly and work on their own in a changing environment.
- Excellent communication and collaboration skills.
- Excellent problem-solving skills.
- Passion for technical issues with and a strong sense of ownership.
- Interest in hardware and a passion for transitioning into silicon validation.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

  
In this role, you will play a pivotal role in the validation of Google's custom silicon solutions that power our cloud infrastructure bringing it to the highest quality level. You will be essential in identifying and resolving issues before they impact our customers, ensuring a seamless and high-performance cloud experience.  
The ML, Systems, & Cloud AI (MSCA) organization at Google designs, implements, and manages the hardware, software, machine learning, and systems infrastructure for all Google services (Search, YouTube, etc.) and Google Cloud. Our end users are Googlers, Cloud customers and the billions of people who use Google services around the world.   
  
We prioritize security, efficiency, and reliability across everything we do - from developing our latest TPUs to running a global network, while driving towards shaping the future of hyperscale computing. Our global impact spans software and hardware, including Google Cloud’s Vertex AI, the leading AI platform for bringing Gemini models to enterprise customers.

##### Responsibilities

- Conduct in-depth analysis into the architecture and microarchitecture of complex hardware units and features, such as packet processing pipelines and advanced networking capabilities.
- Develop comprehensive post-silicon validation test plans based on a thorough understanding of the design and specifications.
- Write, execute, and debug validation tests using Python or C/C++, running on Pre-Silicon (Pre-Si) emulation platforms and primarily on the silicon.
- Lead the bring-up, troubleshooting, and debug efforts on silicon, identifying root causes of hardware and software issues.
- Contribute to the development of test infrastructure and methodologies to improve validation efficiency and coverage.

### 3.84 Senior SOC Hardware Engineer, Quality and Reliability, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior SOC Hardware Engineer, Quality and Reliability, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Haifa, Israel; Tel Aviv, Israel |
| 경력 요건 | 4 years of experience in hardware engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-11-16 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/91106261797348038-senior-soc-hardware-engineer-quality-and-reliability-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Materials Science, Physics, or a related field, or equivalent practical experience.
- 4 years of experience in hardware engineering, with a focus on authoring technical specifications, reviewing electrical layouts, and driving verification of semiconductor test or validation platforms.
- Experience working within specialized semiconductor reliability or test laboratories, including configuring component burn-in ovens, high-power stress load boards, ESD simulators, and Latch-Up (LU) test setups.

##### Preferred qualifications

- Experience managing the design execution cycle of complex multi-layer test vehicles through third-party design houses or layout vendors from concept sign-off to laboratory delivery.
- Experience defining and verifying electrical correlation baselines between environmental stress setups and High-Volume Manufacturing (HVM) ATE environments.
- Experience driving deliverables and managing quality standards with external layout vendors, board design houses, or hardware component suppliers across multiple global geographies.
- Ability to analyze the "quality of stress" factors, including Power Distribution Networks (PDN), signal integrity degradation across extended thermal loops, and transient load behavior during reliability cycles.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

As a SOC Hardware Quality and Reliability Engineer, you will ensure the long-term reliability and robustness of our semiconductor products by owning the physical qualification hardware enablement space. Your core duties will focus on driving IC-level qualification hardware enablement, establishing robust component-level stress testing methodologies, and governing qualification hardware quality to guarantee our semiconductor platforms meet the highest industry bars. You will partner across cross-functional organizations and global engineering sites to define physical stress requirements, evaluate IC hardware testing limits during early design stages, and oversee qualification hardware integrity from NPI through high-volume production. Your stamp on quality, reliability, and performance has the potential to shape the technology that goes into our cutting-edge data centers, affecting millions of Google users worldwide.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Own technical specifications, architectural definitions, and physical power-on of custom qualification vehicles (HTOL load boards, ESD fixtures, Latch-Up rigs). Drive external layout vendors to achieve seamless electrical correlation with ATE environments.
- Govern execution quality of applied stresses. Define electrical, thermal, and telemetry parameters on test vehicles to ensure uniform, valid stress profiles without unintended overstress or setup artifacts.
- Lead the end-to-end engineering delivery life-cycle for qualification hardware. Map and drive critical cross-functional dependencies across internal validation and product engineering teams to ensure on-time readiness.
- Serve as primary technical interface for external PCB layout houses, fabrication shops, and component suppliers. Manage design reviews, track lead times, and enforce delivery schedules.
- Lead laboratory troubleshooting for qualification hardware anomalies. Isolate setup/socket faults from true silicon failures and drive supplier corrective actions (CAPA) when board excursions occur.

### 3.85 Senior SerDes Characterization Engineer, Platforms

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior SerDes Characterization Engineer, Platforms |
| 팀/조직 | Platforms / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 4 years of experience in high-speed electrical characterization |
| 고용형태 | Full-time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/78939112295277254-senior-serdes-characterization-engineer-platforms |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 4 years of experience in high-speed electrical characterization, SerDes validation, or physical layer testing.
- Experience with high-speed TX characterization and advanced test instrumentation (e.g., DCA, real-time scopes, spectrum analyzers).

##### Preferred qualifications

- Master's or PhD degree in Electrical Engineering, Computer Engineering, Physics, or a related field.
- Experience with SerDes TX compliance testing and high-speed signal integrity principles.
- Understanding of SerDes IO circuits, high-speed channel S-parameters, fixture de-embedding techniques, and transmission line theory.
- Proficiency in Python, MATLAB, or C++ for automated instrument control (VISA, SCPI) and data extraction.
- Strong collaboration skills with the ability to work independently in a fast-moving lab environment.

##### About the job

Our platforms team designs and builds the hardware, software, and networking technologies that power all of Google's services. In this role, you will design and build the systems that are the heart of the computing infrastructure. You will develop from the lowest levels of circuit design to system design and see those systems all the way through to manufacturing. Your work has the potential to shape the machinery that goes into our data centers affecting Google users. As a member of the team, you will manage projects in multiple areas. You will also monitor the performance of vendors working on projects and evaluate new technologies.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $159000 - $230000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Own transmitter (TX) and receiver characterization and compliance testing for Serializer/Deserializer (SerDes) interfaces across next generation compute and networking platforms.
- Execute detailed TX physical layer metrics analysis, including Signal-to-Noise-and-Distortion Ratio, jitter decomposition, eye linearity, transition time, and pulse response measurements. Ensure test compliance against applicable IEEE 802.3, OIF-CEI, and proprietary high speed interconnect specifications.
- Define and deploy automated test suites utilizing high performance real time and equivalent time (sampling/DCA) oscilloscopes, phase noise analyzers, and spectrum analyzers.
- Partner with Physical Layer (PHY) design and signal integrity engineers to evaluate TX FIR filter presets, correlate silicon behavior against pre-silicon models, and optimize transmitter drive settings.
- Develop robust data processing pipelines and visualization dashboards to report silicon health and parametric distributions.

### 3.86 Senior Silicon Product Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Silicon Product Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience with silicon product engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/73001191159538374-senior-silicon-product-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience with silicon product engineering.
- Experience driving NPI-to-HVM silicon bring-up, PVT characterization, system-to-tester correlation, Vmin, Fmax, and Power binning, and yield and excursion debug across foundry and OSAT environments.
- Experience in statistical data analysis and scripting (e.g., Python, SQL, JMP) and working with semiconductor manufacturing datasets (STDF, WAT, or PCM) and yield platforms (e.g., Exensio, YieldHub)

##### Preferred qualifications

- Master’s degree or PhD in Electrical Engineering, Computer Engineering, Microelectronics, or Solid-State Physics.
- Experience launching AI/ML accelerators, GPUs, or data center processors in sub-5nm CMOS nodes under a Customer-Owned Tooling operational model.
- Experience with 2.5D/3D multi-die heterogeneous packaging, silicon interposer, CoWoS, HBM stacks, UCIe, and multi-die package yield modeling.
- Experience implementing SBL/SYL, Part Average Testing, nearest neighbor residual, and wafer-signature analytics for silent data corruption mitigation.
- Experience partnering on JEDEC reliability qualification and guiding physical failure analysis techniques for root cause analysis.
- Ability to communicate and solve problems across global semiconductor Manufacturing and Engineering teams.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

As a Senior Silicon Product Engineer (PE) on the TPU SiEng team, you will execute end-to-end post-silicon product engineering for Google’s custom LLM-serving and inference TPU accelerators, driving devices from NPI bring-up to High-Volume Manufacturing (HVM). Working directly with Tier-1 foundry and OSAT partners under a Customer-Owned Tooling (COT) operational model, you will own PVT characterization, system-to-tester correlation, binning and guardband definition, yield analytics, and failure analysis to deliver high-yielding, ultra-reliable silicon at data center scale.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Execute NPI post-silicon bring-up under a Customer-Owned Tooling (COT) model, coordinating Fab and OSAT partners to track Product Lifecycle (PLC) milestones, manage material planning, deliver engineering samples, resolve technical roadblocks, and report clear updates.
- Drive yield enhancement and test cost optimization across Wafer Sort (CP), Final Test (FT), and Burn-In by analyzing wafer maps, parametric shifts (WAT/PCM), STDF trends with Foundries and OSATs to resolve yield excursions.
- Build automated yield analytics workflows for production traceability and real-time monitoring; implement SBL/SYL, outlier screening (PAT/DPAT), and lot disposition criteria to meet data center DPPM and Silent Data Corruption (SDC) targets.
- Plan and execute PVT characterization, synthesize large datasets to isolate silicon versus test anomalies, and drive system-to-tester correlation to align datasheet guardbands and implement Vmin, Fmax, and Power binning across skew and production silicon.

### 3.87 Senior Silicon Test Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Silicon Test Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience with semiconductor ATE test engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/85584826861527750-senior-silicon-test-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience with semiconductor ATE test engineering, test program development, or post-silicon test bring-up for digital/mixed-signal ASICs or SoCs.
- Experience developing, bringing up, and releasing Wafer Sort (CP) and Final Test (FT) programs and custom ATE hardware (probe cards and load boards) on platforms such as Advantest V93000 or Teradyne UltraFLEX from NPI through High-Volume Manufacturing (HVM).
- Experience in programming and scripting languages (e.g., C++, Java, Python) for ATE test methods, pattern conversion/automation, and data parsing.

##### Preferred qualifications

- Master’s degree or PhD in Electrical Engineering, Computer Engineering, or Computer Science.
- Experience with Advantest V93000 test development, pre-silicon virtual test simulation, and automated test release pipelines.
- Experience delivering ATE test solutions from NPI to HVM under a Customer-Owned Tooling model for AI/ML accelerators.
- Experience debugging DFT and IP content as well as 2.5D/3D heterogeneous package testing.
- Experience addressing high-current ATE power delivery, design verification, and thermal control solutions on custom load boards.
- Experience executing Test Time Reduction, multi-site parallelism, yield recovery, and Gauge R&R correlation across production floors.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

As a Senior Silicon Test Engineer (TE) on the TPU SiEng team, you will design, develop, verify, and deploy end-to-end ATE manufacturing test solutions for Google’s custom LLM-serving and inference TPU accelerators. Working directly within a Customer-Owned Tooling (COT) operational model on the Advantest V93000 platform, you will build production-grade Wafer Sort (CP) and Final Test (FT) programs, drive custom test hardware design and SI/PI verification, automate CI/CD release workflows, and optimize test throughput and quality across global Fab and OSAT production floors.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Develop, debug, and deliver ATE test programs for Wafer Sort (CP) and Final Test (FT) under COT, supporting first-silicon bring-up and deployment across Fab and OSAT sites.
- Partner with DFT, Design, and Architecture teams to debug structural and mixed-signal content, including Scan/ATPG, MBIST with redundancy/repair, LBIST, HBM/UCIe/SerDes BIST, PLLs, PVT/PMRO monitors, and eFuse flows.
- Design, review, and verify custom load boards and vertical probe cards for Advantest V93000 ATE, owning specs, schematic/layout and SI/PI reviews, vendor coordination, bring-up, and correlation.
- Perform pre-silicon verification of ATE test content and programs with Design, DFT, and IP vendors on pattern generation, conversion, timing/level setup, and validation before silicon arrival.
- Build modular, scalable ATE test architectures and CI/CD pipelines for verification, release governance, and revision control.

### 3.88 Senior Silicon Validation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Silicon Validation Engineer |
| 팀/조직 | AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience with hardware engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-11-09 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/102118038253249222-senior-silicon-validation-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience with hardware engineering, ASIC digital design, design validation, test planning, and test design.

##### Preferred qualifications

- Master's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related technical field.
- Experience with silicon validation, New Product Introduction (NPI), and the bring-up, characterization, and qualification of custom silicon.
- Experience collaborating with cross-functional systems, hardware, manufacturing, and vendor teams to drive the bring-up, qualification, and deployment of custom silicon.
- Experience with platform accelerators, high-speed ASIC interfaces, compute, memory systems (e.g. HBM), Design for Testing, and power system features for high-power SoCs.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

CI2 Platform Enablement is charged with helping bring our custom ASIC's from concept through to production.

In pre-silicon, we support integration and test on our hardware emulation platforms, and in post-silicon we help develop tests, operate bringup and validation efforts, and ensure our custom ASIC systems are qualified and sustainable.

We own and deliver the Silicon Validation effort of our overall silicon product development lifecycle. Efforts may center on power features, interfaces, HBM memory, compute functionality, and/or various aspects of system performance.

You will develop and execute test plans, characterize and enable silicon, and investigate and resolve chip and system issues.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $163000 - $236000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Own the bringup and New Product Introduction (NPI) phases to enable custom silicon products, validating ASIC subsystems such as boot, PCIe, memory (e.g., HBM, SRAM), compute cores, and power.
- Design, develop, operate, and maintain detailed validation tests and test plans in coordination with cross-functional architecture, design, and software teams.
- Perform system characterization, qualification, and debugging to root-cause failures across both pre-silicon prototyping platforms and post-silicon production.
- Provide feedback to improve critical features like power management quality, performance, and reliability through successive generations of designs.
- Partner with customers, systems, manufacturing, diagnostics, and vendor teams to resolve issues and eliminate failures by "shifting left" in the production and deployment lifecycle.

### 3.89 Senior Silicon Validation Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Silicon Validation Engineer, Google Cloud |
| 팀/조직 | Google Cloud / Technical Infrastructure |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience with experience with functional tests for silicon validation (e |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/120535930686579398-senior-silicon-validation-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience with experience with functional tests for silicon validation (e.g., C, C++ or Python) or developing embedded software.
- Experience in silicon bring-up, functional validation, characterizing, and qualifying silicon.
- Experience with board schematics, layout, and debug methodologies using lab equipment.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience in Scripting such as Python for automation development.
- Experience in hardware emulation, including hardware/software integration (i.e., pre-silicon use of emulation and software-based test and diagnostics development).
- Experience with power characterization, Peripheral Component Interconnect Express (PCIe), and Double Data Rate (DDR).
- Knowledge of SoC architecture, including boot flows.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

Behind everything our users see online is the architecture built by the Technical Infrastructure team to keep it running. From developing and maintaining our data centers to building the next generation of Google platforms, we make Google's product portfolio possible. We're proud to be our engineers' engineers and love voiding warranties by taking things apart so we can rebuild them. We keep our networks up and running, ensuring our users have the best and fastest experience possible.

##### Responsibilities

- Develop and execute tests in post-silicon validation and on hardware emulators and assist in bring-up processes from prototyping through post-silicon validation.
- Drive debugging and investigation efforts to root-cause complex, cross-functional issues, including pre-silicon prototyping platforms as well as post-silicon bring-up and production.
- Ensure validation provides necessary functional coverage for confident design.
- Help operate and maintain our hardware emulation platform for pre-silicon integration and validation.

### 3.90 Senior Staff Software Engineer, AI/ML Diagnostic Systems and Hardware Coverage

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Staff Software Engineer, AI/ML Diagnostic Systems and Hardware Coverage |
| 팀/조직 | AI/ML Diagnostic Systems and Hardware Coverage / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/129777644819358406-senior-staff-software-engineer-ai-ml-diagnostic-systems-and-hardware-coverage |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 7 years of experience leading technical project strategy, ML design, and end-to-end Machine Learning (e.g., model deployment, model evaluation, data processing, debugging).
- 5 years of experience with design and architecture; and testing/launching software products.
- 5 years of experience with one or more of the following: Speech/audio (e.g., technology duplicating and responding to the human voice), reinforcement learning (e.g., sequential decision making), ML infrastructure, or specialization in another ML field.
- Experience in designing, implementing and troubleshooting hardware diagnostics.

##### Preferred qualifications

- Master’s degree in Computer Science, Electrical/Computer Engineering, Artificial Intelligence, or equivalent practical experience.
- 10 years of professional software engineering and machine learning experience, including technical leadership on infrastructure systems.
- 8 years of experience with data structures/algorithms.
- Experience building production machine learning systems, agentic architectures, LLM pipelines, or deep learning models applied to system telemetry.
- Advanced experience in C++ or Rust, along with experience using machine learning frameworks and data processing tools.
- Knowledge of computer architecture, modern ASIC/SoC functional blocks, high-speed interfaces, and hardware failure mechanisms.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

The Platforms Infrastructure Engineering Core Systems and Capacity Assurance team is responsible for delivering the tools and systems that manage the state of a machine throughout it's service lifetime while part of the Google Fleet. We are also responsible for the diagnostic tests, and repair strategies to ensure that a machine is healthy and ready to serve. This includes software installation, hardware health testing, and machine management. We are responsible for the validation of machine health at the time of manufacture and also when it is deployed in the data center.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $262000 - $364000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Serve as the technical authority driving the convergence of Artificial Intelligence, silicon/hardware design analysis, and systems engineering.
- Architect and build generative AI tools, foundation model skills, and agentic workflows by leveraging complex ASIC architectural specifications, system schematics, software contracts, and historical test execution telemetry.
- Transform how hardware diagnostic software is created, optimized, and deployed across Google’s next-generation compute, accelerator (TPU/GPU), network, and storage infrastructure.
- Empower Diagnostic Software Engineers to achieve comprehensive test coverage across all hardware components, interfaces, and functional blocks.
- Optimize test execution time and pinpoint optimal repair actions using advanced artificial intelligence systems.

### 3.91 Senior Storage Qualification Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Storage Qualification Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 4 years of experience working in storage and server system technical environments |
| 고용형태 | Full-time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/87927152774652614-senior-storage-qualification-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 4 years of experience working in storage and server system technical environments, or 3 years of experience with an advanced degree.

##### Preferred qualifications

- Master's or PhD in Electrical Engineering, Computer Engineering, or a related technical discipline.
- Experience managing storage/server NPI projects and driving hardware qualification alongside JDM/original device manufacturer (ODM) partners.
- Proficiency in Linux, Python, and shell scripting, paired with data analysis skills to characterize failure modes at scale.
- Understanding of storage/server architecture across electrical, mechanical, and functional domains throughout the product development lifecycle.
- Ability to reproduce failures, conduct root-cause analysis, and close complex technical issues.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Lead storage projects by defining comprehensive test plans and coordinating execution across multiple validation environments.
- Execute electrical, functional, reliability, and performance testing to verify hardware satisfies rigorous quality and engineering standards.
- Triage bugs, identify anomalies, and collaborate with cross-functional teams and external suppliers to drive swift root-cause resolution.
- Refine test methodology, efficiency, and qualification workflows across product generations.
- Develop, maintain, and optimize test framework scripts to advance automated hardware validation.

### 3.92 Senior TPU Validation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior TPU Validation Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 8 years of experience in SoC validation |
| 고용형태 | Full-time |
| 게시일 | 2026-11-12 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/112992800957440710-senior-tpu-validation-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related technical field, or equivalent practical experience.
- 8 years of experience in SoC validation.
- Experience with ML accelerator architecture.
- Experience with Mobile SoC architecture including ARM processor, coherent fabric, and system memory management unit (SMMU).
- Experience with test and verification framework development in C/C++.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Prior experience with ML accelerator verification.
- Experience with board level debug.
- Experience performing validation on emulation platforms.
- Experience with complex system debug.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $163000 - $236000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Collaborate with the team responsible for Silicon validation of TPU (Tensor Processing Unit - Google’s custom ML accelerator) design in mobile System on Chip (SoC).
- Develop comprehensive verification framework.
- Develop test plan, perform pre-silicon validation (Emulation) and post-silicon validation.
- Conduct power, performance measurement and correlation with pre-silicon goal.
- Collaborate with Software (SW), Architecture (Arch), Design, and Design Verification (DV) teams at different stage of the product development.

### 3.93 Senior Test Engineer, CMOS Backplane, Raxium

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Test Engineer, CMOS Backplane, Raxium |
| 팀/조직 | Raxium |
| 근무지 | Fremont, CA, USA |
| 경력 요건 | 4 years of experience with Silicon |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/111347764058563270-senior-test-engineer-cmos-backplane-raxium |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Computer Science, Physics, or a specialized field (e.g., Optics, Sensors, Audio/DSP, etc.), or equivalent practical experience.
- 4 years of experience with Silicon, CMOS, and IC test development.
- 3 years of experience with Silicon test hardware, software debugging, and data analysis in a Research and Development (R&D) or manufacturing environment.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering, Physics, or a related field (e.g., Optics, Sensors, Audio/DSP).
- Experience with testing software development, Python, and SQL databases, and familiarity with Linux and Ubuntu.
- Familiarity with test instruments such as power supply, current meter, voltage meter, digital meter, spectrometer, and other electrical lab equipment.
- Familiarity with firmware concepts, low-level register programming (bare metal programming in C/C++ for microcontrollers), I2C and SPI, and SRAM memory test patterns.
- Knowledge of electrical engineering fundamentals (CMOS and register-level understanding), power management, display architecture, and video standards (e.g., HDMI or MIPI).

##### About the job

Google's custom-designed machines make up one of the largest and most powerful computing infrastructures in the world. The Hardware Testing Engineering team ensures that this cutting-edge equipment is reliable. In the R&D lab, you design test equipment for prototypes of our machinery and develop the protocols used to scale these tests for the entire global team. Working closely with design engineers, you give input on designs to improve our hardware until you're sure it meets Google's standards of quality and reliability.

Google's Raxium display group has established a revolutionary semiconductor materials display technology that enables new functionality in display products, bringing to users a closer and more natural linkage between the digital and physical realms in applications such as augmented reality (AR) and light-field display. With start-up roots and a state-of-the-art compound semiconductor fab in Silicon Valley, Raxium is seeking to build upon its engineering team with an aim to disrupt next-generation display markets.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $159000 - $230000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Develop, validate, optimize standards and engineering CMOS Backplane test solutions for microLED display panels, including CMOS control software solutions. Ensure software test platform and architecture meet the needs of fast moving production and R&D environments.
- Interface with wafer-level probe cards, test equipment, and instrumentation to facilitate Complementary Metal-Oxide-Semiconductor (CMOS)/Silicon testing and characterization.
- Identify, diagnose, resolve electrical issues during wafer-level testing using digital oscilloscopes and other testing equipment.
- Collaborate with CMOS and panel test engineering teams to define and implement high-speed, automated testing solutions for IC/Silicon/CMOS and microLED displays, and debug process plans for manufacturing. Optimize these solutions to ensure test coverage and minimize the test cost.
- Work with the Test Engineering team to enhance and develop test frameworks based on requirements from the Reliability Team.

### 3.94 Senior Test Engineer, Project Suncatcher, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Test Engineer, Project Suncatcher, Google Cloud |
| 팀/조직 | Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 5 years of experience creating manufacturing test strategies that cover functional board level through to system tests |
| 고용형태 | Full-time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/144065798422307526-senior-test-engineer-project-suncatcher-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 5 years of experience creating manufacturing test strategies that cover functional board level through to system tests.
- 5 years of experience with Python and Linux.

##### Preferred qualifications

- Master's degree or PhD in Computer Science, Electrical Engineering, or a related field.
- Experience developing manufacturing test software and manufacturing test hardware involving custom electronics, fixturing and instrumentation.
- Experience in technical leadership, project management, and executive communication.
- Ability to generate product-specific test plans and execute functional tests.

##### About the job

As a Manufacturing Test Lead on the Project Suncatcher team, Google’s initiative to harness abundant solar energy and overcome terrestrial power and thermal scaling limits via space-based, solar-powered data centers, you will drive the technical strategy and execution for our Manufacturing Test Development programs, delivering Tensor Processing Unit (TPU) hardware into low Earth orbit (LEO) satellite constellations.

You will be responsible for defining the overarching test strategy, determining both what to test and how to test it for each product. This key role involves architecting and designing tester hardware and software, creating comprehensive documentation including end-to-end test strategies and detailed test plans. Leveraging your deep understanding of Contract Manufacturer (CM) and Joint Development Manufacturer (JDM) environments, you will guide cross-functional test development teams to deliver robust, timely, and highly controlled test solutions to our partner factories, ensuring our advanced machine learning hardware is always flight ready.

As the first line of defense for Google Cloud hardware build quality, the Manufacturing Test Solutions (MTS) team architects, develops, and delivers comprehensive manufacturing test software and hardware systems which are deployed across our global partner ecosystem. From PCBA (L6) to fully integrated compute racks (L11), we ensure production of Google Cloud’s next-generation machine learning, TPU, and GPU hardware scales seamlessly, from NPI development to massive production volume.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $150000 - $217000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Establish comprehensive manufacturing test strategies and detailed test plans, optimizing the balance between test coverage, capacity, and technical risk.
- Architect, develop, and review automated functional test scripts utilizing Agentic AI to support end-to-end volume manufacturing deployment.
- Oversee board and system-level test development while managing dependencies with internal teams, external partners, and collaborating on Design for Test (DFT) initiatives.
- Direct the planning, budget, capacity, and scheduling for manufacturing test development projects to ensure alignment with NPI program milestones.
- Identify technical risks, establish mitigation plans, and maintain clear stakeholder communication through dashboards, reports, and structured reviews.

### 3.95 SerDes Characterization Engineer, Platforms

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | SerDes Characterization Engineer, Platforms |
| 팀/조직 | Platforms / Platforms Infrastructure Engineering |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 2 years of experience in a hardware laboratory environment working with test instrumentation (oscilloscopes |
| 고용형태 | Full-time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/75140986816078534-serdes-characterization-engineer-platforms |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 2 years of experience in a hardware laboratory environment working with test instrumentation (oscilloscopes, bit error rate tests (BERTs), or power supplies).
- Experience with scripting languages (e.g., Python) for test automation or data processing.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering, Physics, or a related field.
- Experience with automated test execution and lab instrument communication protocols (SCPI, GPIB, Ethernet/USB).
- Familiarity with SerDes concepts (modulation scheme, eye diagrams, jitter, BER) and basic signal integrity fundamentals.
- Excellent collaborative mindset and willingness to learn advanced characterization methodologies.
- Strong laboratory discipline with meticulous attention to detail in measurement accuracy and test documentation.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

In this role, within the Platforms Infrastructure Engineering team, you will be at the center of Google's hardware validation efforts. You will spend your time in the laboratory executing electrical characterization and validation test plans for high-speed Serializer/Deserializer (SerDes) interfaces. Our team heavily relies on operating complex test benches and running automated test frameworks to perform extensive parametric sweeps across voltage, temperature, and process corners (PVT).

In this collaborative environment, you will play a crucial role in triaging measurement anomalies, maintaining laboratory test setups, and presenting structured measurement results to the broader engineering team.

Our Platforms Infrastructure Engineering team designs and builds the   
hardware and software technologies that power all of Google's services. Our computational challenges are complex and unique, enabled by cutting-edge custom hardware designed and made in-house. As a hardware engineer, you will design and build the systems that are the heart of the world's largest and most powerful computing infrastructure. You will see those systems from concept all the way through to high-volume manufacturing. Your work has the potential to shape the machinery that goes into our cutting-edge data centers, affecting millions of Google users.

  
Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $132000 - $189000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Execute electrical characterization and validation test plans for high-speed SerDes interfaces in the laboratory.
- Operate lab test benches consisting of high bandwidth oscilloscopes, BERTs, temperature chambers, logic analyzers, and precision power supplies.
- Run automated test frameworks to perform extensive parametric sweeps across voltage, temperature, and process corners (PVT).
- Triage measurement failures and anomalies, perform basic root cause analysis, and assist executive engineers with in-depth debugging.
- Maintain laboratory test setups, calibrate test equipment, verify RF cable/fixture integrity, and track hardware assets. Summarize, document, and present structured measurement results and trend charts to the broader engineering team.

### 3.96 Silicon Product Engineering Manager, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Product Engineering Manager, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 10 years of experience in silicon product engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/85820010680722118-silicon-product-engineering-manager-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience in silicon product engineering, yield engineering, or post-silicon characterization for ASICs or SoCs.
- 3 years of experience in people management, developing employees.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience managing end-to-end NPI-to-HVM silicon bring-up, PVT characterization, yield ramp, and quality/reliability execution across foundry and OSAT ecosystems.
- Knowledge of 2.5D/3D multi-die heterogeneous integration (e.g., silicon interposer/CoWoS, HBM stacks, UCIe/die-to-die interconnects), KGD economics, and compound package yield modeling.
- Track record of managing silicon manufacturing execution in sub-5nm CMOS nodes under a direct Customer-Owned Tooling (COT) model with Tier-1 wafer foundries and OSATs.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

The mission of the Silicon Engineering (SiEng) team is to power Google’s global data center infrastructure by delivering robust, end-to-end silicon manufacturing solutions. We specialize in custom TPU accelerators optimized for demanding LLM-serving and inference workloads.  

Partnering closely with Tier-1 foundry and OSAT vendors through a customer-owned tooling (COT) operational model, we drive operational excellence, quality, and uncompromised reliability across all production phases, seamlessly scaling from New Product Introduction (NPI) to High-Volume Manufacturing (HVM). Our cross-functional scope spans comprehensive wafer, package, and system testing, alongside advanced data and yield analytics and quality and reliability engineering to maintain industry-leading standards.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Recruit, mentor, and lead a high-performing Silicon Product Engineering team; establish clear Objectives and Key Results (OKRs), drive performance management, and allocate engineering resources across concurrent TPU generations.
- Own end-to-end Product Engineering program execution under a COT operational model, driving NPI bring-up schedules, corner-lot characterization, qual sign-off gates, and seamless transitions into HVM.
- Direct PVT characterization, guardbanding, and binning strategies across foundry skew lots; collaborate with Test Engineering (TE) to set statistical test limits and Cpk targets to optimize performance-per-watt and TCO for Google's fleet.
- Architect test, diagnosis, and yield analytics infrastructure to enable end-to-end production traceability, real-time yield monitoring, and advanced outlier screening/adaptive testing; govern OSAT checkpoints to meet stringent data center DPPM and SDC goals.

### 3.97 Silicon Test and DFT Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Test and DFT Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Haifa, Israel; Tel Aviv, Israel |
| 경력 요건 | 10 years of experience in test engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-11-10 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/128113688589542086-silicon-test-and-dft-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience in test engineering.
- Experience in pre-silicon validation, test content generation, automatic test equipment (ATE) program development, and post-silicon enabling from new product introduction (NPI) through high-volume manufacturing.
- Experience with ASIC test methodologies (e.g., MBIST, ATPG, DFT, SerDes, and sensors).
- Experience with Python, Java, C# or C/C++ and Advantest or Teradyne ATE platforms.

##### Preferred qualifications

- Master’s degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field.
- 10 years of experience in test engineering, including product engineering.
- Experience with CPU/GPU SoC architecture, design, validation and debug.
- Experience in advanced testing methodologies and data analysis, including system to tester correlation, yield and test time analysis and improvement, etc.
- Expertise in developing automations for pre-silicon verification and post-silicon test-generation/test-program domains.
- Ability to be inquisitive and motivated to venture into, and improve, all aspects of post-silicon testing from definition to realization.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Collaborate with Architecture, Design and Verification teams to develop new product bring-up, validation, characterization, and qualification strategies and manufacturing test solutions for new High Performance Computing (HPC) products in advanced process technologies.
- Verify test solutions on pre-silicon models (simulation or emulation) and develop Automated Test Equipment (ATE) test modules and binning flows.
- Develop and validate test programs on ATE platforms for new product integration (NPI) in preparation for high-volume manufacturing (HVM), working with ATE vendors and internal cross-functional teams.
- Manage product sustainment support, including analyzing volume data, improving test time and yield, assessing test escapees and return merchandise authorizations (RMAs), localizing failures, implementing containment measures, and partnering with design, manufacturing, and quality and reliability teams to identify root causes and implement corrective actions.
- Build tools, flows and methodologies to improve and automate the testing life-cycle.

### 3.98 Silicon Test and DFT Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Test and DFT Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Haifa, Israel; Tel Aviv, Israel |
| 경력 요건 | 10 years of experience in test engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-06-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/101437199769051846-silicon-test-and-dft-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience in test engineering.
- Experience in pre-silicon validation, test content generation, automatic test equipment (ATE) program development, and post-silicon enabling from new product introduction (NPI) through high-volume manufacturing.
- Experience with ASIC test methodologies (MBIST, ATPG, DFT, SerDes, and sensors).
- Experience with Python, Java, C# or C/C++ and Advantest or Teradyne ATE platforms.

##### Preferred qualifications

- Master’s in Electrical Engineering, Computer Engineering, Computer Science, or a related field.
- 10 years of experience in test engineering, including product engineering.
- Experience with CPU/GPU SoC architecture, design, validation and debug.
- Experience in advanced testing methodologies and data analysis, including system to tester correlation, yield and test time analysis and improvement, etc.
- Demonstrated expertise in developing automations for pre-silicon verification and post-silicon test-generation/test-program domains.
- Inquisitive and motivated to venture into, and improve, all aspects of post-silicon testing from definition to realization.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.  
  
We're behind Google's groundbreaking innovations, empowering the development of AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Collaborate with Architecture, Design and Verification teams to develop new product bring-up, validation, characterization, and qualification strategies and manufacturing test solutions for new High Performance Computing (HPC) products in advanced process technologies.
- Verify test solutions on pre-silicon models (simulation or emulation) and develop Automated Test Equipment (ATE) test modules and binning flows.
- Develop and validate test programs on Automated Test Equipment (ATE) platforms for new product integration (NPI) in preparation for high-volume manufacturing (HVM), working with ATE vendors and internal cross-functional teams.
- Manage product sustainment support, including analyzing volume data, improving test time and yield, assessing test escapees and return merchandise authorizations (RMAs), localizing failures, implementing containment measures, and partnering with design, manufacturing, and quality and reliability teams to identify root causes and implement corrective actions.
- Build tools, flows and methodologies to continuously improve and automate the testing life-cycle.

### 3.99 Silicon Validation Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Validation Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 3 years of experience with silicon design or with semiconductors (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/111801896720573126-silicon-validation-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 3 years of experience with silicon design or with semiconductors (e.g., digital design, silicon validation, computer architecture).
- Experience scripting in a programming language like Python or equivalent.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience developing firmware, embedded software, or functional tests for silicon validation.
- Experience in silicon validation bringing up, characterizing, and qualifying silicon.
- Experience with high speed interfaces, ASIC interfaces, memory systems (HBM), aor power system features and high-power ASICs.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

In this role, you will be helping in bringing custom Application-Specific Integrated Circuits (ASICs) from concept through to production. You will be a part of the silicon validation effort of the overall silicon product development lifecycle. Your efforts may center on power features, interfaces, HBM memory, compute functionality, or various aspects of system performance.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.  
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $138000 - $197000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead the bringup and New Product Introduction (NPI) phases of the silicon development lifecycle. Enable custom silicon products within the platform infrastructure systems.
- Integrate and validate complex hardware/software designs in pre-silicon through functional bringup. Develop the integration plan, coordinate hardware and software delivery, and create necessary tests for validation.
- Develop detailed test plans, based on design specifications and coordinate with a cross-functional teams (e.g., architecture, design, software, firmware).
- Perform long-term system characterization. Debug and help root-cause failures, providing feedback to improve features like power management quality, performance, and reliability through generations of designs, including in pre-silicon prototyping platforms as well as through post-silicon bringup and production.
- Design, develop, operate, and maintain software based validation tests.

### 3.100 Silicon Validation Lead, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Validation Lead, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 10 years of experience in bringing-up and validating SoCs |
| 고용형태 | Full-time |
| 게시일 | 2026-11-20 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/94935603098854086-silicon-validation-lead-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 10 years of experience in bringing-up and validating SoCs.
- 10 years of experience in bringing-up high-speed serial or parallel interfaces (e.g., PCIe, UCIe, DDR, HBM, Ethernet).
- 5 years of experience in people management, developing employees.
- Experience in analyzing board schematics and working with scopes, logic analyzers, protocol analyzers, etc.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering/Computer Engineering with an emphasis on computer architecture.
- 3 years of experience in leading a post-silicon validation team and bringing-up and validating SoCs.
- Experience co-working with firmware/software teams to debug issues and using emulation or prototyping platforms.
- Experience bringing-up high-speed serial or parallel interfaces (PCIe, UCIe, DDR, Ethernet, etc.) and analyzing board schematics and working with scopes, logic analyzers, protocol analyzers, etc.
- Experience in programming/scripting in C, C++, Python, Perl, or TCL.
- Understanding of SoC architecture and interfaces (e.g., AXI, DDR, PCIe, etc.).

##### About the job

Join us to shape the future of compute hardware acceleration across Google and Google Cloud. You will work on cutting-edge ARM server technology that powers both our internal infrastructure and the most demanding external cloud workloads. Be part of a diverse team pushing the boundaries of custom silicon to drive the next generation of global cloud computing and services used by millions worldwide. Leverage your validation expertise to deliver complex digital designs, focusing on server CPU architecture and its integration within large-scale, AI/ML-driven systems.  

In this role, you will be working on building, managing and leading a team of engineers responsible for post-silicon validation of a complex server SoC which uses state-of-the-art technology. You will be working closely with the architecture, design, verification, firmware, software and platform leads and ensure timely silicon bring-up, enablement and debug closures. You will be driving the preparation of necessary tests and collaterals for efffective silicon bring-up, validation and debug. You will be working with various IP vendors and ensure sufficient pre-silicon validation and enablement is done on vendor deliverables.

As a manager, you will be responsible for growing the team through equitable hiring, developing a psychologically safe environment for the team to thrive, enabling people development through effective career conversations & mentoring and building a strong community.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Build, manage and lead the team responsible for post silicon validation of complex server SoCs.
- Lead and enable the team to power-on server SoC silicon and bring it up through reset, boot and bare metal content or OS.
- Collaborate with architecture, design and verification teams to propose, implement and enable DFV (Design for Validation) and DFD (Design for Debug) features on silicon.
- Work with architects, designers, verification and software engineers to develop and review post silicon test plans, coverage and debug.
- Drive the enablement of all key subsystems and high-speed serial & parallel interfaces in server silicon. Drive all the people management functions including, but not limited to, hiring, people development, prioritizing and managing resources to achieve project execution timelines.

### 3.101 Silicon Validation Product Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Validation Product Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Full-time |
| 게시일 | 2026-12-10 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/92264119482098374-silicon-validation-product-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Experience leading post-silicon validation for complex SoCs.
- Experience with silicon characterization and system-level debug.
- Experience in silicon bring-up and debug.
- Experience with Automated Test Equipment (ATE) test program debug.
- Experience with System Level Test (SLT) for New Product Introduction (NPI) or High Volume Manufacturing (HVM).
- Experience with the ASIC design flow.

##### Preferred qualifications

- Experience in Design Verification, using SystemVerilog and UVM.
- Experience in silicon implementation and chip integration.
- Experience in digital ASIC or SoC design.
- Experience in design closure on advanced process nodes.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

In this role, you will support integration and testing on hardware emulation platforms. During post-silicon, you will lead validation, bringup, and system qualification across power features, interfaces, HBM memory, compute functionality, and overall performance. Finally, you will provide ongoing engineering support during chip manufacturing, deployment, and field operations—monitoring quality and reliability while optimizing test efficiency, Return Merchandise Authorization/Failure Analysis(RMA/FA) root-cause analysis, and process workflows.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $138000 - $197000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Validate silicon designs through post-silicon testing and characterization in the lab.
- Develop automated test scripts to execute validation plans on silicon evaluation boards.
- Debug hardware and software integration issues during early silicon bring-up phases.
- Collaborate with ASIC designers to define comprehensive post-silicon validation plans.
- Analyze characterization data to identify performance bottlenecks and electrical margins.

### 3.102 SoC Product Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | SoC Product Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Zhubei, Zhubei City, Hsinchu County, Taiwan; Taipei, Taiwan |
| 경력 요건 | 8 years of experience with industry-standard tools |
| 고용형태 | Full-time |
| 게시일 | 2026-11-19 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/117688209529283270-soc-product-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience with industry-standard tools, languages and methodologies relevant to the production Silicon SoC’s or ASIC’s, including product engineering or test engineering.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience with leadership delivering HVM screening solutions for high-performance computing chips in advanced technology nodes with low DPPM.
- Experience evaluating customer returns with ATE and SLT, identifying coverage gaps, developing incremental structural and functional patterns to address quality issues.
- Experience with industry standards, design tools, and DFT best practices, including at-speed TDF, ATPG, MBIST, Memory Repair, diagnostic tools, yield improvement.
- Experience in Python/Perl for data automation, statistical analysis (e.g., JMP), and yield management systems (e.g., Exensio, YieldExplorer).

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

Google’s data centers are the most advanced in the world. In this role, you will help to manufacture the SoC’s that power these data centers by developing and deploying comprehensive manufacturing test and data analytics solutions for high volume manufacturing at wafer fabs and OSAT’s. This is an opportunity to create silicon in the most advanced technologies and follow it into the field to close the loop back to design and test for the next generation of chips.

In this role, you will help to integrate SoC technologies into devices and drive manufacturing test flows to assure performance and screen devices. You will drive yield improvement, cost optimization and work closely with cross-functional teams to ensure the optimal test coverage in production to ensure high quality SoCs. You will have an understanding of IC flows, wafer processing, testing, qualification, diagnostics, and failure analysis. You will work with various groups to deploy screening methodologies and flows for data processing, analytics and diagnostics. You will drive the release of cost effective production test solutions into mass production to hit yield and quality goals.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving channel behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Develop and implement strategies for high volume manufacturing of SoC products, including troubleshooting, ATE test coverage optimization, DPPM reduction, power and performance assurance, and product data integration and correlation between system, ATE, and SLT.
- Drive interactions with wafer fabs and outsourced assembly and test (OSATs), own and drive checkpoints for key quality metrics.
- Drive volume ramp and mass production through test program releases, volume data analytics, lot disposition, extended test time reduction, yield improvement, and Return Merchandise Authorization (RMA) handling.
- Own setup and maintenance of test, diagnosis, and yield analysis infrastructure, including RMA support.
- Collaborate with cross-functional teams across the globe including ATE and SLT Test Engineering, Packaging, Supplier Management and Operations to build, deploy, and maintain a high volume manufacturing screening solution.

### 3.103 Software Engineer II, On-prem AI/TPU Infrastructure, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer II, On-prem AI/TPU Infrastructure, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 1 year of experience with software development in one or more programming languages (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-20 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/74264784496665286-software-engineer-ii-on-prem-ai-tpu-infrastructure-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 1 year of experience with software development in one or more programming languages (e.g., Python, Go).
- 1 year of experience with data structures and algorithms.

##### Preferred qualifications

- Master's degree in Computer Science or a related technical field.
- Experience building test automation, CI, or qualification frameworks for hardware or firmware. Experience running ML benchmarks or AI workloads (e.g., MaxText, vLLM) to validate accelerator system performance.
- Experience working with cross-functional teams, including Engineers, Product Managers, and Technical Program Managers.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Understanding of the cloud or data center compute and familiarity with software for AI infrastructure, Linux and server firmware (BMC, BIOS), and ML accelerators (TPU/GPU/NPU).
- Excellent problem-solving skills and ability to grow in a fast-paced, collaborative environment and strong communication skills.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Our team is on a mission to redefine the future of at-scale computing by delivering a groundbreaking, on-premises AI supercomputer. This is to be part of a "special project" team building a novel solution for customers with sophisticated security and locality requirements. You will be working on building the next generation of AI hardware and the software that brings it to life. This is a once-in-a-lifetime opportunity to make a Google-level impact on the future of AI.

This is a chance to work on a complex and vertically integrated system, from the server firmware and the host OS to the automation, dashboards, and root-cause analysis tools that gate every release.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Own the quality gate that decides when new firmware and software ship to on-prem AI data centers.
- Build automated qualification pipelines that install, test and validate releases on real TPU clusters; develop test infra across the full hardware stack: TPU trays, server firmware (BMC, BIOS, NIC), optical circuit switches, networking, power and storage.
- Run ML workloads and benchmarks to catch performance regressions before they reach customers.
- Create tooling that tracks test coverage and works out what needs re-testing when firmware changes.
- Partner with firmware, software and release teams to hunt down hard bugs across the stack and get them fixed fast.

### 3.104 Staff Manufacturing Test Development Engineer, Platforms Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Manufacturing Test Development Engineer, Platforms Infrastructure |
| 팀/조직 | Platforms Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in coding |
| 고용형태 | Full-time |
| 게시일 | 2026-11-19 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/117946045005996742-staff-manufacturing-test-development-engineer-platforms-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in coding, developing test methodologies, writing test plans, creating test cases, and debugging.

##### Preferred qualifications

- Master's degree in Engineering or equivalent practical experience.
- Experience in development of manufacturing test software and excellent networking skills.
- Experience providing technical leadership and leading projects (e.g., test, release, etc.).
- Experience with scripting languages (Python).
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Ability in generating product-specific test plans and executing testing.

##### About the job

At Google, our philosophy is build it, break it and then rebuild it better. That thinking is at the core of how we approach testing at Google. Unlike roles with similar names at the other companies, Test Engineers at Google aren't manual testers -- you write scripts to automate testing and create tools so developers can test their own code. As a Test Engineer, you navigate Google's massive codebase, identify weak spots and constantly design better and creative ways to break software and identify potential problems. You'll have a huge impact on the quality of Google's growing suite of products and services.

Google's custom-designed equipment makes up one of the largest computing infrastructures in the world. The Manufacturing Operations team is responsible for providing the manufacturing capability to deliver this state-of-the-art physical infrastructure. As a Manufacturing Test Development Engineer, you evaluate the product designs and create the manufacturing test processes, tools and procedures behind Google’s powerful search technology. When vendors build parts for our infrastructure, you will ensure manufacturing test processes are repeatable and controlled. You collaborate with Commodity Managers and Design Engineers to determine Google’s infrastructure needs and product specifications.

You will evaluate the product designs and create the manufacturing test processes, tools and procedures behind Google’s powerful search technology. When vendors build parts for our infrastructure, you ensure manufacturing test processes are repeatable and controlled. You will collaborate with Commodity Managers and Design Engineers to determine Google’s infrastructure needs and product specifications. Your work ensures the various pieces of Google’s infrastructure fit together and keep our systems humming along for a seamless user experience.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $176000 - $256000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Support manufacturing test development for new and existing hardware designs. Write test plans and drive test coverage based on product requirements.
- Develop automated test scripts for functional test, software installation and burn-in using Python. Design, build and deploy test platforms for Google's global manufacturing partners.
- Analyze, troubleshoot and root cause manufacturing yield issues and field escapes. Drive issues to closure with preventive measures.
- Define the manufacturing test strategy for new products and work with our partners to jointly develop the required test solutions.
- Technical Lead

### 3.105 Staff Silicon Validation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Silicon Validation Engineer |
| 팀/조직 | AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 10 years of experience with hardware engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/127898875800232646-staff-silicon-validation-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 10 years of experience with hardware engineering, ASIC digital design, design validation, test planning, and test design.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience in silicon validation NPI, bringing up, characterizing, and qualifying silicon.
- Experience with high speed interfaces, ASIC interfaces, compute, memory systems (HBM), DFT, or power system features and high-power SoCs.
- Experience in platform accelerators.
- Experience working with systems, hardware, manufacturing, and vendor teams for bringup, qualification, and deployment of custom silicon.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

CI2 Platform Enablement is charged with helping bring our custom ASICs from concept through to production. In pre-silicon we support integration and test on our hardware emulation platforms, and in post-silicon we help develop tests, operate bringup and validation efforts, and ensure our custom ASIC systems are qualified and sustainable. We own and deliver the Silicon Validation effort of our overall silicon product development lifecycle. Efforts may center on power features, interfaces, HBM memory, compute functionality, or various aspects of system performance. You will develop and execute test plans, characterize and enable silicon, and investigate and resolve chip and system issues.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $192000 - $278000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Drive the bringup and New Product Introduction (NPI) phases of the silicon development lifecycle to enable custom silicon products within platform infrastructure.
- Design, operate, and maintain comprehensive test plans in coordination with cross-functional hardware, software, and architecture teams.
- Perform qualification, characterization, and debugging to root-cause failures across pre-silicon prototyping and post-silicon production.
- Own and validate critical subsystems, including boot, PCIe, memory (HBM, SRAM), high-speed interconnects, compute cores, power, and RAS features.
- Partner with systems, manufacturing, and vendor teams to resolve issues, "shift left" failures, and improve power, performance, and reliability across product generations.

### 3.106 CPU Performance Architect

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | CPU Performance Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 8 years of experience with performance analysis |
| 고용형태 | Full-time |
| 게시일 | 2026-11-05 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/110685761421877958-cpu-performance-architect |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 8 years of experience with performance analysis, microarchitectural bottleneck isolation, and workload characterization.
- Experience with C/C++ for architectural modeling and scripting languages (specifically Python) for data analysis and automation frameworks.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience with the ARM instruction set architecture (ISA) and ecosystem.
- Experience characterizing and optimizing mobile or client platform power/performance and thermal management states (e.g., DVFS).
- Understanding of low-level system software components, including the Linux kernel, device drivers, power management frameworks, and runtimes.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $163000 - $236000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead deep-dive microarchitectural analysis on silicon to isolate and quantify pipeline stalls, memory hierarchy bottlenecks, and instruction-level inefficiencies to drive root-cause resolution.
- Design, build, and execute advanced power and performance experiments on physical silicon to rigorously correlate pre-silicon projections with post-silicon reality across general-purpose and AI/ML compute workloads.
- Develop and maintain early-stage power and performance models to evaluate complex architectural "what-if" scenarios, driving hardware-software co-optimization.
- Partner closely with lead CPU architects and cross-functional teams to define dynamic, realistic power and performance goals for future Google silicon.

### 3.107 ML Hardware Achitect

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | ML Hardware Achitect |
| 팀/조직 | AI and Infrastructure (AI2) |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 15 years of experience in computer architecture |
| 고용형태 | Full-time |
| 게시일 | 2026-11-10 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/142197333029724870-ml-hardware-achitect |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Computer Engineering, Electrical Engineering, Computer Science, a related field, or equivalent practical experience.
- 15 years of experience in computer architecture, ML accelerator design, or high-performance processor architecture.
- Experience leading architectural definition and authoring architecture specifications for silicon or compute IP blocks.
- Experience with performance modeling, workload profiling, and hardware-software co-design.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering, or Computer Science with an emphasis on computer architecture or ML hardware systems.
- 5 years of experience leading the architectural definition and microarchitecture of AI/ML accelerators from concept through production.
- Experience working with modern ML frameworks (PyTorch, JAX, TensorFlow) and ML compilers/runtimes (XLA, TVM, Triton).
- Deep knowledge of modern deep learning workloads (Transformers, MoE, Diffusion, Generative AI inference) and their system bottlenecks (memory capacity, KV cache bandwidth, interconnect scaling).
- Strong understanding of high-performance memory subsystems (custom SRAM architectures, high-bandwidth memory hierarchies, caching schemes).

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

In this role, you will help shape the future of Google Cloud’s next-generation AI infrastructure, architecting high-performance Machine Learning silicon designed to power hyperscale AI inference. You will have an opportunity to drive accelerator technology that powers Generative AI models, large language models (LLMs), and emerging agentic workloads where throughput, latency, memory bandwidth, and energy efficiency are mission-critical.

You will be part of a silicon architecture team pushing the boundaries of custom computing. Leveraging your deep expertise in hardware-software co-design, machine learning algorithms, and computer architecture, you will define and optimize custom compute engines and memory hierarchies that accelerate the world's most advanced AI models across Google Cloud datacenters.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Lead the architectural definition, modeling, and specification of next-generation, high-performance ML compute IP and acceleration blocks for Cloud AI silicon.
- Own the ML IP architecture specification throughout the entire product lifecycle: concept exploration, cycle-accurate modeling, implementation, silicon bring-up, and production.
- Partner closely with leading AI research and algorithm teams (e.g., DeepMind, Gemini research teams) and software compiler teams (XLA, PyTorch) to explore architectural trade-offs and define hardware requirements for emerging model architectures.
- Drive comprehensive architecture studies, evaluating compute dataflows, numerical formats, sparsity, and specialized acceleration mechanisms such as key-value (KV) cache optimization.
- Drive performance, latency, power efficiency, and silicon area projections across model topologies and workload configurations.

### 3.108 Machine Learning Hardware Architect, Google Cloud Silicon

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Machine Learning Hardware Architect, Google Cloud Silicon |
| 팀/조직 | Google Cloud Silicon / AI and Infrastructure (AI2) |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 10 years of experience in SoC engineering and architecture |
| 고용형태 | Full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/143335463929684678-machine-learning-hardware-architect-google-cloud-silicon |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, or equivalent practical experience.
- 10 years of experience in SoC engineering and architecture.
- Experience with performance modeling, workload analysis, and hardware-software co-design.

##### Preferred qualifications

- Master’s degree or PhD in Electrical Engineering, Computer Engineering, or a related field.
- 5 years of experience leading the architectural definition of AI accelerator architecture from concept through production.
- Experience in system-level integration and deploying complex AI models on sophisticated hardware platforms.
- Experience leading the architecture and technical direction for hardware or system-level projects.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.   
  
In this role, you will own and lead the architecture of the Google Edge AI accelerators. You will work with the Google AI community and with external partners. You will combine the latest innovations in Machine Learning and integrated circuits to create advanced hardware acceleration solutions for Machine Learning training and inference.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving channel behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Create differentiated architectural innovations for Google’s semiconductor Edge AI roadmap.
- Monitor industrial and academic trends in artificial intelligence and determine where they should intersect our roadmaps.
- Evaluate the power, performance, and cost of prospective architecture and subsystems.
- Engage with system and application software engineers to ensure optimization of the entire hardware/software stack.
- Engage with design, verification, and validation engineers to realize the architecture.

### 3.109 Senior CPU Performance Architect

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior CPU Performance Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA; Poughkeepsie, NY, USA |
| 경력 요건 | 8 years of experience with CPU microprocessor architecture or CPU micro-architecture |
| 고용형태 | Full-time |
| 게시일 | 2026-11-04 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/121715684114604742-senior-cpu-performance-architect |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 8 years of experience with CPU microprocessor architecture or CPU micro-architecture.
- Experience in performance modeling, performance analysis, and workload characterization.
- Experience in software performance analysis and improvement, and High-Performance computer architectures (e.g., CPU, memory subsystem, multiprocessing).

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on Computer Architecture, or a related field.
- Experience leading CPU microarchitecture exploration, performance model development, performance analysis, performance correlation, and workload characterization.
- Experience with one or more CPU microarchitectural blocks such as Caches or Branch Predictors.
- Knowledge of processor instruction set architecture (e.g., ARM, RISC-V, x86).
- Knowledge of system software components, such as Linux, drivers, and runtime.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $163000 - $236000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Define and write CPU subsystem architecture specifications.
- Develop accurate models for performance analysis and microarchitecture study.
- Plan and evaluate ARM’s architecture features from both architecture and performance angles.
- Deliver solutions to complex CPU performance, microarchitecture design, tool infrastructure, and methodology problems that are ambiguous or lack clear precedent.
- Collaborate with RTL, Design Verification, and Physical Design teams to develop a high performance and efficient CPU implementation.

### 3.110 Senior Software Engineer, XProf SOC Architect, Performance

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Software Engineer, XProf SOC Architect, Performance |
| 팀/조직 | Performance / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 5 years of experience in software performance analysis and improvement |
| 고용형태 | Full-time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/75377129486721734-senior-software-engineer-xprof-soc-architect-performance |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 5 years of experience in software performance analysis and improvement, and high-performance computer architectures (e.g., CPU, memory subsystem, multiprocessing).
- Experience in performance modeling, performance analysis, workload characterization.
- Experience in SoC or CPU/GPU microarchitecture design.
- Experience with hardware-software co-design or developing firmware for silicon.
- Experience with modern processor micro-architecture, processor design flows, and emulation technologies.

##### Preferred qualifications

- Experience in performance modeling, performance analysis, and workload characterization.
- Experience in computer architecture, debugging, performance analysis, and benchmarking.
- Experience in SoC or CPU/GPU architecture and design and microarchitecture design.
- Experience in performance tuning and performance optimization.
- Experience in software performance analysis and improvement, and High-Performance computer architectures (e.g., CPU, memory subsystem, multiprocessing). Experience with CPU and SoC architecture, and high-speed interfaces (e.g., PCIe, USB, and DDR).
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.

Our engagements and tooling are often key drivers for several high impact landings and Perfy awards at Google. We're centrally located within the fast evolving ML landscape, to serve high impact opportunities - both within Alphabet (e.g., improving LLMs, guiding TPU chip co-design) and cross-industry (supporting new frameworks and chips to run in different Cloud environments).

Our team is focused around driving continuous improvements to the machine learning software/hardware stacks through providing insightful performance debugging for workloads and custom kernels. We provide insights by summarizing different views of captured profile data - such as trace timelines, memory usage, Compiler profiles, ML graph summaries.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $174000 - $252000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Architect performance profiling tools and methodologies for next-generation System on Chip architectures.
- Design advanced profiling frameworks like XProf to analyze and optimize system-level performance bottlenecks.
- Analyze hardware and software interactions to improve overall SOC power, performance, and area metrics.
- Develop cycle-accurate performance models to simulate workloads and evaluate hardware architectural decisions.
- Collaborate with hardware designers and software teams to define performance targets and specifications.

### 3.111 Senior Staff CPU Microarchitecture Lead

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Staff CPU Microarchitecture Lead |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Mountain View, CA, USA; Austin, TX, USA; Poughkeepsie, NY, USA |
| 경력 요건 | 15 years of experience with microprocessor architecture |
| 고용형태 | Full-time |
| 게시일 | 2026-12-11 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/102986058659963590-senior-staff-cpu-microarchitecture-lead |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 15 years of experience with microprocessor architecture, microarchitecture, or microprocessor design.
- Experience with computer architecture.
- Experience with operating systems.

##### Preferred qualifications

- PhD in Electrical Engineering, Computer Engineering, or Computer Science, emphasizing on computer architecture.
- Experience in CPU microarchitecture and AI/ML innovation.
- Experience in performance modeling, performance analysis, and workload characterization.
- Experience with ARM architecture including all extensions such as Subject Matter Expert (SME).
- Experience with Android system software components and AI/ML developments.
- Experience with processor core architectures (such as ARM, x86, RISC-V, etc.) and IPs commonly used in SoC designs.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.   
  
As a Senior CPU Microarchitecture Lead, you will guide and mentor architects to deliver innovative microarchitectures for microprocessors and machine learning (ML) accelerators, designed for Google’s advanced CPU IPs. You will partner with senior engineers and leadership to define project roadmaps that align with strategic business goals for Google CPU. This role requires fostering deep collaboration across architecture, performance, workloads, design, and software teams. You will be responsible for project oversight, resource planning, and cultivating a respectful and high-performance team environment.Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $240000 - $333000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead microarchitecture exploration team to define CPU microarchitecture that aligns with the Google CPU business goals.
- Lead the collaboration with design teams in PPA (Performance, Power, Area) tradeoff analysis for new microarchitecture features.
- Work with the performance team to define performance analysis tasks and priority to evaluate the microarchitecture concepts.
- Communicate ideas and performance/PPA results in both qualitative and quantitative fashion to support the decisions.
- Guide junior micro-architects to develop and assess innovative CPU microarchitecture ideas.

### 3.112 Silicon AI/ML lead Hardware Architect, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon AI/ML lead Hardware Architect, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 10 years of experience in architecture and micro-architecture design of graphics or Machine Learning (ML) or Ethernet/ROCE/UAL/NVlink scaleup/out fabrics or managing Low Precision/Mixed Precision Numerics/Vector processors/DSP processors or experience architecting networking ASICs |
| 고용형태 | Full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/124753167664456390-silicon-ai-ml-lead-hardware-architect-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience in architecture and micro-architecture design of graphics or Machine Learning (ML) or Ethernet/ROCE/UAL/NVlink scaleup/out fabrics or managing Low Precision/Mixed Precision Numerics/Vector processors/DSP processors or experience architecting networking ASICs.
- Experience in memory hierarchy on chip fabrics, memory controllers, High Bandwidth Memory (HBM), and Dynamic Random-Access Memory (DRAM) technologies.

##### Preferred qualifications

- Master's degree or PhD in Computer Engineering, Electrical Engineering, or equivalent practical experience.
- 15 years of experience working with software teams optimizing the hardware/software interface.
- Experience in performance analysis and modeling, defining and driving performance test plans.
- Experience in programming languages (e.g., C++, Python).
- Knowledge of arithmetic units, bus architectures, accelerators or memory hierarchies and high performance and low power design techniques and use of ML tools for building smarter tools.

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

As an Senior AI/ML Hardware Architect, you will focus on the definition and path-finding for next-generation TPUs, specializing in one of the following: graphics, Machine Learning (ML), ethernet/ROCE/UAL/NVlink scale-up/out fabrics, management of low-precision or mixed-precision numerics, vector processors, DSP processors.

In this role, you will work on the definition and path-finding for next-generation TPUs, specializing in one of the following: graphics, Machine Learning (ML), Ethernet/ROCE/UAL/NVlink scale-up/out fabrics, the management of low-precision or mixed-precision numerics, vector processors, DSP processors.  

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Develop architecture specifications that meet current and future computing requirements for AI/ML roadmap. Develop architectural and microarchitectural power/performance models, microarchitecture and evaluate quantitative and qualitative performance and power analysis.
- Partner with hardware design, software, compiler, Machine Learning (ML) model and research teams for effective hardware/software codesign, creating high performance hardware/software interfaces.
- Evaluate different silicon solutions for executing Google’s data center Artificial Intelligence (AI) accelerator roadmap, components, vendor co-developments, custom designs and chiplets.
- Create high performance hardware/software interfaces and Collaborate with software, verification, emulation, physical design, packaging and silicon validation stakeholders to ensure designs are complete, correct and performant.
- Own microarchitecture of compute blocks  and subsystems, identify and drive power, performance and area improvements for the modules owned and develop and contribute to the simulations tools.

### 3.113 SoC Chip Architect, Google Cloud, Silicon

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | SoC Chip Architect, Google Cloud, Silicon |
| 팀/조직 | Silicon / AI and Infrastructure (AI2) |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 10 years of experience leading the architectural definition of high-performance SoCs from concept through production |
| 고용형태 | Full-time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/94363818397704902-soc-chip-architect-google-cloud-silicon |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, or equivalent practical experience.
- 10 years of experience leading the architectural definition of high-performance SoCs from concept through production.
- Experience working and implementing multi-chiplet systems within silicon process technology.
- Experience with SoC architecture, including interconnects, memory hierarchies, and system-level reasoning.
- Experience writing architecture specifications.

##### Preferred qualifications

- Master’s or PhD in Electrical Engineering or Computer Engineering.
- Experience with functional safety (FuSa) and hardware safety mechanisms designed to meet targets (e.g., ASIL).
- Experience in defining security architectures, debug infrastructure, and secure boot sequences.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

In this role, you will be part of a team that pushes boundaries, developing autonomous solutions that define the next-generation of intelligent infrastructure and hardware for the edge. You will contribute to the innovation behind products that transform industries, leveraging your expertise in system-level integration and localized processing to deploy AI models across sophisticated hardware platforms, ensuring intelligence is embedded exactly where the action happens.  
  
As an SoC Architect at Google, you will lead the definition of a groundbreaking first-generation product family. You will bridge the gap between high-level system requirements and detailed chip implementation across domains, collaborating with cross-functional partners to design scalable, energy-efficient, and feature-rich IO SoCs.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Lead SoC architecture across multiple teams and disciplines, including IP architects, design, verification, validation, firmware, security, power management, software and IP development.
- Architect and analyze different aspects, including multi chiplets connectivity, chip partitioning, package/board constraints, chip fabric and how SoC subsystems must support them.
- Define top-level SoC structures, detailing interconnects, clock distribution, and power domains to ensure seamless system integration and operational efficiency.
- Manage the SoC architecture specification and lead it throughout the entire product life-cycle, concept, modeling, implementation, and silicon bring-up.
- Drive architectural analyses exploring different architectural/implementation alternatives, analyze and recommend the optimal solution balancing between performance, features, power, schedule, and cost.

### 3.114 SoC Limits Management Lead

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | SoC Limits Management Lead |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Mountain View, CA, USA; San Diego, CA, USA |
| 경력 요건 | 15 years of industry experience in Power Management or Low-Power Design/Methodology |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/108321908058923718-soc-limits-management-lead |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Computer Science, or equivalent practical experience.
- 15 years of industry experience in Power Management or Low-Power Design/Methodology.
- Experience navigating the full product delivery cycle, from initial architecture definition through to post-silicon productization.
- Experience with low-power architectures and advanced power optimization techniques.

##### Preferred qualifications

- MS or PhD in Electronics or Computer Engineering, or equivalent, with a focus on computer architecture and power/performance analysis.
- Experience in peak power management, in-rush current, PDN droop detection and mitigation, adaptive clock distribution, aging and process monitors, power aware floorplanning, battery technology, concurrency management and thermal management.
- Exceptional leadership and influencing skills, with an ability to influence cross-functional roadmaps and drive ROI-based technical decisions.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

As a SoC Limits Management Lead in the System Power and Performance team, you will be responsible for defining how our next-generation systems balance high performance against physical and electrical constraints. You will bridge the gap between hardware IP, system software, and product requirements to design a holistic "Limits Management" subsystem. Your work ensures our SoCs deliver maximum performance under peak current constraints, while maintaining long-term reliability and stability.

Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $240000 - $333000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Define the SoC limits management by integrating hardware triggers, firmware policies, and software mitigations to protect silicon health.
- Lead cross-functional teams to standardize critical mitigation features, including Power Telemetry, Estimators, and Droop Detectors, across all IP and hardware blocks.
- Drive the long-term evolution of Sensing IPs (Voltage, Current, Temperature) and trigger mechanisms to address escalating current densities and industry trends.
- Design real-time telemetry requirements to monitor silicon behavior and define performance-impact profiles for various mitigation strategies.
- Drive organizational consensus on feature return on investment (ROI) and oversee Post-Silicon Validation to ensure physical silicon behavior aligns with architectural intent.

### 3.115 Staff CPU Architecture and Performance Architect

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff CPU Architecture and Performance Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Poughkeepsie, NY, USA; Austin, TX, USA; Mountain View, CA, USA; Portland, OR, USA |
| 경력 요건 | 10 years of experience with CPU architecture and performance modeling |
| 고용형태 | Full-time |
| 게시일 | 2026-12-09 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/113322515933078214-staff-cpu-architecture-and-performance-architect |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience with CPU architecture and performance modeling.
- Experience in performance modeling, performance analysis, and workload characterization.
- Experience with computer architecture, microarchitecture, and digital design concepts.
- Experience in product management, defining, and developing X86 or ARM processors.

##### Preferred qualifications

- PhD degree in Electrical Engineering, Computer Engineering, or Computer Science, emphasizing on computer architecture or machine learning.
- 12 years of experience with microprocessor architecture, microarchitecture, performance, and design.
- Experience leading CPU and SoC performance model development, performance analysis, performance correlation, and workload characterization.
- Experience with processor instruction set architecture (e.g., ARM, RISC-V, x86).
- Experience with system software components, such as Linux, drivers, and runtime.
- Experience in chip design.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

As a CPU architecture and performance architect, you'll be the key contributor to improve processor instruction set architecture, to develop innovative microarchitecture features, and to deliver Google’s advanced SoC products. You’ll have the opportunity to collaborate with talents in system performance and software teams to plan and conduct application and benchmark performance analysis and to project their performance at various design phases. Leveraging your CPU-specific knowledge and leadership, you’ll be guiding junior CPU architects and working with engineers in power, thermal, security, physical design and other subsystem teams to determine the CPU subsystem configuration and features, and to support the integration of CPU subsystem into the SoCs.

Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $192000 - $278000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Plan and evaluate CPU architecture features from both architecture and performance angles.
- Develop a performance model for performance analysis and microarchitecture design study.
- Drive performance correlation between the performance model and RTL implementation, including micro-benchmark development and pre-silicon performance correlation, and post-silicon performance analysis and debugging.
- Collaborate with other teams, such as RTL design, design verification, and physical design, to develop a high performance and efficient CPU implementation.
- Architect chips or chip-subsystems by analyzing data, writing specifications, coordinating, and negotiating with stakeholders, and creating solutions.

### 3.116 Staff CPU Performance Architect

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff CPU Performance Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Poughkeepsie, NY, USA; Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA |
| 경력 요건 | 10 years of experience with CPU microarchitecture design and performance modeling |
| 고용형태 | Full-time |
| 게시일 | 2026-12-09 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/123299072126657222-staff-cpu-performance-architect |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience with CPU microarchitecture design and performance modeling.
- Experience with software performance analysis and improvement, and high performance computer architectures (e.g., CPU, memory subsystem, multiprocessing).
- Experience in performance modeling, performance analysis, workload characterization, or PPA optimization.
- Experience in C/C++ or other scripting languages.

##### Preferred qualifications

- PhD degree in Electrical Engineering, Computer Engineering, or Computer Science with a focus on computer architecture.
- Experience leading CPU microarchitectural exploration, defining specifications, and building high-fidelity C/C++ performance models.
- Experience with modern processor instruction set architectures (ISAs) such as ARM, RISC-V, or x86.
- Experience with system software stacks, including operating system kernels (Linux), device drivers, and runtime environments.
- Experience guiding technical strategy and mentoring engineers.
- Ability to communicate in English fluently to support client relationship management in this region.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $192000 - $278000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Develop innovative microarchitectural features to significantly enhance CPU performance.
- Model complex core microarchitectural concepts and evaluate Performance, Power, and Area (PPA) trade-offs to deliver a buildable, production-ready microarchitecture.
- Define and document comprehensive CPU subsystem microarchitecture specifications.
- Lead cross-functional collaboration with RTL, physical design, and verification teams to ensure a high-performance, power-efficient CPU implementation.
- Drive performance correlation between the performance model and RTL implementation and perform pre-silicon and post-silicon performance bug triage.

### 3.117 RTL Design Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | RTL Design Engineer, Google Cloud |
| 팀/조직 | Google Cloud |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 4 years of experience with digital logic design principles |
| 고용형태 | Full-time |
| 게시일 | 2026-09-09 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/131646372473381574-rtl-design-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 4 years of experience with digital logic design principles, Register-Transfer Level (RTL) design concepts, and languages such as Verilog or System Verilog.
- Experience in logic design and debug with Design Verification (DV).
- Experience with microarchitecture and specifications.

##### Preferred qualifications

- Experience with logic synthesis techniques to optimize Register-Transfer Level (RTL) code, performance and power as well as low-power design techniques.
- Experience with design sign off and quality tools (e.g., Lint, CDC, VCLP, etc.).
- Experience in a scripting language like Python or Perl.
- Knowledge of SoC architecture and assertion-based formal verification.
- Knowledge of one of these areas, PCIe, UCIe, DDR, AXI, ARM processors family.
- Knowledge of high performance and low power design techniques.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

In this role, you will use Application-Specific Integrated Circuit (ASIC) design experience to be part of a team that develops complex ASIC System-on-Chip (SoC) intellectual property from proof-of-concept to production. This includes creating IP Level microarchitecture definitions, Register-Transfer Level (RTL) coding and all RTL quality checks. You will also have the opportunity to contribute to design flow and methodologies, including design generation automation. You will collaborate with members of architecture, software, verification, power, timing, synthesis design for testing, etc. You will develop/define design options for performance, power and area.

The ML, Systems, & Cloud AI (MSCA) organization at Google designs, implements, and manages the hardware, software, machine learning, and systems infrastructure for all Google services (Search, YouTube, etc.) and Google Cloud. Our end users are Googlers, Cloud customers and the billions of people who use Google services around the world.

We prioritize security, efficiency, and reliability across everything we do - from developing our latest TPUs to running a global network, while driving towards shaping the future of hyperscale computing. Our global impact spans software and hardware, including Google Cloud’s Vertex AI, the leading AI platform for bringing Gemini models to enterprise customers.

##### Responsibilities

- Define the IP microarchitecture level design document such as interface protocol, block diagram, transaction flow, pipeline, etc.
- Perform RTL development (coding and debug in Verilog, SystemVerilog).
- Conduct function/performance simulation debug and Lint/CDC/FV/UPF checks.
- Engage in synthesis, timing/power closure, and ASIC silicon bring-up.
- Contribute to verification test plan and coverage analysis of block and SoC-level.

### 3.118 Senior SOC and IP Design Engineer, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior SOC and IP Design Engineer, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 8 years of experience with digital reasoning design principles |
| 고용형태 | Full-time |
| 게시일 | 2026-06-24 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/86185143835730630-senior-soc-and-ip-design-engineer-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience with digital reasoning design principles, Register-Transfer Level (RTL) design concepts, and languages such as Verilog or System Verilog.
- Experience with reasoning synthesis techniques to optimize Register-Transfer Level (RTL) code, performance and power and design techniques.
- Experience in reasoning design and debug with Design Verification (DV).

##### Preferred qualifications

- Experience with a scripting language like Python or Perl.
- Experience with design sign-off and quality tools (e.g., Lint, clock domain crossing (CDC), etc.).
- Knowledge of System on a chip (SOC) architecture and assertion-based formal verification.
- Knowledge of design techniques.
- Knowledge in one of these areas: Peripheral Component Interconnect Express (PCIe), Universal Chiplet Interconnect Express (UCIe), Double Data Rate SDRAM (DDR), Advanced Extensible Interface (AXI), ARM processors.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving team behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Define the SoC/block level design document such as interface protocol, block diagram, transaction flow, pipeline, etc.
- Perform Register-Transfer Level (RTL) development (e.g., coding and debug in Verilog, System Verilog), function/performance simulation debug and Lint/Cyber Defense Center/Formal Verification/Unified Power Format checks.
- Participate in synthesis, timing/power closure, and Application-Specific Integrated Circuit (ASIC) silicon bring-up.
- Participate in test plan and coverage analysis of the block and SOC-level verification.
- Communicate and work with multi-disciplined and multi-site teams.

### 3.119 Silicon Engineer, PhD, University Graduate, 2027 Start

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Engineer, PhD, University Graduate, 2027 Start |
| 팀/조직 | 2027 Start / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | PhD degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience. |
| 고용형태 | Full-time |
| 게시일 | 2026-09-28 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/127950560631366342-silicon-engineer-phd-university-graduate-2027-start |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- PhD degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- Experience in any one domain of silicon engineering through internships, academic research, or publications: architecture and RTL, verification and validation, physical design and circuits, systems, test or CAD.
- Experience with one of the hardware description languages (e.g., Verilog, SystemVerilog) or programming (e.g., Python, Tcl, Perl, or C++).

##### Preferred qualifications

- Research experience in specialized areas such as high-performance/low-power architectures, domain-specific accelerators (DSAs/TPUs), memory hierarchies, coherent interconnects (e.g., CXL, PCIe, UCIe, NoC), or advanced packaging/chiplets.
- Experience developing and maintaining CAD/EDA design flows, methodology infrastructure, or applying ML for chip design automation.
- Understanding of advanced ML/DL model architectures (e.g., Transformers, LLMs) with experience in performance modeling, cycle-accurate simulation, or custom AI accelerator evaluation.
- Familiarity with industry-standard EDA tools (e.g., from Synopsys, Cadence, Siemens EDA, or emulation/formal platforms).
- Demonstrated research track record and ability to work on complex, open-ended problems, with publications in conferences (e.g., ISCA, MICRO, HPCA, ASPLOS, DAC, ICCAD, ISSCC, NeurIPS, MLSys).

##### About the job

In this role, you’ll work to shape the future of AI/ML hardware acceleration. You will have an opportunity to drive cutting-edge TPU (Tensor Processing Unit) technology that powers Google's most demanding AI/ML applications. You’ll be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's TPU. You'll contribute to the innovation behind products loved by millions worldwide, and leverage your design and verification expertise to verify complex digital designs, with a specific focus on TPU architecture and its integration within AI/ML-driven systems.

The Chip Innovation Infrastructure team focuses on building Google's next-generation systems. The team's work is grounded in creating custom hardware, and as a Silicon Engineer you'll get to collaborate with engineers from various parts of the organization to influence the future of Google Cloud and the AI infrastructure by working on the foundational technology that makes it all possible. This is the hardware that powers everything from Google Cloud, to our most advanced models like Gemini.

You will work on fundamental problems at the intersection of hardware, software, and algorithms. You will collaborate with exceptional engineers and researchers on projects that directly impact Google's custom silicon portfolio, including highly specialized AI accelerators like our TPUs and complex SoCs. Your responsibilities and projects will be tailored to your expertise and could focus on any part of the system stack.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $138000 - $197000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Responsibilities and projects will be determined based on your background, interest, and skills.
- Collaborate cross-functionally across hardware and software teams to research, design, and model custom silicon solutions and AI accelerators.
- Develop, simulate, and verify architectural features, digital blocks, or subsystem interfaces targeting performance, power, and area optimizations.
- Contribute to EDA design automation flows, tooling infrastructure, or post-silicon bring-up and characterization.

### 3.120 Silicon Engineering Intern, PhD, Summer 2027

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Engineering Intern, PhD, Summer 2027 |
| 팀/조직 | Summer 2027 / Google Cloud |
| 근무지 | Sunnyvale, CA, USA; Austin, TX, USA; Madison, WI, USA |
| 경력 요건 | Currently pursuing a PhD degree in Electrical Engineering, Computer Engineering, Computer Science, or a related technical field. |
| 고용형태 | Intern |
| 게시일 | 2026-09-14 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/136529930677560006-silicon-engineering-intern-phd-summer-2027 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Currently pursuing a PhD degree in Electrical Engineering, Computer Engineering, Computer Science, or a related technical field.
- Project or coursework experience in any one of the silicon engineering areas: architecture and RTL, verification and validation, physical design and circuits, systems, test and CAD.
- Experience with scripting and programming languages such as Python, Tcl, Perl, or C++.

##### Preferred qualifications

- Currently attending a degree program in the US and available to work full time for 12 weeks outside of university terms, and also in penultimate academic year or returning to a degree program after completion of the internship.
- Research experience in specialized areas such as high-performance/low-power architectures, domain-specific accelerators (DSAs/TPUs), memory hierarchies, coherent interconnects (e.g., CXL, PCIe, UCIe, NoC), or advanced packaging/chiplets.
- Experience developing and maintaining CAD/EDA design flows, methodology infrastructure, or applying ML for chip design automation.
- Understanding of advanced ML/DL model architectures (e.g., Transformers, LLMs) with experience in performance modeling, cycle-accurate simulation, or custom AI accelerator evaluation.
- Familiarity with industry-standard EDA tools (e.g., from Synopsys, Cadence, Siemens EDA, or emulation/formal platforms).
- Demonstrated research track record and ability to work on complex, open-ended problems, with publications in conferences (e.g., ISCA, MICRO, HPCA, ASPLOS, DAC, ICCAD, ISSCC, NeurIPS, MLSys).

##### About the job

The Google Cloud and AI Infrastructure team focuses on building Google's next-generation systems. The team's work is grounded in creating custom hardware, and as an intern you'll get to collaborate with engineers from various parts of the organization to influence the future of Google Cloud and the AI infrastructure by working on the foundational technology that makes it all possible. This is the hardware that powers everything from Google Cloud, to our most advanced models like Gemini.

As an intern, you will work on fundamental problems at the intersection of hardware, software, and algorithms. You will collaborate with exceptional engineers and researchers on projects that directly impact Google's custom silicon portfolio, including highly specialized AI accelerators like our Tensor Processing Units (TPUs), and complex Systems-on-a-Chip (SoCs). Your responsibilities and projects will be tailored to your expertise and could focus on any part of the system stack.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Google is and always will be an engineering company. We hire people with a broad set of technical skills who are ready to address some of technology's greatest challenges and make an impact on millions, if not billions, of users. At Google, engineers not only revolutionize search, they routinely work on massive scalability and storage solutions, large-scale applications and entirely new platforms for developers around the world. From Google Ads to Chrome, Android to YouTube, Social to Local, Google engineers are changing the world one technological achievement after another.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.

US: $110000 - $147000 (USD) + 0% bonus target

Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Responsibilities and detailed projects will be determined based on your educational background, interest, and skills.

### 3.121 Silicon SoC RTL Design Lead, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon SoC RTL Design Lead, Google Cloud |
| 팀/조직 | Google Cloud / Technical Infrastructure |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 10 years of experience in RTL design cycle from IP to SoC |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/101568427394507462-silicon-soc-rtl-design-lead-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 10 years of experience in RTL design cycle from IP to SoC, from specification to production.
- 4 years of experience in execution teams management including managing cross-team interfaces, recruiting, planning, tracking, reviewing, and ensuring high-quality deliverables.
- Experience in the following areas: RTL design (IP and SoC), design quality checks, physical design aspects of RTL coding, design for power.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience with design for test and its impact on design and physical design.
- Experience with synthesis techniques to optimize Register-Transfer Level (RTL) code, performance and power as well as low-power design techniques.
- Experience with a scripting language like Python or Perl.
- Knowledge in one of these areas: PCIe, UCIe, DDR, AXI, CHI, Fabrics, ARM processors family.
- Knowledge of high performance and low power design techniques.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

As a Design Team Manager within Google Server Products - Chip Design team, you will oversee the IP and SoC VLSI design cycle from micro architecture to production. You will own and manage IP, SubSystems and SoC development, leading a group of designers and design Tech Leads. You will be responsible for mentoring and developing team members and Tech Leads while driving improvements in leadership, technical execution, and design flows. You will be responsible for talent recruiting and support team members growth.

Behind everything our users see online is the architecture built by the Technical Infrastructure team to keep it running. From developing and maintaining our data centers to building the next generation of Google platforms, we make Google's product portfolio possible. We're proud to be our engineers' engineers and love voiding warranties by taking things apart so we can rebuild them. We keep our networks up and running, ensuring our users have the best and fastest experience possible.

##### Responsibilities

- Manage a team of Tech Leads and Designers. Develop and mentor team members.
- Lead complex design activities at IP’s, SubSystems(S.S) and SoC. Plan, execute, track progress, assure quality, and report status of the assigned activity.
- Work closely with internal customers, support multiple activities and deliverables.
- Assure and manage deliverables quality at all RTL Design categories including Reviews, Static Checks, Design for Physical Design, Power, etc.
- Track plans and deliverables schedule. Improve and assimilate workflows and methodologies. Communicate and co-work with multi-disciplined and multi-site teams.

### 3.122 Staff Hardware Systems Design Engineer, Platforms Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Staff Hardware Systems Design Engineer, Platforms Infrastructure |
| 팀/조직 | Platforms Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 6 years of experience working in a hardware system design technical environment |
| 고용형태 | Full-time |
| 게시일 | 2026-12-10 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/131301180314657478-staff-hardware-systems-design-engineer-platforms-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 6 years of experience working in a hardware system design technical environment.
- 3 years of experience in a technical leadership role.
- Experience in hardware engineering, system design, board design and development, debugging/troubleshooting, or hardware design.

##### Preferred qualifications

- PhD in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 10 years of experience with hardware, design and bring-up.
- 3 years of experience in technical leadership or management.
- Experience in PCIe, DDR, Ethernet, USB, SPI, etc.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

As a Hardware Engineer in the board and system design team, you will work on ML/AI hardware systems projects to craft the solutions for current and future data center deployments. You will work with product teams to ensure that their goals are met with your systems. You will be responsible for collaborating with ASIC/FPGA, Software, and Verification teams to ensure proper verification of features in your systems. You will also work with the manufacturing teams to ensure that your designs are manufacturable and ready for volume production, and with the field teams to support systems that are deployed in the data center.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $188000 - $274000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Gather system requirements, define architecture, execute hardware design, and product validation.
- Lead the bring up, validation, NPI, deployment, and sustaining of hardware solutions.
- Work cross-functionally with Hardware, Software, Mechanical, Thermal, Validation, Manufacturing, and external vendors.
- Drive system development from concept through production.
- Lead debug and root cause analysis of deployed systems.

### 3.123 Hardware Engineering Intern, 2027

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Hardware Engineering Intern, 2027 |
| 팀/조직 | 2027 |
| 근무지 | Taipei, Taiwan; New Taipei, Banqiao District, New Taipei City, Taiwan |
| 경력 요건 | Currently pursuing a Bachelor's, Master’s or PhD degree in Electrical Engineering, Computer Engineering, Computer Science, or related technical field. |
| 고용형태 | Intern |
| 게시일 | 2026-11-16 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/73308226560369350-hardware-engineering-intern-2027 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Currently pursuing a Bachelor's, Master’s or PhD degree in Electrical Engineering, Computer Engineering, Computer Science, or related technical field.
- Penultimate academic year of the bachelor’s or master’s degree.
- Experience in one or more of the following areas: hardware system integration (e.g., board design, board bring-up), signal and power integrity, system validation, computer architecture, Field-programmable Gate Arrays (FPGAs), embedded systems, or memory systems, modeling or simulation for power/thermal analysis, or prototyping, testing, and debugging.

##### Preferred qualifications

- Experience in Hardware, Electrical Engineering, Power Electronics, Networking/Security Engineering, Communication Engineering, Audio/Acoustics Engineering (e.g., research assistant, teaching assistant, personal projects outside the classroom, etc.).
- Experience in design, test, manufacturing, and prototyping tools.
- Excellent coding skills, with the ability to use one coding language (e.g., Python, Matlab, C++).
- Available to work full time for 10-12 weeks outside of university term time. In their penultimate academic year or returning to a degree program after completion of the internship.

##### About the job

As a Hardware Engineering Intern, you will design and build the systems for computing infrastructure. You will shape the machinery that goes into data centers affecting Google users. You will work with design, develop, and deploy next-generation consumer hardware while ensuring that this equipment is reliable. You will work closely with engineers to improve our hardware to meet Google's standards of quality and reliability. You will have the potential to impact many Google users. You will have an opportunity to work on a project in Electrical Hardware Engineering, System Hardware Engineering, Power Testing.

Google is and always will be an engineering company. We hire people with a broad set of technical skills who are ready to address some of technology's greatest challenges and make an impact on millions, if not billions, of users. At Google, engineers not only revolutionize search, they routinely work on massive scalability and storage solutions, large-scale applications and entirely new platforms for developers around the world. From Google Ads to Chrome, Android to YouTube, Social to Local, Google engineers are changing the world one technological achievement after another.

##### Responsibilities

- Responsibilities may vary based on specific team.

### 3.124 Hardware Engineering Intern, PhD, Summer 2027

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Hardware Engineering Intern, PhD, Summer 2027 |
| 팀/조직 | Summer 2027 / Platforms Infrastructure Engineering |
| 근무지 | Mountain View, CA, USA; Ann Arbor, MI, USA; Atlanta, GA, USA; Austin, TX, USA; Boulder, CO, USA; Cambridge, MA, USA; Bellevue, WA, USA; Chicago, IL, USA; Irvine, CA, USA; Kirkland, WA, USA; Los Angeles, CA, USA; Madison, WI, USA; New York, NY, USA; Palo Alto, CA, USA; Portland, OR, USA; Pittsburgh, PA, USA; Raleigh, NC, USA; Durham, NC, USA; Reston, VA, USA; Redmond, WA, USA; Redwood City, CA, USA; San Diego, CA, USA; Goleta, CA, USA; San Bruno, CA, USA; Seattle, WA, USA; San Francisco, CA, USA; San Jose, CA, USA; Santa Cruz, CA, USA; South San Francisco, CA, USA; Sunnyvale, CA, USA; Washington D.C., DC, USA |
| 경력 요건 | Currently pursuing a PhD degree in Electrical Engineering, Mechanical Engineering, Computer Engineering, Computer Science, or a related technical field. |
| 고용형태 | Intern |
| 게시일 | 2026-09-14 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/97352132356645574-hardware-engineering-intern-phd-summer-2027 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Currently pursuing a PhD degree in Electrical Engineering, Mechanical Engineering, Computer Engineering, Computer Science, or a related technical field.

##### Preferred qualifications

- Currently attending a degree program in the US and available to work full time for 12 weeks outside of university term time.
- In their penultimate academic year or returning to a degree program after completion of the internship.
- Experience working with data center systems.
- Experience with consumer electronics or device manufacturing.
- Experience in one or more of the following areas: hardware system integration (board design, board bring-up), signal and power integrity, system validation, product design (mechanical/thermal), computer architecture, FPGAs, embedded systems, or memory systems (FEA or CFD), modeling or simulation for power/thermal analysis, or prototyping, testing, and debugging of data center systems in a lab environment.

##### About the job

Google is and always will be an engineering company. We hire people with a broad set of technical skills who are ready to address some of technology's greatest challenges and make an impact on millions, if not billions, of users. The exact team you would be placed on is determined by business needs. However two teams of interest are our Platforms Infrastructure Engineering team and our Amplify Team.

The AI & Infrastructure organization at Google designs, implements, and manages the hardware, software, machine learning, and systems infrastructure for all Google services (Search, YouTube, etc.) and Google Cloud. Our end users are Googlers, Cloud customers and the billions of people who use Google services around the world.

We prioritize security, efficiency, and reliability across everything we do - from developing our latest TPUs to running a global network, while driving towards shaping the future of hyperscale computing. Our global impact spans software and hardware, including Google Cloud’s Vertex AI, the leading AI platform for bringing Gemini models to enterprise customers.

As a Hardware Engineering Intern for the Platforms Infrastructure Engineering team, you will help design and build the hardware and software technologies that power all of Google's services. Our computational challenges are complex, enabled by custom hardware designed and made in-house.

Google is and always will be an engineering company. We hire people with a broad set of technical skills who are ready to address some of technology's greatest challenges and make an impact on millions, if not billions, of users. At Google, engineers not only revolutionize search, they routinely work on massive scalability and storage solutions, large-scale applications and entirely new platforms for developers around the world. From Google Ads to Chrome, Android to YouTube, Social to Local, Google engineers are changing the world one technological achievement after another.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.

US: $106000 - $141000 (USD) + 0% bonus target

Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Responsibilities may vary based on specific teams.

### 3.125 Senior Rack Power Engineer, Platforms

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Rack Power Engineer, Platforms |
| 팀/조직 | Platforms / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 4 years of experience working in a power converter design technical environment including AC/DC |
| 고용형태 | Full-time |
| 게시일 | 2026-11-04 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/120211775546106566-senior-rack-power-engineer-platforms |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical Engineering, Computer Engineering, Physics, a related field, or equivalent practical experience.
- 4 years of experience working in a power converter design technical environment including AC/DC, DC/DC, or DC/AC converter design for data center power delivery systems or other applications.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering, Physics, or a related field.
- 1 year of experience in technical leadership.
- Experience in power converter design, including AC/DC rectifiers, solar inverters, UPS, and variable speed drives. Experience in data center power system design including micro-grid design.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Knowledge on power converter modeling and simulation and ability to troubleshoot field issues.
- Excellent investigative, communication and organizational skills, coupled with a well-focused attention to detail, and ability to work effectively with cross-functional project teams.

##### About the job

The Rack Power, UPS, and Energy Storage Team's mission is to deliver resilient, scalable, and future-proof rack power solutions that meet the exponential energy demands of next-generation computing, from current TPU/GPU platforms to future exascale AI.  
  
In this role, you will play a key role in the development of one of the world's fastest growing computing infrastructures.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $159000 - $230000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Innovate and design on rack and data center power conversion specifications and solutions. Analyze performance, cost, reliability, and availability trade-offs.
- Lead projects that involve new technologies or new uses of multiple existing technologies.
- Partner with power industry leaders to lead the evaluation and adoption of the most compelling technologies.
- Engage cross-functionally to ensure successful roll-out, testing, and complete validation.
- Provide technical leadership and direction while troubleshooting system-level power delivery issues.

### 3.126 Senior Specialized Hardware Engineer, Cloud Compute Hardware

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Specialized Hardware Engineer, Cloud Compute Hardware |
| 팀/조직 | Cloud Compute Hardware |
| 근무지 | Sunnyvale, CA, USA; Austin, TX, USA |
| 경력 요건 | 4 years of experience in hardware quality |
| 고용형태 | Full-time |
| 게시일 | 2026-11-18 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/89428046276108998-senior-specialized-hardware-engineer-cloud-compute-hardware |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Mechanical Engineering, Materials Science, Systems Engineering, or a related technical field, or equivalent practical experience.
- 4 years of experience in hardware quality, hardware engineering, system validation, or failure analysis for compute, networking, consumer electronics, automotive, or industrial hardware.
- 4 years of experience driving early-phase preventative engineering (DFMEA, PFMEA, and Design for Quality, Testability, Serviceability, and Manufacturability) on high-power thermal and direct liquid-cooled (DLC) server and rack architectures.
- 4 years of experience evaluating functional and system-level diagnostic test coverage from engineering bring-up labs to contract manufacturing to detect faults, prevent data corruption, and minimize, NTF returns.

##### Preferred qualifications

- Understanding of x86/ARM server architecture, high-speed interconnects (PCIe, DDR, CXL), power delivery networks, and board-to-rack system interactions across hardware, firmware, and software domains.
- Proficiency in querying/analyzing manufacturing and fleet telemetry datasets using SQL, Python, R, or statistical analysis tools (e.g., JMP, Weibull, SPC) to drive data-backed risk and ship/no-ship decisions.
- Track record of leading structured cross-functional root-cause investigations (8D, Physics of Failure, schematic/layout debug, and signal/power integrity triage) from data center deployment and field returns back to design corrective actions.
- Ability to travel up to 20% of the time domestically and internationally to contract manufacturers and data centers.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

In this role, you will ensure the hardware quality and system reliability of Google Cloud’s compute and AI server infrastructure—spanning board assemblies, server trays, and integrated rack-scale systems from initial concept through data center deployment. Operating as a Specialized Hardware Quality Engineer, you will partner with Hardware Architecture, Reliability Engineering, Test Engineering, and Product Engineering to shift quality left into early design and validation while serving as the technical lead for data center quality outcomes. Your position requires experience with server hardware architecture, system failure physics, lab-to-factory diagnostic test parity, and data-driven failure analysis to prevent quality escapes, reduce field replacement rates, and institutionalize design rules across hardware generations

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $159000 - $230000 (USD) + 15% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead silicon-to-system hardware quality across PCBA, server systems, and rack-scale platforms, owning quality plans and factory gates to prevent data center defects.
- Drive "shift-left" preventative engineering during Concept, EVT, and DVT phases, partnering on DFMEA/PFMEA risk assessments and high-density thermal/liquid-cooling DFx.
- Validate lab-to-factory diagnostic test convergence across functional and system testing to close coverage gaps, eliminate silent data corruption, and reduce No-Trouble-Found (NTF) rates.
- Direct data center quality outcomes, leading cross-functional 8D root-cause analysis across electrical, mechanical, and firmware systems to optimize field swap rates and yield.
- Analyze fleet telemetry and production data to detect anomalies, balance risk-schedule trade-offs, and establish mandatory design rules for next-generation compute platforms.

### 3.127 Design Team Manager, Servers, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Design Team Manager, Servers, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 10 years of experience in RTL design cycle from IP to SoC |
| 고용형태 | Full-time |
| 게시일 | 2026-11-10 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/135752872041030342-design-team-manager-servers-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience in RTL design cycle from IP to SoC, from specification to production.
- 8 years of experience in execution teams management.
- Experience in the following areas: RTL design, design quality checks, physical design aspects of RTL coding, and power.

##### Preferred qualifications

- Experience with synthesis techniques to optimize Register-Transfer Level (RTL) code, performance and power as well as low-power design techniques.
- Experience with a scripting language like Python or Perl.
- Experience with design for test and its impact on design and physical design.
- Knowledge of one of the following areas: PCIe, UCIe, DDR, AXI, CHI, Fabrics, ARM processors family.
- Knowledge of SoC architecture and assertion-based formal verification.
- Knowledge of high performance and low power design techniques.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

As a Design Team Manager within the Server Chip Design team, you will use your ASIC design experience to be part of a team that creates the SoC VLSI design cycle from start to finish. You will collaborate closely with design and verification engineers in active projects, creating architecture definitions with RTL coding, and running block level simulations.  
  
In this role, you will oversee the Intellectual Property (IP) and SoC VLSI design cycle from architecture to production. You will own and manage IP, subsystems and SoC development, leading a group of designers and design tech leads. You will be responsible for mentoring and developing team members and tech leads, driving improvements in leadership, technical execution, and design flows.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Manage a team of tech leads and designers. Develop and mentor team members, and communicate and co-work with multi-disciplined and multi-site teams.
- Lead design activities at IP’s, subsystems, and System-on-Chips (SoCs).
- Plan, execute, track progress, assure quality, and report status of the assigned activity.
- Work closely with internal customers and support multiple activities and deliverables.
- Assure and manage deliverables quality at all RTL design categories including reviews, static checks, design for physical design, power, etc.

### 3.128 Embedded Engineering Manager, Laptops and Tablets Platform Bring-ups

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Embedded Engineering Manager, Laptops and Tablets Platform Bring-ups |
| 팀/조직 | Laptops and Tablets Platform Bring-ups / Platforms & Devices |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience in embedded or kernel software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/128261027442631366-embedded-engineering-manager-laptops-and-tablets-platform-bring-ups |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Computer Science, Computer Engineering, a relevant technical field, or equivalent practical experience.
- 8 years of experience in embedded or kernel software development.
- 3 years of experience in people management.

##### Preferred qualifications

- Master's degree in Computer Science, Computer Engineering, a relevant technical field, or equivalent practical experience.
- Experience with Linux development environment and git/gerrit tools.
- Experience developing in coreboot, Zephyr OS, or other open-source projects.
- Knowledge of x86/ARM architecture.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

The Laptops and Tablets (L&T) Platform bringup team designs and builds the system software, device driver and hardware enablement firmware that powers Google’s Chromebooks and Googlebooks, directly enabling the next generation of secure, reliable, and fastest-booting computing experiences.

In this role, you will be working at the intersection of hardware and software, you will drive open-source initiatives while partnering closely with major SoC and hardware vendors. Your team translates complex silicon capabilities into seamless experiences used by millions of people globally.

The Platforms and Devices team encompasses Google's various computing software platforms across environments (desktop, mobile, applications), as well as our first party devices and services that combine the best of Google AI, software, and hardware. Teams across this area research, design, and develop new technologies to make our user's interaction with computing faster and more seamless, building innovative experiences for our users around the world.

##### Responsibilities

- Manage cross-functional team of engineers.
- Participate in board bring-ups and work with partners to deliver new Chromebook and Googlebook devices.
- Collaborate with a global team of software and hardware engineers on new technology proposals and process improvements.
- Evaluate and help improve code and processes for scalability and maintainability.
- Be prepared to discuss your knowledge and use of AI tools during the hiring process. AI fluency is an expectation in this role.

### 3.129 Engineering Manager, Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Engineering Manager, Infrastructure |
| 팀/조직 | Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/129429816892891846-engineering-manager-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience in a technical leadership role; overseeing projects.
- Experience designing, building, and operating large-scale distributed systems, with a focus on scalability, fault tolerance, and reliability.
- Experience managing globally dispersed technical teams.
- Experience with computing infrastructure, networking, operating systems, or hardware.

##### Preferred qualifications

- Experience with bare-metal server lifecycle automation, out-of-band hardware management (e.g., BMC/iDRAC, Redfish, BIOS/firmware rollouts, certificate lifecycle), or data center hardware-software integration at fleet scale.
- Experience with enterprise virtualization and bare-metal cloud stacks (e.g., VMware vSphere/ESXi, vSAN, NSX, or bare-metal compute platforms), hardware/driver qualification, and managing technical roadmaps with OEM and silicon partners.
- Experience modernizing third-party (3P) hosted infrastructure onto managed cloud-native services and applying AI-driven diagnostics and automation to eliminate operational toil.
- Ability to collaborate across matrixed, cross-functional organizations and drive alignment, priorities, and technical trade-offs through influence without direct authority.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

In this role within Google Cloud VMware Engine (GCVE) and Bare Metal Infrastructure, you will lead the Fleet Lifecycle, Hardware Enablement, and Cloud Infrastructure Engineering team. Your team builds the software automation, platform integrations, and hardware qualification systems that power dedicated bare-metal and private-cloud fleets for enterprise VMware and internal cloud/AI workloads—spanning Day-1 new metal platform onboarding, Day-2 automated fleet hygiene and repair velocity, extended hardware longevity, customer workload migration tooling, and Day-N fleet decommissioning.

You will lead a multidisciplinary team of Software Engineers and Systems Development Engineers (SDE) across the US and India.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Set and communicate team priorities that support the broader organization's goals. Align strategy, processes, and decision-making across teams.
- Set clear expectations with individuals based on their level and role and aligned to the broader organization's goals. Meet regularly with individuals to discuss performance and development and provide feedback and coaching.
- Develop the mid-term technical outlook and roadmap within the scope of your (often multiple) team(s). Evolve the roadmap to meet anticipated future requirements and infrastructure needs.
- Design, guide and vet systems designs within the scope of the broader area, and write product or system development code to solve ambiguous problems.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).

### 3.130 Engineering Manager, Node Performance Team

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Engineering Manager, Node Performance Team |
| 팀/조직 | Node Performance Team / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-05 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/101795548486345414-engineering-manager-node-performance-team |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience with developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage or hardware architecture.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience with Linux, C++, cluster management, analysis, performance optimization.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Compute Infrastructure is the class-defining cluster management system that plays a key role in enabling Google's tremendous growth and innovation.

In this role, you are responsible for designing and analyzing computer systems and their interactions with the kernel, hardware, cluster software, and Borg users. You will partner with technical leaders within and outside of the compute infrastructure organization to build and align the team's roadmap. You will drive the team's planning and strategy as well as own execution against the roadmap. You will also build and maintain a healthy team culture based on collaboration, innovation, and doing the right thing.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Set and communicate team priorities that support the broader organization's goals. Align strategy, processes, and decision-making across teams.
- Set clear expectations with individuals based on their level and role and aligned to the broader organization's goals. Meet regularly with individuals to discuss performance and development and provide feedback and coaching.
- Develop the mid-term technical goal and roadmap within the scope of your (often multiple) team(s). Evolve the roadmap to meet anticipated future requirements and infrastructure needs.
- Design, guide and vet systems designs within the scope of the broader area, and write product or system development code to solve ambiguous problems.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).

### 3.131 Senior Engineering Manager, Cross Platform Test Infrastructure, Platforms and Infrastructure Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Engineering Manager, Cross Platform Test Infrastructure, Platforms and Infrastructure Engineering |
| 팀/조직 | Platforms and Infrastructure Engineering / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/92228325224653510-senior-engineering-manager-cross-platform-test-infrastructure-platforms-and-infrastructure-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 5 years of experience in a technical leadership role; overseeing projects.
- Experience designing, building, and operating large-scale distributed systems, with a focus on scalability, fault tolerance, and reliability.
- Experience building developer tools that improve developer velocity, code quality and code health (e.g., compilers, automated releases, code design and testing, test automation frameworks).
- Experience in test engineering (SDET), or test automation.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or Electrical/Computer Engineering.
- Experience applying AI/ML, including LLM-based agents, to engineering workflows.
- Experience building multi-system test environments.
- Experience with bare metal, virtualization, or the hardware/software interface (firmware, kernel, server provisioning).
- Experience managing managers and developing technical leaders.
- Experience delivering programs across many partner teams with engaging priorities.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Software Release, part of Platforms and Infrastructure Engineering, owns how firmware, kernel, and node software is tested, packaged, and rolled out to Google's server fleet. The Cross-Platform Test Infrastructure team owns test environments that run across all of Google's server platforms: virtualized, bare-metal, accelerator, and complex full-system environments.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $262000 - $364000 (USD) + 25% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Own the strategy and roadmap for test environments that run across platforms, including virtualized, bare-metal, and complex full-system setups.
- Agree on roadmaps with platform and product owners, and raise risks and tradeoffs early.
- Develop and grow the team's managers and tech leads.
- Build shared environments and tools that platform teams, including new hardware teams, adopt and extend.
- Decide where AI changes how the team builds, runs, and maintains those environments, and see it through.

### 3.132 Senior Manager, Firmware Engineering, Modem Protocol Stack

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Senior Manager, Firmware Engineering, Modem Protocol Stack |
| 팀/조직 | Modem Protocol Stack / Platforms & Devices (Pixel) |
| 근무지 | New Taipei, Banqiao District, New Taipei City, Taiwan |
| 경력 요건 | 12 years of experience in software engineering with cellular modem baseband or protocol stack software |
| 고용형태 | Full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/94165415604691654-senior-manager-firmware-engineering-modem-protocol-stack |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Science, Telecommunications, a related technical field, or equivalent practical experience.
- 12 years of experience in software engineering with cellular modem baseband or protocol stack software.
- 5 years of experience in people management and managing engineering teams.
- Experience in 3GPP specifications (LTE, 5G NR Rel-15-18) across the full protocol stack, including (Baseband physical layer, DSP/FW architecture, RF control, beam management, and CSI/SRS), RRC (MAC, RLC, PDCP, SDAP, RRC state machines, handover, Carrier Aggregation, and Dual Connectivity), and NAS (5GMM, 5GSM, EMM, ESM, registration/mobility management, and PLMN selection).

##### Preferred qualifications

- Master’s degree or PhD in Electrical Engineering or Computer Science.
- Experience managing an engineering organization in a high-volume mobile or consumer electronics environment.
- Experience taking cellular modem software from bring-up to high-volume commercial launch on flagship smartphones, and Android Telephony architecture, RIL (Radio Interface Layer), modem HAL/AIDL, and IMS integration (VoNR, VoLTE, VoWiFi, E911).
- Experience with technical negotiations and approvals with Tier-1 US and international cellular operators.
- Excellent leadership skills in triage processes, root-causing protocol anomalies from baseband trace logs under tight launch deadlines.

##### About the job

Google's software engineers develop the next-generation technologies that change how billions of users connect, explore, and interact with information and one another. Our products need to handle information at massive scale, and extend well beyond web search. We're looking for engineers who bring fresh ideas from all areas, including information retrieval, distributed computing, large-scale system design, networking and data storage, security, artificial intelligence, natural language processing, UI design and mobile; the list goes on and is growing every day. As a software engineer, you will work on a specific project critical to Google’s needs with opportunities to switch teams and projects as you and our fast-paced business grow and evolve. We need our engineers to be versatile, display leadership qualities and be enthusiastic to take on new problems across the full-stack as we continue to push technology forward.  
  
With your technical expertise you will manage project priorities, deadlines, and deliverables. You will design, develop, test, deploy, maintain, and enhance software solutions.

The Google Pixel team focuses on designing and delivering the world's most helpful mobile experience. The team works on shaping the future of Pixel devices and services through some of the most advanced designs, techniques, products, and experiences in consumer electronics. This includes bringing together the best of Google’s artificial intelligence, software, and hardware to build global smartphones and create transformative experiences for users across the world.

##### Responsibilities

- Define the technical roadmap and architecture for the cellular modem protocol stack (L1/L2/L3/NAS) spanning 5G NR (SA/NSA), 4G LTE, C-V2X, and Satellite NTN.
- Lead, grow, and mentor an organization of engineers across multiple specialized sub-teams (L1/DSP Firmware, RRC/Control Plane, NAS/Data Services, and Protocol Triage/Field Interoperability).
- Manage multi-year software delivery schedules aligned with Pixel hardware launch milestones, ensuring on-time delivery from pre-silicon emulation to commercial launch.
- Drive rapid resolution of carrier test failures, IODT (Interoperability Development Testing), GCF/PTCRB compliance, and field log analysis.
- Partner closely with Android Telephony, RF Hardware, Power/Thermal System Engineering, Baseband Silicon architects, and Product Management.

### 3.133 Silicon Software Engineering Manager, Embedded Systems

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Software Engineering Manager, Embedded Systems |
| 팀/조직 | Embedded Systems |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience with interface protocols (e |
| 고용형태 | Full-time |
| 게시일 | 2026-11-27 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/72392324784497350-silicon-software-engineering-manager-embedded-systems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree in Electrical, Electronics Engineering, Computer Science, a related field, or equivalent practical experience.
- 8 years of experience with interface protocols (e.g., USB, SPI, I2C, UART, UFS, PCIe), power management, system-integration software stacks, and drivers.
- 2 years of experience in a people management, supervision/team leadership role.
- Experience in embedded systems development, RTOS concepts, device drivers and hardware/software integration.

##### Preferred qualifications

- Bachelor's degree in Electrical, Electronics or Computer streams, or equivalent practical experience.
- 12 years of experience in development, testing and deployment of consumer electronics/embedded systems.
- Experience with embedded programming in C/C++.
- Experience with embedded systems, kernel, RTOS or firmware, device driver.
- Knowledge of ARM, system BIOS, device drivers.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes way beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of engineers. You not only optimize your own code but make sure engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Google Silicon is a custom silicon group in consumer hardware. The SiValSW (Silicon Validation Software) team's mission is to create a unified development platform for system software (SoCs, infrastructures, and accelerators/custom-IPs) with backends on emulator, simulator, and silicon. The team develops portable and reusable system software scaled across different families and tiers of SoCs, and supports system software deployment for tape-out, bring-up, and validation efforts across both Silicon Validation (SiVal) and System Level Test (SLT).

Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.

##### Responsibilities

- Lead an engineering team in driving software strategy, architectural design, and execution for pre-silicon and post-silicon validation across custom SoC families.
- Deliver boot platform software and lowlevel drivers tailored for silicon validation and SLT execution.
- Develop firmware and system software for key IP blocks, including power, peripherals, memory modules etc.
- Drive software development across core domains including platform software (BSP, firmware, drivers), security architecture/systems, and system power and performance.
- Mentor and guide team members on software architecture, code quality, and engineering best practices, fostering technical excellence.

### 3.134 Silicon Test Engineering Manager, Google Cloud

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Silicon Test Engineering Manager, Google Cloud |
| 팀/조직 | Google Cloud / AI and Infrastructure (AI2) |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 10 years of experience in semiconductor ATE test engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/123567962849190598-silicon-test-engineering-manager-google-cloud |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, a related field, or equivalent practical experience.
- 10 years of experience in semiconductor ATE test engineering, Test development, or post-silicon test bring-up for digital/mixed-signal ASICs or SoCs.
- 3 years of experience in people management, developing employees.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience managing Wafer Sort and Final Test program and ATE hardware development (on platforms such as Advantest V93000 or Teradyne UltraFLEX) from NPI bring-up through High-Volume Manufacturing.
- Proven track record leading manufacturing test operations, ATE capital/tooling planning, and OSAT/foundry test floors under a direct Customer-Owned Tooling (COT) model in sub-5nm process nodes.
- Demonstrated success driving step-function Test Time Reduction (TTR), multi-site scaling, and automated software release frameworks across global OSAT production environments.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

The mission of the Silicon Engineering (SiEng) team is to power Google’s global data center infrastructure by delivering robust, end-to-end silicon manufacturing solutions. We specialize in custom TPU accelerators optimized for demanding LLM-serving and inference workloads.

Partnering closely with Tier-1 foundry and OSAT vendors through a customer-owned tooling (COT) operational model, we drive operational excellence, quality, and uncompromised reliability across all production phases, seamlessly scaling from New Product Introduction (NPI) to High-Volume Manufacturing (HVM). Our cross-functional scope spans comprehensive wafer, package, and system testing, alongside advanced data and yield analytics and rigorous quality and reliability engineering to maintain industry-leading standards.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Recruit, manage, coach, and develop a team of Silicon Test Engineers and technical leads; establish clear team OKRs, manage performance and career development, and allocate engineering resources across concurrent TPU generations
- Own end-to-end ATE test engineering delivery across Wafer Sort (CP) and Final Test (FT) under a Customer-Owned Tooling (COT) operation model, ensuring on-schedule first-silicon bring-up and HVM readiness.
- Oversee the end-to-end development of custom load boards and vertical probe cards on the ATE platform (Advantest V93000), encompassing architectural design, SI/PI simulations, budgeting, vendor procurement, and deployment.
- Drive KPIs geared toward operational efficiency and reducing test-related manufacturing costs; this entails leading TTR strategies, enabling multi-site parallel testing, enhancing test stability and yield recovery, and maximizing retest efficiency.
- Partner closely with PE and Q&R teams to drive and execute post-silicon characterization and qualification roadmaps.

### 3.135 Software Engineer Manager II, Diagnostics Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer Manager II, Diagnostics Infrastructure |
| 팀/조직 | Diagnostics Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/78213568838673094-software-engineer-manager-ii-diagnostics-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience with developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage or hardware architecture.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.
- Experience in Test Automation Framework and Build Infrastructure.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving channel behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Set and communicate team priorities that support the broader organization's goals. Align strategy, processes, and decision-making across teams.
- Set clear expectations with individuals based on their level and role and aligned to the broader organization's goals. Meet regularly with individuals to discuss performance and development and provide feedback and coaching.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Lead the Infrastructure and Tooling strategy while balancing a wide variety of projects and engagements, collaborating effectively with NPI teams across Platforms Infrastructure engineering organization.
- Drive the scoping of functional and non-functional requirements. Ensure the team is able to execute with strong incremental deliveries. This often requires defining the priorities and balancing the product requirements with technical feasibilities.

### 3.136 Software Engineer Manager II, Embedded Systems/Firmware

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer Manager II, Embedded Systems/Firmware |
| 팀/조직 | Embedded Systems/Firmware / Google Cloud |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-19 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/135054995690005190-software-engineer-manager-ii-embedded-systems-firmware |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degreeor equivalent practical experience.
- 8 years of experience in software development.
- 3 years of engineering management experience mentoring engineers, managing roadmaps, and driving execution across platform programs.
- Experience developing Linux kernel internals, hypervisors, or I/O virtualization capabilities.
- Experience with platform security architectures, including confidential computing, secure device attestation, and firmware verification.
- Experience diagnosing system bugs, security vulnerabilities, and performance bottlenecks across the hardware and software boundary.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience with hardware based system security, confidential computing and hardware security standards including end-to-end security bring-up and validation across custom or accelerator hardware platforms
- Expertise in I/O virtualization subsystems and high-speed interconnects
- Track record of managing multi-branch kernel releases, upstreaming kernel changes, resolving low-level security/performance issues at scale, and collaborating with external silicon partners.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Set and communicate team priorities that support the broader organization's goals. Align strategy, processes, and decision-making across teams. Set expectations with individuals based on their level and role and aligned to the broader organization's goals. Meet regularly with individuals to discuss performance and development.
- Design, guide and vet systems designs within the scope of the broader area, and write product or system development code to solve ambiguous problems.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Align roadmaps with internal operating system, firmware, and infrastructure teams as well as external hardware partners to ensure our platforms meet security, reliability, and performance standards.
- Lead the design, development, and upstream/production integration of Linux kernel, I/O virtualization, and confidential computing capabilities.

### 3.137 Software Engineer Manager II, Firmware Laptops and Tablets

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer Manager II, Firmware Laptops and Tablets |
| 팀/조직 | Firmware Laptops and Tablets |
| 근무지 | Boulder, CO, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-20 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/139843712426353350-software-engineer-manager-ii-firmware-laptops-and-tablets |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience with embedded operating systems.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.

##### Preferred qualifications

- Master's degree or PhD in Computer Science, or a related technical field.
- Experience with x86/ARM assembly.
- Experience with Linux development environment and git/gerrit tools.
- Experience developing in coreboot, Zephyr OS, or other open-source projects.
- Experience bringing up USB-C stack, sensors, and other peripherals.
- Experience building consumer electronics and knowledge of manufacturing, supply chain, and customer support processes.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

In this role, you will work on low-level embedded software, new device bring-ups, and open-source technologies. You will scope the work to develop bootloader and embedded controller software for a wide range of ChromeOS devices and contribute to open-source coreboot and Zephyr Operating System (Zephyr OS) projects. Throughout the development process, you will enhance collaboration with external ODMs, OEMs, and chip/System on Chip (SoC) vendors.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Manage a team of 8-9 engineers.
- Work with a larger team of engineers and product managers to design and develop firmware features.
- Evaluate and help improve firmware code and processes for scalability and maintainability.
- Participate in board bring-ups and work with partners to deliver new Chrome Operating System (Chrome OS) and Android devices.
- Collaborate with a global team of software and hardware engineers on new technology proposals and process improvements.

### 3.138 Software Engineer Manager II, Node Platform Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer Manager II, Node Platform Infrastructure |
| 팀/조직 | Node Platform Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | San Francisco, CA, USA; Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/125313245358498502-software-engineer-manager-ii-node-platform-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience with developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage or hardware architecture.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience with Linux internals or system infrastructure.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Node Platform owns the services that deploy, protect, configure, and schedule the foundational layers of software including firmware, operating systems, and components underlying GCP for Google’s planet-scale fleet of production machines. Every year, the team manages over 50 million machine installations and pushes over 3 billion software updates, of which over 100 million require draining, updating, and rebooting machines while maintaining minimal user impact.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead a dedicated development team responsible for the design, prototyping, implementation, and testing of the APIs and large-scale distributed backend systems that underpin the Node Platform.
- Set clear expectations with individuals based on their level and role and aligned to the broader organization's goals. Meet regularly with individuals to discuss performance and development, providing feedback and coaching.
- Develop the mid-term technical goal and roadmap within the scope of your (often multiple) team(s), evolving the roadmap to meet anticipated future requirements and infrastructure needs.
- Design, guide, and vet system designs within the scope of the broader area, writing product or system development code to solve ambiguous problems.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).

### 3.139 Software Engineer Manager, TPU Silicon Validation

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineer Manager, TPU Silicon Validation |
| 팀/조직 | TPU Silicon Validation / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development using C and C++ |
| 고용형태 | Full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/116192177930805958-software-engineer-manager-tpu-silicon-validation |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development using C and C++.
- 3 years of experience working with embedded systems and embedded operating systems.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.
- Experience with test design.

##### Preferred qualifications

- Master's degree or PhD in Computer Science, or a related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience developing robust test content for complex chips and hardware systems.
- Experience working with large, multi-die accelerators, including familiarity with key technologies such as HBM/DDR memory, PCIe or high-speed interfaces, or ARM/RISC-V architectures.
- Expertise in embedded software or ASIC firmware development using C and C++.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

The TPU Platform Enablement and Silicon Validation team develops the critical software required for chip functionality and performance validation in both pre- and post-silicon environments.

As a Software Engineering Manager, you will lead a group focused on building the software and test content necessary for validating our cutting-edge chip and hardware systems.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead and manage the team responsible for TPU development and Silicon Validation by setting clear priorities, providing coaching and performance feedback, and aligning team strategies with broader organizational goals.
- Define the technical roadmap, guide complex system designs to solve ambiguous problems, and uphold engineering best practices through code reviews and architectural oversight.
- Oversee the development of comprehensive test frameworks, core test generators, and IP test content required to drive pre- and post-silicon ASIC validation across simulation, emulation, and silicon environments.
- Direct the creation of critical simulation and modeling tools (GRM and ISS), embedded firmware/software for test boards, and innovative tests and coverage analysis methodologies to maximize hardware stress testing.
- Collaborate seamlessly with chip, hardware, system, and software engineering teams to debug complex issues and comprehensively validate chip and system features.

### 3.140 Software Engineering Manager, AI/ML Infrastructure and Performance Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, AI/ML Infrastructure and Performance Engineering |
| 팀/조직 | AI/ML Infrastructure and Performance Engineering |
| 근무지 | Bengaluru, Karnataka, India |
| 경력 요건 | 8 years of experience with software engineering |
| 고용형태 | Full-time |
| 게시일 | 2026-11-10 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/91752976497943238-software-engineering-manager-ai-ml-infrastructure-and-performance-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience with software engineering, machine learning infrastructure, computer architecture, distributed computing, people management, debugging tools, communication.
- Experience with people management, and building infrastructure to improve performance of Machine Learning (ML) systems and applications.

##### Preferred qualifications

- Experience with Performance Optimization, Graphics Processing Unit (GPU) Programming, High Performance Computing, Large Language Model, Open Source Contributor.
- Experience with the Machine Learning infra and frameworks and with GPU or Tensor Processing Unit (TPU) performance analysis.
- Experience in building agentic workflows for performance debugging and optimization. Ability to generate ideas and resolve ambiguity.
- Experience with Machine Learning (ML) frameworks such as TensorFlow, JAX, and PyTorch, Keras. Experience with ML Inference frameworks such as vLLM, SG Lang, Pathways and in open-source software development, including experience in releasing and supporting open-source projects.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Our team is focused around driving continuous improvements to the machine learning software/hardware stacks through providing insightful performance debugging for workloads and custom kernels. We provide insights by summarizing different views of captured profile data - such as trace timelines, memory usage, Compiler profiles, ML graph summaries

The ML, Systems, & Cloud AI (MSCA) organization at Google designs, implements, and manages the hardware, software, machine learning, and systems infrastructure for all Google services (Search, YouTube, etc.) and Google Cloud. Our end users are Googlers, Cloud customers and the billions of people who use Google services around the world.

We prioritize security, efficiency, and reliability across everything we do - from developing our latest TPUs to running a global network, while driving towards shaping the future of hyperscale computing. Our global impact spans software and hardware, including Google Cloud’s Vertex AI, the leading AI platform for bringing Gemini models to enterprise customers.

##### Responsibilities

- Learn and build an intuitive understanding of existing data collection, analysis, and visualization workflows with deep introspection across Frameworks, Accelerated Linear Algebra (XLA) and runtime stack.
- Support new and exciting ML paradigms (such as horizontal scaling for upcoming TPU chips) by making contributions across the end to end stack and analysis tools. Partner with ML Stack leads to understand model optimization use cases and bring debugging to feel native in 3P environments (VSCode, Cursor, Grafana, etc.).
- Work with OSS ML inference frameworks such as vLLM, SGLang to provide insights in Xprof about performance improvement opportunities.
- Partner with other teams that own various parts of the ML stack to understand performance optimization use cases. Work with OSS ML inference frameworks such as TorchTPU, vLLM, SGLang to provide insights into performance bottlenecks.

### 3.141 Software Engineering Manager, Cloud AI/ML Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, Cloud AI/ML Infrastructure |
| 팀/조직 | Cloud AI/ML Infrastructure |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-12-09 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/131418415741969094-software-engineering-manager-cloud-ai-ml-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 3 years of experience working in a complex, matrixed organization involving cross-functional, or cross-business projects.
- Experience with Generative AI, Large Language Models (LLMs), or Machine Learning infrastructure, including model deployment, performance optimization, profiling, and debugging.
- Experience with distributed computing leveraging Graphics Processing Units (GPUs) or Tensor Processing Units (TPUs).
- Ability to solve ambiguous problems, and grow in a dynamic, changing environment where AI technologies are continuously advancing.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

##### Responsibilities

- Set and communicate team priorities that support the broader organization's goals. Align strategy, processes, and decision-making across teams.
- Set clear expectations with individuals based on their level and role and aligned to the broader organization's goals. Meet regularly with individuals to discuss performance and development and provide feedback and coaching.
- Develop the mid-term technical goal and roadmap within the scope of your team. Evolve the roadmap to meet anticipated future requirements and infrastructure needs.
- Design, guide, and vet systems designs within the scope of the broader area, and partner closely with cross-functional, cross-regional teams to ensure the AI/ML infrastructure delivers exceptional value and drives success for the customers.
- Lead the design and development of tools and software for the AI/ML Infrastructure to deliver end-to-end developer experience.

### 3.142 Software Engineering Manager, Cloud Diagnostics

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, Cloud Diagnostics |
| 팀/조직 | Cloud Diagnostics / AI and Infrastructure (AI2) |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/141689835399062214-software-engineering-manager-cloud-diagnostics |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience in a technical leadership role; overseeing projects.
- Experience in a technical leadership role, managing a team of engineers.
- Experience in designing, implementing and troubleshooting hardware diagnostics.

##### Preferred qualifications

- Master’s degree or PhD in Engineering, Computer Science, or a related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience in developing software that interacts with hardware. Experience in developing software for data center automation.
- Experience in developing software for HPC manufacturing.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Familiarity with the Linux operating system.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.   
  
We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

##### Responsibilities

- Define the technical roadmap for diagnostics software, ensuring readiness for next-generation hardware architectures (e.g., GPU/TPU accelerators and high-performance servers).
- Drive continuous improvement in diagnostics operations to solve ambiguous system health issues.
- Manage team staffing, career and performance management, fostering a culture of technical excellence within the Taiwan team.
- Partner with external vendors and manufacturing partners in Asia to optimize test efficiency and drive data-driven improvements in hardware repair processes.
- Set and communicate team priorities that support the broader organization's goals. Align strategy, processes, and decision-making across teams.

### 3.143 Software Engineering Manager, Embedded Software

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, Embedded Software |
| 팀/조직 | Embedded Software |
| 근무지 | New Taipei, Banqiao District, New Taipei City, Taiwan |
| 경력 요건 | 8 years of experience in software development in Embedded domain |
| 고용형태 | Full-time |
| 게시일 | 2026-11-12 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/120299949077209798-software-engineering-manager-embedded-software |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development in Embedded domain, data structures, algorithms, and software design.
- 3 years of experience in a technical leadership role; overseeing projects, with 2 years of experience in people management.
- 3 years of experience in designing, developing, and testing embedded software drivers.
- Experience in embedded systems development, device drivers, and hardware/software integration.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- Experience with emulation platforms or silicon bring up.
- Experience with Little Kernel, Linux, or Android platform development.
- Experience with ISP, camera, or multimedia domains.
- Experience working with AI tools to enhance the workflow, like automating tests, code generation, document writing etc.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.

##### Responsibilities

- Manage a team of developers to deliver software drivers and tools for silicon validation on the ISP and camera. Manage team project goals, contribute to product strategy and help develop your team.
- Set and communicate team priorities that support the broader organization's goals. Align strategy, processes, and decision-making across teams.
- Set clear expectations with individuals based on their level and role, meet regularly with individuals to discuss performance and development and provide feedback and coaching.
- Drive project success by setting the technical goal and roadmap. Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).
- Initiate new directions to improve the whole working environment, like better testing, debugging and effective automation.

### 3.144 Software Engineering Manager, Fabric Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, Fabric Infrastructure |
| 팀/조직 | Fabric Infrastructure / AI and Infrastructure (AI2) |
| 근무지 | New York, NY, USA; Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-05 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/132715851273904838-software-engineering-manager-fabric-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience in a technical leadership role; overseeing projects.
- Experience designing, building, and operating large-scale distributed systems, with a focus on scalability, fault tolerance, and reliability.
- Experience designing and developing relational databases, database internals, query processing and query optimization.
- Experience with networking protocols (e.g., TCP/IP, BGP, OSPF), network architectures, or cloud networking services (e.g., VPCs, load balancers, firewalls).

##### Preferred qualifications

- Master's degree in Computer Science.
- 10 years of experience in software development.
- 3 years of experience as a team leader or manager with direct reports.
- 3 years of experience working in a complex, matrixed organization.
- Experience in network architecture and common protocols (e.g., TCP/IP, UDP, HTTP, DNS).
- Experience in SQL.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

We work closely on ML network designs and are modernizing our infrastructure to address the unique needs of customized whale customer networks, large-scale ML training networks, and accelerated customer support models. On this team, expect to learn about how to scale systems to planet scale, work on agentic systems like Quicksilver, for scaling complex problem solving for a heterogeneous fleet, and understand how a long list of distributed systems work together to make Google's networks work. As a Engineering Manager, you will combine technical leadership and engineering management to oversee mission-critical cluster networks, control plane infrastructure, ML training networks, and next-generation fabric innovations.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving team behind Google's groundbreaking innovations, empowering the development of our AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Guide the architecture and roadmap for fabric availability, Network Deployment Integration Testing (NDIT) and Machine Learning (ML) fabrics mesh design and development.
- Manage, mentor, and grow a team of high-performing engineers while fostering high-execution culture.
- Drive fabric availability, Service Level Objective (SLO) tracking, automated triaging/root cause analysis, and fabric bandwidth management.
- Manage the team to drive execution on New Product Introductions (NPIs) like DiCoN and virgo mega fabrics, alongside multicast Software Defined Networking (SDN) apps.
- Partner closely with network planning, cloud products, ML infrastructure teams, and system operators to ensure predictable bandwidth and support customized whale customer networks.

### 3.145 Software Engineering Manager, High Performance Networking

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, High Performance Networking |
| 팀/조직 | High Performance Networking / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-10 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/97769504125133510-software-engineering-manager-high-performance-networking |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience with developing large-scale infrastructure, distributed systems or networks, or experience with compute technologies, storage or hardware architecture.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.
- Experience with Remote Direct Memory Access and C++.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience with TCP/IP, Virtualization, Network Virtualization, Cloud Networking, Hardware Architecture.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Join Google’s High Performance Networking (HPN) team to power the future of AI. As an Engineering Manager for the Remote Direct Memory Access (RDMA) Platforms team, you will lead a specialized group of systems and networking engineers building the infrastructure behind Google’s largest AI/ML training clusters, TPUs, GPUs, and Cloud HPC platforms. You will own the end-to-end RDMA stack, architecting next-generation SmartNIC and IPU software solutions from early silicon to global production. If you are passionate about Linux Networking, RDMA and hardware bringup, and mentoring engineering talent to optimize the world's most demanding machine learning and HPC workloads, we want you to lead our team.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Design, architect, and implement high-performance, reliable network communication transports across multiple generations of SmartNICs and hardware platforms to support demanding HPC and ML workloads.
- Profile, tune, and optimize network performance end-to-end—from bare-metal hardware up to the application layer—and scale these solutions across business-critical production workloads.
- Partner with cross-functional engineering teams to drive technical alignment, foster a culture of shared innovation, and deliver seamless system integrations.
- Lead, mentor, and scale a high-performing engineering team, advocating career growth and fostering a positive culture where technical perspectives thrive.
- Define and drive the mid-to-long-term technical roadmap for your team, translating high-level business objectives into clear execution plans while balancing technical debt with product velocity.

### 3.146 Software Engineering Manager, Kernel Development

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, Kernel Development |
| 팀/조직 | Kernel Development / AI and Infrastructure (AI2) |
| 근무지 | Sunnyvale, CA, USA |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-12-09 |
| 분야 분류 | 엔지니어링 매니저 |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/137762597834236614-software-engineering-manager-kernel-development |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development.
- 3 years of experience in a technical leadership role.
- Experience in people management (guiding technical teams, resource allocation, and mentoring).
- Experience in computer architecture and low-level system software development in C.
- Experience with operating systems, including CPU scheduling and memory management.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or related technical fields.
- 3 years of experience working in a complex, matrixed organization.
- Experience with Linux Kernel Programming and kernel internals (e.g., scheduler, memory management, virtualization/KVM, BPF tracing, PMU).
- Experience with modern systems programming languages, particularly C++ or Rust.
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.
- Track record of executing complex technical migrations (e.g., legacy systems to modern architectures/languages). Knowledge of CPU architectures (x86_64, arm64) and memory models.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

The Linux Kernel team optimizes massive-scale compute and storage infrastructure. We develop foundational software powering public Google Cloud and internal infrastructure. You will implement features and enhance the Linux Kernel in areas like low-overhead virtualization, memory capacity, memory tiering, advanced CPU scheduling, and security.

As a Software Engineering Manager for Kernel Development, you will lead a team of systems software engineers. You will drive technical architecture and execution roadmaps for core subsystems like memory management, CPU scheduling, BPF, and file systems. Additionally, you will advocate fleet efficiency, security milestones, and development stack modernization.

The AI and Infrastructure team is redefining what’s possible. We empower Google customers with breakthrough capabilities and insights by delivering AI and Infrastructure at unparalleled scale, efficiency, reliability and velocity. Our customers include Googlers, Google Cloud customers, and billions of Google users worldwide.

We're the driving force behind Google's groundbreaking innovations, empowering the development of our cutting-edge AI models, delivering unparalleled computing power to global services, and providing the essential platforms that enable developers to build the future. From software to hardware our teams are shaping the future of world-leading hyperscale computing, with key teams working on the development of our TPUs, Vertex AI for Google Cloud, Google Global Networking, Data Center operations, systems research, and much more.

Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $207000 - $300000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead, mentor, and grow a team of systems software engineers, fostering a collaborative, and high-performance engineering culture.
- Drive the architectural design, implementation, and optimization of core Linux kernel components to meet Google’s compute infrastructure demands.
- Partner with other Tech Leads, and cross-functional partners to align execution roadmaps, set technical boundaries, and deliver on critical milestones.
- Advocate engineering excellence, robust testing methodologies, and performance profiling to eliminate system regressions and data integrity risks.
- Work closely with platform infrastructure and Google Cloud leadership team, including obtaining strategic and architectural approvals from executive leadership to launch new platform features.

### 3.147 Software Engineering Manager, Pixel Storage UFS

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, Pixel Storage UFS |
| 팀/조직 | Pixel Storage UFS |
| 근무지 | New Taipei, Banqiao District, New Taipei City, Taiwan |
| 경력 요건 | 8 years of experience in software development in embedded domain such as C and Kernel |
| 고용형태 | Full-time |
| 게시일 | 2026-11-20 |
| 분야 분류 | 엔지니어링 매니저 |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/104651162719789766-software-engineering-manager-pixel-storage-ufs |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree or equivalent practical experience.
- 8 years of experience in software development in embedded domain such as C and Kernel.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.

##### Preferred qualifications

- Master's degree or PhD in Computer Science, Electrical Engineering, a related technical field, or equivalent practical experience.
- Experience in Android Kernel, Android Board Support Package (BSP), and factory readiness.
- Excellent technical documentation and communication skills.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.

Our mission is to deliver a high-quality storage subsystem to all Pixel phones. We own the end-to-end bring-up, optimization, and stability of the storage architecture across all new Pixel hardware.

As a team, we have end-to-end responsibility for Universal Flash Storage (UFS), encompassing both SoC-side integration and UFS device-side selection. We drive strict goals for stability, performance, and power efficiency across the entire architecture, while providing robust validation and factory coverage for UFS.

##### Responsibilities

- Manage, mentor, and grow a team of embedded software engineers, overseeing day-to-day execution and fostering continuous career development.
- Architect, design, develop, test, and deploy software for Pixel devices, focusing on the Linux Kernel and board support packages.
- Drive the multi-year hardware subsystem roadmap, leading the end-to-end System-on-Chip (SoC) bring-up, optimization, and platform stability for future Pixel devices.
- Represent Google's long-term storage strategy by engaging in industry Joint Electron Device Engineering Council (JEDEC) standardization efforts and driving upstream Linux Kernel contributions, aligning long-term Pixel strategy alongside JEDEC standardization.
- Collaborate closely with cross-functional hardware teams, factory operations, and external vendors to hit strict performance, power efficiency, and quality targets.

### 3.148 Software Engineering Manager, Server System, Cloud Platforms Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Software Engineering Manager, Server System, Cloud Platforms Infrastructure |
| 팀/조직 | Cloud Platforms Infrastructure / Google Cloud |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 8 years of experience in software development |
| 고용형태 | Full-time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/140751814541615814-software-engineering-manager-server-system-cloud-platforms-infrastructure |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor’s degree, or equivalent practical experience.
- 8 years of experience in software development, software/hardware integration, system bring-up, diagnostics, BIOS, Kernel or BMC.
- 8 years of experience in embedded operating systems.
- 3 years of experience in a technical leadership role.
- 2 years of experience in a people management or team leadership role.

##### Preferred qualifications

- Master's degree or PhD in Computer Science or a related technical field.
- 3 years of experience working in a complex, matrixed organization.
- Experience in large-scale and secure fleet management of servers and components.
- Experience with developer operations, release management, integration testing, testing automation, open source development or Open Compute Projects (OCP).
- Experience utilizing AI productivity tools to streamline individual, business or development workflows.

##### About the job

Like Google's own ambitions, the work of a Software Engineer goes beyond just Search. Software Engineering Managers have not only the technical expertise to take on and provide technical leadership to major projects, but also manage a team of Engineers. You not only optimize your own code but make sure Engineers are able to optimize theirs. As a Software Engineering Manager you manage your project goals, contribute to product strategy and help develop your team. Teams work all across the company, in areas such as information retrieval, artificial intelligence, natural language processing, distributed computing, large-scale system design, networking, security, data compression, user interface design; the list goes on and is growing every day. Operating with scale and speed, our exceptional software engineers are just getting started -- and as a manager, you guide the way.  
  
With technical and leadership expertise, you manage engineers across multiple teams and locations, a large product budget and oversee the deployment of large-scale projects across multiple sites internationally.  
   
Cloud is the core business of Google, and we are the engine behind it. Platforms Server Software drives the server technologies that power all of Google's products and services, including Gmail, YouTube, Search, Google Cloud and more.  
  
As a Software Engineering Manager, you will help build servers with the latest technologies for high performance, quality, reliability, security, efficiency, and manageability. In this role, you will help enable more mission-critical and diversified workloads on the Google infrastructure, and work closely with partners and communities to develop open source ecosystems for hyperscale servers to ensure timely adoption of the best technologies.  
Google Cloud accelerates every organization’s ability to digitally transform its business and industry. We deliver enterprise-grade solutions that leverage Google’s cutting-edge technology, and tools that help developers build more sustainably. Customers in more than 200 countries and territories turn to Google Cloud as their trusted partner to enable growth and solve their most critical business problems.

##### Responsibilities

- Lead a team responsible for delivering system software for servers into Google data centers, with a focus on quality and velocity. Set and communicate team priorities that support the broader organization's goals.
- Set clear expectations with individuals based on their level and role and aligned to the broader organization's goals. Meet regularly with individuals to discuss performance and development and provide feedback and coaching.
- Develop the mid-term technical direction and roadmap within the scope of your team. Evolve the roadmap to meet anticipated future requirements and infrastructure needs.
- Design, guide and vet systems designs within the scope of the broader area, and write product or system development code to solve ambiguous problems.
- Review code developed by other engineers and provide feedback to ensure best practices (e.g., style guidelines, checking code in, accuracy, testability, and efficiency).

### 3.149 TPU Validation Manager

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | TPU Validation Manager |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Mountain View, CA, USA |
| 경력 요건 | 8 years of experience in SoC validation |
| 고용형태 | Full-time |
| 게시일 | 2026-12-04 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/136388216889451206-tpu-validation-manager |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- 8 years of experience in SoC validation.
- 5 years of experience in people management, developing employees.
- Experience with ML accelerator and Mobile SoC architecture.

##### Preferred qualifications

- Master's degree or PhD in Electrical Engineering, Computer Engineering or Computer Science, with an emphasis on computer architecture.
- Experience leading or managing ML accelerator verification teams.
- Experience with pre-silicon validation on emulation platforms.
- Experience with system-level and board-level debug.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.Google's mission is to organize the world's information and make it universally accessible and useful. Our team combines the best of Google AI, Software, and Hardware to create radically helpful experiences. We research, design, and develop new technologies and hardware to make computing faster, seamless, and more powerful. We aim to make people's lives better through technology.Individual pay is determined by factors including job-related skills, experience, and relevant education or training.   
  
US: $192000 - $278000 (USD) + 20% bonus target + equity + benefits  
  
Learn more about [benefits at Google](https://www.google.com/about/careers/applications/benefits/).

##### Responsibilities

- Lead and manage the team responsible for the silicon validation of Tensor Processing Unit (TPU), Google's custom machine learning accelerator, in mobile SoC products.
- Drive the development of test plans and advanced verification frameworks for pre-silicon emulation and post-silicon validation.
- Oversee power and performance measurement, ensuring correlation with pre-silicon to meet product goals.
- Collaborate with Architecture, Design, Software, and Design Verification (DV) teams to resolve technical issues and support silicon debug through the product life-cycle.
- Ensure the team meets project schedules and provides excellent support for internal customers and field failure analysis.

### 3.150 Validation Manager

| 항목 | 내용 |
|---|---|
| 회사 | Google |
| 포지션명 | Validation Manager |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Tel Aviv, Israel; Haifa, Israel |
| 경력 요건 | 10 years of experience in silicon bring-up |
| 고용형태 | Full-time |
| 게시일 | 2026-12-08 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://www.google.com/about/careers/applications/jobs/results/80362112269853382-validation-manager |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Minimum qualifications

- Bachelor's degree in Electrical/Computer Engineering, Computer Science, related field, or equivalent practical experience.
- 10 years of experience in silicon bring-up, functional validation, characterizing, and qualifying silicon.
- 3 years of experience in people management, developing employees.
- Experience in managing post-silicon validation team.

##### Preferred qualifications

- Experience with hardware prototyping, including hardware/software integration (e.g., pre-silicon use of emulation, software-based test, and diagnostics development).
- Experience with power characterization, and high speed interfaces such as Peripheral Component Interconnect Express (PCIe), Double Data Rate (DDR).
- Experience with lab equipment, automation frameworks, and board design.
- Experience with validation and debug of large multi-core SoCs, and knowledge of SoC boot flow.

##### About the job

Be part of a team that pushes boundaries, developing custom silicon solutions that power the future of Google's direct-to-consumer products. You'll contribute to the innovation behind products loved by millions worldwide. Your expertise will shape the next generation of hardware experiences, delivering unparalleled performance, efficiency, and integration.

The ML, Systems, and Cloud AI (MSCA) organization at Google designs, implements, and manages the hardware, software, machine learning, and systems infrastructure for all Google services (Search, YouTube, etc.) and Google Cloud. Our end users are Googlers, Cloud customers and the billions of people who use Google services around the world.

We prioritize security, efficiency, and reliability across everything we do - from developing our latest TPUs to running a global network, while driving towards shaping the future of hyperscale computing. Our global impact spans software and hardware, including Google Cloud’s Vertex AI, the leading AI platform for bringing Gemini models to enterprise customers.

##### Responsibilities

- Lead the Silicon Validation of a large complex System-on-a-Chip (SoC) from pre-silicon stages, through silicon bring-up to production.
- Manage a team of silicon validation engineers doing functional validation, debug, performance testing, and characterization.
- Lead the work with cross-functional teams and internal customers.
- Drive silicon debugs throughout the stages of the product lifecycle.

## 4. 본문 미수록 관련 공고 (목록만)

수록 상한(회사당 150건)을 넘어 본문 없이 목록만 남긴 관련 공고다. 우선순위는 한국 근무지 → 커널·드라이버·펌웨어·시스템SW·인터커넥트 → 런타임·컴파일러 → HW 순이었다.

| # | 포지션 | 분야 | 팀/조직 | 근무지 |
|---|---|---|---|---|
| 1 | [AI Methodology Design/CAD Engineer](https://www.google.com/about/careers/applications/jobs/results/73890970944316102-ai-methodology-design-cad-engineer) | DFT·PD·아날로그/PHY | - | Tel Aviv, Israel; Haifa, Israel |
| 2 | [ASIC CAD IP Engineer, Cloud TPU](https://www.google.com/about/careers/applications/jobs/results/122205676532310726-asic-cad-ip-engineer-cloud-tpu) | DFT·PD·아날로그/PHY | Cloud TPU / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 3 | [Advanced Package Design Engineer](https://www.google.com/about/careers/applications/jobs/results/116214695370597062-advanced-package-design-engineer) | DFT·PD·아날로그/PHY | AI and Infrastructure (AI2) | Taipei, Taiwan; Zhubei, Zhubei City, Hsinchu County, Taiwan |
| 4 | [CPU DFT Engineer](https://www.google.com/about/careers/applications/jobs/results/107915942381396678-cpu-dft-engineer) | DFT·PD·아날로그/PHY | - | Austin, TX, USA; Mountain View, CA, USA |
| 5 | [Chip Packaging Technologist](https://www.google.com/about/careers/applications/jobs/results/115680143740936902-chip-packaging-technologist) | DFT·PD·아날로그/PHY | AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 6 | [Circuit Design Engineer, Static Random Access Memory](https://www.google.com/about/careers/applications/jobs/results/75941436649808582-circuit-design-engineer-static-random-access-memory) | DFT·PD·아날로그/PHY | Static Random Access Memory / AI and Infrastructure (AI2) | Haifa, Israel; Tel Aviv, Israel |
| 7 | [Full Chip CAD Physical Design Engineer](https://www.google.com/about/careers/applications/jobs/results/124573991560979142-full-chip-cad-physical-design-engineer) | DFT·PD·아날로그/PHY | AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 8 | [Junior CAD Engineer, University Graduate, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/139608513574773446-junior-cad-engineer-university-graduate-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 9 | [Physical Design Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/121179689375933126-physical-design-engineer-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 10 | [Physical Design Lead, ASIC](https://www.google.com/about/careers/applications/jobs/results/90272568916746950-physical-design-lead-asic) | DFT·PD·아날로그/PHY | ASIC / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 11 | [Physical Design Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/120428317328188102-physical-design-lead-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 12 | [Physical Design Lead, TPU, ASIC](https://www.google.com/about/careers/applications/jobs/results/127897174993183430-physical-design-lead-tpu-asic) | DFT·PD·아날로그/PHY | ASIC / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 13 | [Physical Design Technical Lead, ASIC, TPU](https://www.google.com/about/careers/applications/jobs/results/80536235612742342-physical-design-technical-lead-asic-tpu) | DFT·PD·아날로그/PHY | TPU / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 14 | [Physical Designer Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/109288536619786950-physical-designer-engineer-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Haifa, Israel; Tel Aviv, Israel |
| 15 | [Power Delivery Design Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/111518849785832134-power-delivery-design-engineer-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / Technical Infrastructure | Tel Aviv, Israel; Haifa, Israel |
| 16 | [Senior Circuit Design Engineer, Static Random Access Memory, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/130002572256649926-senior-circuit-design-engineer-static-random-access-memory-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Haifa, Israel; Tel Aviv, Israel |
| 17 | [Senior DFT Design Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/122272064915546822-senior-dft-design-engineer-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 18 | [Senior DFT Design/Micro architect Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/75542028313600710-senior-dft-design-micro-architect-engineer-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 19 | [Senior Full-Custom Silicon Analog Design Engineer, Raxium](https://www.google.com/about/careers/applications/jobs/results/86292857588982470-senior-full-custom-silicon-analog-design-engineer-raxium) | DFT·PD·아날로그/PHY | Raxium | Fremont, CA, USA |
| 20 | [Senior Power Integrity Engineer, Platforms Infrastructure](https://www.google.com/about/careers/applications/jobs/results/98845338940383942-senior-power-integrity-engineer-platforms-infrastructure) | DFT·PD·아날로그/PHY | Platforms Infrastructure / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 21 | [Senior Signal Integrity Engineer, Platforms](https://www.google.com/about/careers/applications/jobs/results/97224772349240006-senior-signal-integrity-engineer-platforms) | DFT·PD·아날로그/PHY | Platforms / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 22 | [Senior Silicon DFT Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/123857074277753542-senior-silicon-dft-lead-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 23 | [Senior Silicon Physical Design Engineer](https://www.google.com/about/careers/applications/jobs/results/84084491705819846-senior-silicon-physical-design-engineer) | DFT·PD·아날로그/PHY | - | Bengaluru, Karnataka, India |
| 24 | [Senior Silicon Physical Design Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/108529857490494150-senior-silicon-physical-design-engineer-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 25 | [Senior SoC Power Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/107402195573318342-senior-soc-power-engineer-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / Platforms Infrastructure Engineering | Tel Aviv, Israel; Haifa, Israel |
| 26 | [Senior Static Timing Engineer](https://www.google.com/about/careers/applications/jobs/results/104358412380185286-senior-static-timing-engineer) | DFT·PD·아날로그/PHY | AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 27 | [Signal/Power Integrity Engineer, PhD Graduate](https://www.google.com/about/careers/applications/jobs/results/114836903953343174-signal-power-integrity-engineer-phd-graduate) | DFT·PD·아날로그/PHY | PhD Graduate | Haifa, Israel; Tel Aviv, Israel |
| 28 | [Silicon DFT Engineer, PhD, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/126075643661034182-silicon-dft-engineer-phd-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 29 | [SoC Silicon Top-Level Floorplan Engineer](https://www.google.com/about/careers/applications/jobs/results/96086151823008454-soc-silicon-top-level-floorplan-engineer) | DFT·PD·아날로그/PHY | AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 30 | [Staff ASIC Power Engineer, ML Accelerators](https://www.google.com/about/careers/applications/jobs/results/92874004838130374-staff-asic-power-engineer-ml-accelerators) | DFT·PD·아날로그/PHY | ML Accelerators / AI and Infrastructure (AI2) | Sunnyvale, CA, USA; Austin, TX, USA |
| 31 | [Staff CAD Engineer, Silicon Design, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/117584712628609734-staff-cad-engineer-silicon-design-google-cloud) | DFT·PD·아날로그/PHY | Google Cloud / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 32 | [Staff Hardware Engineer, TPU/CPU, Interconnect and Packaging](https://www.google.com/about/careers/applications/jobs/results/92770659335054022-staff-hardware-engineer-tpu-cpu-interconnect-and-packaging) | DFT·PD·아날로그/PHY | Interconnect and Packaging / AI and Infrastructure (AI2) | Taipei, Taiwan |
| 33 | [Staff Low Power Design Methodology and Optimization Engineer](https://www.google.com/about/careers/applications/jobs/results/119125059699647174-staff-low-power-design-methodology-and-optimization-engineer) | DFT·PD·아날로그/PHY | - | Austin, TX, USA |
| 34 | [Staff Signal Integrity Engineer, Platforms Infrastructure](https://www.google.com/about/careers/applications/jobs/results/94729719546553030-staff-signal-integrity-engineer-platforms-infrastructure) | DFT·PD·아날로그/PHY | Platforms Infrastructure / Platforms Infrastructure Engineering | Sunnyvale, CA, USA |
| 35 | [ASIC Design Verification Engineer, Machine Learning](https://www.google.com/about/careers/applications/jobs/results/132114948841972422-asic-design-verification-engineer-machine-learning) | 설계 검증(DV) | Machine Learning / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 36 | [ASIC Design Verification Engineer, Machine Learning](https://www.google.com/about/careers/applications/jobs/results/138578756510851782-asic-design-verification-engineer-machine-learning) | 설계 검증(DV) | Machine Learning / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 37 | [ASIC Design Verification Engineer, TPU, Chip Implementation and Infrastructure](https://www.google.com/about/careers/applications/jobs/results/91765900054536902-asic-design-verification-engineer-tpu-chip-implementation-and-infrastructure) | 설계 검증(DV) | Chip Implementation and Infrastructure / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 38 | [CPU Emulation Technical Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/78187140831158982-cpu-emulation-technical-lead-google-cloud) | 설계 검증(DV) | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 39 | [Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/97027899638325958-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 40 | [Design Verification Engineer, PhD, Early Career](https://www.google.com/about/careers/applications/jobs/results/111711283144729286-design-verification-engineer-phd-early-career) | 설계 검증(DV) | Early Career / Technical Infrastructure | Bengaluru, Karnataka, India |
| 41 | [Design Verification Engineer, TPU, Silicon, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/107622429685097158-design-verification-engineer-tpu-silicon-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 42 | [Design Verification Engineer, TPU, Silicon, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/100255484614714054-design-verification-engineer-tpu-silicon-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 43 | [Design Verification Infrastructure Engineer](https://www.google.com/about/careers/applications/jobs/results/105390410343293638-design-verification-infrastructure-engineer) | 설계 검증(DV) | - | Austin, TX, USA |
| 44 | [Design Verification SoC Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/110137122299486918-design-verification-soc-lead-google-cloud) | 설계 검증(DV) | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 45 | [Edge AI Verification Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/133031748266009286-edge-ai-verification-lead-google-cloud) | 설계 검증(DV) | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 46 | [IP Design Verification Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/103809821576176326-ip-design-verification-lead-google-cloud) | 설계 검증(DV) | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 47 | [Junior AI SoC Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/113098495807627974-junior-ai-soc-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 48 | [Lead CPU Design Verification Engineer, Silicon](https://www.google.com/about/careers/applications/jobs/results/102040401350664902-lead-cpu-design-verification-engineer-silicon) | 설계 검증(DV) | Silicon | Austin, TX, USA; Poughkeepsie, NY, USA; Mountain View, CA, USA |
| 49 | [Lead CPU Design Verification Engineer, gCPU](https://www.google.com/about/careers/applications/jobs/results/104348367525421766-lead-cpu-design-verification-engineer-gcpu) | 설계 검증(DV) | gCPU | Mountain View, CA, USA; Austin, TX, USA; Poughkeepsie, NY, USA |
| 50 | [Senior ASIC Cloud Design Verification Engineer](https://www.google.com/about/careers/applications/jobs/results/104727155723641542-senior-asic-cloud-design-verification-engineer) | 설계 검증(DV) | AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 51 | [Senior ASIC Design Verification Engineer, Google Cloud TPU](https://www.google.com/about/careers/applications/jobs/results/120146574721327814-senior-asic-design-verification-engineer-google-cloud-tpu) | 설계 검증(DV) | Google Cloud TPU / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 52 | [Senior ASIC Design Verification Engineer, Machine Learning](https://www.google.com/about/careers/applications/jobs/results/115207809007526598-senior-asic-design-verification-engineer-machine-learning) | 설계 검증(DV) | Machine Learning / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 53 | [Senior ASIC Design Verification Engineer, Machine Learning](https://www.google.com/about/careers/applications/jobs/results/96993644052914886-senior-asic-design-verification-engineer-machine-learning) | 설계 검증(DV) | Machine Learning / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 54 | [Senior CPU Design Verification Engineer](https://www.google.com/about/careers/applications/jobs/results/134174693824307910-senior-cpu-design-verification-engineer) | 설계 검증(DV) | - | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA; Poughkeepsie, NY, USA |
| 55 | [Senior CPU Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/128726810203431622-senior-cpu-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 56 | [Senior CPU Design Verification Engineer, Silicon](https://www.google.com/about/careers/applications/jobs/results/86401453689578182-senior-cpu-design-verification-engineer-silicon) | 설계 검증(DV) | Silicon | Mountain View, CA, USA |
| 57 | [Senior CPU Design Verification Engineer, gCPU](https://www.google.com/about/careers/applications/jobs/results/82903264030270150-senior-cpu-design-verification-engineer-gcpu) | 설계 검증(DV) | gCPU | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA |
| 58 | [Senior DDR Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/137174058465665734-senior-ddr-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 59 | [Senior Design Verification Engineer, Cloud TPU](https://www.google.com/about/careers/applications/jobs/results/118489129661932230-senior-design-verification-engineer-cloud-tpu) | 설계 검증(DV) | Cloud TPU / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 60 | [Senior Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/83132208335725254-senior-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 61 | [Senior Design Verification Engineer, MicroLED/VR](https://www.google.com/about/careers/applications/jobs/results/77980356409467590-senior-design-verification-engineer-microled-vr) | 설계 검증(DV) | MicroLED/VR | Bengaluru, Karnataka, India |
| 62 | [Senior Design Verification Engineer, TPU Compute](https://www.google.com/about/careers/applications/jobs/results/78806085346960070-senior-design-verification-engineer-tpu-compute) | 설계 검증(DV) | TPU Compute / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 63 | [Senior Design Verification Engineer, gCPU](https://www.google.com/about/careers/applications/jobs/results/75979192633565894-senior-design-verification-engineer-gcpu) | 설계 검증(DV) | gCPU | Austin, TX, USA; Mountain View, CA, USA; Portland, OR, USA |
| 64 | [Senior Design Verification Engineer, gCPU](https://www.google.com/about/careers/applications/jobs/results/139403319364723398-senior-design-verification-engineer-gcpu) | 설계 검증(DV) | gCPU | Austin, TX, USA |
| 65 | [Senior Edge-AI SoC Formal Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/121649749924160198-senior-edge-ai-soc-formal-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 66 | [Senior Formal Verification Engineer, CPU](https://www.google.com/about/careers/applications/jobs/results/113837577001149126-senior-formal-verification-engineer-cpu) | 설계 검증(DV) | CPU | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA |
| 67 | [Senior IP Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/141675067154014918-senior-ip-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 68 | [Senior IP/Sub System Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/103687702771049158-senior-ip-sub-system-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 69 | [Senior Silicon Design Verification Engineer](https://www.google.com/about/careers/applications/jobs/results/81788587946713798-senior-silicon-design-verification-engineer) | 설계 검증(DV) | - | Mountain View, CA, USA |
| 70 | [Senior Silicon Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/104718674236973766-senior-silicon-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 71 | [Senior Silicon Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/94896832429073094-senior-silicon-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 72 | [Senior Silicon Design Verification Engineer, YouTube Video Accelerators](https://www.google.com/about/careers/applications/jobs/results/136593860997325510-senior-silicon-design-verification-engineer-youtube-video-accelerators) | 설계 검증(DV) | YouTube Video Accelerators | Mountain View, CA, USA |
| 73 | [Senior SoC Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/134264363077771974-senior-soc-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 74 | [Senior SoC Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/135307702338233030-senior-soc-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 75 | [Senior SoC Formal Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/101074236646269638-senior-soc-formal-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 76 | [Senior Staff CPU Design Verification Lead](https://www.google.com/about/careers/applications/jobs/results/106758406819193542-senior-staff-cpu-design-verification-lead) | 설계 검증(DV) | - | Austin, TX, USA; Mountain View, CA, USA; Poughkeepsie, NY, USA |
| 77 | [SoC Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/87842270262239942-soc-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 78 | [SoC Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/97252656619102918-soc-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 79 | [SoC Edge-AI Design Verification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/121849298399699654-soc-edge-ai-design-verification-engineer-google-cloud) | 설계 검증(DV) | Google Cloud / AI and Infrastructure (AI2) | Haifa, Israel; Tel Aviv, Israel |
| 80 | [ASIC Design Verification Manager, TPU Compute](https://www.google.com/about/careers/applications/jobs/results/96216588906046150-asic-design-verification-manager-tpu-compute) | 엔지니어링 매니저 | TPU Compute / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 81 | [Director, Platforms System Development Site Lead, GCP](https://www.google.com/about/careers/applications/jobs/results/80661737778356934-director-platforms-system-development-site-lead-gcp) | 엔지니어링 매니저 | GCP / Technical Infrastructure | Taipei, Taiwan |
| 82 | [Engineering Manager, Persistent Disk](https://www.google.com/about/careers/applications/jobs/results/98690429939000006-engineering-manager-persistent-disk) | 엔지니어링 매니저 | Persistent Disk / Google Cloud | Bengaluru, Karnataka, India |
| 83 | [Physical Design Manager, AI and Infrastructure](https://www.google.com/about/careers/applications/jobs/results/76000973486465734-physical-design-manager-ai-and-infrastructure) | 엔지니어링 매니저 | AI and Infrastructure / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 84 | [Physical Design Manager, Silicon](https://www.google.com/about/careers/applications/jobs/results/101616256150315718-physical-design-manager-silicon) | 엔지니어링 매니저 | Silicon | Mountain View, CA, USA |
| 85 | [Senior Manager, Fleet Hardware Engineering, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/141300826252419782-senior-manager-fleet-hardware-engineering-google-cloud) | 엔지니어링 매니저 | Google Cloud / Platforms Infrastructure Engineering | Sunnyvale, CA, USA |
| 86 | [Silicon Engineering Manager, EMIR and Power Grid, AI/ML](https://www.google.com/about/careers/applications/jobs/results/127906283545076422-silicon-engineering-manager-emir-and-power-grid-ai-ml) | 엔지니어링 매니저 | AI/ML / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 87 | [Staff Electrical Engineering Manager](https://www.google.com/about/careers/applications/jobs/results/80687713740563142-staff-electrical-engineering-manager) | 엔지니어링 매니저 | - | Mountain View, CA, USA |
| 88 | [ASIC Design Engineer, Cloud TPU](https://www.google.com/about/careers/applications/jobs/results/124040766807777990-asic-design-engineer-cloud-tpu) | RTL·IP 설계 | Cloud TPU / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 89 | [CPU RTL Design Engineer](https://www.google.com/about/careers/applications/jobs/results/119574894173135558-cpu-rtl-design-engineer) | RTL·IP 설계 | - | New Taipei, Banqiao District, New Taipei City, Taiwan; Zhubei, Zhubei City, Hsinchu County, Taiwan |
| 90 | [CPU RTL Design Engineer](https://www.google.com/about/careers/applications/jobs/results/93191764772299462-cpu-rtl-design-engineer) | RTL·IP 설계 | - | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA |
| 91 | [CPU RTL Design Engineer, Datapath and Execution Units](https://www.google.com/about/careers/applications/jobs/results/111756344297431750-cpu-rtl-design-engineer-datapath-and-execution-units) | RTL·IP 설계 | Datapath and Execution Units | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA; Poughkeepsie, NY, USA |
| 92 | [Hardware/Silicon Engineering PhD Intern, 2027](https://www.google.com/about/careers/applications/jobs/results/133355062935069382-hardware-silicon-engineering-phd-intern-2027) | RTL·IP 설계 | 2027 / Google Cloud | Tel Aviv, Israel |
| 93 | [RTL Design Technical Lead, Servers, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/133853738602242758-rtl-design-technical-lead-servers-google-cloud) | RTL·IP 설계 | Google Cloud | Tel Aviv, Israel; Haifa, Israel |
| 94 | [Senior CPU RTL Design Engineer, Subsystem](https://www.google.com/about/careers/applications/jobs/results/96682851629441734-senior-cpu-rtl-design-engineer-subsystem) | RTL·IP 설계 | Subsystem | New Taipei, Banqiao District, New Taipei City, Taiwan; Zhubei, Zhubei City, Hsinchu County, Taiwan |
| 95 | [Senior CPU RTL Engineer, Silicon](https://www.google.com/about/careers/applications/jobs/results/101318194009907910-senior-cpu-rtl-engineer-silicon) | RTL·IP 설계 | Silicon | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA |
| 96 | [Senior CPU RTL Engineer, gCPU](https://www.google.com/about/careers/applications/jobs/results/134860479842394822-senior-cpu-rtl-engineer-gcpu) | RTL·IP 설계 | gCPU | Mountain View, CA, USA; Austin, TX, USA; Portland, OR, USA; Poughkeepsie, NY, USA |
| 97 | [Senior Research Engineer, AI Assisted Chip Design, DeepMind](https://www.google.com/about/careers/applications/jobs/results/98309173208326854-senior-research-engineer-ai-assisted-chip-design-deepmind) | RTL·IP 설계 | DeepMind / Google DeepMind | Mountain View, CA, USA |
| 98 | [Senior Research Engineer, Formal Solvers and AI Chip Design](https://www.google.com/about/careers/applications/jobs/results/84195066712597190-senior-research-engineer-formal-solvers-and-ai-chip-design) | RTL·IP 설계 | Formal Solvers and AI Chip Design | Zürich, Switzerland |
| 99 | [Senior Silicon Security Engineer](https://www.google.com/about/careers/applications/jobs/results/96432754610053830-senior-silicon-security-engineer) | RTL·IP 설계 | AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 100 | [Senior SoC RTL Design Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/105909334734447302-senior-soc-rtl-design-engineer-google-cloud) | RTL·IP 설계 | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 101 | [Senior Staff CPU Cache Subsystem Design Engineer](https://www.google.com/about/careers/applications/jobs/results/107911596948234950-senior-staff-cpu-cache-subsystem-design-engineer) | RTL·IP 설계 | - | Austin, TX, USA; Mountain View, CA, USA; Portland, OR, USA; Poughkeepsie, NY, USA |
| 102 | [Silicon Engineering Intern, 2027](https://www.google.com/about/careers/applications/jobs/results/94500213674123974-silicon-engineering-intern-2027) | RTL·IP 설계 | 2027 | New Taipei, Banqiao District, New Taipei City, Taiwan |
| 103 | [Silicon Engineering Intern, PhD, Summer 2027](https://www.google.com/about/careers/applications/jobs/results/109375266236572358-silicon-engineering-intern-phd-summer-2027) | RTL·IP 설계 | Summer 2027 | Bengaluru, Karnataka, India; Hyderabad, Telangana, India |
| 104 | [Silicon Generalist](https://www.google.com/about/careers/applications/jobs/results/94761446469968582-silicon-generalist) | RTL·IP 설계 | Google Cloud | Sunnyvale, CA, USA |
| 105 | [Silicon Platform Design Lead](https://www.google.com/about/careers/applications/jobs/results/132507977004262086-silicon-platform-design-lead) | RTL·IP 설계 | - | Bengaluru, Karnataka, India |
| 106 | [Silicon RTL Design Engineer, PhD, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/74838312686101190-silicon-rtl-design-engineer-phd-google-cloud) | RTL·IP 설계 | Google Cloud / AI and Infrastructure (AI2) | Bengaluru, Karnataka, India |
| 107 | [Silicon SoC Integration Design Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/91064781003203270-silicon-soc-integration-design-lead-google-cloud) | RTL·IP 설계 | Google Cloud / Technical Infrastructure | Bengaluru, Karnataka, India |
| 108 | [SoC Test Automation and Infrastructure Lead, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/140935063616266950-soc-test-automation-and-infrastructure-lead-google-cloud) | RTL·IP 설계 | Google Cloud / AI and Infrastructure (AI2) | Tel Aviv, Israel; Haifa, Israel |
| 109 | [Staff CPU RTL Engineer, Silicon](https://www.google.com/about/careers/applications/jobs/results/134971626079822534-staff-cpu-rtl-engineer-silicon) | RTL·IP 설계 | Silicon | Austin, TX, USA; Mountain View, CA, USA; Portland, OR, USA |
| 110 | [TPU Hardware Design Engineer, Cloud](https://www.google.com/about/careers/applications/jobs/results/137519519865152198-tpu-hardware-design-engineer-cloud) | RTL·IP 설계 | Cloud / AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
| 111 | [TPU RTL Design Engineer](https://www.google.com/about/careers/applications/jobs/results/142317269991465670-tpu-rtl-design-engineer) | RTL·IP 설계 | AI and Infrastructure (AI2) | Sunnyvale, CA, USA |
