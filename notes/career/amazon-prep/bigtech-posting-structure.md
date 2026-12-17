# 빅테크 5곳의 채용 공고 전체 집계 — 무엇을 기준으로 공고를 내고, 리눅스 자리는 어디에 있나

- 작성: 2026-12-17
- 관련: [[amazon-posting-structure]] (Amazon 상세), [[bigtech-linux-system-postings]] (리눅스 시스템 공고 774건 목록), [[nitro-io-stack-jd-roadmap]], [[README]]
- 묻는 것: (1) 회사마다 공고를 내는 단위가 무엇인가, (2) 리눅스 시스템 일자리는 어느 회사에 얼마나 있나, (3) 한국 근무 자리가 있나

## 출처

| 번호 | 출처 | 확인 수준 |
|---|---|---|
| S1 | Amazon 채용 사이트 공개 검색 JSON (`www.amazon.jobs/en/search.json`) | 직접 받아 집계 |
| S2 | Google Careers 공개 검색 결과 페이지 (`www.google.com/about/careers/applications/jobs/results`) | 직접 받아 집계 |
| S3 | NVIDIA Workday 공개 API (`nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/jobs`) | 직접 받아 집계 |
| S4 | Apple 채용 사이트 공개 검색 페이지 (`jobs.apple.com/en-us/search`) | 직접 받아 집계 |
| S5 | Microsoft Careers 공개 검색 API (`apply.careers.microsoft.com/api/pcsx/search`) | 직접 받아 집계 |
| S6 | 채용 방식에 대한 익명 후기: [Blind — Google team match](https://www.teamblind.com/post/can-someone-explain-google-team-match-to-me-n1jq2af3), [IGotAnOffer — Google team matching](https://igotanoffer.com/en/advice/google-team-matching), [Blind — does facebook hire for the team or the company](https://www.teamblind.com/post/does-facebook-hire-for-the-team-or-the-company-yoshmefj), [Blind — no more bootcamp at meta](https://www.teamblind.com/post/no-more-bootcamp-at-meta-w5fnggby), [Exponent — Meta SWE interview](https://www.tryexponent.com/guides/meta-software-engineer-interview) | 검색 요약만 |

모두 2026-12-17에 받았다. Meta는 받지 못했다(§6).

## 0. 요약

- **리눅스 시스템 공고는 NVIDIA(314건)와 Amazon(303건)에 몰려 있다.** Apple 77건, Google 52건, Microsoft 28건이다.
- **공고를 내는 단위는 회사마다 다르다.** Amazon은 팀, Google은 직무와 제품 영역, Microsoft는 직군과 직급이다. NVIDIA와 Apple은 직무 이름에 분야를 붙인다.
- **Microsoft는 Windows가 Linux보다 많이 걸린다**(192건 대 103건). 나머지 넷은 Linux가 더 많다.
- **한국 근무 리눅스 시스템 자리는 NVIDIA의 자율주행 시스템 소프트웨어 2건뿐이다.**

## 1. 집계 대상과 방법

| 회사 | 받은 공고 | 범위 | 본문 |
|---|---|---|---|
| Amazon | 4,083 | 기술 직군 3개(소프트웨어, 하드웨어, 시스템·품질·보안). 전체는 약 2만 건 | 있음 |
| Google | 2,749 | 전체 직군 | 있음 |
| NVIDIA | 2,670 | 전체 직군 | 없음 (목록만) |
| Apple | 5,255 | 전체 직군. 근무지만 다른 중복을 합친 수 (사이트 표시는 6,669) | 없음 (요약만) |
| Microsoft | 2,091 | 전체 직군 | 없음 (목록만) |

"리눅스 시스템 공고"를 고른 기준이 두 가지다.

- **본문 기준 (Amazon, Google)**: 본문에 Linux가 있고 kernel·driver·embedded·firmware·hypervisor 중 하나가 함께 있다.
- **검색 기준 (NVIDIA, Apple, Microsoft)**: 사이트 검색에서 linux로 걸리고, kernel·driver·firmware·embedded·hypervisor 검색 중 하나에도 걸린다. NVIDIA는 driver 검색이 2,000건이나 걸려(자율주행 제품명 DRIVE 때문으로 보인다) 그 단어를 뺐다.

두 기준은 같지 않다. 회사 사이의 수를 한 자리까지 비교하지 말고 크기만 본다.

## 2. 공고를 내는 단위

| 회사 | 제목의 꼴 | 수치 | 팀은 어디서 보이나 |
|---|---|---|---|
| Amazon | "직무, 팀" | 소프트웨어 공고의 93%가 이 꼴. AWS·Annapurna에만 팀 이름 504종 | 제목 |
| Google | "직무, 제품 영역" | 88%가 이 꼴. 쉼표 뒤가 1,766종 | 제목. 다만 "Google Cloud"처럼 넓은 이름도 많다(138건) |
| NVIDIA | "직무 - 분야" | 61%가 구분자를 가짐. 뒤쪽이 1,112종 | 제목 일부, 나머지는 본문 |
| Apple | 직무 이름 | 큰 조직 11개로만 나뉨(Hardware 1,743, Software and Services 1,437, Machine Learning and AI 389) | 본문 |
| Microsoft | 직급 + 직군 | 제목 "Principal Software Engineer" 62건, "Senior Software Engineer" 60건. 직군 126종 | 본문 |

읽는 법:

- **Amazon이 가장 서비스 단위에 가깝다.** 제목만 봐도 어느 서비스의 어느 부분인지 나온다.
- **Microsoft는 제목으로는 팀을 알 수 없다.** 같은 제목의 공고가 수십 건이고, 본문을 열어야 Azure Storage인지 Windows인지 나온다. 검색어로 찾아야 한다.
- **Google은 제품 영역까지는 제목에 나온다.** 익명 후기(S6)에 따르면 합격을 먼저 정하고 팀을 나중에 맞추는 경우가 많다. 공고 하나가 자리 하나와 꼭 대응하지 않는다.
- **Meta**는 직무로 뽑고 팀을 나중에 정한다는 후기가 많지만, 최근에 바뀌었다는 글도 있어 엇갈린다(S6).

## 3. 리눅스 시스템 공고

### 3.1 회사별

| 회사 | 리눅스 시스템 공고 | 엔지니어링 공고 중 비율 | 기준 |
|---|---|---|---|
| NVIDIA | 314 | Engineering 직군 1,570건 중 234건 (15%) | 검색 |
| Amazon | 303 | 기술 직군 4,083건 중 7% | 본문 |
| Apple | 77 | Hardware·Software·ML 조직 3,569건 중 74건 (2%) | 검색 |
| Google | 52 | 제목에 Engineer가 있는 1,073건 중 45건 (4%) | 본문 |
| Microsoft | 28 | 엔지니어·연구 계열 제목 1,021건 중 3% | 검색 |

### 3.2 단어별로 걸리는 공고 수

| 회사 | Linux | kernel | Windows | hypervisor·virtualization |
|---|---|---|---|---|
| Amazon (기술 직군 4,083) | 645 | 131 | 56 | 120 |
| Google (2,749) | 180 | 56 | 15 | 56 |
| NVIDIA (2,670) | 626 | 275 | 100 | hypervisor 31, virtualization 290 |
| Apple (5,255) | 257 | 122 | 47 | hypervisor 17, virtualization 175 |
| Microsoft (2,091) | 103 | 45 | **192** | hypervisor 3, virtualization 29 |

- Microsoft에서 kernel이나 hypervisor에 걸린 45건 중 Linux에도 걸린 것은 9건, Windows에도 걸린 것은 11건이다.
- Microsoft에서 Linux와 Windows에 둘 다 걸린 공고가 70건이다. 리눅스 공고의 3분의 2가 Windows도 언급한다.

### 3.3 근무 국가

| 회사 | 리눅스 시스템 공고의 국가 |
|---|---|
| NVIDIA | 미국 171, 이스라엘 48, 중국 27, 인도 22, 대만 15, 독일 6 |
| Amazon | 미국 238, 이스라엘 18, 독일 16, 인도 14, 아일랜드 8 |
| Apple | 미국 46, 중국 13, 이스라엘 7, 인도 4, 영국 3 |
| Google | 미국이 대부분, 대만 5, 인도 4, 이스라엘 4, 싱가포르 3 |
| Microsoft | Redmond 13, Bengaluru 8, Mountain View 7, Hillsboro 5 |

### 3.4 어떤 팀인가

| 회사 | 리눅스 시스템 공고가 모인 곳 |
|---|---|
| Amazon | EC2 Nitro(약 30), Annapurna Labs(약 20), EC2 Core Compute, Firecracker, Elastic Container Service, Amazon Linux, Bottlerocket. Devices 쪽은 위성 인터넷 단말 |
| NVIDIA | 시스템 소프트웨어(부트·UEFI·BMC 펌웨어, Tegra), 리눅스 커널, 네트워킹(스위치 BSP), DGX Cloud(블록·파일·오브젝트 스토리지), 데이터센터 시스템 |
| Google | Compute Engine(Node, Systems and Virtualization), 커널(Kernel Development, Kernel Security), BMC·플랫폼 소프트웨어, Pixel(스토리지 UFS, 코어 인프라), Distributed Cloud |
| Apple | Core OS, 리눅스 드라이버·커널 개발, 서버 BMC 펌웨어, 사내 플랫폼 운영(SRE) |
| Microsoft | Maia 시스템 인프라, 펌웨어, CoreAI 리눅스 플랫폼, 하드웨어 시스템 |

스토리지 쪽만 보면:

- **NVIDIA**: 제목에 Storage가 들어간 공고가 21건이다. DGX Cloud의 블록·파일·오브젝트 스토리지, AI 스토리지 인프라, HPC 스토리지 설계.
- **Google**: Persistent Disk, Block Storage Control Plane, Google Cloud Storage, Distributed Cloud AI Storage, Pixel Storage UFS.
- **Amazon**: LibNVMe, Nitro SSD, Local Instance Store, EBS ([[amazon-posting-structure]]).

## 4. 한국 근무

| 회사 | 한국 공고 | 리눅스 시스템과 가까운 것 |
|---|---|---|
| Amazon (기술 직군) | 5 | 없음. 고객사 지원 엔지니어 3, 칩 시험 장비 1, 데이터센터 보안 1 |
| Google | 24 | 없음. 영업·고객 엔지니어가 대부분이고 소프트웨어는 Edge TPU용 ML 1건 |
| NVIDIA | 13 | **2건**: Senior System Software Engineer - Automotive, Senior System Software Engineer, Autonomous Vehicles |
| Apple | 22 | 불명 1건(Senior Software Engineer, 내용 미확인). 나머지는 영업·마케팅·운영 |
| Microsoft | 1 | 없음 |

## 5. 리눅스만 하는 사람에게 주는 결론

- **자리 수로는 NVIDIA와 Amazon이다.** 두 회사가 다섯 곳 합계 774건 중 617건(80%)을 차지한다.
- **NVIDIA를 표적에 넣을 만하다.** 리눅스 비중이 가장 높고(엔지니어링 공고의 15%), 스토리지·네트워크·시스템 소프트웨어가 모두 있고, 한국에 시스템 소프트웨어 자리가 있는 유일한 회사다. 다만 한국 자리는 자율주행 쪽이라 스토리지와는 다른 분야다.
- **Google은 수는 적지만 일이 가장 비슷하다.** Compute Engine과 Persistent Disk가 Nitro I/O 스택과 같은 층이다.
- **Microsoft는 맞지 않는다.** 리눅스 시스템 공고가 28건으로 가장 적고, 그중 다수가 Windows도 요구한다.
- **Apple은 리눅스 자리가 주변부다.** 주력은 자체 OS(Darwin)이고, 리눅스는 일부 드라이버 팀과 사내 인프라 운영에 있다.

## 6. 한계

- **Meta는 받지 못했다.** 채용 사이트가 스크립트 요청을 거절하고 데이터가 토큰이 필요한 경로로만 나온다. 접근 제한을 우회하지 않았다.
- 본문 기준과 검색 기준이 섞여 있다(§1). 검색 기준은 각 사이트의 검색 엔진이 어떻게 매칭하는지에 달려 있다.
- NVIDIA, Apple, Microsoft는 본문을 받지 않았다. 공고마다 상세 페이지를 따로 열어야 해서 수천 번의 요청이 필요하다.
- Amazon은 기술 직군만, 나머지는 전체 직군을 받았다. 비율을 볼 때는 §3.1의 분모를 확인한다.
- 본문에 Linux를 쓰지 않는 리눅스 직무(Amazon LibNVMe가 그렇다)는 빠진다.
- 하루의 단면이다. Amazon 기준으로 공고의 68%가 최근 90일 안에 올라온 것이다.
