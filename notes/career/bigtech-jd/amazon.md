# Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) — AI 가속기·시스템 스택 관련 공개 JD 추출

- **출처(공식 채용 페이지)**: https://www.amazon.jobs
- **데이터 소스**: amazon.jobs 공개 검색 JSON (`/en/search.json?base_query=<q>&result_limit=100&offset=<n>`) — description·basic/preferred qualifications 필드
- **확인 날짜**: 2026-12-13
- **본문 수록 공고**: 150건 / 본문 없이 목록만 수록: 442건 (§4)
- **회사·조직 메모**: Annapurna Labs(이스라엘·미국·캐나다)가 Trainium/Inferentia/Graviton/Nitro 칩과 Neuron SDK를 만들고, EC2 Core Compute·Nitro·Firecracker 팀이 하이퍼바이저·가상화를 맡는다. Seoul에는 Annapurna Labs ATE 장비 엔지니어 1건이 있다(한국 첫 채용으로 명시).
- **범위·추출 방법**: 41개 검색어(annapurna, trainium, neuron, nitro, graviton, silicon, firmware, linux kernel, hypervisor, pcie, nvme, rdma, efa, design verification 등)를 끝까지 페이징해 고유 2,301건 → 관련 619건. 본문 150건은 한국 1건 + 런타임·컴파일러 25건(Neuron 우선) + 커널·드라이버·가상화·펌웨어·인터커넥트·스토리지 124건으로 채웠고, 나머지(실리콘 설계·DV·PD·보드·검증·매니저 등)는 §4 목록. 정확히 같은 본문의 중복 게시 27건은 목록에서도 뺐다. 제거한 공통 문구: 장애 편의 안내, 미국·EU EEO, 일반 급여·복리후생 문단, LA County fair-chance 문단. 공고별 급여 범위와 수출통제 요건은 남겼다.
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로다. 같은 회사 공고의 40% 이상에 글자 그대로 반복되는 섹션(회사 소개·EEO·복리후생 등)만 §1에 한 번 싣고 각 공고에서는 생략했다.
- 관련 문서: [[README]] (빅테크 인덱스), 한국 NPU 회사 JD는 [[npu-company-jd/README]], 레이어별 공통 요구는 [[common-stack-requirements]]

## 1. 공통 안내 (여러 공고에 동일하게 반복되는 섹션)

반복 섹션 없음 — 각 공고 본문을 그대로 실었다.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [Kernel / Hypervisor Engineer, Firecracker](https://www.amazon.jobs/en/jobs/10582827/kernel-hypervisor-engineer-firecracker) | 커널·디바이스 드라이버·가상화 | AWS — Firecracker | 명시 없음 | Dublin, IRL | S |
| 2 | [Kernel / Hypervisor Engineer, Firecracker](https://www.amazon.jobs/en/jobs/10531680/kernel-hypervisor-engineer-firecracker) | 커널·디바이스 드라이버·가상화 | AWS — Firecracker | 명시 없음 | Cambridge, England, GBR | S |
| 3 | [Kernel / Hypervisor Engineer, Firecracker](https://www.amazon.jobs/en/jobs/10516091/kernel-hypervisor-engineer-firecracker) | 커널·디바이스 드라이버·가상화 | AWS — Firecracker | 명시 없음 | Dublin, IRL | S |
| 4 | [Kernel / Hypervisor Engineer, Firecracker](https://www.amazon.jobs/en/jobs/10442383/kernel-hypervisor-engineer-firecracker) | 커널·디바이스 드라이버·가상화 | AWS — Firecracker | 명시 없음 | Dublin, IRL | S |
| 5 | [Kernel/Hypervisor Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10590678/kernel-hypervisor-engineer-ec2-core-compute) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Compute | 명시 없음 | Santa Clara, California, USA | S |
| 6 | [Kernel/Hypervisor Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10574725/kernel-hypervisor-engineer-ec2-core-compute) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Compute | 명시 없음 | Berlin, Berlin, DEU | S |
| 7 | [Kernel/Hypervisor Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10574791/kernel-hypervisor-engineer-ec2-core-compute) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Compute | 명시 없음 | Berlin, Berlin, DEU | S |
| 8 | [Kernel/Hypervisor Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10459788/kernel-hypervisor-engineer-ec2-core-compute) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Compute | 명시 없음 | Berlin, Berlin, DEU | S |
| 9 | [Kernel/OS Engineer, AWS EC2 Nitro Operating System](https://www.amazon.jobs/en/jobs/10574205/kernel-os-engineer-aws-ec2-nitro-operating-system) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Operating System | 3+ years of non-internship professional software development experience | Santa Clara, California, USA; Seattle, Washington, USA | S |
| 10 | [Kernel/OS Engineer, EC2 Nitro Instance Lifecycle Management](https://www.amazon.jobs/en/jobs/10574724/kernel-os-engineer-ec2-nitro-instance-lifecycle-management) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro Instance Lifecycle Management | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 11 | [Linux Kernel Engineer, Amazon Linux](https://www.amazon.jobs/en/jobs/10590675/linux-kernel-engineer-amazon-linux) | 커널·디바이스 드라이버·가상화 | AWS — Amazon Linux | 명시 없음 | Dresden, Saxony, DEU | S |
| 12 | [Linux Kernel Engineer, Amazon Linux](https://www.amazon.jobs/en/jobs/10590194/linux-kernel-engineer-amazon-linux) | 커널·디바이스 드라이버·가상화 | AWS — Amazon Linux | 명시 없음 | Dresden, Saxony, DEU | S |
| 13 | [Principal Engineer, EC2](https://www.amazon.jobs/en/jobs/3041640/principal-engineer-ec2) | 커널·디바이스 드라이버·가상화 | AWS — EC2 | 명시 없음 | Berlin, Berlin, DEU | S |
| 14 | [Principal Engineer, Nitro System, EC2](https://www.amazon.jobs/en/jobs/10488570/principal-engineer-nitro-system-ec2) | 커널·디바이스 드라이버·가상화 | AWS — Nitro System, EC2 | 명시 없음 | Berlin, Berlin, DEU | S |
| 15 | [Principal Software Engineer, AWS Lambda](https://www.amazon.jobs/en/jobs/10433945/principal-software-engineer-aws-lambda) | 커널·디바이스 드라이버·가상화 | AWS — AWS Lambda | 12+ years of professional software development experience, with significant depth in systems programming. | Dublin, IRL | S |
| 16 | [Senior Kernel/Hypervisor Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10591619/senior-kernel-hypervisor-engineer-ec2-core-compute) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Compute | 5+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 17 | [Senior Kernel/Hypervisor Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10459773/senior-kernel-hypervisor-engineer-ec2-core-compute) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Compute | 명시 없음 | Berlin, Berlin, DEU | S |
| 18 | [Senior Principal Engineer, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10574722/senior-principal-engineer-ec2-core-compute) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Compute | 명시 없음 | Berlin, Berlin, DEU | S |
| 19 | [Senior Software Dev Engineer, EC2 Nitro, EC2 Nitro](https://www.amazon.jobs/en/jobs/10570521/senior-software-dev-engineer-ec2-nitro-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro, EC2 Nitro | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 20 | [Senior Software Development Engineer - Linux Kernel, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10571464/senior-software-development-engineer-linux-kernel-aws-hardware-engineering) | 커널·디바이스 드라이버·가상화 | AWS — AWS Hardware Engineering | 5+ years of non-internship professional software development experience | Seattle, Washington, USA; Denver, Colorado, USA; Portland, Oregon, USA; Cupertino, California, USA | S |
| 21 | [Senior Software Development Engineer, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10591618/senior-software-development-engineer-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Team | 5+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 22 | [Senior Software Development Engineer, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10437987/senior-software-development-engineer-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Team | 5+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 23 | [Senior Software Development Engineer, EC2 Nitro](https://www.amazon.jobs/en/jobs/10534989/senior-software-development-engineer-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro | 5+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 24 | [Senior Software Engineer, EC2 Nitro](https://www.amazon.jobs/en/jobs/10445128/senior-software-engineer-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 25 | [Senior System Development Engineer, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10437990/senior-system-development-engineer-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Team | 3+ years of programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby experience | Santa Clara, California, USA | S |
| 26 | [Software Dev Engineer II, EC2 Nitro NCS](https://www.amazon.jobs/en/jobs/10617258/software-dev-engineer-ii-ec2-nitro-ncs) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro NCS | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 27 | [Software Dev Engineer, EC2 Nitro](https://www.amazon.jobs/en/jobs/10391434/software-dev-engineer-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 28 | [Software Dev Engineer, EC2 Nitro, EC2 Nitro](https://www.amazon.jobs/en/jobs/10583510/software-dev-engineer-ec2-nitro-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro, EC2 Nitro | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 29 | [Software Dev Engineer, EC2 Nitro, EC2 Nitro](https://www.amazon.jobs/en/jobs/10523026/software-dev-engineer-ec2-nitro-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro, EC2 Nitro | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 30 | [Software Development Engineer,  Nitro Card, Annapurna Labs](https://www.amazon.jobs/en/jobs/10425966/software-development-engineer-nitro-card-annapurna-labs) | 커널·디바이스 드라이버·가상화 | Annapurna Labs — Nitro Card, Annapurna Labs | 3+ years of engineering experience | Cupertino, California, USA | S |
| 31 | [Software Development Engineer, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10591621/software-development-engineer-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Team | 3+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 32 | [Software Development Engineer, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10437985/software-development-engineer-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Team | 3+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 33 | [Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10614043/software-development-engineer-annapurna-labs-libnvme) | 커널·디바이스 드라이버·가상화 | Annapurna Labs — Annapurna Labs - LibNVMe | 3+ years of non-internship professional software development experience | Cupertino, California, USA | S |
| 34 | [Software Development Engineer, EC2 Nitro High Memory and HPC team](https://www.amazon.jobs/en/jobs/10505642/software-development-engineer-ec2-nitro-high-memory-and-hpc-team) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro High Memory and HPC team | 3+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 35 | [Software Development Engineer, EC2 Nitro, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10437983/software-development-engineer-ec2-nitro-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro, AWS EC2 Nitro Team | 3+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 36 | [Software Development Engineer, EC2 Nitro, EC2 Local Instance Store](https://www.amazon.jobs/en/jobs/10534987/software-development-engineer-ec2-nitro-ec2-local-instance-store) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro, EC2 Local Instance Store | 5+ years of software development engineer or related occupational experience | Santa Clara, California, USA | S |
| 37 | [Software Development Engineer, Firecracker](https://www.amazon.jobs/en/jobs/10516089/software-development-engineer-firecracker) | 커널·디바이스 드라이버·가상화 | AWS — Firecracker | 명시 없음 | Dublin, IRL | S |
| 38 | [Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10569355/software-development-engineer-nitro-ssd) | 커널·디바이스 드라이버·가상화 | AWS — Nitro SSD | 3+ years of non-internship professional software development experience | Cupertino, California, USA | S |
| 39 | [Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10557129/software-development-engineer-nitro-ssd) | 커널·디바이스 드라이버·가상화 | AWS — Nitro SSD | 3+ years of non-internship professional software development experience | Cupertino, California, USA | S |
| 40 | [Software Engineer - Linux kernel, EFA](https://www.amazon.jobs/en/jobs/10534007/software-engineer-linux-kernel-efa) | 커널·디바이스 드라이버·가상화 | Annapurna Labs — EFA | 3+ years of non-internship professional software development experience in C/C++ | Haifa, Haifa, ISR | S |
| 41 | [Software Engineer, EC2 Nitro](https://www.amazon.jobs/en/jobs/10430582/software-engineer-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Nitro | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 42 | [Sr Software Development Engineer, Nitro Card, Annapurna Labs, K2-US](https://www.amazon.jobs/en/jobs/10603869/sr-software-development-engineer-nitro-card-annapurna-labs-k2-us) | 커널·디바이스 드라이버·가상화 | Annapurna Labs — Nitro Card, Annapurna Labs, K2-US | 5+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | S |
| 43 | [Sr. Linux Kernel Engineer, Amazon Linux](https://www.amazon.jobs/en/jobs/10461751/sr-linux-kernel-engineer-amazon-linux) | 커널·디바이스 드라이버·가상화 | AWS — Amazon Linux | 명시 없음 | Dresden, Saxony, DEU | S |
| 44 | [Sr. Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10615061/sr-software-development-engineer-annapurna-labs-libnvme) | 커널·디바이스 드라이버·가상화 | Annapurna Labs — Annapurna Labs - LibNVMe | 5+ years of non-internship professional software development experience | Cupertino, California, USA | S |
| 45 | [Sr. Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10396838/sr-software-development-engineer-nitro-ssd) | 커널·디바이스 드라이버·가상화 | AWS — Nitro SSD | 5+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | S |
| 46 | [Sr. Software Engineer - EC2 Windows OS Technologies team, EC2 Windows](https://www.amazon.jobs/en/jobs/3144548/sr-software-engineer-ec2-windows-os-technologies-team-ec2-windows) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Windows | 5+ years of non-internship professional software development experience | Santa Clara, California, USA; Bellevue, Washington, USA | S |
| 47 | [System Development Engineer II, AWS EC2 Nitro](https://www.amazon.jobs/en/jobs/10563021/system-development-engineer-ii-aws-ec2-nitro) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro | 2+ years of non-internship professional software development experience | Santa Clara, California, USA; Seattle, Washington, USA | S |
| 48 | [System Development Engineering, AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10437989/system-development-engineering-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Team | 2+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 49 | [Systems Development Engineer , AWS EC2 Nitro Team](https://www.amazon.jobs/en/jobs/10437988/systems-development-engineer-aws-ec2-nitro-team) | 커널·디바이스 드라이버·가상화 | AWS — AWS EC2 Nitro Team | 2+ years of non-internship professional software development experience | Santa Clara, California, USA | S |
| 50 | [Systems Development Engineer, EC2 Core Platforms Engineering](https://www.amazon.jobs/en/jobs/10574731/systems-development-engineer-ec2-core-platforms-engineering) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Platforms Engineering | 2+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 51 | [Systems Development Engineer, EC2 Core Platforms Engineering](https://www.amazon.jobs/en/jobs/10574735/systems-development-engineer-ec2-core-platforms-engineering) | 커널·디바이스 드라이버·가상화 | AWS — EC2 Core Platforms Engineering | 2+ years of non-internship professional software development experience | Seattle, Washington, USA | S |
| 52 | [Embedded C/C++ Engineer, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10618981/embedded-c-c-engineer-aws-hardware-engineering) | 펌웨어·부트·BSP·BMC | AWS — AWS Hardware Engineering | 3+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | A |
| 53 | [Embedded SDE II, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10610733/embedded-sde-ii-hardware-engineering-services) | 펌웨어·부트·BSP·BMC | AWS — Hardware Engineering Services | 2+ years of embedded firmware development experience | Cupertino, California, USA | A |
| 54 | [Embedded Software Dev Engineer, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10556875/embedded-software-dev-engineer-aws-hardware-engineering) | 펌웨어·부트·BSP·BMC | AWS — AWS Hardware Engineering | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 55 | [Embedded Software Development Engineer II (C/C++), EC2 Instance Networking](https://www.amazon.jobs/en/jobs/10430371/embedded-software-development-engineer-ii-c-c-ec2-instance-networking) | 펌웨어·부트·BSP·BMC | AWS — EC2 Instance Networking | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 56 | [Embedded Software Development Engineer II (C/C++), EC2 Nitro Instance Networking](https://www.amazon.jobs/en/jobs/10430379/embedded-software-development-engineer-ii-c-c-ec2-nitro-instance-networking) | 펌웨어·부트·BSP·BMC | AWS — EC2 Nitro Instance Networking | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 57 | [Embedded Software Development Engineer II, AWS Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10622147/embedded-software-development-engineer-ii-aws-hardware-engineering-services) | 펌웨어·부트·BSP·BMC | AWS — AWS Hardware Engineering Services | 3+ years of non-internship professional software development experience | Austin, Texas, USA; Cupertino, California, USA | A |
| 58 | [Embedded Software Engineer , EFA Annapurna](https://www.amazon.jobs/en/jobs/10525878/embedded-software-engineer-efa-annapurna) | 펌웨어·부트·BSP·BMC | Annapurna Labs — EFA Annapurna | 5+ years of professional experience in embedded software development, with strong proficiency in C/C++ | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 59 | [Embedded Software Engineer - Networking drivers, ENA team](https://www.amazon.jobs/en/jobs/10375571/embedded-software-engineer-networking-drivers-ena-team) | 펌웨어·부트·BSP·BMC | Annapurna Labs — ENA team | 3+ years of professional software development experience with strong C/C++14 programming skills | Haifa, Haifa, ISR | S |
| 60 | [Embedded Software Engineer - Nitro , Annapurna Labs](https://www.amazon.jobs/en/jobs/10561329/embedded-software-engineer-nitro-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs (Software Development) | 3 years of experience with embedded SW development | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 61 | [Embedded Software Engineer - Nitro , Annapurna Labs](https://www.amazon.jobs/en/jobs/10521736/embedded-software-engineer-nitro-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs (Software Development) | 2+ years of embedded firmware development experience | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 62 | [Embedded Software Engineer, AWS Annapurna Labs](https://www.amazon.jobs/en/jobs/10603256/embedded-software-engineer-aws-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs — AWS Annapurna Labs | 3+ years of professional C development experience on embedded or low-level systems. | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 63 | [Embedded Software Engineer, AWS Annapurna Labs](https://www.amazon.jobs/en/jobs/3038930/embedded-software-engineer-aws-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs — AWS Annapurna Labs | 5+ years of experience in embedded SW development | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 64 | [Embedded Software Engineer, Annapurna](https://www.amazon.jobs/en/jobs/10571818/embedded-software-engineer-annapurna) | 펌웨어·부트·BSP·BMC | Annapurna Labs (Software Development) | 5+ years of non-internship professional software development experience | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 65 | [Embedded Software Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/3155020/embedded-software-engineer-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs (Software Development) | 2+ years of experience with embedded SW development | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 66 | [Embedded Software Engineer, Annapurna Ml Software](https://www.amazon.jobs/en/jobs/10612795/embedded-software-engineer-annapurna-ml-software) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Annapurna Ml Software | 3+ years of non-internship professional software development experience | Austin, Texas, USA; Cupertino, California, USA | A |
| 67 | [Embedded Software Engineer, EC2 Nitro Networking , EC2 Nitro Networking](https://www.amazon.jobs/en/jobs/10584826/embedded-software-engineer-ec2-nitro-networking-ec2-nitro-networking) | 펌웨어·부트·BSP·BMC | AWS — EC2 Nitro Networking , EC2 Nitro Networking | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 68 | [Embedded Software Engineer, EC2 VPC networking , EC2 VPC](https://www.amazon.jobs/en/jobs/10400003/embedded-software-engineer-ec2-vpc-networking-ec2-vpc) | 펌웨어·부트·BSP·BMC | AWS — EC2 VPC networking , EC2 VPC | 3+ years of non-internship professional software development experience | San Diego, California, USA | A |
| 69 | [Embedded Software Engineer, EFA Team](https://www.amazon.jobs/en/jobs/10496770/embedded-software-engineer-efa-team) | 펌웨어·부트·BSP·BMC | Annapurna Labs — EFA Team | 명시 없음 | Haifa, Haifa, ISR | A |
| 70 | [Embedded Software Engineer, Graviton](https://www.amazon.jobs/en/jobs/10599728/embedded-software-engineer-graviton) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Graviton | 2+ years of embedded firmware development experience | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 71 | [Embedded Software Engineer, Graviton](https://www.amazon.jobs/en/jobs/10570339/embedded-software-engineer-graviton) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Graviton | 5+ years of software development experience | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 72 | [Embedded Software Engineer, SRD Annapurna Labs](https://www.amazon.jobs/en/jobs/10618711/embedded-software-engineer-srd-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs — SRD Annapurna Labs | 5+ years of professional experience in C development, with a mindset for developing optimized code. | Haifa, Haifa, ISR | A |
| 73 | [Embedded Software Engineer, Server Control Firmware](https://www.amazon.jobs/en/jobs/10379663/embedded-software-engineer-server-control-firmware) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Server Control Firmware | 3+ years of non-internship professional software development experience | Austin, Texas, USA | A |
| 74 | [Firmware Engineer, Annapurna Labs, ML Acceleration - Performance Instrumentation & Developer Tools](https://www.amazon.jobs/en/jobs/10388670/firmware-engineer-annapurna-labs-ml-acceleration-performance-instrumentation-developer-tools) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Annapurna Labs, ML Acceleration - Performance Instrumentation & Developer Tools | 3+ years of non-internship professional software development experience | Cupertino, California, USA | A |
| 75 | [SDE - CPLD / FPGA](https://www.amazon.jobs/en/jobs/10488714/sde-cpld-fpga) | 펌웨어·부트·BSP·BMC | AWS (Software Development) | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 76 | [SW Development Engineer, AWS Elastic Network Adapter Firmware team, ENA](https://www.amazon.jobs/en/jobs/10454437/sw-development-engineer-aws-elastic-network-adapter-firmware-team-ena) | 펌웨어·부트·BSP·BMC | Annapurna Labs — AWS Elastic Network Adapter Firmware team, ENA | 5+ years of professional experience in SW development | Haifa, Haifa, ISR | A |
| 77 | [Senior Engineer, SoC HAL](https://www.amazon.jobs/en/jobs/10596233/senior-engineer-soc-hal) | 펌웨어·부트·BSP·BMC | Annapurna Labs — SoC HAL | 5+ years of programming with at least one software programming language experience | Austin, Texas, USA; Cupertino, California, USA | A |
| 78 | [Senior Software Engineer, Memory, SoC HAL](https://www.amazon.jobs/en/jobs/10611842/senior-software-engineer-memory-soc-hal) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Memory, SoC HAL | 3+ years of non-internship professional software development experience | Austin, Texas, USA; Cupertino, California, USA | A |
| 79 | [Software Development Engineer - BIOS/UEFI, AWS Hardware Engineering, Firmware Development](https://www.amazon.jobs/en/jobs/10420575/software-development-engineer-bios-uefi-aws-hardware-engineering-firmware-development) | 펌웨어·부트·BSP·BMC | AWS — AWS Hardware Engineering, Firmware Development | 3+ years of non-internship professional software development experience | Cupertino, California, USA | A |
| 80 | [Software Development Engineer, MLIL Firmware](https://www.amazon.jobs/en/jobs/10607880/software-development-engineer-mlil-firmware) | 펌웨어·부트·BSP·BMC | Annapurna Labs — MLIL Firmware | 8+ years of programming with at least one software programming language experience | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 81 | [Software Engineer - Hardware Abstraction Layer, AWS Machine Learning Accelerators](https://www.amazon.jobs/en/jobs/10551438/software-engineer-hardware-abstraction-layer-aws-machine-learning-accelerators) | 펌웨어·부트·BSP·BMC | Annapurna Labs — AWS Machine Learning Accelerators | 2+ years writing functional or performance models of hardware (SoCs, ASICs, GPUs, CPUs, IP blocks) | Austin, Texas, USA; Cupertino, California, USA | A |
| 82 | [Software Security Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10531458/software-security-engineer-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs (Software Development) | 4+ years of low-level systems security research and vulnerability testing experience | Haifa, Haifa, ISR | A |
| 83 | [Sr Embedded SDE III, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10445132/sr-embedded-sde-iii-hardware-engineering-services) | 펌웨어·부트·BSP·BMC | AWS — Hardware Engineering Services | 5+ years of non-internship professional software development experience | Cupertino, California, USA | A |
| 84 | [Sr Embedded Software Engineer, Annapurna ML Software](https://www.amazon.jobs/en/jobs/10562496/sr-embedded-software-engineer-annapurna-ml-software) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Annapurna ML Software | 5+ years of non-internship professional software development experience | Austin, Texas, USA; Cupertino, California, USA | A |
| 85 | [Sr Software Development Engineer - BIOS/UEFI, AWS Hardware Engineering, Firmware Development](https://www.amazon.jobs/en/jobs/10524437/sr-software-development-engineer-bios-uefi-aws-hardware-engineering-firmware-development) | 펌웨어·부트·BSP·BMC | AWS — AWS Hardware Engineering, Firmware Development | 5+ years of non-internship professional software development experience | Seattle, Washington, USA; Portland, Oregon, USA; Cupertino, California, USA | A |
| 86 | [Sr Software Engineer - BIOS, AWS Hardware Engineering, Firmware Development](https://www.amazon.jobs/en/jobs/10499415/sr-software-engineer-bios-aws-hardware-engineering-firmware-development) | 펌웨어·부트·BSP·BMC | AWS — AWS Hardware Engineering, Firmware Development | 7+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | A |
| 87 | [Sr Software Engineer - BIOS, AWS Hardware Engineering, Firmware Development](https://www.amazon.jobs/en/jobs/10446938/sr-software-engineer-bios-aws-hardware-engineering-firmware-development) | 펌웨어·부트·BSP·BMC | AWS — AWS Hardware Engineering, Firmware Development | 5+ years of non-internship professional software development experience | Cupertino, California, USA | A |
| 88 | [Sr. Embedded Firmware Engineer, Annapurna Labs ML Acceleration Systems Software](https://www.amazon.jobs/en/jobs/10423922/sr-embedded-firmware-engineer-annapurna-labs-ml-acceleration-systems-software) | 펌웨어·부트·BSP·BMC | Annapurna Labs — Annapurna Labs ML Acceleration Systems Software | 5+ years of non-internship professional software development experience | Austin, Texas, USA; Cupertino, California, USA | A |
| 89 | [Sr. Embedded Software Development Engineer (C/C++), EC2 Nitro Instance Networking](https://www.amazon.jobs/en/jobs/10430369/sr-embedded-software-development-engineer-c-c-ec2-nitro-instance-networking) | 펌웨어·부트·BSP·BMC | AWS — EC2 Nitro Instance Networking | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 90 | [Sr. SDE - CPLD / FPGA](https://www.amazon.jobs/en/jobs/10430601/sr-sde-cpld-fpga) | 펌웨어·부트·BSP·BMC | AWS (Software Development) | 8+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | A |
| 91 | [Tech Lead Embedded Eng, Annapurna Labs](https://www.amazon.jobs/en/jobs/10528187/tech-lead-embedded-eng-annapurna-labs) | 펌웨어·부트·BSP·BMC | Annapurna Labs (Software Development) | 5+ years of professional experience in embedded software development. | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 92 | [Senior Software Engineer, AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10454191/senior-software-engineer-aws-elastic-block-store-ebs-performance) | 시스템SW·플랫폼SW | AWS — AWS Elastic Block Store (EBS) Performance | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 93 | [Software Development Engineer — Storage](https://www.amazon.jobs/en/jobs/10554947/software-development-engineer-storage) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | 5+ years of non-internship professional software development experience | Austin, Texas, USA; San Diego, California, USA | S |
| 94 | [Sr. Software Dev Engineer, EBS](https://www.amazon.jobs/en/jobs/10497690/sr-software-dev-engineer-ebs) | 시스템SW·플랫폼SW | AWS — EBS | 5+ years of non-internship professional software development experience | Boston, Massachusetts, USA | A |
| 95 | [Cloud Hardware Development Engineer , Network Product Development](https://www.amazon.jobs/en/jobs/10522481/cloud-hardware-development-engineer-network-product-development) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — Network Product Development | 1+ years of SQL experience | Cupertino, California, USA | A |
| 96 | [Cloud Hardware Development Engineer, AWS Networking Interconnects Team](https://www.amazon.jobs/en/jobs/10612057/cloud-hardware-development-engineer-aws-networking-interconnects-team) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — AWS Networking Interconnects Team | 5+ years of verification, preferably in communication systems experience | Cupertino, California, USA | A |
| 97 | [Connectivity Cloud Hardware Engineer, Network Product Development](https://www.amazon.jobs/en/jobs/10434797/connectivity-cloud-hardware-engineer-network-product-development) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — Network Product Development | 1+ years of data center experience, or experience with cabling infrastructure best practices and methodologies | Austin, Texas, USA; Herndon, Virginia, USA; Cupertino, California, USA | A |
| 98 | [EFA Network Software Engineer I, Annapurna Labs](https://www.amazon.jobs/en/jobs/10481932/efa-network-software-engineer-i-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — Annapurna Labs | 명시 없음 | Seattle, Washington, USA | A |
| 99 | [Optical Network Dev Engineer, NPD](https://www.amazon.jobs/en/jobs/10611016/optical-network-dev-engineer-npd) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — NPD | 3+ years of work experience on optical communication systems or components, 3+ years of experience with optical transceivers or active electrical cables and IEEE standards. | Taipei City, TWN; Hsinchu City, TWN | A |
| 100 | [Optical Network Dev Engineer, NPD Interconnect](https://www.amazon.jobs/en/jobs/10578190/optical-network-dev-engineer-npd-interconnect) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — NPD Interconnect | 3+ years of work experience on optical communication systems or components, 3+ years of experience with optical transceivers or active electrical cables and IEEE standards. | Taipei City, TWN | A |
| 101 | [Principal Engineer & Senior Principal Engineer, AWS Infrastructure Services](https://www.amazon.jobs/en/jobs/10579188/principal-engineer-senior-principal-engineer-aws-infrastructure-services) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — AWS Infrastructure Services | 15+ years of professional software development experience | Santa Clara, California, USA; Seattle, Washington, USA; Arlington, Virginia, USA; Herndon, Virginia, USA; San Francisco, California, USA | A |
| 102 | [SDE II, EC2 Instance Networking, EC2 Nitro](https://www.amazon.jobs/en/jobs/10594870/sde-ii-ec2-instance-networking-ec2-nitro) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Instance Networking, EC2 Nitro | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 103 | [Senior Cloud Hardware Development Engineer, Network Product Development](https://www.amazon.jobs/en/jobs/10621677/senior-cloud-hardware-development-engineer-network-product-development) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — Network Product Development | 7+ years of relevant hands-on systems engineering and administrative work in networking, storage systems, operating systems experience | Los Angeles, California, USA; Cupertino, California, USA | A |
| 104 | [Senior Software Dev Engineer, EC2 Hyperplane](https://www.amazon.jobs/en/jobs/10573756/senior-software-dev-engineer-ec2-hyperplane) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Hyperplane | 5+ years of non-internship professional software development experience | Vancouver, British Columbia, CAN | A |
| 105 | [Senior Software Development Engineer, EC2 Hyperplane](https://www.amazon.jobs/en/jobs/10569103/senior-software-development-engineer-ec2-hyperplane) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Hyperplane | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 106 | [Senior Software Development Engineer, EC2 Instance Networking](https://www.amazon.jobs/en/jobs/10594873/senior-software-development-engineer-ec2-instance-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Instance Networking | 7+ years of non-internship professional software development experience | Santa Clara, California, USA; Seattle, Washington, USA | A |
| 107 | [Senior Software Engineer- ML Network Stack, ML Network Stack - Annapurna Labs](https://www.amazon.jobs/en/jobs/10576953/senior-software-engineer-ml-network-stack-ml-network-stack-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — ML Network Stack - Annapurna Labs | 8+ years of non-internship professional software development experience | Tel Aviv-Yafo, Tel Aviv, ISR | A |
| 108 | [Software Development Engineer II, EFA Network - Annapurna Labs](https://www.amazon.jobs/en/jobs/10592911/software-development-engineer-ii-efa-network-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — EFA Network - Annapurna Labs | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 109 | [Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs](https://www.amazon.jobs/en/jobs/10618402/software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — Annapurna Labs, Annapurna Labs | 3+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | A |
| 110 | [Software Development Engineer, Annapurna Labs, Elastic Collectives](https://www.amazon.jobs/en/jobs/10584034/software-development-engineer-annapurna-labs-elastic-collectives) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — Annapurna Labs, Elastic Collectives | 3+ years of non-internship professional software development experience | Cupertino, California, USA | A |
| 111 | [Software Development Engineer, EC2 Instance Networking](https://www.amazon.jobs/en/jobs/10576518/software-development-engineer-ec2-instance-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Instance Networking | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 112 | [Software Development Engineer, EC2 Nitro Networking](https://www.amazon.jobs/en/jobs/10568398/software-development-engineer-ec2-nitro-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Nitro Networking | 3+ years of non-internship professional software development experience | San Diego, California, USA | A |
| 113 | [Software Development Engineer, Network Product Development](https://www.amazon.jobs/en/jobs/10479116/software-development-engineer-network-product-development) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — Network Product Development | 3+ years of non-internship professional software development experience | Cupertino, California, USA | A |
| 114 | [Software Development Engineer, Neuron Collectives, Annapurna Labs](https://www.amazon.jobs/en/jobs/10587264/software-development-engineer-neuron-collectives-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — Neuron Collectives, Annapurna Labs | Experience in development in the last 3 years, or experience in embedded development in C/C++ | Cupertino, California, USA | A |
| 115 | [Sr Software Development Engineer, Neuron Collectives, Annapurna Labs](https://www.amazon.jobs/en/jobs/10433217/sr-software-development-engineer-neuron-collectives-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — Neuron Collectives, Annapurna Labs | 5+ years of Experience building complex software systems that have been successfully delivered to customers | Cupertino, California, USA | A |
| 116 | [Sr. Cloud Hardware Engineer - Interconnects, Annapurna Labs](https://www.amazon.jobs/en/jobs/10611154/sr-cloud-hardware-engineer-interconnects-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs (Hardware Development) | 7+ years of hardware engineering experience, including 5+ years designing, qualifying or sustaining interconnects (connectors, cables, backplanes or board-to-board interfaces) | Austin, Texas, USA; Cupertino, California, USA | A |
| 117 | [Sr. Optical Network Development Engineer , Network Product Development](https://www.amazon.jobs/en/jobs/10433486/sr-optical-network-development-engineer-network-product-development) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — Network Product Development | 8+ years of work experience on optical communication systems or components. | Cupertino, California, USA | A |
| 118 | [Sr. SDE, EC2 Nitro Networking](https://www.amazon.jobs/en/jobs/10396790/sr-sde-ec2-nitro-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Nitro Networking | 7+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 119 | [Sr. SDE, EC2 Nitro Networking, EC2 Nitro Networking](https://www.amazon.jobs/en/jobs/10558771/sr-sde-ec2-nitro-networking-ec2-nitro-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Nitro Networking, EC2 Nitro Networking | 7+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 120 | [Sr. Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs](https://www.amazon.jobs/en/jobs/10611672/sr-software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — Annapurna Labs, Annapurna Labs | 5+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | A |
| 121 | [Sr. Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs](https://www.amazon.jobs/en/jobs/10480867/sr-software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Annapurna Labs — Annapurna Labs, Annapurna Labs | 5+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | A |
| 122 | [Sr. Software Development Engineer, EC2 Blackfoot Peering Team](https://www.amazon.jobs/en/jobs/10606508/sr-software-development-engineer-ec2-blackfoot-peering-team) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Blackfoot Peering Team | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | A |
| 123 | [Sr. Software Engineer, EC2 VPC](https://www.amazon.jobs/en/jobs/10417304/sr-software-engineer-ec2-vpc) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 VPC | 5+ years of non-internship professional software development experience | San Diego, California, USA | A |
| 124 | [Sr. Software Engineer, EC2 VPC](https://www.amazon.jobs/en/jobs/10382945/sr-software-engineer-ec2-vpc) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 VPC | 5+ years of non-internship professional software development experience | San Diego, California, USA | A |
| 125 | [ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10526702/ml-kernel-performance-engineer-aws-neuron-annapurna-labs) | 런타임·SDK·연산커널 | Annapurna Labs — AWS Neuron, Annapurna Labs | 3+ years of non-internship professional software development experience | Toronto, Ontario, CAN | B |
| 126 | [Neuron Runtime Software Development Engineer , Neuron Runtime](https://www.amazon.jobs/en/jobs/10473201/neuron-runtime-software-development-engineer-neuron-runtime) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Runtime | 3+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | B |
| 127 | [Principal Engineer:  Annapurna Labs Training and Inference , Annapurna Labs, AWS Neuron SDK](https://www.amazon.jobs/en/jobs/10579186/principal-engineer-annapurna-labs-training-and-inference-annapurna-labs-aws-neuron-sdk) | 런타임·SDK·연산커널 | Annapurna Labs — Annapurna Labs, AWS Neuron SDK | 10+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA | B |
| 128 | [Runtime/Driver Software Development Engineer, Neuron Runtime](https://www.amazon.jobs/en/jobs/10448305/runtime-driver-software-development-engineer-neuron-runtime) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Runtime | 3+ years of non-internship professional software development experience | Austin, Texas, USA | B |
| 129 | [Senior ML Kernel Performance Engineer](https://www.amazon.jobs/en/jobs/10526701/senior-ml-kernel-performance-engineer) | 런타임·SDK·연산커널 | Annapurna Labs (Software Development) | 5+ years of non-internship professional software development experience | Toronto, Ontario, CAN | B |
| 130 | [Software Development Engineer, AI/ML, AWS Neuron, Model Inference](https://www.amazon.jobs/en/jobs/10627458/software-development-engineer-ai-ml-aws-neuron-model-inference) | 런타임·SDK·연산커널 | Annapurna Labs — AI/ML, AWS Neuron, Model Inference | 3+ years of non-internship professional software development experience | Cupertino, California, USA | B |
| 131 | [Software Development Engineer, Neuron Developer Experiences Team](https://www.amazon.jobs/en/jobs/10609666/software-development-engineer-neuron-developer-experiences-team) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Developer Experiences Team | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | B |
| 132 | [Software Engineer II - AI/ML, Neuron Inference, Inference](https://www.amazon.jobs/en/jobs/10577933/software-engineer-ii-ai-ml-neuron-inference-inference) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Inference, Inference | 3+ years of non-internship professional software development experience | Cupertino, California, USA | B |
| 133 | [Software Engineer II - AI/ML, Neuron Inference, Neuron Inference](https://www.amazon.jobs/en/jobs/10588736/software-engineer-ii-ai-ml-neuron-inference-neuron-inference) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Inference, Neuron Inference | 3+ years of non-internship professional software development experience | Cupertino, California, USA | B |
| 134 | [Software Engineer- AI/ML, Amazon Neuron Training](https://www.amazon.jobs/en/jobs/10570613/software-engineer-ai-ml-amazon-neuron-training) | 런타임·SDK·연산커널 | Annapurna Labs — Amazon Neuron Training | 2+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience | Cupertino, California, USA | B |
| 135 | [Software Engineer-AI/ML, Inference Team - AWS Neuron](https://www.amazon.jobs/en/jobs/10569950/software-engineer-ai-ml-inference-team-aws-neuron) | 런타임·SDK·연산커널 | Annapurna Labs — Inference Team - AWS Neuron | 3+ years of non-internship professional software development experience | Seattle, Washington, USA | B |
| 136 | [Sr. ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10523913/sr-ml-kernel-performance-engineer-aws-neuron-annapurna-labs) | 런타임·SDK·연산커널 | Annapurna Labs — AWS Neuron, Annapurna Labs | 5+ years of non-internship professional software development experience | Cupertino, California, USA | B |
| 137 | [Sr. Software Development Engineer, AI/ML, AWS Neuron, Model Inference](https://www.amazon.jobs/en/jobs/10555758/sr-software-development-engineer-ai-ml-aws-neuron-model-inference) | 런타임·SDK·연산커널 | Annapurna Labs — AI/ML, AWS Neuron, Model Inference | 5+ years of non-internship professional software development experience | Cupertino, California, USA | B |
| 138 | [Sr. Software Development Engineer, Inference Team - AWS Neuron](https://www.amazon.jobs/en/jobs/10538171/sr-software-development-engineer-inference-team-aws-neuron) | 런타임·SDK·연산커널 | Annapurna Labs — Inference Team - AWS Neuron | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | B |
| 139 | [Sr. Software Development Engineer, Neuron Explorer](https://www.amazon.jobs/en/jobs/10586993/sr-software-development-engineer-neuron-explorer) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Explorer | 5+ years of non-internship professional software development experience | Toronto, Ontario, CAN | B |
| 140 | [Sr. Software Engineer- AI/ML, AWS Neuron Distributed Training](https://www.amazon.jobs/en/jobs/10609943/sr-software-engineer-ai-ml-aws-neuron-distributed-training) | 런타임·SDK·연산커널 | Annapurna Labs — AWS Neuron Distributed Training | 5+ years of non-internship professional software development experience | Seattle, Washington, USA | B |
| 141 | [Sr. Software Engineer- AI/ML, AWS Neuron Distributed Training](https://www.amazon.jobs/en/jobs/10556379/sr-software-engineer-ai-ml-aws-neuron-distributed-training) | 런타임·SDK·연산커널 | Annapurna Labs — AWS Neuron Distributed Training | 5+ years of non-internship professional software development experience | Cupertino, California, USA | B |
| 142 | [Sr. Software Engineer- AI/ML, Amazon Neuron Training](https://www.amazon.jobs/en/jobs/10555762/sr-software-engineer-ai-ml-amazon-neuron-training) | 런타임·SDK·연산커널 | Annapurna Labs — Amazon Neuron Training | 5+ years of non-internship professional software development experience | Cupertino, California, USA | B |
| 143 | [ML Compiler Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10427132/ml-compiler-engineer-annapurna-labs) | ML 컴파일러 | Annapurna Labs (Software Development) | 3+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA |  |
| 144 | [ML Compiler Engineer, Neuron Kernel Interface](https://www.amazon.jobs/en/jobs/10582059/ml-compiler-engineer-neuron-kernel-interface) | ML 컴파일러 | Annapurna Labs — Neuron Kernel Interface | 3+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA |  |
| 145 | [Machine Learning - Compiler Engineer , AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10552986/machine-learning-compiler-engineer-aws-neuron-annapurna-labs) | ML 컴파일러 | Annapurna Labs — AWS Neuron, Annapurna Labs | 3+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA |  |
| 146 | [Senior ML Compiler Engineer, Neuron](https://www.amazon.jobs/en/jobs/10566149/senior-ml-compiler-engineer-neuron) | ML 컴파일러 | Annapurna Labs — Neuron | 5+ years of non-internship professional software development experience | Seattle, Washington, USA; Cupertino, California, USA |  |
| 147 | [Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10570615/sr-machine-learning-compiler-engineer-iii-aws-neuron-annapurna-labs) | ML 컴파일러 | Annapurna Labs — AWS Neuron, Annapurna Labs | 5+ years of non-internship professional software development experience | Cupertino, California, USA |  |
| 148 | [Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10432392/sr-machine-learning-compiler-engineer-iii-aws-neuron-annapurna-labs) | ML 컴파일러 | Annapurna Labs — AWS Neuron, Annapurna Labs | 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience | Seattle, Washington, USA; Cupertino, California, USA |  |
| 149 | [Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10409009/sr-machine-learning-compiler-engineer-iii-aws-neuron-annapurna-labs) | ML 컴파일러 | Annapurna Labs — AWS Neuron, Annapurna Labs | 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience | Cupertino, California, USA |  |
| 150 | [Senior Equipment Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10592136/senior-equipment-engineer-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Hardware Development) | 5+ years of hands-on experience with automated test equipment | Seoul, KOR | B |

관심매칭: S = 커널/드라이버/PCIe·NVMe/가상화/부트·스토리지 축과 직접 일치, A = 펌웨어·시스템SW·인터커넥트로 인접, B = 검증·런타임·성능 인프라로 진입 가능. 자동 규칙이며 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 Kernel / Hypervisor Engineer, Firecracker

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel / Hypervisor Engineer, Firecracker |
| 팀/조직 | AWS — Firecracker |
| 근무지 | Dublin, IRL |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-10-19 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10582827/kernel-hypervisor-engineer-firecracker |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join us at AWS Lambda in building global scale compute platforms. We focus on serverless & container virtualization technologies, on trusted compute, and on server fleet tooling. We invent, build, and own building blocks that are the foundation of the cloud. This is an exciting opportunity for you to create new products and services of an innovative team that feels like a start-up!
We are looking for a new teammate who is enthusiastic, curious, empathic, motivated, reliable, with a good sense of ownership, and a drive to invent. In this role, you will work on Firecracker [1], an open source virtualization technology that is purpose-built for creating and managing secure, multi-tenant container and function-based services that provide serverless operational models. . Firecracker is deployed globally as part of AWS Lambda [2], Aurora D-SQL, and other AWS services. Firecracker is also integrated by 10+ teams beyond AWS as part of their platforms [3]. Firecracker has an ambitious multi-year roadmap of tackling impactful and interesting opportunities in the quickly expanding ephemeral compute space - come help us make history!

Your main goal will be to create long-term customer value. You will: work to understand our customers' needs and engineer new features to meet them; own and automate operations; contribute new ideas and methods to continuously improve quality and development efficiency; innovate in the area of ephemeral compute platforms; and be a maintainer of the Firecracker open source project. This position also involves on-call responsibilities, which is typically done once every 8 weeks. We strive to keep this down and ensure our systems are fault tolerant. Our team values work-life balance and we respect each others time.

At Amazon, we are dedicated to making new team members feel welcome and included. We are a team that strives to grow each other through task assignments, mentorship, and trainings. As an Amazonian, you’ll work with some of the most talented engineers in our industry. We believe in attracting, developing and retaining talent from diverse backgrounds. We value different perspectives and looking for team players who are working effectively with teams of diverse peers.

[1] https://github.com/firecracker-microvm/firecracker
[2] https://aws.amazon.com/lambda
[3] https://firecracker-microvm.github.io

##### Basic Qualifications

- Experience (non-internship) in professional software development
- Experience using Linux, demonstrating proficiency with associated tools or languages
- Interest, knowledge, and experience in the areas low-level software engineering and/or systems programming.
- Passionate about working in the open source community.

##### Preferred Qualifications

- Experience in Linux OS and network troubleshooting, or experience in Linux and Networking protocols
- Experience in the areas of low-level software engineering and/or systems programming, for example with Linux, C, C++, or Rust

### 3.2 Kernel / Hypervisor Engineer, Firecracker

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel / Hypervisor Engineer, Firecracker |
| 팀/조직 | AWS — Firecracker |
| 근무지 | Cambridge, England, GBR |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-09-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10531680/kernel-hypervisor-engineer-firecracker |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join us at AWS Lambda in building global scale compute platforms. We focus on serverless & container virtualization technologies, on trusted compute, and on server fleet tooling. We invent, build, and own building blocks that are the foundation of the cloud. This is an exciting opportunity for you to create new products and services of an innovative team that feels like a start-up!
We are looking for a new teammate who is enthusiastic, curious, empathic, motivated, reliable, with a good sense of ownership, and a drive to invent. In this role, you will work on Firecracker [1], an open source virtualization technology that is purpose-built for creating and managing secure, multi-tenant container and function-based services that provide serverless operational models. . Firecracker is deployed globally as part of AWS Lambda [2], Aurora D-SQL, and other AWS Services. Firecracker is also integrated by 10+ teams beyond AWS as part of their platforms [3]. Firecracker has an ambitious multi-year roadmap of tackling impactful and interesting opportunities in the quickly expanding ephemeral compute space - come help us make history!

Your main goal will be to create long-term customer value. You will: work to understand our customers' needs and engineer new features to meet them; own and automate operations; contribute new ideas and methods to continuously improve quality and development efficiency; innovate in the area of ephemeral compute platforms; and be a maintainer of the Firecracker open source project. This position also involves on-call responsibilities, which is typically done once every 8 weeks. We strive to keep this down and ensure our systems are fault tolerant. Our team values work-life balance and we respect each others time.

At Amazon, we are dedicated to making new team members feel welcome and included. We are a team that strives to grow each other through task assignments, mentorship, and trainings. As an Amazonian, you’ll work with some of the most talented engineers in our industry. We believe in attracting, developing and retaining talent from diverse backgrounds. We value different perspectives and looking for team players who are working effectively with teams of diverse peers.

[1] https://github.com/firecracker-microvm/firecracker
[2] https://aws.amazon.com/lambda
[3] https://firecracker-microvm.github.io

##### Basic Qualifications

- Experience (non-internship) in professional software development
- Interest, knowledge, and experience in the areas low-level software engineering and/or systems programming.
- Passionate about working in the open source community.

##### Preferred Qualifications

- Experience in the areas of low-level software engineering and/or systems programming, for example with Linux, C, C++, or Rust

### 3.3 Kernel / Hypervisor Engineer, Firecracker

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel / Hypervisor Engineer, Firecracker |
| 팀/조직 | AWS — Firecracker |
| 근무지 | Dublin, IRL |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-08-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10516091/kernel-hypervisor-engineer-firecracker |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join us at AWS Lambda in building global scale compute platforms. We focus on serverless & container virtualization technologies, on trusted compute, and on server fleet tooling. We invent, build, and own building blocks that are the foundation of the cloud. This is an exciting opportunity for you to create new products and services of an innovative team that feels like a start-up!
We are looking for a new teammate who is enthusiastic, curious, empathic, motivated, reliable, with a good sense of ownership, and a drive to invent. In this role, you will work on Firecracker [1], an open source virtualization technology that is purpose-built for creating and managing secure, multi-tenant container and function-based services that provide serverless operational models. Firecracker is deployed globally as part of AWS Lambda [2], Aurora D-SQL, and other AWS Services. Firecracker is also integrated by 10+ teams beyond AWS as part of their platforms [3]. Firecracker has an ambitious multi-year roadmap of tackling impactful and interesting opportunities in the quickly expanding ephemeral compute space - come help us make history!

Your main goal will be to create long-term customer value. You will: work to understand our customers' needs and engineer new features to meet them; own and automate operations; contribute new ideas and methods to continuously improve quality and development efficiency; innovate in the area of ephemeral compute platforms; and be a maintainer of the Firecracker open source project. This position also involves on-call responsibilities. We strive to keep this down and ensure our systems are fault tolerant. Our team values work-life balance and we respect each others time.

At Amazon, we are dedicated to making new team members feel welcome and included. We are a team that strives to grow each other through task assignments, mentorship, and trainings. As an Amazonian, you’ll work with some of the most talented engineers in our industry. We believe in attracting, developing and retaining talent from diverse backgrounds. We value different perspectives and looking for team players who are working effectively with teams of diverse peers.

[1] https://github.com/firecracker-microvm/firecracker
[2] https://aws.amazon.com/lambda
[3] https://firecracker-microvm.github.io

##### Basic Qualifications

- Experience (non-internship) in professional software development
- Interest, knowledge, and experience in the areas low-level software engineering and/or systems programming.
- Passionate about working in the open source community.

##### Preferred Qualifications

- Experience in the areas of low-level software engineering and/or systems programming, for example with Linux, C, C++, or Rust

### 3.4 Kernel / Hypervisor Engineer, Firecracker

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel / Hypervisor Engineer, Firecracker |
| 팀/조직 | AWS — Firecracker |
| 근무지 | Dublin, IRL |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-06-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10442383/kernel-hypervisor-engineer-firecracker |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join us at AWS Lambda in Dublin, Ireland, building Firecracker - the open-source virtual machine monitor (VMM) purpose-built for serverless and container workloads. Firecracker runs at global scale as the foundation of AWS Lambda, Aurora D-SQL, and other AWS services, and is integrated by 10+ external teams as part of their platforms.

We are looking for a Kernel / Hypervisor Engineer who is passionate about low-level systems programming and wants to push the boundaries of virtualization technology. In this role, you will work at the intersection of hardware and software - designing and implementing hypervisor components, device emulation, memory management, and guest-host interfaces in Rust on Linux/KVM. Your work will directly impact the security, performance, and efficiency of compute infrastructure serving millions of customers.

Key job responsibilities
\* Design, develop, and maintain hypervisor and VMM components in Rust, including virtual device emulation, memory management, and vCPU scheduling.
\* Optimize boot latency, memory footprint, and I/O throughput for ephemeral microVM workloads at global scale.
\* Harden the security boundary between guest and host, contributing to threat modeling and implementing isolation mechanisms.
\* Contribute to the upstream Linux kernel where needed to support Firecracker's roadmap.
\* Mentor and coach junior engineers, drive code quality through reviews, and champion best practices.
\* Participate in on-call rotation to ensure operational excellence of Firecracker-based services.

A day in the life
Your day might start by reviewing pull requests on the Firecracker open-source repository, providing feedback to community contributors or teammates. You then dive into implementing a new virtio device or optimizing a hot path in the VMM, writing Rust and reasoning about memory safety and performance trade-offs. After lunch, you collaborate with an internal AWS service team that consumes Firecracker to debug a subtle guest-host interaction - perhaps a vCPU scheduling anomaly or an unexpected memory mapping behavior. You wrap up by writing a design doc for an upcoming kernel interface change, getting input from colleagues across the team. Throughout the day, you balance deep technical work with collaboration, working in the open on GitHub alongside a global community.

About the team
We are the Compute Capsule team within AWS Lambda, based in Dublin, Ireland. We own Firecracker end-to-end - from its open-source development on GitHub to its deployment at scale inside AWS. We focus on serverless and container virtualization, trusted compute, and server fleet tooling. We value work-life balance, respect each other's time, and invest in growing every team member through mentorship, challenging assignments, and training. We believe diverse perspectives make us stronger and actively seek team players who thrive in collaborative, inclusive environments.

##### Basic Qualifications

- Experience (non-internship) in professional software development
- Hands-on experience with low-level systems programming (e.g., kernel, hypervisor, firmware, or embedded systems)
- Proficiency in at least one systems language: C, C++, or Rust
- Solid understanding of Linux internals (syscalls, memory management, process Experience with virtualization technologies (KVM, Xen, QEMU, or similar)

##### Preferred Qualifications

- Experience with Rust in production systems
- Contributions to open-source projects (kernel, hypervisor, or systems tooling)
- Experience with device emulation or virtio
- Familiarity with hardware-assisted virtualization (Intel VT-x, AMD-V, or Arm virtualization extensions)
- Knowledge of performance profiling and optimization at the systems level (perf, ftrace, eBPF)
- Bachelor's degree or higher in Computer Science, Engineering, or a related field.

### 3.5 Kernel/Hypervisor Engineer, EC2 Core Compute

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel/Hypervisor Engineer, EC2 Core Compute |
| 팀/조직 | AWS — EC2 Core Compute |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-10-27 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10590678/kernel-hypervisor-engineer-ec2-core-compute |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute is looking for an experienced Kernel & Hypervisor Engineer for one of our virtualization organizations. As part of the team, you will be given the chance to have a significant impact on our systems, our business and most importantly our customers, working in diverse work environment with a flexible schedule.

You will be building the lowest layer of the Amazon Web Services software stack, developing the EC2 Nitro Hypervisor for AWS, operating the hardware and off-host software components and engineering new EC2 Nitro instance families. You will have the opportunity to innovate, make new engineering proposals, and explore new areas.

For more information please feel free to visit https://aws.amazon.com/ec2/nitro/

Utility Computing (UC)

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Take end to end ownership of the software development life cycle: You will build new solutions across the virtualization software stack; developing virtualization components and automating infrastructure flows. This includes design, testing and deployment.

- Drive operational excellence, improving the quality of the hypervisor and our instance platforms.

- Influence and contribute to the technological roadmap of your team.

- Work with other EC2 teams like hardware, software and firmware groups across the globe, driving innovative solutions.

- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

A day in the life
You will:

- Work with your manager and other engineers in delivering to the roadmap.
- Focus on high quality delivery and operational excellence.
- Solve technical challenges impacting our customers.

About the team
EC2 Core Compute has a two-fold mission:

- Leave no customer workload on-premises by engineering new EC2 instance families with latest generation of CPUs
- Build the most secure, performant and feature-rich virtualization technology in the cloud.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve.

##### Basic Qualifications

- Experience working with Linux
- Experience in professional, non-internship software development, or experience in embedded development in C/C++
- Experience in computer architecture, or experience leading the architecture and design (architecture, design patterns, reliability and scaling) of new and current systems
- Knowledge of UNIX/Linux operating system

##### Preferred Qualifications

- 4+ years of Linux operating systems experience
- Experience with virtualization (Hypervisors, VMware, Xen), or experience in Linux/RHEL
- Experience in performant kernel development (CUTLASS, FlashInfer), or experience with interrupt service routines

USA, CA, SANTA CLARA - 165,200.00 - 223,600.00 USD annually

### 3.6 Kernel/Hypervisor Engineer, EC2 Core Compute

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel/Hypervisor Engineer, EC2 Core Compute |
| 팀/조직 | AWS — EC2 Core Compute |
| 근무지 | Berlin, Berlin, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-10-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10574725/kernel-hypervisor-engineer-ec2-core-compute |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute is looking for an experienced Kernel & Hypervisor Engineer for one of our virtualization organizations. As part of the team, you will be given the chance to have a significant impact on our systems, our business and most importantly our customers, working in diverse work environment with a flexible schedule.

You will be building the lowest layer of the Amazon Web Services software stack, developing the EC2 Nitro Hypervisor for AWS, operating the hardware and off-host software components and engineering new EC2 Nitro instance families. You will have the opportunity to innovate, make new engineering proposals, and explore new areas.

For more information please feel free to visit https://aws.amazon.com/ec2/nitro/

EC2 Core Compute is a part of AWS Utility Computing (UC) which provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Take end to end ownership of the software development life cycle: You will build new solutions across the virtualization software stack; developing virtualization components and automating infrastructure flows. This includes design, testing and deployment.

- Drive operational excellence, improving the quality of the hypervisor and our instance platforms.

- Influence and contribute to the technological roadmap of your team.

- Work with other EC2 teams like hardware, software and firmware groups across the globe, driving innovative solutions.

- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

A day in the life
You will:

- Work with your manager and other engineers in delivering to the roadmap.
- Focus on high quality delivery and operational excellence.
- Solve technical challenges impacting our customers.

About the team
EC2 Core Compute has a two-fold mission:

- Leave no customer workload on-premises by engineering new EC2 instance families with latest generation of CPUs
- Build the most secure, performant and feature-rich virtualization technology in the cloud.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve.

##### Basic Qualifications

- Professional experience working on the Linux Kernel
- Professional experience in C programming
- Proficient in at least one CPU architecture such as x86 or ARM
- Understanding of operating system internals

##### Preferred Qualifications

- Extensive professional experience working on the Linux Kernel
- Extensive professional experience in C programming
- Professional experience working on a hypervisor, such as kvm, xen or hyper-v
- Solid understanding of performance-critical areas of the Linux Kernel

### 3.7 Kernel/Hypervisor Engineer, EC2 Core Compute

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel/Hypervisor Engineer, EC2 Core Compute |
| 팀/조직 | AWS — EC2 Core Compute |
| 근무지 | Berlin, Berlin, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-10-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10574791/kernel-hypervisor-engineer-ec2-core-compute |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute is looking for an experienced Kernel & Hypervisor Engineer for one of our virtualization organizations. As part of the team, you will be given the chance to have a significant impact on our systems, our business and most importantly our customers, working in diverse work environment with a flexible schedule.

You will be building the lowest layer of the Amazon Web Services software stack, developing the EC2 Nitro Hypervisor for AWS, operating the hardware and off-host software components and engineering new EC2 Nitro instance families. You will have the opportunity to innovate, make new engineering proposals, and explore new areas.

For more information please feel free to visit https://aws.amazon.com/ec2/nitro/

EC2 Core compute is a part of AWS Utility Computing (UC) which provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Take end to end ownership of the software development life cycle: You will build new solutions across the virtualization software stack; developing virtualization components and automating infrastructure flows. This includes design, testing and deployment.

- Drive operational excellence, improving the quality of the hypervisor and our instance platforms.

- Influence and contribute to the technological roadmap of your team.

- Work with other EC2 teams like hardware, software and firmware groups across the globe, driving innovative solutions.

- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

A day in the life
You will:

- Work with your manager and other engineers in delivering to the roadmap.
- Focus on high quality delivery and operational excellence.
- Solve technical challenges impacting our customers.

About the team
EC2 Core Compute has a two-fold mission:

- Leave no customer workload on-premises by engineering new EC2 instance families with latest generation of CPUs
- Build the most secure, performant and feature-rich virtualization technology in the cloud.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve.

##### Basic Qualifications

- Professional experience working on the Linux Kernel
- Professional experience in C/C++ programming
- Proficient in at least one CPU architecture such as x86 or ARM
- Understanding of operating system internals

##### Preferred Qualifications

- Extensive professional experience working on the Linux Kernel
- Extensive professional experience in C programming
- Professional experience working on a hypervisor, such as kvm, xen or hyper-v
- Solid understanding of performance-critical areas of the Linux Kernel

### 3.8 Kernel/Hypervisor Engineer, EC2 Core Compute

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel/Hypervisor Engineer, EC2 Core Compute |
| 팀/조직 | AWS — EC2 Core Compute |
| 근무지 | Berlin, Berlin, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-06-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10459788/kernel-hypervisor-engineer-ec2-core-compute |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute is looking for an experienced Kernel & Hypervisor Engineer for one of our virtualization organizations. As part of the team, you will be given the chance to have a significant impact on our systems, our business and most importantly our customers, working in diverse work environment with a flexible schedule.

You will be building the lowest layer of the Amazon Web Services software stack, developing the EC2 Nitro Hypervisor for AWS, operating the hardware and off-host software components and engineering new EC2 Nitro instance families. You will have the opportunity to innovate, make new engineering proposals, and explore new areas.

For more information please feel free to visit https://aws.amazon.com/ec2/nitro/

Utility Computing (UC)

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Take end to end ownership of the software development life cycle: You will build new solutions across the virtualization software stack; developing virtualization components and automating infrastructure flows. This includes design, testing and deployment.

- Drive operational excellence, improving the quality of the hypervisor and our instance platforms.

- Influence and contribute to the technological roadmap of your team.

- Work with other EC2 teams like hardware, software and firmware groups across the globe, driving innovative solutions.

- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

A day in the life
You will:

- Work with your manager and other engineers in delivering to the roadmap.
- Focus on high quality delivery and operational excellence.
- Solve technical challenges impacting our customers.

About the team
EC2 Core Compute has a two-fold mission:

- Leave no customer workload on-premises by engineering new EC2 instance families with latest generation of CPUs
- Build the most secure, performant and feature-rich virtualization technology in the cloud.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve.

##### Basic Qualifications

- Professional experience working on the Linux Kernel
- Professional experience in C programming
- Proficient in at least one CPU architecture such as x86 or ARM
- Understanding of operating system internals

##### Preferred Qualifications

- Extensive professional experience working on the Linux Kernel
- Extensive professional experience in C programming
- Professional experience working on a hypervisor, such as kvm, xen or hyper-v
- Solid understanding of performance-critical areas of the Linux Kernel

### 3.9 Kernel/OS Engineer, AWS EC2 Nitro Operating System

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel/OS Engineer, AWS EC2 Nitro Operating System |
| 팀/조직 | AWS — AWS EC2 Nitro Operating System |
| 근무지 | Santa Clara, California, USA; Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10574205/kernel-os-engineer-aws-ec2-nitro-operating-system |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS EC2 Nitro powers the world's largest, fastest-growing, and most feature-rich compute cloud. Built from the ground up for virtualization at global scale, Nitro is a fully custom stack of hardware, firmware, and software that enables EC2 to support Intel, AMD, and AWS's own Graviton processors - while setting industry benchmarks for security and performance. With our [Nitro System](https://aws.amazon.com/ec2/nitro/), we break apart traditional hypervisor functions like CPU virtualization, storage, and networking, and offload them to dedicated hardware and software. This enables us to deliver practically all of the resources of a server to customer instances, innovate faster, increase security, deliver new instance types, and reduce customer cost.

The Nitro Linux team owns the secure, embedded Linux environment at the heart of this system. We build and maintain the operating system that integrates with the Nitro control plane and powers live updates, metrics collection, core dump handling, and system health monitoring across AWS's global infrastructure. Linux, ash, C, lua, Rust - join us for embedded software systems at cloud scale!

Key job responsibilities
- Research, design, and implement Linux kernel changes to meet business requirements
- Drive kernel development for next-generation EC2 compute platforms
- Bring up Linux on new hardware platforms and custom silicon
- Debug complex, system-level, multi-component issues across layers from kernel to application
- Profile system performance and drive optimizations across the software stack
- Develop tooling for performance characterization, qualification, and deployment
- Deliver production-quality code and support its operation in production environments
- Collaborate across hardware, firmware, systems, and application software teams
- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 165,200.00 - 223,600.00 USD annually
USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.10 Kernel/OS Engineer, EC2 Nitro Instance Lifecycle Management

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Kernel/OS Engineer, EC2 Nitro Instance Lifecycle Management |
| 팀/조직 | AWS — EC2 Nitro Instance Lifecycle Management |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10574724/kernel-os-engineer-ec2-nitro-instance-lifecycle-management |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute drives the planet’s largest, fastest growing and most feature-rich compute cloud. Nitro is AWS’ ground-up design for virtualization at global scale built on a fully custom stack of hardware, firmware and applications. Nitro has enabled EC2 to support Intel, AMD and Amazon’s custom silicon - the Graviton processor family - while raising the industry bar for security and performance across our product line. We integrate hardware, firmware, application software and services to deliver new virtualized and bare-metal compute platforms for companies from startups through the Fortune 500.

As a skilled engineer with expertise in C, you'll work on software that provide essential services to customer instances and EC2 dataplane applications. This role offers unique opportunities to design and build high-performance, reliable services that operate at massive scale to ensure customers are able to launch instances successfully while simultaneously protecting droplet resources from potential security threats.

This position requires an engineer who thrives in an embedded systems environment and can deliver robust solutions for the infrastructure that underpins AWS services. You'll help shape the future of cloud computing by creating efficient, scalable, and secure services that operate close to the hardware. Your contributions will directly impact customer experience and the performance of one of the world's largest cloud platforms.

Key job responsibilities
- You will be responsible for designing, developing, testing, and deploying large-scale software running across AWS data centers.
- You will collaborate closely with EC2 teams to help curate the team’s roadmap. You will also drive the system architecture, spearhead best practices that enable a quality product, and help coach and develop junior engineers.
- A successful candidate will have an established background in engineering large scale software systems, a strong technical ability, great communication skills, and a motivation to achieve results in a fast paced environment.
- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

A day in the life
Your day begins with a quick team standup to align on priorities and discuss any operational issues that need attention. You'll spend time designing new components for our embedded services or enhancing existing ones, writing efficient code in C or Rust, and collaborating with teammates on technical reviews. You might debug complex issues affecting service performance, optimize critical paths in the codebase, or work on improving security mechanisms. Throughout the day, you'll coordinate with partner teams to ensure smooth integration between services and regularly validate that your solutions meet the high reliability standards required for AWS infrastructure.

About the team
We play critical role in managing EC2 instances that utilize the Nitro system. We handle a diverse set of responsibilities related to the lifecycle, and hardware management of EC2 instances. The team owns key responsibilities that includes EC2 Instances life cycle management on the Nitro platform to manage instance creation, execution and termination by coordinating with other on-instance components such as Hypervisor, Networking and Storage services. We're passionate about solving challenging problems at the intersection of hardware and software, creating high-performance services that operate at massive scale.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- Professional experience working on the Linux Kernel
- Professional experience in C programming
- Proficient in at least one CPU architecture such as x86 or ARM
- Understanding of operating system internals

##### Preferred Qualifications

- Extensive professional experience working on the Linux Kernel
- Extensive professional experience in C programming
- Professional experience working on a hypervisor, such as kvm, xen or hyper-v
- Solid understanding of performance-critical areas of the Linux Kernel

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.11 Linux Kernel Engineer, Amazon Linux

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Linux Kernel Engineer, Amazon Linux |
| 팀/조직 | AWS — Amazon Linux |
| 근무지 | Dresden, Saxony, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-11-03 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10590675/linux-kernel-engineer-amazon-linux |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=linux+kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Amazon Linux is the operating system distribution on which Amazon, AWS services and many enterprise customers run on. The Linux kernel provides the core functionality, security boundaries, and performance characteristics that allow our customers to make use of the latest EC2 and AWS functionality.

We are looking for a Linux Kernel Engineer to join our Dresden based team. Kernel Development Engineers implement the team's technical direction in cooperation with the upstream Linux community. They dive into reported kernel issues and provide detailed analysis and changes that can be upstreamed. At this level they doing so independently while seeking feedback from technical peers, while influencing the technical direction of the team.

The baseline individual for this role will have demonstrated their ability to navigate the Linux kernel code base and is starting contribute upstream. Development skills for tooling and automation is required. Knowledge in Linux kernel internals is required for this role. An understanding of and experience in contributing to open source projects is a plus.
Amazon Linux is a part of AWS Utility Computing (UC) which provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Provide secure, stable, performant Linux kernel builds for Amazon Linux.
- Diagnose performance regressions, crashes, and develop Linux kernel code fixes suitable for upstream
- Interact with the upstream Linux kernel community
- Plan, design and develop new Kernel functionality as needed
- Over time mentor and hire engineers
- This role includes on-call responsibilities, usually 12 hour daytime in partnership with the US based sister team.

About the team
The team maintains the Linux kernel for Amazon Linux, a GNU/Linux distribution with significant usage in EC2, AWS products, and internal infrastructure. It shares responsibility for the security of the components, with a focuses on performance engineering and developing features that makes the kernel easier to consume.

Have a look at the city, the office and team life...
https://www.youtube.com/watch?v=4zA2UQIXdmE

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- Knowledge of professional software engineering & best practices for full software development life cycle, including coding standards, software architectures, code reviews, source control management, continuous deployments, testing, and operational excellence
- Experience in embedded development in C/C++

##### Preferred Qualifications

- Knowledge of system performance, memory management, and parallel computing principles
- Experience writing low level drivers
- A history of Linux kernel development, low level device driver development, or equivalent

### 3.12 Linux Kernel Engineer, Amazon Linux

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Linux Kernel Engineer, Amazon Linux |
| 팀/조직 | AWS — Amazon Linux |
| 근무지 | Dresden, Saxony, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-10-27 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10590194/linux-kernel-engineer-amazon-linux |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=linux+kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Amazon Linux is the operating system distribution on which Amazon, AWS services and many enterprise customers run on. The Linux kernel provides the core functionality, security boundaries, and performance characteristics that allow our customers to make use of the latest EC2 and AWS functionality.

We are looking for a Linux Kernel Engineer to join our Dresden based team. Kernel Development Engineers implement the team's technical direction in cooperation with the upstream Linux community. They dive into reported kernel issues and provide detailed analysis and changes that can be upstreamed. At the Senior level they doing so independently, leading others while setting the quality bar and technical direction.

The baseline individual for this role will have demonstrated their ability to contribute to the Linux kernel, along with development skills for tooling, automation and Gen AI application. Knowledge in Linux kernel internals is required for this role. An understanding of and experience in contributing to open source projects is a plus.
Amazon Linux is a part of AWS Utility Computing (UC) which provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Provide secure, stable, performant Linux kernel builds for Amazon Linux.
- Diagnose performance regressions, crashes, and develop Linux kernel code fixes suitable for upstream
- Interact with the upstream Linux kernel community
- Plan, design and develop new Kernel functionality as needed
- Over time mentor and hire engineers
- This role includes on-call responsibilities, usually 12 hour daytime in partnership with the US based sister team.

About the team
The team maintains the Linux kernel for Amazon Linux, a GNU/Linux distribution with significant usage in EC2, AWS products, and internal infrastructure. It shares responsibility for the security of the components, with a focuses on performance engineering and developing features that makes the kernel easier to consume.

Have a look at the city, the office and team life...
https://www.youtube.com/watch?v=4zA2UQIXdmE

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- Experience as a mentor, tech lead or leading an engineering team
- A history of Linux kernel development, low level device driver development, or equivalent

##### Preferred Qualifications

- Knowledge of system performance, memory management, and parallel computing principles
- Experience with open source tools and resources

### 3.13 Principal Engineer, EC2

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Principal Engineer, EC2 |
| 팀/조직 | AWS — EC2 |
| 근무지 | Berlin, Berlin, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2025-07-23 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/3041640/principal-engineer-ec2 |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

As a Principal Engineer on EC2 in the Accelerated Nitro team, you will have the opportunity to make a significant impact on the core infrastructure powering Amazon Web Services. You will be at the forefront of developing the next generation of EC2 instance families, driving innovations in virtualization, hardware acceleration, and cloud computing.

The EC2 Accelerated Nitro team focuses on building highly efficient and secure hypervisors, as well as integrating advanced hardware accelerators like GPUs and FPGAs into the EC2 instance families. This enables us to deliver near bare-metal performance and support a wide range of workloads, from machine learning and high-performance computing to graphics processing.

In this role, you will:

 - Lead the Development of Core EC2 Capabilities: Spearhead the design and architecture of new EC2 instance features, from CPU scheduling and memory management to device emulation and PCIe subsystem integration. Your technical guidance will shape the roadmap and implementation across multiple global teams.
 - Advance Virtualization Security: Drive security-focused initiatives that enhance the integrity and resilience of our virtualization platform, ensuring the highest standards of data protection for our customers.
 - Mentor and Grow Engineering Talent: Leverage your deep technical expertise to develop other engineers, providing architecture reviews, design proposals, and hands-on coding support to elevate the skills of the broader team.
 - Influence the Future of Cloud Computing: Contribute your thinking to shape the technological direction of EC2 instances and features, advocating for innovative solutions that deliver exceptional performance and value to our customers.

This role is exclusively based in our Berlin, Germany office. The successful candidate must be willing and able to be physically present in the Berlin office every day to collaborate closely with the cross-functional engineering and product teams driving the development of our next-generation EC2 instance families. Remote work arrangements or locating in another Amazon office are not possible for this role. This level of dedicated, on-site participation is essential to the effective execution and advancement of this strategic cloud computing initiative.

To excel in this role, you will need a proven track record as a solid technical Principal Engineer, with expertise in low-level system software, hardware acceleration, and cloud infrastructure. You should also possess strong leadership abilities, the capacity to thrive in a fast-paced, startup-like environment, and a passion for mentoring and developing engineering talent.

If you are excited by the prospect of redefining the boundaries of cloud computing, and are able to commit to full-time, in-person work in our Berlin office, we encourage you to apply for this transformative Principal Engineer opportunity on the EC2 Accelerated Nitro team.

This is your opportunity to drive strategic programs with visibility to the highest levels of the company, while working with new technologies and talented, passionate teams. Are you ready to redefine the economics of large-scale computing?

Utility Computing (UC) AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon's Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS's services and features apart in the industry. As a member of the UC organization, you'll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS. Within AWS UC, Amazon Dedicated Cloud (ADC) roles engage with AWS customers who require specialized security solutions for their cloud services.

Key job responsibilities
 - Deliver new EC2 instance platforms by giving technical guidance to multiple teams across different time zones and locations, and working closely with product managers and technical program managers.
 - Drive virtualization-related security initiatives.
 - Design and architect new EC2 instance features and deliver them by growing other engineers.
 - Influence and contribute to the technological roadmap of EC2 instances and features, through compelling customer justification.
 - Improve the efficiency of their organization by offering technical solutions to operational bottlenecks.

A day in the life
As a Principal Engineer in the EC2 Accelerated Platforms and Hypervisor organization, you'll drive technical excellence across multiple high-impact initiatives. Your typical day includes:
 - Technical Leadership: Overseeing strategic projects while collaborating with internal teams, external partners, and customers to provide technical vision for next-generation EC2 instance types and hypervisor features.
 - Design and Innovation: Creating prototypes that validate concepts and establish timelines, developing design documents that guide engineering efforts across organizations.
 - Hands-on Engineering: Actively participating in development, debugging, and release management to deliver customer value on schedule.
 - Strategic Planning: Partnering with management on progress reporting and future planning to effectively prioritize initiatives across the organization.

About the team
The EC2 Accelerated Nitro team has a bold mission: to leave no customer workload on-premises and build the most feature-rich virtualization platform in the cloud. The team develops new EC2 instance families powered by the latest hardware accelerators, enabling customers to run their most demanding workloads with unparalleled performance, efficiency, and cost-effectiveness. Simultaneously, the team enhances the Nitro virtualization system, pushing the boundaries of cloud computing through innovations in memory management, security, and live migration, giving customers unprecedented flexibility, reliability, and control.

At the core of the team's two-fold mission is a relentless drive to engineer new capabilities that eliminate any remaining barriers for customers to fully embrace the cloud. The team solves high-impact, technically complex challenges that are shaping the future of cloud computing, from developing the next generation of hardware-accelerated instance types to building the most feature-rich virtualization technology available.
If you are excited by the prospect of redefining the boundaries of cloud infrastructure and enabling customers to run any workload in the cloud, we encourage you to explore this transformative Principal Engineer opportunity on the EC2 Accelerated Nitro team.

About AWS
Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (diversity) conferences, inspire us to never stop embracing our uniqueness.
Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- Master's degree in computer science or equivalent
- Experience in networking, multi-threaded applications, interprocess communication, and complex software development
- Experience optimizing for short term execution while planning for long term technical capabilities
- Experience developing an operating system kernel or production hypervisor
- Proficiency in at least one CPU architecture, such as x86 or ARM
- Experience growing other engineers and working in diverse teams
- Excellent English verbal and written communication skills

##### Preferred Qualifications

- Experience influencing groups outside their own VP from architecture perspective
- Experience creating architectural vision
- Experience enhancing the security posture of a kernel or hypervisor
- Experience resolving complex issues in the interactions between software and hardware, including working with PCIe internals and the interactions between software and hardware
- Proficient in both x86 and ARM CPU architectures.

### 3.14 Principal Engineer, Nitro System, EC2

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Principal Engineer, Nitro System, EC2 |
| 팀/조직 | AWS — Nitro System, EC2 |
| 근무지 | Berlin, Berlin, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-07-30 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10488570/principal-engineer-nitro-system-ec2 |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 is seeking an experienced Principal Engineer to drive technical excellence across our Nitro System organization. You will architect the future of EC2 virtualization, leading innovation in the Nitro Hypervisor, Instance Features including Nitro Enclaves and Confidential Computing, Nitro Card virtualization components, and the engineering of new EC2 Core Platforms—directly impacting millions of customers running workloads on AWS.

As a Principal Engineer, you will shape the technical strategy for one of the most critical systems in cloud computing, working at the intersection of hardware and software to deliver near bare-metal performance with industry-leading security. This role offers the opportunity to influence the architecture of systems processing billions of customer requests daily while mentoring engineers and driving cross-organizational technical decisions.

Key job responsibilities
- Define and drive the technical roadmap for Nitro Hypervisor, Nitro Card components, and EC2 Core Platform engineering across multiple quarters
- Architect and implement Nitro Hypervisor features supporting new instance families across Intel, AMD, and Graviton processors
- Lead development of Nitro Card firmware bundles and system services running on virtualization hardware
- Participate in end-to-end technical delivery for new EC2 Core Platform bring-up, from hardware specifications through production deployment
- Design and deliver confidential computing capabilities including Nitro Enclaves, memory encryption, and cryptographic attestation
- Lead deep-dive investigations for complex production issues spanning hypervisor, firmware, hardware, and control plane interactions
- Mentor and grow engineers across multiple teams through code reviews, design reviews, and hands-on technical guidance
- Drive kernel upgrades to latest LTS versions while maintaining backward compatibility and minimizing downstream patch footprint
- Design qualification processes for new platforms ensuring high reliability and minimal annual failure rates
- Participate in on-call rotation providing expert-level support for production systems and drive operational excellence initiatives

A day in the life
As a Principal Engineer in the EC2 Nitro System organization, you will oversee multiple projects collaborating with internal and external organizations. Projects range from designing and launching next generation EC2 Core Platforms to building Nitro Hypervisor features, Nitro Card components, and confidential computing capabilities. You'll participate in day-to-day development, debugging, and release management to deliver customer value. Your work spans collaboration across time zones, including the US West Coast, engaging with Nitro Firmware, Launch, hardware engineering, control plane, and service teams. You'll balance hands-on technical work with strategic leadership through architecture reviews and mentorship.

About the team
The EC2 team builds the foundation of modern cloud computing, delivering the Nitro System that powers millions of instances globally. Our mission is providing customers with near bare-metal performance while maintaining industry-leading security. You'll collaborate with engineers across firmware, hardware, control plane, and service teams to solve complex problems at the hardware-software intersection—from hypervisor optimizations to confidential computing features protecting customer workloads. Based in Berlin, we're a global team that values technical excellence, continuous learning, and sustainable engineering practices. You'll help customers run their most critical workloads securely and efficiently.

##### Basic Qualifications

- Bachelor's degree in Computer Science, Engineering, or related field, or equivalent experience
- Experience in professional software development building scalable production systems
- Experience with systems programming in C/C++ or similar low-level languages
- Experience with systems software, embedded systems or distributed systems
- Experience leading technical initiatives across multiple teams
- Proficiency in software engineering practices for the full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations
- Experience communicating with peers, technical teams, and senior management to collect requirements and describe technical designs
- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving

##### Preferred Qualifications

- Master's degree or Ph.D. in Computer Science, Engineering, or related field
- Experience with firmware development (BIOS, UEFI, embedded systems)
- Background in hardware-software co-design or platform engineering
- Experience with high-performance computing, real-time systems, or bare-metal optimization
- Strong verbal and written communication skills with ability to present complex technical information clearly to diverse audiences
- Strong analytical and problem-solving skills with ability to navigate ambiguity
- Experience mentoring engineers and providing technical leadership across organizations
- Track record of delivering complex, cross-functional projects from concept to production

### 3.15 Principal Software Engineer, AWS Lambda

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Principal Software Engineer, AWS Lambda |
| 팀/조직 | AWS — AWS Lambda |
| 근무지 | Dublin, IRL |
| 경력 요건 | 12+ years of professional software development experience, with significant depth in systems programming. |
| 고용형태 | full-time |
| 게시일 | 2026-05-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10433945/principal-software-engineer-aws-lambda |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=linux+kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Are you passionate about building the foundational systems that power serverless computing for millions of customers worldwide? AWS Lambda is looking for a Principal Engineer to join our Lambda Experience team in Dublin, Ireland, where you will define the technical vision and drive the architecture for the Lambda execution environment, the system that execute customer code across the globe.

AWS Lambda is one of the fastest-growing services in AWS and sits at the heart of serverless computing. The Lambda execution environment is responsible for securely launching and managing the compute environment where customer code runs. This includes the orchestration of microVM-based isolation using Firecracker, the management of execution environments, and the runtime interfaces that bridge customer code with the Lambda platform. The systems you will work on process millions of invocations per second, operate across multiple AWS Regions, and must deliver consistently low latency while maintaining the highest standards of security and isolation.

As a Principal Engineer on this team, you will own the long-term technical strategy for the Lambda execution environment, working at the intersection of systems programming, virtualization, and cloud infrastructure. You will design and build the next generation of execution environment management, tackle challenges in cold start optimization, resource scheduling, and multi-tenant isolation, and drive the evolution of our Rust and Linux kernel-level components so that, among other things, they are ready to carry our customers’ next generation workloads, including agentic ones. You will operate as both a hands-on builder and a strategic technical leader — writing production code in Rust and C while simultaneously shaping the architectural direction of the Lambda Dublin organization across multiple levels.

You will also play a critical role in growing the engineering team. With strong senior engineers who are deep technically but still developing their strategic thinking and organizational influence, you will mentor and coach the next generation of senior technical leaders. You will establish engineering standards, lead design reviews, and create the technical culture that enables the team to operate at the highest level.

Key job responsibilities
- Define and drive the long-term technical strategy for the Lambda execution environment, ensuring alignment with the broader Lambda and AWS Compute vision.

- Architect and build systems for execution environment management, cold start optimization, and resource scheduling at massive scale.

- Write production code in Rust and C, contributing directly to the most complex and critical components of the execution environment.

- Lead the design and evolution of microVM orchestration, working closely with the Firecracker virtualization stack and Linux kernel interfaces.

- Drive cross-team technical alignment with other Lambda teams, and adjacent AWS Serverless, Container and Compute teams.

- Mentor and develop senior engineers, helping them grow in strategic thinking, influence, and organization-level impact.

- Establish and raise the engineering bar through design reviews, technical standards, and operational excellence practices.

- Represent the Lambda Experience team in senior technical forums across AWS, influencing the direction of serverless compute infrastructure.

A day in the life
You may start your morning reviewing operational metrics for the Lambda Execution Environment, looking at invocation latency percentiles, cold start performance, and resource utilization trends across AWS Regions. You may join a design review where a senior engineer is proposing a new approach to execution environment caching — you will ask probing questions, help them think through edge cases, and guide them toward a solution that balances performance with security isolation.

Mid-morning, you may dive into code, perhaps working on a Rust component that optimizes how execution environments are pre-warmed, or investigating a subtle performance regression in the microVM boot path. After lunch, you may collaborate with the Data Plane team in Seattle that routes Lambda invocations to execution environments, aligning on an upcoming change that affects invocation routing and ensuring the execution environment architecture can accommodate new traffic patterns gracefully.

You may then meet with Lambda Product Managers to discuss the customer experience, providing technical perspective on upcoming features and ensuring that the execution environment roadmap reflects customer needs and feedback. Later in the afternoon, you may spend time with your manager discussing the three-year technical roadmap and how the team's investments in next-generation scheduling will support Lambda's growth trajectory.

You may end the day mentoring one of your senior engineers, helping them prepare a technical proposal that will require them to influence a partner team — coaching them on how to frame the problem, anticipate objections, and build consensus. Throughout the day, you will balance deep technical work with broad organizational influence, serving as the technical anchor for a team that is building one of the most critical execution paths in all of AWS.

##### Basic Qualifications

- Bachelor's degree in Computer Science, Engineering, a related field, or equivalent experience
- Experience with virtualization (Hypervisors, VMware, Xen), or experience in software development
- Experience providing technical leadership on high-impact cross-fucntional technical project
- 12+ years of professional software development experience, with significant depth in systems programming.
- Deep knowledge of Linux kernel internals, including process scheduling, memory management, and namespaces/cgroups.

##### Preferred Qualifications

- Experience with designing and building applications using container and serverless technologies
- Experience in written and verbal communication with the ability to present complex technical information in a clear and concise manner to executives and non-technical leaders
- Experience as a mentor, tech lead or leading an engineering team
- Experience with systems-level programming languages such as Rust and/or C/C++.
- Experience optimizing cold start latency, resource scheduling, or execution environment lifecycle management in multi-tenant systems.
- Experience designing and building large-scale, low-latency, highly available distributed systems.

### 3.16 Senior Kernel/Hypervisor Engineer, EC2 Core Compute

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Kernel/Hypervisor Engineer, EC2 Core Compute |
| 팀/조직 | AWS — EC2 Core Compute |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10591619/senior-kernel-hypervisor-engineer-ec2-core-compute |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute is looking for an experienced Senior Kernel & Hypervisor Engineer for one of our virtualization organizations. As part of the team, you will be given the chance to have a significant impact on our systems, our business and most importantly our customers, working in diverse work environment with a flexible schedule.

You will be building the lowest layer of the Amazon Web Services software stack, developing the EC2 Nitro Hypervisor for AWS, operating the hardware and off-host software components and engineering new EC2 Nitro instance families. You will have the opportunity to innovate, make new engineering proposals, and explore new areas.

For more information please feel free to visit https://aws.amazon.com/ec2/nitro/

Utility Computing (UC)

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Take end to end ownership of the software development life cycle: You will build new solutions across the virtualization software stack; developing virtualization components and automating infrastructure flows. This includes design, testing and deployment.
- Drive operational excellence, improving the quality of the hypervisor and our instance platforms.
- Drive, influence and contribute to the technological roadmap of your team.
- Influence and mentor other engineers on the team
- Work with other EC2 teams like hardware, software and firmware groups across the globe, driving innovative solutions.
- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

A day in the life
You will:

- Work with your manager and other engineers in delivering to the roadmap.
- Focus on high quality delivery and operational excellence.
- Solve technical challenges impacting our customers.

About the team
EC2 Core Compute has a two-fold mission:

- Leave no customer workload on-premises by engineering new EC2 instance families with latest generation of CPUs
- Build the most secure, performant and feature-rich virtualization technology in the cloud.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 193,300.00 - 261,500.00 USD annually

### 3.17 Senior Kernel/Hypervisor Engineer, EC2 Core Compute

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Kernel/Hypervisor Engineer, EC2 Core Compute |
| 팀/조직 | AWS — EC2 Core Compute |
| 근무지 | Berlin, Berlin, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-06-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10459773/senior-kernel-hypervisor-engineer-ec2-core-compute |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute is looking for an experienced Senior Kernel & Hypervisor Engineer for one of our virtualization organizations. As part of the team, you will be given the chance to have a significant impact on our systems, our business and most importantly our customers, working in diverse work environment with a flexible schedule.

You will be building the lowest layer of the Amazon Web Services software stack, developing the EC2 Nitro Hypervisor for AWS, operating the hardware and off-host software components and engineering new EC2 Nitro instance families. You will have the opportunity to innovate, make new engineering proposals, and explore new areas.

For more information please feel free to visit https://aws.amazon.com/ec2/nitro/

Utility Computing (UC)

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Take end to end ownership of the software development life cycle: You will build new solutions across the virtualization software stack; developing virtualization components and automating infrastructure flows. This includes design, testing and deployment.
- Drive operational excellence, improving the quality of the hypervisor and our instance platforms.
- Drive, influence and contribute to the technological roadmap of your team.
- Influence and mentor other engineers on the team
- Work with other EC2 teams like hardware, software and firmware groups across the globe, driving innovative solutions.
- Openness to leveraging AI tools and technologies to enhance productivity and technical problem-solving.

A day in the life
You will:

- Work with your manager and other engineers in delivering to the roadmap.
- Focus on high quality delivery and operational excellence.
- Solve technical challenges impacting our customers.

About the team
EC2 Core Compute has a two-fold mission:

- Leave no customer workload on-premises by engineering new EC2 instance families with latest generation of CPUs
- Build the most secure, performant and feature-rich virtualization technology in the cloud.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve.

##### Basic Qualifications

- Experience designing or architecting (design patterns, reliability and scaling) of new and existing systems
- Experience with full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations
- Experience of writing clean, optimized and scalable code using C or Rust
- Several years of experience working in the kernel or virtualization space, & using the typical Linux command line toolbox
- Understanding of operating systems internals

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- Proficient in at least one CPU architecture such as x86 or ARM

### 3.18 Senior Principal Engineer, EC2 Core Compute

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Principal Engineer, EC2 Core Compute |
| 팀/조직 | AWS — EC2 Core Compute |
| 근무지 | Berlin, Berlin, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-10-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10574722/senior-principal-engineer-ec2-core-compute |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

EC2 Core Compute is hiring a Senior Principal Engineer to own the technical direction of the platforms and the virtualization stack behind the EC2 general-purpose, compute-optimized, memory-optimized and burstable instance families. The organization launches the C, M, R, X and T instance families across Intel, AMD and AWS Graviton processors and delivers the Nitro Hypervisor that runs them. It also engineers the bare metal variants that customers use to move the last of their on-premises workloads to AWS. Engineering teams in Berlin, Seattle and other locations around the globe contribute to every launch, and this role is the single technical owner who makes those teams build one coherent platform.

You will report directly to the Director of EC2 Core Compute and sit with the EC2 team in Berlin. You set the multi-year technical direction for the organization, you own the architectural decisions that cross Director and VP boundaries inside EC2, and you grow engineers across every tenure level, from new graduates to Principal Engineers. You stay hands-on: you read and produce code, you review the designs that decide how a new processor generation becomes an instance family, and you take the hardest production investigations yourself.

You need to understand how virtualization works, from the processor and the platform firmware to the hypervisor and the software that operates it, and you need to contribute to the software and firmware components yourself.

Key job responsibilities
1. Own part of the technical strategy for EC2 Core Compute and set multi-year direction with specific yearly production deliverables that the Director, the Principal Engineers and the engineering managers execute against.
2. Define how a new processor generation from Intel, AMD or AWS Graviton becomes an EC2 platform: hardware specification review, firmware and hypervisor enablement, qualification, launch and fleet support. Balance time to market, performance and cost, with security as the top priority in every decision.
3. Influence the architecture of the Nitro System as a whole, from the Linux kernel the hypervisor is built on to the firmware and services around it, so that every part evolves in one coherent direction.
4. Set the engineering standard for how the organization builds systems software. Choose languages, tools and practices with judgment for the problem at hand, and hold every component to the same bar for security, performance and maintainability.
5. Improve the way the organization operates, maintains, monitors and automates its software and services, so that it delivers faster and with higher quality.
6. Lead the deepest and most challenging production investigations, and turn each root cause into a durable architectural or process change.
7. Represent EC2 Core Compute in EC2-level and AWS-level architecture and security reviews, and influence the silicon, firmware, hardware, control plane and security organizations we depend on to align their roadmaps with ours.
8. Grow engineers at every tenure level through design reviews, code reviews and direct mentorship. Serve as a Principal Engineer Bar Raiser and raise the hiring bar across the organization.
9. Write the documents that shape investment: multi-year plans with yearly production deliverables, architecture decision records and post-incident analyses read by Directors and VPs.

A day in the life
Your day moves between design reviews with the Berlin teams, decisions on security findings and production issues, and handoffs with teams in the United States and other locations. You spend a meaningful part of every week in code, in designs and in production data. You write, because at this level the documents you produce are the mechanism that aligns the organization. You are the engineer the Director calls when the answer decides a launch.

About the team
EC2 Core Compute has a two-fold mission: leave no customer workload on-premises by engineering new EC2 instance families, and build the most secure, feature-rich and robust virtualization technology in the cloud. The organization is based in Berlin and Seattle, with engineering teams in other locations around the globe, and works under a vertical ownership model where each engineer owns a technology-specific area globally regardless of location.

Security is our top priority, performance never regresses for customers, and improvements reach customers without action on their part.

##### Basic Qualifications

1. Master of Science in Computer Science, Electrical Engineering or a related field.
2. Extensive career in systems software or infrastructure engineering as the senior-most technical leader of a multi-team organization, with a demonstrated record of influencing engineers, executives and product managers and of growing engineers at every tenure level.
3. Deep understanding of virtualization: CPU and memory virtualization, IOMMU, device passthrough and emulation, PCIe, and the interaction between hypervisor, firmware and hardware.
4. Deep understanding of virtualization security: isolation boundaries, the attack surface of hypervisor and firmware, and the mitigation of hardware and software vulnerabilities.
5. Expert-level systems programming in production software such as operating system kernels, hypervisors, device drivers or firmware, with the judgment to choose languages and tools for the problem at hand.
6. Experience building, shipping and operating an infrastructure platform end to end, and improving how an organization operates, monitors and automates its services.

##### Preferred Qualifications

1. Ph.D. in Computer Science, Electrical Engineering or a related field.
2. Experience with the Linux kernel as a contributor or maintainer, or with sustaining a downstream kernel against upstream releases.
3. Experience with KVM, Xen, Hyper-V or another production hypervisor, or with the firmware and platform layers that support one.
4. Experience enabling new silicon with processor vendors: pre-production hardware, errata, microcode and firmware.
5. Experience with confidential computing technologies such as memory encryption, attestation and trusted execution environments.
6. Experience with platform-level performance engineering, including NUMA, cache and memory bandwidth behavior.
7. Proficiency in both x86 and ARM64 architectures.
8. Experience influencing architecture beyond your own VP organization, with a record of technical decisions that held up over multiple years.

### 3.19 Senior Software Dev Engineer, EC2 Nitro, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Dev Engineer, EC2 Nitro, EC2 Nitro |
| 팀/조직 | AWS — EC2 Nitro, EC2 Nitro |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-06 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10570521/senior-software-dev-engineer-ec2-nitro-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.20 Senior Software Development Engineer - Linux Kernel, AWS Hardware Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Development Engineer - Linux Kernel, AWS Hardware Engineering |
| 팀/조직 | AWS — AWS Hardware Engineering |
| 근무지 | Seattle, Washington, USA; Denver, Colorado, USA; Portland, Oregon, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-07 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10571464/senior-software-development-engineer-linux-kernel-aws-hardware-engineering |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Application deadline: Dec 16, 2026

Join AWS Hardware Engineering to design the servers powering the world's leading cloud platform and AI/ML infrastructure. We're seeking an exceptional Linux Kernel Engineer to accelerate critical kernel initiatives across millions of servers worldwide.

We are seeking an exceptional Linux Kernel Engineer to join our server firmware team. In this role, you will lead Linux kernel patching, code development, and version adoption for our server management controllers across a massive global fleet. You will ensure our kernel remains current, secure, and compliant with strict patching service-level agreements that directly impact AWS infrastructure reliability. Your work will power the backbone of AWS compute infrastructure, including the servers that enable AI/ML workloads for customers worldwide.

The ideal candidate will be an innovative self-starter with deep expertise in Linux kernel internals, device driver development, and embedded Linux systems. You will gain comprehensive understanding of our server firmware kernel stack and analyze it in both current and future contexts. Using your systems knowledge, you will architect solutions to complex multi-factor problems, including kernel upgrade strategies that minimize customer impact, address security vulnerabilities rapidly, and optimize operational efficiency across millions of servers supporting diverse workloads from traditional compute to advanced machine learning applications.

You will collaborate with engineers across AWS and external partners, leading development efforts that span kernel security, hardware enablement, and platform services teams. Your work will directly contribute to critical initiatives that keep our infrastructure patched, secure, and operationally excellent—ensuring the foundation for tomorrow's AI/ML innovations remains robust and scalable.

AWS Engineers are shaping the way people use computers and designing the future of cloud computing technology – come help us make history!

Key job responsibilities
Design and develop firmware solutions for AWS servers, contributing to server designs that power millions of customer workloads.
Lead the complete development lifecycle from initial conception through production deployment, ensuring robust and scalable firmware implementations across our massive server fleet.
Architect and implement firmware deployment strategies that minimize customer impact while maintaining the highest standards of security and operational excellence.
Collaborate closely with cross-functional teams including hardware engineers, validation teams, software services to optimize functionality and performance.
Explore and evaluate emerging technologies and their potential impact on AWS infrastructure, making recommendations for adoption and integration into our firmware stack.
Drive technical solutions for problems, balancing security requirements, operational efficiency, and system reliability.
Tailor firmware solutions specifically for the AWS environment, ensuring seamless integration with our unique infrastructure requirements and operational workflows.
Mentor team members and contribute to the continuous improvement of development processes, tools, and best practices.

A day in the life
Most mornings, you'll dive into code—whether that's developing new security features, optimizing firmware deployment strategies, or debugging a tricky issue that's affecting a subset of servers.
You'll collaborate a lot. Maybe it's a quick sync with platform teams about an upcoming deployment, or a deeper technical discussion with hardware engineers about a new server design. You might work with internal customers to understand their requirements.
Some days you'll be architecting solutions to complex problems. Other days you might be mentoring a teammate through a code review or exploring a new technology that could improve our firmware stack.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, CO, Denver - 168,100.00 - 227,400.00 USD annually
USA, OR, Portland - 168,100.00 - 227,400.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.21 Senior Software Development Engineer, AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Development Engineer, AWS EC2 Nitro Team |
| 팀/조직 | AWS — AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-18 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10591618/senior-software-development-engineer-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. EC2 Nitro powers the world's largest and fastest-growing compute cloud through ground-up virtualization design built on fully custom hardware, firmware, and applications.

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

This role offers unique opportunities to work across the full technology stack—from low-level hardware optimization to high-level frameworks. If you are passionate about solving complex performance optimization problems at massive scale while directly influencing product strategy, this position provides the perfect opportunity to make significant impact on the infrastructure powering modern cloud computing and AI/ML workloads.

Key job responsibilities
The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

A day in the life
 We place a high value on work-life balance. We believe striking the right balance between your personal and professional life is critical to lifelong happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal life.

About the team
 Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 193,300.00 - 261,500.00 USD annually

### 3.22 Senior Software Development Engineer, AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Development Engineer, AWS EC2 Nitro Team |
| 팀/조직 | AWS — AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-02 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10437987/senior-software-development-engineer-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. EC2 Nitro powers the world's largest and fastest-growing compute cloud through ground-up virtualization design built on fully custom hardware, firmware, and applications.

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

This role offers unique opportunities to work across the full technology stack—from low-level hardware optimization to high-level frameworks. If you are passionate about solving complex performance optimization problems at massive scale while directly influencing product strategy, this position provides the perfect opportunity to make significant impact on the infrastructure powering modern cloud computing and AI/ML workloads.

Key job responsibilities
The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

A day in the life
We place a high value on work-life balance. We believe striking the right balance between your personal and professional life is critical to lifelong happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal life.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 193,300.00 - 261,500.00 USD annually

### 3.23 Senior Software Development Engineer, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Development Engineer, EC2 Nitro |
| 팀/조직 | AWS — EC2 Nitro |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10534989/senior-software-development-engineer-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. EC2 Nitro powers the world's largest and fastest-growing compute cloud through ground-up virtualization design built on fully custom hardware, firmware, and applications. Our platform supports Intel, AMD, and Amazon's Graviton processors while setting industry standards for security and performance.

The EC2 Nitro local storage team is seeking an experienced Software Development Engineer to build virtualized, hardware-accelerated solutions for EC2 disk instances at global scale. Our platforms support workloads requiring high-performance read/write access to massive local datasets, including relational and NoSQL databases, analytics engines, search platforms, and data warehousing systems that power state-of-the-art AI/ML infrastructure.

This role offers unique opportunities to work across the full technology stack—from low-level hardware optimization to high-level frameworks. If you are passionate about solving complex performance optimization problems at massive scale while directly influencing product strategy, this position provides the perfect opportunity to make significant impact on the infrastructure powering modern cloud computing and AI/ML workloads.

Key job responsibilities
The ideal candidate is expected to have a solid understanding of computer science fundamentals and embedded concepts and expertise in C, C++, Java, Rust or similar development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing is required.

A day in the life
We place a high value on work-life balance. We believe striking the right balance between your personal and professional life is critical to lifelong happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal life.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough but kind code reviews. We care about your career growth and strive to assign projects based on what will help each team member develop into a better-rounded engineer and enable them to take on more complex tasks in the future.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 193,300.00 - 261,500.00 USD annually

### 3.24 Senior Software Engineer, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Engineer, EC2 Nitro |
| 팀/조직 | AWS — EC2 Nitro |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-10 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10445128/senior-software-engineer-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized (SDN) networking in one of the world’s biggest public clouds?

The Amazon Elastic Compute Cloud (EC2) Nitro Dataplane team owns the packet pipeline that runs right beneath all our customer's EC2 VPC instances, adding features like firewalls (security groups), routing, billing and monitoring as we touch every single packet on every single host across our worldwide fleet in more than 30 regions. Our vision is to combine the performance of bare metal networking while maintaining all the benefits of the cloud, including delivering features not possible on bare metal leading to true Software Defined Networking (SDN).

We continue to grow, and are looking for kernel/embedded C programmers who can deliver ultra-high performance for our EC2 customers - our goal is to be processing many millions of packets per second on embedded CPU cores. This requires both being able to implement highly optimized data structures, but also low level tuning to our hardware. If you have good experience in C/C++ or Rust, and a passion for systems software engineering such as kernel or embedded software development, then this is a unique opportunity to join us in building the platform which is the basis for all new EC2 VPC features in the years to come.

You can have an immediate impact for all of our customers including internal customers such as AWS Lambda, and external customers that run on Amazon EC2 as we deploy new features and updates regularly and often.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, there are many stretch opportunities to grow your skills and knowledge.

Key job responsibilities
Your responsibilities will include:

\* Being an engineer on a small team, mentoring junior engineers, ensuring the right development practices are followed.
\* Be very hands-on; work with the engineering team to manage the day-to-day development activities by leading architecture decisions, participating in designs, design review, code review, and implementation.
\* Maintain current technical knowledge to support rapidly changing technology, always on a look out for new technologies and work with management and development team in bringing new technologies.
\* Communicating with users, other technical teams, and senior management to collect requirements, describe software product features, technical designs, and product strategy

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.25 Senior System Development Engineer, AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior System Development Engineer, AWS EC2 Nitro Team |
| 팀/조직 | AWS — AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 3+ years of programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-02 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10437990/senior-system-development-engineer-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced System development engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

As System Development Engineer in this team, you will be responsible for maintaining the operational health of the service, maintaining build & release systems, and ensuring maximum up-time for our developers and customers. Our service runs at scale worldwide and as a member of this team, you will have the opportunity to work closely with developers to ship code often, and see the impact your code has on a wide range of customers from startups to enterprise companies. You will work alongside truly innovative engineers and leaders who obsess about performance, availability, scalability and durability of customer data.

Key job responsibilities
As Systems Development Engineer in the team, you are constantly striving to improve our infrastructure, enabling our engineers to move faster. Your responsibilities will include:
- Developing tools to streamline operations as we scale to reduce operational load and improve our overall operational posture. Influencing & driving operational excellence and best practices within the organization.
- Identifying ways to increase the automate and improve our test infrastructure and make our CI/CD more robust and flexible
- Playing a key role in investigating and recommending best practices for maintaining and improving code quality, fleet health, and security & reliability of our service.
- Growing our talent through actively mentoring junior engineers, improving their skills, their knowledge of our systems, and their ability to get things done. Sharing your knowledge with wider teams and writing clear and concise documentation to allow other engineers to get the most out of the service and tools.

A day in the life
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 3+ years of programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby experience
- 5+ years of non-internship professional software development experience
- 3+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience
- 4+ years of systems development in an IT or data center environment experience
- 4+ years of deploying and operating in a Linux/Unix environment experience
- 3+ years of systems design, software development, operations, automation, and process improvement experience
- Experience leading the design, build and deployment of complex and performant (reliable and scalable) software solutions in production

##### Preferred Qualifications

- 1+ years of development/programming/scripting language (Python/Java/Bash/Perl) experience
- Knowledge of engineering practices and patterns for the full software/hardware/networks development life cycle, including coding standards, code reviews, source control management, build processes, testing, certification, and livesite operations
- Experience taking a leading role in building complex software or computing infrastructure that has been successfully delivered to customers

USA, CA, SANTA CLARA - 173,900.00 - 235,200.00 USD annually

### 3.26 Software Dev Engineer II, EC2 Nitro NCS

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Dev Engineer II, EC2 Nitro NCS |
| 팀/조직 | AWS — EC2 Nitro NCS |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10617258/software-dev-engineer-ii-ec2-nitro-ncs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Come build the foundational software behind AWS Nitro, the technology at the heart of every modern EC2 instance. On the Nitro Core Services (NCS) team, you will design and operate systems that run across the global EC2 fleet and underpin the security, performance, and reliability that millions of AWS customers depend on.

As a Software Development Engineer II, you will own meaningful components end to end, from design through deployment and operation. You will work close to the metal across firmware, host services, and the control plane that keeps the Nitro environment healthy at massive scale. If you want your code to run everywhere EC2 runs, this is the team for you.

Key job responsibilities
- Design, build, and operate distributed services and host-level software for the Nitro platform.
- Drive projects from ambiguous problem statements through design, implementation, and launch.
- Improve the security posture of the fleet by validating findings, determining real severity in the context of the Nitro environment, developing fixes, and coordinating deployment across the fleet.
- Raise the operational bar through better alarming, automation, and runbooks that reduce toil for the team.
- Participate in a shared, well-distributed oncall rotation and continuously reduce operational load.
- Collaborate with partner teams and mentor less experienced engineers through design and code reviews.

A day in the life
You will spend most of your time building: designing a new service component, writing and reviewing code, and shipping it to the global EC2 fleet. You will partner with engineers across EC2, security, and the broader Nitro organization to solve problems that do not yet have an obvious answer. You will take part in a shared, well-distributed oncall rotation and look for ways to reduce operational load for the whole team. Throughout, you will have real ownership of the components you build and support.

About the team
Nitro Core Services (NCS) builds and operates the foundational software behind AWS Nitro, the technology at the heart of every modern EC2 instance. We work close to the metal across firmware, host services, and the control plane that keeps the Nitro environment secure and performant at global scale. We are a balanced engineering team. We invest most of our time in building new capabilities and paying down technical debt while running a lean, well-distributed operational rotation. We care about keeping the team healthy and the work meaningful.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Software development experience in embedded Linux environments and real-time systems
- Experience with low-level networking components and concepts to diagnose problems and develop solutions
- Familiarity with C, or Rust, for building software under hardware resource constraints
- The ability to learn quickly and deep-dive hard technical problems in the Nitro space is essential

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.27 Software Dev Engineer, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Dev Engineer, EC2 Nitro |
| 팀/조직 | AWS — EC2 Nitro |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-04-14 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10391434/software-dev-engineer-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized (SDN) networking in one of the world’s biggest public clouds?

The Amazon Elastic Compute Cloud (EC2) Nitro Dataplane team owns the packet pipeline that runs right beneath all our customer's EC2 VPC instances, adding features like firewalls (security groups), routing, billing and monitoring as we touch every single packet on every single host across our worldwide fleet in more than 30 regions. Our vision is to combine the performance of bare metal networking while maintaining all the benefits of the cloud, including delivering features not possible on bare metal leading to true Software Defined Networking (SDN).

We continue to grow, and are looking for kernel/embedded C programmers who can deliver ultra-high performance for our EC2 customers - our goal is to be processing many millions of packets per second on embedded CPU cores. This requires both being able to implement highly optimized data structures, but also low level tuning to our hardware. If you have good experience in C/C++ or Rust, and a passion for systems software engineering such as kernel or embedded software development, then this is a unique opportunity to join us in building the platform which is the basis for all new EC2 VPC features in the years to come.

You can have an immediate impact for all of our customers including internal customers such as AWS Lambda, and external customers that run on Amazon EC2 as we deploy new features and updates regularly and often.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, there are many stretch opportunities to grow your skills and knowledge.

Key job responsibilities
Your responsibilities will include:

\* Being an engineer on a small team, mentoring junior engineers, ensuring the right development practices are followed.
\* Be very hands-on; work with the engineering team to manage the day-to-day development activities by leading architecture decisions, participating in designs, design review, code review, and implementation.
\* Maintain current technical knowledge to support rapidly changing technology, always on a look out for new technologies and work with management and development team in bringing new technologies.
\* Communicating with users, other technical teams, and senior management to collect requirements, describe software product features, technical designs, and product strategy

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Proficiency in design and analysis of algorithms and data structures
- In-depth knowledge of TCP/IP
- Kernel or embedded development, particularly Linux kernel
- Scripting (Ruby/Python/Rust)
- Strong knowledge of Computer Science fundamentals in object-oriented design, data structures, algorithm design, problem solving, and complexity analysis
- Knowledge of, at least, one modern programming language such as C, C++, Rust, Python or Perl
- Ability to take a project from scoping requirements through actual launch of the project
- Meets/exceeds Amazon’s leadership principles requirements for this role
- Meets/exceeds Amazon’s functional/technical depth and complexity for this role

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.28 Software Dev Engineer, EC2 Nitro, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Dev Engineer, EC2 Nitro, EC2 Nitro |
| 팀/조직 | AWS — EC2 Nitro, EC2 Nitro |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-19 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10583510/software-dev-engineer-ec2-nitro-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- Bachelor's degree in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Knowledge of computer architecture, operating systems, and parallel computing

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.29 Software Dev Engineer, EC2 Nitro, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Dev Engineer, EC2 Nitro, EC2 Nitro |
| 팀/조직 | AWS — EC2 Nitro, EC2 Nitro |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-08-31 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10523026/software-dev-engineer-ec2-nitro-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

About the team
Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Knowledge of computer architecture, operating systems, and parallel computing

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.30 Software Development Engineer,  Nitro Card, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer,  Nitro Card, Annapurna Labs |
| 팀/조직 | Annapurna Labs — Nitro Card, Annapurna Labs |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of engineering experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-20 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10425966/software-development-engineer-nitro-card-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs (our organization within AWS UC) designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

AWS Nitro is the underlying platform for our next generation EC2 instances. Comprised of custom AWS hardware and software that work together to deliver security and performance that is indistinguishable from bare metal.

As part of the Nitro team, you will be a thought leader supporting the ground-up development of key features that will support advanced hardware that offloads and accelerates IO for functions, security chips that enable the most secure cloud platform available today, and lightweight hypervisors that manage memory and CPU allocation, delivering bare-metal performance at scale.

Key job responsibilities
This is a hands-on role that combines software development responsibilities with team leadership. The successful candidate will be expected to:

Actively contribute to software development across all verticals, from Linux services and drivers, and related applications, Nitro card integration and Platform bringups.

Collaborate with cross-functional teams and stakeholders to align development efforts with broader organizational goals.
Stay current with emerging technologies and industry trends related to Nitro Cards and AWS infrastructure.

This role requires a unique blend of technical expertise and leadership skills, with expectation to actively code and contribute to the development process while coordinating with other teams to ensure new AWS platforms are delivered to the market in time.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

##### Basic Qualifications

- Bachelor's degree in Computer Science or related technical field
- 3+ years of engineering experience
- 3+ years of embedded firmware development experience
- 3+ years of experience with programming language: C or C++

##### Preferred Qualifications

- Experience in embedded development in C/C++, or experience writing low level drivers
- Experience with Linux kernel

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.31 Software Development Engineer, AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, AWS EC2 Nitro Team |
| 팀/조직 | AWS — AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-03 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10591621/software-development-engineer-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. EC2 Nitro powers the world's largest and fastest-growing compute cloud through ground-up virtualization design built on fully custom hardware, firmware, and applications.

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 Machine Learning platforms. In this role, the engineer will work with a broad group of technical teams to develop hardware, firmware, systems and application software.

Key job responsibilities
The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

A day in the life
We place a high value on work-life balance. We believe striking the right balance between your personal and professional life is critical to lifelong happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal life.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 165,200.00 - 223,600.00 USD annually

### 3.32 Software Development Engineer, AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, AWS EC2 Nitro Team |
| 팀/조직 | AWS — AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-02 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10437985/software-development-engineer-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. EC2 Nitro powers the world's largest and fastest-growing compute cloud through ground-up virtualization design built on fully custom hardware, firmware, and applications.

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

Key job responsibilities
The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

A day in the life
We place a high value on work-life balance. We believe striking the right balance between your personal and professional life is critical to lifelong happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal life.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 3+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 3+ years of software development engineer or related occupational experience
- 3+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 3+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 165,200.00 - 223,600.00 USD annually

### 3.33 Software Development Engineer, Annapurna Labs - LibNVMe

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Annapurna Labs - LibNVMe |
| 팀/조직 | Annapurna Labs — Annapurna Labs - LibNVMe |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10614043/software-development-engineer-annapurna-labs-libnvme |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs (our organization) designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

LibNVMe is the customer-facing front-end interface for local and remote storage on EC2 instances, with a focus on HW/SW co-design and performance optimization.

We are looking for a Software Development Engineer to join the LibNVMe team. You will design, build, and own features across the storage software stack, from optimizing storage protocols to keeping foundational EC2 infrastructure reliable. This is high-ownership work: your code runs on Nitro Cards in millions of EC2 servers, serving customers who demand the best storage performance.

Key job responsibilities
-Design and develop features for LibNVMe, the customer-facing front-end interface for EC2 local storage (instance store) and remote storage (Amazon EBS) on Nitro Cards.
-Build deep knowledge of the NVMe specification and the I/O path, and use it to improve performance and reliability.
-Work with Annapurna Labs hardware and firmware engineers to implement and test software/hardware interfaces.
-Develop and maintain the drivers and libraries that give storage applications simple, secure APIs to Nitro Card hardware.
-Work with AWS storage service teams to deliver features and resolve issues, diving into their code when needed.
-Write high-quality, well-tested code, contribute to design and code reviews, and help onboard new teammates.
-Contribute to operational excellence: improve observability and debuggability, take part in the on-call rotation, and help resolve incidents and their follow-ups.

A day in the life
Your day might include writing and reviewing code, working with hardware and firmware engineers on new features, or tracking down a performance bottleneck. You'll also help partner teams debug issues that span their stack and ours, and learn from senior engineers along the way.

About the team
The LibNVMe team is part of Annapurna Labs, which builds the custom silicon and software behind the AWS Nitro System. We work closely with AWS storage, hardware, and firmware teams, and we value ownership, mentorship, and helping each engineer grow.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language
- 3+ years of professional software development in C or C++

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- -Experience with storage protocols such as NVMe
- -Experience in C or C++ on embedded, firmware, or kernel-level systems
- -Experience with HW/SW co-design
- -Experience with performance analysis and optimization
- -Experience building secure systems software

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.34 Software Development Engineer, EC2 Nitro High Memory and HPC team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, EC2 Nitro High Memory and HPC team |
| 팀/조직 | AWS — EC2 Nitro High Memory and HPC team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-08-18 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10505642/software-development-engineer-ec2-nitro-high-memory-and-hpc-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Utility Computing (UC)
AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

EC2 Nitro drives the planet’s largest, fastest growing and most feature-rich compute cloud. Nitro is AWS’s ground-up design for virtualization at global scale built on a fully custom stack of hardware, firmware and applications. Nitro has enabled EC2 to support Intel, AMD and Amazon’s custom silicon - Graviton3 - while raising the industry bar for security and performance across our product line. The Nitro Team is looking for engineers with systems knowledge and experience in area such as Linux OS boot sequencing, Kernel, Hypervisor (Xen or KVM), peripheral device development (PCIe or NVMe) and building compute infrastructure to support High Memory and High performance computing workloads.
The Nitro High Memory and HPC team owns the purpose built platform development for the High performance computing workloads and database workloads like SAP, Oracle and SQL with tens of terra-byte of memories. Team interfaces directly with system BIOS for bare-metal instances and drives critical system interactions within the Nitro Hypervisor and across EC2 control-plane services. We need engineers with the dive-deep and ownership to work across domains (such as PC peripheral firmware or Linux Kernel internals) to deliver features and new instance types for our customers. Work is typically done in C/C++ or Rust with supporting script and tests in Python and Lua.

About the Team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.
Diverse Experiences
 AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
About AWS
 Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
 Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.
Work/Life Balance
 We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
Mentorship & Career Growth
 We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.
10017

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 165,200.00 - 223,600.00 USD annually

### 3.35 Software Development Engineer, EC2 Nitro, AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, EC2 Nitro, AWS EC2 Nitro Team |
| 팀/조직 | AWS — EC2 Nitro, AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-02 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10437983/software-development-engineer-ec2-nitro-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. EC2 Nitro powers the world's largest and fastest-growing compute cloud through ground-up virtualization design built on fully custom hardware, firmware, and applications.

The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the MLS team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced software engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

Key job responsibilities
The ideal candidate is expected to have solid understanding of computer science fundamentals, and expertise in C/C++ or Rust development in a Linux environment. Experience with Linux package management, version control systems, automated build processes, and software unit testing are required. In-depth knowledge of ML frameworks and cluster management is highly preferred.

A day in the life
We place a high value on work-life balance. We believe striking the right balance between your personal and professional life is critical to lifelong happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal life.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 3+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 3+ years of software development engineer or related occupational experience
- 3+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 3+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 165,200.00 - 223,600.00 USD annually

### 3.36 Software Development Engineer, EC2 Nitro, EC2 Local Instance Store

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, EC2 Nitro, EC2 Local Instance Store |
| 팀/조직 | AWS — EC2 Nitro, EC2 Local Instance Store |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 5+ years of software development engineer or related occupational experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10534987/software-development-engineer-ec2-nitro-ec2-local-instance-store |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. EC2 Nitro powers the world's largest and fastest-growing compute cloud through ground-up virtualization design built on fully custom hardware, firmware, and applications. Our platform supports Intel, AMD, and Amazon's Graviton processors while setting industry standards for security and performance.

The AWS EC2 Nitro local storage team is building the foundation of cloud local instance store platforms at scale. We provide virtualized hardware-accelerated solutions for EC2 disk instances. Our solutions are designed for workloads that require high read and write access to very large data sets on local storage, such as relational and NoSQL databases, analytics, search engines, and data warehousing.

We are looking for an experienced software engineer to join the EC2 Local storage core software team. You will be developing features in the Instance Storage data plane that solve customers' real world problems. As a member of this team, you will work alongside genuinely curiosity extremely bright engineers, product managers and leaders who obsess about performance, availability, scalability and durability of customer data.

Key job responsibilities
You will be developing features in the Instance Storage data plane and solving technical problems at a large scale. You will own the design, implementation, and operation of a massive scale storage system. The unique accountability of owning EC2 storage optimized instances will provide the opportunity to work with and learn about the large EC2 eco-system. You will have the opportunity to work closely with an agile team that ships often, and see the impact your code has on a wide range of customers from startups to enterprise companies.

A day in the life
We place a high value on work-life balance. We believe striking the right balance between your personal and professional life is critical to lifelong happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal life.

About the team
Our team is responsible for all storage optimized instances. Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough but kind code reviews. We care about your career growth and strive to assign projects based on what will help each team member develop into a better-rounded engineer and enable them to take on more complex tasks in the future.

##### Basic Qualifications

- 5+ years of software development engineer or related occupational experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field

##### Preferred Qualifications

- 3+ years of embedded firmware development experience
- Experience with server, storage, networking, or large-scale distributed systems
- Experience with device drivers, firmware management and understanding of IO technologies like NVMe are a big plus

USA, CA, SANTA CLARA - 165,200.00 - 223,600.00 USD annually

### 3.37 Software Development Engineer, Firecracker

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Firecracker |
| 팀/조직 | AWS — Firecracker |
| 근무지 | Dublin, IRL |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-08-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10516089/software-development-engineer-firecracker |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=virtualization&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join us at AWS Lambda in building global scale compute platforms. We focus on serverless & container virtualization technologies, on trusted compute, and on server fleet tooling. We invent, build, and own building blocks that are the foundation of the cloud. This is an exciting opportunity for you to create new products and services of an innovative team that feels like a start-up!
We are looking for a new teammate who is enthusiastic, curious, empathic, motivated, reliable, with a good sense of ownership, and a drive to invent. In this role, you will work on Firecracker [1], an open source virtualization technology that is purpose-built for creating and managing secure, multi-tenant container and function-based services that provide serverless operational models. Firecracker is deployed globally as part of AWS Lambda [2], Aurora D-SQL, and other AWS Services. Firecracker is also integrated by 10+ teams beyond AWS as part of their platforms [3]. Firecracker has an ambitious multi-year roadmap of tackling impactful and interesting opportunities in the quickly expanding ephemeral compute space - come help us make history!

Your main goal will be to create long-term customer value. You will: work to understand our customers' needs and engineer new features to meet them; own and automate operations; contribute new ideas and methods to continuously improve quality and development efficiency; innovate in the area of ephemeral compute platforms; and be a maintainer of the Firecracker open source project. This position also involves on-call responsibilities. We strive to keep this down and ensure our systems are fault tolerant. Our team values work-life balance and we respect each others time.

At Amazon, we are dedicated to making new team members feel welcome and included. We are a team that strives to grow each other through task assignments, mentorship, and trainings. As an Amazonian, you’ll work with some of the most talented engineers in our industry. We believe in attracting, developing and retaining talent from diverse backgrounds. We value different perspectives and looking for team players who are working effectively with teams of diverse peers.

[1] https://github.com/firecracker-microvm/firecracker
[2] https://aws.amazon.com/lambda
[3] https://firecracker-microvm.github.io

##### Basic Qualifications

- Experience (non-internship) in professional software development
- Interest, knowledge, and experience in the areas low-level software engineering and/or systems programming.
- Passionate about working in the open source community.

##### Preferred Qualifications

- Experience in the areas of low-level software engineering and/or systems programming, for example with Linux, C, C++, or Rust

### 3.38 Software Development Engineer, Nitro SSD

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Nitro SSD |
| 팀/조직 | AWS — Nitro SSD |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-05 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10569355/software-development-engineer-nitro-ssd |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Hardware Engineering Services support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

The AWS Hardware Engineering team is driving rapid innovation in the server and storage infrastructure used by Amazon Web Services. Our designs are industry-leading in frugality and operational excellence, and are critical to the success of the AWS business and the more than one million customers who use AWS today. Our Firmware Engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.  

The ideal candidate for this role will be an innovative self-starter. You will be an SSD firmware expert with experience in making architectural tradeoffs to optimize SSD performance for a variety of use cases. You will work with engineers across the company as well as external companies and lead firmware development efforts on custom solid-state devices. You will collaborate with internal and external development engineers (architecture, hardware, validation, software services). AWS Engineers are shaping the way people use computers and designing the future of cloud computing technology – come help us make history!

What you will do: You will be a member of a team designing AWS-specific hardware, firmware and software for non-volatile memory devices, including NAND-based SSDs. You will be a part of the firmware effort from conception, through validation and into production. You will contribute to FW development and support device characterization and benchmarking efforts. You will work closely with AWS software engineers to tailor devices for the AWS environment.

Why it matters: Public cloud IT services represent the majority of growth in the overall IT services market and will continue to do so for several years to come. The scale of AWS, combined with an understanding of how our hardware is used, creates a unique opportunity for component customizations that will directly benefit our customers.

Why you will love it: You will work with engineers across the company to build next-generation devices. You will have a direct impact on our bottom line and the ability to deliver improvements for our developers. You will be part of a growing, fast paced, and fun team. You will have ownership for the implementation of your work. You will see direct product improvements based on the results of your work.

Job location: Cupertino

Key job responsibilities
- Work backward from customer input and storage product requirements to design, plan, and build SSD product
- Deliver SSD firmware design and code while working closely with a diverse team of engineers.
- Own innovation on architecture and design
- Work with external vendors and partner teams to collaborate on firmware development
- Work closely with Hardware, Software, Firmware, validation teams, to drive product integration
- Build at-scale operational excellence into product development and deployment practices
- Deliver using Agile/Scrum development methodology and software development practices

A day in the life
- Participate in Sprint and operational standups
- Design and develop firmware
- Lead Design Reviews and technical discussions
- Lead cross-team technical collaborations
- Drive integrations and deployment at-scale
- Report progress and updates for Leadership review
- 1:1's with leadership team and key partners
- Audit quality and identify production improvements

About the team
Nitro SSD is the fastest growing NAND flash-memory based storage solution for AWS. The 3rd generation Nitro SSD is now available for AWS customers on both Intel and Graviton storage platforms. This is the latest milestone in the AWS Nitro SSD strategy. We deliver industry leading performance and tail latency, while offering a cost competitive, high density storage solution for AWS customers. We own ALL the firmware, hardware, software and telemetry/monitoring for ALL the devices in the fleet. We partner will global NAND vendors, SoC vendors and manufacturing partners to drive the full product-lifecycle for Nitro SSD.

AWS Hardware Engineering Services organization support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences\*
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\*Work/Life Balance\*
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\*Inclusive Team Culture\*
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth\*
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- Bachelor's degree or equivalent
- 3+ years of non-internship professional software development experience
- 3+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 3+ years of embedded firmware development experience
- 3+ years of computer science fundamentals (object-oriented design, data structures, algorithm design, problem solving and complexity analysis) experience
- Experience with full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Deep understanding of SSD hardware architecture and SSD concepts such as wear-leveling, garbage collection, etc.
- 5+ years of hands-on experience developing firmware for SSD and other related storage devices.
- High-level understanding of storage technologies and associated block interface protocols.
- Meets/exceeds Amazon’s leadership principles requirements for this role
- Meets/exceeds Amazon’s functional/technical depth and complexity for this role.

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.39 Software Development Engineer, Nitro SSD

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Nitro SSD |
| 팀/조직 | AWS — Nitro SSD |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-22 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10557129/software-development-engineer-nitro-ssd |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Hardware Engineering Services support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

The AWS Hardware Engineering team is driving rapid innovation in the server and storage infrastructure used by Amazon Web Services. Our designs are industry-leading in frugality and operational excellence, and are critical to the success of the AWS business and the more than one million customers who use AWS today. Our Firmware Engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.

The ideal candidate for this role will be an innovative self-starter. You will be an SSD firmware expert with experience in making architectural tradeoffs to optimize SSD reliability and performance for a variety of use cases. You will work with engineers across the company as well as external companies and lead firmware development efforts on custom solid-state devices. You will collaborate with internal and external development engineers (architecture, hardware, validation, software services). AWS Engineers are shaping the way people use computers and designing the future of cloud computing technology – come help us make history!

What you will do: You will be a member of a team designing AWS-specific hardware, firmware and software for non-volatile memory devices, including NAND-based SSDs. You will be a part of the firmware effort from conception, through validation and into production. You will contribute to FW development and support device characterization and benchmarking efforts. You will work closely with AWS software engineers to tailor devices for the AWS environment.

Why it matters: Public cloud IT services represent the majority of growth in the overall IT services market and will continue to do so for several years to come. The scale of AWS, combined with an understanding of how our hardware is used, creates a unique opportunity for component customizations that will directly benefit our customers.

Why you will love it: You will work with engineers across the company to build next-generation devices. You will have a direct impact on our bottom line and the ability to deliver improvements for our developers. You will be part of a growing, fast paced, and fun team. You will have ownership for the implementation of your work. You will see direct product improvements based on the results of your work.

Key job responsibilities
- Work backward from customer input and storage product requirements to design, plan, and build SSD product
- Deliver SSD firmware design and code while working closely with a diverse team of engineers
- Own innovation on architecture and design
- Work with external vendors and partner teams to collaborate on firmware development
- Work closely with Hardware, Software, Firmware, validation teams, to drive product integration
- Build at-scale operational excellence into product development and deployment practices
- Deliver using Agile/Scrum development methodology and software development practices

A day in the life
- Participate in Sprint and operational standups
- Design and develop firmware for production and validation
- Lead Design Reviews and technical discussions
- Lead cross-team technical collaborations
- Drive integrations and deployment at-scale
- Report progress and updates for Leadership review
- 1:1's with leadership team and key partners
- Audit quality and identify production improvements

About the team
Nitro SSD is the fastest growing NAND flash-memory based storage solution for AWS. The 3rd generation Nitro SSD is now available for AWS customers on both Intel and Graviton storage platforms. This is the latest milestone in the AWS Nitro SSD strategy. We deliver industry leading performance and tail latency, while offering a cost competitive, high density storage solution for AWS customers. We own ALL the firmware, hardware, software and telemetry/monitoring for ALL the devices in the fleet. We partner will global NAND vendors, SoC vendors and manufacturing partners to drive the full product-lifecycle for Nitro SSD.

AWS Hardware Engineering Services organization support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

##### Basic Qualifications

- Bachelor's degree or equivalent
- 3+ years of non-internship professional software development experience
- 3+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 3+ years of computer science fundamentals (object-oriented design, data structures, algorithm design, problem solving and complexity analysis) experience
- Experience with full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations
- 3+ years of embedded firmware development experience

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Deep understanding of SSD hardware architecture and SSD concepts such as wear-leveling, garbage collection, etc.
- 5+ years of hands-on experience developing firmware for SSD and other related storage devices.
- High-level understanding of storage technologies and associated block interface protocols.
- Meets/exceeds Amazon’s leadership principles requirements for this role
- Meets/exceeds Amazon’s functional/technical depth and complexity for this role.

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.40 Software Engineer - Linux kernel, EFA

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Engineer - Linux kernel, EFA |
| 팀/조직 | Annapurna Labs — EFA |
| 근무지 | Haifa, Haifa, ISR |
| 경력 요건 | 3+ years of non-internship professional software development experience in C/C++ |
| 고용형태 | full-time |
| 게시일 | 2026-09-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10534007/software-engineer-linux-kernel-efa |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=300 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Are you passionate about systems programming at the intersection of hardware and software? Do you want your code to directly accelerate the world's largest AI training and inference workloads? The Elastic Fabric Adapter (EFA) Drivers team is looking for Software Development Engineers to design and implement the kernel drivers and userspace libraries that power high-performance networking for AWS's AI/ML and HPC infrastructure.

EFA is the custom network interface that enables thousands of GPUs and accelerators to communicate at near-wire-speed bandwidth and low latency, making it a critical enabler of both foundation model training and real-time inference serving at unprecedented scale. When customers train the next generation of large language models or serve billions of inference requests with tight latency SLAs on Amazon EC2 P5, P6, or Trn instances, it's our driver stack that moves the data.

Key job responsibilities
- Design, develop, and optimize Linux kernel drivers (RDMA/EFA) and userspace provider libraries (rdma-core) that ship to millions of EC2 instances
- Work directly with custom hardware — collaborate with chip designers to bring new silicon capabilities to life in software
- Contribute to the upstream Linux kernel RDMA subsystem and rdma-core open-source project
- Architect solutions for next-generation networking features: GPU-direct RDMA, adaptive routing, collective offloads, and multi-path transport
- Build monitoring and automation tools to enhance driver testing for functionality, reliability, and performance
- Own the full lifecycle: from initial hardware bring-up and feature enablement through testing, deployment, and production troubleshooting across the global AWS fleet

##### Basic Qualifications

- Bachelor's degree in Computer Science, Engineering, Mathematics, or a related field
- 3+ years of non-internship professional software development experience in C/C++
- Experience contributing to the architecture and design (architecture, design patterns, reliability and scaling) of new and current systems

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience in debugging, profiling, and implementing software engineering best practices in large-scale systems
- Experience writing low level drivers
- Experience with DMA, PCIe, or hardware/software co-design
- Contributions to open-source projects or upstream kernel work

### 3.41 Software Engineer, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Engineer, EC2 Nitro |
| 팀/조직 | AWS — EC2 Nitro |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10430582/software-engineer-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized (SDN) networking in one of the world’s biggest public clouds?

The Amazon Elastic Compute Cloud (EC2) Nitro Dataplane team owns the packet pipeline that runs right beneath all our customer's EC2 VPC instances, adding features like firewalls (security groups), routing, billing and monitoring as we touch every single packet on every single host across our worldwide fleet in more than 30 regions. Our vision is to combine the performance of bare metal networking while maintaining all the benefits of the cloud, including delivering features not possible on bare metal leading to true Software Defined Networking (SDN).

We continue to grow, and are looking for kernel/embedded C programmers who can deliver ultra-high performance for our EC2 customers - our goal is to be processing many millions of packets per second on embedded CPU cores. This requires both being able to implement highly optimized data structures, but also low level tuning to our hardware. If you have good experience in C/C++ or Rust, and a passion for systems software engineering such as kernel or embedded software development, then this is a unique opportunity to join us in building the platform which is the basis for all new EC2 VPC features in the years to come.

You can have an immediate impact for all of our customers including internal customers such as AWS Lambda, and external customers that run on Amazon EC2 as we deploy new features and updates regularly and often.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, there are many stretch opportunities to grow your skills and knowledge.

Key job responsibilities
Your responsibilities will include:

\* Being an engineer on a small team, mentoring junior engineers, ensuring the right development practices are followed.
\* Be very hands-on; work with the engineering team to manage the day-to-day development activities by leading architecture decisions, participating in designs, design review, code review, and implementation.
\* Maintain current technical knowledge to support rapidly changing technology, always on a look out for new technologies and work with management and development team in bringing new technologies.
\* Communicating with users, other technical teams, and senior management to collect requirements, describe software product features, technical designs, and product strategy

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Proficiency in design and analysis of algorithms and data structures
- In-depth knowledge of TCP/IP
- Kernel or embedded development, particularly Linux kernel
- Scripting (Ruby/Python/Rust)
- Strong knowledge of Computer Science fundamentals in object-oriented design, data structures, algorithm design, problem solving, and complexity analysis
- Knowledge of, at least, one modern programming language such as C, C++, Rust, Python or Perl
- Ability to take a project from scoping requirements through actual launch of the project
- Meets/exceeds Amazon’s leadership principles requirements for this role
- Meets/exceeds Amazon’s functional/technical depth and complexity for this role

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.42 Sr Software Development Engineer, Nitro Card, Annapurna Labs, K2-US

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr Software Development Engineer, Nitro Card, Annapurna Labs, K2-US |
| 팀/조직 | Annapurna Labs — Nitro Card, Annapurna Labs, K2-US |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-12 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10603869/sr-software-development-engineer-nitro-card-annapurna-labs-k2-us |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs (our organization within AWS UC) designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

AWS Nitro is the underlying platform for our next generation EC2 instances. Comprised of custom AWS hardware and software that work together to deliver security and performance that is indistinguishable from bare metal.

As part of the Nitro team, you will be a thought leader supporting the ground-up development of key features that will support advanced hardware that offloads and accelerates IO for functions, security chips that enable the most secure cloud platform available today.

Key job responsibilities
Actively contribute to software development across all verticals, from Linux services and drivers, and related applications, Nitro card integration and Platform bringups.
Collaborate with cross-functional teams and stakeholders to align development efforts with broader organizational goals.
Stay current with emerging technologies and industry trends related to Nitro Cards and AWS infrastructure.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Knowledge of system performance, memory management, and parallel computing principles
- 4+ years of experience with programming language: C C++ or Rust

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- Experience as a mentor, tech lead or leading an engineering team

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.43 Sr. Linux Kernel Engineer, Amazon Linux

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Linux Kernel Engineer, Amazon Linux |
| 팀/조직 | AWS — Amazon Linux |
| 근무지 | Dresden, Saxony, DEU |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-06-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10461751/sr-linux-kernel-engineer-amazon-linux |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=linux+kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Amazon Linux is the operating system distribution on which Amazon, AWS services and many enterprise customers run on. The Linux kernel provides the core functionality, security boundaries, and performance characteristics that allow our customers to make use of the latest EC2 and AWS functionality.

We are looking for a Senior Linux Kernel Engineer to join our Dresden based team. Kernel Development Engineers implement the team's technical direction in cooperation with the upstream Linux community. They dive into reported kernel issues and provide detailed analysis and changes that can be upstreamed. At the Senior level they doing so independently, leading others while setting the quality bar and technical direction.

The baseline individual for this role will have demonstrated their ability to contribute to the Linux kernel, along with development skills for tooling, automation and Gen AI application. Knowledge in Linux kernel internals is required for this role. An understanding of and experience in contributing to open source projects is a plus.
Amazon Linux is a part of AWS Utility Computing (UC) which provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
- Provide secure, stable, performant Linux kernel builds for Amazon Linux.
- Diagnose performance regressions, crashes, and develop Linux kernel code fixes suitable for upstream
- Interact with the upstream Linux kernel community
- Plan, design and develop new Kernel functionality as needed
- Over time mentor and hire engineers
- This role includes on-call responsibilities, usually 12 hour daytime in partnership with the US based sister team.

About the team
The team maintains the Linux kernel for Amazon Linux, a GNU/Linux distribution with significant usage in EC2, AWS products, and internal infrastructure. It shares responsibility for the security of the components, with a focuses on performance engineering and developing features that makes the kernel easier to consume.

Have a look at the city, the office and team life...
https://www.youtube.com/watch?v=4zA2UQIXdmE

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
AWS values curiosity and connection. Our employee-led and company-sponsored affinity groups promote inclusion and empower our people to take pride in what makes us unique. Our inclusion events foster stronger, more collaborative teams. Our continual innovation is fueled by the bold ideas, fresh perspectives, and passionate voices our teams bring to everything we do.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- Experience as a mentor, tech lead or leading an engineering team
- A history of Linux kernel development, low level device driver development, or equivalent

##### Preferred Qualifications

- Knowledge of system performance, memory management, and parallel computing principles
- Experience with open source tools and resources

### 3.44 Sr. Software Development Engineer, Annapurna Labs - LibNVMe

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer, Annapurna Labs - LibNVMe |
| 팀/조직 | Annapurna Labs — Annapurna Labs - LibNVMe |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10615061/sr-software-development-engineer-annapurna-labs-libnvme |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

LibNVMe is the customer-facing front-end interface for local and remote storage on EC2 instances, with a focus on HW/SW co-design and performance optimization.

We are looking for a Senior Software Development Engineer to join the LibNVMe team. You will design, build, and own features across the storage software stack, from optimizing storage protocols to keeping foundational EC2 infrastructure reliable. This is high-ownership work: your code runs on Nitro Cards in millions of EC2 servers, serving customers who demand the best storage performance.

A day in the life
Your day might include reviewing designs and code, working with hardware and firmware engineers on new features, or tracking down a performance bottleneck. You'll also help partner teams debug issues that span their stack and ours, and mentor teammates along the way.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Bachelor's degree in computer science or equivalent
- Background in systems programming (C / C++) in performance-critical, production environments

##### Preferred Qualifications

- Experience working with software teams to tightly define the HW/SW interface, including control/status registers and error handling
- -Experience with the NVMe specification or other storage protocols (e.g., NVMe-oF, SCSI), including host OS storage drivers
- - Experience in C or C++ on embedded, firmware, or kernel-level systems (PCIe, DMA, interrupts, SR-IOV)
- - Experience with HW/SW co-design, such as defining hardware/software interfaces or bringing up new hardware
- - Experience measuring and optimizing I/O performance (IOPS, throughput, tail latency) on multicore systems
- - Experience with storage encryption, cryptographic hardware, or FIPS 140 compliance

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.45 Sr. Software Development Engineer, Nitro SSD

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer, Nitro SSD |
| 팀/조직 | AWS — Nitro SSD |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-04-20 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10396838/sr-software-development-engineer-nitro-ssd |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Amazon Web Services (AWS) Hardware Engineering is a fast growing and leading-edge research and development team that creates enterprise compute and storage server designs for our innovative web service and e-commerce technology platforms. Our designs are industry-leading in terms of performance, frugality and operational excellence, and are critical to the success of the AWS business and the hundreds of thousands of customers who use utility computing today. Our Firmware Engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.  

The ideal candidate for this role will be an innovative self-starter. You will be an SSD firmware expert with experience in making architectural tradeoffs to optimize SSD performance for a variety of use cases. You will work with engineers across the company as well as external companies and lead firmware development efforts on custom solid-state devices. You will collaborate with internal and external development engineers (architecture, hardware, validation, software services). AWS Engineers are shaping the way people use computers and designing the future of cloud computing technology – come help us make history!

What you will do: You will be a member of a team designing AWS-specific hardware, firmware and software for non-volatile memory devices, including NAND-based SSDs. You will be a part of the firmware effort from conception, through validation and into production. You will contribute to FW development and support device characterization and benchmarking efforts. You will work closely with AWS software engineers to tailor devices for the AWS environment.

Why it matters: Public cloud IT services represent the majority of growth in the overall IT services market and will continue to do so for several years to come. The scale of AWS, combined with an understanding of how our hardware is used, creates a unique opportunity for component customizations that will directly benefit our customers.

Why you will love it: You will work with engineers across the company to build next-generation devices. You will have a direct impact on our bottom line and the ability to deliver improvements for our developers. You will be part of a growing, fast paced, and fun team. You will have ownership for the implementation of your work. You will see direct product improvements based on the results of your work.

About the team
\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences\*
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\*Work/Life Balance\*
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\*Inclusive Team Culture\*
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth\*
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- Experience in embedded development in C/C++
- Experience with full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations
- Bachelor's degree, or Master's degree

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Deep understanding of SSD hardware architecture and SSD concepts such as wear-leveling, garbage collection, etc.
- 10+ years of hands-on experience developing firmware for SSD and other related storage devices.
- High-level understanding of storage technologies and associated block interface protocols

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.46 Sr. Software Engineer - EC2 Windows OS Technologies team, EC2 Windows

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Engineer - EC2 Windows OS Technologies team, EC2 Windows |
| 팀/조직 | AWS — EC2 Windows |
| 근무지 | Santa Clara, California, USA; Bellevue, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2025-12-17 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/3144548/sr-software-engineer-ec2-windows-os-technologies-team-ec2-windows |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=kernel&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to help shape the future of compute for the Amazon Web Services cloud?

The EC2 Instance Platform organization is responsible for tackling challenging problems faced by enterprise customers via cloud-based solutions. The team uses next-gen technologies to develop large-scale platforms to help customers optimally run their business.

We are hiring Senior Software Development Engineers to make Amazon Elastic Compute Cloud (EC2) the best place to run enterprise class workloads. As part of our team you will help build next generation services that simplifies how our customers and partners configure and manage high performance computing workloads on the cloud. You will closely work with various pre-release Amazon technologies and build services that handle large scale, highly available distributed systems.

We are looking for Software Development Engineers who are passionate about working on next-gen technologies, who bring deep technical knowledge, and who have experience with distributed systems to drive technical design and implement end-end solutions. If you’re into operating systems, how software interfaces with hardware, file systems, or just working on challenging software problems where performance and code size still matter, come and join us. The ideal candidate for this position is a software engineer excited to work in a cloud scale environment who has a strong track record of developing and delivering Windows user- or kernel-mode drivers in a system level programming language such as C/C++.

Here at AWS, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences. Amazon’s culture of inclusion is reinforced within our 14 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Key job responsibilities
This team and the role would be a good fit for you if you feel excited about the following

\* innovate and come up with a vision to bring the best system software to enterprise customers
\* improve the CI/CD process across multiple services/pipelines to increase development velocity
\* work collaboratively with team and other teams on solution development of both user and kernel space applications
\* work with Principal / Sr. Principals and Product management team to define solution technical roadmap
\* analyze business requirements and provide solution design with estimated work effort
\* create architecture design with resilience, scalability, and performance
\* assure the highest quality bar relentlessly with software development best practices
\* participate design and code review and provide insightful suggestions across products and/or teams
\* mentor junior team members and develop the best
\* participate in Agile development process and influence the process refinery

A day in the life
As a software development engineer, your daily tasks may include the following

\* Participate regularly in stand-ups and team meetings
\* Review design docs, code changes from team peers
\* Design, implement, and deploy the new software solution assigned to you or owned by team
\* Improve existing automation processes
\* Go through backlogs related with products you or team own
\* Participate in oncall rotation
\* Have fun and learn new AWS services and Windows technologies.

About the team
The EC2 Windows OST (OS Technologies) team owns the fundamental OS level software and services which enable the EC2 Windows offerings. We bring innovations to Windows OS so that Windows instances and enterprise workloads can perform best on AWS EC2 platforms. These innovations include but not limited to kernel drivers, user applications, and machine learning powered troubleshooting services. We also make efforts to provide fundamental support for other AWS teams to enable their services like Backup, High performance computing, Security and many others

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- BS in CS/EE or related field with 10+ years of experience
- MS/PhD in CS/EE or related field with 8+ years of experience.
- Proficient in C/C++
- Computer Science fundamentals in algorithms, data structures, system architecture, software engineering basics
- 5+ years of experience in developing Windows user-mode or kernel-mode drivers
- Familiar with at least one Windows driver development model, such as MiniPort, NDIS, StorPort, WDM, WDF etc
- Deep understanding into OS level, familiar with either Windows or Linux kernels
- Prior experience with at least one full software development cycle from architect, design, code, review, verification, automation, debugging / system-level troubleshooting, release / maintenance
- Good communication skills in both verbal and written forms

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Programming experience with other higher level languages, like PowerShell, Python, Rust, Golang etc
- Knowledge in storage stack, familiar with NVMe protocol, Windows file system, storage space, S2D.
- Knowledge about Virtualization technologies, Cloud-computing concepts
- Knowledge about OS boot up sequences
- Knowledge about security concepts, like TLS, PKI, attestation, Signing, Encryption, Certificate, TPM, Secure Boot, TEE
- Knowledge about CPU technologies, like Intel SGX, Intel TDX, AMD SEV-SNP, ARM CCA
- Experience with software performance, scale, or/and stress testing
- Knowledge or experience with software performance evaluation or benchmarking
- Comfortable in a fast-paced, start-up like environment
- Passion to work with mission critical services and deliver the best to customers

USA, CA, Santa Clara - 193,300.00 - 261,500.00 USD annually
USA, WA, Bellevue - 168,100.00 - 227,400.00 USD annually

### 3.47 System Development Engineer II, AWS EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | System Development Engineer II, AWS EC2 Nitro |
| 팀/조직 | AWS — AWS EC2 Nitro |
| 근무지 | Santa Clara, California, USA; Seattle, Washington, USA |
| 경력 요건 | 2+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10563021/system-development-engineer-ii-aws-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced System development engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

As System Development Engineer in this team, you will be responsible for maintaining the operational health of the service, maintaining build & release systems, and ensuring maximum up-time for our developers and customers. Our service runs at scale worldwide and as a member of this team, you will have the opportunity to work closely with developers to ship code often, and see the impact your code has on a wide range of customers from startups to enterprise companies. You will work alongside truly innovative engineers and leaders who obsess about performance, availability, scalability and durability of customer data.

Key job responsibilities
As Systems Development Engineer in the team, you are constantly striving to improve our infrastructure, enabling our engineers to move faster. Your responsibilities will include:

 - Developing tools to streamline operations as we scale to reduce operational load and improve our overall operational posture. Influencing & driving operational excellence and best practices within the organization.
 - Identifying ways to increase the automate and improve our test infrastructure and make our CI/CD more robust and flexible
 - Playing a key role in investigating and recommending best practices for maintaining and improving code quality, fleet health, and security & reliability of our service.
 - Growing our talent through actively mentoring junior engineers, improving their skills, their knowledge of our systems, and their ability to get things done. Sharing your knowledge with wider teams and writing clear and concise documentation to allow other engineers to get the most out of the service and tools.

A day in the life
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

About the team
Our team is focused on building and operating reliable, scalable systems that directly support Amazon's customers. We value collaboration, continuous improvement, and a shared commitment to operational excellence. As we look ahead, we are investing in automation, resilience, and simplifying our architecture so we can move faster with higher quality. You will join a group that encourages learning, welcomes new perspectives, and believes that making our systems better is how we make our customers' experiences better.

##### Basic Qualifications

- 2+ years of non-internship professional software development experience
- 1+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience
- 7+ years of administrative experience in networking, storage systems, operating systems and hands-on systems engineering experience
- Knowledge of systems engineering fundamentals (networking, storage, operating systems)
- Experience programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby

##### Preferred Qualifications

- Experience with PowerShell (preferred), Python, Ruby, or Java
- Experience working in an Agile environment using the Scrum methodology

USA, CA, SANTA CLARA - 148,700.00 - 201,200.00 USD annually

### 3.48 System Development Engineering, AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | System Development Engineering, AWS EC2 Nitro Team |
| 팀/조직 | AWS — AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 2+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-02 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10437989/system-development-engineering-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced System development engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

As System Development Engineer in this team, you will be responsible for maintaining the operational health of the service, maintaining build & release systems, and ensuring maximum up-time for our developers and customers. Our service runs at scale worldwide and as a member of this team, you will have the opportunity to work closely with developers to ship code often, and see the impact your code has on a wide range of customers from startups to enterprise companies. You will work alongside truly innovative engineers and leaders who obsess about performance, availability, scalability and durability of customer data.

Key job responsibilities
As Systems Development Engineer in the team, you are constantly striving to improve our infrastructure, enabling our engineers to move faster. Your responsibilities will include:
- Developing tools to streamline operations as we scale to reduce operational load and improve our overall operational posture. Influencing & driving operational excellence and best practices within the organization.
- Identifying ways to increase the automate and improve our test infrastructure and make our CI/CD more robust and flexible
- Playing a key role in investigating and recommending best practices for maintaining and improving code quality, fleet health, and security & reliability of our service.
- Growing our talent through actively mentoring junior engineers, improving their skills, their knowledge of our systems, and their ability to get things done. Sharing your knowledge with wider teams and writing clear and concise documentation to allow other engineers to get the most out of the service and tools.

A day in the life
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 2+ years of non-internship professional software development experience
- 2+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience
- 7+ years of administrative experience in networking, storage systems, operating systems and hands-on systems engineering experience
- Knowledge of systems engineering fundamentals (networking, storage, operating systems)
- Experience programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby

##### Preferred Qualifications

- Experience with PowerShell (preferred), Python, Ruby, or Java
- Experience working in an Agile environment using the Scrum methodology
- Experience in automating, deploying, and supporting large-scale infrastructure

USA, CA, SANTA CLARA - 148,700.00 - 201,200.00 USD annually

### 3.49 Systems Development Engineer , AWS EC2 Nitro Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Systems Development Engineer , AWS EC2 Nitro Team |
| 팀/조직 | AWS — AWS EC2 Nitro Team |
| 근무지 | Santa Clara, California, USA |
| 경력 요건 | 2+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-02 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10437988/systems-development-engineer-aws-ec2-nitro-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the AWS EC2 Nitro team building the foundation of cloud computing at unprecedented scale. The EC2 Nitro platform powers the world’s largest, fastest-growing, and most feature-rich cloud computing environment. Designed by AWS from the ground up, Nitro leverages a fully customized stack of hardware, firmware, and software to deliver unparalleled virtualization at a global scale. Within the EC2 Nitro organization, the team is tasked with developing the next generation of EC2 Supercomputers, optimized for high-performance training and inference workloads.

We are looking for an experienced System development engineer to drive development for new EC2 machine learning platforms. In this role, the engineer will work with a broad and deep group of technical teams that develop hardware, firmware, systems and application software etc.

As System Development Engineer in this team, you will be responsible for maintaining the operational health of the service, maintaining build & release systems, and ensuring maximum up-time for our developers and customers. Our service runs at scale worldwide and as a member of this team, you will have the opportunity to work closely with developers to ship code often, and see the impact your code has on a wide range of customers from startups to enterprise companies. You will work alongside truly innovative engineers and leaders who obsess about performance, availability, scalability and durability of customer data.

Key job responsibilities
As Systems Development Engineer in the team, you are constantly striving to improve our infrastructure, enabling our engineers to move faster. Your responsibilities will include:
 - Developing tools to streamline operations as we scale to reduce operational load and improve our overall operational posture. Influencing & driving operational excellence and best practices within the organization.
 - Identifying ways to increase the automate and improve our test infrastructure and make our CI/CD more robust and flexible
 - Playing a key role in investigating and recommending best practices for maintaining and improving code quality, fleet health, and security & reliability of our service.
 - Growing our talent through actively mentoring junior engineers, improving their skills, their knowledge of our systems, and their ability to get things done. Sharing your knowledge with wider teams and writing clear and concise documentation to allow other engineers to get the most out of the service and tools.

A day in the life
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 2+ years of non-internship professional software development experience
- 2+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience
- 7+ years of administrative experience in networking, storage systems, operating systems and hands-on systems engineering experience
- Knowledge of systems engineering fundamentals (networking, storage, operating systems)
- Experience programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby

##### Preferred Qualifications

- Experience with PowerShell (preferred), Python, Ruby, or Java
- Experience working in an Agile environment using the Scrum methodology
- Experience in automating, deploying, and supporting large-scale infrastructure

USA, CA, SANTA CLARA - 148,700.00 - 201,200.00 USD annually

### 3.50 Systems Development Engineer, EC2 Core Platforms Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Systems Development Engineer, EC2 Core Platforms Engineering |
| 팀/조직 | AWS — EC2 Core Platforms Engineering |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 2+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10574731/systems-development-engineer-ec2-core-platforms-engineering |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=300 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Build the systems that bring Amazon's newest servers to life. As a Systems Development Engineer on EC2 Core Platforms Engineering, you'll work at the seam between hardware and software to launch new compute platforms, keep the core fleet healthy at massive scale, and automate the way we build.

We own the quality, performance, and reliability of the platforms that host EC2 instances, from lab bring-up through general availability. You'll bring up and validate new EC2 server platforms, working hands-on with Nitro firmware, operating systems, and provisioning, then diagnose and reduce failures across the core fleet to drive reliability. A big part of the role is building the automation, including AI-driven tooling, that makes platform launches faster, safer, and more repeatable.

You'll collaborate across hardware engineering, Annapurna, and the Nitro component teams, working on some of the largest compute fleets in the world, where a single improvement in reliability or build automation compounds across millions of hosts.

Key job responsibilities
- Help bring up and validate new server platforms that host cloud compute instances, from early lab testing through production launch, working across firmware, operating systems, and hardware.

- Diagnose and reduce hardware and software failures across a large-scale server fleet, using a data-driven, methodical approach to find root causes and drive fixes that improve reliability.

- Build software and automation that streamline how new platforms are introduced, reducing manual effort in provisioning, deployment, and validation so platforms reach production faster and with a high quality bar.

- Develop solutions to difficult problems that span firmware, operating systems, networking, and infrastructure.

- Improve the safety, agility, and automation of the build and launch process, and share what you learn with the team.

##### Basic Qualifications

- 2+ years of non-internship professional software development experience
- 1+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience
- 3+ years of administrative experience in networking, storage systems, operating systems and hands-on systems engineering experience
- Knowledge of systems engineering fundamentals (networking, storage, operating systems)
- Experience programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby

##### Preferred Qualifications

- Knowledge of hardware platforms
- Experience working with engineering and product teams to define a product and bring it to market

USA, WA, Seattle - 129,200.00 - 174,800.00 USD annually

### 3.51 Systems Development Engineer, EC2 Core Platforms Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Systems Development Engineer, EC2 Core Platforms Engineering |
| 팀/조직 | AWS — EC2 Core Platforms Engineering |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 2+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-09 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10574735/systems-development-engineer-ec2-core-platforms-engineering |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=300 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Build the systems that bring Amazon's newest servers to life. As a Systems Development Engineer on EC2 Core Platforms Engineering, you'll work at the seam between hardware and software to launch new compute platforms, keep the core fleet healthy at massive scale, and automate the way we build.

We own the quality, performance, and reliability of the platforms that host EC2 instances, from lab bring-up through general availability. You'll bring up and validate new EC2 server platforms, working hands-on with Nitro firmware, operating systems, and provisioning, then diagnose and reduce failures across the core fleet to drive reliability. A big part of the role is building the automation, including AI-driven tooling, that makes platform launches faster, safer, and more repeatable.

You'll collaborate across hardware engineering, Annapurna, and the Nitro component teams, working on some of the largest compute fleets in the world, where a single improvement in reliability or build automation compounds across millions of hosts.

Key job responsibilities
- Help bring up and validate new server platforms that host cloud compute instances, from early lab testing through production launch, working across firmware, operating systems, and hardware.

- Diagnose and reduce hardware and software failures across a large-scale server fleet, using a data-driven, methodical approach to find root causes and drive fixes that improve reliability.

- Build software and automation that streamline how new platforms are introduced, reducing manual effort in provisioning, deployment, and validation so platforms reach production faster and with a high quality bar.

- Develop solutions to difficult problems that span firmware, operating systems, networking, and infrastructure.

- Improve the safety, agility, and automation of the build and launch process, and share what you learn with the team.

##### Basic Qualifications

- 2+ years of non-internship professional software development experience
- 1+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience
- 7+ years of administrative experience in networking, storage systems, operating systems and hands-on systems engineering experience
- Knowledge of systems engineering fundamentals (networking, storage, operating systems)
- Experience programming with at least one modern language such as C++, C#, Java, Python, Golang, PowerShell, Ruby

##### Preferred Qualifications

- Knowledge of hardware platforms
- Experience working with engineering and product teams to define a product and bring it to market

USA, WA, Seattle - 129,200.00 - 174,800.00 USD annually

### 3.52 Embedded C/C++ Engineer, AWS Hardware Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded C/C++ Engineer, AWS Hardware Engineering |
| 팀/조직 | AWS — AWS Hardware Engineering |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10618981/embedded-c-c-engineer-aws-hardware-engineering |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=embedded+software&result_limit=100&offset=600 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Amazon Web Services (AWS) is the world leader in providing a highly reliable, scalable, low-cost infrastructure platform in the cloud that powers hundreds of thousands of businesses in 190 countries around the world!

Passionate about building, owning and operating massively scalable systems? Experienced in building and leading teams of highly competent software engineers? Want to make a billion-dollar impact? If so, we have an exciting opportunity for you.

The Team: We're an agile, independent team working to build a brand new AWS product. We need developers who are capable of breaking down and solving complex problems. This team will have the opportunity to work on highly visible projects that directly impact hundreds of other teams at Amazon.

Developers at Amazon work on real world problems on a global scale, own their systems end-to-end, and influence the direction of our technology that impacts hundreds of millions customers around the world. Join a team of passionate, customer obsessed developers that think big and have fun.

Key job responsibilities
- Develop and integrate BMC features for new Cloud platform storage, HSM, AI accelerators architectures
- Support day to day AWS Cloud production issues to keep AWS Cloud hardware infrastructure availability capacity
- Collaborate with multiple AWS organizations to meet the customer workloads and data security requirements
- Innovate leveraging AI tools new secure manageability and monitoring solutions that can scale across million servers across AWS regions

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

The starting pay for this position is listed below. Starting Day 1 of employment, Amazon offers EAP, Mental Health Support, Medical Advice Line, 401(k) matching. Learn more about our benefits at <https://hiring.amazon.com/why-amazon/benefits>. 

Cupertino, CA, USA - 184,700.00 USD Annually
Seattle, WA, USA - 160,600.00 USD Annually

### 3.53 Embedded SDE II, Hardware Engineering Services

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded SDE II, Hardware Engineering Services |
| 팀/조직 | AWS — Hardware Engineering Services |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 2+ years of embedded firmware development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-20 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10610733/embedded-sde-ii-hardware-engineering-services |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

The AWS Hardware Engineering team creates server designs for Amazon’s innovative web services. Our designs are industry-leading in frugality and operational excellence, and are critical to the success of the AWS business and millions of customers who use AWS today. Our engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.

The AWS Firmware team drives system innovation in the servers used by all of Amazon Web Services, including EC2, S3, CloudFront, etc. Our engineers solve the hardest problems that fuse software, hardware, and the cloud. We take big bets on new concepts, enabling AWS services to continue to revolutionize the industry.

We are looking for an Embedded Software Development engineer to build and own the server related firmware. As an embedded software development engineer in this team, you will work with a team of world-class developers who thrive on creating innovative, scalable solutions for real-world data center infrastructure problems. You will be part of development efforts to build, validate, and support firmware in diverse technology domains from embedded software to large-scale distributed software systems, using proprietary and open source technologies.

Why it matters
Public cloud IT services represent the majority of growth in the overall IT services market and will continue to do so for several years to come. The scale of AWS, combined with an understanding of how our software and hardware is used, creates a unique opportunity for component customizations that will directly benefit our customers.

Why you will love it
You will work with engineers across the company to build software for the next-generation platform. You will have a direct impact on our bottom line and the ability to deliver improvements for our developers. You will be part of a growing, fast paced, and fun team. You will have ownership for the implementation of your work. You will see direct product improvements based on the results of your work.

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Key job responsibilities
Server Baseboard Management Controller (BMC) software.
Embedded system development.
Scripting language development.
Data Center Operation Support.
Linux driver development.

A day in the life
As an experienced Embedded Software Development engineer, you will build and own the server related firmware. You will work with a team of world-class software developers who thrive on creating innovative, scalable solutions for real-world data center infrastructure problems. You will be part of development efforts to build, validate, and support firmware in diverse technology domains from embedded software to large-scale distributed software systems, using proprietary and open source technologies.

About the team
\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 2+ years of embedded firmware development experience
- 3+ years of non-internship professional software development experience
- Experience debugging, profiling, and implementing best software engineering practices in large-scale systems
- Knowledge of system performance, memory management, and parallel computing principles
- Knowledge of Python and/or C++ programming

##### Preferred Qualifications

- 3+ years of embedded firmware development experience
- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Master's degree or equivalent

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.54 Embedded Software Dev Engineer, AWS Hardware Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Dev Engineer, AWS Hardware Engineering |
| 팀/조직 | AWS — AWS Hardware Engineering |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-22 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10556875/embedded-software-dev-engineer-aws-hardware-engineering |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join AWS Hardware Engineering to design the servers powering the world's leading cloud platform and AI/ML infrastructure. We're seeking an exceptional Embedded Software Engineer for our team to accelerate critical firmware initiatives across millions of servers worldwide.

We are seeking an exceptional Embedded Software Engineer to join our PSC (Power Shelf Controller) team. In this role, you will develop embedded software for critical power infrastructure in the data center, accelerate critical firmware migration initiatives across our massive server fleet while delivering security and operationally critical features that directly impact AWS infrastructure reliability. Your work will power the backbone of AWS compute infrastructure, including the servers that enable AI/ML workloads for customers worldwide.

The ideal candidate will be an innovative self-starter with deep expertise in firmware and embedded systems. You will gain comprehensive understanding of our server firmware stack and analyze it in both current and future contexts. Using your systems knowledge, you will architect solutions to complex multi-factor problems, including firmware deployment strategies that minimize customer impact and optimize operational efficiency across millions of servers supporting diverse workloads from traditional compute to advanced machine learning applications.

You will collaborate with engineers across AWS and external partners, leading development efforts that span architecture, hardware validation, and software services teams. Your work will directly contribute to critical initiatives that enhance our infrastructure security, reliability, and operational excellence—ensuring the foundation for tomorrow's AI/ML innovations remains robust and scalable.

AWS Engineers are shaping the way people use computers and designing the future of cloud computing technology – come help us make history!

Key job responsibilities
Design and develop firmware solutions for AWS servers, contributing to server designs that power millions of customer workloads.
Lead the complete development lifecycle from initial conception through production deployment, ensuring robust and scalable firmware implementations across our massive server fleet.
Architect and implement firmware deployment strategies that minimize customer impact while maintaining the highest standards of security and operational excellence.
Collaborate closely with cross-functional teams including hardware engineers, validation teams, software services to optimize functionality and performance.
Explore and evaluate emerging technologies and their potential impact on AWS infrastructure, making recommendations for adoption and integration into our firmware stack.
Drive technical solutions for problems, balancing security requirements, operational efficiency, and system reliability.
Tailor firmware solutions specifically for the AWS environment, ensuring seamless integration with our unique infrastructure requirements and operational workflows.
Mentor team members and contribute to the continuous improvement of development processes, tools, and best practices.

A day in the life
Most days, you'll dive into code—whether that's developing new security features, optimizing firmware deployment strategies, or debugging a tricky issue that's affecting a subset of servers.
You'll collaborate a lot. Maybe it's a quick sync with platform teams about an upcoming deployment, or a deeper technical discussion with hardware engineers about a new server design. You might work with internal customers to understand their requirements.
Some days you'll be architecting solutions to complex problems. Other days you might be mentoring a teammate through a code review or exploring a new technology that could improve our firmware stack.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience in embedded development in C/C++
- Knowledge of professional software engineering & best practices for full software development life cycle, including coding standards, software architectures, code reviews, source control management, continuous deployments, testing, and operational excellence

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Knowledge of ARM CPUs
- Experience writing low level drivers
- Knowledge in one of communication protocols I2C, SPI, USB, UART

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.55 Embedded Software Development Engineer II (C/C++), EC2 Instance Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Development Engineer II (C/C++), EC2 Instance Networking |
| 팀/조직 | AWS — EC2 Instance Networking |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-26 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10430371/embedded-software-development-engineer-ii-c-c-ec2-instance-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=embedded+software&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized (SDN) networking in the world’s biggest public cloud?

The Amazon Elastic Compute Cloud (EC2) Instance Networking team owns the packet pipeline that runs right beneath all our customer's EC2 VPC instances, adding features like firewalling (security groups), billing and monitoring as we touch every single packet on every single host across our massive worldwide fleet. Our vision is to combine the performance of bare metal networking while maintaining all the benefits of the cloud, including delivering features not possible on bare metal i.e. true Software Defined Networking (SDN).

We are looking for an Embedded Software Development Engineer II (C/C++) to help build our next generation of automation and analytics services to help scale AWS VPC. In this role, you will be part of a team that builds scalable frameworks and highly available services to automate fault detection (e.g. test failures, crashes, network performance degradation), remediation strategies, data warehouse analytics, and data visualizations across a large organization. This will require a thorough understanding of AWS networking components, back-end software development using a variety of AWS services, full-stack web development, and familiarity with exciting computer science fields such as machine learning and real-time data processing of time series data. You will also have the opportunity to impact and influence a wide range of teams across EC2 by developing frameworks used in validation of end-customer workloads on both production and pre-production environments.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.56 Embedded Software Development Engineer II (C/C++), EC2 Nitro Instance Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Development Engineer II (C/C++), EC2 Nitro Instance Networking |
| 팀/조직 | AWS — EC2 Nitro Instance Networking |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-26 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10430379/embedded-software-development-engineer-ii-c-c-ec2-nitro-instance-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized (SDN) networking in the world’s biggest public cloud?

The Amazon Elastic Compute Cloud (EC2) Instance Networking team owns the packet pipeline that runs right beneath all our customer's EC2 VPC instances, adding features like firewalling (security groups), billing and monitoring as we touch every single packet on every single host across our massive worldwide fleet. Our vision is to combine the performance of bare metal networking while maintaining all the benefits of the cloud, including delivering features not possible on bare metal i.e. true Software Defined Networking (SDN).

We are looking for a Embedded Software Development Engineer II (C/C++) to help build our next generation of automation and analytics services to help scale AWS VPC. In this role, you will be part of a team that builds scalable frameworks and highly available services to automate fault detection (e.g. test failures, crashes, network performance degradation), remediation strategies, data warehouse analytics, and data visualizations across a large organization. This will require a thorough understanding of AWS networking components, back-end software development using a variety of AWS services, full-stack web development, and familiarity with exciting computer science fields such as machine learning and real-time data processing of time series data. You will also have the opportunity to impact and influence a wide range of teams across EC2 by developing frameworks used in validation of end-customer workloads on both production and pre-production environments.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.57 Embedded Software Development Engineer II, AWS Hardware Engineering Services

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Development Engineer II, AWS Hardware Engineering Services |
| 팀/조직 | AWS — AWS Hardware Engineering Services |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10622147/embedded-software-development-engineer-ii-aws-hardware-engineering-services |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

The AWS Hardware Engineering team creates server designs for Amazon’s innovative web services. Our designs are industry-leading in frugality and operational excellence, and are critical to the success of the AWS business and millions of customers who use AWS today. Our engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.

The AWS Firmware team drives system innovation in the servers used by all of Amazon Web Services, including EC2, S3, CloudFront, etc. Our engineers solve the hardest problems that fuse software, hardware, and the cloud. We take big bets on new concepts, enabling AWS services to continue to revolutionize the industry.

We are looking for an Embedded Software Development engineer to build and own the server related firmware. As an embedded software development engineer in this team, you will work with a team of world-class software developers who thrive on creating innovative, scalable solutions for real-world data center infrastructure problems. You will be part of development efforts to build, validate, and support firmware in diverse technology domains from embedded software to large-scale distributed software systems, using proprietary and open source technologies.

Why it matters
Public cloud IT services represent the majority of growth in the overall IT services market and will continue to do so for several years to come. The scale of AWS, combined with an understanding of how our software and hardware is used, creates a unique opportunity for component customizations that will directly benefit our customers.

Why you will love it
You will work with engineers across the company to build software for the next-generation platform. You will have a direct impact on our bottom line and the ability to deliver improvements for our developers. You will be part of a growing, fast paced, and fun team. You will have ownership for the implementation of your work. You will see direct product improvements based on the results of your work.

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Key job responsibilities
Server Baseboard Management Controller (BMC) Software.
Scripting language development.
Data Center Operation Support.
Linux driver development.

A day in the life
As an experience Senior Software Development engineer, you will build and own the server related firmware. As a Senior Engineer in this team, you will work with a team of world-class software developers who thrive on creating innovative, scalable solutions for real-world data center infrastructure problems. You will be part of development efforts to build, validate, and support firmware in diverse technology domains from embedded software to large-scale distributed software systems, using proprietary and open source technologies.

About the team
\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences\*
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\*Work/Life Balance\*
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\*Inclusive Team Culture\*
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (diversity) conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth\*
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience in embedded development in C/C++
- Knowledge of system performance, memory management, and parallel computing principles
- Bachelor's degree or equivalent

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Master's degree in Computer Science, Engineering, Mathematics, or a related field
- 3+ years of embedded firmware development experience

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, TX, Austin - 143,700.00 - 194,400.00 USD annually

### 3.58 Embedded Software Engineer , EFA Annapurna

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer , EFA Annapurna |
| 팀/조직 | Annapurna Labs — EFA Annapurna |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 5+ years of professional experience in embedded software development, with strong proficiency in C/C++ |
| 고용형태 | full-time |
| 게시일 | 2026-09-02 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10525878/embedded-software-engineer-efa-annapurna |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs, a key division within Amazon, seeks a Software Embedded Development Engineer to design, develop, and optimize mission-critical embedded software for cloud infrastructure. You will join teams focused on networking, machine learning acceleration, and high-performance computing (HPC), impacting millions of AWS services globally.

Cutting-Edge Technology: Work on custom silicon (e.g., Graviton, ML accelerators) and innovative networking solutions at the intersection of hardware and software.

Growth & Innovation: Benefit from AWS’s resources, mentorship programs, and opportunities to publish technical content.

Apply Now: Join a team that defines the future of cloud computing through embedded innovation.

About the team
Impact at Scale: Your work will power AWS’s most advanced services, serving millions of customers.

##### Basic Qualifications

- Bachelor's degree in Computer Science or a related field
- 5+ years of professional experience in embedded software development, with strong proficiency in C/C++
- Hands-on experience developing firmware, device drivers, or user-space applications for embedded systems, including low-level hardware interaction

##### Preferred Qualifications

- Knowledge of network design, protocols and troubleshooting
- Experience communicating clearly and concisely with leadership, stakeholders, and cross-functional teams
- Experience with AWS or cloud technologies
- Knowledge of hardware/software co-design.
- Familiarity with storage protocols

### 3.59 Embedded Software Engineer - Networking drivers, ENA team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer - Networking drivers, ENA team |
| 팀/조직 | Annapurna Labs — ENA team |
| 근무지 | Haifa, Haifa, ISR |
| 경력 요건 | 3+ years of professional software development experience with strong C/C++14 programming skills |
| 고용형태 | full-time |
| 게시일 | 2026-03-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10375571/embedded-software-engineer-networking-drivers-ena-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join AWS's ENA (Elastic Network Adapter) drivers team and build the networking software that powers millions of cloud instances worldwide. We develop high-performance kernel and user-space drivers for multiple operating systems running on the virtual machines that deliver exceptional bandwidth, low latency, and optimal performance across AWS's global infrastructure.

As an embedded Software Engineer, you'll work on drivers running across Linux, Windows, DPDK, FreeBSD and other operating systems. Your code will impact AWS customers globally through both proprietary AWS technologies and open-source contributions. You'll collaborate with multiple teams, contribute to upstream projects, and solve challenging performance problems at a massive scale.

Key job responsibilities
- Design and implement networking drivers for AWS Nitro controllers powering millions of servers
- Optimize network performance: improve bandwidth utilization, packets-per-second (PPS), cycles-per-packet and reduce latency
- Develop and maintain kernel and user-space drivers across multiple operating systems (Linux, Windows, DPDK, FreeBSD, MacOS and other operating systems)
- Contribute to open-source repositories including the Linux kernel and upstream projects
- Debug complex networking issues in production environments with customer-facing impact
- Collaborate with multiple teams, kernel maintainers, AWS service teams and AWS customers
- Monitor driver performance metrics and maintain code quality standards
- Build monitoring and automation tools to enhance driver testing for functionality, reliability, and performance

##### Basic Qualifications

- Bachelor's degree in Computer Science, Computer Engineering, Electrical Engineering, or equivalent work experience
- 3+ years of professional software development experience with strong C/C++14 programming skills
- Experience with systems programming (kernel-space or user-space development)
- Understanding of networking concepts: TCP/IP stack, network protocols or network driver development
- Familiarity with at least one of: Linux, Windows or FreeBSD operating systems

##### Preferred Qualifications

- Contributions to open-source projects or upstream kernel work
- Performance profiling and optimization experience
- Knowledge of BPF/eBPF programming
- Experience with Windows Hardware Lab Kit (HLK) certification
- Experience with DPDK kernel bypass, SR-IOV, or hardware offload technologies
- Understanding of PCIe, DMA, or hardware-software interfaces

### 3.60 Embedded Software Engineer - Nitro , Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer - Nitro , Annapurna Labs |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 3 years of experience with embedded SW development |
| 고용형태 | full-time |
| 게시일 | 2026-09-28 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10561329/embedded-software-engineer-nitro-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs is a semiconductor company established by semiconductor industry veterans and is now part of Amazon Web Services. We develop leading edge products, manufactured with cutting edge technologies. We offer a dynamic, open, teamwork environment operating at a high pace. Join us and become part of an elite team working on new disruptive system architectures. We are growing and we're hiring people who are inspired by the opportunity to define and build the next generation semiconductor platform.

The Data Path HAL team is looking for an experienced Embedded Software Engineer, to join us in building the next generation of networking products. You’ll have the opportunity to work on the technologies that power the world’s largest cloud provider, in a dynamic, open, fast-paced environment.

In this role you will be leading tasks involving peers from multiple disciplines, while enjoying every step of the journey.
You will have the opportunity to work on the heart of the network engine, at the world’s largest cloud provider, in a dynamic, open, fast-paced environment.
For further information we invite you to watch the 2025 re:Invent keynote: https://www.youtube.com/watch?v=JeUpUK0nhC0&t=4013s

##### Basic Qualifications

- 3 years of experience with embedded SW development
- Fluent in C
- Experience with HW/SW interfaces at both the board and chip level
- Electrical/Computer Engineering graduate.

##### Preferred Qualifications

- Experience with SoC development life cycle
- Experience working in Linux environments
- Personal characteristics: Team player, highly motivated and committed, passionate about SW development, a fast learner, and willing to work in a dynamic environment

### 3.61 Embedded Software Engineer - Nitro , Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer - Nitro , Annapurna Labs |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 2+ years of embedded firmware development experience |
| 고용형태 | full-time |
| 게시일 | 2026-08-31 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10521736/embedded-software-engineer-nitro-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs is a semiconductor company established by semiconductor industry veterans and is now part of Amazon Web Services. We develop leading edge products, manufactured with cutting edge technologies. We offer a dynamic, open, teamwork environment operating at a high pace. Join us and become part of an elite team working on new disruptive system architectures. We are growing and we're hiring people who are inspired by the opportunity to define and build the next generation semiconductor platform.

The Chip HAL team is looking for a talented Embedded Software Engineer, to join us in building the next generation of networking products. You’ll have the opportunity to work on the technologies that power the world’s largest cloud provider, in a dynamic, open, fast-paced environment.

In this role you will be leading tasks involving peers from multiple disciplines, while enjoying every step of the journey.
You will have the opportunity to work on the heart of the network engine, at the world’s largest cloud provider, in a dynamic, open, fast-paced environment.

##### Basic Qualifications

- Bachelor's degree in Computer Science, Computer or Electrical Engineering, or a related field
- 2+ years of embedded firmware development experience
- Strong hands-on experience in C development

##### Preferred Qualifications

- Experience with SoC development life cycle
- Experience working in Linux environments
- Multi-core/multi-threaded coding experience
- Experience with networking protocols
- Experience with real-time performance profiling and optimization

### 3.62 Embedded Software Engineer, AWS Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, AWS Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Annapurna Labs |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 3+ years of professional C development experience on embedded or low-level systems. |
| 고용형태 | full-time |
| 게시일 | 2026-11-12 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10603256/embedded-software-engineer-aws-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs, an Amazon company, is looking for talented engineers to help us develop a semiconductor platform based on a revolutionary architecture.

Key job responsibilities
The Linux Kernel development team is looking for a talented C engineer with experience in embedded systems, to join us in building the high-end AWS NITRO system. You’ll have the opportunity to work on the top technologies powering the world’s largest cloud provider, in a dynamic, open, fast-paced environment. As part of your role, you will develop performance-critical code for embedded and low-level systems, grow into Linux driver development and contribute to the open-source community, and own features end-to-end: design, implementation, testing and release.

About the team
\*Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
\*Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
\*Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why flexible work hours and arrangements are part of our culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
\*Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.
\*Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of professional C development experience on embedded or low-level systems.
- Strong C programming language skills.
- Experience developing software in a Linux environment (user space or kernel).
- Solid understanding of computer architecture
- Experience with HW/SW interfaces
- BSc. in Computer Science or Electrical Engineering

##### Preferred Qualifications

- Experience with Linux kernel or device driver development
- Experience with SoC development life cycle or board / silicon bring-up
- Experience with networking, storage or PCIe devices
- Rust programming skills
- Contributions to open-source projects

### 3.63 Embedded Software Engineer, AWS Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, AWS Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Annapurna Labs |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 5+ years of experience in embedded SW development |
| 고용형태 | full-time |
| 게시일 | 2025-07-21 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/3038930/embedded-software-engineer-aws-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs, an Amazon company, is looking for talented engineers to help us develop a semiconductor platform based on a revolutionary architecture.

Key job responsibilities
The Linux Kernel development team is looking for a talented Linux kernel expert with experience in embedded systems, to join us in building the high-end AWS NITRO system. You’ll have the opportunity to work on the top technologies powering the world’s largest cloud provider, in a dynamic, open, fast-paced environment. As part of your role you will develop kernel drivers and share your code with the Linux community. This is a rare opportunity to develop code that runs at such a high scale, with strict reliability and security demands.

About the team
\*Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
\*Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
\*Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why flexible work hours and arrangements are part of our culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
\*Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.
\*Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of experience in embedded SW development
- Strong programming language skills in C, Python, etc.
- Familiar with Linux kernel (drivers, networking, I/O, monitoring)
- Deep understanding of computer architecture
- Experience with HW/SW interfaces
- B.A. / BSc. in Computer Science or Electrical Engineering
- Personal characteristics: team player, highly motivated, willing to work in a dynamic and demanding environment, and a fast learner

##### Preferred Qualifications

- Experience with SoC development life cycle Strong problem solving and debugging skills

### 3.64 Embedded Software Engineer, Annapurna

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, Annapurna |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-07 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10571818/embedded-software-engineer-annapurna |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs is a semiconductor company established by semiconductor industry veterans and is now part of Amazon Web Services. We develop leading edge products, manufactured with cutting edge technologies. We offer a dynamic, open, teamwork environment operating at a high pace. Join us and become part of an elite team working on new disruptive system architectures. We are growing and hiring people who are inspired by the opportunity to define and build the next generation semiconductor platform.

The Annapurna Labs team is looking for a junior Embedded Software Engineer, to join us in building the next generation of networking products. You’ll have the opportunity to work on the technologies that power the world’s largest cloud provider, in a dynamic, open, fast-paced environment. Working for Annapurna Labs is a thrilling and constant learning experience. As an embedded SW development engineer, you will be responsible for developing features for Annapurna Labs next-generation hardware, to enable high network bandwidth and packets-per-seconds (PPS) performance, with consistently low latency. You will work to bring up a broad selection of instance types, optimized for various use cases, to suit each of our customers’ needs, such as varying combinations of CPU, memory, storage, and networking capabilities. As a SW development engineer, you will play a key role in shaping architecture definitions and SW system designs and help to resolve complex customer issues. You will continuously evolve technically, while working to monitor AWS cloud health, maintain high-quality standards, develop highly optimized code, and provide exceptional customer satisfaction.

We are seeking an engineer to join our team that owns the network stack for EC2 distributed AI/ML systems. The team develops support for a variety of frameworks and communication libraries including NCCL, NVSHMEM, NIXL, NCCL GIN, and Perplexity kernels.

For further information we invite you to watch the 2025 re:Invent keynote <https://www.youtube.com/watch?v=JeUpUK0nhC0>

About the team
\*Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
\*Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
\*Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why flexible work hours and arrangements are part of our culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
\*Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.
\*Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Bachelor's degree in Computer Science, Engineering, Mathematics, or a related field
- Strong C/C++ skills

##### Preferred Qualifications

- Experience building complex software systems that have been successfully delivered to customers
- Experience with HW/SW interfaces at both the board and chip level
- Experience contributing to the architecture and design (architecture, design patterns, reliability and scaling) of new and current systems
- Experience in embedded development in C/C++
- Personal characteristics: team player, highly motivated, willing to work in a dynamic and demanding environment, creative, and a fast learner

### 3.65 Embedded Software Engineer, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, Annapurna Labs |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 2+ years of experience with embedded SW development |
| 고용형태 | full-time |
| 게시일 | 2026-01-08 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/3155020/embedded-software-engineer-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Join the Amazon Web Services family and take part in the development of next generation products that will define the future of the world’s leading cloud.

Annapurna Labs, an Amazon company, is looking for talented engineers to help us develop a semiconductor platform based on a revolutionary architecture.

The Nitro firmware team, part of Annapurna Labs, is position in the very heart of AWS technology engine.
Looking for an experienced Embedded Software Engineer, to join us in building the next generation of our products.

In this role you will be leading tasks involving peers from multiple disciplines, while enjoying every step of the journey.
You will have the opportunity to work on the heart of the network engine, at the world’s largest cloud provider, in a dynamic, open, fast-paced environment.

For further information we invite you to watch the AWS re:Invent 2025 - Deep Dive into the AWS Nitro System (CMP316) <https://www.youtube.com/watch?v=cD1mNQ9YbeA>

About the team
\*Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
\*Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
\*Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why flexible work hours and arrangements are part of our culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
\*Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (diversity) conferences, inspire us to never stop embracing our uniqueness.
\*Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 2+ years of experience with embedded SW development
- Fluent in C
- Computer Science/Electrical/Computer Engineering graduate holding a BSc.

##### Preferred Qualifications

- Experience with HW/SW interfaces at both the board and chip level
- Understanding of computer architecture
- Knowledge of network driver development and protocols
- Knowledge of SoC development life cycle
- Knowledge of working in Linux environments

### 3.66 Embedded Software Engineer, Annapurna Ml Software

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, Annapurna Ml Software |
| 팀/조직 | Annapurna Labs — Annapurna Ml Software |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10612795/embedded-software-engineer-annapurna-ml-software |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago- even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

In Annapurna Labs we are at the forefront of hardware/software co-design not just in Amazon Web Services (AWS) but across the industry. Our Annapurna MLA Software team is looking for candidates interested in diving deep into the different hardware technologies that power our Machine Learning servers and develop the software and firmware to drive, support and sustain these technologies as they evolve through concept and manufacturing, and finally take their place in our rapidly expanding fleet of bleeding edge Machine Learning products our customers demand.

Key job responsibilities
- Architect and develop mission-critical software that powers Annapurna Labs' next-generation machine learning platforms
- Collaborate with EC2 teams and manufacturing partners to ensure smooth system integration
- Drive end-to-end qualification processes for new software implementations
- Craft high-performance solutions using C/C++ running on Linux

A day in the life
You'll design and develop the software and firmware that drives NeuronSwitches- the high-performance interconnect fabric for Trainium chips. Day-to-day, you'll work closely with EC2, Annapurna Labs teams and manufacturing teams to bring up new hardware, debug board-level issues and optimize data paths. You'll write device drivers, build ML infrastructure, implement switch fabric control logic and develop the tooling needed for testing, qualification, and production deployment.
This is hands-on systems work- from initial hardware bring-up through manufacturing scale-up.

About the team
The Annapurna ML Software team builds the software and firmware that powers NeuronSwitches- AWS' next-generation switching infrastructure forming the high-performance interconnect fabric for Trainium 3 chips. We focus on mission-mode control of sensors, board-level hardware, and the critical data paths that enable chip-to-chip communication at scale. Our work spans device drivers, switched fabric and everything in between- from debug and testing through qualification and manufacturing.

We work at the hardware-software boundary where silicon meets systems. While ML engineers optimize models and algorithms, we ensure the underlying infrastructure can move data at the speeds those workloads demand. If you're excited about low-level systems programming, hardware bring-up, and building the foundation that makes next generation AI possible, this is the team
for you.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, TX, Austin - 143,700.00 - 194,400.00 USD annually

### 3.67 Embedded Software Engineer, EC2 Nitro Networking , EC2 Nitro Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, EC2 Nitro Networking , EC2 Nitro Networking |
| 팀/조직 | AWS — EC2 Nitro Networking , EC2 Nitro Networking |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-21 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10584826/embedded-software-engineer-ec2-nitro-networking-ec2-nitro-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We’re at an exciting juncture to redefine the future of EC2 networking for Cloud Computing in 2026. To achieve our ambitious goals, we’re expanding our team and looking for talented engineers like you to be part of this journey.

You will be part of a team that owns the software-defined networking (SDN) dataplane stack that powers EC2 networking across diverse applications such as Machine Learning, Cloud Gaming, Health, Fintech, and Video Streaming. Your work will impact millions of customers globally, delivering secure, scalable, and high-performance networking solutions at incredible scale.

You will own the design, implementation, and testing, and delivery of performance and availability optimizations that power Machine Learning workloads across HPC and Accelerated Platforms in EC2 Nitro.

We are seeking a Software Engineer with experience in Dataplane development, System Software/Embedded software, Cloud Computing, and Networking to join our team. This role will allow you to influence and impact multiple technology areas, providing an opportunity to innovate across a variety of platforms and systems.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, you are surrounded by talent that will provide you opportunities to grow your skills and knowledge.

Key job responsibilities
- Design, scoping, implementation, and integration testing of performance optimizations and dataplane features that run on the EC2 Nitro System that power Machine Learning workloads.
- You set high standards for development processes, tools, and automation to enhance team productivity and quality.
- You influence best engineering practices on design and coding.
- You identify business problems and opportunities, and advocate for technical solutions that influences the technical roadmap for your team.
- Mentor junior engineers with scoping, design, and developing scalable and maintainable code.
- Collaborate with Senior/Principal Engineers, Product Managers, Sr TPMs, and cross-functional teams to define requirements, system architectures, and implement robust and scalable solutions.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- Experience in embedded development in C/C++
- Experience writing low level drivers
- Knowledge of system performance, memory management, and parallel computing principles

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.68 Embedded Software Engineer, EC2 VPC networking , EC2 VPC

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, EC2 VPC networking , EC2 VPC |
| 팀/조직 | AWS — EC2 VPC networking , EC2 VPC |
| 근무지 | San Diego, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-04-22 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10400003/embedded-software-engineer-ec2-vpc-networking-ec2-vpc |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized networking in one of the world's largest public clouds?

The Amazon Elastic Compute Cloud (EC2) NX Platforms team owns the packet processing pipeline running beneath every EC2 instance — adding encryption, firewalls (security groups), routing, billing, and monitoring to every packet on every host across our worldwide fleet of 9M+ hosts in more than 30 regions. Our vision: deliver bare-metal networking performance while raising the bar on EC2's security, availability, and reliability — unlocking capabilities only possible through true Software Defined Networking (SDN).

We are growing fast and looking for senior systems engineers who can deliver ultra-high performance — our goal is processing millions of packets per second on a single CPU core. This demands highly optimized data structures, low-level hardware tuning, and expertise in C/C++. If you have a passion for systems software engineering — kernel development, embedded systems, or high-performance networking — this is a unique opportunity to define the next generation of the platform powering all new EC2 instance families and VPC features for years to come.

Your code ships to production across the entire EC2 fleet — powering services like AWS Lambda and every external workload running on EC2. With frequent deployments and full ownership from design through operation, your contributions have immediate, measurable impact at global scale.

With an extensive network and access to Principal, Sr. Principal, and Distinguished Engineers across EC2, AWS, and Amazon, there are many stretch opportunities to grow your skills and knowledge.

Ready to build the networking substrate for the world's largest cloud? Apply today.

Key job responsibilities
- Own the end-to-end design, scoping, implementation, and integration testing of new features that run on the EC2 Nitro System.
- Design and build secure and scalable services to enable monitoring, diagnostics, and automated recovery.
- Design and build next generation hardware/software validation platforms that enables efficient CI/CD.
- Collaborate with cross-functional teams to understand and define requirements, design system architectures, and implement robust and scalable solutions.
- Continuously improve development processes, tools, and automation to enhance productivity and quality.
- Mentor junior engineers with scoping, design, and developing scalable and maintainable code.

About the team
\* Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\* Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why flexible work hours and arrangements are part of our culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\* Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience in embedded development in C/C++

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Knowledge of system performance, memory management, and parallel computing principles

USA, CA, San Diego - 143,700.00 - 194,400.00 USD annually

### 3.69 Embedded Software Engineer, EFA Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, EFA Team |
| 팀/조직 | Annapurna Labs — EFA Team |
| 근무지 | Haifa, Haifa, ISR |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-08-23 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10496770/embedded-software-engineer-efa-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs is a semiconductor company established by semiconductor industry veterans and is now part of Amazon Web Services. We develop leading edge products, manufactured with cutting edge technologies. We offer a dynamic, open, teamwork environment operating at a high pace. Join us and become part of an elite team working on new disruptive system architectures. We are growing and we're hiring people who are inspired by the opportunity to define and build the next generation semiconductor platform.

The Annapurna Labs team is looking for a junior Embedded Software Engineer, to join us in building the next generation of networking products. You’ll have the opportunity to work on the technologies that power the world’s largest cloud provider, in a dynamic, open, fast-paced environment. Working for Annapurna Labs is thrilling and a constant learning experience. As an embedded SW development engineer, you will be responsible for developing features for Annapurna Labs next-generation hardware, to enable high network bandwidth and packets-per-seconds (PPS) performance, with consistently low latency.
You will join teams focused on networking, machine learning acceleration, and high-performance computing (HPC), impacting millions of AWS services globally.
You will work to bring up a broad selection of instance types, optimized for various use cases, to suit each of our customer’s needs, such as varying combinations of CPU, memory, storage, and networking capabilities. As a SW development engineer, you will play a key role in shaping architecture definitions and SW system designs, and help to resolve complex customer issues. You will continuously evolve technically, while working to monitor AWS cloud health, maintain high quality standards, develop highly-optimized code, and provide exceptional customer satisfaction.

For further information we invite you to watch the 2025 re:Invent keynote <https://www.youtube.com/watch?v=JeUpUK0nhC0>

Key job responsibilities
We will be conducting a unique onboarding training program, where you will be studying the following with our technical experts and team leaders:

\* Embedded systems basics
\* Annapurna technologies in EC2
\* Cloud compute development
\* Networking 101

##### Basic Qualifications

- B.Sc. in Computer Science/Computer Engineering/Electrical Engineering or related field. Make sure to include a grade sheet with your CV in a single PDF
- Knowledge of C programming language

##### Preferred Qualifications

- Experience in embedded SW Development
- Hands-on experience developing in a Linux environment
- Experience with HW/SW interfaces at both the board and chip level
- Understanding of computer architecture
- Personal characteristics: team player, highly motivated, willing to work in a dynamic and demanding environment, creative, and a fast learner

### 3.70 Embedded Software Engineer, Graviton

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, Graviton |
| 팀/조직 | Annapurna Labs — Graviton |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 2+ years of embedded firmware development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-09 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10599728/embedded-software-engineer-graviton |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Working for Annapurna Labs is thrilling, fast-paced, and a constant learning experience. The AWS Graviton SW team is looking for an Embedded Engineer to join us in building next-generation platforms. In this role, you will develop firmware and low-level software for our custom silicon, participate in board and chip bring-ups, and help bring Graviton devices into the AWS fleet at scale. If you're passionate about working at the intersection of hardware and software — from first silicon power-on to production deployment — this is the role for you.

Key job responsibilities
- Develop and maintain embedded firmware (C/C++) for Graviton platform components, including host MCU and related subsystems
- Participate in board and chip bring-up activities — from early silicon validation through production readiness
- Develop and maintain boot loaders, drivers, and RTOS-based firmware for multi-core ARM devices
- Collaborate with hardware engineers to validate new board designs, reading schematics and using lab tools (oscilloscopes, logic analyzers) for hands-on debugging
- Develop firmware flows and commands used during fleet testing, monitoring, and operational events (e.g., Gamedays)
- Contribute to the full lifecycle of platform development — from prototype to high-volume production in the AWS fleet
- Work cross-functionally with silicon, platform, and fleet health teams to ensure reliability and performance at scale

A day in the life
You'll be debugging a new chip's first boot sequence in the lab, writing firmware for hardware monitoring, or collaborating with hardware engineers on next-generation platform designs. You'll work across Annapurna Labs teams - from silicon design to fleet operations - ensuring our Graviton platforms are robust and ready for the world's largest cloud.

About the team
The AWS Graviton SW team is looking for an Embedded Engineer to join us in building next generation platforms. On the SoC team, you'll be working on large and complicated boards, bringing our Silicon devices into the AWS fleet. You'll have the opportunity to shape our next gen platforms and work on the technologies that power the world's largest Cloud provider.
 Are you ready to join the future?

To learn more about Annapurna Labs and get a feel of our products, you are welcome to watch the following videos:
﻿AWS re:Invent 2025 - Keynote with Peter DeSantis and Dave Brown -
https://www.youtube.com/watch?v=JeUpUK0nhC0
AWS re:Invent 2025 - AWS Graviton: The best price performance for your AWS workloads -
https://www.youtube.com/watch?v=haSHl2BLhm8
AWS Graviton Processor -
https://aws.amazon.com/ec2/graviton/

##### Basic Qualifications

- Bachelor's degree in computer science, electrical engineering, or related field
- Experience in embedded development in C/C++, or experience writing low level drivers
- Knowledge and good understanding of HW, SW and the entire System view
- 2+ years of embedded firmware development experience

##### Preferred Qualifications

- Experience with modern multi-core ARM devices
- Experience with HW/SW interfaces on the board and chip level (e.g. I2C, SPI, DRAM, PCIe)
- Experience with driver development
- Experience with boot loader
- Experience reading electrical schematics and hands-on debugging of HW-SW interfaces in a lab using tools like oscilloscopes and logic analyzers
- Experience with RTOS development

### 3.71 Embedded Software Engineer, Graviton

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, Graviton |
| 팀/조직 | Annapurna Labs — Graviton |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 5+ years of software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-06 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10570339/embedded-software-engineer-graviton |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Working for Annapurna Labs is thrilling, fast-paced, and a constant learning experience. The AWS Graviton SW team is looking for a Senior Embedded Engineer to join us in building next-generation platforms. In this role, you will develop firmware and low-level software for our custom silicon, participate in board and chip bringups, and help bring Graviton devices into the AWS fleet at scale. If you're passionate about working at the intersection of hardware and software — from first silicon power-on to production deployment — this is the role for you.

Key job responsibilities
- Develop and maintain embedded firmware (C/C++) for Graviton platform components, including host MCU and related subsystems
- Participate in board and chip bringup activities — from early silicon validation through production readiness
- Develop and maintain boot loaders, drivers, and RTOS-based firmware for multi-core ARM devices
- Collaborate with hardware engineers to validate new board designs, reading schematics and using lab tools (oscilloscopes, logic analyzers) for hands-on debugging
- Develop firmware flows and commands used during fleet testing, monitoring, and operational events (e.g., Gamedays)
- Contribute to the full lifecycle of platform development — from prototype to high-volume production in the AWS fleet
- Work cross-functionally with silicon, platform, and fleet health teams to ensure reliability and performance at scale

A day in the life
You'll be debugging a new chip's first boot sequence in the lab, writing firmware for hardware monitoring, or collaborating with hardware engineers on next-generation platform designs. You'll work across Annapurna Labs teams - from silicon design to fleet operations - ensuring our Graviton platforms are robust and ready for the world's largest cloud.

About the team
The AWS Graviton SW team is looking for a Senior Embedded Engineer to join us in building next generation platforms. At the platforms team, you'll be working on large and complicated boards, bringing our Silicon devices into the AWS fleet. You'll have the opportunity to shape our next gen platforms and work on the technologies that power the world's largest Cloud provider.
 Are you ready to join the future?

To learn more about Annapurna Labs and get a feel of our products, you are welcome to watch the following videos:
﻿AWS re:Invent 2025 - Keynote with Peter DeSantis and Dave Brown -
https://www.youtube.com/watch?v=JeUpUK0nhC0
AWS re:Invent 2025 - AWS Graviton: The best price performance for your AWS workloads -
https://www.youtube.com/watch?v=haSHl2BLhm8
AWS Graviton Processor -
https://aws.amazon.com/ec2/graviton/

##### Basic Qualifications

- Bachelor's degree in computer science, electrical engineering, or related field
- 5+ years of software development experience
- Experience in embedded development in C/C++, or experience writing low level drivers
- 4+ years of embedded firmware development experience
- Knowledge and good understanding of HW, SW and the entire System view

##### Preferred Qualifications

- Experience with modern multi-core ARM devices
- Experience with HW/SW interfaces on the board and chip level (e.g. I2C, SPI, DRAM, PCIe)
- Experience with driver development
- Experience with boot loader
- Experience reading electrical schematics and hands-on debugging of HW-SW interfaces in a lab using tools like oscilloscopes and logic analyzers
- Experience with RTOS development

### 3.72 Embedded Software Engineer, SRD Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, SRD Annapurna Labs |
| 팀/조직 | Annapurna Labs — SRD Annapurna Labs |
| 근무지 | Haifa, Haifa, ISR |
| 경력 요건 | 5+ years of professional experience in C development, with a mindset for developing optimized code. |
| 고용형태 | full-time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10618711/embedded-software-engineer-srd-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS. Within AWS UC, Amazon Dedicated Cloud (ADC) roles engage with AWS customers who require specialized security solutions for their cloud services.

Annapurna Labs, as part of AWS, is looking for an Embedded Software Engineer to join the SW group and take a major part in redefining the future of AWS cloud.

We’re searching for engineers with a passion for networking to develop SRD (Scalable Reliable Datagram). SRD is a high-performance, low-latency transport protocol used within Amazon Web Services (AWS) infrastructure to optimize network performance. SRD powers several high-impact, cutting-edge products, including on-demand ML and HPC platforms leveraging EFA, next-generation storage services built on EBS, and the future of AWS network traffic.

Are you ready to join the future?

\* “The Tail at AWS Scale” paper (2024): <https://ieeexplore.ieee.org/document/10636119>
\* “A Cloud-Optimized Transport Protocol for Elastic and Scalable HPC“ paper (2020): [https://ieeexplore.ieee.org/document/9167399](https://ieeexplore.ieee.org/document/9167399 )

Key job responsibilities
As an Embedded Software Engineer on the SRD team, your primary responsibility will be to develop and optimize SRD technology across AWS’s network infrastructure. You will work on cutting-edge, high-performance platforms that power ML, HPC, and storage-intensive workloads.

Your role will involve designing, deploying, and maintaining the SRD codebase, ensuring its reliability and scalability to meet the demands of diverse applications. You will gain in-depth knowledge of the various platforms and services running SRD within AWS, diving deep to understand their unique challenges and complexities.

Collaboration will be key, as you will work across multiple teams at different layers of the software stack. You will also contribute to defining new hardware modules and enabling offloads to enhance performance.

##### Basic Qualifications

- Bachelor’s (or higher) Degree in Computer Science (CS), Electrical Engineering (EE) or related area.
- 5+ years of professional experience in C development, with a mindset for developing optimized code.

##### Preferred Qualifications

- Multi-core / multi-threaded coding experience
- Hands-on experience developing Firmware and/or user space drivers for embedded systems / Hands-on experience developing in a Linux environment
- Hands-on experience with low-level SW development and HW devices
- Experience with real-time performance profiling and optimization
- Experience with networking protocols

### 3.73 Embedded Software Engineer, Server Control Firmware

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Embedded Software Engineer, Server Control Firmware |
| 팀/조직 | Annapurna Labs — Server Control Firmware |
| 근무지 | Austin, Texas, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-03-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10379663/embedded-software-engineer-server-control-firmware |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

In Annapurna Labs we are at the forefront of hardware/software co-design not just in Amazon Web Services (AWS) but across the industry. Our Chassis Software team is looking for candidates interested in diving deep into the different hardware technologies that power our Machine Learning servers and develop the software and firmware to drive, support and sustain these technologies as they evolve though concept and manufacturing, and finally take their place in our rapidly expanding fleet of emerging Machine Learning products our customers demand.

Technologies useful to this role include operating systems, Linux architecture, embedded systems, and control systems. Our team uses, C, C++, Lua, Bash, Python and other similar languages to develop device drivers, enable control systems which utilize sensor data, and develop automation software. Familiarity with Baseboard Management Controller (BMC) software and architecture is helpful but not required. Although we use machine learning workloads to validate systems software, this team is focused on codeveloping reliable server software and hardware for customers to deploy their ML workloads at scale.

Key job responsibilities
- Provide Baseboard Management Controller (BMC) and Satellite Management Controller (SMC) software and firmware for Machine Learning Accelerator (MLA) servers.
- Continuously collaborate with other server and board software teams responsible for accelerator management firmware and other programmable logic devices.
- Work within the larger MLA Systems Software group to support development of mission-mode firmware, exercisers for manufacturing and vetting, and automation for qualification and deployment.
- Engage in new product development by participating in early concept design reviews, schematic approvals, offsite board bringup and laboratory-based testing.

A day in the life
The MLA Chassis Software team was builds on board firmware primarily for mission-mode control of sensors and other board-level hardware. This includes debug, testing, qualification, and manufacturing. We touch technologies from Linux kernel device drivers to the I2C infrastructure pervasive in the server and everything in between. We are not working on machine learning algorithms, but rather we work on the physical systems (hardware) which execute and accelerate those machine learning algorithms. Data paths, I2C, SPI, PCIe, and device control are our bread and butter.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our engineers enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in Computer Science, Engineering, Mathematics, or a related field

USA, TX, Austin - 143,700.00 - 194,400.00 USD annually

### 3.74 Firmware Engineer, Annapurna Labs, ML Acceleration - Performance Instrumentation & Developer Tools

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Firmware Engineer, Annapurna Labs, ML Acceleration - Performance Instrumentation & Developer Tools |
| 팀/조직 | Annapurna Labs — Annapurna Labs, ML Acceleration - Performance Instrumentation & Developer Tools |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-04-10 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10388670/firmware-engineer-annapurna-labs-ml-acceleration-performance-instrumentation-developer-tools |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Utility Computing (UC) provides product Annapurna Labs (our organization within AWS UC) designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

We are seeking a Senior Firmware Engineer to join our Power Architecture team, developing firmware algorithms for power and performance management on ML Acceleration Chips. In this role, you will design and implement intelligent control algorithms, optimization strategies, and real-time decision-making systems that maximize performance while managing power and thermal constraints.

You will develop sophisticated firmware that monitors system state, makes dynamic trade-offs between power and performance, and implements adaptive control policies. To enable this work, you will also build instrumentation and tracing capabilities that provide the telemetry needed to develop, tune, and validate your algorithms, with collected data optionally post-processed using cloud-based analytics.

Key job responsibilities
- Design and implement firmware algorithms for power management, thermal control, and performance optimization on ML acceleration hardware
- Develop real-time control policies and state machines that dynamically balance power, thermal, and performance constraints
- Create optimization algorithms for resource allocation, frequency/voltage scaling, and workload scheduling
- Implement efficient data structures and algorithms suitable for embedded, resource-constrained environments
- Design and implement on-device tracing and telemetry collection systems to support algorithm development and validation
- Build developer tools and data pipelines for metric collection, analysis, and visualization of algorithm behavior
- Implement low-overhead instrumentation that minimizes impact on workload performance
- Collaborate with hardware architects to understand hardware capabilities and identify optimal instrumentation points
- Develop automated testing and validation workflows; integrate with optional cloud-based analytics pipelines
- Own firmware code quality through rigorous testing, debugging, and validation on hardware

A day in the life
You will work closely with power architects and hardware teams to understand silicon capabilities, implement low-level control mechanisms, and create the algorithms and tooling that deliver optimal system behavior.

This position is ideal for firmware engineers who enjoy solving algorithmic challenges in resource-constrained environments, working close to hardware, and building systems that intelligently manage complex trade-offs in real-time.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language
- Strong firmware or embedded systems development experience
- Proficiency in C/C++ for systems programming with strong foundation in algorithms and data structures
- Experience implementing efficient algorithms in resource-constrained, real-time environments
- Experience with hardware interfaces, instrumentation, or performance monitoring
- Strong debugging skills with hardware-software systems
- Experience building developer tools or instrumentation frameworks

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Experience developing control algorithms, optimization algorithms, or state machines in firmware
- Experience with power management algorithms, thermal control policies, or dynamic performance optimization
- Background in tracing frameworks, telemetry systems, or performance analysis
- Understanding of algorithmic complexity and optimization techniques for embedded systems
- Familiarity with hardware performance counters, on-chip monitoring, or hardware debug interfaces
- Experience with data collection pipelines and scripting (Python, shell) for algorithm validation
- Understanding of ML training/inference workloads and their performance characteristics
- Takes strong ownership, works effectively in ambiguous situations, demonstrates a bias for action while consistently delivering impactful results

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.75 SDE - CPLD / FPGA

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | SDE - CPLD / FPGA |
| 팀/조직 | AWS (Software Development) |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-07-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10488714/sde-cpld-fpga |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The AWS Hardware Engineering team creates server designs for Amazon’s innovative cloud services. Our designs are industry-leading in frugality and operational excellence, and are critical to the success of the AWS business and millions of customers who use AWS today. Our engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.
The ideal candidate for this role will be a curious, innovative self-starter. You will be an experienced Firmware/Software Development Engineer specialized in programmable logic development with excellent hardware description language skills, knowledge in digital hardware and embedded firmware, and eager to expand your knowledge and skills. You will use broad knowledge of the system in your projects to find the best solutions to difficult problems. You will work with engineers across the company as well as external companies and lead development efforts to and beyond delivery. You will collaborate with internal and external development engineers (software, hardware, validation, software services). AWS Engineers are shaping the way people use computers and designing the future of cloud computing technology – come help us make history!

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Key job responsibilities
This is an individual contributor role within AWS software development team that owns programmable logic components required for operating and supporting servers in data centers and beyond. The candidate will be an experienced developer who owns end to end programmable logic development that includes design, work estimates, implementation, verification and validation of new features and capabilities. The developer also owns programmable logic component design deployment, operational monitoring, debug and support to improve fleet health. Additionally, the developer is responsible for growing and developing junior team members, and contributing to team growth to improve efficiency and quality.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Amazon Web Services (AWS) values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 3+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language
- Experience with general troubleshooting/debugging of hardware
- 3+ years of programming with at least one hardware description language (Verilog, VHDL) experience

##### Preferred Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience in embedded development in C/C++
- Bachelor's degree or above in electrical engineering, computer engineering, or equivalent
- 5+ years of programming with at least one hardware description language (Verilog, VHDL) experience

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.76 SW Development Engineer, AWS Elastic Network Adapter Firmware team, ENA

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | SW Development Engineer, AWS Elastic Network Adapter Firmware team, ENA |
| 팀/조직 | Annapurna Labs — AWS Elastic Network Adapter Firmware team, ENA |
| 근무지 | Haifa, Haifa, ISR |
| 경력 요건 | 5+ years of professional experience in SW development |
| 고용형태 | full-time |
| 게시일 | 2026-06-21 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10454437/sw-development-engineer-aws-elastic-network-adapter-firmware-team-ena |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Working for Annapurna Labs is thrilling, fast-paced, and a constant learning experience. As an ENA Drivers SW development engineer, you will be responsible for developing kernel-space and user-space network drivers, running on the customer’s virtual machines. You will develop features for Annapurna Labs next-generation hardware to enable high network bandwidth and packets-per-seconds (PPS) performance with consistently low latency. As an ENA Drivers SW development engineer, you will play a key role in shaping SW designs, keep-up with new features and enhancements provided by various operating systems, and help resolve complex customer issues. You will continuously evolve technically, while working to monitor AWS cloud health, maintain high-quality standards, develop highly-optimized code, and provide exceptional customer satisfaction.

Annapurna Labs, as part of Amazon Web Services (AWS), develops innovative hardware and software for AWS cloud customers. Annapurna Labs is like a big start-up in AWS. We develop cutting-edge technologies, work with amazingly talented engineers, and truly shape the future. Thanks to our teams’ breadth of professional engineers, we have been able to improve AWS cloud networking infrastructure, with products such as Elastic Network Adapter (ENA). Our products are at the heart of the cloud, playing a key role, and used by millions and millions of customers!

ENA drivers are available for all supported operating systems (e.g. Linux, Windows, DPDK, FreeBSD, MacOS, …) and run on the host virtual machine. The Linux, DPDK, and FreeBSD ENA drivers are open-source and available in the official Amazon drivers github and corresponding operating systems’ repositories. The ENA drivers are responsible to manage the interface between the Nitro controller and the virtual instance, manage resources and configurations, and implement various networking enhanced features. A SW engineer in ENA Drivers team will design, develop, and upstream new features for AWS Nitro servers, work with internal and external customers, and continuously invest efforts in maintaining high-quality operational bar.

##### Basic Qualifications

- B.Sc. degree in Computer Science or Electrical Engineering
- 5+ years of professional experience in SW development
- Strong hands-on experience in C development, with a mindset for developing optimized code

##### Preferred Qualifications

- Experience with coding/scripting in one or more languages (e.g., Python, C, C++, Java, Ruby, or PowerShell)
- 5+ years of embedded firmware development experience
- Experience with general troubleshooting/debugging of hardware, or experience writing low level drivers
- Experience with performance and log analysis
- Experience developing in a Linux environment and in utilizing virtual machines
- Experience in Linux and Networking protocols

### 3.77 Senior Engineer, SoC HAL

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Engineer, SoC HAL |
| 팀/조직 | Annapurna Labs — SoC HAL |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of programming with at least one software programming language experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-04 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10596233/senior-engineer-soc-hal |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs builds the custom silicon at the heart of AWS machine learning servers, and we are hiring a senior engineer to own the architecture of the Hardware Abstraction Layer (HAL) that brings these chips to life. If you love working where hardware meets software, writing the code that boots, configures, and debugs some of the largest custom silicon in the world, this is your team.

As a Software Development Engineer III on the SoC HAL team, you will set the software architecture for the driver stack across multiple hardware blocks and chip generations, partner directly with the hardware designers who build the silicon, and raise the engineering bar for a small, fast-moving team inside a large organization. No machine learning background is required (you will pick up ML concepts from colleagues if you want to). This role can be based in Cupertino, CA or Austin, TX.

Key job responsibilities

- Own the design and end-to-end implementation of the HAL/driver software architecture for new chips, including the abstractions, interfaces, and patterns the rest of the team builds against.
- Apply hardware/software co-design principles, partnering early with RTL designers and design verification engineers to shape the manageability and debuggability of the silicon before tape-out.
- Deliver and maintain HAL blocks across the stack (for example PCIe, DDR / HBM memory, DMA, system fabric, interrupt controllers, and boot / firmware), and support prior chips with feature additions and bug fixes.
- Set the standard for how the team tests and continuously deploys the software stack to internal customers, including pre-silicon and hardware-in-the-loop flows.
- Make durable, well-reasoned technical tradeoffs and drive cross-team decisions that span hardware, firmware, and higher-layer system software.
- Mentor and coach other engineers, lead design and code reviews, and act as a technical lead for architecture and engineering best practices.

A day in the life
A typical day moves between writing and reviewing C++ for the HAL, working through a hardware interface question with an RTL or design verification engineer, and shaping the architecture for a block still being designed. You might debug a failure spanning software and silicon, then define the abstractions a new chip will need. Your stakeholders are the hardware design, verification, firmware, and system-software teams; your customers are the internal software teams that rely on the HAL to boot, configure, and debug the chip. Problems range from talking to brand-new hardware to scaling the stack across chip generations.

About the team
Annapurna Labs designs and deploys some of the largest custom silicon in the world, including the Trainium and Inferentia machine learning accelerators. Our SoC HAL team builds the low-level software that boots, configures, and manages these chips, sitting between the hardware and the system software that runs the server. We are a small team that works closely with hardware, holds a high engineering bar, and gives engineers real ownership to shape the architecture they build. Split between Cupertino, CA and Austin, TX with no site preference, we value mentorship, clear written design, and software that outlasts any single chip.

##### Basic Qualifications

- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Experience with modern C++ programming including object-oriented design.

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- Knowledge of computer architecture, operating systems, and parallel computing
- Experience in hardware/software co-design
- Experience with hardware-in-the-loop testing
- Expertise in one or more of PCIe, HBM or DDR memory, UCIe, DMA engines, chip boot and reset sequences
- Experience defining software architecture across multiple components or teams
- Experience developing device drivers, HAL, or other low-level software that directly interacts with hardware

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, TX, Austin - 168,100.00 - 227,400.00 USD annually

### 3.78 Senior Software Engineer, Memory, SoC HAL

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Engineer, Memory, SoC HAL |
| 팀/조직 | Annapurna Labs — Memory, SoC HAL |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10611842/senior-software-engineer-memory-soc-hal |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs builds the custom silicon at the heart of AWS machine learning servers, and we are hiring a software engineer to bring up and own the software for the High Bandwidth Memory (HBM) subsystem on these chips. HBM is what keeps the compute engines fed: every training and inference job depends on it running at full bandwidth, without errors, for years in the data center. The driver / HAL (Hardware Abstraction Layer) / firmware that initializes, trains, monitors, and repairs that memory is central to the performance and reliability of the whole accelerator. If you love working where hardware meets software, writing the code that boots, configures, and debugs real silicon, this is your team.

As a Software Development Engineer on the SoC HAL team, you will write the C++ software that drives the HBM memory controller and PHY across multiple chip generations. You will turn JEDEC standards and memory IP specifications into code, and partner directly with the hardware designers, validation engineers, and system memory engineers who build, characterize, and tune the memory subsystem. You will own your blocks through their whole life: from a new hardware spec, through pre-silicon emulation and first silicon in the lab, to manufacturing and the fleet. We are looking for a software engineer who has already worked on DRAM-based memory (DDR, LPDDR, GDDR, or HBM) and wants to go deeper on HBM. You do not need to have designed memory hardware. No machine learning experience is required (you will pick up ML concepts from colleagues if you want to). This role can be based in Cupertino, CA or Austin, TX.

Key job responsibilities
- Design, implement, and own HAL/driver software for the HBM memory subsystem, including controller and PHY configuration and the power-on initialization and training sequence, from a new hardware spec to a tested, deployed stack.
- Turn JEDEC HBM standards, vendor datasheets, and register specifications into data-driven C++, with crisp abstractions that keep the hardware detail visible while supporting multiple memory vendors, stack configurations, and chip generations without forking the code.
- Bring up memory on pre-silicon platforms (simulation, emulation, FPGA) and then on first silicon in the lab. Debug boot and training failures using registers, logs, traces, and RTL waveforms, alongside a wider group of validation and system memory engineers.
- Enable monitoring and advanced memory test features within controller and PHY HALs for use in bring-up, characterization, manufacturing test, and in-fleet qualification, and expose the controller's RAS features (ECC reporting, scrubbing, repair) through the HAL.
- Review memory IP and register specifications early, and give software-driven feedback on programmability, debug visibility, and error reporting.
- Support chips already in production with features and bug fixes, and continuously refactor, test, and deploy your stack to internal customers.
- Use AI-assisted development tools to work faster, and validate their output to the standard that hardware-facing code demands.

A day in the life
A typical day moves between writing and reviewing C++ for the HBM HAL, working through a training or controller question with an RTL or design verification engineer, and debugging a bring-up failure on emulation or in the lab. You might chase a training failure or ECC event down into registers and logs and decide whether the fix belongs in the initialization sequence, the error-recovery path, or the hardware. Then you fold what you learned into abstractions that keep the important details visible and carry across chip generations. Along the way you work with memory design, validation, and system memory engineers.

About the team
Annapurna Labs designs and deploys some of the largest custom silicon in the world, including the Trainium and Inferentia machine learning accelerators. Our SoC HAL team builds the low-level software that boots, configures, and manages these chips, sitting between the hardware and the system software that runs the server. We are a small team that works closely with hardware, holds a high engineering bar, and gives engineers real ownership. The team spans Cupertino, CA and Austin, TX, and this role can be at either site. We value mentorship, clear written design, and software that outlasts any single chip.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience with modern C++ programming including object-oriented design
- Experience with low-level hardware/software interaction, such as device drivers, firmware, bare-metal or embedded software, or register-level programming of hardware blocks
- Experience developing software for DRAM-based memory (DDR, LPDDR, GDDR, or HBM), such as initialization and training, memory controller or PHY drivers, BIOS memory reference code, or memory test

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience writing HBM firmware or driver software, such as HBM initialization and training, or HBM controller / PHY drivers
- Working knowledge of the JEDEC memory standards (HBM3 / HBM3E / HBM4, DDR5, LPDDR5), including timing parameters, mode registers, and training / calibration concepts such as read/write leveling, eye centering, and periodic retraining
- Experience supporting hardware in production, such as manufacturing test, qualification, or fleet operations
- Knowledge of computer architecture and operating systems
- Experience with memory RAS or test features: ECC, scrubbing, error logging, row or lane repair, or memory stress testing for bandwidth, latency, and data integrity

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, TX, Austin - 143,700.00 - 194,400.00 USD annually

### 3.79 Software Development Engineer - BIOS/UEFI, AWS Hardware Engineering, Firmware Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer - BIOS/UEFI, AWS Hardware Engineering, Firmware Development |
| 팀/조직 | AWS — AWS Hardware Engineering, Firmware Development |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-14 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10420575/software-development-engineer-bios-uefi-aws-hardware-engineering-firmware-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The AWSHardware Engineering team creates server designs for Amazon’s innovative web services. Our designs are industry-leading in frugality and operational excellence, and are critical to the success of the AWS business and millions of customers who use AWS today. Our engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.

The ideal candidate for this role will be an innovative self-starter. You will be a software expert with deep knowledge in server firmware. You will gain a strong understanding of our server firmware stack, and analyze it in its current and future context. You will use comprehensive knowledge of the system in your projects to find the best solutions to multi-factor problems. You will work with engineers across the company as well as external companies and lead development efforts. You will collaborate with internal and external development engineers (architecture, hardware, validation, software services). AWS Engineers are shaping the way people use computers and designing the future of cloud computing technology – come help us make history!

What you will do

You will be a member of a team designing AWS-specific hardware and software. You will be a part of the development effort from conception through production. You will explore emerging technologies and their impact on AWS. You will work closely with the AWS engineering teams to tailor devices for the AWS environment.

Why it matters

Public cloud IT services represent the majority of growth in the overall IT services market and will continue to do so for several years to come. The scale of AWS, combined with an understanding of how our software and hardware is used, creates a unique opportunity for component customizations that will directly benefit our customers.

Why you will love it

You will work with engineers across the company to build software for the next-generation platform. You will have a direct impact on our bottom line and the ability to deliver improvements for our developers. You will be part of a growing, fast paced, and fun team. You will have ownership for the implementation of your work. You will see direct product improvements based on the results of your work.

Key job responsibilities
You will be working with the rest of the team to design and develop server features in BIOS/UEFI, BMC, or FPGA. You may not need to know every component, but you should know their interface and handshaking mechanisms. You will also be working on test development, automation, and operation metrics so that you can own the end-to-end product development cycle to serve our customers.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language
- 3+ years of embedded firmware development experience

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.80 Software Development Engineer, MLIL Firmware

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, MLIL Firmware |
| 팀/조직 | Annapurna Labs — MLIL Firmware |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 8+ years of programming with at least one software programming language experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-18 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10607880/software-development-engineer-mlil-firmware |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs builds the custom silicon that powers Amazon's machine learning accelerators. Our Machine Learning Israel (ML-IL) Firmware team in Tel Aviv develops the low-level firmware that brings these ML servers to life - from board management and boot flows to health monitoring and cloud integration.

We are looking for a strong embedded software engineer to join us. You will work on real firmware that ships on production ML servers - writing and testing code, debugging on real hardware, and owning components end to end. You will work closely with silicon, hardware, and cloud teams to bring new accelerator platforms from first power-on to production.

This is a hands-on role for an engineer who is curious about how hardware and software meet, enjoys solving problems at a low level, brings new ideas, and wants to make a real impact on systems used at massive scale.

Key job responsibilities
- Own subsystems end-to-end - lead the design, development, and delivery of embedded and systems software for Amazon's custom ML accelerators.
- Bring up new hardware from first power-on into production, debug complex issues across the software/hardware boundary, and work directly with silicon and hardware partner teams.
- Use LLMs extensively and inventively to accelerate engineering, and share techniques that make the team faster.
- Contribute to code reviews, design discussions, and the continuous improvement of our software and processes.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- 8+ years of programming with at least one software programming language experience
- Experience with full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations

##### Preferred Qualifications

- Experience with Linux and embedded systems
- Familiarity with BMC/BIOS, platform management, or low-level interfaces (I2C, SPI, PCIe)
- Demonstrated, hands-on use of LLMs to accelerate software development, debugging, or testing - an early adopter of AI-assisted development.
- A track record of inventing - tools, processes, or approaches that made a team more effective.

### 3.81 Software Engineer - Hardware Abstraction Layer, AWS Machine Learning Accelerators

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Engineer - Hardware Abstraction Layer, AWS Machine Learning Accelerators |
| 팀/조직 | Annapurna Labs — AWS Machine Learning Accelerators |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 2+ years writing functional or performance models of hardware (SoCs, ASICs, GPUs, CPUs, IP blocks) |
| 고용형태 | full-time |
| 게시일 | 2026-09-17 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10551438/software-engineer-hardware-abstraction-layer-aws-machine-learning-accelerators |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Custom silicon chips live at the heart of AWS machine learning servers (Trainium and Inferentia), and enable machine learning (ML) for AWS's customers. We’re looking for engineers to scale the system software team developing the hardware abstraction layer (HAL) that manages these cutting-edge ML system-on-chips (SoCs). The HAL forms the lowest level of the AWS infrastructure management software stack.

As a software engineer developing the SoC HAL, you will:

- Work with hardware designers to build HALs for newly developed SoC IPs
- Work with system software teams to solve SoC and system-level architectural issues, drive debug, architect the HAL itself, and innovate on cross-functional solutions
- Continuously test and deploy your software stack to multiple internal customers
- Refactor and maintain existing codebases throughout the device lifecycle
- Innovate on the tooling you provide to customers, making it easier for them to use our SoCs

AWS's Annapurna Labs organization designs and deploys some of the largest custom silicon in the world, with many subsystems that must all be managed, tested, and monitored. The SoC HAL is a critical piece of the AWS infrastructure management software stack that ensure the chip is functional, performant, and secure.

You will thrive in this role if you:
- Are strong in C++ and familiar with Python
- Enjoy working with hardware-based systems, and diving into chip and system architecture
- Know how to build effective abstractions over low-level SoC details
- Have strong opinions about software architecture, and are able to apply them effectively
- Are familiar with modular driver architectures (such as the Linux or Windows device-driver stacks)
- Enjoy learning new technologies, building software at scale, moving fast, and working closely with colleagues as part of a small, startup-like team within a large organization

Although we build and deploy ML chips, no ML background is needed for this role. You (and your software) won’t be doing ML. Our HAL lives at the lowest level of the backend AWS infrastructure responsible for managing our ML servers. You and your team will develop HALs for components used by machine learning, like PCIe and HBM, but won’t need to deeply understand ML yourselves.

This role can be based in either Cupertino, CA or Austin, TX. The team is split between the two sites, with no preference for one over the other.

This is a fast-paced role where you'll work with thought-leaders in multiple technology areas. You'll have high standards for yourself and everyone you work with, and you'll be constantly looking for ways to improve your software, as well as our products' overall performance, quality, and cost.

We're changing an industry. We're searching for individuals who are ready for this challenge, who want to reach beyond what is possible today. Come join us and build the future of machine learning!

A day in the life
A few videos help explain what the Annapurna Labs ML team is working on:
- https://youtu.be/4nfkonjjICo?si=nKhM1Wv4108mnIOa
- https://youtu.be/n38WDflRbjQ?si=SZEV5i\_5du1jKYP-

About the team
Annapurna Labs, designs custom silicon powering AWS’s cloud infrastructure. Custom SoCs live at the heart of Amazon ML servers — including Inferentia and Trainium Systems — delivering high-performance ML inference and training at cloud scale.

##### Basic Qualifications

- Experience programming languages such as C/C++, Python, Java or Perl
- 2+ years writing functional or performance models of hardware (SoCs, ASICs, GPUs, CPUs, IP blocks)
- Familiarity with SoC, CPU, GPU, and/or ASIC architecture and micro-architecture

##### Preferred Qualifications

- 2+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience working with DV teams or integrating models into verification flows
- Experience with SystemC or TLM-based modeling
- Experience correlating functional models against RTL simulation or emulation
- Experience developing or calibrating performance models
- Familiarity with Modern C++ (20 and beyond)
- Experience with PyTest, GoogleTest, or similar test frameworks
- Experience with multi-threaded simulation

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, TX, Austin - 143,700.00 - 194,400.00 USD annually

### 3.82 Software Security Engineer, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Security Engineer, Annapurna Labs |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Haifa, Haifa, ISR |
| 경력 요건 | 4+ years of low-level systems security research and vulnerability testing experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-08 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10531458/software-security-engineer-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs Security Team secures the firmware at the foundation of AWS custom silicon. We work on Graviton processors and the Nitro System — hardware that runs a substantial share of the world's cloud workloads — in close collaboration with the silicon architects and firmware developers who design it. Our engineers operate at the lowest levels of the stack: secure boot chains, hardware root of trust, attestation, cryptographic protocol design, and the boundaries between trust domains within the system.

Key job responsibilities
As a Security Engineer, you will threat model new silicon and firmware architectures, conduct low-level penetration testing against privileged and externally reachable interfaces, review designs and code across multiple firmware components, and build the fuzzing and analysis tooling that makes this work repeatable at silicon scale. You will also help raise the security bar across the wider organization through direct engagement with firmware and hardware teams. We are looking for engineers fluent in C and ARM assembly, with real depth in secure boot, applied cryptography, or embedded exploitation, and the technical credibility to hold a position in a room full of people who designed the system you are testing.

##### Basic Qualifications

- 4+ years of low-level systems security research and vulnerability testing experience
- Experience developing security tools (fuzzers, scanners, analysis frameworks)
- Security architecture design and threat modeling experience
- Proficiency in C and experience with Python
- Deep knowledge of security aspects of ARM/x86 processor architectures
- Strong understanding of hardware security (secure boot, cryptographic implementations, side-channel attacks)
- Knowledge of security protocols and cryptographic primitives
- Experience in AI usage for security research
- Technical English proficiency

##### Preferred Qualifications

- Background in firmware reverse engineering and vulnerability research
- Experience with fuzzing frameworks (AFL++, libFuzzer, Syzkaller)
- Knowledge of virtualization security or hypervisor technologies
- Familiarity with AWS services
- Technical leadership, mentoring, and cross-functional collaboration
- Security publications (research, CVEs)
- CTF, bug bounty, or competitive security research background

### 3.83 Sr Embedded SDE III, Hardware Engineering Services

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr Embedded SDE III, Hardware Engineering Services |
| 팀/조직 | AWS — Hardware Engineering Services |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-10 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10445132/sr-embedded-sde-iii-hardware-engineering-services |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

The AWS Hardware Engineering team creates server designs for Amazon’s innovative web services. Our designs are industry-leading in frugality and operational excellence, and are critical to the success of the AWS business and millions of customers who use AWS today. Our engineers solve challenging technology problems, and build architecturally sound, high-quality components to enable AWS to realize critical business strategies.

The AWS Firmware team drives system innovation in the servers used by all of Amazon Web Services, including EC2, S3, CloudFront, etc. Our engineers solve the hardest problems that fuse software, hardware, and the cloud. We take big bets on new concepts, enabling AWS services to continue to revolutionize the industry.

We are looking for an Embedded Software Development engineer to build and own the server related firmware. As an embedded software development engineer in this team, you will work with a team of world-class software developers who thrive on creating innovative, scalable solutions for real-world data center infrastructure problems. You will be part of development efforts to build, validate, and support firmware in diverse technology domains from embedded software to large-scale distributed software systems, using proprietary and open source technologies.

Why it matters
Public cloud IT services represent the majority of growth in the overall IT services market and will continue to do so for several years to come. The scale of AWS, combined with an understanding of how our software and hardware is used, creates a unique opportunity for component customizations that will directly benefit our customers.

Why you will love it
You will work with engineers across the company to build software for the next-generation platform. You will have a direct impact on our bottom line and the ability to deliver improvements for our developers. You will be part of a growing, fast paced, and fun team. You will have ownership for the implementation of your work. You will see direct product improvements based on the results of your work.

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Key job responsibilities
Server Baseboard Management Controller (BMC) software.
Embedded system development.
Scripting language development.
Data Center Operation Support.
Linux driver development.

A day in the life
As an experienced Senior Embedded Software Development engineer, you will build and own the server related firmware. As a Senior Engineer in this team, you will work with a team of world-class software developers who thrive on creating innovative, scalable solutions for real-world data center infrastructure problems. You will be part of development efforts to build, validate, and support firmware in diverse technology domains from embedded software to large-scale distributed software systems, using proprietary and open source technologies.

About the team
\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of programming with at least one software programming language experience
- Experience as a mentor, tech lead or leading an engineering team
- 5+ years of embedded firmware development experience
- Experience debugging, profiling, and implementing best software engineering practices in large-scale systems
- Knowledge of computer architecture, operating systems, and parallel computing

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.84 Sr Embedded Software Engineer, Annapurna ML Software

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr Embedded Software Engineer, Annapurna ML Software |
| 팀/조직 | Annapurna Labs — Annapurna ML Software |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-28 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10562496/sr-embedded-software-engineer-annapurna-ml-software |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago- even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

In Annapurna Labs we are at the forefront of hardware/software co-design not just in Amazon Web Services (AWS) but across the industry. Our Annapurna MLA Software team is looking for candidates interested in diving deep into the different hardware technologies that power our Machine Learning servers and develop the software and firmware to drive, support and sustain these technologies as they evolve though concept and manufacturing, and finally take their place in our rapidly expanding fleet of bleeding edge Machine Learning products our customers demand.

Key job responsibilities
- Define technical strategy and lead architecture for Annapurna Labs' machine learning platform, driving decisions that impact multiple product lines
- Collaborate with EC2 teams and manufacturing partners to ensure seamless system integration
- Own end-to-end qualification frameworks and processes, mentoring engineers on implementation best practices
- Drive end-to-end qualification processes for new software implementations
- Craft high-performance solutions using C/C++ running on Linux

A day in the life
You'll architect and develop the software and firmware that drives NeuronSwitches- the high-performance interconnect fabric for Trainium chips. Day-to-day, you'll work closely with EC2, Annapurna Labs teams and manufacturing teams to bring up new hardware, debug board-level issues and optimize data paths. You'll write device drivers, build ML infrastructure, implement switch fabric control logic and develop the tooling needed for testing, qualification, and production deployment.
This is hands-on systems work- from initial hardware bring-up through manufacturing scale-up.

About the team
The Annapurna ML Software team builds the software and firmware that powers NeuronSwitches- AWS' next-generation switching infrastructure forming the high-performance interconnect fabric for Trainium 3
chips. We focus on mission-mode control of sensors, board-level hardware, and the critical data paths that enable chip-to-chip communication at scale. Our work spans device drivers, switched fabric and everything in between- from debug and testing through qualification and manufacturing.

We work at the hardware-software boundary where silicon meets systems. While ML engineers optimize models and algorithms, we ensure the underlying infrastructure can move data at the
speeds those workloads demand. If you're excited about low-level systems programming, hardware bring-up, and building the foundation that makes next generation AI possible, this is the team
for you.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, TX, Austin - 168,100.00 - 227,400.00 USD annually

### 3.85 Sr Software Development Engineer - BIOS/UEFI, AWS Hardware Engineering, Firmware Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr Software Development Engineer - BIOS/UEFI, AWS Hardware Engineering, Firmware Development |
| 팀/조직 | AWS — AWS Hardware Engineering, Firmware Development |
| 근무지 | Seattle, Washington, USA; Portland, Oregon, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-01 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10524437/sr-software-development-engineer-bios-uefi-aws-hardware-engineering-firmware-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The AWS BIOS Engineering team creates and maintains custom firmware solutions for Amazon's innovative server platforms. Our BIOS/UEFI implementations are industry-leading in security, performance, and operational excellence, and are critical to the success of AWS's massive-scale infrastructure that millions of customers rely on daily. Our BIOS engineers solve complex firmware challenges and build robust, secure bootloader solutions that enable AWS to maintain its competitive edge in cloud computing.

The ideal candidate will be an innovative self-starter with deep expertise in UEFI/BIOS development. You will be a firmware specialist with comprehensive knowledge of x86 and ARM64 architecture, secure boot implementations, and low-level system programming. You will gain intimate understanding of AWS's custom server firmware stack and analyze it for both current needs and future scalability. You will leverage your system-level expertise to find optimal solutions to complex boot-time challenges. You will collaborate with internal teams (hardware, validation, security) and external partners (silicon vendors, ODMs) while leading critical firmware development efforts.

What you will do:
Design and implement custom UEFI/BIOS features for AWS server platforms
Debug complex firmware issues using tools like ITP, ScanTool, and JTAG
Optimize boot time performance and platform initialization sequences
Implement secure boot mechanisms and firmware security features
Develop and maintain Power-On Self Test (POST) code
Create firmware update mechanisms and recovery solutions
Work with hardware teams on board bring-up and platform validation

Why it matters:
AWS's custom server platforms require specialized firmware solutions that maximize performance, security, and reliability at scale. Your BIOS developments will directly impact millions of servers running in AWS data centers worldwide, requiring unique optimizations that benefit our cloud infrastructure and customers.

Why you will love it:
Work on server platforms and next-generation silicon
Direct impact on AWS infrastructure efficiency and security
Ownership of critical firmware components from design through deployment
Collaboration with industry leaders in cloud computing
Access to advanced hardware labs and debug equipment
Opportunity to influence future server architecture decisions
Work with a team of experienced firmware engineers
Join our diverse engineering organization where you'll help deliver the firmware foundation for AWS's global infrastructure. You'll experience an inclusive culture that welcomes innovative ideas and empowers you to own complex technical challenges through to completion.

Key job responsibilities
UEFI/BIOS Development:
- Develop and maintain UEFI/BIOS code for server platforms
- Implement ACPI tables and power management features
- Create and maintain Platform Reference Code (PRC)
- Debug complex firmware issues using ITP, and JTAG tools

ODM/OEM Collaboration:
- Work directly with ODM partners
- Coordinate BIOS development efforts
- Review and validate ODM-provided BIOS code
- Support manufacturing bring-up and validation

Platform Integration:
- Interface with CPU/GPU vendors for new platform bring-up
- Integrate and rebase Reference Code packages
- Support system validation and debugging

Leadership Responsibilities:
- Provide technical leadership in advanced features
- Mentor junior BIOS engineers
- Review technical specifications and design documents
- Lead architecture discussions and technical planning
- Establish coding standards and best practices

Project Management:
- Coordinate between international teams (US and Taiwan)
- Track project timelines and deliverables
- Interface with product management and customer teams

Ecosystem Management:
- Maintain relationships with silicon vendors
- Participate in industry forums and standards bodies
- Keep up with emerging technologies and industry trends

About the team
"\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences\*
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\*Work/Life Balance\*
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\*Inclusive Team Culture\*
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth\*
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional."

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- 4+ years of embedded firmware development experience

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, OR, Portland - 168,100.00 - 227,400.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.86 Sr Software Engineer - BIOS, AWS Hardware Engineering, Firmware Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr Software Engineer - BIOS, AWS Hardware Engineering, Firmware Development |
| 팀/조직 | AWS — AWS Hardware Engineering, Firmware Development |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 7+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-08-12 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10499415/sr-software-engineer-bios-aws-hardware-engineering-firmware-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The AWS BIOS Engineering team creates and maintains custom firmware solutions for Amazon's innovative server platforms. Our BIOS/UEFI implementations are industry-leading in security, performance, and operational excellence, and are critical to the success of AWS's massive-scale infrastructure that millions of customers rely on daily. Our BIOS engineers solve complex firmware challenges and build robust, secure bootloader solutions that enable AWS to maintain its competitive edge in data center infrastructure.

The ideal candidate will be a senior firmware engineer with 7+ years of hands-on embedded or BIOS/UEFI development experience. You will bring deep expertise in x86 platform architecture, secure boot implementations, and low-level system programming. You will have a track record of leading complex firmware projects end-to-end and collaborating with silicon vendors on platform bring-up and reference code integration. You will gain intimate understanding of AWS's custom server firmware stack and analyze it for both current needs and future scalability. You will leverage your system-level expertise to find optimal solutions to complex boot-time challenges. You will collaborate with internal teams (hardware, validation, security) and external partners (silicon vendors, ODMs) while leading critical firmware development efforts.

What you will do:

- Design and implement custom UEFI/BIOS features for AWS server platforms
- Debug complex firmware issues using tools like ITP, ScanTool, and JTAG
- Optimize boot time performance and platform initialization sequences
- Implement secure boot mechanisms and firmware security features
- Develop and maintain Power-On Self Test (POST) code
- Create firmware update mechanisms and recovery solutions
- Work with hardware teams on board bring-up and platform validation

Why it matters:

AWS's custom server platforms require specialized firmware solutions that maximize performance, security, and reliability at scale. Your BIOS developments will directly impact millions of servers running in AWS data centers worldwide, requiring unique optimizations that benefit our infrastructure and customers.

Why you will love it:

- Work on cutting-edge server platforms and next-generation silicon
- Direct impact on AWS infrastructure efficiency and security
- Ownership of critical firmware components from design through deployment
- Collaboration with industry leaders in data center infrastructure
- Access to advanced hardware labs and debug equipment
- Opportunity to influence future server architecture decisions
- Work with a team of experienced firmware engineers
- Join our diverse engineering organization where you'll help deliver the firmware foundation for AWS's global infrastructure. You'll experience an inclusive culture that welcomes innovative ideas and empowers you to own complex technical challenges through to completion.

Key job responsibilities
UEFI/BIOS Development:
- Develop and maintain UEFI/BIOS code for server platforms
- Implement ACPI tables and power management features
- Create and maintain Platform Reference Code (PRC)
- Debug complex firmware issues using ITP, and JTAG tools

ODM/OEM Collaboration:
- Work directly with ODM partners
- Coordinate BIOS development efforts
- Review and validate ODM-provided BIOS code
- Support manufacturing bring-up and validation

Platform Integration:
- Interface with CPU/GPU vendors (Intel, AMD and Nvidia) for new platform bring-up
- Integrate and rebase Reference Code packages
- Support system validation and debugging

Leadership Responsibilities:
- Provide technical leadership in advanced features
- Mentor junior BIOS engineers
- Review technical specifications and design documents
- Lead architecture discussions and technical planning
- Establish coding standards and best practices

Project Management:
- Coordinate between international teams (US and Taiwan)
- Track project timelines and deliverables
- Interface with product management and customer teams

Ecosystem Management:
- Maintain relationships with silicon vendors
- Participate in industry forums and standards bodies
- Keep up with emerging technologies and industry trends

About the team
"\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences\*
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\*Work/Life Balance\*
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\*Inclusive Team Culture\*
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth\*
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional."

##### Basic Qualifications

- 7+ years of non-internship professional software development experience
- 6+ years of programming with at least one software programming language experience
- 6+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- 6+ years of bare-metal firmware OR BIOS/UEFI development experience in C (not embedded Linux or kernel driver development)
- 6+ years of bare-metal firmware development experience in C on MCUs, SoCs, or server platforms

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- BIOS/UEFI/EDK2/Coreboot development experience on x86 or ARM server platforms
- Experience with ACPI, SMM, PCIe enumeration, secure boot, or platform RAS features
- Experience interfacing with silicon vendors (Intel, AMD, NVIDIA) on reference code integration

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.87 Sr Software Engineer - BIOS, AWS Hardware Engineering, Firmware Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr Software Engineer - BIOS, AWS Hardware Engineering, Firmware Development |
| 팀/조직 | AWS — AWS Hardware Engineering, Firmware Development |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10446938/sr-software-engineer-bios-aws-hardware-engineering-firmware-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The AWS BIOS Engineering team creates and maintains custom firmware solutions for Amazon's innovative server platforms. Our BIOS/UEFI implementations are industry-leading in security, performance, and operational excellence, and are critical to the success of AWS's massive-scale infrastructure that millions of customers rely on daily. Our BIOS engineers solve complex firmware challenges and build robust, secure bootloader solutions that enable AWS to maintain its competitive edge in cloud computing.

The ideal candidate will be an innovative self-starter with deep expertise in UEFI/BIOS development. You will be a firmware specialist with comprehensive knowledge of x86 and ARM64 architecture, secure boot implementations, and low-level system programming. You will gain intimate understanding of AWS's custom server firmware stack and analyze it for both current needs and future scalability. You will leverage your system-level expertise to find optimal solutions to complex boot-time challenges. You will collaborate with internal teams (hardware, validation, security) and external partners (silicon vendors, ODMs) while leading critical firmware development efforts.

What you will do:
- Design and implement custom UEFI/BIOS features for AWS server platforms
- Debug complex firmware issues using tools like ITP, ScanTool, and JTAG
- Optimize boot time performance and platform initialization sequences
- Implement secure boot mechanisms and firmware security features
- Develop and maintain Power-On Self Test (POST) code
- Create firmware update mechanisms and recovery solutions
- Work with hardware teams on board bring-up and platform validation

Why it matters:
AWS's custom server platforms require specialized firmware solutions that maximize performance, security, and reliability at scale. Your BIOS developments will directly impact millions of servers running in AWS data centers worldwide, requiring unique optimizations that benefit our cloud infrastructure and customers.

Why you will love it:
- Work on cutting-edge server platforms and next-generation silicon
- Direct impact on AWS infrastructure efficiency and security
- Ownership of critical firmware components from design through deployment
- Collaboration with industry leaders in cloud computing
- Access to advanced hardware labs and debug equipment
- Opportunity to influence future server architecture decisions
- Work with a team of experienced firmware engineers
- Join our diverse engineering organization where you'll help deliver the firmware foundation for AWS's global infrastructure. You'll experience an inclusive culture that welcomes innovative ideas and empowers you to own complex technical challenges through to completion.

Key job responsibilities
UEFI/BIOS Development:
- Develop and maintain UEFI/BIOS code for server platforms
- Implement ACPI tables and power management features
- Create and maintain Platform Reference Code (PRC)
- Debug complex firmware issues using ITP, and JTAG tools

ODM/OEM Collaboration:
- Work directly with ODM partners
- Coordinate BIOS development efforts
- Review and validate ODM-provided BIOS code
- Support manufacturing bring-up and validation

Platform Integration:
- Interface with CPU/GPU vendors (Intel, AMD and Nvidia) for new platform bring-up
- Integrate and rebase Reference Code packages
- Support system validation and debugging

Leadership Responsibilities:
- Provide technical leadership in advanced features
- Mentor junior BIOS engineers
- Review technical specifications and design documents
- Lead architecture discussions and technical planning
- Establish coding standards and best practices

Project Management:
- Coordinate between international teams (US and Taiwan)
- Track project timelines and deliverables
- Interface with product management and customer teams

Ecosystem Management:
- Maintain relationships with silicon vendors
- Participate in industry forums and standards bodies
- Keep up with emerging technologies and industry trends

About the team
"\*Why AWS\*
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences\*
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\*Work/Life Balance\*
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\*Inclusive Team Culture\*
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth\*
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional."

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.88 Sr. Embedded Firmware Engineer, Annapurna Labs ML Acceleration Systems Software

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Embedded Firmware Engineer, Annapurna Labs ML Acceleration Systems Software |
| 팀/조직 | Annapurna Labs — Annapurna Labs ML Acceleration Systems Software |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-19 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10423922/sr-embedded-firmware-engineer-annapurna-labs-ml-acceleration-systems-software |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

The Machine Learning Systems Firmware Team is looking for candidates interested in writing data-driven software for our Machine Learning servers.
We build production software to initialize and monitor the most advanced machine learning acceleration servers in the world.

We build systems software that initializes custom accelerator chips and monitors peripherals with device drivers for I2C, SPI, PCie and technologies alike.

Our team does not work on machine learning algorithms, but rather on the physical systems (hardware) which execute and accelerate those machine learning algorithms. Data paths, PCIe, SPI, I2C, accelerator inner-workings are our bread and butter. Come join our team!

Key job responsibilities
- Member of a team responsible for the software associated with server components and integration in to EC2.
- Develop firmware to initialize, monitor, and manage custom machine learning accelerators at AWS scale.
- Working with the MLA Hardware, Test and Manufacturing teams to create a coordinated software package to enable both qualification as well as rapid deployment of software.
- Developing software (C, C++, Python, Lua) which can be maintained, improved upon, documented, tested, and reused.

A day in the life
The MLA Systems Software team was formed to focus on server software primarily for initialization, monitoring, debug, testing, qualification, and manufacturing. At a high-level our goal is to find ways to build scalable firmware for ML acceleration servers.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Bachelor's degree in computer science or equivalent

##### Preferred Qualifications

- Knowledge of computer architecture, operating systems, and parallel computing
- Knowledge of system performance, memory management, and parallel computing principles

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, TX, Austin - 168,100.00 - 227,400.00 USD annually

### 3.89 Sr. Embedded Software Development Engineer (C/C++), EC2 Nitro Instance Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Embedded Software Development Engineer (C/C++), EC2 Nitro Instance Networking |
| 팀/조직 | AWS — EC2 Nitro Instance Networking |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-26 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10430369/sr-embedded-software-development-engineer-c-c-ec2-nitro-instance-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Lead the low-level development of networking systems that form the foundation of cloud computing, enabling millions of applications to connect and perform reliably across the world's largest cloud platform. Join the Amazon Elastic Compute Cloud (EC2) Instance Networking team where your technical leadership shapes how enterprises and AWS services experience network performance, security, and reliability at unprecedented scale.

As a Senior Embedded Software Development Engineer (C/C++), you will guide complex engineering initiatives across diverse technical domains that define modern cloud networking infrastructure. You'll architect high-performance packet processing systems handling millions of operations per second, design advanced analytics platforms that transform network telemetry data into engineering insights, lead testing infrastructure development that validates changes across global infrastructure, and implement sophisticated protection mechanisms that secure customer workloads. This role combines technical depth in systems programming with the scale challenges of distributed computing, offering opportunities to drive architectural decisions that operate at the intersection of performance optimization, security innovation, and operational excellence.

Working in partnership with Principal Engineers, hardware teams, and AWS leadership, you will influence technical roadmaps while mentoring other engineers and maintaining operational discipline required for systems that operate continuously at global scale.

Key job responsibilities
Provide technical leadership for engineering initiatives developing core networking infrastructure that enables secure, reliable, and high-performing connectivity across the EC2 platform. Drive architectural decisions for systems spanning hardware-optimized software development through distributed analytics platforms that process network behavior at significant scale.

Lead development efforts across multiple technical domains including high-performance packet processing systems, comprehensive network telemetry and analytics platforms, automated testing and validation infrastructure, and advanced security mechanisms. Champion architectural improvements when supported by performance data and operational evidence, including fundamental changes to packet processing pipelines and security enforcement mechanisms.
Mentor junior engineers and guide technical decision-making across complex networking challenges. Collaborate with hardware engineering teams to optimize software performance across evolving networking hardware platforms while ensuring compatibility and feature consistency.

Establish engineering best practices that balance rapid innovation with operational excellence, including comprehensive automated testing frameworks, performance benchmarking across diverse scenarios, and monitoring systems. Navigate complex technical challenges in distributed systems, low-level programming, and hardware-software integration while maintaining reliability standards required for mission-critical infrastructure.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- Knowledge of system performance, memory management, and parallel computing principles

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Knowledge of ARM CPUs

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.90 Sr. SDE - CPLD / FPGA

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. SDE - CPLD / FPGA |
| 팀/조직 | AWS (Software Development) |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 8+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-26 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10430601/sr-sde-cpld-fpga |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=firmware&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The AWS Hardware Engineering team develops server designs for Amazon's cloud services. Our designs prioritize frugality and operational excellence, supporting the AWS business and millions of customers who rely on AWS daily. Our engineers address complex technology challenges and build reliable, high-quality components that enable AWS to execute important business strategies.

The successful candidate for this role will be a motivated, proactive self-starter with strong curiosity. You will be a Field Programmable Gate Array (FPGA) programmable logic expert with experience in digital hardware and embedded firmware, and committed to expanding your knowledge and skills. You will apply thorough understanding of server systems in your projects to identify optimal solutions for multi-factor problems. You will work with engineers across the company and external partners, leading development efforts through delivery and beyond. You will collaborate with internal and external development engineers across architecture, hardware, validation, and software services. AWS Engineers influence how people use computers and contribute to the future of cloud computing technology – join us in building what's next.

You'll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other essential roles. You'll collaborate with people across AWS to help us deliver high standards for safety and security while providing scalable capacity at competitive costs for our customers. You'll experience an inclusive culture that welcomes bold ideas and empowers you to own them through completion.

Key job responsibilities
This individual contributor position is part of an AWS software development team responsible for FPGA programmable logic components that operate and support servers in data centers and other environments. The role requires a senior developer to own comprehensive FPGA development, including architecture, design, work estimates, implementation, verification, and validation of new features and capabilities. The senior developer will often define and lead the technical work of other team members to meet program milestones. The senior developer will also contribute to companion firmware that interfaces with programmable logic design and system-level operations that utilize FPGA functions.

The senior developer is involved with firmware deployment, operational monitoring, debugging, and support to enhance fleet health. The role includes mentoring and developing junior team members, contributing to the team's technical direction, and supporting team growth to improve efficiency and quality. The senior developer will engage in technical collaboration across teams, helping to develop solutions for complex system challenges.

About the team
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 8+ years of non-internship professional software development experience
- 8+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience with general troubleshooting/debugging of hardware
- Experience as a mentor, tech lead or leading an engineering team
- Experience contributing to the architecture and design (architecture, design patterns, reliability and scaling) of new and current systems
- Bachelor's degree in electrical engineering or equivalent
- 8+ years of programming with at least one hardware description language (VHDL, Verilog, SystemVerilog) experience

##### Preferred Qualifications

- 8+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience leading and influencing your team or organization
- Experience with work breakdown and estimating design task effort

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.91 Tech Lead Embedded Eng, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Tech Lead Embedded Eng, Annapurna Labs |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 5+ years of professional experience in embedded software development. |
| 고용형태 | full-time |
| 게시일 | 2026-09-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10528187/tech-lead-embedded-eng-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We are looking for experienced Embedded Software Engineers to join our growing Israel-based teams in Tel Aviv and Haifa.

Key job responsibilities
- Design, develop, and optimize embedded software (firmware, device drivers, bare-metal and RTOS applications) for Annapurna Labs' next-generation custom hardware.

- Work at the hardware-software boundary — bring up new silicon, develop low-level drivers, and enable high-performance data paths that serve millions of AWS customers.

- Collaborate with hardware engineers, architects, and cross-functional teams to define system-level requirements and translate them into robust, production-quality code.

- Drive technical decisions on architecture, performance tuning, and system design for latency-sensitive, high-throughput embedded platforms.

- Continuously raise the bar on code quality, testing, and operational excellence in a fast-paced, innovation-driven environment.

A day in the life
Why Annapurna Labs?

- \*\*Impact at Scale\*\* — Your code will run on the infrastructure behind AWS, serving millions of customers worldwide.

- \*\*Cutting-Edge Technology\*\* — Work on custom silicon (Graviton, Nitro, Inferentia, Trainium) at the intersection of hardware and software.

- \*\*Growth & Innovation\*\* — Benefit from AWS's resources, mentorship programs, and opportunities to publish and present your work.

- \*\*Dynamic Culture\*\* — A fast-paced, open, and collaborative engineering environment rooted in Amazon's Leadership Principles.

##### Basic Qualifications

- B.Sc. in Computer Science, Computer Engineering, Electrical Engineering, or a related technical field.
- 5+ years of professional experience in embedded software development.
- Strong proficiency in \*\*C\*\* (and/or C++) with deep understanding of low-level systems programming.
- Hands-on experience developing firmware, device drivers, or bare-metal / RTOS applications for embedded systems, including direct hardware interaction.
- Solid understanding of computer architecture fundamentals (memory hierarchy, caches, interrupts, DMA, bus protocols).

##### Preferred Qualifications

- Experience with HW/SW interfaces at both the board and chip level.
- Knowledge of SoC development lifecycle — silicon bring-up, validation, and productization.
- Experience with Linux kernel development (kernel modules, device drivers, subsystems).
- Familiarity with networking protocols and data-path development (Ethernet, TCP/IP, RDMA, DPDK).
- Exposure to hardware/software co-design, performance profiling, and optimization.
- Experience with cloud infrastructure or large-scale distributed systems.
- Track record of technical leadership, cross-team collaboration, and mentoring

### 3.92 Senior Software Engineer, AWS Elastic Block Store (EBS) Performance

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Engineer, AWS Elastic Block Store (EBS) Performance |
| 팀/조직 | AWS — AWS Elastic Block Store (EBS) Performance |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-19 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10454191/senior-software-engineer-aws-elastic-block-store-ebs-performance |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=ebs+storage+hardware&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Elastic Block Store (EBS) delivers high-performance block storage for EC2 instances. As a foundational AWS service, we tackle performance problems crossing hardware and software boundaries, including networks and storage devices. We optimize latency, throughput, and efficiency at massive scale—and we want your help.

Key job responsibilities
You will work with a high performance C++ software stack to reduce latency measured at microsecond scale. You will design and solve for performance, availability and scalability problems. You will have opportunities to develop software on the latest platforms and drive the roadmap for the next generation. You will have an immediate impact on millions of customers, improving their experience as their applications run in the AWS Cloud.

A day in the life
You will collaborate with and learn from the industry's best minds to solve interesting and challenging problems at an enormous scale on a daily basis. This collaboration extends beyond just the team in EBS. You will have the opportunity to work with many other teams in AWS to build a secure, performant, and reliable system.

About the team
The AWS Elastic Block Store (EBS) Performance team is comprised of a diverse set of deep systems level software experts. We ensure EBS customers get consistent and low latency IO. We own everything from the long term roadmap, design, implementation, and testing to the day to day monitoring and observability of the system. Being at the heart of much of what AWS does presents numerous opportunities for growth and collaboration.

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.93 Software Development Engineer — Storage

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer — Storage |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Austin, Texas, USA; San Diego, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-21 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10554947/software-development-engineer-storage |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We're seeking a Sr.Software Development Engineer with deep storage expertise to architect, build, and operate the high-performance storage infrastructure that accelerates silicon development at Annapurna Labs. In this role, you'll own the storage platforms—spanning Amazon FSx for NetApp ONTAP, FSx for Lustre, and S3—that enable chip design teams to iterate faster, run regressions more efficiently, and bring transformative custom silicon to market.

Key job responsibilities
You will design, deploy, and operate high-performance storage platforms—Amazon FSx for NetApp ONTAP (Gen1/Gen2) and FSx for Lustre—optimized for EDA and HPC workloads. This includes managing NFS exports, ONTAP SVMs, intelligent tiering (FabricPool), snapshot policies, SnapMirror replication, and quota enforcement across multi-tenant environments. You'll deploy all storage infrastructure using AWS CDK, architect cross-VPC and multi-account solutions via Transit Gateway and Route 53 private hosted zones, enable EFA for high-throughput Lustre access, and manage data synchronization using DataSync and S3 integrations. You'll build a Storage as a Service platform with self-service provisioning, defined SLOs, cost attribution, and automated lifecycle management that enables teams to consume storage without deep specialization.
You will build monitoring and observability for storage health, utilization, and cost trends, and establish incident response processes for storage-related failures. You'll continuously evaluate and adopt new AWS storage features—Gen2 scale-out, NVMe-over-TCP, enhanced backup performance—to keep the platform at the leading edge. You'll profile I/O patterns across EDA workloads, tune file system configurations for optimal performance, and partner with silicon design and verification teams to proactively scale capacity and mentor others on storage best practices.

A day in the life
You might start your day reviewing storage utilization dashboards and tiering efficiency reports, identifying file systems approaching capacity thresholds or workloads that would benefit from tier migration. Mid-morning, you could be collaborating with a verification team to provision a new FSx for Lustre file system optimized for their regression suite—sizing it based on their I/O profiles, enabling EFA access, and deploying it through your CDK pipeline.
In the afternoon, you might be building the next iteration of your Storage as a Service platform—adding automated quota enforcement for a new team onboarding, implementing a snapshot policy that aligns with their project milestones, or extending cross-VPC access to a new account. You'll review pull requests for CDK constructs, investigate a DataSync job that stalled, and discuss FSx ONTAP Gen2 migration plans with your team.
Throughout the day, you'll balance immediate customer needs—expanding a volume for a team blocked on disk space, troubleshooting NFS mount latency—with longer-term platform investments like evaluating intelligent tiering policies or prototyping NVMe-over-TCP access patterns. You'll engage with AWS service teams on feature requests and roadmap alignment, ensuring Annapurna Labs gets the most from the storage platform.

About the team
At Annapurna Labs, your storage infrastructure work directly enables breakthrough innovations in custom silicon that power AWS and transform industries. The EDA Cloud Infrastructure team builds and operates the compute, storage, and networking platforms that hundreds of chip designers and verification engineers depend on daily. We offer the resources and scale of AWS with the innovation culture and technical depth of a focused silicon team.
If you're passionate about storage systems, thrive on building platforms that make complex infrastructure simple for others, and want to see your work accelerate the next generation of AWS silicon—we want to hear from you.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- 5+ years of relevant hands-on systems engineering and administrative work in networking, storage systems, operating systems experience
- Knowledge of Network protocols/storage protocols: iSCSI, NFS, CIFS, SMB/Understanding of Software Defined Storage (SDS) and Content Delivery Networks
- Bachelor's degree or above in Computer Science, Computer Engineering, Systems Engineering, Electrical Engineering, or other related discipline
- 3+ years of hands-on experience with NAS/NFS storage systems (NetApp ONTAP, or equivalent enterprise storage platforms)
- 3+ years of experience with AWS cloud services, including storage services (FSx, S3, EBS, EFS)

##### Preferred Qualifications

- Experience with Amazon FSx for NetApp ONTAP (Gen1/Gen2 architectures, SVM management, FabricPool tiering, SnapMirror, snapshot policies)
- Experience with Amazon FSx for Lustre, including EFA-enabled configurations for HPC workloads
- Experience building self-service storage platforms with quota management, automated provisioning, and cost attribution
- Experience with AWS CDK (TypeScript or Python), including building custom L2/L3 constructs
- Experience with cross-VPC and multi-account storage architectures (Transit Gateway, VPC peering, Route 53 private hosted zones)
- Experience with storage observability: CloudWatch metrics, custom dashboards, capacity planning

USA, TX, Austin - 168,100.00 - 227,400.00 USD annually

### 3.94 Sr. Software Dev Engineer, EBS

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Dev Engineer, EBS |
| 팀/조직 | AWS — EBS |
| 근무지 | Boston, Massachusetts, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-08-10 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10497690/sr-software-dev-engineer-ebs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=design+verification&result_limit=100&offset=300 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you enjoy solving real world customer issues and complex technical problems at a large scale using a wide range of technologies? Are you interested in building storage systems that provide fault tolerant, high performance, low cost durable storage "in the cloud"? In this role you will be joining a team within the Elastic Block Storage organization to build a new tier 1 AWS service that will provide AWS customers the next level of block storage experience. If the idea of building large scale systems that enable Exabyte scale excites you then this is the right opportunity for you.

As an engineer, you will get the opportunity to architect large-scale distributed systems, improve availability and performance, and innovate to increase hardware resource utilization to improve costs for our customers. You will have an opportunity to develop distributed systems that will manage millions of hardware resources and ensure health of the overall storage system. There will be multiple opportunities to work at different levels in the storage and networking stack while pushing on the latest innovations to set industry standards. The ideal candidate would possess analytical, design, problem solving skills and experience in building & operating large scale systems. You will work closely with a tight, agile team that ships often, iterates quickly and takes pride in the product they deliver.

Work/Life Balance
Our team works together to provide work/life balance for all team members. We recognize that the circumstances of our team members vary, and we balance work across the team so that we’re all able to maintain high standards on behalf of our customers, while at the same time allowing for rich and happy personal lives.

On-call responsibilities
In AWS, if you build it, you own it. AWS services owned by the block and storage organization are highly available 24X7 worldwide requiring dedicated support from our engineering teams. We pride ourselves on a high level of ownership in the work we do. This means we hold a high bar for test automation, verification processes, design and code reviews to ensure that our systems meet the exacting standards our customers demand. We maintain a regular on-call rotation across our teams with engineers and managers all taking part to resolve the inevitable issues that arise. We work hard to minimize getting paged in the middle of the night as we recognize that a well-rested employee is a productive employee.

Mentorship & Career Growth
Upon joining the block and object storage organization, every employee is paired with a peer buddy who will help you to quickly come up to speed in understanding the technology we’re building, the tools we use and the business problems we’re trying to solve. We hire exceptional people and we recognize the importance of coaching others. We have a formal mentor search application that lets you find a mentor that works best for you based on location, job family, and job level. On our internal “Broadcast” video streaming website, you’ll find countless presentations by some of the brightest minds in computing discussing solutions to many of the exciting problems we’re solving in AWS today with new live-streaming videos added every week.

Inclusive Team Culture
We have a diverse team and drive towards an inclusive culture and work environment. Our team is intentional about attracting, developing, and retaining amazing talent from diverse backgrounds. Our team members are active in Amazon’s 10+ affinity groups, sometimes known as employee resource groups, which bring employees together across businesses and locations around the world. These range from groups such as the Black Employee Network (BEN), Amazon Women in Engineering (AWE) and Glamazon (our LGBTQ+ community).

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, MA, Boston - 168,100.00 - 227,400.00 USD annually

### 3.95 Cloud Hardware Development Engineer , Network Product Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Cloud Hardware Development Engineer , Network Product Development |
| 팀/조직 | AWS — Network Product Development |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 1+ years of SQL experience |
| 고용형태 | full-time |
| 게시일 | 2026-08-31 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10522481/cloud-hardware-development-engineer-network-product-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=hardware+engineer&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you like to use network and Unix systems engineering to deliver simple, sustainable, and repeatable solutions? Would you like to play a key role in driving the stability and sustainability of next-generation IP networks?

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

The Core Networking team is looking for a Cloud Hardware Development Engineer to join our Network Product Development (NPD) team. As a Cloud Hardware Development Engineer with a focus on system integration, you will be responsible for building, deploying and scaling the Amazon networks that support AWS, customers, and other business units, across multiple global data centers. AWS Core Networking is focused on building Data Centers and the network that allows Data Centers to function efficiently. We own the solutions that allow racks to be aggregated and Data Centers to be interconnected. Core Networking’s goal is to balance efficiency, performance and reliability to allow customers access to their applications and data.

You will design, implement and support scalable testing infrastructure solutions to support and facilitate optics interconnect development and product deployment. You will be exposed to leading edge industrial technologies. You should have excellent business and communication skills to be able to work with business owners and tech leaders to gather infrastructure requirements, design software infrastructure, build up pipelines and test plan to meet business needs. You stay abreast of emerging technologies, investigating and implementing where appropriate.

Key job responsibilities
Cloud Hardware Development Engineer with a focus on system integration build mechanisms and process that help to improve network and/or systems operations, deployments, scaling, technology refresh, sustaining engineering. They help to define best practices, perform optimization, drive internal/external customer interactions, and produce appropriate technical documentation.

\* Develop automated tools and standardized processes for high-volume optical transceiver system level testing
\* Lead collaborative efforts with internal stakeholders and supplier partners to establish robust testing frameworks and quality assurance procedures for optical modules
\* Work with network operations team in identifying operation issues and improving quality and RMA process
\* Engage stakeholders to identify areas of improvements during rack deployment or bring-up
\* Work with network operations team to improve link error handling efficiency

A day in the life
On an everyday basis as part of our team, you have the unique opportunity to understand the growing AWS network and our internal customers’ requirement on interconnect solutions. You'll work backwards to devise hardware solutions by influencing the broad industry and/or to develop software tools with sister teams to maintain a highly available network that delights AWS customers. You design and implement processes and mechanisms that both help the team to deliver business impact to the organization in a systemic way, while also helping to raise the bar on our operational excellence.
Operating at the scale we do, there is no blueprint for how to do what we do, which encourages our engineers to identify and develop simple solutions to complex problems. We encourage durable solutions that look around corners while taking into consideration our customer needs from a cost, performance, and reliability perspective. We work closely with our internal partners that design, build and operate the network to ensure that our solutions meet their needs and exceed their expectations.

About the team
Within AWS Networking the NPD (Network Product Development) organization is responsible for, designing the hardware, building the software, and owning the interconnects for the routers that power the global AWS network. Beyond product delivery we actively manage the fleet or routers in a network that grows by 70% annually. This means tracking key business and operational metrics to ensure that we operate smoothly and minimize or eliminate customer impact due to device related issues for a transparent AWS customer experience.

##### Basic Qualifications

- 1+ years of SQL experience
- Bachelor’s Degree in or foreign equivalent in Physics, Electrical/Electronic Engineering, Mechanical Engineering, Optical Engineering or a related field or equivalent work experience
- Basic understanding of optical transceivers and data center networks
- 2+ years of experience in scripting and test automation using python, java, bash , perl, etc
- 2+ years of experience in cleaning, validating, and developing metrics for monitoring and alarming on fleet data

##### Preferred Qualifications

- Master/PhD or foreign equivalent in Physics, Electrical/Electronic Engineering, Mechanical Engineering, Optical Engineering or a related field
- 2+ years of experience in hardware and systems design, development, and troubleshooting
- 1+ year of experience in the application of network design, including knowledge of major protocols, topology design, network hardware, device configuration and traffic engineering
- 1+ year of experience in database and AWS services
- 1+ year of experience working with ODMs and component suppliers in delivering optical solutions

USA, CA, Cupertino - 157,300.00 - 212,800.00 USD annually

### 3.96 Cloud Hardware Development Engineer, AWS Networking Interconnects Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Cloud Hardware Development Engineer, AWS Networking Interconnects Team |
| 팀/조직 | AWS — AWS Networking Interconnects Team |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of verification, preferably in communication systems experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10612057/cloud-hardware-development-engineer-aws-networking-interconnects-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=asic&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you like to use network and Unix systems engineering to deliver simple, sustainable, and repeatable solutions? Would you like to play a key role in driving the stability and sustainability of next-generation IP networks?

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

The IntraRack team is looking for a Cloud Hardware Development Engineer to join our Network Product Development (NPD) team. As a CHDE, you will be responsible for building, deploying and scaling the Amazon networks that support AWS, customers, and other business units, across multiple global data centers.

Key job responsibilities
Cloud Hardware Network Development Engineers perform high quality network and/or systems operations, deployments, scaling, technology refresh, sustaining engineering, best practices application, optimization, internal/external customer interactions, and produce appropriate technical documentation.

\* Drive product development activities and plans with customers, peers and suppliers

\* Troubleshoot problems related to optical and electrical high-speed links, ASIC and DSP inter-operability.

\* Collaborate with vendors/manufacturers to evaluate and test new hardware and software features. Create implementations plans for incorporating them into the network workflows.

\* Automate optical and electrical test plans and qualify optical and electrical modules.

\* Collaborate with vendors/manufactures in defining and developing test plans for Optical/electrical Modules.

\* Work with network operations team in identifying operation issues and improving quality and RMA process.

A day in the life
On an everyday basis as part of our team, you have the unique opportunity to understand the growing AWS network and our internal customers’ requirement on interconnect solutions. You'll work backwards to devise hardware solutions by influencing the broad industry and/or to develop software tools with sister teams to maintain a highly available network that delights AWS customers. You design and implement processes and mechanisms that both help the team to deliver business impact to the organization in a systemic way, while also helping to raise the bar on our operational excellence.
Operating at the scale we do, there is no blueprint for how to do what we do, which encourages our engineers to identify and develop simple solutions to complex problems. We encourage durable solutions that look around corners while taking into consideration our customer needs from a cost, performance, and reliability perspective. We work closely with our internal partners that design, build and operate the network to ensure that our solutions meet their needs and exceed their expectations.

About the team
Within AWS Networking the NPD (Network Product Development) organization is responsible for, designing the hardware, building the software, and owning the interconnects for the routers that power the global AWS network. Beyond product delivery we actively manage the fleet or routers in a network that grows by 70% annually. This means tracking key business and operational metrics to ensure that we operate smoothly and minimize or eliminate customer impact due to device related issues for a transparent AWS customer experience.

Working at AWS in the Core Networking Team
- Meet Matt, Director, Core Networking --- https://youtu.be/DqTStjRtjX4
- Meet Kensie, Network Development Engineer --- https://youtu.be/ezF3kpUAhWU

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

EEO/Accommodations
AWS is committed to a diverse and inclusive workplace to deliver the best results for our customers. Amazon is an equal opportunity employer and does not discriminate on the basis of race, national origin, gender, gender identity, sexual orientation, protected veteran status, disability, age, or other legally protected status; we celebrate the diverse ways we work. For individuals with disabilities who would like to request an accommodation, please let us know and we will connect you to our accommodation team. You may also reach them directly by visiting please https://www.amazon.jobs/en/disability/us.

##### Basic Qualifications

- Bachelor's degree in electrical engineering, computer engineering, or equivalent
- 5+ years of verification, preferably in communication systems experience
- 4+ years of hardware design and validation of components, subsystems and systems experience
- 2+ years of negotiations and vendor management experience
- 2+ years of experience developing test scripts for transceivers module validation and characterization.
- 2+ years of experience of system integration for servers and GPU high speed connectivities

##### Preferred Qualifications

- 1+ years of automation scripting using Python, Bash, Shell and/or Perl experience
- PhD or Masters preferred - Expertise in hardware and systems design and development.
- Expertise in debugging and troubleshooting optical and Electrical transceiver or link issues
- Experience working with ODM and CM suppliers of transceiver modules.
- Experience in the transceiver development lifecycle.
- Proven track record of innovating or inventing transceiver solutions.

USA, CA, Cupertino - 157,300.00 - 212,800.00 USD annually

### 3.97 Connectivity Cloud Hardware Engineer, Network Product Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Connectivity Cloud Hardware Engineer, Network Product Development |
| 팀/조직 | AWS — Network Product Development |
| 근무지 | Austin, Texas, USA; Herndon, Virginia, USA; Cupertino, California, USA |
| 경력 요건 | 1+ years of data center experience, or experience with cabling infrastructure best practices and methodologies |
| 고용형태 | full-time |
| 게시일 | 2026-05-29 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10434797/connectivity-cloud-hardware-engineer-network-product-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=hardware+engineer&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Key job responsibilities
• Collaborate with vendors/manufacturers to develop and evaluate new Fiber Optic solutions and come up with implementation plans for incorporating them into the network
• Design and specify structured cabling systems (fiber, copper, cable trays/duct banks) for network layers at hyperscale data centers
• Develop standards, reference designs, and installation guidelines for physical network/cabling deployments and structured cabling systems
• Focus on ambiguous problem areas in existing or new network architecture and systems development initiatives, propose and deliver projects that have a significant business and/or customer impact
• Manage fiber vendors and contractors; perform quality control and commissioning of fiber bundles and structured cabling systems
• Perform mitigation analysis and site inspections to validate as-built conditions, ensuring compliance with design and operational requirements
• Monitor network/system/link quality and build mechanism to remediate large scale events and improve health of our links
• Troubleshoot and resolve issues that are causal to fiber connectivity and fiver plant design
• Maintain documentation, drawings, and asset records for physical fiber network components across global sites

A day in the life
On an everyday basis as an engineer or scientist on our team, you have the unique opportunity to understand the growing AWS network and our internal customers' requirement on interconnect solutions, and work backwards to devise fiber connectivity solutions by influencing the broad industry and/or to develop software tools with sister teams to maintain a highly available network that delights AWS customers. You design and implement processes and mechanisms that both help the team to deliver business impact to the organization in a systemic way, while also helping to raise the bar on our operational excellence.

You'll bridge design, construction, and operations, ensuring that every layer of physical networking from fiber trunks to copper patching meets high standards of performance, reliability, and scalability.

About the team
Within AWS Networking, the Network Product Development (NPD) organization is responsible for designing the network fiber connectivity designs and owning the implementation plans that power the global AWS network. Beyond product delivery, we actively manage the fiber infrastructure in a network that grows by 70% annually. This means tracking key business and operational metrics to ensure that we operate smoothly and minimize or eliminate customer impact due to device related issues for a transparent AWS customer experience.

Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- Bachelor's degree in Electrical or Communications Engineering or a related field
- 1+ years of data center experience, or experience with cabling infrastructure best practices and methodologies
- Expertise in industry standards such as ANSI/TIA, BICSI and other relevant structured cabling guidelines
- 2+ years of experience developing test requirement and scripts for fiber validation and characterization
- Proven ability to coordinate with cross-functional teams and external vendors on large-scale projects
- Strong skills in reviewing and interpreting technical drawings, cable schedules, and documentation management

##### Preferred Qualifications

- Master's degree, or PhD and 3+ years of industry or academic research experience
- Certifications such as BICSI, RCDD, etc.
- Expertise in hardware and systems design and development
- Experience with pluggable optics (i.e SFP, SFP+, QSFP, QSFP-DD, OSFP)
- Experience working in hyper-scale cloud, AI or high-performance computing environments
- Experience working with ODM and CM suppliers of Optical Modules

USA, CA, Cupertino - 157,300.00 - 212,800.00 USD annually
USA, TX, Austin - 136,000.00 - 184,000.00 USD annually
USA, VA, Herndon - 136,000.00 - 184,000.00 USD annually

### 3.98 EFA Network Software Engineer I, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | EFA Network Software Engineer I, Annapurna Labs |
| 팀/조직 | AWS — Annapurna Labs |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | full-time |
| 게시일 | 2026-07-22 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10481932/efa-network-software-engineer-i-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Want to help make the next generation of Machine Learning in the cloud possible? Do you have a laser focus on performance in your code? We want to talk to you!

We own the user-space software that makes the Elastic Fabric Adapter (EFA) network card work for Machine Learning (ML) and High-Performance Computing (HPC) customers on AWS. Across multiple projects written in C, our team enables customers to network thousands of GPU and CPU instance types to handle the toughest clustered workloads. Be a part of a dynamic, fast-paced group that has a big impact every day on the hottest companies doing AI and HPC today.

Key job responsibilities
You will write the highest-performing code in C for multiple open source projects supporting EFA, such as Libfabric and Open MPI. You will work with multiple teams in the stack to invent new APIs for the latest concepts in networking in the cloud. Dive deep into how your customers are doing collectives and messaging at high bandwidth and low latency. Provide expert-level support to some of the biggest names in AI in the world.

A day in the life
Start from the needs of your customer and invent new ways of cutting the occupancy of the software stack for EFA. Get your peers and stakeholders on board with excellent written designs. Write comprehensive tests to drive the development of new features and guard against regressions. Work with our ML Infrastructure team to see your products perform on 100s and 1000s of top-end machine clusters.

About the team
We are a fast-paced team that owns the user-space software stack for EFA. As part of Annapurna Labs in AWS we are very nimble, paying careful attention to what the AI industry is going to try next, and having our products ready. We focus heavily on automation, confining operations to the most interesting problems as customers continuously experiment with what our network can do. Our team is a place of growth, concentrating on your career and goals and motivating you to achieve your highest potential.

##### Basic Qualifications

- Bachelor's degree or above in computer science, computer engineering, or related field, or Bachelor's degree
- Strong programming skills in C (coursework, projects, or internship experience)
- Familiarity with systems programming concepts (memory management, performance optimization, Linux)
- Experience with source control (Git), code reviews, and build processes (internship experience counts)

##### Preferred Qualifications

- Contributions to open source projects (Libfabric, Open MPI, or similar)
- Coursework or experience in computer networking (protocols, latency optimization, distributed systems)
- Experience writing performance-critical code with a focus on minimizing instruction count and occupancy
- Familiarity with HPC or ML infrastructure concepts
- Experience with the full software development lifecycle including testing and operations

USA, WA, Seattle - 110,500.00 - 160,000.00 USD annually

### 3.99 Optical Network Dev Engineer, NPD

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Optical Network Dev Engineer, NPD |
| 팀/조직 | AWS — NPD |
| 근무지 | Taipei City, TWN; Hsinchu City, TWN |
| 경력 요건 | 3+ years of work experience on optical communication systems or components, 3+ years of experience with optical transceivers or active electrical cables and IEEE standards. |
| 고용형태 | full-time |
| 게시일 | 2026-11-24 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10611016/optical-network-dev-engineer-npd |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Key job responsibilities
Collaborate with vendors/manufacturers to evaluate new hardware and software features and come up with implementation plans for incorporating them into the network.
Automate optical test plans and qualify optical modules.
Focus on ambiguous problem areas in existing or new network architecture and systems development initiatives, propose and deliver projects that have a significant business and/or customer impact.
Drive mindful discussions with customers and peers, be a key influencer in team strategy.
Work with network operations team in identifying operation issues and improving quality and RMA process.
Monitor module quality in the fleet and build mechanism to remediate large scale events and improve health of our links

About the team
About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- Bachelor's degree in Electrical/Electronic Engineering, Physics, Computer Engineering, or equivalent worked experience.
- 3+ years of work experience on optical communication systems or components, 3+ years of experience with optical transceivers or active electrical cables and IEEE standards.
- 2+ years of experience developing test scripts for optics validation and characterization.
- 2+ years of experience working with optical and networking merchant silicon suppliers, manufacturing processes, and qualifications.
- 1+ years of professional development experience with Python or a similar scripting language for automation scripting.

##### Preferred Qualifications

- Master or PhD in Electrical/Electronic Engineering, Physics, Computer Engineering, or equivalent worked experience.
- In-depth expertise in hardware or firmware, systems design and development. Expertise in debugging and troubleshooting.
- Experience working with ODM and CM suppliers of optical and electrical modules.
- Experience in the product development lifecycle. Ability to innovate or invent network solutions to business problems.
- Experience designing and manufacturing pluggable optics, AEC, and NPO/CPO.
- Deep knowledge of optical MSAs (OSFP, QSFP-DD) and the CMIS specification.
- Experience working in hyperscale cloud, AI, or high-performance computing environments.

### 3.100 Optical Network Dev Engineer, NPD Interconnect

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Optical Network Dev Engineer, NPD Interconnect |
| 팀/조직 | AWS — NPD Interconnect |
| 근무지 | Taipei City, TWN |
| 경력 요건 | 3+ years of work experience on optical communication systems or components, 3+ years of experience with optical transceivers or active electrical cables and IEEE standards. |
| 고용형태 | full-time |
| 게시일 | 2026-10-14 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10578190/optical-network-dev-engineer-npd-interconnect |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Key job responsibilities
- Collaborate with vendors/manufacturers to evaluate new hardware and software features and come up with implementation plans for incorporating them into the network.
- Automate optical test plans and qualify optical modules.
- Focus on ambiguous problem areas in existing or new network architecture and systems development initiatives, propose and deliver projects that have a significant business and/or customer impact.
- Drive mindful discussions with customers and peers, be a key influencer in team strategy.
- Work with network operations team in identifying operation issues and improving quality and RMA process.
- Monitor module quality in the fleet and build mechanism to remediate large scale events and improve health of our links

A day in the life
On an everyday basis as an engineer or scientist in our team, you have the unique opportunity to understand the growing AWS network and our internal customers’ requirement on interconnect solutions, and work backwards to devise hardware solutions by influencing the broad industry and/or to develop software tools with sister teams to maintain a highly available network that delights AWS customers. You design and implement processes and mechanisms that both help the team to deliver business impact to the organization in a systemic way, while also helping to raise the bar on our operational excellence.

About the team
About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- Bachelor’s degree in Electrical/Electronic Engineering, Physics, Computer Engineering or equivalent worked experience.
- 3+ years of work experience on optical communication systems or components, 3+ years of experience with optical transceivers or active electrical cables and IEEE standards.
- 2+ years of experience developing test scripts for optics validation and characterization.
- 2+ years of experience working with optical and networking merchant silicon suppliers, manufacturing processes, and qualifications.
- 1+ years of professional development experience with Python or a similar scripting language for automation scripting

##### Preferred Qualifications

- Master or PhD degree in Electrical/Electronic Engineering, Physics, Computer Engineering or equivalent worked experience.
- In depth expertise in hardware or firmware, systems design and development. Expertise in debugging and troubleshooting.
- Experience working with ODM and CM suppliers of Optical and Electrical Modules.
- Experience in the product development lifecycle. Ability to innovate or invent network solutions to business problems.
- Experience with design and manufacturing pluggable optics, AEC, and NPO/CPO
- Deep knowledge of optical MSAs (OSFP, QSFP-DD) and the CMIS specification,
- Experience working in hyperscale cloud, AI or high-performance computing environments

### 3.101 Principal Engineer & Senior Principal Engineer, AWS Infrastructure Services

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Principal Engineer & Senior Principal Engineer, AWS Infrastructure Services |
| 팀/조직 | AWS — AWS Infrastructure Services |
| 근무지 | Santa Clara, California, USA; Seattle, Washington, USA; Arlington, Virginia, USA; Herndon, Virginia, USA; San Francisco, California, USA |
| 경력 요건 | 15+ years of professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-14 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10579188/principal-engineer-senior-principal-engineer-aws-infrastructure-services |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We are hiring Principal Engineers and Senior Principal Engineers to join AWS Network Services.
We meet our customers at the scale of quadrillions of transactions per second across every layer of connected applications. Our millions of customers, from single-developer startups to the largest companies in the world, rely on us to present their business to the world — seamlessly, without limits. We make use of innovative virtualization technology to make connectivity magical.
We don't build on top of the cloud. We build what the cloud is built on.

WHAT YOU'LL DO
You will work at the intersection of distributed systems, protocols, hardware, and security, and every system we ship goes straight into production, powering the world’s most demanding workloads. Nothing we build sits on a shelf.

You won't be tuning knobs on an existing system. You'll be deciding what the system is. As a Principal or Senior Principal Engineer, you'll set the technical direction for the systems that make AWS possible where microseconds matter and billions of dollars of customer workloads depend on your decisions.
Here, great products start with Engineering. Principal Engineers work in close partnership with Product Management. You’ll propose new products born from deep technical insight and help shape and sharpen ideas. The roadmap grows with its Principal Engineers, so the systems you invent become the products customers rely on.

Key job responsibilities
Among the areas we’re hiring for today:
• Compute Connectivity: Deliver scale, security, and simplicity. Enable customers to focus on their applications and maximize their compute efficiency, while the connectivity underneath just works.
• Real-Time Media: Real-Time Media: Build the infrastructure for sub-second, bidirectional video and audio delivery at global scale, spanning interactive live streaming, AI-integrated experiences, real-time AI voice agents, and physical AI
• Security & Threat Defense: Ensure that connectivity brings only good to our customers' businesses. Innovate across traffic classification, adversarial defense, and application protection so that trust in AWS is never in question.
• Moving the Bytes that Move the World: AWS connectivity solutions power the largest companies in the world and provide critical support to governments. Other AWS services rely on our solutions too and even small features can support headline-driving events.
• VPC Core — Cross-Plane Networking Architecture: Turn customer and AWS-service intent into working network state across the planes that record it, deliver it, and enforce it in hardware. Own the contracts and scale models between those planes so a change that’s right in one never breaks another and keep VPC scaling as fast as the services built on it.

About the team
Our team sits at the intersection of the most critical trends in cloud infrastructure — AI-scale infrastructure, real-time media at global scale, intelligent threat defense, and the reinvention of internet-scale identity and trust.

Our services, including Amazon Route 53, AWS Direct Connect, Elastic Load Balancing, AWS PrivateLink, Elemental Media Services, AWS Interactive Video Service, Amazon GameLift, AWS Cloudfront, AWS Transit Gateway — take on systems challenges few teams anywhere must solve.
You know these problems because you've lived them - building and operating at this scale - and now you get to define what comes next.

We foster a collaborative, inclusive environment where different perspectives drive better solutions and the best ideas win regardless of where they originate. We ship fast and iterate with purpose, and we believe work should be meaningful. You'll join a team that takes pride in building the foundation the rest of the cloud runs on.

##### Basic Qualifications

• 15+ years of professional software development experience
• Experience owning technical architecture, end-to-end delivery, and partnering with senior leadership
• Track record of leading multiple concurrent technical initiatives and driving decisions across organizational boundaries
• Experience influencing VP/SVP-level technical and business strategy
• Deep expertise in at least one domain: real-time transport protocols (WebRTC, QUIC), DNS, distributed systems, network architecture, web security, game backend systems, large-scale packet processing, or cloud virtual networking and data-plane systems (e.g. VPC-style resource/distribution control, SmartNIC/DPU or Nitro-class pipelines)
• Strong programming skills in C/C++, Rust, Go, or Java

##### Preferred Qualifications

• Advanced degree (Master's or PhD) in Computer Science, Engineering, or related field

Pursuant to the San Francisco Fair Chance Ordinance, we will consider for employment qualified applicants with arrest and conviction records.

USA, CA, SAN FRANCISCO - 230,100.00 - 311,200.00 USD annually
USA, CA, SANTA CLARA - 230,100.00 - 311,200.00 USD annually
USA, VA, Arlington - 200,100.00 - 270,600.00 USD annually
USA, VA, Herndon - 200,100.00 - 270,600.00 USD annually
USA, WA, Seattle - 200,100.00 - 270,600.00 USD annually

### 3.102 SDE II, EC2 Instance Networking, EC2 Nitro

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | SDE II, EC2 Instance Networking, EC2 Nitro |
| 팀/조직 | AWS — EC2 Instance Networking, EC2 Nitro |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-02 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10594870/sde-ii-ec2-instance-networking-ec2-nitro |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to build the networking infrastructure that powers every virtual machine in the world's largest cloud? Are you excited by the challenge of writing systems software that runs on millions custom networking cards across millions of hosts?

The Amazon Elastic Compute Cloud (EC2) Instance Networking team builds and operates the software-defined networking stack at the heart of AWS. Our code is what makes Virtual Private Clouds (VPC) work, what enforces customer security policies, and what enables workloads to scale from a single instance to clusters of tens of thousands. Every packet that enters or leaves an EC2 instance flows through software we write, running on custom silicon designed in-house.

This work sits at the intersection of cloud infrastructure and the AI revolution. As machine learning workloads grow to unprecedented scale - training runs spanning thousands of accelerators, clusters demanding millions of network endpoints, and fabrics pushing hundreds of gigabits per second. We build the networking primitives that make these workloads possible: high-performance interfaces, low-latency data plane protocols, and scalable network virtualization that operates predictably even under heavy churn. When the world's most ambitious AI companies scale on AWS, they're relying on the software we build.

You'll write low-level systems code in C and Rust running on custom hardware in a real-time
embedded environment. You'll work on network virtualization protocols, packet processing pipelines, and availability mechanisms that must perform correctly at massive scale with sub-second latency requirements. You'll solve problems that span hardware, firmware, and
software, and see the direct impact of your work on customers running some of the largest and most demanding workloads in the cloud.

Key job responsibilities
Own the design, development, and delivery of data plane networking features for EC2 instances running on custom Nitro hardware
Drive operational excellence for network virtualization systems serving millions of AWS customers worldwide
Ensure the reliability, performance, and security of VPC connectivity and policy enforcement at scale
Lead technical investigations into complex production issues across distributed embedded systems, delivering root cause analysis and long-term fixes
Contribute to the technical roadmap for EC2 Instance Networking, identifying opportunities to improve performance, scalability, and customer experience
Partner with cross-functional teams — including hardware, control plane, and ML platform teams — to define and deliver end-to-end solutions
Raise the bar on engineering quality through code reviews, design reviews, and operational best practices

A day in the life
Write low-level systems code in C and Rust running on custom hardware in a real-time embedded environment
Design and implement data plane networking software across the full lifecycle — from design through deployment and operations
Build and improve network virtualization systems that deliver VPC connectivity, security policy enforcement, and performance isolation for EC2 customers
Develop packet processing pipelines and availability mechanisms that must perform correctly at massive scale with sub-second latency requirements
Investigate and resolve complex production issues across distributed embedded systems, driving root cause analysis and permanent fixes
Collaborate with partner teams across hardware, control plane, and ML platforms to deliver end-to-end solutions

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 4+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Knowledge of system performance, memory management, and parallel computing principles
- Experience in embedded development in C/C++, or experience programming with at least one software programming language
- Experience in Linux OS and network troubleshooting, or experience in software development and experience in Linux and Networking protocols
- Experience with network programming — packet processing, network protocols (TCP/IP, UDP), or software-defined networking

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.103 Senior Cloud Hardware Development Engineer, Network Product Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Cloud Hardware Development Engineer, Network Product Development |
| 팀/조직 | AWS — Network Product Development |
| 근무지 | Los Angeles, California, USA; Cupertino, California, USA |
| 경력 요건 | 7+ years of relevant hands-on systems engineering and administrative work in networking, storage systems, operating systems experience |
| 고용형태 | full-time |
| 게시일 | 2026-12-06 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10621677/senior-cloud-hardware-development-engineer-network-product-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=pcie&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you like to use network and Unix systems engineering to deliver simple, sustainable, and repeatable solutions? Would you like to play a key role in driving the stability and sustainability of next-generation networks?

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

We are looking for a Senior Optical Network Engineer to join our Network Product Development (NPD) team. As a Sr. Optical Network Engineer, you will be responsible for building, deploying and scaling the Amazon networks that support AWS, customers, and other business units, across multiple global data centers.

AWS Core Networking is focused on building Data Centers and the network that allows Data Centers to function efficiently. We own the solutions that allow racks to be aggregated and Data Centers to be interconnected. Core Networking's goal is to balance efficiency, performance and reliability to allow customers access to their applications and data.

Key job responsibilities
Collaborate with vendors/manufacturers to evaluate new hardware and software features and come up with implementation plans for incorporating them into the network.

Automate optical test plans and qualify optical modules.

Focus on ambiguous problem areas in existing or new network architecture and systems development initiatives, propose and deliver projects that have a significant business and/or customer impact.

Drive mindful discussions with customers and peers, be a key influencer in team strategy.

Work with network operations team in identifying operation issues and improving quality and RMA process.

Monitor module quality in the fleet and build mechanism to remediate large scale events and improve health of our links

A day in the life
On an everyday basis as part of our team, you have the unique opportunity to understand the growing AWS network and our internal customers’ requirement on interconnect solutions. You'll work backwards to devise hardware solutions by influencing the broad industry and/or to develop software tools with sister teams to maintain a highly available network that delights AWS customers. You design and implement processes and mechanisms that both help the team to deliver business impact to the organization in a systemic way, while also helping to raise the bar on our operational excellence.
Operating at the scale we do, there is no blueprint for how to do what we do, which encourages our engineers to identify and develop simple solutions to complex problems. We encourage durable solutions that look around corners while taking into consideration our customer needs from a cost, performance, and reliability perspective. We work closely with our internal partners that design, build and operate the network to ensure that our solutions meet their needs and exceed their expectations

About the team
Within AWS Networking the NPD (Network Product Development) organization is responsible for, designing the hardware, building the software, and owning the interconnects for the routers that power the global AWS network. Beyond product delivery we actively manage the fleet or routers in a network that grows by 70% annually. This means tracking key business and operational metrics to ensure that we operate smoothly and minimize or eliminate customer impact due to device related issues for a transparent AWS customer experience.
Working at AWS in the Core Networking Team
Meet Matt, Director, Core Networking --- https://youtu.be/DqTStjRtjX4
Meet Kensie, Network Development Engineer --- https://youtu.be/ezF3kpUAhWU

##### Basic Qualifications

- Bachelor's degree or above in electrical engineering, computer engineering, or equivalent
- 7+ years of relevant hands-on systems engineering and administrative work in networking, storage systems, operating systems experience
- 5+ years of experience with optical transceivers and IEEE standards
- 2+ years of experience developing test scripts for optics validation and characterization

##### Preferred Qualifications

- PhD, or Master's degree and 4+ years of industry or academic research experience
- Expertise in hardware and systems design and development
- Experience with ethernet and PCIe protocols and AI/ML scale up approaches
- Experience with design and manufacturing of pluggable optics or AECs (i.e SFP, SFP+, QSFP, QSFP-DD, OSFP)
- Expertise in system integration, debugging and troubleshooting
- Experience working with ODM and CM suppliers of Optical Modules

USA, CA, Cupertino - 183,000.00 - 247,600.00 USD annually
USA, CA, Los Angeles - 159,200.00 - 215,300.00 USD annually

### 3.104 Senior Software Dev Engineer, EC2 Hyperplane

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Dev Engineer, EC2 Hyperplane |
| 팀/조직 | AWS — EC2 Hyperplane |
| 근무지 | Vancouver, British Columbia, CAN |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-08 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10573756/senior-software-dev-engineer-ec2-hyperplane |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=virtualization&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Help AWS customers get fast, confident answers when their network traffic misbehaves.

Hyperplane is the distributed network virtualization platform behind AWS services such as NAT Gateway, Network Load Balancer, Gateway Load Balancer, AWS PrivateLink and Elastic File System. It processes trillions of packets a day for millions of customer workloads. At that scale, finding the root cause of a customer issue is a hard technical problem. A single flow can cross several services, each with its own telemetry, and the answer is often hidden in a few packets among billions.

We're investing in making those answers faster and more reliable. You'll build debug tools that both on-call engineers and AI agents can use. They'll correlate evidence across services for a single flow, recognize known failure patterns at once, and define the telemetry our dataplane teams build next.

This is a high-ownership role with a lot of room to shape what we build and how. You'll work real customer escalations alongside building the tools, because the best debug tools come from people who have done the debugging. We expect you to use generative AI as a core part of how you work: to ramp up quickly in large, unfamiliar C, C++ and Rust codebases, to change existing systems safely, and as a building block in the diagnosis tools you create.

Ready to make a durable mark on the computer industry? Come join us for this unique opportunity that blends leadership, technology, and accelerating customer growth!

Key job responsibilities
• Investigate complex customer network issues across Hyperplane and partner services (load balancers, firewalls, endpoints), from packet captures down to dataplane source code, and turn each investigation into a reusable tool or pattern
• Design and build tools that pull together evidence for a customer flow across multiple services and return a structured verdict quickly
• Build and evaluate AI-agent-based diagnosis capabilities (for example on Amazon Bedrock AgentCore), including measuring whether the agents actually get it right
• Build and maintain a library of known failure patterns drawn from past escalations, and make it something both people and AI agents can use
• Define requirements for new telemetry (drop attribution, flow-level visibility), back them with data from real tickets, and influence dataplane teams to deliver them
• Use AI-assisted development to understand and change existing production code across several services and languages, while keeping a high bar on correctness and operational safety
• Publish and document the drop reasons, telemetry and debugging practice so knowledge stops living in individual engineers' heads
• Mentor engineers across the Hyperplane org on debugging technique, and share what you learn through docs, talks and tooling

A day in the life
You might start the morning on a customer escalation where traffic is being silently dropped. You use an AI assistant to trace a code path you've never seen in a dataplane component, check the result against flow data, and reach a verdict. In the afternoon you turn what you learned into a new failure pattern and a check the next on-call engineer gets for free, then review telemetry requirements with a Seattle dataplane team. Some weeks are mostly building and some are mostly digging in. Both are the job.

About the team
AWS Infrastructure Services designs, plans, delivers, and operates AWS's global infrastructure. We keep the cloud running. We support every AWS data center and the servers, storage, networking, power, and cooling that keep customers connected to the innovation they rely on. We tackle hard problems with thousands of supply chain variables and need talented people to help.

You'll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, and operations managers. Together we deliver strong safety, security, and seemingly infinite capacity at the lowest cost, in an inclusive culture where you own bold ideas.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

The base salary range for this position is listed below. As a total compensation company, Amazon's package may include other elements such as sign-on payments and restricted stock units (RSUs). Final compensation will be determined based on factors including experience, qualifications, and location. Amazon offers comprehensive benefits including health insurance (medical, dental, vision, prescription, basic life & AD&D insurance), Registered Retirement Savings Plan (RRSP), Deferred Profit Sharing Plan (DPSP), paid time off, and other resources to improve health and well-being. We thank all applicants for their interest, however only those interviewed will be advised as to hiring status.

CAN, BC, Vancouver - 150,700.00 - 251,700.00 CAD annually

### 3.105 Senior Software Development Engineer, EC2 Hyperplane

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Development Engineer, EC2 Hyperplane |
| 팀/조직 | AWS — EC2 Hyperplane |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-05 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10569103/senior-software-development-engineer-ec2-hyperplane |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=virtualization&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Are you a seasoned engineer who wants to shape the technical direction of a team from the ground up? The Hyperplane team within AWS is rebuilding one of its critical engineering groups and looking for experienced technical leaders to help strengthen engineering practices, raise the bar on software quality, and drive the next wave of innovation — including investments in generative AI and a greenfield rewrite of a core system.

Hyperplane delivers a distributed Network Function Virtualization (NFV) platform that powers customer-facing services such as NAT Gateway, Elastic File System, Load Balancers, and AWS service endpoints. We operate at massive scale on critical workloads, and we need engineers who are comfortable navigating ambiguity, making sound technical trade-offs, and mentoring others along the way. If you want to leave a lasting mark on cloud networking infrastructure that serves millions of customers, this is the role for you.

Key job responsibilities
- Design and build highly scalable distributed systems for AWS's network virtualization infrastructure, ensuring low-latency and high-throughput performance for millions of customer workloads
- Lead technical design and architecture decisions for critical Hyperplane components, balancing short-term delivery needs with long-term extensibility and system health
- Mentor engineers through code reviews, design discussions, and hands-on guidance, helping to reset and strengthen the team's engineering culture and maturity
- Collaborate with cross-functional teams — including network engineering, security, and product management — to define requirements and deliver customer-facing improvements
- Drive the greenfield rewrite of a core system, applying modern approaches including generative AI to improve reliability, performance, and developer productivity

A day in the life
You might start your morning reviewing a design proposal for the new greenfield system, providing feedback that shapes the architecture before code is written. After a stand-up with your team, you spend focused time writing or reviewing code for a distributed state-tracking component. In the afternoon, you pair with a teammate to debug a tricky concurrency issue, then join a cross-team sync to align on an upcoming integration. Throughout the day, you balance hands-on technical work with coaching conversations that help the team grow.

About the team
The Hyperplane team builds and operates the foundational network virtualization platform that powers Amazon EC2. Our systems process trillions of packets daily, providing secure network isolation, policy enforcement, and traffic management for millions of customer instances across AWS regions. We are in a period of deliberate investment — rebuilding our team with experienced technical leaders, expanding into generative AI, and planning a greenfield rewrite of a critical system. It is a rare opportunity to join at a moment when you can directly influence the team's culture, technical direction, and long-term roadmap.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.106 Senior Software Development Engineer, EC2 Instance Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Development Engineer, EC2 Instance Networking |
| 팀/조직 | AWS — EC2 Instance Networking |
| 근무지 | Santa Clara, California, USA; Seattle, Washington, USA |
| 경력 요건 | 7+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-02 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10594873/senior-software-development-engineer-ec2-instance-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=300 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to build the networking infrastructure that powers every virtual machine in the world's largest cloud? Are you excited by the challenge of writing systems software that runs on millions custom networking cards across millions of hosts?

The Amazon Elastic Compute Cloud (EC2) Instance Networking team builds and operates the software-defined networking stack at the heart of AWS. Our code is what makes Virtual Private Clouds (VPC) work, what enforces customer security policies, and what enables workloads to scale from a single instance to clusters of tens of thousands. Every packet that enters or leaves an EC2 instance flows through software we write, running on custom silicon designed in-house.

This work sits at the intersection of cloud infrastructure and the AI revolution. As machine learning workloads grow to unprecedented scale - training runs spanning thousands of accelerators, clusters demanding millions of network endpoints, and fabrics pushing hundreds of gigabits per second. We build the networking primitives that make these workloads possible: high-performance interfaces, low-latency data plane protocols, and scalable network virtualization that operates predictably even under heavy churn. When the world's most ambitious AI companies scale on AWS, they're relying on the software we build.

You'll write low-level systems code in C and Rust running on custom hardware in a real-time
embedded environment. You'll work on network virtualization protocols, packet processing pipelines, and availability mechanisms that must perform correctly at massive scale with sub-second latency requirements. You'll solve problems that span hardware, firmware, and
software, and see the direct impact of your work on customers running some of the largest and most demanding workloads in the cloud.

Key job responsibilities
- Lead and mentor junior engineers on impactful and challenging projects
- Design and implement data plane networking software on custom hardware, working across the full software lifecycle from design through deployment and operations
- Build and improve network virtualization systems that deliver VPC connectivity, security policy enforcement, and performance isolation for EC2 customers
- Investigate and resolve complex production issues across distributed embedded systems, driving root cause analysis and permanent fixes
- Collaborate with partner teams across hardware, control plane, and ML platforms to deliver end-to-end solutions

##### Basic Qualifications

- 7+ years of non-internship professional software development experience
- 7+ years of programming with at least one software programming language experience
- 7+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 8+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, SANTA CLARA - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.107 Senior Software Engineer- ML Network Stack, ML Network Stack - Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Software Engineer- ML Network Stack, ML Network Stack - Annapurna Labs |
| 팀/조직 | Annapurna Labs — ML Network Stack - Annapurna Labs |
| 근무지 | Tel Aviv-Yafo, Tel Aviv, ISR |
| 경력 요건 | 8+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-13 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10576953/senior-software-engineer-ml-network-stack-ml-network-stack-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We are seeking an experienced engineer to join our team that owns the network stack for EC2 distributed AI/ML systems. The team develops support for a variety of frameworks and communication libraries including NCCL, NVSHMEM, NIXL, NCCL GIN, and Perplexity kernels. Solid knowledge of Linux, networking, and performant coding is important. Experience with embedded systems is valued, and experience with high-speed networking or HPC/RDMA interconnects is highly valued.

If you like solving hard problems, want to work with HPC and ML customers, iterate fast and deliver meaningful solutions at scale, then come join us! This truly is a role at the forefront of AI/ML—you'll be working on features for the largest clusters, with the largest customers, for the largest AI models. .

The organization you would be joining is Annapurna Labs, an integral part of Amazon that develops hardware and software components that are critical building blocks for EC2 infrastructure. Every instance in EC2 is running some type of hardware designed by Annapurna Labs. We specialize in designing software, systems, and chips that optimize the AWS customer experience.

Key job responsibilities
Be a senior engineer on a team that builds and maintains the infrastructure that monitors and reports on functionality and performance of massive testing workloads run at scale. Use internal Amazon CI/CD tools, Linux, and public AWS products to automate the delivery of our software to customers, saving developer time. Write Python code that effortlessly spools up large clusters and runs benchmarks and applications for ML and HPC workloads. Use AWS Managed Grafana and Athena to digest the massive amount of performance data generated by these workloads and create dashboards for developers and stakeholders. Invent automatic mechanisms to alert developers to functional and performance regressions so they never reach reach customers. Manage the complexity of infrastructure that covers many instance types, software stacks, Linux operating systems, cutting-edge releases and make it easy to evolve.

A day in the life
As a Senior SDE III on the Elastic Compute team at Annapurna Labs, you work where silicon meets software — your decisions ripple across millions of EC2 instances and shape the performance, security, and cost efficiency of the AWS compute platform. A day might start by root-causing a fleet-wide latency anomaly across the full stack, from the hypervisor and Nitro offload path down to firmware; move into owning the architecture for a multi-year initiative and leading the design review where the hard questions about scale, failure domains, and safe fleet-wide rollout get asked — often co-designed directly with silicon and hardware partners; and end deep in a low-level C/C++ or Rust change, a down-to-the-instruction performance investigation, or twenty minutes pairing with a newer engineer because raising the bar around you is part of the job, not a distraction from it. The systems you build run continuously, at massive scale, with little tolerance for error — so a great day ends with something shipped or a hard problem genuinely understood, knowing your work will be quietly running in data centers around the world tomorrow.

About the team
The organization you would be joining is Annapurna Labs, an integral part of AWS that develops hardware and software components that are critical building blocks for EC2 infrastructure. Every instance in EC2 is running some type of hardware designed by Annapurna Labs. We specialize in designing software, systems, and chips that optimize the AWS customer experience.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 8+ years of non-internship professional software development experience
- 8+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 8+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- 3+ years as a mentor, tech lead or leading engineering teams
- 3+years experience in SW/HW Co-Design

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- Experience creating automated dashboards and visualization (such as Grafana)

### 3.108 Software Development Engineer II, EFA Network - Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer II, EFA Network - Annapurna Labs |
| 팀/조직 | Annapurna Labs — EFA Network - Annapurna Labs |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-29 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10592911/software-development-engineer-ii-efa-network-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Want to help make the next generation of Machine Learning in the cloud possible? Do you have a laser focus on performance in your code? We want to talk to you!

We own the user-space software that makes the Elastic Fabric Adapter (EFA) network card work for Machine Learning (ML) and High-Performance Computing (HPC) customers on AWS. Across multiple projects written in C, our team enables customers to network thousands of GPU and CPU instance types to handle the toughest clustered workloads. Be a part of a dynamic, fast-paced group that has a big impact every day on the hottest companies doing AI and HPC today.

Key job responsibilities
You will write the highest-performing code in C for multiple open source projects supporting EFA, such as Libfabric and Open MPI. You will work with multiple teams in the stack to invent new APIs for the latest concepts in networking in the cloud. Dive deep into how your customers are doing collectives and messaging at high bandwidth and low latency. Provide expert-level support to some of the biggest names in AI in the world.

A day in the life
Start from the needs of your customer and invent new ways of cutting the occupancy of the software stack for EFA. Get your peers and stakeholders on board with excellent written designs. Write comprehensive tests to drive the development of new features and guard against regressions. Work with our ML Infrastructure team to see your products perform on 100s and 1000s of top-end machine clusters.

About the team
We are a fast-paced team that owns the user-space software stack for EFA. As part of Annapurna Labs in AWS we are very nimble, paying careful attention to what the AI industry is going to try next, and having our products ready. We focus heavily on automation, confining operations to the most interesting problems as customers continuously experiment with what our network can do. Our team is a place of growth, concentrating on your career and goals and motivating you to achieve your highest potential.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 3+ years of professional experience programming high-performance software in C, ideally as part of an Open Source project

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Experience developing in a network software stack, with a focus on cutting occupancy to the barest minimum number of instructions

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.109 Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs |
| 팀/조직 | Annapurna Labs — Annapurna Labs, Annapurna Labs |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-12-01 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10618402/software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Every token a large language model generates depends on data reaching the right accelerator at the right moment. As AI models outgrow any single chip, the network between accelerators becomes the bottleneck that decides how fast — and how affordably — the world's largest models can serve real users. That network layer is what our team builds.

We're looking for an engineer to work at the frontier of disaggregated inference: splitting LLM serving into separate prefill and decode pools and moving the model's KV cache between them at the absolute limit of what the hardware allows. Get it right and users get answers in milliseconds; get it wrong and the fastest accelerators in the world sit idle waiting on data. You'll own pieces of the high-speed transfer path that make the difference, and you'll measure your success in how close you run to the theoretical peak of the machine.

Key job responsibilities
Build and optimize the low-level data-movement software across accelerators, servers, and heterogeneous memory — over AWS's highest-performance network fabric.
Push performance to the hardware roofline: profile, find the real bottleneck, and close the gap between "it works" and "it runs as fast as physics permits."
Work across the stack — from kernel and network transport up to the inference frameworks — and partner with teams building the chips, runtime, and models.
Deliver features that run on our largest clusters, for our largest customers, serving the largest AI models in production.

What we're looking for:

Strong C/C++ and a love for low-level, performance-critical systems — solid command of Linux, kernels, memory, and writing fast code.
The instinct to ask "how fast could this possibly go?" and the rigor to measure it.
Experience with high-speed networking or HPC interconnects (RDMA, InfiniBand, libfabric, UCX, NIXL, MPI) is valued highly; embedded-systems experience is a plus.
Prior AI/ML experience is welcome but not required — if you're a great systems engineer, we'll teach you the ML side.
If you like solving genuinely hard problems, working shoulder-to-shoulder with HPC and ML customers, iterating fast, and shipping at a scale few places can offer, come join us. This is a role on the leading edge of AI/ML infrastructure.

A day in the life
Annapurna Labs, a crucial part of AWS, is responsible for developing hardware and software components for EC2 infrastructure. Our team focuses on building networking solutions that for Machine Learning (ML) and High-Performance Computing (HPC) workloads on AWS.

We have mixed discipline orgs, you’d be working side by side with infrastructure experts, hardware engineers, RTL engineers, scientists & architects. Our workforce spans the globe and is truly international, you’ll find yourself working side by side with individuals from numerous countries. We take mentorship seriously, you can both expect senior mentorship and will be expected to mentor new and junior engineers.

The pace is fast as we work on the latest advancements of AI/ML, but we take the time to bond as a team and enjoy the successes. We offer flexibility in working hours, and respect WLB as a core org tenet. The team enjoys working with numerous principal-level engineers and closely with directors, career growth opportunities are certainly available. This is a role where you will always be encouraged to keep learning, the AI/ML field is fast moving and constantly evolving.

About the team
You'd be joining Annapurna Labs, an integral part of AWS. Annapurna designs the hardware and software building blocks behind EC2 — every EC2 instance runs on hardware we designed. We specialize in the chips, systems, and software that optimize the AWS customer experience, and this team sits where cutting-edge AI meets the silicon and the network underneath it.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language
- Must have C/C++ Coding Experience

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- ML Communications (NCCL, NIXL, NVSHMEM)

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.110 Software Development Engineer, Annapurna Labs, Elastic Collectives

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Annapurna Labs, Elastic Collectives |
| 팀/조직 | Annapurna Labs — Annapurna Labs, Elastic Collectives |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-20 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10584034/software-development-engineer-annapurna-labs-elastic-collectives |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We are seeking an experienced engineer to work on distributed AI/ML systems. This role involves working on collective operations - the fundamental operations that enable AI to scale across multiple accelerators & servers. Most of our stack is C/C++ and relatively low level, so solid knowledge of Linux, kernels, and performant code is important. Experience with embedded systems is valued, and experience with high-speed networking or HPC interconnects is valued highly.

If you like solving hard problems, want to work with HPC and ML customers, iterate fast and deliver meaningful solutions at scale, then come join us! This truly is a role on the forefront of AI/ML, you’ll be working on features for the largest clusters, with the largest customers, for the largest AI models.

The org you would be joining is Annapurna Labs, an integral part of AWS and develops hardware and software components that are critical building blocks for EC2 infrastructure. Every instance in EC2 is running some type of hardware designed in Annapurna Labs. We specialize in designing software, systems and chips that optimize the AWS customer experience.

A day in the life
Annapurna Labs, a crucial part of AWS, is responsible for developing hardware and software components for EC2 infrastructure. Our team focuses on building networking solutions that for Machine Learning (ML) and High-Performance Computing (HPC) workloads on AWS.

We have mixed discipline orgs, you’d be working side by side with infrastructure experts, hardware engineers, RTL engineers, scientists & architects. Our workforce spans the globe and is truly international, you’ll find yourself working side by side with individuals from numerous countries. We take mentorship seriously, you can both expect senior mentorship and will be expected to mentor new and junior engineers.

The pace is fast as we work on the latest advancements of AI/ML, but we take the time to bond as a team and enjoy the successes. We offer flexibility in working hours, and respect WLB as a core org tenet. The team enjoys working with numerous principal-level engineers and closely with directors, career growth opportunities are certainly available. This is a role where you will always be encouraged to keep learning, the AI/ML field is fast moving and constantly evolving.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.111 Software Development Engineer, EC2 Instance Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, EC2 Instance Networking |
| 팀/조직 | AWS — EC2 Instance Networking |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-12 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10576518/software-development-engineer-ec2-instance-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=300 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to build the networking infrastructure that powers every virtual machine in the world's largest cloud? Are you excited by the challenge of writing systems software that runs on millions custom networking cards across millions of hosts?

The Amazon Elastic Compute Cloud (EC2) Instance Networking team builds and operates the software-defined networking stack at the heart of AWS. Our code is what makes Virtual Private Clouds (VPC) work, what enforces customer security policies, and what enables workloads to scale from a single instance to clusters of tens of thousands. Every packet that enters or leaves an EC2 instance flows through software we write, running on custom silicon designed in-house.

This work sits at the intersection of cloud infrastructure and the AI revolution. As machine learning workloads grow to unprecedented scale - training runs spanning thousands of accelerators, clusters demanding millions of network endpoints, and fabrics pushing hundreds of gigabits per second. We build the networking primitives that make these workloads possible: high-performance interfaces, low-latency data plane protocols, and scalable network virtualization that operates predictably even under heavy churn. When the world's most ambitious AI companies scale on AWS, they're relying on the software we build.

You'll write low-level systems code in C and Rust running on custom hardware in a real-time embedded environment. You'll work on network virtualization protocols, packet processing pipelines, and availability mechanisms that must perform correctly at massive scale with sub-second latency requirements. You'll solve problems that span hardware, firmware, and software, and see the direct impact of your work on customers running some of the largest and most demanding workloads in the cloud.

Key job responsibilities
- Design and implement data plane networking software on custom hardware, working across the full software lifecycle from design through deployment and operations
- Build and improve network virtualization systems that deliver VPC connectivity, security policy enforcement, and performance isolation for EC2 customers
- Investigate and resolve complex production issues across distributed embedded systems, driving root cause analysis and permanent fixes
- Collaborate with partner teams across hardware, control plane, and ML platforms to deliver end-to-end solutions

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 4+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Knowledge of system performance, memory management, and parallel computing principles
- Experience in networking, large-scale distributed systems or a related field
- Experience in Linux and Networking protocols

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.112 Software Development Engineer, EC2 Nitro Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, EC2 Nitro Networking |
| 팀/조직 | AWS — EC2 Nitro Networking |
| 근무지 | San Diego, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-02 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10568398/software-development-engineer-ec2-nitro-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized networking in one of the world's largest public clouds?

The Amazon Elastic Compute Cloud (EC2) NX Platforms team owns the packet processing pipeline running beneath every EC2 instance — adding encryption, firewalls (security groups), routing, billing, and monitoring to every packet on every host across our worldwide fleet of 9M+ hosts in more than 30 regions. Our vision: deliver bare-metal networking performance while raising the bar on EC2's security, availability, and reliability — unlocking capabilities only possible through true Software Defined Networking (SDN).

We are growing fast and looking for senior systems engineers who can deliver ultra-high performance — our goal is processing millions of packets per second on a single CPU core. This demands highly optimized data structures, low-level hardware tuning, and expertise in C/C++. If you have a passion for systems software engineering — kernel development, embedded systems, or high-performance networking — this is a unique opportunity to define the next generation of the platform powering all new EC2 instance families and VPC features for years to come.

Your code ships to production across the entire EC2 fleet — powering services like AWS Lambda and every external workload running on EC2. With frequent deployments and full ownership from design through operation, your contributions have immediate, measurable impact at global scale.

With an extensive network and access to Principal, Sr. Principal, and Distinguished Engineers across EC2, AWS, and Amazon, there are many stretch opportunities to grow your skills and knowledge.

Ready to build the networking substrate for the world's largest cloud? Apply today.

Key job responsibilities
- Own the end-to-end design, scoping, implementation, and integration testing of new features that run on the EC2 Nitro System.
- Design and build secure and scalable services to enable monitoring, diagnostics, and automated recovery.
- Design and build next generation hardware/software validation platforms that enables efficient CI/CD.
- Collaborate with cross-functional teams to understand and define requirements, design system architectures, and implement robust and scalable solutions.
- Continuously improve development processes, tools, and automation to enhance productivity and quality.
- Mentor junior engineers with scoping, design, and developing scalable and maintainable code.

About the team
\* Why AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

\*Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the preferred qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

\* Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why flexible work hours and arrangements are part of our culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

\* Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences, inspire us to never stop embracing our uniqueness.

\*Mentorship and Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience in embedded development in C/C++

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Knowledge of system performance, memory management, and parallel computing principles

USA, CA, San Diego - 143,700.00 - 194,400.00 USD annually

### 3.113 Software Development Engineer, Network Product Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Network Product Development |
| 팀/조직 | AWS — Network Product Development |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-07-20 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10479116/software-development-engineer-network-product-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=embedded+software&result_limit=100&offset=700 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you like building software systems that power the world's largest cloud network? Would you like to play a key role in developing the tools, automation, and data infrastructure that keep AWS network interconnects running at peak performance?

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we're the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we're looking for talented people who want to help.

You'll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You'll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you'll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

The Core Networking team is looking for a Software Development Engineer II to join our Network Product Development (NPD) Interconnects Tools and Metrics (TMX) organization. In this role, you will design, develop, and operate the software systems that enable the NPD Interconnects team to monitor, qualify, and manage interconnect products across the AWS fleet. You will build and maintain tooling, automation, and data infrastructure across test infrastructure, observability and analytics, distributed systems for link operations, and ML model delivery. This role requires strong software engineering skills, the ability to navigate ambiguity across multiple technical domains, and a passion for building scalable, reliable systems that directly impact network availability for AWS customers.

Key job responsibilities
- Design, develop, deploy, and operate software systems that enable the NPD Interconnects team to monitor, qualify, and manage interconnect products across the AWS fleet
- Develop and maintain automated test frameworks and tooling that enable product engineers to validate optical transceivers and fiber connectivity products, scaling test infrastructure to support increasing qualification demands
- Build and maintain data ingestion, processing, and storage systems for optics and fiber telemetry data, enabling product owners to conduct fleet-wide analysis through self-service tooling and dashboards
- Design and deliver distributed systems that orchestrate link-level testing, validation, and troubleshooting workflows across AWS regions, ensuring resilience and scalability
- Collaborate with Applied Scientists to build ML/science model serving infrastructure, operationalizing models that optimize fleet performance and predict failures
- Independently clarify requirements and deliver system-level solutions for technically complex or operationally ambiguous problems, with guidance from senior engineers on architectural direction
- Participate in on-call rotation, lead troubleshooting of production issues, and drive resolution for both individual and large-scale fleet events
- Automate and simplify team operations processes, improving service resilience and performance
- Produce high-quality, well-tested code, actively participate in code reviews, and mentor newer team members to raise the engineering bar
- Communicate effectively about technical work, document system architecture and operations, and collaborate across team boundaries to deliver features in services owned by other organizations

A day in the life
On an everyday basis as part of our team, you have the unique opportunity to understand the growing AWS network and our internal customers’ requirement on interconnect solutions. You'll work backwards to devise hardware solutions by influencing the broad industry and/or to develop software tools with sister teams to maintain a highly available network that delights AWS customers. You design and implement processes and mechanisms that both help the team to deliver business impact to the organization in a systemic way, while also helping to raise the bar on our operational excellence.
Operating at the scale we do, there is no blueprint for how to do what we do, which encourages our engineers to identify and develop simple solutions to complex problems. We encourage durable solutions that look around corners while taking into consideration our customer needs from a cost, performance, and reliability perspective. We work closely with our internal partners that design, build and operate the network to ensure that our solutions meet their needs and exceed their expectations.

About the team
Within AWS Networking the NPD (Network Product Development) organization is responsible for, designing the hardware, building the software, and owning the interconnects for the routers that power the global AWS network. Beyond product delivery we actively manage the fleet or routers in a network that grows by 70% annually. This means tracking key business and operational metrics to ensure that we operate smoothly and minimize or eliminate customer impact due to device related issues for a transparent AWS customer experience.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.114 Software Development Engineer, Neuron Collectives, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Neuron Collectives, Annapurna Labs |
| 팀/조직 | Annapurna Labs — Neuron Collectives, Annapurna Labs |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | Experience in development in the last 3 years, or experience in embedded development in C/C++ |
| 고용형태 | full-time |
| 게시일 | 2026-10-23 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10587264/software-development-engineer-neuron-collectives-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs is an integral part of AWS and develops hardware and software components that are critical building blocks for EC2 infrastructure. We specialize in designing software, systems and chips that optimize the AWS customer experience.

The AWS Neuron Collectives team is seeking a Software Engineer to optimize collective operations for AWS Trainium. Trainium is one of Amazon's highest priority initiatives, powering the frontier AI models being trained today.

Collectives are the critical operations that scale AI compute across the data center. You'll work in depth to optimize compute for the specific topologies used to train modern LLMs. Working closely with the hardware team, you'll push for maximum performance using C/C++, interfacing with DMA and firmware and investigating detailed topologies.

You'll analyze current collective algorithms using publicly accessible tools like Neuron Explorer and optimize these to fully utilize compute and bus bandwidth to scale across the data center. This is a unique opportunity to impact how AI training runs at AWS scale, while growing your technical breadth and depth.

Key job responsibilities
As a Neuron Collectives Software Developer, you will:

\* Enhance collective algorithms and topologies for optimal training performance
\* Use tools like Neuron Explorer to identify bottlenecks in compute and bus bandwidth utilization
\* Monitor and analyze processor, DMA, firmware, and workload metrics
\* Optimize collective operations to scale AI compute across the data center
\* Work closely with the hardware team to co-optimize software and Trainium silicon
\* Develop and optimize C/C++ implementations of collective communication patterns
\* Investigate and implement improvements for specific training topologies used by modern LLMs
\* Build and maintain analysis frameworks and automation solutions

The role offers opportunities to work on cutting-edge AI training hardware while contributing to one of Amazon's most critical initiatives.

A day in the life
Inclusive Team Culture
Here at AWS, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

Mentorship & Career Growth
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. We care about your career growth and strive to assign projects based on what will help each team member develop into a better-rounded professional and enable them to take on more complex tasks in the future.

About the team
Annapurna Labs, part of AWS, created Trainium as a purpose-built AI training chip to revolutionize machine learning at Amazon scale. The Neuron Collectives team owns the software stack that enables collective operations — the communication primitives that allow AI training to scale across thousands of chips in the data center. Our work is essential to training the frontier models that power AI today. We work closely with hardware teams to extract maximum performance from Trainium, ensuring that compute and interconnect bandwidth are fully utilized. Our team sits at the intersection of hardware, firmware, and distributed systems.

##### Basic Qualifications

- Experience building complex software systems that have been successfully delivered to customers
- Experience contributing to the architecture and design (architecture, design patterns, reliability and scaling) of new and current systems
- Bachelor's degree in computer science or equivalent
- Knowledge of engineering practices and patterns for the full software/hardware/networks development life cycle, including coding standards, code reviews, source control management, build processes, testing, certification, and livesite operations
- Experience in development in the last 3 years, or experience in embedded development in C/C++

##### Preferred Qualifications

- Master's degree in computer science or equivalent
- Experience with hardware/software integration and real-time systems
- Familiarity with collective communication algorithms (e.g., all-reduce, all-gather) or distributed training frameworks

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.115 Sr Software Development Engineer, Neuron Collectives, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr Software Development Engineer, Neuron Collectives, Annapurna Labs |
| 팀/조직 | Annapurna Labs — Neuron Collectives, Annapurna Labs |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of Experience building complex software systems that have been successfully delivered to customers |
| 고용형태 | full-time |
| 게시일 | 2026-05-28 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10433217/sr-software-development-engineer-neuron-collectives-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs is an integral part of AWS and develops hardware and software components that are critical building blocks for EC2 infrastructure. We specialize in designing software, systems and chips that optimize the AWS customer experience.

The AWS Neuron Collectives team is seeking a Software Engineer to optimize collective operations for AWS Trainium. Trainium is one of Amazon's highest priority initiatives, powering the frontier AI models being trained today.
Collectives are the critical operations that scale AI compute across the data center. You'll work in depth to optimize compute for the specific topologies used to train modern LLMs. Working closely with the hardware team, you'll push for maximum performance using C/C++, interfacing with DMA and firmware and investigating detailed topologies.
You'll analyze current collective algorithms using publicly accessible tools like Neuron Explorer and optimize these to fully utilize compute and bus bandwidth to scale across the data center. This is a unique opportunity to impact how AI training runs at AWS scale, while growing your technical breadth and depth.

Key job responsibilities

As a Neuron Collectives Software Developer, you will:

\* Enhance collective algorithms and topologies for optimal training performance
\* Use tools like Neuron Explorer to identify bottlenecks in compute and bus bandwidth utilization
\* Monitor and analyze processor, DMA, firmware, and workload metrics
\* Optimize collective operations to scale AI compute across the data center
\* Work closely with the hardware team to co-optimize software and Trainium silicon
\* Develop and optimize C/C++ implementations of collective communication patterns
\* Investigate and implement improvements for specific training topologies used by modern LLMs
\* Build and maintain analysis frameworks and automation solutions

The role offers opportunities to work on cutting-edge AI training hardware while contributing to one of Amazon's most critical initiatives.

A day in the life
Inclusive Team Culture
Here at AWS, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

Mentorship & Career Growth
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. We care about your career growth and strive to assign projects based on what will help each team member develop into a better-rounded professional and enable them to take on more complex tasks in the future.

About the team
Annapurna Labs, part of AWS, created Trainium as a purpose-built AI training chip to revolutionize machine learning at Amazon scale. The Neuron Collectives team owns the software stack that enables collective operations — the communication primitives that allow AI training to scale across thousands of chips in the data center. Our work is essential to training the frontier models that power AI today. We work closely with hardware teams to extract maximum performance from Trainium, ensuring that compute and interconnect bandwidth are fully utilized. Our team sits at the intersection of hardware, firmware, and distributed systems.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- 5+ years of Experience building complex software systems that have been successfully delivered to customers
- 5+ years of Experience contributing to the architecture and design (architecture, design patterns, reliability and scaling) of new and current systems

##### Preferred Qualifications

- Master's degree in computer science or equivalent
- Familiarity with collective communication algorithms (e.g., all-reduce, all-gather) or distributed training frameworks

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.116 Sr. Cloud Hardware Engineer - Interconnects, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Cloud Hardware Engineer - Interconnects, Annapurna Labs |
| 팀/조직 | Annapurna Labs (Hardware Development) |
| 근무지 | Austin, Texas, USA; Cupertino, California, USA |
| 경력 요건 | 7+ years of hardware engineering experience, including 5+ years designing, qualifying or sustaining interconnects (connectors, cables, backplanes or board-to-board interfaces) |
| 고용형태 | full-time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10611154/sr-cloud-hardware-engineer-interconnects-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs designs the custom silicon and server hardware behind AWS's most demanding AI and compute infrastructure. The Interconnect Hardware Engineering team owns the board-to-board, cable and rack-level interconnects that link these systems. This includes high-speed mezzanine connectors, near-package optics (NPO) interfaces, press-fit connector systems and blind-mate cable cartridges.

We're looking for an experienced Hardware Development Engineer to own new interconnect interfaces end to end. You'll define requirements, choose and qualify suppliers, lead design reviews, and take each interface from early development through NPI and volume production. You'll work closely with connector and cable manufacturers, ODM partners and ANP Manufacturing Engineering to drive quality and consistency on the manufacturing floor. When failures happen in the factory or the field, you'll lead the root-cause analysis and corrective action.

As a senior engineer on a small, fast-moving team, you'll set technical direction for the interfaces you own. You'll also mentor other engineers on future programs and help shape how the team develops and qualifies interconnects. This role needs someone who can dive deep on technical details and work across functions with little oversight.
Key job responsibilities
Own the development and qualification of new board-to-board and high-speed interconnect interfaces, from requirements through production release.
Define interconnect specifications covering mechanical, electrical, signal integrity and reliability requirements, and review supplier designs against them.
Plan and run qualification programs, including mechanical, environmental, electrical and reliability testing, and drive closure of any gaps.
Audit interconnect manufacturers and assembly plants to assess process maturity, and put manufacturing and inspection best practices in place.
Work with suppliers, ODMs and ANP Manufacturing Engineering to set up process controls, inspection and gauge capability, and to improve yield and consistency.
Lead failure analysis and root cause/corrective action for manufacturing and field failures, using data to reduce failure rates.
Make tradeoffs among performance, cost, manufacturability and schedule, and communicate them clearly to stakeholders and leadership.
Mentor engineers on the team and contribute to interconnect development processes and best practices.

##### Basic Qualifications

- Bachelor's degree in Mechanical or Electrical Engineering or a related field
- Experience in gathering test requirements to create detailed test plans and defining quality metrics to measure product quality
- Experience in root cause analysis and error correction, identifying changes to procedures and systems to implement long-term fixes and avoid repeating issues
- Experience interpreting and modifying mechanical and electrical drawings
- 7+ years of hardware engineering experience, including 5+ years designing, qualifying or sustaining interconnects (connectors, cables, backplanes or board-to-board interfaces)
- Experience qualifying connectors or cable assemblies from external suppliers, from requirements and specs through validation and production release
- Experience working directly with suppliers, ODMs or contract manufacturers on hardware development, process issues and failure analysis
- Experience taking hardware through the full product lifecycle, from design and NPI to volume production

##### Preferred Qualifications

- Master's degree in Mechanical or Electrical Engineering or a related field
- Experience collecting, analyzing, and utilizing data to drive process and system improvements
- Experience as a mentor, tech lead or leading an engineering team, or experience leading and influencing your team or organization
- Experience in backplane cable design, development, manufacturing and testing
- Experience with high-speed board-to-board or mezzanine connectors at 112G/224G PAM4 data rates, including working with SI engineers on channel requirements
- Experience with optical cables, co-packaged optics or near-package optics (CPO/NPO) interfaces
- Experience with press-fit connector technology, blind-mate systems or rack-level cable cartridge architectures
- Experience auditing supplier and contract manufacturing sites, including process audits, inspection methods and corrective action follow-up
- Experience with manufacturing quality systems, including process capability (Cpk), gauge R&R, SPC and automated optical inspection
- Hands-on lab experience with interconnect characterization, such as contact resistance, mating force, VNA/TDR measurements and cross-sectioning
- Experience in data center, server or hyperscale hardware environments

USA, CA, Cupertino - 183,000.00 - 247,600.00 USD annually
USA, TX, Austin - 159,200.00 - 215,300.00 USD annually

### 3.117 Sr. Optical Network Development Engineer , Network Product Development

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Optical Network Development Engineer , Network Product Development |
| 팀/조직 | AWS — Network Product Development |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 8+ years of work experience on optical communication systems or components. |
| 고용형태 | full-time |
| 게시일 | 2026-05-28 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10433486/sr-optical-network-development-engineer-network-product-development |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=silicon&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you like to use network and Unix systems engineering to deliver simple, sustainable, and repeatable solutions? Would you like to play a key role in driving the stability and sustainability of next-generation IP networks?

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

The IntraDC team is looking for a Optical Network Development Engineer to join our Network Product Development (NPD) team. As a Optical Network Development Engineer, you will be responsible for building, deploying and scaling the Amazon networks that support AWS, customers, and other business units, across multiple global data centers.

Key job responsibilities
Optical Network Development Engineers perform high quality network and/or systems operations, deployments, scaling, technology refresh, sustaining engineering, best practices application, optimization, internal/external customer interactions, and produce appropriate technical documentation.

\* Review/contribute to product designs and technology roadmaps.
\* Drive product development activities and plans with customers and peers, be a key influencer.
\* Troubleshoot complex problems and develop innovative solutions focus on ambiguous problem areas in existing or new network architecture and systems development initiatives, propose and deliver projects that have a significant business and/or customer impact.
\* Collaborate with vendors/manufacturers to evaluate new hardware and software features. Create implementations plans for incorporating them into the network.
\* Automate optical test plans and qualify optical modules.
\* Collaborate with vendors/manufactures in defining and developing test plans for Optical Modules.
\* Work with network operations team in identifying operation issues and improving quality and RMA process.

A day in the life
On an everyday basis as part of our team, you have the unique opportunity to understand the growing AWS network and our internal customers’ requirement on interconnect solutions. You'll work backwards to devise hardware solutions by influencing the broad industry and/or to develop software tools with sister teams to maintain a highly available network that delights AWS customers. You design and implement processes and mechanisms that both help the team to deliver business impact to the organization in a systemic way, while also helping to raise the bar on our operational excellence.
Operating at the scale we do, there is no blueprint for how to do what we do, which encourages our engineers to identify and develop simple solutions to complex problems. We encourage durable solutions that look around corners while taking into consideration our customer needs from a cost, performance, and reliability perspective. We work closely with our internal partners that design, build and operate the network to ensure that our solutions meet their needs and exceed their expectations.

About the team
Within AWS Networking the NPD (Network Product Development) organization is responsible for, designing the hardware, building the software, and owning the interconnects for the routers that power the global AWS network. Beyond product delivery we actively manage the fleet or routers in a network that grows by 70% annually. This means tracking key business and operational metrics to ensure that we operate smoothly and minimize or eliminate customer impact due to device related issues for a transparent AWS customer experience.

About AWS
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Why AWS?
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- Bachelor's degree in Computer Science, Computer Engineering, or Electrical Engineering, or experience working in electrical engineering field
- 8+ years of work experience on optical communication systems or components.
- 8+ years of experience with optical transceivers, IEEE standards and optical transceiver MSAs.
- 4+ years of experience developing test scripts for optics validation and characterization.
- 2+ years of experience working with optical and networking merchant silicon suppliers, manufacturing processes, and qualifications.
- 1+ years of professional development experience with Python or a similar scripting language for automation scripting.

##### Preferred Qualifications

- PhD in mechanical engineering, electrical engineering, material science, physics or equivalent
- In depth expertise in hardware and systems design and development, including DSPs and module management interfaces.
- Expertise in debugging and troubleshooting hardware.
- Experience working with ODM and CM suppliers of Optical Modules.
- Experience in the product development lifecycle.
- Ability to innovate or invent network solutions to business problems.
- Team mentoring and technical team leadership experience

USA, CA, Cupertino - 183,000.00 - 247,600.00 USD annually

### 3.118 Sr. SDE, EC2 Nitro Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. SDE, EC2 Nitro Networking |
| 팀/조직 | AWS — EC2 Nitro Networking |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 7+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-04-20 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10396790/sr-sde-ec2-nitro-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We’re at an exciting juncture to redefine the future of EC2 networking for Cloud Computing in 2026. To achieve our ambitious goals, we’re expanding our team and looking for talented engineers like you to be part of this journey.

You will be part of a team that owns the software-defined networking (SDN) dataplane stack that powers EC2 networking across diverse applications such as Machine Learning, Cloud Gaming, Health, Fintech, and Video Streaming. Your work will impact millions of customers globally, delivering secure, scalable, and high-performance networking solutions at incredible scale.

As a Sr. SDE on this team, you will own defining, implementing, and delivering performance and availability optimizations that power Machine Learning workloads across HPC and Accelerated Platforms in EC2 Nitro.

We are seeking a Sr. Software Engineer with experience in Dataplane development, System Software/Embedded software, Cloud Computing, and Networking to join our team. This role will allow you to influence and impact multiple technology areas, providing an opportunity to innovate across a variety of platforms and systems.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, you are surrounded by talent that will provide you opportunities to grow your skills and knowledge.

Key job responsibilities
- Lead the end-to-end design, scoping, implementation, and integration testing of performance optimizations and dataplane features that run on the EC2 Nitro System that power Machine Learning workloads.
- You set high standards for development processes, tools, and automation to enhance team productivity and quality.
- Own the team architecture and define best engineering practices on design and coding.
- You identify business problems and opportunities, and advocate for technical solutions that influences the technical roadmap for your team and partner teams.
- Mentor junior engineers with scoping, design, and developing scalable and maintainable code.
- Collaborate with Principal Engineers, Product Managers, Sr TPMs, and cross-functional teams to define requirements, system architectures, and implement robust and scalable solutions.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- 7+ years of non-internship professional software development experience
- 7+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 7+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Experience in embedded development in C/C++
- Knowledge of system performance, memory management, and parallel computing principles

##### Preferred Qualifications

- Experience with Machine Learning and Large Language Model fundamentals, including architecture, training/inference lifecycles, and optimization of model execution
- Knowledge of machine learning model architecture and inference
- Experience developing low-level systems software, networking dataplane, or performance-critical services

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.119 Sr. SDE, EC2 Nitro Networking, EC2 Nitro Networking

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. SDE, EC2 Nitro Networking, EC2 Nitro Networking |
| 팀/조직 | AWS — EC2 Nitro Networking, EC2 Nitro Networking |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 7+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-24 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10558771/sr-sde-ec2-nitro-networking-ec2-nitro-networking |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We’re at an exciting juncture to redefine the future of EC2 networking for Cloud Computing in 2026. To achieve our ambitious goals, we’re expanding our team and looking for talented engineers like you to be part of this journey.

You will be part of a team that owns the software-defined networking (SDN) dataplane stack that powers EC2 networking across diverse applications such as Machine Learning, Cloud Gaming, Health, Fintech, and Video Streaming. Your work will impact millions of customers globally, delivering secure, scalable, and high-performance networking solutions at incredible scale.

As a Sr. SDE on this team, you will own defining, implementing, and delivering performance and availability optimizations that power Machine Learning workloads across HPC and Accelerated Platforms in EC2 Nitro.

We are seeking a Sr. Software Engineer with experience in Dataplane development, System Software/Embedded software, Cloud Computing, and Networking to join our team. This role will allow you to influence and impact multiple technology areas, providing an opportunity to innovate across a variety of platforms and systems.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, you are surrounded by talent that will provide you opportunities to grow your skills and knowledge.

Key job responsibilities
- Lead the end-to-end design, scoping, implementation, and integration testing of performance optimizations and dataplane features that run on the EC2 Nitro System that power Machine Learning workloads.
- You set high standards for development processes, tools, and automation to enhance team productivity and quality.
- Own the team architecture and define best engineering practices on design and coding.
- You identify business problems and opportunities, and advocate for technical solutions that influences the technical roadmap for your team and partner teams.
- Mentor junior engineers with scoping, design, and developing scalable and maintainable code.
- Collaborate with Principal Engineers, Product Managers, Sr TPMs, and cross-functional teams to define requirements, system architectures, and implement robust and scalable solutions.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- 7+ years of non-internship professional software development experience
- 7+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 7+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Experience in embedded development in C/C++
- Knowledge of system performance, memory management, and parallel computing principles

##### Preferred Qualifications

- Experience with Machine Learning and Large Language Model fundamentals, including architecture, training/inference lifecycles, and optimization of model execution
- Knowledge of machine learning model architecture and inference
- Experience developing low-level systems software, networking dataplane, or performance-critical services

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.120 Sr. Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs |
| 팀/조직 | Annapurna Labs — Annapurna Labs, Annapurna Labs |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-23 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10611672/sr-software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Every token a large language model generates depends on data reaching the right accelerator at the right moment. As AI models outgrow any single chip, the network between accelerators becomes the bottleneck that decides how fast — and how affordably — the world's largest models can serve real users. That network layer is what our team builds.

We're in search of an engineer to work at the frontier of disaggregated inference: splitting LLM serving into separate prefill and decode pools and moving the model's KV cache between them at the absolute limit of what the hardware allows. Get it right and users get answers in milliseconds; get it wrong and the fastest accelerators in the world sit idle waiting on data. You'll own pieces of the high-speed transfer path that make the difference, and you'll measure your success in how close you run to the theoretical peak of the machine.

What we're looking for:

Strong C/C++ and a love for low-level, performance-critical systems — solid command of Linux, kernels, memory, and writing fast code. The instinct to ask "how fast could this possibly go?" and the rigor to measure it. Experience with high-speed networking or HPC interconnects (RDMA, InfiniBand, libfabric, UCX, NIXL, MPI) is valued highly; embedded-systems experience is a plus. Prior AI/ML experience is welcome but not required — if you're a great systems engineer, we'll teach you the ML side. If you like solving genuinely hard problems, working shoulder-to-shoulder with HPC and ML customers, iterating fast, and shipping at a scale few places can offer, come join us. This is a role on the leading edge of AI/ML infrastructure.

Key job responsibilities
Build and optimize the low-level data-movement software across accelerators, servers, and heterogeneous memory — over AWS's highest-performance network fabric.

Push performance to the hardware roofline: profile, find the real bottleneck, and close the gap between "it works" and "it runs as fast as physics permits."

Work across the stack — from kernel and network transport up to the inference frameworks — and partner with teams building the chips, runtime, and models.

Deliver features that run on our largest clusters, for our largest customers, serving the largest AI models in production.

A day in the life
Annapurna Labs, a crucial part of AWS, is responsible for developing hardware and software components for EC2 infrastructure. Our team focuses on building networking solutions that for Machine Learning (ML) and High-Performance Computing (HPC) workloads on AWS.

We have mixed discipline orgs, you’d be working side by side with infrastructure experts, hardware engineers, RTL engineers, scientists & architects. Our workforce spans the globe and is truly international, you’ll find yourself working side by side with individuals from numerous countries. We take mentorship seriously, you can both expect senior mentorship and will be expected to mentor new and junior engineers.

The pace is fast as we work on the latest advancements of AI/ML, but we take the time to bond as a team and enjoy the successes. We offer flexibility in working hours, and respect WLB as a core org tenet. The team enjoys working with numerous principal-level engineers and closely with directors, career growth opportunities are certainly available. This is a role where you will always be encouraged to keep learning, the AI/ML field is fast moving and constantly evolving.

About the team
You'd be joining Annapurna Labs, an integral part of AWS. Annapurna designs the hardware and software building blocks behind EC2 — every EC2 instance runs on hardware we designed. We specialize in the chips, systems, and software that optimize the AWS customer experience, and this team sits where cutting-edge AI meets the silicon and the network underneath it.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Must have C/C++ Coding Experience

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- ML Communications (NCCL, NIXL, NVSHMEM)

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.121 Sr. Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer – AI/ML Networking Disaggregated Inference, Annapurna Labs, Annapurna Labs |
| 팀/조직 | Annapurna Labs — Annapurna Labs, Annapurna Labs |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-07-21 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10480867/sr-software-development-engineer-ai-ml-networking-disaggregated-inference-annapurna-labs-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Every token a large language model generates depends on data reaching the right accelerator at the right moment. As AI models outgrow any single chip, the network between accelerators becomes the bottleneck that decides how fast — and how affordably — the world's largest models can serve real users. That network layer is what our team builds.

We're looking for an engineer to work at the frontier of disaggregated inference: splitting LLM serving into separate prefill and decode pools and moving the model's KV cache between them at the absolute limit of what the hardware allows. Get it right and users get answers in milliseconds; get it wrong and the fastest accelerators in the world sit idle waiting on data. You'll own pieces of the high-speed transfer path that make the difference, and you'll measure your success in how close you run to the theoretical peak of the machine.

In this role you will:

Build and optimize the low-level data-movement software across accelerators, servers, and heterogeneous memory — over AWS's highest-performance network fabric.
Push performance to the hardware roofline: profile, find the real bottleneck, and close the gap between "it works" and "it runs as fast as physics permits."
Work across the stack — from kernel and network transport up to the inference frameworks — and partner with teams building the chips, runtime, and models.
Deliver features that run on our largest clusters, for our largest customers, serving the largest AI models in production.
What we're looking for:

Strong C/C++ and a love for low-level, performance-critical systems — solid command of Linux, kernels, memory, and writing fast code.
The instinct to ask "how fast could this possibly go?" and the rigor to measure it.
Experience with high-speed networking or HPC interconnects (RDMA, InfiniBand, libfabric, UCX, NIXL, MPI) is valued highly; embedded-systems experience is a plus.
Prior AI/ML experience is welcome but not required — if you're a great systems engineer, we'll teach you the ML side.
If you like solving genuinely hard problems, working shoulder-to-shoulder with HPC and ML customers, iterating fast, and shipping at a scale few places can offer, come join us. This is a role on the leading edge of AI/ML infrastructure.

About the team: You'd be joining Annapurna Labs, an integral part of AWS. Annapurna designs the hardware and software building blocks behind EC2 — every EC2 instance runs on hardware we designed. We specialize in the chips, systems, and software that optimize the AWS customer experience, and this team sits where cutting-edge AI meets the silicon and the network underneath it.

A day in the life
Annapurna Labs, a crucial part of AWS, is responsible for developing hardware and software components for EC2 infrastructure. Our team focuses on building networking solutions that for Machine Learning (ML) and High-Performance Computing (HPC) workloads on AWS.

We have mixed discipline orgs, you’d be working side by side with infrastructure experts, hardware engineers, RTL engineers, scientists & architects. Our workforce spans the globe and is truly international, you’ll find yourself working side by side with individuals from numerous countries. We take mentorship seriously, you can both expect senior mentorship and will be expected to mentor new and junior engineers.

The pace is fast as we work on the latest advancements of AI/ML, but we take the time to bond as a team and enjoy the successes. We offer flexibility in working hours, and respect WLB as a core org tenet. The team enjoys working with numerous principal-level engineers and closely with directors, career growth opportunities are certainly available. This is a role where you will always be encouraged to keep learning, the AI/ML field is fast moving and constantly evolving.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Must have C/C++ Coding Experience

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- ML Communications (NCCL, NIXL, NVSHMEM)

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.122 Sr. Software Development Engineer, EC2 Blackfoot Peering Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer, EC2 Blackfoot Peering Team |
| 팀/조직 | AWS — EC2 Blackfoot Peering Team |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-18 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10606508/sr-software-development-engineer-ec2-blackfoot-peering-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=kernel&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Infrastructure Services owns the design, planning, delivery, and operation of all AWS global infrastructure. In other words, we’re the people who keep the cloud running. We support all AWS data centers and all of the servers, storage, networking, power, and cooling equipment that ensure our customers have continual access to the innovation they rely on. We work on the most challenging problems, with thousands of variables impacting the supply chain — and we’re looking for talented people who want to help.

You’ll join a diverse team of software, hardware, and network engineers, supply chain specialists, security experts, operations managers, and other vital roles. You’ll collaborate with people across AWS to help us deliver the highest standards for safety and security while providing seemingly infinite capacity at the lowest possible cost for our customers. And you’ll experience an inclusive culture that welcomes bold ideas and empowers you to own them to completion.

Do you want to solve real customer problems through innovative technology? Do you enjoy working on scalable services in a collaborative team environment? Do you want to see your code directly impact millions of customers worldwide?

Amazon EC2 Blackfoot Peering team is looking for a Software Development Engineer to lead a team contributing towards building a forwarding and encapsulation services in EC2 to support large scale networking and new features within AWS Private Gateway Networking Org.

We are growing fast, and are looking for kernel/embedded C programmers who can deliver ultra-high performance - our goal is to be processing many millions of packets per second on embedded CPU cores. This requires both being able to implement highly optimized data structures, but also low level tuning to our hardware. If you have good experience in C/C++, and a passion for systems software engineering such as kernel or embedded development, then this is a unique opportunity to join us in building the platform which is the basis for all new EC2 VPC features in the years to come.

Dataplane engineers work on a lower level of the software stack that directly interacts with hardware, and therefore need knowledge of the hardware also. They aren’t pure software developers that can program to any platform where the underlying hardware is abstracted from them. They require knowledge of the programming languages optimized for lower level programming such as C, C++, Rust, Assembly Language. We require them to be able to read a hardware specification for a Network Card and be able to optimize their code to run on it.

You can have an immediate impact for all of our customers including internal customers such as AWS Lambda, and external customers that run on Amazon EC2 as we deploy new features and updates regularly and often.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, there are many stretch opportunities to grow your skills and knowledge.

Key job responsibilities
- Being an engineer on a small team, mentoring junior engineers, ensuring the right development practices are followed.
- Be very hands-on; work with the engineering team to manage the day-to-day development activities by leading architecture decisions, participating in designs, design review, code review, and implementation.
- Maintain current technical knowledge to support rapidly changing technology, always on a look out for new technologies and work with management and development team in bringing new technologies.
- Communicating with users, other technical teams, and senior management to collect requirements, describe software product features, technical designs, and product strategy

A day in the life
Our team also puts a high value on work-life balance. Striking a healthy balance between your personal and professional life is crucial to your happiness and success here, which is why we aren’t focused on how many hours you spend at work or online. Instead, we’re happy to offer a flexible schedule so you can have a more productive and well-balanced life—both in and outside of work.

About the team
Blackfoot Peering team is dedicated to supporting new team members. Our team has a broad mix of experience levels and Amazon tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. Our senior/experienced engineers truly enjoy mentoring more junior engineers and engineers from non-traditional backgrounds through one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth. We try to assign projects and tasks based on what will help each team member develop into a better-rounded engineer and enable them to take on more complex tasks in the future.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.123 Sr. Software Engineer, EC2 VPC

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Engineer, EC2 VPC |
| 팀/조직 | AWS — EC2 VPC |
| 근무지 | San Diego, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-12 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10417304/sr-software-engineer-ec2-vpc |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=nitro&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We’re at an exciting juncture to redefine the future of EC2 networking for Cloud Computing in 2025. To achieve our ambitious goals, we’re expanding our team and looking for a Senior Engineer to lead the development of a new EC2 Service critical to scale our current and next-generation Machine Learning (ML) and HPC Platforms.

You will also be a technical leader for a team that owns the software-defined networking (SDN) dataplane stack that powers EC2 networking across diverse industries such as ML, Cloud Gaming, Health, Fintech, and Video Streaming. Our work impacts millions of customers globally, delivering secure, scalable, and high-performance networking solutions at incredible scale.

With the extensive network and access to Principal, Sr. Principal and Distinguished Engineers across EC2, AWS and Amazon, you are surrounded by talent that will provide you opportunities to maximize your influence and impact on the organization.

Key job responsibilities
Key job responsibilities

Lead the end-to-end design, scoping, implementation, and integration testing of new products and features that run on the EC2 Nitro System.
You set high standards for development processes, tools, and automation to enhance team productivity and quality.
Own the team architecture and define best engineering practices on design and coding.
You identify business problems and opportunities, and advocate for technical solutions that influences the technical roadmap for your team and partner teams.
Mentor engineers with scoping, design, and developing scalable and maintainable code.
Collaborate with Principal Engineers, Product Managers, Sr TPMs, and cross-functional teams to define requirements, system architectures, and implement robust and scalable solutions.

A day in the life
Our team puts a high value on work-life harmony. Striking a healthy balance between your personal and professional life is crucial to your happiness and success here.

About the team
Our team is dedicated to supporting new team members. Our team has a broad mix of experience levels and Amazon tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. Our senior engineers truly enjoy mentoring more junior engineers and engineers from non-traditional backgrounds through one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth. We try to assign projects and tasks based on what will help each team member develop into a better-rounded engineer and enable them to take on more complex tasks in the future.
Utility Computing (UC)
AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for customers who require specialized security solutions for their cloud services.
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- Experience writing low level drivers, or experience in embedded development in C/C++

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- 4+ years of highly scalable systems experience
- Experience with embedded software

USA, CA, San Diego - 168,100.00 - 227,400.00 USD annually

### 3.124 Sr. Software Engineer, EC2 VPC

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Engineer, EC2 VPC |
| 팀/조직 | AWS — EC2 VPC |
| 근무지 | San Diego, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-04-03 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10382945/sr-software-engineer-ec2-vpc |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=kernel&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to shape the future of virtualized networking in one of the world's largest public clouds?

The Amazon Elastic Compute Cloud (EC2) NX Platforms team owns the packet processing pipeline running beneath every EC2 instance — adding encryption, firewalls (security groups), routing, billing, and monitoring to every packet on every host across our worldwide fleet of 9M+ hosts in more than 30 regions. Our vision: deliver bare-metal networking performance while raising the bar on EC2's security, availability, and reliability — unlocking capabilities only possible through true Software Defined Networking (SDN).

We are growing fast and looking for senior systems engineers who can deliver ultra-high performance — our goal is processing millions of packets per second on a single CPU core. This demands highly optimized data structures, low-level hardware tuning, and expertise in C/C++. If you have a passion for systems software engineering — kernel development, embedded systems, or high-performance networking — this is a unique opportunity to define the next generation of the platform powering all new EC2 instance families and VPC features for years to come.

Your code ships to production across the entire EC2 fleet — powering services like AWS Lambda and every external workload running on EC2. With frequent deployments and full ownership from design through operation, your contributions have immediate, measurable impact at global scale.

With an extensive network and access to Principal, Sr. Principal, and Distinguished Engineers across EC2, AWS, and Amazon, there are many stretch opportunities to grow your skills and knowledge.

Key job responsibilities
\* Being the lead engineer on a small team, mentoring junior engineers, ensuring the right development practices are followed.
\* Be very hands-on; work with the engineering team to manage the day-to-day development activities by leading architecture decisions, participating in designs, design review, code review, and implementation.
\* Maintain current technical knowledge to support rapidly changing technology, always on a look out for new technologies and work with management and development team in bringing new technologies.
\* Communicating with users, other technical teams, and senior management to collect requirements, describe software product features, technical designs, and product strategy

A day in the life
Our team puts a high value on work-life harmony. Striking a healthy balance between your personal and professional life is crucial to your happiness and success here.

About the team
Our team is dedicated to supporting new team members. Our team has a broad mix of experience levels and Amazon tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. Our senior engineers truly enjoy mentoring more junior engineers and engineers from non-traditional backgrounds through one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth. We try to assign projects and tasks based on what will help each team member develop into a better-rounded engineer and enable them to take on more complex tasks in the future.
Utility Computing (UC)
AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for customers who require specialized security solutions for their cloud services.
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.
Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.
About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.
Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.
Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.
Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- Experience writing low level drivers, or experience in embedded development in C/C++

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- 4+ years of highly scalable systems experience
- Experience with embedded systems

USA, CA, San Diego - 168,100.00 - 227,400.00 USD annually

### 3.125 ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Neuron, Annapurna Labs |
| 근무지 | Toronto, Ontario, CAN |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-02 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10526702/ml-kernel-performance-engineer-aws-neuron-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon Web Services (AWS) builds AWS Neuron, the software development kit used to accelerate deep learning and GenAI workloads on Amazon’s custom machine learning accelerators, Inferentia and Trainium.

The Acceleration Kernel Library team is at the forefront of maximizing performance for AWS's custom ML accelerators. Working at the hardware-software boundary, our engineers craft high-performance kernels for ML functions, ensuring every FLOP counts in delivering optimal performance for our customers' demanding workloads. We combine deep hardware knowledge with ML expertise to push the boundaries of what's possible in AI acceleration.

The AWS Neuron SDK, developed by the Annapurna Labs team at AWS, is the backbone for accelerating deep learning and GenAI workloads on Amazon's Inferentia and Trainium ML accelerators. This comprehensive toolkit includes an ML compiler, runtime, and application framework that seamlessly integrates with popular ML frameworks like PyTorch, enabling unparalleled ML inference and training performance.

As part of the broader Neuron Compiler organization, our team works across multiple technology layers - from frameworks and compilers to runtime and collectives. We not only optimize current performance but also contribute to future architecture designs, working closely with customers to enable their models and ensure optimal performance. This role offers a unique opportunity to work at the intersection of machine learning, high-performance computing, and distributed architectures, where you'll help shape the future of AI acceleration technology

This is an opportunity to work on cutting-edge products at the intersection of machine-learning, high-performance computing, and distributed architectures. You will architect and implement business-critical features, publish cutting-edge research, and mentor a brilliant team of experienced engineers. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. It is a very unique learning culture. The team works closely with customers on their model enablement, providing direct support and optimization expertise to ensure their machine learning workloads achieve optimal performance on AWS ML accelerators.

Explore the product and our history!
https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Key job responsibilities
Our kernel engineers collaborate across compiler, runtime, framework, and hardware teams to optimize machine learning workloads for our global customer base. Working at the intersection of software, hardware, and machine learning systems, you'll bring expertise in low-level optimization, system architecture, and ML model acceleration. In this role, you will:

\* Design and implement high-performance compute kernels for ML operations, leveraging the Neuron architecture and programming models
\* Analyze and optimize kernel-level performance across multiple generations of Neuron hardware
\* Conduct detailed performance analysis using profiling tools to identify and resolve bottlenecks
\* Implement compiler optimizations such as fusion, sharding, tiling, and scheduling
\* Work directly with customers to enable and optimize their ML models on AWS accelerators
\* Collaborate across teams to develop innovative kernel optimization techniques

A day in the life
As you design and code solutions to help our team drive efficiencies in software architecture, you’ll create metrics, implement automation and other improvements, and resolve the root cause of software defects. You’ll also:

Build high-impact solutions to deliver to our large customer base.

Participate in design discussions, code review, and communicate with internal and external stakeholders.

Work cross-functionally to help drive business decisions with your technical input.

Work in a startup-like development environment, where you’re always working on the most important stuff.

About the team
Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Inclusive Team Culture
Here at Amazon, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

The base salary range for this position is listed below. As a total compensation company, Amazon's package may include other elements such as sign-on payments and restricted stock units (RSUs). Final compensation will be determined based on factors including experience, qualifications, and location. Amazon offers comprehensive benefits including health insurance (medical, dental, vision, prescription, basic life & AD&D insurance), Registered Retirement Savings Plan (RRSP), Deferred Profit Sharing Plan (DPSP), paid time off, and other resources to improve health and well-being. We thank all applicants for their interest, however only those interviewed will be advised as to hiring status.

CAN, ON, Toronto - 114,800.00 - 191,800.00 CAD annually

### 3.126 Neuron Runtime Software Development Engineer , Neuron Runtime

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Neuron Runtime Software Development Engineer , Neuron Runtime |
| 팀/조직 | Annapurna Labs — Neuron Runtime |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-07-13 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10473201/neuron-runtime-software-development-engineer-neuron-runtime |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Neuron is the complete software stack for the AWS Inferentia and Trainium cloud-scale machine learning accelerators and the servers that use them.

As the Software Development Engineer for the Neuron Runtime Team, you will be responsible for working alongside a team of engineers to develop and maintain high-performance runtime libraries and drivers for machine learning applications and AI accelerators. You will work on design, development, and deployment of Neuron Runtime and other Neuron components. The profiler plays a crucial role to internal and external customers in optimizing AI workloads across hardware platforms such as Trainium and Inferentia devices, by providing deep insights into performance bottlenecks and system behavior. Improving performance of ML Kernels and ML Frameworks.

In this role, you will manage the full development life cycle of the Neuron Runtime, ensuring scalability, reliability, and usability. You will collaborate with cross-functional teams to ensure that the our C++ compiler generates key information so customers can understand and optimize the performance of our custom hardware. Additionally, you will drive innovations that allow the profiler to support multiple frameworks, such as PyTorch, JAX, and XLA.

A successful candidate will have experience in architecting, building, and operating distributed systems with a focus on high availability and fault tolerance, Hands-on experience with AWS services (e.g., EC2, ECS, CloudWatch, S3, Lambda) in production environments and track record in Owning services end-to-end including deployment, monitoring, alarming, on-call, and post-incident review.

A day in the life
You will work with the executive leadership and other senior management and technical leaders to define product directions and deliver them to customers. We build massive-scale distributed training and inference solutions. This organization builds the full stack of software, servers and chips to accelerate at the highest scale.

About the team

Here at AWS, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance

Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

Mentorship & Career Growth

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. We care about your career growth and strive to assign projects based on what will help each team member develop into a better-rounded professional and enable them to take on more complex tasks in the future.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.127 Principal Engineer:  Annapurna Labs Training and Inference , Annapurna Labs, AWS Neuron SDK

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Principal Engineer:  Annapurna Labs Training and Inference , Annapurna Labs, AWS Neuron SDK |
| 팀/조직 | Annapurna Labs — Annapurna Labs, AWS Neuron SDK |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 10+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-14 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10579186/principal-engineer-annapurna-labs-training-and-inference-annapurna-labs-aws-neuron-sdk |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

At Amazon, Principal Engineers are both technical leaders and hands-on builders. As Amazon's most senior individual contributors, Principal Engineers work on our hardest problems, help establish technical standards, and drive the overall technical architecture, engineering practices, and methodologies for products that delight our customers. On the AWS Neuron SDK team within Annapurna Labs, that mandate is AI model performance on Amazon's custom silicon.

We are looking for a Principal Engineer to drive AI model performance across the lifecycle on AWS Trainium — pre-training, post-training and alignment, and inference serving — with deep hands-on expertise in one of these areas and the drive to influence across all three. Neuron is Amazon's software stack: the layer between customer ML frameworks and Trainium / Inferentia silicon. The responsibilities are broad: you will have the opportunity to drive deeply into model enablement across the path from a model's first pre-training step through aligned post-training to cost- and latency-optimized serving at scale.

You will drive performance for a wide range of AI models, including the leading open-source models and direct collaborations with foundation-model developers, as well as supporting Amazon's own internal model development initiatives. This is a deep hands-on builder role: you will write code, own the forward and backward path, and make binding technical decisions, while influencing direction across the broader Neuron organization, partner teams (EC2, EKS, VPC, Bedrock, HyperPod), and leading ML customers. Annapurna offers full-stack ownership — chip to server to network to compiler to cloud — so you see your work run at customer scale, something that doesn't exist at a standalone chip company or startup. Over time, this person ends up owning the whole process end-to-end.

Key job responsibilities
As the Principal Engineer for Annapurna Labs Training and Inference, you will bring deep hands-on expertise in one of the following areas and influence across all three:
Pre-Training Performance
●Kernel optimization for ML training — forward and backward path — and drive performance out of it, with training collective algorithms (collectives, all-reduce, cross-accelerator coordination) as the primary source of gains.
●Prove top-tier performance even at small scale, and clear the path so customers can land AI models on the chip out of the box. This is a performance role, not an Applied Science role — you partner with scientists but own making it fast, not making it correct.
Post-Training & Alignment
●Supervised fine-tuning, preference optimization, reinforcement learning, and alignment stack that turns pretrained base models into production-grade, aligned models on Trainium — the main lever on delivered model quality and the fastest-growing, least-covered workload class on Trainium today.
●Deliver first-class RLHF/RLAIF and preference methods (PPO, GRPO, DPO/IPO/KTO, reward modeling) with training-plus-inference co-location and convergence safeguards (KL control, reward-scaling, policy-collapse detection), and native performance for the post-training ecosystem (TRL, veRL, NeMo-Aligner, TorchTitan/TorchAO, JAX).
Inference / Serving
●Inference optimization strategy within the Neuron SDK — adapting inference algorithms to Trainium's unique architecture to unlock performance existing industry approaches leave on the table, and maximizing the chip's compute and memory bandwidth to drive cost and latency improvements for large-scale model serving.
●Influence hardware-software co-design by partnering with Annapurna's chip architecture teams so future silicon incorporates lessons from production model serving.
Influence across all three
●Serve as a technical leader on demanding, cross-functional projects spanning pre-training, post-training, and inference; functionally decompose complex problems into simple, straightforward solutions.
●Exert technical influence across multiple teams, mentor senior engineers, and raise the technical bar across the organization.
●Balance technical leadership with strong business judgment to make the right technology choices.

About the team
The AWS Neuron team builds the software stack — compiler, runtime, and ML frameworks — that powers Amazon's Trainium and Inferentia accelerators in EC2 Trn1/2 and Inf1 servers. Our Post-Training group focuses on making Trainium the best place to align and refine frontier models: reinforcement learning (RLHF/RLAIF), preference optimization (PPO, GRPO, DPO), and reward modeling at massive scale. We work end-to-end across a vertically integrated stack — hardware, compiler, runtime, PyTorch/JAX (XLA), and the open-source post-training ecosystem (TRL, veRL, OpenRLHF, NeMo-Aligner, Ray) — turning research techniques into production-grade, high-throughput systems that run efficiently across thousands of nodes.

We are a hands-on, customer-obsessed team that values deep technical ownership and collaboration across chip and software boundaries. You'll work directly with AWS customers and internal science teams to bring up new model families, remove scaling bottlenecks, and ship capabilities that let builders post-train and align large language and multi-modal models faster and more cost-effectively on AWS.

##### Basic Qualifications

- 10+ years of non-internship professional software development experience
- 7+ years with distributed training or RL systems at scale; strong C/C++ and Python; experience with AI/ML model execution, inference serving, or compiler optimization; and technical leadership/mentorship of engineering teams.

##### Preferred Qualifications

- Deep hands-on expertise in one of the following, with the ability to influence across all three (not expected to be expert in all): ML model architecture (transformers, MoE, diffusion) and distributed training at scale; post-training methods (SFT, RLHF/RLAIF, DPO/IPO/KTO, reward modeling, PPO/GRPO) with convergence/alignment depth; AI inference optimization and LLM serving on custom accelerators (TPU/GPU/ASIC); ML/post-training framework development (JAX, PyTorch/XLA, TRL, veRL, NeMo-Aligner, TorchTitan/TorchAO); algorithmic optimization (compiler, graph, kernel) and numerical debugging; or adjacent backgrounds (EDA, video pipeline, GPU graphics, HPC).

USA, CA, Cupertino - 230,100.00 - 311,200.00 USD annually
USA, WA, Seattle - 200,100.00 - 270,600.00 USD annually

### 3.128 Runtime/Driver Software Development Engineer, Neuron Runtime

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Runtime/Driver Software Development Engineer, Neuron Runtime |
| 팀/조직 | Annapurna Labs — Neuron Runtime |
| 근무지 | Austin, Texas, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-06-12 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10448305/runtime-driver-software-development-engineer-neuron-runtime |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Neuron SDK is the complete software stack for the AWS Inferentia and Trainium machine learning accelerators designed by Annapurna Labs inside AWS. The Neuron SDK consists of a compiler, runtime, frameworks, and tooling customers need. It’s also preinstalled in Amazon Deep Learning AMIs and Deep Learning Containers for customers to quickly get started with running high performance and cost-effective inference and training.

This position is for a Software Engineer for the AWS Neuron SDK team with a deep background in Linux and device drivers. Deep knowledge and experience with hardware-based accelerator platforms and the necessary complexity for the software layers that interact and manage them. Experience implementing high performance software drivers, needed to ensure high throughput from software to hardware, is also a necessity. This engineer will work with the team to define the key interfaces and will develop the runtime stack and driver that manages the accelerator. This engineer will also work in pre-silicon environments (such as emulation) to shift-left Runtime Software Stack readiness and to develop validation content to checkout HW/Silicon features.

This is a fast-paced, intellectually challenging position, where you’ll work with thought-leaders in multiple technology areas. You’ll have high standards for yourself and everyone you work with, and you’ll be constantly looking for ways to improve our products' performance, quality and cost.

We’re changing an industry, and we want individuals who are ready for this challenge and want to reach beyond what is possible today.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- Experience in computer architecture
- Experience writing low level drivers

USA, TX, Austin - 143,700.00 - 194,400.00 USD annually

### 3.129 Senior ML Kernel Performance Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior ML Kernel Performance Engineer |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Toronto, Ontario, CAN |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-02 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10526701/senior-ml-kernel-performance-engineer |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon builds Neuron, the software development kit used to accelerate deep learning and GenAI workloads on Amazon’s custom machine learning accelerators, Inferentia and Trainium.

The Acceleration Kernel Library team is at the forefront of maximizing performance for Amazon's custom ML accelerators. Working at the hardware-software boundary, our engineers craft high-performance kernels for ML functions, ensuring every FLOP counts in delivering optimal performance for our customers' demanding workloads. We combine deep hardware knowledge with ML expertise to push the boundaries of what's possible in AI acceleration.

The Amazon Neuron SDK, developed by the Annapurna Labs team at Amazon, is the backbone for accelerating deep learning and GenAI workloads on Amazon's Inferentia and Trainium ML accelerators. This comprehensive toolkit includes an ML compiler, runtime, and application framework that seamlessly integrates with popular ML frameworks like PyTorch, enabling unparalleled ML inference and training performance.

As part of the broader Neuron Compiler organization, our team works across multiple technology layers - from frameworks and compilers to runtime and collectives. We not only optimize current performance but also contribute to future architecture designs, working closely with customers to enable their models and ensure optimal performance. This role offers a unique opportunity to work at the intersection of machine learning, high-performance computing, and distributed architectures, where you'll help shape the future of AI acceleration technology

This is an opportunity to work on cutting-edge products at the intersection of machine-learning, high-performance computing, and distributed architectures. You will architect and implement business-critical features, publish cutting-edge research, and mentor a brilliant team of experienced engineers. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. It is a very unique learning culture. The team works closely with customers on their model enablement, providing direct support and optimization expertise to ensure their machine learning workloads achieve optimal performance on Amazon's ML accelerators.

Explore the product and our history!
https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Key job responsibilities
Our kernel engineers collaborate across compiler, runtime, framework, and hardware teams to optimize machine learning workloads for our global customer base. Working at the intersection of software, hardware, and machine learning systems, you'll bring expertise in low-level optimization, system architecture, and ML model acceleration. In this role, you will:

\* Design and implement high-performance compute kernels for ML operations, leveraging the Neuron architecture and programming models
\* Analyze and optimize kernel-level performance across multiple generations of Neuron hardware
\* Conduct detailed performance analysis using profiling tools to identify and resolve bottlenecks
\* Implement compiler optimizations such as fusion, sharding, tiling, and scheduling
\* Work directly with customers to enable and optimize their ML models on AWS accelerators
\* Collaborate across teams to develop innovative kernel optimization techniques

A day in the life
As you design and code solutions to help our team drive efficiencies in software architecture, you’ll create metrics, implement automation and other improvements, and resolve the root cause of software defects. You’ll also:

Build high-impact solutions to deliver to our large customer base.

Participate in design discussions, code review, and communicate with internal and external stakeholders.

Work cross-functionally to help drive business decisions with your technical input.

Work in a startup-like development environment, where you’re always working on the most important stuff.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent
- \* Expertise in accelerator architectures for ML or HPC such as GPUs, CPUs, FPGAs, or custom architectures
- \* Experience with GPU kernel optimization and GPGPU computing such as CUDA, NKI, Triton, OpenCL, SYCL, or ROCm
- \* Demonstrated experience with NVIDIA PTX and/or AMD GPU ISA
- \* Experience developing high performance libraries for HPC applications
- \* Proficiency in low-level performance optimization for GPUs
- \* Experience with LLVM/MLIR backend development for GPUs
- \* Knowledge of ML frameworks (PyTorch, TensorFlow) and their GPU backends
- \* Experience with parallel programming and optimization techniques
- \* Understanding of GPU memory hierarchies and optimization strategies

The base salary range for this position is listed below. As a total compensation company, Amazon's package may include other elements such as sign-on payments and restricted stock units (RSUs). Final compensation will be determined based on factors including experience, qualifications, and location. Amazon offers comprehensive benefits including health insurance (medical, dental, vision, prescription, basic life & AD&D insurance), Registered Retirement Savings Plan (RRSP), Deferred Profit Sharing Plan (DPSP), paid time off, and other resources to improve health and well-being. We thank all applicants for their interest, however only those interviewed will be advised as to hiring status.

CAN, ON, Toronto - 150,700.00 - 251,700.00 CAD annually

### 3.130 Software Development Engineer, AI/ML, AWS Neuron, Model Inference

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, AI/ML, AWS Neuron, Model Inference |
| 팀/조직 | Annapurna Labs — AI/ML, AWS Neuron, Model Inference |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-12-12 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10627458/software-development-engineer-ai-ml-aws-neuron-model-inference |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon Web Services (AWS) builds AWS Neuron, the software development kit used to accelerate deep learning and GenAI workloads on Amazon’s custom machine learning accelerators, Inferentia and Trainium.

The AWS Neuron SDK, developed by the Annapurna Labs team at AWS, is the backbone for accelerating deep learning and GenAI workloads on Amazon's Inferentia and Trainium ML accelerators. This comprehensive toolkit includes an ML compiler, runtime, and application framework that seamlessly integrates with popular ML frameworks like PyTorch and JAX enabling unparalleled ML inference and training performance.

The Inference Enablement and Acceleration team is at the forefront of running a wide range of models and supporting novel architecture alongside maximizing their performance for AWS's custom ML accelerators. Working across the stack from PyTorch till the hardware-software boundary, our engineers build systematic infrastructure, innovate new methods and create high-performance kernels for ML functions, ensuring every compute unit is fine tuned for optimal performance for our customers' demanding workloads. We combine deep hardware knowledge with ML expertise to push the boundaries of what's possible in AI acceleration.

As part of the broader Neuron organization, our team works across multiple technology layers - from frameworks and kernels and collaborate with compiler to runtime and collectives. We not only optimize current performance but also contribute to future architecture designs, working closely with customers to enable their models and ensure optimal performance. This role offers a unique opportunity to work at the intersection of machine learning, high-performance computing, and distributed architectures, where you'll help shape the future of AI acceleration technology

You will architect and implement business critical features, and mentor a brilliant team of experienced engineers. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. It is a very unique learning culture. The team works closely with customers on their model enablement, providing direct support and optimization expertise to ensure their machine learning workloads achieve optimal performance on AWS ML accelerators. The team collaborates with open source ecosystems to provide seamless integration and bring peak performance at scale for customers and developers.

This role is responsible for development, enablement and performance tuning of a wide variety of LLM model families, including massive scale large language models like the Llama family, DeepSeek and beyond. The Inference Enablement and Acceleration team works side by side with compiler engineers and runtime engineers to create, build and tune distributed inference solutions with Trainium and Inferentia. Experience optimizing inference performance for both latency and throughput on such large models across the stack from system level optimizations through to Pytorch or JAX is a must have.

You can learn more about Neuron
https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Key job responsibilities
This role will help lead the efforts in building distributed inference support for Pytorch in the Neuron SDK. This role will tune these models to ensure highest performance and maximize the efficiency of them running on the customer AWS Trainium and Inferentia silicon and servers. Strong software development using Python, System level programming and ML knowledge are both critical to this role. Our engineers collaborate across compiler, runtime, framework, and hardware teams to optimize machine learning workloads for our global customer base. Working at the intersection of software, hardware, and machine learning systems, you'll bring expertise in low-level optimization, system architecture, and ML model acceleration. In this role, you will:

\* Design, develop, and optimize machine learning models and frameworks for deployment on custom ML hardware accelerators.
\* Participate in all stages of the ML system development lifecycle including distributed computing based architecture design, implementation, performance profiling, hardware-specific optimizations, testing and production deployment.
\* Build infrastructure to systematically analyze and onboard multiple models with diverse architecture.
\* Design and implement high-performance kernels and features for ML operations, leveraging the Neuron architecture and programming models
\* Analyze and optimize system-level performance across multiple generations of Neuron hardware
\* Conduct detailed performance analysis using profiling tools to identify and resolve bottlenecks
\* Implement optimizations such as fusion, sharding, tiling, and scheduling
\* Conduct comprehensive testing, including unit and end-to-end model testing with continuous deployment and releases through pipelines.
\* Work directly with customers to enable and optimize their ML models on AWS accelerators
\* Collaborate across teams to develop innovative optimization techniques

A day in the life
You will collaborate with a cross-functional team of applied scientists, system engineers, and product managers to deliver state-of-the-art inference capabilities for Generative AI applications. Your work will involve debugging performance issues, optimizing memory usage, and shaping the future of Neuron's inference stack across Amazon and the Open Source Community. As you design and code solutions to help our team drive efficiencies in software architecture, you’ll create metrics, implement automation and other improvements, and resolve the root cause of software defects.

You will also build high-impact solutions to deliver to our large customer base and participate in design discussions, code review, and communicate with internal and external stakeholders. You will work cross-functionally to help drive business decisions with your technical input. You will work in a startup-like development environment, where you’re always working on the most important initiative.

About the team
The Inference Enablement and Acceleration team fosters a builder’s culture where experimentation is encouraged, and impact is measurable. We emphasize collaboration, technical ownership, and continuous learning. Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future. Join us to solve some of the most interesting and impactful infrastructure challenges in AI/ML today.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.131 Software Development Engineer, Neuron Developer Experiences Team

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Development Engineer, Neuron Developer Experiences Team |
| 팀/조직 | Annapurna Labs — Neuron Developer Experiences Team |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-11-19 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10609666/software-development-engineer-neuron-developer-experiences-team |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Neuron is the complete software stack for the AWS Inferentia and Trainium cloud-scale machine learning accelerators and the Trn1 and Inf1 servers that use them.

As the Software Development Engineer for the Neuron Foundation Tools Team, you will be responsible for working alongside a team of engineers to develop and maintain high-performance monitoring and observability tools for machine learning applications and AI accelerators. You will work on design, development, and deployment of the Neuron Tools. You will contribute to our cluster observability platform for Trainium accelerators — building real-time telemetry collection, device health tracking, cross-node error correlation, and health trend visualization at fleet scale. This system gives customers full visibility into large-scale clusters, enabling them to detect and resolve issues before they impact workloads.

A day in the life
You will work with the executive leadership and other senior management and technical leaders to define product directions and deliver them to customers. We build massive-scale distributed training and inference solutions. This organization builds the full stack of software, servers and chips to accelerate at the highest scale.

About the team
Inclusive Team Culture

Here at Amazon, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance

Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

Mentorship & Career Growth

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge sharing and mentorship. We care about your career growth and strive to assign projects based on what will help each team member develop into a better-rounded professional and enable them to take on more complex tasks in the future.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.132 Software Engineer II - AI/ML, Neuron Inference, Inference

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Engineer II - AI/ML, Neuron Inference, Inference |
| 팀/조직 | Annapurna Labs — Neuron Inference, Inference |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-13 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10577933/software-engineer-ii-ai-ml-neuron-inference-inference |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon Web Services (AWS) builds the AWS Neuron SDK, the software development kit used to accelerate deep learning and GenAI workloads on AWS Trainium machine learning accelerators.

The Neuron Inference organization is at the forefront of optimizing inference performance for a wide range of ML models and model architectures on AWS's custom ML accelerators. We are working across the stack from PyTorch to the hardware-software boundary, our engineers build systematic infrastructure, develop high-performance kernels for ML functions, ensuring every compute unit is fine-tuned for optimal performance forour customers' demanding workloads. We combine deep hardware knowledge with ML expertise to push the boundaries of what's
possible in AI acceleration.

As part of the broader Neuron organization, our team works across multiple technology layers — from frameworks and kernels through to compiler, runtime, and collectives. We not only optimize performance on open weight models but also contribute to future architecture designs and work closely with customers to enable optimal performance on their models. This role offers a unique opportunity to work at the intersection of machine learning, high-performance computing, and distributed architectures, where you'll help shape the future of AI acceleration technology.

As a Software Engineer II - AI/ML, you will design and implement business-critical features and own the performance of models on AWS Trainium end to end. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. It is a very unique learning culture. The team works closely with customers on their model enablement, providing direct support and optimization expertise to ensure their machine learning workloads achieve optimal performance on AWS ML accelerators. The team also collaborates with open source ecosystems to provide seamless integration and bring peak performance at scale for customers and developers.

This role is responsible for development, enablement, and performance tuning of a wide variety of LLM model families, including massive-scale large language models like the GLM, GPT-OSS, Kimi, and beyond. The Model Enablement team works side by side with compiler engineers and runtime engineers to create, build, and tune distributed inference solutions with AWS Trainium.

You can learn more about Neuron:

\* https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
\* https://aws.amazon.com/machine-learning/neuron/
\* https://github.com/aws/aws-neuron-sdk
\* https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-successAre you passionate about building software that operates at massive scale and directly impacts millions of customers? As a Software Development Engineer II at Amazon, you will design, build, and maintain systems that solve complex problems while delivering meaningful results. You will contribute across the full software development lifecycle — from working backwards from customer needs to designing, implementing, testing, deploying, and operating production software. This role offers the opportunity to tackle challenging technical problems, collaborate with talented engineers, and grow your skills while making a real impact. If you are a curious, self-motivated engineer who thrives on turning ambiguity into clarity and shipping high-quality code, we want to hear from you.

Key job responsibilities
This role contributes to building distributed inference support for PyTorch in the Neuron SDK, and tunes models to ensure the highest performance and maximize efficiency running on AWS Trainium. Strong software development in Python, system-level programming, and ML knowledge are all critical to this role. Our engineers collaborate across compiler, runtime, framework, and hardware teams to optimize machine learning workloads for our global customer base. Working at the intersection of software, hardware, and machine learning systems, you'll bring expertise in low-level optimization, system architecture, and ML model acceleration. In this role, you will:

\* Design, develop, and optimize machine learning models and frameworks for deployment on custom ML hardware accelerators.
\* Participate in all stages of the ML system development lifecycle, including distributed-computing-based architecture design, implementation, performance profiling, hardware-specific optimizations, testing, and production deployment.
\* Build infrastructure to systematically analyze and onboard multiple models with diverse architectures.
\* Understand and produce NKI (Neuron Kernel Interface) kernels, and design and implement high-performance kernels and features for ML operations, leveraging the Neuron architecture and programming models.
\* Analyze and optimize system-level performance across multiple generations of Neuron hardware, using knowledge of the underlying Trainium hardware architecture to guide optimization decisions.
\* Conduct detailed performance analysis using profiling tools to identify and resolve bottlenecks.
\* Implement optimizations such as fusion, sharding, tiling, and scheduling.
\* Conduct comprehensive testing, including unit and end-to-end model testing with continuous deployment and releases through pipelines.
\* Work directly with customers to enable and optimize their ML models on AWS accelerators.
\* Collaborate across teams to develop innovative optimization techniques, and share proposals, findings, and learnings with internal developers and external customers via high-quality designs and documentation.

A day in the life
You will collaborate with a cross-functional team of applied scientists, systems engineers, and product managers to deliver state-of-the-art inference capabilities for Generative AI applications. Your work will involve debugging performance issues, optimizing memory usage, and contributing to the future of Neuron's inference stack across Amazon and the Open Source Community. As you design and code solutions to help our team drive efficiencies in software architecture, you'll create metrics, implement automation and other improvements, and resolve the root cause of software defects.

You will also build high-impact solutions to deliver to our large customer base and participate in design discussions and code reviews, and communicate with internal and external stakeholders. You will work cross-functionally to help drive business decisions with your technical input. You will work in a startup-like development environment, where you're always working on the most important initiative.You will start your day reviewing operational metrics and addressing any alerts from the systems you own. From there, you might dive into designing a new feature, writing and reviewing code, or pairing with a teammate to debug a tricky issue. You will participate in design discussions, contribute to sprint planning, and document your systems so that others can learn from and extend your work. Expect regular collaboration with product and engineering partners as you shape solutions that serve customers at scale.

About the team
The Model Enablement team fosters a builder's culture where experimentation is encouraged and impact is measurable. We emphasize collaboration, technical ownership, and continuous learning. Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we're building an environment that celebrates knowledge sharing and mentorship. We care about your career growth and strive to assign projects that help our team members develop their engineering expertise so they feel empowered to take on more complex tasks in the future. Join us to solve some of the most interesting and impactful infrastructure challenges in AI/ML today.Our team builds and operates software that powers key experiences for Amazon customers. We value technical excellence, collaboration, and a commitment to continuous improvement. Every engineer on the team has a voice in shaping our technical direction and the opportunity to mentor others. We are focused on building reliable, scalable systems while creating an inclusive environment where engineers at all levels can learn, grow, and do their best work. If you want to solve meaningful problems alongside a supportive and motivated group of engineers, this is the place for you.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Knowledge of Python and/or C++ programming
- 3+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- Experience debugging, profiling, and implementing best software engineering practices in large-scale systems
- Strong understanding of system performance, memory management, and parallel computing principles.

##### Preferred Qualifications

- Experience with machine learning and LLM fundamentals
- Knowledge of machine learning model architecture and inference
- Experience with performant ML kernel development eg. CUDA, Triton or FlashInfer, etc.
- Knowledge of syntax and tile-level semantics similar to Triton
- Experience with vLLM, SGLang, TensorRT or similar platforms in production environments
- Experience with PyTorch, JIT compilation, and AOT tracing

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.133 Software Engineer II - AI/ML, Neuron Inference, Neuron Inference

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Engineer II - AI/ML, Neuron Inference, Neuron Inference |
| 팀/조직 | Annapurna Labs — Neuron Inference, Neuron Inference |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-30 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10588736/software-engineer-ii-ai-ml-neuron-inference-neuron-inference |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon Web Services (AWS) builds the AWS Neuron SDK, the software development kit used to accelerate deep learning and GenAI workloads on AWS Trainium machine learning accelerators.

The Neuron Inference organization is at the forefront of optimizing inference performance for a wide range of ML models and model architectures on AWS's custom ML accelerators. We are working across the stack from PyTorch to the hardware-software boundary, our engineers build systematic infrastructure, develop high-performance kernels for ML functions, ensuring every compute unit is fine-tuned for optimal performance for our customers' demanding workloads. We combine deep hardware knowledge with ML expertise to push the boundaries of what's possible in AI acceleration.

As part of the broader Neuron organization, our team works across multiple technology layers — from frameworks and kernels through to compiler, runtime, and collectives. We not only optimize performance on open weight models but also contribute to future architecture designs and work closely with customers to enable optimal performance on their models. This role offers a unique opportunity to work at the intersection of machine learning, high-performance computing, and distributed architectures, where you'll help shape the future of AI acceleration technology.

As a Software Engineer II - AI/ML, you will design and implement business-critical features and own the performance of models on AWS Trainium end to end. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. It is a very unique learning culture. The team works closely with customers on their model enablement, providing direct support and optimization expertise to ensure their machine learning workloads achieve optimal performance on AWS ML accelerators. The team also collaborates with open source ecosystems to provide seamless integration and bring peak performance at scale for customers and developers.

This role is responsible for development, enablement, and performance tuning of a wide variety of LLM model families, including massive-scale large language models like the GLM, GPT-OSS, Kimi, and beyond. The Model Enablement team works side by side with compiler engineers and runtime engineers to create, build, and tune distributed inference solutions with AWS Trainium.

You can learn more about Neuron:

\* https://awsdocs-neuron.readthedocs-hosted.com/en/latest/compiler/index.html
\* https://aws.amazon.com/machine-learning/neuron/
\* https://github.com/aws/aws-neuron-sdk
\* https://github.com/vllm-project/vllm-neuron
\* https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Are you passionate about building software that operates at massive scale and directly impacts millions of customers? As a Software Development Engineer II at Amazon, you will design, build, and maintain systems that solve complex problems while delivering meaningful results. You will contribute across the full software development lifecycle — from working backwards from customer needs to designing, implementing, testing, deploying, and operating production software. This role offers the opportunity to tackle challenging technical problems, collaborate with talented engineers, and grow your skills while making a real impact. If you are a curious, self-motivated engineer who thrives on turning ambiguity into clarity and shipping high-quality code, we want to hear from you.

Key job responsibilities
This role contributes to building distributed inference support for PyTorch in the Neuron SDK, and tunes models to ensure the highest performance and maximize efficiency running on AWS Trainium. Strong software development in Python, system-level programming, and ML knowledge are all critical to this role. Our engineers collaborate across compiler, runtime, framework, and hardware teams to optimize machine learning workloads for our global customer base. Working at the intersection of software, hardware, and machine learning systems, you'll bring expertise in low-level optimization, system architecture, and ML model acceleration. In this role, you will:

\* Design, develop, and optimize machine learning models and frameworks for deployment on custom ML hardware accelerators.
\* Participate in all stages of the ML system development lifecycle, including distributed-computing-based architecture design, implementation, performance profiling, hardware-specific optimizations, testing, and production deployment.
\* Build infrastructure to systematically analyze and onboard multiple models with diverse architectures.
\* Understand and produce NKI (Neuron Kernel Interface) kernels, and design and implement high-performance kernels and features for ML operations, leveraging the Neuron architecture and programming models.
\* Analyze and optimize system-level performance across multiple generations of Neuron hardware, using knowledge of the underlying Trainium hardware architecture to guide optimization decisions.
\* Conduct detailed performance analysis using profiling tools to identify and resolve bottlenecks.
\* Implement optimizations such as fusion, sharding, tiling, and scheduling.
\* Conduct comprehensive testing, including unit and end-to-end model testing with continuous deployment and releases through pipelines.
\* Work directly with customers to enable and optimize their ML models on AWS accelerators.
\* Collaborate across teams to develop innovative optimization techniques, and share proposals, findings, and learnings with internal developers and external customers via high-quality designs and documentation.

A day in the life
You will collaborate with a cross-functional team of applied scientists, systems engineers, and product managers to deliver state-of-the-art inference capabilities for Generative AI applications. Your work will involve debugging performance issues, optimizing memory usage, and contributing to the future of Neuron's inference stack across Amazon and the Open Source Community. As you design and code solutions to help our team drive efficiencies in software architecture, you'll create metrics, implement automation and other improvements, and resolve the root cause of software defects.

You will also build high-impact solutions to deliver to our large customer base and participate in design discussions and code reviews, and communicate with internal and external stakeholders. You will work cross-functionally to help drive business decisions with your technical input. You will work in a startup-like development environment, where you're always working on the most important initiative.You will start your day reviewing operational metrics and addressing any alerts from the systems you own. From there, you might dive into designing a new feature, writing and reviewing code, or pairing with a teammate to debug a tricky issue. You will participate in design discussions, contribute to sprint planning, and document your systems so that others can learn from and extend your work. Expect regular collaboration with product and engineering partners as you shape solutions that serve customers at scale.

About the team
The Model Enablement team fosters a builder's culture where experimentation is encouraged and impact is measurable. We emphasize collaboration, technical ownership, and continuous learning. Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we're building an environment that celebrates knowledge sharing and mentorship. We care about your career growth and strive to assign projects that help our team members develop their engineering expertise so they feel empowered to take on more complex tasks in the future. Join us to solve some of the most interesting and impactful infrastructure challenges in AI/ML today.Our team builds and operates software that powers key experiences for Amazon customers. We value technical excellence, collaboration, and a commitment to continuous improvement. Every engineer on the team has a voice in shaping our technical direction and the opportunity to mentor others. We are focused on building reliable, scalable systems while creating an inclusive environment where engineers at all levels can learn, grow, and do their best work. If you want to solve meaningful problems alongside a supportive and motivated group of engineers, this is the place for you.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Knowledge of Python and/or C++ programming

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience with Machine Learning and Large Language Model fundamentals, including architecture, training/inference lifecycles, and optimization of model execution
- Knowledge of machine learning model architecture and inference
- Experience with CUDA kernels or ML/low-level kernels
- Knowledge of syntax and tile-level semantics similar to Triton
- Experience with vLLM, SGLang, TensorRT or similar platforms in production environments
- Experience with PyTorch, JIT compilation, and AOT tracing

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.134 Software Engineer- AI/ML, Amazon Neuron Training

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Engineer- AI/ML, Amazon Neuron Training |
| 팀/조직 | Annapurna Labs — Amazon Neuron Training |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 2+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-06 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10570613/software-engineer-ai-ml-amazon-neuron-training |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon Web Services (AWS) builds AWS Neuron, the software development kit used to accelerate deep learning and GenAI workloads on AWS Trainium, Amazon's custom machine learning accelerator. Neuron includes an ML compiler, runtime, collectives library, and application framework that integrate with PyTorch and JAX, so customers can train frontier-scale models on Trainium without rewriting their stack.

The Distributed Training team enables the training of a wide range of models, from large-scale pretraining through post-training and reinforcement learning, on AWS's custom ML accelerators. As more customer workloads shift toward RLHF, PPO/GRPO, and other fine-tuning methods, we are building the distributed training infrastructure, parallelism techniques, numerics, and high-performance kernels that these methods depend on. As part of the broader Neuron organization, we work across frameworks, kernels, compiler, runtime, and collectives — a true hardware and software co-design in practice. We not only optimize current performance but also contribute to future architecture designs, since the gaps we characterize today become requirements for the next generation of Trainium.

We are looking for software engineers to help build and fine tune these distributed training solutions. This role offers a rare opportunity to work at the intersection of machine learning, high-performance computing, and distributed systems, where you will help shape the direction of AI acceleration technology.

Key job responsibilities
You’ll implement and tune components of our distributed training stack for large-scale training, post-training, and reinforcement learning workloads on the latest Trainium instances, working across PyTorch and the Neuron software stack. You'll contribute to parallelism strategies such as data, tensor, and pipeline parallelism and apply reduced-precision formats under the guidance of senior team members. You'll profile workloads to help determine whether a bottleneck sits in compute, memory, collectives, or host overhead, and work with compiler, runtime, and collectives engineers to help land the fix. You'll build and maintain internal tooling, benchmarks, and tests that keep the team's performance work reproducible, and take on increasing ownership as you grow in the role.

About the team
Inclusive Team Culture
Here at Amazon, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

##### Basic Qualifications

- Bachelor's degree or above in computer science or equivalent
- 2+ years of designing or architecting (design patterns, reliability and scaling) of new and existing systems experience
- 3+ years of experience with full software development life cycle in production
- 3+ years of experience with at least one programming language such as Python, C/C++, or a similar language
- Familiarity with LLM/transformer fundamentals such as attention mechanisms, autoregressive decoding, KV-cache behavior, and various forms of parallelism

##### Preferred Qualifications

- Master's degree or above in computer science or equivalent
- Experience in developing and deploying LLMs in production on GPUs, Neuron, TPU or other AI acceleration hardware, or experience in computer architecture
- Experience with ML frameworks such as Pytorch/Jax, Distributed libraries and Frameworks, RL frameworks or End-to-end Model Training
- Experience with performance engineering: workload profiling, characterization (compute bound, memory bound, network bound), and optimization
- Experience with open source projects

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually

### 3.135 Software Engineer-AI/ML, Inference Team - AWS Neuron

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Software Engineer-AI/ML, Inference Team - AWS Neuron |
| 팀/조직 | Annapurna Labs — Inference Team - AWS Neuron |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-06 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10569950/software-engineer-ai-ml-inference-team-aws-neuron |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Neuron is the complete software stack for AWS Inferentia and Trainium — AWS purpose-built accelerators for cloud-scale machine learning. Join the Machine Learning Inference Applications team to build the serving technology that lets customers run large-scale model inference fast and efficiently on Neuron chips.

As an engineer on this team, you'll work on core serving technologies within open-source frameworks such as vLLM and SGLang, optimizing model serving performance on Neuron and broadening the range of models we support out of the box. Your work directly accelerates how quickly new models are enabled, shipped, and delivered to customers.

Key job responsibilities
- Contribute core serving features to open-source inference frameworks such as vLLM and SGLang — implementing and upstreaming support for continuous batching, paged attention, quantization, and distributed inference on Neuron.

- Broaden the range of models supported out of the box, and build tooling and automation that shortens the path from a new model to a production-ready deployment.

- Improve model development and shipping velocity by reducing enablement time for new models and strengthening the test, benchmarking, and release workflows the team relies on.

- Collaborate with model development, performance, compiler, and runtime engineers to deliver end-to-end model performance — production-ready accuracy, scalability, and efficiency across a broad range of models and customer workloads.

- Apply strong engineering practices — code reviews, testing, and operational excellence — to ship reliable, high-performance inference that customers depend on.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 3+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 2+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Knowledge of Machine Learning and LLM fundamentals, including transformer architecture, training/inference lifecycles, and optimization techniques

##### Preferred Qualifications

- Experience in debugging, profiling, and implementing software engineering best practices in large-scale systems
- Experience in developing and deploying LLMs in production on GPUs, Neuron, TPU or other AI acceleration hardware
- Experience with Machine Learning and Large Language Model fundamentals, including architecture, training/inference lifecycles, and optimization of model execution
- Experience with vLLM, SGLang, TensorRT or similar platforms in production environments, or experience with Machine Learning and Large Language Model fundamentals, including architecture, training/inference lifecycles, and optimization of model execution
- Kernel development experience (e.g., CUDA, Triton)

USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.136 Sr. ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. ML Kernel Performance Engineer, AWS Neuron, Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Neuron, Annapurna Labs |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-01 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10523913/sr-ml-kernel-performance-engineer-aws-neuron-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon Web Services (AWS) builds AWS Neuron, the software development kit used to accelerate deep learning and GenAI workloads on Amazon’s custom machine learning accelerators, Inferentia and Trainium.

The Acceleration Kernel Library team is at the forefront of maximizing performance for AWS's custom ML accelerators. Working at the hardware-software boundary, our engineers craft high-performance kernels for ML functions, ensuring every FLOP counts in delivering optimal performance for our customers' demanding workloads. We combine deep hardware knowledge with ML expertise to push the boundaries of what's possible in AI acceleration.

The AWS Neuron SDK, developed by the Annapurna Labs team at AWS, is the backbone for accelerating deep learning and GenAI workloads on Amazon's Inferentia and Trainium ML accelerators. This comprehensive toolkit includes an ML compiler, runtime, and application framework that seamlessly integrates with popular ML frameworks like PyTorch, enabling unparalleled ML inference and training performance.

As part of the broader Neuron Compiler organization, our team works across multiple technology layers - from frameworks and compilers to runtime and collectives. We not only optimize current performance but also contribute to future architecture designs, working closely with customers to enable their models and ensure optimal performance. This role offers a unique opportunity to work at the intersection of machine learning, high-performance computing, and distributed architectures, where you'll help shape the future of AI acceleration technology

This is an opportunity to work on cutting-edge products at the intersection of machine-learning, high-performance computing, and distributed architectures. You will architect and implement business-critical features, publish cutting-edge research, and mentor a brilliant team of experienced engineers. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. It is a very unique learning culture. The team works closely with customers on their model enablement, providing direct support and optimization expertise to ensure their machine learning workloads achieve optimal performance on AWS ML accelerators.

Explore the product and our history!
https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Key job responsibilities
Our kernel engineers collaborate across compiler, runtime, framework, and hardware teams to optimize machine learning workloads for our global customer base. Working at the intersection of software, hardware, and machine learning systems, you'll bring expertise in low-level optimization, system architecture, and ML model acceleration. In this role, you will:

\* Design and implement high-performance compute kernels for ML operations, leveraging the Neuron architecture and programming models
\* Analyze and optimize kernel-level performance across multiple generations of Neuron hardware
\* Conduct detailed performance analysis using profiling tools to identify and resolve bottlenecks
\* Implement compiler optimizations such as fusion, sharding, tiling, and scheduling
\* Work directly with customers to enable and optimize their ML models on AWS accelerators
\* Collaborate across teams to develop innovative kernel optimization techniques

About the team
Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Inclusive Team Culture
Here at Amazon, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- 6+ years of full software development experience
- Expertise in accelerator architectures for ML or HPC such as GPUs, CPUs, FPGAs, or custom architectures
- Experience with GPU kernel optimization and GPGPU computing such as CUDA, NKI, Triton, OpenCL, SYCL, or ROCm
- Demonstrated experience with NVIDIA PTX and/or AMD GPU ISA
- Experience developing high performance libraries for HPC applications
- Proficiency in low-level performance optimization for GPUs
- Experience with LLVM/MLIR backend development for GPUs
- Knowledge of ML frameworks (PyTorch, TensorFlow) and their GPU backends
- Experience with parallel programming and optimization techniques
- Understanding of GPU memory hierarchies and optimization strategies

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.137 Sr. Software Development Engineer, AI/ML, AWS Neuron, Model Inference

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer, AI/ML, AWS Neuron, Model Inference |
| 팀/조직 | Annapurna Labs — AI/ML, AWS Neuron, Model Inference |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-22 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10555758/sr-software-development-engineer-ai-ml-aws-neuron-model-inference |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon builds AWS Neuron, the software development kit used to accelerate deep learning and GenAI workloads on Amazon’s custom machine learning accelerators, Inferentia and Trainium.

The AWS Neuron SDK, developed by the Annapurna Labs team at AWS, is the backbone for accelerating deep learning and GenAI workloads on Amazon's Inferentia and Trainium ML accelerators. This comprehensive toolkit includes an ML compiler, runtime, and application framework that seamlessly integrates with popular ML frameworks like PyTorch and JAX enabling unparalleled ML inference and training performance.

The High-Performance Inference Systems & Acceleration team is at the forefront of running a wide range of models and supporting novel architecture alongside maximizing their performance for AWS's custom ML accelerators. Working across the stack from PyTorch till the hardware-software boundary, our engineers build systematic infrastructure, innovate new methods and create high-performance kernels for ML functions, ensuring every compute unit is fine tuned for optimal performance for our customers' demanding workloads. We combine deep hardware knowledge with ML expertise to push the boundaries of what's possible in AI acceleration.

As part of the broader Neuron organization, our team works across multiple technology layers - from frameworks and kernels and collaborate with compiler to runtime and collectives. We not only optimize current performance but also contribute to future architecture designs, working closely with customers to enable their models and ensure optimal performance. This role offers a unique opportunity to work at the intersection of machine learning, high-performance computing, and distributed architectures, where you'll help shape the future of AI acceleration technology

You will architect and implement business critical features, and mentor a brilliant team of experienced engineers. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. It is a very unique learning culture. The team works closely with customers on their model enablement, providing direct support and optimization expertise to ensure their machine learning workloads achieve optimal performance on AWS ML accelerators. The team collaborates with open source ecosystems to provide seamless integration and bring peak performance at scale for customers and developers.

This role is responsible for development, enablement and performance tuning of a wide variety of LLM model families, including massive scale large language models like the Llama family, DeepSeek and beyond. The High-Performance Inference Systems & Acceleration team works side by side with compiler engineers and runtime engineers to create, build and tune distributed inference solutions with Trainium and Inferentia. Experience optimizing inference performance for both latency and throughput on such large models across the stack from system level optimizations through to Pytorch or JAX is a must have.

You can learn more about Neuron
https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Key job responsibilities
This role will help lead the efforts in building distributed inference support for Pytorch in the Neuron SDK. This role will tune these models to ensure highest performance and maximize the efficiency of them running on the customer AWS Trainium and Inferentia silicon and servers. Strong software development using Python, System level programming and ML knowledge are both critical to this role. Our engineers collaborate across compiler, runtime, framework, and hardware teams to optimize machine learning workloads for our global customer base. Working at the intersection of software, hardware, and machine learning systems, you'll bring expertise in low-level optimization, system architecture, and ML model acceleration. In this role, you will:

- Design, develop, and optimize machine learning models and frameworks for deployment on custom ML hardware accelerators.
- Participate in all stages of the ML system development lifecycle including distributed computing based architecture design, implementation, performance profiling, hardware-specific optimizations, testing and production deployment.
- Build infrastructure to systematically analyze and onboard multiple models with diverse architecture.
- Design and implement high-performance kernels and features for ML operations, leveraging the Neuron architecture and programming models
- Analyze and optimize system-level performance across multiple generations of Neuron hardware
- Conduct detailed performance analysis using profiling tools to identify and resolve bottlenecks
- Implement optimizations such as fusion, sharding, tiling, and scheduling
- Conduct comprehensive testing, including unit and end-to-end model testing with continuous deployment and releases through pipelines.
- Work directly with customers to enable and optimize their ML models on AWS accelerators
- Collaborate across teams to develop innovative optimization techniques

A day in the life
You will collaborate with a cross-functional team of applied scientists, system engineers, and product managers to deliver state-of-the-art inference capabilities for Generative AI applications. Your work will involve debugging performance issues, optimizing memory usage, and shaping the future of Neuron's inference stack across Amazon and the Open Source Community. As you design and code solutions to help our team drive efficiencies in software architecture, you’ll create metrics, implement automation and other improvements, and resolve the root cause of software defects.

You will also build high-impact solutions to deliver to our large customer base and participate in design discussions, code review, and communicate with internal and external stakeholders. You will work cross-functionally to help drive business decisions with your technical input. You will work in a startup-like development environment, where you’re always working on the most important initiative.

About the team
The High-Performance Inference Systems & Acceleration team fosters a builder’s culture where experimentation is encouraged, and impact is measurable. We emphasize collaboration, technical ownership, and continuous learning. Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future. Join us to solve some of the most interesting and impactful infrastructure challenges in AI/ML today.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- Fundamentals of Machine learning and LLMs, their architecture, training and inference lifecycles along with work experience on some optimizations for improving the model execution.
- Software development experience in C++, Python (experience in at least one language is required).
- Strong understanding of system performance, memory management, and parallel computing principles.
- Deep understanding of computer architecture, operation systems level software and working knowledge of parallel computing.
- Proficiency in debugging, profiling, and implementing best software engineering practices in large-scale systems.

##### Preferred Qualifications

- Master's degree in computer science or equivalent
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Familiarity with PyTorch, JIT compilation, and AOT tracing.
- Familiarity with CUDA kernels or equivalent ML or low-level kernels
- Candidates with performant kernel development such as CUTLASS, FlashInfer etc., would be well suited.
- Familiar with syntax and tile-level semantics similar to Triton.
- Experience with online/offline inference serving with vLLM, SGLang, TensorRT or similar platforms in production environments.

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.138 Sr. Software Development Engineer, Inference Team - AWS Neuron

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer, Inference Team - AWS Neuron |
| 팀/조직 | Annapurna Labs — Inference Team - AWS Neuron |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-12 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10538171/sr-software-development-engineer-inference-team-aws-neuron |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Neuron is the complete software stack for AWS Inferentia and Trainium, AWS purpose-built accelerators for cloud-scale machine learning. This senior software engineering role is part of the Machine Learning Inference Applications team and focuses on delivering high-performance model inference solutions for customer workloads running on Inferentia- and Trainium-powered instances.

The engineer will lead the development of core serving technologies within open-source frameworks (such as vLLM and SGLang) to enable customers to serve large-scale inference efficiently on AWS Neuron. The engineer will also drive excellence in inference framework optimization and engineering best practices.

The engineer will work closely with model development engineers, performance engineers, compiler engineers, and runtime engineers to ensure end-to-end model performance and deliver production-ready accuracy, scalability, and efficiency across a broad range of models and customer use cases.

Key job responsibilities
The engineer will lead the customization and optimization of open-source inference frameworks (vLLM, SGLang) on AWS Neuron—including core framework logic such as scheduling and model execution—applying state-of-the-art techniques in kernel development, parallel computation, distributed KV cache, speculative decoding, and systems engineering to deliver best-in-class LLM serving performance.

The engineer will also influence the team's technical roadmap by evaluating emerging inference research and translating it into production-ready features, and raise the bar through design leadership and mentorship. This role requires close collaboration across model development, compiler, runtime, and performance engineering teams.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Fundamentals of Machine learning models, their architecture, training and inference lifecycles along with work experience on some optimizations for improving the model performance.

##### Preferred Qualifications

- Bachelor's degree in computer science or equivalent
- Hands-on experience with PyTorch or JAX, preferably involving developing and deploying LLMs in production on GPUs, AWS Neuron, TPUs, or other AI accelerator hardware
- Experience extending or contributing to inference frameworks such as vLLM or SGLang
- Kernel development experience (e.g., CUDA, Triton)

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.139 Sr. Software Development Engineer, Neuron Explorer

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Development Engineer, Neuron Explorer |
| 팀/조직 | Annapurna Labs — Neuron Explorer |
| 근무지 | Toronto, Ontario, CAN |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-22 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10586993/sr-software-development-engineer-neuron-explorer |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

AWS Neuron is the complete software stack for the AWS Trainium and Inferentia cloud-scale machine learning accelerators and the Trn3/Trn2/Trn1 and Inf2/Inf1 servers that use them. This role is for a Sr. Software Development Engineer on the Developer Experiences (DevEx) team within AWS Neuron, based in Toronto.

The Neuron Explorer team makes AWS Trainium performance visible. We own Neuron Explorer, the tool for profiling, debugging, and optimizing machine learning workloads on Trainium and Inferentia. We build profiling, debugging, and analysis tools that let engineers see how efficiently models and kernels use the hardware, pinpoint bottlenecks, and decide what to optimize next. Neuron Explorer traces execution from source code down to hardware operations across both single-node and distributed applications. Our goal is to cut through complex execution data so customers can optimize faster and reach higher performance on Trainium.

As a Sr. Software Development Engineer for the Neuron Explorer team, you will design, build, and operate the full stack behind Neuron Explorer — from low-level performance data collection and analysis engines to interactive visualizations and developer workflows. You will own features end to end, spanning the backend processing pipeline, the web UI, and the CLI, and you will help push our AI-powered recommendation and analysis capabilities that automatically surface bottlenecks and guide optimization.

Key job responsibilities
- Design and build performance data collection pipelines and analysis engines that transform raw hardware execution data into actionable insights for Neuron Explorer users.
- Develop interactive visualizations and developer workflows that make complex profiling data understandable, helping customers pinpoint bottlenecks across single-node and distributed training workloads.
- Own features end to end across the full software development lifecycle — from scoping and design through implementation, testing, deployment, and operations — ensuring reliability and maintainability.
- Collaborate with compiler, runtime, and chip architecture teams to surface the right performance information so internal and external customers can optimize AI workloads on Trainium and Inferentia hardware.
- Evaluate and integrate generative AI capabilities into Neuron Explorer's recommendation engine, building features that automatically identify optimization opportunities and guide customers toward higher performance.

A day in the life
You will work across the backend processing pipeline, the web UI, and the CLI that make up Neuron Explorer, partnering with compiler, runtime, and chip architecture teams to expose the data customers need to optimize their models. You will work with senior technical leaders and management to define product direction and deliver it to customers, including teams bringing massive-scale multi-modal large language models to peak performance on Trainium. We build the full stack of software, servers, and chips to accelerate machine learning at the highest scale.

About the team
Inclusive Team Culture

Here at Amazon, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences.

Work/Life Balance

Our team puts a high value on work-life balance. It isn't about how many hours you spend at home or at work; it's about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- Experience as a mentor, tech lead or leading an engineering team
- Bachelor's degree in computer science or equivalent

##### Preferred Qualifications

- Experience with Machine Learning and Large Language Model fundamentals, including architecture, training/inference lifecycles, and optimization of model execution
- Experience in developing and deploying LLMs in production on GPUs, Neuron, TPU or other AI acceleration hardware
- Experience with PyTorch, JIT compilation, and AOT tracing
- 6+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience

The base salary range for this position is listed below. As a total compensation company, Amazon's package may include other elements such as sign-on payments and restricted stock units (RSUs). Final compensation will be determined based on factors including experience, qualifications, and location. Amazon offers comprehensive benefits including health insurance (medical, dental, vision, prescription, basic life & AD&D insurance), Registered Retirement Savings Plan (RRSP), Deferred Profit Sharing Plan (DPSP), paid time off, and other resources to improve health and well-being. We thank all applicants for their interest, however only those interviewed will be advised as to hiring status.

CAN, ON, Toronto - 150,700.00 - 251,700.00 CAD annually

### 3.140 Sr. Software Engineer- AI/ML, AWS Neuron Distributed Training

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Engineer- AI/ML, AWS Neuron Distributed Training |
| 팀/조직 | Annapurna Labs — AWS Neuron Distributed Training |
| 근무지 | Seattle, Washington, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-12-01 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10609943/sr-software-engineer-ai-ml-aws-neuron-distributed-training |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Annapurna Labs designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

AWS Neuron is the complete software stack for the AWS Trainium (Trn1/Trn2) and Inferentia (Inf1/Inf2) our cloud-scale Machine Learning accelerators. This role is for a Senior Machine Learning Engineer in the Distribute Training team for AWS Neuron, responsible for development, enablement and performance tuning of a wide variety of ML model families, including massive-scale Large Language Models (LLM) such as GPT-OSS, Quen and Llama, as well as Stable Diffusion, Vision Transformers (ViT) and many more.

The ML Distributed Training team works side by side with chip architects, compiler engineers and runtime engineers to create, build and tune distributed training solutions with Trainium instances. Experience with training these large models using Pythorch is a must. Distributed training with awareness of strategies like FSDP (Fully-Sharded Data Parallel), PP, Context parallel. Distributed training libraries like torchtitan, torchtune , HF RL , DeepSeek etc are central to this and extending all of this for the Neuron based system is key focussing on enabling large scale training. Experience is post-training strategies like DPO/PPO/HF torch-tune will additional strength and aligns with team success.

Key job responsibilities

You will lead efforts to build distributed training support into PyTorch, the Neuron compiler, and runtime stacks. You will enable distribute training strategies as well as use them to optimize models to achieve peak performance and maximize efficiency on AWS custom silicon, including Trainium servers. Strong software development skills, the ability to deep dive, work effectively within cross-functional teams, and a solid foundation in Machine Learning are critical for success in this role.

About the team
Annapurna Labs was a startup company acquired by AWS in 2015, and is now fully integrated. If AWS is an infrastructure company, then think Annapurna Labs as the infrastructure provider of AWS. Our org covers multiple disciplines including silicon engineering, hardware design and verification, software, and operations. AWS Nitro, ENA, EFA, Graviton and F1 EC2 Instances, AWS Neuron, Inferentia and Trainium ML Accelerators, and in storage with scalable NVMe, are some of the products we have delivered, over the last few years.

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Inclusive Team Culture
Here at Amazon , it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Bachelor's degree in computer science or equivalent
- Experience in machine learning, large scale training with LLMs and expertise in Pytorch.

##### Preferred Qualifications

- Master's degree in computer science or equivalent
- Experience in computer architecture
- Previous software engineering expertise with Pytorch/Jax/Tensorflow, Distributed libraries and Frameworks, End-to-end Model Training.

USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.141 Sr. Software Engineer- AI/ML, AWS Neuron Distributed Training

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Engineer- AI/ML, AWS Neuron Distributed Training |
| 팀/조직 | Annapurna Labs — AWS Neuron Distributed Training |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-22 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10556379/sr-software-engineer-ai-ml-aws-neuron-distributed-training |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon builds AWS Neuron, the software development kit used to accelerate deep learning and GenAI workloads on AWS Trainium, Amazon's custom machine learning accelerator. Neuron includes an ML compiler, runtime, collectives library, and application framework that integrate with PyTorch and JAX, so customers can train frontier-scale models on Trainium without rewriting their stack.

The Distributed Training team is at the forefront of training a wide range of models on AWS's custom ML accelerators, supporting novel architectures while maximizing their training performance. Working across the stack from PyTorch and JAX down to the hardware and software boundary, our engineers build the infrastructure that large-scale training depends on, develop new parallelism and numerics techniques, and tune high-performance kernels for the operations that dominate a training step, so every compute unit is doing useful work on our customers' most demanding workloads. We combine deep hardware knowledge with ML expertise to push the limits of training efficiency at scale.

As part of the broader Neuron organization, our team works across multiple technology layers, from frameworks and kernels through to the compiler, runtime, and collectives teams. This is hardware and software co-design in practice. A single throughput gap rarely sits in one layer, so tracing it means following the problem across the stack, deciding where the fix belongs, and working with the team that owns that layer to land it. We not only optimize current performance but also contribute to future architecture designs, since the gaps we characterize today become requirements for the next generation of Trainium. We work closely with customers to enable their models and ensure they train efficiently. This role offers a rare opportunity to work at the intersection of machine learning, high-performance computing, and distributed systems, where you will help shape the direction of AI acceleration technology.

You will architect and implement business critical features, and mentor a team of experienced engineers. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We are inventing. We are experimenting. It is a genuinely unique learning culture. The team works directly with customers on model enablement, providing hands-on support and optimization expertise so their training workloads reach the performance they need on AWS ML accelerators. We also collaborate with the open source ecosystem, contributing upstream so integration is seamless and performance holds at scale for customers and developers.

Key job responsibilities
You will lead efforts to optimize distributed training performance on Trainium, with a primary focus on training throughput, model FLOPs utilization, and time to convergence across the Neuron software stack. You will work across PyTorch, JAX, and the Neuron compiler and runtime to enable and tune large-scale training workloads on the latest Trainium instances. You will bring up model architectures that have never run on Trainium, identifying the missing operators, sharding strategies, and numerics needed to train them correctly, and then close the gap between correct and fast. You will own the parallelism strategies these models depend on, spanning data, tensor, pipeline, expert, and context parallelism, and apply reduced-precision formats where they measurably pay off. You will profile end to end to determine whether a workload is bound by compute, memory, collectives, or host overhead, then drive the fix to the layer that owns it, working with compiler, runtime, and collectives engineers to land it. You will translate the performance gaps you characterize into requirements that influence future Trainium architecture, and contribute upstream to the open source frameworks our customers train on.

A day in the life
You will collaborate with a cross-functional team of applied scientists, system engineers, and product managers to deliver state-of-the-art inference capabilities for Generative AI applications. Your work will involve debugging performance issues, optimizing memory usage, and shaping the future of Neuron's stack across Amazon and the Open Source Community. As you design and code solutions to help our team drive efficiencies in software architecture, you’ll create metrics, implement automation and other improvements, and resolve the root cause of software defects.

About the team
Annapurna Labs was a startup company acquired by AWS in 2015, and is now fully integrated. If AWS is an infrastructure company, then think Annapurna Labs as the infrastructure provider of AWS. Our org covers multiple disciplines including silicon engineering, hardware design and verification, software, and operations. AWS Nitro, ENA, EFA, Graviton and F1 EC2 Instances, AWS Neuron, Inferentia and Trainium ML Accelerators, and in storage with scalable NVMe, are some of the products we have delivered, over the last few years.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Experience as a mentor, tech lead or leading an engineering team
- Experience in machine learning, data mining, information retrieval, statistics or natural language processing

##### Preferred Qualifications

- Master's degree in computer science or equivalent
- Experience in computer architecture
- Previous software engineering expertise with Pytorch/Jax/Tensorflow, Distributed libraries and Frameworks, End-to-end Model Training.

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.142 Sr. Software Engineer- AI/ML, Amazon Neuron Training

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Software Engineer- AI/ML, Amazon Neuron Training |
| 팀/조직 | Annapurna Labs — Amazon Neuron Training |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-22 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10555762/sr-software-engineer-ai-ml-amazon-neuron-training |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The Annapurna Labs team at Amazon Web Services (AWS) builds AWS Neuron, the software development kit used to accelerate deep learning and GenAI workloads on AWS Trainium, Amazon's custom machine learning accelerator. Neuron includes an ML compiler, runtime, collectives library, and application framework that integrate with PyTorch and JAX, so customers can train frontier-scale models on Trainium without rewriting their stack.

The Distributed Training team enables the training of a wide range of models, from large-scale pretraining through post-training and reinforcement learning, on AWS's custom ML accelerators. As more customer workloads shift toward RLHF, PPO/GRPO, and other fine-tuning methods, we are building the distributed training infrastructure, parallelism techniques, numerics, and high-performance kernels that these methods depend on. As part of the broader Neuron organization, we work across frameworks, kernels, compiler, runtime, and collectives — a true hardware and software co-design in practice. We not only optimize current performance but also contribute to future architecture designs, since the gaps we characterize today become requirements for the next generation of Trainium.

We are looking for passionate technical leaders who can help us build and fine tune these distributed training solutions. This role offers a rare opportunity to work at the intersection of machine learning, high-performance computing, and distributed systems, where you will help shape the direction of AI acceleration technology.

Key job responsibilities
You will lead the effort to build distributed training and post-training support into PyTorch and JAX for Trainium accelerators. You will work across PyTorch and Neuron software stack with the Neuron compiler and runtime teams to enable and fine tune large-scale training, post training, and reinforcement learning workloads on the latest Trainium instances. You will own the parallelism strategies these models depend on, spanning data, tensor, pipeline, expert, and context parallelism, and apply reduced-precision formats where they measurably pay off. You will profile end to end to determine whether a workload is bound by compute, memory, collectives, or host overhead, then drive the fix to the layer that owns it, working with compiler, runtime, and collectives engineers to land it. You will translate the performance gaps you characterize into requirements that influence frameworks, and contribute upstream to the open source frameworks our customers train on.

About the team
Inclusive Team Culture
Here at Amazon, we embrace our differences. We are committed to furthering our culture of inclusion. We have ten employee-led affinity groups, reaching 40,000 employees in over 190 chapters globally. We have innovative benefit offerings, and host annual and ongoing learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences. Amazon’s culture of inclusion is reinforced within our 16 Leadership Principles, which remind team members to seek diverse perspectives, learn and be curious, and earn trust.

Work/Life Balance
Our team puts a high value on work-life balance. It isn’t about how many hours you spend at home or at work; it’s about the flow you establish that brings energy to both parts of your life. We believe striking the right balance between your personal and professional life is critical to life-long happiness and fulfillment. We offer flexibility in working hours and encourage you to find your own balance between your work and personal lives.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team
- Bachelor's degree or above in computer science or equivalent
- \* Familiarity with LLM/transformer fundamentals such as attention mechanisms, autoregressive decoding, V-cache behavior, forms of parallelism
- \* Experience in machine learning, data mining, information retrieval, statistics or natural language processing

##### Preferred Qualifications

- Master's degree or above in computer science or equivalent
- Experience in developing and deploying LLMs in production on GPUs, Neuron, TPU or other AI acceleration hardware, or experience in computer architecture
- \* Hands-on SFT and/or RLHF/PPO/DPO experience
- \* Experience with ML frameworks such as Pytorch/Jax, Distributed libraries and Frameworks, RL frameworks or End-to-end Model Training
- \* Experience with performance engineering: workload profiling, characterization (compute bound, memory bound, network bound), and optimization
- \* Contribution to open source projects

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.143 ML Compiler Engineer, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | ML Compiler Engineer, Annapurna Labs |
| 팀/조직 | Annapurna Labs (Software Development) |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-21 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10427132/ml-compiler-engineer-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

The AWS Neuron Compiler team is actively seeking skilled compiler engineers to join our efforts in developing a state-of-the-art deep learning compiler stack. This stack is designed to optimize application models across diverse domains, including Large Language and Vision, originating from leading frameworks such as PyTorch, TensorFlow, and JAX. Your role will involve working closely with our custom-built Machine Learning accelerators, including Inferentia/Trainium, which represent the forefront of AWS innovation for advanced ML capabilities, powering solutions like Generative AI.

In this role as a ML Compiler engineer, you'll be instrumental in designing, developing, and optimizing features for our compiler. Your responsibilities will involve tackling crucial challenges alongside a talented engineering team, contributing to leading-edge design and research in compiler technology and deep-learning systems software. Additionally, you'll collaborate closely with cross-functional team members from the Runtime, Frameworks, and Hardware teams to ensure system-wide performance optimization.

As part of the Backend team, you'll play a significant role in designing and developing various aspects of our system. This includes but is not limited to instruction scheduling, memory allocation, data transfer optimization, graph partitioning, parallel programing, code generation, Instruction Set Architectures, new hardware bring-up, and hardware-software co-design.

Annapurna Labs (our organization within AWS UC) designs silicon and software that accelerates innovation. Customers choose us to create cloud solutions that solve challenges that were unimaginable a short time ago—even yesterday. Our custom chips, accelerators, and software stacks enable us to take on technical challenges that have never been seen before, and deliver results that help our customers change the world.

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
Our engineers collaborate across diverse teams, projects, and environments to have a firsthand impact on our global customer base. You will:

Solve challenging technical problems, often ones not solved before, at every layer of the stack.
Design, implement, test, deploy and maintain innovative software solutions to transform service performance, durability, cost, and security.
Research implementations that deliver the best possible experiences for customers.

A day in the life
As you design and code solutions to help our team drive efficiencies in software architecture, you’ll create metrics, implement automation and other improvements, and resolve the root cause of software defects. You’ll also:

Build high-impact solutions to deliver to our large customer base.
Participate in design discussions, code review, and communicate with internal and external stakeholders.
Work cross-functionally to help drive business decisions with your technical input.
Work in a startup-like development environment, where you’re always working on the most important stuff.

About the team
Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- Bachelor's degree in Computer Science, Engineering, Mathematics, or a related field
- 3+ years of non-internship professional software development experience
- Proficiency with 1 or more programming languages (C++ preferred).
- 2+ years of experience in optimization algorithms, graph-theory, hardware bring-up, FPGA placement and routing algorithms, or hardware resource management

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- M.S. or Ph.D. in computer science or related field
- Strong knowledge in one or more of the areas of: compiler design, instruction scheduling, memory allocation, data transfer optimization, graph partitioning, parallel programing, code generation, Instruction Set Architectures, new hardware bring-up, and hardware-software co-design
- Experience with LLVM and/or MLIR
- Experience with developing algorithms for simulation tools
- Experience is TensorFlow, PyTorch, and/or JAX
- Experience in LLM, Vision or other deep-learning models

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.144 ML Compiler Engineer, Neuron Kernel Interface

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | ML Compiler Engineer, Neuron Kernel Interface |
| 팀/조직 | Annapurna Labs — Neuron Kernel Interface |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-17 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10582059/ml-compiler-engineer-neuron-kernel-interface |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Machine Learning accelerators are at the forefront of AWS innovation. Trainium delivers best-in-class ML training performance with the most teraflops (TFLOPS) of compute power for ML in the cloud. This is all enabled by the AWS Neuron Software Development Kit (SDK), which includes an ML compiler, the Neuron Kernel Interface (NKI) compiler, and a runtime that natively integrates into popular ML frameworks such as PyTorch and JAX.

Neuron Kernel Interface (NKI) is a bare-metal language and compiler for directly programming AWS Trainium instances. You can use NKI to develop, optimize, and run new operators directly on hardware while making full use of available compute and memory resources.

Explore NKI:
- https://awsdocs-neuron.readthedocs-hosted.com/en/latest/nki/index.html

AWS Neuron is used at scale by customers such as Epic Games, Snap, Airbnb, Autodesk, Amazon Alexa, and Amazon Rekognition, along with many others across a range of segments.

Amazon's Annapurna Labs is responsible for building innovative silicon and software for AWS customers. We are at the forefront of innovation, combining cloud scale with the world's most talented engineers. Our team covers multiple disciplines including silicon engineering, hardware design and verification, software, and operations. With such breadth of talent, there is opportunity to learn all the time. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. When you couple that with the ability to work on so many different products and services, it makes for a unique learning culture.

Learn more about our history:
- https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Explore the Product:
- https://aws.amazon.com/machine-learning/neuron/

As an ML Compiler Engineer with the Annapurna Neuron team, you develop and scale compilers to handle the world's largest ML workloads on AWS Trainium. You design and ship features across the compiler stack, work directly with Amazon ML partner teams to unblock their workloads, and grow your skills alongside senior engineers. You want to work close to the hardware, help bring new products and features to market, and ship high-quality code.

A background in Machine Learning, AI accelerators, or Kernel performance is helpful, but not required.

In order to be considered for this role, candidates must be located near or willing to relocate to Seattle or Cupertino.

Key job responsibilities
- Design and build compiler features for the Neuron compilers. Your work may span the frontend, intermediate representations, optimization passes, and code generation for the hardware.
- Own features from design through production: design, implement, test on hardware and simulation, and support customers.
- Work with Amazon ML teams (PyTorch, JAX, and internal model teams) to understand their workloads and unblock them.
- Give hardware teams compiler and programmability feedback on upcoming chips.
- Review code and designs, and mentor newer engineers.

A day in the life
You start the day reviewing a teammate's code for a new compiler feature, leaving feedback before it merges. Mid-morning, you work with a model team whose kernel isn't reaching peak performance on Trainium, and you trace the bottleneck through the compiler's passes. After lunch, you write and test the feature you designed last week, then run it on hardware to confirm correctness. The team moves quickly and you are always in the details.

About the team
We are the compiler teams behind AWS Neuron, the software that runs machine learning models on Amazon Trainium. Our ML compiler takes a full model from PyTorch or JAX and compiles the graph to run across the chip. The Neuron Kernel Interface (NKI) is a bare-metal language and compiler that lets customers program Trainium directly, down to the compute and memory, for a new operator or a faster kernel. Together we own the path from framework model to silicon. Our mission is to make Trainium fast and fully programmable.

Our teams are small and agile, and there is opportunity to learn all the time. We work closely with the hardware, runtime and framework teams, and with the Amazon ML teams who use our compilers.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 1+ years of software development engineer or related occupational experience
- 1+ years of designing and developing large-scale, multi-tiered, multi-threaded, embedded or distributed software applications, tools, systems, and services using: C#, C++, Java, or Perl experience
- 1+ years of Object Oriented Design experience
- Bachelor's degree or foreign equivalent in Computer Science, Engineering, Mathematics, or a related field
- Experience programming with at least one software programming language

##### Preferred Qualifications

- 3+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.145 Machine Learning - Compiler Engineer , AWS Neuron, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Machine Learning - Compiler Engineer , AWS Neuron, Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Neuron, Annapurna Labs |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 3+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-17 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10552986/machine-learning-compiler-engineer-aws-neuron-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to be part of AI revolution? At Amazon our vision is to make deep learning pervasive for everyday developers and to democratize access to AI hardware and software infrastructure. In order to deliver on that vision, we’ve created innovative software and hardware solutions that make it possible. AWS Neuron is the SDK that optimizes the performance of complex ML models executed on AWS Inferentia and Trainium, our custom chips designed to accelerate deep-learning workloads.

This role is for a software engineer in the Compiler team for AWS Neuron. As part of this role, you will be responsible for building next generation Neuron compiler which transforms ML models written in ML frameworks (e.g, PyTorch, TensorFlow, and JAX) to be deployed AWS Inferentia and Trainium based servers in the Amazon cloud. You will be responsible for solving hard compiler optimization problems to achieve optimum performance for variety of ML model families including massive scale large language models like Llama, Deepseek, and beyond as well as stable diffusion, vision transformers and multi-model models. You will be required to understand how these models work inside-out to make informed decisions on how to best coax the compiler to generate optimal implementation instruction. You will leverage your technical communications skill to partner with internal and external customers/stakeholders and will be involved in pre-silicon design, bringing new products/features to market, ultimately, making Neuron compiler highly performant and easy-to-use.

Experience in object-oriented languages like C++/Java is a must, experience with compilers or building ML models using ML frameworks on accelerators (e.g., GPUs) is preferred but not required.
Experience with technologies like OpenXLA, StableHLO, MLIR will be added bonus!

Explore the product and our history! https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index
htmlhttps://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
You will design, implement, test, deploy and maintain innovative software solutions to transform Neuron compiler’s performance, stability and user-interface. You will work side by side with chip architects, runtime/OS engineers, scientists and ML Apps teams to seamlessly deploy state of the art ML models from our customers on AWS accelerators with optimal cost/performance benefits. You will have opportunity to work with open-source software (e.g., StableHLO, OpenXLA, MLIR) to pioneer optimizing advanced ML workloads on AWS software and hardware. You will also work on building innovative features that will deliver best possible experiences for our customers – developers across the globe.

A day in the life
As you design and code solutions to help our team drive efficiencies in compiler architecture, you’ll create compiler optimization and verification passes, build features surface features and peculiarities of AWS accelerators to developers, implement tools to analyze numerical errors, and resolve the root cause of compiler defects. You’ll also participate in design discussions, code review, and communicate with internal (other Neuron SDK and Amazon wide teams) and external stakeholders (open-source communities). Lastly, work in a startup-like development environment, where you’re always working on the most important stuff.

About the team
About the Team

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Inclusive Team Culture
Here at Amazon, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- 3+ years of non-internship professional software development experience
- 2+ years of non-internship design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience programming with at least one software programming language

##### Preferred Qualifications

- Master's degree or PhD in Computer Science, or a related technical field.
- 3+ years of experience writing production grade code in object-oriented languages such as C++/Java.
- Experience in compiler design for CPU/GPU/Vector engines/ML-accelerators.
- Experience with OpenSource compiler toolset like LLVM/MLIR.
- Experience with the following technologies: PyTorch, OpenXLA, StableHLO, JAX, TVM, deep learning models, and algorithms.
- Experience with modern build systems like Bazel/CMake.

USA, CA, Cupertino - 165,200.00 - 223,600.00 USD annually
USA, WA, Seattle - 143,700.00 - 194,400.00 USD annually

### 3.146 Senior ML Compiler Engineer, Neuron

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior ML Compiler Engineer, Neuron |
| 팀/조직 | Annapurna Labs — Neuron |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-09-30 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10566149/senior-ml-compiler-engineer-neuron |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=200 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

AWS Machine Learning accelerators are at the forefront of AWS innovation. Trainium delivers best-in-class ML training performance with the most teraflops (TFLOPS) of compute power for ML in the cloud. This is all enabled by the AWS Neuron Software Development Kit (SDK), which includes an ML compiler, the Neuron Kernel Interface (NKI) compiler, and a runtime that natively integrates into popular ML frameworks such as PyTorch and JAX.

Neuron Kernel Interface (NKI) is a bare-metal language and compiler for directly programming AWS Trainium instances. You can use NKI to develop, optimize, and run new operators directly on hardware while making full use of available compute and memory resources.

Explore NKI:
- https://awsdocs-neuron.readthedocs-hosted.com/en/latest/nki/index.html

AWS Neuron is used at scale by customers such as Epic Games, Snap, Airbnb, Autodesk, Amazon Alexa, and Amazon Rekognition, along with many others across a range of segments.

Amazon's Annapurna Labs is responsible for building innovative silicon and software for AWS customers. We are at the forefront of innovation, combining cloud scale with the world's most talented engineers. Our team covers multiple disciplines including silicon engineering, hardware design and verification, software, and operations. With such breadth of talent, there is opportunity to learn all the time. We operate in spaces that are very large, yet our teams remain small and agile. There is no blueprint. We're inventing. We're experimenting. When you couple that with the ability to work on so many different products and services, it makes for a unique learning culture.

Learn more about our history:
- https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

Explore the Product:
- https://aws.amazon.com/machine-learning/neuron/
- https://awsdocs-neuron.readthedocs-hosted.com/en/latest/general/nki/index.html

As a Sr. ML Compiler Engineer on the Amazon Neuron team, you are a thought leader supporting the ground-up development and scaling of a compiler to handle the world's largest ML workloads. Architecting and implementing customer-critical features, publishing research, and mentoring a skilled team of engineers are exciting challenges for you. You leverage your technical communications skill as a hands-on partner to Amazon ML partner teams. You want to be involved in pre-silicon design, bringing new products and features to market, and shipping high-quality code.

A background in Machine Learning and AI accelerators is helpful, but not required.

In order to be considered for this role, candidates must be located in or willing to relocate to Seattle or Cupertino.

Key job responsibilities
- Design and build compiler features for the Neuron compilers. Your work may span the frontend, intermediate representations, optimization passes, and code generation for the hardware.
- Own customer-critical features end to end: scope the problem, write the design, ship production code, and provide support to customers.
- Partner with Amazon ML teams (PyTorch, JAX, and internal model teams) as a hands-on technical contact. You translate their workloads into compiler requirements and unblock them on hardware.
- Contribute to pre-silicon design. You give the hardware teams compiler and programmability feedback before a chip is built, and you bring new products and features to customers.
- Raise the technical bar by reviewing code and designs, publishing research where it makes sense, and mentoring engineers.

A day in the life
You start the day reviewing a teammate's code for a new compiler feature, leaving feedback before it merges. Mid-morning, you pair with a model team blocked on a kernel that hasn't reached peak performance on Trainium, and you trace the bottleneck through the compiler's passes. After lunch, you write and test the feature you scoped last week, then run your changes on hardware to confirm correctness. You close the day in a pre-silicon review, giving the hardware team programmability feedback on the next chip. The team moves quickly and you are always in the details.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Master's degree or Ph.D. in computer science, computer engineering, or related field

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.147 Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Neuron, Annapurna Labs |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of non-internship professional software development experience |
| 고용형태 | full-time |
| 게시일 | 2026-10-06 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10570615/sr-machine-learning-compiler-engineer-iii-aws-neuron-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to be part of AI revolution? At AWS our vision is to make deep learning pervasive for everyday developers and to democratize access to cutting-edge infrastructure. In order to deliver on that vision, we’ve created innovative software and hardware solutions that make it possible. AWS Neuron is the SDK that optimizes the performance of complex ML models executed on AWS Inferentia and Trainium, our custom chips designed to accelerate deep-learning workloads.

This role is for a senior software engineer in the Compiler team for AWS Neuron. As part of this role, you will be responsible for building next generation Neuron compiler which transforms ML models written in ML frameworks (e.g, PyTorch, TensorFlow, and JAX) to be deployed AWS Inferentia and Trainium based servers in the Amazon cloud. You will be responsible for solving hard compiler optimization problems to achieve optimum performance for variety of ML model families including massive scale large language models like Llama, Deepseek, and beyond as well as stable diffusion, vision transformers and multi-model models. You will be required to understand how these models work inside-out to make informed decisions on how to best coax the compiler to generate optimal implementation instruction. You will leverage your technical communications skill to partner with other teams and will be involved in pre-silicon design, bringing new products/features to market, and many other exciting projects. Experience in object-oriented languages like C++/Java is a must, experience with compilers or building ML models using ML frameworks on accelerators (e.g., GPUs) is preferred but not required. Experience with technologies like OpenXLA, StableHLO, MLIR will be added bonus!

Explore the product and our history! https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
You will design, implement, test, deploy and maintain innovative software solutions to transform Neuron compiler’s performance, stability and user-interface. You will work side by side with chip architects, runtime/OS engineers, scientists and ML Apps teams to seamlessly deploy cutting edge ML models from our customers on AWS accelerators with optimal cost/performance benefits. You will have opportunity to become front-face of Neuron Compiler to work with open-source communities (e.g., StableHLO, OpenXLA, MLIR) and influence industry wide partners to pioneer optimizing cutting-edge ML workloads on AWS software and hardware. You will also work on building innovative features that will deliver best possible experiences for our customers – developers across the globe.

A day in the life
As you design and code solutions to help our team drive efficiencies in compiler architecture, you’ll create compiler optimization and verification passes, build features surface features and peculiarities of AWS accelerators to developers, implement tools to analyze numerical errors, and resolve the root cause of compiler defects. You’ll also participate in design discussions, code review, and communicate with internal (other Neuron SDK and Amazon wide teams) and external stakeholders (open-source communities and respond to Neuron compiler related questions in open forums, e.g. GitHub). Lastly, work in a startup-like development environment, where you’re always working on the most important stuff.

About the team
About the Team

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
Amazon values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

Inclusive Team Culture
Here at Amazon, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

##### Basic Qualifications

- 5+ years of non-internship professional software development experience
- 5+ years of programming with at least one software programming language experience
- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- Experience as a mentor, tech lead or leading an engineering team

##### Preferred Qualifications

- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- Bachelor's degree in computer science or equivalent

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.148 Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Neuron, Annapurna Labs |
| 근무지 | Seattle, Washington, USA; Cupertino, California, USA |
| 경력 요건 | 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-27 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10432392/sr-machine-learning-compiler-engineer-iii-aws-neuron-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to be part of AI revolution? At AWS our vision is to make deep learning pervasive for everyday developers and to democratize access to cutting-edge infrastructure. In order to deliver on that vision, we’ve created innovative software and hardware solutions that make it possible. AWS Neuron is the SDK that optimizes the performance of complex ML models executed on AWS Inferentia and Trainium, our custom chips designed to accelerate deep-learning workloads
This role is for a senior software engineer in the Compiler team for AWS Neuron. As part of this role, you will be responsible for building next generation Neuron compiler which transforms ML models written in ML frameworks (e.g, PyTorch, TensorFlow, and JAX) to be deployed AWS Inferentia and Trainium based servers in the Amazon cloud. You will be responsible for solving hard compiler optimization problems to achieve optimum performance for variety of ML model families including massive scale large language models like Llama, Deepseek, and beyond as well as stable diffusion, vision transformers and multi-model models. You will be required to understand how these models work inside-out to make informed decisions on how to best coax the compiler to generate optimal implementation instruction. You will leverage your technical communications skill to partner with other teams and will be involved in pre-silicon design, bringing new products/features to market, and many other exciting projects. Experience in object-oriented languages like C++/Java is a must, experience with compilers or building ML models using ML frameworks on accelerators (e.g., GPUs) is preferred but not required. Experience with technologies like OpenXLA, StableHLO, MLIR will be added bonus!
Explore the product and our history! https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
You will design, implement, test, deploy and maintain innovative software solutions to transform Neuron compiler’s performance, stability and user-interface. You will work side by side with chip architects, runtime/OS engineers, scientists and ML Apps teams to seamlessly deploy cutting edge ML models from our customers on AWS accelerators with optimal cost/performance benefits. You will have opportunity to become front-face of Neuron Compiler to work with open-source communities (e.g., StableHLO, OpenXLA, MLIR) and influence industry wide partners to pioneer optimizing cutting-edge ML workloads on AWS software and hardware. You will also work on building innovative features that will deliver best possible experiences for our customers – developers across the globe.

A day in the life
As you design and code solutions to help our team drive efficiencies in compiler architecture, you’ll create compiler optimization and verification passes, build features surface features and peculiarities of AWS accelerators to developers, implement tools to analyze numerical errors, and resolve the root cause of compiler defects. You’ll also participate in design discussions, code review, and communicate with internal (other Neuron SDK and Amazon wide teams) and external stakeholders (open-source communities and respond to Neuron compiler related questions in open forums, e.g. GitHub). Lastly, work in a startup-like development environment, where you’re always working on the most important stuff.

About the team
About the Team

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- Bachelor's degree in computer science or equivalent
- 5+ years of full software development life cycle, including coding standards, code reviews, source control management, build processes, testing, and operations experience
- 3+ years of experience in developing compiler features and optimizations
- Proficiency with 1 or more of the following programming languages: C++ (preferred), Python

##### Preferred Qualifications

- Master or PhD degree in computer science or equivalent
- Proficiency with compiler design, resource management, instruction scheduling, memory allocation, data transfer optimization, compute graph optimization, code generation, and Instruction Set Architecture
- Experience with LLVM and/or MLIR
- Experience in LLM, Vision or other deep-learning models

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually
USA, WA, Seattle - 168,100.00 - 227,400.00 USD annually

### 3.149 Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Sr. Machine Learning - Compiler Engineer III, AWS Neuron, Annapurna Labs |
| 팀/조직 | Annapurna Labs — AWS Neuron, Annapurna Labs |
| 근무지 | Cupertino, California, USA |
| 경력 요건 | 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience |
| 고용형태 | full-time |
| 게시일 | 2026-05-01 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10409009/sr-machine-learning-compiler-engineer-iii-aws-neuron-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=100 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

Do you want to be part of AI revolution? At AWS our vision is to make deep learning pervasive for everyday developers and to democratize access to cutting-edge infrastructure. In order to deliver on that vision, we’ve created innovative software and hardware solutions that make it possible. AWS Neuron is the SDK that optimizes the performance of complex ML models executed on AWS Inferentia and Trainium, our custom chips designed to accelerate deep-learning workloads
This role is for a senior software engineer in the Compiler team for AWS Neuron. As part of this role, you will be responsible for building next generation Neuron compiler which transforms ML models written in ML frameworks (e.g, PyTorch, TensorFlow, and JAX) to be deployed AWS Inferentia and Trainium based servers in the Amazon cloud. You will be responsible for solving hard compiler optimization problems to achieve optimum performance for variety of ML model families including massive scale large language models like Llama, Deepseek, and beyond as well as stable diffusion, vision transformers and multi-model models. You will be required to understand how these models work inside-out to make informed decisions on how to best coax the compiler to generate optimal implementation instruction. You will leverage your technical communications skill to partner with other teams and will be involved in pre-silicon design, bringing new products/features to market, and many other exciting projects. Experience in object-oriented languages like C++/Java is a must, experience with compilers or building ML models using ML frameworks on accelerators (e.g., GPUs) is preferred but not required. Experience with technologies like OpenXLA, StableHLO, MLIR will be added bonus!
Explore the product and our history! https://awsdocs-neuron.readthedocs-hosted.com/en/latest/neuron-guide/neuron-cc/index.html
https://aws.amazon.com/machine-learning/neuron/
https://github.com/aws/aws-neuron-sdk
https://www.amazon.science/how-silicon-innovation-became-the-secret-sauce-behind-awss-success

AWS Utility Computing (UC) provides product innovations — from foundational services such as Amazon’s Simple Storage Service (S3) and Amazon Elastic Compute Cloud (EC2), to consistently released new product innovations that continue to set AWS’s services and features apart in the industry. As a member of the UC organization, you’ll support the development and management of Compute, Database, Storage, Internet of Things (Iot), Platform, and Productivity Apps services in AWS, including support for customers who require specialized security solutions for their cloud services.

Key job responsibilities
You will design, implement, test, deploy and maintain innovative software solutions to transform Neuron compiler’s performance, stability and user-interface. You will work side by side with chip architects, runtime/OS engineers, scientists and ML Apps teams to seamlessly deploy cutting edge ML models from our customers on AWS accelerators with optimal cost/performance benefits. You will have opportunity to become front-face of Neuron Compiler to work with open-source communities (e.g., StableHLO, OpenXLA, MLIR) and influence industry wide partners to pioneer optimizing cutting-edge ML workloads on AWS software and hardware. You will also work on building innovative features that will deliver best possible experiences for our customers – developers across the globe.

A day in the life
As you design and code solutions to help our team drive efficiencies in compiler architecture, you’ll create compiler optimization and verification passes, build features surface features and peculiarities of AWS accelerators to developers, implement tools to analyze numerical errors, and resolve the root cause of compiler defects. You’ll also participate in design discussions, code review, and communicate with internal (other Neuron SDK and Amazon wide teams) and external stakeholders (open-source communities and respond to Neuron compiler related questions in open forums, e.g. GitHub). Lastly, work in a startup-like development environment, where you’re always working on the most important stuff.

About the team
About the Team

Our team is dedicated to supporting new members. We have a broad mix of experience levels and tenures, and we’re building an environment that celebrates knowledge-sharing and mentorship. Our senior members enjoy one-on-one mentoring and thorough, but kind, code reviews. We care about your career growth and strive to assign projects that help our team members develop your engineering expertise so you feel empowered to take on more complex tasks in the future.

Diverse Experiences
AWS values diverse experiences. Even if you do not meet all of the qualifications and skills listed in the job description, we encourage candidates to apply. If your career is just starting, hasn’t followed a traditional path, or includes alternative experiences, don’t let it stop you from applying.

About AWS
Amazon Web Services (AWS) is the world’s most comprehensive and broadly adopted cloud platform. We pioneered cloud computing and never stopped innovating — that’s why customers from the most successful startups to Global 500 companies trust our robust suite of products and services to power their businesses.

Inclusive Team Culture
Here at AWS, it’s in our nature to learn and be curious. Our employee-led affinity groups foster a culture of inclusion that empower us to be proud of our differences. Ongoing events and learning experiences, including our Conversations on Race and Ethnicity (CORE) and AmazeCon (gender diversity) conferences, inspire us to never stop embracing our uniqueness.

Work/Life Balance
We value work-life harmony. Achieving success at work should never come at the expense of sacrifices at home, which is why we strive for flexibility as part of our working culture. When we feel supported in the workplace and at home, there’s nothing we can’t achieve in the cloud.

Mentorship & Career Growth
We’re continuously raising our performance bar as we strive to become Earth’s Best Employer. That’s why you’ll find endless knowledge-sharing, mentorship and other career-advancing resources here to help you develop into a better-rounded professional.

##### Basic Qualifications

- 5+ years of leading design or architecture (design patterns, reliability and scaling) of new and existing systems experience
- 2+ years of experience in developing compiler features and optimizations
- Proficiency with 1 or more of the following programming languages: C++ (preferred), C, Python

##### Preferred Qualifications

- Master or PhD degree in computer science or equivalent
- Proficiency with resource management, scheduling, code generation, and compute graph optimization
- Experience optimizing Tensorflow, PyTorch or JAX deep learning models
- Experience with multiple toolchains and Instruction Set Architectures

USA, CA, Cupertino - 193,300.00 - 261,500.00 USD annually

### 3.150 Senior Equipment Engineer, Annapurna Labs

| 항목 | 내용 |
|---|---|
| 회사 | Amazon (Annapurna Labs · AWS Neuron · EC2 Nitro) |
| 포지션명 | Senior Equipment Engineer, Annapurna Labs |
| 팀/조직 | Annapurna Labs (Hardware Development) |
| 근무지 | Seoul, KOR |
| 경력 요건 | 5+ years of hands-on experience with automated test equipment |
| 고용형태 | full-time |
| 게시일 | 2026-10-29 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://www.amazon.jobs/en/jobs/10592136/senior-equipment-engineer-annapurna-labs |
| API/원본 URL | https://www.amazon.jobs/en/search.json?base_query=annapurna&result_limit=100&offset=0 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Description

We are seeking an experienced Senior Equipment Engineer to join our team in South Korea. This is the team's \*\*first hire in country\*\*, making it a foundational role with significant ownership and visibility. This role will provide technical leadership for automated test equipment (ATE) operations at our OSAT partners, driving excellence in test cell qualification and problem resolution.

Key job responsibilities
Lead and execute new test cell qualification and bring-up activities at OSAT partners

Serve as the primary technical escalation point for complex issues at OSAT facilities

Drive resolution of sophisticated setup challenges involving thermal, electrical, and mechanical systems

Conduct comprehensive technical audits at OSAT partners to ensure compliance with quality standards

Develop and deliver technical training programs for new team members and OSAT partners

Review and approve test cell configurations for production release

Partner with cross-functional teams to optimize test cell performance and reliability

Lead continuous improvement initiatives for test cell efficiency and yield

A day in the life
As our first engineer based in South Korea, you will be the on-the-ground technical anchor for our OSAT operations in the Incheon area — a foundational role with real ownership and visibility.

A typical week blends hands-on floor time with focused remote work:

- \*\*On-site at the OSAT (3+ days/week):\*\* You start the day walking the test floor — reviewing overnight test cell performance, checking in on qualification or bring-up activities in progress, and acting as the first point of contact when the OSAT team hits a complex thermal, electrical, or mechanical setup challenge. You run technical audits, review configurations for production release, and partner directly with the partner's engineers to keep yield and reliability on track.

- \*\*Remote days (work from home):\*\* You focus on the deeper work — analyzing test data, preparing audit findings, building training materials for OSAT partners and new team members, and syncing with cross-functional teams across time zones (including colleagues in Israel).

- \*\*Quarterly business trips:\*\* You travel to OSATs outside South Korea (Taiwan, Malta) to support bring-up and qualification, or to Israel for training and team collaboration.

Because you'll be the first local hire, you'll also help shape how the team operates in-country — setting the standard for how we engage our Korean OSAT partners.

About the team
You will join Annapurna Labs' Equipment Engineering team, which provides the technical backbone for our semiconductor test operations across our OSAT (Outsourced Semiconductor Assembly and Test) partners. The team owns test cell qualification, bring-up, and sustaining engineering for the ATE and handler fleet that validates our custom silicon.

As a globally distributed team — with engineers in Israel and a growing presence across APAC, including Taiwan — we work hand-in-hand with our OSAT partners to ensure every test cell runs reliably, efficiently, and to spec. Establishing a dedicated engineer in South Korea is a key step in expanding our regional footprint and deepening our partnership with local OSATs. You will be the team's first presence in Korea, working closely with colleagues across these sites while building the local engineering relationship from the ground up.

##### Basic Qualifications

- Bachelor's Degree in Mechanical Engineering
- 5+ years of hands-on experience with automated test equipment
- \*\*ATE testers\*\* — proficiency in at least one of the below:
- Advantest (EVA Scale, SmartScale)
- Teradyne UFP ("UltraFLEX Plus")
- \*\*ATC handlers\*\* — proficiency in at least one of the below:
- HonPrec Inc. (HPI) — 1028CH / CA, 9046LS
- Chroma ATE — 3160-H
- Cohu — EclipseX
- Demonstrated expertise in complex problem solving across thermal, electrical, and mechanical domains
- Strong project management and stakeholder communication skills

##### Preferred Qualifications

- Knowledge in electrical engineering at practical engineer level is a significant advantage
- Experience with semiconductor test and handling equipment
- Track record of leading technical teams or mentoring junior engineers
- Strong analytical and data-driven decision-making skills
- Excellent communication skills in English; Korean proficiency highly desired
- Experience working with OSAT partners in Asia

## 4. 본문 미수록 관련 공고 (목록만)

수록 상한(회사당 150건)을 넘어 본문 없이 목록만 남긴 관련 공고다. 우선순위는 한국 근무지 → 커널·드라이버·펌웨어·시스템SW·인터커넥트 → 런타임·컴파일러 → HW 순이었다.

| # | 포지션 | 분야 | 팀/조직 | 근무지 |
|---|---|---|---|---|
| 1 | [Cloud Hardware Dev Engineer Intern](https://www.amazon.jobs/en/jobs/10598501/cloud-hardware-dev-engineer-intern) | 보드·서버 HW·SI/PI | AWS (Hardware Development) | Taipei City, TWN |
| 2 | [Cloud Hardware Dev Engineer Intern](https://www.amazon.jobs/en/jobs/10598506/cloud-hardware-dev-engineer-intern) | 보드·서버 HW·SI/PI | AWS (Hardware Development) | Hsinchu City, TWN |
| 3 | [Cloud Hardware Dev Engineer, Annapurna Labs - Server & Rack Delivery - Trainium](https://www.amazon.jobs/en/jobs/10595788/cloud-hardware-dev-engineer-annapurna-labs-server-rack-delivery-trainium) | 보드·서버 HW·SI/PI | Annapurna Labs — Annapurna Labs - Server & Rack Delivery - Trainium | Austin, Texas, USA; Seattle, Washington, USA |
| 4 | [Cloud Hardware Development Engineer I, Annapurna Labs, Early Career - 2027](https://www.amazon.jobs/en/jobs/10558923/cloud-hardware-development-engineer-i-annapurna-labs-early-career-2027) | 보드·서버 HW·SI/PI | Annapurna Labs — Annapurna Labs, Early Career - 2027 | Austin, Texas, USA; Cupertino, California, USA |
| 5 | [Cloud Hardware Development Engineer Intern, Annapurna Labs - 2027](https://www.amazon.jobs/en/jobs/10517649/cloud-hardware-development-engineer-intern-annapurna-labs-2027) | 보드·서버 HW·SI/PI | Annapurna Labs — Annapurna Labs - 2027 | Austin, Texas, USA; Cupertino, California, USA |
| 6 | [Cloud Hardware Development Engineer, AWS Hardware Engineering Services, Specialized Platforms and Servers](https://www.amazon.jobs/en/jobs/10516878/cloud-hardware-development-engineer-aws-hardware-engineering-services-specialized-platforms-and-servers) | 보드·서버 HW·SI/PI | AWS — AWS Hardware Engineering Services, Specialized Platforms and Servers | Seattle, Washington, USA; Cupertino, California, USA |
| 7 | [Cloud Hardware Development Engineer, Storage , AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10392012/cloud-hardware-development-engineer-storage-aws-hardware-engineering) | 보드·서버 HW·SI/PI | AWS — Storage , AWS Hardware Engineering | Denver, Colorado, USA; Cupertino, California, USA |
| 8 | [Cloud Hardware Development Engineer, Storage , AWS Hardware Engineering, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10542521/cloud-hardware-development-engineer-storage-aws-hardware-engineering-hardware-engineering-services) | 보드·서버 HW·SI/PI | AWS — Storage , AWS Hardware Engineering, Hardware Engineering Services | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 9 | [Cloud Hardware Development Engineer, Storage , AWS Hardware Engineering, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10524438/cloud-hardware-development-engineer-storage-aws-hardware-engineering-hardware-engineering-services) | 보드·서버 HW·SI/PI | AWS — Storage , AWS Hardware Engineering, Hardware Engineering Services | Denver, Colorado, USA |
| 10 | [Electrical Engineering Graduate](https://www.amazon.jobs/en/jobs/10403805/electrical-engineering-graduate) | 보드·서버 HW·SI/PI | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 11 | [HW Lead Engineer, Nitro Team](https://www.amazon.jobs/en/jobs/10589066/hw-lead-engineer-nitro-team) | 보드·서버 HW·SI/PI | Annapurna Labs — Nitro Team | Haifa, Haifa, ISR |
| 12 | [Hardware Dev Engineer, OEM Solid State Drives Team](https://www.amazon.jobs/en/jobs/10423860/hardware-dev-engineer-oem-solid-state-drives-team) | 보드·서버 HW·SI/PI | AWS — OEM Solid State Drives Team | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 13 | [Hardware Development Engineer - EC2 Networking and Outpost hardware team, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10386441/hardware-development-engineer-ec2-networking-and-outpost-hardware-team-hardware-engineering-services) | 보드·서버 HW·SI/PI | AWS — Hardware Engineering Services | Seattle, Washington, USA; Cupertino, California, USA |
| 14 | [Hardware Development Engineer - Storage, AWS Nitro SSD](https://www.amazon.jobs/en/jobs/10493502/hardware-development-engineer-storage-aws-nitro-ssd) | 보드·서버 HW·SI/PI | AWS — AWS Nitro SSD | Cupertino, California, USA |
| 15 | [Hardware Development Engineer, AWS Board Core Design Team](https://www.amazon.jobs/en/jobs/10598887/hardware-development-engineer-aws-board-core-design-team) | 보드·서버 HW·SI/PI | AWS — AWS Board Core Design Team | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 16 | [Hardware Development Engineer, AWS Mainstream Compute](https://www.amazon.jobs/en/jobs/10600448/hardware-development-engineer-aws-mainstream-compute) | 보드·서버 HW·SI/PI | AWS — AWS Mainstream Compute | Seattle, Washington, USA; Cupertino, California, USA |
| 17 | [Hardware Engineer - ML Acceleration, Annapurna Labs](https://www.amazon.jobs/en/jobs/10402894/hardware-engineer-ml-acceleration-annapurna-labs) | 보드·서버 HW·SI/PI | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 18 | [Power Electronics Engineer, AWS Board Core Design Services](https://www.amazon.jobs/en/jobs/10624894/power-electronics-engineer-aws-board-core-design-services) | 보드·서버 HW·SI/PI | AWS — AWS Board Core Design Services | Cupertino, California, USA |
| 19 | [Power Engineer, Rack Power](https://www.amazon.jobs/en/jobs/10440635/power-engineer-rack-power) | 보드·서버 HW·SI/PI | AWS — Rack Power | Seattle, Washington, USA |
| 20 | [Power Engineer, Rack Power](https://www.amazon.jobs/en/jobs/10413772/power-engineer-rack-power) | 보드·서버 HW·SI/PI | AWS — Rack Power | Seattle, Washington, USA |
| 21 | [Principal Engineer, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/2828526/principal-engineer-aws-hardware-engineering) | 보드·서버 HW·SI/PI | AWS — AWS Hardware Engineering | Seattle, Washington, USA |
| 22 | [Senior Cloud Hardware Dev Engineer (AWS Generative AI & ML Servers), AWS Generative AI & ML Servers](https://www.amazon.jobs/en/jobs/10449653/senior-cloud-hardware-dev-engineer-aws-generative-ai-ml-servers-aws-generative-ai-ml-servers) | 보드·서버 HW·SI/PI | AWS — AWS Generative AI & ML Servers | Seattle, Washington, USA; Cupertino, California, USA |
| 23 | [Senior Cloud Hardware Development Engineer, AWS Hardware Engineering Services, Specialized Platforms and Servers](https://www.amazon.jobs/en/jobs/10512768/senior-cloud-hardware-development-engineer-aws-hardware-engineering-services-specialized-platforms-and-servers) | 보드·서버 HW·SI/PI | AWS — AWS Hardware Engineering Services, Specialized Platforms and Servers | Seattle, Washington, USA; Cupertino, California, USA |
| 24 | [Senior Cloud Hardware Development Engineer, Cloud AI/ML/storage server teams](https://www.amazon.jobs/en/jobs/10433281/senior-cloud-hardware-development-engineer-cloud-ai-ml-storage-server-teams) | 보드·서버 HW·SI/PI | AWS — Cloud AI/ML/storage server teams | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 25 | [Senior Cloud Hardware Development Engineer, Cloud AI/ML/storage server teams](https://www.amazon.jobs/en/jobs/10394866/senior-cloud-hardware-development-engineer-cloud-ai-ml-storage-server-teams) | 보드·서버 HW·SI/PI | AWS — Cloud AI/ML/storage server teams | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 26 | [Senior Cloud Hardware Engineer, Accelerator Servers](https://www.amazon.jobs/en/jobs/10600434/senior-cloud-hardware-engineer-accelerator-servers) | 보드·서버 HW·SI/PI | AWS — Accelerator Servers | Taipei City, TWN |
| 27 | [Senior Hardware Development Engineer, AWS Mainstream Compute](https://www.amazon.jobs/en/jobs/10600444/senior-hardware-development-engineer-aws-mainstream-compute) | 보드·서버 HW·SI/PI | AWS — AWS Mainstream Compute | Seattle, Washington, USA; Cupertino, California, USA |
| 28 | [Senior Hardware Development Engineer, AWS Mainstream Compute](https://www.amazon.jobs/en/jobs/10600446/senior-hardware-development-engineer-aws-mainstream-compute) | 보드·서버 HW·SI/PI | AWS — AWS Mainstream Compute | Seattle, Washington, USA; Cupertino, California, USA |
| 29 | [Senior Hardware Development Engineer, AWS Mainstream Compute](https://www.amazon.jobs/en/jobs/10417771/senior-hardware-development-engineer-aws-mainstream-compute) | 보드·서버 HW·SI/PI | AWS — AWS Mainstream Compute | Cupertino, California, USA |
| 30 | [Senior Hardware Development Engineer, AWS Mainstream Compute](https://www.amazon.jobs/en/jobs/10381598/senior-hardware-development-engineer-aws-mainstream-compute) | 보드·서버 HW·SI/PI | AWS — AWS Mainstream Compute | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 31 | [Senior Hardware Development Engineer, Cloud AI/ML Server Team](https://www.amazon.jobs/en/jobs/10517013/senior-hardware-development-engineer-cloud-ai-ml-server-team) | 보드·서버 HW·SI/PI | AWS — Cloud AI/ML Server Team | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 32 | [Senior Hardware Development Engineer, NPD Hardware](https://www.amazon.jobs/en/jobs/3184313/senior-hardware-development-engineer-npd-hardware) | 보드·서버 HW·SI/PI | AWS — NPD Hardware | Bellevue, Washington, USA; Seattle, Washington, USA; Washington, USA; Cupertino, California, USA |
| 33 | [Senior Hardware Development Engineer, NPD Hardware](https://www.amazon.jobs/en/jobs/3168218/senior-hardware-development-engineer-npd-hardware) | 보드·서버 HW·SI/PI | AWS — NPD Hardware | Bellevue, Washington, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 34 | [Senior Hardware Engineer, NPD Hardware](https://www.amazon.jobs/en/jobs/3173216/senior-hardware-engineer-npd-hardware) | 보드·서버 HW·SI/PI | AWS — NPD Hardware | Seattle, Washington, USA; Cupertino, California, USA |
| 35 | [Sr Cloud Hardware Dev Engineer, AWS Generative AI & ML Servers](https://www.amazon.jobs/en/jobs/10533788/sr-cloud-hardware-dev-engineer-aws-generative-ai-ml-servers) | 보드·서버 HW·SI/PI | AWS — AWS Generative AI & ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 36 | [Sr Cloud Hardware Dev Engineer, AWS Generative AI & ML Servers](https://www.amazon.jobs/en/jobs/10533789/sr-cloud-hardware-dev-engineer-aws-generative-ai-ml-servers) | 보드·서버 HW·SI/PI | AWS — AWS Generative AI & ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 37 | [Sr Hardware Dev Engineer, OEM Solid State Drives Team](https://www.amazon.jobs/en/jobs/10371932/sr-hardware-dev-engineer-oem-solid-state-drives-team) | 보드·서버 HW·SI/PI | AWS — OEM Solid State Drives Team | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 38 | [Sr Hardware Development Engineer, AWS Board Core Design and Services Team](https://www.amazon.jobs/en/jobs/3205884/sr-hardware-development-engineer-aws-board-core-design-and-services-team) | 보드·서버 HW·SI/PI | AWS — AWS Board Core Design and Services Team | Cupertino, California, USA |
| 39 | [Sr Hardware Development Engineer, CPU and Memory Performance Team](https://www.amazon.jobs/en/jobs/10484063/sr-hardware-development-engineer-cpu-and-memory-performance-team) | 보드·서버 HW·SI/PI | AWS — CPU and Memory Performance Team | Seattle, Washington, USA; Portland, Oregon, USA |
| 40 | [Sr Hardware Development Engineer, CPU and Memory Performance Team](https://www.amazon.jobs/en/jobs/10432346/sr-hardware-development-engineer-cpu-and-memory-performance-team) | 보드·서버 HW·SI/PI | AWS — CPU and Memory Performance Team | Seattle, Washington, USA; Portland, Oregon, USA |
| 41 | [Sr Hardware Development Engineer, Edge & AI/ML Accelerator Team](https://www.amazon.jobs/en/jobs/10600457/sr-hardware-development-engineer-edge-ai-ml-accelerator-team) | 보드·서버 HW·SI/PI | AWS — Edge & AI/ML Accelerator Team | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 42 | [Sr Hardware Development Engineer, High Performance AI & ML Servers](https://www.amazon.jobs/en/jobs/10430599/sr-hardware-development-engineer-high-performance-ai-ml-servers) | 보드·서버 HW·SI/PI | AWS — High Performance AI & ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 43 | [Sr Hardware Development Engineer, High Performance AI & ML Servers](https://www.amazon.jobs/en/jobs/10430600/sr-hardware-development-engineer-high-performance-ai-ml-servers) | 보드·서버 HW·SI/PI | AWS — High Performance AI & ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 44 | [Sr Hardware Development Engineer, High Performance AI & ML Servers](https://www.amazon.jobs/en/jobs/10430602/sr-hardware-development-engineer-high-performance-ai-ml-servers) | 보드·서버 HW·SI/PI | AWS — High Performance AI & ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 45 | [Sr Hardware Development Engineer, Performance, AWS Hardware Components](https://www.amazon.jobs/en/jobs/10417409/sr-hardware-development-engineer-performance-aws-hardware-components) | 보드·서버 HW·SI/PI | AWS — Performance, AWS Hardware Components | Seattle, Washington, USA; Portland, Oregon, USA |
| 46 | [Sr Power Engineer, Annapurna Labs, AI Power Team](https://www.amazon.jobs/en/jobs/10563918/sr-power-engineer-annapurna-labs-ai-power-team) | 보드·서버 HW·SI/PI | Annapurna Labs — Annapurna Labs, AI Power Team | Austin, Texas, USA |
| 47 | [Sr Systems Development Engineer, AWS Hardware Engineering Services, AI UltraServers](https://www.amazon.jobs/en/jobs/10560163/sr-systems-development-engineer-aws-hardware-engineering-services-ai-ultraservers) | 보드·서버 HW·SI/PI | AWS — AWS Hardware Engineering Services, AI UltraServers | Taipei City, TWN |
| 48 | [Sr. GPU/Accelerator Hardware Development Engineer](https://www.amazon.jobs/en/jobs/10453048/sr-gpu-accelerator-hardware-development-engineer) | 보드·서버 HW·SI/PI | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 49 | [Sr. HDD Hardware Engineer, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10624892/sr-hdd-hardware-engineer-s3-storage-hardware-oem-drives) | 보드·서버 HW·SI/PI | AWS — S3 Storage Hardware, OEM Drives | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 50 | [Sr. HDD Hardware Engineer, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10517481/sr-hdd-hardware-engineer-s3-storage-hardware-oem-drives) | 보드·서버 HW·SI/PI | AWS — S3 Storage Hardware, OEM Drives | Denver, Colorado, USA |
| 51 | [Sr. Hardware Development Engineer, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10514866/sr-hardware-development-engineer-hardware-engineering-services) | 보드·서버 HW·SI/PI | AWS — Hardware Engineering Services | Seattle, Washington, USA |
| 52 | [Sr. Hardware Engineer - ML Acceleration, Annapurna Labs](https://www.amazon.jobs/en/jobs/10584040/sr-hardware-engineer-ml-acceleration-annapurna-labs) | 보드·서버 HW·SI/PI | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 53 | [Sr. Mgr Hardware Dev, AWS Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10571463/sr-mgr-hardware-dev-aws-hardware-engineering-services) | 보드·서버 HW·SI/PI | AWS — AWS Hardware Engineering Services | Portland, Oregon, USA |
| 54 | [System Hardware Engineer, Graviton Platform](https://www.amazon.jobs/en/jobs/10460536/system-hardware-engineer-graviton-platform) | 보드·서버 HW·SI/PI | Annapurna Labs — Graviton Platform | Haifa, Haifa, ISR |
| 55 | [System Hardware Engineer, Graviton server development team](https://www.amazon.jobs/en/jobs/10568912/system-hardware-engineer-graviton-server-development-team) | 보드·서버 HW·SI/PI | Annapurna Labs — Graviton server development team | Haifa, Haifa, ISR |
| 56 | [System engineer - Thermal Control / Management Domain owner , Nitro Team](https://www.amazon.jobs/en/jobs/10618857/system-engineer-thermal-control-management-domain-owner-nitro-team) | 보드·서버 HW·SI/PI | Annapurna Labs — Nitro Team | Haifa, Haifa, ISR |
| 57 | [Applied Scientist, AWS Neuron Science team](https://www.amazon.jobs/en/jobs/10432388/applied-scientist-aws-neuron-science-team) | ML 컴파일러 | Annapurna Labs — AWS Neuron Science team | Cupertino, California, USA |
| 58 | [Applied Scientist, Neuron ARG, Annapurna ML](https://www.amazon.jobs/en/jobs/10530583/applied-scientist-neuron-arg-annapurna-ml) | ML 컴파일러 | Amazon AGI — Neuron ARG, Annapurna ML | Seattle, Washington, USA; Cupertino, California, USA |
| 59 | [Senior Applied Scientist, AWS Neuron Science - Core Algorithm](https://www.amazon.jobs/en/jobs/10570541/senior-applied-scientist-aws-neuron-science-core-algorithm) | ML 컴파일러 | Annapurna Labs — AWS Neuron Science - Core Algorithm | Cupertino, California, USA |
| 60 | [Software Dev Engineer, Machine Learning Compilers, Edge AI Compiler and Runtime Team](https://www.amazon.jobs/en/jobs/10539293/software-dev-engineer-machine-learning-compilers-edge-ai-compiler-and-runtime-team) | ML 컴파일러 | Amazon Devices — Machine Learning Compilers, Edge AI Compiler and Runtime Team | Vancouver, British Columbia, CAN |
| 61 | [Cloud HW engineer, SI/PI, Network Product Development - Optics](https://www.amazon.jobs/en/jobs/10512538/cloud-hw-engineer-si-pi-network-product-development-optics) | DFT·PD·아날로그/PHY | AWS — SI/PI, Network Product Development - Optics | Cupertino, California, USA |
| 62 | [DFT Design Engineer, Machine Learning Acceleration](https://www.amazon.jobs/en/jobs/10524364/dft-design-engineer-machine-learning-acceleration) | DFT·PD·아날로그/PHY | Annapurna Labs — Machine Learning Acceleration | Austin, Texas, USA |
| 63 | [DFT Engineer](https://www.amazon.jobs/en/jobs/10516549/dft-engineer) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Tel Aviv-Yafo, Tel Aviv, ISR |
| 64 | [DFT Engineer](https://www.amazon.jobs/en/jobs/10496508/dft-engineer) | DFT·PD·아날로그/PHY | Annapurna Labs (Software Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 65 | [Junior SI/PI and Packaging Engineer](https://www.amazon.jobs/en/jobs/10597413/junior-si-pi-and-packaging-engineer) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR |
| 66 | [PD Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10608596/pd-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Software Development) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 67 | [PD Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10419313/pd-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Software Development) | Austin, Texas, USA; Cupertino, California, USA |
| 68 | [PD Methodology Engineer, Annapurna Labs - Cloud Scale Machine Learning](https://www.amazon.jobs/en/jobs/10596230/pd-methodology-engineer-annapurna-labs-cloud-scale-machine-learning) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - Cloud Scale Machine Learning | Austin, Texas, USA; Cupertino, California, USA |
| 69 | [Package Engineer, Annapurna Labs - AI Silicon Packaging](https://www.amazon.jobs/en/jobs/10586331/package-engineer-annapurna-labs-ai-silicon-packaging) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - AI Silicon Packaging | Tempe, Arizona, USA; Austin, Texas, USA |
| 70 | [Package Layout Design Engineer , Annapurna Labs - AI Silicon Packaging](https://www.amazon.jobs/en/jobs/10499241/package-layout-design-engineer-annapurna-labs-ai-silicon-packaging) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - AI Silicon Packaging | Tempe, Arizona, USA; Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 71 | [Physical Design Engineer](https://www.amazon.jobs/en/jobs/10530739/physical-design-engineer) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Tel Aviv-Yafo, Tel Aviv, ISR |
| 72 | [Physical Design Engineer](https://www.amazon.jobs/en/jobs/10498476/physical-design-engineer) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 73 | [Physical Design Engineer](https://www.amazon.jobs/en/jobs/10466432/physical-design-engineer) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 74 | [Physical Design Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10560560/physical-design-engineer-amazon-leo) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | San Diego, California, USA |
| 75 | [Principal Engineer, Hardware Development - Signal Integrity, AWS Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10612992/principal-engineer-hardware-development-signal-integrity-aws-hardware-engineering-services) | DFT·PD·아날로그/PHY | AWS — Hardware Development - Signal Integrity, AWS Hardware Engineering Services | Seattle, Washington, USA; Portland, Oregon, USA; Cupertino, California, USA |
| 76 | [SOC Top Level Physical Design Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10608592/soc-top-level-physical-design-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 77 | [SOC Top Level Physical Design Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10608593/soc-top-level-physical-design-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 78 | [SOC Top Level Physical Design Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10416604/soc-top-level-physical-design-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 79 | [Senior DFT Engineer](https://www.amazon.jobs/en/jobs/10409912/senior-dft-engineer) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 80 | [Senior Mixed-Signal Modeling Engineer, Leo RFIC](https://www.amazon.jobs/en/jobs/10609770/senior-mixed-signal-modeling-engineer-leo-rfic) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) — Leo RFIC | Sunnyvale, California, USA; Redmond, Washington, USA |
| 81 | [Senior SI/PI Engineer, NPD](https://www.amazon.jobs/en/jobs/10611015/senior-si-pi-engineer-npd) | DFT·PD·아날로그/PHY | AWS — NPD | Taipei City, TWN; Hsinchu City, TWN |
| 82 | [Senior UCIe PHY Expert, MLA Technology](https://www.amazon.jobs/en/jobs/10385469/senior-ucie-phy-expert-mla-technology) | DFT·PD·아날로그/PHY | Annapurna Labs — MLA Technology | Austin, Texas, USA |
| 83 | [Signal & Power Integrity Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10559977/signal-power-integrity-engineer-amazon-leo) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Redmond, Washington, USA |
| 84 | [Signal & Power Integrity Engineer, Annapurna Labs - AI Silicon Packaging](https://www.amazon.jobs/en/jobs/10532320/signal-power-integrity-engineer-annapurna-labs-ai-silicon-packaging) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - AI Silicon Packaging | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 85 | [Signal Integrity & Power Integrity Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10487470/signal-integrity-power-integrity-engineer-amazon-leo) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Redmond, Washington, USA |
| 86 | [Signal Integrity Engineer, Amazon Leo Government](https://www.amazon.jobs/en/jobs/10398453/signal-integrity-engineer-amazon-leo-government) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo Government | Northridge, California, USA |
| 87 | [Signal Integrity HDE, PCIe & Signal Integrity Team](https://www.amazon.jobs/en/jobs/10600433/signal-integrity-hde-pcie-signal-integrity-team) | DFT·PD·아날로그/PHY | AWS — PCIe & Signal Integrity Team | Seattle, Washington, USA |
| 88 | [Signal/Power Integrity Eng, Annapurna Labs](https://www.amazon.jobs/en/jobs/10625903/signal-power-integrity-eng-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA |
| 89 | [SoC Power Analysis Student, Graviton Server](https://www.amazon.jobs/en/jobs/10616374/soc-power-analysis-student-graviton-server) | DFT·PD·아날로그/PHY | Annapurna Labs — Graviton Server | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 90 | [SoC Power Analysis and Optimization Engineer, Graviton Team](https://www.amazon.jobs/en/jobs/3155214/soc-power-analysis-and-optimization-engineer-graviton-team) | DFT·PD·아날로그/PHY | Annapurna Labs — Graviton Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 91 | [SoC Power Engineer, Annapurna Labs - Cloud Scale Machine Learning](https://www.amazon.jobs/en/jobs/10509682/soc-power-engineer-annapurna-labs-cloud-scale-machine-learning) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - Cloud Scale Machine Learning | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 92 | [SoC Power Engineer, Graviton Team](https://www.amazon.jobs/en/jobs/10596400/soc-power-engineer-graviton-team) | DFT·PD·아날로그/PHY | Annapurna Labs — Graviton Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 93 | [Sr SerDes Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10618491/sr-serdes-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA |
| 94 | [Sr. EMIR Engineer, Annapurna Labs - Cloud Scale Machine Learning](https://www.amazon.jobs/en/jobs/10444125/sr-emir-engineer-annapurna-labs-cloud-scale-machine-learning) | DFT·PD·아날로그/PHY | AWS — Annapurna Labs - Cloud Scale Machine Learning | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 95 | [Sr. Hardware Development Engineer, PCIe Manufacturing, PCIe & Signal Integrity Team](https://www.amazon.jobs/en/jobs/10515106/sr-hardware-development-engineer-pcie-manufacturing-pcie-signal-integrity-team) | DFT·PD·아날로그/PHY | AWS — PCIe Manufacturing, PCIe & Signal Integrity Team | Seattle, Washington, USA; Portland, Oregon, USA; Cupertino, California, USA |
| 96 | [Sr. Implementation Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10607844/sr-implementation-engineer-amazon-leo) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; San Diego, California, USA |
| 97 | [Sr. Implementation Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10572766/sr-implementation-engineer-amazon-leo) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; San Diego, California, USA |
| 98 | [Sr. PD Methodology Engineer, Annapurna Labs - Cloud Scale Machine Learning](https://www.amazon.jobs/en/jobs/10583678/sr-pd-methodology-engineer-annapurna-labs-cloud-scale-machine-learning) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - Cloud Scale Machine Learning | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 99 | [Sr. Package Engineer, Annapurna Labs - AI Silicon Packaging](https://www.amazon.jobs/en/jobs/10584450/sr-package-engineer-annapurna-labs-ai-silicon-packaging) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - AI Silicon Packaging | Tempe, Arizona, USA; Austin, Texas, USA |
| 100 | [Sr. Package Layout Engineer, Annapurna Labs - AI Silicon Packaging](https://www.amazon.jobs/en/jobs/10465871/sr-package-layout-engineer-annapurna-labs-ai-silicon-packaging) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - AI Silicon Packaging | Tempe, Arizona, USA; Austin, Texas, USA; Portland, Oregon, USA; Cupertino, California, USA |
| 101 | [Sr. Physical Design Engineer - Static Timing Analysis, Annapurna Labs, Cloud Scale Machine Learning](https://www.amazon.jobs/en/jobs/10613355/sr-physical-design-engineer-static-timing-analysis-annapurna-labs-cloud-scale-machine-learning) | DFT·PD·아날로그/PHY | AWS — Annapurna Labs, Cloud Scale Machine Learning | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 102 | [Sr. Physical Design Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10608597/sr-physical-design-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 103 | [Sr. Physical Design Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10485342/sr-physical-design-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 104 | [Sr. Physical Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10409011/sr-physical-design-verification-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | AWS — Annapurna Labs | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 105 | [Sr. RFIC Design Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10609910/sr-rfic-design-engineer-amazon-leo) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | San Diego, California, USA |
| 106 | [Sr. Signal & Power Integrity Engineer, Annapurna Labs - AI Silicon Packaging](https://www.amazon.jobs/en/jobs/10622838/sr-signal-power-integrity-engineer-annapurna-labs-ai-silicon-packaging) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs - AI Silicon Packaging | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 107 | [Sr. Signal Integrity / Power Integrity Engineer, Annapurna Labs, Machine Learning Hardware](https://www.amazon.jobs/en/jobs/10625831/sr-signal-integrity-power-integrity-engineer-annapurna-labs-machine-learning-hardware) | DFT·PD·아날로그/PHY | Annapurna Labs — Annapurna Labs, Machine Learning Hardware | Austin, Texas, USA |
| 108 | [Sr. Signal Integrity HDE, PCIe & Signal Integrity Team](https://www.amazon.jobs/en/jobs/10515105/sr-signal-integrity-hde-pcie-signal-integrity-team) | DFT·PD·아날로그/PHY | AWS — PCIe & Signal Integrity Team | Seattle, Washington, USA; Portland, Oregon, USA |
| 109 | [Sr. Signal Integrity and Power Integrity Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10487469/sr-signal-integrity-and-power-integrity-engineer-amazon-leo) | DFT·PD·아날로그/PHY | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Redmond, Washington, USA |
| 110 | [Sr. Thermal & Mechanical Packaging Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10564208/sr-thermal-mechanical-packaging-engineer-annapurna-labs) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Austin, Texas, USA |
| 111 | [Technical Leader Physical Design](https://www.amazon.jobs/en/jobs/10496647/technical-leader-physical-design) | DFT·PD·아날로그/PHY | Annapurna Labs (Software Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 112 | [Technical Leader Physical Design](https://www.amazon.jobs/en/jobs/10467277/technical-leader-physical-design) | DFT·PD·아날로그/PHY | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 113 | [ASIC Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10572768/asic-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; San Diego, California, USA |
| 114 | [ASIC Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/3189504/asic-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 115 | [ASIC Formal Verification Engineer I, Annapurna Labs](https://www.amazon.jobs/en/jobs/10597433/asic-formal-verification-engineer-i-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 116 | [ASIC Verification Engineer, Ring/Blink ASIC Team](https://www.amazon.jobs/en/jobs/10576447/asic-verification-engineer-ring-blink-asic-team) | 설계 검증(DV) | Amazon Devices / Ring-Key-Blink — Ring/Blink ASIC Team | North Reading, Massachusetts, USA |
| 117 | [Applied Scientist II, Formal Verification](https://www.amazon.jobs/en/jobs/10623357/applied-scientist-ii-formal-verification) | 설계 검증(DV) | Annapurna Labs — Formal Verification | Cupertino, California, USA |
| 118 | [CPU Verification Engineer, Verification Team](https://www.amazon.jobs/en/jobs/10484026/cpu-verification-engineer-verification-team) | 설계 검증(DV) | Annapurna Labs — Verification Team | Haifa, Haifa, ISR |
| 119 | [Design Verification Engineer - technical lead, Annapurna Labs](https://www.amazon.jobs/en/jobs/10572515/design-verification-engineer-technical-lead-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Toronto, Ontario, CAN |
| 120 | [Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10627207/design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA |
| 121 | [Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10597294/design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Irvine, California, USA; San Diego, California, USA |
| 122 | [Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10616046/design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Toronto, Ontario, CAN |
| 123 | [Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10532796/design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Software Development) | Cupertino, California, USA |
| 124 | [Design Verification Engineer, Leo Payload FPGA](https://www.amazon.jobs/en/jobs/10583258/design-verification-engineer-leo-payload-fpga) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) — Leo Payload FPGA | Sunnyvale, California, USA |
| 125 | [Design Verification Engineer, Silicon and Systems Group](https://www.amazon.jobs/en/jobs/10590244/design-verification-engineer-silicon-and-systems-group) | 설계 검증(DV) | Amazon Devices / Hardware & eero — Silicon and Systems Group | Bengaluru, Karnataka, IND |
| 126 | [Design Verification Lead, Nitro Team](https://www.amazon.jobs/en/jobs/10555899/design-verification-lead-nitro-team) | 설계 검증(DV) | Annapurna Labs — Nitro Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 127 | [Formal Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10608292/formal-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 128 | [Formal Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10583059/formal-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 129 | [HW DV Engineer, Silicon Validation, Annapurna Labs](https://www.amazon.jobs/en/jobs/10619170/hw-dv-engineer-silicon-validation-annapurna-labs) | 설계 검증(DV) | Annapurna Labs — Silicon Validation, Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 130 | [Junior ASIC Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10624756/junior-asic-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | San Diego, California, USA |
| 131 | [Junior ASIC Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10560753/junior-asic-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; San Diego, California, USA |
| 132 | [Lead ASIC Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10438054/lead-asic-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 133 | [MLA Design Verification Engineer I, Annapurna Labs](https://www.amazon.jobs/en/jobs/10604657/mla-design-verification-engineer-i-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 134 | [MLA Design Verification Engineer I, Annapurna Labs](https://www.amazon.jobs/en/jobs/10580940/mla-design-verification-engineer-i-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Cupertino, California, USA |
| 135 | [MLA Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10626371/mla-design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Cupertino, California, USA |
| 136 | [MLA Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10564528/mla-design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 137 | [MLA Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10391903/mla-design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Software Development) | Austin, Texas, USA; Cupertino, California, USA |
| 138 | [MLA IP Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10562345/mla-ip-design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Software Development) | Austin, Texas, USA; Cupertino, California, USA |
| 139 | [MLA IP Design Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10543795/mla-ip-design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Applied Science) | Cupertino, California, USA |
| 140 | [Pre-Silicon Verification Engineer](https://www.amazon.jobs/en/jobs/10455113/pre-silicon-verification-engineer) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR |
| 141 | [Principal Design Verification Engineer , Annapurna Labs](https://www.amazon.jobs/en/jobs/10599291/principal-design-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Cupertino, California, USA |
| 142 | [Satellite Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10618963/satellite-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; San Diego, California, USA |
| 143 | [Satellite Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10493552/satellite-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Sunnyvale, California, USA; San Diego, California, USA |
| 144 | [Satellite Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10414338/satellite-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 145 | [Senior Design Verification Engineer, SSG](https://www.amazon.jobs/en/jobs/10497414/senior-design-verification-engineer-ssg) | 설계 검증(DV) | Amazon Devices / Hardware & eero — SSG | Bengaluru, Karnataka, IND |
| 146 | [Senior Formal Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10583054/senior-formal-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 147 | [Senior Verification Tech Lead, Graviton Team](https://www.amazon.jobs/en/jobs/10479983/senior-verification-tech-lead-graviton-team) | 설계 검증(DV) | Annapurna Labs — Graviton Team | Tel Aviv-Yafo, Tel Aviv, ISR |
| 148 | [Software Engineer, System Verification, Graviton Team](https://www.amazon.jobs/en/jobs/10575582/software-engineer-system-verification-graviton-team) | 설계 검증(DV) | Annapurna Labs — System Verification, Graviton Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 149 | [Sr MLA DV Engineer, Cloud-Scale Machine Learning Acceleration - Annapurna Labs](https://www.amazon.jobs/en/jobs/10389921/sr-mla-dv-engineer-cloud-scale-machine-learning-acceleration-annapurna-labs) | 설계 검증(DV) | Annapurna Labs — Cloud-Scale Machine Learning Acceleration - Annapurna Labs | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 150 | [Sr MLA Design Verification Engineer, Cloud-Scale Machine Learning Acceleration - Annapurna Labs](https://www.amazon.jobs/en/jobs/10391904/sr-mla-design-verification-engineer-cloud-scale-machine-learning-acceleration-annapurna-labs) | 설계 검증(DV) | Annapurna Labs — Cloud-Scale Machine Learning Acceleration - Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 151 | [Sr SOC Verification Engineer, Cloud-Scale Machine Learning Acceleration - Annapurna Labs](https://www.amazon.jobs/en/jobs/3193440/sr-soc-verification-engineer-cloud-scale-machine-learning-acceleration-annapurna-labs) | 설계 검증(DV) | Annapurna Labs — Cloud-Scale Machine Learning Acceleration - Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 152 | [Sr. ASIC Emulation Engineer – HW&SW , Amazon Leo](https://www.amazon.jobs/en/jobs/10520516/sr-asic-emulation-engineer-hw-sw-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Sunnyvale, California, USA |
| 153 | [Sr. Design Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10519876/sr-design-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Sunnyvale, California, USA; Irvine, California, USA; San Diego, California, USA |
| 154 | [Sr. Formal Verification Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10515790/sr-formal-verification-engineer-amazon-leo) | 설계 검증(DV) | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 155 | [Sr. Formal Verification Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10484051/sr-formal-verification-engineer-annapurna-labs) | 설계 검증(DV) | Annapurna Labs (Software Development) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 156 | [Verification Engineer](https://www.amazon.jobs/en/jobs/10612156/verification-engineer) | 설계 검증(DV) | Annapurna Labs (Software Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 157 | [Verification Engineer](https://www.amazon.jobs/en/jobs/10503245/verification-engineer) | 설계 검증(DV) | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 158 | [Verification Engineer, Graviton Team](https://www.amazon.jobs/en/jobs/10605544/verification-engineer-graviton-team) | 설계 검증(DV) | Annapurna Labs — Graviton Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 159 | [Verification Student, Nitro Team](https://www.amazon.jobs/en/jobs/10611002/verification-student-nitro-team) | 설계 검증(DV) | Annapurna Labs — Nitro Team | Tel Aviv-Yafo, Tel Aviv, ISR |
| 160 | [Verification Team Lead, Graviton Team](https://www.amazon.jobs/en/jobs/10608603/verification-team-lead-graviton-team) | 설계 검증(DV) | Annapurna Labs — Graviton Team | Tel Aviv-Yafo, Tel Aviv, ISR |
| 161 | [Verification student](https://www.amazon.jobs/en/jobs/10612746/verification-student) | 설계 검증(DV) | Annapurna Labs (Software Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 162 | [Embedded Software Dev Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10525033/embedded-software-dev-engineer-amazon-leo) | 펌웨어·부트·BSP·BMC | Amazon Devices / Project Kuiper (Amazon Leo) (Software Development) | Redmond, Washington, USA; San Diego, California, USA |
| 163 | [Embedded Sr. Software Development Engineer, Hardware Compute Group](https://www.amazon.jobs/en/jobs/10605387/embedded-sr-software-development-engineer-hardware-compute-group) | 펌웨어·부트·BSP·BMC | Amazon Devices — Hardware Compute Group | Sunnyvale, California, USA |
| 164 | [Security Engineer SoC, Devices and Services Security](https://www.amazon.jobs/en/jobs/10598274/security-engineer-soc-devices-and-services-security) | 펌웨어·부트·BSP·BMC | Amazon Security — Devices and Services Security | Seattle, Washington, USA |
| 165 | [Security Engineer SoC, Devices and Services Security](https://www.amazon.jobs/en/jobs/10568254/security-engineer-soc-devices-and-services-security) | 펌웨어·부트·BSP·BMC | Amazon Security — Devices and Services Security | Seattle, Washington, USA |
| 166 | [Security Engineer SoC, Devices and Services Security](https://www.amazon.jobs/en/jobs/10384840/security-engineer-soc-devices-and-services-security) | 펌웨어·부트·BSP·BMC | Amazon Security — Devices and Services Security | Sunnyvale, California, USA; Seattle, Washington, USA |
| 167 | [Software Developer - Platform BSP Engineer, SSG](https://www.amazon.jobs/en/jobs/10574424/software-developer-platform-bsp-engineer-ssg) | 펌웨어·부트·BSP·BMC | Amazon Devices / Hardware & eero — SSG | Bengaluru, Karnataka, IND |
| 168 | [Software Development Engineer - Embedded, Amazon Leo, Amazon Leo](https://www.amazon.jobs/en/jobs/10599298/software-development-engineer-embedded-amazon-leo-amazon-leo) | 펌웨어·부트·BSP·BMC | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo, Amazon Leo | Sunnyvale, California, USA; Redmond, Washington, USA |
| 169 | [Software Development Engineer – Embedded Networking, Amazon Leo Optical Inter-Satellite Link](https://www.amazon.jobs/en/jobs/10581073/software-development-engineer-embedded-networking-amazon-leo-optical-inter-satellite-link) | 펌웨어·부트·BSP·BMC | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo Optical Inter-Satellite Link | Sunnyvale, California, USA; Redmond, Washington, USA; Northridge, California, USA |
| 170 | [Software Development Engineer, Amazon Leo, Embedded Platform](https://www.amazon.jobs/en/jobs/10599299/software-development-engineer-amazon-leo-embedded-platform) | 펌웨어·부트·BSP·BMC | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo, Embedded Platform | Sunnyvale, California, USA; Redmond, Washington, USA |
| 171 | [Sr SDE - Embedded Platform, Amazon Leo](https://www.amazon.jobs/en/jobs/10601723/sr-sde-embedded-platform-amazon-leo) | 펌웨어·부트·BSP·BMC | Amazon Devices / Project Kuiper (Amazon Leo) (Software Development) | Sunnyvale, California, USA |
| 172 | [Senior Software Dev Engineer, EC2 Hyperplane](https://www.amazon.jobs/en/jobs/10569102/senior-software-dev-engineer-ec2-hyperplane) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Hyperplane | Seattle, Washington, USA |
| 173 | [Senior Software Dev Engineer, EC2 Hyperplane](https://www.amazon.jobs/en/jobs/10569106/senior-software-dev-engineer-ec2-hyperplane) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 Hyperplane | Seattle, Washington, USA |
| 174 | [Senior Software Development Engineer, AWS EC2 Hyperplane](https://www.amazon.jobs/en/jobs/10625764/senior-software-development-engineer-aws-ec2-hyperplane) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — AWS EC2 Hyperplane | Seattle, Washington, USA |
| 175 | [Senior Software Development Engineer, AWS EC2 Hyperplane](https://www.amazon.jobs/en/jobs/10617820/senior-software-development-engineer-aws-ec2-hyperplane) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — AWS EC2 Hyperplane | Seattle, Washington, USA |
| 176 | [Senior Software Development Engineer, AWS EC2 Hyperplane](https://www.amazon.jobs/en/jobs/10394041/senior-software-development-engineer-aws-ec2-hyperplane) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — AWS EC2 Hyperplane | Santa Clara, California, USA |
| 177 | [Senior Software Development Engineer, Amazon Leo Optical Inter-Satellite Link](https://www.amazon.jobs/en/jobs/10509436/senior-software-development-engineer-amazon-leo-optical-inter-satellite-link) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo Optical Inter-Satellite Link | Sunnyvale, California, USA; Redmond, Washington, USA; Northridge, California, USA |
| 178 | [Senior Software Development Engineer, Amazon Leo Optical Inter-Satellite Link](https://www.amazon.jobs/en/jobs/10500154/senior-software-development-engineer-amazon-leo-optical-inter-satellite-link) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo Optical Inter-Satellite Link | Redmond, Washington, USA; Northridge, California, USA |
| 179 | [Senior Software Development Engineer, EC2 VPC](https://www.amazon.jobs/en/jobs/3089888/senior-software-development-engineer-ec2-vpc) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — EC2 VPC | San Diego, California, USA |
| 180 | [Software Development Engineer, Network Product Development](https://www.amazon.jobs/en/jobs/3187422/software-development-engineer-network-product-development) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | AWS — Network Product Development | Cupertino, California, USA |
| 181 | [2027 Software Dev Engineer Internship, AWS EC2](https://www.amazon.jobs/en/jobs/10615428/2027-software-dev-engineer-internship-aws-ec2) | 커널·디바이스 드라이버·가상화 | Amazon Student Programs — AWS EC2 | Berlin, Berlin, DEU |
| 182 | [Senior SDE- Kernel Engineer, SSG](https://www.amazon.jobs/en/jobs/10627158/senior-sde-kernel-engineer-ssg) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Hardware & eero — SSG | Bengaluru, Karnataka, IND |
| 183 | [Senior SDE- Kernel Engineer, SSG](https://www.amazon.jobs/en/jobs/10615371/senior-sde-kernel-engineer-ssg) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Hardware & eero — SSG | Bengaluru, Karnataka, IND |
| 184 | [Senior Software Engineer , VirtSat Team](https://www.amazon.jobs/en/jobs/10553005/senior-software-engineer-virtsat-team) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Project Kuiper (Amazon Leo) — VirtSat Team | Redmond, Washington, USA |
| 185 | [Software Dev Engineer](https://www.amazon.jobs/en/jobs/10467304/software-dev-engineer) | 커널·디바이스 드라이버·가상화 | Amazon Student Programs (Software Development) | Berlin, Berlin, DEU; Dresden, Saxony, DEU |
| 186 | [Software Dev Engineer (Embedded Development), Amazon Devices - Ring & Blink](https://www.amazon.jobs/en/jobs/10589671/software-dev-engineer-embedded-development-amazon-devices-ring-blink) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Ring-Key-Blink — Amazon Devices - Ring & Blink | Cambridge, England, GBR |
| 187 | [Software Dev Engineer - Embedded Development](https://www.amazon.jobs/en/jobs/10492700/software-dev-engineer-embedded-development) | 커널·디바이스 드라이버·가상화 | Amazon Student Programs (Software Development) | Berlin, Berlin, DEU |
| 188 | [Software Dev Engineer - Embedded Development (Linux), Amazon Linux](https://www.amazon.jobs/en/jobs/10492651/software-dev-engineer-embedded-development-linux-amazon-linux) | 커널·디바이스 드라이버·가상화 | Amazon Student Programs — Amazon Linux | Dresden, Saxony, DEU |
| 189 | [Software Dev Engineer - Embedded Development - Low Level, EC2 Live Migration](https://www.amazon.jobs/en/jobs/10512477/software-dev-engineer-embedded-development-low-level-ec2-live-migration) | 커널·디바이스 드라이버·가상화 | Amazon Student Programs — EC2 Live Migration | Dresden, Saxony, DEU |
| 190 | [Software Development Engineer , Leo Secure Communications Team](https://www.amazon.jobs/en/jobs/10517077/software-development-engineer-leo-secure-communications-team) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Project Kuiper (Amazon Leo) — Leo Secure Communications Team | Redmond, Washington, USA |
| 191 | [Software Development Engineer, Leo Flight Software Team](https://www.amazon.jobs/en/jobs/10553001/software-development-engineer-leo-flight-software-team) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Project Kuiper (Amazon Leo) — Leo Flight Software Team | Redmond, Washington, USA |
| 192 | [Software Development Engineer, Leo Flight Software Team](https://www.amazon.jobs/en/jobs/10553002/software-development-engineer-leo-flight-software-team) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Project Kuiper (Amazon Leo) — Leo Flight Software Team | Redmond, Washington, USA |
| 193 | [Software Development Engineer, Leo Flight Software Team](https://www.amazon.jobs/en/jobs/10507170/software-development-engineer-leo-flight-software-team) | 커널·디바이스 드라이버·가상화 | Amazon Devices / Project Kuiper (Amazon Leo) — Leo Flight Software Team | Redmond, Washington, USA |
| 194 | [AI Hardware Systems Manager, Annapurna Labs, Trainium Machine Learning Fleet Operations](https://www.amazon.jobs/en/jobs/10409010/ai-hardware-systems-manager-annapurna-labs-trainium-machine-learning-fleet-operations) | 엔지니어링 매니저 | Annapurna Labs — Annapurna Labs, Trainium Machine Learning Fleet Operations | Austin, Texas, USA |
| 195 | [ASIC Design Manager, Silicon and Systems Group](https://www.amazon.jobs/en/jobs/10517462/asic-design-manager-silicon-and-systems-group) | 엔지니어링 매니저 | Amazon Devices / Hardware & eero — Silicon and Systems Group | Boise, Idaho, USA |
| 196 | [Cloud Hardware Development Manager, AWS Gen AI & ML Servers](https://www.amazon.jobs/en/jobs/10612894/cloud-hardware-development-manager-aws-gen-ai-ml-servers) | 엔지니어링 매니저 | AWS — AWS Gen AI & ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 197 | [Cloud Hardware Development Manager, Machine Learning Annapurna - System Integration](https://www.amazon.jobs/en/jobs/10620355/cloud-hardware-development-manager-machine-learning-annapurna-system-integration) | 엔지니어링 매니저 | Annapurna Labs — Machine Learning Annapurna - System Integration | Austin, Texas, USA; Seattle, Washington, USA |
| 198 | [Design Verification Manager, Amazon Leo](https://www.amazon.jobs/en/jobs/10622464/design-verification-manager-amazon-leo) | 엔지니어링 매니저 | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Sunnyvale, California, USA |
| 199 | [Design Verification Manager, SSG](https://www.amazon.jobs/en/jobs/10481539/design-verification-manager-ssg) | 엔지니어링 매니저 | Amazon Devices / Hardware & eero — SSG | Bengaluru, Karnataka, IND |
| 200 | [Director, Analog IP Design , Analog IP Design](https://www.amazon.jobs/en/jobs/10492052/director-analog-ip-design-analog-ip-design) | 엔지니어링 매니저 | AWS — Analog IP Design , Analog IP Design | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 201 | [Director, HW Engineering, AWS EC2](https://www.amazon.jobs/en/jobs/10573828/director-hw-engineering-aws-ec2) | 엔지니어링 매니저 | AWS — HW Engineering, AWS EC2 | Seattle, Washington, USA; Cupertino, California, USA |
| 202 | [Engineering Manager - EDA Silicon Infrastructure, Annapurna ML](https://www.amazon.jobs/en/jobs/10600398/engineering-manager-eda-silicon-infrastructure-annapurna-ml) | 엔지니어링 매니저 | Annapurna Labs — Annapurna ML | Austin, Texas, USA |
| 203 | [Hardware Development Manager, AWS MainStream Compute](https://www.amazon.jobs/en/jobs/10569349/hardware-development-manager-aws-mainstream-compute) | 엔지니어링 매니저 | AWS — AWS MainStream Compute | Cupertino, California, USA |
| 204 | [Hardware Development Manager, In Rack Power](https://www.amazon.jobs/en/jobs/10569702/hardware-development-manager-in-rack-power) | 엔지니어링 매니저 | AWS — In Rack Power | Austin, Texas, USA |
| 205 | [Manager, Cloud Hardware Development, Storage and Specialized Servers](https://www.amazon.jobs/en/jobs/10617963/manager-cloud-hardware-development-storage-and-specialized-servers) | 엔지니어링 매니저 | AWS — Cloud Hardware Development, Storage and Specialized Servers | Seattle, Washington, USA; Cupertino, California, USA |
| 206 | [Manager, Hardware Development - GPU/Accelerator, Annapurna ML Trainium](https://www.amazon.jobs/en/jobs/10547049/manager-hardware-development-gpu-accelerator-annapurna-ml-trainium) | 엔지니어링 매니저 | Annapurna Labs — Hardware Development - GPU/Accelerator, Annapurna ML Trainium | Austin, Texas, USA |
| 207 | [Manager, Software Development, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10574728/manager-software-development-ec2-core-compute) | 엔지니어링 매니저 | AWS — Software Development, EC2 Core Compute | Berlin, Berlin, DEU |
| 208 | [Manager, Software Development, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10570288/manager-software-development-ec2-core-compute) | 엔지니어링 매니저 | AWS — Software Development, EC2 Core Compute | Berlin, Berlin, DEU |
| 209 | [Physical Design Verification Manager, Annapurna Labs](https://www.amazon.jobs/en/jobs/10438086/physical-design-verification-manager-annapurna-labs) | 엔지니어링 매니저 | Annapurna Labs (Applied Science) | Austin, Texas, USA; Cupertino, California, USA |
| 210 | [Senior Manager , Analog IP Design , Analog IP Design](https://www.amazon.jobs/en/jobs/10582182/senior-manager-analog-ip-design-analog-ip-design) | 엔지니어링 매니저 | Annapurna Labs — Analog IP Design , Analog IP Design | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 211 | [Senior Manager, EC2 Nitro, EC2 Nitro](https://www.amazon.jobs/en/jobs/10501650/senior-manager-ec2-nitro-ec2-nitro) | 엔지니어링 매니저 | AWS — EC2 Nitro, EC2 Nitro | Seattle, Washington, USA |
| 212 | [Senior Software Development Manager, EC2 Nitro](https://www.amazon.jobs/en/jobs/10622443/senior-software-development-manager-ec2-nitro) | 엔지니어링 매니저 | AWS — EC2 Nitro | Seattle, Washington, USA |
| 213 | [Senior Software Development Manager, EC2 Nitro Card Software, EC2 Core Compute](https://www.amazon.jobs/en/jobs/10612650/senior-software-development-manager-ec2-nitro-card-software-ec2-core-compute) | 엔지니어링 매니저 | AWS — EC2 Nitro Card Software, EC2 Core Compute | Seattle, Washington, USA |
| 214 | [Software Development Manager (EC2 Nitro), EC2 Trust, Health and Monitoring](https://www.amazon.jobs/en/jobs/10414077/software-development-manager-ec2-nitro-ec2-trust-health-and-monitoring) | 엔지니어링 매니저 | AWS — EC2 Trust, Health and Monitoring | Seattle, Washington, USA |
| 215 | [Software Development Manager -  Core distro, Amazon Linux](https://www.amazon.jobs/en/jobs/10381610/software-development-manager-core-distro-amazon-linux) | 엔지니어링 매니저 | AWS — Amazon Linux | Seattle, Washington, USA |
| 216 | [Software Development Manager - Compiler](https://www.amazon.jobs/en/jobs/3174232/software-development-manager-compiler) | 엔지니어링 매니저 | Annapurna Labs (Software Development) | Cupertino, California, USA |
| 217 | [Software Development Manager - E](https://www.amazon.jobs/en/jobs/10621670/software-development-manager-e) | 엔지니어링 매니저 | Annapurna Labs (Software Development) | Haifa, Haifa, ISR |
| 218 | [Software Development Manager - NKI Compiler, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10479631/software-development-manager-nki-compiler-aws-neuron-annapurna-labs) | 엔지니어링 매니저 | Annapurna Labs — AWS Neuron, Annapurna Labs | Cupertino, California, USA |
| 219 | [Software Development Manager, AWS EBS Data Plane - Durability Engine](https://www.amazon.jobs/en/jobs/10468890/software-development-manager-aws-ebs-data-plane-durability-engine) | 엔지니어링 매니저 | AWS — AWS EBS Data Plane - Durability Engine | Tel Aviv-Yafo, Tel Aviv, ISR |
| 220 | [Software Development Manager, AWS Elastic Block Store (EBS) Data Plane](https://www.amazon.jobs/en/jobs/10601716/software-development-manager-aws-elastic-block-store-ebs-data-plane) | 엔지니어링 매니저 | AWS — AWS Elastic Block Store (EBS) Data Plane | Seattle, Washington, USA |
| 221 | [Software Development Manager, AWS Generative AI & ML Servers](https://www.amazon.jobs/en/jobs/10614049/software-development-manager-aws-generative-ai-ml-servers) | 엔지니어링 매니저 | AWS — AWS Generative AI & ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 222 | [Software Development Manager, EBS Server Agility](https://www.amazon.jobs/en/jobs/10577595/software-development-manager-ebs-server-agility) | 엔지니어링 매니저 | AWS — EBS Server Agility | Boston, Massachusetts, USA |
| 223 | [Software Development Manager, EC2 Nitro Specialized Instance team](https://www.amazon.jobs/en/jobs/10556956/software-development-manager-ec2-nitro-specialized-instance-team) | 엔지니어링 매니저 | AWS — EC2 Nitro Specialized Instance team | Seattle, Washington, USA |
| 224 | [Software Development Manager, Embedded SW, Amazon Leo](https://www.amazon.jobs/en/jobs/10606586/software-development-manager-embedded-sw-amazon-leo) | 엔지니어링 매니저 | Amazon Devices / Project Kuiper (Amazon Leo) — Embedded SW, Amazon Leo | Redmond, Washington, USA |
| 225 | [Software Development Manager, In Rack Power](https://www.amazon.jobs/en/jobs/10600463/software-development-manager-in-rack-power) | 엔지니어링 매니저 | AWS — In Rack Power | Seattle, Washington, USA |
| 226 | [Software Development Manager, Linux Kernel, Amazon Linux](https://www.amazon.jobs/en/jobs/10381165/software-development-manager-linux-kernel-amazon-linux) | 엔지니어링 매니저 | AWS — Linux Kernel, Amazon Linux | Dresden, Saxony, DEU |
| 227 | [Software Development Manager, SageMaker Training](https://www.amazon.jobs/en/jobs/10575313/software-development-manager-sagemaker-training) | 엔지니어링 매니저 | AWS — SageMaker Training | Santa Clara, California, USA |
| 228 | [Sr Manager Package SIPI, Annapurna Labs](https://www.amazon.jobs/en/jobs/10591572/sr-manager-package-sipi-annapurna-labs) | 엔지니어링 매니저 | Annapurna Labs (Applied Science) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 229 | [Sr Software Development Manager, EC2](https://www.amazon.jobs/en/jobs/10516200/sr-software-development-manager-ec2) | 엔지니어링 매니저 | AWS — EC2 | Seattle, Washington, USA; San Diego, California, USA |
| 230 | [Sr. ASIC Manager, Annapurna Labs](https://www.amazon.jobs/en/jobs/10624369/sr-asic-manager-annapurna-labs) | 엔지니어링 매니저 | Annapurna Labs (Hardware Development) | Austin, Texas, USA; Cupertino, California, USA |
| 231 | [Sr. Manager, Foundation IP (Standard Cells & Memories),, Annapurna Labs](https://www.amazon.jobs/en/jobs/10586245/sr-manager-foundation-ip-standard-cells-memories-annapurna-labs) | 엔지니어링 매니저 | Annapurna Labs — Foundation IP (Standard Cells & Memories),, Annapurna Labs | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 232 | [Sr. Manager, Physical Design Engineering, Annapurna Labs](https://www.amazon.jobs/en/jobs/10507605/sr-manager-physical-design-engineering-annapurna-labs) | 엔지니어링 매니저 | Annapurna Labs — Physical Design Engineering, Annapurna Labs | Toronto, Ontario, CAN |
| 233 | [Sr. Manager, Post-Silicon Eng, AWS Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10585890/sr-manager-post-silicon-eng-aws-hardware-engineering-services) | 엔지니어링 매니저 | AWS — Post-Silicon Eng, AWS Hardware Engineering Services | Seattle, Washington, USA |
| 234 | [Sr. Software Development Manager - Compiler, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/3175108/sr-software-development-manager-compiler-aws-neuron-annapurna-labs) | 엔지니어링 매니저 | Annapurna Labs — AWS Neuron, Annapurna Labs | Toronto, Ontario, CAN |
| 235 | [ML Systems Software Development Engineer Intern, Annapurna Labs - 2027](https://www.amazon.jobs/en/jobs/10538066/ml-systems-software-development-engineer-intern-annapurna-labs-2027) | ML 시스템 성능·인프라 | Annapurna Labs — Annapurna Labs - 2027 | Toronto, Ontario, CAN |
| 236 | [Machine Learning Engineer, SageMaker AI Inference](https://www.amazon.jobs/en/jobs/10588004/machine-learning-engineer-sagemaker-ai-inference) | ML 시스템 성능·인프라 | AWS — SageMaker AI Inference | Bellevue, Washington, USA |
| 237 | [Machine Learning Performance Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10589075/machine-learning-performance-engineer-annapurna-labs) | ML 시스템 성능·인프라 | AWS — Annapurna Labs | Tel Aviv-Yafo, Tel Aviv, ISR |
| 238 | [Machine learning engineer II, AWS Inference Optimization](https://www.amazon.jobs/en/jobs/10587705/machine-learning-engineer-ii-aws-inference-optimization) | ML 시스템 성능·인프라 | AWS — AWS Inference Optimization | Santa Clara, California, USA |
| 239 | [SDE II, ML Infra Services, Annapurna Labs](https://www.amazon.jobs/en/jobs/10589802/sde-ii-ml-infra-services-annapurna-labs) | ML 시스템 성능·인프라 | Annapurna Labs — ML Infra Services, Annapurna Labs | Seattle, Washington, USA |
| 240 | [SDE II, ML Infra Services, Annapurna Labs](https://www.amazon.jobs/en/jobs/10554141/sde-ii-ml-infra-services-annapurna-labs) | ML 시스템 성능·인프라 | Annapurna Labs — ML Infra Services, Annapurna Labs | Seattle, Washington, USA |
| 241 | [SW Automation Student, Annapurna Labs](https://www.amazon.jobs/en/jobs/10503596/sw-automation-student-annapurna-labs) | ML 시스템 성능·인프라 | Annapurna Labs (Software Development) | Tel Aviv-Yafo, Tel Aviv, ISR |
| 242 | [Senior ML Performance Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10512060/senior-ml-performance-engineer-annapurna-labs) | ML 시스템 성능·인프라 | Annapurna Labs (Software Development) | Tel Aviv-Yafo, Tel Aviv, ISR |
| 243 | [Senior Machine Learning Engineer, SageMaker Inference](https://www.amazon.jobs/en/jobs/10591841/senior-machine-learning-engineer-sagemaker-inference) | ML 시스템 성능·인프라 | AWS — SageMaker Inference | Bellevue, Washington, USA |
| 244 | [Senior Software Development Engineer, EC2 Machine Learning Super Compute](https://www.amazon.jobs/en/jobs/10613267/senior-software-development-engineer-ec2-machine-learning-super-compute) | ML 시스템 성능·인프라 | AWS — EC2 Machine Learning Super Compute | Seattle, Washington, USA |
| 245 | [Senior Software Development Engineer, EC2 Trainium AI Infra](https://www.amazon.jobs/en/jobs/10594591/senior-software-development-engineer-ec2-trainium-ai-infra) | ML 시스템 성능·인프라 | AWS — EC2 Trainium AI Infra | Seattle, Washington, USA |
| 246 | [Senior Software Development Engineer, EC2 Trainium AI Infra](https://www.amazon.jobs/en/jobs/10569705/senior-software-development-engineer-ec2-trainium-ai-infra) | ML 시스템 성능·인프라 | AWS — EC2 Trainium AI Infra | Seattle, Washington, USA |
| 247 | [Software Automation Student , Annapurna Labs](https://www.amazon.jobs/en/jobs/10582178/software-automation-student-annapurna-labs) | ML 시스템 성능·인프라 | Annapurna Labs (Software Development) | Haifa, Haifa, ISR |
| 248 | [Software Dev Engineer - II, AWS EC2 Ultraservers](https://www.amazon.jobs/en/jobs/10594590/software-dev-engineer-ii-aws-ec2-ultraservers) | ML 시스템 성능·인프라 | AWS — AWS EC2 Ultraservers | Seattle, Washington, USA |
| 249 | [Software Development Engineer II, EC2 UltraServer Availability](https://www.amazon.jobs/en/jobs/10623997/software-development-engineer-ii-ec2-ultraserver-availability) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Availability | Seattle, Washington, USA |
| 250 | [Software Development Engineer II, EC2 UltraServer Availability](https://www.amazon.jobs/en/jobs/10623998/software-development-engineer-ii-ec2-ultraserver-availability) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Availability | Seattle, Washington, USA |
| 251 | [Software Development Engineer III, AWS AI/ML Servers](https://www.amazon.jobs/en/jobs/10532241/software-development-engineer-iii-aws-ai-ml-servers) | ML 시스템 성능·인프라 | AWS — AWS AI/ML Servers | Seattle, Washington, USA; Cupertino, California, USA |
| 252 | [Software Development Engineer, EC2 UltraServer Availability](https://www.amazon.jobs/en/jobs/10617896/software-development-engineer-ec2-ultraserver-availability) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Availability | Seattle, Washington, USA |
| 253 | [Software Development Engineer, EC2 UltraServer Availability](https://www.amazon.jobs/en/jobs/10617914/software-development-engineer-ec2-ultraserver-availability) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Availability | Seattle, Washington, USA |
| 254 | [Software Development Engineer, EC2 UltraServer Availability](https://www.amazon.jobs/en/jobs/10617916/software-development-engineer-ec2-ultraserver-availability) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Availability | Seattle, Washington, USA |
| 255 | [Software Development Engineer, EC2 UltraServer Availability](https://www.amazon.jobs/en/jobs/10578756/software-development-engineer-ec2-ultraserver-availability) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Availability | Seattle, Washington, USA |
| 256 | [Software Development Engineer, EC2 UltraServer Delivery Team](https://www.amazon.jobs/en/jobs/10602901/software-development-engineer-ec2-ultraserver-delivery-team) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Delivery Team | Seattle, Washington, USA |
| 257 | [Software Development Engineer, EC2 UltraServer Delivery Team](https://www.amazon.jobs/en/jobs/10602907/software-development-engineer-ec2-ultraserver-delivery-team) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Delivery Team | Seattle, Washington, USA |
| 258 | [Software Development Engineer, EC2 UltraServer Delivery Team](https://www.amazon.jobs/en/jobs/10602900/software-development-engineer-ec2-ultraserver-delivery-team) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Delivery Team | Seattle, Washington, USA |
| 259 | [Software Development Engineer, EC2 UltraServer Delivery Team](https://www.amazon.jobs/en/jobs/10433655/software-development-engineer-ec2-ultraserver-delivery-team) | ML 시스템 성능·인프라 | AWS — EC2 UltraServer Delivery Team | Seattle, Washington, USA |
| 260 | [Software Development Engineer, ML Systems, Annapurna Labs](https://www.amazon.jobs/en/jobs/10488707/software-development-engineer-ml-systems-annapurna-labs) | ML 시스템 성능·인프라 | Annapurna Labs — ML Systems, Annapurna Labs | New York, New York, USA |
| 261 | [Software Engineer II - AWS Elastic Block Store (EBS) Performance,  AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10624153/software-engineer-ii-aws-elastic-block-store-ebs-performance-aws-elastic-block-store-ebs-performance) | ML 시스템 성능·인프라 | AWS — AWS Elastic Block Store (EBS) Performance | Seattle, Washington, USA |
| 262 | [Software Engineer II, AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10457529/software-engineer-ii-aws-elastic-block-store-ebs-performance) | ML 시스템 성능·인프라 | AWS — AWS Elastic Block Store (EBS) Performance | Seattle, Washington, USA |
| 263 | [Software Engineer II, MLA Automation & Deployments](https://www.amazon.jobs/en/jobs/10570091/software-engineer-ii-mla-automation-deployments) | ML 시스템 성능·인프라 | Annapurna Labs — MLA Automation & Deployments | Austin, Texas, USA |
| 264 | [Sr. Machine Learning Engineer, AWS Inference Optimization](https://www.amazon.jobs/en/jobs/10624882/sr-machine-learning-engineer-aws-inference-optimization) | ML 시스템 성능·인프라 | AWS — AWS Inference Optimization | Santa Clara, California, USA |
| 265 | [Sr. System Development Engineer, Edge & High Performance Accelerator Servers for AI/ML](https://www.amazon.jobs/en/jobs/10446933/sr-system-development-engineer-edge-high-performance-accelerator-servers-for-ai-ml) | ML 시스템 성능·인프라 | AWS — Edge & High Performance Accelerator Servers for AI/ML | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 266 | [System Dev Engineer III, HWEngS Ultraservers](https://www.amazon.jobs/en/jobs/10600421/system-dev-engineer-iii-hwengs-ultraservers) | ML 시스템 성능·인프라 | AWS — HWEngS Ultraservers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 267 | [System Development Engineer II, HWEngS Ultraservers](https://www.amazon.jobs/en/jobs/10569347/system-development-engineer-ii-hwengs-ultraservers) | ML 시스템 성능·인프라 | AWS — HWEngS Ultraservers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 268 | [ASIC AI/ML Engineer, Annapurna Labs, MLA SOC, Methodology & Infrastructure](https://www.amazon.jobs/en/jobs/10614195/asic-ai-ml-engineer-annapurna-labs-mla-soc-methodology-infrastructure) | RTL·IP 설계 | Annapurna Labs — Annapurna Labs, MLA SOC, Methodology & Infrastructure | Austin, Texas, USA; Cupertino, California, USA |
| 269 | [ASIC Design Engineer, Cloud-Scale Machine Learning Acceleration - Annapurna Labs](https://www.amazon.jobs/en/jobs/10609911/asic-design-engineer-cloud-scale-machine-learning-acceleration-annapurna-labs) | RTL·IP 설계 | Annapurna Labs — Cloud-Scale Machine Learning Acceleration - Annapurna Labs | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 270 | [ASIC Design Engineer, Cloud-Scale Machine Learning Acceleration team - Annapurna Labs](https://www.amazon.jobs/en/jobs/10455432/asic-design-engineer-cloud-scale-machine-learning-acceleration-team-annapurna-labs) | RTL·IP 설계 | Annapurna Labs — Cloud-Scale Machine Learning Acceleration team - Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 271 | [ASIC Design Engineer, Satellite Communication](https://www.amazon.jobs/en/jobs/10570952/asic-design-engineer-satellite-communication) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) — Satellite Communication | San Diego, California, USA |
| 272 | [ASIC Engineer](https://www.amazon.jobs/en/jobs/10613806/asic-engineer) | RTL·IP 설계 | Annapurna Labs (Software Development) | Cupertino, California, USA |
| 273 | [ASIC Engineer Early Career - 2027, Project Leo](https://www.amazon.jobs/en/jobs/10576621/asic-engineer-early-career-2027-project-leo) | RTL·IP 설계 | Amazon Student Programs — Project Leo | Redmond, Washington, USA; San Diego, California, USA; Cupertino, California, USA |
| 274 | [ASIC Engineer I, Annapurna Labs, Early Career - 2027](https://www.amazon.jobs/en/jobs/10558918/asic-engineer-i-annapurna-labs-early-career-2027) | RTL·IP 설계 | Annapurna Labs — Annapurna Labs, Early Career - 2027 | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 275 | [ASIC Engineer Intern, Annapurna Labs - 2027](https://www.amazon.jobs/en/jobs/10517535/asic-engineer-intern-annapurna-labs-2027) | RTL·IP 설계 | Annapurna Labs — Annapurna Labs - 2027 | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 276 | [ASIC Engineer Intern, Summer 2027](https://www.amazon.jobs/en/jobs/10576619/asic-engineer-intern-summer-2027) | RTL·IP 설계 | Amazon Student Programs — Summer 2027 | Sunnyvale, California, USA |
| 277 | [ASIC Engineer, feature development](https://www.amazon.jobs/en/jobs/10625339/asic-engineer-feature-development) | RTL·IP 설계 | Annapurna Labs — feature development | Haifa, Haifa, ISR |
| 278 | [Application-Specific Integrated Circut (ASIC) Engineer Intern - Summer 2027, Project Leo](https://www.amazon.jobs/en/jobs/10626600/application-specific-integrated-circut-asic-engineer-intern-summer-2027-project-leo) | RTL·IP 설계 | Amazon Student Programs — Project Leo | Austin, Texas, USA; Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 279 | [Chip Design Engineer](https://www.amazon.jobs/en/jobs/10411334/chip-design-engineer) | RTL·IP 설계 | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 280 | [Chip Design Engineer, Graviton Chip Design Team](https://www.amazon.jobs/en/jobs/10484809/chip-design-engineer-graviton-chip-design-team) | RTL·IP 설계 | Annapurna Labs — Graviton Chip Design Team | Haifa, Haifa, ISR |
| 281 | [Chip Design Engineer, Graviton Team](https://www.amazon.jobs/en/jobs/10611262/chip-design-engineer-graviton-team) | RTL·IP 설계 | Annapurna Labs — Graviton Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 282 | [Chip Design Engineer, Graviton Team](https://www.amazon.jobs/en/jobs/3156914/chip-design-engineer-graviton-team) | RTL·IP 설계 | Annapurna Labs — Graviton Team | Tel Aviv-Yafo, Tel Aviv, ISR |
| 283 | [Chip Design Engineer, Nitro Chip Design Team](https://www.amazon.jobs/en/jobs/10570154/chip-design-engineer-nitro-chip-design-team) | RTL·IP 설계 | Annapurna Labs — Nitro Chip Design Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 284 | [Chip Design Engineer, Nitro Team](https://www.amazon.jobs/en/jobs/10584934/chip-design-engineer-nitro-team) | RTL·IP 설계 | Annapurna Labs — Nitro Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 285 | [Chip Design Engineer, Nitro Team](https://www.amazon.jobs/en/jobs/10513749/chip-design-engineer-nitro-team) | RTL·IP 설계 | Annapurna Labs — Nitro Team | Tel Aviv-Yafo, Tel Aviv, ISR |
| 286 | [Chip Design Integration Lead, Nitro Chip Design Team](https://www.amazon.jobs/en/jobs/10418161/chip-design-integration-lead-nitro-chip-design-team) | RTL·IP 설계 | Annapurna Labs — Nitro Chip Design Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 287 | [Chip Design Student, Chip Design Student](https://www.amazon.jobs/en/jobs/10596368/chip-design-student-chip-design-student) | RTL·IP 설계 | Annapurna Labs — Chip Design Student | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 288 | [Chip Design Student, Chip Design Student](https://www.amazon.jobs/en/jobs/10478260/chip-design-student-chip-design-student) | RTL·IP 설계 | Annapurna Labs — Chip Design Student | Haifa, Haifa, ISR |
| 289 | [Chip Design Student, Graviton Server](https://www.amazon.jobs/en/jobs/10599709/chip-design-student-graviton-server) | RTL·IP 설계 | Annapurna Labs — Graviton Server | Haifa, Haifa, ISR |
| 290 | [FPGA Engineer, Amazon Leo for Government](https://www.amazon.jobs/en/jobs/10607731/fpga-engineer-amazon-leo-for-government) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo for Government | Northridge, California, USA |
| 291 | [Lead ASIC Modem Design Engineer, Satellite Communication](https://www.amazon.jobs/en/jobs/10593093/lead-asic-modem-design-engineer-satellite-communication) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) — Satellite Communication | Austin, Texas, USA; Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 292 | [Senior ASIC AI/ML Engineer, Annapurna Labs, MLA SOC, Methodology & Infrastructure](https://www.amazon.jobs/en/jobs/10624891/senior-asic-ai-ml-engineer-annapurna-labs-mla-soc-methodology-infrastructure) | RTL·IP 설계 | Annapurna Labs — Annapurna Labs, MLA SOC, Methodology & Infrastructure | Austin, Texas, USA |
| 293 | [Senior ASIC Design Infrastructure & Methodologies engineer, MLA-MI - Annapurna Labs](https://www.amazon.jobs/en/jobs/10378257/senior-asic-design-infrastructure-methodologies-engineer-mla-mi-annapurna-labs) | RTL·IP 설계 | Annapurna Labs — MLA-MI - Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 294 | [Senior Chip Design Engineer , Graviton](https://www.amazon.jobs/en/jobs/10570609/senior-chip-design-engineer-graviton) | RTL·IP 설계 | Annapurna Labs — Graviton | Haifa, Haifa, ISR |
| 295 | [Senior Chip Design Engineer, Nitro Chip Design Team](https://www.amazon.jobs/en/jobs/10476196/senior-chip-design-engineer-nitro-chip-design-team) | RTL·IP 설계 | Annapurna Labs — Nitro Chip Design Team | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 296 | [Senior DSP Engineer, ALG, Amazon Leo Government](https://www.amazon.jobs/en/jobs/10452397/senior-dsp-engineer-alg-amazon-leo-government) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) — ALG, Amazon Leo Government | Northridge, California, USA |
| 297 | [Senior FPGA Engineer, Payload Hardware Development, Leo PAA Hardware](https://www.amazon.jobs/en/jobs/10507266/senior-fpga-engineer-payload-hardware-development-leo-paa-hardware) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) — Payload Hardware Development, Leo PAA Hardware | Redmond, Washington, USA |
| 298 | [Senior FPGA Engineer, Wireless Test & Emulation Platforms, Amazon Leo MAC - KMM/RTI](https://www.amazon.jobs/en/jobs/10619659/senior-fpga-engineer-wireless-test-emulation-platforms-amazon-leo-mac-kmm-rti) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) — Wireless Test & Emulation Platforms, Amazon Leo MAC - KMM/RTI | Sunnyvale, California, USA |
| 299 | [Sr. ASIC Design Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10607763/sr-asic-design-engineer-amazon-leo) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA |
| 300 | [Sr. ASIC Design Engineer, Blink/Ring ASIC Team](https://www.amazon.jobs/en/jobs/10487378/sr-asic-design-engineer-blink-ring-asic-team) | RTL·IP 설계 | Amazon Devices / Ring-Key-Blink — Blink/Ring ASIC Team | North Reading, Massachusetts, USA |
| 301 | [Sr. ASIC Design Engineer, Cloud-Scale Machine Learning Acceleration - Annapurna Labs](https://www.amazon.jobs/en/jobs/10609913/sr-asic-design-engineer-cloud-scale-machine-learning-acceleration-annapurna-labs) | RTL·IP 설계 | Annapurna Labs — Cloud-Scale Machine Learning Acceleration - Annapurna Labs | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 302 | [Sr. ASIC Design Engineer, Cloud-Scale Machine Learning Acceleration team - Annapurna Labs](https://www.amazon.jobs/en/jobs/3205794/sr-asic-design-engineer-cloud-scale-machine-learning-acceleration-team-annapurna-labs) | RTL·IP 설계 | Annapurna Labs — Cloud-Scale Machine Learning Acceleration team - Annapurna Labs | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 303 | [Sr. FPGA Engineer, Amazon Leo for Government](https://www.amazon.jobs/en/jobs/10521267/sr-fpga-engineer-amazon-leo-for-government) | RTL·IP 설계 | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo for Government | Northridge, California, USA |
| 304 | [SDE, Neuron Inference, Neuron Inference](https://www.amazon.jobs/en/jobs/10535087/sde-neuron-inference-neuron-inference) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Inference, Neuron Inference | Seattle, Washington, USA |
| 305 | [Software Development Engineer, AWS Neuron, Annapurna Labs](https://www.amazon.jobs/en/jobs/10528817/software-development-engineer-aws-neuron-annapurna-labs) | 런타임·SDK·연산커널 | Annapurna Labs — AWS Neuron, Annapurna Labs | Cupertino, California, USA |
| 306 | [Software Development Engineer, Generative AI, Annapurna Labs - Neuroboros Team](https://www.amazon.jobs/en/jobs/10528626/software-development-engineer-generative-ai-annapurna-labs-neuroboros-team) | 런타임·SDK·연산커널 | Annapurna Labs — Generative AI, Annapurna Labs - Neuroboros Team | New York, New York, USA |
| 307 | [Software Development Engineer, Generative AI, Annapurna Labs - Neuroboros Team](https://www.amazon.jobs/en/jobs/10528633/software-development-engineer-generative-ai-annapurna-labs-neuroboros-team) | 런타임·SDK·연산커널 | Annapurna Labs — Generative AI, Annapurna Labs - Neuroboros Team | New York, New York, USA |
| 308 | [Software Development Engineer, Neuron Explorer](https://www.amazon.jobs/en/jobs/10537579/software-development-engineer-neuron-explorer) | 런타임·SDK·연산커널 | Annapurna Labs — Neuron Explorer | Toronto, Ontario, CAN |
| 309 | [Software Engineer II - AI/ML, AWS Neuron](https://www.amazon.jobs/en/jobs/10522799/software-engineer-ii-ai-ml-aws-neuron) | 런타임·SDK·연산커널 | Annapurna Labs — AWS Neuron | Seattle, Washington, USA |
| 310 | [Software Engineer- AI/ML, Amazon Neuron Training](https://www.amazon.jobs/en/jobs/10501454/software-engineer-ai-ml-amazon-neuron-training) | 런타임·SDK·연산커널 | Annapurna Labs — Amazon Neuron Training | Seattle, Washington, USA; Cupertino, California, USA |
| 311 | [Sr. Software Development Engineer AI/ML, Inference Model Enablement, AWS Neuron](https://www.amazon.jobs/en/jobs/10487278/sr-software-development-engineer-ai-ml-inference-model-enablement-aws-neuron) | 런타임·SDK·연산커널 | Annapurna Labs — Inference Model Enablement, AWS Neuron | Cupertino, California, USA |
| 312 | [Sr. Software Engineer- AI/ML, AWS Neuron](https://www.amazon.jobs/en/jobs/10530854/sr-software-engineer-ai-ml-aws-neuron) | 런타임·SDK·연산커널 | Annapurna Labs — AWS Neuron | Seattle, Washington, USA |
| 313 | [AI SoC Modeling Engineer, Annapurna Labs Machine Learning Accelerators, AWS](https://www.amazon.jobs/en/jobs/10378119/ai-soc-modeling-engineer-annapurna-labs-machine-learning-accelerators-aws) | 칩·시스템 아키텍처 | Annapurna Labs — Annapurna Labs Machine Learning Accelerators, AWS | Austin, Texas, USA; Cupertino, California, USA |
| 314 | [Lead SDE C/C++ Hardware/Software Co-Design, Machine Learning Acceleration Systems](https://www.amazon.jobs/en/jobs/10495388/lead-sde-c-c-hardware-software-co-design-machine-learning-acceleration-systems) | 칩·시스템 아키텍처 | Annapurna Labs — Machine Learning Acceleration Systems | San Diego, California, USA; Cupertino, California, USA |
| 315 | [Lead SDE C/C++ Hardware/Software Co-Design, Machine Learning Acceleration Systems](https://www.amazon.jobs/en/jobs/10462362/lead-sde-c-c-hardware-software-co-design-machine-learning-acceleration-systems) | 칩·시스템 아키텍처 | Annapurna Labs — Machine Learning Acceleration Systems | San Diego, California, USA; Cupertino, California, USA |
| 316 | [SDE, MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration](https://www.amazon.jobs/en/jobs/10606581/sde-mla-hardware-software-co-design-annapurna-labs-machine-learning-acceleration) | 칩·시스템 아키텍처 | Annapurna Labs — MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration | Austin, Texas, USA; Cupertino, California, USA |
| 317 | [SDE, MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration](https://www.amazon.jobs/en/jobs/10486046/sde-mla-hardware-software-co-design-annapurna-labs-machine-learning-acceleration) | 칩·시스템 아키텍처 | Annapurna Labs — MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration | Austin, Texas, USA |
| 318 | [SDE, MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration](https://www.amazon.jobs/en/jobs/3152739/sde-mla-hardware-software-co-design-annapurna-labs-machine-learning-acceleration) | 칩·시스템 아키텍처 | Annapurna Labs — MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 319 | [Senior Architecture Modeling Engineer, AWS Machine Learning Accelerators](https://www.amazon.jobs/en/jobs/3198595/senior-architecture-modeling-engineer-aws-machine-learning-accelerators) | 칩·시스템 아키텍처 | Annapurna Labs — AWS Machine Learning Accelerators | Cupertino, California, USA |
| 320 | [Senior Modem Engineer, Satellite Communication](https://www.amazon.jobs/en/jobs/10593118/senior-modem-engineer-satellite-communication) | 칩·시스템 아키텍처 | Amazon Devices / Project Kuiper (Amazon Leo) — Satellite Communication | San Diego, California, USA |
| 321 | [Senior Power and Performance Architect, Annapurna Labs, Machine Learning Hardware](https://www.amazon.jobs/en/jobs/3168925/senior-power-and-performance-architect-annapurna-labs-machine-learning-hardware) | 칩·시스템 아키텍처 | Annapurna Labs — Annapurna Labs, Machine Learning Hardware | Cupertino, California, USA |
| 322 | [Senior System Architect, Hardware Architecture](https://www.amazon.jobs/en/jobs/10396821/senior-system-architect-hardware-architecture) | 칩·시스템 아키텍처 | Amazon Devices / Hardware & eero — Hardware Architecture | Sunnyvale, California, USA |
| 323 | [Sr. SDE, MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration](https://www.amazon.jobs/en/jobs/10493068/sr-sde-mla-hardware-software-co-design-annapurna-labs-machine-learning-acceleration) | 칩·시스템 아키텍처 | Annapurna Labs — MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 324 | [Sr. SDE, MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration](https://www.amazon.jobs/en/jobs/2925690/sr-sde-mla-hardware-software-co-design-annapurna-labs-machine-learning-acceleration) | 칩·시스템 아키텍처 | AWS — MLA hardware/software co-design, Annapurna Labs Machine Learning Acceleration | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 325 | [System Architect, Hardware Architecture](https://www.amazon.jobs/en/jobs/10416267/system-architect-hardware-architecture) | 칩·시스템 아키텍처 | Amazon Devices / Hardware & eero — Hardware Architecture | Sunnyvale, California, USA |
| 326 | [Junior SW Engineer - Virtual Platforms](https://www.amazon.jobs/en/jobs/10582342/junior-sw-engineer-virtual-platforms) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Haifa, Haifa, ISR |
| 327 | [Principal Software Engineer](https://www.amazon.jobs/en/jobs/10586201/principal-software-engineer) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 328 | [Principal and Senior Principal Engineer, AWS Compute and ML Services](https://www.amazon.jobs/en/jobs/10566017/principal-and-senior-principal-engineer-aws-compute-and-ml-services) | 시스템SW·플랫폼SW | AWS — AWS Compute and ML Services | Seattle, Washington, USA; Arlington, Virginia, USA; Santa Clara, California, USA; New York, New York, USA; Herndon, Virginia, USA; Cupertino, California, USA |
| 329 | [SW Engineer - Virtual Platforms](https://www.amazon.jobs/en/jobs/10439538/sw-engineer-virtual-platforms) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Haifa, Haifa, ISR |
| 330 | [Senior Software Development Engineer (AWS ML), Machine Learning Israel (MLIL) — FLOW sub-team (Fleet Lifecycle & Operational Workflows)](https://www.amazon.jobs/en/jobs/10416027/senior-software-development-engineer-aws-ml-machine-learning-israel-mlil-flow-sub-team-fleet-lifecycle-operational-workflows) | 시스템SW·플랫폼SW | Annapurna Labs — Machine Learning Israel (MLIL) — FLOW sub-team (Fleet Lifecycle & Operational Workflows) | Tel Aviv-Yafo, Tel Aviv, ISR |
| 331 | [Senior Software Development Engineer, AWS Machine Learning Accelerators](https://www.amazon.jobs/en/jobs/3190444/senior-software-development-engineer-aws-machine-learning-accelerators) | 시스템SW·플랫폼SW | Annapurna Labs — AWS Machine Learning Accelerators | Cupertino, California, USA |
| 332 | [Senior Virtual Platform Software Engineer, Annapurna Labs Machine Learning Accelerators, AWS](https://www.amazon.jobs/en/jobs/3162426/senior-virtual-platform-software-engineer-annapurna-labs-machine-learning-accelerators-aws) | 시스템SW·플랫폼SW | Annapurna Labs — Annapurna Labs Machine Learning Accelerators, AWS | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 333 | [Software Dev Engineer](https://www.amazon.jobs/en/jobs/10589122/software-dev-engineer) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Toronto, Ontario, CAN |
| 334 | [Software Dev Engineer I, Graviton Software, Annapurna Labs](https://www.amazon.jobs/en/jobs/10526808/software-dev-engineer-i-graviton-software-annapurna-labs) | 시스템SW·플랫폼SW | Annapurna Labs — Graviton Software, Annapurna Labs | Austin, Texas, USA |
| 335 | [Software Development Engineer](https://www.amazon.jobs/en/jobs/10593872/software-development-engineer) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Cupertino, California, USA |
| 336 | [Software Development Engineer , Annapurna Labs](https://www.amazon.jobs/en/jobs/10492675/software-development-engineer-annapurna-labs) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 337 | [Software Development Engineer - Silicon Development Infrastructure](https://www.amazon.jobs/en/jobs/10483953/software-development-engineer-silicon-development-infrastructure) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Austin, Texas, USA |
| 338 | [Software Development Engineer - Silicon Development Infrastructure](https://www.amazon.jobs/en/jobs/10409008/software-development-engineer-silicon-development-infrastructure) | 시스템SW·플랫폼SW | AWS (Software Development) | Austin, Texas, USA |
| 339 | [Software Development Engineer I, Annapurna Labs, Early Career - 2027](https://www.amazon.jobs/en/jobs/10558915/software-development-engineer-i-annapurna-labs-early-career-2027) | 시스템SW·플랫폼SW | Annapurna Labs — Annapurna Labs, Early Career - 2027 | Austin, Texas, USA; Seattle, Washington, USA; New York, New York, USA; Cupertino, California, USA |
| 340 | [Software Development Engineer III, Annapurna Labs](https://www.amazon.jobs/en/jobs/10528830/software-development-engineer-iii-annapurna-labs) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Seattle, Washington, USA |
| 341 | [Software Development Engineer III, Annapurna Labs](https://www.amazon.jobs/en/jobs/10493477/software-development-engineer-iii-annapurna-labs) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | New York, New York, USA |
| 342 | [Software Development Engineer III, Annapurna Labs](https://www.amazon.jobs/en/jobs/3163516/software-development-engineer-iii-annapurna-labs) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | New York, New York, USA |
| 343 | [Software Development Engineer III, Machine Learning Annapurna - System Integration](https://www.amazon.jobs/en/jobs/10579315/software-development-engineer-iii-machine-learning-annapurna-system-integration) | 시스템SW·플랫폼SW | Annapurna Labs — Machine Learning Annapurna - System Integration | Seattle, Washington, USA; Cupertino, California, USA |
| 344 | [Software Development Engineer Intern, Annapurna Labs - 2027](https://www.amazon.jobs/en/jobs/10517567/software-development-engineer-intern-annapurna-labs-2027) | 시스템SW·플랫폼SW | Annapurna Labs — Annapurna Labs - 2027 | Austin, Texas, USA; Seattle, Washington, USA; New York, New York, USA; Cupertino, California, USA |
| 345 | [Software Development Engineer — Storage](https://www.amazon.jobs/en/jobs/10440288/software-development-engineer-storage) | 시스템SW·플랫폼SW | Annapurna Labs (Software Development) | Austin, Texas, USA |
| 346 | [Software Development Engineer, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10515704/software-development-engineer-aws-hardware-engineering) | 시스템SW·플랫폼SW | AWS — AWS Hardware Engineering | Cupertino, California, USA |
| 347 | [Software Development Engineer, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10515096/software-development-engineer-aws-hardware-engineering) | 시스템SW·플랫폼SW | AWS — AWS Hardware Engineering | Seattle, Washington, USA |
| 348 | [Software Development Engineer, Distributed Systems, Annapurna Labs](https://www.amazon.jobs/en/jobs/10552584/software-development-engineer-distributed-systems-annapurna-labs) | 시스템SW·플랫폼SW | Annapurna Labs — Distributed Systems, Annapurna Labs | Seattle, Washington, USA |
| 349 | [Software Development Engineer, System SW group](https://www.amazon.jobs/en/jobs/10590972/software-development-engineer-system-sw-group) | 시스템SW·플랫폼SW | Annapurna Labs — System SW group | Haifa, Haifa, ISR |
| 350 | [Software Development Engineer, Trainium Systems](https://www.amazon.jobs/en/jobs/10589564/software-development-engineer-trainium-systems) | 시스템SW·플랫폼SW | Annapurna Labs — Trainium Systems | Austin, Texas, USA; Seattle, Washington, USA; San Diego, California, USA; Cupertino, California, USA |
| 351 | [Software Engineer II, Annapurna Labs ML Acceleration System Software](https://www.amazon.jobs/en/jobs/10407389/software-engineer-ii-annapurna-labs-ml-acceleration-system-software) | 시스템SW·플랫폼SW | Annapurna Labs — Annapurna Labs ML Acceleration System Software | Austin, Texas, USA; Cupertino, California, USA |
| 352 | [Software Engineer II, Annapurna Labs ML Acceleration Systems Software](https://www.amazon.jobs/en/jobs/10408416/software-engineer-ii-annapurna-labs-ml-acceleration-systems-software) | 시스템SW·플랫폼SW | Annapurna Labs — Annapurna Labs ML Acceleration Systems Software | Austin, Texas, USA; Cupertino, California, USA |
| 353 | [Software Engineer- Annapurna Labs (Tel Aviv / Haifa, Annapurna Labs](https://www.amazon.jobs/en/jobs/10568678/software-engineer-annapurna-labs-tel-aviv-haifa-annapurna-labs) | 시스템SW·플랫폼SW | AWS — Annapurna Labs | Tel Aviv-Yafo, Tel Aviv, ISR |
| 354 | [Sr Systems Development Engineer, AWS AI/ML Servers](https://www.amazon.jobs/en/jobs/10537783/sr-systems-development-engineer-aws-ai-ml-servers) | 시스템SW·플랫폼SW | AWS — AWS AI/ML Servers | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 355 | [Sr. Software Development Engineer, Trainium Systems](https://www.amazon.jobs/en/jobs/10589568/sr-software-development-engineer-trainium-systems) | 시스템SW·플랫폼SW | Annapurna Labs — Trainium Systems | Austin, Texas, USA; Seattle, Washington, USA; San Diego, California, USA; Cupertino, California, USA |
| 356 | [Sr. System Development Engineer, Edge & AI/ML Accelerator Team](https://www.amazon.jobs/en/jobs/10600459/sr-system-development-engineer-edge-ai-ml-accelerator-team) | 시스템SW·플랫폼SW | AWS — Edge & AI/ML Accelerator Team | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 357 | [Sr. Systems Development Engineer (AWS Generative AI & ML Servers), AWS HW Engineering](https://www.amazon.jobs/en/jobs/3188472/sr-systems-development-engineer-aws-generative-ai-ml-servers-aws-hw-engineering) | 시스템SW·플랫폼SW | AWS — AWS HW Engineering | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 358 | [Sr. Systems Development Engineer, Trainium Systems](https://www.amazon.jobs/en/jobs/10589569/sr-systems-development-engineer-trainium-systems) | 시스템SW·플랫폼SW | Annapurna Labs — Trainium Systems | Austin, Texas, USA; Seattle, Washington, USA; San Diego, California, USA; Cupertino, California, USA |
| 359 | [System Development Engineer III, AWS EC2](https://www.amazon.jobs/en/jobs/10562984/system-development-engineer-iii-aws-ec2) | 시스템SW·플랫폼SW | AWS — AWS EC2 | Santa Clara, California, USA; Seattle, Washington, USA |
| 360 | [System Development Engineer, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10600465/system-development-engineer-hardware-engineering-services) | 시스템SW·플랫폼SW | AWS — Hardware Engineering Services | Seattle, Washington, USA; Cupertino, California, USA |
| 361 | [System Engineer, Graviton Team](https://www.amazon.jobs/en/jobs/10599710/system-engineer-graviton-team) | 시스템SW·플랫폼SW | Annapurna Labs — Graviton Team | Haifa, Haifa, ISR |
| 362 | [Systems Development Eng (AWS Generative AI & ML Servers), AWS Hardware Engineering Accelerators](https://www.amazon.jobs/en/jobs/3129967/systems-development-eng-aws-generative-ai-ml-servers-aws-hardware-engineering-accelerators) | 시스템SW·플랫폼SW | AWS — AWS Hardware Engineering Accelerators | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 363 | [Systems Development Engineer, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10446939/systems-development-engineer-aws-hardware-engineering) | 시스템SW·플랫폼SW | AWS — AWS Hardware Engineering | Seattle, Washington, USA; Cupertino, California, USA |
| 364 | [Systems Development Engineer, GPU & AI Accelerator Servers, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10517016/systems-development-engineer-gpu-ai-accelerator-servers-aws-hardware-engineering) | 시스템SW·플랫폼SW | AWS — GPU & AI Accelerator Servers, AWS Hardware Engineering | Seattle, Washington, USA; Denver, Colorado, USA; Cupertino, California, USA |
| 365 | [AI Hardware Systems Engineer, Annapurna Labs, Trainium Machine Learning Fleet Operations](https://www.amazon.jobs/en/jobs/10534458/ai-hardware-systems-engineer-annapurna-labs-trainium-machine-learning-fleet-operations) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Labs, Trainium Machine Learning Fleet Operations | Austin, Texas, USA |
| 366 | [ASIC Characterization Engineer, Silicon](https://www.amazon.jobs/en/jobs/10604687/asic-characterization-engineer-silicon) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) — Silicon | Sunnyvale, California, USA |
| 367 | [ASIC Test Engineer, Annapurna Silicon Operations](https://www.amazon.jobs/en/jobs/10560446/asic-test-engineer-annapurna-silicon-operations) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Silicon Operations | Austin, Texas, USA |
| 368 | [ASIC Test Engineer, Annapurna Silicon Operations](https://www.amazon.jobs/en/jobs/3200648/asic-test-engineer-annapurna-silicon-operations) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Silicon Operations | Taipei City, TWN; Hsinchu City, TWN |
| 369 | [ATE Test Engineer , Amazon Leo](https://www.amazon.jobs/en/jobs/10560683/ate-test-engineer-amazon-leo) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; San Diego, California, USA |
| 370 | [Chip Validation Software Engineer](https://www.amazon.jobs/en/jobs/10481131/chip-validation-software-engineer) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Software Development) | Haifa, Haifa, ISR; Tel Aviv-Yafo, Tel Aviv, ISR |
| 371 | [Chip Validation Software Student](https://www.amazon.jobs/en/jobs/10594018/chip-validation-software-student) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Software Development) | Haifa, Haifa, ISR |
| 372 | [Cloud Hardware Development Engineer - Manufacturing Test Engineering, Annapurna Labs, Manufacturing Test Engineering](https://www.amazon.jobs/en/jobs/10572925/cloud-hardware-development-engineer-manufacturing-test-engineering-annapurna-labs-manufacturing-test-engineering) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Labs, Manufacturing Test Engineering | Austin, Texas, USA |
| 373 | [Equipment Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10616170/equipment-engineer-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR |
| 374 | [Hardware Reliability Engineer, Infrastructure Reliability & Quality](https://www.amazon.jobs/en/jobs/10574858/hardware-reliability-engineer-infrastructure-reliability-quality) | 실리콘/시스템 검증·테스트 | AWS — Infrastructure Reliability & Quality | Herndon, Virginia, USA |
| 375 | [Hardware Validation Engineer, NPD Hardware](https://www.amazon.jobs/en/jobs/10591596/hardware-validation-engineer-npd-hardware) | 실리콘/시스템 검증·테스트 | AWS — NPD Hardware | Cupertino, California, USA |
| 376 | [Lead Engineer for Manufacturing and Datacenter Lab, Trainium Manufacturing, Quality and Reliability](https://www.amazon.jobs/en/jobs/10558789/lead-engineer-for-manufacturing-and-datacenter-lab-trainium-manufacturing-quality-and-reliability) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Trainium Manufacturing, Quality and Reliability | Austin, Texas, USA |
| 377 | [ML Accelerator Performance Validation Engineer, Post Silicon Validation](https://www.amazon.jobs/en/jobs/10434988/ml-accelerator-performance-validation-engineer-post-silicon-validation) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Post Silicon Validation | Austin, Texas, USA |
| 378 | [Manufacturing Engineer  , AWS Board Core Design Team](https://www.amazon.jobs/en/jobs/10600432/manufacturing-engineer-aws-board-core-design-team) | 실리콘/시스템 검증·테스트 | AWS — AWS Board Core Design Team | Seattle, Washington, USA; Cupertino, California, USA |
| 379 | [Manufacturing Engineer, Trainium Manufacturing, Quality and Reliability](https://www.amazon.jobs/en/jobs/10582060/manufacturing-engineer-trainium-manufacturing-quality-and-reliability) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Trainium Manufacturing, Quality and Reliability | Florence, Kentucky, USA |
| 380 | [Manufacturing Engineer, Trainium Manufacturing, Quality and Reliability](https://www.amazon.jobs/en/jobs/10558261/manufacturing-engineer-trainium-manufacturing-quality-and-reliability) | 실리콘/시스템 검증·테스트 | AWS — Trainium Manufacturing, Quality and Reliability | Austin, Texas, USA |
| 381 | [Post Silicon Dev Engineer](https://www.amazon.jobs/en/jobs/10531389/post-silicon-dev-engineer) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR |
| 382 | [Post Silicon Engineer , Amazon LEO](https://www.amazon.jobs/en/jobs/10592421/post-silicon-engineer-amazon-leo) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Austin, Texas, USA; Redmond, Washington, USA |
| 383 | [Post-Silicon Systems Validation Engineer I, Annapurna Labs](https://www.amazon.jobs/en/jobs/10602663/post-silicon-systems-validation-engineer-i-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Software Development) | Austin, Texas, USA |
| 384 | [Power Validation Engineer, Annapurna Labs, Machine Learning Hardware](https://www.amazon.jobs/en/jobs/10466426/power-validation-engineer-annapurna-labs-machine-learning-hardware) | 실리콘/시스템 검증·테스트 | AWS — Annapurna Labs, Machine Learning Hardware | Austin, Texas, USA |
| 385 | [Product Development Engineer, Annapurna Labs Silicon Operations](https://www.amazon.jobs/en/jobs/10402042/product-development-engineer-annapurna-labs-silicon-operations) | 실리콘/시스템 검증·테스트 | AWS — Annapurna Labs Silicon Operations | Austin, Texas, USA |
| 386 | [Product Engineer](https://www.amazon.jobs/en/jobs/10624047/product-engineer) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | San Diego, California, USA |
| 387 | [Product IC Quality and Reliability Engineer, Annapurna Labs IC Q&R](https://www.amazon.jobs/en/jobs/10490150/product-ic-quality-and-reliability-engineer-annapurna-labs-ic-q-r) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Labs IC Q&R | Haifa, Haifa, ISR |
| 388 | [Quality & Reliability Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10623892/quality-reliability-engineer-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Hardware Development) | Austin, Texas, USA |
| 389 | [Quality & Reliability Engineer, Trainium Manufacturing, Quality & Reliability](https://www.amazon.jobs/en/jobs/10408411/quality-reliability-engineer-trainium-manufacturing-quality-reliability) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Trainium Manufacturing, Quality & Reliability | Austin, Texas, USA; Cupertino, California, USA |
| 390 | [RF DVT Engineer, Amazon Leo Silicon](https://www.amazon.jobs/en/jobs/10560486/rf-dvt-engineer-amazon-leo-silicon) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo Silicon | San Diego, California, USA |
| 391 | [SSD Mfg NPI Product Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10599156/ssd-mfg-npi-product-engineer-nitro-ssd) | 실리콘/시스템 검증·테스트 | AWS — Nitro SSD | Seattle, Washington, USA; Cupertino, California, USA |
| 392 | [SSD Mfg NPI Product Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10493501/ssd-mfg-npi-product-engineer-nitro-ssd) | 실리콘/시스템 검증·테스트 | AWS — Nitro SSD | Seattle, Washington, USA; Cupertino, California, USA |
| 393 | [Senior Equipment Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10531053/senior-equipment-engineer-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Hardware Development) | Taipei City, TWN; Hsinchu City, TWN |
| 394 | [Senior Manufacturing NPI Product Engineer, AWS Specialized Platforms and Servers](https://www.amazon.jobs/en/jobs/10600466/senior-manufacturing-npi-product-engineer-aws-specialized-platforms-and-servers) | 실리콘/시스템 검증·테스트 | AWS — AWS Specialized Platforms and Servers | Cupertino, California, USA |
| 395 | [Senior Modem ATE Test Engineer , Amazon Leo](https://www.amazon.jobs/en/jobs/10534459/senior-modem-ate-test-engineer-amazon-leo) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 396 | [Senior Product Development Engineer, Annapurna Labs Silicon Operations](https://www.amazon.jobs/en/jobs/10609434/senior-product-development-engineer-annapurna-labs-silicon-operations) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Labs Silicon Operations | Austin, Texas, USA |
| 397 | [Senior Product Development Engineer, Annapurna Labs Silicon Operations](https://www.amazon.jobs/en/jobs/10581607/senior-product-development-engineer-annapurna-labs-silicon-operations) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Labs Silicon Operations | Austin, Texas, USA |
| 398 | [Senior Product Engineer, Product Engineering](https://www.amazon.jobs/en/jobs/10460505/senior-product-engineer-product-engineering) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) — Product Engineering | Austin, Texas, USA; Sunnyvale, California, USA; Redmond, Washington, USA; San Diego, California, USA |
| 399 | [Senior Quality and Reliability Engineer, Annapurna Labs IC Q&R](https://www.amazon.jobs/en/jobs/10531432/senior-quality-and-reliability-engineer-annapurna-labs-ic-q-r) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Labs IC Q&R | Haifa, Haifa, ISR |
| 400 | [Senior Software Development Engineer, Machine Learning Israel (MLIL) — Integration Validation](https://www.amazon.jobs/en/jobs/10568498/senior-software-development-engineer-machine-learning-israel-mlil-integration-validation) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Machine Learning Israel (MLIL) — Integration Validation | Tel Aviv-Yafo, Tel Aviv, ISR |
| 401 | [Senior Software Development Engineer, Validation Tools and Infrastructure - Annapurna Labs](https://www.amazon.jobs/en/jobs/10612756/senior-software-development-engineer-validation-tools-and-infrastructure-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Validation Tools and Infrastructure - Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 402 | [Senior Test Engineer, Hardware Compute Group](https://www.amazon.jobs/en/jobs/10575479/senior-test-engineer-hardware-compute-group) | 실리콘/시스템 검증·테스트 | Amazon Devices / Hardware & eero — Hardware Compute Group | Bengaluru, Karnataka, IND |
| 403 | [Senior Test Engineer, Hardware Compute Group](https://www.amazon.jobs/en/jobs/10417465/senior-test-engineer-hardware-compute-group) | 실리콘/시스템 검증·테스트 | Amazon Devices / Hardware & eero — Hardware Compute Group | Hsinchu City, TWN |
| 404 | [SoC  Validation Engineer, Amazon Devices](https://www.amazon.jobs/en/jobs/10417469/soc-validation-engineer-amazon-devices) | 실리콘/시스템 검증·테스트 | Amazon Devices / Hardware & eero (Hardware Development) | Bengaluru, Karnataka, IND |
| 405 | [Software Development Engineer II — Regression Infrastructure, Trainium Manufacturing Infrastucture](https://www.amazon.jobs/en/jobs/10604523/software-development-engineer-ii-regression-infrastructure-trainium-manufacturing-infrastucture) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Trainium Manufacturing Infrastucture | Austin, Texas, USA |
| 406 | [Software Development Engineer II, Post Silicon Validation](https://www.amazon.jobs/en/jobs/10535706/software-development-engineer-ii-post-silicon-validation) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Post Silicon Validation | Austin, Texas, USA |
| 407 | [Software Development Engineer II, Silicon Scan & Fleet Diagnostics, Machine Learning Accelerator Technology Team](https://www.amazon.jobs/en/jobs/10577153/software-development-engineer-ii-silicon-scan-fleet-diagnostics-machine-learning-accelerator-technology-team) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Silicon Scan & Fleet Diagnostics, Machine Learning Accelerator Technology Team | Austin, Texas, USA |
| 408 | [Software Development Tech Lead, Post-Silicon Validation, Annapurna Labs](https://www.amazon.jobs/en/jobs/10612732/software-development-tech-lead-post-silicon-validation-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Post-Silicon Validation, Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 409 | [Software Engineer in Test , Graviton Team](https://www.amazon.jobs/en/jobs/10533899/software-engineer-in-test-graviton-team) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Graviton Team | Tel Aviv-Yafo, Tel Aviv, ISR |
| 410 | [Sr ATE Test Engineer, Amazon Leo](https://www.amazon.jobs/en/jobs/10616538/sr-ate-test-engineer-amazon-leo) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) (Hardware Development) | Sunnyvale, California, USA; San Diego, California, USA |
| 411 | [Sr Manufacturing Engineer  , AWS Board Core Design Team](https://www.amazon.jobs/en/jobs/10600431/sr-manufacturing-engineer-aws-board-core-design-team) | 실리콘/시스템 검증·테스트 | AWS — AWS Board Core Design Team | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 412 | [Sr Manufacturing NPI Product Engineer, AWS Hardware Engineering Services, AI Ultraservers](https://www.amazon.jobs/en/jobs/10602646/sr-manufacturing-npi-product-engineer-aws-hardware-engineering-services-ai-ultraservers) | 실리콘/시스템 검증·테스트 | AWS — AWS Hardware Engineering Services, AI Ultraservers | Taipei City, TWN |
| 413 | [Sr PCBA Manufacturing Engineer, Trainium Manufacturing, Quality and Reliability](https://www.amazon.jobs/en/jobs/10464317/sr-pcba-manufacturing-engineer-trainium-manufacturing-quality-and-reliability) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Trainium Manufacturing, Quality and Reliability | Austin, Texas, USA |
| 414 | [Sr Performance Validation Engineer](https://www.amazon.jobs/en/jobs/10395109/sr-performance-validation-engineer) | 실리콘/시스템 검증·테스트 | Amazon Devices / Hardware & eero (Hardware Development) | Sunnyvale, California, USA; Boise, Idaho, USA |
| 415 | [Sr System Development Engineer, Mfg Bring Up and Test, Edge & High Performance Accelerator Servers for AI/ML](https://www.amazon.jobs/en/jobs/10600453/sr-system-development-engineer-mfg-bring-up-and-test-edge-high-performance-accelerator-servers-for-ai-ml) | 실리콘/시스템 검증·테스트 | AWS — Mfg Bring Up and Test, Edge & High Performance Accelerator Servers for AI/ML | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 416 | [Sr System Development Engineer, Mfg Bring Up and Test, Mainstream Compute](https://www.amazon.jobs/en/jobs/10600442/sr-system-development-engineer-mfg-bring-up-and-test-mainstream-compute) | 실리콘/시스템 검증·테스트 | AWS — Mfg Bring Up and Test, Mainstream Compute | Seattle, Washington, USA; Cupertino, California, USA |
| 417 | [Sr. Cloud Hardware Manufacturing Engineer](https://www.amazon.jobs/en/jobs/10591030/sr-cloud-hardware-manufacturing-engineer) | 실리콘/시스템 검증·테스트 | AWS (Hardware Development) | Taipei City, TWN; Hsinchu City, TWN |
| 418 | [Sr. Die-to-Die Interconnect Validation Engineer, Post-Silicon Validation, Annapurna Labs](https://www.amazon.jobs/en/jobs/10612751/sr-die-to-die-interconnect-validation-engineer-post-silicon-validation-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Post-Silicon Validation, Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 419 | [Sr. HBM Validation Engineer, Post-Silicon Validation, Annapurna Labs](https://www.amazon.jobs/en/jobs/10612754/sr-hbm-validation-engineer-post-silicon-validation-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Post-Silicon Validation, Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 420 | [Sr. Hardware Reliability Engineer, Infrastructure Reliability & Quality](https://www.amazon.jobs/en/jobs/10569122/sr-hardware-reliability-engineer-infrastructure-reliability-quality) | 실리콘/시스템 검증·테스트 | AWS — Infrastructure Reliability & Quality | Austin, Texas, USA; Seattle, Washington, USA; Herndon, Virginia, USA |
| 421 | [Sr. Hardware Reliability Engineer, Infrastructure Reliability & Quality](https://www.amazon.jobs/en/jobs/10393200/sr-hardware-reliability-engineer-infrastructure-reliability-quality) | 실리콘/시스템 검증·테스트 | AWS — Infrastructure Reliability & Quality | Herndon, Virginia, USA |
| 422 | [Sr. Manufacturing Engineer – Test Support , Hardware Engineering - Manufacturing](https://www.amazon.jobs/en/jobs/10517028/sr-manufacturing-engineer-test-support-hardware-engineering-manufacturing) | 실리콘/시스템 검증·테스트 | AWS — Hardware Engineering - Manufacturing | Dublin, IRL |
| 423 | [Sr. Manufacturing Engineer, Nitro SSD, AWS Nitro SSD](https://www.amazon.jobs/en/jobs/10600468/sr-manufacturing-engineer-nitro-ssd-aws-nitro-ssd) | 실리콘/시스템 검증·테스트 | AWS — Nitro SSD, AWS Nitro SSD | Seattle, Washington, USA; Cupertino, California, USA |
| 424 | [Sr. Manufacturing Engineer, Trainium Manufacturing, Quality and Reliability](https://www.amazon.jobs/en/jobs/10516591/sr-manufacturing-engineer-trainium-manufacturing-quality-and-reliability) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Trainium Manufacturing, Quality and Reliability | Taipei City, TWN |
| 425 | [Sr. Manufacturing HW Eng, AI/ML & Storage server development](https://www.amazon.jobs/en/jobs/10585539/sr-manufacturing-hw-eng-ai-ml-storage-server-development) | 실리콘/시스템 검증·테스트 | AWS — AI/ML & Storage server development | Seattle, Washington, USA |
| 426 | [Sr. Manufacturing Product Engineer, NPI, S3 Storage Platforms](https://www.amazon.jobs/en/jobs/10600438/sr-manufacturing-product-engineer-npi-s3-storage-platforms) | 실리콘/시스템 검증·테스트 | AWS — NPI, S3 Storage Platforms | Denver, Colorado, USA |
| 427 | [Sr. NPI Manufacturing Product Engineer, AI/ML Server Development](https://www.amazon.jobs/en/jobs/10600440/sr-npi-manufacturing-product-engineer-ai-ml-server-development) | 실리콘/시스템 검증·테스트 | AWS — AI/ML Server Development | Taipei City, TWN |
| 428 | [Sr. PCIe and Interconnect Fabric Validation Engineer, Post-Silicon Validation, Annapurna Labs](https://www.amazon.jobs/en/jobs/10612757/sr-pcie-and-interconnect-fabric-validation-engineer-post-silicon-validation-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Post-Silicon Validation, Annapurna Labs | Austin, Texas, USA; Cupertino, California, USA |
| 429 | [Sr. Post-Silicon Systems Software Validation Engineer, Annapurna Labs](https://www.amazon.jobs/en/jobs/10549835/sr-post-silicon-systems-software-validation-engineer-annapurna-labs) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Software Development) | Austin, Texas, USA; San Diego, California, USA; Cupertino, California, USA |
| 430 | [Sr. Quality & Reliability Engineer, Annapurna AI Servers and Systems](https://www.amazon.jobs/en/jobs/10507426/sr-quality-reliability-engineer-annapurna-ai-servers-and-systems) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna AI Servers and Systems | Austin, Texas, USA; Seattle, Washington, USA; Cupertino, California, USA |
| 431 | [Sr. Quality & Reliability Engineer, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10446943/sr-quality-reliability-engineer-hardware-engineering-services) | 실리콘/시스템 검증·테스트 | AWS — Hardware Engineering Services | Seattle, Washington, USA |
| 432 | [Sr. RF DVT Engineer, Amazon Leo Silicon](https://www.amazon.jobs/en/jobs/10626060/sr-rf-dvt-engineer-amazon-leo-silicon) | 실리콘/시스템 검증·테스트 | Amazon Devices / Project Kuiper (Amazon Leo) — Amazon Leo Silicon | Redmond, Washington, USA; San Diego, California, USA |
| 433 | [Sr. Silicon & Systems Engineer](https://www.amazon.jobs/en/jobs/10593617/sr-silicon-systems-engineer) | 실리콘/시스템 검증·테스트 | Amazon Devices / Hardware & eero (Software Development) | Shanghai, CHN |
| 434 | [Sr. System Development Engineer, AWS EC2 Manufacturing Infrastructure Services](https://www.amazon.jobs/en/jobs/10480694/sr-system-development-engineer-aws-ec2-manufacturing-infrastructure-services) | 실리콘/시스템 검증·테스트 | AWS — AWS EC2 Manufacturing Infrastructure Services | Cupertino, California, USA |
| 435 | [Sr. System Development Engineer, AWS EC2 Manufacturing Infrastructure Services](https://www.amazon.jobs/en/jobs/10479134/sr-system-development-engineer-aws-ec2-manufacturing-infrastructure-services) | 실리콘/시스템 검증·테스트 | AWS — AWS EC2 Manufacturing Infrastructure Services | Cupertino, California, USA |
| 436 | [System Development Engineer, AWS Manufacturing Infrastructure Services](https://www.amazon.jobs/en/jobs/10480696/system-development-engineer-aws-manufacturing-infrastructure-services) | 실리콘/시스템 검증·테스트 | AWS — AWS Manufacturing Infrastructure Services | Cupertino, California, USA |
| 437 | [System Development Engineer, AWS Manufacturing Infrastructure Services](https://www.amazon.jobs/en/jobs/10479133/system-development-engineer-aws-manufacturing-infrastructure-services) | 실리콘/시스템 검증·테스트 | AWS — AWS Manufacturing Infrastructure Services | Cupertino, California, USA |
| 438 | [System Development Engineer, Mfg Bring Up and Test, AWS Mainstream Compute](https://www.amazon.jobs/en/jobs/10600445/system-development-engineer-mfg-bring-up-and-test-aws-mainstream-compute) | 실리콘/시스템 검증·테스트 | AWS — Mfg Bring Up and Test, AWS Mainstream Compute | Seattle, Washington, USA; Cupertino, California, USA |
| 439 | [System Manufacturing Engineer, Graviton server development team](https://www.amazon.jobs/en/jobs/10590973/system-manufacturing-engineer-graviton-server-development-team) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Graviton server development team | Haifa, Haifa, ISR |
| 440 | [System Manufacturing Integration Lead Engineer, Nitro Team, Annapurna Labs](https://www.amazon.jobs/en/jobs/10556386/system-manufacturing-integration-lead-engineer-nitro-team-annapurna-labs) | 실리콘/시스템 검증·테스트 | AWS — Nitro Team, Annapurna Labs | Haifa, Haifa, ISR |
| 441 | [System Product Quality & Reliability (Q&R) Engineer, Annapurna Q&R](https://www.amazon.jobs/en/jobs/10561019/system-product-quality-reliability-q-r-engineer-annapurna-q-r) | 실리콘/시스템 검증·테스트 | Annapurna Labs — Annapurna Q&R | Haifa, Haifa, ISR |
| 442 | [Test and Product Engineer](https://www.amazon.jobs/en/jobs/10599436/test-and-product-engineer) | 실리콘/시스템 검증·테스트 | Annapurna Labs (Hardware Development) | Haifa, Haifa, ISR |
