# 한국 NPU/AI 반도체 회사 채용 공고(JD) 전수 추출 — 인덱스

- **확인 날짜**: 2026-12-13 (모든 공고 공통. 이 날짜에 각 회사 공식 채용 페이지에 게시 중이던 공고 전부)
- **총 297개 포지션 / 11개 회사**
- **목적**: NPU 회사들이 요구하는 역량을 내 공부 축(Linux 커널 NVMe/blk-mq, PCIe, SPDK, QEMU NVMe 에뮬레이션·SR-IOV/NSSR 패치, BaM/GPU-NVMe I/O)과 대조해 티스토리 블로그 시리즈와 개발 결과물 방향을 잡기 위한 원자료. 관련: [[tistory-career-roadmap]]
- **원칙**: 각 회사 파일의 JD 본문은 번역·요약 없이 원문 그대로. 회사별로 여러 공고에 글자 그대로 반복되는 섹션(회사 소개·복리후생·전형 절차)만 각 파일 §1에 한 번 수록.
- **추출 방식**: 공식 채용 페이지의 데이터 소스(Greenhouse 공개 API, greetinghr 페이지의 Next.js 데이터, flex 공개 API, 자체 사이트 HTML)를 스크립트로 직접 읽어 변환. 원티드·링크드인은 공식 페이지를 읽지 못한 보스반도체에만 보조로 사용.
- **종합 문서**: 회사별이 아니라 스택 레이어별(서빙 → 컴파일러 → 런타임 → 통신 → 드라이버 → 펌웨어 → HW)로 공통 요구사항과 대비 방법을 묶은 정리는 [[common-stack-requirements]].
- **빅테크 비교**: Amazon·NVIDIA·Google·Microsoft·Apple·OpenAI·SpaceX·xAI의 같은 스택 레이어 JD와 한국 NPU 요구사항 비교는 [[bigtech-jd/README]] (Meta·Tesla는 접근 제한으로 확인 못 함).
- **국내외 세부 레이어 지도**: 국내 NPU와 빅테크 공고를 36개 세부 스택 레이어로 나눠 비교한 정리는 [[stack-layers-kr-vs-bigtech]].

## 1. 대상 회사와 출처

| 회사 | 포함 이유 | 공식 채용 페이지 | 플랫폼 | 공고 수 | 파일 |
|---|---|---|---|---|---|
| 퓨리오사AI | 요청 필수 (데이터센터 NPU) | https://furiosa.ai/careers | Greenhouse | 46 | [[furiosaai]] |
| 리벨리온 | 요청 필수 (사피온 합병, 자회사 스퀴즈비츠 포함) | https://rebellions.career.greetinghr.com | greetinghr | 34 | [[rebellions]] |
| 딥엑스 | 요청 "등" (엣지 NPU) | https://deepx.career.greetinghr.com | greetinghr | 62 | [[deepx]] |
| 모빌린트 | 요청 "등" (엣지 NPU) | https://mobilinthire.career.greetinghr.com/ko/recruit | greetinghr | 22 | [[mobilint]] |
| 하이퍼엑셀 | 요청 "등" (LLM 추론 LPU) | https://hyperaccel.career.greetinghr.com | greetinghr | 20 | [[hyperaccel]] |
| 망고부스트 | 요청 "등" (DPU/AI 인프라) | https://mangoboost.career.greetinghr.com/en/careers | greetinghr | 25 | [[mangoboost]] |
| 파네시아 | 요청 "등" (CXL/PCIe 패브릭) | https://www.panmnesia.com/careers_kr/apply/ | 자체 사이트(Next.js, Cloudflare Pages) | 14 | [[panmnesia]] |
| 엑시나 | 추가 — CXL 컴퓨테이셔널 메모리 (PCIe/CXL/NVMe FW 수요) | https://xcena.career.greetinghr.com | greetinghr | 34 | [[xcena]] |
| 디노티시아 | 추가 — 벡터 검색 반도체 VDPU (PCIe 호스트 IF·SR-IOV) | https://dno.career.greetinghr.com/ko/home | greetinghr | 29 | [[dnotitia]] |
| 오픈엣지테크놀로지 | 추가 — NPU·메모리 컨트롤러·NoC IP | https://openedges.careers.team/job-descriptions | flex 채용 사이트 | 9 | [[openedges]] |
| 보스반도체 | 추가 — 차량용 AI 가속기 SoC | https://www.bos-semi.com/careers-southkorea | 공식: Wix 사이트 임베드 위젯 / 보조: 원티드 | 2 | [[bos-semiconductors]] |

## 2. 확인 못 함 / 제약 사항 (숨기지 않고 기록)

| 대상 | 상태 | 내용 |
|---|---|---|
| 보스반도체 공식 채용 페이지 | **확인 못 함** | `bos-semi.com/careers-southkorea`의 공고 위젯이 curl과 실제 Chrome 렌더링 모두에서 "Loading may take some time" 상태로 비어 있음(2026-12-13). 보조 출처 원티드(company 34083)의 active 공고 2건만 수록 → 실제 공고는 더 많을 수 있음. 베트남(`careers-vietnam`, jobday.vn) 공고는 범위 외로 보지 않음. |
| 파네시아 공식 도메인 | 우회 확인 | `www.panmnesia.com`은 스크립트 요청에 403. 같은 사이트의 Cloudflare Pages 배포본(`panmnesia-com.pages.dev`)에서 국문 상세 14건을 읽음. 공식 도메인 경로와 미러 URL을 둘 다 기록. 파네시아 공고는 게시일·마감일이 없는 상시 채용 형식. |
| 사피온(SAPEON) | 해당 없음 | 리벨리온과 합병되어 별도 채용 페이지 없음(`sapeon.career.greetinghr.com` 404). 리벨리온 공고로 포함. |
| 원티드·링크드인 교차 확인 | 하지 않음 | 공식 페이지를 읽은 10개사는 공식 출처만 사용. 원티드 등에만 올라온 공고가 있을 가능성은 남음. |
| 추가 후보 회사 | 범위 밖으로 둠(확인 안 함) | 세미파이브(SEMIFIVE, 디자인 서비스), 슈퍼게이트, 뉴블라, 에임퓨처(AiM Future, NPU IP), 노타(Nota AI, SW), 삼성전자·SK하이닉스·LG(대기업 사내 NPU 조직)는 이번 정리에 넣지 않았다. greetinghr 추정 주소 probe로 세미파이브·슈퍼게이트는 404만 확인. |
| 경력 요건 표기 | 주의 | greetinghr 회사는 포지션 설정값(예: "경력 3~년")과 본문 문장을 함께 적었다. 두 값이 다를 수 있다(예: 설정 2~20년, 본문 3+ years). Furiosa·OpenEdges·Panmnesia는 구조화 필드가 없어 본문 문장만 인용했고, 본문에 연차가 없으면 "명시 없음"으로 둠. |
| 분야 분류 | 주의 | 제목 기반 규칙 + 수작업 보정. 한 공고가 여러 분야에 걸치면 대표 1개만 표기. |

## 3. 분야별 분류

### 3.1 회사 × 분야 집계

| 분야 | 퓨리오사AI | 리벨리온 | 딥엑스 | 모빌린트 | 하이퍼엑셀 | 망고부스트 | 파네시아 | 엑시나 | 디노티시아 | 오픈엣지테크놀로지 | 보스반도체 | 합계 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 커널·디바이스 드라이버/BSP | 1 | 2 | 2 | · | 1 | 1 | · | · | · | · | · | **7** |
| 펌웨어 | 2 | 2 | 1 | · | 1 | · | · | 3 | 1 | · | · | **10** |
| 시스템SW·플랫폼SW | 1 | 3 | 5 | 2 | 1 | 1 | 2 | 4 | · | · | · | **19** |
| 런타임·SDK·라이브러리·커널프로그래밍 | 2 | 3 | 1 | 2 | 3 | 1 | · | 3 | 2 | 1 | · | **18** |
| 컴파일러 | 3 | 1 | 1 | 1 | 1 | · | · | 1 | · | · | · | **8** |
| 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 4 | 2 | · | · | · | 2 | · | · | · | · | · | **8** |
| 인프라·서빙·DevOps·보안 | 3 | 2 | 3 | 1 | 1 | 3 | · | 2 | 3 | · | 1 | **19** |
| AI/ML·알고리즘 | 4 | · | 6 | 2 | · | 1 | · | · | 1 | · | · | **14** |
| 아키텍처(SoC/NPU/시스템) | 3 | 3 | 1 | 2 | · | · | · | 1 | 3 | · | · | **13** |
| HW 설계(RTL/IP/PD/아날로그) | · | 7 | 13 | · | 2 | 2 | 3 | 5 | 1 | 7 | 1 | **41** |
| HW 검증·실리콘 밸리데이션 | 5 | 4 | 2 | · | 2 | 1 | 1 | 2 | 1 | 1 | · | **19** |
| HW 시스템·보드·SI/PI·랙 | 4 | · | 2 | 1 | 1 | · | 2 | 1 | 1 | · | · | **12** |
| QA·테스트·품질 | 5 | · | 3 | 2 | · | · | · | 2 | 1 | · | · | **13** |
| FAE·솔루션·애플리케이션 | 3 | · | 6 | 2 | 1 | 2 | 2 | 3 | 2 | · | · | **21** |
| 비즈니스·경영지원·PM | 6 | 1 | 16 | 7 | 4 | 7 | 4 | 7 | 11 | · | · | **63** |
| 인재풀/상시 | · | 4 | · | · | 2 | 4 | · | · | 2 | · | · | **12** |
| **합계** | 46 | 34 | 62 | 22 | 20 | 25 | 14 | 34 | 29 | 9 | 2 | **297** |

### 3.2 분야별 포지션 목록

#### 커널·디바이스 드라이버/BSP (7)

