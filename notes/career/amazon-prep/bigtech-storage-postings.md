# 빅테크 5곳의 스토리지 공고 분석 — 어느 층에 자리가 있고 무엇을 요구하나

- 작성: 2026-12-17
- 관련: [[bigtech-posting-structure]] (전체 집계와 수집 방법), [[amazon-posting-structure]], [[nitro-io-stack-jd-roadmap]], [[README]]
- 묻는 것: 스토리지 일자리가 회사별로 어느 층(장치, 호스트 I/O, 서비스)에 있고, SSD 경력으로 닿는 자리가 어디인가

## 출처

수집 대상과 방법은 [[bigtech-posting-structure]] §1과 같다. 모두 2026-12-17에 각 회사 채용 사이트의 공개 검색에서 받았다.

| 회사 | 스토리지 공고를 고른 방법 |
|---|---|
| Amazon, Google | 공고 본문에서 고름. 제목에 스토리지 단어가 있거나, 본문에 장치·프로토콜·서비스 단어가 여러 번 나옴 |
| NVIDIA, Microsoft | 사이트 검색어 storage, nvme, ssd, nand, flash, filesystem에 걸린 목록 + 제목 |
| Apple | 사이트 검색어 storage, nvme에 걸린 목록 + 제목 + 요약문 |

## 0. 요약

- **스토리지 공고의 대부분은 분산 서비스 층이다.** Amazon은 약 100건 중 S3와 EBS가 46건이다. 이 층은 리눅스나 장치 지식이 아니라 분산 시스템을 요구한다.
- **장치 층(SSD·HDD) 공고는 적지만 다섯 회사 모두에 있다.** Amazon 13건, Apple 5건, NVIDIA 4건, Microsoft 4건, Google 2건이다.
- **SSD 펌웨어를 직접 만드는 공고는 Amazon Nitro SSD뿐이다.** 나머지 회사의 장치 층은 검증, 인증, 제품 엔지니어링이다.
- **SSD 검증 경력에 가장 가까운 공고**는 Amazon OEM SSD 팀, Google의 Storage Qualification Engineer(타이베이), Apple의 SSD 검증 개발자(이스라엘)다.
- **한국 근무 스토리지 엔지니어링 공고는 없다.**

## 1. 층 구분

| 층 | 하는 일 | 예 |
|---|---|---|
| 장치 | SSD·HDD 펌웨어, 하드웨어, 검증, 인증, 양산 | Nitro SSD, OEM 드라이브 팀 |
| 호스트 I/O | NVMe 프런트엔드, 드라이버, 파일 시스템, 인스턴스 로컬 디스크 | LibNVMe, Local Instance Store |
| 서비스 | 블록·오브젝트·파일 저장 서비스. 분산 시스템 | EBS, S3, Persistent Disk, Azure Storage |

## 2. 회사별 스토리지 공고 수

| 회사 | 스토리지 공고 | 장치 | 호스트 I/O | 서비스 |
|---|---|---|---|---|
| Amazon | 약 100 (본문 기준) | 13 | 3 | S3 28, EBS 18, FSx·EFS 3, Glacier 1 외 |
| Google | 약 30 (본문 기준) | 2 | 본문 기준으로는 뚜렷한 것 없음 | Cloud Storage, Persistent Disk, BigQuery Storage 등 24 |
| NVIDIA | storage 검색 346, 제목에 Storage 21 | 4 | 4 | DGX Cloud 스토리지 등 약 20 |
| Apple | storage 검색 319, 제목·요약으로 고르면 약 30 | 5 | 5 | 오브젝트 스토리지, 스토리지 운영 등 약 15 |
| Microsoft | storage 검색 188, 제목에 Storage 6 | 4 | 없음 | Azure Storage 5 |

- storage 검색 수는 넓게 걸린다. NVIDIA 346건 중 Engineering 직군은 231건이고 나머지는 영업과 컨설팅이다. Microsoft 188건에는 데이터센터 기술자 18건이 들어 있다.
- NVIDIA, Apple, Microsoft의 층 구분은 제목과 검색어로만 했다. 본문을 읽지 않았으므로 틀릴 수 있다.

## 3. 장치 층

### 3.1 Amazon — 13건

| 팀 | 건수 | 근무지 | 직무 |
|---|---|---|---|
| Nitro SSD | 7 | Cupertino | 펌웨어 개발 3, 하드웨어 설계 1, 양산 엔지니어 3 |
| OEM Solid State Drives | 2 | Cupertino | 외부 업체 SSD의 설계 검증과 시스템 통합 |
| S3 Storage Hardware, OEM Drives / S3 Storage Systems | 4 | Denver | HDD 하드웨어, HDD 상태 분석과 자동화 |

주요 공고의 요건:

