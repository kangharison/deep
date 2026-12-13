# 오픈엣지테크놀로지 (OPENEDGES) — 공개 채용 공고(JD) 전체 추출

- **출처(공식 채용 페이지)**: https://openedges.careers.team/job-descriptions
- **채용 플랫폼**: flex 채용 사이트 (flex.team public API)
- **확인 날짜**: 2026-12-13 (KST, 이 날짜에 게시 중이던 공고 전부)
- **추출 공고 수**: 9건
- **회사 한 줄 소개**: NPU IP(ENLIGHT)·DDR 메모리 컨트롤러/PHY·NoC IP 회사. 서울 역삼 + 캐나다 The Six Semi.
- **추출 방법/주의**: openedges.com/positions 가 링크한 flex 채용 사이트. 목록/상세는 flex 공개 API(api-public/v2/recruiting/customers/{id}/...)의 Lexical JSON을 마크다운으로 변환. 게시일 필드는 API에 없음(모두 상시채용 표시).
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로 옮겼다. 다만 이 회사의 여러 공고에 **글자 그대로 반복**되는 섹션(회사 소개·전형 절차·복리후생 등, 전체 공고의 40% 이상에 동일하게 등장)은 §1 공통 안내에 한 번만 싣고 각 공고에서는 생략했다. 문구가 조금이라도 다른 섹션은 각 공고에 그대로 남겼다.
- 관련 문서: [[README]] (전체 인덱스·분야 분류·관심 분야 매칭), [[tistory-career-roadmap]]

## 1. 공통 안내 (모든/다수 공고에 동일하게 반복되는 섹션)

> 아래 섹션은 7/9개 공고에 동일하게 포함됨

##### **기타 사항**

- 입사 지원 서류에 허위 사실이 발견될 경우 채용 확정 이후라도 채용이 취소될 수 있습니다.
- 성별, 보훈 대상자, 장애 여부는 채용 과정에서 어떠한 불이익도 미치지 않습니다.

> 아래 섹션은 5/9개 공고에 동일하게 포함됨

##### **채용 전형**

서류 전형 > 1차 면접 (직무 인터뷰) > 2차 면접 (리더십 인터뷰) > 처우 협의 > 최종 합격

