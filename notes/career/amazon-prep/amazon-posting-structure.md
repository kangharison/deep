# Amazon은 무엇을 기준으로 채용 공고를 내나 — 공고 4,083건 집계

- 작성: 2026-12-17
- 관련: [[README]], [[nitro-io-stack-jd-roadmap]], [[interview-questions]], [[bigtech-jd/amazon]]
- 묻는 것: (1) Amazon은 서비스 기준으로 공고를 내나, (2) 리눅스만 하는 사람에게 맞는 자리는 어디에 얼마나 있나, (3) 비슷한 회사는 어디인가

## 출처

| 번호 | 출처 | 확인 수준 |
|---|---|---|
| S1 | Amazon 채용 사이트의 공개 검색 JSON (`https://www.amazon.jobs/en/search.json`, 직군 3개를 끝까지 페이징) | 2026-12-17에 직접 받아 집계 |
| S2 | `deep/notes/career/bigtech-jd/microsoft.md`, `google.md` (2026-12-13 수집, 시스템 관련 검색어로 걸러 낸 표본) | 로컬 자료 집계 |
| S3 | [Meta — Linux Kernel Software Engineer](https://www.metacareers.com/jobs/2182212878797663/), [Software Engineer (Technical Leadership) - Kernel](https://www.themuse.com/jobs/meta/software-engineer-technical-leadership-kernel) | 검색 요약만 |
| S4 | [Microsoft Learn — Azure Boost overview](https://learn.microsoft.com/en-us/azure/azure-boost/overview) | 검색 요약만 |
| S5 | [ITmedia — Google Titanium 발표 기사](https://www.itmedia.co.jp/news/article/2309/08/1230908096/) | 검색 요약만 |

## 0. 요약

- **공고는 팀 단위로 나온다.** 소프트웨어 개발 공고의 93%가 제목이 "직무, 팀 이름" 꼴이다. 팀 이름은 대부분 서비스나 그 서비스의 한 부분이다.
- 큰 서비스는 여러 팀으로 쪼개져 각자 공고를 낸다. EC2 계열만 팀 이름이 50개이고 공고가 121건이다.
- 리눅스 시스템(커널, 드라이버, 임베디드, 하이퍼바이저) 공고는 기술 직군 4,083건 중 303건(7%)이다. AWS·Annapurna에 153건이 있고, 그중 한국 근무는 없다.
- 사업이 비슷한 회사는 Microsoft(Azure)와 Google(Cloud)이다. 리눅스 기준으로는 Google이 가장 가깝다. Meta는 전부 리눅스지만 VM을 파는 사업이 없다.

## 1. 집계 대상

| 직군 | 공고 수 |
|---|---|
| Software Development | 2,584 |
| Systems, Quality, & Security Engineering | 787 |
| Hardware Development | 712 |
| **합계** | **4,083** |

- Amazon 전체 공고는 직군별 수를 더하면 약 2만 건이다(상위 22개 직군 합 19,501건). 물류·운영·영업 직군이 많아서 기술 직군 3개만 받았다.
- 중복 공고 번호는 없었다.

## 2. 서비스 기준으로 공고를 내나

### 2.1 제목의 구조

| 항목 | 값 |
|---|---|
| 소프트웨어 개발 공고 | 2,584건 |
| 제목이 "직무, 팀 이름" 꼴 | 2,414건 (93%) |
| 팀 이름이 없는 제목 | 170건 (7%). 인턴, 신입 일괄, 일반 "Software Development Engineer" |

### 2.2 사업부별 (소프트웨어 개발)

| 사업부 | 공고 수 |
|---|---|
| AWS | 1,046 |
| Alexa·Amazon Devices (위성 인터넷 Leo 포함) | 394 |
| Annapurna Labs | 159 |
| 자회사 | 111 |
| Amazon Security | 100 |
| 광고 | 94 |
| 그 밖 | 680 |

### 2.3 AWS와 Annapurna의 팀 이름

AWS·Annapurna 소프트웨어 개발 공고 1,205건에 팀 이름이 **504종** 나온다. 많이 나온 것:

| 팀 이름 | 공고 수 | 무엇인가 |
|---|---|---|
| Forward Deployed Engineering | 71 | 고객사에 붙어 일하는 조직 |
| Annapurna Labs | 36 | 칩·카드 조직 |
| EC2 Nitro (이름 변형 포함) | 29 | EC2의 한 부분 |
| Quick | 21 | 제품 |
| DynamoDB | 16 | 서비스 |
| Agentic AI | 16 | 조직 |
| OpenSearch | 14 | 서비스 |
| Neuron | 11 | AI 칩 SDK |
| Firecracker | 9 | 마이크로VM |
| S3, Aurora DSQL, Elastic Container Service, EC2 Core Compute, EC2 Hyperplane | 각 7 | 서비스 또는 그 일부 |

읽는 법:

- 팀 이름은 세 종류다: **서비스 이름**(DynamoDB, S3), **서비스의 한 부분**(EC2 Nitro Networking, Lambda Control Plane), **조직 이름**(Forward Deployed Engineering, Hardware Engineering).
- 같은 제목이 두 번 이상 올라온 것이 867종 중 183종이다. 한 팀이 여러 자리를 따로 올린다.
- 따라서 "회사에 지원"이 아니라 **"팀에 지원"**이다. 면접도 그 팀이 본다. LibNVMe 공고가 닫히면 그 자리가 없어지는 것이고, 옆 팀 공고는 별개다.

### 2.4 EC2 계열은 얼마나 쪼개져 있나

EC2·Nitro·Firecracker가 들어간 팀 이름은 50종, 공고는 121건이다.

| 팀 | 공고 수 |
|---|---|
| AWS EC2 Nitro Team / EC2 Nitro | 26 |
| Firecracker | 9 |
| EC2 Core Compute | 9 |
| EC2 UltraServer (Availability, Delivery) | 11 |
| EC2 Hyperplane | 7 |
| Nitro SSD | 5 |
| EC2 Nitro Networking, EC2 Instance Networking, EC2 VPC | 14 |
| EC2 Nitro Operating System | 2 |

### 2.5 공고는 얼마나 오래 떠 있나

| 항목 | 값 |
|---|---|
| 게시 후 경과일의 중앙값 | 56일 |
| 30일 이내에 올라온 것 | 32% |
| 90일 이내 | 68% |
| 180일 넘게 떠 있는 것 | 10% |

지금 떠 있는 공고의 대부분은 석 달 안에 올라온 것이다. 6개월 뒤에 지원한다면 지금 공고가 아니라 그때 올라와 있는 공고에 지원하게 된다. 팀은 그대로 있고 공고만 바뀐다고 보는 것이 맞다.

## 3. 리눅스만 하는 사람에게 맞는 자리

"리눅스 시스템 공고"를 이렇게 정했다: 본문에 Linux가 있고, kernel·driver·embedded·firmware·hypervisor 중 하나가 함께 있는 것.

| 항목 | 값 |
|---|---|
| 리눅스 시스템 공고 | 303건 (4,083건의 7%) |
| 직군 | 소프트웨어 226, 시스템·품질·보안 47, 하드웨어 30 |
| 사업부 | AWS 115, Devices 112, Annapurna 38, 자회사 20 |
| 국가 | 미국 238, 이스라엘 18, 독일 16, 인도 14, 아일랜드 8 |

소프트웨어 개발 공고 전체에서 단어가 나오는 공고 수: Linux 330건(13%), kernel 116건(4%), Windows 22건(1%).

### 3.1 AWS·Annapurna의 리눅스 시스템 공고 153건이 속한 팀

| 팀 | 공고 수 |
|---|---|
| EC2 Nitro (Nitro Team, Nitro OS, Nitro Networking 등) | 약 30 |
| Annapurna Labs (이름 변형 포함) | 약 20 |
| Firecracker | 7 |
| Elastic Container Service | 7 |
| EC2 Core Compute | 8 |
| AWS Mainstream Compute | 5 |
| Amazon Linux | 4 |
| Bottlerocket (컨테이너용 리눅스 배포판) | 4 |
| Hardware Engineering Services | 6 |

- Devices 쪽 112건은 대부분 위성 인터넷(Amazon Leo)의 단말·비행 소프트웨어다.
- Annapurna 소프트웨어 공고 159건의 근무지: Cupertino 50, Austin 35, Tel Aviv 23, Haifa 18, Seattle 17, Toronto 8.

### 3.2 한국 근무

기술 직군 3개에서 한국 근무는 5건이고, 리눅스 시스템 공고는 없다.

| 공고 | 직군 |
|---|---|
| Forward Deployed Engineer, AWS Forward Deployed Engineering (3건, 신입 1건 포함) | 소프트웨어 |
| Senior Equipment Engineer, Annapurna Labs | 하드웨어 |
| Datacenter Security Specialist | 보안 |

## 4. 비슷한 회사

"비슷하다"를 둘로 나눠야 한다: 사업이 비슷한가, 쓰는 OS가 같은가.

| 회사 | VM을 파는 클라우드 | 호스트 OS·하이퍼바이저 | Nitro에 해당하는 것 | 리눅스만으로 되나 |
|---|---|---|---|---|
| Amazon (AWS) | 있음 | 리눅스, KVM 기반 Nitro Hypervisor | Nitro 카드 | 된다 |
| Google (Cloud) | 있음 | 리눅스, KVM [내 지식] | Titanium | 된다 |
| Microsoft (Azure) | 있음 | Windows 계열, Hyper-V [내 지식] | Azure Boost | 팀에 따라 다르다 |
| Meta | **없음** | 리눅스. 자체 서비스용 | 해당 없음 | 된다. 다만 장치 가상화 일이 없다 |

근거:

- **로컬 표본(S2)의 단어 수.** Google 공고 261건: Linux 75회, KVM 9회, Windows 0회. Microsoft 공고 182건: Linux 52회, Windows 76회, Hyper-V 4회. 두 표본 모두 시스템 관련 검색어로 걸러 낸 것이라 회사 전체 비율은 아니다.
- **Microsoft에도 리눅스 팀은 있다.** 표본에 Azure Linux 팀, Azure Boost 팀 공고가 있다. 다만 호스트 쪽 핵심은 Windows 계열이라, 팀을 골라서 가야 한다.
- **Meta는 커널 팀이 강하다(S3).** 업스트림에 기능을 넣고 자체 데이터센터용 커널을 유지한다. 그러나 VM을 외부에 파는 사업이 없어서 NVMe 장치 에뮬레이션이나 Nitro 카드 같은 층이 없다. 커널 자체(스케줄러, 메모리, 파일시스템, eBPF)를 하려는 사람에게 맞는다.
- 하이퍼바이저 종류(KVM, Hyper-V)는 검색 결과로 확인하지 못했고 내 지식이다.

### 4.1 결론

- **Nitro I/O 스택과 가장 비슷한 일**: Google Cloud(GCE Node, Titanium, Persistent Disk). 리눅스와 KVM이라 지금 공부하는 것이 그대로 쓰인다.
- **Microsoft**: Azure Boost가 같은 층이지만 Windows·Hyper-V 지식이 필요한 팀이 많다. Azure Linux, Boost의 리눅스 쪽 팀만 표적이 된다.
- **Meta**: 리눅스만 하는 사람에게 OS는 맞지만 일의 종류가 다르다. 커널 업스트림 기여 실적이 사실상 필수다.
- 그 밖에 같은 층이 있는 곳: NVIDIA(BlueField DPU, DOCA), Oracle Cloud, 국내 DPU 회사(망고부스트). [[nitro-io-stack-jd-roadmap]] §7 참고.

## 5. 한계

- 집계는 2026-12-17 하루의 단면이다.
- "리눅스 시스템 공고"는 단어 조합으로 골랐다. 본문에 Linux를 쓰지 않은 공고(LibNVMe 두 건이 그렇다)는 빠진다. 실제 수는 303건보다 많다.
- 팀 이름은 제목의 쉼표 뒤를 그대로 썼다. 같은 팀이 여러 표기로 나오므로 팀 수 504종은 실제보다 많다.
- Meta, Microsoft, Google의 전체 공고는 받지 않았다. §4는 걸러 낸 표본과 검색 요약, 내 지식에 기댄다.