| 공고 | 기본 요건 | 우대 요건 |
|---|---|---|
| Software Development Engineer, Nitro SSD (9월, 10월 게시) | 소프트웨어 개발 3년 이상 | SSD 펌웨어 개발 5년 이상. 웨어 레벨링, 가비지 컬렉션 등 SSD 구조 이해 |
| Sr. Software Development Engineer, Nitro SSD (4월 게시) | 개발 5년 이상, C/C++ 임베디드, 기술 리드 경험 | SSD 펌웨어 개발 10년 이상 |
| Hardware Dev Engineer, OEM Solid State Drives Team (5월 게시) | 부품·시스템 하드웨어 설계와 검증 5년 이상. 리눅스에서 스토리지 문제의 원인 분석과 디버깅. SSD 시스템 통합과 운용 | 리눅스에서 코딩·스크립트·디버깅 |
| Hardware Development Engineer - Storage, AWS Nitro SSD (8월 게시) | SSD 하드웨어 설계 2년 이상 | NAND 기반 스토리지 설계·디버깅 5~7년. NVMe, PCIe, ONFI 등 프로토콜 |
| SSD Mfg NPI Product Engineer, Nitro SSD (8월, 11월 게시) | 스토리지 드라이브 양산 엔지니어링 3년 이상. JEDEC 신뢰성 시험, 불량 분석 | 펌웨어 올리기, 장치 로그 읽기 |
| System Development Engineer II, S3 OEM Drives (12월 게시) | 개발 2년 이상, 시스템 운영 7년 이상 | Python, PowerShell |

- Nitro SSD 일반 직급 공고의 업무는 SSD 펌웨어 설계와 코드 작성, 외부 업체와의 펌웨어 공동 개발, 하드웨어·검증 팀과의 통합이다.
- Nitro SSD는 4월부터 11월까지 공고가 끊기지 않고 올라왔다.
- OEM SSD 팀 공고는 본문에 지원 마감이 2026-12-17로 적혀 있다.

### 3.2 다른 회사

| 회사 | 공고 | 근무지 | 내용 |
|---|---|---|---|
| Google | Senior Storage Qualification Engineer, Google Cloud | 타이베이 | 스토리지 시험 계획, 전기·기능·신뢰성·성능 시험, 공급사와 원인 분석, 시험 자동화 스크립트 |
| Google | Software Engineering Manager, Pixel Storage UFS | 신베이 | Pixel 폰의 UFS 스토리지. SoC 통합, 장치 선정, 검증. 관리자 자리 |
| Apple | NAND Product Engineer 2건, NAND ATE Test Engineer 2건 | 미국 | NAND 제품·시험 엔지니어링 (Hardware 조직) |
| Apple | SW Developer For Validation-SSD | 이스라엘 | SSD 검증용 소프트웨어 개발 |
| NVIDIA | Senior Manager, Storage Engineering | Santa Clara | firmware, kernel, NAND, NVMe 검색에 모두 걸림. 관리자 자리 |
| NVIDIA | SoC Product Architect, Memory Ecosystem | Santa Clara | NAND, NVMe, SSD 검색에 걸림 |
| NVIDIA | Systems Validation Engineer, Hardware Design Validation Engineer | Santa Clara | firmware, NVMe 검색에 걸림 |
| Microsoft | Firmware Engineer II, Principal Firmware Architect | Redmond | firmware, NVMe 검색에 걸림 |
| Microsoft | Senior Hardware System Engineer-Storage | 신베이 | firmware, SSD 검색에 걸림 |
| Microsoft | Senior Hardware Engineer | Redmond | NVMe, storage 검색에 걸림 |

- Amazon을 뺀 회사는 SSD를 사서 쓰는 쪽이다. 그래서 장치 층 공고가 인증, 검증, 공급사 관리에 가깝다.
- 대만 근무가 세 건이다(Google 2, Microsoft 1). 한국에서 가장 가까운 근무지다.

## 4. 호스트 I/O 층

| 회사 | 공고 | 근무지 | 내용 |
|---|---|---|---|
| Amazon | Software Development Engineer / Sr., Annapurna Labs - LibNVMe | Cupertino | Nitro 카드의 NVMe 프런트엔드 ([[amazon-posting-structure]]) |
| Amazon | Software Development Engineer, EC2 Nitro, EC2 Local Instance Store | Santa Clara | 인스턴스 스토리지 데이터 플레인. 개발 5년 이상. 우대: 임베디드 펌웨어 3년, 장치 드라이버, NVMe |
| NVIDIA | Principal Block and File Storage Software Engineer, Linux - DGX Cloud | Santa Clara | linux, kernel, NVMe 검색에 걸림 |
| NVIDIA | Senior Software Engineer, AI Storage Infrastructure | Santa Clara | linux, kernel, NVMe, filesystem 검색에 걸림 |
| NVIDIA | Senior Performance Research and Analysis Engineer | 이스라엘 Yokneam | linux, kernel, firmware, NVMe 검색에 걸림 |
| Apple | File Systems Software Engineer | 미국 | Core OS의 파일 시스템 팀. NVMe 검색에 걸림 |
| Apple | Software Engineer / Senior, Storage Substrate | 미국 | 차세대 저장 장치를 받아들이는 저수준 저장 계층 |
| Apple | Storage Infrastructure - Apple Service Engineering 2건 | 미국 | 장치에 맞춘 저수준 스토리지와 고성능 I/O 스택 |

- 이 층은 공고 수가 가장 적다. 다섯 회사를 합쳐 12건 안팎이다.
- Google은 본문 기준으로 이 층에 뚜렷한 스토리지 공고가 없었다. Compute Engine의 가상화 공고는 [[bigtech-posting-structure]] §3.4에 있다.

