# xAI (SpaceXSI) — AI 가속기·시스템 스택 관련 공개 JD 추출

- **출처(공식 채용 페이지)**: https://x.ai/careers (403) → https://spacexsi.com/careers
- **데이터 소스**: SpaceX Greenhouse 공개 API 중 Program=SpaceXSI 태그 공고
- **확인 날짜**: 2026-12-13
- **본문 수록 공고**: 18건
- **회사·조직 메모**: 2026년 현재 xAI 채용은 "SpaceXSI"라는 이름으로 SpaceX Greenhouse 보드에서 운영된다(x.ai/robots.txt → spacexsi.com 사이트맵 → careers 페이지의 공고 링크가 전부 boards.greenhouse.io/spacex). 실리콘·컴파일러·펌웨어 설계 공고는 없고 GPU 클러스터 시스템SW가 중심. 한국 근무지 없음.
- **범위·추출 방법**: SpaceXSI 태그 383건 중 28건 포함 → 지역 중복을 합쳐 18건 전부 본문 수록. 데이터센터 전기·기계·시설, 일반 클라우드 인프라(Kubernetes/Envoy), 모델 품질 직무는 제외. 공통 문구 처리는 SpaceX와 같다.
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로다. 같은 회사 공고의 40% 이상에 글자 그대로 반복되는 섹션(회사 소개·EEO·복리후생 등)만 §1에 한 번 싣고 각 공고에서는 생략했다.
- 관련 문서: [[README]] (빅테크 인덱스), 한국 NPU 회사 JD는 [[npu-company-jd/README]], 레이어별 공통 요구는 [[common-stack-requirements]]

## 1. 공통 안내 (여러 공고에 동일하게 반복되는 섹션)

> 아래 섹션은 18/18개 공고에 동일하게 포함됨