- 서류 전형: 이력서 및 자기소개서 (자유 형식, 필수), 포트폴리오 (자유 형식, 선택)
- 전형 절차는 지원 포지션 및 필요에 따라 변경될 수 있습니다.
- 전형 일정 및 결과는 지원 시 작성하신 이메일로 개별 안내드립니다.
- 지원 시 합격 여부와 관계없이 지원 알림 메시지를 전달드립니다.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [[DRAM PHY] Senior Post-Silicon Validation Engineer](https://openedges.careers.team/job-descriptions/4bEmpNRzDM) | HW 검증·실리콘 밸리데이션 | DRAM PHY 팀 | 6년 이상 | Seoul, Korea |  |
| 2 | [[DRAM PHY] Physical Design Engineer](https://openedges.careers.team/job-descriptions/eB8qm418Kp) | HW 설계(RTL/IP/PD/아날로그) | DRAM PHY 팀 | 5년 이상 | Seoul, Korea |  |
| 3 | [[DRAM PHY] Physical Implementation Engineer](https://openedges.careers.team/job-descriptions/xBEYMgaEgl) | HW 설계(RTL/IP/PD/아날로그) | DRAM PHY 팀 | 5년 이상 | Seoul, Korea |  |
| 4 | [[Network-on-Chip] Software Engineer](https://openedges.careers.team/job-descriptions/MV0amvw0ZB) | 런타임·SDK·라이브러리·커널프로그래밍 | Network-on-Chip 팀 | 2년 이상 | Seoul, Korea |  |
| 5 | [[DRAM PHY] Senior Digital Engineer](https://openedges.careers.team/job-descriptions/bqzoojeza4) | HW 설계(RTL/IP/PD/아날로그) | DRAM PHY 팀 | 8년 이상 | Seoul, Korea |  |
| 6 | [[DRAM PHY] Junior Digital Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/pVEkqB60MB) | HW 설계(RTL/IP/PD/아날로그) | DRAM PHY 팀 | 명시 없음 | Seoul, Korea |  |
| 7 | [[DRAM PHY] Senior Analog Engineer](https://openedges.careers.team/job-descriptions/V3z2dKd8MZ) | HW 설계(RTL/IP/PD/아날로그) | DRAM PHY 팀 | 8년 이상 | Seoul, Korea |  |
| 8 | [[DRAM PHY] Junior Analog Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/5M0ng1Rz6G) | HW 설계(RTL/IP/PD/아날로그) | DRAM PHY 팀 | 2년 이상 | Seoul, Korea |  |
| 9 | [[Memory Controller] RTL Design Engineer (전문연구요원 가능)](https://openedges.careers.team/job-descriptions/MV0ampl0ZB) | HW 설계(RTL/IP/PD/아날로그) | Memory Controller 팀 | 2년 이상 | Seoul, Korea |  |

관심매칭: S = Linux 커널/PCIe·NVMe 드라이버/QEMU·SR-IOV/BSP와 직접 일치, A = 부트업·펌웨어·시스템SW로 인접, B = 검증·QA·런타임 등 진입 가능 경로. 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 [DRAM PHY] Senior Post-Silicon Validation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [DRAM PHY] Senior Post-Silicon Validation Engineer |
| 팀/조직 | DRAM PHY 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 6년 이상 / 경력 6년 이상 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 검증·실리콘 밸리데이션 |
| 공고 URL | https://openedges.careers.team/job-descriptions/4bEmpNRzDM |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [DRAM PHY] Senior Post-Silicon Validation Engineer

##### 담당 업무

- **칩 성능 검증:**DDR/LPDDR PHY 초기 구동 및 전압·온도·동작 속도에 따른 동작 특성 및 마진 측정
- **평가보드 개발:**검증용 PCB 회로 설계, 부품 선정, 배치·배선 검토 및 제작·실장 업체 협의
- **보드 초기 구동:**전원 시퀀스·클록·리셋 신호 측정 및 칩 레지스터 접근 확인
- **불량 분석 및 디버깅:**Read/Write·Training·Loopback 오류 재현, 설계팀과 협업을 통한 원인 분석 및 개선안 검증
- **시험 자동화:**계측기 제어 및 반복 측정 자동화, 측정 데이터 분석 및 평가 보고서 작성

##### 자격 요건

- **관련 직무 경력 6년 이상**
- 반도체 칩 실측 검증(Post-Silicon Validation) 또는 평가보드 개발 경험
- PCB 회로 설계 또는 배치·배선(Artwork) 검토 경험
- 오실로스코프 등 계측기를 활용한 보드 초기 구동(Bring-up) 및 불량 원인 분석 경험
- Python 등을 활용한 측정 및 시험 자동화 경험
- 해외 출장 및 여행에 결격 사유가 없는 분

##### 우대 사항

- 반도체 IP 전문기업 또는 팹리스 기업에서의 하드웨어 개발 경험
- I–V 측정, EMMI 등 IC 불량 분석 경험
- DDR/LPDDR PHY의 Vref·타이밍 마진 측정 및 Eye Diagram·Shmoo Plot 분석 경험
- 고속 다층 PCB의 임피던스·배선 길이·리턴 경로 등 신호 무결성(SI) 관련 검토 경험
- OrCAD·Allegro·Altium Designer·PADS 중 하나 이상을 활용한 보드 개발 경험
- Python·C/C++·LabVIEW 등을 활용한 계측기 제어 및 시험 자동화 환경 구축 경험
- AI 도구를 활용한 업무 자동화 및 데이터 분석 경험

※ 보훈 대상자 및 장애인은 관련 법령에 따라 우대합니다.

##### 채용 전형

서류 전형 > 1차 면접(직무 인터뷰) > 2차 면접(리더십 인터뷰) > 처우 협의 > 최종 합격

- 제출 서류: 이력서 및 경력기술서(자유 형식, 필수), 포트폴리오(자유 형식, 선택)
- 전형 절차는 지원 포지션 및 채용 진행 상황에 따라 변경될 수 있습니다.
- 지원 접수, 전형 일정 및 결과는 지원 시 기재하신 이메일을 통해 개별 안내드립니다.
- 각 전형 결과는 합격 여부와 관계없이 안내드립니다.

##### 지원서 작성 안내

- 대표 프로젝트에서 직접 수행한 칩 검증 또는 평가보드 개발 업무
- 활용 기술, 설계 도구 및 계측 장비
- 프로젝트 내 본인의 역할 및 기여도
- 측정 결과를 바탕으로 문제의 원인을 분석하고 해결한 사례
- AI를 활용한 업무 개선 사례

(업무 소요 시간 단축 또는 오류 감소 등의 개선 효과를 확인한 경험)

※ 지원서 작성 시 이전 또는 현 소속 기업의 영업비밀 및 기밀정보가 포함되지 않도록 유의해 주세요.

##### 기타 사항

- 입사 지원 서류에 허위 사실이 확인될 경우, 채용 확정 이후에도 채용이 취소될 수 있습니다.
- 채용 과정에서 성별, 장애 여부 등을 이유로 부당한 차별이나 불이익을 받지 않습니다.

### 3.2 [DRAM PHY] Physical Design Engineer

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [DRAM PHY] Physical Design Engineer |
| 팀/조직 | DRAM PHY 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 5년 이상 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 설계(RTL/IP/PD/아날로그) |
| 공고 URL | https://openedges.careers.team/job-descriptions/eB8qm418Kp |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [DRAM PHY] Senior PD Engineer

PHY팀은 Memory PHY IP를 직접 설계하고, 반도체로 제작하여 검증한 후 팹리스나 디자인 하우스에 공급하는 팀입니다.

기 개발된 LPDDR5/4, GDDR6 PHY 등을 통해 기술을 선도하고 있습니다.

Physical Design Engineer는 Floorplan부터 Placement, CTS, Routing, Physical Verification까지 Physical Layout을 완성하는 역할​을 담당합니다.

설계 전반에서 Power 및 Area를 최적화하고, Foundry의 Sign-off Rule을 충족하는 안정적인 Physical Design 구현 및 Tape-out을 목표로 합니다.

##### 담당 업무

- Floor Planning 및 Power Network Design
- Hierarchical / Flatten Flow 기반 Placement & Routing 수행
- Clock Tree Synthesis(CTS) 및 Clock Network Optimization
- DRC / LVS / ESD / DFM Violation 분석 및 Clean-up
- Timing / Congestion 개선을 위한 Manual / Auto Layout ECO 수행
- Static / Dynamic IR Drop 및 EM(Electromigration) 분석·개선
- Clock Duty / Jitter 분석 및 관리
- BUMP Assignment 및 RDL Design
- Physical Design 관련 기술 이슈 분석 및 해결
- 유관 조직과의 협업을 통한 PPA(Power, Performance, Area) Optimization 및 Tape-out 수행

##### 자격 요건

- Physical Design 분야 5년 이상의 실무 경력을 보유하신 분
- 반도체, 컴퓨터공학, 전기·전자공학 등 관련 전공 학사 이상이신 분
- Floorplan부터 Placement, CTS, Routing, Physical Verification까지 Physical Design 전체 Flow 경험을 보유하신 분
- Timing / Congestion / Power 등 Physical Design 주요 이슈에 대한 분석 및 해결 역량을 보유하신 분
- Physical Verification 및 Foundry Sign-off Flow에 대한 이해와 실무 경험을 보유하신 분
- Digital Design, Physical Implementation 등 유관 조직과 원활한 기술 협업이 가능하신 분
- 반도체 Product Development 및 Tape-out 경험을 보유하신 분
- 해외여행에 결격 사유가 없으신 분

##### 우대 사항

- Project Leading, Technical Leader 또는 조직 관리 경험을 보유하신 분
- Advanced Node(N5/N3, SF3/SF2 등) Physical Design 경험을 보유하신 분
- 대규모 SoC 또는 Complex Digital IP Physical Design 경험을 보유하신 분
- Tcl / Python 등을 활용한 Physical Design Flow 자동화 및 Script 개발 경험을 보유하신 분
- HBM, CoWoS, Fan-out 등 Advanced Packaging 관련 경험을 보유하신 분
- Samsung Foundry, TSMC 공정 경험을 보유하신 분
- 취업보호 대상자에 해당하시는 분 ※ 보훈 대상자 및 장애인 등은 관련 법령에 따라 우대합니다.

##### **채용 전형**

서류 전형 > 1차 면접 (직무 인터뷰) > 2차 면접 (리더십 인터뷰) > 처우 협의 > 최종 합격

- 서류 전형: 이력서 및 자기소개서 (자유 형식, 필수), 포트폴리오 (자유 형식, 선택)
- 전형 절차는 지원 포지션 및 필요에 따라 변경될 수 있습니다.
- 전형 일정 및 결과는 지원 시 작성하신 이메일로 개별 안내 드립니다.
- 지원 시 합격 여부와 관계없이 지원 알림 메시지를 전달 드립니다.

_생략된 공통 섹션(§1 참조): 기타 사항_

### 3.3 [DRAM PHY] Physical Implementation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [DRAM PHY] Physical Implementation Engineer |
| 팀/조직 | DRAM PHY 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 5년 이상 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 설계(RTL/IP/PD/아날로그) |
| 공고 URL | https://openedges.careers.team/job-descriptions/xBEYMgaEgl |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [DRAM PHY] Senior PI Engineer

PHY팀은 Memory PHY IP를 직접 설계하고, 반도체로 제작하여 검증한 후 팹리스나 디자인 하우스에 공급하는 팀입니다.

기 개발된 LPDDR5/4, GDDR6 PHY 등을 통해 기술을 선도하고 있습니다.

Physical Implementation Enginee는 Synthesis부터 Sign-off STA, Low Power Intent 적용, Equivalence check (LEC)까지 Implementation 과정을 담당하는 직무입니다.

Digital part와 Back-end(PD) 사이의 interface 역할을 하며, 최적의 timing 과 power구조를 확보하는 것을 목표로 합니다.

##### 담당 업무

- Logic synthesis & Optimization
- DFT: Scan insertion 및 Coverage 분석
- Constraint & STA management: SDC 작성/검증
- Multi-Corner 환경에서 STA 및 Timing ECO 수행
- Timing Violation 분석, Timing Closure 및 Timing ECO 수행
- Low Power Implementation: UPF 작성/검증 및 Power Consumption 측정/분석
- Formal Verification 및 Function ECO script 작성
- Cross-Functional Bridge: Digital part 와 Timing Feasibility 검토 및 Back-end와의 소통

##### 자격 요건

- PI 분야 5년 이상의 실무 경력을 보유하신 분
- 반도체, 컴퓨터 공학, 전기·전자공학 관련 전공 학사 이상이신 분
- Product Development 전체 Cycle 경험을 보유하신 분
- RTL/Digital Design 및 Physical Design 조직과 원활하게 협업할 수 있으신 분
- 해외여행 결격 사유가 없으신 분

##### 우대 사항

- Project Leading, Technical Leader 또는 조직 관리 경험을 보유하신 분
- SoC 또는 대규모 Digital IP Implementation 경험을 보유하신 분
- Advanced Node 공정에서 Implementation을 수행한 경험을 보유하신 분
- 복잡한 Clock 구조 및 Multi-Clock Domain 설계 경험을 보유하신 분
- Timing ECO 및 Functional ECO 자동화 경험을 보유하신 분
- Tcl, Python, Perl, Shell 등을 활용한 Script 작성 및 Flow 자동화 경험을 보유하신 분
- DFT, Physical Design 또는 Verification 업무에 대한 이해를 보유하신 분
- Samsung Foundry, TSMC 공정 경험을 보유하신 분
- 취업 보호 대상자에 해당하시는 분 ※ 보훈 대상자 및 장애인 등은 관련 법령에 따라 우대합니다.

##### **채용 전형**

서류 전형 > 1차 면접 (직무 인터뷰) > 2차 면접 (리더십 인터뷰) > 처우 협의 > 최종 합격

- 서류 전형: 이력서 및 자기소개서 (자유 형식, 필수), 포트폴리오 (자유 형식, 선택)
- 전형 절차는 지원 포지션 및 필요에 따라 변경될 수 있습니다.
- 전형 일정 및 결과는 지원 시 작성하신 이메일로 개별 안내 드립니다.
- 지원 시 합격 여부와 관계없이 지원 알림 메시지를 전달 드립니다.

_생략된 공통 섹션(§1 참조): 기타 사항_

### 3.4 [Network-on-Chip] Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [Network-on-Chip] Software Engineer |
| 팀/조직 | Network-on-Chip 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 2년 이상 / 2년 / 경력 2년 이상 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | 런타임·SDK·라이브러리·커널프로그래밍 |
| 공고 URL | https://openedges.careers.team/job-descriptions/MV0amvw0ZB |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [Network-on-Chip] Software Engineer

오픈엣지 NoC (Network-on-Chip) 팀은 SoC의 'Hub' 역할을 수행하는 On-chip Network를 설계하는 핵심 부서입니다.

최신 SoC 아키텍처에서 On-chip Network는 시스템 전반의 성능과 효율을 결정하는 가장 중요한 요소입니다. 특히 AI 활용이 급증함에 따라, GPU/NPU와 메모리 간의 대규모 데이터 이동을 책임지는 핵심 IP로서 NoC의 중요성은 날로 높아지고 있습니다.

NoC팀은 다양한 SoC 요구 사항에 맞춰 유연하게 배치되는 변형 가능한 스위치 및 네트워크 구성 요소를 개발합니다. 또한, 이를 효과적으로 연결하고 최적화하는 소프트웨어를 함께 구축합니다. 이 과정에서 AI 기반 최적화 알고리즘 및 설계/탐색 기술 연구를 통해 개발 효율화를 주도하고 있습니다.

##### **담당 업무**

대규모 SoC 환경에서 성능/전력/면적 (PPA)을 동시에 만족시키는 On-chip Interconnect Architecture를 설계하고 최적화하는 소프트웨어 솔루션을 개발합니다.

- Graph/Network Structure 최적화
  - 효율적인 데이터 경로 탐색 및 네트워크 구조 구현
- Architecture Modeling
  - Graph/Network 기반 데이터 전송 모델 및 하드웨어 성능 특성을 반영한 TLM (Transaction Level Model) 개발
- AI-Driven Design
  - Network 구조 최적화를 위한 AI 알고리즘 연구 및 AI를 활용한 NoC Toolkit/Simulation 환경 개발
- Schema-driven Development
  - 복잡한 NoC 파라미터 설정을 체계적으로 관리하는 Type-safe 데이터 스키마 및 검증 엔진 개발

##### 필요 스킬

- Programming: C, C++, Python 능숙 및 알고리즘 개발/구현 능력
- CS Fundamentals: 자료 구조 (Data Structure), 알고리즘 (Algorithm) 및 데이터 통신 원리에 대한 이해
- Optimization: 고수준 알고리즘 및 소프트웨어 최적화 기법 활용 능력
- Computer Architecture: 컴퓨터 아키텍처 및 메모리 서브시스템 (Cache, MMU, TLB 등)에 대한 이해

##### 자격 요건

- 관련 전공 석/박사 학위 소지자 또는 관련 경력 2년 이상 (전문연구요원 가능, 석사 졸업자 2년 인정)
- Domain Knowledge: EDA, ASIC/SoC 개발, 시스템 소프트웨어 (Kernel/Memory Management), 통신 네트워크 기술 중 최소 하나 이상의 분야에 대한 이해
- Communication: 기술 문서 독해 및 영어 의사 소통 능력 (구두 및 서면)
- 해외 여행에 결격 사유가 없으신 분

##### 우대 사항

- Specialization: Memory Subsystem 및 NoC 아키텍처 전문 지식과 하드웨어 구성 요소 (Cache/Memory Subsystem) 최적화 전문가
- Modeling Expertise: SystemC 또는 C/C++ (TLM 2.0)를 사용한 하드웨어 블록 동작 모델링 경험
- Modern Tech Stack: Rust, Pkl 등을 활용한 고성능 시스템 툴 개발 또는 데이터 스키마 (Schema) 설계 경험
- Standardization: IP-XACT (IEEE 1685) 등 표준 메타 데이터 기반의 자동화 도구 설계 경험
- Optimization & AI: Graph/Network Optimization 알고리즘 연구 또는 EDA Optimizer (Synthesis, P&R 등) 설계 경험
- HW/SW Collaboration: On-chip Interconnect SW 개발 또는 하드웨어 (RTL) 설계/검증 팀과의 협업 경험
- Data Analysis: Python 또는 JavaScript를 활용한 시뮬레이션 결과 데이터 시각화 경험
- 취업 보호 대상자 (보훈, 장애 등)는 관련 법령에 의거하여 우대

_생략된 공통 섹션(§1 참조): 기타 사항, 채용 전형_

### 3.5 [DRAM PHY] Senior Digital Engineer

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [DRAM PHY] Senior Digital Engineer |
| 팀/조직 | DRAM PHY 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 8년 이상 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 설계(RTL/IP/PD/아날로그) |
| 공고 URL | https://openedges.careers.team/job-descriptions/bqzoojeza4 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [DRAM PHY] Senior Digital Engineer

오픈엣지 PHY팀은 Memory PHY IP를 직접 설계하고, 반도체로 제작하여 검증한 후 팹리스나 디자인 하우스에 공급하는 팀입니다. PHY팀은 기개발된 LPDDR5/4, GDDR6 PHY 등을 통해 기술을 선도하고 있습니다. PHY는 Digital과 Analog가 만나는 접점을 포함하기 때문에 넓은 경험이 가능하고, Memory I/F 중 가장 고속으로 동작해야 하기 때문에 개발 난이도가 높은 편입니다. 하지만 진입 장벽이 높은 만큼 관련 기술을 익히면 대체 불가능한 전문가로 성장할 수 있습니다.

##### **담당 업무**

- LP6/LP5 IP 개발, 검증 및 고객 지원
- IP Packing & Release

##### 필요 스킬

- PCIe, DDR, USB, MIPI, SerDes, Ethernet 등
- High-speed Digital Interface 설계 및 검증 경험
- RTL 설계 가능자 (Verilog/System Verilog)
- Timing Closure 경험

##### 자격 요건

- 경력: 8년 이상 유관 업무 경험자
- 해외 여행에 결격 사유가 없으신 분

##### 우대 사항

- UCIe, HBM3 등 최신 인터페이스 경험
- FPGA Prototyping 경험
- PHY 협업 경험
- Silicon Bring-up/Debug 경험
- 직무 관련 양산 프로젝트 경험
- 취업 보호 대상자 (보훈, 장애 등)는 관련 법령에 의거하여 우대

_생략된 공통 섹션(§1 참조): 기타 사항, 채용 전형_

### 3.6 [DRAM PHY] Junior Digital Engineer (전문연구요원 가능)

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [DRAM PHY] Junior Digital Engineer (전문연구요원 가능) |
| 팀/조직 | DRAM PHY 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 설계(RTL/IP/PD/아날로그) |
| 공고 URL | https://openedges.careers.team/job-descriptions/pVEkqB60MB |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [DRAM PHY] Junior Digital Engineer (전문연구요원 가능)

오픈엣지 PHY팀은 Memory PHY IP를 직접 설계하고, 반도체로 제작하여 검증한 후 팹리스나 디자인 하우스에 공급하는 팀입니다. PHY팀은 기개발된 LPDDR5/4, GDDR6 PHY 등을 통해 기술을 선도하고 있습니다. PHY는 Digital과 Analog가 만나는 접점을 포함하기 때문에 넓은 경험이 가능하고, Memory I/F 중 가장 고속으로 동작해야 하기 때문에 개발 난이도가 높은 편입니다. 하지만 진입 장벽이 높은 만큼 관련 기술을 익히면 대체 불가능한 전문가로 성장할 수 있습니다.

##### **담당 업무**

- SoC Chip-top Integration
- 8nm MPW Chip-top Integration (RTL 설계/검증 지원)
- 4nm LP65 PHY Block RTL 설계 및 검증 지원

##### 필요 스킬

- System Verilog
- Synthesis, DFT, STA
- Place&Route
- Equalizer

##### 자격 요건

- 학사 이상 Digital 회로 설계 전공자
- 해외 여행에 결격 사유가 없으신 분

##### 우대 사항

- PCIe, DDR, USB, MIPI, SerDes, Ethernet 등
- High-speed Digital Interface 설계 및 검증 경험
- RTL 설계 가능자 (Verilog/System Verilog)
- Timing Closure 경험
- Scripting & Automation 능력
- 직무 관련 양산 프로젝트 경험
- 취업 보호 대상자 (보훈, 장애 등)는 관련 법령에 의거하여 우대

_생략된 공통 섹션(§1 참조): 기타 사항, 채용 전형_

### 3.7 [DRAM PHY] Senior Analog Engineer

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [DRAM PHY] Senior Analog Engineer |
| 팀/조직 | DRAM PHY 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 8년 이상 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 설계(RTL/IP/PD/아날로그) |
| 공고 URL | https://openedges.careers.team/job-descriptions/V3z2dKd8MZ |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [DRAM PHY] Senior Analog Engineer

오픈엣지 PHY팀은 Memory PHY IP를 직접 설계하고, 반도체로 제작하여 검증한 후 팹리스나 디자인 하우스에 공급하는 팀입니다. PHY팀은 기개발된 LPDDR5/4, GDDR6 PHY 등을 통해 기술을 선도하고 있습니다. PHY는 Digital과 Analog가 만나는 접점을 포함하기 때문에 넓은 경험이 가능하고, Memory I/F 중 가장 고속으로 동작해야 하기 때문에 개발 난이도가 높은 편입니다. 하지만 진입 장벽이 높은 만큼 관련 기술을 익히면 대체 불가능한 전문가로 성장할 수 있습니다.

##### **담당 업무**

- Analog PHY 설계: Memory (LPDDR5/4, GDDR6/7, NAND) PHY IP 설계
- TSMC/SF 공정 PDK Setup
- PDK에서 권장하는 Tool Setup 및 Test Run
- 공정 간 Device 특성 비교 및 동작 최대 속도 예측

##### 필요 스킬

- Spectre / Hspice 등 관련 EDA Tool 숙련자
- Cadence, Synopsys Mixed Design Tool 가능자

##### 자격 요건

- 경력: 8년 이상 해당 전문 분야 종사
- 석사 이상 Analog 설계 전공자
- Foundry PDK 구성 및 Setup 경험
- EDA Tool Environment Setup 역량
  - Cadence Virtuoso (Analog/Digital Layout 환경)
  - Synopsys Custom Compiler
  - Mentor Calibre (DRC/LVS)
- Physical Verification Rule Setup 경험
- Standard Cell / Library Setup 경험
- Scripting & Automation 능력
- 해외 여행에 결격 사유가 없으신 분

##### 우대 사항

- 최신 Node 경험 (N5/N3, SF3/SF2)
- Advanced Package PDK (CoWoS, I-Cube) 경험
- PDK QA / Version Control (Git) 운영 경험
- PDK Customization 및 Internal Kit 제작 경험
- 직무 관련 양산 프로젝트 경험 우대
- 취업 보호 대상자 (보훈, 장애 등)는 관련 법령에 의거하여 우대

##### **채용 전형**

서류 전형 > 1차 면접 (직무 인터뷰) > 2차 면접 (리더십 인터뷰) > 처우 협의 > 최종 합격

- 서류 전형: 이력서 및 자기소개서 (자유 형식, 필수), 포트폴리오 (자유 형식, 선택)
- 전형 절차는 지원 포지션 및 필요에 따라 변경될 수 있습니다.
- 전형 일정 및 결과는 지원 시 작성하신 이메일로 개별 안내드립니다.
- 지원 시 합격 여부와 관계없이 지원 알림 메시지를 전달해드립니다.

##### **기타 사항**

- 입사 지원 서류에 허위 사실이 발견될 경우, 채용 확정 이후라도 채용이 취소될 수 있습니다.
- 성별, 보훈 대상자, 장애 여부는 채용 과정에서 어떠한 불이익도 미치지 않습니다.

### 3.8 [DRAM PHY] Junior Analog Engineer (전문연구요원 가능)

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [DRAM PHY] Junior Analog Engineer (전문연구요원 가능) |
| 팀/조직 | DRAM PHY 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 2년 이상 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 설계(RTL/IP/PD/아날로그) |
| 공고 URL | https://openedges.careers.team/job-descriptions/5M0ng1Rz6G |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [DRAM PHY] Junior Analog Engineer (전문연구요원 가능)

오픈엣지 PHY팀은 Memory PHY IP를 직접 설계하고, 반도체로 제작하여 검증한 후 팹리스나 디자인 하우스에 공급하는 팀입니다. PHY팀은 기개발된 LPDDR5/4, GDDR6 PHY 등을 통해 기술을 선도하고 있습니다. PHY는 Digital과 Analog가 만나는 접점을 포함하기 때문에 넓은 경험이 가능하고, Memory I/F 중 가장 고속으로 동작해야 하기 때문에 개발 난이도가 높은 편입니다. 하지만 진입 장벽이 높은 만큼 관련 기술을 익히면 대체 불가능한 전문가로 성장할 수 있습니다.

##### **담당 업무**

- Analog PHY 설계: Memory (LPDDR5/4, GDDR6/7, NAND) PHY IP 설계
  - 고속 Transceiver, Equalizer (CTLE, DFE) 설계
  - PLL/DLL 설계
- IP Block 검증 및 EMIR 반복

##### 필요 스킬

- Spectre/Hspice 등 관련 EDA Tool 숙련도
- Cadence, Synopsys Mixed Design Tool 사용 가능

##### 자격 요건

- 경력: 2년 이상 해당 전문 분야 종사
- 학사 이상 Analog 설계 전공자
  - Analog 회로 설계 전공 석/박사 기졸업자 또는 졸업 예정자
- Analog 회로 설계 경력 및 경험 보유자
- 반도체 및 컴퓨터, 전기/전자학과 졸업자
- 해외 여행에 결격 사유가 없으신 분

##### 우대 사항

- High-speed Transceiver 양산 및 테스트 경험 (유선, 무선)
- Mixed Mode Simulation 개발 경험
- TSMC/SF 공정에서 Analog 설계 경험
- Scripting & Automation 능력
- 직무 관련 양산 프로젝트 경험
- 취업 보호 대상자 (보훈, 장애 등)는 관련 법령에 의거하여 우대

_생략된 공통 섹션(§1 참조): 기타 사항, 채용 전형_

### 3.9 [Memory Controller] RTL Design Engineer (전문연구요원 가능)

| 항목 | 내용 |
|---|---|
| 회사 | 오픈엣지테크놀로지 (OPENEDGES) |
| 포지션명 | [Memory Controller] RTL Design Engineer (전문연구요원 가능) |
| 팀/조직 | Memory Controller 팀 |
| 근무지 | Seoul, Korea |
| 경력 요건 | 본문: 2년 이상 / 2년 |
| 고용형태/접수 | 정규직 (상시채용) |
| 마감 | 상시(마감일 미표기) |
| 분야 분류 | HW 설계(RTL/IP/PD/아날로그) |
| 공고 URL | https://openedges.careers.team/job-descriptions/MV0ampl0ZB |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

오픈엣지는 인공지능 기술을 더 많은 사람이,

더 가까이에서 누릴 수 있도록 AI 엣지 컴퓨팅 반도체 IP를 개발합니다.

📍 Location: Seoul, Korea

📍 Position: [Memory Controller] RTL Design Engineer (전문연구요원 가능)

오픈엣지 Memory Controller팀에서는 SoC의 핵심인 Memory Controller IP 설계를 담당합니다. 팀원들은 DDR Memory Controller IP 설계 및 검증, IP Product에 대한 Customer Project를 담당하며, Automotive향 제품을 위한 기능 안전 관리 인증 (ISO 26262) 업무를 담당하게 됩니다.

##### **담당 업무**

- 차세대 Memory Controller 설계 및 검증
- Memory Controller Performance 분석 및 개선
- 기능 안전 관리 인증 (ISO 26262)
- Customer Project 담당 (Customization Feature 설계 및 지원)
- UVM 기반 IP 검증 환경 개발 및 검증

##### 필요 스킬

- Digital Design Concept에 대한 이해
  - Clock Domain Crossing, Low Power Design, Timing/Area Optimized Design, etc.
- Testbench development and debugging skill
- Script Language (Python or Tcl, etc.)

##### 자격 요건

- 경력: 2년 이상의 RTL 설계 경험 (Verilog or System Verilog / 전문연구요원 가능, 석사 졸업자 2년 인정)
- 해외 여행에 결격 사유가 없으신 분

##### 우대 사항

- 직무 관련 Knowledge 보유자
  - On-chip Bus Protocol: AMBA- AXI, APB, AHB
  - DDR SDRAM, DDR PHY Interface (DFI), DDR PHY
  - C/C++ Programming
- 직무 관련 Tool 경험자
  - UVM, Design Compiler, Prime Time, Lint/CDC Checker
- ISO 26262 관련 경험자
- Gem5 Tool 사용 및 Benchmark 운영 관련 경험자
- 취업 보호 대상자 (보훈, 장애 등)는 관련 법령에 의거하여 우대

_생략된 공통 섹션(§1 참조): 기타 사항, 채용 전형_