## 5. 서비스 층

| 회사 | 주요 팀 | 근무지 |
|---|---|---|
| Amazon | S3 28건, EBS 18건, FSx·EFS 3건, Glacier 1건 | S3: Seattle 13, Vancouver 9. EBS: Seattle 8, Boston 6, Tel Aviv 2 |
| Google | Google Cloud Storage, Persistent Disk, Block Storage Control Plane, BigQuery Storage, Filestore, Colossus 운영, Distributed Cloud AI Storage | Sunnyvale, Kirkland·Seattle, Tel Aviv, Bengaluru |
| NVIDIA | DGX Cloud의 블록·파일·오브젝트 스토리지, 스토리지 운영, HPC 스토리지 설계 | Santa Clara, 이스라엘 |
| Apple | Apple Cloud Object Storage, 스토리지 운영(SRE) | 미국, 영국, 프랑스 |
| Microsoft | Azure Storage, Azure Blob Storage, Storage Infrastructure | 미국 |

Amazon 서비스 층 공고가 본문에서 요구하는 것:

| 단어 | EBS 18건 중 | S3 28건 중 |
|---|---|---|
| distributed | 16 | 23 |
| C/C++ | 9 | 5 |
| Java | 5 | 7 |
| Linux | 0 | 1 |
| kernel | 0 | 0 |

- 서비스 층은 분산 시스템 경험을 묻는다. 리눅스나 커널이라는 단어는 거의 나오지 않는다.
- Google 서비스 층 24건 중 14건이 경력 8년을 요구한다. Staff 이상 직급이 대부분이다.
- EBS는 C/C++ 비중이 S3보다 높다.

## 6. SSD 경력에서 본 거리

| 내 경력이 | 가장 가까운 공고 | 걸리는 점 |
|---|---|---|
| SSD 펌웨어 | Amazon Nitro SSD (Software Development Engineer) | 우대 요건이 SSD 펌웨어 5년 이상 |
| SSD 검증 | Amazon OEM SSD 팀, Google Storage Qualification Engineer, Apple SSD 검증 개발자 | Amazon OEM SSD 팀은 5년 이상. Google 공고는 Senior |
| 둘 다 | Amazon Local Instance Store, LibNVMe | 장치가 아니라 호스트 쪽 코드를 쓴다. C/C++ 시스템 개발 실적이 필요하다 |

- 장치 층 공고는 대부분 3~5년 이상을 요구한다.
- 서비스 층(S3, EBS)은 공고가 가장 많지만 SSD 경력과 거리가 가장 멀다.

## 7. 한계

- NVIDIA, Apple, Microsoft는 본문을 받지 않았다. §3, §4의 "검색에 걸림"은 그 단어가 공고 어딘가에 있다는 뜻일 뿐이다.
- 사이트 검색이 비슷한 글자까지 잡는 경우가 있었다. NVIDIA와 Microsoft의 spdk 검색(77건, 33건)은 관계없는 공고가 대부분이라 쓰지 않았다. Apple의 ssd 검색은 1,526건이 걸려 쓰지 않았다.
- Amazon은 기술 직군 3개만 받았다. 다른 직군에 있는 스토리지 공고는 빠졌다.
- Meta는 받지 못했다.
- 하루의 단면이다. 게시일은 수집일 기준이다.

## 8. 장치·호스트 층 공고 목록

층 구분은 §2의 주의와 같다. NVIDIA의 "게시"는 수집일(12-17) 기준 표시다.