SpaceXSI is building Super Intelligence to help humanity understand the universe. Our teams are building the full Super Intelligence stack: from our Colossus supercomputers, to Grok models, to our suite of applications, including Grok Bot, Grok Build, Grok Imagine, Grok Voice, and X. We're creating a powerful flywheel where more compute trains better models, better models power more useful products, and what we learn from people using those products shapes what we build next.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [Software Engineer, Linux Kernel](https://boards.greenhouse.io/spacex/jobs/8946077002?gh_jid=8946077002) | 커널·디바이스 드라이버·가상화 | ML and Data Infra | 1+ years of hands-on systems programming experience in C or C++ | Seattle, WA; Palo Alto, CA | S |
| 2 | [Sr. Software Engineer, Linux Kernel](https://boards.greenhouse.io/spacex/jobs/8946099002?gh_jid=8946099002) | 커널·디바이스 드라이버·가상화 | ML and Data Infra | 5+ years of hands-on systems programming experience in C or C++ | Seattle, WA; Palo Alto, CA | S |
| 3 | [Infrastructure Security Engineer, Bare Metal & Platform](https://boards.greenhouse.io/spacex/jobs/8946185002?gh_jid=8946185002) | 시스템SW·플랫폼SW | Security Engineering | 3+ years of experience in infrastructure security, platform security, or other hands-on security roles | Austin, TX; New York City, NY; Palo Alto, CA; Seattle, WA | A |
| 4 | [Sr. Software Engineer, Platform Infrastructure](https://boards.greenhouse.io/spacex/jobs/8946103002?gh_jid=8946103002) | 시스템SW·플랫폼SW | ML and Data Infra | 5+ years of systems programming experience in C, C++, or Rust | Palo Alto, CA | A |
| 5 | [Sr. Software Engineer, Real-Time Storage](https://boards.greenhouse.io/spacex/jobs/8946235002?gh_jid=8946235002) | 시스템SW·플랫폼SW | ML and Data Infra | Bachelor's degree, or 5+ years of experience in software development building storage systems or databases in lieu of a degree | Palo Alto, CA | S |
| 6 | [Software Engineer, Network (C++)](https://boards.greenhouse.io/spacex/jobs/8946079002?gh_jid=8946079002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | ML and Data Infra | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree | Palo Alto, CA; Seattle, WA | A |
| 7 | [Software Engineer, Network Software & Services](https://boards.greenhouse.io/spacex/jobs/8946101002?gh_jid=8946101002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | 3+ years of professional experience in software engineering, building and operating network software, services, or infrastructure (e | Palo Alto, CA; Memphis, TN | A |
| 8 | [Sr. Network Engineer, High-Speed Interconnects (ML Infrastructure)](https://boards.greenhouse.io/spacex/jobs/8946224002?gh_jid=8946224002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | ML and Data Infra | 5+ years of experience in designing, deploying and operating high-speed copper, and optical interconnects | Palo Alto, CA | A |
| 9 | [Software Engineer, Kernels/CUDA (C++)](https://boards.greenhouse.io/spacex/jobs/8946226002?gh_jid=8946226002) | 런타임·SDK·연산커널 | SI - Software Engineering | 1+ years of experience with low-level system programming in C/C++ | Palo Alto, CA; Seattle, WA | B |
| 10 | [Sr. Software Engineer, Kernels/CUDA (C++)](https://boards.greenhouse.io/spacex/jobs/8946231002?gh_jid=8946231002) | 런타임·SDK·연산커널 | ML and Data Infra | 5+ years of experience with low-level system programming in C/C++ | Palo Alto, CA | B |
| 11 | [Model Engineer, RL Inference](https://boards.greenhouse.io/spacex/jobs/8946296002?gh_jid=8946296002) | ML 시스템 성능·인프라 | Modeling - Model Factory & Code Post-training | 명시 없음 | Palo Alto, CA | B |
| 12 | [Model Engineer, RL Training Framework](https://boards.greenhouse.io/spacex/jobs/8946298002?gh_jid=8946298002) | ML 시스템 성능·인프라 | Modeling - Model Factory & Code Post-training | 명시 없음 | Palo Alto, CA | B |
| 13 | [Software Engineer, Super Intelligence](https://boards.greenhouse.io/spacex/jobs/8959567002?gh_jid=8959567002) | ML 시스템 성능·인프라 | SI - Software Engineering | 2+ years of systems or ML programming experience | Palo Alto, CA | B |
| 14 | [Software Engineer, Training/Inference (C++)](https://boards.greenhouse.io/spacex/jobs/8946228002?gh_jid=8946228002) | ML 시스템 성능·인프라 | SI - Software Engineering | 1+ years of experience with low-level system programming experience in C/C++ or Rust | Palo Alto, CA; Seattle, WA | B |
| 15 | [Sr. ML Infrastructure Engineer](https://boards.greenhouse.io/spacex/jobs/8946087002?gh_jid=8946087002) | ML 시스템 성능·인프라 | ML and Data Infra | 5+ years of industry experience working with high traffic or large-scale production environments, distributed systems, GPU infrastructure, and/or deep learni... | Palo Alto, CA | B |
| 16 | [Sr. Model Engineer, RL Inference](https://boards.greenhouse.io/spacex/jobs/8968122002?gh_jid=8968122002) | ML 시스템 성능·인프라 | Modeling - Model Factory & Code Post-training | 명시 없음 | Palo Alto, CA | B |
| 17 | [Sr. Model Engineer, RL Training Framework](https://boards.greenhouse.io/spacex/jobs/8968124002?gh_jid=8968124002) | ML 시스템 성능·인프라 | Modeling - Model Factory & Code Post-training | 명시 없음 | Palo Alto, CA | B |
| 18 | [Sr. Software Engineer, Training/Inference (C++)](https://boards.greenhouse.io/spacex/jobs/8946233002?gh_jid=8946233002) | ML 시스템 성능·인프라 | ML and Data Infra | 5+ years of experience with low-level system programming experience in C/C++ or Rust | Palo Alto, CA; Seattle, WA | B |

관심매칭: S = 커널/드라이버/PCIe·NVMe/가상화/부트·스토리지 축과 직접 일치, A = 펌웨어·시스템SW·인터커넥트로 인접, B = 검증·런타임·성능 인프라로 진입 가능. 자동 규칙이며 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 Software Engineer, Linux Kernel

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Software Engineer, Linux Kernel |
| 팀/조직 | ML and Data Infra |
| 근무지 | Seattle, WA; Palo Alto, CA |
| 경력 요건 | 1+ years of hands-on systems programming experience in C or C++ |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946077002?gh_jid=8946077002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946077002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, LINUX KERNEL**

At SpaceXSI, we design, build, and operate the largest AI supercomputers in the world, from the ground up. As a member of the Platform Core team, you will be responsible for the lowest layers of the software stack on the devices setting the pace for how fast we can push the frontier of AI. Our team’s software interfaces directly with the core hardware of the supercomputer and its network fabric. Our mission is to expose the full capability of that hardware — limited only by physics — to the rest of the stack, all while retaining the smallest, most robust footprint possible.

##### RESPONSIBILITIES

- Build and maintain the lean, high-reliability Linux-based operating system that underpins our supercomputer network fabric
- Write (or rewrite) high-performance device drivers to extract the maximum physical capability from our network and compute hardware
- Manage deployment, operation, and debugging of our platform in production, including: rigorous resolution and root-causing of anomalies to ensure the system is constantly improving in reliability and developing and constantly improving our tools for observability and configuration management
- Collaborate with our hardware teams and external partners to design the next generation of supercomputer hardware – and then bring up our OS and software stack on it

##### BASIC QUALIFICATIONS

- 1+ years of hands-on systems programming experience in C or C++

##### PREFERRED SKILLS AND EXPERIENCE

- Strong operating systems fundamentals (scheduling, memory management, I/O) — you must be able to articulate in extreme detail how a computer works, from the hardware all the way up to high-level applications
- Understanding of computer networking, both in the host (OS stack) as well as common network devices like switches and routers
- Excellent written and verbal communication skills
- Deep knowledge of the Linux kernel and its networking stack — transferable experience with another production-grade kernel is okay, too!
- Proficiency with debugging tools spanning kernel, network, and userspace (e.g., ftrace, perf, Wireshark/tcpdump, eBPF, gdb, and more)
- Experience bringing up new hardware from scratch — you have flashed bare-metal software on a microcontroller with JTAG, or bootstrapped a Linux kernel and rootfs on new hardware
- Demonstrated track record of developing and optimizing device/peripheral drivers — ideally for high-speed interfaces, or with advanced considerations like DMA and cache coherency
- Understanding of major peripheral hardware interface standards (Ethernet, PCIe, I2C, SPI, etc.) — you can critically review a schematic, and debug these interfaces if needed
- Experience with product security, OS/system hardening, and secure boot schemes

### 3.2 Sr. Software Engineer, Linux Kernel

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Software Engineer, Linux Kernel |
| 팀/조직 | ML and Data Infra |
| 근무지 | Seattle, WA; Palo Alto, CA |
| 경력 요건 | 5+ years of hands-on systems programming experience in C or C++ |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946099002?gh_jid=8946099002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946099002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, LINUX KERNEL**

At SpaceXSI, we design, build, and operate the largest AI supercomputers in the world, from the ground up. As a member of the Platform Core team, you will be responsible for the lowest layers of the software stack on the devices setting the pace for how fast we can push the frontier of AI. Our team’s software interfaces directly with the core hardware of the supercomputer and its network fabric. Our mission is to expose the full capability of that hardware — limited only by physics — to the rest of the stack, all while retaining the smallest, most robust footprint possible.

##### RESPONSIBILITIES

- Build and maintain the lean, high-reliability Linux-based operating system that underpins our supercomputer network fabric
- Write (or rewrite) high-performance device drivers to extract the maximum physical capability from our network and compute hardware
- Manage deployment, operation, and debugging of our platform in production, including: rigorous resolution and root-causing of anomalies to ensure the system is constantly improving in reliability and developing and constantly improving our tools for observability and configuration management
- Collaborate with our hardware teams and external partners to design the next generation of supercomputer hardware – and then bring up our OS and software stack on it

##### BASIC QUALIFICATIONS

- 5+ years of hands-on systems programming experience in C or C++

##### PREFERRED SKILLS AND EXPERIENCE

- Strong operating systems fundamentals (scheduling, memory management, I/O) — you must be able to articulate in extreme detail how a computer works, from the hardware all the way up to high-level applications
- Understanding of computer networking, both in the host (OS stack) as well as common network devices like switches and routers
- Excellent written and verbal communication skills
- Deep knowledge of the Linux kernel and its networking stack — transferable experience with another production-grade kernel is okay, too!
- Proficiency with debugging tools spanning kernel, network, and userspace (e.g., ftrace, perf, Wireshark/tcpdump, eBPF, gdb, and more)
- Experience bringing up new hardware from scratch — you have flashed bare-metal software on a microcontroller with JTAG, or bootstrapped a Linux kernel and rootfs on new hardware
- Demonstrated track record of developing and optimizing device/peripheral drivers — ideally for high-speed interfaces, or with advanced considerations like DMA and cache coherency
- Understanding of major peripheral hardware interface standards (Ethernet, PCIe, I2C, SPI, etc.) — you can critically review a schematic, and debug these interfaces if needed
- Experience with product security, OS/system hardening, and secure boot schemes

### 3.3 Infrastructure Security Engineer, Bare Metal & Platform

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Infrastructure Security Engineer, Bare Metal & Platform |
| 팀/조직 | Security Engineering |
| 근무지 | Austin, TX; New York City, NY; Palo Alto, CA; Seattle, WA |
| 경력 요건 | 3+ years of experience in infrastructure security, platform security, or other hands-on security roles |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946185002?gh_jid=8946185002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946185002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**INFRASTRUCTURE SECURITY ENGINEER, BARE METAL & PLATFORM**

We are seeking a hands-on Infrastructure Security Engineer to build and secure SpaceXSI's infrastructure from the bare-metal layer up through the platform and application stack. In this role, you will design, implement, and harden physical and private-cloud foundations—servers, networks, identity, and orchestration—and carry that security posture into containers, automation, and hybrid connectivity with public cloud.

This role focuses on securing critical infrastructure spanning data centers, colo, and hybrid environments, with work that may span platforms such as SpaceXSI, X Social, X Money, and related systems. You’ll operate with an automation-first mindset: building secure foundations at the metal and OS layer, hardening platforms at scale, and partnering closely with engineering so security is embedded in how we build and run systems—not bolted on after the fact.

##### RESPONSIBILITIES

- Design and implement secure bare-metal and private-cloud architectures (servers, storage, out-of-band management, BIOS/UEFI/BMC firmware posture)
- Harden physical and virtual fleets: OS baselines (Linux/Windows), CIS benchmarks, patch and vulnerability management, and secure boot / measured boot where applicable
- Hands-on firmware, BMC/iDRAC/iLO, PXE/Kickstart provisioning, and hardware lifecycle security
- Build and secure network foundations: segmentation, load balancers, DNS, PKI, NAC, and IDS/IPS on real hardware
- Own hybrid connectivity between on-premises and cloud (site-to-site VPN, Direct Connect / Interconnect / ExpressRoute, SD-WAN, zero-trust access)
- Manage identities and privileged access across Active Directory / LDAP / Kerberos and cloud IAM (federation, SAML/OIDC, PAM)
- Assist with security assessments and audits of physical, on-premises, and hybrid infrastructure
- Monitor and remediate infrastructure to comply with regulations and best practices (e.g., PCI, NIST CSF, GDPR, HIPAA)
- Design and implement secure container and Kubernetes standards on bare metal and private cloud (not only managed EKS/GKE/AKS), including RBAC, network policy, and secrets
- Develop and maintain Infrastructure as Code and configuration management—especially Puppet—with embedded security controls for physical and virtual fleets
- Collaborate with development teams so security best practices are integrated into CI/CD pipelines
- Secure and enhance CI/CD pipelines; integrate and maintain code and image scanning platforms
- Monitor and respond to security events and incidents spanning bare metal, network devices, hosts, and hybrid cloud
- Maintain SIEM data pipelines that ingest on-premises network, host, and cloud telemetry for reliable alerting
- Build, deploy, and maintain security operations infrastructure using Python, Terraform, and Puppet
- Develop dashboards and alerts from security metrics across physical and platform layers
- Develop and maintain infrastructure security policies, standards, and procedures from metal through platform
- Own security projects end to end: identify issues and implement solutions
- Stay current with emerging threats and mitigations for bare-metal, firmware, network, and hybrid-cloud infrastructure

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, cybersecurity, or other scientific discipline
- 3+ years of experience in infrastructure security, platform security, or other hands-on security roles
- Experience securing bare-metal, data-center, or private-cloud environments (not cloud-only resumes)
- Experience securing AI/ML and GPU workloads on bare metal or hybrid infrastructure

##### PREFERRED SKILLS AND EXPERIENCE

- Hands-on experience with firmware, BMC/iDRAC/iLO, PXE/Kickstart provisioning, and hardware lifecycle security
- Strong proficiency with Puppet for configuration management and fleet hardening in production
- Strong understanding of network security concepts and protocols, including hands-on work with firewalls, segmentation, and hybrid connectivity
- Experience with hybrid identity (AD/LDAP or similar) integrated or federated with cloud IAM
- Experience with Infrastructure as Code (e.g., Terraform) applied to physical or VM fleets
- Experience with languages (e.g., Python, Bash and Golang) for automation and tool development
- Familiarity with containerization and Kubernetes security implications, including on-premises or bare-metal clusters
- Familiarity with regulatory compliance requirements (e.g., GDPR, HIPAA, PCI DSS, NIST CSF)
- Experience in banking, money transmission, P2P payments, or similarly regulated financial platforms
- Proactive mindset with strong ownership, critical thinking, and problem-solving skills
- Deep expertise operating and securing physical server fleets, colo, or private cloud (VMware, OpenStack, Proxmox, Nutanix, or similar)
- Relevant security certifications (e.g., CCSP, CSSK, OSCP, network or cloud security specialty)
- Strong proficiency with Python and Terraform on production fleets
- Deep expertise in Kubernetes and container security on bare metal or private cloud
- Experience with multi-cloud and cloud-to-on-prem security
- Knowledge of CI/CD best practices and tools; hands-on GitHub Actions or equivalent
- Experience with observability and security operations tooling (e.g., Prometheus, Grafana, CloudWatch, Karma; SIEM platforms such as Wazuh)
- Experience building custom security tools or integrations
- Interest in leveraging AI for infrastructure security monitoring and automation
- Contributions to open-source infrastructure or security projects

##### ADDITIONAL REQUIREMENTS

- Located in the SF Bay Area, Austin, New York, Palo Alto, or Seattle, or willing to relocate to a US office

### 3.4 Sr. Software Engineer, Platform Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Software Engineer, Platform Infrastructure |
| 팀/조직 | ML and Data Infra |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 5+ years of systems programming experience in C, C++, or Rust |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946103002?gh_jid=8946103002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946103002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, PLATFORM INFRASTRUCTURE**

##### RESPONSIBILITIES

- Design, build, and implement a large-scale distributed system that powers one of the world's largest supercomputing clusters
- Dive into the low-level stack to profile, debug, and optimize performance across diverse systems, including GPUs, Linux kernel, networking, and filesystems, to achieve peak efficiency
- Collaborate on hardware, software, and algorithm co-design to push the boundaries of AI training
- Maintain and innovate on our codebase to ensure scalability and reliability
- Develop tools to enhance team productivity and streamline workflows

##### BASIC QUALIFICATIONS

- 5+ years of systems programming experience in C, C++, or Rust
- Experience with Kubernetes (K8s), including cluster architecture, pod lifecycle, networking (CNI), storage (CSI), service mesh, and production-grade operations

##### PREFERRED SKILLS AND EXPERIENCE

- Computer systems fundamentals with a grasp of how computers execute code from transistors to high-level applications
- Collaborate in a fast-paced, open environment to design and foundational systems
- Strong debugging skills across the full stack — from kernel and OS up through container orchestration layers
- Deep knowledge of operating systems internals (process scheduling, memory management, file systems, and synchronization primitives)
- Proficiency in performance analysis, profiling, and low-level optimization techniques
- Solid understanding of computer networks and the TCP/IP stack
- Experience working with Linux kernel concepts or systems-level debugging tools (e.g., perf, gdb, strace, Wireshark)
- Proficiency deploying and managing workloads using Kubernetes manifests, Helm, Operators, and GitOps workflows
- Solid understanding of containerization technologies (Docker, containerd, crio) and their interaction with the Linux kernel
- Experience with observability and monitoring in distributed systems (Prometheus, Grafana, VictoriaMetrics, OpenTelemetry, or similar)

### 3.5 Sr. Software Engineer, Real-Time Storage

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Software Engineer, Real-Time Storage |
| 팀/조직 | ML and Data Infra |
| 근무지 | Palo Alto, CA |
| 경력 요건 | Bachelor's degree, or 5+ years of experience in software development building storage systems or databases in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946235002?gh_jid=8946235002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946235002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, REAL-TIME STORAGE**

We’re looking for exceptional storage & database engineers who want to join us on a new project to deeply integrate SpaceXSI's advanced AI infrastructure into a platform used by around 600 million users every month. We’re building a new storage tier that powers training, inference, recommendations, and real-time data extraction.

We build and operate an exabyte-scale S3-compatible object store, a multi-tenant transactional key/value store that serves 100s of millions requests per second, a caching tier that serves billions of requests per second, scalable vector database that powers our recommendation systems, and a few other specialized databases serving hundreds of millions requests per second.

##### RESPONSIBILITIES

- Design, build, and launch to production new features and improvements aimed at unifying common components across the storage systems
- Dive into performance issues and work with customers and deliver solutions to cater to customers’ latency, availability and data durability requirements
- Lead and drive incident responses and recovery with your peers
- Review and contribute to incident postmortems and hold a high bar for the same
- Work in a collaborative environment and up-level your peers by doing mentoring and code and design reviews
- Develop new skills and learn on the job as we navigate new technology spaces
- Ground your decisions with data and reasoning and adapt to new information to make informed choices

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or technical discipline; OR 5+ years of experience in software development building storage systems or databases in lieu of a degree
- Experience with high-performance C++, Rust, or JVM-based languages

##### PREFERRED SKILLS AND EXPERIENCE

- 7+ years of experience in software development building storage systems or databases
- Obsessed with reliability, performance, and quality
- Expertise in building, running, and operating scalable and resilient distributed systems

### 3.6 Software Engineer, Network (C++)

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Software Engineer, Network (C++) |
| 팀/조직 | ML and Data Infra |
| 근무지 | Palo Alto, CA; Seattle, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946079002?gh_jid=8946079002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946079002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, NETWORK (C++)**

At SpaceXSI, we design, build, and operate Colossus from the ground up. This includes the massive GPU clusters, high-speed interconnect fabric, and the software that makes it all work at unprecedented scale. Colossus powers Grok and our frontier AI models with a custom, high-performance datacenter network that delivers ultra-low latency and massive bandwidth across hundreds of thousands of GPUs.

As a Software Engineer on the Colossus Networking team, you will develop the core networking software that maximizes the performance and reliability of our datacenter fabric. Your work will directly impact training efficiency, model convergence, and the speed at which we can push the frontier of AI.

Our engineers own the full lifecycle of their software — from design and implementation to deployment, monitoring, and iteration based on real-world performance at scale. You will solve hard problems in distributed systems, high-performance networking, and real-time control of one of the largest AI supercomputers on Earth.

##### RESPONSIBILITIES

- Develop routing and traffic-engineering algorithms for the Colossus high-performance datacenter network
- Develop highly reliable, real-time software designed to run on the switches that form the backbone of our low-latency, high-bandwidth AI training fabric
- Participate in and lead architecture, design, and code reviews
- Develop prototypes and run experiments to validate key design decisions at both small and full-cluster scale
- Build tools for software development, deployment, data analysis, visualization, and testing across virtualized environments, hardware-in-the-loop setups, and live production clusters
- Deploy reliable software updates through continuous integration and release systems with rigorous testing and monitoring

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or technical discipline; OR 2+ years of professional software development experience in lieu of a degree
- Development experience in C or C++

##### PREFERRED SKILLS AND EXPERIENCE

- Strong professional experience writing high-performance C/C++ in production environments
- Experience developing, debugging, and deploying software that runs at scale in real-world systems
- Deep knowledge of networking protocols (UDP, TCP/IP, RDMA, etc.), distributed systems, and large-scale datacenter fabrics
- Background in real-time systems, high-performance computing, low-latency networking, or resource-constrained environments
- Creative problem-solving ability with exceptional analytical skills and strong engineering fundamentals
- Excellent written and verbal communication skills
- Ability to thrive in a fast-paced, dynamic environment with evolving requirements
- Experience with security considerations in large-scale distributed systems

### 3.7 Software Engineer, Network Software & Services

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Software Engineer, Network Software & Services |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Palo Alto, CA; Memphis, TN |
| 경력 요건 | 3+ years of professional experience in software engineering, building and operating network software, services, or infrastructure (e |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946101002?gh_jid=8946101002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946101002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, NETWORK SOFTWARE & SERVICES**

As part of the Network Software and Services for AI (nssAI) team at SpaceXSI, you will build cutting-edge software, services, and frameworks to empower our Network Development Engineers. Working hands-on, you will tackle all facets of network management – metric collection, configuration, zero-touch provisioning, monitoring, and auto-remediation – driving automation-first solutions for SpaceXSI's production and ancillary networks. Expect to develop extensible tools, streamline complex processes, and ensure rock-solid reliability to support SpaceXSI's mission of accelerating human scientific discovery through AI.

##### RESPONSIBILITIES

- Building software and tools with extensive metrics coverage for some of the world’s largest GPU supercomputing network fabrics used for AI training and serving customer inference queries
- Implement IaC best practices, enhancing deployment pipelines, and ensuring robust, secure service delivery across our production environments

##### BASIC QUALIFICATIONS

- Bachelor's degree in an engineering or STEM discipline
- 3+ years of professional experience in software engineering, building and operating network software, services, or infrastructure (e.g., network automation, monitoring, or distributed systems)

##### PREFERRED SKILLS AND EXPERIENCE

- Deep experience collaborating with network engineers daily using extensive knowledge of network topologies, physical and logical, and network protocols
- Expert knowledge and proven history with designing scalable and reliable software from the ground up that can build and orchestrate tens of thousands of network devices at lightning speeds
- Ability to thrive in ambiguity, creating metrics that will help prioritize the focus of the team and your own

### 3.8 Sr. Network Engineer, High-Speed Interconnects (ML Infrastructure)

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Network Engineer, High-Speed Interconnects (ML Infrastructure) |
| 팀/조직 | ML and Data Infra |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 5+ years of experience in designing, deploying and operating high-speed copper, and optical interconnects |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946224002?gh_jid=8946224002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946224002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. NETWORK ENGINEER, HIGH-SPEED INTERCONNECTS (ML INFRASTRUCTURE)**

SpaceXSI is building at a furious pace with the latest compute and switching hardware to help people understand the universe. We are looking for exceptional ML Infrastructure Engineers with deep expertise in high-speed interconnect technologies to design, build, and optimize the network fabric that powers large-scale AI training and inference clusters.  This strategic role will drive innovation in high-bandwidth, low-latency, power-efficient interconnects critical for AI/ML clusters based on advanced computing platforms.

You will have the opportunity to work on all modalities of interconnects connecting GPUs and switches both inside and between data centers, including our primary front and backend networks that train Grok and that customers use for inference. Engineers will own all aspects from design and development to build and operations. You will be expected to define and improve team processes and to contribute to scaling and maintenance efforts.

You will focus on the physical layer and system-level integration of copper (ACC, AEC, CPC) and optical (FRO, LRO/TRO, LPO, AOC, CPO) interconnects that directly determine the performance, power efficiency, scale, and cost of next-generation AI/ML clusters.  This is a highly technical, hands-on role bridging ML cluster requirements with cutting-edge interconnect hardware — ideal for engineers who love both large-scale AI systems and the physics/engineering of 200G+ SerDes, PAM4, photonics, signal integrity and diagnostics.

##### RESPONSIBILITIES

- Design, validate, and productize high-speed copper and optical connectivity solutions for AI clusters (100k+ GPU scale)
- Own vendor due diligence and onboarding for new 1.6T products including AEC and pluggable optical transceivers (DR4/8, FR4) including rigorous bring-up & characterization
- Investigate the opportunity for LPO and LRO in our network
- Evaluate early co-packaged and near-packaged engines for switches and GPUs
- Evaluate and pathfind new interconnect modalities including VCSEL, microLED, THz radio-based solutions to improve network economics and reliability
- Work closely with vendors (transceiver, cable, SerDes, DSP, silicon photonics foundries) to influence roadmaps and ensure timely delivery of next-gen solutions
- Collaborate with ML training teams to translate workload communication patterns into concrete interconnect topology and optical reconfigurability requirements
- Perform system-level simulation of end-to-end fabric performance
- Drive failure analysis, root cause, and corrective actions for interconnect-related issues in production clusters through fleet-level metrics gathering and analysis
- Contribute to internal tooling and automation for interconnect health monitoring, telemetry, diagnostics, remediation and automated qualification pipelines
- Stay current with industry standards (OIF CMIS, IEEE) and emerging technologies (multi-core/hollow-core fiber, 448G SerDes, TFLN, ring resonators)

##### BASIC QUALIFICATIONS

- 5+ years of experience in designing, deploying and operating high-speed copper, and optical interconnects
- Master’s degree or Ph.D. in electrical engineering, photonics, or physics

##### PREFERRED SKILLS AND EXPERIENCE

- Experience in a module design role or in a hyperscale datacenter environment
- Deep knowledge of PAM4 SerDes performance, equalization, jitter, crosstalk
- Solid operational understanding of FEC, Retimers, TIAs and Drivers
- Deep knowledge of optical link budget analysis and performance metrics including TDECQ, OMA, Tcode, stressed receiver sensitivity and associated diagnostics
- Expertise in transceiver components including CW lasers, SiPh PICs, EML, DSP, passive subassemblies, their failure modes and characterization
- Knowledge of thermal, mechanical, power, signal integrity constraints in dense hardware
- Knowledge of SiPh design process, yield improvement and reliability testing
- Familiarity with CPO technologies and challenges/risk areas
- Familiarity with subcomponent supply chains and global manufacturers, ODMs and CMs
- Strong problem-solving skills and ability to thrive in a fast-paced, ambiguous setting

### 3.9 Software Engineer, Kernels/CUDA (C++)

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Software Engineer, Kernels/CUDA (C++) |
| 팀/조직 | SI - Software Engineering |
| 근무지 | Palo Alto, CA; Seattle, WA |
| 경력 요건 | 1+ years of experience with low-level system programming in C/C++ |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946226002?gh_jid=8946226002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946226002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, KERNELS/CUDA (C++)**

We are building one of the world’s largest AI supercomputers from the ground up. As part of the Compute Infrastructure team, you will own both the raw GPU supercomputer and the platform layer that runs on top of it. You will work across the full stack — from low-level GPU kernel optimizations and Linux kernel internals to massive-scale orchestration and virtualization — to make training and inference at SpaceXSI as fast, reliable, and scalable as possible.
This is a broad, high-impact role that combines hardcore supercompute and compute infrastructure work. Your contributions will directly accelerate Grok’s training speed and overall AI progress.

##### RESPONSIBILITIES

- Design, build, and optimize massive GPU clusters for extreme-scale training and inference workloads
- Develop and tune low-level CUDA kernels (GeMM, Attention, etc.), using CUTLASS, Tensor Cores, and Nsight for maximum performance
- Profile, debug, and eliminate bottlenecks across GPU memory hierarchy, networking fabric, filesystems, and multi-GPU operation
- Collaborate closely with AI research teams to deliver production-grade performance and scalability

##### BASIC QUALIFICATIONS

- 1+ years of experience with low-level system programming in C/C++

##### PREFERRED SKILLS AND EXPERIENCE

- Deep low-level systems programming (C/C++/PTX/SASS)
- Strong experience with large-scale GPU clusters or distributed compute infrastructure at production scale
- Hands-on work with GPU kernel optimization (CUTLASS, custom kernels, Nsight profiling)
- Track record of building or running high-performance infrastructure for AI workloads (training or inference platforms)
- Ability to reason from first principles and optimize for both memory-bound and compute-bound scenarios

### 3.10 Sr. Software Engineer, Kernels/CUDA (C++)

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Software Engineer, Kernels/CUDA (C++) |
| 팀/조직 | ML and Data Infra |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 5+ years of experience with low-level system programming in C/C++ |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946231002?gh_jid=8946231002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946231002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, KERNELS/CUDA (C++)**

We are building one of the world’s largest AI supercomputers from the ground up. As part of the Compute Infrastructure team, you will own both the raw GPU supercomputer and the platform layer that runs on top of it. You will work across the full stack — from low-level GPU kernel optimizations and Linux kernel internals to massive-scale orchestration and virtualization — to make training and inference at SpaceXSI as fast, reliable, and scalable as possible.
This is a broad, high-impact role that combines hardcore supercompute and compute infrastructure work. Your contributions will directly accelerate Grok’s training speed and overall AI progress.

##### RESPONSIBILITIES

- Design, build, and optimize massive GPU clusters for extreme-scale training and inference workloads
- Develop and tune low-level CUDA kernels (GeMM, Attention, etc.), using CUTLASS, Tensor Cores, and Nsight for maximum performance
- Profile, debug, and eliminate bottlenecks across GPU memory hierarchy, networking fabric, filesystems, and multi-GPU operation
- Collaborate closely with AI research teams to deliver production-grade performance and scalability

##### BASIC QUALIFICATIONS

- 5+ years of experience with low-level system programming in C/C++

##### PREFERRED SKILLS AND EXPERIENCE

- Deep low-level systems programming (C/C++/PTX/SASS)
- Strong experience with large-scale GPU clusters or distributed compute infrastructure at production scale
- Hands-on work with GPU kernel optimization (CUTLASS, custom kernels, Nsight profiling)
- Track record of building or running high-performance infrastructure for AI workloads (training or inference platforms)
- Ability to reason from first principles and optimize for both memory-bound and compute-bound scenarios

### 3.11 Model Engineer, RL Inference

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Model Engineer, RL Inference |
| 팀/조직 | Modeling - Model Factory & Code Post-training |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946296002?gh_jid=8946296002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946296002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**MODEL ENGINEER, RL INFERENCE**

We train frontier coding agents and scale RL on real user data to make them increasingly effective. The RL Infrastructure team is looking for an engineer an engineer to help with low precision RL training and inference. You'll own ambiguous, hard research problems end-to-end: forming hypotheses, designing experiments, building the training/eval/data needed to test them, and pushing results into the next model.

##### RESPONSIBILITIES

- Design and optimize our inference stack for all shapes of RL workloads at SpaceXSI, from small scale ablations to production training runs
- Analyze, profile and address performance bottlenecks in large scale RL systems
- Work closely with the modeling team to efficiently implement novel RL techniques and algorithms

##### BASIC QUALIFICATIONS

- Experience writing production-quality code in Python, PyTorch, JAX, Rust, or C++

##### PREFERRED SKILLS AND EXPERIENCE

- Experience in building, debugging, and optimizing efficiency of large-scale distributed systems
- Experience in LLM inference
- Strong knowledge in quantization and numerics in LLM inference and training
- Experience in developing inference engines, e.g. SGLang, vLLM
- Willingness to dive deep and solve hardcore problems at all levels of the stack

### 3.12 Model Engineer, RL Training Framework

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Model Engineer, RL Training Framework |
| 팀/조직 | Modeling - Model Factory & Code Post-training |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946298002?gh_jid=8946298002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946298002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**MODEL ENGINEER, RL TRAINING FRAMEWORK**

We train frontier coding agents and scale RL on real user data to make them increasingly effective. The RL Infrastructure team is looking for an engineer who can help develop our RL training framework. You'll own ambiguous, hard research problems end-to-end: forming hypotheses, designing experiments, building the training/eval/data needed to test them, and pushing results into the next model.

##### RESPONSIBILITIES

- Design and implement the systems backing all RL workloads at SpaceXSI, from small scale ablations to production training runs
- Profile, debug, and optimize end-to-end training performance
- Improve scalability and observability of the RL stack

##### BASIC QUALIFICATIONS

- Experience writing production-quality code in Python, PyTorch, JAX, Rust, or C++

##### PREFERRED SKILLS AND EXPERIENCE

- Experience building, debugging, and optimizing efficiency of large-scale distributed systems
- Experience with large scale LLM training infrastructure
- Strong knowledge of reinforcement learning techniques
- Experience with RL numerics
- Comfortable diving into unfamiliar areas and solving problems at all levels of the stack

### 3.13 Software Engineer, Super Intelligence

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Software Engineer, Super Intelligence |
| 팀/조직 | SI - Software Engineering |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 2+ years of systems or ML programming experience |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8959567002?gh_jid=8959567002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8959567002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, SUPER INTELLIGENCE**

##### RESPONSIBILITIES

- Collaborate on algorithms, data, and hardware co-design necessary to train the worlds best model
- Design, build, and implement a large-scale distributed system that powers one of the world's largest supercomputing clusters
- Dive into the low-level stack to profile, debug, and optimize performance across diverse systems, including GPUs, Linux kernel, networking, and filesystems, to achieve peak efficiency
- Maintain and innovate on our codebase to ensure scalability and reliability
- Develop tools to enhance team productivity and streamline workflows

##### BASIC QUALIFICATIONS

- 2+ years of systems or ML programming experience

##### PREFERRED SKILLS AND EXPERIENCE

- Computer systems fundamentals with a grasp of how computers execute code from transistors to high-level applications
- Collaborate in a fast-paced, open environment to design and foundational systems
- Strong debugging skills across the full stack — from kernel and OS up through container orchestration layers
- Solid understanding of computer networks and the TCP/IP stack
- Experience working with Linux kernel concepts or systems-level debugging tools (e.g., perf, gdb, strace, Wireshark)

### 3.14 Software Engineer, Training/Inference (C++)

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Software Engineer, Training/Inference (C++) |
| 팀/조직 | SI - Software Engineering |
| 근무지 | Palo Alto, CA; Seattle, WA |
| 경력 요건 | 1+ years of experience with low-level system programming experience in C/C++ or Rust |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946228002?gh_jid=8946228002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946228002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, TRAINING/INFERENCE (C++)**

At SpaceXSI we are building the high-performance inference platform that serves Grok to millions of users every day. As a Software Engineer, Training/Inference (C++), you will design and optimize large-scale model serving systems end-to-end. You will own everything from distributed infrastructure – global KV cache, continuous batching, load balancing, auto-scaling – to deep low-level optimizations, including GPU kernels, quantization, speculative decoding, and tail latency. This is a high-impact role where your work directly determines how fast and reliably users interact with Grok at massive scale.

##### RESPONSIBILITIES

- Architect and implement scalable distributed infrastructure for model serving (load balancing, auto-scaling, batch scheduling, global KV cache)
- Optimize latency and throughput of model inference under real production workloads
- Build and operate high-concurrency serving systems with excellent tail latency and high reliability at the scale required to serve millions of users
- Benchmark, fine-tune, and accelerate inference engines (including low-level GPU kernel work and code generation)
- Develop custom tools to trace, replay, and fix issues across the full stack — from orchestration down to GPU kernels
- Create robust CI/CD infrastructure for seamless endpoint deployment, image publishing, and inference engine updates
- Accelerate research on scaling test-time compute, RL rollout, and model-hardware co-design for next-generation systems

##### BASIC QUALIFICATIONS

- 1+ years of experience with low-level system programming experience in C/C++ or Rust

##### PREFERRED SKILLS AND EXPERIENCE

- Bachelor’s degree in computer science, computer engineering, or science discipline
- Experience with large-scale, high-concurrent production serving
- Experience with GPU inference engines (e.g., vLLM, SGLang, Triton, TensorRT-LLM)
- Strong background in system optimizations: batching, caching, load balancing, parallelism
- Low-level inference optimizations: GPU kernels, code generation
- Algorithmic inference optimizations: quantization, speculative decoding, distillation, low-precision numerics
- Experience with testing, benchmarking, and reliability of inference services
- Experience designing and implementing CI/CD infrastructure for inference

### 3.15 Sr. ML Infrastructure Engineer

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. ML Infrastructure Engineer |
| 팀/조직 | ML and Data Infra |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 5+ years of industry experience working with high traffic or large-scale production environments, distributed systems, GPU infrastructure, and/or deep learni... |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946087002?gh_jid=8946087002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946087002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. ML INFRASTRUCTURE ENGINEER**

As an ML Infrastructure Engineer, you will play a pivotal role in building and optimizing the reliable, high-performance ML platform that powers recommendations on X. We're looking for exceptional engineers who are passionate about our mission and have a strong desire to make a meaningful impact.

##### RESPONSIBILITIES

- Designing, building, and scaling GPU compute infrastructure, training frameworks, and experimentation tools to enable rapid iteration on ML hypotheses
- Developing data pipelines and integrating large-scale data, training, and inference systems
- Collaborating with ML teams to productionize models and ensure seamless integration across the stack
- Ensuring scalability, reliability, and efficiency of large-scale machine learning systems
- Working across the full stack to solve complex problems independently
- Mentoring junior engineers and contributing to the growth of the team

##### BASIC QUALIFICATIONS

- Bachelor's, master's, post-graduate, or Ph.D. degree in computer science, machine learning, or other quantitative discipline
- 5+ years of industry experience working with high traffic or large-scale production environments, distributed systems, GPU infrastructure, and/or deep learning applications
- 5+ years experience with ML platforms, training infrastructure, or close collaboration with modeling engineers and data scientists
- Experience with Python and compiled languages such as C++ or Rust

##### PREFERRED SKILLS AND EXPERIENCE

- Deep familiarity with modern ML frameworks such as JAX or PyTorch
- Low-level understanding of compute systems, including distributed storage, NVIDIA drivers, CUDA toolkits, and networking
- Comfortable with Linux systems and orchestration tools
- Experience with job schedulers (e.g., Slurm), configuration management (Puppet/Ansible), or related infrastructure tooling

### 3.16 Sr. Model Engineer, RL Inference

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Model Engineer, RL Inference |
| 팀/조직 | Modeling - Model Factory & Code Post-training |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Regular |
| 게시일 | 2026-12-02 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8968122002?gh_jid=8968122002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8968122002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. MODEL ENGINEER, RL INFERENCE**

We train frontier coding agents and scale RL on real user data to make them increasingly effective. The RL Infrastructure team is looking for an engineer an engineer to help with low precision RL training and inference. You'll own ambiguous, hard research problems end-to-end: forming hypotheses, designing experiments, building the training/eval/data needed to test them, and pushing results into the next model.

##### RESPONSIBILITIES

- Design and optimize our inference stack for all shapes of RL workloads at SpaceXSI, from small scale ablations to production training runs
- Analyze, profile and address performance bottlenecks in large scale RL systems
- Work closely with the modeling team to efficiently implement novel RL techniques and algorithms

##### BASIC QUALIFICATIONS

- Experience writing production-quality code in Python, PyTorch, JAX, Rust, or C++
- Experience training large models (e.g., pre-training, post-training, fine-tuning, or RL training of neural networks with 1B+ parameters)

##### PREFERRED SKILLS AND EXPERIENCE

- Experience in building, debugging, and optimizing efficiency of large-scale distributed systems
- Experience in LLM inference
- Strong knowledge in quantization and numerics in LLM inference and training
- Experience in developing inference engines, e.g. SGLang, vLLM
- Willingness to dive deep and solve hardcore problems at all levels of the stack

### 3.17 Sr. Model Engineer, RL Training Framework

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Model Engineer, RL Training Framework |
| 팀/조직 | Modeling - Model Factory & Code Post-training |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Regular |
| 게시일 | 2026-12-02 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8968124002?gh_jid=8968124002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8968124002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. MODEL ENGINEER, RL TRAINING FRAMEWORK**

We train frontier coding agents and scale RL on real user data to make them increasingly effective. The RL Infrastructure team is looking for an engineer who can help develop our RL training framework. You'll own ambiguous, hard research problems end-to-end: forming hypotheses, designing experiments, building the training/eval/data needed to test them, and pushing results into the next model.

##### RESPONSIBILITIES

- Design and implement the systems backing all RL workloads at SpaceXSI, from small scale ablations to production training runs
- Profile, debug, and optimize end-to-end training performance
- Improve scalability and observability of the RL stac

##### BASIC QUALIFICATIONS

- Experience writing production-quality code in Python, PyTorch, JAX, Rust, or C++
- Experience training large models (e.g., pre-training, post-training, fine-tuning, or RL training of neural networks with 1B+ parameters)

##### PREFERRED SKILLS AND EXPERIENCE

- Experience building, debugging, and optimizing efficiency of large-scale distributed systems
- Experience with large scale LLM training infrastructure
- Strong knowledge of reinforcement learning techniques
- Experience with RL numerics
- Comfortable diving into unfamiliar areas and solving problems at all levels of the stack

### 3.18 Sr. Software Engineer, Training/Inference (C++)

| 항목 | 내용 |
|---|---|
| 회사 | xAI (SpaceXSI) |
| 포지션명 | Sr. Software Engineer, Training/Inference (C++) |
| 팀/조직 | ML and Data Infra |
| 근무지 | Palo Alto, CA; Seattle, WA |
| 경력 요건 | 5+ years of experience with low-level system programming experience in C/C++ or Rust |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8946233002?gh_jid=8946233002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8946233002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, TRAINING/INFERENCE (C++)**

At SpaceXSI we are building the high-performance inference platform that serves Grok to millions of users every day. As a Software Engineer, Training/Inference (C++), you will design and optimize large-scale model serving systems end-to-end. You will own everything from distributed infrastructure – global KV cache, continuous batching, load balancing, auto-scaling – to deep low-level optimizations, including GPU kernels, quantization, speculative decoding, and tail latency. This is a high-impact role where your work directly determines how fast and reliably users interact with Grok at massive scale.

##### RESPONSIBILITIES

- Architect and implement scalable distributed infrastructure for model serving (load balancing, auto-scaling, batch scheduling, global KV cache)
- Optimize latency and throughput of model inference under real production workloads
- Build and operate high-concurrency serving systems with excellent tail latency and high reliability at the scale required to serve millions of users
- Benchmark, fine-tune, and accelerate inference engines (including low-level GPU kernel work and code generation)
- Develop custom tools to trace, replay, and fix issues across the full stack — from orchestration down to GPU kernels
- Create robust CI/CD infrastructure for seamless endpoint deployment, image publishing, and inference engine updates
- Accelerate research on scaling test-time compute, RL rollout, and model-hardware co-design for next-generation systems

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, computer engineering, or science discipline
- 5+ years of experience with low-level system programming experience in C/C++ or Rust

##### PREFERRED SKILLS AND EXPERIENCE

- Experience with large-scale, high-concurrent production serving
- Experience with GPU inference engines (e.g., vLLM, SGLang, Triton, TensorRT-LLM)
- Strong background in system optimizations: batching, caching, load balancing, parallelism
- Low-level inference optimizations: GPU kernels, code generation
- Algorithmic inference optimizations: quantization, speculative decoding, distillation, low-precision numerics
- Experience with testing, benchmarking, and reliability of inference services
- Experience designing and implementing CI/CD infrastructure for inference