- 퓨리오사AI — [Systems Software Engineer, PCIe Device Driver](https://furiosa.ai/careers?gh_jid=4005793201) · 명시 없음 **[S]**
- 리벨리온 — [Linux Device Driver Engineer](https://rebellions.career.greetinghr.com/ko/o/225672) · Minimum of 5 years of experience **[S]**
- 리벨리온 — [NPU Kernel Driver Engineer](https://rebellions.career.greetinghr.com/ko/o/209806) · Minimum of 5 years of experience **[S]**
- 딥엑스 — [[SW] PCIe Engineer](https://deepx.career.greetinghr.com/ko/o/148501) · 경력 2~20년 (3+ years of professional experience) **[S]**
- 딥엑스 — [[SW] Linux BSP Engineer](https://deepx.career.greetinghr.com/ko/o/146732) · 경력 5~25년 (5~20+ years of relevant experience) **[S]**
- 하이퍼엑셀 — [Device Driver Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/216666) · 경력무관 (3년 이상) **[S]**
- 망고부스트 — [Platform Device Driver Engineer](https://mangoboost.career.greetinghr.com/ko/o/240265) · 3+ years of system software development experience **[S]**

#### 펌웨어 (10)

- 퓨리오사AI — [Firmware Engineer - BIST FW Development](https://furiosa.ai/careers?gh_jid=4008610201) · 10년 이상 **[S]**
- 퓨리오사AI — [Systems Software Engineer, SoC Firmware](https://furiosa.ai/careers?gh_jid=4005795201) · 명시 없음 **[A]**
- 리벨리온 — [NPU Firmware Engineer (Command Processor)](https://rebellions.career.greetinghr.com/ko/o/232563) · 10년 이상 **[A]**
- 리벨리온 — [System Firmware Part Lead - NPU](https://rebellions.career.greetinghr.com/ko/o/246065) · 10년 이상 **[A]**
- 딥엑스 — [[SW] Firmware Engineer](https://deepx.career.greetinghr.com/ko/o/149064) · 경력 3~년 (3 years of experience) **[A]**
- 하이퍼엑셀 — [SoC Firmware Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/229084) · 경력무관 **[A]**
- 엑시나 — [[SW] Firmware Engineer – InfiniteMemory(CXL+SSD)](https://xcena.career.greetinghr.com/ko/o/224152) · 경력 3~년 (3년 이상) **[A]**
- 엑시나 — [[SW] PCIe/CXL Firmware 개발](https://xcena.career.greetinghr.com/ko/o/110623) · 경력 3~년 (5년 이상) **[S]**
- 엑시나 — [[SW] System Firmware Engineer](https://xcena.career.greetinghr.com/ko/o/110624) · 경력 3~년 **[A]**
- 디노티시아 — [[SoC] SoC Firmware Engineer](https://dno.career.greetinghr.com/ko/o/214982) · 10년 이상 **[A]**

#### 시스템SW·플랫폼SW (19)

- 퓨리오사AI — [Systems Software Engineer, NPU Management Interface](https://furiosa.ai/careers?gh_jid=4005792201) · 명시 없음 **[A]**
- 리벨리온 — [System Software Architect](https://rebellions.career.greetinghr.com/ko/o/187240) · 15 years of related experience **[S]**
- 리벨리온 — [System Software Engineer - Scalable Solution](https://rebellions.career.greetinghr.com/ko/o/212348) · Minimum of 5 years of professional experience **[A]**
- 리벨리온 — [System Software Engineer - Server Solution Tools](https://rebellions.career.greetinghr.com/ko/o/161139) · 2~6년 **[A]**
- 딥엑스 — [[HW/SW] SoC Platform SW Engineer](https://deepx.career.greetinghr.com/ko/o/208841) · 경력 3~30년 (3 years of experience) **[A]**
- 딥엑스 — [[SW] Entry-level Engineering (Bachelor’s/Master’s/PhD/전문연구요원)](https://deepx.career.greetinghr.com/ko/o/208096) · 경력무관 (3 years of experience)
- 딥엑스 — [[SW] Android Framework Development Engineer](https://deepx.career.greetinghr.com/ko/o/201433) · 경력 3~년 (3 years of experience)
- 딥엑스 — [[SW] Linux ISP Engineer](https://deepx.career.greetinghr.com/ko/o/146733) · 경력 2~20년 (2+ years of relevant experience)
- 딥엑스 — [[SW] System SW Engineer](https://deepx.career.greetinghr.com/ko/o/114813) · 경력 3~년 (3 years of experience) **[A]**
- 하이퍼엑셀 — [System Software Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/210116) · 경력무관 **[A]**
- 모빌린트 — [Android System Engineer](https://mobilinthire.career.greetinghr.com/ko/o/212524) · 경력 5~년 (5년 이상) **[B]**
- 모빌린트 — [ARM Architecture Engineer](https://mobilinthire.career.greetinghr.com/ko/o/171119) · 경력 5~년 (5년 이상) **[A]**
- 망고부스트 — [Full-Stack & Platform SW Engineer](https://mangoboost.career.greetinghr.com/ko/o/241174) · 명시 없음
- 엑시나 — [[SW] CXL 보안 솔루션 엔지니어 (CXL Security Solution Engineer)](https://xcena.career.greetinghr.com/ko/o/147043) · 경력 5~년 (5년 이상)
- 엑시나 — [[SW] System Software Engineer, Device Runtime & SDK](https://xcena.career.greetinghr.com/ko/o/110622) · 경력 3~년 **[S]**
- 엑시나 — [[SW] 시스템 소프트웨어 엔지니어 – 성능 분석 및 개발자 도구 (System Software Engineer, Performance & Developer Tools)](https://xcena.career.greetinghr.com/ko/o/224149) · 경력무관
- 엑시나 — [[학/석사] SW 개발 신입 채용](https://xcena.career.greetinghr.com/ko/o/111727) · NEW_COMER
- 파네시아 — [System Software Engineer](https://www.panmnesia.com/careers_kr/apply/system-software-engineer-exp/) · 경력 (3년 이상) **[S]**
- 파네시아 — [시스템 소프트웨어 엔지니어](https://www.panmnesia.com/careers_kr/apply/system-software-engineer-new/) · 신입 **[S]**

#### 런타임·SDK·라이브러리·커널프로그래밍 (18)

- 퓨리오사AI — [Software Engineer, Kernel Programming](https://furiosa.ai/careers?gh_jid=4005375201) · 명시 없음
- 퓨리오사AI — [Software Engineer, Kernel Programming Model](https://furiosa.ai/careers?gh_jid=4005790201) · 명시 없음
- 리벨리온 — [NPU Software Engineer - Kernel](https://rebellions.career.greetinghr.com/ko/o/101166) · 명시 없음
- 리벨리온 — [NPU Software Engineer - Runtime](https://rebellions.career.greetinghr.com/ko/o/105478) · Over 5 years of experience
- 리벨리온 — [NPU Software Engineer - SDK](https://rebellions.career.greetinghr.com/ko/o/72876) · 5+ years of relevant industry experience
- 딥엑스 — [[SW] NPU Runtime SW Engineer](https://deepx.career.greetinghr.com/ko/o/114815) · 경력 3~년 (3 years of experience)
- 하이퍼엑셀 — [Runtime Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/210112) · 경력무관 **[B]**
- 하이퍼엑셀 — [Simulator Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/226842) · 경력무관
- 하이퍼엑셀 — [Sr. Compute Library Engineer(경력)](https://hyperaccel.career.greetinghr.com/ko/o/243536) · 경력 8~년 (8년 이상)
- 모빌린트 — [Developer Experience Engineer (Senior)](https://mobilinthire.career.greetinghr.com/ko/o/246014) · 경력 5~년 (5년 이상)
- 모빌린트 — [Software Engineer (NPU SDK)](https://mobilinthire.career.greetinghr.com/ko/o/67144) · 경력 3~년 (3년 이상)
- 망고부스트 — [Design Automation SW Engineer](https://mangoboost.career.greetinghr.com/ko/o/241158) · 명시 없음
- 엑시나 — [[SW] KV 캐시 인프라 소프트웨어 엔지니어 (Software Engineer, KV Cache Infrastructure)](https://xcena.career.greetinghr.com/ko/o/224146) · 경력무관
- 엑시나 — [[SW] Software Engineer, Vector Search](https://xcena.career.greetinghr.com/ko/o/167324) · 경력 3~년 (3년 이상)
- 엑시나 — [[SW] 데이터 분석 엔진 소프트웨어 엔지니어 (Software Engineer, Data Analytics Engine)](https://xcena.career.greetinghr.com/ko/o/110619) · 경력 3~년 (2년 이상)
- 디노티시아 — [[SW] SDK Engineer](https://dno.career.greetinghr.com/ko/o/234925) · 명시 없음 **[B]**
- 디노티시아 — [[SW] Vector Library Engineer](https://dno.career.greetinghr.com/ko/o/199727) · 명시 없음
- 오픈엣지테크놀로지 — [[Network-on-Chip] Software Engineer](https://openedges.careers.team/job-descriptions/MV0amvw0ZB) · 2년 이상

#### 컴파일러 (8)

- 퓨리오사AI — [Software Engineer, Compiler (AX Engineer)](https://furiosa.ai/careers?gh_jid=4005376201) · 3+ years of software engineering experience
- 퓨리오사AI — [Software Engineer, Compiler (Front-end)](https://furiosa.ai/careers?gh_jid=4005784201) · 명시 없음
- 퓨리오사AI — [Software Engineer, Compiler (Middle-end)](https://furiosa.ai/careers?gh_jid=4005530201) · 명시 없음
- 리벨리온 — [NPU Software Engineer - Compiler](https://rebellions.career.greetinghr.com/ko/o/72835) · 명시 없음
- 딥엑스 — [[SW] NPU (DL) Compiler](https://deepx.career.greetinghr.com/ko/o/114809) · 경력 3~년 (3 years of experience)
- 하이퍼엑셀 — [Compiler Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/217305) · 경력무관
- 모빌린트 — [NPU Compiler Engineer](https://mobilinthire.career.greetinghr.com/ko/o/67145) · 경력무관 (2년 이상)
- 엑시나 — [[SW] 컴파일러 엔지니어 (Compiler Engineer)](https://xcena.career.greetinghr.com/ko/o/235024) · 경력 3~년 (3년 이상)

#### 인터커넥트·네트워크(RDMA/CCL/Ethernet) (8)

- 퓨리오사AI — [Rack Interconnect Engineer](https://furiosa.ai/careers?gh_jid=4008775201) · 명시 없음
- 퓨리오사AI — [Rack Interconnect Engineer (Taiwan)](https://furiosa.ai/careers?gh_jid=4010104201) · 명시 없음
- 퓨리오사AI — [Scale-Up Ethernet Engineer](https://furiosa.ai/careers?gh_jid=4009630201) · 명시 없음
- 퓨리오사AI — [Scale-Up Ethernet Engineer (Network System Validation)](https://furiosa.ai/careers?gh_jid=4008681201) · 명시 없음
- 리벨리온 — [Collective Communication Library Engineer (Software)](https://rebellions.career.greetinghr.com/ko/o/197300) · Minimum of 5 years of professional experience **[B]**
- 리벨리온 — [Connectivity Part Lead - NPU / CCL, RDMA & PCIe](https://rebellions.career.greetinghr.com/ko/o/246817) · 10년 이상 **[S]**
- 망고부스트 — [Software Engineer - RDMA and AI Networking](https://mangoboost.career.greetinghr.com/ko/o/224454) · 3+ years of industry experience **[S]**
- 망고부스트 — [Software Engineer-AI Network OS(SONiC)](https://mangoboost.career.greetinghr.com/ko/o/224432) · 명시 없음

#### 인프라·서빙·DevOps·보안 (19)

- 퓨리오사AI — [Production Engineer, LLM Serving](https://furiosa.ai/careers?gh_jid=4006969201) · 3+ years
- 퓨리오사AI — [Software Engineer, Build Systems & Release Infrastructure](https://furiosa.ai/careers?gh_jid=4006986201) · 3+ years
- 퓨리오사AI — [Software Engineer, Site Reliability Engineer](https://furiosa.ai/careers?gh_jid=4005786201) · 명시 없음
- 리벨리온 — [LLM Serving Ecosystem Engineer (NPU Software Stack)](https://rebellions.career.greetinghr.com/ko/o/242375) · 명시 없음
- 리벨리온 — [Security Platform Engineer (보안 플랫폼 개발)](https://rebellions.career.greetinghr.com/ko/o/243405) · 명시 없음
- 딥엑스 — [[Management] Information Security & Digital Foresics (정보보안 및 디지털 포렌식(조사) 담당)](https://deepx.career.greetinghr.com/ko/o/215567) · 경력 1~년 (3 years of experience)
- 딥엑스 — [[Management] IT Administrator](https://deepx.career.greetinghr.com/ko/o/215469) · 경력 5~년 (3 years of experience)
- 딥엑스 — [[SW] DevOps Engineer](https://deepx.career.greetinghr.com/ko/o/114808) · 경력 3~20년 (3 years of experience)
- 하이퍼엑셀 — [LLMOps Engineer](https://hyperaccel.career.greetinghr.com/ko/o/246128) · 경력 6~12년 (6년 이상)
- 모빌린트 — [Product Cybersecurity Manager](https://mobilinthire.career.greetinghr.com/ko/o/246341) · 경력 3~년 (3년 이상)
- 망고부스트 — [Cloud Platform Software Engineer(AI Infrastructure)](https://mangoboost.career.greetinghr.com/ko/o/225085) · 명시 없음 **[B]**
- 망고부스트 — [Full-stack Engineer (Growth)](https://mangoboost.career.greetinghr.com/ko/o/247322) · 3+ years of software development experience
- 망고부스트 — [Infrastructure Engineer(Data Center Operations)](https://mangoboost.career.greetinghr.com/ko/o/236376) · 3+ years of experience
- 엑시나 — [[IT] IT 운영 및 정보보안 담당자](https://xcena.career.greetinghr.com/ko/o/245212) · 경력 5~년 (5년 이상)
- 엑시나 — [[SW] 테스트 자동화 및 CI/CD 엔지니어](https://xcena.career.greetinghr.com/ko/o/147042) · 경력 3~년
- 디노티시아 — [Information Security Manager (정보보안 매니저)](https://dno.career.greetinghr.com/ko/o/246466) · 5년 이상
- 디노티시아 — [Infra & AI Platform Engineer](https://dno.career.greetinghr.com/ko/o/242924) · 2년 이상
- 디노티시아 — [Penetration Test Engineer (모의해킹 엔지니어)](https://dno.career.greetinghr.com/ko/o/246467) · 5년 이상
- 보스반도체 — [정보보호 엔지니어](https://www.wanted.co.kr/wd/400555) · 경력 5~11년 (원티드 표기) (5년 이상)

#### AI/ML·알고리즘 (14)

- 퓨리오사AI — [Algorithm - AI Research Engineer](https://furiosa.ai/careers?gh_jid=4005770201) · 2년 이상
- 퓨리오사AI — [Algorithm - AI Research Engineer Intern](https://furiosa.ai/careers?gh_jid=4005768201) · 인턴
- 퓨리오사AI — [Software Engineer, Agent System Developer](https://furiosa.ai/careers?gh_jid=4005370201) · 명시 없음
- 퓨리오사AI — [Software Engineer, Machine Learning Engineer (Agentic AI)](https://furiosa.ai/careers?gh_jid=4005371201) · 명시 없음
- 딥엑스 — [[SW] AI Agent Intergration](https://deepx.career.greetinghr.com/ko/o/166870) · 경력 5~년 (3 years of experience)
- 딥엑스 — [[SW_Entry-Level] Application Technology Development](https://deepx.career.greetinghr.com/ko/o/144276) · 경력무관 (3 years of experience)
- 딥엑스 — [[SW] Application Technology Development](https://deepx.career.greetinghr.com/ko/o/144275) · 경력 3~년 (at least 3 years of relevant experience)
- 딥엑스 — [[SW_Entry-Level] DNN Model Optimization Engineer](https://deepx.career.greetinghr.com/ko/o/122790) · 경력무관 (3 years of experience)
- 딥엑스 — [[SW] Generative AI Engineer](https://deepx.career.greetinghr.com/ko/o/114811) · 경력무관 (3 years of experience)
- 딥엑스 — [[SW] DNN Model Optimization Engineer](https://deepx.career.greetinghr.com/ko/o/114810) · 경력무관 (3 years of experience)
- 모빌린트 — [Applied AI Engineer (Senior)](https://mobilinthire.career.greetinghr.com/ko/o/246066) · 경력 5~년 (5년 이상)
- 모빌린트 — [Deep Learning Research Engineer](https://mobilinthire.career.greetinghr.com/ko/o/69889) · 경력 5~년
- 망고부스트 — [AI Software Engineer](https://mangoboost.career.greetinghr.com/ko/o/199904) · 5+ years of industry experience
- 디노티시아 — [[AI] LLM Engineer](https://dno.career.greetinghr.com/ko/o/245973) · 명시 없음

#### 아키텍처(SoC/NPU/시스템) (13)

- 퓨리오사AI — [Hardware - AI Chip Architect](https://furiosa.ai/careers?gh_jid=4005771201) · 2+ years of industry experience
- 퓨리오사AI — [Rack System Architect](https://furiosa.ai/careers?gh_jid=4008710201) · 명시 없음
- 퓨리오사AI — [Rack System Architect (Taiwan)](https://furiosa.ai/careers?gh_jid=4010102201) · 명시 없음
- 리벨리온 — [PCIe/CXL Subsystem Architect](https://rebellions.career.greetinghr.com/ko/o/245714) · 5+ years of experience **[A]**
- 리벨리온 — [SoC Architect for Scale-Up and Scale-Out](https://rebellions.career.greetinghr.com/ko/o/200337) · 5+ years of experience
- 리벨리온 — [SoC Power Architecture Engineer](https://rebellions.career.greetinghr.com/ko/o/200338) · 5+ years of experience
- 딥엑스 — [[HW] NPU Architect](https://deepx.career.greetinghr.com/ko/o/114807) · 경력 3~30년 (Over 10 years of experience)
- 모빌린트 — [NPU Core Architect](https://mobilinthire.career.greetinghr.com/ko/o/212526) · 경력 3~년 (3년 이상)
- 모빌린트 — [AI SoC Product Architect / Product Planning](https://mobilinthire.career.greetinghr.com/ko/o/238840) · 경력무관
- 엑시나 — [[SW] HW SW Co-design Architect](https://xcena.career.greetinghr.com/ko/o/240539) · 경력 7~년
- 디노티시아 — [[Architecture] SoC Architect](https://dno.career.greetinghr.com/ko/o/206229) · 2년 이상
- 디노티시아 — [[Architecture] System Architect (Host Interface)](https://dno.career.greetinghr.com/ko/o/245952) · 5년 이상 **[S]**
- 디노티시아 — [[Architecture] System Architect (Software)](https://dno.career.greetinghr.com/ko/o/242565) · 10년 이상 **[A]**

#### HW 설계(RTL/IP/PD/아날로그) (41)

- 리벨리온 — [D2D/UCIe Solution Engineer](https://rebellions.career.greetinghr.com/ko/o/216550) · 2+ years
- 리벨리온 — [IP Design Engineer](https://rebellions.career.greetinghr.com/ko/o/200336) · 3+ years of experience
- 리벨리온 — [Physical Design Engineer - Backend](https://rebellions.career.greetinghr.com/ko/o/200333) · 명시 없음
- 리벨리온 — [Physical Design Engineer - Frontend](https://rebellions.career.greetinghr.com/ko/o/200331) · 명시 없음
- 리벨리온 — [RTL Engineer](https://rebellions.career.greetinghr.com/ko/o/229975) · 6+ years of combined experience
- 리벨리온 — [SoC/Subsystem Design Engineer](https://rebellions.career.greetinghr.com/ko/o/200334) · 10+ years of experience
- 리벨리온 — [SoC/Top Design Engineer](https://rebellions.career.greetinghr.com/ko/o/200328) · 5+ years of experience
- 딥엑스 — [[HW] NoC (Network-on-Chip) Design Engineer](https://deepx.career.greetinghr.com/ko/o/209721) · 경력 3~30년 (3 years of experience)
- 딥엑스 — [[HW] GPU Subsystem Engineer](https://deepx.career.greetinghr.com/ko/o/209323) · 경력 3~30년 (5+ years of experience)
- 딥엑스 — [[HW] CPU Subsystem Engineer](https://deepx.career.greetinghr.com/ko/o/209320) · 경력 5~30년 (5+ years of experience)
- 딥엑스 — [[HW] SoC Design (Video Codec & Display Subsystem)](https://deepx.career.greetinghr.com/ko/o/208838) · 경력 3~30년 (3 years of experience)
- 딥엑스 — [[HW] SoC Design (MIPI, ISP & DSC Subsystem)](https://deepx.career.greetinghr.com/ko/o/208799) · 경력 3~30년 (3 years of experience)
- 딥엑스 — [[HW] Entry-level Engineering (Bachelor’s/Master’s/PhD/전문연구요원)](https://deepx.career.greetinghr.com/ko/o/208052) · 경력무관 (3 years of experience)
- 딥엑스 — [[HW] PHY Engineer](https://deepx.career.greetinghr.com/ko/o/207682) · 경력 3~30년 (5+ years of relevant experience)
- 딥엑스 — [[HW] PCIE Link (Controller) Design Engineer](https://deepx.career.greetinghr.com/ko/o/184881) · 경력 3~30년 (3 years of experience)
- 딥엑스 — [[HW] DDR Memory Subsystem SoC Engineer](https://deepx.career.greetinghr.com/ko/o/174453) · 경력 3~30년 (3 years of experience)
- 딥엑스 — [[HW] SoC Physical Design Engineer](https://deepx.career.greetinghr.com/ko/o/172332) · 경력 3~30년 (10+ years of experience)
- 딥엑스 — [[HW] RTL Design Engineer (HW IP)](https://deepx.career.greetinghr.com/ko/o/114806) · 경력 3~30년 (3 years of experience)
- 딥엑스 — [[HW] FPGA Platform Engineer](https://deepx.career.greetinghr.com/ko/o/114805) · 경력 3~30년 (3 years of experience)
- 딥엑스 — [[HW] SoC ASIC Design Engineer](https://deepx.career.greetinghr.com/ko/o/114803) · 경력 3~30년 (3 years of experience)
- 하이퍼엑셀 — [SoC Engineer(경력)](https://hyperaccel.career.greetinghr.com/ko/o/191511) · 경력 5~년 (5년 이상)
- 하이퍼엑셀 — [Sr. High-Speed Interface SoC Engineer(경력)](https://hyperaccel.career.greetinghr.com/ko/o/228654) · 경력 5~년 (5년 이상)
- 망고부스트 — [FPGA Platform Development Engineer](https://mangoboost.career.greetinghr.com/ko/o/233151) · 5+ years of hands-on experience
- 망고부스트 — [IP Design Engineer](https://mangoboost.career.greetinghr.com/ko/o/110785) · 3 years of industry experience
- 엑시나 — [[학/석사] SoC 개발 신입 채용](https://xcena.career.greetinghr.com/ko/o/111728) · NEW_COMER
- 엑시나 — [SoC ASIC Design Engineer](https://xcena.career.greetinghr.com/ko/o/110620) · 경력 3~년 (5년 이상)
- 엑시나 — [SoC FPGA Design Engineer](https://xcena.career.greetinghr.com/ko/o/110618) · 경력 3~년 (3년 이상)
- 엑시나 — [SoC 고속 인터페이스 설계 엔지니어 (SoC High Speed I/O Design Engineer)](https://xcena.career.greetinghr.com/ko/o/110621) · 경력 3~년 (5년 이상)
- 엑시나 — [SoC 설계 엔지니어 (SoC Design Engineer)](https://xcena.career.greetinghr.com/ko/o/110617) · 경력 3~년 (3년 이상)
- 디노티시아 — [[SoC] SoC / RTL Design Engineer](https://dno.career.greetinghr.com/ko/o/196734) · 5년 이상
- 오픈엣지테크놀로지 — [[DRAM PHY] Physical Design Engineer](https://openedges.careers.team/job-descriptions/eB8qm418Kp) · 5년 이상
- 오픈엣지테크놀로지 — [[DRAM PHY] Physical Implementation Engineer](https://openedges.careers.team/job-descriptions/xBEYMgaEgl) · 5년 이상
- 오픈엣지테크놀로지 — [[DRAM PHY] Senior Digital Engineer](https://openedges.careers.team/job-descriptions/bqzoojeza4) · 8년 이상
- 오픈엣지테크놀로지 — [[DRAM PHY] Junior Digital Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/pVEkqB60MB) · 명시 없음
- 오픈엣지테크놀로지 — [[DRAM PHY] Senior Analog Engineer](https://openedges.careers.team/job-descriptions/V3z2dKd8MZ) · 8년 이상
- 오픈엣지테크놀로지 — [[DRAM PHY] Junior Analog Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/5M0ng1Rz6G) · 2년 이상
- 오픈엣지테크놀로지 — [[Memory Controller] RTL Design Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/MV0ampl0ZB) · 2년 이상
- 파네시아 — [Analog Design Engineer](https://www.panmnesia.com/careers_kr/apply/analog-design-engineer-exp/) · 경력 (3년 이상)
- 파네시아 — [Digital Design Engineer](https://www.panmnesia.com/careers_kr/apply/digital-design-engineer-exp/) · 경력 (3년 이상)
- 파네시아 — [Physical Design Engineer](https://www.panmnesia.com/careers_kr/apply/physical-design-engineer-exp/) · 경력 (3년 이상)
- 보스반도체 — [SOC RTL Design Engineer](https://www.wanted.co.kr/wd/400878) · 경력 2~10년 (원티드 표기) (2년 이상)

#### HW 검증·실리콘 밸리데이션 (19)

- 퓨리오사AI — [Hardware - Design Verification Engineer](https://furiosa.ai/careers?gh_jid=4005782201) · 3+ years experience
- 퓨리오사AI — [Hardware - Senior Design Verification Engineer](https://furiosa.ai/careers?gh_jid=4005781201) · 5+ years of experience
- 퓨리오사AI — [Hardware - Silicon Validation Engineer (NPU SoC)](https://furiosa.ai/careers?gh_jid=4005772201) · 명시 없음 **[B]**
- 퓨리오사AI — [Hardware - Silicon Validation Team Lead (NPU SoC)](https://furiosa.ai/careers?gh_jid=4005773201) · 명시 없음
- 퓨리오사AI — [Productization & Validation Engineer (양산실장평가, 경력)](https://furiosa.ai/careers?gh_jid=4005776201) · 명시 없음
- 리벨리온 — [Design Validation Engineer](https://rebellions.career.greetinghr.com/ko/o/200327) · 15년 이상
- 리벨리온 — [IP Design Verification Engineer](https://rebellions.career.greetinghr.com/ko/o/200326) · 4년 이상
- 리벨리온 — [Physical Implementation Engineer - DFT](https://rebellions.career.greetinghr.com/ko/o/200332) · 명시 없음
- 리벨리온 — [SoC Design Verification Engineer](https://rebellions.career.greetinghr.com/ko/o/200325) · 7년 이상
- 딥엑스 — [[HW] SoC Bus Verification Engineer](https://deepx.career.greetinghr.com/ko/o/215736) · 경력 3~20년 (3 years of experience)
- 딥엑스 — [[HW] Design Verification Engineer](https://deepx.career.greetinghr.com/ko/o/153990) · 경력 5~30년 (5 years of experience)
- 하이퍼엑셀 — [Jr. SoC Verification(경력)](https://hyperaccel.career.greetinghr.com/ko/o/227668) · 경력 4~년 (4년 이상)
- 하이퍼엑셀 — [Sr. SoC Verification(경력)](https://hyperaccel.career.greetinghr.com/ko/o/196727) · 경력 10~년 (10년 이상)
- 망고부스트 — [Design Verification Engineer](https://mangoboost.career.greetinghr.com/ko/o/110786) · 2+ year industry experience **[B]**
- 엑시나 — [[SoC] 디자인 검증 엔지니어 (SoC Design Verification Engineer)](https://xcena.career.greetinghr.com/ko/o/110601) · 경력 3~년 (3년 이상)
- 엑시나 — [SoC 실리콘 검증 엔지니어 (SoC Silicon Validation Engineer)](https://xcena.career.greetinghr.com/ko/o/205740) · 경력 1~년 (3년 이상)
- 디노티시아 — [[SoC] Design Verification Engineer](https://dno.career.greetinghr.com/ko/o/196737) · 3년 이상
- 오픈엣지테크놀로지 — [[DRAM PHY] Senior Post-Silicon Validation Engineer](https://openedges.careers.team/job-descriptions/4bEmpNRzDM) · 6년 이상
- 파네시아 — [Verification Engineer](https://www.panmnesia.com/careers_kr/apply/verification-engineer-exp/) · 경력 (3년 이상)

#### HW 시스템·보드·SI/PI·랙 (12)

- 퓨리오사AI — [Hardware - Senior HW System Engineer](https://furiosa.ai/careers?gh_jid=4005779201) · 10 years of relevant experience
- 퓨리오사AI — [Hardware - Signal/Power Integrity Engineer (On-/Off-Chip)](https://furiosa.ai/careers?gh_jid=4005774201) · 8+ years of experience
- 퓨리오사AI — [Rack Power Engineer](https://furiosa.ai/careers?gh_jid=4008769201) · 명시 없음
- 퓨리오사AI — [Rack Power Engineer (Taiwan)](https://furiosa.ai/careers?gh_jid=4010103201) · 명시 없음
- 딥엑스 — [[HW] High-Speed Interface SI/PI Engineer](https://deepx.career.greetinghr.com/ko/o/207742) · 경력 3~30년 (5+ years of hands-on experience)
- 딥엑스 — [[HW] System HW Engineer](https://deepx.career.greetinghr.com/ko/o/114846) · 경력 3~30년 (Minimum of 5 years of experience)
- 하이퍼엑셀 — [HW System Engineer(경력)](https://hyperaccel.career.greetinghr.com/ko/o/190073) · 경력 5~15년 (5~15년)
- 모빌린트 — [Hardware System Design Engineer (Senior)](https://mobilinthire.career.greetinghr.com/ko/o/239646) · 경력 10~년 (4년)
- 엑시나 — [HW 보드 개발](https://xcena.career.greetinghr.com/ko/o/237697) · 경력 7~년 (7년 이상)
- 디노티시아 — [[SoC] SoC PKG / Board HW Engineer](https://dno.career.greetinghr.com/ko/o/203022) · 7년 이상
- 파네시아 — [하드웨어 엔지니어](https://www.panmnesia.com/careers_kr/apply/hardware-engineer-new/) · 신입
- 파네시아 — [PCB Engineer](https://www.panmnesia.com/careers_kr/apply/pcb-engineer-exp/) · 경력 (3년 이상)

#### QA·테스트·품질 (13)

- 퓨리오사AI — [Hardware QA Engineer - System Level Mechanical and Environmental Testing](https://furiosa.ai/careers?gh_jid=4008608201) · 3년 이상
- 퓨리오사AI — [Production Operation Engineer](https://furiosa.ai/careers?gh_jid=4008609201) · 3~5년
- 퓨리오사AI — [Server Compatibility and Integration](https://furiosa.ai/careers?gh_jid=4008612201) · 명시 없음 **[B]**
- 퓨리오사AI — [Software Engineer - Test Framework and Test Case ](https://furiosa.ai/careers?gh_jid=4008597201) · 명시 없음 **[B]**
- 퓨리오사AI — [Software QA Engineer - Data Analysis and Test Operation](https://furiosa.ai/careers?gh_jid=4008598201) · 명시 없음
- 딥엑스 — [[SW] System SoC SW Test Engineer](https://deepx.career.greetinghr.com/ko/o/171971) · 경력 5~년 (3 years of experience)
- 딥엑스 — [[R&D] Safety Manager (ISO 26262)](https://deepx.career.greetinghr.com/ko/o/114836) · 경력 10~년 (3 years of experience)
- 딥엑스 — [[SW] SQA (Software Quality Assurance) Engineer](https://deepx.career.greetinghr.com/ko/o/114818) · 경력 3~년 (5+ years of experience)
- 모빌린트 — [Quality Engineer (Test/Server)](https://mobilinthire.career.greetinghr.com/ko/o/241887) · 경력 5~년 (5년 이상)
- 모빌린트 — [Software QA Engineer](https://mobilinthire.career.greetinghr.com/ko/o/144484) · NEW_COMER
- 엑시나 — [[Solutions Development] DQA Validation & HW FA Engineer](https://xcena.career.greetinghr.com/ko/o/245888) · 경력 7~년 (7년 이상)
- 엑시나 — [[SW] 소프트웨어 품질보증 엔지니어 (Software Quality Assurance Engineer)](https://xcena.career.greetinghr.com/ko/o/161103) · 경력 3~년 (3년 이상) **[B]**
- 디노티시아 — [QA Engineer (Lead)](https://dno.career.greetinghr.com/ko/o/227362) · 7년 이상 **[B]**

#### FAE·솔루션·애플리케이션 (21)

- 퓨리오사AI — [Solution Architect - APAC](https://furiosa.ai/careers?gh_jid=4005946201) · 명시 없음
- 퓨리오사AI — [Solution Architect (Junior)](https://furiosa.ai/careers?gh_jid=4005964201) · 명시 없음
- 퓨리오사AI — [Solution Architect (Senior)](https://furiosa.ai/careers?gh_jid=4005953201) · 명시 없음
- 딥엑스 — [[SW_Entry-Level] Field Application Engineer for the Korea Market Clients](https://deepx.career.greetinghr.com/ko/o/244700) · NEW_COMER (3 years of experience)
- 딥엑스 — [[SW_Entry-Level] Field Application Engineer for the US Market Clients](https://deepx.career.greetinghr.com/ko/o/244689) · NEW_COMER (3 years of experience)
- 딥엑스 — [[SW_Entry-Level] Field Application Engineer for the Japan Market Clients](https://deepx.career.greetinghr.com/ko/o/243798) · NEW_COMER (3 years of experience)
- 딥엑스 — [[SW_Entry-Level] Field Application Engineer for the China Market Clients](https://deepx.career.greetinghr.com/ko/o/236303) · NEW_COMER (3 years of experience)
- 딥엑스 — [[Global CS] Senior Field Application Engineer – Global](https://deepx.career.greetinghr.com/ko/o/147563) · 경력 5~20년
- 딥엑스 — [[HW/SW] Field Application Engineer](https://deepx.career.greetinghr.com/ko/o/146372) · 경력 3~20년 (20 years of relevant experience)
- 하이퍼엑셀 — [Field Application Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/194647) · 경력무관
- 모빌린트 — [Hardware Application  Engineer](https://mobilinthire.career.greetinghr.com/ko/o/133040) · 경력 3~년 (3년 이상)
- 모빌린트 — [NPU Field Application Engineer](https://mobilinthire.career.greetinghr.com/ko/o/171219) · 경력 3~년 (3년 이상)
- 망고부스트 — [Field Application Engineer](https://mangoboost.career.greetinghr.com/ko/o/215430) · 3+ years of experience
- 망고부스트 — [Forward Deployed Engineer](https://mangoboost.career.greetinghr.com/ko/o/240268) · 5+ years of industry experience
- 엑시나 — [[Solutions Development] Junior Product Engineer](https://xcena.career.greetinghr.com/ko/o/246969) · 경력 3~6년 (6년) **[B]**
- 엑시나 — [[Solutions Development] Senior Product Engineer](https://xcena.career.greetinghr.com/ko/o/246963) · 경력 7~년 (7년 이상)
- 엑시나 — [[학/석사] Product Engineer 신입 채용](https://xcena.career.greetinghr.com/ko/o/248134) · 2년 **[B]**
- 디노티시아 — [[Business] AI Field Engineer](https://dno.career.greetinghr.com/ko/o/206790) · 5년 이상
- 디노티시아 — [[Business] Field Sales](https://dno.career.greetinghr.com/ko/o/242871) · 5년 이상
- 파네시아 — [Application Engineer](https://www.panmnesia.com/careers_kr/apply/application-engineer-exp/) · 경력 (3년 이상)
- 파네시아 — [테크니컬 엔지니어](https://www.panmnesia.com/careers_kr/apply/technical-engineer-new/) · 신입

#### 비즈니스·경영지원·PM (63)

- 퓨리오사AI — [Business Development & Sales - Europe](https://furiosa.ai/careers?gh_jid=4007908201) · 명시 없음
- 퓨리오사AI — [GTM Operations Specialist](https://furiosa.ai/careers?gh_jid=4008754201) · 2+ years
- 퓨리오사AI — [Head of Legal](https://furiosa.ai/careers?gh_jid=4009548201) · 15+ years of experience
- 퓨리오사AI — [Rack System Program Manager](https://furiosa.ai/careers?gh_jid=4008709201) · 명시 없음
- 퓨리오사AI — [Rack System Program Manager (Taiwan)](https://furiosa.ai/careers?gh_jid=4010105201) · 명시 없음
- 퓨리오사AI — [Talent Researcher](https://furiosa.ai/careers?gh_jid=4008690201) · 2+ years of experience
- 리벨리온 — [Senior Global HR Manager](https://rebellions.career.greetinghr.com/ko/o/232275) · 10+ years of hands-on HR experience
- 딥엑스 — [[HW/SW] Project Manager](https://deepx.career.greetinghr.com/ko/o/234961) · 경력 5~10년 (10 years of experience)
- 딥엑스 — [[Management] Compensation & Benefits Specialist (Payroll & Pension)](https://deepx.career.greetinghr.com/ko/o/230079) · 경력 3~7년 (7 years of hands-on experience)
- 딥엑스 — [[Management] HR Planning & Operations (10~20 Years)](https://deepx.career.greetinghr.com/ko/o/230067) · 경력 10~20년 (10 ~ 20 years of hands-on experience)
- 딥엑스 — [[Business] Japan Business Development Manager](https://deepx.career.greetinghr.com/ko/o/225862) · 경력 1~년 (7~12년 경력)
- 딥엑스 — [[Business] Sales Leader (Taiwan Market)](https://deepx.career.greetinghr.com/ko/o/219523) · 경력 15~30년 (5 years of experience)
- 딥엑스 — [[Business] Sales Head in Japan](https://deepx.career.greetinghr.com/ko/o/216021) · 경력 1~년 (15 years)
- 딥엑스 — [[Production] Product Yield Enhancement & Foundry Management Engineer](https://deepx.career.greetinghr.com/ko/o/204927) · 경력 15~년 (10+ years of professional experience)
- 딥엑스 — [[Business] China Sales](https://deepx.career.greetinghr.com/ko/o/174454) · 경력 5~년 (3년 이상)
- 딥엑스 — [[HW/SW] Engineering PM](https://deepx.career.greetinghr.com/ko/o/166495) · 경력 10~30년 (10 years of experience)
- 딥엑스 — [[Management] Procurement Specialist](https://deepx.career.greetinghr.com/ko/o/162772) · 경력 2~10년 (2 years of experience)
- 딥엑스 — [[Management] Entry-Level Recruiter (6-Month Conversion Internship)](https://deepx.career.greetinghr.com/ko/o/160226) · NEW_COMER
- 딥엑스 — [[HR] Talent Acquisition Partner (Multiple Positions)](https://deepx.career.greetinghr.com/ko/o/145822) · 경력 5~20년 (3 years of experience)
- 딥엑스 — [[Business] Overseas Sales (North America, Europe, or Indian markets)](https://deepx.career.greetinghr.com/ko/o/143912) · 경력 5~년 (20 years of experience)
- 딥엑스 — [National R&D Project Manager](https://deepx.career.greetinghr.com/ko/o/132752) · 경력 5~년 (Minimum of 5 years of relevant work experience)
- 딥엑스 — [[Business] Sales Manager (5 to 20 years of experience)](https://deepx.career.greetinghr.com/ko/o/117335) · 경력 5~년 (20 years of experience)
- 딥엑스 — [[Business] Business Development](https://deepx.career.greetinghr.com/ko/o/114832) · 경력무관 3~년 (3 years of experience)
- 하이퍼엑셀 — [공공사업/정부과제 전략·운영 매니저(경력)](https://hyperaccel.career.greetinghr.com/ko/o/208827) · 경력 5~8년 (5~8년)
- 하이퍼엑셀 — [재무/회계 담당(경력)](https://hyperaccel.career.greetinghr.com/ko/o/247052) · 경력 7~15년 (7년 이상)
- 하이퍼엑셀 — [SCM Senior Manager (Fabless 양산 공급망)](https://hyperaccel.career.greetinghr.com/ko/o/196287) · 경력 10~년 (10년 이상)
- 하이퍼엑셀 — [Sr. Business Development(경력)](https://hyperaccel.career.greetinghr.com/ko/o/227057) · 경력 10~년 (10년 이상)
- 모빌린트 — [Business Development&Sales, Korea](https://mobilinthire.career.greetinghr.com/ko/o/220263) · 경력 5~년 (5년 이상)
- 모빌린트 — [FP&A Team Lead](https://mobilinthire.career.greetinghr.com/ko/o/245033) · 경력 7~년 (7년 이상)
- 모빌린트 — [R&D FP&A Specialist (국책과제 정산)](https://mobilinthire.career.greetinghr.com/ko/o/246508) · 경력 3~년 (3년 이상)
- 모빌린트 — [Technical Program Manager](https://mobilinthire.career.greetinghr.com/ko/o/231007) · 경력 7~년 (7년 이상)
- 모빌린트 — [Logistics Manager](https://mobilinthire.career.greetinghr.com/ko/o/242018) · 경력 7~년 (7년 이상)
- 모빌린트 — [NPI Program Manager](https://mobilinthire.career.greetinghr.com/ko/o/242003) · 경력 7~년 (7년 이상)
- 모빌린트 — [Strategy Manager](https://mobilinthire.career.greetinghr.com/ko/o/121467) · 경력 0~7년
- 망고부스트 — [Corporate Planning & Operations Manager](https://mangoboost.career.greetinghr.com/ko/o/246577) · 8+ years of experience
- 망고부스트 — [Country Sales Lead, Indonesia (Fixed-Term Contract)](https://mangoboost.career.greetinghr.com/ko/o/239503) · 7+ years of
- 망고부스트 — [Country Sales Lead, Japan (Fixed-Term Contract)](https://mangoboost.career.greetinghr.com/ko/o/244192) · 7+ years of
- 망고부스트 — [Finance Analyst, Commercial Operations](https://mangoboost.career.greetinghr.com/ko/o/246674) · 6 years of experience
- 망고부스트 — [Product Designer (Mango Inference)](https://mangoboost.career.greetinghr.com/ko/o/247187) · 3+ years of experience
- 망고부스트 — [Product Marketing Manager](https://mangoboost.career.greetinghr.com/ko/o/232400) · 6+ years of experience
- 망고부스트 — [Strategic Sourcing Manager](https://mangoboost.career.greetinghr.com/ko/o/167185) · 7+ years of Procurement or Strategic Sourcing experience
- 엑시나 — [Junior Technical Project/Product Coordinator](https://xcena.career.greetinghr.com/ko/o/233340) · 경력 3~5년
- 엑시나 — [Product Manager](https://xcena.career.greetinghr.com/ko/o/147052) · 경력 5~년 (5년 이상)
- 엑시나 — [SCM (S&OP / Supply Planning) 포지션](https://xcena.career.greetinghr.com/ko/o/208941) · 경력 3~년
- 엑시나 — [기술 마케팅 매니저 (Technical Marketing Manager)](https://xcena.career.greetinghr.com/ko/o/231383) · 경력 5~년 (5년 이상)
- 엑시나 — [영업지원(Sales Operations) 담당자](https://xcena.career.greetinghr.com/ko/o/244441) · 경력 2~년 (2년 이상)
- 엑시나 — [전략마케팅 (경력 1-3년)](https://xcena.career.greetinghr.com/ko/o/201240) · 명시 없음
- 엑시나 — [전략마케팅 (학사 신입)](https://xcena.career.greetinghr.com/ko/o/201241) · 신입
- 디노티시아 — [[Business] AI 사업기획/개발](https://dno.career.greetinghr.com/ko/o/189035) · 5년 이상
- 디노티시아 — [[Business] AI 제품전략 매니저](https://dno.career.greetinghr.com/ko/o/204548) · 3년 이상
- 디노티시아 — [[Business] AI 프로젝트 매니저 (PM)](https://dno.career.greetinghr.com/ko/o/226956) · 7년 이상
- 디노티시아 — [[Business] 글로벌 사업개발 매니저](https://dno.career.greetinghr.com/ko/o/228139) · 10년~20년
- 디노티시아 — [[Business] 사업기획/개발](https://dno.career.greetinghr.com/ko/o/244600) · 5년 이상
- 디노티시아 — [[Operation] 구매](https://dno.career.greetinghr.com/ko/o/243098) · 2년 이상
- 디노티시아 — [[Operation] 재무 (Lead)](https://dno.career.greetinghr.com/ko/o/244118) · 8~12년
- 디노티시아 — [[Operation] 재무 매니저](https://dno.career.greetinghr.com/ko/o/244119) · 3~7년
- 디노티시아 — [[Strategy] 전략 (인턴)](https://dno.career.greetinghr.com/ko/o/243546) · 인턴
- 디노티시아 — [R&D 프로젝트 매니저 (Junior)](https://dno.career.greetinghr.com/ko/o/214017) · 5년
- 디노티시아 — [R&D 프로젝트 매니저 (Senior)](https://dno.career.greetinghr.com/ko/o/223625) · 5년 이상
- 파네시아 — [인사 담당자](https://www.panmnesia.com/careers_kr/apply/hr-generalist-new/) · 신입
- 파네시아 — [Product Manager](https://www.panmnesia.com/careers_kr/apply/product-manager-exp/) · 경력 (3년 이상)
- 파네시아 — [프로젝트 매니저](https://www.panmnesia.com/careers_kr/apply/project-manager-new/) · 신입
- 파네시아 — [전략운영 (인사·기획·법무)](https://www.panmnesia.com/careers_kr/apply/strategy-operation-new/) · 신입

#### 인재풀/상시 (12)

- 리벨리온 — [[스퀴즈비츠] Talent Pool](https://rebellions.career.greetinghr.com/ko/o/245411) · 명시 없음
- 리벨리온 — [Talent Pool (Internship)](https://rebellions.career.greetinghr.com/ko/o/152709) · 인턴
- 리벨리온 — [Talent Pool (Non-Tech)](https://rebellions.career.greetinghr.com/ko/o/74368) · 명시 없음
- 리벨리온 — [Talent Pool (Tech/전문연구요원)](https://rebellions.career.greetinghr.com/ko/o/100362) · 명시 없음
- 하이퍼엑셀 — [Talent Pool 등록(Internship)](https://hyperaccel.career.greetinghr.com/ko/o/220411) · 인턴
- 하이퍼엑셀 — [Talent Pool 등록(정규직/개발)](https://hyperaccel.career.greetinghr.com/ko/o/220361) · 명시 없음
- 망고부스트 — [Talent Pool-Non Tech (Bellevue, San Jose)](https://mangoboost.career.greetinghr.com/ko/o/243435) · 명시 없음
- 망고부스트 — [Talent Pool-Non Tech (Seoul)](https://mangoboost.career.greetinghr.com/ko/o/107115) · 명시 없음
- 망고부스트 — [Talent Pool-Tech (Bellevue, Toronto)](https://mangoboost.career.greetinghr.com/ko/o/107114) · 명시 없음
- 망고부스트 — [Talent Pool-Tech (Seoul)](https://mangoboost.career.greetinghr.com/ko/o/171945) · 명시 없음
- 디노티시아 — [[상시인재] People Database](https://dno.career.greetinghr.com/ko/o/198980) · 명시 없음
- 디노티시아 — [[전문연구요원] 채용 안내 공고](https://dno.career.greetinghr.com/ko/o/198940) · 명시 없음

## 4. 내 관심 분야와 맞닿는 포지션

관심 축: **Linux kernel** (NVMe/blk-mq), **PCIe/NVMe 드라이버**, **SPDK**, **QEMU/하이퍼바이저/SR-IOV**, **부트업/BSP**. 각 포지션의 JD 문장을 근거로 등급을 매겼다.

- **S (직접 일치)**: JD 핵심 업무·자격에 Linux 커널 드라이버/PCIe·NVMe/QEMU·SR-IOV/BSP가 직접 등장
- **A (인접)**: 부트 체인·SoC 펌웨어·시스템 SW·PCIe 아키텍처 — 내 공부 축에서 한 단계 확장하면 닿는 곳
- **B (진입 경로)**: 드라이버/PCIe를 다루는 QA·검증·런타임·제품평가 — 경력 요건이 낮거나 신입 가능한 우회로

### 4.1 S — 직접 일치 (16)

| 회사 | 포지션 | 관심 축 | 경력 | JD 근거 (요지) | 파일 |
|---|---|---|---|---|---|
| 퓨리오사AI | [Firmware Engineer - BIST FW Development](https://furiosa.ai/careers?gh_jid=4008610201) | Kernel·PCIe·Boot | 10년 이상 | BIST FW: SoC 부트로더·임베디드 Linux·호스트 Linux 드라이버 수정, PCIe·DMA·인터럽트, TF-A/U-Boot, PCIe P2P·스위치·IOMMU 우대. 10년+ | [[furiosaai]] |
| 퓨리오사AI | [Systems Software Engineer, PCIe Device Driver](https://furiosa.ai/careers?gh_jid=4005793201) | Kernel·PCIe·SPDK | 명시 없음 | Linux PCIe 드라이버/커널 모듈, DMA·IOMMU·인터럽트·BAR, zero-copy 경로. 우대: RDMA/DPDK/SPDK, NUMA·hugepage·pinned memory, upstream 기여 | [[furiosaai]] |
| 리벨리온 | [Connectivity Part Lead - NPU / CCL, RDMA & PCIe](https://rebellions.career.greetinghr.com/ko/o/246817) | PCIe·NVMe·QEMU·SR-IOV | 10년 이상 | NVMe→NPU 직접 경로(P2PDMA, dma-buf), ACS/ATS/IOMMU·SR-IOV VF P2P 디버깅, QEMU 디바이스 모델, RDMA verbs. 10년+ (리드) | [[rebellions]] |
| 리벨리온 | [Linux Device Driver Engineer](https://rebellions.career.greetinghr.com/ko/o/225672) | Kernel·PCIe·SR-IOV | Minimum of 5 years of experience | NPU Linux 드라이버, PCIe DMA, SR-IOV/PCIe 가상화·IOMMU/SMMU·dma-buf 깊은 이해, 커널 동시성(RCU·workqueue)·KASAN 디버깅, Rust-for-Linux. 5년+ | [[rebellions]] |
| 리벨리온 | [NPU Kernel Driver Engineer](https://rebellions.career.greetinghr.com/ko/o/209806) | Kernel·PCIe | Minimum of 5 years of experience | NPU Kernel Mode Driver, 커널 메모리 관리·PCIe 서브시스템, 펌웨어 통신 인터페이스. 5년+ | [[rebellions]] |
| 리벨리온 | [System Software Architect](https://rebellions.career.greetinghr.com/ko/o/187240) | Kernel·SR-IOV·Boot | 15 years of related experience | 펌웨어·드라이버(유저/커널) 아키텍처, PCIe·DMA·IOMMU 커널 드라이버, KVM·SR-IOV·secure boot. 6~15년 | [[rebellions]] |
| 딥엑스 | [[SW] PCIe Engineer](https://deepx.career.greetinghr.com/ko/o/148501) | Kernel·PCIe·SR-IOV | 경력 2~20년 (3+ years of professional experience) | PCIe 컨트롤러 FW + Linux 커널 드라이버(link bring-up, ASPM, DMA, ATU, SR-IOV, MSI/MSI-X), Synopsys DesignWare PCIe IP. 3년+ | [[deepx]] |
| 딥엑스 | [[SW] Linux BSP Engineer](https://deepx.career.greetinghr.com/ko/o/146732) | BSP·Kernel | 경력 5~25년 (5~20+ years of relevant experience) | Linux BSP, U-Boot 포팅, 커널 드라이버, device tree, Yocto/Buildroot. 5년+ | [[deepx]] |
| 하이퍼엑셀 | [Device Driver Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/216666) | Kernel·PCIe·QEMU·BSP | 경력무관 (3년 이상) | PCIe 가속기 Linux 커널 드라이버(DMA 엔진, H2D/D2H), 임베디드 ARM 드라이버·device tree, QEMU+vfio-user 디바이스 모델, VFIO/IOMMU 우대. 신입/경력 | [[hyperaccel]] |
| 망고부스트 | [Platform Device Driver Engineer](https://mangoboost.career.greetinghr.com/ko/o/240265) | Kernel·PCIe·QEMU·BSP | 3+ years of system software development experience | PCIe/MMIO/DMA 플랫폼 디바이스 드라이버+펌웨어, AER·FLR/SBR·hot-plug, VFIO/devlink, QEMU 디바이스 모델링·Yocto BSP 우대. 3년+ | [[mangoboost]] |
| 망고부스트 | [Software Engineer - RDMA and AI Networking](https://mangoboost.career.greetinghr.com/ko/o/224454) | Kernel·SPDK | 3+ years of industry experience | RoCEv2 NIC Linux 커널 드라이버·유저 라이브러리, 우대: NVMe-oF·SPDK·분산 스토리지. 3년+ | [[mangoboost]] |
| 엑시나 | [[SW] PCIe/CXL Firmware 개발](https://xcena.career.greetinghr.com/ko/o/110623) | PCIe·NVMe | 경력 3~년 (5년 이상) | PCIe/CXL 펌웨어(Configuration, ATS, DMA, Compliance). "NVMe Host Interface 개발자·Host측 PCIe 드라이버 개발자도 가능" 명시. 5년+ | [[xcena]] |
| 엑시나 | [[SW] System Software Engineer, Device Runtime & SDK](https://xcena.career.greetinghr.com/ko/o/110622) | Kernel·Runtime | 경력 3~년 | CXL 메모리 디바이스 Runtime/SDK, Linux 드라이버 인터페이스(DKMS, devdax), NUMA·CXL 메모리 계층. 3년+ | [[xcena]] |
| 디노티시아 | [[Architecture] System Architect (Host Interface)](https://dno.career.greetinghr.com/ko/o/245952) | PCIe·SR-IOV·Hypervisor | 5년 이상 | PCIe 호스트 인터페이스 아키텍처, SR-IOV·가상화 전제 레지스터/ABI, IOMMU/VFIO/하이퍼바이저 디바이스 할당 경로, CXL. 5년+ | [[dnotitia]] |
| 파네시아 | [System Software Engineer](https://www.panmnesia.com/careers_kr/apply/system-software-engineer-exp/) | Kernel·Driver | 경력 (3년 이상) | 동일 직무 경력직: 시스템SW·펌웨어, Linux 개발·디버깅, 디바이스 드라이버 우대. 3년+ | [[panmnesia]] |
| 파네시아 | [시스템 소프트웨어 엔지니어](https://www.panmnesia.com/careers_kr/apply/system-software-engineer-new/) | Kernel·Driver | 신입 | CXL/PCIe 링크 솔루션 회사의 Linux 로우레벨 SW(드라이버·펌웨어). 신입 | [[panmnesia]] |

### 4.2 A — 인접 (17)

| 회사 | 포지션 | 관심 축 | 경력 | JD 근거 (요지) | 파일 |
|---|---|---|---|---|---|
| 퓨리오사AI | [Systems Software Engineer, NPU Management Interface](https://furiosa.ai/careers?gh_jid=4005792201) | FW·PCIe | 명시 없음 | NPU Management Interface: MCTP/PLDM over SMBus·I3C·PCIe VDM, OpenBMC/Redfish | [[furiosaai]] |
| 퓨리오사AI | [Systems Software Engineer, SoC Firmware](https://furiosa.ai/careers?gh_jid=4005795201) | Boot·FW | 명시 없음 | TF-A/TF-M 포팅, Secure Boot·RoT, ROM 코드·부트로더·early boot flow, Rust 임베디드 | [[furiosaai]] |
| 리벨리온 | [NPU Firmware Engineer (Command Processor)](https://rebellions.career.greetinghr.com/ko/o/232563) | FW·Host-Device IF | 10년 이상 | Command Processor FW, Host–Device Interface(Command/Completion Queue, DMA, Doorbell) — NVMe SQ/CQ 구조와 동형. 10년+ | [[rebellions]] |
| 리벨리온 | [PCIe/CXL Subsystem Architect](https://rebellions.career.greetinghr.com/ko/o/245714) | PCIe·SR-IOV(HW) | 5+ years of experience | PCIe/CXL 서브시스템 아키텍처: SR-IOV, ATS/PRI, IDE/TDISP (SoC 실리콘 관점). 5년+ | [[rebellions]] |
| 리벨리온 | [System Firmware Part Lead - NPU](https://rebellions.career.greetinghr.com/ko/o/246065) | Boot·FW·SR-IOV | 10년 이상 | TF-A 멀티 칩렛 부트체인, SR-IOV VF reset, PCIe Endpoint FW, Runtime FW loading. 10년+ (리드) | [[rebellions]] |
| 리벨리온 | [System Software Engineer - Scalable Solution](https://rebellions.career.greetinghr.com/ko/o/212348) | SysSW·Driver | Minimum of 5 years of professional experience | CCL+드라이버 통신 스택, RDMA/RoCE·CXL. 5년+ 또는 박사 | [[rebellions]] |
| 리벨리온 | [System Software Engineer - Server Solution Tools](https://rebellions.career.greetinghr.com/ko/o/161139) | SysSW·PCIe | 2~6년 | 서버 솔루션 툴: PCIe 디바이스 제어, FW 업데이트, BIOS 설정 점검. 2~6년 | [[rebellions]] |
| 딥엑스 | [[HW/SW] SoC Platform SW Engineer](https://deepx.career.greetinghr.com/ko/o/208841) | FW·Boot | 경력 3~30년 (3 years of experience) | Pre-silicon FW, boot code·HAL·저수준 드라이버, PCIe/LPDDR. 3년+ | [[deepx]] |
| 딥엑스 | [[SW] Firmware Engineer](https://deepx.career.greetinghr.com/ko/o/149064) | FW·Boot·BSP | 경력 3~년 (3 years of experience) | NPU FW, 저수준 드라이버·BSP, 부트로더, RTOS. 3년+ | [[deepx]] |
| 딥엑스 | [[SW] System SW Engineer](https://deepx.career.greetinghr.com/ko/o/114813) | Boot·BSP·Driver | 경력 3~년 (3 years of experience) | ROM boot code·bootloader, BSP, USB/PCIe/DDR/eMMC 드라이버. 3년+ | [[deepx]] |
| 하이퍼엑셀 | [SoC Firmware Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/229084) | FW·Boot·QEMU | 경력무관 | SoC FW/Bootloader(pre/post-silicon), PCIe/Platform 드라이버 연동, ZeBu/QEMU, Yocto BSP. 신입/경력 | [[hyperaccel]] |
| 하이퍼엑셀 | [System Software Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/210116) | SysSW | 경력무관 | 시스템 SW, 네트워크·PCIe 드라이버/펌웨어 지식 우대. 신입/경력 | [[hyperaccel]] |
| 모빌린트 | [ARM Architecture Engineer](https://mobilinthire.career.greetinghr.com/ko/o/171119) | BSP·Kernel·Boot | 경력 5~년 (5년 이상) | ARM SoC 리눅스 커널 포팅·BSP, U-Boot, device tree, DVFS. 5년+ | [[mobilint]] |
| 엑시나 | [[SW] Firmware Engineer – InfiniteMemory(CXL+SSD)](https://xcena.career.greetinghr.com/ko/o/224152) | FW·NVMe·FTL | 경력 3~년 (3년 이상) | CXL+SSD InfiniteMemory FW, FTL 기법(Mapping/GC/WL), NVMe 디바이스 FW 경험. 3년+ | [[xcena]] |
| 엑시나 | [[SW] System Firmware Engineer](https://xcena.career.greetinghr.com/ko/o/110624) | FW·Boot·Kernel | 경력 3~년 | SoC 시스템 FW, 부트로더·Secure Boot·Embedded Linux·커널 드라이버, PCIe/CXL/NVMe. 3년+ | [[xcena]] |
| 디노티시아 | [[Architecture] System Architect (Software)](https://dno.career.greetinghr.com/ko/o/242565) | SysSW Arch·SR-IOV | 10년 이상 | 드라이버·런타임·커널·컴파일러 인터페이스 아키텍처, SR-IOV/IOMMU/VFIO 우대. 10년+ | [[dnotitia]] |
| 디노티시아 | [[SoC] SoC Firmware Engineer](https://dno.career.greetinghr.com/ko/o/214982) | FW·PCIe | 10년 이상 | SoC FW, Bootloader·Device-driver, PCIe/DDR/UCIe bring-up, PCIe 드라이버 우대. 10년+ | [[dnotitia]] |

### 4.3 B — 진입 경로 (13)

| 회사 | 포지션 | 관심 축 | 경력 | JD 근거 (요지) | 파일 |
|---|---|---|---|---|---|
| 퓨리오사AI | [Hardware - Silicon Validation Engineer (NPU SoC)](https://furiosa.ai/careers?gh_jid=4005772201) | Validation·Kernel | 명시 없음 | Silicon Validation: bare-metal test FW, HW/SW 경계 디버깅, Linux 커널/드라이버 이해 우대 | [[furiosaai]] |
| 퓨리오사AI | [Server Compatibility and Integration](https://furiosa.ai/careers?gh_jid=4008612201) | Server·PCIe | 명시 없음 | 서버 호환성: PCIe 토폴로지·스위치·NUMA, BIOS/BMC, Kernel 구성 | [[furiosaai]] |
| 퓨리오사AI | [Software Engineer - Test Framework and Test Case ](https://furiosa.ai/careers?gh_jid=4008597201) | QA·Driver/FW | 명시 없음 | Test Framework: Runtime·Driver·FW 검증 프로그램 | [[furiosaai]] |
| 리벨리온 | [Collective Communication Library Engineer (Software)](https://rebellions.career.greetinghr.com/ko/o/197300) | CCL·RDMA | Minimum of 5 years of professional experience | 집합통신 라이브러리(CCL), RDMA/CXL | [[rebellions]] |
| 하이퍼엑셀 | [Runtime Engineer(신입/경력)](https://hyperaccel.career.greetinghr.com/ko/o/210112) | Runtime | 경력무관 | 런타임, DMA·MMIO·Linux 시스템 이해. 신입/경력 | [[hyperaccel]] |
| 모빌린트 | [Android System Engineer](https://mobilinthire.career.greetinghr.com/ko/o/212524) | Android·BSP | 경력 5~년 (5년 이상) | Android 시스템(커널/BSP 일부) | [[mobilint]] |
| 망고부스트 | [Cloud Platform Software Engineer(AI Infrastructure)](https://mangoboost.career.greetinghr.com/ko/o/225085) | Virtualization | 명시 없음 | GPUaaS 가상화 레이어, Docker/K8s/KVM | [[mangoboost]] |
| 망고부스트 | [Design Verification Engineer](https://mangoboost.career.greetinghr.com/ko/o/110786) | HW DV·NVMe | 2+ year industry experience | HW DV (PCIe·NVMe 프로토콜 이해) | [[mangoboost]] |
| 엑시나 | [[Solutions Development] Junior Product Engineer](https://xcena.career.greetinghr.com/ko/o/246969) | PE·PCIe/NVMe | 경력 3~6년 (6년) | PCIe/CXL 제품 평가, PCIe/NVMe/SSD 평가 경험 우대. 3~6년 | [[xcena]] |
| 엑시나 | [[SW] 소프트웨어 품질보증 엔지니어 (Software Quality Assurance Engineer)](https://xcena.career.greetinghr.com/ko/o/161103) | QA·NVMe·CXL | 경력 3~년 (3년 이상) | CXL SW 스택 QA, NVMe SSD 테스트·Bootloader 테스트 우대. 3년+ | [[xcena]] |
| 엑시나 | [[학/석사] Product Engineer 신입 채용](https://xcena.career.greetinghr.com/ko/o/248134) | PE·PCIe/NVMe | 2년 | Product Engineer 신입 (PCIe/NVMe/CXL 평가) | [[xcena]] |
| 디노티시아 | [[SW] SDK Engineer](https://dno.career.greetinghr.com/ko/o/234925) | SDK·Kernel | 명시 없음 | Compute kernel SDK, 우대: Linux Kernel·Ceph, PCIe 디바이스 드라이버 | [[dnotitia]] |
| 디노티시아 | [QA Engineer (Lead)](https://dno.career.greetinghr.com/ko/o/227362) | QA·Kernel·PCIe | 7년 이상 | PCIe 드라이버/커널 모듈 QA 리드, DMA 무결성, 커널 크래시 분석. 7년+ | [[dnotitia]] |

### 4.4 관심 축별 바로가기

| 관심 축 | 해당 포지션 |
|---|---|
| Linux kernel / 디바이스 드라이버 | 퓨리오사AI Firmware Engineer - BIST FW Development (S)<br>퓨리오사AI Hardware - Silicon Validation Engineer (NPU SoC) (B)<br>퓨리오사AI Software Engineer - Test Framework and Test Case  (B)<br>퓨리오사AI Systems Software Engineer, PCIe Device Driver (S)<br>리벨리온 Linux Device Driver Engineer (S)<br>리벨리온 NPU Kernel Driver Engineer (S)<br>리벨리온 System Software Architect (S)<br>리벨리온 System Software Engineer - Scalable Solution (A)<br>딥엑스 [SW] PCIe Engineer (S)<br>딥엑스 [SW] Linux BSP Engineer (S)<br>딥엑스 [SW] System SW Engineer (A)<br>하이퍼엑셀 Device Driver Engineer(신입/경력) (S)<br>모빌린트 ARM Architecture Engineer (A)<br>망고부스트 Platform Device Driver Engineer (S)<br>망고부스트 Software Engineer - RDMA and AI Networking (S)<br>엑시나 [SW] System Firmware Engineer (A)<br>엑시나 [SW] System Software Engineer, Device Runtime & SDK (S)<br>디노티시아 [SW] SDK Engineer (B)<br>디노티시아 QA Engineer (Lead) (B)<br>파네시아 System Software Engineer (S)<br>파네시아 시스템 소프트웨어 엔지니어 (S) |
| PCIe / NVMe | 퓨리오사AI Firmware Engineer - BIST FW Development (S)<br>퓨리오사AI Server Compatibility and Integration (B)<br>퓨리오사AI Systems Software Engineer, NPU Management Interface (A)<br>퓨리오사AI Systems Software Engineer, PCIe Device Driver (S)<br>리벨리온 Connectivity Part Lead - NPU / CCL, RDMA & PCIe (S)<br>리벨리온 Linux Device Driver Engineer (S)<br>리벨리온 NPU Kernel Driver Engineer (S)<br>리벨리온 PCIe/CXL Subsystem Architect (A)<br>리벨리온 System Software Engineer - Server Solution Tools (A)<br>딥엑스 [SW] PCIe Engineer (S)<br>하이퍼엑셀 Device Driver Engineer(신입/경력) (S)<br>망고부스트 Design Verification Engineer (B)<br>망고부스트 Platform Device Driver Engineer (S)<br>엑시나 [Solutions Development] Junior Product Engineer (B)<br>엑시나 [SW] Firmware Engineer – InfiniteMemory(CXL+SSD) (A)<br>엑시나 [SW] PCIe/CXL Firmware 개발 (S)<br>엑시나 [SW] 소프트웨어 품질보증 엔지니어 (Software Quality Assurance Engineer) (B)<br>엑시나 [학/석사] Product Engineer 신입 채용 (B)<br>디노티시아 [Architecture] System Architect (Host Interface) (S)<br>디노티시아 [SoC] SoC Firmware Engineer (A)<br>디노티시아 QA Engineer (Lead) (B) |
| SPDK / 고성능 I/O | 퓨리오사AI Systems Software Engineer, PCIe Device Driver (S)<br>망고부스트 Software Engineer - RDMA and AI Networking (S) |
| QEMU / 하이퍼바이저 / SR-IOV | 리벨리온 Connectivity Part Lead - NPU / CCL, RDMA & PCIe (S)<br>리벨리온 Linux Device Driver Engineer (S)<br>리벨리온 PCIe/CXL Subsystem Architect (A)<br>리벨리온 System Firmware Part Lead - NPU (A)<br>리벨리온 System Software Architect (S)<br>딥엑스 [SW] PCIe Engineer (S)<br>하이퍼엑셀 Device Driver Engineer(신입/경력) (S)<br>하이퍼엑셀 SoC Firmware Engineer(신입/경력) (A)<br>망고부스트 Cloud Platform Software Engineer(AI Infrastructure) (B)<br>망고부스트 Platform Device Driver Engineer (S)<br>디노티시아 [Architecture] System Architect (Host Interface) (S)<br>디노티시아 [Architecture] System Architect (Software) (A) |
| 부트업 / BSP / SoC 펌웨어 | 퓨리오사AI Firmware Engineer - BIST FW Development (S)<br>퓨리오사AI Systems Software Engineer, NPU Management Interface (A)<br>퓨리오사AI Systems Software Engineer, SoC Firmware (A)<br>리벨리온 NPU Firmware Engineer (Command Processor) (A)<br>리벨리온 System Firmware Part Lead - NPU (A)<br>리벨리온 System Software Architect (S)<br>딥엑스 [HW/SW] SoC Platform SW Engineer (A)<br>딥엑스 [SW] Firmware Engineer (A)<br>딥엑스 [SW] Linux BSP Engineer (S)<br>딥엑스 [SW] System SW Engineer (A)<br>하이퍼엑셀 Device Driver Engineer(신입/경력) (S)<br>하이퍼엑셀 SoC Firmware Engineer(신입/경력) (A)<br>모빌린트 Android System Engineer (B)<br>모빌린트 ARM Architecture Engineer (A)<br>망고부스트 Platform Device Driver Engineer (S)<br>엑시나 [SW] Firmware Engineer – InfiniteMemory(CXL+SSD) (A)<br>엑시나 [SW] System Firmware Engineer (A)<br>디노티시아 [SoC] SoC Firmware Engineer (A) |

### 4.5 JD에서 반복되는 요구 역량 (블로그·결과물 방향 메모)

S/A 등급 JD 문장을 모아 보면 아래 키워드가 회사를 가리지 않고 반복된다. 블로그 시리즈와 개인 결과물을 이 순서로 묶으면 JD 문장과 1:1로 대응시키기 쉽다.

| 반복 요구 | 등장 JD (예) | 내 기존 자산과의 연결 |
|---|---|---|
| PCIe 디바이스 드라이버 기본기: BAR/MMIO, MSI-X, DMA 매핑, config space | Furiosa PCIe Driver, HyperAccel Device Driver, DEEPX PCIe, MangoBoost Platform Driver | 커널 NVMe 드라이버(nvme-pci) 분석 — probe·BAR·MSI-X·PRP/SGL 경로 |
| DMA/IOMMU/SMMU, dma-buf, P2PDMA, zero-copy | Rebellions Linux Driver·Connectivity Lead, Furiosa PCIe Driver | BaM/GPU-NVMe(P2P), GPUDirect Storage 분석 — NVMe→가속기 직접 경로는 Rebellions JD에 그대로 등장 |
| SR-IOV / VFIO / IOMMU / 하이퍼바이저 디바이스 할당 | Rebellions Linux Driver·Connectivity Lead·SysSW Architect, Dnotitia Host IF Architect, HyperAccel(VFIO 우대) | QEMU NVMe multi-PF SR-IOV 패치 경험 |
| QEMU 디바이스 모델 / pre-silicon 에뮬레이션 | Rebellions Connectivity Lead, HyperAccel Device Driver(QEMU+vfio-user), HyperAccel SoC FW, MangoBoost Platform Driver | QEMU NVMe 에뮬레이션 코드·NSSR 패치 |
| 리셋·에러 처리: FLR/SBR, AER, hot-plug, VF reset | MangoBoost Platform Driver, Rebellions System FW Lead | NVMe 컨트롤러 리셋/NSSR 경로 분석 |
| Host–Device 큐 인터페이스: Command/Completion Queue, Doorbell, Interrupt | Rebellions CP Firmware, Dnotitia SysSW Architect(디스크립터·통지 방식) | NVMe SQ/CQ·doorbell·blk-mq 태그셋 — 구조가 동형 |
| 부트 체인: ROM→BL1/BL2/BL31(TF-A)→U-Boot→Linux, Secure Boot, device tree | Furiosa SoC FW, Rebellions System FW Lead, DEEPX BSP/System SW, Mobilint ARM Arch, XCENA System FW | (신규 축) 부트업/BSP 공부 필요 영역 |
| 커널 동시성·디버깅: RCU, workqueue, refcount, KASAN, ftrace/perf/drgn | Rebellions Linux Driver, Furiosa PCIe Driver, Dnotitia QA Lead | drgn 라이브 커널 디버깅 스크립트 |
| 고성능 I/O 프레임워크: SPDK/DPDK, NVMe-oF, RDMA | Furiosa PCIe Driver(우대), MangoBoost RDMA(우대) | SPDK 코드 분석 |
| CXL (Type 2/3, devdax, NUMA tiering) | XCENA PCIe/CXL FW·Runtime, Dnotitia Host IF, Rebellions PCIe/CXL Architect, Panmnesia | (신규 축) NVMe→CXL 확장 — XCENA는 "NVMe Host Interface 개발자 CXL로 확장 가능"이라고 명시 |

## 5. 전체 포지션 인덱스

| # | 회사 | 포지션 | 분야 | 경력 | 관심 | URL |
|---|---|---|---|---|---|---|
| 1 | 퓨리오사AI | Algorithm - AI Research Engineer | AI/ML·알고리즘 | 2년 이상 |  | https://furiosa.ai/careers?gh_jid=4005770201 |
| 2 | 퓨리오사AI | Algorithm - AI Research Engineer Intern | AI/ML·알고리즘 | 인턴 |  | https://furiosa.ai/careers?gh_jid=4005768201 |
| 3 | 퓨리오사AI | Business Development & Sales - Europe | 비즈니스·경영지원·PM | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4007908201 |
| 4 | 퓨리오사AI | Firmware Engineer - BIST FW Development | 펌웨어 | 10년 이상 | S | https://furiosa.ai/careers?gh_jid=4008610201 |
| 5 | 퓨리오사AI | GTM Operations Specialist | 비즈니스·경영지원·PM | 2+ years |  | https://furiosa.ai/careers?gh_jid=4008754201 |
| 6 | 퓨리오사AI | Hardware - AI Chip Architect | 아키텍처(SoC/NPU/시스템) | 2+ years of industry experience |  | https://furiosa.ai/careers?gh_jid=4005771201 |
| 7 | 퓨리오사AI | Hardware - Design Verification Engineer | HW 검증·실리콘 밸리데이션 | 3+ years experience |  | https://furiosa.ai/careers?gh_jid=4005782201 |
| 8 | 퓨리오사AI | Hardware QA Engineer - System Level Mechanical and Environmental Testing | QA·테스트·품질 | 3년 이상 |  | https://furiosa.ai/careers?gh_jid=4008608201 |
| 9 | 퓨리오사AI | Hardware - Senior Design Verification Engineer | HW 검증·실리콘 밸리데이션 | 5+ years of experience |  | https://furiosa.ai/careers?gh_jid=4005781201 |
| 10 | 퓨리오사AI | Hardware - Senior HW System Engineer | HW 시스템·보드·SI/PI·랙 | 10 years of relevant experience |  | https://furiosa.ai/careers?gh_jid=4005779201 |
| 11 | 퓨리오사AI | Hardware - Signal/Power Integrity Engineer (On-/Off-Chip) | HW 시스템·보드·SI/PI·랙 | 8+ years of experience |  | https://furiosa.ai/careers?gh_jid=4005774201 |
| 12 | 퓨리오사AI | Hardware - Silicon Validation Engineer (NPU SoC) | HW 검증·실리콘 밸리데이션 | 명시 없음 | B | https://furiosa.ai/careers?gh_jid=4005772201 |
| 13 | 퓨리오사AI | Hardware - Silicon Validation Team Lead (NPU SoC) | HW 검증·실리콘 밸리데이션 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005773201 |
| 14 | 퓨리오사AI | Head of Legal | 비즈니스·경영지원·PM | 15+ years of experience |  | https://furiosa.ai/careers?gh_jid=4009548201 |
| 15 | 퓨리오사AI | Production Engineer, LLM Serving | 인프라·서빙·DevOps·보안 | 3+ years |  | https://furiosa.ai/careers?gh_jid=4006969201 |
| 16 | 퓨리오사AI | Production Operation Engineer | QA·테스트·품질 | 3~5년 |  | https://furiosa.ai/careers?gh_jid=4008609201 |
| 17 | 퓨리오사AI | Productization & Validation Engineer (양산실장평가, 경력) | HW 검증·실리콘 밸리데이션 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005776201 |
| 18 | 퓨리오사AI | Rack Interconnect Engineer | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4008775201 |
| 19 | 퓨리오사AI | Rack Interconnect Engineer (Taiwan) | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4010104201 |
| 20 | 퓨리오사AI | Rack Power Engineer | HW 시스템·보드·SI/PI·랙 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4008769201 |
| 21 | 퓨리오사AI | Rack Power Engineer (Taiwan) | HW 시스템·보드·SI/PI·랙 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4010103201 |
| 22 | 퓨리오사AI | Rack System Architect | 아키텍처(SoC/NPU/시스템) | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4008710201 |
| 23 | 퓨리오사AI | Rack System Architect (Taiwan) | 아키텍처(SoC/NPU/시스템) | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4010102201 |
| 24 | 퓨리오사AI | Rack System Program Manager | 비즈니스·경영지원·PM | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4008709201 |
| 25 | 퓨리오사AI | Rack System Program Manager (Taiwan) | 비즈니스·경영지원·PM | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4010105201 |
| 26 | 퓨리오사AI | Scale-Up Ethernet Engineer | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4009630201 |
| 27 | 퓨리오사AI | Scale-Up Ethernet Engineer (Network System Validation) | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4008681201 |
| 28 | 퓨리오사AI | Server Compatibility and Integration | QA·테스트·품질 | 명시 없음 | B | https://furiosa.ai/careers?gh_jid=4008612201 |
| 29 | 퓨리오사AI | Software Engineer, Agent System Developer | AI/ML·알고리즘 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005370201 |
| 30 | 퓨리오사AI | Software Engineer, Build Systems & Release Infrastructure | 인프라·서빙·DevOps·보안 | 3+ years |  | https://furiosa.ai/careers?gh_jid=4006986201 |
| 31 | 퓨리오사AI | Software Engineer, Compiler (AX Engineer) | 컴파일러 | 3+ years of software engineering experience |  | https://furiosa.ai/careers?gh_jid=4005376201 |
| 32 | 퓨리오사AI | Software Engineer, Compiler (Front-end) | 컴파일러 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005784201 |
| 33 | 퓨리오사AI | Software Engineer, Compiler (Middle-end) | 컴파일러 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005530201 |
| 34 | 퓨리오사AI | Software Engineer, Kernel Programming | 런타임·SDK·라이브러리·커널프로그래밍 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005375201 |
| 35 | 퓨리오사AI | Software Engineer, Kernel Programming Model | 런타임·SDK·라이브러리·커널프로그래밍 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005790201 |
| 36 | 퓨리오사AI | Software Engineer, Machine Learning Engineer (Agentic AI) | AI/ML·알고리즘 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005371201 |
| 37 | 퓨리오사AI | Software Engineer, Site Reliability Engineer | 인프라·서빙·DevOps·보안 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005786201 |
| 38 | 퓨리오사AI | Software Engineer - Test Framework and Test Case  | QA·테스트·품질 | 명시 없음 | B | https://furiosa.ai/careers?gh_jid=4008597201 |
| 39 | 퓨리오사AI | Software QA Engineer - Data Analysis and Test Operation | QA·테스트·품질 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4008598201 |
| 40 | 퓨리오사AI | Solution Architect - APAC | FAE·솔루션·애플리케이션 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005946201 |
| 41 | 퓨리오사AI | Solution Architect (Junior) | FAE·솔루션·애플리케이션 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005964201 |
| 42 | 퓨리오사AI | Solution Architect (Senior) | FAE·솔루션·애플리케이션 | 명시 없음 |  | https://furiosa.ai/careers?gh_jid=4005953201 |
| 43 | 퓨리오사AI | Systems Software Engineer, NPU Management Interface | 시스템SW·플랫폼SW | 명시 없음 | A | https://furiosa.ai/careers?gh_jid=4005792201 |
| 44 | 퓨리오사AI | Systems Software Engineer, PCIe Device Driver | 커널·디바이스 드라이버/BSP | 명시 없음 | S | https://furiosa.ai/careers?gh_jid=4005793201 |
| 45 | 퓨리오사AI | Systems Software Engineer, SoC Firmware | 펌웨어 | 명시 없음 | A | https://furiosa.ai/careers?gh_jid=4005795201 |
| 46 | 퓨리오사AI | Talent Researcher | 비즈니스·경영지원·PM | 2+ years of experience |  | https://furiosa.ai/careers?gh_jid=4008690201 |
| 47 | 리벨리온 | [스퀴즈비츠] Talent Pool | 인재풀/상시 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/245411 |
| 48 | 리벨리온 | Collective Communication Library Engineer (Software) | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | Minimum of 5 years of professional experience | B | https://rebellions.career.greetinghr.com/ko/o/197300 |
| 49 | 리벨리온 | Connectivity Part Lead - NPU / CCL, RDMA & PCIe | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 10년 이상 | S | https://rebellions.career.greetinghr.com/ko/o/246817 |
| 50 | 리벨리온 | D2D/UCIe Solution Engineer | HW 설계(RTL/IP/PD/아날로그) | 2+ years |  | https://rebellions.career.greetinghr.com/ko/o/216550 |
| 51 | 리벨리온 | Design Validation Engineer | HW 검증·실리콘 밸리데이션 | 15년 이상 |  | https://rebellions.career.greetinghr.com/ko/o/200327 |
| 52 | 리벨리온 | IP Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 3+ years of experience |  | https://rebellions.career.greetinghr.com/ko/o/200336 |
| 53 | 리벨리온 | IP Design Verification Engineer | HW 검증·실리콘 밸리데이션 | 4년 이상 |  | https://rebellions.career.greetinghr.com/ko/o/200326 |
| 54 | 리벨리온 | Linux Device Driver Engineer | 커널·디바이스 드라이버/BSP | Minimum of 5 years of experience | S | https://rebellions.career.greetinghr.com/ko/o/225672 |
| 55 | 리벨리온 | LLM Serving Ecosystem Engineer (NPU Software Stack) | 인프라·서빙·DevOps·보안 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/242375 |
| 56 | 리벨리온 | NPU Firmware Engineer (Command Processor) | 펌웨어 | 10년 이상 | A | https://rebellions.career.greetinghr.com/ko/o/232563 |
| 57 | 리벨리온 | NPU Kernel Driver Engineer | 커널·디바이스 드라이버/BSP | Minimum of 5 years of experience | S | https://rebellions.career.greetinghr.com/ko/o/209806 |
| 58 | 리벨리온 | NPU Software Engineer - Compiler | 컴파일러 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/72835 |
| 59 | 리벨리온 | NPU Software Engineer - Kernel | 런타임·SDK·라이브러리·커널프로그래밍 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/101166 |
| 60 | 리벨리온 | NPU Software Engineer - Runtime | 런타임·SDK·라이브러리·커널프로그래밍 | Over 5 years of experience |  | https://rebellions.career.greetinghr.com/ko/o/105478 |
| 61 | 리벨리온 | NPU Software Engineer - SDK | 런타임·SDK·라이브러리·커널프로그래밍 | 5+ years of relevant industry experience |  | https://rebellions.career.greetinghr.com/ko/o/72876 |
| 62 | 리벨리온 | PCIe/CXL Subsystem Architect | 아키텍처(SoC/NPU/시스템) | 5+ years of experience | A | https://rebellions.career.greetinghr.com/ko/o/245714 |
| 63 | 리벨리온 | Physical Design Engineer - Backend | HW 설계(RTL/IP/PD/아날로그) | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/200333 |
| 64 | 리벨리온 | Physical Design Engineer - Frontend | HW 설계(RTL/IP/PD/아날로그) | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/200331 |
| 65 | 리벨리온 | Physical Implementation Engineer - DFT | HW 검증·실리콘 밸리데이션 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/200332 |
| 66 | 리벨리온 | RTL Engineer | HW 설계(RTL/IP/PD/아날로그) | 6+ years of combined experience |  | https://rebellions.career.greetinghr.com/ko/o/229975 |
| 67 | 리벨리온 | Security Platform Engineer (보안 플랫폼 개발) | 인프라·서빙·DevOps·보안 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/243405 |
| 68 | 리벨리온 | Senior Global HR Manager | 비즈니스·경영지원·PM | 10+ years of hands-on HR experience |  | https://rebellions.career.greetinghr.com/ko/o/232275 |
| 69 | 리벨리온 | SoC Architect for Scale-Up and Scale-Out | 아키텍처(SoC/NPU/시스템) | 5+ years of experience |  | https://rebellions.career.greetinghr.com/ko/o/200337 |
| 70 | 리벨리온 | SoC Design Verification Engineer | HW 검증·실리콘 밸리데이션 | 7년 이상 |  | https://rebellions.career.greetinghr.com/ko/o/200325 |
| 71 | 리벨리온 | SoC Power Architecture Engineer | 아키텍처(SoC/NPU/시스템) | 5+ years of experience |  | https://rebellions.career.greetinghr.com/ko/o/200338 |
| 72 | 리벨리온 | SoC/Subsystem Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 10+ years of experience |  | https://rebellions.career.greetinghr.com/ko/o/200334 |
| 73 | 리벨리온 | SoC/Top Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 5+ years of experience |  | https://rebellions.career.greetinghr.com/ko/o/200328 |
| 74 | 리벨리온 | System Firmware Part Lead - NPU | 펌웨어 | 10년 이상 | A | https://rebellions.career.greetinghr.com/ko/o/246065 |
| 75 | 리벨리온 | System Software Architect | 시스템SW·플랫폼SW | 15 years of related experience | S | https://rebellions.career.greetinghr.com/ko/o/187240 |
| 76 | 리벨리온 | System Software Engineer - Scalable Solution | 시스템SW·플랫폼SW | Minimum of 5 years of professional experience | A | https://rebellions.career.greetinghr.com/ko/o/212348 |
| 77 | 리벨리온 | System Software Engineer - Server Solution Tools | 시스템SW·플랫폼SW | 2~6년 | A | https://rebellions.career.greetinghr.com/ko/o/161139 |
| 78 | 리벨리온 | Talent Pool (Internship) | 인재풀/상시 | 인턴 |  | https://rebellions.career.greetinghr.com/ko/o/152709 |
| 79 | 리벨리온 | Talent Pool (Non-Tech) | 인재풀/상시 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/74368 |
| 80 | 리벨리온 | Talent Pool (Tech/전문연구요원) | 인재풀/상시 | 명시 없음 |  | https://rebellions.career.greetinghr.com/ko/o/100362 |
| 81 | 딥엑스 | [SW_Entry-Level] Field Application Engineer for the Korea Market Clients | FAE·솔루션·애플리케이션 | NEW_COMER (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/244700 |
| 82 | 딥엑스 | [SW_Entry-Level] Field Application Engineer for the US Market Clients | FAE·솔루션·애플리케이션 | NEW_COMER (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/244689 |
| 83 | 딥엑스 | [SW_Entry-Level] Field Application Engineer for the Japan Market Clients | FAE·솔루션·애플리케이션 | NEW_COMER (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/243798 |
| 84 | 딥엑스 | [SW_Entry-Level] Field Application Engineer for the China Market Clients | FAE·솔루션·애플리케이션 | NEW_COMER (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/236303 |
| 85 | 딥엑스 | [HW/SW] Project Manager | 비즈니스·경영지원·PM | 경력 5~10년 (10 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/234961 |
| 86 | 딥엑스 | [Management] Compensation & Benefits Specialist (Payroll & Pension) | 비즈니스·경영지원·PM | 경력 3~7년 (7 years of hands-on experience) |  | https://deepx.career.greetinghr.com/ko/o/230079 |
| 87 | 딥엑스 | [Management] HR Planning & Operations (10~20 Years) | 비즈니스·경영지원·PM | 경력 10~20년 (10 ~ 20 years of hands-on experience) |  | https://deepx.career.greetinghr.com/ko/o/230067 |
| 88 | 딥엑스 | [Business] Japan Business Development Manager | 비즈니스·경영지원·PM | 경력 1~년 (7~12년 경력) |  | https://deepx.career.greetinghr.com/ko/o/225862 |
| 89 | 딥엑스 | [Business] Sales Leader (Taiwan Market) | 비즈니스·경영지원·PM | 경력 15~30년 (5 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/219523 |
| 90 | 딥엑스 | [Business] Sales Head in Japan | 비즈니스·경영지원·PM | 경력 1~년 (15 years) |  | https://deepx.career.greetinghr.com/ko/o/216021 |
| 91 | 딥엑스 | [HW] SoC Bus Verification Engineer | HW 검증·실리콘 밸리데이션 | 경력 3~20년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/215736 |
| 92 | 딥엑스 | [Management] Information Security & Digital Foresics (정보보안 및 디지털 포렌식(조사) 담당) | 인프라·서빙·DevOps·보안 | 경력 1~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/215567 |
| 93 | 딥엑스 | [Management] IT Administrator | 인프라·서빙·DevOps·보안 | 경력 5~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/215469 |
| 94 | 딥엑스 | [HW] NoC (Network-on-Chip) Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/209721 |
| 95 | 딥엑스 | [HW] GPU Subsystem Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (5+ years of experience) |  | https://deepx.career.greetinghr.com/ko/o/209323 |
| 96 | 딥엑스 | [HW] CPU Subsystem Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 5~30년 (5+ years of experience) |  | https://deepx.career.greetinghr.com/ko/o/209320 |
| 97 | 딥엑스 | [HW/SW] SoC Platform SW Engineer | 시스템SW·플랫폼SW | 경력 3~30년 (3 years of experience) | A | https://deepx.career.greetinghr.com/ko/o/208841 |
| 98 | 딥엑스 | [HW] SoC Design (Video Codec & Display Subsystem) | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/208838 |
| 99 | 딥엑스 | [HW] SoC Design (MIPI, ISP & DSC Subsystem) | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/208799 |
| 100 | 딥엑스 | [SW] Entry-level Engineering (Bachelor’s/Master’s/PhD/전문연구요원) | 시스템SW·플랫폼SW | 경력무관 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/208096 |
| 101 | 딥엑스 | [HW] Entry-level Engineering (Bachelor’s/Master’s/PhD/전문연구요원) | HW 설계(RTL/IP/PD/아날로그) | 경력무관 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/208052 |
| 102 | 딥엑스 | [HW] High-Speed Interface SI/PI Engineer | HW 시스템·보드·SI/PI·랙 | 경력 3~30년 (5+ years of hands-on experience) |  | https://deepx.career.greetinghr.com/ko/o/207742 |
| 103 | 딥엑스 | [HW] PHY Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (5+ years of relevant experience) |  | https://deepx.career.greetinghr.com/ko/o/207682 |
| 104 | 딥엑스 | [Production] Product Yield Enhancement & Foundry Management Engineer | 비즈니스·경영지원·PM | 경력 15~년 (10+ years of professional experience) |  | https://deepx.career.greetinghr.com/ko/o/204927 |
| 105 | 딥엑스 | [SW] Android Framework Development Engineer | 시스템SW·플랫폼SW | 경력 3~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/201433 |
| 106 | 딥엑스 | [HW] PCIE Link (Controller) Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/184881 |
| 107 | 딥엑스 | [Business] China Sales | 비즈니스·경영지원·PM | 경력 5~년 (3년 이상) |  | https://deepx.career.greetinghr.com/ko/o/174454 |
| 108 | 딥엑스 | [HW] DDR Memory Subsystem SoC Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/174453 |
| 109 | 딥엑스 | [HW] SoC Physical Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (10+ years of experience) |  | https://deepx.career.greetinghr.com/ko/o/172332 |
| 110 | 딥엑스 | [SW] System SoC SW Test Engineer | QA·테스트·품질 | 경력 5~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/171971 |
| 111 | 딥엑스 | [SW] AI Agent Intergration | AI/ML·알고리즘 | 경력 5~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/166870 |
| 112 | 딥엑스 | [HW/SW] Engineering PM | 비즈니스·경영지원·PM | 경력 10~30년 (10 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/166495 |
| 113 | 딥엑스 | [Management] Procurement Specialist | 비즈니스·경영지원·PM | 경력 2~10년 (2 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/162772 |
| 114 | 딥엑스 | [Management] Entry-Level Recruiter (6-Month Conversion Internship) | 비즈니스·경영지원·PM | NEW_COMER |  | https://deepx.career.greetinghr.com/ko/o/160226 |
| 115 | 딥엑스 | [HW] Design Verification Engineer | HW 검증·실리콘 밸리데이션 | 경력 5~30년 (5 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/153990 |
| 116 | 딥엑스 | [SW] Firmware Engineer | 펌웨어 | 경력 3~년 (3 years of experience) | A | https://deepx.career.greetinghr.com/ko/o/149064 |
| 117 | 딥엑스 | [SW] PCIe Engineer | 커널·디바이스 드라이버/BSP | 경력 2~20년 (3+ years of professional experience) | S | https://deepx.career.greetinghr.com/ko/o/148501 |
| 118 | 딥엑스 | [Global CS] Senior Field Application Engineer – Global | FAE·솔루션·애플리케이션 | 경력 5~20년 |  | https://deepx.career.greetinghr.com/ko/o/147563 |
| 119 | 딥엑스 | [SW] Linux ISP Engineer | 시스템SW·플랫폼SW | 경력 2~20년 (2+ years of relevant experience) |  | https://deepx.career.greetinghr.com/ko/o/146733 |
| 120 | 딥엑스 | [SW] Linux BSP Engineer | 커널·디바이스 드라이버/BSP | 경력 5~25년 (5~20+ years of relevant experience) | S | https://deepx.career.greetinghr.com/ko/o/146732 |
| 121 | 딥엑스 | [HW/SW] Field Application Engineer | FAE·솔루션·애플리케이션 | 경력 3~20년 (20 years of relevant experience) |  | https://deepx.career.greetinghr.com/ko/o/146372 |
| 122 | 딥엑스 | [HR] Talent Acquisition Partner (Multiple Positions) | 비즈니스·경영지원·PM | 경력 5~20년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/145822 |
| 123 | 딥엑스 | [SW_Entry-Level] Application Technology Development | AI/ML·알고리즘 | 경력무관 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/144276 |
| 124 | 딥엑스 | [SW] Application Technology Development | AI/ML·알고리즘 | 경력 3~년 (at least 3 years of relevant experience) |  | https://deepx.career.greetinghr.com/ko/o/144275 |
| 125 | 딥엑스 | [Business] Overseas Sales (North America, Europe, or Indian markets) | 비즈니스·경영지원·PM | 경력 5~년 (20 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/143912 |
| 126 | 딥엑스 | National R&D Project Manager | 비즈니스·경영지원·PM | 경력 5~년 (Minimum of 5 years of relevant work experience) |  | https://deepx.career.greetinghr.com/ko/o/132752 |
| 127 | 딥엑스 | [SW_Entry-Level] DNN Model Optimization Engineer | AI/ML·알고리즘 | 경력무관 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/122790 |
| 128 | 딥엑스 | [Business] Sales Manager (5 to 20 years of experience) | 비즈니스·경영지원·PM | 경력 5~년 (20 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/117335 |
| 129 | 딥엑스 | [HW] System HW Engineer | HW 시스템·보드·SI/PI·랙 | 경력 3~30년 (Minimum of 5 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114846 |
| 130 | 딥엑스 | [R&D] Safety Manager (ISO 26262) | QA·테스트·품질 | 경력 10~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114836 |
| 131 | 딥엑스 | [Business] Business Development | 비즈니스·경영지원·PM | 경력무관 3~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114832 |
| 132 | 딥엑스 | [SW] SQA (Software Quality Assurance) Engineer | QA·테스트·품질 | 경력 3~년 (5+ years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114818 |
| 133 | 딥엑스 | [SW] NPU Runtime SW Engineer | 런타임·SDK·라이브러리·커널프로그래밍 | 경력 3~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114815 |
| 134 | 딥엑스 | [SW] System SW Engineer | 시스템SW·플랫폼SW | 경력 3~년 (3 years of experience) | A | https://deepx.career.greetinghr.com/ko/o/114813 |
| 135 | 딥엑스 | [SW] Generative AI Engineer | AI/ML·알고리즘 | 경력무관 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114811 |
| 136 | 딥엑스 | [SW] DNN Model Optimization Engineer | AI/ML·알고리즘 | 경력무관 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114810 |
| 137 | 딥엑스 | [SW] NPU (DL) Compiler | 컴파일러 | 경력 3~년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114809 |
| 138 | 딥엑스 | [SW] DevOps Engineer | 인프라·서빙·DevOps·보안 | 경력 3~20년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114808 |
| 139 | 딥엑스 | [HW] NPU Architect | 아키텍처(SoC/NPU/시스템) | 경력 3~30년 (Over 10 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114807 |
| 140 | 딥엑스 | [HW] RTL Design Engineer (HW IP) | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114806 |
| 141 | 딥엑스 | [HW] FPGA Platform Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114805 |
| 142 | 딥엑스 | [HW] SoC ASIC Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~30년 (3 years of experience) |  | https://deepx.career.greetinghr.com/ko/o/114803 |
| 143 | 모빌린트 | Applied AI Engineer (Senior) | AI/ML·알고리즘 | 경력 5~년 (5년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/246066 |
| 144 | 모빌린트 | Deep Learning Research Engineer | AI/ML·알고리즘 | 경력 5~년 |  | https://mobilinthire.career.greetinghr.com/ko/o/69889 |
| 145 | 모빌린트 | Developer Experience Engineer (Senior) | 런타임·SDK·라이브러리·커널프로그래밍 | 경력 5~년 (5년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/246014 |
| 146 | 모빌린트 | Business Development&Sales, Korea | 비즈니스·경영지원·PM | 경력 5~년 (5년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/220263 |
| 147 | 모빌린트 | NPU Compiler Engineer | 컴파일러 | 경력무관 (2년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/67145 |
| 148 | 모빌린트 | Hardware Application  Engineer | FAE·솔루션·애플리케이션 | 경력 3~년 (3년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/133040 |
| 149 | 모빌린트 | Hardware System Design Engineer (Senior) | HW 시스템·보드·SI/PI·랙 | 경력 10~년 (4년) |  | https://mobilinthire.career.greetinghr.com/ko/o/239646 |
| 150 | 모빌린트 | NPU Core Architect | 아키텍처(SoC/NPU/시스템) | 경력 3~년 (3년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/212526 |
| 151 | 모빌린트 | FP&A Team Lead | 비즈니스·경영지원·PM | 경력 7~년 (7년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/245033 |
| 152 | 모빌린트 | R&D FP&A Specialist (국책과제 정산) | 비즈니스·경영지원·PM | 경력 3~년 (3년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/246508 |
| 153 | 모빌린트 | Technical Program Manager | 비즈니스·경영지원·PM | 경력 7~년 (7년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/231007 |
| 154 | 모빌린트 | Logistics Manager | 비즈니스·경영지원·PM | 경력 7~년 (7년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/242018 |
| 155 | 모빌린트 | NPI Program Manager | 비즈니스·경영지원·PM | 경력 7~년 (7년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/242003 |
| 156 | 모빌린트 | Quality Engineer (Test/Server) | QA·테스트·품질 | 경력 5~년 (5년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/241887 |
| 157 | 모빌린트 | Product Cybersecurity Manager | 인프라·서빙·DevOps·보안 | 경력 3~년 (3년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/246341 |
| 158 | 모빌린트 | Android System Engineer | 시스템SW·플랫폼SW | 경력 5~년 (5년 이상) | B | https://mobilinthire.career.greetinghr.com/ko/o/212524 |
| 159 | 모빌린트 | ARM Architecture Engineer | 시스템SW·플랫폼SW | 경력 5~년 (5년 이상) | A | https://mobilinthire.career.greetinghr.com/ko/o/171119 |
| 160 | 모빌린트 | NPU Field Application Engineer | FAE·솔루션·애플리케이션 | 경력 3~년 (3년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/171219 |
| 161 | 모빌린트 | Software Engineer (NPU SDK) | 런타임·SDK·라이브러리·커널프로그래밍 | 경력 3~년 (3년 이상) |  | https://mobilinthire.career.greetinghr.com/ko/o/67144 |
| 162 | 모빌린트 | Software QA Engineer | QA·테스트·품질 | NEW_COMER |  | https://mobilinthire.career.greetinghr.com/ko/o/144484 |
| 163 | 모빌린트 | AI SoC Product Architect / Product Planning | 아키텍처(SoC/NPU/시스템) | 경력무관 |  | https://mobilinthire.career.greetinghr.com/ko/o/238840 |
| 164 | 모빌린트 | Strategy Manager | 비즈니스·경영지원·PM | 경력 0~7년 |  | https://mobilinthire.career.greetinghr.com/ko/o/121467 |
| 165 | 하이퍼엑셀 | 공공사업/정부과제 전략·운영 매니저(경력) | 비즈니스·경영지원·PM | 경력 5~8년 (5~8년) |  | https://hyperaccel.career.greetinghr.com/ko/o/208827 |
| 166 | 하이퍼엑셀 | Field Application Engineer(신입/경력) | FAE·솔루션·애플리케이션 | 경력무관 |  | https://hyperaccel.career.greetinghr.com/ko/o/194647 |
| 167 | 하이퍼엑셀 | 재무/회계 담당(경력) | 비즈니스·경영지원·PM | 경력 7~15년 (7년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/247052 |
| 168 | 하이퍼엑셀 | HW System Engineer(경력) | HW 시스템·보드·SI/PI·랙 | 경력 5~15년 (5~15년) |  | https://hyperaccel.career.greetinghr.com/ko/o/190073 |
| 169 | 하이퍼엑셀 | Jr. SoC Verification(경력) | HW 검증·실리콘 밸리데이션 | 경력 4~년 (4년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/227668 |
| 170 | 하이퍼엑셀 | SoC Engineer(경력) | HW 설계(RTL/IP/PD/아날로그) | 경력 5~년 (5년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/191511 |
| 171 | 하이퍼엑셀 | Sr. High-Speed Interface SoC Engineer(경력) | HW 설계(RTL/IP/PD/아날로그) | 경력 5~년 (5년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/228654 |
| 172 | 하이퍼엑셀 | Sr. SoC Verification(경력) | HW 검증·실리콘 밸리데이션 | 경력 10~년 (10년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/196727 |
| 173 | 하이퍼엑셀 | Compiler Engineer(신입/경력) | 컴파일러 | 경력무관 |  | https://hyperaccel.career.greetinghr.com/ko/o/217305 |
| 174 | 하이퍼엑셀 | Device Driver Engineer(신입/경력) | 커널·디바이스 드라이버/BSP | 경력무관 (3년 이상) | S | https://hyperaccel.career.greetinghr.com/ko/o/216666 |
| 175 | 하이퍼엑셀 | LLMOps Engineer | 인프라·서빙·DevOps·보안 | 경력 6~12년 (6년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/246128 |
| 176 | 하이퍼엑셀 | Runtime Engineer(신입/경력) | 런타임·SDK·라이브러리·커널프로그래밍 | 경력무관 | B | https://hyperaccel.career.greetinghr.com/ko/o/210112 |
| 177 | 하이퍼엑셀 | Simulator Engineer(신입/경력) | 런타임·SDK·라이브러리·커널프로그래밍 | 경력무관 |  | https://hyperaccel.career.greetinghr.com/ko/o/226842 |
| 178 | 하이퍼엑셀 | SoC Firmware Engineer(신입/경력) | 펌웨어 | 경력무관 | A | https://hyperaccel.career.greetinghr.com/ko/o/229084 |
| 179 | 하이퍼엑셀 | Sr. Compute Library Engineer(경력) | 런타임·SDK·라이브러리·커널프로그래밍 | 경력 8~년 (8년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/243536 |
| 180 | 하이퍼엑셀 | System Software Engineer(신입/경력) | 시스템SW·플랫폼SW | 경력무관 | A | https://hyperaccel.career.greetinghr.com/ko/o/210116 |
| 181 | 하이퍼엑셀 | SCM Senior Manager (Fabless 양산 공급망) | 비즈니스·경영지원·PM | 경력 10~년 (10년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/196287 |
| 182 | 하이퍼엑셀 | Sr. Business Development(경력) | 비즈니스·경영지원·PM | 경력 10~년 (10년 이상) |  | https://hyperaccel.career.greetinghr.com/ko/o/227057 |
| 183 | 하이퍼엑셀 | Talent Pool 등록(Internship) | 인재풀/상시 | 인턴 |  | https://hyperaccel.career.greetinghr.com/ko/o/220411 |
| 184 | 하이퍼엑셀 | Talent Pool 등록(정규직/개발) | 인재풀/상시 | 명시 없음 |  | https://hyperaccel.career.greetinghr.com/ko/o/220361 |
| 185 | 망고부스트 | AI Software Engineer | AI/ML·알고리즘 | 5+ years of industry experience |  | https://mangoboost.career.greetinghr.com/ko/o/199904 |
| 186 | 망고부스트 | Cloud Platform Software Engineer(AI Infrastructure) | 인프라·서빙·DevOps·보안 | 명시 없음 | B | https://mangoboost.career.greetinghr.com/ko/o/225085 |
| 187 | 망고부스트 | Corporate Planning & Operations Manager | 비즈니스·경영지원·PM | 8+ years of experience |  | https://mangoboost.career.greetinghr.com/ko/o/246577 |
| 188 | 망고부스트 | Country Sales Lead, Indonesia (Fixed-Term Contract) | 비즈니스·경영지원·PM | 7+ years of |  | https://mangoboost.career.greetinghr.com/ko/o/239503 |
| 189 | 망고부스트 | Country Sales Lead, Japan (Fixed-Term Contract) | 비즈니스·경영지원·PM | 7+ years of |  | https://mangoboost.career.greetinghr.com/ko/o/244192 |
| 190 | 망고부스트 | Design Automation SW Engineer | 런타임·SDK·라이브러리·커널프로그래밍 | 명시 없음 |  | https://mangoboost.career.greetinghr.com/ko/o/241158 |
| 191 | 망고부스트 | Design Verification Engineer | HW 검증·실리콘 밸리데이션 | 2+ year industry experience | B | https://mangoboost.career.greetinghr.com/ko/o/110786 |
| 192 | 망고부스트 | Field Application Engineer | FAE·솔루션·애플리케이션 | 3+ years of experience |  | https://mangoboost.career.greetinghr.com/ko/o/215430 |
| 193 | 망고부스트 | Finance Analyst, Commercial Operations | 비즈니스·경영지원·PM | 6 years of experience |  | https://mangoboost.career.greetinghr.com/ko/o/246674 |
| 194 | 망고부스트 | Forward Deployed Engineer | FAE·솔루션·애플리케이션 | 5+ years of industry experience |  | https://mangoboost.career.greetinghr.com/ko/o/240268 |
| 195 | 망고부스트 | FPGA Platform Development Engineer | HW 설계(RTL/IP/PD/아날로그) | 5+ years of hands-on experience |  | https://mangoboost.career.greetinghr.com/ko/o/233151 |
| 196 | 망고부스트 | Full-Stack & Platform SW Engineer | 시스템SW·플랫폼SW | 명시 없음 |  | https://mangoboost.career.greetinghr.com/ko/o/241174 |
| 197 | 망고부스트 | Full-stack Engineer (Growth) | 인프라·서빙·DevOps·보안 | 3+ years of software development experience |  | https://mangoboost.career.greetinghr.com/ko/o/247322 |
| 198 | 망고부스트 | Infrastructure Engineer(Data Center Operations) | 인프라·서빙·DevOps·보안 | 3+ years of experience |  | https://mangoboost.career.greetinghr.com/ko/o/236376 |
| 199 | 망고부스트 | IP Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 3 years of industry experience |  | https://mangoboost.career.greetinghr.com/ko/o/110785 |
| 200 | 망고부스트 | Platform Device Driver Engineer | 커널·디바이스 드라이버/BSP | 3+ years of system software development experience | S | https://mangoboost.career.greetinghr.com/ko/o/240265 |
| 201 | 망고부스트 | Product Designer (Mango Inference) | 비즈니스·경영지원·PM | 3+ years of experience |  | https://mangoboost.career.greetinghr.com/ko/o/247187 |
| 202 | 망고부스트 | Product Marketing Manager | 비즈니스·경영지원·PM | 6+ years of experience |  | https://mangoboost.career.greetinghr.com/ko/o/232400 |
| 203 | 망고부스트 | Software Engineer - RDMA and AI Networking | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 3+ years of industry experience | S | https://mangoboost.career.greetinghr.com/ko/o/224454 |
| 204 | 망고부스트 | Software Engineer-AI Network OS(SONiC) | 인터커넥트·네트워크(RDMA/CCL/Ethernet) | 명시 없음 |  | https://mangoboost.career.greetinghr.com/ko/o/224432 |
| 205 | 망고부스트 | Strategic Sourcing Manager | 비즈니스·경영지원·PM | 7+ years of Procurement or Strategic Sourcing experience |  | https://mangoboost.career.greetinghr.com/ko/o/167185 |
| 206 | 망고부스트 | Talent Pool-Non Tech (Bellevue, San Jose) | 인재풀/상시 | 명시 없음 |  | https://mangoboost.career.greetinghr.com/ko/o/243435 |
| 207 | 망고부스트 | Talent Pool-Non Tech (Seoul) | 인재풀/상시 | 명시 없음 |  | https://mangoboost.career.greetinghr.com/ko/o/107115 |
| 208 | 망고부스트 | Talent Pool-Tech (Bellevue, Toronto) | 인재풀/상시 | 명시 없음 |  | https://mangoboost.career.greetinghr.com/ko/o/107114 |
| 209 | 망고부스트 | Talent Pool-Tech (Seoul) | 인재풀/상시 | 명시 없음 |  | https://mangoboost.career.greetinghr.com/ko/o/171945 |
| 210 | 파네시아 | Analog Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 (3년 이상) |  | https://www.panmnesia.com/careers_kr/apply/analog-design-engineer-exp/ |
| 211 | 파네시아 | Application Engineer | FAE·솔루션·애플리케이션 | 경력 (3년 이상) |  | https://www.panmnesia.com/careers_kr/apply/application-engineer-exp/ |
| 212 | 파네시아 | Digital Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 (3년 이상) |  | https://www.panmnesia.com/careers_kr/apply/digital-design-engineer-exp/ |
| 213 | 파네시아 | 하드웨어 엔지니어 | HW 시스템·보드·SI/PI·랙 | 신입 |  | https://www.panmnesia.com/careers_kr/apply/hardware-engineer-new/ |
| 214 | 파네시아 | 인사 담당자 | 비즈니스·경영지원·PM | 신입 |  | https://www.panmnesia.com/careers_kr/apply/hr-generalist-new/ |
| 215 | 파네시아 | PCB Engineer | HW 시스템·보드·SI/PI·랙 | 경력 (3년 이상) |  | https://www.panmnesia.com/careers_kr/apply/pcb-engineer-exp/ |
| 216 | 파네시아 | Physical Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 (3년 이상) |  | https://www.panmnesia.com/careers_kr/apply/physical-design-engineer-exp/ |
| 217 | 파네시아 | Product Manager | 비즈니스·경영지원·PM | 경력 (3년 이상) |  | https://www.panmnesia.com/careers_kr/apply/product-manager-exp/ |
| 218 | 파네시아 | 프로젝트 매니저 | 비즈니스·경영지원·PM | 신입 |  | https://www.panmnesia.com/careers_kr/apply/project-manager-new/ |
| 219 | 파네시아 | 전략운영 (인사·기획·법무) | 비즈니스·경영지원·PM | 신입 |  | https://www.panmnesia.com/careers_kr/apply/strategy-operation-new/ |
| 220 | 파네시아 | System Software Engineer | 시스템SW·플랫폼SW | 경력 (3년 이상) | S | https://www.panmnesia.com/careers_kr/apply/system-software-engineer-exp/ |
| 221 | 파네시아 | 시스템 소프트웨어 엔지니어 | 시스템SW·플랫폼SW | 신입 | S | https://www.panmnesia.com/careers_kr/apply/system-software-engineer-new/ |
| 222 | 파네시아 | 테크니컬 엔지니어 | FAE·솔루션·애플리케이션 | 신입 |  | https://www.panmnesia.com/careers_kr/apply/technical-engineer-new/ |
| 223 | 파네시아 | Verification Engineer | HW 검증·실리콘 밸리데이션 | 경력 (3년 이상) |  | https://www.panmnesia.com/careers_kr/apply/verification-engineer-exp/ |
| 224 | 엑시나 | [IT] IT 운영 및 정보보안 담당자 | 인프라·서빙·DevOps·보안 | 경력 5~년 (5년 이상) |  | https://xcena.career.greetinghr.com/ko/o/245212 |
| 225 | 엑시나 | [SoC] 디자인 검증 엔지니어 (SoC Design Verification Engineer) | HW 검증·실리콘 밸리데이션 | 경력 3~년 (3년 이상) |  | https://xcena.career.greetinghr.com/ko/o/110601 |
| 226 | 엑시나 | [Solutions Development] DQA Validation & HW FA Engineer | QA·테스트·품질 | 경력 7~년 (7년 이상) |  | https://xcena.career.greetinghr.com/ko/o/245888 |
| 227 | 엑시나 | [Solutions Development] Junior Product Engineer | FAE·솔루션·애플리케이션 | 경력 3~6년 (6년) | B | https://xcena.career.greetinghr.com/ko/o/246969 |
| 228 | 엑시나 | [Solutions Development] Senior Product Engineer | FAE·솔루션·애플리케이션 | 경력 7~년 (7년 이상) |  | https://xcena.career.greetinghr.com/ko/o/246963 |
| 229 | 엑시나 | [SW] CXL 보안 솔루션 엔지니어 (CXL Security Solution Engineer) | 시스템SW·플랫폼SW | 경력 5~년 (5년 이상) |  | https://xcena.career.greetinghr.com/ko/o/147043 |
| 230 | 엑시나 | [SW] Firmware Engineer – InfiniteMemory(CXL+SSD) | 펌웨어 | 경력 3~년 (3년 이상) | A | https://xcena.career.greetinghr.com/ko/o/224152 |
| 231 | 엑시나 | [SW] HW SW Co-design Architect | 아키텍처(SoC/NPU/시스템) | 경력 7~년 |  | https://xcena.career.greetinghr.com/ko/o/240539 |
| 232 | 엑시나 | [SW] KV 캐시 인프라 소프트웨어 엔지니어 (Software Engineer, KV Cache Infrastructure) | 런타임·SDK·라이브러리·커널프로그래밍 | 경력무관 |  | https://xcena.career.greetinghr.com/ko/o/224146 |
| 233 | 엑시나 | [SW] PCIe/CXL Firmware 개발 | 펌웨어 | 경력 3~년 (5년 이상) | S | https://xcena.career.greetinghr.com/ko/o/110623 |
| 234 | 엑시나 | [SW] Software Engineer, Vector Search | 런타임·SDK·라이브러리·커널프로그래밍 | 경력 3~년 (3년 이상) |  | https://xcena.career.greetinghr.com/ko/o/167324 |
| 235 | 엑시나 | [SW] System Firmware Engineer | 펌웨어 | 경력 3~년 | A | https://xcena.career.greetinghr.com/ko/o/110624 |
| 236 | 엑시나 | [SW] System Software Engineer, Device Runtime & SDK | 시스템SW·플랫폼SW | 경력 3~년 | S | https://xcena.career.greetinghr.com/ko/o/110622 |
| 237 | 엑시나 | [SW] 데이터 분석 엔진 소프트웨어 엔지니어 (Software Engineer, Data Analytics Engine) | 런타임·SDK·라이브러리·커널프로그래밍 | 경력 3~년 (2년 이상) |  | https://xcena.career.greetinghr.com/ko/o/110619 |
| 238 | 엑시나 | [SW] 소프트웨어 품질보증 엔지니어 (Software Quality Assurance Engineer) | QA·테스트·품질 | 경력 3~년 (3년 이상) | B | https://xcena.career.greetinghr.com/ko/o/161103 |
| 239 | 엑시나 | [SW] 시스템 소프트웨어 엔지니어 – 성능 분석 및 개발자 도구 (System Software Engineer, Performance & Developer Tools) | 시스템SW·플랫폼SW | 경력무관 |  | https://xcena.career.greetinghr.com/ko/o/224149 |
| 240 | 엑시나 | [SW] 컴파일러 엔지니어 (Compiler Engineer) | 컴파일러 | 경력 3~년 (3년 이상) |  | https://xcena.career.greetinghr.com/ko/o/235024 |
| 241 | 엑시나 | [SW] 테스트 자동화 및 CI/CD 엔지니어 | 인프라·서빙·DevOps·보안 | 경력 3~년 |  | https://xcena.career.greetinghr.com/ko/o/147042 |
| 242 | 엑시나 | [학/석사] Product Engineer 신입 채용 | FAE·솔루션·애플리케이션 | 2년 | B | https://xcena.career.greetinghr.com/ko/o/248134 |
| 243 | 엑시나 | [학/석사] SoC 개발 신입 채용 | HW 설계(RTL/IP/PD/아날로그) | NEW_COMER |  | https://xcena.career.greetinghr.com/ko/o/111728 |
| 244 | 엑시나 | [학/석사] SW 개발 신입 채용 | 시스템SW·플랫폼SW | NEW_COMER |  | https://xcena.career.greetinghr.com/ko/o/111727 |
| 245 | 엑시나 | HW 보드 개발 | HW 시스템·보드·SI/PI·랙 | 경력 7~년 (7년 이상) |  | https://xcena.career.greetinghr.com/ko/o/237697 |
| 246 | 엑시나 | Junior Technical Project/Product Coordinator | 비즈니스·경영지원·PM | 경력 3~5년 |  | https://xcena.career.greetinghr.com/ko/o/233340 |
| 247 | 엑시나 | Product Manager | 비즈니스·경영지원·PM | 경력 5~년 (5년 이상) |  | https://xcena.career.greetinghr.com/ko/o/147052 |
| 248 | 엑시나 | SCM (S&OP / Supply Planning) 포지션 | 비즈니스·경영지원·PM | 경력 3~년 |  | https://xcena.career.greetinghr.com/ko/o/208941 |
| 249 | 엑시나 | SoC ASIC Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~년 (5년 이상) |  | https://xcena.career.greetinghr.com/ko/o/110620 |
| 250 | 엑시나 | SoC FPGA Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 3~년 (3년 이상) |  | https://xcena.career.greetinghr.com/ko/o/110618 |
| 251 | 엑시나 | SoC 고속 인터페이스 설계 엔지니어 (SoC High Speed I/O Design Engineer) | HW 설계(RTL/IP/PD/아날로그) | 경력 3~년 (5년 이상) |  | https://xcena.career.greetinghr.com/ko/o/110621 |
| 252 | 엑시나 | SoC 설계 엔지니어 (SoC Design Engineer) | HW 설계(RTL/IP/PD/아날로그) | 경력 3~년 (3년 이상) |  | https://xcena.career.greetinghr.com/ko/o/110617 |
| 253 | 엑시나 | SoC 실리콘 검증 엔지니어 (SoC Silicon Validation Engineer) | HW 검증·실리콘 밸리데이션 | 경력 1~년 (3년 이상) |  | https://xcena.career.greetinghr.com/ko/o/205740 |
| 254 | 엑시나 | 기술 마케팅 매니저 (Technical Marketing Manager) | 비즈니스·경영지원·PM | 경력 5~년 (5년 이상) |  | https://xcena.career.greetinghr.com/ko/o/231383 |
| 255 | 엑시나 | 영업지원(Sales Operations) 담당자 | 비즈니스·경영지원·PM | 경력 2~년 (2년 이상) |  | https://xcena.career.greetinghr.com/ko/o/244441 |
| 256 | 엑시나 | 전략마케팅 (경력 1-3년) | 비즈니스·경영지원·PM | 명시 없음 |  | https://xcena.career.greetinghr.com/ko/o/201240 |
| 257 | 엑시나 | 전략마케팅 (학사 신입) | 비즈니스·경영지원·PM | 신입 |  | https://xcena.career.greetinghr.com/ko/o/201241 |
| 258 | 디노티시아 | [상시인재] People Database | 인재풀/상시 | 명시 없음 |  | https://dno.career.greetinghr.com/ko/o/198980 |
| 259 | 디노티시아 | [전문연구요원] 채용 안내 공고 | 인재풀/상시 | 명시 없음 |  | https://dno.career.greetinghr.com/ko/o/198940 |
| 260 | 디노티시아 | [AI] LLM Engineer | AI/ML·알고리즘 | 명시 없음 |  | https://dno.career.greetinghr.com/ko/o/245973 |
| 261 | 디노티시아 | [Architecture] SoC Architect | 아키텍처(SoC/NPU/시스템) | 2년 이상 |  | https://dno.career.greetinghr.com/ko/o/206229 |
| 262 | 디노티시아 | [Architecture] System Architect (Host Interface) | 아키텍처(SoC/NPU/시스템) | 5년 이상 | S | https://dno.career.greetinghr.com/ko/o/245952 |
| 263 | 디노티시아 | [Architecture] System Architect (Software) | 아키텍처(SoC/NPU/시스템) | 10년 이상 | A | https://dno.career.greetinghr.com/ko/o/242565 |
| 264 | 디노티시아 | [Business] AI Field Engineer | FAE·솔루션·애플리케이션 | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/206790 |
| 265 | 디노티시아 | [Business] AI 사업기획/개발 | 비즈니스·경영지원·PM | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/189035 |
| 266 | 디노티시아 | [Business] AI 제품전략 매니저 | 비즈니스·경영지원·PM | 3년 이상 |  | https://dno.career.greetinghr.com/ko/o/204548 |
| 267 | 디노티시아 | [Business] AI 프로젝트 매니저 (PM) | 비즈니스·경영지원·PM | 7년 이상 |  | https://dno.career.greetinghr.com/ko/o/226956 |
| 268 | 디노티시아 | [Business] Field Sales | FAE·솔루션·애플리케이션 | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/242871 |
| 269 | 디노티시아 | [Business] 글로벌 사업개발 매니저 | 비즈니스·경영지원·PM | 10년~20년 |  | https://dno.career.greetinghr.com/ko/o/228139 |
| 270 | 디노티시아 | [Business] 사업기획/개발 | 비즈니스·경영지원·PM | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/244600 |
| 271 | 디노티시아 | [Operation] 구매 | 비즈니스·경영지원·PM | 2년 이상 |  | https://dno.career.greetinghr.com/ko/o/243098 |
| 272 | 디노티시아 | [Operation] 재무 (Lead) | 비즈니스·경영지원·PM | 8~12년 |  | https://dno.career.greetinghr.com/ko/o/244118 |
| 273 | 디노티시아 | [Operation] 재무 매니저 | 비즈니스·경영지원·PM | 3~7년 |  | https://dno.career.greetinghr.com/ko/o/244119 |
| 274 | 디노티시아 | [SoC] Design Verification Engineer | HW 검증·실리콘 밸리데이션 | 3년 이상 |  | https://dno.career.greetinghr.com/ko/o/196737 |
| 275 | 디노티시아 | [SoC] SoC / RTL Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/196734 |
| 276 | 디노티시아 | [SoC] SoC Firmware Engineer | 펌웨어 | 10년 이상 | A | https://dno.career.greetinghr.com/ko/o/214982 |
| 277 | 디노티시아 | [SoC] SoC PKG / Board HW Engineer | HW 시스템·보드·SI/PI·랙 | 7년 이상 |  | https://dno.career.greetinghr.com/ko/o/203022 |
| 278 | 디노티시아 | [Strategy] 전략 (인턴) | 비즈니스·경영지원·PM | 인턴 |  | https://dno.career.greetinghr.com/ko/o/243546 |
| 279 | 디노티시아 | [SW] SDK Engineer | 런타임·SDK·라이브러리·커널프로그래밍 | 명시 없음 | B | https://dno.career.greetinghr.com/ko/o/234925 |
| 280 | 디노티시아 | [SW] Vector Library Engineer | 런타임·SDK·라이브러리·커널프로그래밍 | 명시 없음 |  | https://dno.career.greetinghr.com/ko/o/199727 |
| 281 | 디노티시아 | Information Security Manager (정보보안 매니저) | 인프라·서빙·DevOps·보안 | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/246466 |
| 282 | 디노티시아 | Infra & AI Platform Engineer | 인프라·서빙·DevOps·보안 | 2년 이상 |  | https://dno.career.greetinghr.com/ko/o/242924 |
| 283 | 디노티시아 | Penetration Test Engineer (모의해킹 엔지니어) | 인프라·서빙·DevOps·보안 | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/246467 |
| 284 | 디노티시아 | QA Engineer (Lead) | QA·테스트·품질 | 7년 이상 | B | https://dno.career.greetinghr.com/ko/o/227362 |
| 285 | 디노티시아 | R&D 프로젝트 매니저 (Junior) | 비즈니스·경영지원·PM | 5년 |  | https://dno.career.greetinghr.com/ko/o/214017 |
| 286 | 디노티시아 | R&D 프로젝트 매니저 (Senior) | 비즈니스·경영지원·PM | 5년 이상 |  | https://dno.career.greetinghr.com/ko/o/223625 |
| 287 | 오픈엣지테크놀로지 | [DRAM PHY] Senior Post-Silicon Validation Engineer | HW 검증·실리콘 밸리데이션 | 6년 이상 |  | https://openedges.careers.team/job-descriptions/4bEmpNRzDM |
| 288 | 오픈엣지테크놀로지 | [DRAM PHY] Physical Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 5년 이상 |  | https://openedges.careers.team/job-descriptions/eB8qm418Kp |
| 289 | 오픈엣지테크놀로지 | [DRAM PHY] Physical Implementation Engineer | HW 설계(RTL/IP/PD/아날로그) | 5년 이상 |  | https://openedges.careers.team/job-descriptions/xBEYMgaEgl |
| 290 | 오픈엣지테크놀로지 | [Network-on-Chip] Software Engineer | 런타임·SDK·라이브러리·커널프로그래밍 | 2년 이상 |  | https://openedges.careers.team/job-descriptions/MV0amvw0ZB |
| 291 | 오픈엣지테크놀로지 | [DRAM PHY] Senior Digital Engineer | HW 설계(RTL/IP/PD/아날로그) | 8년 이상 |  | https://openedges.careers.team/job-descriptions/bqzoojeza4 |
| 292 | 오픈엣지테크놀로지 | [DRAM PHY] Junior Digital Engineer (전문연구요원 가능) | HW 설계(RTL/IP/PD/아날로그) | 명시 없음 |  | https://openedges.careers.team/job-descriptions/pVEkqB60MB |
| 293 | 오픈엣지테크놀로지 | [DRAM PHY] Senior Analog Engineer | HW 설계(RTL/IP/PD/아날로그) | 8년 이상 |  | https://openedges.careers.team/job-descriptions/V3z2dKd8MZ |
| 294 | 오픈엣지테크놀로지 | [DRAM PHY] Junior Analog Engineer (전문연구요원 가능) | HW 설계(RTL/IP/PD/아날로그) | 2년 이상 |  | https://openedges.careers.team/job-descriptions/5M0ng1Rz6G |
| 295 | 오픈엣지테크놀로지 | [Memory Controller] RTL Design Engineer (전문연구요원 가능) | HW 설계(RTL/IP/PD/아날로그) | 2년 이상 |  | https://openedges.careers.team/job-descriptions/MV0ampl0ZB |
| 296 | 보스반도체 | SOC RTL Design Engineer | HW 설계(RTL/IP/PD/아날로그) | 경력 2~10년 (원티드 표기) (2년 이상) |  | https://www.wanted.co.kr/wd/400878 |
| 297 | 보스반도체 | 정보보호 엔지니어 | 인프라·서빙·DevOps·보안 | 경력 5~11년 (원티드 표기) (5년 이상) |  | https://www.wanted.co.kr/wd/400555 |

## 6. 재현 방법 메모

- FuriosaAI: `curl https://boards-api.greenhouse.io/v1/boards/furiosaai/jobs?content=true` → `jobs[].content`(HTML escape) 변환
- greetinghr 회사(리벨리온·딥엑스·모빌린트·하이퍼엑셀·망고부스트·엑시나·디노티시아): 목록 페이지 `__NEXT_DATA__`의 `openings` 쿼리 → 각 `/<locale>/o/<openingId>` 페이지의 `getOpeningById.openingsInfo.detail`(HTML), 포지션 메타는 `jobPositionSetting.jobPositions[]`(직군·근무지·경력·고용형태)
- 오픈엣지: 페이지 SSR 데이터의 `customerIdHash` → `https://flex.team/api-public/v2/recruiting/customers/<id>/sites/job-descriptions` 목록, `.../job-descriptions/<hash>/details`의 Lexical JSON 본문
- 파네시아: `/careers_kr/apply/` 페이지 RSC 데이터의 `href` 슬러그 14개 → 각 상세 페이지 텍스트
- 보스반도체(보조): `https://www.wanted.co.kr/api/v4/companies/34083/jobs` → `/api/v4/jobs/<id>`