| 회사 | 층 | 공고 | 근무지 | 게시 |
|---|---|---|---|---|
| Amazon | 장치 | [Hardware Dev Engineer, OEM Solid State Drives Team](https://www.amazon.jobs/en/jobs/10423860) | Cupertino, California, USA | May 19, 2026 |
| Amazon | 장치 | [Hardware Development Engineer - Storage, AWS Nitro SSD](https://www.amazon.jobs/en/jobs/10493502) | Cupertino, California, USA | August  5, 2026 |
| Amazon | 장치 | [SSD Mfg NPI Product Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10493501) | Cupertino, California, USA | August  5, 2026 |
| Amazon | 장치 | [SSD Mfg NPI Product Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10599156) | Cupertino, California, USA | November  9, 2026 |
| Amazon | 장치 | [Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10557129) | Cupertino, California, USA | September 22, 2026 |
| Amazon | 장치 | [Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10569355) | Cupertino, California, USA | October  5, 2026 |
| Amazon | 장치 | [Sr Hardware Dev Engineer, OEM Solid State Drives Team](https://www.amazon.jobs/en/jobs/10371932) | Cupertino, California, USA | March 19, 2026 |
| Amazon | 장치 | [Sr. HDD Hardware Engineer, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10624892) | Denver, Colorado, USA | December 10, 2026 |
| Amazon | 장치 | [Sr. HDD Hardware Engineer, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10517481) | Denver, Colorado, USA | August 27, 2026 |
| Amazon | 장치 | [Sr. Manufacturing Engineer, Nitro SSD, AWS Nitro SSD](https://www.amazon.jobs/en/jobs/10600468) | Cupertino, California, USA | November  9, 2026 |
| Amazon | 장치 | [Sr. Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10396838) | Cupertino, California, USA | April 20, 2026 |
| Amazon | 장치 | [Sr. Systems Development Engineer - Storage Systems Team, S3 Storage Systems Team](https://www.amazon.jobs/en/jobs/10424555) | Denver, Colorado, USA | May 19, 2026 |
| Amazon | 장치 | [System Development Engineer II, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10624890) | Denver, Colorado, USA | December 10, 2026 |
| Amazon | 호스트 I/O | [Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10614043) | Cupertino, California, USA | November 25, 2026 |
| Amazon | 호스트 I/O | [Software Development Engineer, EC2 Nitro, EC2 Local Instance Store](https://www.amazon.jobs/en/jobs/10534987) | Santa Clara, California, USA | September  9, 2026 |
| Amazon | 호스트 I/O | [Sr. Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10615061) | Cupertino, California, USA | November 26, 2026 |
| Google | 장치 | [Senior Storage Qualification Engineer, Google Cloud](https://www.google.com/about/careers/applications/jobs/results/87927152774652614) | Taipei, Taiwan |  |
| Google | 장치 | [Software Engineering Manager, Pixel Storage UFS](https://www.google.com/about/careers/applications/jobs/results/104651162719789766) | New Taipei, Banqiao District, New Taipei |  |
| Google | 블록 서비스 | [Engineering Manager, Persistent Disk](https://www.google.com/about/careers/applications/jobs/results/98690429939000006) | Bengaluru, Karnataka, India |  |
| Google | 블록 서비스 | [Software Engineer, Persistent Disk, PhD, Early Career, 2026](https://www.google.com/about/careers/applications/jobs/results/95785531123606214) | Bengaluru, Karnataka, India |  |
| Google | 블록 서비스 | [Software Engineering Manager II, Block Storage Control Plane](https://www.google.com/about/careers/applications/jobs/results/112649396847289030) | Kirkland, WA, USA |  |
| Google | 블록 서비스 | [Staff Software Engineer, Persistent Disk](https://www.google.com/about/careers/applications/jobs/results/114830937438462662) | Sunnyvale, CA, USA |  |
| NVIDIA | 장치 | [Hardware Design Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Design-Validation-Engineer_JR2029438) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 장치 | [Senior Manager, Storage Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Engineering_JR2024280) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 장치 | [SoC Product Architect, Memory Ecosystem](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/SoC-Product-Architect--Memory-Ecosystem_JR2019756) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 장치 | [Systems Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Validation-Engineer_JR2002546) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 호스트 I/O | [Principal Block and File Storage Software Engineer, Linux - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Block-File-Storage-Software-Engineer--Linux---DGX-Cloud_JR2024421) | US-CA-Santa-Clara | Posted 5 Days Ago |
| NVIDIA | 호스트 I/O | [Senior Linux Systems Engineer - EDA Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Linux-Systems-Engineer---EDA-Infrastructure_JR2025019) | US-CA-Remote | Posted Yesterday |
| NVIDIA | 호스트 I/O | [Senior Performance Research and Analysis Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Research-and-Analysis-Engineer_JR2028611) | Israel-Yokneam | Posted 30+ Days Ago |
| NVIDIA | 호스트 I/O | [Senior Software Engineer, AI Storage Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Storage-Infrastructure_JR2031191) | US-CA-Santa-Clara | Posted 8 Days Ago |
| NVIDIA | 서비스·운영 | [Distinguished Engineer, Storage – AI Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Storage---AI-Cloud_JR2018037) | US-CA-Santa-Clara | Posted 9 Days Ago |
| NVIDIA | 서비스·운영 | [High-Performance Storage Architect, NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/High-Performance-Storage-Architect--NVIS_JR2024081) | US-CA-Remote | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Manager, Software Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Software-Engineering_JR2029432) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Principal Product Manager - DSX and DGXC Storage](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Product-Manager---DSX-and-DGXC-Storage_JR2026946) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Principal Storage Software Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Principal-Storage-Software-Engineer---DGX-Cloud_JR2019275) | Israel-Tel-Aviv | Posted 30+ Days Ago |
| NVIDIA | 서비스·운영 | [Senior AI Storage Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-AI-Storage-Software-Architect_JR1997866) | Israel-Raanana | Posted 30+ Days Ago |
| NVIDIA | 서비스·운영 | [Senior DevTech Compute Engineer, Compression and Data Processing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-DevTech-Compute-Engineer--Compression-and-Data-Processing_JR2023439) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Engineering Manager, Object Storage - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CO-Remote/Senior-Engineering-Manager--Object-Storage---DGX-Cloud_JR2029460) | US-CO-Remote | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Full-Stack Software Engineer, Storage Management Platform - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Kubernetes-and-Virtualization---DGX-Cloud_JR2007944) | US-CA-Santa-Clara | Posted Yesterday |
| NVIDIA | 서비스·운영 | [Senior HPC Architect, Storage Management at Scale](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Architect--Storage-Management-at-Scale_JR2030470) | US-CA-Santa-Clara | Posted 12 Days Ago |
| NVIDIA | 서비스·운영 | [Senior HPC Storage Engineer - EDA Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Storage-Engineer_JR2014997) | US-CA-Santa-Clara | Posted 10 Days Ago |
| NVIDIA | 서비스·운영 | [Senior High-Performance Storage Architect - NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Australia-Remote/Senior-High-Performance-Storage-Architect---NVIS_JR2024695) | Australia-Remote | Posted 30+ Days Ago |
| NVIDIA | 서비스·운영 | [Senior High-Performance Storage Architect - NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Mumbai/Senior-High-Performance-Storage-Architect---NVIS_JR2024694) | India-Mumbai | Posted 30+ Days Ago |
| NVIDIA | 서비스·운영 | [Senior Manager, Storage Production Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Production-Engineering_JR2021663) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Site Reliability Engineer – Distributed Storage](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Site-Reliability-Engineer---Distributed-Storage_JR2029878) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Site Reliability Engineering - Storage](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Site-Reliability-Engineering---Storage_JR2023556) | Israel-Yokneam | Posted 30+ Days Ago |
| NVIDIA | 서비스·운영 | [Senior Software Architect, AI Systems and Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Architect--AI-Networking_JR2008501) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Software Engineer - Applied Research in Robotics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Software-Engineer---Applied-Research-in-Robotics_JR2021411) | India-Bengaluru | Posted 30+ Days Ago |
| NVIDIA | 서비스·운영 | [Senior Software Engineer, AI Data](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Data_JR2029702) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Software Engineer, Object Storage - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Object-Storage---DGX-Cloud_JR2025155) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Software Engineer, Release Management Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Release-Infrastructure-Architect_JR2028878) | US-CA-Santa-Clara | Posted 10 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Storage Infrastructure Software Engineer - EDA Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Infrastructure-Software-Engineer_JR2026658) | US-CA-Santa-Clara | Posted Yesterday |
| NVIDIA | 서비스·운영 | [Senior Storage Production Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Production-Engineer---DGX-Cloud_JR2019643) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior Storage Software Engineer, DGXC Data Services](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Software-Engineer--DGXC-Data-Services_JR2020844) | US-CA-Santa-Clara | Posted 21 Days Ago |
| NVIDIA | 서비스·운영 | [Senior System Software Engineer - Automotive](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer---Automotive_JR2014484) | India-Bengaluru | Posted 30+ Days Ago |
| NVIDIA | 서비스·운영 | [Senior Test Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Test-Infrastructure-Engineer_JR2023429) | US-CA-Santa-Clara | Posted 21 Days Ago |
| Apple | 장치 | [NAND ATE Test Engineer](https://jobs.apple.com/en-us/details/200683113) | Cupertino | 2026-09-16 |
| Apple | 장치 | [NAND ATE Test Engineer](https://jobs.apple.com/en-us/details/200684243) | Cupertino | 2026-09-16 |
| Apple | 장치 | [NAND Product Engineer](https://jobs.apple.com/en-us/details/200683980) | Cupertino | 2026-11-07 |
| Apple | 장치 | [NAND Product Engineer](https://jobs.apple.com/en-us/details/200683981) | Cupertino | 2026-10-01 |
| Apple | 장치 | [SW Developer For Validation-SSD](https://jobs.apple.com/en-us/details/200623639) | Herzliya | 2026-08-17 |
| Apple | 호스트 I/O | [File Systems Software Engineer](https://jobs.apple.com/en-us/details/200699591) | Cupertino | 2026-12-14 |
| Apple | 호스트 I/O | [Senior Software Engineer - Storage Substrate](https://jobs.apple.com/en-us/details/200694569) | Cupertino | 2026-11-13 |
| Apple | 호스트 I/O | [Software Engineer - Storage Substrate](https://jobs.apple.com/en-us/details/200691280) | San Francisco | 2026-12-11 |
| Apple | 호스트 I/O | [Storage Infrastructure - ASE](https://jobs.apple.com/en-us/details/200661012) | Seattle Metro Area | 2026-05-18 |
| Apple | 호스트 I/O | [Storage Infrastructure - Apple Service Engineering](https://jobs.apple.com/en-us/details/200684138) | Seattle | 2026-09-16 |
| Microsoft | 장치 | [Firmware Engineer II](https://apply.careers.microsoft.com/careers/job/1970393556933151) | United States, Washington, Redmond |  |
| Microsoft | 장치 | [Principal Firmware Architect](https://apply.careers.microsoft.com/careers/job/1970393557053572) | United States, Washington, Redmond |  |
| Microsoft | 장치 | [Senior Hardware Engineer](https://apply.careers.microsoft.com/careers/job/1970393557037788) | United States, Washington, Redmond |  |
| Microsoft | 장치 | [Senior Hardware System Engineer-Storage](https://apply.careers.microsoft.com/careers/job/1970393557074940) | Taiwan, New Taipei City, New Taipei City |  |
| Microsoft | 서비스 | [Principal Software Engineer - Azure Blob Storage](https://apply.careers.microsoft.com/careers/job/1970393556962252) | United States, Multiple Locations, Multi |  |
| Microsoft | 서비스 | [Principal Software Engineer - Azure Storage](https://apply.careers.microsoft.com/careers/job/1970393557072474) | United States, Multiple Locations, Multi |  |
| Microsoft | 서비스 | [Principal Software Engineer, Storage Infrastructure](https://apply.careers.microsoft.com/careers/job/1970393557024780) | United States, Washington, Redmond |  |
| Microsoft | 서비스 | [Principal Technical Program Manager - Azure Storage Platforms](https://apply.careers.microsoft.com/careers/job/1970393557070719) | United States, Multiple Locations, Multi |  |
| Microsoft | 서비스 | [Senior Software Engineer - Azure Storage](https://apply.careers.microsoft.com/careers/job/1970393557000673) | United States, Multiple Locations, Multi |  |
| Microsoft | 기타 | [Research Intern - Gray Systems Lab (GSL)](https://apply.careers.microsoft.com/careers/job/1970393557045445) | United States, Washington, Redmond |  |

## 9. Amazon 스토리지 공고 전체 — 83건

제목으로 고른 것이다. 기술 직군 3개(소프트웨어, 하드웨어, 시스템·품질·보안)에서만 받았다. 제목에 팀 이름이 없는 공고는 빠질 수 있다.

### Nitro SSD (자체 SSD) — 7건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Hardware Development Engineer - Storage, AWS Nitro SSD](https://www.amazon.jobs/en/jobs/10493502) | Cupertino, California, USA | 2026-08-05 |
| [SSD Mfg NPI Product Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10493501) | Cupertino, California, USA | 2026-08-05 |
| [SSD Mfg NPI Product Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10599156) | Cupertino, California, USA | 2026-11-09 |
| [Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10557129) | Cupertino, California, USA | 2026-09-22 |
| [Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10569355) | Cupertino, California, USA | 2026-10-05 |
| [Sr. Manufacturing Engineer, Nitro SSD, AWS Nitro SSD](https://www.amazon.jobs/en/jobs/10600468) | Cupertino, California, USA | 2026-11-09 |
| [Sr. Software Development Engineer, Nitro SSD](https://www.amazon.jobs/en/jobs/10396838) | Cupertino, California, USA | 2026-04-20 |

### OEM SSD 팀 (외부 업체 SSD) — 2건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Hardware Dev Engineer, OEM Solid State Drives Team](https://www.amazon.jobs/en/jobs/10423860) | Cupertino, California, USA | 2026-05-19 |
| [Sr Hardware Dev Engineer, OEM Solid State Drives Team](https://www.amazon.jobs/en/jobs/10371932) | Cupertino, California, USA | 2026-03-19 |

### HDD 팀 (S3 드라이브) — 4건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Sr. HDD Hardware Engineer, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10517481) | Denver, Colorado, USA | 2026-08-27 |
| [Sr. HDD Hardware Engineer, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10624892) | Denver, Colorado, USA | 2026-12-10 |
| [Sr. Systems Development Engineer - Storage Systems Team, S3 Storage Systems Team](https://www.amazon.jobs/en/jobs/10424555) | Denver, Colorado, USA | 2026-05-19 |
| [System Development Engineer II, S3 Storage Hardware, OEM Drives](https://www.amazon.jobs/en/jobs/10624890) | Denver, Colorado, USA | 2026-12-10 |

### LibNVMe (Nitro 카드 NVMe 프런트엔드) — 2건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10614043) | Cupertino, California, USA | 2026-11-25 |
| [Sr. Software Development Engineer, Annapurna Labs - LibNVMe](https://www.amazon.jobs/en/jobs/10615061) | Cupertino, California, USA | 2026-11-26 |

### EC2 Local Instance Store — 1건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Software Development Engineer, EC2 Nitro, EC2 Local Instance Store](https://www.amazon.jobs/en/jobs/10534987) | Santa Clara, California, USA | 2026-09-09 |

### 스토리지 서버 하드웨어 — 9건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Cloud Hardware Development Engineer, Storage , AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10392012) | Denver, Colorado, USA | 2026-04-14 |
| [Cloud Hardware Development Engineer, Storage , AWS Hardware Engineering, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10524438) | Denver, Colorado, USA | 2026-09-01 |
| [Cloud Hardware Development Engineer, Storage , AWS Hardware Engineering, Hardware Engineering Services](https://www.amazon.jobs/en/jobs/10542521) | Denver, Colorado, USA | 2026-09-15 |
| [Manager, Cloud Hardware Development, Storage and Specialized Servers](https://www.amazon.jobs/en/jobs/10617963) | Seattle, Washington, USA | 2026-12-02 |
| [Senior Cloud Hardware Development Engineer, Cloud AI/ML/storage server teams](https://www.amazon.jobs/en/jobs/10394866) | Cupertino, California, USA | 2026-04-17 |
| [Senior Cloud Hardware Development Engineer, Cloud AI/ML/storage server teams](https://www.amazon.jobs/en/jobs/10433281) | Seattle, Washington, USA | 2026-05-28 |
| [Sr. Manufacturing HW Eng, AI/ML & Storage server development](https://www.amazon.jobs/en/jobs/10585539) | Seattle, Washington, USA | 2026-10-22 |
| [Sr. Systems Development Engineer - Trusted Servers and Archival Storage Team, Trusted Servers/Archival Storage Team](https://www.amazon.jobs/en/jobs/3207919) | Denver, Colorado, USA | 2026-03-18 |
| [Sr. Technical Program Manager - Storage, AWS Hardware Engineering](https://www.amazon.jobs/en/jobs/10567661) | Denver, Colorado, USA | 2026-10-02 |

### EBS (블록 스토리지 서비스) — 18건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Senior Software Development Engineer, Elastic Block Storage, Server Durability Engine](https://www.amazon.jobs/en/jobs/10396356) | Tel Aviv-Yafo, Tel Aviv, ISR | 2026-04-20 |
| [Senior Software Engineer - Deployment Infrastructure, EBS Server Agility](https://www.amazon.jobs/en/jobs/10443590) | Boston, Massachusetts, USA | 2026-06-09 |
| [Senior Software Engineer - Developer Infrastructure, AWS EBS, EBS Server Agility](https://www.amazon.jobs/en/jobs/10443638) | Boston, Massachusetts, USA | 2026-06-09 |
| [Senior Software Engineer, AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10454191) | Seattle, Washington, USA | 2026-06-19 |
| [Software Dev Engineer II, EBS Placement](https://www.amazon.jobs/en/jobs/10403086) | Seattle, Washington, USA | 2026-04-24 |
| [Software Dev Engineer II, EBS Placement](https://www.amazon.jobs/en/jobs/10433756) | Seattle, Washington, USA | 2026-05-28 |
| [Software Development Engineer II, AWS EBS Backup Snapshot & Edge](https://www.amazon.jobs/en/jobs/10461800) | Bellevue, Washington, USA | 2026-06-29 |
| [Software Development Engineer II, EBS Snapshots](https://www.amazon.jobs/en/jobs/10630424) | Seattle, Washington, USA | 2026-12-17 |
| [Software Development Engineer II, Elastic Block Store (EBS), Elastic Block Store, Provisioning](https://www.amazon.jobs/en/jobs/10627138) | Seattle, Washington, USA | 2026-12-11 |
| [Software Development Engineer, Elastic Block Storage (EBS), Capacity Optimization](https://www.amazon.jobs/en/jobs/10476399) | Boston, Massachusetts, USA | 2026-07-16 |
| [Software Development Engineer, Elastic Block Store](https://www.amazon.jobs/en/jobs/10584623) | Vancouver, British Columbia, CAN | 2026-10-20 |
| [Software Development Manager, AWS EBS Data Plane - Durability Engine](https://www.amazon.jobs/en/jobs/10468890) | Tel Aviv-Yafo, Tel Aviv, ISR | 2026-07-08 |
| [Software Development Manager, AWS Elastic Block Store (EBS) Data Plane](https://www.amazon.jobs/en/jobs/10601716) | Seattle, Washington, USA | 2026-11-10 |
| [Software Development Manager, EBS Server Agility](https://www.amazon.jobs/en/jobs/10577595) | Boston, Massachusetts, USA | 2026-10-13 |
| [Software Engineer II - AWS Elastic Block Store (EBS) Performance,  AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10624153) | Seattle, Washington, USA | 2026-12-09 |
| [Software Engineer II, AWS Elastic Block Store (EBS) Performance](https://www.amazon.jobs/en/jobs/10457529) | Seattle, Washington, USA | 2026-06-24 |
| [Sr. Software Dev Engineer, EBS](https://www.amazon.jobs/en/jobs/10497690) | Boston, Massachusetts, USA | 2026-08-10 |
| [Sr. Software Development Manager, EBS](https://www.amazon.jobs/en/jobs/10592295) | Boston, Massachusetts, USA | 2026-10-29 |

### S3 (오브젝트 스토리지 서비스) — 28건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [SDM, S3 Console](https://www.amazon.jobs/en/jobs/10607714) | Vancouver, British Columbia, CAN | 2026-11-17 |
| [Senior Software Development Engineer, S3 Storage Cells](https://www.amazon.jobs/en/jobs/10516064) | Seattle, Washington, USA | 2026-08-26 |
| [Senior Software Development Manager, S3](https://www.amazon.jobs/en/jobs/10543784) | Vancouver, British Columbia, CAN | 2026-09-15 |
| [Software Dev Engineer III, S3 ShardStore Application](https://www.amazon.jobs/en/jobs/10442635) | Vancouver, British Columbia, CAN | 2026-06-08 |
| [Software Development Engineer, AWS Simple Storage Service, S3](https://www.amazon.jobs/en/jobs/10626449) | Seattle, Washington, USA | 2026-12-10 |
| [Software Development Engineer, S3 Buckets](https://www.amazon.jobs/en/jobs/10533654) | Seattle, Washington, USA | 2026-09-09 |
| [Software Development Engineer, S3 Index Control Plane](https://www.amazon.jobs/en/jobs/10482904) | Vancouver, British Columbia, CAN | 2026-07-23 |
| [Software Development Engineer, S3 Index Control Plane](https://www.amazon.jobs/en/jobs/10496234) | Vancouver, British Columbia, CAN | 2026-08-07 |
| [Software Development Engineer, S3 Index Control Plane](https://www.amazon.jobs/en/jobs/10497180) | Vancouver, British Columbia, CAN | 2026-08-10 |
| [Software Development Engineer, S3 Keystone](https://www.amazon.jobs/en/jobs/10471636) | Seattle, Washington, USA | 2026-07-10 |
| [Software Development Engineer, S3 Repair](https://www.amazon.jobs/en/jobs/10560690) | Seattle, Washington, USA | 2026-09-25 |
| [Software Development Engineer, S3 Repair](https://www.amazon.jobs/en/jobs/10629008) | Seattle, Washington, USA | 2026-12-15 |
| [Software Development Engineer, S3 Storage Cells](https://www.amazon.jobs/en/jobs/10516065) | Seattle, Washington, USA | 2026-08-26 |
| [Software Development Manager (SDM), Amazon S3](https://www.amazon.jobs/en/jobs/10573499) | Seattle, Washington, USA | 2026-10-08 |
| [Software Development Manager , S3 Compute](https://www.amazon.jobs/en/jobs/10452898) | Cambridge, England, GBR | 2026-06-18 |
| [Software Development Manager, AWS S3 Tables](https://www.amazon.jobs/en/jobs/10553535) | Seattle, Washington, USA | 2026-09-18 |
| [Software Development Manager, AWS S3 Tables](https://www.amazon.jobs/en/jobs/10553536) | Cambridge, England, GBR | 2026-09-18 |
| [Software Development Manager, Amazon S3](https://www.amazon.jobs/en/jobs/10408254) | Seattle, Washington, USA | 2026-04-30 |
| [Software Development Manager, Amazon Simple Storage Service, S3 Express](https://www.amazon.jobs/en/jobs/10586568) | Seattle, Washington, USA | 2026-10-27 |
| [Software Development Manager, S3](https://www.amazon.jobs/en/jobs/10560402) | Seattle, Washington, USA | 2026-09-25 |
| [Software Development Manager, S3](https://www.amazon.jobs/en/jobs/10573788) | Herndon, Virginia, USA | 2026-10-08 |
| [Software Development Manager, S3 Capacity Planning & Execution, S3 Capacity Management (Praxis)](https://www.amazon.jobs/en/jobs/10611462) | Seattle, Washington, USA | 2026-11-25 |
| [Software Development Manager, S3 Index](https://www.amazon.jobs/en/jobs/10597222) | Vancouver, British Columbia, CAN | 2026-11-04 |
| [Software Development Manager, S3 Storage](https://www.amazon.jobs/en/jobs/10598795) | Vancouver, British Columbia, CAN | 2026-11-09 |
| [Software Engineer, S3 Discovery](https://www.amazon.jobs/en/jobs/10556682) | Vancouver, British Columbia, CAN | 2026-09-22 |
| [Sr. Manufacturing Product Engineer, NPI, S3 Storage Platforms](https://www.amazon.jobs/en/jobs/10600438) | Denver, Colorado, USA | 2026-11-18 |
| [Sr. Software Development Engineer, S3, Simple Storage Service (S3)](https://www.amazon.jobs/en/jobs/10583243) | Arlington, Virginia, USA | 2026-10-19 |
| [Systems Development Engineer, S3](https://www.amazon.jobs/en/jobs/10420262) | Herndon, Virginia, USA | 2026-05-14 |

### FSx·EFS·Glacier — 4건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Software Dev Engineer - AWS Glacier](https://www.amazon.jobs/en/jobs/10607741) | Seattle, Washington, USA | 2026-11-18 |
| [Software Development Manager, Amazon FSx for NetApp ONTAP](https://www.amazon.jobs/en/jobs/10628438) | New York, New York, USA | 2026-12-14 |
| [Software Development Manager, Amazon FSx for Windows](https://www.amazon.jobs/en/jobs/3169079) | Boston, Massachusetts, USA | 2026-01-28 |
| [Sr. Product Mgr – Technical External Services, Amazon FSx](https://www.amazon.jobs/en/jobs/10616702) | New York, New York, USA | 2026-11-30 |

### 기타 스토리지 소프트웨어 — 8건

| 공고 | 근무지 | 게시일 |
|---|---|---|
| [Principal Engineer, Storage/Performance](https://www.amazon.jobs/en/jobs/3067445) | Seattle, Washington, USA | 2025-08-27 |
| [Principal, Senior, Distinguished Engineer, AWS Foundational Data & Storage Services, AWS Foundational Data & Storage Services](https://www.amazon.jobs/en/jobs/10577071) | Seattle, Washington, USA | 2026-10-13 |
| [Principal, Senior, Distinguished Engineer, AWS Foundational Data & Storage Services, AWS Foundational Data & Storage Services](https://www.amazon.jobs/en/jobs/10592759) | Vancouver, British Columbia, CAN | 2026-10-29 |
| [Senior Software Development Engineer, Transactional Data Storage](https://www.amazon.jobs/en/jobs/10554410) | Dublin, IRL | 2026-09-21 |
| [Software Development Engineer — Storage](https://www.amazon.jobs/en/jobs/10440288) | Austin, Texas, USA | 2026-06-04 |
| [Software Development Engineer — Storage](https://www.amazon.jobs/en/jobs/10554947) | Austin, Texas, USA | 2026-09-21 |
| [Software Development Engineer, DynamoDB Storage](https://www.amazon.jobs/en/jobs/10440556) | Seattle, Washington, USA | 2026-06-05 |
| [Software Development Engineer, DynamoDB Storage](https://www.amazon.jobs/en/jobs/10440557) | Seattle, Washington, USA | 2026-06-05 |
