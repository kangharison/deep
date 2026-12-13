# SpaceX (Starlink · Starshield) — AI 가속기·시스템 스택 관련 공개 JD 추출

- **출처(공식 채용 페이지)**: https://www.spacex.com/careers
- **데이터 소스**: Greenhouse 공개 API (`boards-api.greenhouse.io/v1/boards/spacex/jobs?content=true`)
- **확인 날짜**: 2026-12-13
- **본문 수록 공고**: 150건 / 본문 없이 목록만 수록: 45건 (§4)
- **회사·조직 메모**: 보드 전체 3,481건 중 xAI(Program=SpaceXSI) 383건을 뺀 3,098건이 SpaceX 몫이다. Starlink Linux 커널(슈퍼컴퓨터 네트워크 패브릭·위성 레이저 메시 OS), Starshield 임베디드 플랫폼(부트로더·커널·드라이버), 자체 ASIC/RFIC/실리콘 포토닉스가 특징. 학위 요건을 "Bachelor's 또는 2년 이상 경력"으로 대체하는 경우가 많다. 한국 근무지 없음.
- **범위·추출 방법**: Greenhouse 메타데이터 Discipline으로 1차 거르고(공급망·시설·EHS·건설·제조 기술직·영업 제외) 제목 규칙과 본문 확인으로 286건 포함 → 같은 제목·본문 95% 이상 유사한 지역 중복을 합쳐 고유 195건 → 본문 150건(커널·펌웨어·시스템SW·인터커넥트 → 성능 인프라 → 실리콘 → 검증 순) + 보드 HW 45건 §4 목록. 합친 공고는 근무지를 ";"로 이어 적었다. 제거한 공통 문구: SpaceX 설립 문단, 급여·복리후생, ITAR, EEO.
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로다. 같은 회사 공고의 40% 이상에 글자 그대로 반복되는 섹션(회사 소개·EEO·복리후생 등)만 §1에 한 번 싣고 각 공고에서는 생략했다.
- 관련 문서: [[README]] (빅테크 인덱스), 한국 NPU 회사 JD는 [[npu-company-jd/README]], 레이어별 공통 요구는 [[common-stack-requirements]]

## 1. 공통 안내 (여러 공고에 동일하게 반복되는 섹션)

반복 섹션 없음 — 각 공고 본문을 그대로 실었다.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [Embedded Software Engineer, OS/Platform (Starlink)](https://boards.greenhouse.io/spacex/jobs/8752935002?gh_jid=8752935002) | 커널·디바이스 드라이버·가상화 | Starlink Satellite Flight Software | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA | S |
| 2 | [Embedded Software Engineer, Platform (Starshield)](https://boards.greenhouse.io/spacex/jobs/8880385002?gh_jid=8880385002) | 커널·디바이스 드라이버·가상화 | Starshield Software Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | S |
| 3 | [OS/Platform Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8752620002?gh_jid=8752620002) | 커널·디바이스 드라이버·가상화 | Starlink Satellite Flight Software | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA | S |
| 4 | [Software Engineer, Linux Kernel (Starlink)](https://boards.greenhouse.io/spacex/jobs/8852114002?gh_jid=8852114002) | 커널·디바이스 드라이버·가상화 | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA; Palo Alto, CA; Bellevue, WA | S |
| 5 | [Aerospace Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8939698002?gh_jid=8939698002) | 펌웨어·부트·BSP·BMC | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree | Hawthorne, CA | A |
| 6 | [Aerospace Sr. Embedded C/C++ Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8971576002?gh_jid=8971576002) | 펌웨어·부트·BSP·BMC | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree | Hawthorne, CA | A |
| 7 | [Aerospace Sr. Flight Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8971575002?gh_jid=8971575002) | 펌웨어·부트·BSP·BMC | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree | Hawthorne, CA | A |
| 8 | [Aerospace Sr. Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8969380002?gh_jid=8969380002) | 펌웨어·부트·BSP·BMC | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree | Hawthorne, CA | A |
| 9 | [DSP Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8972562002?gh_jid=8972562002) | 펌웨어·부트·BSP·BMC | Starshield Software Engineering | Bachelor’s degree in computer science, computer engineering or electrical engineering and 1+ years of experience in digital signal processing engineering | Hawthorne, CA | A |
| 10 | [Embedded Security Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8719857002?gh_jid=8719857002) | 펌웨어·부트·BSP·BMC | Product Security - Starlink | Bachelor's degree, or 2+ years of professional experience in security software development in lieu of a degree | Redmond, WA; Hawthorne, CA; Bastrop, TX | A |
| 11 | [Embedded Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8706480002?gh_jid=8706480002) | 펌웨어·부트·BSP·BMC | Starlink Product Engineering | Bachelor’s degree in computer science, engineering, math, or a STEM discipline and 1+ years of professional experience in software engineering | Bastrop, TX | A |
| 12 | [Embedded Software Engineer, Data Center Engineering (Starmind)](https://boards.greenhouse.io/spacex/jobs/8871006002?gh_jid=8871006002) | 펌웨어·부트·BSP·BMC | Mesh Optical | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Bastrop, TX | A |
| 13 | [Embedded Software Engineer, Satellite Antenna (Starlink)](https://boards.greenhouse.io/spacex/jobs/8925605002?gh_jid=8925605002) | 펌웨어·부트·BSP·BMC | Satellite Payload Engineering | 1+ years of programming experience in embedded C or C++ or Rust (internships, collegiate clubs, and project work can apply) | Redmond, WA | A |
| 14 | [RF Silicon Software Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8856971002?gh_jid=8856971002) | 펌웨어·부트·BSP·BMC | RFIC Engineering | 1+ years of professional development experience in C, C++, or Python | Redmond, WA | A |
| 15 | [Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8642274002?gh_jid=8642274002) | 펌웨어·부트·BSP·BMC | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree | Hawthorne, CA | A |
| 16 | [Software Engineer, Embedded Software (Starlink)](https://boards.greenhouse.io/spacex/jobs/8752598002?gh_jid=8752598002) | 펌웨어·부트·BSP·BMC | Starlink Satellite Flight Software | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development | Redmond, WA | A |
| 17 | [Sr. Aerospace Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8939701002?gh_jid=8939701002) | 펌웨어·부트·BSP·BMC | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree | Hawthorne, CA | A |
| 18 | [Sr. Embedded Security Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8815806002?gh_jid=8815806002) | 펌웨어·부트·BSP·BMC | Product Security - Starlink | Bachelor's degree in computer science or another STEM discipline and 5+ years of professional experience in security software development | Redmond, WA; Palo Alto, CA; Hawthorne, CA; Bastrop, TX | A |
| 19 | [Sr. Embedded Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8716175002?gh_jid=8716175002) | 펌웨어·부트·BSP·BMC | Starlink Product Engineering | Bachelor’s degree in computer science, engineering, math, or a STEM discipline and 5+ years of professional experience in software engineering | Bastrop, TX | A |
| 20 | [Sr. RF Silicon Software Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8842894002?gh_jid=8842894002) | 펌웨어·부트·BSP·BMC | RFIC Engineering | 5+ years of professional development experience in C, C++, or Python | Redmond, WA | A |
| 21 | [Sr. Software Engineer (Starfall)](https://boards.greenhouse.io/spacex/jobs/8642277002?gh_jid=8642277002) | 펌웨어·부트·BSP·BMC | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree | Hawthorne, CA | A |
| 22 | [Sr. Wireless Firmware Engineer (Starlink Mobile)](https://boards.greenhouse.io/spacex/jobs/8965853002?gh_jid=8965853002) | 펌웨어·부트·BSP·BMC | Starlink Mobile Engineering | 5+ Years of experience with at least 1 of the following: wireless signal processing, modem systems design, wireless systems engineering, DSP (digital signal ... | Palo Alto, CA; Redmond, WA | A |
| 23 | [Wireless Firmware Engineer (Starlink Mobile)](https://boards.greenhouse.io/spacex/jobs/8965830002?gh_jid=8965830002) | 펌웨어·부트·BSP·BMC | Starlink Mobile Engineering | 1+ Years of experience with at least 1 of the following | Palo Alto, CA; Redmond, WA | A |
| 24 | [Flight Software Engineer (Starlink Mobile)](https://boards.greenhouse.io/spacex/jobs/8966270002?gh_jid=8966270002) | 시스템SW·플랫폼SW | Starlink Mobile Engineering | Bachelor's degree (연차 명시 없음) | Redmond, WA | A |
| 25 | [Flight Software Infrastructure Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8692260002?gh_jid=8692260002) | 시스템SW·플랫폼SW | Starlink Satellite Flight Software | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development | Redmond, WA | A |
| 26 | [Platform Engineer, Flight Software (Starlink)](https://boards.greenhouse.io/spacex/jobs/8692268002?gh_jid=8692268002) | 시스템SW·플랫폼SW | Starlink Satellite Flight Software | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development | Redmond, WA | A |
| 27 | [Satellite Systems Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8751097002?gh_jid=8751097002) | 시스템SW·플랫폼SW | Starlink Constellation Engineering | Bachelor’s degree in computer science, engineering, math, or science discipline and +1 years of professional experience in software development | Redmond, WA | A |
| 28 | [Software Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8605075002?gh_jid=8605075002) | 시스템SW·플랫폼SW | Starshield Software Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | A |
| 29 | [Software Engineer (Starshield) - Top Secret Clearance](https://boards.greenhouse.io/spacex/jobs/8621649002?gh_jid=8621649002) | 시스템SW·플랫폼SW | Starshield Software Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | A |
| 30 | [Software Engineer, AI Satellites (Starmind)](https://boards.greenhouse.io/spacex/jobs/8676015002?gh_jid=8676015002) | 시스템SW·플랫폼SW | Mesh Optical | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Bastrop, TX | A |
| 31 | [Software Engineer, C++ (Starlink)](https://boards.greenhouse.io/spacex/jobs/8938571002?gh_jid=8938571002) | 시스템SW·플랫폼SW | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Palo Alto, CA; Redmond, WA | A |
| 32 | [Software Engineer, Flight Software (Starlink)](https://boards.greenhouse.io/spacex/jobs/8752581002?gh_jid=8752581002) | 시스템SW·플랫폼SW | Starlink Satellite Flight Software | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development | Redmond, WA | A |
| 33 | [Software Engineer, Flight Software (Starship)](https://boards.greenhouse.io/spacex/jobs/8562284002?gh_jid=8562284002) | 시스템SW·플랫폼SW | Starship Software Engineering | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree | Starbase, TX; Cape Canaveral, FL; Hawthorne, CA | A |
| 34 | [Software Engineer, Flight Software C++ (Starshield)](https://boards.greenhouse.io/spacex/jobs/8593183002?gh_jid=8593183002) | 시스템SW·플랫폼SW | Starshield Software Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | A |
| 35 | [Software Engineer, Low Latency Computing (Starlink)](https://boards.greenhouse.io/spacex/jobs/8962756002?gh_jid=8962756002) | 시스템SW·플랫폼SW | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA; Palo Alto, CA | A |
| 36 | [Software Engineer, Satellite Systems (Starshield)](https://boards.greenhouse.io/spacex/jobs/8621508002?gh_jid=8621508002) | 시스템SW·플랫폼SW | Starshield Software Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | A |
| 37 | [Software Infrastructure Engineer, Flight Software (Starlink)](https://boards.greenhouse.io/spacex/jobs/8692270002?gh_jid=8692270002) | 시스템SW·플랫폼SW | Starlink Satellite Flight Software | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development | Redmond, WA | A |
| 38 | [Sr. Software Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8684403002?gh_jid=8684403002) | 시스템SW·플랫폼SW | Starshield Software Engineering | Bachelor's degree in computer science, engineering, math, or other STEM discipline and 5+ years of experience in software development | Hawthorne, CA | A |
| 39 | [Sr. Software Engineer, Low Latency Computing (Starlink)](https://boards.greenhouse.io/spacex/jobs/8962799002?gh_jid=8962799002) | 시스템SW·플랫폼SW | Starlink Network Engineering | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development experience | Redmond, WA; Palo Alto, CA | A |
| 40 | [Embedded Software Engineer, Laser Mesh Routing (Starlink)](https://boards.greenhouse.io/spacex/jobs/8849599002?gh_jid=8849599002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA; Palo Alto, CA; Bellevue, WA | A |
| 41 | [Network Engineer, AI Infrastructure (Starshield)](https://boards.greenhouse.io/spacex/jobs/8808150002?gh_jid=8808150002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starshield Software Engineering | Bachelor's degree, or 4+ years of professional networking experience deploying enterprise network solutions and/or cloud and web-scale networks in lieu of a ... | Hawthorne, CA; Washington, DC; Redmond, WA | A |
| 42 | [Network Software Integration Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8962680002?gh_jid=8962680002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA | A |
| 43 | [Optical Transceiver Engineer - High Speed Links, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8677827002?gh_jid=8677827002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Satellite Bus Engineering | 1+ years of hands-on laboratory or work experience in photonics, SERDES/optical DSP design, or signal integrity design (university lab, student project, or i... | Redmond, WA | A |
| 44 | [Principal Wi-Fi Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8564810002?gh_jid=8564810002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Product Engineering | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 10+ years of professional experience in software development | Palo Alto, CA | A |
| 45 | [Software Engineer (Starlink High-Throughput Networking)](https://boards.greenhouse.io/spacex/jobs/8968048002?gh_jid=8968048002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree (연차 명시 없음) | Redmond, WA | A |
| 46 | [Software Engineer, Network (C++)](https://boards.greenhouse.io/spacex/jobs/8967464002?gh_jid=8967464002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree | Palo Alto, CA | A |
| 47 | [Software Engineer, Starlink Network](https://boards.greenhouse.io/spacex/jobs/8938556002?gh_jid=8938556002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Palo Alto, CA; Redmond, WA | A |
| 48 | [Software Engineer, Supercomputer Network (Starlink)](https://boards.greenhouse.io/spacex/jobs/8852113002?gh_jid=8852113002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA; Palo Alto, CA; Bellevue, WA | A |
| 49 | [Sr. Network Engineer, AI Infrastructure (Starshield)](https://boards.greenhouse.io/spacex/jobs/8808186002?gh_jid=8808186002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starshield Software Engineering | Bachelor’s degree in a technical or engineering discipline AND 5+ years of professional networking experience deploying enterprise network solutions or cloud... | Hawthorne, CA; Washington, DC; Redmond, WA; Palo Alto, CA | A |
| 50 | [Sr. Optical Transceiver Engineer - High Speed Links, Satelites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8826314002?gh_jid=8826314002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Satellite Bus Engineering | 5+ years of hands-on laboratory or work experience in photonics, SERDES/optical DSP design, or signal integrity design (university lab, student project, or i... | Redmond, WA | A |
| 51 | [Sr. RAN Software Engineer (Starlink Mobile)](https://boards.greenhouse.io/spacex/jobs/8672784002?gh_jid=8672784002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Mobile Engineering | 5+ years of Python/C/C++ coding experience | Palo Alto, CA; Redmond, WA | A |
| 52 | [Sr. Wi-Fi Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8716120002?gh_jid=8716120002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Product Engineering | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development | Bastrop, TX; Palo Alto, CA | A |
| 53 | [Sr. Wireless Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8966213002?gh_jid=8966213002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional software engineering experience, programming with C or C++ in lieu of a degree | Palo Alto, CA; Redmond, WA | A |
| 54 | [Wi-Fi Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8715500002?gh_jid=8715500002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Product Engineering | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 1+ years of professional experience in software development | Bastrop, TX; Palo Alto, CA | A |
| 55 | [Wireless Software Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8962922002?gh_jid=8962922002) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional software engineering experience, programming with C or C++ in lieu of a degree | Palo Alto, CA; Redmond, WA | A |
| 56 | [High Performance Computing Systems Engineer (HPC)](https://boards.greenhouse.io/spacex/jobs/8942392002?gh_jid=8942392002) | ML 시스템 성능·인프라 | Vehicle Engineering Software & SI | Bachelor's degree in computer science, engineering, math, or scientific discipline and 1+ years of systems engineering experience | Hawthorne, CA | B |
| 57 | [Site Reliability Engineer (High Performance Computing)](https://boards.greenhouse.io/spacex/jobs/8831632002?gh_jid=8831632002) | ML 시스템 성능·인프라 | Vehicle Engineering Software & SI | Bachelor's degree, or 2+ years of professional experience operating production infrastructure in lieu of a degree | Hawthorne, CA | B |
| 58 | [Site Reliability Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8973113002?gh_jid=8973113002) | ML 시스템 성능·인프라 | Silicon Engineering | Bachelor's degree, or 2+ years of professional experience in system administration, high performance computing, or site reliability engineering | Redmond, WA | B |
| 59 | [Site Reliability Engineer, AI Infrastructure (Starshield)](https://boards.greenhouse.io/spacex/jobs/8807493002?gh_jid=8807493002) | ML 시스템 성능·인프라 | Starshield Software Engineering | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 1+ years of professional experience in site reliability engin... | Hawthorne, CA; Washington, DC; Redmond, WA; Palo Alto, CA | B |
| 60 | [Software Engineer, AI Infrastructure (Starshield)](https://boards.greenhouse.io/spacex/jobs/8861900002?gh_jid=8861900002) | ML 시스템 성능·인프라 | Starshield Software Engineering | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 1+ years of professional experience in site reliability engin... | Hawthorne, CA; Washington, DC; Redmond, WA; Palo Alto, CA | B |
| 61 | [Software Engineer, High Performance Computing](https://boards.greenhouse.io/spacex/jobs/8621463002?gh_jid=8621463002) | ML 시스템 성능·인프라 | Starshield Software Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | B |
| 62 | [Software Engineer, High Performance Computing (Starlink)](https://boards.greenhouse.io/spacex/jobs/8962752002?gh_jid=8962752002) | ML 시스템 성능·인프라 | Starlink Network Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) | Redmond, WA; Palo Alto, CA | B |
| 63 | [Sr. HPC Systems Engineer (High Performance Computing)](https://boards.greenhouse.io/spacex/jobs/8831610002?gh_jid=8831610002) | ML 시스템 성능·인프라 | Vehicle Engineering Software & SI | Bachelor's degree in computer science, engineering, math, or scientific discipline and 5+ years of systems engineering experience | Hawthorne, CA | B |
| 64 | [Sr. High Performance Computing (HPC) Systems Engineer](https://boards.greenhouse.io/spacex/jobs/8831452002?gh_jid=8831452002) | ML 시스템 성능·인프라 | Vehicle Engineering Software & SI | Bachelor's degree in computer science, engineering, math, or scientific discipline and 5+ years of systems engineering experience | Hawthorne, CA | B |
| 65 | [Sr. Site Reliability Engineer, AI Infrastructure (Starshield)](https://boards.greenhouse.io/spacex/jobs/8807816002?gh_jid=8807816002) | ML 시스템 성능·인프라 | Starshield Software Engineering | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience with Linux operating systems | Hawthorne, CA; Redmond, WA; Washington, DC; Palo Alto, CA | B |
| 66 | [Sr. Software Engineer, AI Infrastructure (Starshield)](https://boards.greenhouse.io/spacex/jobs/8861751002?gh_jid=8861751002) | ML 시스템 성능·인프라 | Starshield Software Engineering | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience with Linux operating systems | Redmond, WA; Hawthorne, CA; Washington, DC; Palo Alto, CA | B |
| 67 | [Sr. Software Engineer, High Performance Computing (Starlink)](https://boards.greenhouse.io/spacex/jobs/8962786002?gh_jid=8962786002) | ML 시스템 성능·인프라 | Starlink Network Engineering | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development experience | Redmond, WA; Palo Alto, CA | B |
| 68 | [Avionics Integration & Test Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8945224002?gh_jid=8945224002) | 실리콘/시스템 검증·테스트 | Starshield Production | 1+ years of design and/or hands-on manufacturing experience (internships, collegiate engineering projects such as Formula SAE, Baja SAE, etc | Hawthorne, CA | B |
| 69 | [Avionics System Engineer, HITL (Starfall)](https://boards.greenhouse.io/spacex/jobs/8748882002?gh_jid=8748882002) | 실리콘/시스템 검증·테스트 | Falcon and Dragon Avionics & Software Engineering | 1+ years of experience with hardware development or electronics test engineering via professional experience, internships, research and/or outside the classr... | Hawthorne, CA | B |
| 70 | [Avionics Test Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8815132002?gh_jid=8815132002) | 실리콘/시스템 검증·테스트 | Components Test - Starshield | 1+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience ... | Hawthorne, CA | B |
| 71 | [Avionics Test Engineer (Starship)](https://boards.greenhouse.io/spacex/jobs/8706413002?gh_jid=8706413002) | 실리콘/시스템 검증·테스트 | Components Test - Starship | 1+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience ... | Hawthorne, CA | B |
| 72 | [Avionics Test Engineer, HASS (Starshield)](https://boards.greenhouse.io/spacex/jobs/8945243002?gh_jid=8945243002) | 실리콘/시스템 검증·테스트 | Starshield Production | 1+ years of design and/or hands-on manufacturing experience (internships, collegiate engineering projects such as Formula SAE, Baja SAE, etc | Hawthorne, CA | B |
| 73 | [Development Test Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8831170002?gh_jid=8831170002) | 실리콘/시스템 검증·테스트 | Starlink Engineering Bastrop - Dev Ops | 1+ years of experience in one or more of the following: | Bastrop, TX | B |
| 74 | [Electrical Engineer, Silicon Reliability Test (Starlink)](https://boards.greenhouse.io/spacex/jobs/8701462002?gh_jid=8701462002) | 실리콘/시스템 검증·테스트 | Starlink Process Engineering | Bachelor's degree (연차 명시 없음) | Bastrop, TX | B |
| 75 | [Electrical Test Development Engineer, Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700262002?gh_jid=8700262002) | 실리콘/시스템 검증·테스트 | Starlink Product Engineering | 1+ years of experience with hardware development or electronics test engineering (internship and extracurricular experience is applicable) | Bastrop, TX | B |
| 76 | [Electrical Test Engineer, AI Satellites (Starmind)](https://boards.greenhouse.io/spacex/jobs/8857314002?gh_jid=8857314002) | 실리콘/시스템 검증·테스트 | Starmind - Compute and Payloads | 1+ years of experience with hardware development or electronics test engineering | Bastrop, TX | B |
| 77 | [Hardware Test Automation Engineer, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8945159002?gh_jid=8945159002) | 실리콘/시스템 검증·테스트 | Starlink Satellite Integration and Test | 1+ years of experience automating test systems | Redmond, WA | B |
| 78 | [Hardware Test Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8565090002?gh_jid=8565090002) | 실리콘/시스템 검증·테스트 | Starlink Satellite PCB Production Engineering | 1+ years of experience with hardware development or electronics test engineering (internship experience is acceptable) | Redmond, WA | B |
| 79 | [Integration & Test Engineer, AI Satellites (Starmind)](https://boards.greenhouse.io/spacex/jobs/8727656002?gh_jid=8727656002) | 실리콘/시스템 검증·테스트 | Starmind - Compute and Payloads | 1+ years of design and/or hands-on manufacturing experience (internships/project experience is applicable) | Bastrop, TX | B |
| 80 | [Lead Avionics Integration & Test Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8818984002?gh_jid=8818984002) | 실리콘/시스템 검증·테스트 | Starshield Production | 2+ years of professional experience in testing or hardware development | Hawthorne, CA | B |
| 81 | [Lead Avionics Test Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8788215002?gh_jid=8788215002) | 실리콘/시스템 검증·테스트 | Components Test - Starshield | 2+ years of professional design and/or hands-on manufacturing experience with aerospace vehicles/payloads, automotive, aircraft, or marine assemblies | Hawthorne, CA | B |
| 82 | [Lead Development Test Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8831263002?gh_jid=8831263002) | 실리콘/시스템 검증·테스트 | Starlink Engineering Bastrop - Dev Ops | 3+ years of hands-on design, analysis, build, and test | Bastrop, TX | B |
| 83 | [Lead Electrical Test Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8831286002?gh_jid=8831286002) | 실리콘/시스템 검증·테스트 | Starlink Engineering Bastrop - Dev Ops | 3+ years of experience in high-volume electrical or manufacturing test (ICT, flying probe, functional, or equivalent production board test) | Bastrop, TX | B |
| 84 | [Lead Software Engineer, Components Test (Starshield)](https://boards.greenhouse.io/spacex/jobs/8827702002?gh_jid=8827702002) | 실리콘/시스템 검증·테스트 | Components Test - Starshield | 5+ years of development experience in object-oriented language | Hawthorne, CA | B |
| 85 | [Principal Test Engineer, Compute Payload (Starmind)](https://boards.greenhouse.io/spacex/jobs/8905802002?gh_jid=8905802002) | 실리콘/시스템 검증·테스트 | Starmind - Test | 10+ years of experience in a manufacturing or test environment demonstrating automation control accomplishments via professional work experience, project/res... | Bastrop, TX | B |
| 86 | [RFIC Test Engineer (Starshield Silicon)](https://boards.greenhouse.io/spacex/jobs/8971801002?gh_jid=8971801002) | 실리콘/시스템 검증·테스트 | Starshield Hardware Engineering | 2+ years of research or industry experience in RF/microwave circuit design or characterization | Hawthorne, CA | B |
| 87 | [Server Hardware Systems Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8934113002?gh_jid=8934113002) | 실리콘/시스템 검증·테스트 | Starlink Site Reliability Engineering | Bachelor's degree, or 2+ years of professional experience in server hardware operations, data center operations, or site reliability engineering in lieu of a... | Palo Alto, CA; Bastrop, TX; Redmond, WA; Hawthorne, CA | B |
| 88 | [Software Development Test Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8675233002?gh_jid=8675233002) | 실리콘/시스템 검증·테스트 | Starlink Product Engineering | 1+ years of professional test experience within electrical, mechanical, and/or aerospace engineering | Bastrop, TX | B |
| 89 | [Software Engineer, Components (Starshield)](https://boards.greenhouse.io/spacex/jobs/8625617002?gh_jid=8625617002) | 실리콘/시스템 검증·테스트 | Components Test - Starshield | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | B |
| 90 | [Software Engineer, Components Test (Starshield)](https://boards.greenhouse.io/spacex/jobs/8625615002?gh_jid=8625615002) | 실리콘/시스템 검증·테스트 | Components Test - Starshield | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | B |
| 91 | [Software Engineer, Development Test (Starlink)](https://boards.greenhouse.io/spacex/jobs/8943795002?gh_jid=8943795002) | 실리콘/시스템 검증·테스트 | Starlink Satellite Integration and Test | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Redmond, WA | B |
| 92 | [Software Engineer, HITL - Top Secret Clearance](https://boards.greenhouse.io/spacex/jobs/8749210002?gh_jid=8749210002) | 실리콘/시스템 검증·테스트 | Special Programs Missions | 1+ year of experience in software development, developing applications in languages such as Python, C++, or Java | Hawthorne, CA | B |
| 93 | [Software Engineer, Hardware Test & Automation (Starlink)](https://boards.greenhouse.io/spacex/jobs/8565155002?gh_jid=8565155002) | 실리콘/시스템 검증·테스트 | Starlink Satellite PCB Production Engineering | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Redmond, WA | B |
| 94 | [Software Engineer, Hardware Test & Automation (Starshield)](https://boards.greenhouse.io/spacex/jobs/8574243002?gh_jid=8574243002) | 실리콘/시스템 검증·테스트 | Starshield Production | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree | Hawthorne, CA | B |
| 95 | [Software Engineer, Test Infrastructure (C/C++)](https://boards.greenhouse.io/spacex/jobs/8637049002?gh_jid=8637049002) | 실리콘/시스템 검증·테스트 | Falcon and Dragon Avionics & Software Engineering | Bachelor's degree, or 2+ years of professional experience building software in lieu of a degree | Hawthorne, CA | B |
| 96 | [Software Engineer, Wireless Validation (Starlink Mobile)](https://boards.greenhouse.io/spacex/jobs/8943817002?gh_jid=8943817002) | 실리콘/시스템 검증·테스트 | Starlink Mobile Engineering | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree | Palo Alto, CA | B |
| 97 | [Sr. Avionics Test Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8945292002?gh_jid=8945292002) | 실리콘/시스템 검증·테스트 | Components Test - Starshield | 5+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience ... | Hawthorne, CA | B |
| 98 | [Sr. Electrical Test Development Engineer, Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700278002?gh_jid=8700278002) | 실리콘/시스템 검증·테스트 | Starlink Product Engineering | 5+ years of experience with hardware development or electronics test engineering (internship and extracurricular experience is applicable) | Bastrop, TX | B |
| 99 | [Sr. Electrical Test Engineer, AI Satellites (Starmind)](https://boards.greenhouse.io/spacex/jobs/8930991002?gh_jid=8930991002) | 실리콘/시스템 검증·테스트 | Starmind - Compute and Payloads | 5+ years of experience with hardware development or electronics test engineering | Bastrop, TX | B |
| 100 | [Sr. Failure Analysis Engineer, Microelectronics (Starlink)](https://boards.greenhouse.io/spacex/jobs/8769926002?gh_jid=8769926002) | 실리콘/시스템 검증·테스트 | Starlink Process Engineering | 5+ years of hands-on experience in microelectronics failure analysis or materials characterization (internship experience is applicable) | Bastrop, TX | B |
| 101 | [Sr. IC Packaging Test Engineer, Silicon Technology (Starlink)](https://boards.greenhouse.io/spacex/jobs/8701719002?gh_jid=8701719002) | 실리콘/시스템 검증·테스트 | Starlink Process Engineering | 5+ years of programming experience in C/C++/Visual/Python | Bastrop, TX | B |
| 102 | [Sr. Server Hardware Systems Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8935627002?gh_jid=8935627002) | 실리콘/시스템 검증·테스트 | Starlink Site Reliability Engineering | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience in systems administration... | Palo Alto, CA; Bastrop, TX; Hawthorne, CA; Redmond, WA | B |
| 103 | [Sr. Software Engineer, Components Test (Starshield)](https://boards.greenhouse.io/spacex/jobs/8568934002?gh_jid=8568934002) | 실리콘/시스템 검증·테스트 | Components Test - Starshield | Bachelor's degree in computer science, engineering, math, or STEM discipline and 5+ years of experience in software development | Hawthorne, CA | B |
| 104 | [Sr. Software Engineer, HITL - Top Secret Clearance](https://boards.greenhouse.io/spacex/jobs/8749217002?gh_jid=8749217002) | 실리콘/시스템 검증·테스트 | Special Programs Missions | 5+ years of experience in software development, developing applications in languages such as Python, C++, or Java | Hawthorne, CA | B |
| 105 | [Test Engineer (Avionics Test Lab)](https://boards.greenhouse.io/spacex/jobs/8784692002?gh_jid=8784692002) | 실리콘/시스템 검증·테스트 | Avionics Manufacturing & Test Engineering | 1+ years of experience in a hardware and/or software testing environment | Hawthorne, CA | B |
| 106 | [Test Engineer, Avionics (Starship)](https://boards.greenhouse.io/spacex/jobs/8582141002?gh_jid=8582141002) | 실리콘/시스템 검증·테스트 | Starship Avionics Engineering | 1+ years of experience in design, manufacturing, and/or production of mechanical, electrical, or fluids systems (internship and collegiate extracurricular en... | Starbase, TX | B |
| 107 | [Test Engineer, Compute Payload (Starmind)](https://boards.greenhouse.io/spacex/jobs/8851669002?gh_jid=8851669002) | 실리콘/시스템 검증·테스트 | Starmind - Test | 1+ years of experience in a manufacturing or test environment via professional work experience, project/research-based student experience, or a combination o... | Bastrop, TX | B |
| 108 | [Sr. DSP Systems Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8700965002?gh_jid=8700965002) | 칩·시스템 아키텍처 | Silicon Engineering | 5+ years of experience in system-level modeling, digital signal processing, or RF/wireless system design | Irvine, CA; Palo Alto, CA |  |
| 109 | [ASIC Design Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8882616002?gh_jid=8882616002) | RTL·IP 설계 | Silicon Engineering | 1+ years of experience in RTL Design using SystemVerilog, Verilog or VHDL | Palo Alto, CA |  |
| 110 | [FPGA Engineer (Raptor)](https://boards.greenhouse.io/spacex/jobs/8963020002?gh_jid=8963020002) | RTL·IP 설계 | Raptor Software - Engineering | Bachelor’s degree in computer science, electrical engineering, math, or related STEM discipline and 2+ years of professional software development experience | Hawthorne, CA |  |
| 111 | [FPGA Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8868592002?gh_jid=8868592002) | RTL·IP 설계 | Starshield Software Engineering | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree | Hawthorne, CA |  |
| 112 | [FPGA/ASIC Design Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8858634002?gh_jid=8858634002) | RTL·IP 설계 | Silicon Engineering | 1+ years of experience in RTL Design using SystemVerilog, Verilog or VHDL | Irvine, CA; Redmond, WA |  |
| 113 | [Spring 2027 Silicon Engineering Internship/Co-op](https://boards.greenhouse.io/spacex/jobs/8636134002?gh_jid=8636134002) | RTL·IP 설계 | Internships | 명시 없음 | Flexible - Any SpaceX Site |  |
| 114 | [Sr. ASIC Design Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8858529002?gh_jid=8858529002) | RTL·IP 설계 | Silicon Engineering | 5+ years of experience in RTL implementation | Irvine, CA; Redmond, WA; Palo Alto, CA; Austin, TX |  |
| 115 | [Summer 2027 Silicon Engineering Internship/Co-op](https://boards.greenhouse.io/spacex/jobs/8621763002?gh_jid=8621763002) | RTL·IP 설계 | Internships | 명시 없음 | Flexible - Any SpaceX Site |  |
| 116 | [AMS Verification Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8742211002?gh_jid=8742211002) | 설계 검증(DV) | RFIC Engineering | 1+ years of research and/or industry experience in the field of integrated circuit design/verification | Redmond, WA; Irvine, CA |  |
| 117 | [Design Verification Engineer (Irvine)](https://boards.greenhouse.io/spacex/jobs/8971677002?gh_jid=8971677002) | 설계 검증(DV) | Silicon Engineering | 1+ years of experience with design verification and test bench development | Irvine, CA |  |
| 118 | [Design Verification Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8632894002?gh_jid=8632894002) | 설계 검증(DV) | Silicon Engineering | 1+ years of experience with design verification and test bench development | Redmond, WA; Austin, TX; Palo Alto, CA |  |
| 119 | [Sr. ASIC Design Verification Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8633021002?gh_jid=8633021002) | 설계 검증(DV) | Silicon Engineering | 5+ years of experience with design verification and test bench development | Irvine, CA; Redmond, WA |  |
| 120 | [Sr. Design Verification Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8973327002?gh_jid=8973327002) | 설계 검증(DV) | Silicon Engineering | 5+ years of experience with design verification and test bench development | Austin, TX; Palo Alto, CA |  |
| 121 | [Sr. Full Chip Physical Verification Engineer (Silicon)](https://boards.greenhouse.io/spacex/jobs/8967880002?gh_jid=8967880002) | 설계 검증(DV) | Silicon Engineering | 5+ years of ASIC and/or physical design flow development experience in industry | Palo Alto, CA; Austin, TX; Irvine, CA |  |
| 122 | [ASIC/SOC DFT Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8686195002?gh_jid=8686195002) | DFT·PD·아날로그/PHY | Silicon Engineering | 1+ years of professional experience working with ASICs | Palo Alto, CA; Austin, TX |  |
| 123 | [EDA Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8632982002?gh_jid=8632982002) | DFT·PD·아날로그/PHY | RFIC Engineering | 2+ years of experience in EDA/CAD support, IC design flow development, silicon design, physical verification, verification infrastructure, and/or CAD automation | Redmond, WA; Irvine, CA |  |
| 124 | [High-Speed Electro-Optical IC Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642065002?gh_jid=8642065002) | DFT·PD·아날로그/PHY | RFIC Engineering | 2+ years of photonics or electro-optical integrated circuit design | Redmond, WA; Palo Alto, CA |  |
| 125 | [Physical Design Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8795576002?gh_jid=8795576002) | DFT·PD·아날로그/PHY | Silicon Engineering | 1+ years of professional experience working on RTL2GDSII physical design and/or physical design flow development | Irvine, CA; Austin, TX; Palo Alto, CA |  |
| 126 | [Principal DFT Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8654609002?gh_jid=8654609002) | DFT·PD·아날로그/PHY | Silicon Engineering | 10+ years of experience working with ASICs | Irvine, CA; Palo Alto, CA; Austin, TX |  |
| 127 | [Principal RFIC Engineer (Starshield Silicon)](https://boards.greenhouse.io/spacex/jobs/8717631002?gh_jid=8717631002) | DFT·PD·아날로그/PHY | Starshield Hardware Engineering | 8+ years of professional RF integrated circuit experience | Hawthorne, CA; Irvine, CA |  |
| 128 | [RF Front-End Module Design Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8970010002?gh_jid=8970010002) | DFT·PD·아날로그/PHY | RFIC Engineering | 1+ years of research and/or industry experience in RF/Microwave engineering or RFIC engineering | Redmond, WA |  |
| 129 | [RF/Microwave Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642056002?gh_jid=8642056002) | DFT·PD·아날로그/PHY | RFIC Engineering | 2+ years of research and/or industry experience in RF/microwave circuit design | Redmond, WA |  |
| 130 | [RFIC Design Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642045002?gh_jid=8642045002) | DFT·PD·아날로그/PHY | RFIC Engineering | 2+ years of RF integrated circuit experience | Irvine, CA; Redmond, WA |  |
| 131 | [RFIC Layout Designer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642048002?gh_jid=8642048002) | DFT·PD·아날로그/PHY | RFIC Engineering | Bachelor’s degree in electrical or computer engineering and 1+ years of professional experience as an IC layout designer | Irvine, CA; Redmond, WA; Palo Alto, CA |  |
| 132 | [RFIC Layout Designer (Starshield Silicon)](https://boards.greenhouse.io/spacex/jobs/8633381002?gh_jid=8633381002) | DFT·PD·아날로그/PHY | Starshield Hardware Engineering | Bachelor’s degree in electrical or computer engineering or 3+ years of professional experience with integrated circuit layout design in lieu of a degree | Hawthorne, CA |  |
| 133 | [Signal Integrity Engineer - Serdes, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8698729002?gh_jid=8698729002) | DFT·PD·아날로그/PHY | Satellite Payload Engineering | 1+ years of industry experience designing circuits, electronic products, or hardware (internships, co-ops, and research/lab work can apply) | Redmond, WA; Palo Alto, CA |  |
| 134 | [Silicon Photonics Design Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642064002?gh_jid=8642064002) | DFT·PD·아날로그/PHY | RFIC Engineering | 2+ years of photonics or electro-optical integrated circuit design | Redmond, WA; Palo Alto, CA |  |
| 135 | [Sr. ASIC DFT Engineer (Silicon)](https://boards.greenhouse.io/spacex/jobs/8571283002?gh_jid=8571283002) | DFT·PD·아날로그/PHY | Silicon Engineering | 5+ years of experience in semiconductor Design For Test (DFT) engineering, post-silicon validation, and/or production testing | Palo Alto, CA; Irvine, CA; Austin, TX |  |
| 136 | [Sr. High-Speed Electro-Optical IC Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642117002?gh_jid=8642117002) | DFT·PD·아날로그/PHY | RFIC Engineering | 5+ years of photonics or electro-optical integrated circuit design | Redmond, WA; Palo Alto, CA |  |
| 137 | [Sr. IC Package Design Engineer (Silicon Engineering)](https://boards.greenhouse.io/spacex/jobs/8912180002?gh_jid=8912180002) | DFT·PD·아날로그/PHY | Silicon Engineering | 5+ years of experience with IC package design | Irvine, CA; Austin, TX |  |
| 138 | [Sr. MMIC Design Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642074002?gh_jid=8642074002) | DFT·PD·아날로그/PHY | RFIC Engineering | 5+ years of research and/or industry experience in RF/microwave circuit design | Redmond, WA |  |
| 139 | [Sr. RF Front-End Module Design Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8961321002?gh_jid=8961321002) | DFT·PD·아날로그/PHY | RFIC Engineering | 5+ years of research and/or industry experience in RF/Microwave engineering or RFIC engineering | Redmond, WA |  |
| 140 | [Sr. RF/Microwave Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642097002?gh_jid=8642097002) | DFT·PD·아날로그/PHY | RFIC Engineering | 5+ years of research and/or industry experience in RF/microwave circuit design | Redmond, WA |  |
| 141 | [Sr. RFIC Design Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642078002?gh_jid=8642078002) | DFT·PD·아날로그/PHY | RFIC Engineering | 5+ years of RF integrated circuit experience | Irvine, CA; Redmond, WA; Palo Alto, CA |  |
| 142 | [Sr. RFIC Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8567083002?gh_jid=8567083002) | DFT·PD·아날로그/PHY | Starshield Hardware Engineering | 5+ years of professional RF integrated circuit experience | Hawthorne, CA |  |
| 143 | [Sr. RFIC Layout Designer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642092002?gh_jid=8642092002) | DFT·PD·아날로그/PHY | RFIC Engineering | Bachelor’s degree in electrical or computer engineering and 5+ years of professional experience as an IC layout designer | Irvine, CA; Redmond, WA; Palo Alto, CA |  |
| 144 | [Sr. RFIC Layout Designer (Starshield Silicon)](https://boards.greenhouse.io/spacex/jobs/8633426002?gh_jid=8633426002) | DFT·PD·아날로그/PHY | Starshield Hardware Engineering | Bachelor’s degree in electrical or computer engineering or 8+ years of professional experience with integrated circuit layout design in lieu of a degree | Hawthorne, CA |  |
| 145 | [Sr. SI/PI Engineer - Serdes, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8627694002?gh_jid=8627694002) | DFT·PD·아날로그/PHY | Satellite Payload Engineering | 5+ years of industry experience designing circuits, electronic products, or hardware | Palo Alto, CA |  |
| 146 | [Sr. SOC/ASIC Physical Design Engineer (Silicon)](https://boards.greenhouse.io/spacex/jobs/8977562002?gh_jid=8977562002) | DFT·PD·아날로그/PHY | Silicon Engineering | 5+ years of ASIC and/or physical design flow development experience in industry | Austin, TX; Irvine, CA; Palo Alto, CA |  |
| 147 | [Sr. Signal Integrity Engineer - Serdes, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8627692002?gh_jid=8627692002) | DFT·PD·아날로그/PHY | Satellite Payload Engineering | 5+ years of industry experience designing circuits, electronic products, or hardware | Palo Alto, CA |  |
| 148 | [Sr. Silicon Photonics Design Engineer (RFIC Engineering)](https://boards.greenhouse.io/spacex/jobs/8642116002?gh_jid=8642116002) | DFT·PD·아날로그/PHY | RFIC Engineering | 5+ years of photonics or electro-optical integrated circuit design | Redmond, WA; Palo Alto, CA |  |
| 149 | [Electrical Test Engineering Manager](https://boards.greenhouse.io/spacex/jobs/8831208002?gh_jid=8831208002) | 엔지니어링 매니저 | Starlink Engineering Bastrop - Dev Ops | 5+ years of experience in high-volume electrical or manufacturing test (ICT, flying probe, functional, or equivalent production board test) | Bastrop, TX |  |
| 150 | [Manager, Gateway Electronics Engineering (Starlink)](https://boards.greenhouse.io/spacex/jobs/8967878002?gh_jid=8967878002) | 엔지니어링 매니저 | Starlink Product Engineering | 7+ years of professional experience with hardware design/development or electronics test engineering | Bastrop, TX |  |

관심매칭: S = 커널/드라이버/PCIe·NVMe/가상화/부트·스토리지 축과 직접 일치, A = 펌웨어·시스템SW·인터커넥트로 인접, B = 검증·런타임·성능 인프라로 진입 가능. 자동 규칙이며 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 Embedded Software Engineer, OS/Platform (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Embedded Software Engineer, OS/Platform (Starlink) |
| 팀/조직 | Starlink Satellite Flight Software |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-08-27 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8752935002?gh_jid=8752935002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8752935002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EMBEDDED SOFTWARE ENGINEER, OS/PLATFORM (STARLINK)**

At SpaceX, we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to 9M+ users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As an OS/Platform Software Engineer on the Starlink program, you will be solving challenges underpinning every aspect of the program’s growth. The areas you could have an impact on could include, but are not limited to:

- Bringing up next generation space grade silicon, including in house designed system on chip and peripherals.
- Develop software from the early stage boot loaders to business logic with an emphasis on deterministic, secure, and performant platform for all of SpaceX Linux based spacecraft and grounds-based components.
- Infrastructure and tools to enable rapid development and testing of new features for all OS/platform features.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support.

##### RESPONSIBILITIES

- Maintain and update in house branches of OSS software such as Linux, Buildroot, and u-boot.
- Support secureboot and runtime security of all Linux based satellite components.
- Maintain the spacecraft Ethernet network and connectivity.
- Develop, deploy and test spacecraft software update process.
- Support in-house System on Chip and peripheral through the life-cycle of the part.
- Support OS/Platform specific test infrastructure.
- Development and support device drivers for third party and in-house components.
- Be the first software team to receive new satellite components.
- Interface with Silicon, Electrical, and Application Software Engineers to bring hardware from prototype stage to on on-orbit operations.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in C, C++, python and/or rust.

##### PREFERRED SKILLS AND EXPERIENCE

- Linux Kernel Up streamed patches preferred.
- Knowledge of networking and Linux networking stack.
- Good knowledge of computer architecture and modern secure boot flows.
- Experience with ARM embedded systems.
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Strong skills in debugging, performance optimization, and unit testing.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.2 Embedded Software Engineer, Platform (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Embedded Software Engineer, Platform (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-10-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8880385002?gh_jid=8880385002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8880385002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EMBEDDED SOFTWARE ENGINEER, PLATFORM SOFTWARE (STARSHIELD)**

National security customers cannot wait on slow programs or fragile software. Starshield’s job is timely, reliable information delivery for the intelligence community and defense services by building robust embedded systems, flying them quickly, and iterating.

The Starshield Software team builds the software that boots, runs, and secures spacecraft and ground systems. As an Embedded Software Engineer on Starshield Platform, you will contribute across the stack that userspace applications depend on: early-stage bootloaders, Linux kernel and drivers, and any other firmware needed to reliably control CPU and FPGA hardware on Starshield vehicle nodes.

You will own that software through its full lifecycle: development, test, and on-orbit support.

##### RESPONSIBILITIES

- Maintain and update in-house branches of open-source software such as Linux, Buildroot, and U-Boot
- Design and implement platform security: secure boot, runtime integrity, and the features that keep this layer trustworthy on orbit
- Support Platform-specific test infrastructure
- Own device drivers and board-level firmware for in-house and vendor components
- Define and maintain interfaces between the platform layer and userspace / mission software
- Work with Electrical, FPGA, and application software teams to take boards from prototype through on-orbit operations

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline; OR 2+ years of professional experience in software development in lieu of a degree
- System-level development experience in C, C++, or Rust

##### PREFERRED SKILLS AND EXPERIENCE

- Experience developing in the Linux kernel
- Experience working with computer architecture and modern secure boot flows
- Experience with ARM and/or FPGA SoC embedded systems
- Experience with testing, continuous integration, build, deployment, and continuous monitoring
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.3 OS/Platform Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | OS/Platform Software Engineer (Starlink) |
| 팀/조직 | Starlink Satellite Flight Software |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-08-27 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8752620002?gh_jid=8752620002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8752620002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**OS/PLATFORM SOFTWARE ENGINEER (STARLINK)**

At SpaceX, we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to 9M+ users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As an OS/Platform Software Engineer on the Starlink program, you will be solving challenges underpinning every aspect of the program’s growth. The areas you could have an impact on could include, but are not limited to:

- Bringing up next generation space grade silicon, including in house designed system on chip and peripherals.
- Develop software from the early stage boot loaders to business logic with an emphasis on deterministic, secure, and performant platform for all of SpaceX Linux based spacecraft and grounds-based components.
- Infrastructure and tools to enable rapid development and testing of new features for all OS/platform features.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support.

##### RESPONSIBILITIES

- Maintain and update in house branches of OSS software such as Linux, Buildroot, and u-boot.
- Support secureboot and runtime security of all Linux based satellite components.
- Maintain the spacecraft Ethernet network and connectivity.
- Develop, deploy and test spacecraft software update process.
- Support in-house System on Chip and peripheral through the life-cycle of the part.
- Support OS/Platform specific test infrastructure.
- Development and support device drivers for third party and in-house components.
- Be the first software team to receive new satellite components.
- Interface with Silicon, Electrical, and Application Software Engineers to bring hardware from prototype stage to on on-orbit operations.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in C, C++, python and/or rust.

##### PREFERRED SKILLS AND EXPERIENCE

- Linux Kernel Up streamed patches preferred.
- Knowledge of networking and Linux networking stack.
- Good knowledge of computer architecture and modern secure boot flows.
- Experience with ARM embedded systems.
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Strong skills in debugging, performance optimization, and unit testing.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.4 Software Engineer, Linux Kernel (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Linux Kernel (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA; Bellevue, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-10-22 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8852114002?gh_jid=8852114002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8852114002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, LINUX KERNEL (STARLINK)**

We design, build, and operate the largest AI supercomputers in the world, from the ground up. As a member of the Platform Core team, you will be responsible for the lowest layers of the software stack on the devices setting the pace for how fast we can push the frontier of AI. Our team’s software interfaces directly with the core hardware of the supercomputer and its network fabric.

##### RESPONSIBILITIES

- Build and maintain the lean, high-reliability Linux-based operating system that underpins our supercomputer network fabric and Starlink laser mesh of satellites.
- Write (or rewrite) high-performance device drivers to extract the maximum physical capability from our network and compute hardware.
- Manage deployment, operation, and debugging of our platform in production, including:

- Rigorous resolution and root-causing of anomalies to ensure the system is constantly improving in reliability.
- Developing and constantly improving our tools for observability and configuration management.

- Collaborate with our hardware teams and external partners to design the next generation of supercomputer hardware and then bring up our OS and software stack on it.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Hands-on system programming experience in C or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Deep knowledge of the Linux kernel and its networking stack or experience with another production-grade kernel.
- Proficiency with debugging tools spanning kernel, network, and userspace (e.g., ftrace, perf, Wireshark/tcpdump, eBPF, gdb, and more).
- Experience bringing up new hardware from scratch — you have flashed bare-metal software on a microcontroller with JTAG, or bootstrapped a Linux kernel and rootfs on new hardware.
- Demonstrated track record of developing and optimizing device/peripheral drivers  ideally for high-speed interfaces, or with advanced considerations like DMA and cache coherency.
- Understanding of major peripheral hardware interface standards (Ethernet, PCIe, I2C, SPI, etc.) — you can critically review a schematic, and debug these interfaces if needed.
- Experience with product security, OS/system hardening, and secure boot schemes.

### 3.5 Aerospace Software Engineer (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Aerospace Software Engineer (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-11-12 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8939698002?gh_jid=8939698002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8939698002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AEROSPACE SOFTWARE ENGINEER (STARFALL)**

As a Software Engineer on the Starfall Engineering organization, you will design and implement software and firmware for the next generation of avionics systems at SpaceX. You will be responsible for ensuring your system behaves as expected and troubleshoot when necessary. You will have a direct impact on our ability to launch SpaceX systems frequently, safely, and reliably.

Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers. Our team is involved in designing the vehicle systems at every phase of development. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Design and deliver high-quality software and firmware for common processors and micro-controllers
- Support launch operations
- Collaborate with peers and customers
- Bring up and validate devices that communicate-to and fly-in space
- Analyze test results and bugs which require in-depth investigations
- Hands-on integration and troubleshooting of flight hardware/software systems
- Work in a dynamic environment with changing needs, requirements, and challenges

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, data science, engineering, math, physics, or scientific discipline; OR 2+ years of professional experience in writing software in lieu of a degree
- 1+ years of experience in software development with C++ or C languages

##### PREFERRED SKILLS AND EXPERIENCE

- Development experience with microcontrollers
- Strong software engineering fundamentals in C++
- Solid fundamental knowledge of computer architecture and networks
- Familiarity with NXP microcontrollers
- Commitment to high standard of software development, including adherence to software process and best practices
- Linux and bash shell scripting
- Understanding of verification methodologies
- Excellent communication & documentation skills, and ability to collaborate in multidisciplinary environments

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends when needed to meet critical deadlines

### 3.6 Aerospace Sr. Embedded C/C++ Software Engineer (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Aerospace Sr. Embedded C/C++ Software Engineer (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-12-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8971576002?gh_jid=8971576002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8971576002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AEROSPACE SR. EMBEDDED C/C++ SOFTWARE ENGINEER (STARFALL)**

As a Sr. Software Engineer on the Starfall Engineering organization, you will design and implement software and firmware for the next generation of avionics systems at SpaceX. You will be responsible for ensuring your system behaves as expected and troubleshoot when necessary. You will have a direct impact on our ability to launch SpaceX systems frequently, safely, and reliably.

Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers. Our team is involved in designing the vehicle systems at every phase of development. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Design and deliver high-quality software and firmware for common processors and micro-controllers
- Support launch operations
- Collaborate with peers and customers
- Bring up and validate devices that communicate-to and fly-in space
- Analyze test results and bugs which require in-depth investigations
- Hands-on integration and troubleshooting of flight hardware/software systems
- Work in a dynamic environment with changing needs, requirements, and challenges

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, data science, engineering, math, physics, or scientific discipline; OR 2+ years of professional experience in writing software in lieu of a degree
- 5+ years of experience in software development with C++ or C languages

##### PREFERRED SKILLS AND EXPERIENCE

- Development experience with microcontrollers
- Strong software engineering fundamentals in C++
- Solid fundamental knowledge of computer architecture and networks
- Familiarity with NXP microcontrollers
- Commitment to high standard of software development, including adherence to software process and best practices
- Linux and bash shell scripting
- Understanding of verification methodologies
- Excellent communication & documentation skills, and ability to collaborate in multidisciplinary environments

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends when needed to meet critical deadlines

### 3.7 Aerospace Sr. Flight Software Engineer (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Aerospace Sr. Flight Software Engineer (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-12-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8971575002?gh_jid=8971575002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8971575002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AEROSPACE SR. FLIGHT SOFTWARE ENGINEER (STARFALL)**

As a Sr. Software Engineer on the Starfall Engineering organization, you will design and implement software and firmware for the next generation of avionics systems at SpaceX. You will be responsible for ensuring your system behaves as expected and troubleshoot when necessary. You will have a direct impact on our ability to launch SpaceX systems frequently, safely, and reliably.

Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers. Our team is involved in designing the vehicle systems at every phase of development. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Design and deliver high-quality software and firmware for common processors and micro-controllers
- Support launch operations
- Collaborate with peers and customers
- Bring up and validate devices that communicate-to and fly-in space
- Analyze test results and bugs which require in-depth investigations
- Hands-on integration and troubleshooting of flight hardware/software systems
- Work in a dynamic environment with changing needs, requirements, and challenges

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, data science, engineering, math, physics, or scientific discipline; OR 2+ years of professional experience in writing software in lieu of a degree
- 5+ years of experience in software development with C++ or C languages

##### PREFERRED SKILLS AND EXPERIENCE

- Development experience with microcontrollers
- Strong software engineering fundamentals in C++
- Solid fundamental knowledge of computer architecture and networks
- Familiarity with NXP microcontrollers
- Commitment to high standard of software development, including adherence to software process and best practices
- Linux and bash shell scripting
- Understanding of verification methodologies
- Excellent communication & documentation skills, and ability to collaborate in multidisciplinary environments

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends when needed to meet critical deadlines

### 3.8 Aerospace Sr. Software Engineer (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Aerospace Sr. Software Engineer (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-12-02 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8969380002?gh_jid=8969380002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8969380002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AEROSPACE SR. SOFTWARE ENGINEER (STARFALL)**

As a Sr. Software Engineer on the Starfall Engineering organization, you will design and implement software and firmware for the next generation of avionics systems at SpaceX. You will be responsible for ensuring your system behaves as expected and troubleshoot when necessary. You will have a direct impact on our ability to launch SpaceX systems frequently, safely, and reliably.

Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers. Our team is involved in designing the vehicle systems at every phase of development. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Design and deliver high-quality software and firmware for common processors and micro-controllers
- Support launch operations
- Collaborate with peers and customers
- Bring up and validate devices that communicate-to and fly-in space
- Analyze test results and bugs which require in-depth investigations
- Hands-on integration and troubleshooting of flight hardware/software systems
- Work in a dynamic environment with changing needs, requirements, and challenges

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, data science, engineering, math, physics, or scientific discipline; OR 2+ years of professional experience in writing software in lieu of a degree
- 5+ years of experience in software development with C++ or C languages

##### PREFERRED SKILLS AND EXPERIENCE

- Development experience with microcontrollers
- Strong software engineering fundamentals in C++
- Solid fundamental knowledge of computer architecture and networks
- Familiarity with NXP microcontrollers
- Commitment to high standard of software development, including adherence to software process and best practices
- Linux and bash shell scripting
- Understanding of verification methodologies
- Excellent communication & documentation skills, and ability to collaborate in multidisciplinary environments

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends when needed to meet critical deadlines

### 3.9 DSP Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | DSP Engineer (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor’s degree in computer science, computer engineering or electrical engineering and 1+ years of experience in digital signal processing engineering |
| 고용형태 | Regular |
| 게시일 | 2026-12-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8972562002?gh_jid=8972562002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8972562002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**DSP ENGINEER (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

As a DSP engineer on the Starshield satellite team, you will be a part of a mission to provide global connectivity to the US government including immediate access to critical intelligence and national security data anywhere it is needed. You will work with a team of RF engineers, software engineers, hardware engineers, and end users to design and build systems for proliferated sensing in low earth orbit. You will work in a highly collaborative and fast-paced environment, where we are exploring unsolved problems and applying the SpaceX mindset of iterating rapidly to go from design and demo to operational capability at lightning pace.

##### RESPONSIBILITIES

- Drive program-level decisions on firmware and software designs
- Research novel solutions for large-scale RF communications and sensing systems
- Design, implement, and test high performant algorithms for on-orbit and ground-based digital signal processing
- Develop new software/FPGA based modems for new waveforms
- Work in close collaboration with FPGA, RF/antenna, and software engineers to design and validate RF sensing and communication systems across the processing stack
- Perform on-orbit demonstrations and testing

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, computer engineering or electrical engineering and 1+ years of experience in digital signal processing engineering; or 3+ years of professional digital signal processing engineering experience in lieu of a degree
- 1+ years of experience in system-level modeling and/or digital signal processing

##### PREFERRED SKILLS AND EXPERIENCE

- Developed and deployed DSP software that has been used in real-world applications and projects
- Knowledge of modulation techniques such as FSK, PSK, LFM, OFDM and/or modern communications standards and protocols
- Experience with debugging, performance optimization and unit testing
- Ability to work effectively and creatively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.10 Embedded Security Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Embedded Security Engineer (Starlink) |
| 팀/조직 | Product Security - Starlink |
| 근무지 | Redmond, WA; Hawthorne, CA; Bastrop, TX |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in security software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-08-17 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8719857002?gh_jid=8719857002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8719857002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EMBEDDED SECURITY ENGINEER (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and serves millions of users worldwide. We design, build, and operate all parts of the system – thousands of satellites and all of the space-ground infrastructure necessary for a constellation of that size. As we scale the constellation to hundreds of thousands of satellites, and become a foundation of global connectivity both on earth (and in space), we are looking for excellent engineers to help us build secure, defensible systems from the ground up.

In this role, you will influence the security of software across our space and terrestrial systems. Ideally, you have notable skills in one or more of the following:

- Applied cryptography
- Network security
- Operating system security
- Secure/Authenticated boot
- Incident response and adversary detection
- Vulnerability research
- Software Engineering

##### RESPONSIBILITIES

- Design and build security infrastructure for Starlink, including cryptographic services and other security-critical services
- Develop security features for Starlink systems, including our router, dish, gateways, and satellites
- Design security into factory processes and provide network services in support of this
- Maintain existing production systems and improve security posture via both direct implementation and recommendations to other teams
- Build prototypes and help identify, design, and test security improvements
- Further our mission of providing secure and reliable Internet to underserved communities

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science or another STEM discipline; OR 2+ years of professional experience in security software development in lieu of a degree
- Experience with one or more software development languages (i.e. Python, C++, Golang)
- Experience designing and implementing security solutions for operating systems, distributed systems, or other enterprise/large-scale infrastructure

##### PREFERRED SKILLS AND EXPERIENCE

- Experience contributing security improvements to complex systems
- Experience working with special purpose security hardware such as Trusted Platform Modules (TPMs) and Hardware Security Modules (HSMs)
- Fundamental understanding of network protocols; including the TCP/IP stack as well as UDP based protocols
- Experienced in navigating large, complex, interactive systems
- Flexibility, communicating clearly, and establishing and maintaining productive working relationships with other engineering teams
- Excellent communication skills, both written and verbal
- Ability to work both independently and in a team
- Demonstrated ability to deal with ambiguity and to learn new technologies quickly
- Advanced degree in a technical or engineering discipline

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.11 Embedded Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Embedded Software Engineer (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or a STEM discipline and 1+ years of professional experience in software engineering |
| 고용형태 | Regular |
| 게시일 | 2026-08-31 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8706480002?gh_jid=8706480002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8706480002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EMBEDDED SOFTWARE ENGINEER (STARLINK)**

Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions users worldwide. We design, build, manufacture, and operate all parts of the system including thousands of satellites, hundreds of gateways, and millions of customer kits. Our customers currently include teachers in the most remote parts of the Amazon, researchers in Antarctica, digital nomads who travel via RV, emergency responders, commercial airlines, cruise lines, and residential users who live in more rural or developing areas. While users can get online within minutes almost anywhere in the world, we’ve only begun to scratch the surface of Starlink’s potential. We are looking for best-in-class engineers to help maximize Starlink’s utility for individuals, communities, and businesses. Below are just some of the focus areas for software teams on Starlink:

- Develop software running on custom hardware that is deployed to millions of devices around the world
- Create infrastructure and tools for rapid and reliable deployment of our code to our customers no matter where they are
- Write software for Starlink’s custom phased array and modem silicon
- Radically improve the user experience of satellite internet
- Develop a telemetry system that scales to millions of devices with trillions of data points
- Build robust systems that are resistant to adversarial attacks

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support.

##### RESPONSIBILITIES

- Design and implement highly available, fault-tolerant consumer devices and gateways that operate for long periods of time with minimal maintenance for millions of users
- Participate in architecture, design, and code reviews
- Develop prototypes to prove out key design concepts and quantify technical constraints
- Work with the Starlink factory to manufacture devices in-house
- Write quality Linux based software for common processors and microcontrollers (e.g. ARM, RISC V, etc.)
- Develop systems that allow for test execution across multiple environments such as virtualized hardware or real hardware-in-the-loop simulations
- Invent new tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or a STEM discipline and 1+ years of professional experience in software engineering; OR 3+ years of professional experience in software engineering in lieu of a degree
- Development experience in C, C++, Golang, Python, or Rust
- Experience with embedded or low level systems development

##### PREFERRED SKILLS AND EXPERIENCE

- Developed, debugged, and deployed software that has been used in real world embedded devices
- Creative approach to problem solving, exceptional analytical skills, and engineering fundamentals
- Solid fundamental knowledge of networking protocols (TCP/IP etc.), electronics, math, physics, and radio frequency
- Strong skills in debugging, performance optimization, and testing
- Experience with security issues associated with distributed systems and internet services

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.12 Embedded Software Engineer, Data Center Engineering (Starmind)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Embedded Software Engineer, Data Center Engineering (Starmind) |
| 팀/조직 | Mesh Optical |
| 근무지 | Bastrop, TX |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-10-06 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8871006002?gh_jid=8871006002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8871006002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EMBEDDED SOFTWARE ENGINEER, DATA CENTER ENGINEERING (STARMIND)**

The Data Center Engineering team designs training and inference compute clusters from first principles, pushing thermal, electrical, and optical systems to the limit of physics. We operate as a highly cross disciplinary team comprised of mechanical, electrical, optical, and software engineers, all working to maximize the efficiency, reliability, and deployment speed of terrestrial computing to serve rapidly scaling demand.

As an Embedded Software Engineer on our team, you will design, validate, and ship code that reliably and autonomously manages hundreds of thousands of coherently connected GPUs. Your software will span the entire hardware stack from individual firmware ICs up through cluster aggregation networking, ensuring our compute fabric operates at peak efficiency and gracefully handles various fault conditions. To empirically define the limit of physics in our computing hardware, you will also work closely with mechanical, electrical, and optical engineers to develop automated hardware test environments for thermal, radiation, and power testing.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software designed to run on compute tray host systems, baseboard management controllers, network switches, and peripheral rack hardware.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including hardware-in-the-loop regression testbeds and in-field testing.
- Deploy reliable software, test execution, and data analysis as part of a continuous integration and release system.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in C, C++, or assembly.
- Experience with application development and distributed systems architecture in a Linux environment.

##### PREFERRED SKILLS AND EXPERIENCE

- Strong first-principles problem-solving skills and a focus on designing bug-free, maintainable software;
- Strong professional experience writing C, C++ or assembly in a production environment.
- Developed, debugged and deployed software that has been used in real world hardware applications/projects, especially those for high performance computing infrastructure.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with networking protocols (UDP, TCP/IP, etc.) and distributed systems.
- Experience in security issues associated with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines
- Ability to travel to up to 30% to support on-site testing at data center facilities

### 3.13 Embedded Software Engineer, Satellite Antenna (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Embedded Software Engineer, Satellite Antenna (Starlink) |
| 팀/조직 | Satellite Payload Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 1+ years of programming experience in embedded C or C++ or Rust (internships, collegiate clubs, and project work can apply) |
| 고용형태 | Regular |
| 게시일 | 2026-11-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8925605002?gh_jid=8925605002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8925605002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EMBEDDED SOFTWARE ENGINEER, SATELLITE ANTENNA (STARLINK)**

Starlink is SpaceX’s unprecedented satellite constellation designed to deliver high-speed broadband internet to underserved and remote areas around the world. By deploying thousands of satellites in low Earth orbit (LEO), we’ve created a global network that bridges the digital divide, enabling reliable connectivity for homes, business, vessels, aircraft, and more.

As a member of the Antenna Software team, you’ll own software for bring-up, characterization, and operation of advanced phased array systems. You’ll drive features at every layer of the stack, from embedded software running on microcontrollers in custom beamforming ASICs, to characterizing antennas in anechoic chambers, to defining the RF test required to produce hundreds of phased arrays per month, to building tools to analyze the on-orbit performance of our fleet of thousands of satellites serving millions of users.

Prior RF experience is not a requirement to be successful here – we’re looking for ambitious engineers who thrive when they’re diving deep on challenging, interdisciplinary problems.

##### RESPONSIBILITIES

- Develop embedded software for custom modem and beamformer silicon ASICs that form the foundation of Starlink’s phased array antennas
- Write flight-critical software to ensure intended operation of the antenna throughout the lifecycle of the satellite
- Collaborate with phased array antenna engineers to build and implement new techniques to measure antennas as part of our CI/CD process
- Analyze on-orbit performance data and investigate methods to improve performance and debug issues
- Drive production RF test features to verify hardware in the factory while maintaining a rapid rate of production
- Design and build automated measurement systems to characterize phased arrays radiating at 10-20GHz
- Provide software engineering expertise and mission-critical support to the broader Payload Engineering organization

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, computer engineering, or electrical engineering
- 1+ years of programming experience in embedded C or C++ or Rust (internships, collegiate clubs, and project work can apply)

##### PREFERRED SKILLS AND EXPERIENCE

- Experience and understanding of RF fundamentals and/or communications theory
- Familiarity with radio-related lab measurement equipment and techniques such as spectrum analyzers, network analyzers, and signal generators.
- Experience with phased array antenna systems
- Ability to work in a fast-paced, autonomously driven, and demanding start-up atmosphere
- Excellent written and verbal communication skills

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.14 RF Silicon Software Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | RF Silicon Software Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 1+ years of professional development experience in C, C++, or Python |
| 고용형태 | Regular |
| 게시일 | 2026-09-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8856971002?gh_jid=8856971002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8856971002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**RF SILICON SOFTWARE ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink and Starlink Mobile. Starlink is the world’s most advanced broadband internet system, and the world’s largest satellite constellation, providing fast, reliable internet to millions of users worldwide. The Starlink Mobile network expands Starlink’s vision by providing global cellular connectivity from space.

We design, build, test, and operate all parts of the system – thousands of satellites, the backhaul gateways on the ground, the user terminals that allow customers to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated and technically excellent RF Silicon Software Engineer to bring new silicon to life by creating the low-level software infrastructure that Starlink’s satellites, ground infrastructure, and user terminals will use to drive the custom RF silicon. The ideal candidate will have real-world experience in areas that span the hardware and embedded software boundary. You will be part of a multidisciplinary team with “extreme ownership”, focused on solving challenging problems related to the silicon used in all terrestrial/space-based elements of a high-performance wireless digital communication system.

##### RESPONSIBILITIES

- Bring up new RF silicon as the first engineer to power up chips for the very first time
- Design and build modular, reusable production-ready software driver libraries for low-level silicon control with special attention to timing, throughput, performance, and simplicity
- Design and build hardware test platforms (hardware-in-the-loop/HTIL/HIL), create automated integration and regression tests, and validate silicon driver software on physical hardware or FPGA emulators
- Support software integration into multiple project-specific flight software teams such as satellite phased-arrays and user terminal production

##### BASIC QUALIFICATIONS

- Bachelor’s degree in an engineering discipline, mathematics or physics
- 1+ years of professional development experience in C, C++, or Python

##### PREFERRED SKILLS AND EXPERIENCE

- Professional experience developing, debugging, and deploying software that has been used in real-world applications or projects
- Solid engineering fundamentals and knowledge of basic electronics, math, physics, and RF communication systems
- Strong skills in debugging, performance optimization, and unit testing
- Creative approach to problem-solving and exceptional analytical skills
- Hands-on experience troubleshooting embedded software using common lab equipment such as power supplies, logic analyzers, and oscilloscopes
- Familiarity reading schematics and PCB layouts
- Familiarity with FPGA design, HDLs (SystemVerilog, etc) and low-level register access
- Excellent communication skills, both written and verbal
- Ability to work effectively in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed to meet critical milestones

### 3.15 Software Engineer (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-20 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642274002?gh_jid=8642274002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642274002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER (STARFALL)**

As a Software Engineer on the Starfall Engineering organization, you will design and implement software and firmware for the next generation of avionics systems at SpaceX. You will be responsible for ensuring your system behaves as expected and troubleshoot when necessary. You will have a direct impact on our ability to launch SpaceX systems frequently, safely, and reliably.

Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers. Our team is involved in designing the vehicle systems at every phase of development. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Design and deliver high-quality software and firmware for common processors and micro-controllers
- Support launch operations
- Collaborate with peers and customers
- Bring up and validate devices that communicate-to and fly-in space
- Analyze test results and bugs which require in-depth investigations
- Hands-on integration and troubleshooting of flight hardware/software systems
- Work in a dynamic environment with changing needs, requirements, and challenges

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, data science, engineering, math, physics, or scientific discipline; OR 2+ years of professional experience in writing software in lieu of a degree
- 1+ years of experience in software development with C++ or C languages

##### PREFERRED SKILLS AND EXPERIENCE

- Development experience with microcontrollers
- Strong software engineering fundamentals in C++
- Solid fundamental knowledge of computer architecture and networks
- Familiarity with NXP microcontrollers
- Commitment to high standard of software development, including adherence to software process and best practices
- Linux and bash shell scripting
- Understanding of verification methodologies
- Excellent communication & documentation skills, and ability to collaborate in multidisciplinary environments

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends when needed to meet critical deadlines

### 3.16 Software Engineer, Embedded Software (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Embedded Software (Starlink) |
| 팀/조직 | Starlink Satellite Flight Software |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-26 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8752598002?gh_jid=8752598002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8752598002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, EMBEDDED SOFTWARE** **(STARLINK)**

As an embedded engineer on the Starlink flight software team, you will design, develop and test software that is used to control SpaceX flight and ground systems. You will be responsible for both components that fly on robotic vehicles in space, and the ground systems that orchestrate the world’s largest satellite constellation. You will engage with other SpaceX software and hardware engineers to discover the needs of the mission and code highly reliable software that turns the mission into a reality. You will be responsible for the complete life cycle of the software you create, from development to testing to operation during a continuous mission.

Aerospace experience is not required to be successful here – rather, we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on an ambitious and inspiring mission.

##### RESPONSIBILITIES

- Develop highly reliable autonomous software systems, and the full suite of testing needed to ensure their resilience, fault tolerance, and correctness
- Design software for both vehicles flying in space, and the ground systems that support them
- Build prototypes and analyze system metrics to prove out key design concepts and quantify technical constraints
- Own all aspects of software development, including design, testing, release, and flight operations
- Provide strong technical leadership, focus on continuous improvement

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development
- Development experience in C/C++, Python, or other similar programming languages

##### PREFERRED SKILLS AND EXPERIENCE

Interested candidates who meet the basic qualifications should consider applying. The following preferred skills and experience are helpful for this role, but candidates with only some of them are able to be successful on our team. Learning on the job is critical success at SpaceX, and a core part of the excitement of working on a flight software team.

- Strong software design and development skills
- Experience designing fault tolerant, distributed, or real-time systems
- Cross-context test design skills, ranging from simple unit tests through to integrated hardware-in-the-loop regression and exploratory tests
- Thorough knowledge of computer architecture and networks
- Knowledge of physics, math, and electronics
- Strong skills in debugging, performance optimization, and performance testing
- Familiarity with Linux programming
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to work independently or in a team, take initiative, and communicate effectively in a solution-oriented manner

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends when needed

### 3.17 Sr. Aerospace Software Engineer (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Aerospace Software Engineer (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-11-12 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8939701002?gh_jid=8939701002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8939701002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. AEROSPACE SOFTWARE ENGINEER (STARFALL)**

As a Sr. Software Engineer on the Starfall Engineering organization, you will design and implement software and firmware for the next generation of avionics systems at SpaceX. You will be responsible for ensuring your system behaves as expected and troubleshoot when necessary. You will have a direct impact on our ability to launch SpaceX systems frequently, safely, and reliably.

Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers. Our team is involved in designing the vehicle systems at every phase of development. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Design and deliver high-quality software and firmware for common processors and micro-controllers
- Support launch operations
- Collaborate with peers and customers
- Bring up and validate devices that communicate-to and fly-in space
- Analyze test results and bugs which require in-depth investigations
- Hands-on integration and troubleshooting of flight hardware/software systems
- Work in a dynamic environment with changing needs, requirements, and challenges

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, data science, engineering, math, physics, or scientific discipline; OR 2+ years of professional experience in writing software in lieu of a degree
- 5+ years of experience in software development with C++ or C languages

##### PREFERRED SKILLS AND EXPERIENCE

- Development experience with microcontrollers
- Strong software engineering fundamentals in C++
- Solid fundamental knowledge of computer architecture and networks
- Familiarity with NXP microcontrollers
- Commitment to high standard of software development, including adherence to software process and best practices
- Linux and bash shell scripting
- Understanding of verification methodologies
- Excellent communication & documentation skills, and ability to collaborate in multidisciplinary environments

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends when needed to meet critical deadlines

### 3.18 Sr. Embedded Security Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Embedded Security Engineer (Starlink) |
| 팀/조직 | Product Security - Starlink |
| 근무지 | Redmond, WA; Palo Alto, CA; Hawthorne, CA; Bastrop, TX |
| 경력 요건 | Bachelor's degree in computer science or another STEM discipline and 5+ years of professional experience in security software development |
| 고용형태 | Regular |
| 게시일 | 2026-09-17 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8815806002?gh_jid=8815806002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8815806002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. EMBEDDED SECURITY ENGINEER (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Security Software Engineer you will influence the security of software across our product lines. We are looking for people with a track record of shipping reliable software and who have a broad understanding of the security design of today’s Internet, including the cryptographic primitives involved. You see the big picture, prioritize accordingly, and are comfortable with working at different levels of abstraction. Ideally, you have notable skills in one or more of the following:

- Software engineering
- Applied cryptography
- Network security
- Operating system security
- Secure/Authenticated boot
- Incident response and adversary detection
- Vulnerability research

Being flexible, communicating clearly, and establishing and maintaining productive working relationships with other engineering teams are paramount to success. If you are passionate about building quality products, love the challenges of outsmarting adversaries, and want to make an impact on an inter-planetary scale, then you will fit right in.

##### RESPONSIBILITIES

- Design and build security infrastructure for Starlink, including cryptographic services and other security-critical services
- Develop security features for Starlink systems, including our router, dish, gateways, and satellites
- Design security into factory processes and provide network services in support of this
- Maintain existing production systems and improve security posture via both direct implementation and recommendations to other teams
- Build prototypes and help identify, design, and test security improvements
- Further our mission of providing secure and reliable Internet to underserved communities

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science or another STEM discipline and 5+ years of professional experience in security software development; OR 7+ years of professional experience in security software development in lieu of a degree
- Experience with one or more software development languages (i.e. Python, C++, Golang)
- Experience designing and implementing security solutions for operating systems, distributed systems, or other enterprise/large-scale infrastructure

##### PREFERRED SKILLS AND EXPERIENCE

- Experience contributing security improvements to complex systems
- Experience working with special purpose security hardware such as Trusted Platform Modules (TPMs) and Hardware Security Modules (HSMs)
- Fundamental understanding of network protocols; including the TCP/IP stack as well as UDP based protocols
- Experienced in navigating large, complex, interactive systems
- Flexibility, communicating clearly, and establishing and maintaining productive working relationships with other engineering teams
- Excellent communication skills, both written and verbal
- Ability to work both independently and in a team
- Demonstrated ability to deal with ambiguity and to learn new technologies quickly
- Advanced degree in a technical or engineering discipline

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.19 Sr. Embedded Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Embedded Software Engineer (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or a STEM discipline and 5+ years of professional experience in software engineering |
| 고용형태 | Regular |
| 게시일 | 2026-08-19 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8716175002?gh_jid=8716175002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8716175002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. EMBEDDED SOFTWARE ENGINEER (STARLINK)**

Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions users worldwide. We design, build, manufacture, and operate all parts of the system including thousands of satellites, hundreds of gateways, and millions of customer kits. Our customers currently include teachers in the most remote parts of the Amazon, researchers in Antarctica, digital nomads who travel via RV, emergency responders, commercial airlines, cruise lines, and residential users who live in more rural or developing areas. While users can get online within minutes almost anywhere in the world, we’ve only begun to scratch the surface of Starlink’s potential. We are looking for best-in-class engineers to help maximize Starlink’s utility for individuals, communities, and businesses. Below are just some of the focus areas for software teams on Starlink:

- Develop software running on custom hardware that is deployed to millions of devices around the world
- Create infrastructure and tools for rapid and reliable deployment of our code to our customers no matter where they are
- Write software for Starlink’s custom phased array and modem silicon
- Radically improve the user experience of satellite internet
- Develop a telemetry system that scales to millions of devices with trillions of data points
- Build robust systems that are resistant to adversarial attacks

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support.

##### RESPONSIBILITIES

- Design and implement highly available, fault-tolerant consumer devices and gateways that operate for long periods of time with minimal maintenance for millions of users
- Participate in architecture, design, and code reviews
- Develop prototypes to prove out key design concepts and quantify technical constraints
- Work with the Starlink factory to manufacture devices in-house
- Write quality Linux based software for common processors and microcontrollers (e.g. ARM, RISC V, etc.)
- Develop systems that allow for test execution across multiple environments such as virtualized hardware or real hardware-in-the-loop simulations
- Invent new tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or a STEM discipline and 5+ years of professional experience in software engineering; OR 7+ years of professional experience in software engineering in lieu of a degree
- Development experience in C, C++, Golang, Python, or Rust
- Experience with embedded or low level systems development

##### PREFERRED SKILLS AND EXPERIENCE

- Developed, debugged, and deployed software that has been used in real world embedded devices
- Creative approach to problem solving, exceptional analytical skills, and engineering fundamentals
- Solid fundamental knowledge of networking protocols (TCP/IP etc.), electronics, math, physics, and radio frequency
- Strong skills in debugging, performance optimization, and testing
- Experience with security issues associated with distributed systems and internet services

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.20 Sr. RF Silicon Software Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RF Silicon Software Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 5+ years of professional development experience in C, C++, or Python |
| 고용형태 | Regular |
| 게시일 | 2026-10-01 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8842894002?gh_jid=8842894002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8842894002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RF SILICON SOFTWARE ENGINEER (RFIC ENGINEERING)**

At SpaceX, we’re leveraging our experience in building rockets and spacecraft to deploy Starlink and Starlink Mobile. Starlink is the world’s most advanced broadband internet system, and the world’s largest satellite constellation, providing fast, reliable internet to millions of users worldwide. The Starlink Mobile network expands Starlink’s vision by providing global cellular connectivity from space.

We design, build, test, and operate all parts of the system – thousands of satellites, the backhaul gateways on the ground, the user terminals that allow customers to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated and technically excellent Sr. RF Silicon Software Engineer to bring new silicon to life by creating the low-level software infrastructure that Starlink’s satellites, ground infrastructure, and user terminals will use to drive the custom RF silicon. The ideal candidate will have real-world experience in areas that span the hardware and embedded software boundary. You will be part of a multidisciplinary team with “extreme ownership”, focused on solving challenging problems related to the silicon used in all terrestrial/space-based elements of a high-performance wireless digital communication system.

##### RESPONSIBILITIES

- Bring up new RF silicon as the first engineer to power up chips for the very first time
- Design and build modular, reusable production-ready software driver libraries for low-level silicon control with special attention to timing, throughput, performance, and simplicity
- Design and build hardware test platforms (hardware-in-the-loop/HTIL/HIL), create automated integration and regression tests, and validate silicon driver software on physical hardware or FPGA emulators
- Support software integration into multiple project-specific flight software teams such as satellite phased-arrays and user terminal production

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, or computer science
- 5+ years of professional development experience in C, C++, or Python

##### PREFERRED SKILLS AND EXPERIENCE

- Professional experience developing, debugging, and deploying software that has been used in real-world applications or projects
- Solid engineering fundamentals and knowledge of basic electronics, math, physics, and RF communication systems
- Strong skills in debugging, performance optimization, and unit testing
- Creative approach to problem-solving and exceptional analytical skills
- Hands-on experience troubleshooting embedded software using common lab equipment such as power supplies, logic analyzers, and oscilloscopes
- Familiarity with reading schematics and PCB layouts
- Familiarity with FPGA design, HDLs (SystemVerilog, etc.) and low-level register access
- Excellent communication skills, both written and verbal
- Ability to work effectively in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends to meet critical milestones as needed

### 3.21 Sr. Software Engineer (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Software Engineer (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in writing software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-20 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642277002?gh_jid=8642277002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642277002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER (STARFALL)**

As a Sr. Software Engineer on the Starfall Engineering organization, you will design and implement software and firmware for the next generation of avionics systems at SpaceX. You will be responsible for ensuring your system behaves as expected and troubleshoot when necessary. You will have a direct impact on our ability to launch SpaceX systems frequently, safely, and reliably.

Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers. Our team is involved in designing the vehicle systems at every phase of development. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Design and deliver high-quality software and firmware for common processors and micro-controllers
- Support launch operations
- Collaborate with peers and customers
- Bring up and validate devices that communicate-to and fly-in space
- Analyze test results and bugs which require in-depth investigations
- Hands-on integration and troubleshooting of flight hardware/software systems
- Work in a dynamic environment with changing needs, requirements, and challenges

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, data science, engineering, math, physics, or scientific discipline; OR 2+ years of professional experience in writing software in lieu of a degree
- 5+ years of experience in software development with C++ or C languages

##### PREFERRED SKILLS AND EXPERIENCE

- Development experience with microcontrollers
- Strong software engineering fundamentals in C++
- Solid fundamental knowledge of computer architecture and networks
- Familiarity with NXP microcontrollers
- Commitment to high standard of software development, including adherence to software process and best practices
- Linux and bash shell scripting
- Understanding of verification methodologies
- Excellent communication & documentation skills, and ability to collaborate in multidisciplinary environments

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends when needed to meet critical deadlines

### 3.22 Sr. Wireless Firmware Engineer (Starlink Mobile)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Wireless Firmware Engineer (Starlink Mobile) |
| 팀/조직 | Starlink Mobile Engineering |
| 근무지 | Palo Alto, CA; Redmond, WA |
| 경력 요건 | 5+ Years of experience with at least 1 of the following: wireless signal processing, modem systems design, wireless systems engineering, DSP (digital signal ... |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8965853002?gh_jid=8965853002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8965853002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. WIRELESS FIRMWARE ENGINEER (STARLINK MOBILE)**

The Starlink Mobile program is working to provide global cellular connectivity from space. As a wireless firmware engineer, you will play a critical role in developing novel wireless signal processing algorithms, implementing optimized software for use on satellites and ground stations, debugging complex systems and performance issues, and developing production software. This is a unique position which will work closely with both wireless systems engineers and protocol firmware engineers to accelerate wireless PHY development and find solutions to interdisciplinary challenges. The ideal candidate will be equally comfortable with wireless signal processing algorithms and high-performance software development.

##### RESPONSIBILITIES

- Design and implement physical layer (PHY) algorithms for satellite-based 4G/5G (LTE/NR) eNodeB/gNodeB.
- Develop optimized signal processing algorithms running on resource-constrained CPUs.
- Develop models and run simulations to analyze and validate overall system performance, including modem performance.
- Design, implement, test, maintain, and document the wireless PHY and MAC layers of the protocol stack.
- Identify and debug complex performance issues across the wireless PHY and MAC layers.
- Participate in architecture, design, and code reviews. Contribute to system dimensioning and algorithm design for next generation hardware.

##### BASIC QUALIFICATIONS

- Bachelor's, Master’s or PhD degree in computer science, computer engineering, electrical engineering or a STEM discipline.
- 5+ Years of experience with at least 1 of the following: wireless signal processing, modem systems design, wireless systems engineering, DSP (digital signal processing), or physical layer processing (L1).
- 5+ Years of C/C++ coding experience.

##### PREFERRED SKILLS AND EXPERIENCE

- Familiarity with 3GPP 4G/5G (LTE/NR) physical layer design or other modern broadband OFDM waveforms such as WiMAX, 802.11 WiFi, DVB-S2, DVB-C, 5G NTN (non-terrestrial networks).
- Familiarity with forward error correction (FEC) coding concepts.
- Basic familiarity with MAC layer (medium access control, L2).
- Development and optimization of complex signal processing algorithms in both fixed and floating point.
- Familiarity with Linux command line use, git-based version control, and python programming.
- SDR (software defined radio) experience.
- Experience supporting products through the full release cycle including commercial deployment.
- Strong skills in debugging and performance optimization; exceptional analytical skills and engineering fundamentals.
- Excellent verbal and written communication skills.
- Ability to work effectively in a dynamic environment with changing needs and requirements.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.23 Wireless Firmware Engineer (Starlink Mobile)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Wireless Firmware Engineer (Starlink Mobile) |
| 팀/조직 | Starlink Mobile Engineering |
| 근무지 | Palo Alto, CA; Redmond, WA |
| 경력 요건 | 1+ Years of experience with at least 1 of the following |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8965830002?gh_jid=8965830002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8965830002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**WIRELESS FIRMWARE ENGINEER (STARLINK MOBILE)**

The Starlink Mobile program is working to provide global cellular connectivity from space. As a wireless firmware engineer, you will play a critical role in developing novel wireless signal processing algorithms, implementing optimized software for use on satellites and ground stations, debugging complex systems and performance issues, and developing production software. This is a unique position which will work closely with both wireless systems engineers and protocol firmware engineers to accelerate wireless PHY development and find solutions to interdisciplinary challenges. The ideal candidate will be equally comfortable with wireless signal processing algorithms and high-performance software development.

##### RESPONSIBILITIES

- Design and implement physical layer (PHY) algorithms for satellite-based 4G/5G (LTE/NR) eNodeB/gNodeB.
- Develop optimized signal processing algorithms running on resource-constrained CPUs.
- Develop models and run simulations to analyze and validate overall system performance, including modem performance.
- Design, implement, test, maintain, and document the wireless PHY and MAC layers of the protocol stack.
- Identify and debug complex performance issues across the wireless PHY and MAC layers.
- Participate in architecture, design, and code reviews. Contribute to system dimensioning and algorithm design for next generation hardware.

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, computer engineering, electrical engineering or a STEM discipline.
- 1+ Years of experience with at least 1 of the following; wireless signal processing, wireless communications, modem systems design, wireless systems engineering, DSP (digital signal processing), or physical layer processing (L1).
- 1+ Years of C/C++ coding experience.

##### PREFERRED SKILLS AND EXPERIENCE

- Familiarity with 3GPP 4G/5G (LTE/NR) physical layer design or other modern broadband OFDM waveforms such as WiMAX, 802.11 WiFi, DVB-S2, DVB-C, 5G NTN (non-terrestrial networks).
- Familiarity with forward error correction (FEC) coding concepts.
- Basic familiarity with MAC layer (medium access control, L2).
- Development and optimization of complex signal processing algorithms in both fixed and floating point.
- Familiarity with Linux command line use, git-based version control, and python programming.
- SDR (software defined radio) experience.
- Experience supporting products through the full release cycle including commercial deployment.
- Strong skills in debugging and performance optimization; exceptional analytical skills and engineering fundamentals.
- Excellent verbal and written communication skills.
- Ability to work effectively in a dynamic environment with changing needs and requirements.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours as needed.

### 3.24 Flight Software Engineer (Starlink Mobile)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Flight Software Engineer (Starlink Mobile) |
| 팀/조직 | Starlink Mobile Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree (연차 명시 없음) |
| 고용형태 | Regular |
| 게시일 | 2026-12-01 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8966270002?gh_jid=8966270002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8966270002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**FLIGHT SOFTWARE ENGINEER (STARLINK MOBILE)**

Starlink Mobile is SpaceX's next-generation mobile network, connecting human beings all around the globe anywhere they can see the sky. We are in the early days of one of the most ambitious mega projects humanity has ever undertaken.

Flight Software is where all the disciplines at SpaceX come together. As flight software engineers, we are fully responsible for our spacecraft from cradle to fiery grave: for turning an idea, then a collection of parts, into a living, breathing, spacecraft. We work closely with electrical, mechanical, RF, thermal, propulsion, and guidance and control engineers to design, build, and fly some of the most sophisticated spacecraft in the world at a scale no-one else approaches. We own the full stack from the bare metal microcontroller firmware that drives our custom silicon, to Linux kernels and drivers on our larger CPUs and FPGAs, to the realtime phased array control, network control, and vehicle control that flies our satellites.

We are a small, tight-knit team with a relentless focus on speed, simplicity, reliability, and performance. To succeed in this role you must be a technically excellent first-principles problem solver, a passionately curious self-starter with a love for solving hard problems quickly, simply, and permanently in high-impact situations.

##### RESPONSIBILITIES

- Develop mission critical control software to fly thousands of spacecraft in one of the harshest environments known to man.
- Develop cutting edge RF software to drive some of the most advanced phased arrays in existence.
- Develop high performance network software to turn thousands of nodes hurtling around Earth at Mach 20 into the world's largest mobile network.
- Own your work end-to-end from prototyping and design through implementation, test, deployment, and support.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, computer science, or other engineering, math, or science discipline.
- Experience in C, C++, Rust, or other low-level systems programming language.

##### PREFERRED SKILLS AND EXPERIENCE

- Experience writing bare-metal software for embedded devices.
- Experience writing Rust, C, or C++ in a production environment.
- Experience with network protocols, operating systems, and compilers.
- Experience owning software through design, development, testing, and deployment.
- Ability to work effectively in a dynamic environment with rapidly changing needs and requirements.
- Excellent written and verbal communication skills.
- Extreme curiosity and a burning desire to push systems to the physics limit of simplicity and performance.

### 3.25 Flight Software Infrastructure Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Flight Software Infrastructure Engineer (Starlink) |
| 팀/조직 | Starlink Satellite Flight Software |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8692260002?gh_jid=8692260002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8692260002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**FLIGHT SOFTWARE INFRASTRUCTURE ENGINEER (STARLINK)**

As an infrastructure engineer on the Starlink flight software team, you will be responsible for the software that enables rapid iteration and deployment of both ground and satellite software. You will look for slowdowns in developer iteration, inefficiencies in the build system, and unnecessary interface complexity, and fix them. You will engage closely with other Starlink engineers to identify the biggest challenges they are facing and resolve them. You will be responsible for the full lifecycle of the software that you write, from conception to test to maintenance. Your relentless commitment to streamlining the flight software ecosystem will be critical to the team’s ability to rapidly deliver high quality software.

Aerospace experience is not required to be successful here - rather we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on an inspiring mission.

##### RESPONSIBILITIES

- Maintain flight code generation tooling for flight software and GNC engineers
- Maintain core flight software features that are shared across various satellite products
- Work closely with flight software developers to understand slow / error prone aspects of embedded software development and fix them
- Invent tools and processes that enable fast, accurate, and easy-to-use development and operational systems
- Engage ground software teams to understand where flight systems should be changed to simplify constellation operations

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development
- Development experience in C/C++, Python, or other similar programming languages

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledge of Bazel, C++, Python, Bash
- Experience identifying and improving performance bottlenecks, both in build systems and in embedded environments
- Experience designing aesthetic and easy-to-use user interfaces targeted at software engineers
- Experience designing fault tolerant, distributed, or real-time embedded systems
- Experience with version control, continuous integration, and continuous delivery systems
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to communicate effectively across teams in a solution-oriented manner
- Ability to work independently or in a team

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends when needed

### 3.26 Platform Engineer, Flight Software (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Platform Engineer, Flight Software (Starlink) |
| 팀/조직 | Starlink Satellite Flight Software |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8692268002?gh_jid=8692268002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8692268002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**PLATFORM ENGINEER, FLIGHT SOFTWARE (STARLINK)**

As an infrastructure engineer on the Starlink flight software team, you will be responsible for the software that enables rapid iteration and deployment of both ground and satellite software. You will look for slowdowns in developer iteration, inefficiencies in the build system, and unnecessary interface complexity, and fix them. You will engage closely with other Starlink engineers to identify the biggest challenges they are facing and resolve them. You will be responsible for the full lifecycle of the software that you write, from conception to test to maintenance. Your relentless commitment to streamlining the flight software ecosystem will be critical to the team’s ability to rapidly deliver high quality software.

Aerospace experience is not required to be successful here - rather we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on an inspiring mission.

##### RESPONSIBILITIES

- Maintain flight code generation tooling for flight software and GNC engineers
- Maintain core flight software features that are shared across various satellite products
- Work closely with flight software developers to understand slow / error prone aspects of embedded software development and fix them
- Invent tools and processes that enable fast, accurate, and easy-to-use development and operational systems
- Engage ground software teams to understand where flight systems should be changed to simplify constellation operations

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development
- Development experience in C/C++, Python, or other similar programming languages

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledge of Bazel, C++, Python, Bash
- Experience identifying and improving performance bottlenecks, both in build systems and in embedded environments
- Experience designing aesthetic and easy-to-use user interfaces targeted at software engineers
- Experience designing fault tolerant, distributed, or real-time embedded systems
- Experience with version control, continuous integration, and continuous delivery systems
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to communicate effectively across teams in a solution-oriented manner
- Ability to work independently or in a team

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends when needed

### 3.27 Satellite Systems Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Satellite Systems Software Engineer (Starlink) |
| 팀/조직 | Starlink Constellation Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or science discipline and +1 years of professional experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-26 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8751097002?gh_jid=8751097002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8751097002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SATELLITE SYSTEMS SOFTWARE ENGINEER (STARLINK)**

At SpaceX, we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a software engineer working in Starlink’s Constellation Engineering organization, you will build and maintain the systems that maintain the world’s largest satellite constellation. You will work on ensuring we can safely interact with other operators, that we can maintain command and control capabilities of our satellites, and that we are able to monitor and manage the fleet. As a SpaceX engineer, you will be responsible for the complete lifecycle of the code and products you create, from inception and development, to testing and rollout. You will write software that both runs as part of our distributed ground system, and that flies in space aboard the satellites.

##### RESPONSIBILITIES

- Develop highly reliable and available software systems for managing thousands of satellites in low-earth orbit.
- Be accountable and responsible for all software written and designed, and their interactions with the hardware and environments around them.
- Participate in architecture, design, and code reviews.
- Design software for both vehicles flying in space, and the ground systems that support them
- Collaborate with other engineers to plan and organize the development of our products.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline and +1 years of professional experience in software development; OR 3+ years of professional experience in software development in lieu of a degree (internship experience is applicable).

##### PREFERRED SKILLS AND EXPERIENCE

- Experience with Python or C++, and Linux programming.
- Experience with distributed systems or large-scale consumer internet systems.
- Production experience with containerization technologies (e.g. Docker, Kubernetes).
- Understanding of version control, testing, continuous integration, build, deployment, and monitoring.
- Experience with relational databases (PostgreSQL, CockroachDB, or similar).
- Previous experience with satellites or spacecraft systems is a plus.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.28 Software Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-06-26 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8605075002?gh_jid=8605075002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8605075002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The Starshield software team is building highly reliable in-space mesh networks, designing secure systems to guarantee access to space, designing next-gen communication and sensing software, and more. Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers.

Our team is involved in designing the vehicle systems at every phase of development. We build tools that enable us to work more efficiently, and that help us build software systems that are secure, reliable, and autonomous. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Create highly reliable software systems that control hundreds of satellites in low earth orbit
- Leverage software design to improve satellite constellation performance, security, and availability to meet the needs of a wide range of users
- See your software through from start to finish: from figuring out the core needs to prototyping, developing, and testing; to on-orbit rollout and beyond
- Work with interdisciplinary teams to brainstorm, design, and build the next generation of satellite capabilities, from cutting-edge sensors and inter-satellite lasers to space-based cloud compute

There are several roles within the Starshield software team with different focus areas. Applicants will interview for specific focus areas based on hiring needs and qualifications. Specific role responsibilities may include:

- Write high quality Linux-based C++ software for common processors and micro controllers (e.g. ARM, PowerPC, x86, etc.)
- Implement networking technologies to direct data across a variety of satellites, ground operations centers, and users
- Build automated ground-based software systems that integrate smart data processing with command and control of the satellites
- Develop models and simulations for flight-like vehicle software testing, network performance analysis, or research & development projects
- Develop tools that allow for test execution across multiple environments: virtualized hardware, real hardware-in-the-loop, and even vehicle-in-the-loop testing
- Invent new systems that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in C, C++, or Python or full stack software development experience

##### PREFERRED SKILLS AND EXPERIENCE

- Developed and deployed software that has been used real-world applications and projects
- Solid fundamental knowledge of computer architecture and networks
- Strong skills in debugging, performance optimization and unit testing
- Ability to work effectively and creatively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

Some preferred skills and experience depend on the specific team within flight software and may include:

- Experience with networking protocols (TCP, UDP, etc)
- Experience developing in the Linux kernel
- Experience in C++ for high performance systems
- Experience with image data processing and machine learning
- Strong background in math and physics

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.29 Software Engineer (Starshield) - Top Secret Clearance

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer (Starshield) - Top Secret Clearance |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-06 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8621649002?gh_jid=8621649002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8621649002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER (STARSHIELD) - TOP SECRET CLEARANCE**

The Starshield mission is to support national security through a focus on timely and reliable information delivery. Our partners in the intelligence community and defense services need best-in-class technology, developed and fielded quickly and iteratively. Our goals are focused on delivering meaningful new capabilities through both new hardware development and continual software innovation.

The Starshield Software team is building software that safely and securely operates our constellation of thousands of satellites. With our focus on national security missions, we are developing novel technologies to secure our networks and data. We are looking for software engineers who are interested in learning about security applications as well as embedded system development to help us innovate.

Software engineers are engaged in every step of the design process for new technologies. We directly maintain our software systems in production whether as part of our distributed ground network or the software flying aboard our satellites. We are looking for engineers who want to write their own code, test their own systems, and have extreme influence over the end outcomes. Aerospace or satellite experience is not required to be successful here – we want engineers to bring fresh ideas from all areas in software. We look for engineers who love solving problems and seek to make an impact on an inspiring mission helping our national security. We are looking for versatile, motivated and collaborative engineers.

##### RESPONSIBILITIES

- Create highly reliable software systems that control thousands of satellites in low earth orbit
- See your software through from start to finish: from figuring out the core needs to prototyping, developing, and testing; to on-orbit rollout and beyond
- Work with interdisciplinary teams to brainstorm, design, and build the next generation of satellite capabilities, from cutting-edge sensors and inter-satellite lasers to space-based cloud compute
- Work directly with end customers to deliver quality products and data to meet their needs

There are several roles within the Starshield software team with different focus areas. Applicants will interview for specific focus areas based on hiring needs and qualifications. Specific role responsibilities may include:

- Write high quality Linux-based C++ software for common processors and micro controllers (e.g. ARM, PowerPC, x86, etc.)
- Develop novel embedded cryptography applications for satellites and ground equipment
- Develop highly performant networks to connect sensor data to end users
- Build automated ground-based software systems that integrate smart data processing with command and control of the satellites
- Develop models and simulations for flight-like vehicle software testing, network performance analysis, or research & development projects
- Develop tools that allow for test execution across multiple environments: virtualized hardware, real hardware-in-the-loop, and even vehicle-in-the-loop testing

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in C, C++, or Rust
- Active Top Secret, Top Secret SCI, or DOE Level Q clearance

##### PREFERRED SKILLS AND EXPERIENCE

- Solid fundamental knowledge of computer architecture, networks, debugging, and software testing
- Ability to work effectively and creatively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively
- Production experience with containerization technologies (e.g. Docker, Kubernetes)
- Experience with relational databases (PostgreSQL, CockroachDB, or similar)

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.
- Willing to work extended hours and weekends when needed

### 3.30 Software Engineer, AI Satellites (Starmind)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, AI Satellites (Starmind) |
| 팀/조직 | Mesh Optical |
| 근무지 | Bastrop, TX |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-08-04 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8676015002?gh_jid=8676015002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8676015002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, AI SATELLITES (STARMIND)**

SpaceX is leveraging its experience deploying and operating the world’s largest satellite constellation to develop Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth.

The Starmind team is developing key technologies to power this satellite – massive solar power generation systems, active cooling, propulsion, and the highly reliable software stack that enables our vehicles to accomplish their mission safely and autonomously.

As a Software Engineer on the Starmind team, you’ll have ownership of the stack that will allow us to push our vehicle hardware to the limit of physics. Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support. We expect our engineers to close the feedback loop between software design and real-world performance. In this role, your software will have a meaningful and measurable impact on the world.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software designed to run on the gateways, satellites, user terminals, and switches that make up our low latency, high capacity satellite-based global network.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.
- Deploy reliable software, test execution, and data analysis as part of a continuous integration and release system.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in C, C++, or assembly.
- Experience with application development and distributed systems architecture in a Linux environment.

##### PREFERRED SKILLS AND EXPERIENCE

- Strong first-principles problem-solving skills and a focus on designing bug-free, maintainable software
- Strong professional experience writing C, C++ or assembly in a production environment.
- Developed, debugged and deployed software that has been used in real world applications/projects.
- Knowledgeable in real-time rendering, game engine development, physics simulation, or other real-time, resource-constrained, high-performance computing.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with networking protocols (UDP, TCP/IP, etc) and distributed systems.
- Experience in security issues associated with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines
- Ability to travel occasionally to support on-site testing

### 3.31 Software Engineer, C++ (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, C++ (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Palo Alto, CA; Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8938571002?gh_jid=8938571002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8938571002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, C++ (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Software Engineer on the Starlink program, you will be solving challenges that improve our ability to fully utilize the hardware we have deployed. Our goal is to provide customers with the best possible satellite internet experience, often providing under-served communities with affordable, life-changing broadband internet access.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support. We expect our engineers to close the feedback loop between software design and real-world performance. In this role, your software will have a meaningful and measurable impact on the world.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software designed to run on the gateways, satellites, user terminals, and switches that make up our low latency, high capacity satellite-based global network.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.
- Deploy reliable software, test execution, and data analysis as part of a continuous integration and release system.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in C, C++, or assembly.

##### PREFERRED SKILLS AND EXPERIENCE

- Strong professional experience writing C, C++ or assembly in a production environment.
- Developed, debugged and deployed software that has been used in real world applications/projects.
- Knowledgeable in real-time rendering, game engine development, physics simulation, or other real-time, resource-constrained, high-performance computing.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with networking protocols (UDP, TCP/IP, etc) and distributed systems.
- Experience in security issues associated with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.32 Software Engineer, Flight Software (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Flight Software (Starlink) |
| 팀/조직 | Starlink Satellite Flight Software |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-26 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8752581002?gh_jid=8752581002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8752581002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, FLIGHT SOFTWARE** **(STARLINK)**

As an engineer on the Starlink flight software team, you will design, develop and test software that is used to control SpaceX flight and ground systems. You will be responsible for both components that fly on robotic vehicles in space, and the ground systems that orchestrate the world’s largest satellite constellation. You will engage with other SpaceX software and hardware engineers to discover the needs of the mission and code highly reliable software that turns the mission into a reality. You will be responsible for the complete life cycle of the software you create, from development to testing to operation during a continuous mission.

Aerospace experience is not required to be successful here – rather, we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on an ambitious and inspiring mission.

##### RESPONSIBILITIES

- Develop highly reliable autonomous software systems, and the full suite of testing needed to ensure their resilience, fault tolerance, and correctness
- Design software for both vehicles flying in space, and the ground systems that support them
- Build prototypes and analyze system metrics to prove out key design concepts and quantify technical constraints
- Own all aspects of software development, including design, testing, release, and flight operations
- Provide strong technical leadership, focus on continuous improvement

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development
- Development experience in C/C++, Python, or other similar programming languages

##### PREFERRED SKILLS AND EXPERIENCE

Interested candidates who meet the basic qualifications should consider applying. The following preferred skills and experience are helpful for this role, but candidates with only some of them are able to be successful on our team. Learning on the job is critical success at SpaceX, and a core part of the excitement of working on a flight software team.

- Strong software design and development skills
- Experience designing fault tolerant, distributed, or real-time systems
- Cross-context test design skills, ranging from simple unit tests through to integrated hardware-in-the-loop regression and exploratory tests
- Thorough knowledge of computer architecture and networks
- Knowledge of physics, math, and electronics
- Strong skills in debugging, performance optimization, and performance testing
- Familiarity with Linux programming
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to work independently or in a team, take initiative, and communicate effectively in a solution-oriented manner

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends when needed

### 3.33 Software Engineer, Flight Software (Starship)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Flight Software (Starship) |
| 팀/조직 | Starship Software Engineering |
| 근무지 | Starbase, TX; Cape Canaveral, FL; Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-05-22 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8562284002?gh_jid=8562284002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8562284002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, FLIGHT SOFTWARE (STARSHIP)**

SpaceX's Starship spacecraft and Super Heavy rocket (collectively referred to as Starship) represent a fully reusable transportation system designed to carry both crew and cargo to Earth orbit, the Moon, Mars and beyond. Starship will be the world's most powerful launch vehicle ever developed, with the ability to carry in excess of 100 metric tons to Earth orbit.

As a Software Engineer on the Starship software team, you will design, develop, and test software that is used to both control and simulate SpaceX flight systems. You will engage with other SpaceX software and hardware engineers to implement and debug software at all layers of our stack – application, operating system, networking, firmware, simulation – to achieve the mission.

Aerospace experience is not required to be successful here - rather we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on a super inspiring mission.

##### RESPONSIBILITIES

- Develop highly reliable autonomous software systems and the simulations required to validate them
- Own all aspects of software development, including design, testing, and integration to the mission
- Work with counterpart engineering teams to develop and maintain launch and vehicle software, crossing all required software domains necessary to implement and verify control of the pad, ship, and booster to meet mission objectives
- Follow and maintain high software standards and software engineering best practices within Starship Software

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, software engineering, computer engineering, electrical engineering or other engineering discipline; OR 2+ years of professional software development experience in lieu of a degree

##### PREFERRED SKILLS AND EXPERIENCE

- Proven skills and knowledge of C++, Rust, or other systems programming language
- Experience building or working with real-time embedded systems or distributed computing systems
- Strong focus and interest in designing, architecting, and implementing excellent, bug-free software
- Basic knowledge of electronics, controls, fluid systems, motor design, or physical mechanics
- Strong critical thinking and first-principles problem-solving skills
- Excellent written and verbal communication skills
- Able to work effectively in a dynamic environment while assuming high levels of responsibility and demonstrating accountability for software outcomes

##### ADDITIONAL REQUIREMENTS

- Willing to work long hours and weekends as needed

### 3.34 Software Engineer, Flight Software C++ (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Flight Software C++ (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-06-15 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8593183002?gh_jid=8593183002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8593183002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, FLIGHT SOFTWARE (STARSHIELD)**

The Starshield mission is to support national security through a focus on timely and reliable information delivery. Our partners in the intelligence community and defense services need best-in-class technology, developed and fielded quickly and iteratively. Our goals are focused on delivering meaningful new capabilities through both new hardware development and continual software innovation.

The Starshield Software team is building software that safely and securely operates our constellation of thousands of satellites. We develop distributed software platforms for our classified ground operations centers as well as the embedded software operating on our satellites. We build large-scale systems to collect and distribute data from our arrays of overhead sensors. Our engineers are hands-on developing embedded systems and testing new hardware, as well as partnering directly with end customers to understand their unique needs.

Software engineers are engaged in every step of the design process for new technologies. We directly maintain our software systems in production whether as part of our distributed ground network or the software flying aboard our satellites. We are looking for engineers who want to write their own code, test their own systems, and have extreme influence over the end outcomes. Aerospace or satellite experience is not required to be successful here – we want engineers to bring fresh ideas from all areas in software. We look for engineers who love solving problems and seek to make an impact on an inspiring mission helping our national security. We are looking for versatile, motivated and collaborative engineers.

##### RESPONSIBILITIES

- Create highly reliable software systems that control thousands of satellites in low earth orbit
- See your software through from start to finish: from figuring out the core needs to prototyping, developing, and testing; to on-orbit rollout and beyond
- Work with interdisciplinary teams to brainstorm, design, and build the next generation of satellite capabilities, from cutting-edge sensors and inter-satellite lasers to space-based cloud compute
- Work directly with end customers to deliver quality products and data to meet their needs

There are several roles within the Starshield software team with different focus areas. Applicants will interview for specific focus areas based on hiring needs and qualifications. Specific role responsibilities may include:

- Write high quality Linux-based C++ software for common processors and micro controllers (e.g. ARM, PowerPC, x86, etc.)
- Develop novel embedded cryptography applications for satellites and ground equipment
- Develop highly performant networks to connect sensor data to end users
- Build automated ground-based software systems that integrate smart data processing with command and control of the satellites
- Develop models and simulations for flight-like vehicle software testing, network performance analysis, or research & development projects
- Develop tools that allow for test execution across multiple environments: virtualized hardware, real hardware-in-the-loop, and even vehicle-in-the-loop testing

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in C, C++, or Rust

##### PREFERRED SKILLS AND EXPERIENCE

- Solid fundamental knowledge of computer architecture, networks, debugging, and software testing
- Ability to work effectively and creatively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively
- Production experience with containerization technologies (e.g. Docker, Kubernetes)
- Experience with relational databases (PostgreSQL, CockroachDB, or similar)
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.35 Software Engineer, Low Latency Computing (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Low Latency Computing (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8962756002?gh_jid=8962756002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8962756002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, LOW LATENCY COMPUTING (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. All Starlink satellites have laser terminals to connect with other Starlink satellites, creating a large laser mesh network in orbit. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for the world’s best engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Beam Planning Software and Network Software Engineer on the Starlink program, you will be solving challenges that improve our ability to fully utilize the hardware we have deployed. Our goal is to provide customers with the best possible satellite internet experience, often providing under-served communities with affordable, life-changing broadband internet access.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support. We expect our engineers to close the feedback loop between software design and real-world performance. In this role, your software will have a meaningful and measurable impact on the world.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software that determines which beams (user, laser, gateway, etc) should be formed in order to provide the best possible user experience for our low-latency, high-bandwidth satellite-based global network.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in assembly, C, or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledgeable in real-time rendering, game engine development, physics simulation, or other real-time, resource-constrained, high-performance computing.
- Knowledgeable in network topology, numerical optimization techniques, graph theoretic approaches, or convex optimization.
- Developed, debugged, and deployed software that has been used in real world applications/projects.
- Creative approach to problem solving, exceptional analytical skills, and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.36 Software Engineer, Satellite Systems (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Satellite Systems (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-13 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8621508002?gh_jid=8621508002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8621508002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, SATELLITE SYSTEMS (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The Starshield software team is building highly reliable in-space mesh networks, designing secure systems to guarantee access to space, designing next-gen communication and sensing software, and more. Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers.

As a software engineer on the Starshield Core team, you will be solving challenges across every part of our network and will be fully responsible for software used to control, monitor, and grow our constellation. You will be responsible for the complete lifecycle of the code and products you create, from inception and development, to testing and rollout. You will write highly reliable software that both runs as part of our distributed ground system, and that flies in space aboard the satellites.

##### RESPONSIBILITIES

- Developing systems to provide secure command and control capability of our satellites
- Designing systems for rapidly distributing and executing software updates across all components of the network
- Iterating on critical high throughput networking systems across our ground network
- Creating new monitoring and observability tools to allow operators to fly our satellites safely and securely
- Designing development and testing tooling to accelerate teams across the Starshield organization
- Owning datacenter software and hardware used in controlling the Starshield network

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in C++ and developing on a Linux platform

##### PREFERRED SKILLS AND EXPERIENCE

- Solid fundamental knowledge of computer architecture, networks, debugging, and software testing
- Ability to work effectively and creatively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively
- Production experience with containerization technologies (e.g. Docker, Kubernetes)
- Experience with relational databases (PostgreSQL, CockroachDB, or similar)
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.37 Software Infrastructure Engineer, Flight Software (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Infrastructure Engineer, Flight Software (Starlink) |
| 팀/조직 | Starlink Satellite Flight Software |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8692270002?gh_jid=8692270002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8692270002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE INFASTRUCTURE ENGINEER, FLIGHT SOFTWARE (STARLINK)**

As an infrastructure engineer on the Starlink flight software team, you will be responsible for the software that enables rapid iteration and deployment of both ground and satellite software. You will look for slowdowns in developer iteration, inefficiencies in the build system, and unnecessary interface complexity, and fix them. You will engage closely with other Starlink engineers to identify the biggest challenges they are facing and resolve them. You will be responsible for the full lifecycle of the software that you write, from conception to test to maintenance. Your relentless commitment to streamlining the flight software ecosystem will be critical to the team’s ability to rapidly deliver high quality software.

Aerospace experience is not required to be successful here - rather we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on an inspiring mission.

##### RESPONSIBILITIES

- Maintain flight code generation tooling for flight software and GNC engineers
- Maintain core flight software features that are shared across various satellite products
- Work closely with flight software developers to understand slow / error prone aspects of embedded software development and fix them
- Invent tools and processes that enable fast, accurate, and easy-to-use development and operational systems
- Engage ground software teams to understand where flight systems should be changed to simplify constellation operations

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline OR 2+ years of experience in software development
- Development experience in C/C++, Python, or other similar programming languages

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledge of Bazel, C++, Python, Bash
- Experience identifying and improving performance bottlenecks, both in build systems and in embedded environments
- Experience designing aesthetic and easy-to-use user interfaces targeted at software engineers
- Experience designing fault tolerant, distributed, or real-time embedded systems
- Experience with version control, continuous integration, and continuous delivery systems
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to communicate effectively across teams in a solution-oriented manner
- Ability to work independently or in a team

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends when needed

### 3.38 Sr. Software Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Software Engineer (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or other STEM discipline and 5+ years of experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-05 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8684403002?gh_jid=8684403002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8684403002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The Starshield software team is building highly reliable in-space mesh networks, designing secure systems to guarantee access to space, designing next-gen communication and sensing software, and more. Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers.

Our team is involved in designing the vehicle systems at every phase of development. We build tools that enable us to work more efficiently, and that help us build software systems that are secure, reliable, and autonomous. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Create highly reliable software systems that control hundreds of satellites in low earth orbit
- Leverage software design to improve satellite constellation performance, security, and availability to meet the needs of a wide range of users
- See your software through from start to finish: from figuring out the core needs to prototyping, developing, and testing; to on-orbit rollout and beyond
- Work with interdisciplinary teams to brainstorm, design, and build the next generation of satellite capabilities, from cutting-edge sensors and inter-satellite lasers to space-based cloud compute

There are several roles within the Starshield software team with different focus areas. Applicants will interview for specific focus areas based on hiring needs and qualifications. Specific role responsibilities may include:

- Write high quality Linux-based C++ software for common processors and micro controllers (e.g. ARM, PowerPC, x86, etc.)
- Implement networking technologies to direct data across a variety of satellites, ground operations centers, and users
- Build automated ground-based software systems that integrate smart data processing with command and control of the satellites
- Develop models and simulations for flight-like vehicle software testing, network performance analysis, or research & development projects
- Develop tools that allow for test execution across multiple environments: virtualized hardware, real hardware-in-the-loop, and even vehicle-in-the-loop testing
- Invent new systems that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or other STEM discipline and 5+ years of experience in software development; OR 7+ years of professional experience in software development in lieu of a degree
- Development experience in C/C++, Python, or other similar programming languages

##### PREFERRED SKILLS AND EXPERIENCE

- Developed and deployed software that has been used in real-world applications and projects
- Knowledge of computer architecture and networks
- Experience with debugging, performance optimization and unit testing
- Ability to work effectively and creatively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

Some preferred skills and experience depend on the specific team within flight software and may include:

- Experience with networking protocols (TCP, UDP, etc.)
- Experience developing in the Linux kernel
- Experience in C++ for high performance systems
- Experience with image data processing and machine learning
- Knowledge of math and physics

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.39 Sr. Software Engineer, Low Latency Computing (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Software Engineer, Low Latency Computing (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development experience |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8962799002?gh_jid=8962799002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8962799002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, LOW LATENCY COMPUTING (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. All Starlink satellites have laser terminals to connect with other Starlink satellites, creating a large laser mesh network in orbit. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for the world’s best engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Beam Planning Software and Network Software Engineer on the Starlink program, you will be solving challenges that improve our ability to fully utilize the hardware we have deployed. Our goal is to provide customers with the best possible satellite internet experience, often providing under-served communities with affordable, life-changing broadband internet access.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support. We expect our engineers to close the feedback loop between software design and real-world performance. In this role, your software will have a meaningful and measurable impact on the world.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software that determines which beams (user, laser, gateway, etc) should be formed in order to provide the best possible user experience for our low-latency, high-bandwidth satellite-based global network.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development experience; OR 7+ years of professional experience in software development in lieu of a degree.
- Development experience in assembly, C, or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledgeable in real-time rendering, game engine development, physics simulation, or other real-time, resource-constrained, high-performance computing.
- Knowledgeable in network topology, numerical optimization techniques, graph theoretic approaches, or convex optimization.
- Developed, debugged, and deployed software that has been used in real world applications/projects.
- Creative approach to problem solving, exceptional analytical skills, and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.40 Embedded Software Engineer, Laser Mesh Routing (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Embedded Software Engineer, Laser Mesh Routing (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA; Bellevue, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-10-22 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8849599002?gh_jid=8849599002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8849599002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EMBEDDED SOFTWARE ENGINEER, LASER MESH ROUTING (STARLINK)**

We design, build, and operate the largest AI supercomputers in the world, from the ground up. As a member of the Platform Core team, you will be responsible for the lowest layers of the software stack on the devices setting the pace for how fast we can push the frontier of AI. Our team’s software interfaces directly with the core hardware of the supercomputer and its network fabric.

##### RESPONSIBILITIES

- Build and maintain the lean, high-reliability Linux-based operating system that underpins our supercomputer network fabric and Starlink laser mesh of satellites.
- Write (or rewrite) high-performance device drivers to extract the maximum physical capability from our network and compute hardware.
- Manage deployment, operation, and debugging of our platform in production, including:

- Rigorous resolution and root-causing of anomalies to ensure the system is constantly improving in reliability.
- Developing and constantly improving our tools for observability and configuration management.

- Collaborate with our hardware teams and external partners to design the next generation of supercomputer hardware and then bring up our OS and software stack on it.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Hands-on system programming experience in C or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Deep knowledge of the Linux kernel and its networking stack or experience with another production-grade kernel.
- Proficiency with debugging tools spanning kernel, network, and userspace (e.g., ftrace, perf, Wireshark/tcpdump, eBPF, gdb, and more).
- Experience bringing up new hardware from scratch — you have flashed bare-metal software on a microcontroller with JTAG, or bootstrapped a Linux kernel and rootfs on new hardware.
- Demonstrated track record of developing and optimizing device/peripheral drivers  ideally for high-speed interfaces, or with advanced considerations like DMA and cache coherency.
- Understanding of major peripheral hardware interface standards (Ethernet, PCIe, I2C, SPI, etc.) — you can critically review a schematic, and debug these interfaces if needed.
- Experience with product security, OS/system hardening, and secure boot schemes.

### 3.41 Network Engineer, AI Infrastructure (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Network Engineer, AI Infrastructure (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA; Washington, DC; Redmond, WA |
| 경력 요건 | Bachelor's degree, or 4+ years of professional networking experience deploying enterprise network solutions and/or cloud and web-scale networks in lieu of a ... |
| 고용형태 | Regular |
| 게시일 | 2026-09-14 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8808150002?gh_jid=8808150002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8808150002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**NETWORK ENGINEER, AI INFRASTRUCTURE (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads. The Starshield team is building highly reliable in-space mesh networks, designing secure systems to guarantee access to space, designing next-gen communication and sensing software, and more.

As a Network Engineer you will drive the operation, build and deployment of the Starshield data center network, which supports critical national security missions. You and your teammates will own the network design and be responsible for proposing and implementing continual improvements to add more capabilities and customers. You will also be responsible for monitoring and improving network security, improving network performance and reliability, and optimizing network deployments.

##### RESPONSIBILITIES

- Manage network infrastructure and deployments to Top Secret data centers
- Design, validate, and productize high-speed copper and optical connectivity solutions for AI clusters (100k+ GPU scale)
- Collaborate with ML training teams to translate workload communication patterns into concrete interconnect topology and optical reconfigurability requirements.
- Contribute to various tools for rapid deployments (ZTP/custom provisioning tools)
- Improve network performance and reliability based upon system performance metrics, including capacity planning, failure detection and remediation
- Assist in capacity augmentation and network optimization deployments
- Lead network integration and troubleshooting efforts
- Collaborate with hardware, software, and network engineers to improve the Starshield network design
- Assist in updating system configuration and firmware
- Build automation for network devices, operational and deployment tools

##### BASIC QUALIFICATIONS

- Bachelor’s degree in a technical or engineering discipline; OR 4+ years of professional networking experience deploying enterprise network solutions and/or cloud and web-scale networks in lieu of a degree
- 1+ year of networking experience deploying enterprise network solutions and/or cloud and GPU networks (internship/co-op experience qualifies)
- Layer-1 experience (e.g., transport, DWDM, optical fiber, circuit troubleshooting, activations, etc.)
- Hands on experience with the deployment of networking hardware (routers, modems, switch, firewalls, etc..)

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree in a technical or engineering discipline
- Experience with physical troubleshooting of fiber
- Deep understanding of datacenter networks including but not limited to:
  - Connectivity (Ethernet, IPv4, IPv6 and MPLS)
  - Routing (BGP, OSPF, VXLAN)
  - Switching and routing
  - InfiniBand/NVLink
  - NVIDIA GPU deployment stacks (Blackwell/Rubin)
- Experience implementing network security functions
- Cisco, Juniper, Arista or other industry certification
- Ability to work independently and in a team, take initiative, and communicate effectively
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.
- Must be willing to travel domestically and globally in the future when needed
- Must be available for on-call rotations
- Must be willing to work extended hours and weekends as needed

### 3.42 Network Software Integration Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Network Software Integration Engineer (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8962680002?gh_jid=8962680002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8962680002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**NETWORK SOFTWARE INTEGRATION ENGINEER (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Network Software Integration Engineer on the Starlink program, you will develop fast and versatile integrated testing infrastructure that rethinks traditional CI/CD pipelines. Our goal is to provide customers with the best possible satellite internet experience, which is enabled by SpaceX's rapid development and testing iteration cycle.

You will be working to test and integrate a range of network software features that deploy worldwide to Starlink data centers and Starlink vehicles (satellites, laser terminals, ground stations, and user antennas). You will work closely with a wide variety of developers to validate and deploy cutting edge network features, through end-to-end integration environments to find issues and regression proof the Starlink network.

##### RESPONSIBILITIES

- Develop fast and reliable integrated test systems architecture for the Starlink network.
- Work across teams to deliver dynamic and capable end-to-end testing solutions.
- Debug software and network failures in hardware-in-the-loop test environments.
- Identify and resolve testing coverage gaps across the network.
- Participate in architecture, design, and code reviews.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical and computer engineering, computer science, physics, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in Python and/or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Developed, debugged, and deployed software that has been used in real world applications/project.
- Knowledgeable in containerization frameworks (Docker, K8s) and associated tooling.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Excellent communication skills both written and verbal.
- Strong understanding of Linux Operating Systems and bash scripting.
- Hands on experience with working with OSI-model layer 2 and 3.
- Hands-on lab experience with familiarity of spectrum analyzers, oscilloscopes, electrical power equipment and PCBAs.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.43 Optical Transceiver Engineer - High Speed Links, Satellites (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Optical Transceiver Engineer - High Speed Links, Satellites (Starlink) |
| 팀/조직 | Satellite Bus Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 1+ years of hands-on laboratory or work experience in photonics, SERDES/optical DSP design, or signal integrity design (university lab, student project, or i... |
| 고용형태 | Regular |
| 게시일 | 2026-08-04 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8677827002?gh_jid=8677827002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8677827002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**OPTICAL TRANSCEIVER ENGINEER – HIGH SPEED LINKS, SATELLITES (STARLINK)**

The Starlink Space Lasers team develops, produces and deploys systems for transferring data over optical media. We are looking for engineers to contribute to the development of optical physical layer systems for the groundbreaking constellation of Starlink satellites. All SpaceX optical systems (transceivers and other optical products) require a blend of theoretical expertise, practical implementation skills, and a passion for solving complex problems in real-time, resource-constrained systems.

As a SpaceX optical datacom engineer, you will be responsible for optical datacom system design, validation, and operation. You will shape the future of optical data communications and interconnect systems and directly contribute to the optical networks that convey high bandwidth data within our payloads.

##### RESPONSIBILITIES

:

- Apply interdisciplinary knowledge, spanning photonics, electrical engineering/signals, and mechanical engineering concepts to data communication system development, including design, analysis, and validation
- Represent the optical data communication network in program-level, cross-disciplinary trades and issue resolution
- Perform trade space analysis between various optical interconnect technologies and approaches to minimize SWaP-C while meeting throughput and reliability/uptime requirements
- Participate in verification testing, including environmental qualification, functional qualification, reliability testing, and fault injection testing
- Review test data and lead anomaly investigation and resolution
- Maintain link models, design specifications, and system capabilities data
- Interface with manufacturing and supply chain teams to ensure final designs can be manufactured in accordance with overall project goals
- Collaborate with software and automation teams to develop tools and protocols for automated link tuning, operation and qualification
- Represent optical datacom systems for reliability and risk discussions with internal reliability teams, management, customers, and vendors

##### BASIC QUALIFICATIONS

:

- Bachelor’s degree in physics, computer science, electrical engineering, or other engineering/STEM discipline
- 1+ years of hands-on laboratory or work experience in photonics, SERDES/optical DSP design, or signal integrity design (university lab, student project, or internship experience can apply)
- 1+ years of experience in a computer programming language (e.g. C++, MATLAB, and/or Python)

##### PREFERRED SKILLS AND EXPERIENCE

:

- Master's degree or PhD in physics, computer science, or an engineering/STEM discipline
- Proficiency with data communication system simulation tools such as Keysight ADS, VPI Photonics, or Lumerical Interconnect
- Proficiency with signal integrity design tools such as HFSS, HFSS 3D Layout or CST
- Proficiency with optical design tools such as Zemax
- Hands-on experience in system design, integration, tuning/optimization, and test of data communication systems
- Knowledge of and experience in SERDES, signal equalization/conditioning/decision functional blocks, ability to interpret SERDES receiver adaptation details and other queried information along an optical link to identify and resolve impairments
- Knowledge of and experience in lasers, modulators, photodiodes, fiber optics, optics testing/troubleshooting techniques, high speed drivers and TIAs, optical DSP, SERDES, differential copper channels, and signal integrity principles
- Knowledge of and experience in guided mode and fiber optics principles, photonic integrated circuit testing/troubleshooting techniques, manufacturing and integration processes
- Knowledge of and experience in signal integrity principles, copper channel testing/troubleshooting techniques, SI feature simulation and optimization, end-to-end modelling of SI impact on system performance
- Experience leading development of commercial transceivers and data communications products
- Experience with hardware development for high-reliability applications
- Ability to assess risk and make design and development decisions without all available data
- Ability to work in a fast paced, autonomously driven, and demanding atmosphere
- Competence with optical test equipment (power meters, spectrum analyzers, laser sources)
- Experience with signal integrity and data communications test equipment (sampling oscilloscopes, real-time oscilloscopes, vector network analyzers, bit error rate testers, time domain reflectometers)
- Competence with Python scripting and a Linux operating system environment
- Excellent written and verbal communication skills

##### ADDITIONAL REQUIREMENTS

:

- Working extended hours and weekends as needed for mission critical deadlines

### 3.44 Principal Wi-Fi Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Principal Wi-Fi Software Engineer (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 10+ years of professional experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-05-26 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8564810002?gh_jid=8564810002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8564810002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**PRINCIPAL WI-FI SOFTWARE ENGINEER (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to 3M+ users worldwide. We design, build, manufacture, and operate all parts of the system including thousands of satellites and millions of customer kits. Our customers currently include teachers in the most remote parts of the Amazon, researchers in Antarctica, digital nomads who travel via RV, emergency responders, commercial airlines, cruise lines, and residential users who live in more rural or developing areas. While users can get online within minutes almost anywhere in the world, we’ve only begun to scratch the surface of Starlink’s potential. We are looking for best-in-class engineers to help maximize Starlink’s utility for individuals, communities, and businesses.

As a Principal Wi-Fi Software Engineer working on Starlink’s global consumer product line, you will be a critical piece of the overall product roadmap and customer experience. We are looking for experts in the Wi-Fi space to help Starlink deliver an amazing end-to-end product that increases customer experience for millions of users all around the world. You see the big picture, prioritize accordingly, and are comfortable with working at different levels of abstraction.

##### RESPONSIBILITIES

- Drive the Wi-Fi software and roadmap for our Wi-Fi products, used by the majority of Starlink users around the world
- Debug and optimize kernel-level system performance
- Collaborate with our RF and EE engineers to improving our testing procedures for both software and hardware
- Mentor software engineers and building a great work culture
- Improve our Wi-Fi mesh performance
- Invent new tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or STEM discipline and 10+ years of professional experience in software development; or 12+ years of professional experience in software development in lieu of degree
- 8+ years development experience in C or C++
- Experience with the IEEE 802.11 wireless standard and with networking protocols (UDP, TCP/IP, etc.)
- Experience working on embedded software for networking equipment

##### PREFERRED SKILLS AND EXPERIENCE

- Experience with networking kernel modules and drivers
- Strong fundamental knowledge of networks, embedded systems, math, and physics
- Solid communication and leadership skills
- Experience testing Wi-Fi for Performance or Stability
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring
- Knowledge of DHCP, IPv4, IPv6, Linux bridge, network stack internals
- Experience driving cross-team projects
- Experience with security issues associated with distributed systems and internet services
- Experience with Golang and Python
- Experience with hostAP
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Experience with Wi-Fi chipsets

##### ADDITIONAL REQUIREMENTS

- Willingness to work extended hours and weekends when needed

### 3.45 Software Engineer (Starlink High-Throughput Networking)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer (Starlink High-Throughput Networking) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree (연차 명시 없음) |
| 고용형태 | Regular |
| 게시일 | 2026-12-02 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8968048002?gh_jid=8968048002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8968048002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER (STARLINK HIGH THROUGH-PUT NETWORKING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

The Starlink Enterprise Products team is a unique team which works across multiple systems to build new products which leverage Starlink’s core technology. For example, we work on the following products:

- [Starlink Aviation](https://starlink.com/business/aviation) enables low-latency, high-speed internet for 10 million+ aviation passengers annually;
- [Starlink Transit](https://starlink.com/business/transit) turns gateway infrastructure into a customer product that brings multi-gigabit connectivity to rural communities;
- [Starlink Community](https://starlink.com/community-host) connects communicates that need lower-cost access by sharing one terminal across subscribers;
- [Starlink Private Networking](https://starlink.com/business/private-networking) offers enterprises novel, space-based networking products
- … and a few products we can’t mention yet.

We are looking for engineers that are hungry to build and eager to learn new systems. As an engineer on this team, although you may specialize in one domain, you’ll work across stacks from OS drivers to distributed commanding systems to user interfaces. We don’t have project managers; engineers on the team are directly responsible for delivering the best experience from space for humans everywhere on Earth.

##### RESPONSIBILITIES

- Engineer well-architected, responsive, performant, and reliable software for Starlink customers and internal users
- Deep dive into your users' problems to find and create efficient solutions
- Build excellent frontends for modern browsers
- Design, build, maintain, and debug complex backend systems
- Work closely with technical and non-technical partners to drive successful outcomes for the business
- Bring your voice to the table in team collaborations on architecture, design, and code reviews
- Collaborate with other engineering teams across Starlink to advance our engineering process and culture

##### BASIC QUALIFICATIONS

- Bachelor's degree in Computer Science, Engineering, or another STEM discipline

##### PREFERRED SKILLS AND EXPERIENCE

- Programming experience in an object-oriented language
- Strong attention to detail and exceptional communication skills
- A drive to deliver exceptional user experiences for customers and willingness to own all outcomes
- Experience working with UNIX-like operating systems
- Experience in networking protocols
- Experience building things from scratch, whether personal projects or green-field work experience
- Experience with large-scale and/or performance-critical application development

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.46 Software Engineer, Network (C++)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Network (C++) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Palo Alto, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-12-04 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8967464002?gh_jid=8967464002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8967464002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

SpaceXSI is building Super Intelligence to help humanity understand the universe. Our teams are building the full Super Intelligence stack: from our Colossus supercomputers, to Grok models, to our suite of applications, including Grok Bot, Grok Build, Grok Imagine, Grok Voice, and X. We're creating a powerful flywheel where more compute trains better models, better models power more useful products, and what we learn from people using those products shapes what we build next.

**SOFTWARE ENGINEER, NETWORK (C++)**

At SpaceXSI, we design, build, and operate Colossus from the ground up, including the massive GPU clusters, high-speed interconnect fabric, and custom datacenter network that delivers ultra-low latency and massive bandwidth across hundreds of thousands of GPUs. As a Software Engineer on the Colossus Networking team, you will develop the core networking software that maximizes the performance and reliability of our datacenter fabric, directly impacting training efficiency, model convergence, and the speed at which we push the frontier of AI. You will own the full software lifecycle—from design and implementation to deployment, monitoring, and iteration at scale—solving hard problems in distributed systems, high-performance networking, and real-time control of one of the largest AI supercomputers on Earth.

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

### 3.47 Software Engineer, Starlink Network

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Starlink Network |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Palo Alto, CA; Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8938556002?gh_jid=8938556002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8938556002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, STARLINK NETWORK**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Software Engineer on the Starlink program, you will be solving challenges that improve our ability to fully utilize the hardware we have deployed. Our goal is to provide customers with the best possible satellite internet experience, often providing under-served communities with affordable, life-changing broadband internet access.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support. We expect our engineers to close the feedback loop between software design and real-world performance. In this role, your software will have a meaningful and measurable impact on the world.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software designed to run on the gateways, satellites, user terminals, and switches that make up our low latency, high capacity satellite-based global network.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.
- Deploy reliable software, test execution, and data analysis as part of a continuous integration and release system.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in C, C++, or assembly.

##### PREFERRED SKILLS AND EXPERIENCE

- Strong professional experience writing C, C++ or assembly in a production environment.
- Developed, debugged and deployed software that has been used in real world applications/projects.
- Knowledgeable in real-time rendering, game engine development, physics simulation, or other real-time, resource-constrained, high-performance computing.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with networking protocols (UDP, TCP/IP, etc) and distributed systems.
- Experience in security issues associated with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.48 Software Engineer, Supercomputer Network (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Supercomputer Network (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA; Bellevue, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-10-22 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8852113002?gh_jid=8852113002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8852113002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, SUPERCOMPUTER NETWORK (STARLINK)**

We design, build, and operate the largest AI supercomputers in the world, from the ground up. As a member of the Platform Core team, you will be responsible for the lowest layers of the software stack on the devices setting the pace for how fast we can push the frontier of AI. Our team’s software interfaces directly with the core hardware of the supercomputer and its network fabric.

##### RESPONSIBILITIES

- Build and maintain the lean, high-reliability Linux-based operating system that underpins our supercomputer network fabric and Starlink laser mesh of satellites.
- Write (or rewrite) high-performance device drivers to extract the maximum physical capability from our network and compute hardware.
- Manage deployment, operation, and debugging of our platform in production, including:

- Rigorous resolution and root-causing of anomalies to ensure the system is constantly improving in reliability.
- Developing and constantly improving our tools for observability and configuration management.

- Collaborate with our hardware teams and external partners to design the next generation of supercomputer hardware and then bring up our OS and software stack on it.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Hands-on system programming experience in C or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Deep knowledge of the Linux kernel and its networking stack or experience with another production-grade kernel.
- Proficiency with debugging tools spanning kernel, network, and userspace (e.g., ftrace, perf, Wireshark/tcpdump, eBPF, gdb, and more).
- Experience bringing up new hardware from scratch — you have flashed bare-metal software on a microcontroller with JTAG, or bootstrapped a Linux kernel and rootfs on new hardware.
- Demonstrated track record of developing and optimizing device/peripheral drivers  ideally for high-speed interfaces, or with advanced considerations like DMA and cache coherency.
- Understanding of major peripheral hardware interface standards (Ethernet, PCIe, I2C, SPI, etc.) — you can critically review a schematic, and debug these interfaces if needed.
- Experience with product security, OS/system hardening, and secure boot schemes.

### 3.49 Sr. Network Engineer, AI Infrastructure (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Network Engineer, AI Infrastructure (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA; Washington, DC; Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in a technical or engineering discipline AND 5+ years of professional networking experience deploying enterprise network solutions or cloud... |
| 고용형태 | Regular |
| 게시일 | 2026-09-14 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8808186002?gh_jid=8808186002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8808186002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. NETWORK ENGINEER, AI INFRASTRUCTURE (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads. The Starshield team is building highly reliable in-space mesh networks, designing secure systems to guarantee access to space, designing next-gen communication and sensing software, and more.

As a Network Engineer you will drive the operation, build and deployment of the Starshield data center network, which supports critical national security missions. You and your teammates will own the network design and be responsible for proposing and implementing continual improvements to add more capabilities and customers. You will also be responsible for monitoring and improving network security, improving network performance and reliability, and optimizing network deployments.

##### RESPONSIBILITIES

- Manage network infrastructure and deployments to Top Secret data centers
- Design, validate, and productize high-speed copper and optical connectivity solutions for AI clusters (100k+ GPU scale)
- Collaborate with ML training teams to translate workload communication patterns into concrete interconnect topology and optical reconfigurability requirements.
- Contribute to various tools for rapid deployments (ZTP/custom provisioning tools)
- Improve network performance and reliability based upon system performance metrics, including capacity planning, failure detection and remediation
- Assist in capacity augmentation and network optimization deployments
- Lead network integration and troubleshooting efforts
- Collaborate with hardware, software, and network engineers to improve the Starshield network design
- Assist in updating system configuration and firmware
- Build automation for network devices, operational and deployment tools
- Mentor and train junior network engineers
- As a senior engineer you must lead the team to technical excellence – your decisions guide the team

##### BASIC QUALIFICATIONS

- Bachelor’s degree in a technical or engineering discipline AND 5+ years of professional networking experience deploying enterprise network solutions or cloud and web-scale networks; OR 7+ years of professional networking experience deploying enterprise network solutions or cloud and web-scale networks in lieu of a degree
- 5+ years of networking experience deploying enterprise network solutions and/or cloud and GPU networks (internship/co-op experience qualifies)
- Layer-1 experience (e.g., transport, DWDM, optical fiber, circuit troubleshooting, activations, etc.)
- Hands-on experience with the deployment of networking hardware (routers, modems, switch, firewalls, etc..)

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree in a technical or engineering discipline
- Experience with physical troubleshooting of fiber
- Deep understanding of datacenter networks including but not limited to:
  - Connectivity (Ethernet, IPv4, IPv6 and MPLS)
  - Routing (BGP, OSPF, VXLAN)
  - Switching and routing
  - InfiniBand/NVLink
  - NVIDIA GPU deployment stacks (Blackwell/Rubin)
- Experience implementing network security functions
- Cisco, Juniper, Arista or other industry certification
- Ability to work independently and in a team, take initiative, and communicate effectively
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.
- Must be willing to travel domestically and globally in the future when needed
- Must be available for on-call rotations
- Must be willing to work extended hours and weekends as needed

### 3.50 Sr. Optical Transceiver Engineer - High Speed Links, Satelites (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Optical Transceiver Engineer - High Speed Links, Satelites (Starlink) |
| 팀/조직 | Satellite Bus Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 5+ years of hands-on laboratory or work experience in photonics, SERDES/optical DSP design, or signal integrity design (university lab, student project, or i... |
| 고용형태 | Regular |
| 게시일 | 2026-10-16 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8826314002?gh_jid=8826314002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8826314002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. OPTICAL TRANSCEIVER ENGINEER – HIGH SPEED LINKS, SATELLITES (STARLINK)**

The Starlink Space Lasers team develops, produces and deploys systems for transferring data over optical media. We are looking for engineers to contribute to the development of optical physical layer systems for the groundbreaking constellation of Starlink satellites. All SpaceX optical systems (transceivers and other optical products) require a blend of theoretical expertise, practical implementation skills, and a passion for solving complex problems in real-time, resource-constrained systems.

As a SpaceX optical datacom engineer, you will be responsible for optical datacom system design, validation, and operation. You will shape the future of optical data communications and interconnect systems and directly contribute to the optical networks that convey high bandwidth data within our payloads.

##### RESPONSIBILITIES

:

- Apply interdisciplinary knowledge, spanning photonics, electrical engineering/signals, and mechanical engineering concepts to data communication system development, including design, analysis, and validation
- Represent the optical data communication network in program-level, cross-disciplinary trades and issue resolution
- Perform trade space analysis between various optical interconnect technologies and approaches to minimize SWaP-C while meeting throughput and reliability/uptime requirements
- Participate in verification testing, including environmental qualification, functional qualification, reliability testing, and fault injection testing
- Review test data and lead anomaly investigation and resolution
- Maintain link models, design specifications, and system capabilities data
- Interface with manufacturing and supply chain teams to ensure final designs can be manufactured in accordance with overall project goals
- Collaborate with software and automation teams to develop tools and protocols for automated link tuning, operation and qualification
- Represent optical datacom systems for reliability and risk discussions with internal reliability teams, management, customers, and vendors

##### BASIC QUALIFICATIONS

:

- Bachelor’s degree in physics, computer science, electrical engineering, or other engineering/STEM discipline
- 5+ years of hands-on laboratory or work experience in photonics, SERDES/optical DSP design, or signal integrity design (university lab, student project, or internship experience can apply)
- 5+ years of experience in a computer programming language (e.g. C++, MATLAB, and/or Python)

##### PREFERRED SKILLS AND EXPERIENCE

:

- Master's degree or PhD in physics, computer science, or an engineering/STEM discipline
- Proficiency with data communication system simulation tools such as Keysight ADS, VPI Photonics, or Lumerical Interconnect
- Proficiency with signal integrity design tools such as HFSS, HFSS 3D Layout or CST
- Proficiency with optical design tools such as Zemax
- Hands-on experience in system design, integration, tuning/optimization, and test of data communication systems
- Knowledge of and experience in SERDES, signal equalization/conditioning/decision functional blocks, ability to interpret SERDES receiver adaptation details and other queried information along an optical link to identify and resolve impairments
- Knowledge of and experience in lasers, modulators, photodiodes, fiber optics, optics testing/troubleshooting techniques, high speed drivers and TIAs, optical DSP, SERDES, differential copper channels, and signal integrity principles
- Knowledge of and experience in guided mode and fiber optics principles, photonic integrated circuit testing/troubleshooting techniques, manufacturing and integration processes
- Knowledge of and experience in signal integrity principles, copper channel testing/troubleshooting techniques, SI feature simulation and optimization, end-to-end modelling of SI impact on system performance
- Experience leading development of commercial transceivers and data communications products
- Experience with hardware development for high-reliability applications
- Ability to assess risk and make design and development decisions without all available data
- Ability to work in a fast paced, autonomously driven, and demanding atmosphere
- Competence with optical test equipment (power meters, spectrum analyzers, laser sources)
- Experience with signal integrity and data communications test equipment (sampling oscilloscopes, real-time oscilloscopes, vector network analyzers, bit error rate testers, time domain reflectometers)
- Competence with Python scripting and a Linux operating system environment
- Excellent written and verbal communication skills

##### ADDITIONAL REQUIREMENTS

:

- Working extended hours and weekends as needed for mission critical deadlines

### 3.51 Sr. RAN Software Engineer (Starlink Mobile)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RAN Software Engineer (Starlink Mobile) |
| 팀/조직 | Starlink Mobile Engineering |
| 근무지 | Palo Alto, CA; Redmond, WA |
| 경력 요건 | 5+ years of Python/C/C++ coding experience |
| 고용형태 | Regular |
| 게시일 | 2026-08-05 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8672784002?gh_jid=8672784002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8672784002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RAN SOFTWARE ENGINEER (STARLINK MOBILE)**

SpaceX is developing a satellite-to-mobile network to deliver ubiquitous cellular connectivity worldwide through the Starlink constellation. We are partnering with mobile network operators globally to provide direct-to-cell service, extending coverage to billions of existing cellular devices. Starlink Mobile was designed to connect the unconnected, and this new product will greatly expand that mission by extending coverage to billions of existing cellular devices. Applications include connecting hikers in national parks, emergency responders, rural communities, remote sensors, and people in emergency situations.

As a Sr. RAN Software Engineer on the Starlink Mobile program, you will lead the validation and optimization of the 4G/5G RAN software protocol stack. This role requires strong software engineering skills to build scalable test automation frameworks and work directly with other software developers to triage and resolve complex 4G/5G protocol stack software issues.

##### RESPONSIBILITIES

- Lead the design, development, and maintenance of CI/CD test automation frameworks for eNB/gNB feature validation, including functional, performance, interoperability, and regression testing
- Analyze UE and eNB/gNB logs to debug and root-cause RAN issues, and collaborate with developers to resolves issues and drive feature improvements
- Build software tools and data pipelines to analyze RAN performance and optimize eNB/gNB parameters to improve network KPIs
- Manage and prioritize network issues while collaborating closely with development teams to drive resolution
- Troubleshoot and maintain RAN lab infrastructure in collaboration with partner teams

##### BASIC QUALIFICATIONS

- Bachelor’s degree in a STEM discipline
- 5+ years of Python/C/C++ coding experience
- 5+ years of experience developing, executing, and managing automated LTE/5G-NR test cases (including test planning and results tracking)

##### PREFERRED SKILLS AND EXPERIENCE

- In-depth knowledge of 3GPP specifications and R17+ RAN features
- Experience with user equipment (UE) log analysis and associated software tools (QXDM/XCAL)
- Experience developing test automation frameworks or CI/CD pipelines
- Strong understanding of LTE and 5G-NR protocols with hands-on experience resolving software issues at the PHY, MAC, and RRC layers
- Experience supporting products through the full release cycle including commercial deployment
- Strong skills in debugging and performance optimization; exceptional analytical skills and engineering fundamentals

### 3.52 Sr. Wi-Fi Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Wi-Fi Software Engineer (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development |
| 고용형태 | Contract |
| 게시일 | 2026-08-24 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8716120002?gh_jid=8716120002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8716120002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. WI-FI SOFTWARE ENGINEER (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, manufacture, and operate all parts of the system including thousands of satellites and millions of customer kits. Our customers currently include teachers in the most remote parts of the Amazon, researchers in Antarctica, digital nomads who travel via RV, emergency responders, commercial airlines, cruise lines, and residential users who live in more rural or developing areas. While users can get online within minutes almost anywhere in the world, we’ve only begun to scratch the surface of Starlink’s potential. We are looking for best-in-class engineers to help maximize Starlink’s utility for individuals, communities, and businesses.

As a Sr. Wi-Fi Software Engineer, you will be a critical piece of the overall customer experience. We are looking for experts in the Wi-Fi space to help Starlink deliver an amazing end-to-end customer experience. You see the big picture, prioritize accordingly, and are comfortable with working at different levels of abstraction.

##### RESPONSIBILITIES

- Driving the Wi-Fi software and product roadmap
- Debug and optimize kernel-level system performance
- Collaborate with our RF and EE engineers to improving our testing procedures for both software and hardware
- Mentor software engineers and building a great work culture
- Improve our Wi-Fi mesh performance
- Invent new tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development; or 7+ years of professional experience in software development in lieu of degree
- 3+ years development experience in C or C++
- Experience with the IEEE 802.11 wireless standard and with networking protocols (UDP, TCP/IP, etc.)
- Experience working on embedded software for networking equipment

##### PREFERRED SKILLS AND EXPERIENCE

- Strong fundamental knowledge of networks, embedded systems, math, and physics
- Solid communication and leadership skills
- Experience testing Wi-Fi for performance or stability
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring
- Knowledge of DHCP, IPv4, IPv6, Linux bridge, network stack internals
- Experience with networking kernel modules and drivers
- Experience driving cross-team projects
- Experience with security issues associated with distributed systems and internet services
- Experience with Golang and Python
- Experience with hostAP
- Ability to work effectively in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.53 Sr. Wireless Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Wireless Software Engineer (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Palo Alto, CA; Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional software engineering experience, programming with C or C++ in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-12-01 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8966213002?gh_jid=8966213002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8966213002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. WIRELESS SOFTWARE ENGINEER (STARLINK)**

At SpaceX, we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Sr. Wireless Software Engineer on these programs, you will be solving a wide range of novel engineering challenges:

- Firmware, embedded, and signal processing software running on custom hardware that flies the world’s largest fleet of spacecraft.
- Cutting-edge networking algorithms capable of connecting thousands of satellites to millions of users in real time.
- Infrastructure and tools enabling a highly reliable, software-defined global network.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support.

##### RESPONSIBILITIES

- Design, implement, test, and maintain physical and MAC layer software of the wireless software stack for the Starlink communications network.
- Participate in architecting current and next-gen Starlink hardware and signal processing algorithms.
- Participate in hardware bring-up, debugging, verification and launch.
- Work with other teams for cross-layer integration of the end-to-end system.
- Develop prototypes to prove out key design concepts and quantify technical constraints.
- Collaborate with other engineers to plan and organize the development of our products.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or STEM discipline; OR 2+ years of professional software engineering experience, programming with C or C++ in lieu of a degree.
- Experience working with wireless software or network protocols.

##### PREFERRED SKILLS AND EXPERIENCE

- Strong knowledge of wireless communications, signal processing and/or network protocols.
- Knowledge of RF systems and fundamentals: noise figure, link budget, non-linearity.
- Experience writing software for RF/mixed-signal integrated circuits and/or systems, such as phase-locked loops, mixers, data-converters, RF attenuators.
- Familiar with design and implementation of Digital Signal Processing algorithms and techniques: FFT, time and frequency domain equalizer, channel estimation, pilot tracking, digital pre-distortion, doppler compensation.
- Experience with lab equipment such as RF spectrum analyzer, network analyzer, signal generator, oscilloscope.
- Experience in any of physical and/or MAC layers in broadband access technologies such as: Wi-Fi, LTE, 5G or satellite broadband.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Strong skills in debugging, performance optimization, and unit testing.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.54 Wi-Fi Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Wi-Fi Software Engineer (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 1+ years of professional experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-08-19 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8715500002?gh_jid=8715500002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8715500002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**WI-FI SOFTWARE ENGINEER (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, manufacture, and operate all parts of the system including thousands of satellites and millions of customer kits. Our customers currently include teachers in the most remote parts of the Amazon, researchers in Antarctica, digital nomads who travel via RV, emergency responders, commercial airlines, cruise lines, and residential users who live in more rural or developing areas. While users can get online within minutes almost anywhere in the world, we’ve only begun to scratch the surface of Starlink’s potential. We are looking for best-in-class engineers to help maximize Starlink’s utility for individuals, communities, and businesses.

As a Wi-Fi Software Engineer, you will be a critical piece of the overall customer experience. We are looking for experts in the Wi-Fi space to help Starlink deliver an amazing end-to-end customer experience. You see the big picture, prioritize accordingly, and are comfortable with working at different levels of abstraction.

##### RESPONSIBILITIES

- Driving the Wi-Fi software and product roadmap
- Debug and optimize kernel-level system performance
- Collaborate with our RF and EE engineers to improving our testing procedures for both software and hardware
- Mentor software engineers and building a great work culture
- Improve our Wi-Fi mesh performance
- Invent new tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or STEM discipline and 1+ years of professional experience in software development; or 3+ years of professional experience in software development in lieu of degree
- 1+ years development experience in C or C++
- Experience with the IEEE 802.11 wireless standard and with networking protocols (UDP, TCP/IP, etc.)
- Experience working on embedded software for networking equipment

##### PREFERRED SKILLS AND EXPERIENCE

- Strong fundamental knowledge of networks, embedded systems, math, and physics
- Solid communication and leadership skills
- Experience testing Wi-Fi for performance or stability
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring
- Knowledge of DHCP, IPv4, IPv6, Linux bridge, network stack internals
- Experience with networking kernel modules and drivers
- Experience driving cross-team projects
- Experience with security issues associated with distributed systems and internet services
- Experience with Golang and Python
- Experience with hostAP
- Ability to work effectively in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.55 Wireless Software Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Wireless Software Engineer (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Palo Alto, CA; Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional software engineering experience, programming with C or C++ in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-11-30 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8962922002?gh_jid=8962922002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8962922002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**WIRELESS SOFTWARE ENGINEER (STARLINK)**

At SpaceX, we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Wireless Software Engineer on these programs, you will be solving a wide range of novel engineering challenges:

- Firmware, embedded, and signal processing software running on custom hardware that flies the world’s largest fleet of spacecraft.
- Cutting-edge networking algorithms capable of connecting thousands of satellites to millions of users in real time.
- Infrastructure and tools enabling a highly reliable, software-defined global network.

Our Software Engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support.

##### RESPONSIBILITIES

- Design, implement, test, and maintain physical and MAC layer software of the wireless software stack for the Starlink communications network.
- Participate in architecting current and next-gen Starlink hardware and signal processing algorithms.
- Participate in hardware bring-up, debugging, verification and launch.
- Work with other teams for cross-layer integration of the end-to-end system.
- Develop prototypes to prove out key design concepts and quantify technical constraints.
- Collaborate with other engineers to plan and organize the development of our products.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or STEM discipline; OR 2+ years of professional software engineering experience, programming with C or C++ in lieu of a degree.
- Experience working with wireless software or network protocols.

##### PREFERRED SKILLS AND EXPERIENCE

- Strong knowledge of wireless communications, signal processing and/or network protocols.
- Knowledge of RF systems and fundamentals: noise figure, link budget, non-linearity.
- Experience writing software for RF/mixed-signal integrated circuits and/or systems, such as phase-locked loops, mixers, data-converters, RF attenuators.
- Familiar with design and implementation of Digital Signal Processing algorithms and techniques: FFT, time and frequency domain equalizer, channel estimation, pilot tracking, digital pre-distortion, doppler compensation.
- Experience with lab equipment such as RF spectrum analyzer, network analyzer, signal generator, oscilloscope.
- Experience in any of physical and/or MAC layers in broadband access technologies such as: Wi-Fi, LTE, 5G or satellite broadband.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Strong skills in debugging, performance optimization, and unit testing.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.56 High Performance Computing Systems Engineer (HPC)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | High Performance Computing Systems Engineer (HPC) |
| 팀/조직 | Vehicle Engineering Software & SI |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or scientific discipline and 1+ years of systems engineering experience |
| 고용형태 | Regular |
| 게시일 | 2026-11-13 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8942392002?gh_jid=8942392002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8942392002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**HIGH PERFORMANCE COMPUTING SYSTEMS ENGINEER (HPC)**

SpaceX is looking for an HPC Systems Engineer with strong knowledge and experience in a world class engineering organization. This employee will be a member of the HPC team and will support SpaceX personnel and proprietary systems. The ideal candidate will be flexible and flourish in a fast paced and challenging environment. They should be a self-starter, self-motivator and possess ingenuity to excel at this position.

##### RESPONSIBILITIES

- Administer and manage HPC clusters, storage systems, and high-speed networks
- Provide application support to SpaceX employees across engineering disciplines
- Install and integrate Linux-based compute clusters
- Write instructional documentation and convey highly technical ideas in non-technical terms

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline and 1+ years of systems engineering experience; OR 2+ years of professional experience building software in lieu of a degree
- 1+ years of hands-on experience with client and server hardware/software, management tools, enterprise networking, virtualization, and security technologies

##### PREFERRED SKILLS AND EXPERIENCE

- 2+ years of professional experience building, deploying and troubleshooting Linux systems
- Experience with a scripting language (Bash, Python) to automate and solve reoccurring tasks
- Experience building, deploying and troubleshooting HPC clusters
- Familiarity with cluster resource managers (Slurm, PBS, LSF)
- Experience with monitoring and alerting technologies (Prometheus, Grafana, Nagios)
- Familiarity with scientific and engineering computing (CFD, FEA)
- Familiarity with large scale AI training
- Familiarity with GPU usage in a compute cluster and Cuda
- Experience with containers (Docker, Podman, Singularity)
- Experience deploying and maintaining automated configuration management software (Puppet, Ansible)
- Comfortable working with mission critical and sensitive systems, with a sense of urgency appropriate to the responsibilities
- Eligibility for access to classified material up to TS/SCI with Polygraph
- Experience with Kubernetes

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.57 Site Reliability Engineer (High Performance Computing)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Site Reliability Engineer (High Performance Computing) |
| 팀/조직 | Vehicle Engineering Software & SI |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience operating production infrastructure in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-09-23 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8831632002?gh_jid=8831632002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8831632002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SITE RELIABILITY ENGINEER (HIGH PERFORMANCE COMPUTING)**

SpaceX HPC is a shared compute platform used across the company — vehicle and structures simulation, machine learning, AI inference, and more. We support every program at SpaceX to design and operate the worlds most advanced rockets and satellites. This role exists to put a real Site Reliability Engineer operating model on these capabilities and accelerating the world class engineering at SpaceX: toil reduction, automation, observability, and a sustainable incident process.

We are looking for a Site Reliability Engineer who wants to own everything from Linux machines and our Infrastructure as Code, storage, and user facing applications – the whole ecosystem as a product, not as a ticket queue. You do not need a prior HPC title. You do need production instincts — you have operated real infrastructure, you write code to delete toil, and you care about whether users can actually get work done, not just whether nodes ping. You’ll work alongside HPC systems engineers who design and commission clusters to help make them more reliable and provide world class services for world class engineers.

Aerospace experience is not required. We value engineers who treat teammates with fairness and respect, who are self-critical, and who will take ownership of hard production problems.

##### RESPONSIBILITIES

- Participate in the team's on-call rotation; practice sustainable incident response and blameless postmortems
- Manage node lifecycle with infrastructure as code: OS images, firmware, configuration management, kernel and driver stack
- Build observability for both HPC administrators and end users — cluster, node, and storage health for operators, and job/workflow-level signal for the people running work on the platform
- Reduce toil with automation; split time between operating production systems and writing the software that makes that work smaller
- Sustainably manage resources, including compute and storage
- Lead capacity planning with users across the company: understand what they will need next, and turn that into a concrete picture of tomorrow's compute and storage
- Collaborate with HPC systems engineers and with engineers across all disciplines across the company on operable, maintainable infrastructure

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or a scientific discipline; OR 2+ years of professional experience operating production infrastructure in lieu of a degree
- 2+ years of experience with Linux operating systems in production
- 2+ years of experience operating production infrastructure (servers, services, or networks), including monitoring, debugging, and repairing what you own

##### PREFERRED SKILLS AND EXPERIENCE

- 2+ years of professional experience in SRE, DevOps, or production infrastructure engineering
- Experience with monitoring and alerting (Prometheus, Grafana, Nagios, or similar)
- Experience deploying and maintaining configuration management or infrastructure as code (Ansible, Puppet, Terraform, or similar)
- Experience writing scripts/code (eg. Python or similar languages) to automate common tasks
- Experience with containers (Docker, Podman, Singularity/Apptainer)
- Experience with Kubernetes administration for on-premise deployment
- Experience with distributed or high-performance storage (VAST or similar), including capacity, performance, and lifecycle management
- Familiarity with HPC clusters, schedulers (Slurm, PBS, LSF), or GPU compute — not required; we will teach this
- Familiarity with scientific computing (CFD, FEA) and/or ML training workloads (PyTorch, TensorFlow, CUDA) and/or AI inference workloads
- Good understanding of version control, testing, continuous integration, build, deployment and monitoring
- Ability to communicate clearly with users, peers, and vendors in both incident and design settings
- Comfortable working with mission-critical and sensitive systems, with a sense of urgency appropriate to the responsibilities
- Eligibility for access to classified material up to TS/SCI with polygraph

##### ADDITIONAL REQUIREMENTS

- Position is based in Hawthorne, CA and is primarily on-site
- Must be able to participate in an on-call rotation
- Must be willing to work extended hours and weekends as needed for incidents, cluster bring-up, and time-critical failures

### 3.58 Site Reliability Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Site Reliability Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in system administration, high performance computing, or site reliability engineering |
| 고용형태 | Regular |
| 게시일 | 2026-12-04 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8973113002?gh_jid=8973113002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8973113002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SITE RELIABILITY ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). As a Site Reliability Engineer on the Silicon Engineering team you will get the opportunity to design, operate, scale, and automate the high performance computing infrastructure we use to develop the chips powering the world's largest satellite constellation and a global internet service. This position will have a meaningful impact on Starlink silicon by enabling faster design-iterations, simulations, and regression turnaround times that gate how fast our chip teams can ship.

##### RESPONSIBILITIES

- Deploy, upgrade, operate, maintain, and scale our suite of clusters and services
- Collaborate with engineers to develop automated, full turnkey solutions for silicon simulation workflows to speed up project timelines
- Manage our underlying infrastructure as code and use modern observability tools to provide a complete picture of cluster and infrastructure health
- Operate the continuous integration pipeline, build and release systems, and version control across the environment
- Identify and eliminate performance bottlenecks using measurement and creative engineering

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, information systems, or an engineering discipline; OR 2+ years of professional experience in system administration, high performance computing, or site reliability engineering
- 1+ years of development experience with Bash, Python, and/or other programming languages
- 1+ years of experience with Linux operating systems

##### PREFERRED SKILLS AND EXPERIENCE

- Familiarity with containerization technologies (i.e. Docker, Kubernetes)
- Knowledge in computer system concepts (computer architecture, computer organization, operating systems and concurrency)
- Experience with databases and data modeling (e.g., MySQL, PostgreSQL, SQLite)
- Networking knowledge of TCP/IP
- Experience with high performance computing and workload managers (e.g., Slurm, LSF)
- Experience with Terraform, Ansible, Puppet, or similar automation frameworks
- Experience building monitoring and alerting as code (e.g., Grafana, Prometheus, custom exporters)
- Experience with CI/CD automation at scale (e.g., Jenkins, Bamboo, build systems)
- Experience with infrastructure as code (IaC) tools for managing fleets of servers
- Experience with using & building REST API clients/servers
- Experience with enterprise/networked storage automation (e.g., NetApp ONTAP REST API/CLI, NFS)
- Experience with ASIC design flows and tools (e.g., Cadence, Synopsys, Ansys, Keysight, Siemens)
- Strong desire to find performance bottlenecks and performance improvement techniques
- Excellent communication skills with the ability to communicate with customers, peers, management, etc. in both formal and informal situations
- Ability to quickly learn new tools and frameworks
- Interest in or experience with AI/LLM-assisted tooling (e.g., Grok, Claude Code)

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical milestones

### 3.59 Site Reliability Engineer, AI Infrastructure (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Site Reliability Engineer, AI Infrastructure (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA; Washington, DC; Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 1+ years of professional experience in site reliability engin... |
| 고용형태 | Regular |
| 게시일 | 2026-09-14 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8807493002?gh_jid=8807493002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8807493002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SITE RELIABILITY ENGINEER (STARSHIELD)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy the Starshield constellation. Starshield is the world’s largest US government satellite constellation and is tasked with providing immediate access to critical intelligence and national security data for the US government anywhere on the globe. We design, build, test, and operate all parts of the system – receivers that allow users to connect within minutes, and the software that brings it all together. We’ve only begun to scratch the surface of Starshield's global impact and are looking for best-in-class engineers to help us further our ambitious goals.

As an engineer focused on Starshield's software and GPU infrastructure, you will design, operate and scale the infrastructure that supports critical national security missions. These positions cover a variety of areas ranging from Site Reliability Engineering, Developer Operations, and GPU platforms. You will develop automation to deploy and manage on-premise compute resources, create highly scalable and maintainable software products, and directly collaborate with engineering across the board.

##### RESPONSIBILITIES

- Manage GPU/CPU infrastructure deployments to Top Secret data centers
- Manage and provide support for GPU as a service for external customers on bare metal hardware and virtualized platforms
- Design, validate, and productize solutions for AI clusters (100k+ GPU scale)
- Develop automation to deploy and manage on-premise Kubernetes\AI clusters, and operating systems
- Deploy and manage core infrastructure such as databases, monitoring and distributed storage
- Closely collaborate with AI engineers to create highly scalable, operable, and maintainable products
- Engage in and improve the whole lifecycle of services -- from inception and design, through deployment, operation and refinement
- Monitoring and alerting supporting systems to have high availability
- Identify areas for improvement and create innovative solutions that enable high system availability

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 1+ years of professional experience in site reliability engineering or DevOps; OR 3+ years of professional experience in site reliability engineering or DevOps in lieu of a degree
- 1+ years of professional experience with Linux operating systems
- Experience with Terraform, Ansible, or other infrastructure tools
- Experience with containerization technologies (i.e. OCI containers, Kubernetes)
- Experience scripting in Bash, Python, or other similar languages
- Development experience in Python, C++, or Go

##### PREFERRED SKILLS AND EXPERIENCE

- 1+ years of experience with Python and Python-based development frameworks
- Experience managing Kubernetes clusters, not just using them
- Knowledge of Linux boot process and systems configuration
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring
- Understanding of relevant build technologies, such as Bazel and Makefiles
- Focus on performance bottlenecks and performance improvement techniques
- Understanding of distributed databases and data modeling
- Experience with automatically managing thousands of servers (eg: Terraform or Ansible)
- Strong networking knowledge of TCP/IP
- Cloud virtualization experience (as the cloud provider)
- Experience using NVIDIA GPU deployment stacks (Blackwell/Rubin)
- Excellent communications skills with the ability to communicate with customers, peers, management etc. in both formal and informal situations
- Active Top Secret, Top Secret SCI, or DOE Level Q clearance

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed
- Must be willing to travel domestically and globally in the future when needed
- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.

### 3.60 Software Engineer, AI Infrastructure (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, AI Infrastructure (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA; Washington, DC; Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 1+ years of professional experience in site reliability engin... |
| 고용형태 | Regular |
| 게시일 | 2026-10-01 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8861900002?gh_jid=8861900002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8861900002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, AI INFRASTRUCTURE (STARSHIELD)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy the Starshield constellation. Starshield is the world’s largest US government satellite constellation and is tasked with providing immediate access to critical intelligence and national security data for the US government anywhere on the globe. We design, build, test, and operate all parts of the system – receivers that allow users to connect within minutes, and the software that brings it all together. We’ve only begun to scratch the surface of Starshield's global impact and are looking for best-in-class engineers to help us further our ambitious goals.

As an engineer focused on Starshield's software and GPU infrastructure, you will design, operate and scale the infrastructure that supports critical national security missions. These positions cover a variety of areas ranging from Site Reliability Engineering, Developer Operations, and GPU platforms. You will develop automation to deploy and manage on-premise compute resources, create highly scalable and maintainable software products, and directly collaborate with engineering across the board.

##### RESPONSIBILITIES

- Manage GPU/CPU infrastructure deployments to Top Secret data centers
- Manage and provide support for GPU as a service for external customers on bare metal hardware and virtualized platforms
- Design, validate, and productize solutions for AI clusters (100k+ GPU scale)
- Develop automation to deploy and manage on-premise Kubernetes\AI clusters, and operating systems
- Deploy and manage core infrastructure such as databases, monitoring and distributed storage
- Closely collaborate with AI engineers to create highly scalable, operable, and maintainable products
- Engage in and improve the whole lifecycle of services -- from inception and design, through deployment, operation and refinement
- Monitoring and alerting supporting systems to have high availability
- Identify areas for improvement and create innovative solutions that enable high system availability

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 1+ years of professional experience in site reliability engineering or DevOps; OR 3+ years of professional experience in site reliability engineering or DevOps in lieu of a degree
- 1+ years of professional experience with Linux operating systems
- Experience with Terraform, Ansible, or other infrastructure tools
- Experience with containerization technologies (i.e. OCI containers, Kubernetes)
- Experience scripting in Bash, Python, or other similar languages
- Development experience in Python, C++, or Go

##### PREFERRED SKILLS AND EXPERIENCE

- 1+ years of experience with Python and Python-based development frameworks
- Experience managing Kubernetes clusters, not just using them
- Knowledge of Linux boot process and systems configuration
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring
- Understanding of relevant build technologies, such as Bazel and Makefiles
- Focus on performance bottlenecks and performance improvement techniques
- Understanding of distributed databases and data modeling
- Experience with automatically managing thousands of servers (eg: Terraform or Ansible)
- Strong networking knowledge of TCP/IP
- Cloud virtualization experience (as the cloud provider)
- Experience using NVIDIA GPU deployment stacks (Blackwell/Rubin)
- Excellent communications skills with the ability to communicate with customers, peers, management etc. in both formal and informal situations
- Active Top Secret, Top Secret SCI, or DOE Level Q clearance

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed
- Must be willing to travel domestically and globally in the future when needed
- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.

### 3.61 Software Engineer, High Performance Computing

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, High Performance Computing |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-06 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8621463002?gh_jid=8621463002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8621463002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, HIGH PERFORMANCE COMPUTING**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The Starshield software team is building highly reliable in-space mesh networks, designing secure systems to guarantee access to space, designing next-gen communication and sensing software, and more. Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas. We look for engineers who love solving problems and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, motivated, and collaborative engineers with hands-on experience developing C++ software for real-world systems.

Our team is involved in designing the vehicle systems at every phase of development. We build tools that enable us to work more efficiently and that help us build software systems that are secure, reliable, and autonomous. Our software engineers are responsible for the life cycle of the software they create, including development, testing, and operational support.

##### RESPONSIBILITIES

- Create highly reliable software systems that control hundreds of satellites in low earth orbit
- Leverage software design to improve satellite constellation performance, security, and availability to meet the needs of a wide range of users
- See your software through from start to finish: from figuring out the core needs to prototyping, developing, and testing; to on-orbit rollout and beyond
- Work with interdisciplinary teams to brainstorm, design, and build the next generation of satellite capabilities, from cutting-edge sensors and inter-satellite lasers to space-based cloud compute

There are several roles within the Starshield software team with different focus areas. Applicants will interview for specific focus areas based on hiring needs and qualifications. Specific role responsibilities may include:

- Write high quality Linux-based C++ software for common processors and micro controllers (e.g. ARM, PowerPC, x86, etc.)
- Implement networking technologies to direct data across a variety of satellites, ground operations centers, and users
- Build automated ground-based software systems that integrate smart data processing with command and control of the satellites
- Develop models and simulations for flight-like vehicle software testing, network performance analysis, or research & development projects
- Develop tools that allow for test execution across multiple environments: virtualized hardware, real hardware-in-the-loop, and even vehicle-in-the-loop testing
- Invent new systems that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or engineering discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in C, C++, or Python or full stack software development experience

##### PREFERRED SKILLS AND EXPERIENCE

- Experience in C++ for high performance systems
- Developed and deployed software that has been used real-world applications and projects
- Solid fundamental knowledge of computer architecture and networks
- Strong skills in debugging, performance optimization and unit testing
- Ability to work effectively and creatively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

Some preferred skills and experience depend on the specific team within flight software and may include:

- Experience with networking protocols (TCP, UDP, etc)
- Experience developing in the Linux kernel
- Experience with image data processing and machine learning
- Strong background in math and physics

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.62 Software Engineer, High Performance Computing (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, High Performance Computing (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8962752002?gh_jid=8962752002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8962752002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, HIGH PERFORMANCE COMPUTING (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. All Starlink satellites have laser terminals to connect with other Starlink satellites, creating a large laser mesh network in orbit. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for the world’s best engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Beam Planning Software and Network Software Engineer on the Starlink program, you will be solving challenges that improve our ability to fully utilize the hardware we have deployed. Our goal is to provide customers with the best possible satellite internet experience, often providing under-served communities with affordable, life-changing broadband internet access.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support. We expect our engineers to close the feedback loop between software design and real-world performance. In this role, your software will have a meaningful and measurable impact on the world.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software that determines which beams (user, laser, gateway, etc) should be formed in order to provide the best possible user experience for our low-latency, high-bandwidth satellite-based global network.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or science discipline; OR 2+ years of professional experience in software development in lieu of a degree (internship experience is applicable).
- Development experience in assembly, C, or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledgeable in real-time rendering, game engine development, physics simulation, or other real-time, resource-constrained, high-performance computing.
- Knowledgeable in network topology, numerical optimization techniques, graph theoretic approaches, or convex optimization.
- Developed, debugged, and deployed software that has been used in real world applications/projects.
- Creative approach to problem solving, exceptional analytical skills, and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.63 Sr. HPC Systems Engineer (High Performance Computing)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. HPC Systems Engineer (High Performance Computing) |
| 팀/조직 | Vehicle Engineering Software & SI |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or scientific discipline and 5+ years of systems engineering experience |
| 고용형태 | Regular |
| 게시일 | 2026-09-23 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8831610002?gh_jid=8831610002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8831610002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. HPC SYSTEMS ENGINEER (HIGH PERFORMANCE COMPUTING)**

SpaceX is looking for an HPC Systems Engineer with strong knowledge and experience in a world class engineering organization. This employee will be a member of the HPC team and will support SpaceX personnel and proprietary systems. The ideal candidate will be flexible and flourish in a fast paced and challenging environment. They should be a self-starter, self-motivator and possess ingenuity to excel at this position.

##### RESPONSIBILITIES

- Administer and manage HPC clusters, storage systems, and high-speed networks
- Provide application support to SpaceX employees across engineering disciplines
- Install and integrate Linux-based compute clusters
- Write instructional documentation and convey highly technical ideas in non-technical terms

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline and 5+ years of systems engineering experience; OR 7+ years of professional experience building software in lieu of a degree
- 5+ years of hands-on experience with client and server hardware/software, management tools, enterprise networking, virtualization, and security technologies

##### PREFERRED SKILLS AND EXPERIENCE

- 5+ years of professional experience building, deploying and troubleshooting Linux systems
- Experience with a scripting language (Bash, Python) to automate and solve reoccurring tasks
- Experience building, deploying and troubleshooting HPC clusters
- Familiarity with cluster resource managers (Slurm, PBS, LSF)
- Experience with monitoring and alerting technologies (Prometheus, Grafana, Nagios)
- Familiarity with scientific and engineering computing (CFD, FEA)
- Familiarity with large scale AI training
- Familiarity with GPU usage in a compute cluster and Cuda
- Experience with containers (Docker, Podman, Singularity)
- Experience deploying and maintaining automated configuration management software (Puppet, Ansible)
- Comfortable working with mission critical and sensitive systems, with a sense of urgency appropriate to the responsibilities
- Eligibility for access to classified material up to TS/SCI with Polygraph
- Experience with Kubernetes

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.64 Sr. High Performance Computing (HPC) Systems Engineer

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. High Performance Computing (HPC) Systems Engineer |
| 팀/조직 | Vehicle Engineering Software & SI |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or scientific discipline and 5+ years of systems engineering experience |
| 고용형태 | Regular |
| 게시일 | 2026-09-23 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8831452002?gh_jid=8831452002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8831452002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. HIGH PERFORMANCE COMPUTING (HPC) SYSTEMS ENGINEER**

SpaceX is looking for an HPC Systems Engineer with strong knowledge and experience in a world class engineering organization. This employee will be a member of the HPC team and will support SpaceX personnel and proprietary systems. The ideal candidate will be flexible and flourish in a fast paced and challenging environment. They should be a self-starter, self-motivator and possess ingenuity to excel at this position.

##### RESPONSIBILITIES

- Administer and manage HPC clusters, storage systems, and high-speed networks
- Provide application support to SpaceX employees across engineering disciplines
- Install and integrate Linux-based compute clusters
- Write instructional documentation and convey highly technical ideas in non-technical terms

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline and 5+ years of systems engineering experience; OR 7+ years of professional experience building software in lieu of a degree
- 5+ years of hands-on experience with client and server hardware/software, management tools, enterprise networking, virtualization, and security technologies

##### PREFERRED SKILLS AND EXPERIENCE

- 5+ years of professional experience building, deploying and troubleshooting Linux systems
- Experience with a scripting language (Bash, Python) to automate and solve reoccurring tasks
- Experience building, deploying and troubleshooting HPC clusters
- Familiarity with cluster resource managers (Slurm, PBS, LSF)
- Experience with monitoring and alerting technologies (Prometheus, Grafana, Nagios)
- Familiarity with scientific and engineering computing (CFD, FEA)
- Familiarity with large scale AI training
- Familiarity with GPU usage in a compute cluster and Cuda
- Experience with containers (Docker, Podman, Singularity)
- Experience deploying and maintaining automated configuration management software (Puppet, Ansible)
- Comfortable working with mission critical and sensitive systems, with a sense of urgency appropriate to the responsibilities
- Eligibility for access to classified material up to TS/SCI with Polygraph
- Experience with Kubernetes

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.65 Sr. Site Reliability Engineer, AI Infrastructure (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Site Reliability Engineer, AI Infrastructure (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA; Redmond, WA; Washington, DC; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience with Linux operating systems |
| 고용형태 | Regular |
| 게시일 | 2026-09-14 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8807816002?gh_jid=8807816002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8807816002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SITE RELIABILITY ENGINEER (STARSHIELD)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy the Starshield constellation. Starshield is the world’s largest US government satellite constellation and is tasked with providing immediate access to critical intelligence and national security data for the US government anywhere on the globe. We design, build, test, and operate all parts of the system – receivers that allow users to connect within minutes, and the software that brings it all together. We’ve only begun to scratch the surface of Starshield's global impact and are looking for best-in-class engineers to help us further our ambitious goals.

As an engineer focused on Starshield's software and GPU infrastructure, you will design, operate and scale the infrastructure which supports critical national security missions. These positions cover a variety of areas ranging from Site Reliability Engineering, Developer Operations, and GPU platforms. You will develop automation to deploy and manage on-premise compute resources, create highly scalable and maintainable software products, and directly collaborate with engineering across the board.

##### RESPONSIBILITIES

- Manage GPU/CPU infrastructure deployments to Top Secret data centers
- Manage and provide support for GPU as a service for external customers on bare metal hardware and virtualized platforms
- Design, validate, and productize solutions for AI clusters (100k+ GPU scale)
- Develop automation to deploy and manage on-premise Kubernetes\AI clusters, and operating systems
- Deploy and manage core infrastructure such as databases, monitoring and distributed storage
- Closely collaborate with AI engineers to create highly scalable, operable, and maintainable products
- Engage in and improve the whole lifecycle of services -- from inception and design, through deployment, operation and refinement
- Monitoring and alerting supporting systems to have high availability
- Identify areas for improvement and create innovative solutions that enable high system availability
- Mentor and train junior engineers
- As a senior engineer you must lead the team to technical excellence – your decisions guide the team

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience with Linux operating systems; OR 7+ years of professional experience in software, DevOps, or site reliability engineering in lieu of a degree
- 5+ year of experience with Kubernetes
- 5+ year of experience managing Linux operating systems
- Experience with Terraform, Ansible, or other infrastructure tools
- Experience with containerization technologies (i.e. OCI containers, Kubernetes)
- Experience scripting in Bash, Python, or other similar languages
- Development experience in Python, C++, or Go

##### PREFERRED SKILLS AND EXPERIENCE

- 5+ years of experience with Python and Python-based development frameworks
- Experience managing Kubernetes clusters, not just using them
- Knowledge of Linux boot process and systems configuration
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring
- Understanding of relevant build technologies, such as Bazel and Makefiles
- Focus on performance bottlenecks and performance improvement techniques
- Understanding of distributed databases and data modeling
- Experience with automatically managing thousands of servers (eg: Terraform or Ansible)
- Strong networking knowledge of TCP/IP
- Cloud virtualization experience (as the cloud provider)
- Experience using NVIDIA GPU deployment stacks (Blackwell/Rubin)
- Excellent communications skills with the ability to communicate with customers, peers, management etc. in both formal and informal situations
- Active Top Secret, Top Secret SCI, or DOE Level Q clearance

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed
- Must be willing to travel domestically and globally in the future when needed
- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.

### 3.66 Sr. Software Engineer, AI Infrastructure (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Software Engineer, AI Infrastructure (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Redmond, WA; Hawthorne, CA; Washington, DC; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience with Linux operating systems |
| 고용형태 | Regular |
| 게시일 | 2026-10-01 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8861751002?gh_jid=8861751002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8861751002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, AI INFRASTRUCTURE (STARSHIELD)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy the Starshield constellation. Starshield is the world’s largest US government satellite constellation and is tasked with providing immediate access to critical intelligence and national security data for the US government anywhere on the globe. We design, build, test, and operate all parts of the system – receivers that allow users to connect within minutes, and the software that brings it all together. We’ve only begun to scratch the surface of Starshield's global impact and are looking for best-in-class engineers to help us further our ambitious goals.

As an engineer focused on Starshield's software and GPU infrastructure, you will design, operate and scale the infrastructure which supports critical national security missions. These positions cover a variety of areas ranging from Site Reliability Engineering, Developer Operations, and GPU platforms. You will develop automation to deploy and manage on-premise compute resources, create highly scalable and maintainable software products, and directly collaborate with engineering across the board.

##### RESPONSIBILITIES

- Manage GPU/CPU infrastructure deployments to Top Secret data centers
- Manage and provide support for GPU as a service for external customers on bare metal hardware and virtualized platforms
- Design, validate, and productize solutions for AI clusters (100k+ GPU scale)
- Develop automation to deploy and manage on-premise Kubernetes\AI clusters, and operating systems
- Deploy and manage core infrastructure such as databases, monitoring and distributed storage
- Closely collaborate with AI engineers to create highly scalable, operable, and maintainable products
- Engage in and improve the whole lifecycle of services -- from inception and design, through deployment, operation and refinement
- Monitoring and alerting supporting systems to have high availability
- Identify areas for improvement and create innovative solutions that enable high system availability
- Mentor and train junior engineers
- As a senior engineer you must lead the team to technical excellence – your decisions guide the team

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience with Linux operating systems; OR 7+ years of professional experience in software, DevOps, or site reliability engineering in lieu of a degree
- 5+ year of experience with Kubernetes
- 5+ year of experience managing Linux operating systems
- Experience with Terraform, Ansible, or other infrastructure tools
- Experience with containerization technologies (i.e. OCI containers, Kubernetes)
- Experience scripting in Bash, Python, or other similar languages
- Development experience in Python, C++, or Go

##### PREFERRED SKILLS AND EXPERIENCE

- 5+ years of experience with Python and Python-based development frameworks
- Experience managing Kubernetes clusters, not just using them
- Knowledge of Linux boot process and systems configuration
- Deep understanding of testing, continuous integration, build, deployment & continuous monitoring
- Understanding of relevant build technologies, such as Bazel and Makefiles
- Focus on performance bottlenecks and performance improvement techniques
- Understanding of distributed databases and data modeling
- Experience with automatically managing thousands of servers (eg: Terraform or Ansible)
- Strong networking knowledge of TCP/IP
- Cloud virtualization experience (as the cloud provider)
- Experience using NVIDIA GPU deployment stacks (Blackwell/Rubin)
- Excellent communications skills with the ability to communicate with customers, peers, management etc. in both formal and informal situations
- Active Top Secret, Top Secret SCI, or DOE Level Q clearance

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed
- Must be willing to travel domestically and globally in the future when needed
- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.

### 3.67 Sr. Software Engineer, High Performance Computing (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Software Engineer, High Performance Computing (Starlink) |
| 팀/조직 | Starlink Network Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development experience |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8962786002?gh_jid=8962786002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8962786002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, HIGH PERFORMANCE COMPUTING (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. All Starlink satellites have laser terminals to connect with other Starlink satellites, creating a large laser mesh network in orbit. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for the world’s best engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Beam Planning Software and Network Software Engineer on the Starlink program, you will be solving challenges that improve our ability to fully utilize the hardware we have deployed. Our goal is to provide customers with the best possible satellite internet experience, often providing under-served communities with affordable, life-changing broadband internet access.

Our software engineers are responsible for the complete lifecycle of the software they create, including development, testing, and support. We expect our engineers to close the feedback loop between software design and real-world performance. In this role, your software will have a meaningful and measurable impact on the world.

##### RESPONSIBILITIES

- Develop highly reliable, real-time software that determines which beams (user, laser, gateway, etc) should be formed in order to provide the best possible user experience for our low-latency, high-bandwidth satellite-based global network.
- Participate in and lead architecture, design, and code reviews.
- Develop prototypes and manage experiments to prove out key design concepts.
- Develop tools for software development and deployment, data analysis and visualization, and test execution across multiple environments, including virtualized hardware environments, real hardware-in-the-loop simulations, and on-orbit testing.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or STEM discipline and 5+ years of professional experience in software development experience; OR 7+ years of professional experience in software development in lieu of a degree.
- Development experience in assembly, C, or C++.

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledgeable in real-time rendering, game engine development, physics simulation, or other real-time, resource-constrained, high-performance computing.
- Knowledgeable in network topology, numerical optimization techniques, graph theoretic approaches, or convex optimization.
- Developed, debugged, and deployed software that has been used in real world applications/projects.
- Creative approach to problem solving, exceptional analytical skills, and engineering fundamentals.
- Excellent communication skills both written and verbal.
- Ability to work effectively in a dynamic environment with changing needs and requirements.
- Experience with distributed systems and internet services.

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed.

### 3.68 Avionics Integration & Test Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Avionics Integration & Test Engineer (Starshield) |
| 팀/조직 | Starshield Production |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 1+ years of design and/or hands-on manufacturing experience (internships, collegiate engineering projects such as Formula SAE, Baja SAE, etc |
| 고용형태 | Regular |
| 게시일 | 2026-11-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8945224002?gh_jid=8945224002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8945224002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AVIONICS INTEGRATION & TEST ENGINEER (STARSHIELD)**

Avionics Integration and Test Engineers are responsible for acceptance and qualification tests of our satellite’s electrical systems and own the Highly Accelerated Stress Screening (HASS) chambers used to screen flight hardware before launch. They must have a deep working knowledge of the satellite’s electrical architecture, factory checkouts, and HASS operations, as well as the ability to investigate failed electrical hardware to determine root cause via telemetry and hardware investigations. A successful Avionics Integration and Test Engineer demonstrates engineering intuition and critical thinking and is comfortable working under ambiguous requirements with minimal oversight. The ultimate goal of the Integration and Test team is to ensure that Starshield satellites work properly once deployed into space and achieve their mission.

##### RESPONSIBILITIES

- Design and validate electrical ground support equipment for testing Starshield satellites
- Own flight hardware through highly accelerated thermal screening procedures and serve as primary contact for any associated issues or stoppages
- Evaluate non-conforming electrical hardware to determine root cause failure modes and propose design improvements
- Troubleshoot test software and modify the codebase to adjust test bounds, implement fixes, and incorporate updates as needed
- Collaborate with mechanical/electrical design, quality, and production teams to solve high-complexity testing challenges
- Develop and maintain continuous integration test regression systems
- Drive continuous improvement efforts to increase throughput and reduce cost to meet targets
- Write automation software in Python to interact with flight hardware, test equipment, instrumentation, and production documentation
- Manage integration build flow and test operations

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer engineering, electrical engineering or physics
- 1+ years of design and/or hands-on manufacturing experience (internships, collegiate engineering projects such as Formula SAE, Baja SAE, etc., or professional industry experience will be considered)

##### PREFERRED SKILLS AND EXPERIENCE

- Ability and willingness to obtain a Top Secret clearance
- Master's degree in an engineering discipline
- Experience with MATLAB, python, or other programming language
- Experience with integration and testing of avionics, propulsion, thermal, and/or structural systems
- Documentation and configuration management experience
- Experience writing test plans, procedures and providing go/no-go judgment and rationale
- Experience in a production environment
- Demonstrated engineering intuition, critical thinking, comfort with ambiguity

##### ADDITIONAL REQUIREMENTS

- Some travel to other SpaceX sites may be required as needed, up to 10%
- Must be willing to work extended hours and/or weekends as needed to meet mission-critical deadlines
- This position is very hands-on and requires one to be on their feet for extended periods of time, up to 4 hours at a time
- Will often work side by side with our technicians and must be able to climb ladders, stoop, bend, crawl, and work in tight spaces
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.69 Avionics System Engineer, HITL (Starfall)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Avionics System Engineer, HITL (Starfall) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 1+ years of experience with hardware development or electronics test engineering via professional experience, internships, research and/or outside the classr... |
| 고용형태 | Regular |
| 게시일 | 2026-08-25 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8748882002?gh_jid=8748882002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8748882002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AVIONICS SYSTEM ENGINEER, HITL (STARFALL)**

When designing new vehicles at SpaceX, Hardware in the Loop (HITL) testing is the very first time real hardware comes together in a complete system! The Starfall HITL team races to design and build these cutting edge systems so the software, hardware, and the whole vehicle system can be validated. These HITL systems incorporate avionics flight hardware, racks, servers, power supplies, and custom simulators to provide a platform for teams to validate the vehicle design. It is a critical piece of making Starfall the most reliable reentry vehicle in the world.

##### RESPONSIBILITIES

- Develop HITL systems for in-house developed avionics hardware products that will fly to space
- Develop software to monitor and validate performance of HITL hardware systems including OTS equipment and flight avionics
- Develop automation in Python to deploy software to avionics boxes in HITL system as well as PXI chassis in racks
- Design HITL harnessing connecting avionics boxes together in a similar manner to the flight vehicle
- Triage, troubleshoot, root cause, and repair electrical hardware issues on HITL tables at an aggressive production schedule. Drive future improvements to minimize prevent reoccurrence

##### BASIC QUALIFICATIONS

- Bachelor’s degree in engineering, computer science or physics
- 1+ years of experience with hardware development or electronics test engineering via professional experience, internships, research and/or outside the classroom projects
- 1+ years of python programming experience

##### PREFERRED SKILLS AND EXPERIENCE

- Experience designing avionics systems on vehicles (system definition, harness drawings)
- Experience with electrical test equipment (multimeters, oscilloscopes, power supplies, etc.)
- Experience troubleshooting sensors, actuators, and electrical components
- Experience with 3D CAD software
- Software fluency in python, enabling automation of test or analysis tasks
- Self-motivated with strong multi-tasking, organizational and communication skills
- Ability to work in a fast paced, autonomously driven, and demanding atmosphere
- Operations experience in flight test, piloting aircraft, or controlling other high consequence systems in real time

### 3.70 Avionics Test Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Avionics Test Engineer (Starshield) |
| 팀/조직 | Components Test - Starshield |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 1+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience ... |
| 고용형태 | Regular |
| 게시일 | 2026-09-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8815132002?gh_jid=8815132002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8815132002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AVIONICS TEST ENGINEER (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

As an avionics test engineer, you will have the unique opportunity to design and develop test systems for all the electronic hardware on our satellites. You will be expected to create test solutions from the ground up and be the last line of defense testing and screening out all electronic hardware for our spacecraft. Our fundamental goal is to improve humanity and ultimately to explore the stars; with it comes extreme responsibility to ensure the safety and reliability of our satellites and payloads.

We’re looking for people who want to dive in and get their hands dirty and those who are not afraid to make important decisions and work to provide data driven rationale. Every day we push the limits of what is possible through innovation, determination, and teamwork and we’re only just beginning.

##### RESPONSIBILITIES

- Design, develop, and maintain custom test solutions for flight hardware consisting of in-house developed electronics, optics, RF antennas and modulators, and electro-mechanical hardware
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Write automation software in Python to interact with units under test, test equipment, instrumentation, and production documentation systems
- Work closely with and consistently provide feedback to responsible design engineers, manufacturing engineers, and test lab teams to drive innovation in design and infrastructure to increase product reliability and yield
- Root-cause test anomalies and failures during various states of testing and development to ensure they are understood and implement mitigations

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer engineering, electrical engineering, or an engineering discipline with an emphasis in electrical engineering and electronics
- 1+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience all qualify)
- 1+ years of programming experience using Python, MATLAB, or Embedded C/C++

##### PREFERRED SKILLS AND EXPERIENCE

- Experience analyzing circuits and developing functional test plans
- Experience developing object-oriented software
- Experience designing and troubleshooting PCBAs
- Experience with test equipment such as oscilloscopes, DMMs, DAQs and measurement techniques to verify and validate product electronic requirements
- Experience with RF test equipment including spectrum analyzers, vector network analyzers, and signal generators
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Understanding of metrology, sources of measurement error, and uncertainty analysis
- Understanding and experience in environmental testing such as HALT, HASS, vibration, shock, thermal, TVAC, and EMI/EMC
- Active Secret, Top Secret or Top Secret SCI clearance, or ability to obtain one desired but not required

##### ADDITIONAL REQUIREMENTS

- Extended hours and weekend work may be required to support critical project and mission milestones
- Ability to lift heavy harnesses and fixtures
- Note that an active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.71 Avionics Test Engineer (Starship)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Avionics Test Engineer (Starship) |
| 팀/조직 | Components Test - Starship |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 1+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience ... |
| 고용형태 | Regular |
| 게시일 | 2026-08-13 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8706413002?gh_jid=8706413002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8706413002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AVIONICS TEST ENGINEER (STARSHIP)**

The Components Test team develops the test and manufacturing processes for the most advanced spacecraft avionics in the world. Our engineers serve as hardware experts for the flight control devices and mechanisms that drive the critical capabilities on our spacecraft - from inertial measurement units, network hardware, power distribution, antennas and more. We design software and build the systems that test the flight components for maximum performance and reliability in extreme environments, with mission success being imperative.

Testing is a fundamental quality check and last line of defense before our products are installed for flight. As an Avionics Test Engineer, you will have the unique opportunity to design and develop test systems that will validate the performance of these components in a cross-disciplinary environment. You will be expected to create new test systems and infrastructure from the ground up including hardware, software, and test sequences to exercise all possible failure modes.

We are looking for people who excel at solving complex problems, maintain a high sense of urgency in their work, and contribute as a team player to build new capabilities and innovate in our testing approach.

##### RESPONSIBILITIES

- Design, develop, and maintain custom test solutions for flight hardware consisting of in-house developed electronics, optics, RF antennas and modulators, and electro-mechanical hardware
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Write automation software in Python to interact with units under test, test equipment, instrumentation, and production documentation systems
- Work closely with and consistently provide feedback to responsible design engineers, manufacturing engineers, and test lab teams to drive innovation in design and infrastructure to increase product reliability and yield
- Root-cause test anomalies and failures during various states of testing and development to ensure they are understood and implement mitigations

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer engineering, electrical engineering, or an engineering discipline with an emphasis in electrical engineering and electronics
- 1+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience all qualify)
- 1+ years of programming experience using Python, MATLAB, or Embedded C/C++

##### PREFERRED SKILLS AND EXPERIENCE

- Experience analyzing circuits and developing functional test plans
- Experience designing and troubleshooting PCBAs
- Experience with test equipment such as oscilloscopes, DMMs, DAQs and measurement techniques to verify and validate product electronic requirements
- Experience developing object-oriented software
- Experience with RF test equipment including spectrum analyzers, vector network analyzers, and signal generators
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Understanding of metrology, sources of measurement error, and uncertainty analysis
- Understanding and experience in environmental testing such as HALT, HASS, vibration, shock, thermal, TVAC, and EMI/EMC

##### ADDITIONAL REQUIREMENTS

- Extended hours and weekend work may be required to support critical project and mission milestones
- Ability to lift heavy harnesses and fixtures

### 3.72 Avionics Test Engineer, HASS (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Avionics Test Engineer, HASS (Starshield) |
| 팀/조직 | Starshield Production |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 1+ years of design and/or hands-on manufacturing experience (internships, collegiate engineering projects such as Formula SAE, Baja SAE, etc |
| 고용형태 | Regular |
| 게시일 | 2026-11-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8945243002?gh_jid=8945243002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8945243002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AVIONICS TEST ENGINEER, HASS (STARSHIELD)**

Avionics Test Engineers are responsible for acceptance and qualification tests of our satellite’s electrical systems and own the Highly Accelerated Stress Screening (HASS) chambers used to screen flight hardware before launch. They must have a deep working knowledge of the satellite’s electrical architecture, factory checkouts, and HASS operations, as well as the ability to investigate failed electrical hardware to determine root cause via telemetry and hardware investigations. A successful Avionics Test Engineer demonstrates engineering intuition and critical thinking and is comfortable working under ambiguous requirements with minimal oversight. The ultimate goal of the Integration and Test team is to ensure that Starshield satellites work properly once deployed into space and achieve their mission.

##### RESPONSIBILITIES

- Design and validate electrical ground support equipment for testing Starshield satellites
- Own flight hardware through highly accelerated thermal screening procedures and serve as primary contact for any associated issues or stoppages
- Evaluate non-conforming electrical hardware to determine root cause failure modes and propose design improvements
- Troubleshoot test software and modify the codebase to adjust test bounds, implement fixes, and incorporate updates as needed
- Collaborate with mechanical/electrical design, quality, and production teams to solve high-complexity testing challenges
- Develop and maintain continuous integration test regression systems
- Drive continuous improvement efforts to increase throughput and reduce cost to meet targets
- Write automation software in Python to interact with flight hardware, test equipment, instrumentation, and production documentation
- Manage integration build flow and test operations

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer engineering, electrical engineering or physics
- 1+ years of design and/or hands-on manufacturing experience (internships, collegiate engineering projects such as Formula SAE, Baja SAE, etc., or professional industry experience will be considered)

##### PREFERRED SKILLS AND EXPERIENCE

- Ability and willingness to obtain a Top Secret clearance
- Master's degree in an engineering discipline
- Experience with MATLAB, python, or other programming language
- Experience with integration and testing of avionics, propulsion, thermal, and/or structural systems
- Documentation and configuration management experience
- Experience writing test plans, procedures and providing go/no-go judgment and rationale
- Experience in a production environment
- Demonstrated engineering intuition, critical thinking, comfort with ambiguity

##### ADDITIONAL REQUIREMENTS

- Some travel to other SpaceX sites may be required as needed, up to 10%
- Must be willing to work extended hours and/or weekends as needed to meet mission-critical deadlines
- This position is very hands-on and requires one to be on their feet for extended periods of time, up to 4 hours at a time
- Will often work side by side with our technicians and must be able to climb ladders, stoop, bend, crawl, and work in tight spaces
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.73 Development Test Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Development Test Engineer (Starlink) |
| 팀/조직 | Starlink Engineering Bastrop - Dev Ops |
| 근무지 | Bastrop, TX |
| 경력 요건 | 1+ years of experience in one or more of the following: |
| 고용형태 | Regular |
| 게시일 | 2026-09-22 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8831170002?gh_jid=8831170002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8831170002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**DEVELOPMENT TEST ENGINEER (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact. As we continue to upgrade and expand the constellation, we’re looking for best-in-class engineers to join the team.

Starlink Development Test is a fast-paced R&D focused group that aims to reduce hardware development time and increase reliability by testing Starlink’s next-generation hardware. Our Test Engineers design, fabricate, and implement test equipment as well as conduct development tests for the new structures, components, mechanisms, and more.

##### RESPONSIBILITIES

- Create test stand concepts, fabrication drawings, wiring schematics, and instrumentation lists
- Design and analyze structures, fluid systems, and mechanisms
- Supervise the integration of test stands including fabrication, mechanical assembly and data/control systems
- Operate test stands with great attention to detail (tests have very little margin for error, so attention to detail is a crucial and essential characteristic of a development test engineer)
- Develop test requirements with the flight engineering team, develop a design solution that meets or exceeds those requirements, and drive the campaign to closure

##### BASIC QUALIFICATIONS

- Bachelor's degree in mechanical engineering
- 1+ years of experience in one or more of the following:
  - Involvement with an extracurricular project team designing and building mechanical structures and/or high-pressure systems
  - Academic research on mechanical structures
  - Professional experience designing and analyzing mechanical structures

##### PREFERRED SKILLS AND EXPERIENCE

- Experience with hydraulic, thermal, structural, electromechanical, high pressure, and vacuum systems
- Experience with basic test instrumentation and control components such as pressure transducers, thermocouples, RTDs, strain gauges, accelerometers, flow meters, load cells, relays, solenoid valves, and encoders
- Experience with Unigraphics (NX)
- Experience performing finite element analysis (FEA)
- Experience with steel and/or aluminum weldment design and analysis
- Experience with high pressure (up to 30,000 psi) fluid system design and analysis
- Experience working with lithium-ion batteries
- Demonstrated understanding of structural and mechanical first principles analysis
- Demonstrated full-cycle ownership of a hardware project from concept to implementation
- Hands-on experience with testing, data acquisition, and troubleshooting issues
- Hands-on design and fabrication experience
- Basic programming skills (Python, JavaScript, and HTML/CSS preferred)

##### ADDITIONAL REQUIREMENTS

- Must be willing to travel as needed, up to 25% to other SpaceX sites
- Ability to work at elevated heights occasionally (scissor lifts and articulated boom lifts)
- Must be comfortable standing, lifting, and carrying equipment up to 25 lbs. unassisted
- Ability to work in outdoor environments as needed
- Must be available to work extended hours and some weekends

### 3.74 Electrical Engineer, Silicon Reliability Test (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Electrical Engineer, Silicon Reliability Test (Starlink) |
| 팀/조직 | Starlink Process Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | Bachelor's degree (연차 명시 없음) |
| 고용형태 | Regular |
| 게시일 | 2026-08-12 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8701462002?gh_jid=8701462002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8701462002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**ELECTRICAL ENGINEER, SILICON RELIABILITY TEST (STARLINK)**

As an electrical engineer on the Starlink silicon reliability team, you'll sit at the intersection of electrical, packaging, semiconductor, and manufacturing engineering. You will be responsible for package-level and wafer-level reliability testing, including HTOL and other accelerated life tests, root cause of silicon and packaging failures, and driving design and process changes to improve microelectronics reliability across Starlink devices. Your focus will be on the qualification of new silicon packages, wafer-level reliability, and supporting high-volume production.

##### RESPONSIBILITIES

- Own package-level (HTOL, LTOL, etc.) and wafer-level (TDDB, ECM, etc.) reliability qualification and testing of new silicon designs and manufacturing technologies for high-volume production
- Plan, develop, execute, and analyze reliability test campaigns aligned with JEDEC and related standards
- Develop and procure custom test hardware, fixturing, burn-in boards, and environmental chambers/systems required for package-level and wafer-level reliability testing
- Design and develop PCBs and electrical interfaces for reliability test fixtures, sockets, and monitoring systems
- Develop software, automation scripts, and data acquisition tools (e.g., Python) to control test equipment, log telemetry, perform real-time monitoring, and analyze large reliability datasets
- Perform hands-on debugging and electrical characterization to drive root cause and corrective action of silicon, package, and interconnect failures observed in reliability testing, production, or the field
- Utilize advanced diagnostic and test tools (oscilloscopes, power supplies, vector network analyzers, custom firmware/scripts, thermal chambers, etc.) to characterize devices under stress and isolate failure mechanisms
- Run reliability failure investigations, coordinating efforts across silicon design, packaging, manufacturing, and reliability teams, and communicating findings to leadership
- Analyze reliability data (Weibull, acceleration models, etc.) to predict field performance, document failure modes, and drive design/process improvements for higher yield and reliability
- Partner with design, packaging, software, test, and manufacturing engineering teams to deliver reliable silicon hardware by informing product design, package selection, process changes, and test coverage

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, electronics engineering, or other engineering discipline

##### PREFERRED SKILLS AND EXPERIENCE

- 1+ years of experience in semiconductor reliability, packaging reliability, consumer electronics, aerospace, automotive, or similar high-reliability industry
- Masters degree or PhD in electrical engineering, electronics engineering, or a related field with a focus on semiconductors, characterization, or test
- Hands-on experience with HTOL or other accelerated life tests for packages or TDDB, EM, HCI, and other wafer-level tests
- Experience developing or procuring custom test hardware, burn-in boards, sockets, or fixturing for reliability testing
- Experience designing PCBs for test fixtures or high-reliability applications
- Familiarity with programming and automation/scripting languages (Python preferred; C++, SQL, or similar) for test control, data logging, and analysis
- Proficiency in understanding PCB schematics, layout tools, and electrical interfaces for semiconductor packages
- Knowledge of JEDEC (JESD22), AEC-Q200/AEC-Q100, MIL-STD-202/883, IPC, or related reliability standards and physics-of-failure methods
- Experience in a fast-paced, iterative design/manufacturing environment within semiconductor, consumer electronics, aerospace, automotive, or related industries

##### ADDITIONAL REQUIREMENTS

- Ability to work overtime and weekends as needed

### 3.75 Electrical Test Development Engineer, Customer Hardware (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Electrical Test Development Engineer, Customer Hardware (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | 1+ years of experience with hardware development or electronics test engineering (internship and extracurricular experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-08-12 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8700262002?gh_jid=8700262002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8700262002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**ELECTRICAL TEST DEVELOPMENT ENGINEER, CUSTOMER HARDWARE (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact. As we continue to upgrade and expand the constellation, we’re looking for best-in-class engineers to join the team.

As a Starlink Electrical Test Development Engineer, you’ll have complete ownership over the development of test solutions for characterizing the reliability and performance of millions of customer-facing devices that we ship directly to end users (Starlink dishes/user terminals, Wi-Fi routers, etc.). Our customers currently include teachers in the most remote parts of the Amazon, researchers in Antarctica, digital nomads who travel via RV, emergency responders, commercial airlines, cruise lines, and residential users who live in more rural or developing areas. You will be responsible for the design, implementation, and verification of development, production, and reliability test solutions. You will interact regularly with senior leadership to influence the fundamental operation of our products while collaborating with electrical, silicon, software, mechanical, and manufacturing teams to steer this project from initial concept development to full-scale production.

##### RESPONSIBILITIES

- Design and develop automated test solutions for our high-volume consumer phased arrays, WiFi routers, power supplies, and upcoming products
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Write automation software in Python to interact with units under test, test equipment, instrumentation, field data, and production documentation systems
- Work closely with and consistently provide feedback to responsible design engineers, manufacturing engineers, and test lab teams to drive design or infrastructure improvements to increase product reliability and yield
- Challenge assumptions and work to find simple solutions to complex problems

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering or other engineering discipline
- 1+ years of experience with hardware development or electronics test engineering (internship and extracurricular experience is applicable)
- 1+ years of programming experience

##### PREFERRED SKILLS AND EXPERIENCE

- Experience analyzing circuits and developing functional test plans
- Experience designing and troubleshooting PCBAs
- Experience with test equipment and measurement techniques to verify and validate product requirements (oscilloscope, multimeter, electronic load, spectrum analyzer, network analyzer, vector signal generator, source measurement unit, etc.)
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Understanding of metrology, sources of measurement error, and uncertainty analysis
- Experience developing object-oriented software
- Thorough understanding of electronics reliability and failure mechanisms
- Understanding and experience in environmental testing such as HALT/HASS, thermal, vibration and TVAC
- Strong understanding of computers and programming languages (Python, C/C++)
- Demonstrated ability to work in a highly cross-functional role

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.76 Electrical Test Engineer, AI Satellites (Starmind)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Electrical Test Engineer, AI Satellites (Starmind) |
| 팀/조직 | Starmind - Compute and Payloads |
| 근무지 | Bastrop, TX |
| 경력 요건 | 1+ years of experience with hardware development or electronics test engineering |
| 고용형태 | Regular |
| 게시일 | 2026-10-08 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8857314002?gh_jid=8857314002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8857314002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**ELECTRICAL TEST ENGINEER, AI SATELLITES (STARMIND)**

SpaceX is leveraging its experience deploying and operating the world’s largest satellite constellation to develop Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth. Realizing this vision demands highly reliable, high performance electrical hardware ranging from power electronics, high speed digital systems, mixed signal designs, robust avionics, networking, and custom compute electronics. These systems must operate in the extreme environment of space while delivering the connectivity, control, power distribution, and processing needed for orbital AI inference.

##### RESPONSIBILITIES

- Design and develop automated test solutions for complex, space grade hardware
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Write automation software in Python to interact with units under test, test equipment, instrumentation, field data, and production documentation systems
- Work closely with and consistently provide feedback to responsible design engineers, manufacturing engineers, and test lab teams to drive design or infrastructure improvements to increase product reliability and yield
- Challenge assumptions and work to find simple solutions to complex problems

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering or other engineering discipline
- 1+ years of experience with hardware development or electronics test engineering

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree in electrical engineering or related field
- Strong grasp of analog control and discrete logic design
- Experience analyzing circuits and developing functional test plans
- Experience designing and troubleshooting PCBAs
- Experience with test equipment and measurement techniques to verify and validate product requirements (oscilloscope, multimeter, electronic load, spectrum analyzer, network analyzer, vector signal generator, source measurement unit, etc.)
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Understanding of metrology, sources of measurement error, and uncertainty analysis
- Experience developing object-oriented software
- Thorough understanding of electronics reliability and failure mechanisms
- Understanding and experience in environmental testing such as HALT/HASS, thermal, vibration and TVAC
- Strong understanding of computers and programming languages (Python, C/C++)
- Demonstrated ability to work in a highly cross-functional role

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.77 Hardware Test Automation Engineer, Satellites (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Hardware Test Automation Engineer, Satellites (Starlink) |
| 팀/조직 | Starlink Satellite Integration and Test |
| 근무지 | Redmond, WA |
| 경력 요건 | 1+ years of experience automating test systems |
| 고용형태 | Regular |
| 게시일 | 2026-11-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8945159002?gh_jid=8945159002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8945159002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**HARDWARE TEST AUTOMATION ENGINEER, SATELLITES (STARLINK)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

As a Hardware Test Automation Engineer you will design, build, and automate test systems to support the development and qualification of satellite payloads, propulsion systems, mechanisms, and more. This role encompasses design, analysis, and manufacturing disciplines, with the ability to spearhead large-scope projects from early design through implementation. Aerospace experience is not required to be successful here – engineers on this team are curious, collaborative, love to learn new things, and work effectively in a dynamic environment to deliver high-impact technology on a massive scale.

##### RESPONSIBILITIES

- Develop, document, and implement cross-functional automation solutions to improve test capability, coverage, and safety.
- Design and implement test and ground support equipment (GSE) to include flight hardware fixtures, automated test equipment, facilities infrastructure, vacuum systems, etc.
- Design user interfaces that make complex machines easy to use and troubleshoot.
- Create electrical, pneumatic, and fluid schematics.
- Provide innovative solutions to unique requirements and challenges faced by the team, which can range from specialized equipment to difficult installation locations.
- Perform electrical installation of valves, limit switches, potentiometers, transducers, etc.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in an engineering discipline.
- 1+ years of experience automating test systems.
- 1+ years of experience with instrumentation, data acquisition (DAQ) system design, or electronics test engineering.

##### PREFERRED SKILLS AND EXPERIENCE

- 1+ years of programming experience using Python, MATLAB, or C/C++.
- Experience with one or more of the following electrical test equipment: oscilloscopes, digital multimeters (DMM), DAQs, power supply, electronic load, spectrum analyzer, source measurement unit.
- Experience with programmable logic controllers (PLC).
- Experience in one or more of the following: electronics test rack design and build, DAQ setup and field measurements, build of electronic systems or test systems for local assembly or industrial applications.
- Extensive knowledge of various digital and analog interfaces including but not limited to: USB, VISA, TCP/IP, CAN bus, SPI, I2C, Modbus, analog-to-digital conversion.
- Experience troubleshooting interactions between software and hardware.
- Experience with the design, build, and activation of fluids, thermal, vacuum, structural or electromechanical systems.
- Understanding of metrology, sources of measurement error, and uncertainty analysis.
- Able to collaborate with a wide range of people and effectively work in a team.
- Sound verbal and written communication skills.

##### ADDITIONAL REQUIREMENTS

- Willing to work weekends and extended hours as needed.

### 3.78 Hardware Test Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Hardware Test Engineer (Starlink) |
| 팀/조직 | Starlink Satellite PCB Production Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 1+ years of experience with hardware development or electronics test engineering (internship experience is acceptable) |
| 고용형태 | Regular |
| 게시일 | 2026-05-27 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8565090002?gh_jid=8565090002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8565090002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**HARDWARE TEST ENGINEER (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact. As we continue to upgrade and expand the constellation, we’re looking for best-in-class engineers to join the team.

As a Hardware Test Engineer on Starlink, you’ll sit at the intersection of electrical, mechanical, thermal analysis, software, and antenna engineering - ultimately ensuring that our satellite hardware can withstand the harsh environment of space and maintain communication with millions of users on a global scale. You will spearhead the development and deployment of advanced, automated electrical test systems which span an array of technical domains, such as high-speed digital communications, network and power systems integration, RF engineering, avionics, networked computing, power electronics, failure investigation, on-orbit reliability assurance, and automated testing frameworks.

##### RESPONSIBILITIES

- Work with a cross-discipline team including electrical, mechanical, and software engineers to conceptualize and develop test systems used to test and validate flight hardware
- Define, document and present test system requirements, coverage, designs and operational strategies
- Design and produce test assets such as test racks, electrical panels, electrical test fixtures, harnessing, connectors, PCBAs, machinery, tools, processes, etc.
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Drive continual improvements to our designs by building physical and digital tools to analyze data collected both on-orbit and in production
- Utilize software tools (Python) to interact with units under test, test equipment, instrumentation, field data, and production documentation systems
- Get hands-on and support hardware through production, satellite integration, and flight
- Understand all products and processes that require the systems for which they have developed and/or are responsible for.
- Challenge assumptions and work to find simple solutions to complex problems
- Ensure work is conducted and systems are designed/produced in compliance with appropriate safety requirements (UL, NFPA, ANSI, IEC, Etc.)

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, physics or other STEM discipline
- 1+ years of experience with hardware development or electronics test engineering (internship experience is acceptable)

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree in electrical engineering, computer engineering, or similar engineering degree
- Experience analyzing circuits and developing functional test plans
- Thorough understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Thorough understanding of electronics reliability and failure mechanisms
- Experience designing and troubleshooting PCBAs
- Strong understanding of computers and programming languages (Python, C/C++, TwinCAT)
- Experience with the testing and/or characterization of RF: components, circuits, PCBAs, antennas, systems, etc.
- Experience with test equipment and measurement techniques to verify and validate product requirements (oscilloscope, multimeter, electronic load, spectrum analyzer, network analyzer, vector signal generator, source measurement unit, etc.)
- Thorough understanding and experience in environmental testing such as HALT/HASS, thermal, vibration and TVAC
- Experience with PLC hardware and/or software
- Experience with the design/deployment of functional safety systems
- Experience working with pressure, temperature and flow measurement devices
- Demonstrated ability to work in a highly cross-functional role
- Exceptional organizational, teamwork, and written/verbal communication skills to collaborate across multidisciplinary teams in fast-paced, dynamic environments

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines
- Some roles may require working on an “on-call” basis on a weeklong rotational schedule (On-Orbit Reliability only)

### 3.79 Integration & Test Engineer, AI Satellites (Starmind)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Integration & Test Engineer, AI Satellites (Starmind) |
| 팀/조직 | Starmind - Compute and Payloads |
| 근무지 | Bastrop, TX |
| 경력 요건 | 1+ years of design and/or hands-on manufacturing experience (internships/project experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-08-18 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8727656002?gh_jid=8727656002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8727656002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**INTEGRATION AND TEST ENGINEER, AI SATELLITES (STARMIND)**

SpaceX is leveraging its experience deploying and operating the world’s largest satellite constellation to develop Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth. Realizing this vision demands highly reliable, high performance electrical compute hardware, solar power systems, thermal radiators, and more. These systems must operate in the extreme environment of space while delivering the connectivity, control, power distribution, and processing needed for orbital AI inference.

The Starmind team designs, builds, and operates the orbital compute fabric of the future. We develop nearly every key piece of technology in house – from the satellites’ flight computers and power systems to the fully custom compute electronics, memory, and networking that form the brain of our on-orbit data centers. As a Integration & Test Engineer on the Starmind team, you’ll have ownership over the entire manufacturing line for the hardware that enables advanced on-orbit AI processing and data center workloads. Your work spans the assembly, integration, and testing of industry-leading compute electronics, memory, and networking in order to achieve required domain sizes and processing workloads.

##### RESPONSIBILITIES

- Manage physical infrastructure of test integration and operations
- Mechanical design of infrastructure and tooling for test integration and operations
- Evaluate proposed designs for manufacturability and integration
- Interface with both engineers, specialists, and technicians to optimize testing operations
- New vehicle integration into new and existing infrastructure
- Enable day-to-day execution of vehicle integration and test flow to serve our customers
- Evaluate non-conformances to determine root cause and create actionable items and system improvements

##### BASIC QUALIFICATIONS

- Bachelor's degree in an engineering discipline
- 1+ years of design and/or hands-on manufacturing experience (internships/project experience is applicable)

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree in an engineering discipline
- Experience with MATLAB, Python, or another programming language
- Experience with integration and testing of propulsion, thermal, electrical and/or structural systems
- Experience integrating avionics systems
- Proficiency in NX/CATIA/SolidWorks or any industry standard CAD design tools
- Experience writing test plans, procedures, and providing go/no-go judgment and rationale
- Experience in a production environment
- Documentation and configuration management experience
- Demonstrated engineering intuition, critical thinking, and comfort with ambiguity

##### ADDITIONAL REQUIREMENTS

- Some travel to other SpaceX sites may be required as needed, up to 15%
- Must be willing to work extended hours and/or weekends as needed to meet mission-critical deadlines
- This position is very hands-on and requires one to be on their feet for extended periods of time, up to 4 hours at a time
- Will often work side by side with our technicians and must be able to climb ladders, stoop, bend, crawl, and work in tight spaces

### 3.80 Lead Avionics Integration & Test Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Lead Avionics Integration & Test Engineer (Starshield) |
| 팀/조직 | Starshield Production |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 2+ years of professional experience in testing or hardware development |
| 고용형태 | Regular |
| 게시일 | 2026-09-18 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8818984002?gh_jid=8818984002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8818984002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**LEAD AVIONICS INTEGRATION & TEST ENGINEER (STARSHIELD PRODUCTION)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

In this role, you will lead a portion of the team responsible for designing, developing, troubleshooting, and maintaining the hardware test systems used to develop, produce and qualify our satellites. As the lead, you would cultivate your direct reports to develop electrical, RF, and software solutions that quickly and thoroughly validate each component of satellite hardware. Our engineers thrive in this multidisciplinary environment with ever-changing needs as we strive to make a significant contribution to the capabilities of our nation for the decades to come.

Our development timelines are quick, and you and your team will need to rigorously explore solutions for previously unsolved or unknown problems. Every day we push the limits of what is possible through innovation, determination, and teamwork to drive the mission to success.

##### RESPONSIBILITIES

- Provide strong technical leadership with a focus on continuous improvement.
- Manage projects and delegate responsibilities effectively to complete work on time.
- Determine team goals to effectively implement testing solutions.
- Develop and enforce processes to standardize test system deliverable expectations.
- Develop highly reliable autonomous test systems.
- Own all aspects of test development, including requirements evaluation, system development, subsystem testing, and factory integration.
- Collaborate with teams, lead projects, and continuously drive improvement in hardware testing.
- Create modular, reusable software in Python to automate manufacturing processes and tests.
- Collaborate directly with the design and manufacturing engineers to validate flight hardware.
- Actively maintain tests that support rapid design iteration of flight hardware and software.
- Develop test infrastructure that enables scaling to large numbers of devices under test.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, physics or another engineering discipline.
- 2+ years of professional experience in testing or hardware development.
- 1+ years of leadership experience leading teams, projects or people.

##### PREFERRED SKILLS AND EXPERIENCE

- 5+ years of professional design and/or hands-on manufacturing experience.
- 3+ years of prior leadership experience leading teams, projects or people.
- Master's degree in engineering or related discipline.
- Experience leading a team of diverse individuals.
- Excellent communication and organizational skills both written and verbal.
- Thorough knowledge of electrical systems.
- Thorough knowledge of computer architecture and networks.
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals.
- Experience developing, debugging, and deploying electrical test systems that have been used in real-world applications/projects.
- Ability to work effectively in a dynamic environment with changing needs and requirements.

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours as needed to support mission-critical objectives.
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing.

### 3.81 Lead Avionics Test Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Lead Avionics Test Engineer (Starshield) |
| 팀/조직 | Components Test - Starshield |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 2+ years of professional design and/or hands-on manufacturing experience with aerospace vehicles/payloads, automotive, aircraft, or marine assemblies |
| 고용형태 | Regular |
| 게시일 | 2026-09-09 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8788215002?gh_jid=8788215002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8788215002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**LEAD AVIONICS TEST ENGINEER (STARSHIELD)**

Starshield is a satellite development program focused on efforts in earth observation, communications, and hosted payloads that enable innovation in national security efforts.

The Starshield Components Test Team develops test solutions for the most cutting-edge, high-volume, communication satellites and ground stations in the world! We are looking for a Lead Avionics Test Engineer to drive complex electrical test problems to resolution. As a lead on this team, you would cultivate your direct reports to develop electrical, mechanical, optical, RF, and software solutions that quickly and thoroughly validate that each component of hardware on our products will survive deployment and functionality in use, whether in orbit or on earth. Our engineers are endlessly curious, love to learn and try out new things, and work collaboratively across disciplines in a dynamic environment with changing needs as we strive to deliver high-impact technology on a global scale.

##### RESPONSIBILITIES

- Provide strong technical leadership with a focus on continuous improvement
- Manage projects and delegate responsibilities effectively to complete work on time
- Determine team goals to effectively implement testing solutions
- Develop and enforce processes to standardize test system deliverable expectations
- Develop highly reliable autonomous test systems
- Own all aspects of test development, including requirements evaluation, system development, subsystem testing, and factory integration
- Collaborate with teams, lead projects and continuously drive improvement in hardware testing
- Create modular, reusable software in Python to automate manufacturing processes and tests
- Collaborate directly with the design and manufacturing engineers to validate flight hardware
- Actively maintain tests that support rapid design iteration of flight hardware and software
- Develop test infrastructure that enables scaling to large numbers of devices under test

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, physics or other engineering discipline
- 2+ years of professional design and/or hands-on manufacturing experience with aerospace vehicles/payloads, automotive, aircraft, or marine assemblies.
- 1+ years of prior leadership experience leading teams, projects or people.

##### PREFERRED SKILLS AND EXPERIENCE

- Experience leading a team of diverse individuals
- Excellent communication skills both written and verbal
- Thorough knowledge of electrical systems
- Thorough knowledge of computer architecture and networks
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals
- Developed, debugged and deployed electrical test systems that have been used in real world applications/projects
- Ability to work effectively in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours as needed
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing.

### 3.82 Lead Development Test Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Lead Development Test Engineer (Starlink) |
| 팀/조직 | Starlink Engineering Bastrop - Dev Ops |
| 근무지 | Bastrop, TX |
| 경력 요건 | 3+ years of hands-on design, analysis, build, and test |
| 고용형태 | Regular |
| 게시일 | 2026-09-22 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8831263002?gh_jid=8831263002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8831263002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**LEAD DEVELOPMENT TEST ENGINEER (STARLINK)**

SpaceX is looking for a Lead Development Test Engineer to oversee a team responsible for development and qualification test of satellite hardware in Bastrop. This individual owns design, activation, safety, and reliability of thermal, fluids, chamber, structural, and vibration test capability (HASS, HALT, TVAC, static/dynamic/vibe). The role spans design, analysis, and manufacturing. You will take large-scope projects from early trades through implementation, define processes, drive requirements, and activate systems that meet the bar.

##### RESPONSIBILITIES

- Lead a team of engineers enabling rapid hardware development through test — thermal, fluids, environmental chambers, structural, vibration, and dynamic test
- Oversee and own development-focused thermal chambers (HASS / HALT) and, as capability stands up, TVAC — hardware, fixturing, profiles, instrumentation, controls/dashboards, safety
- Oversee structural, vibration, pressure, and related mechanical test: test article and stand configuration, boundary conditions, schematics, CONOPS
- Act as technical decision maker and advisor to the team
- Coach and develop direct reports; set clear goals
- Develop, document, and implement cross-functional testing solutions (capability, coverage, safety)
- Design and implement GSE: fixtures, automated test equipment, facilities infrastructure
- Operate and activate stands with engineers and technicians; partner with Development Operations for fab (you do not own technician people ops)

##### BASIC QUALIFICATIONS

- Bachelor’s degree in mechanical engineering or other engineering discipline
- 3+ years of hands-on design, analysis, build, and test
- 2+ year leading a product development, manufacturing engineering, or project team

##### PREFERRED SKILLS AND EXPERIENCE

- 2+ years of experience with CAD, FEA, and/or FEM
- Professional test experience (development test, environmental test, qual, or I&T)
- Experience with thermal HASS and/or HALT chambers (ran, specified, or owned campaigns)
- Experience with structural and/or vibration testing (static, dynamic, vibe, or equivalent)
- TVAC / thermal-vacuum campaigns (owned or operated)
- Both thermal-chamber and structural/vibe campaigns (not only one)
- Design, build, and activation of fluids, thermal, vacuum, structural, or electromechanical systems
- Full-cycle ownership of a hardware or test campaign from concept through implementation
- Hazardous systems (high pressure, high energy, fluids)
- Chamber automation, profiles, fixturing, DAQ (strain, PT, load, TC), NCR closure
- Automation / scripting (Python, C++, SQL, PLC)
- NX, SolidWorks, EPLAN
- Strong desire to mentor and develop engineers

##### ADDITIONAL REQUIREMENTS

- Willing to work weekends and extended hours as needed

### 3.83 Lead Electrical Test Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Lead Electrical Test Engineer (Starlink) |
| 팀/조직 | Starlink Engineering Bastrop - Dev Ops |
| 근무지 | Bastrop, TX |
| 경력 요건 | 3+ years of experience in high-volume electrical or manufacturing test (ICT, flying probe, functional, or equivalent production board test) |
| 고용형태 | Regular |
| 게시일 | 2026-09-22 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8831286002?gh_jid=8831286002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8831286002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**LEAD ELECTRICAL TEST ENGINEER (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers, and the software that brings it all together.

As a Lead Electrical Test Engineer you are the technical owner of high-volume PCB electrical test at the Starlink factory in Bastrop: in-circuit test, flying probe, programs, multi-unit fixtures and racks, test PCBAs, coverage, and first-article. You spend a substantial share of time on the testers and technically lead test engineers, technicians, and specialists. You report to the Electrical Test Engineering Manager, who owns the organization, staffing, and the yield and throughput numbers.

##### RESPONSIBILITIES

- Own electrical test production program quality: in-circuit (Teradyne or equivalent) and flying-probe programs, fixtures, correlation, change control, and first-article for new products and panel revisions, including yield, false-fail / false-pass, and throughput.
- Design and own test fixtures and racks for multi-unit production test: mechanical structure, unit presentation, and electrical interface, designed for production rate and durability.
- Design and own test PCBAs: schematic, layout, bring-up, and fabrication/assembly of boards used in the test process.
- Debug yield, false-fail, and false-pass on the production floor; drive technical root cause with CAM and process engineering.
- Develop and maintain Design For Test (DFT) guidelines and work with design and CAM teams to implement them on new panels.
- Develop test strategies, perform test coverage analyses, and conduct formal test strategy reviews with peer teams.
- Write or maintain automation software to interact with testers, instrumentation, and production documentation systems.
- Technically lead test engineers, technicians, and specialists on programs, fixtures/racks, test PCBAs, and debug.
- Spend a substantial share of time on individual technical work (programs, fixtures/racks, test PCBAs, equipment).
- Travel to other SpaceX factories to transfer working production programs and fixtures as needed.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, mechanical engineering, or other engineering discipline.
- 3+ years of experience in high-volume electrical or manufacturing test (ICT, flying probe, functional, or equivalent production board test).
- 2+ years of expereince mentoring engineers on a test process.

##### PREFERRED SKILLS AND EXPERIENCE

- High-volume PCB or PCBA production test in a factory (yield, escapes, units per hour).
- Hands-on fixture and multi-unit rack design (mechanical and electrical) used in production.
- Designed and released test PCBAs (schematic and layout) and owned fabrication and assembly.
- Hands-on in-circuit test (ICT / Teradyne or equivalent) and/or flying probe: programs, fixtures, and debug.
- Experience analyzing circuits, developing functional or in-circuit test plans, and performing test coverage analysis.
- Experience with test equipment and measurement techniques (oscilloscope, multimeter, electronic load, source measurement unit, etc.).
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage.
- Understanding of metrology, sources of measurement error, and uncertainty analysis.
- Programming experience (Python, C/C++) for tester automation.
- Experience interacting with repositories using Git.
- Experience closing a yield, coverage, or throughput gap with data on a production test process.

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines.

### 3.84 Lead Software Engineer, Components Test (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Lead Software Engineer, Components Test (Starshield) |
| 팀/조직 | Components Test - Starshield |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 5+ years of development experience in object-oriented language |
| 고용형태 | Regular |
| 게시일 | 2026-10-15 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8827702002?gh_jid=8827702002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8827702002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**LEAD SOFTWARE ENGINEER, COMPONENTS TEST (STARSHIELD)**

Starshield is a satellite development program focused on efforts in earth observation, communications, and hosted payloads that enable innovation in national security efforts. The Starshield Satellite Hardware Test Team develops test solutions for the most cutting-edge, high volume communication satellites and ground stations in the world. Testing is a fundamental quality check and last line of defense before our products are installed for flight.

As Lead Software Engineer, you will have the unique opportunity to lead the design and development of test software infrastructure that will validate the performance of these components in a cross-disciplinary environment. You will be expected to create new test systems and infrastructure from the ground up to test hardware, software, and the interface between the two. Our engineers are endlessly curious, love to learn and try out new things, and work collaboratively across disciplines in a dynamic environment with changing needs as we strive to deliver high-impact technology on a global scale.

##### RESPONSIBILITIES

- Provide strong technical leadership with a focus on continuous improvement
- Manage projects and delegate responsibilities effectively to complete work on time
- Determine team goals to effectively reduce software maintenance burden
- Develop modular, reusable test and automation software in Python and similar languages for manufacturing and engineering design verification
- Write automation software to interact with flight hardware, test equipment, instrumentation, and production documentation systems
- Develop custom automation solutions to engineering and manufacturing challenges using a combination of embedded electronics and innovative hardware
- Develop algorithms to analyze complex test data to determine if components have met acceptance criteria
- Maintain and troubleshoot existing automation infrastructure and work with partner teams to determine and correct root cause of failures
- Define and implement project plans, manage milestones and hold reviews to assure reliable test systems are delivered to production

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, computer engineering, physics or engineering discipline
- 5+ years of development experience in object-oriented language
- 2+ years of development experience in Python
- 2+ years of experience with Linux operating systems

##### PREFERRED SKILLS AND EXPERIENCE

- Experience leading a team of diverse individuals
- Excellent communication skills both written and verbal
- Experience with control feedback loop design and implementation
- Experience developing, debugging, and deploying software used in real-world applications
- Experience with continuous integration and agile development
- Extensive knowledge of digital and analog interfaces, including GPIB, USB, VISA, TCP/IP, VLAN, CAN bus, SPI, I2C, Modbus, and analog-to-digital conversion
- Experience troubleshooting interactions between software and hardware, such as network devices and lab instrumentation
- Experience automating processes and testing to improve manufacturing yields and reduce production time
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Knowledge of computer architecture and networks
- Creative approach to problem solving, exceptional analytical skills and engineering fundamentals

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends as needed
- Note that an active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.85 Principal Test Engineer, Compute Payload (Starmind)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Principal Test Engineer, Compute Payload (Starmind) |
| 팀/조직 | Starmind - Test |
| 근무지 | Bastrop, TX |
| 경력 요건 | 10+ years of experience in a manufacturing or test environment demonstrating automation control accomplishments via professional work experience, project/res... |
| 고용형태 | Regular |
| 게시일 | 2026-10-21 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8905802002?gh_jid=8905802002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8905802002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**PRINCIPAL TEST ENGINEER, COMPUTE PAYLOAD (STARMIND)**

SpaceX is leveraging its experience deploying and operating the world’s largest satellite constellation to develop Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth. Realizing this vision demands highly reliable, high performance compute hardware systems which must operate in the extreme environment of space.

The Starmind team designs, builds, and operates the orbital compute fabric of the future. We develop nearly every key piece of technology in house – from the satellites’ flight computers and power systems to the fully custom compute electronics, memory, and networking that form the brain of our on-orbit data centers.

 As a Principal Test Engineer on the Starmind Compute Payload team, you’ll have ownership over the system which validates the hardware that enables advanced on-orbit AI processing and data center workloads. You will dive into technical details, drive architecture and design trades, mentor engineers, and build the team’s technical bar. Beyond test & automation design, you will analyze, validate, and troubleshoot power and fluid systems for test; define processes; design fixtures and tools. Critically, you will use your experience to identify opportunities to improve both products and processes to unlock aggressive production ramp targets.

##### RESPONSIBILITIES

- Design and implement test processes which seamlessly integrate into electro-mechanical assembly line with rapid iteration
- Create sustainable, automated test systems which have robust mechanical and software systems
- Manage physical infrastructure of test integration and operations
- Interface with engineers, specialists and technicians to optimize testing operations
- Collaborate with the mechanical design team and end users to incorporate designs for test optimization
- Lead development tests ensuring incremental milestones for the production ramp are met
- Track manufacturing system key metrics around rate, cost, and quality
- Identify tooling and hardware requirements, design and implement them into production processes.  Rapidly iterate by evaluating non-conformances to determine root cause and drive test optimization

##### BASIC QUALIFICATIONS

- Bachelor's degree in an engineering discipline
- 10+ years of experience in a manufacturing or test environment demonstrating automation control accomplishments via professional work experience, project/research-based student experience, or a combination of both

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in an engineering discipline
- Demonstrated ability to mentor engineers and lead technical teams without relying solely on formal authority
- Demonstrated experience working in a highly adaptive and iterative environment
- Experience with integration and testing of propulsion, thermal, electrical and/or structural systems
- Experience transitioning products from design to manufacturing and test validation, and scaling to high volume as part of a cross-functional team
- Proficiency in NX/CATIA/SolidWorks or any industry standard CAD design tools
- Experience with process qualifications
- Ability to design tooling for high-volume manufacturing
- Demonstrated experience implementing automation into test processes
- Experience working with and defining requirements for ERP, MRP, and MES systems
- Knowledge and experience with testing of pressurized fluid/gas systems
- Experience with instrumentation and data acquisition

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends as needed
- Ability to lift up to 25lbs.
- Ability to travel for short and extended trips as needed - up to 15% travel
- This position is very hands-on and requires one to be on their feet for extended periods of time, up to 4 hours at a time
- Will often work side by side with our technicians and must be able to climb ladders, stoop, bend, crawl, and work in tight spaces

### 3.86 RFIC Test Engineer (Starshield Silicon)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | RFIC Test Engineer (Starshield Silicon) |
| 팀/조직 | Starshield Hardware Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 2+ years of research or industry experience in RF/microwave circuit design or characterization |
| 고용형태 | Regular |
| 게시일 | 2026-12-03 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8971801002?gh_jid=8971801002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8971801002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**RFIC TEST ENGINEER (STARSHIELD SILICON)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads. As an engineer on the Starshield team, you will be working on advanced development programs in support of U.S. National Security.

We are seeking motivated, proactive, and intellectually curious RFIC Test Engineers who will work alongside world-class cross-disciplinary teams (design, systems, firmware, architecture, validation, product engineering, manufacturing and production). In this role, you will be on a team working on multiple silicon projects that are driving more integration, lower power, mixed signal architectures and advanced silicon technology for deployment in space and ground infrastructures. You will be an integral part of the RFIC team and lead the RFIC pre silicon and post silicon bring-up, characterization and validation at the technical level and will work with RFIC/mixed signal designers and product engineers on full product life cycle of custom RFIC chips.

##### RESPONSIBILITIES

- Characterize and analyze full RFIC and SOC performance
- Develop Python test scripts and perform chip bring up and characterization
- Assist in the development of automated test equipment for lab measurements
- Develop RF/microwave test setups and evaluation boards
- Work closely with manufacturing engineers and foundries on production testing of RFIC chips, Avionics components and systems
- Simulate/model RFIC chips, working with system architects, modem/DSP and ASIC engineers to partition functions between hardware and software domains
- Derive test HW specifications for the RFIC chips
- Evaluate and characterize prototypes and RF components
- Provide comprehensive documentation and collaborate and developing datasheet for RFIC chips

##### BASIC QUALIFICATIONS

- Bachelor’s degree in an engineering discipline
- 2+ years of research or industry experience in RF/microwave circuit design or characterization
- 1+ years of experience in Python

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in an engineering discipline with emphasis in RF/microwave circuit or electromagnetic theory
- Familiar with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance at microwave frequencies
- Experience with design and measurements of linear and non-linear circuits such as tpower amplifiers, low noise amplifiers, mixers, filters and PLLs
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- Thorough understanding of RF active and passive components
- RF/microwave design using ADS, HFSS, AWR or similar
- Understanding of electromagnetic propagation and antenna systems
- Schematic and layout using Altium Designer or other PCB design tools
- Experience in Matlab, Python, C++ or equivalent tools for modeling and analyzing RF systems
- Python and/or LabVIEW programming experience for test automation

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.87 Server Hardware Systems Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Server Hardware Systems Engineer (Starlink) |
| 팀/조직 | Starlink Site Reliability Engineering |
| 근무지 | Palo Alto, CA; Bastrop, TX; Redmond, WA; Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in server hardware operations, data center operations, or site reliability engineering in lieu of a... |
| 고용형태 | Regular |
| 게시일 | 2026-11-10 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8934113002?gh_jid=8934113002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8934113002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SERVER HARDWARE SYSTEMS ENGINEER (STARLINK)**

Starlink delivers high-speed, low-latency internet to millions of people around the world, and the network depends on a global fleet of servers running in data centers and points of presence (PoPs). The Starlink Site Reliability Engineering (SRE) team is hiring a Server Hardware Systems Engineer to own the health of this fleet as it scales rapidly. You will own the server hardware lifecycle from issue detection, to repair, through recovery. You will build the telemetry, alerting, and automation that let a small team operate a very large fleet, and coordinate with network operations, field technicians, hardware vendors, and data center partners to get failed hardware repaired and back into service quickly. You will also use fleet reliability data to shape server design, selection, and qualification for new sites across both commercial-off-the-shelf (COTS) and custom-designed server platforms. The right engineer for this job is one who is automation-first. Our goal is to scale operations for server hardware through excellent tooling, and automated process. While this role is primarily located in our offices (not in data center facilities), you are welcome and encouraged to spend time in the field with Starlink data center engineering teams

##### RESPONSIBILITES

- Own the end-to-end hardware repair lifecycle for the Starlink server fleet and its components (CPUs, memory, SSDs, NICs, optics, and power supplies): triage alerts, isolate failures to the component level, and drive safe removal from production, repair, validation, and return to service
- Manage vendor support cases and coordinate on-site work with data center remote hands and field technicians, including parts delivery, site access, and return of failed parts for warranty replacement or failure analysis
- Build the software and automation behind that path: hardware telemetry and alerting (BMC and Redfish exporters, node-level metrics, log collection), removal of manual steps from diagnostics, production drain and return, alert silencing, and post-repair validation, and component-level tracking from detection to recovery
- Define, measure, and report fleet hardware metrics, including Mean Time to Respond, Repair, and Recover (p50 and p90), backlog trends, and component failure rates, and publish regular status updates to stakeholders.
- Write runbooks, methods of procedure (MOPs), and training material so NOC and field technicians can resolve common hardware incidents
- Validate new server hardware before it enters production, including burn-in, firmware, and configuration checks, and use fleet failure trends to drive server design, selection, qualification, and corrective action with vendors and hardware engineering

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, computer engineering, electrical engineering, information technology, or another STEM discipline; OR 2+ years of professional experience in server hardware operations, data center operations, or site reliability engineering in lieu of a degree
- 1+ years of professional experience troubleshooting and repairing enterprise server hardware in a production environment
- 1+ years of professional experience administering Linux systems
- Experience writing scripts or software in at least one language, such as Python, Go, or Bash

##### PREFERRED SKILLS AND EXPERIENCE

- 3+ years of experience operating a large server fleet in production data center environments
- Hands-on experience diagnosing and replacing server components such as CPUs, DIMMs, NVMe SSDs, NICs, transceivers, power supplies, and system boards
- Experience with out-of-band management and baseboard management controllers (e.g., HPE iLO, Dell iDRAC, OpenBMC) using Redfish and IPMI
- Proficiency with Linux hardware diagnostics, such as kernel and machine check logs, EDAC, ipmitool, smartctl, nvme-cli, ethtool, etc
- Software development experience in Python or Go, including building production tools, services, and automation
- Experience building monitoring and alerting with Prometheus, Grafana, and Alertmanager, including writing custom exporters
- Experience operating Kubernetes clusters, including node lifecycle tasks such as cordoning, draining, and replacing nodes
- Experience with server networking, including NICs, optics, cabling, and link-level troubleshooting
- Experience managing vendor support cases, RMAs, and warranty processes, and coordinating remote hands across multiple data centers and time zones
- Familiarity with firmware management, TPM enrollment, secure boot, UEFI, and server provisioning at scale
- Experience designing operational workflows in ticketing systems, and building dashboards for operational metrics such as MTTR and backlog size
- Experience with server hardware qualification, burn-in testing, or new product introduction
- Excellent written and verbal communication skills, with the ability to drive work to completion across teams, vendors, and time zones
- Ability to work in a fast-paced environment and manage multiple concurrent repairs across regions

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed to support hardware around the world.
- Must be willing to participate in an on-call rotation for hardware issues.
- Must be willing to travel domestically and internationally to data centers and other Starlink sites as needed, and must hold or be able to obtain a valid passport.
- Must be able to work in data center environments for extended periods, including standing, kneeling, and working in loud, variable-temperature conditions.
- Must be able to lift, push, and pull 50lbs.

### 3.88 Software Development Test Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Development Test Engineer (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | 1+ years of professional test experience within electrical, mechanical, and/or aerospace engineering |
| 고용형태 | Regular |
| 게시일 | 2026-08-05 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8675233002?gh_jid=8675233002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8675233002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE DEVELOPMENT TEST ENGINEER (STARLINK)**

At SpaceX, we are leveraging our experience in building rockets and spacecraft to deploy Starlink, the world's most advanced broadband internet system. Starlink is the world's largest satellite constellation, providing fast, reliable internet to millions of users worldwide. Our mission is to design, build, test, and operate all parts of the system, including thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that integrates it all. We are just beginning to explore Starlink's potential global impact and are seeking top-tier engineers to help maximize its utility for communities and businesses around the globe.

As a Software Development Test Engineer for Starlink, you will be responsible for designing and building “hardware-in-the-loop” (HIL/HITL) test systems. These systems allow for Starlink software engineers to build technologies such as space laser mesh networks, next-generation phased array antennas, advanced collision avoidance algorithms, and much more. You will be working with a multidisciplinaryteam on efforts such as constructing a platform to test industrial ground antennas, high-power amplifiers, ground-to-space lasers, and more. You will also be collaborating closely with internal and external stakeholders to ensure that we provide a highly effective, user-friendly integrated test platform.

##### RESPONSIBILITIES

- Design, build, and maintain highly reliable hardware-in-the-loop (HIL/HITL) testbeds—including surrounding infrastructure, tooling, and support equipment—for the Starlink software continuous integration system
- Develop test cases and create simulation environments that replicate on-orbit scenarios to deliver flight-like testing capabilities
- Ensure all software has an appropriate level of test coverage, balancing reliability, velocity and safety
- Pioneer innovative strategies to scale the HITL fleet in accordance with the Starlink software organization’s growing test demands
- Analyze and troubleshoot HITL test results to identify testbed issues and prevent software bugs from reaching production

##### BASIC QUALIFICATIONS

- Bachelor’s degree in software, electrical, mechanical, aerospace, or a related engineering discipline
- 1+ years of professional test experience within electrical, mechanical, and/or aerospace engineering
- Development experience in Python
- Experience in CI/CD pipeline development

##### PREFERRED SKILLS AND EXPERIENCE

:

- Experience with integration and testing of electrical, electromechanical, RF, and/or high voltage systems
- Experience with electrical test equipment such as oscilloscopes, DAQs, electronic loads, and spectrum analyzers
- Experience with 3D CAD software for design, modeling, and manufacturing applications
- Experience with programmable logic controllers (PLCs)
- Experience with communication protocols including USB, VISA, CAN bus, SPI, I2C, and Modbus
- Experience working with networking hardware and troubleshooting layers 2-4 of the OSI-model
- Strong skills in troubleshooting, debugging, performance optimization, and unit testing
- Solid fundamental knowledge of networks, electronics, RF communications, math, and physics
- Experience with simulation software and data analysis
- Excellent organizational and communication skills
- Ability to learn quickly and work effectively in a dynamic environment

##### ADDITIONAL REQUIREMENTS

- Must be willing to work all shifts, overtime, and/or weekends as needed

### 3.89 Software Engineer, Components (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Components (Starshield) |
| 팀/조직 | Components Test - Starshield |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-09 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8625617002?gh_jid=8625617002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8625617002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, COMPONENTS (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The Starshield Test team develops test and manufacture processes for the most advanced spacecraft components in the world. Our engineers serve as software and hardware experts for the flight control devices and mechanisms that drive the critical capabilities on our satellites - from inertial control devices, to network hardware and more. We design software and build the systems that test the flight components for maximum performance and reliability in extreme environments, with mission success being imperative.

Testing is a fundamental quality check and last line of defense before our products are installed for flight. As a Software Engineer, you will have the unique opportunity to design and develop test software infrastructure that will validate the performance of these components in a cross-disciplinary environment. You will be expected to create new test systems and infrastructure from the ground up including hardware, software, and the interface between the two.

We are looking for people who excel at solving complex problems, maintain a high sense of urgency in their work, and contribute as a team player to build new capabilities and innovate in our testing approach.

##### RESPONSIBILITIES

- Develop modular, reusable test and automation software in Python and similar languages for manufacturing and engineering design verification
- Write automation software to interact with flight hardware, test equipment, instrumentation, and production documentation systems
- Develop custom automation solutions to engineering and manufacturing challenges using a combination of embedded electronics and innovative hardware
- Develop algorithms to analyze complex test data to determine if components have met acceptance criteria
- Maintain and troubleshoot existing automation infrastructure and work with partner teams to determine and correct root cause of failures
- Define and implement project plans, manage milestones and hold reviews to assure reliable test systems are delivered to production

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in C, C++, or Python; or full stack software development experience

##### PREFERRED SKILLS AND EXPERIENCE

- Extensive knowledge of Linux and Windows operating systems
- Experience with configuration management and version control software
- Experience with continuous integration and agile development
- Experience automating processes and testing to improve manufacturing yields and reduce production time
- Experience developing application, test, or automation software in an interdisciplinary environment
- Experience with control feedback loop design and implementation
- Experience with numerical analysis techniques and signal processing in multiple domains
- Extensive knowledge with a range of digital and analog interfaces including GPIB, USB, VISA, TCP/IP, VLAN, CAN bus, SPI, I2C, Modbus, analog-to-digital conversion
- Experience troubleshooting interactions between software and hardware such as network devices and lab instrumentation
- Experience with spacecraft fluid systems
- Experience with high power electrical systems
- Experience with electro-mechanical systems
- Experience with embedded hardware product development

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends as needed
- Note that an active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.90 Software Engineer, Components Test (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Components Test (Starshield) |
| 팀/조직 | Components Test - Starshield |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-09 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8625615002?gh_jid=8625615002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8625615002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, COMPONENTS TEST (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The Starshield Test team develops test and manufacture processes for the most advanced spacecraft components in the world. Our engineers serve as software and hardware experts for the flight control devices and mechanisms that drive the critical capabilities on our satellites - from inertial control devices, to network hardware and more. We design software and build the systems that test the flight components for maximum performance and reliability in extreme environments, with mission success being imperative.

Testing is a fundamental quality check and last line of defense before our products are installed for flight. As a Software Engineer, you will have the unique opportunity to design and develop test software infrastructure that will validate the performance of these components in a cross-disciplinary environment. You will be expected to create new test systems and infrastructure from the ground up including hardware, software, and the interface between the two.

We are looking for people who excel at solving complex problems, maintain a high sense of urgency in their work, and contribute as a team player to build new capabilities and innovate in our testing approach.

##### RESPONSIBILITIES

- Develop modular, reusable test and automation software in Python and similar languages for manufacturing and engineering design verification
- Write automation software to interact with flight hardware, test equipment, instrumentation, and production documentation systems
- Develop custom automation solutions to engineering and manufacturing challenges using a combination of embedded electronics and innovative hardware
- Develop algorithms to analyze complex test data to determine if components have met acceptance criteria
- Maintain and troubleshoot existing automation infrastructure and work with partner teams to determine and correct root cause of failures
- Define and implement project plans, manage milestones and hold reviews to assure reliable test systems are delivered to production

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in C, C++, or Python; or full stack software development experience

##### PREFERRED SKILLS AND EXPERIENCE

- Extensive knowledge of Linux and Windows operating systems
- Experience with configuration management and version control software
- Experience with continuous integration and agile development
- Experience automating processes and testing to improve manufacturing yields and reduce production time
- Experience developing application, test, or automation software in an interdisciplinary environment
- Experience with control feedback loop design and implementation
- Experience with numerical analysis techniques and signal processing in multiple domains
- Extensive knowledge with a range of digital and analog interfaces including GPIB, USB, VISA, TCP/IP, VLAN, CAN bus, SPI, I2C, Modbus, analog-to-digital conversion
- Experience troubleshooting interactions between software and hardware such as network devices and lab instrumentation
- Experience with spacecraft fluid systems
- Experience with high power electrical systems
- Experience with electro-mechanical systems
- Experience with embedded hardware product development

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends as needed
- Note that an active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.91 Software Engineer, Development Test (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Development Test (Starlink) |
| 팀/조직 | Starlink Satellite Integration and Test |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-11-20 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8943795002?gh_jid=8943795002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8943795002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, DEVELOPMENT TEST AUTOMATION (STARLINK)**

As a software engineer on the development test automation team you will design, build, and automate test systems to support the development and production of satellite payloads, propulsion systems, mechanisms, and more. Your focus will be on developing software solutions that combine satellite hardware, vacuum systems, high-power test equipment, instrumentation, data acquisition, and production systems to enable test capabilities. These test systems enable subscale testing of components, support iteration on designs for future vehicles, qualify new hardware before flight, and verify production flight hardware.

Aerospace experience is not required to be successful here – engineers on this team are curious, collaborative, love to learn new things, and work effectively in a dynamic environment to deliver high-impact technology on a massive scale.

##### RESPONSIBILITIES

- Develop modular, reusable test and automation software in Python and similar languages for development and qualification testing
- Write automation software to interact with hardware, test equipment, instrumentation, and production systems
- Invent tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system
- Develop custom automation solutions to engineering challenges using a combination of embedded electronics and innovative hardware
- Design user interfaces that make complex machines and processes easy to use and troubleshoot

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in Python and/or C, C++

##### PREFERRED SKILLS AND EXPERIENCE

- Experience developing application, test, or automation software in an interdisciplinary environment
- Experience with configuration management and version control software
- Experience with instrumentation, data acquisition system design, or electronics test engineering
- Experience writing software that interacts with one or more of the following electrical test equipment: oscilloscopes, DMMs, DAQs, power supplies, electronic loads, spectrum analyzers, source measure units
- Experience troubleshooting interactions between software and hardware such as network devices and lab instrumentation
- Extensive knowledge of Linux and Windows operating systems, with a thorough knowledge of computer architecture and networks
- Experience with configuration management and version control software
- Experience in one or more of the following: electronics test rack design and build, data acquisition setup and field measurements, build of electronics systems or test systems for local assembly or industrial applications
- Extensive knowledge of a range of digital and analog interfaces including USB, VISA, TCP/IP, CAN bus, SPI, I2C, Modbus, analog-to-digital conversion
- Experience working with spacecraft, automotive, or other industrial hardware, such as high-powered electrical systems and ground-support equipment
- Solid fundamental knowledge of networks, electronics, RF communications, optics, math, and physics
- Strong skills in troubleshooting, debugging, and performance optimization

##### ADDITIONAL REQUIREMENTS

- Willing to work weekends and extended hours as needed

### 3.92 Software Engineer, HITL - Top Secret Clearance

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, HITL - Top Secret Clearance |
| 팀/조직 | Special Programs Missions |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 1+ year of experience in software development, developing applications in languages such as Python, C++, or Java |
| 고용형태 | Regular |
| 게시일 | 2026-08-31 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8749210002?gh_jid=8749210002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8749210002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, HITL - TOP SECRET CLEARANCE**

As a Software Engineer in Special Programs, you will design, develop, and test key aspects of an in-house solution for analysis, simulation, and prototyping of software in support of all SpaceX flight systems. You will have full ownership of new features in a scalable, high-performance application used to control and test flight systems. This is a high-impact role where you will work across the engineering groups to build a high-assurance system that accelerates the development and demonstration of cutting-edge software and hardware.

Aerospace experience is not required to be successful here - rather, we look for smart, motivated software engineers who enjoy taking on complex challenges, work well in dynamic environments, and care about software best practices. Our software is critical to future mission successes, and we have no shortage of interesting challenges that require innovative, cutting-edge solutions.

##### RESPONSIBILITIES

- Design and implement automated testing for hardware in the loop (HITL) and hardware out of the loop (HOOTL) software to ensure that deliverables meet target design criteria and operate within technical constraints
- Develop full-stack solutions to manage automated testing of vehicle subsystems leveraging simulation and flight software
- Contribute to test automation and CI/CD infrastructure
- Maintain the highest standards of excellence, never settling for the status quo

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, math, or an engineering discipline
- 1+ year of experience in software development, developing applications in languages such as Python, C++, or Java
- Experience with automated testing of hardware in the loop (HITL) or hardware out of the loop (HOOTL) software
- Experience with test automation and CI/CD pipelines

##### PREFERRED SKILLS AND EXPERIENCE

- Strong software design and development skills
- Professional experience in full-stack development of production web applications
- Experience with JavaScript libraries such as Lit, React, and Redux
- Experience with automated build and test frameworks such as Bamboo, Ansible, and Jenkins
- Familiar with monitoring tools such as Grafana or Elasticsearch
- Experience with containerized solutions such as Docker and Kubernetes
- Professional experience with Linux or Unix systems and tools
- Experience with database systems such as Postgres, MySQL, or Oracle
- Strong skills in debugging, performance optimization, data throughput analysis and unit testing
- Strong creative and innovative problem-solving skills
- Ability to work effectively in a dynamic environment by quickly adapting to changing needs and requirements
- Active Top Secret, Top Secret SCI, or DOE Level Q clearance, or the ability to obtain and maintain one

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol test
- Able to work extended hours and weekends when necessary to support proposal or critical project timelines

### 3.93 Software Engineer, Hardware Test & Automation (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Hardware Test & Automation (Starlink) |
| 팀/조직 | Starlink Satellite PCB Production Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-05-27 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8565155002?gh_jid=8565155002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8565155002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, HARDWARE TEST & AUTOMATION (STARLINK)**

As a Software Engineer on the Starlink Team, you will design software and build systems that test flight components and entire satellites for maximum performance and reliability in extreme environments, with mission success being imperative. Your focus will be on developing the automation and software solutions for the components and platforms that bring the Starlink Satellite to life. Our software engineers are responsible for the tools that enable rapid development and accurate testing of all Starlink hardware systems, with a continual focus on design, reliability, and innovation, from test hardware system designs to our software infrastructure. Our engineers serve as the experts for the flight control devices and mechanisms that drive the critical capabilities on our satellites - from inertial control devices to space lasers and more.

Aerospace experience is not required to be successful here – engineers on this team are curious, and collaborative, love to learn new things, and work effectively in a dynamic environment to deliver high-impact technology on a massive scale.

##### RESPONSIBILITIES

- Develop modular, reusable test and automation software in Python and similar languages for manufacturing and engineering design verification
- Write automation software to interact with flight hardware, test equipment, instrumentation, and production documentation systems
- Develop software that allows for test execution across multiple environments: hardware-in-the-loop (HITL, HIL) and virtualized hardware simulations
- Develop custom automation solutions to engineering and manufacturing challenges using a combination of embedded electronics and innovative hardware
- Develop algorithms to analyze complex test data to determine if components have met acceptance criteria
- Maintain and troubleshoot existing automation infrastructure and work with partner teams to determine and correct root cause of failures
- Define and implement project plans, manage milestones and hold reviews to assure reliable test systems are delivered to production
- Invent tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline; OR 2+ years of professional experience in software development in lieu of a degree
- Development experience in Python and/or C, C++

##### PREFERRED SKILLS AND EXPERIENCE

- Computer science degree
- Extensive knowledge of Linux and Windows operating systems, with a thorough knowledge of computer architecture and networks
- Experience with configuration management and version control software
- Experience with continuous integration and agile development
- Experience automating processes and testing to improve manufacturing yields and reduce production time
- Experience developing application, test, or automation software in an interdisciplinary environment
- Experience with control feedback loop design and implementation
- Experience with numerical analysis techniques and signal processing in multiple domains
- Extensive knowledge with a range of digital and analog interfaces including GPIB, USB, VISA, TCP/IP, VLAN, CAN bus, SPI, I2C, Modbus, analog-to-digital conversion
- Experience troubleshooting interactions between software and hardware such as network devices and lab instrumentation
- Experience with high power electrical systems, electro-mechanical systems and embedded hardware product development
- Experience with gathering and organizing data using tools such as SQL or interacting with REST APIs
- Experience with HTML/CSS for creating web applications and creating dashboards with tools such as grafana
- Strong software design and development skills
- Experience designing fault tolerant, distributed, or real-time systems
- Cross-context test design skills, ranging from simple unit tests through to integrated hardware-in-the-loop regression and exploratory tests
- Experience working with spacecraft, automotive, or other industrial hardware, such as high-powered electrical systems and ground-support equipment
- Ability to work independently or in a team, take initiative, and communicate effectively in a solution-oriented manner
- Solid fundamental knowledge of networks, electronics, RF communications, optics, math, and physics
- Strong skills in troubleshooting, debugging, and performance optimization
- Ability to work effectively in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends when needed

### 3.94 Software Engineer, Hardware Test & Automation (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Hardware Test & Automation (Starshield) |
| 팀/조직 | Starshield Production |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience in software development in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-06-01 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8574243002?gh_jid=8574243002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8574243002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, HARDWARE TEST & AUTOMATION (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads

As a Software Engineer on the Starshield Integration & Test team, your focus will be on developing integrated operations and automation infrastructure for the Hardware In The Loop (HITL) testbeds and production floor that bring the Starshield Satellites to life. Our software engineers are responsible for the tools that enable rapid development and accurate testing of all Starshield hardware systems, with a continual focus on design, reliability, and innovation, from test hardware system designs to our software infrastructure. Our engineers serve as the experts for the flight control devices and mechanisms that drive the critical capabilities on our satellites - from inertial control devices to space lasers and more. While your main ownership will be infrastructure related to testing, knowledge of the hardware being tested and understanding how our satellites work as a whole is essential.

Aerospace experience is not required to be successful here – engineers on this team are curious, and collaborative, love to learn new things, and work effectively in a dynamic environment to deliver high-impact technology on a massive scale.

##### RESPONSIBILITIES

- Develop modular, reusable test and automation software in Python and similar languages for manufacturing and engineering design verification
- Write automation software to interact with flight hardware, test equipment, instrumentation, and production documentation systems
- Develop software that allows for test execution across multiple environments: hardware-in-the-loop (HITL, HIL) and virtualized hardware simulations
- Develop custom automation solutions to engineering and manufacturing challenges using a combination of embedded electronics and innovative hardware
- Develop algorithms to analyze complex test data to determine if components have met acceptance criteria
- Maintain and troubleshoot existing automation infrastructure and work with partner teams to determine and correct root cause of failures
- Define and implement project plans, manage milestones and hold reviews to assure reliable test systems are delivered to production
- Invent tools that enable more frequent and reliable software deployment, test execution, and data analysis as part of a continuous integration and release system

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline; OR 2+ years of professional experience in software development in lieu of a degree
- 1+ year of software development experience in C, C++, or Python; or full stack software development experience (internship experience is applicable)

##### PREFERRED SKILLS AND EXPERIENCE

- Extensive knowledge of Linux and Windows operating systems
- Experience with configuration management and version control software
- Experience with continuous integration and agile development
- Experience automating processes and testing to improve manufacturing yields and reduce production time
- Experience with control feedback loop design and implementation
- Experience with numerical analysis techniques and signal processing in multiple domains
- Extensive knowledge with a range of digital and analog interfaces including GPIB, USB, VISA, TCP/IP, VLAN, CAN bus, SPI, I2C, Modbus, analog-to-digital conversion
- Experience troubleshooting interactions between software and hardware such as network devices and lab instrumentation
- Experience with spacecraft fluid systems
- Experience with high power electrical systems
- Experience with embedded hardware product development
- Developed and deployed software that has been used in real-world applications/projects.
- Experience with containerization technologies (i.e. Docker, Kubernetes).
- Radio frequency (RF) system-level design, modems, and diagnostic test equipment experience.
- Strong skills in troubleshooting, debugging, performance optimization, and unit testing.
- Experience with continuous integration and monitoring.
- Solid fundamental knowledge of networks, electronics, RF communications, optics, math, and physics
- Ability and willingness to obtain a Top-Secret clearance

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.95 Software Engineer, Test Infrastructure (C/C++)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Test Infrastructure (C/C++) |
| 팀/조직 | Falcon and Dragon Avionics & Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional experience building software in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-16 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8637049002?gh_jid=8637049002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8637049002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, TEST INFRASTRUCTURE (C/C++)**

As a Software Engineer on the test infrastructure team, you will design, develop, and maintain SpaceX’s in-house testing ecosystem that powers software and hardware test and validation across all flight systems. You will build and evolve the core test infrastructure framework and supporting applications used for production testing, integration testing, and high-fidelity simulations. The team is focused on building out SpaceXAI, improving SpaceX’s engineering capacity and capability through AI tooling.

This is a high-impact role where you will work across engineering groups to create reliable, scalable, and performant testing tools that accelerate vehicle production and flight software. Our testing software is critical to mission success for all vehicle programs at SpaceX. SpaceX is looking for smart, motivated software engineers who enjoy taking on complex challenges, work well in dynamic environments, and care about software best practices.

Help us build world-class software that is critical to SpaceX’s mission to Mars.

##### RESPONSIBILITIES

- Develop and maintain the core test infrastructure framework and applications used across SpaceX
- Improve reliability, performance, and safety of test software and infrastructure
- Work closely with flight software engineers and users across the company to develop new features and improve user experiences
- Own all aspects of software engineering and product development for test infrastructure
- Deep dive into users’ problems to find and create efficient solutions

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or scientific discipline; OR 2+ years of professional experience building software in lieu of a degree
- 1+ years of experience with C/C++
- 1+ years of experience with Python

##### PREFERRED SKILLS AND EXPERIENCE

- Experience developing telemetry-based software
- Expertise in designing software systems
- Front-end experience in Angular, React, or similar JavaScript framework
- Deep understanding of testing, continuous integration, build, deployment & monitoring
- Understanding of agentic workflows and utilizing AI to improve developer experience
- Expertise in profiling and improving application performance
- Experience with build systems (Make and Bazel preferred) and package management tools (pip, npm)
- Experience with UNIX-like operating systems and tools like Ansible and Puppet for managing them
- Production experience with Docker, Containerd, LXC, and/or Kubernetes
- Database experience with PostgreSQL, SQL Server, or similar database technologies

##### ADDITIONAL REQUIREMENTS

- You may be asked to work extended hours/weekends dependent on launch cadence
- This role requires you to be onsite. Remote and/or hybrid work will not be considered

### 3.96 Software Engineer, Wireless Validation (Starlink Mobile)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Software Engineer, Wireless Validation (Starlink Mobile) |
| 팀/조직 | Starlink Mobile Engineering |
| 근무지 | Palo Alto, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-11-16 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8943817002?gh_jid=8943817002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8943817002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SOFTWARE ENGINEER, WIRELESS VALIDATION (STARLINK MOBILE)**

The Starlink Mobile network will expand Starlink’s vision by providing ubiquitous connectivity and seamless access to text, voice, and data direct to devices across the globe. We are partnering with mobile network operators globally to provide direct-to-cell service, extending coverage to billions of existing cellular devices. As the global leader in rocket and satellite launch and manufacturing, SpaceX is uniquely positioned to rapidly scale our Starlink Mobile network and will rapidly launch a constellation of hundreds of satellites.

As a Wireless Validation Software Engineer on the Starlink Mobile program, you will build the software and lab setups that test the cellular software running the network. You will build continuous integration and deployment (CI/CD) frameworks, write automated tests that stress the network, build hardware-in-the-loop testbeds (HIL) that connect real satellite and cellular hardware to that software, and work with developers to resolve complex issues.

##### RESPONSIBILITIES

- Develop CI/CD frameworks and automated tests for cellular features, network performance, and stress testing
- Automate cell phones and wireless test equipment to simulate conditions found across the Starlink Mobile network
- Design, integrate, and operate satellite and cellular hardware-in-the-loop testbeds used for development and regression testing
- Root-cause failures across software, RF, and hardware with cross-functional teams
- Improve test coverage, cycle time, and testbed reliability
- Participate in and lead architecture, design, and code reviews

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, engineering, math, or a science discipline; OR 2+ years of professional software development experience in lieu of a degree
- Development experience in Python, C, or C++

##### PREFERRED SKILLS AND EXPERIENCE

- Shipped software on real hardware or in production (test systems, robotics, automotive, manufacturing, or similar)
- Built test frameworks, CI/CD pipelines, and hardware-in-the-loop or production test systems
- Created software that drives test instruments or hardware, and have used oscilloscopes, multimeters, and spectrum analyzers to debug issues
- Experience with Linux, IP networking, containers, and databases
- Cellular or RF familiarity is helpful, not required
- Creative approach to problem solving, exceptional analytical skills, and engineering fundamentals
- Ability to work effectively in a dynamic environment with changing needs and requirements

### 3.97 Sr. Avionics Test Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Avionics Test Engineer (Starshield) |
| 팀/조직 | Components Test - Starshield |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 5+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience ... |
| 고용형태 | Regular |
| 게시일 | 2026-11-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8945292002?gh_jid=8945292002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8945292002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. AVIONICS TEST ENGINEER (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

As an avionics test engineer, you will have the unique opportunity to design and develop test systems for all the electronic hardware on our satellites. You will be expected to create test solutions from the ground up and be the last line of defense testing and screening out all electronic hardware for our spacecraft. Our fundamental goal is to improve humanity and ultimately to explore the stars; with it comes extreme responsibility to ensure the safety and reliability of our satellites and payloads.

We’re looking for people who want to dive in and get their hands dirty and those who are not afraid to make important decisions and work to provide data driven rationale. Every day we push the limits of what is possible through innovation, determination, and teamwork and we’re only just beginning.

##### RESPONSIBILITIES

- Design, develop, and maintain custom test solutions for flight hardware consisting of in-house developed electronics, optics, RF antennas and modulators, and electro-mechanical hardware
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Write automation software in Python to interact with units under test, test equipment, instrumentation, and production documentation systems
- Work closely with and consistently provide feedback to responsible design engineers, manufacturing engineers, and test lab teams to drive innovation in design and infrastructure to increase product reliability and yield
- Root-cause test anomalies and failures during various states of testing and development to ensure they are understood and implement mitigations

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer engineering, electrical engineering, or an engineering discipline with an emphasis in electrical engineering and electronics
- 5+ years of experience with electronic hardware development or software development (academic projects, internships, and traditional professional experience all qualify)
- 5+ years of programming experience using Python, MATLAB, or Embedded C/C++

##### PREFERRED SKILLS AND EXPERIENCE

- Experience analyzing circuits and developing functional test plans
- Experience developing object-oriented software
- Experience designing and troubleshooting PCBAs
- Experience with test equipment such as oscilloscopes, DMMs, DAQs and measurement techniques to verify and validate product electronic requirements
- Experience with RF test equipment including spectrum analyzers, vector network analyzers, and signal generators
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Understanding of metrology, sources of measurement error, and uncertainty analysis
- Understanding and experience in environmental testing such as HALT, HASS, vibration, shock, thermal, TVAC, and EMI/EMC
- Active Secret, Top Secret or Top Secret SCI clearance, or ability to obtain one desired but not required

##### ADDITIONAL REQUIREMENTS

- Extended hours and weekend work may be required to support critical project and mission milestones
- Ability to lift heavy harnesses and fixtures
- Note that an active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.98 Sr. Electrical Test Development Engineer, Customer Hardware (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Electrical Test Development Engineer, Customer Hardware (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | 5+ years of experience with hardware development or electronics test engineering (internship and extracurricular experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-08-12 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8700278002?gh_jid=8700278002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8700278002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. ELECTRICAL TEST DEVELOPMENT ENGINEER, CUSTOMER HARDWARE (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact. As we continue to upgrade and expand the constellation, we’re looking for best-in-class engineers to join the team.

As a Starlink Electrical Test Development Engineer, you’ll have complete ownership over the development of test solutions for characterizing the reliability and performance of millions of customer-facing devices that we ship directly to end users (Starlink dishes/user terminals, Wi-Fi routers, etc.). Our customers currently include teachers in the most remote parts of the Amazon, researchers in Antarctica, digital nomads who travel via RV, emergency responders, commercial airlines, cruise lines, and residential users who live in more rural or developing areas. You will be responsible for the design, implementation, and verification of development, production, and reliability test solutions. You will interact regularly with senior leadership to influence the fundamental operation of our products while collaborating with electrical, silicon, software, mechanical, and manufacturing teams to steer this project from initial concept development to full-scale production.

##### RESPONSIBILITIES

- Design and develop automated test solutions for our high-volume consumer phased arrays, WiFi routers, power supplies, and upcoming products
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Write automation software in Python to interact with units under test, test equipment, instrumentation, field data, and production documentation systems
- Work closely with and consistently provide feedback to responsible design engineers, manufacturing engineers, and test lab teams to drive design or infrastructure improvements to increase product reliability and yield
- Challenge assumptions and work to find simple solutions to complex problems

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering or other engineering discipline
- 5+ years of experience with hardware development or electronics test engineering (internship and extracurricular experience is applicable)
- 5+ years of programming experience

##### PREFERRED SKILLS AND EXPERIENCE

- Experience analyzing circuits and developing functional test plans
- Experience designing and troubleshooting PCBAs
- Experience with test equipment and measurement techniques to verify and validate product requirements (oscilloscope, multimeter, electronic load, spectrum analyzer, network analyzer, vector signal generator, source measurement unit, etc.)
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Understanding of metrology, sources of measurement error, and uncertainty analysis
- Experience developing object-oriented software
- Thorough understanding of electronics reliability and failure mechanisms
- Understanding and experience in environmental testing such as HALT/HASS, thermal, vibration and TVAC
- Strong understanding of computers and programming languages (Python, C/C++)
- Demonstrated ability to work in a highly cross-functional role

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.99 Sr. Electrical Test Engineer, AI Satellites (Starmind)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Electrical Test Engineer, AI Satellites (Starmind) |
| 팀/조직 | Starmind - Compute and Payloads |
| 근무지 | Bastrop, TX |
| 경력 요건 | 5+ years of experience with hardware development or electronics test engineering |
| 고용형태 | Regular |
| 게시일 | 2026-11-10 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8930991002?gh_jid=8930991002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8930991002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. ELECTRICAL TEST ENGINEER, AI SATELLITES (STARMIND)**

SpaceX is leveraging its experience deploying and operating the world’s largest satellite constellation to develop Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth. Realizing this vision demands highly reliable, high performance electrical hardware ranging from power electronics, high speed digital systems, mixed signal designs, robust avionics, networking, and custom compute electronics. These systems must operate in the extreme environment of space while delivering the connectivity, control, power distribution, and processing needed for orbital AI inference.

##### RESPONSIBILITIES

- Design and develop automated test solutions for complex, space grade hardware
- Select commercial-off-the-shelf hardware and/or design custom PCBAs to measure signals, apply flight-like loads, and power units under test
- Write automation software in Python to interact with units under test, test equipment, instrumentation, field data, and production documentation systems
- Work closely with and consistently provide feedback to responsible design engineers, manufacturing engineers, and test lab teams to drive design or infrastructure improvements to increase product reliability and yield
- Challenge assumptions and work to find simple solutions to complex problems

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering or other engineering discipline
- 5+ years of experience with hardware development or electronics test engineering

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree in electrical engineering or related field
- 7+ years of experience with hardware development or electronics test engineering
- Strong grasp of analog control and discrete logic design
- Experience analyzing circuits and developing functional test plans
- Experience designing and troubleshooting PCBAs
- Experience with test equipment and measurement techniques to verify and validate product requirements (oscilloscope, multimeter, electronic load, spectrum analyzer, network analyzer, vector signal generator, source measurement unit, etc.)
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Understanding of metrology, sources of measurement error, and uncertainty analysis
- Experience developing object-oriented software
- Thorough understanding of electronics reliability and failure mechanisms
- Understanding and experience in environmental testing such as HALT/HASS, thermal, vibration and TVAC
- Strong understanding of computers and programming languages (Python, C/C++)
- Demonstrated ability to work in a highly cross-functional role

##### ADDITIONAL REQUIREMENTS

- This position is 100% onsite and requires relocation to the Austin-Bastrop area if not already local – remote or hybrid work not considered
- Ability to work extended hours or weekends as needed for mission critical deadlines
- Some travel may occasionally be required

### 3.100 Sr. Failure Analysis Engineer, Microelectronics (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Failure Analysis Engineer, Microelectronics (Starlink) |
| 팀/조직 | Starlink Process Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | 5+ years of hands-on experience in microelectronics failure analysis or materials characterization (internship experience is applicable) |
| 고용형태 | Regular |
| 게시일 | 2026-09-01 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8769926002?gh_jid=8769926002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8769926002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. FAILURE ANALYSIS ENGINEER, MICROELECTRONICS (STARLINK)**

Starlink is SpaceX’s ambitious goal to bring high-quality internet to the globe by building a constellation of thousands of satellites in low Earth orbit (LEO) using our Falcon 9 and Starship reusable rockets. We are developing millions of devices for end users to link our customers to our satellites.

As a Sr. Failure Analysis Engineer on the Starlink team, you will perform detailed root cause failure analysis on microelectronic components and packaging to support high-volume manufacturing, qualification, and field returns. You will leverage advanced laboratory tools and physics-of-failure techniques to identify failure mechanisms and drive corrective actions that improve the reliability of our satellite constellation and user terminals.

##### RESPONSIBILITIES

- Own end-to-end root cause failure analysis investigations on microelectronics failing in manufacturing, test, and field, from initial failure characterization through final corrective action verification
- Conduct advanced electrical fault isolation and characterization using curve trace, TDR, RF characterization, Lock-in Thermography, OBIRCH, EBIRCH, EBAC, nanoprobing, and related techniques to precisely localize defects in complex devices
- Perform advanced physical failure analysis using SEM, FIB, EDS, SAM, cross-sectioning, and related techniques to identify failure mechanisms in silicon, packaging, and interconnects
- Apply physics-of-failure principles and deep knowledge of semiconductor failure modes (electromigration, thermal fatigue, delamination, EOS/ESD, solder joint fatigue, etc.) to determine root causes
- Drive corrective actions by working directly with silicon design, packaging, and manufacturing teams to implement and validate design or process changes based on FA findings
- Author detailed technical reports documenting failure modes, root cause conclusions, supporting data, and corrective action effectiveness
- Develop and improve failure analysis techniques and workflows to support new packaging technologies and advanced materials

##### BASIC QUALIFICATIONS

- Bachelor’s degree in materials science, electrical engineering, physics, chemical engineering, or other STEM discipline
- 5+ years of hands-on experience in microelectronics failure analysis or materials characterization (internship experience is applicable)

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s or PhD in materials science, electrical engineering, physics, chemical engineering, or other STEM discipline with a focus on microelectronics or failure analysis
- 10+ years of hands-on experience in microelectronics failure analysis or materials characterization
- Direct experience with failure analysis tools and techniques (SEM, FIB, EDS, cross-sectioning, fault isolation, or equivalent)
- Strong understanding of semiconductor physics and common microelectronics failure mechanisms (electromigration, thermal fatigue, delamination, solder joint fatigue, electrical overstress/ESD, etc.)
- Proficiency with advanced FA tools including SEM, FIB, SAM, and EDS
- Hands-on experience in electrical characterization and fault isolation techniques such as IV curves, RF/VNA measurement, LIT, OBIRCH, EBIRCH, EBAC, nanoprobing, photon emission, or voltage contrast
- Experience applying JEDEC and AEC reliability test standards and physics-of-failure methodologies to root cause investigations
- Experience analyzing complex datasets with Python, JMP, or similar tools
- Excellent problem-solving, communication, and technical writing skills

##### ADDITIONAL REQUIREMENTS

- Ability to work overtime and weekends as needed
- Ability to work in a cleanroom or ESD-controlled environment when required

### 3.101 Sr. IC Packaging Test Engineer, Silicon Technology (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. IC Packaging Test Engineer, Silicon Technology (Starlink) |
| 팀/조직 | Starlink Process Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | 5+ years of programming experience in C/C++/Visual/Python |
| 고용형태 | Regular |
| 게시일 | 2026-08-12 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8701719002?gh_jid=8701719002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8701719002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**Sr. IC PACKAGING TEST ENGINEER, SILICON TECHNOLOGY (STARLINK)**

Starlink believes in providing fast, reliable internet to those that need it most. We design, build, and launch the world's largest and most advanced satellite constellation that is capable of delivering high-speed internet to even the most remote locations. We also design, build, and ship the hardware that sits in the homes of our customers all around the world. And while our hardware and network are incredibly advanced, we keep the end-user experience impressively simple - our customers have internet within 10 minutes of unboxing.

In true SpaceX fashion, Starlink is taking the next step in vertical integration by bringing integrated circuit packaging and assembly in-house for development and manufacturing. We are looking for talented hands-on and dynamic test engineers with expertise in semiconductor packaging and wafer test. You will work closely with test equipment manufacturers and in-house chip & system designers to develop and release production test solutions. You will assume full ownership of packaged component and wafer test as we strive to make Starlink more affordable to those that need it most.

##### RESPONSIBILITIES

- Own electrical test equipment definition for packaging and wafer level production testing
- Bring-up of test equipment and test programs for mass manufacturing
- Create automated test equipment (ATE) test programs and test plans
- Define full and comprehensive testing requirements to ensure product conformance
- Schematic and electrical review for all test equipment
- Supplier test interface for implementing new features, cost, and productivity improvements
- Implement advanced testing solutions for SpaceX next generation products

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, computer science, physics, or other applied engineering discipline
- 5+ years of programming experience in C/C++/Visual/Python

##### PREFERRED SKILLS AND EXPERIENCE

- 10+ years industry experience with microelectronics packaging development
- Advanced technical degree
- Expertise in developing digital, high-speed and RF semiconductor test programs for production
- Strong RF test knowledge
- Experience with digital, high speed SERDES, RF, and mixed signal testing
- Wafer sort, wafer probe, probe card design and test experience
- Custom socket and wafer prober design and test experience
- Semiconductor functional and parametric test design and development
- Digital waveform and test plan programming development

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.102 Sr. Server Hardware Systems Engineer (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Server Hardware Systems Engineer (Starlink) |
| 팀/조직 | Starlink Site Reliability Engineering |
| 근무지 | Palo Alto, CA; Bastrop, TX; Hawthorne, CA; Redmond, WA |
| 경력 요건 | Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience in systems administration... |
| 고용형태 | Regular |
| 게시일 | 2026-11-10 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8935627002?gh_jid=8935627002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8935627002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SERVER HARDWARE SYSTEMS ENGINEER (STARLINK)**

Starlink delivers high-speed, low-latency internet to millions of people around the world, and the network depends on a global fleet of servers running in data centers and points of presence (PoPs). The Starlink Site Reliability Engineering (SRE) team is hiring a Server Hardware Systems Engineer to own the health of this fleet as it scales rapidly. You will own the server hardware lifecycle from issue detection, to repair, through recovery. You will build the telemetry, alerting, and automation that let a small team operate a very large fleet, and coordinate with network operations, field technicians, hardware vendors, and data center partners to get failed hardware repaired and back into service quickly. You will also use fleet reliability data to shape server design, selection, and qualification for new sites across both commercial-off-the-shelf (COTS) and custom-designed server platforms. The right engineer for this job is one who is automation-first. Our goal is to scale operations for server hardware through excellent tooling, and automated process. While this role is primarily located in our offices (not in data center facilities), you are welcome and encouraged to spend time in the field with Starlink data center engineering teams

##### RESPONSIBILITES

- Own the end-to-end hardware repair lifecycle for the Starlink server fleet and its components (CPUs, memory, SSDs, NICs, optics, and power supplies): triage alerts, isolate failures to the component level, and drive safe removal from production, repair, validation, and return to service
- Manage vendor support cases and coordinate on-site work with data center remote hands and field technicians, including parts delivery, site access, and return of failed parts for warranty replacement or failure analysis
- Build the software and automation behind that path: hardware telemetry and alerting (BMC and Redfish exporters, node-level metrics, log collection), removal of manual steps from diagnostics, production drain and return, alert silencing, and post-repair validation, and component-level tracking from detection to recovery
- Define, measure, and report fleet hardware metrics, including Mean Time to Respond, Repair, and Recover (p50 and p90), backlog trends, and component failure rates, and publish regular status updates to stakeholders.
- Write runbooks, methods of procedure (MOPs), and training material so NOC and field technicians can resolve common hardware incidents
- Validate new server hardware before it enters production, including burn-in, firmware, and configuration checks, and use fleet failure trends to drive server design, selection, qualification, and corrective action with vendors and hardware engineering

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, information systems/IT, or an engineering discipline and 5+ years of professional experience in systems administration, site reliability engineering, or DevOps; OR 7+ years of professional experience in systems administration, site reliability engineering, or DevOps in lieu of a degree
- 3+ years of professional experience troubleshooting and repairing enterprise server hardware in a production environment
- 3+ years of professional experience administering Linux systems

##### PREFERRED SKILLS AND EXPERIENCE

- 3+ years of experience operating a large server fleet in production data center environments
- Hands-on experience diagnosing and replacing server components such as CPUs, DIMMs, NVMe SSDs, NICs, transceivers, power supplies, and system boards
- Experience with out-of-band management and baseboard management controllers (e.g., HPE iLO, Dell iDRAC, OpenBMC) using Redfish and IPMI
- Proficiency with Linux hardware diagnostics, such as kernel and machine check logs, EDAC, ipmitool, smartctl, nvme-cli, ethtool, etc
- Software development experience in Python or Go, including building production tools, services, and automation
- Experience building monitoring and alerting with Prometheus, Grafana, and Alertmanager, including writing custom exporters
- Experience operating Kubernetes clusters, including node lifecycle tasks such as cordoning, draining, and replacing nodes
- Experience with server networking, including NICs, optics, cabling, and link-level troubleshooting
- Experience managing vendor support cases, RMAs, and warranty processes, and coordinating remote hands across multiple data centers and time zones
- Familiarity with firmware management, TPM enrollment, secure boot, UEFI, and server provisioning at scale
- Experience designing operational workflows in ticketing systems, and building dashboards for operational metrics such as MTTR and backlog size
- Experience with server hardware qualification, burn-in testing, or new product introduction
- Excellent written and verbal communication skills, with the ability to drive work to completion across teams, vendors, and time zones
- Ability to work in a fast-paced environment and manage multiple concurrent repairs across regions
- Experience writing scripts or software in at least one language, such as Python, Go, or Bash

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed to support hardware around the world.
- Must be willing to participate in an on-call rotation for hardware issues.
- Must be willing to travel domestically and internationally to data centers and other Starlink sites as needed, and must hold or be able to obtain a valid passport.
- Must be able to work in data center environments for extended periods, including standing, kneeling, and working in loud, variable-temperature conditions.
- Must be able to lift, push, and pull 50lbs.

### 3.103 Sr. Software Engineer, Components Test (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Software Engineer, Components Test (Starshield) |
| 팀/조직 | Components Test - Starshield |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree in computer science, engineering, math, or STEM discipline and 5+ years of experience in software development |
| 고용형태 | Regular |
| 게시일 | 2026-05-28 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8568934002?gh_jid=8568934002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8568934002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, COMPONENTS TEST (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The Starshield Test team develops test and manufacture processes for the most advanced spacecraft components in the world. Our engineers serve as software and hardware experts for the flight control devices and mechanisms that drive the critical capabilities on our satellites - from inertial control devices, to network hardware and more. We design software and build the systems that test the flight components for maximum performance and reliability in extreme environments, with mission success being imperative.

Testing is a fundamental quality check and last line of defense before our products are installed for flight. As a Software Engineer, you will have the unique opportunity to design and develop test software infrastructure that will validate the performance of these components in a cross-disciplinary environment. You will be expected to create new test systems and infrastructure from the ground up including hardware, software, and the interface between the two.

We are looking for people who excel at solving complex problems, maintain a high sense of urgency in their work, and contribute as a team player to build new capabilities and innovate in our testing approach.

##### RESPONSIBILITIES

- Develop modular, reusable test and automation software in Python and similar languages for manufacturing and engineering design verification
- Write automation software to interact with flight hardware, test equipment, instrumentation, and production documentation systems
- Develop custom automation solutions to engineering and manufacturing challenges using a combination of embedded electronics and innovative hardware
- Develop algorithms to analyze complex test data to determine if components have met acceptance criteria
- Maintain and troubleshoot existing automation infrastructure and work with partner teams to determine and correct root cause of failures
- Define and implement project plans, manage milestones and hold reviews to assure reliable test systems are delivered to production

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, engineering, math, or STEM discipline and 5+ years of experience in software development; OR 7+ years of professional experience in software development in lieu of a degree
- Development experience in C, C++, or Python; or full stack software development experience

##### PREFERRED SKILLS AND EXPERIENCE

- Extensive knowledge of Linux and Windows operating systems
- Experience with networking protocols (TCP, UDP, etc.)
- Experience with configuration management and version control software
- Experience with continuous integration and agile development
- Experience automating processes and testing to improve manufacturing yields and reduce production time
- Experience developing application, test, or automation software in an interdisciplinary environment
- Experience with control feedback loop design and implementation
- Experience with numerical analysis techniques and signal processing in multiple domains
- Extensive knowledge with a range of digital and analog interfaces including GPIB, USB, VISA, TCP/IP, VLAN, CAN bus, SPI, I2C, Modbus, analog-to-digital conversion
- Experience troubleshooting interactions between software and hardware such as network devices and lab instrumentation
- Experience with spacecraft fluid systems
- Experience with high power electrical systems
- Experience with electro-mechanical systems
- Experience with embedded hardware product development

##### ADDITIONAL REQUIREMENTS

- Willing to work extended hours and weekends as needed
- Note that an active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.104 Sr. Software Engineer, HITL - Top Secret Clearance

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Software Engineer, HITL - Top Secret Clearance |
| 팀/조직 | Special Programs Missions |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 5+ years of experience in software development, developing applications in languages such as Python, C++, or Java |
| 고용형태 | Regular |
| 게시일 | 2026-08-31 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8749217002?gh_jid=8749217002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8749217002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOFTWARE ENGINEER, HITL - TOP SECRET CLEARANCE**

As a Sr. Software Engineer in Special Programs, you will design, develop, and test key aspects of an in-house solution for analysis, simulation, and prototyping of software in support of all SpaceX flight systems. You will have full ownership of new features in a scalable, high-performance application used to control and test flight systems. This is a high-impact role where you will work across the engineering groups to build a high-assurance system that accelerates the development and demonstration of cutting-edge software and hardware.

Aerospace experience is not required to be successful here - rather, we look for smart, motivated software engineers who enjoy taking on complex challenges, work well in dynamic environments, and care about software best practices. Our software is critical to future mission successes, and we have no shortage of interesting challenges that require innovative, cutting-edge solutions.

##### RESPONSIBILITIES

- Design and implement automated testing for hardware in the loop (HITL) and hardware out of the loop (HOOTL) software to ensure that deliverables meet target design criteria and operate within technical constraints
- Develop full-stack solutions to manage automated testing of vehicle subsystems leveraging simulation and flight software
- Contribute to test automation and CI/CD infrastructure
- Maintain the highest standards of excellence, never settling for the status quo

##### BASIC QUALIFICATIONS

- Bachelor's degree in computer science, math, or an engineering discipline
- 5+ years of experience in software development, developing applications in languages such as Python, C++, or Java
- 3+ years of experience with automated testing of hardware in the loop (HITL) or hardware out of the loop (HOOTL) software
- 3+ years of experience with test automation and CI/CD pipelines

##### PREFERRED SKILLS AND EXPERIENCE

- Strong software design and development skills
- Professional experience in full-stack development of production web applications is a plus
- Experience with JavaScript libraries such as Lit, React, and Redux
- Experience with automated build and test frameworks such as Bamboo, Ansible, and Jenkins
- Familiar with monitoring tools such as Grafana or Elasticsearch
- Experience with containerized solutions such as Docker and Kubernetes
- Professional experience with Linux or Unix systems and tools
- Experience with database systems such as Postgres, MySQL, or Oracle
- Strong skills in debugging, performance optimization, data throughput analysis and unit testing
- Strong creative and innovative problem-solving skills
- Ability to work effectively in a dynamic environment by quickly adapting to changing needs and requirements
- Active Top Secret, Top Secret SCI, or DOE Level Q clearance, or the ability to obtain and maintain one

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs.
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol test
- Able to work extended hours and weekends when necessary to support proposal or critical project timelines

### 3.105 Test Engineer (Avionics Test Lab)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Test Engineer (Avionics Test Lab) |
| 팀/조직 | Avionics Manufacturing & Test Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 1+ years of experience in a hardware and/or software testing environment |
| 고용형태 | Regular |
| 게시일 | 2026-09-04 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8784692002?gh_jid=8784692002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8784692002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**TEST ENGINEER (AVIONICS TEST LAB)**

The Avionics Test Lab performs critical environmental stress and functional screening of all electronic hardware prior to vehicle integration including flight computers, power conversion units, analog and digital circuit boards, FPGAs, communication system units, and more. As a Test Engineer, you will own the success of both flight hardware through testing and any associated test processes to drive safe, high-quality, and efficient delivery to SpaceX vehicles.

##### RESPONSIBILITIES

- Own flight hardware through thermal, vibration, and other screening procedures and serve as primary contact for any associated issues or stoppages
- Ensure all avionics flight hardware meets SpaceX and customer requirements at the conclusion of testing process
- Write automation software in Python to interact with flight hardware, test equipment, instrumentation, and production documentation
- Troubleshoot test software and modify codebase to adjust test bounds, implement fixes, and incorporate updates as needed
- Collaborate with mechanical/electrical design, quality, and production teams solve high-complexity testing challenges
- Drive continuous improvement efforts to increase throughput and reduce cost to meet launch target

##### BASIC QUALIFICATIONS

- Bachelor’s degree in engineering, computer science, or physics
- 1+ years of experience in a hardware and/or software testing environment
- 1+ years of experience in any of the following languages: Python, C#, C++, JavaScript, Visual Basic, MATLAB, and/or LabVIEW

##### PREFERRED SKILLS AND EXPERIENCE

- Knowledge of and experience with avionics hardware including flight computers, gas sensors, controllers, antennas, transmitters, receivers, and PCBAs
- Experience developing object-oriented software and automated test software
- Experience with environmental testing such as thermal, vibration, shock, and thermal vacuum
- Understanding of electrical schematics and electronics manufacturing to analyze and improve test coverage
- Proven track record solving complex problems with minimal supervision and on a tight schedule
- Excellent communication skills both written and verbal

##### ADDITIONAL REQUIREMENTS

- Standing, lifting, and carrying equipment up to 25 lbs. unassisted
- Must be available to work extended hours and weekends as needed

### 3.106 Test Engineer, Avionics (Starship)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Test Engineer, Avionics (Starship) |
| 팀/조직 | Starship Avionics Engineering |
| 근무지 | Starbase, TX |
| 경력 요건 | 1+ years of experience in design, manufacturing, and/or production of mechanical, electrical, or fluids systems (internship and collegiate extracurricular en... |
| 고용형태 | Regular |
| 게시일 | 2026-06-08 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8582141002?gh_jid=8582141002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8582141002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**TEST ENGINEER, AVIONICS (STARSHIP)**

We are building the highest-volume wire harness production operations in aerospace history to build thousands of Starship vehicles per year. In this role, you will design, build, and scale the test equipment, processes, and automation that sit between harness production and vehicle integration. You’ll create the systems that prove every harness is defect-free and capable of withstanding extreme reuse, directly enabling Starship’s rapid flight cadence and making life multi-planetary.

This is a highly hands-on, multidisciplinary role for someone who enjoys solving problems across electrical, mechanical, and software domains while owning real hardware and seeing their work directly impact vehicles flying to orbit.

##### RESPONSIBILITIES

- Design and develop production test equipment, test racks, and automation systems to verify wire harnesses and electromechanical assembly quality at scale
- Define and validate test methods that ensure harnesses meet extreme reuse requirements while remaining flight-worthy, while driving root-cause analysis and corrective actions on test failures
- Scale test capacity and throughput to support production rates of thousands of vehicles per year and own the transition of new test capabilities into sustained production use

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical, mechanical, aerospace, or manufacturing engineering
- 1+ years of experience in design, manufacturing, and/or production of mechanical, electrical, or fluids systems (internship and collegiate extracurricular engineering project experience qualifies)

##### PREFERRED SKILLS AND EXPERIENCE

- 3+ years of professional experience in high-rate design and/or production of mechanical or electronics hardware systems
- Experience designing or building custom test equipment or automated test systems
- Experience with wire harness electrical testing methods, including continuity, dielectric withstanding voltage (DWV), insulation resistance, low-resistance testing, capacitance, and high-speed data testing (DSX)
- Proficiency in programming or scripting for test automation and data analysis
- Strong mechanical aptitude for designing test fixtures and hardware
- Experience working on multidisciplinary projects that combine electrical, mechanical, and software elements

##### ADDITIONAL REQUIREMENTS

- Willing to work weekends and extended hours as needed

### 3.107 Test Engineer, Compute Payload (Starmind)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Test Engineer, Compute Payload (Starmind) |
| 팀/조직 | Starmind - Test |
| 근무지 | Bastrop, TX |
| 경력 요건 | 1+ years of experience in a manufacturing or test environment via professional work experience, project/research-based student experience, or a combination o... |
| 고용형태 | Regular |
| 게시일 | 2026-09-29 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8851669002?gh_jid=8851669002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8851669002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**TEST ENGINEER, COMPUTE PAYLOAD (STARMIND)**

SpaceX is leveraging its experience deploying and operating the world’s largest satellite constellation to develop Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth. Realizing this vision demands highly reliable, high performance compute hardware systems which must operate in the extreme environment of space.

The Starmind team designs, builds, and operates the orbital compute fabric of the future. We develop nearly every key piece of technology in house – from the satellites’ flight computers and power systems to the fully custom compute electronics, memory, and networking that form the brain of our on-orbit data centers. As a Test Engineer on the Starmind Compute Payload team, you’ll have ownership over how we validate the hardware that enables advanced on-orbit AI processing and data center workloads.

##### RESPONSIBILITIES

- Design and implement test processes which seamlessly integrate into electro-mechanical assembly line with rapid iteration
- Manage physical infrastructure of test integration and operations
- Interface with engineers, specialists and technicians to optimize testing operations
- Collaborate with the mechanical design team and end users to incorporate designs for test optimization
- Lead development tests ensuring incremental milestones for the production ramp are met
- Track manufacturing system key metrics around rate, cost, and quality
- Identify tooling and hardware requirements, design and implement them into production processes. Rapidly iterate by evaluating non-conformances to determine root cause and drive test optimization

##### BASIC QUALIFICATIONS

- Bachelor's degree in an engineering discipline
- 1+ years of experience in a manufacturing or test environment via professional work experience, project/research-based student experience, or a combination of both

##### PREFERRED SKILLS AND EXPERIENCE

- Demonstrated experience working in a highly adaptive and iterative environment
- Experience with integration and testing of propulsion, thermal, electrical and/or structural systems
- Experience transitioning products from design to manufacturing and test validation, and scaling to high volume as part of a cross-functional team
- Proficiency in NX/CATIA/SolidWorks or any industry standard CAD design tools
- Experience with process qualifications
- Ability to design tooling for high-volume manufacturing
- Demonstrated experience implementing automation into test processes
- Experience working with and defining requirements for ERP, MRP, and MES systems
- Knowledge and experience with testing of pressurized fluid/gas systems
- Experience with instrumentation and data acquisition

##### ADDITIONAL REQUIREMENTS

- Must be available to work extended hours and weekends as needed
- Ability to lift up to 25lbs.
- Ability to travel for short and extended trips as needed - up to 15% travel
- This position is very hands-on and requires one to be on their feet for extended periods of time, up to 4 hours at a time
- Will often work side by side with our technicians and must be able to climb ladders, stoop, bend, crawl, and work in tight spaces

### 3.108 Sr. DSP Systems Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. DSP Systems Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA; Palo Alto, CA |
| 경력 요건 | 5+ years of experience in system-level modeling, digital signal processing, or RF/wireless system design |
| 고용형태 | Regular |
| 게시일 | 2026-08-13 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8700965002?gh_jid=8700965002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8700965002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. DSP SYSTEMS ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Drive program-level decisions on sensor firmware, software, and AI-driven architecture for large-scale RF sensing and satellite broadband systems
- Research and develop novel solutions incorporating advanced digital beamforming, massive MIMO, and direct-to-device technology for on-orbit and ground-based applications
- Design, model, and test algorithms for system-level and link-level performance, including floating-point/fixed-point simulations of modem, beamforming, and sensor data processing
- Work in close collaboration with ASIC/FPGA, RF/antenna, and software engineers to design, validate, and bring up silicon-based RF sensing and communication systems
- Generate spacecraft/consumer equipment specifications, requirements, test procedures, and bit-/cycle-accurate vectors; support silicon bring-up, on-orbit demonstrations, and system validation
- Analyze overall system performance (including link budgets, impairments, and multi-access schemes) and implement system test plans under dynamic program needs

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, electrical/computer engineering, physics, math, or other STEM discipline
- 5+ years of experience in system-level modeling, digital signal processing, or RF/wireless system design

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree in electrical engineering with emphasis in communication systems, digital signal processing, or related fields
- Experience with AI-driven architecture, advanced digital beamforming, massive MIMO, and direct-to-device technologies
- Professional experience working on RF sensors or wireless modems
- Experience modeling RF and channel impairments (multipath, phase noise, group delay, fading, nonlinear distortion) and building system-level simulators
- Expertise in multiple access schemes (TDMA, CDMA, OFDMA), high-data-rate modem design/verification, and wireless standards (LTE, WiFi, etc.)
- Proficiency in MATLAB, C/C++, and/or Python; experience with software-defined radios (e.g., GNU Radio)
- Strong understanding of link budgets, modem algorithms, hardware architectures, ASIC/FPGA development flows, and lab equipment
- Experience with Git, Atlassian tools (JIRA, Confluence, Bitbucket, Bamboo), and cross-functional collaboration

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to support critical project and mission milestones

### 3.109 ASIC Design Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | ASIC Design Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 1+ years of experience in RTL Design using SystemVerilog, Verilog or VHDL |
| 고용형태 | Regular |
| 게시일 | 2026-10-09 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8882616002?gh_jid=8882616002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8882616002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**ASIC DESIGN ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation FPGAs and ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design ASICs and/or FPGAs for Starlink projects, implementing complex SoC blocks and SoC integration tasks using Verilog/System Verilog
- Optimize designs for power, performance and area
- Participate in the full ASIC/FPGA design lifecycle for Starlink projects, from high-level conceptual and architectural discussions through microarchitecture, design partitioning, and collaboration with backend/implementation teams, and assist in lab bring-up and validation
- Contribute to continual improvements to our designs by building physical and digital tools to analyze data collected on orbit and in the lab
- Engage in high-level architectural design for test systems to support FPGA/ASIC validation, generational interoperability, and integration with DSP/communications subsystems for comprehensive lab and on-orbit verification
- Collaborate with software engineers in developing production software for your designs

##### BASIC QUALIFICATIONS

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or Physics
- 1+ years of experience in RTL Design using SystemVerilog, Verilog or VHDL

##### PREFERRED SKILLS AND EXPERIENCE

- ASIC/FPGA system integration experience
- Proficiency in Python, C/C++, and Bash
- Experience in designing DSP, digital communication system datapath blocks, and/or modem design
- Experience with EDA tools such as HDL simulators (e.g. VCS, Questa, IES), HDL Lint tools (e.g. Spyglass), FPGA tools (e.g. Xilinx Vivado, Altera Quartus II)
- Experience and understanding of AXI/AHB/APB protocols
- Strong foundation in electrical engineering fundamentals
- Experience debugging complex PCBs containing Microprocessors and FPGAs in the lab using equipment such as oscilloscopes and spectrum analyzers
- Ability to work in a dynamic environment with changing needs and requirements
- Team-player, can-do attitude and ability to work well in a group environment while still contributing on an individual basis
- Demonstrated ability to work in a highly cross-functional role
- Enjoys being challenged and learning new skills
- Master’s in Electrical/Computer Engineering or related field

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.110 FPGA Engineer (Raptor)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | FPGA Engineer (Raptor) |
| 팀/조직 | Raptor Software - Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor’s degree in computer science, electrical engineering, math, or related STEM discipline and 2+ years of professional software development experience |
| 고용형태 | Regular |
| 게시일 | 2026-11-25 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8963020002?gh_jid=8963020002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8963020002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**FPGA ENGINEER (RAPTOR)**

We are looking for exceptional FPGA engineers who thrive on building high-performance, reliable systems that directly impact production speed and quality. Our team develops the core real-time controllers that power advanced metal additive manufacturing machines for Raptor engines. In this role, you will own critical systems across the full life cycle, including development, testing, and support.   You will work closely with other SpaceX engineers to discover requirements, identity the biggest problems, and create the technology needed to build rocket engines at scale.  You will architect production-grade FPGA systems that push the limits of speed, precision, and reliability in one of the world’s most demanding manufacturing environments.

##### RESPONSIBILITIES

- Deliver highly reliable firmware for SpaceX-designed hardware.
- Design and implement real-time control software, data acquisition pipelines, and monitoring algorithms
- Collaborate closely with controls, automation, and hardware engineers to integrate software with motion systems, sensors, and laser hardware
- Participate in design reviews, code reviews, and architecture discussions to maintain exceptional code quality and best practices
- Provide first-principles solutions to production engineering challenges, rapidly iterating from concept to production deployment

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, electrical engineering, math, or related STEM discipline and 2+ years of professional software development experience; OR 4+ years of professional C++ development experience in lieu of a degree
- 1+ years of experience using Verilog, SystemVerilog, or VHDL

##### PREFERRED SKILLS AND EXPERIENCE

- Excellent leadership, communication and teamwork skills
- Experience with real-time or embedded systems development
- Experience in C or C++, or significant experience in another software language
- Experience developing firmware for Xilinx SoC FPGA platforms
- Experience with networking protocols and packet processing (Ehternet 802.3, IPV4/IPV4, UDP, TCP)
- Experience implementing control algorithms
- Background in manufacturing systems, controls software, or additive manufacturing processes (laser powder bed fusion or similar)

### 3.111 FPGA Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | FPGA Engineer (Starshield) |
| 팀/조직 | Starshield Software Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor's degree, or 2+ years of professional software development experience in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-10-14 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8868592002?gh_jid=8868592002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8868592002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**FPGA ENGINEER (STARSHIELD)**

Starshield leverages SpaceX’s launch capability and Starlink technology to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.

The satellite engineering team is hiring for satellite programs that are pushing the boundaries of in-space capabilities. Our missions support scientific research, classified national security space and commercial opportunities. Software engineering and innovation is at the core of these programs. 

The satellite software team is building highly reliable in-space networks, designing secure systems to guarantee access to space, and creating autonomous satellite operation systems, and more. Aerospace experience is not required to be successful here - we want our engineers to bring fresh ideas from all areas, love solving problems, and seek to make an impact on an inspiring mission. As we expand this team, we're looking for versatile, driven, and collaborative engineers. 

As an FPGA Engineer on the satellite digital design team, you will be designing, developing, and testing FPGAs that supports safety critical logic, sensors, cryptography, and RF/optical communications systems for SpaceX’s satellite constellation. You will engage with other SpaceX engineers to discover the needs of the missions and code highly reliable digital designs which turn the mission into reality. You will be responsible for the complete lifecycle of the FPGA designs you create, including development, testing, and support.

##### RESPONSIBILITIES

- Deliver highly reliable firmware for SpaceX-designed hardware
- Work with engineers across the department to develop new products, from prototype through production and flight
- Take ownership of your firmware products, including verification testing and writing documentation
- Follow the SpaceX flight software development process and write great firmware for spaceflight
- Work in close collaboration with avionics, software, and platform engineers to design and validate FPGA designs

##### BASIC QUALIFICATIONS

- Bachelor’s degree in computer science, electrical engineering, math or other engineering discipline; OR 2+ years of professional software development experience in lieu of a degree
- Experience using Verilog, SystemVerilog, or VHDL

##### PREFERRED SKILLS AND EXPERIENCE

- Experience working with complex digital designs
- Experience in different stages of FPGA development: RTL design, verification, synthesis, timing analysis, lab bring up/validation
- Experience developing firmware for Xilinx SoC FPGA platforms and designing high-throughput PS/PL interfaces
- Experience with high speed serial links, including GbE, PCI-E or similar
- Experience with networking protocols and packet processing (Ethernet 802.3, IPV4/IPV4, UDP, TCP)
- Experience implementing DSP algorithms on FPGAs, including fixed point analysis and verification
- Experience developing software for embedded systems in C or C++, or significant experience in another software language
- Scripting skills (bash, Perl, Python)
- Familiar with common electronic components and comfortable reading circuit design schematics and contributing to hardware design discussions
- Excellent leadership, communication and teamwork skills
- Ability to obtain and maintain a Top Secret or Top Secret SCI clearance

##### ADDITIONAL REQUIREMENTS

- This position requires successfully obtaining and maintaining a Top Secret Security Clearance as a condition of employment. While the clearance may not be immediately necessary upon hire, we encourage you to initiate the application process promptly upon accepting this offer. Your ability to secure the necessary clearance is essential for fulfilling key responsibilities of the role. Should you be unable to obtain it, SpaceX reserves the right to modify or terminate your employment to align with operational needs
- Must be willing to work extended hours and weekends as needed

### 3.112 FPGA/ASIC Design Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | FPGA/ASIC Design Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA; Redmond, WA |
| 경력 요건 | 1+ years of experience in RTL Design using SystemVerilog, Verilog or VHDL |
| 고용형태 | Regular |
| 게시일 | 2026-09-30 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8858634002?gh_jid=8858634002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8858634002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**FPGA/ASIC DESIGN ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation FPGAs and ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design ASICs and/or FPGAs for Starlink projects, implementing complex SoC blocks and SoC integration tasks using Verilog/System Verilog
- Optimize designs for power, performance and area
- Participate in the full ASIC/FPGA design lifecycle for Starlink projects, from high-level conceptual and architectural discussions through microarchitecture, design partitioning, and collaboration with backend/implementation teams, and assist in lab bring-up and validation
- Contribute to continual improvements to our designs by building physical and digital tools to analyze data collected on orbit and in the lab
- Engage in high-level architectural design for test systems to support FPGA/ASIC validation, generational interoperability, and integration with DSP/communications subsystems for comprehensive lab and on-orbit verification
- Collaborate with software engineers in developing production software for your designs

##### BASIC QUALIFICATIONS

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or Physics
- 1+ years of experience in RTL Design using SystemVerilog, Verilog or VHDL

##### PREFERRED SKILLS AND EXPERIENCE

- ASIC/FPGA system integration experience
- Proficiency in Python, C/C++, and Bash
- Experience in designing DSP, digital communication system datapath blocks, and/or modem design
- Experience with EDA tools such as HDL simulators (e.g. VCS, Questa, IES), HDL Lint tools (e.g. Spyglass), FPGA tools (e.g. Xilinx Vivado, Altera Quartus II)
- Experience and understanding of AXI/AHB/APB protocols
- Strong foundation in electrical engineering fundamentals
- Experience debugging complex PCBs containing Microprocessors and FPGAs in the lab using equipment such as oscilloscopes and spectrum analyzers
- Ability to work in a dynamic environment with changing needs and requirements
- Team-player, can-do attitude and ability to work well in a group environment while still contributing on an individual basis
- Demonstrated ability to work in a highly cross-functional role
- Enjoys being challenged and learning new skills
- Master’s in Electrical/Computer Engineering or related field

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.113 Spring 2027 Silicon Engineering Internship/Co-op

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Spring 2027 Silicon Engineering Internship/Co-op |
| 팀/조직 | Internships |
| 근무지 | Flexible - Any SpaceX Site |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Intern |
| 게시일 | 2026-08-03 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8636134002?gh_jid=8636134002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8636134002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SPRING 2027 SILICON ENGINEERING INTERNSHIP/CO-OP**

SpaceX seeks extraordinary students to join us for silicon hardware engineering roles in Spring 2027. As a silicon engineering intern, you will work closely with your mentor and other world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation) who will help you apply your knowledge and grow your skills, working on our custom in-house silicon and hardware that is deployed on-orbit, in space. You’ll also get to have some fun and network with other interns and employees through optional social and professional events. If you’ve demonstrated a commitment to academic success and motivation to apply your knowledge outside of the classroom to a very unique application of chip design and development, you are a great candidate! Aerospace experience is not required to be successful here - rather we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on a super inspiring mission.

Internships are available with a variety of silicon engineering teams across the company at Irvine, CA; Palo Alto, CA; and Redmond (Seattle), WA.

##### BASIC QUALIFICATIONS

- Must be enrolled in a bachelor’s degree or graduate program
- 3+ months of software development, hardware engineering, or chip design/development experience
- Applicant for this intern position must be a (i) U.S. citizen or national, (ii) U.S. lawful permanent resident (e.g., green card holder), (iii) Refugee under 8 U.S.C. § 1157, or (iv) Asylee under 8 U.S.C. § 1158.

##### PREFERRED SKILLS AND EXPERIENCE

- GPA of 3.5 or above
- 6+ months demonstrated internship or project work in computer architecture, VLSI design, logic design, or circuit design
- Understanding of formal methods or verification
- Experience with C/C++, Verilog, VHDL, Python, Perl, Spice is beneficial
- Experience with Timing, Synthesis, Ansys, COMSOL
- Strong interpersonal skills (examples: leading a student organization or working successfully in teams)
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively\

##### ADDITIONAL REQUIREMENTS

- Able to work full time, onsite for a minimum of 12 consecutive weeks beginning in January or March 2027
- Able to provide own transportation for positions at Brownsville, Cape Canaveral and McGregor locations

##### PROGRAM DESCRIPTIONS

**VEHICLE**

- **DRAGON**: The Dragon spacecraft is capable of carrying up to 7 passengers to and from Earth orbit, and beyond. It is the only spacecraft currently flying that is capable of returning significant amounts of cargo to Earth and is the first private spacecraft to take humans to the space station.
- **FALCON**: The Falcon program tackles space exploration’s toughest problems through the ongoing development of our reusable launch vehicles, Falcon 9 and Falcon Heavy. These vehicles are currently responsible for delivering commercial, national security, and NASA satellites into orbit, as well as supply critical science, supplies, and crew to the International Space Station.
- ## STARSHIP

   The Starship spacecraft and Super Heavy rocket – collectively referred to as Starship – represent a fully reusable transportation system designed to carry both crew and cargo to Earth orbit, the Moon, Mars and beyond. Starship is the world’s most powerful launch vehicle ever developed, designed to carry more than 100 metric tonnes to orbit in a fully reusable configuration and powered by our Raptor and Raptor Vacuum (RVac) engines, which are designed for use in the vacuum of space.

**SATELLITE / SPACEXAI**

- ## STARLINK

   Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system, including thousands of satellites, consumer receivers, and the software that brings it all together. Our Starlink teams are also undertaking SpaceX's next-generation mobile network, Starlink Mobile, connecting human beings all around the globe anywhere they can see the sky.
- **STARSHIELD** - Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.
- **SPACEXAI -** SpaceXAI’s mission is to create AI systems that can accurately understand the universe and aid humanity in its pursuit of knowledge. This includes Grok, the frontier AI model for everything you need, trained on the world's largest supercluster, and developing Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth.

### 3.114 Sr. ASIC Design Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. ASIC Design Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA; Redmond, WA; Palo Alto, CA; Austin, TX |
| 경력 요건 | 5+ years of experience in RTL implementation |
| 고용형태 | Regular |
| 게시일 | 2026-09-30 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8858529002?gh_jid=8858529002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8858529002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RTL DESIGN ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Evaluate architectural trade-offs based on features, performance requirements and system limitations
- Define micro-architecture, implement the RTL in Verilog/System Verilog, integrate that in top level and deliver the fully verified, synthesis/timing clean design
- Work closely with verification team to ensure all aspects of the design are covered and verified
- Provide timing constraint for those IPs and support the physical implementation team (synthesis, timing closure, formality check)
- Participate in silicon bring-up and validation

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, or computer science
- 5+ years of experience in RTL implementation

##### PREFERRED SKILLS AND EXPERIENCE

- Ability to solve complex problems including clock domain crossings and power optimization
- ASIC/SoC system integration experience
- Experience with embedded CPU subsystems
- Experience with standard bus protocols (e.g. AXI, AHB, etc.)
- Experience with high speed and low power design techniques
- Scripting skills (e.g. Python, etc.)
- Experience with EDA tools such as HDL simulators and HDL Lint tools
- Team-player, can-do attitude and ability to work well in a group environment while still contributing on an individual basis
- Enjoys being challenged and learning new skills

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines

### 3.115 Summer 2027 Silicon Engineering Internship/Co-op

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Summer 2027 Silicon Engineering Internship/Co-op |
| 팀/조직 | Internships |
| 근무지 | Flexible - Any SpaceX Site |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Intern |
| 게시일 | 2026-08-03 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8621763002?gh_jid=8621763002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8621763002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SUMMER 2027 SILICON ENGINEERING INTERNSHIP/CO-OP**

SpaceX seeks extraordinary students to join us for silicon hardware engineering roles in Summer 2027. As a silicon engineering intern, you will work closely with your mentor and other world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation) who will help you apply your knowledge and grow your skills, working on our custom in-house silicon and hardware that is deployed on-orbit, in space. You’ll also get to have some fun and network with other interns and employees through optional social and professional events. If you’ve demonstrated a commitment to academic success and motivation to apply your knowledge outside of the classroom to a very unique application of chip design and development, you are a great candidate! Aerospace experience is not required to be successful here - rather we look for smart, motivated, collaborative engineers who love solving problems and want to make an impact on a super inspiring mission.

Internships are available with a variety of silicon engineering teams across the company at Irvine, CA; Palo Alto, CA; and Redmond (Seattle), WA.

##### BASIC QUALIFICATIONS

- Must be enrolled in a bachelor’s degree or graduate program
- 3+ months of software development, hardware engineering, or chip design/development experience
- Applicant for this intern position must be a (i) U.S. citizen or national, (ii) U.S. lawful permanent resident (e.g., green card holder), (iii) Refugee under 8 U.S.C. § 1157, or (iv) Asylee under 8 U.S.C. § 1158.

##### PREFERRED SKILLS AND EXPERIENCE

- GPA of 3.5 or above
- 6+ months demonstrated internship or project work in computer architecture, VLSI design, logic design, or circuit design
- Understanding of formal methods or verification
- Experience with C/C++, Verilog, VHDL, Python, Perl, Spice is beneficial
- Experience with Timing, Synthesis, Ansys, COMSOL
- Strong interpersonal skills (examples: leading a student organization or working successfully in teams)
- Ability to work effectively in a dynamic environment with changing needs and requirements
- Ability to work independently and in a team, take initiative, and communicate effectively

##### ADDITIONAL REQUIREMENTS

- Able to work full time, onsite for a minimum of 12 consecutive weeks beginning in May or June 2027
- Able to provide own transportation for positions at Brownsville, Cape Canaveral and McGregor locations

##### PROGRAM DESCRIPTION

**VEHICLE**

- **DRAGON**: The Dragon spacecraft is capable of carrying up to 7 passengers to and from Earth orbit, and beyond. It is the only spacecraft currently flying that is capable of returning significant amounts of cargo to Earth and is the first private spacecraft to take humans to the space station.
- **FALCON**: The Falcon program tackles space exploration’s toughest problems through the ongoing development of our reusable launch vehicles, Falcon 9 and Falcon Heavy. These vehicles are currently responsible for delivering commercial, national security, and NASA satellites into orbit, as well as supply critical science, supplies, and crew to the International Space Station.
- ## STARSHIP

   The Starship spacecraft and Super Heavy rocket – collectively referred to as Starship – represent a fully reusable transportation system designed to carry both crew and cargo to Earth orbit, the Moon, Mars and beyond. Starship is the world’s most powerful launch vehicle ever developed, designed to carry more than 100 metric tonnes to orbit in a fully reusable configuration and powered by our Raptor and Raptor Vacuum (RVac) engines, which are designed for use in the vacuum of space.

**SATELLITE / SPACEXAI**

- ## STARLINK

   Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system, including thousands of satellites, consumer receivers, and the software that brings it all together. Our Starlink teams are also undertaking SpaceX's next-generation mobile network, Starlink Mobile, connecting human beings all around the globe anywhere they can see the sky.
- **STARSHIELD** - Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads.
- **SPACEXAI -** SpaceXAI’s mission is to create AI systems that can accurately understand the universe and aid humanity in its pursuit of knowledge. This includes Grok, the frontier AI model for everything you need, trained on the world's largest supercluster, and developing Starmind, a new constellation of satellites capturing solar energy in space to power low-cost, high-performance AI compute for Earth.

### 3.116 AMS Verification Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | AMS Verification Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA; Irvine, CA |
| 경력 요건 | 1+ years of research and/or industry experience in the field of integrated circuit design/verification |
| 고용형태 | Regular |
| 게시일 | 2026-08-24 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8742211002?gh_jid=8742211002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8742211002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**AMS VERIFICATION ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious AMS Verification Engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation RFICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Develop and own “analog-on-top” and “digital-on-top” design verification flows for full-chip simulations of in-house RFICs and RF-SoCs
- Develop testbenches and flows to simulate critical interfaces between RFICs/SoCs
- Work with designers to improve speed/accuracy of simulations for advanced mixed-signal IPs (PLLs, DACs, ADCs, etc.)
- Work with designers to create behavioral models of RF/analog/mixed-mode circuit blocks, and employ these models in chip verification
- Work with ATE test engineering team to develop and prototype testplans
- Setup and run EM/IR simulations

##### BASIC QUALIFICATIONS

- Bachelor’s degree in an engineering discipline
- 1+ years of research and/or industry experience in the field of integrated circuit design/verification

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in an engineering discipline with emphasis in integrated circuit design/verification
- Experience with AMS simulation tools and flows
- Experience with annotated gate-level simulation within an AMS simulator
- Experience in System-Verilog, UVM, Python
- Experience in writing behavioral models for analog/mixed-mode IPs in Verilog-A/AMS
- Understanding of analog circuit fundamentals, and experience simulating circuits such as LDOs, bandgaps, DACs, ADCs, baseband amplifiers, mixers, RF amplifiers, oscillators, PLLs, etc.
- Understanding of combinational logic and basic digital circuit blocks, such as flip-flops, counters, buffers, synchronizers, serializers/de-serializers, etc.; ability to understand RTL and gate-level netlists

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.117 Design Verification Engineer (Irvine)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Design Verification Engineer (Irvine) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA |
| 경력 요건 | 1+ years of experience with design verification and test bench development |
| 고용형태 | Regular |
| 게시일 | 2026-12-04 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8971677002?gh_jid=8971677002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8971677002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**DESIGN VERIFICATION ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Responsible for digital ASIC verification at block and system level
- Write and review test plans, develop test harnesses and test sequences
- Develop SystemVerilog testbench infrastructure (both UVM and non-UVM) for testing designs, including DSP blocks
- Responsible for test plan execution, running regressions, code and functional coverage closure
- Automate test case generation by using Python and MATLAB programs
- Contribute towards pre-silicon verification, chip bring-up and post-silicon validation
- Be a hands-on self-starter who can execute the steps required to fully verify a complex digital designs

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer science or computer engineering
- 1+ years of experience with design verification and test bench development

##### PREFERRED SKILLS AND EXPERIENCE

- Advanced degree in electrical engineering or computer engineering
- Experience with verification methodologies such as UVM
- Strong object-oriented programming knowledge
- Strong problem-solving and coding skills
- Experience in constrained random verification
- Expertise in developing test plans, implementing coverage models, and analyzing results
- Experience with scripting languages, e.g. Python for automation
- RTL design, chip bring-up, and post-silicon validation experience
- Ability to work in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical milestones

### 3.118 Design Verification Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Design Verification Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Redmond, WA; Austin, TX; Palo Alto, CA |
| 경력 요건 | 1+ years of experience with design verification and test bench development |
| 고용형태 | Regular |
| 게시일 | 2026-07-14 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8632894002?gh_jid=8632894002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8632894002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**DESIGN VERIFICATION ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Responsible for digital ASIC verification at block and system level
- Write and review test plans, develop test harnesses and test sequences
- Develop SystemVerilog testbench infrastructure (both UVM and non-UVM) for testing designs, including DSP blocks
- Responsible for test plan execution, running regressions, code and functional coverage closure
- Automate test case generation by using Python and MATLAB programs
- Contribute towards pre-silicon verification, chip bring-up and post-silicon validation
- Be a hands-on self-starter who can execute the steps required to fully verify a complex digital designs

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer science or computer engineering
- 1+ years of experience with design verification and test bench development

##### PREFERRED SKILLS AND EXPERIENCE

- Advanced degree in electrical engineering or computer engineering
- Experience with verification methodologies such as UVM
- Strong object-oriented programming knowledge
- Strong problem-solving and coding skills
- Experience in constrained random verification
- Expertise in developing test plans, implementing coverage models, and analyzing results
- Experience with scripting languages, e.g. Python for automation
- RTL design, chip bring-up, and post-silicon validation experience
- Ability to work in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical milestones

### 3.119 Sr. ASIC Design Verification Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. ASIC Design Verification Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA; Redmond, WA |
| 경력 요건 | 5+ years of experience with design verification and test bench development |
| 고용형태 | Regular |
| 게시일 | 2026-07-14 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8633021002?gh_jid=8633021002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8633021002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. ASIC DESIGN VERIFICATION ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Responsible for digital ASIC verification at block and system level
- Write and review test plans, develop test harnesses and test sequences
- Responsible for test plan execution, running regressions, code and functional coverage closure
- Contribute towards pre-silicon verification, chip bring-up and post-silicon validation
- Be a hands-on self-starter who can execute the steps required to fully verify a complex digital designs

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering or computer engineering
- 5+ years of experience with design verification and test bench development

##### PREFERRED SKILLS AND EXPERIENCE

- Advanced degree in electrical engineering or computer engineering
- Experience with verification methodologies such as UVM/OVM/VMM
- Strong object-oriented programming knowledge
- Strong problem-solving and coding skills
- Experience in constrained random verification
- Expertise in developing test plans, implementing coverage models, and analyzing results
- Experience with scripting languages, e.g. Python for automation
- RTL design, chip bring-up, and post-silicon validation experience
- Ability to work in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical milestones

### 3.120 Sr. Design Verification Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Design Verification Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Austin, TX; Palo Alto, CA |
| 경력 요건 | 5+ years of experience with design verification and test bench development |
| 고용형태 | Regular |
| 게시일 | 2026-12-04 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8973327002?gh_jid=8973327002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8973327002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. ASIC DESIGN VERIFICATION ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Responsible for digital ASIC verification at block and system level
- Write and review test plans, develop test harnesses and test sequences
- Responsible for test plan execution, running regressions, code and functional coverage closure
- Contribute towards pre-silicon verification, chip bring-up and post-silicon validation
- Be a hands-on self-starter who can execute the steps required to fully verify a complex digital designs

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering or computer engineering
- 5+ years of experience with design verification and test bench development

##### PREFERRED SKILLS AND EXPERIENCE

- Advanced degree in electrical engineering or computer engineering
- Experience with verification methodologies such as UVM/OVM/VMM
- Strong object-oriented programming knowledge
- Strong problem-solving and coding skills
- Experience in constrained random verification
- Expertise in developing test plans, implementing coverage models, and analyzing results
- Experience with scripting languages, e.g. Python for automation
- RTL design, chip bring-up, and post-silicon validation experience
- Ability to work in a dynamic environment with changing needs and requirements

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical milestones

### 3.121 Sr. Full Chip Physical Verification Engineer (Silicon)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Full Chip Physical Verification Engineer (Silicon) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Palo Alto, CA; Austin, TX; Irvine, CA |
| 경력 요건 | 5+ years of ASIC and/or physical design flow development experience in industry |
| 고용형태 | Regular |
| 게시일 | 2026-12-01 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8967880002?gh_jid=8967880002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8967880002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR.** **FULL CHIP PHYSICAL VERIFICATION ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation silicon for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Own and execute full-chip DRC, LVS, ESD, PERC and antenna signoff using industry standard tools like Calibre, ICV, or Pegasus
- Develop, maintain, and optimize physical verification flows for advanced node SoC’s
- Interpret and implement foundry Design Rule Manuals (DRM) — translate rule updates into verified flow changes
- Debug and resolve complex DRC/LVS violations across hierarchical full-chip designs
- Perform ESD verification — validate protection strategies, current paths, and CDM/HBM compliance
- Drive tapeout readiness by coordinating signoff across block and top-level and Hard IP design teams
- Engage directly with foundry teams to resolve DRM ambiguities and waiver requests
- Develop/modify design flows as needed to meet the overall design quality of results and chip integration requirements
- Leverage AI agents to automate rule deck validation, violation triage, and signoff reporting workflows

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering or computer science
- 5+ years of ASIC and/or physical design flow development experience in industry

##### PREFERRED SKILLS AND EXPERIENCE

- Experience and deep understanding of SOC top level physical design flows (floor-planning, I/O, bump & RDL planning, hard IP integration, partitioning, power/ground grid generation, pin assignment, DFT, partition hardening, special clock handling, feedthrough flows, special interface/interconnect planning and implementation)
- Experience in IP integration (e.g. memories, I/O’s, analog IPs, SerDes, DDR etc.)
- Deep expertise in DRC, LVS, PERC and ESD verification methodologies
- Hands-on proficiency with Calibre, ICV (IC Validator), or Pegasus
- Direct foundry DRM experience — able to read, interpret, and implement complex rule decks
- Experience at advanced nodes (4nm and below)
- Experience with large SOC designs (>10M gates) with frequencies in excess of 1GHZ
- Excellent scripting skills (csh/bash, Perl, Python TCL, Makefile etc.)
- Self-driven individual with a can-do attitude, and an ability to work in a dynamic group environment

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical project milestones

### 3.122 ASIC/SOC DFT Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | ASIC/SOC DFT Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Palo Alto, CA; Austin, TX |
| 경력 요건 | 1+ years of professional experience working with ASICs |
| 고용형태 | Regular |
| 게시일 | 2026-08-06 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8686195002?gh_jid=8686195002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8686195002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**ASIC/SOC DFT ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Responsible for evaluating design readiness for scan insertion through RTL and physical design Scan Design Rule Check (DRC) tools
- Integration and verification of Design for Test (DFT) fabrics and IP within Subsystems
- Running and evaluating scan insertion through synthesis tools and refining scan insertion recipe for maximum coverage
- Run ATPG(Automatic Test Pattern Generation) analysis to ensure quality scan chain construction and meeting basic coverage goals
- Run and debug non-timing and SDF annotated gate level simulations
- Creating ATPG content for use in post-silicon testing and validating that content through gate level simulation
- Collaborate with circuit physical design team, ATPG team and manufacturing team to facilitate high quality scan coverage in silicon

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering or computer science
- 1+ years of professional experience working with ASICs
- Experience in scan insertion or DFT setup

##### PREFERRED SKILLS AND EXPERIENCE

- Understanding of ASIC design flow, methodologies, physical design, and verification
- Experience with high reliability design and implementations
- Good scripting skills (csh/bash, Perl, Python etc.)
- Familiar with implementation or integration of design blocks using Verilog/SystemVerilog
- Familiar with UPF (unified power format), formal verification, and DRC rule checking experience
- Ability to work in a dynamic environment with changing needs and requirements
- Team-player, can-do attitude, and ability to work well in a group environment while still contributing on an individual basis
- Enjoys being challenged and learning new skills

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed

### 3.123 EDA Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | EDA Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA; Irvine, CA |
| 경력 요건 | 2+ years of experience in EDA/CAD support, IC design flow development, silicon design, physical verification, verification infrastructure, and/or CAD automation |
| 고용형태 | Regular |
| 게시일 | 2026-07-14 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8632982002?gh_jid=8632982002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8632982002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**EDA ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, hands-on, proactive, and intellectually curious EDA Engineer to help support and improve the IC design environment used by silicon design, layout, verification, physical design, and methodology teams. The role focuses on keeping EDA tools reliable, PDK and flow usage reproducible, and designers productive across analog/RF/mixed-signal and digital silicon workflows.

This is a growth-oriented role for an engineer with strong fundamentals in electrical engineering, computer engineering, computer science, Linux, scripting, or IC design tools. The engineer will partner design teams, other EDA engineers, IT/server teams, foundries, and EDA vendors to triage production issues, improve tool flows, build lightweight automation, maintain documentation, and convert repeated support issues into reusable methodology.

##### RESPONSIBILITIES

- Support day-to-day EDA/CAD workflows for RFIC and silicon engineering teams, including tool launch, environment setup, PDK usage, simulation, physical verification, extraction, and related Linux workflows
- Support analog/RF/mixed-signal specific flows (Virtuoso, Spectre, EM tools, etc.) in addition to digital and physical verification flows
- Assist with PDK installation, qualification, version tracking, release notes, and deployment support for supported foundry processes
- Triage DRC, LVS, PEX, simulation, EM, license, HPC, and environment issues using reproducible debug practices: command, log path, tool version, PDK version, run directory, expected result, actual result, and reproduce status
- Maintain and improve tool launch wrappers, setup scripts, environment modules, path configuration, project templates, and onboarding material
- Build lightweight automation in Python, Tcl, SKILL, shell, Perl, Makefile, or similar languages for log collection, preflight checks, license/tool health checks, regression reporting, and recurring issue reduction
- Create and run targeted QA tests for PDK updates, tool upgrades, wrapper changes, vendor patches, and flow changes before broad deployment
- Maintain clear runbooks and Confluence documentation for common EDA flows, including DRC/LVS/PEX debug, Cadence/Virtuoso setup, simulation setup, HPC job submission, license issues, and common user errors
- Partner with design, layout, verification, physical design, IT/HPC, foundry, and EDA vendor teams to resolve blocked flows and improve methodology robustness
- Identify recurring support patterns and help convert one-off fixes into durable flow changes, documentation, automation, or vendor/IT escalations
- Support configuration-management and data-management workflows, such as Perforce, Cliosoft, or similar systems, as needed for silicon design teams
- Contribute to modern EDA workflow improvements, including AI-assisted log triage, rule-deck validation, issue classification, signoff reporting, and designer self-service tools under senior guidance

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 2+ years of experience in EDA/CAD support, IC design flow development, silicon design, physical verification, verification infrastructure, and/or CAD automation

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree in electrical engineering, computer engineering, computer science, or a related technical field; or equivalent practical experience
- Hands-on experience using or supporting at least one major EDA flow, such as Cadence Virtuoso/Spectre, Siemens Calibre, Synopsys/Cadence digital tools, Keysight ADS, EMX/HFSS, or similar tools
- Practical Linux and scripting experience with Python, shell, Tcl, Perl, Makefile, SKILL, or similar languages
- Ability to independently triage well-scoped user issues, own small flow improvements, document resolutions, and escalate with clear evidence when needed
- Experience with Cadence Virtuoso, ADE Explorer/Assembler, Spectre, SKILL, design libraries, CDF, techfiles, display resources, or analog/RF/mixed-signal design flows
- Experience with Siemens Calibre DRC/LVS/PEX/xRC, Synopsys ICV/StarRC, Cadence Pegasus/Quantus, or related physical verification/extraction tools
- Exposure to PDK installation, PDK QA, foundry design-rule manuals, rule decks, model files, LVS mapping, extraction setup, or PDK release management
- Exposure to digital design and verification flows such as simulation, regressions, synthesis, STA, power analysis, formal/lint, or regression infrastructure
- Familiarity with HPC environments, job schedulers such as Slurm or LSF, license servers, FlexNet, Linux modules, wrappers, NFS/storage, and shared compute systems
- Ability to write clean scripts, parse logs, build sanity checks, and turn repeated errors into automated preflight checks or user-facing runbooks
- Interest in AI/LLM-assisted EDA workflows, including log triage, runbook retrieval, flow diagnostics, test generation, and signoff report automation

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support meeting critical milestones

### 3.124 High-Speed Electro-Optical IC Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | High-Speed Electro-Optical IC Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | 2+ years of photonics or electro-optical integrated circuit design |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642065002?gh_jid=8642065002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642065002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**HIGH-SPEED ELECTRO-OPTICAL IC ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious Electrical-optical Silicon photonics IC engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation PIC/EIC for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has not previously been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design, analyze and simulate drivers for MZM and laser diodes
- Design analyze and simulate TIAs and derive models for PDs (Ge Photo diodes)
- Derive specifications for the entire electro-optical system and circuits
- Design and model package for elecrto-optical components and systems
- Develop Analog/Mixed-Signal/RF/Microwave circuits in SiGe, FDSOI, or silicon bulk CMOS processes
- Work with system architects, DSP/ASIC designers and PIC designers to partition functions between hardware, software, and optical domains
- Perform IC floor planning and layout
- Simulate and model package and external discrete components
- Evaluate, characterize and measure electrical and optical building blocks of a high-speed optical link solution
- Assist in the development of automated test setups and test programs for production and lab measurements
- Work with manufacturing engineers on production testing and qualification of the EIC/PIC components and systems

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 2+ years of photonics or electro-optical integrated circuit design

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in physics, electrical engineering or computer engineering with an emphasis in electro-optics integrated circuit design
- Experience using simulation tools such as Spectre, ADS, HFSS or Momentum, Ansys Lumerical, COMSOL
- Understanding of silicon photonics designs, and familiarity with optical building blocks such as MZM and Microring modulators, Ge Photo diodes, dWDM filters, waveguides, couplers, dividers and polarization management circuitry
- Electrical circuit design skills for mmWave or broadband analog, and experience performing analysis and simulation of both linear and non-linear circuits such as high bandwidth modulator drivers, TIAs, CTLEs, filters, low noise and power amplifiers
- Knowledge of advanced packaging technology for high-speed data links
- Experience working on wideband circuit designs supporting high speed Serdes links with more than 80Gbps data rate and bandwidths exceeding 10s of GHz
- Familiarity with high speed SerDes architecture, modulation schemes such as NRZ and PAM4 and link protocols
- Familiarity with optical and radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generators, high speed oscilloscopes and BERTs
- Experience characterizing EIC/PIC performance for high speed optical Serdes
- Fluency with programming in either C/C++ or Python

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones
- This role can be based in Palo Alto, CA or Redmond, WA

### 3.125 Physical Design Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Physical Design Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA; Austin, TX; Palo Alto, CA |
| 경력 요건 | 1+ years of professional experience working on RTL2GDSII physical design and/or physical design flow development |
| 고용형태 | Regular |
| 게시일 | 2026-09-11 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8795576002?gh_jid=8795576002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8795576002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**PHYSICAL DESIGN ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Perform partition synthesis and physical implementation steps (e.g. synthesis, floorplanning, power/ground grid generation, place and route, timing, noise, physical verification, electromigration, voltage drop, logic equivalency and other signoff checks)
- Develop/improve physical design methodologies and automation scripts for various implementation steps
- Closely collaborate with the ASIC design team to drive architectural feasibility studies, develop timing, power and area design targets, and explore RTL/design tradeoffs
- Resolve design/timing/congestion and flow issues, identify potential solutions and drive execution
- Run, debug, and fix signoff closure issues in static timing analysis (STA), noise, logic equivalency, physical verification, electromigration and voltage drop

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering or computer science
- 1+ years of professional experience working on RTL2GDSII physical design and/or physical design flow development

##### PREFERRED SKILLS AND EXPERIENCE

- Experience with industry standard EDA tools including understanding of their capabilities and underlying algorithms
- Knowledge of deep sub-micron FinFET and CMOS solid state physics
- Understanding of CMOS digital design principles, basic standard cells their functionality, standard cell libraries
- Understanding of CMOS power dissipation in deep submicron processes leakage/dynamic
- Familiar with CMOS analog circuit and physical design
- Basic knowledge of DFT/Scan/MBIST/LBIST and understanding of their impact on physical design flows
- Good scripting skills (csh/bash, Perl, Python, TCL, Makefile etc.)
- Self-driven individual with a can-do attitude, willing to learn, and an ability to work in a dynamic group environment

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical project milestones

### 3.126 Principal DFT Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Principal DFT Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA; Palo Alto, CA; Austin, TX |
| 경력 요건 | 10+ years of experience working with ASICs |
| 고용형태 | Regular |
| 게시일 | 2026-07-30 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8654609002?gh_jid=8654609002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8654609002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**PRINCIPAL DFT ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering and ASIC implementation). In this role, you will be developing next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Lead implementation and optimization of DFT architectures, including scan insertion, compression/decompression logic, memory BIST, and logic BIST, leveraging Siemens Tessent tools for RTL and gate netlist DFT implementation
- Own ATPG tools and methodologies, including generating patterns for stuck-at, transition, and path delay fault models, while focusing on pattern compression, diagnosis, and hierarchical test flows. Provide post-silicon testing and validation support
- Responsible for evaluating design readiness for scan insertion through RTL and physical design Scan Design Rule Check (DRC) tools
- Integration and verification of Design for Test (DFT) fabrics and IP within Subsystems
- Run and debug non-timing and SDF annotated gate level simulations
- Develop test scripts, automate processes, and analyze data using programming languages such as Perl, Python, Tcl, or C+

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering or computer science
- 10+ years of experience working with ASICs
- 10+ years of experience in scan insertion and DFT setup, integration and validation

##### PREFERRED SKILLS AND EXPERIENCE

- Leadership experience driving SOC DFT execution from concept through tapeout and product deployment
- RTL experience to understand, trace and debug RTL connectivity issues as they pertain to DFT
- Ability to solve complex problems including clock domain crossings and power optimization
- Experience with UPF (Unified Power Format), formal verification, and DRC rule checking experience
- Familiar with advanced silicon process and technology nodes for high speed and low power consumption
- Strong implementation or integration of design blocks using Verilog/SystemVerilog
- Experience working with ATE testers and test teams

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical milestones

### 3.127 Principal RFIC Engineer (Starshield Silicon)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Principal RFIC Engineer (Starshield Silicon) |
| 팀/조직 | Starshield Hardware Engineering |
| 근무지 | Hawthorne, CA; Irvine, CA |
| 경력 요건 | 8+ years of professional RF integrated circuit experience |
| 고용형태 | Regular |
| 게시일 | 2026-08-28 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8717631002?gh_jid=8717631002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8717631002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**PRINCIPAL RFIC DESIGN ENGINEER (STARSHIELD SILICON)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads. As a RFIC Engineer on the Starshield team, you will be working on advanced development programs in support of U.S. National Security. In this role, you will be developing cutting-edge next-generation RFICs for deployment in space and ground infrastructures around the globe. You will work in a highly collaborative and fast-paced environment, where we are exploring unsolved problems and applying the SpaceX mindset of iterating rapidly to go from design and demo to operational capability at lightning pace.

##### RESPONSIBILITIES

- Design, simulate and model RF/analog/mixed-signal circuits and systems
- Derive specifications for the RFIC subsystems and circuits
- Develop analog/mixed-signal/RF/microwave circuits in SiGe, GaAs, GaN, or CMOS processes
- Work with system architects, modem/DSP and ASIC engineers to partition functions between hardware and software domains
- Perform IC floor planning and layout
- Own packaging prototypes, product development, and release to production. Model package and external parasitic components
- Evaluate and characterize prototypes of the design
- Assist in the development of automated test lab equipment for lab measurements
- Work with manufacturing engineers on production testing and qualification of the RFIC components and systems

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 8+ years of professional RF integrated circuit experience

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in electrical engineering or computer engineering with an emphasis in RF/analog/mixed-signal integrated circuit design
- Experience using simulation tools such as Spectre, ADS, HFSS or Momentum
- Circuit design skills, and experience performing analysis and simulation of both linear and non-linear circuits such as phase-locked loops, vector modulators/demodulators, oscillators, mixers, filters, low noise and power amplifiers
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- Knowledge of RF transceiver architectures
- Deep understanding of theory and MMIC design of RF front end blocks, from S-band to W-band frequency ranges
- Familiarity with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance in microwave frequencies

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones
- Willingness to travel for off-site testing
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.128 RF Front-End Module Design Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | RF Front-End Module Design Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 1+ years of research and/or industry experience in RF/Microwave engineering or RFIC engineering |
| 고용형태 | Regular |
| 게시일 | 2026-12-02 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8970010002?gh_jid=8970010002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8970010002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**RF FRONT-END MODULE DESIGN ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated RF Front-End Module Design Engineer to develop cutting-edge RF modules for deployment into the Starlink Mobile network. You would be responsible for the specification, material-selection, design, simulation, integration, fabrication, production, measurement, debug, and optimization of compact, multi-chip modules (MCMs) containing custom RF front-end components. Come join us and contribute to RF systems that will expand the performance and capabilities of Starlink Mobile.

##### RESPONSIBILITIES

- Design and develop RF front-end MCMs for 5G NR, LTE, and Wi-Fi applications
- Integrate RFICs (PAs, LNAs, switches), power management ICs, BAW/SAW filters, printed passives, and SMDs into compact MCMs
- Design custom passives (inductors, couplers, etc.) printed into module laminates
- Work closely with BAW filter designers, RFIC designers, and package/layout engineers in module floor-planning
- Perform detailed circuit and EM simulations, and co-simulation of the full module with sub-components
- Support the integration of RF modules into production PCBAs

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 1+ years of research and/or industry experience in RF/Microwave engineering or RFIC engineering

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in an engineering discipline with emphasis in RF/microwave circuits/systems, BAW/SAW resonators, advanced semiconductor packaging, or electromagnetic theory
- Experience in designing multi-chip RF modules for cellular or Wi-Fi applications
- Familiar with MCM substrate/packaging technologies (e.g. double-sided BGA), and manufacturing processes
- BAW filter design experience
- Thorough understanding of RF passive components and EM principles
- Module/RF/microwave design using ADS, HFSS, AWR (or similar tools)
- Familiar with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance for cellular and Wi-Fi systems
- Python programming experience for test automation

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to meet critical project milestones

### 3.129 RF/Microwave Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | RF/Microwave Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 2+ years of research and/or industry experience in RF/microwave circuit design |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642056002?gh_jid=8642056002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642056002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**RF/MICROWAVE ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious RF/Microwave engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation RFICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Simulate/model RF front-end systems, working with system architects, modem/DSP and ASIC engineers to partition functions between hardware and software domains
- Derive RF HW specifications for the RF system and RF blocks
- Develop RF/microwave circuits, components, MMICs, board and packages
- Evaluate and characterize prototypes and RF components
- Characterize and analyze full radio performance
- Assist in the development of automated test equipment for lab measurements
- Work with manufacturing engineers on production testing of RF avionics components and systems

##### BASIC QUALIFICATIONS

- Bachelor’s degree in an engineering discipline
- 2+ years of research and/or industry experience in RF/microwave circuit design

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in an engineering discipline with emphasis in RF/microwave circuits or electromagnetic theory
- Experience with design of linear and non-linear circuits such as power amplifiers, low noise amplifiers, mixers, filters and PLLs
- Thorough understanding of RF passive components
- Familiar with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance at microwave frequencies
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- RF/microwave design using ADS, HFSS, AWR or similar
- Understanding of electromagnetic propagation and antenna systems
- Schematic and layout using Altium Designer or other PCB design tools
- Experience in Matlab, Python, C++ or equivalent tools for modeling and analyzing RF systems
- Python and/or LabVIEW programming experience for test automation
- Digital communication theory with emphasis on bit error rate and system noise figure
- RF/microwave design in the Ku, Ka, V and E-band frequency range

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.130 RFIC Design Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | RFIC Design Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Irvine, CA; Redmond, WA |
| 경력 요건 | 2+ years of RF integrated circuit experience |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642045002?gh_jid=8642045002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642045002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**RFIC DESIGN ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious RF/Analog IC engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation RFICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design, simulate and model RF/analog/mixed-signal circuits and systems
- Derive specifications for the RFIC subsystems and circuits
- Develop Analog/Mixed-Signal/RF/microwave circuits in SiGe or CMOS processes
- Work with system architects, modem/DSP and ASIC engineers to partition functions between hardware and software domains
- Perform IC floor planning and layout
- Model package and external parasitic components
- Evaluate and characterize prototypes of the design
- Characterize and analyze full radio performance
- Assist in the development of automated test lab equipment for lab measurements
- Work with manufacturing engineers on production testing and qualification of the RFIC components and systems

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 2+ years of RF integrated circuit experience

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in electrical engineering or computer engineering with an emphasis in RF/Analog/Mixed-signal integrated circuit design
- Experience using simulation tools such as Spectre, ADS, HFSS or Momentum
- Circuit design skills, and experience performing analysis and simulation of both linear and non-linear circuits such as phase-locked loops, vector modulators/demodulators, oscillators, mixers, filters, low noise and power amplifiers
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- Knowledge of RF transceiver architectures
- RF/microwave design in the Ku-band, K-band and Ka-band frequency range
- Familiarity with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance in microwave frequencies

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.131 RFIC Layout Designer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | RFIC Layout Designer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Irvine, CA; Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in electrical or computer engineering and 1+ years of professional experience as an IC layout designer |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642048002?gh_jid=8642048002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642048002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**RFIC LAYOUT DESIGNER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking motivated, proactive, and intellectually curious engineers who will work alongside world-class cross-disciplinary teams (systems architecture, ASIC design, firmware, pre-silicon verification, post-silicon validation, product engineering, manufacturing/production, and more). In this role, you will be on a team working on multiple silicon projects that are driving more integration, lower power, mixed signal architectures and advanced silicon technology for deployment in space and ground infrastructures. You will be an integral part of the IC design team and lead the discipline of layout at the technical level, and will work with RFIC/mixed signal designers on full chip layout of custom analog and RFIC designs.

##### RESPONSIBILITIES

- Work with the integrated circuit designers and chip leads to determine the chip floor plan; this includes strategies for power and ground distribution as well as working with packaging engineer to determine pad locations
- Accurately estimate the schedule for the layout work and identify areas of complexity that need early investigation
- Perform layout of custom RF and analog circuit blocks with attention to matching and minimizing parasitic capacitance in the layout
- Perform design rule checking, electrical rule checking and layout versus schematic checks and resolve errors
- Perform top-level layout integration with electrostatic discharge structures and pad assembly and perform final tape out (including density fill, running design for manufacturability checks and sharing GDS with the foundry)
- Work with EDA suppliers to trial new tools and features
- Generate guides and demos for others in the team to showcase improvements in layout technique

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical or computer engineering and 1+ years of professional experience as an IC layout designer; OR 3+ years of professional experience with integrated circuit layout design in lieu of a degree

##### PREFERRED SKILLS AND EXPERIENCE

- Strong analog layout skills
- Experience in advanced node IC layouts such as 22nm, 16nm, 7nm, 5nm or below
- Experience in layout of circuits with frequencies up to 50GHz
- Experience in layout of sensitive RF blocks such as low noise amplifiers, voltage controlled oscillators and mixers
- Experience with skill programming
- Experience with shell scripting, Perl, Python or similar language
- Experience managing revision control systems
- Experience with circuit design
- Understanding of layout considerations for device matching, coupling and noise isolation
- Working knowledge of Linux
- Excellent communication skills (both oral and written) are required
- Able to work independently on challenging problems

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed to meet critical milestones

### 3.132 RFIC Layout Designer (Starshield Silicon)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | RFIC Layout Designer (Starshield Silicon) |
| 팀/조직 | Starshield Hardware Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor’s degree in electrical or computer engineering or 3+ years of professional experience with integrated circuit layout design in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-14 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8633381002?gh_jid=8633381002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8633381002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**RFIC LAYOUT DESIGNER (STARSHIELD SILICON)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads. As a RFIC Layout Engineer on the Starshield team, you will be working on advanced development programs in support of U.S. National Security.

We are seeking motivated, proactive, and intellectually curious engineers who will work alongside world-class cross-disciplinary teams (systems architecture, ASIC design, firmware, pre-silicon verification, post-silicon validation, product engineering, manufacturing/production, and more). In this role, you will be on a team working on multiple silicon projects that are driving more integration, lower power, mixed signal architectures and advanced silicon technology for deployment in space and ground infrastructures. You will be an integral part of the IC design team and lead the discipline of layout at the technical level and will work with RFIC/mixed signal designers on full chip layout of custom analog and RFIC designs.

##### RESPONSIBILITIES

- Work with the integrated circuit designers and chip leads to determine the chip floor plan; this includes strategies for power and ground distribution as well as working with packaging engineers to determine pad locations
- Accurately estimate the schedule for the layout work and identify areas of complexity that need early investigation
- Perform layout of custom RF and analog circuit blocks with attention to matching and minimizing parasitic capacitance in the layout
- Perform design rule checking, electrical rule checking and layout versus schematic checks and resolve errors
- Perform top-level layout integration with electrostatic discharge structures and pad assembly and perform final tape out (including density fill, running design for manufacturability checks and sharing GDS with the foundry)
- Work with EDA suppliers to trial new tools and features
- Generate guides and demos for others in the team to showcase improvements in layout technique

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical or computer engineering or 3+ years of professional experience with integrated circuit layout design in lieu of a degree
- 1+ years of professional experience as an IC layout designer

##### PREFERRED SKILLS AND EXPERIENCE

- Strong analog layout skills
- Experience in advanced node IC layouts such as 16nm, 7nm, 5nm or below
- Experience in layout of circuits with frequencies up to 50GHz
- Experience in layout of sensitive RF blocks such as low noise amplifiers, voltage-controlled oscillators and mixers
- Experience with skill programming
- Experience with shell scripting, Perl, Python or similar language
- Experience managing revision control systems
- Experience with circuit design
- Understanding of layout considerations for device matching, coupling and noise isolation
- Working knowledge of Linux
- Excellent communication skills (both oral and written) are required
- Able to work independently on challenging problems

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.133 Signal Integrity Engineer - Serdes, Satellites (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Signal Integrity Engineer - Serdes, Satellites (Starlink) |
| 팀/조직 | Satellite Payload Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | 1+ years of industry experience designing circuits, electronic products, or hardware (internships, co-ops, and research/lab work can apply) |
| 고용형태 | Regular |
| 게시일 | 2026-08-12 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8698729002?gh_jid=8698729002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8698729002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SIGNAL INTEGRITY ENGINEER - SERDES, SATELLITES (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact. As we continue to upgrade and expand the constellation, we’re looking for best-in-class engineers to join the team.

As a Signal Integrity Engineer on Starlink’s Payload Engineering team, you’ll have SI ownership throughout the entire life-cycle of the portfolio of hardware that enables this connectivity, and sits at the intersection of electrical, mechanical, thermal analysis, software, and antenna/RF engineering. Early in any given product’s design cycle, your work will include everything from IP evaluation in the silicon architecture stage, package performance evaluation, stack-up material selection and characterization, channel architecture, and PCB layout oversight. Once hardware is in hand, you will drive troubleshooting, characterization, qualification, and general debug across all phases of the product’s life.

You will help define the design, analysis, and verification processes and tools that the Starlink team uses when developing hardware. You will have wide latitude to determine how best to tackle these problems and be expected to spread the associated knowledge and techniques to engineers across the Starlink program.

##### RESPONSIBILITIES

:

- Specify, design, simulate, verify, qualify, define production screens for, and generally troubleshoot SI aspects of advanced satellite hardware, such as:
  - Wireline and electro-optical communication systems with cutting edge (e.g. 10 to 112+ Gbps) SERDES, DSPs, retimers, and optoelectronics
  - High-speed and high-bandwidth memory interfaces (DDR4, LPDDR5, GPDDR6, QSPI NOR, eMMC, etc.)
- Work alongside RF engineers, antenna engineers, ASIC engineers, packaging engineers, mechanical engineers, thermal engineers, software engineers, supply chain, and production engineers (among others) to architect new products which will employ novel channels, interfaces, and power delivery strategies
- Derive top level specifications for PCB materials and channel subcomponents
- Design and optimize transition structures for the entire channel from die bump to die bump
- Root cause and fix issues found in PCB manufacturing, PCBA test, or satellite integration
- Define best practices, simulation workflows, test methodologies, signoff criteria, and lab equipment needs for all SI needs on Starlink satellite payloads

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, or physics
- 1+ years of industry experience designing circuits, electronic products, or hardware (internships, co-ops, and research/lab work can apply)
- 1+ years of experience using one of the 3D EM simulation tools and high-speed digital channel simulators (CST, HFSS, ADS etc.)
- 1+ years of research or industry experience with high-speed digital design

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in electrical engineering, computer engineering with emphasis in electromagnetic theory, transmission line theory, or wireline transceivers
- 3+ years of electronic product experience designing hardware from concept through production; strong emphasis on full life-cycle development of new hardware products and not small incremental updates to legacy hardware
- 3+ years of experience architecting, implementing, and debugging cutting edge DSP based SERDES products (i.e. 56Gbps, 112Gbps, 224Gbps) working across package and PCB
- 3+ years of experience specifying, analyzing, debugging, and working with high speed, high bandwidth memory interfaces
- Thorough understanding of wireline transceiver concepts, architectures, and circuits
- Strong understanding of computers and programming languages (Python, C/C++)
- Demonstrated ability to work in a highly cross-functional role
- Experience with low loss laminates, high volume PCB manufacturing, and high-speed connectors
- Experience debugging and resolving EMI/EMC de-sense problems
- Passion for working in dynamic cross-functional role to optimize package, PCB, ASIC, mixed signal circuit to deliver best in class products

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines
- Some travel may occasionally be required

### 3.134 Silicon Photonics Design Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Silicon Photonics Design Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | 2+ years of photonics or electro-optical integrated circuit design |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642064002?gh_jid=8642064002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642064002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SILICON PHOTONICS DESIGN ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious photonics design engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation PIC for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has not previously been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design, analyze and simulate optical building blocks such as MZM and Microring modulators, Ge Photo diodes, dWDM filters, waveguides, couplers, dividers and polarization management circuitry in different integrated platforms such as silicon photonics and InGaAs/InP
- Derive specifications for the Photonics IC systems and circuits
- Design and model package optical interface including edge coupler and grating couplers
- Familiar with RF, Analog and mixed signal circuits
- Work with system architects, DSP, electro-optics, and ASIC engineers to partition functions between hardware and software domains
- Perform IC floor planning and layout
- Evaluate, characterize and measure electrical and optical building blocks of a high-speed optical link solution
- Assist in the development of automated test lab equipment for lab measurements
- Work with manufacturing engineers on production testing and qualification of the PIC circuits and systems
- Experience using simulation tools such as Lumerical, COMSOL and HFSS

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 2+ years of photonics or electro-optical integrated circuit design

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in electrical engineering, computer engineering (with emphasis on electro-optics IC design), or applied physics
- Experience using electrical simulation tools such as Spectre, ADS
- Knowledge of advanced packaging for a co-package optics (CPO) solution
- Electrical circuit design skills, and experience performing analysis and simulation linear/non-linear circuits such as high bandwidth modulator drivers, TIAs, CTLEs, filters, low noise and power amplifiers.
- Experience working on wideband circuit designs supporting high speed Serdes links with more than 100Gbps data rate and BW exceeding 10s of GHz
- Familiarity with high speed SerDes architecture and modulation schemes such as NRZ/ PAM4 and link protocols
- Familiarity with optical and radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generators, high speed oscilloscopes and BERTs
- Experience characterizing EIC/PIC performance for high speed optical Serdes

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.135 Sr. ASIC DFT Engineer (Silicon)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. ASIC DFT Engineer (Silicon) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Palo Alto, CA; Irvine, CA; Austin, TX |
| 경력 요건 | 5+ years of experience in semiconductor Design For Test (DFT) engineering, post-silicon validation, and/or production testing |
| 고용형태 | Regular |
| 게시일 | 2026-05-29 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8571283002?gh_jid=8571283002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8571283002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. ASIC DFT ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering and ASIC implementation). In this role, you will be developing next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Implement and optimize DFT architectures, including scan insertion, compression/decompression logic, memory BIST, and logic BIST, leveraging Siemens Tessent tools
- Integration and verification of Design for Test (DFT) IPs and fabrics within Subsystems
- Set up and run Automatic Test Pattern Generation (ATPG) tools and methodologies, including generating patterns for stuck-at, transition, and path delay fault models, while focusing on pattern compression, diagnosis, and hierarchical test flows.
- Run and debug non-timing and SDF annotated gate-level simulations
- Create and validate DFT patterns for post-silicon bringup and also help with ATE debug through all cycles of silicon characterization
- Develop test scripts, automate processes, and analyze data using programming languages such as Perl, Python, Tcl, or C++

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, or physics
- 5+ years of experience in semiconductor Design For Test (DFT) engineering, post-silicon validation, and/or production testing

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s or PhD in electrical engineering, computer engineering, physics, or related engineering field
- Extensive experience in post-silicon bringup, including silicon debug, failure analysis, and yield optimization on complex SoCs or ASICs
- Hands-on experience with Automated Test Equipment (ATE) platforms (e.g., Teradyne, Advantest) for high-volume manufacturing test development and debug
- Experience collaborating with cross-functional teams (e.g., design, verification, and manufacturing) to ensure DFT features meet production requirements, utilizing Siemens Tessent workflows
- Knowledge of industry standards for testability (e.g., IEEE 1500, 1687) and experience with low-power DFT techniques using Siemens Tessent
- Experience with In-System Test (IST), boundary scan (IEEE 1149.1), functional testing in embedded systems, or board-level diagnostics, preferably using Siemens Tessent tools
- Hands-on experience with Tessent Streaming Scan Network
- Experience with cell-aware fault models in ATPG
- Excellent problem-solving skills, with the ability to analyze complex test failures and implement corrective actions
- Strong communication skills for documenting test strategies, reporting results, and presenting to stakeholders
- Ability to work in a fast-paced environment, handling multiple projects and adapting to evolving technology nodes (e.g., 7nm and below)

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical milestones

### 3.136 Sr. High-Speed Electro-Optical IC Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. High-Speed Electro-Optical IC Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | 5+ years of photonics or electro-optical integrated circuit design |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642117002?gh_jid=8642117002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642117002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. HIGH-SPEED ELECTRO-OPTICAL IC ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious Electrical-optical Silicon photonics IC engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation PIC/EIC for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has not previously been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design, simulate and model electro-optical building blocks for a silicon photonics solution
- Design, simulate and model RF/analog/mixed signal circuits and systems
- Derive specifications for the Photonics IC/Electrical IC subsystems and circuits
- Develop Analog/Mixed-Signal/RF/Microwave circuits in SiGe or CMOS processes
- Work with system architects, DSP and electro-optics, and ASIC engineers to partition functions between hardware and software domains
- Perform IC floor planning and layout
- Model package and external parasitic components
- Evaluate, characterize and measure electrical and optical building blocks of a high-speed optical link solution
- Assist in the development of automated test lab equipment for lab measurements
- Work with manufacturing engineers on production testing and qualification of the EIC/PIC components and systems

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 5+ years of photonics or electro-optical integrated circuit design

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in electrical engineering or computer engineering with an emphasis in electro-optics integrated circuit design
- Experience using simulation tools such as Spectre, ADS, HFSS or Momentum, Ansys Lumerical, COMSOL
- Photonics design skills, and experience performing analysis and simulation of optical building blocks such as MZM and Microring modulators, Ge Photo diodes, dWDM filters, waveguides, couplers, dividers and polarization management circuitry
- Electrical circuit design skills, and experience performing analysis and simulation of both linear and non-linear circuits such as high bandwidth modulator drivers, TIAs, CTLEs, filters, low noise and power amplifiers.
- Knowledge of advanced packaging technology for optical engine integration in a co-package optics (CPO) solution
- Experience working on wideband circuit designs supporting high speed Serdes links with more than 100Gbps data rate and BW exceeding 10s of GHz
- Familiarity with high speed SerDes architecture, modulation schemes such as NRZ and PAM4 and link protocols
- Familiarity with optical and radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generators, high speed oscilloscopes and BERTs
- Experience characterizing EIC/PIC performance for high speed optical Serdes

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.137 Sr. IC Package Design Engineer (Silicon Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. IC Package Design Engineer (Silicon Engineering) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Irvine, CA; Austin, TX |
| 경력 요건 | 5+ years of experience with IC package design |
| 고용형태 | Regular |
| 게시일 | 2026-10-23 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8912180002?gh_jid=8912180002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8912180002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. IC PACKAGE DESIGN ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation ASICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. As an IC Package Design Engineer, you will be an integral part of the IC design team and lead packaging for custom in-house ASICs and RFICs for digital beam formers and modems.

##### RESPONSIBILITIES

- Own and drive advanced package selection, new product BGA configuration and package structure
- Responsible for package/SIP layout, optimization, design verification and tapeout
- Interface and coordinate with cross-functional groups throughout SpaceX on new product package selection, feasibility analysis and design
- Work cross-functionally, understand trade-offs, constraints, and optimizing silicon floor plan, bump and package pin out
- Simulate and optimize signal/power integrity and RF performance of the package design
- Drive methodology, innovations, and productivity improvements in package design

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or physics
- 5+ years of experience with IC package design

##### PREFERRED SKILLS AND EXPERIENCE

- Experience with Co-packaged Optics (CPO)
- Thorough understanding of signal and power integrity fundamentals
- Substrate design experience for RF, digital, high-speed and mixed signal die
- Experience with Cadence APD+/SIP or similar design tools
- Experience in package design electrical review, SI/PI analysis
- Fluent in SI/PI and EM simulation tools such as SIWave, HFSS, ADS
- Experience in package design for manufacturing reviews
- Familiar with BGA package substrate technologies
- Strong problem solving skills with strong engineering fundamentals

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed to meet mission critical deadlines

### 3.138 Sr. MMIC Design Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. MMIC Design Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 5+ years of research and/or industry experience in RF/microwave circuit design |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642074002?gh_jid=8642074002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642074002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### SR. MMIC DESIGN ENGINEER (RFIC ENGINEERING)

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, gateways, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious MMIC Design Engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation MMICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Derive hardware specifications for the RF system and MMIC blocks
- Develop MMIC products from initial specification to mass production and ensure full compatibility in all aspects of implementation in the system
- Simulate/model MMIC front end circuits (power amplifiers, low noise amplifiers, switches) at the circuit level and electromagnetic level, working with system architects, modem/DSP and ASIC engineers to partition functions between hardware and software domains
- Determine how to package and implement MMIC’s, and work with RF engineers and PCB designers to develop packages and/or modules
- Evaluate, characterize, and analyze full performance of MMIC prototypes
- Assist in the development of automated test equipment for lab measurements
- Work with manufacturing engineers on production testing of MMIC components and RF systems

##### BASIC QUALIFICATIONS

- Bachelor’s degree in an engineering discipline
- 5+ years of research and/or industry experience in RF/microwave circuit design
- Experience with GaAs and/or GaN MMIC design of linear and non-linear circuits such as power amplifiers, low noise amplifiers, mixers, filters and PLLs, including full circuit design and layout

##### PREFERRED SKILLS AND EXPERIENCE

- MS or PhD in an engineering discipline with emphasis in MMIC design, RF/microwave circuits, and/or electromagnetic theory
- Deep understanding of theory and MMIC design of RF front end blocks, from S-band to E-band frequency ranges
- RF/microwave design tool experience using ADS, HFSS, AWR or similar
- RF/microwave design in the Ku, Ka, V and E-band frequency range
- Familiar with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers, load pull and probe stations at millimeter wave frequencies
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- Understanding of electromagnetic propagation and antenna systems
- Schematic and layout using Altium Designer or other PCB design tools
- Experience in Matlab, Python, C++ or equivalent tools for modeling, analyzing and automating RF systems

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.139 Sr. RF Front-End Module Design Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RF Front-End Module Design Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 5+ years of research and/or industry experience in RF/Microwave engineering or RFIC engineering |
| 고용형태 | Regular |
| 게시일 | 2026-12-02 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8961321002?gh_jid=8961321002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8961321002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RF FRONT-END MODULE DESIGN ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated and technically excellent Sr. RF Front-End Module Design Engineer to develop cutting-edge RF modules for deployment into the Starlink Mobile network. You would be responsible for the specification, material-selection, design, simulation, integration, fabrication, production, measurement, debug, and optimization of compact, multi-chip modules (MCMs) containing custom RF front-end components. Come join us and contribute to RF systems that will expand the performance and capabilities of Starlink Mobile.

##### RESPONSIBILITIES

- Design and develop RF front-end MCMs for 5G NR, LTE, and Wi-Fi applications
- Integrate RFICs (PAs, LNAs, switches), power management ICs, BAW/SAW filters, printed passives, and SMDs into compact MCMs
- Design custom passives (inductors, couplers, etc.) printed into module laminates
- Specify RFIC and BAW filter performances; define pin-to-pin lineups, linearity performances, and coupling specifications of RF modules
- Work closely with BAW filter designers, RFIC designers, and package/layout engineers in module floor-planning
- Perform detailed circuit and EM simulations, and co-simulation of the full module with sub-components
- Conduct lab bring-up, characterization, and debugging of module prototypes; drive learnings into improving and optimizing subsequent prototype iterations
- Manage laminate and assembly suppliers
- Develop ATE test plans and coordinate with OSAT teams on implementation
- Support the integration of RF modules into production PCBAs
- Perform yield analysis and implement design improvements for high-volume production

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 5+ years of research and/or industry experience in RF/Microwave engineering or RFIC engineering

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in an engineering discipline with emphasis in RF/microwave circuits/systems, BAW/SAW resonators, advanced semiconductor packaging, or electromagnetic theory
- Experience in designing multi-chip RF modules for cellular or Wi-Fi applications
- Familiar with MCM substrate/packaging technologies (e.g. double-sided BGA), and manufacturing processes
- BAW filter design experience
- Thorough understanding of RF passive components and EM principles
- Experience in the design of linear and non-linear circuits such as power amplifiers, low noise amplifiers, mixers, filters and PLLs
- Module/RF/microwave design using ADS, HFSS, AWR (or similar tools)
- Experience in MATLAB, Python or equivalent tools for modeling and analyzing RF systems
- Familiar with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance for cellular and Wi-Fi systems
- Python programming experience for test automation

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to meet critical project milestones

### 3.140 Sr. RF/Microwave Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RF/Microwave Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA |
| 경력 요건 | 5+ years of research and/or industry experience in RF/microwave circuit design |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642097002?gh_jid=8642097002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642097002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RF/MICROWAVE ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink and Starlink Mobile. Starlink is the world’s most advanced broadband internet system, and the world’s largest satellite constellation, providing fast, reliable internet to millions of users worldwide. The Starlink Mobile network expands Starlink’s vision by providing global cellular connectivity from space.

We design, build, test, and operate all parts of the system – thousands of satellites, the backhaul gateways on the ground, the user terminals that allow customers to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated and technically excellent Sr. RF/Microwave engineer to help develop cutting-edge RFICs, MMICs, RF modules, and System-in-Package (SiP) solutions for deployment in Starlink’s satellites, ground infrastructure, and user terminals. We are working on next-generation hardware with operating frequencies ranging from cellular to mmWave. Come join us and contribute to RF systems that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design RF/microwave circuits, MMICs, passive/printed components, substrates, transitions, chip breakouts, matching networks, and packages (e.g. QFN, BGA)
- Design RF modules and SiPs, consisting of RFICs, BAW/SAW filters, SMDs, printed passives, etc.
- Test RF components (RFIC, MMICs, Modules) in the lab
- Develop hardware (PCBAs, coupons, sockets) and procure the necessary test equipment for complete RF component characterization and qualification (probing, bench testing, ESD testing, HTOL, etc.)
- Derive RF system and RF block specifications
- Work with manufacturing engineers and customer teams on production test and debug of RF assemblies

##### BASIC QUALIFICATIONS

- Bachelor’s degree in an engineering discipline
- 5+ years of research and/or industry experience in RF/microwave circuit design

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in an engineering discipline with emphasis in RF/microwave circuits/systems or electromagnetic theory
- Experience with design of linear and non-linear circuits such as power amplifiers, low noise amplifiers, mixers, filters and PLLs
- Thorough understanding of RF passive components and EM principles
- MMIC and/or RFIC design (full cycle) experience
- Module/SiP design (full cycle) experience
- RF/microwave design using ADS, HFSS, AWR or similar
- RF/microwave design in cellular, Ku, Ka, V, E, and/or W-band frequency range
- Schematic and layout using Altium Designer or other PCB design tools
- Experience in Matlab, Python, C++ or equivalent tools for modeling and analyzing RF systems
- Familiar with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance at microwave frequencies
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- Python programming experience for test automation

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.141 Sr. RFIC Design Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RFIC Design Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Irvine, CA; Redmond, WA; Palo Alto, CA |
| 경력 요건 | 5+ years of RF integrated circuit experience |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642078002?gh_jid=8642078002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642078002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RFIC DESIGN ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to 5M+ users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious RF/Analog IC engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation RFICs for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design, simulate and model RF/analog/mixed-signal circuits and systems
- Derive specifications for the RFIC subsystems and circuits
- Develop Analog/Mixed-Signal/RF/microwave circuits in SiGe or CMOS processes
- Work with system architects, modem/DSP and ASIC engineers to partition functions between hardware and software domains
- Perform IC floor planning and layout
- Model package and external parasitic components
- Evaluate and characterize prototypes of the design
- Characterize and analyze full radio performance
- Assist in the development of automated test lab equipment for lab measurements
- Work with manufacturing engineers on production testing and qualification of the RFIC components and systems

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 5+ years of RF integrated circuit experience

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in electrical engineering or computer engineering with an emphasis in RF/Analog/Mixed-signal integrated circuit design
- Experience using simulation tools such as Spectre, ADS, HFSS or Momentum
- Circuit design skills, and experience performing analysis and simulation of both linear and non-linear circuits such as phase-locked loops, vector modulators/demodulators, oscillators, mixers, filters, low noise and power amplifiers
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- Knowledge of RF transceiver architectures
- RF/microwave design in the Ku-band, K-band and Ka-band frequency range
- Familiarity with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance in microwave frequencies

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.142 Sr. RFIC Engineer (Starshield)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RFIC Engineer (Starshield) |
| 팀/조직 | Starshield Hardware Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | 5+ years of professional RF integrated circuit experience |
| 고용형태 | Regular |
| 게시일 | 2026-05-27 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8567083002?gh_jid=8567083002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8567083002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RFIC DESIGN ENGINEER (STARSHIELD)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads. As a RFIC Design Engineer on the Starshield team, you will be working on advanced development programs in support of U.S. National Security. In this role, you will be developing cutting-edge next-generation RFICs for deployment in space and ground infrastructures around the globe. You will work in a highly collaborative and fast-paced environment, where we are exploring unsolved problems and applying the SpaceX mindset of iterating rapidly to go from design and demo to operational capability at lightning pace.

##### RESPONSIBILITIES

- Design, simulate and model RF/analog/mixed-signal circuits and systems
- Derive specifications for the RFIC subsystems and circuits
- Develop analog/mixed-signal/RF/microwave circuits in SiGe, GaAs, GaN, or CMOS processes
- Work with system architects, modem/DSP and ASIC engineers to partition functions between hardware and software domains
- Perform IC floor planning and layout
- Own packaging prototypes, product development, and release to production. Model package and external parasitic components
- Evaluate and characterize prototypes of the design
- Assist in the development of automated test lab equipment for lab measurements
- Work with manufacturing engineers on production testing and qualification of the RFIC components and systems

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 5+ years of professional RF integrated circuit experience

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in electrical engineering or computer engineering with an emphasis in RF/analog/mixed-signal integrated circuit design
- Experience using simulation tools such as Spectre, ADS, HFSS or Momentum
- Circuit design skills, and experience performing analysis and simulation of both linear and non-linear circuits such as phase-locked loops, vector modulators/demodulators, oscillators, mixers, filters, low noise and power amplifiers
- Knowledge of digital communication systems, spread spectrum, single and multi-carrier techniques and modulation types such as QPSK, APSK and QAM
- Knowledge of RF transceiver architectures
- Deep understanding of theory and MMIC design of RF front end blocks, from S-band to W-band frequency ranges
- Familiarity with radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generator, network analyzers
- Experience characterizing radio performance in microwave frequencies

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones
- Willingness to travel for off-site testing
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.143 Sr. RFIC Layout Designer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RFIC Layout Designer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Irvine, CA; Redmond, WA; Palo Alto, CA |
| 경력 요건 | Bachelor’s degree in electrical or computer engineering and 5+ years of professional experience as an IC layout designer |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642092002?gh_jid=8642092002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642092002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RFIC LAYOUT DESIGNER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking motivated, proactive, and intellectually curious engineers who will work alongside world-class cross-disciplinary teams (systems architecture, ASIC design, firmware, pre-silicon verification, post-silicon validation, product engineering, manufacturing/production, and more). In this role, you will be on a team working on multiple silicon projects that are driving more integration, lower power, mixed signal architectures and advanced silicon technology for deployment in space and ground infrastructures. You will be an integral part of the IC design team and lead the discipline of layout at the technical level, and will work with RFIC/mixed signal designers on full chip layout of custom analog and RFIC designs.

##### RESPONSIBILITIES

- Work with the integrated circuit designers and chip leads to determine the chip floor plan; this includes strategies for power and ground distribution as well as working with packaging engineer to determine pad locations
- Accurately estimate the schedule for the layout work and identify areas of complexity that need early investigation
- Perform layout of custom RF and analog circuit blocks with attention to matching and minimizing parasitic capacitance in the layout
- Perform design rule checking, electrical rule checking and layout versus schematic checks and resolve errors
- Perform top-level layout integration with electrostatic discharge structures and pad assembly and perform final tape out (including density fill, running design for manufacturability checks and sharing GDS with the foundry)
- Work with EDA suppliers to trial new tools and features
- Generate guides and demos for others in the team to showcase improvements in layout technique

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical or computer engineering and 5+ years of professional experience as an IC layout designer; OR 8+ years of professional experience with integrated circuit layout design in lieu of a degree

##### PREFERRED SKILLS AND EXPERIENCE

- Strong analog layout skills
- Experience in advanced node IC layouts such as 22nm, 16nm, 7nm, 5nm or below
- Experience in layout of circuits with frequencies up to 50GHz
- Experience in layout of sensitive RF blocks such as low noise amplifiers, voltage controlled oscillators and mixers
- Experience with skill programming
- Experience with shell scripting, Perl, Python or similar language
- Experience managing revision control systems
- Experience with circuit design
- Understanding of layout considerations for device matching, coupling and noise isolation
- Working knowledge of Linux
- Excellent communication skills (both oral and written) are required
- Able to work independently on challenging problems

##### ADDITIONAL REQUIREMENTS

- Must be willing to work extended hours and weekends as needed to meet critical milestones

### 3.144 Sr. RFIC Layout Designer (Starshield Silicon)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. RFIC Layout Designer (Starshield Silicon) |
| 팀/조직 | Starshield Hardware Engineering |
| 근무지 | Hawthorne, CA |
| 경력 요건 | Bachelor’s degree in electrical or computer engineering or 8+ years of professional experience with integrated circuit layout design in lieu of a degree |
| 고용형태 | Regular |
| 게시일 | 2026-07-14 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8633426002?gh_jid=8633426002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8633426002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. RFIC LAYOUT DESIGNER (STARSHIELD SILICON)**

Starshield leverages SpaceX’s Starlink technology and launch capability to support national security efforts. While Starlink is designed for consumer and commercial use, Starshield is designed for government use, with an initial focus on earth observation, communications, and hosted payloads. As a Sr. RFIC Layout Engineer on the Starshield team, you will be working on advanced development programs in support of U.S. National Security.

We are seeking motivated, proactive, and intellectually curious engineers who will work alongside world-class cross-disciplinary teams (systems architecture, ASIC design, firmware, pre-silicon verification, post-silicon validation, product engineering, manufacturing/production, and more). In this role, you will be on a team working on multiple silicon projects that are driving more integration, lower power, mixed signal architectures and advanced silicon technology for deployment in space and ground infrastructures. You will be an integral part of the IC design team and lead the discipline of layout at the technical level and will work with RFIC/mixed signal designers on full chip layout of custom analog and RFIC designs.

##### RESPONSIBILITIES

- Work with the integrated circuit designers and chip leads to determine the chip floor plan; this includes strategies for power and ground distribution as well as working with packaging engineers to determine pad locations
- Accurately estimate the schedule for the layout work and identify areas of complexity that need early investigation
- Perform layout of custom RF and analog circuit blocks with attention to matching and minimizing parasitic capacitance in the layout
- Perform design rule checking, electrical rule checking and layout versus schematic checks and resolve errors
- Perform top-level layout integration with electrostatic discharge structures and pad assembly and perform final tape out (including density fill, running design for manufacturability checks and sharing GDS with the foundry)
- Work with EDA suppliers to trial new tools and features
- Generate guides and demos for others in the team to showcase improvements in layout technique

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical or computer engineering or 8+ years of professional experience with integrated circuit layout design in lieu of a degree
- 5+ years of professional experience as an IC layout designer

##### PREFERRED SKILLS AND EXPERIENCE

- Strong analog layout skills
- Experience in advanced node IC layouts such as 16nm, 7nm, 5nm or below
- Experience in layout of circuits with frequencies up to 50GHz
- Experience in layout of sensitive RF blocks such as low noise amplifiers, voltage-controlled oscillators and mixers
- Experience with skill programming
- Experience with shell scripting, Perl, Python or similar language
- Experience managing revision control systems
- Experience with circuit design
- Understanding of layout considerations for device matching, coupling and noise isolation
- Working knowledge of Linux
- Excellent communication skills (both oral and written) are required
- Able to work independently on challenging problems

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones
- An active clearance may provide the opportunity for you to work on sensitive SpaceX missions; if so, you will be subject to pre-employment drug and random drug and alcohol testing

### 3.145 Sr. SI/PI Engineer - Serdes, Satellites (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. SI/PI Engineer - Serdes, Satellites (Starlink) |
| 팀/조직 | Satellite Payload Engineering |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 5+ years of industry experience designing circuits, electronic products, or hardware |
| 고용형태 | Regular |
| 게시일 | 2026-07-10 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8627694002?gh_jid=8627694002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8627694002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SI/PI ENGINEER - SERDES, SATELLITES (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact. As we continue to upgrade and expand the constellation, we’re looking for best-in-class engineers to join the team.

As a Signal and Power Integrity Engineer on Starlink’s Payload Engineering team, you’ll have SI and PI ownership throughout the entire life-cycle of the portfolio of hardware that enables this connectivity, and sits at the intersection of electrical, mechanical, thermal analysis, software, and antenna/RF engineering. Early in any given product’s design cycle, your work will include everything from IP evaluation in the silicon architecture stage, package performance evaluation, stackup material selection and characterization, channel and PDN architecture, and PCB layout oversight. Once hardware is in hand, you will drive troubleshooting, characterization, qualification, and general debug across all phases of the product’s life.

As a subject matter expert on SI and PI, you will define the design, analysis, and verification processes and tools that the Starlink team uses when developing hardware. You will have wide latitude to determine how best to tackle these problems and be expected to spread the associated knowledge and techniques to engineers across the Starlink program.

##### RESPONSIBILITIES

:

- Specify, design, simulate, verify, qualify, define production screens for, and generally troubleshoot SI and PI aspects of advanced satellite hardware, such as:
  - Wireline and electro-optical communication systems with cutting edge (e.g. 10 to 112+ Gbps) SERDES, DSPs, retimers, and optoelectronics
  - High-speed and high-bandwidth memory interfaces (DDR4, LPDDR5, GPDDR6, QSPI NOR, eMMC, etc.)
  - Power needs and PDNs for the associated ASICs
- Work alongside RF engineers, antenna engineers, ASIC engineers, packaging engineers, mechanical engineers, thermal engineers, software engineers, supply chain, and production engineers (among others) to architect new products which will employ novel channels, interfaces, and power delivery strategies
- Derive top level specifications for PCB materials and channel subcomponents
- Design and optimize transition structures for the entire channel from die bump to die bump
- Drive detailed component selection to accompany your PDN designs
- Root cause and fix issues found in PCB manufacturing, PCBA test, or satellite integration
- Define best practices, simulation workflows, test methodologies, signoff criteria, and lab equipment needs for all SI/PI needs on Starlink satellite payloads

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, or physics
- 5+ years of industry experience designing circuits, electronic products, or hardware
- 2+ years of experience using one of the 3D EM simulation tools and high-speed digital channel simulators (CST, HFSS, ADS etc.)
- 2+ years of research or industry experience with high-speed digital design or power integrity

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in electrical engineering, computer engineering with emphasis in electromagnetic theory, transmission line theory, wireline transceivers, or power integrity
- 5+ years of electronic product experience designing hardware from concept through production; strong emphasis on full life-cycle development of new hardware products and not small incremental updates to legacy hardware
- 5+ years of experience architecting, implementing, and debugging cutting edge DSP based SERDES products (i.e. 56Gbps, 112Gbps, 224Gbps) working across package and PCB
- 5+ years of experience specifying, analyzing, debugging, and working with high speed, high bandwidth memory interfaces
- 5+ years of experience designing, implementing, and debugging power delivery networks for large processors, FPGAs, SoC, or ASICs with complex power requirements
- Thorough understanding of wireline transceiver concepts, architectures, and circuits
- Strong understanding of computers and programming languages (Python, C/C++)
- Demonstrated ability to work in a highly cross-functional role
- Experience with low loss laminates, high volume PCB manufacturing, and high-speed connectors
- Experience debugging and resolving EMI/EMC de-sense problems
- Passion for working in dynamic cross-functional role to optimize package, PCB, ASIC, mixed signal circuit to deliver best in class products

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines
- Some travel may occasionally be required

### 3.146 Sr. SOC/ASIC Physical Design Engineer (Silicon)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. SOC/ASIC Physical Design Engineer (Silicon) |
| 팀/조직 | Silicon Engineering |
| 근무지 | Austin, TX; Irvine, CA; Palo Alto, CA |
| 경력 요건 | 5+ years of ASIC and/or physical design flow development experience in industry |
| 고용형태 | Regular |
| 게시일 | 2026-12-08 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8977562002?gh_jid=8977562002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8977562002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SOC/ASIC PHYSICAL DESIGN ENGINEER (SILICON ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering, ASIC implementation). In this role, you will be developing cutting-edge next-generation silicon for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has previously not been available, affordable or reliable. Your efforts will help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Perform partition synthesis and physical implementation steps (e.g. synthesis, floorplanning, power/ground grid generation, place and route, timing, noise, physical verification, electromigration, voltage drop, logic equivalency and other signoff checks)
- Develop/improve physical design methodologies and automation scripts for various implementation steps
- Closely collaborate with the ASIC design team to drive architectural feasibility studies, develop timing, power and area design targets, and explore RTL/design tradeoffs
- Resolve design/timing/congestion and flow issues, identify potential solutions and drive execution
- Run, debug, and fix signoff closure issues in static timing analysis (STA), noise, logic equivalency, physical verification, electromigration and voltage drop

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering or computer science
- 5+ years of ASIC and/or physical design flow development experience in industry

##### PREFERRED SKILLS AND EXPERIENCE

- Strong experience in ASIC/SOC RTL2GDSII physical design and signoff flows
- Strong experience with industry standard EDA tools including understanding of their capabilities and underlying algorithms
- Knowledge of deep sub-micron FinFET and CMOS solid state physics
- Knowledge of CMOS digital design principles, basic standard cells their functionality, standard cell libraries
- Understanding of CMOS power dissipation in deep submicron processes leakage/dynamic
- Familiar with CMOS analog circuit and physical design
- Knowledge of DFT/Scan/MBIST/LBIST and understanding of their impact on physical design flows
- Good scripting skills (csh/bash, Perl, Python, TCL, Makefile etc.)
- Self-driven individual with a can-do attitude, willing to learn, and an ability to work in a dynamic group environment

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours and weekends as needed to meet critical project milestones

### 3.147 Sr. Signal Integrity Engineer - Serdes, Satellites (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Signal Integrity Engineer - Serdes, Satellites (Starlink) |
| 팀/조직 | Satellite Payload Engineering |
| 근무지 | Palo Alto, CA |
| 경력 요건 | 5+ years of industry experience designing circuits, electronic products, or hardware |
| 고용형태 | Regular |
| 게시일 | 2026-07-10 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8627692002?gh_jid=8627692002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8627692002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SIGNAL ENGINEER - SERDES, SATELLITES (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact. As we continue to upgrade and expand the constellation, we’re looking for best-in-class engineers to join the team.

As a Signal and Power Integrity Engineer on Starlink’s Payload Engineering team, you’ll have SI and PI ownership throughout the entire life-cycle of the portfolio of hardware that enables this connectivity, and sits at the intersection of electrical, mechanical, thermal analysis, software, and antenna/RF engineering. Early in any given product’s design cycle, your work will include everything from IP evaluation in the silicon architecture stage, package performance evaluation, stackup material selection and characterization, channel and PDN architecture, and PCB layout oversight. Once hardware is in hand, you will drive troubleshooting, characterization, qualification, and general debug across all phases of the product’s life.

As a subject matter expert on SI and PI, you will define the design, analysis, and verification processes and tools that the Starlink team uses when developing hardware. You will have wide latitude to determine how best to tackle these problems and be expected to spread the associated knowledge and techniques to engineers across the Starlink program.

##### RESPONSIBILITIES

:

- Specify, design, simulate, verify, qualify, define production screens for, and generally troubleshoot SI and PI aspects of advanced satellite hardware, such as:
  - Wireline and electro-optical communication systems with cutting edge (e.g. 10 to 112+ Gbps) SERDES, DSPs, retimers, and optoelectronics
  - High-speed and high-bandwidth memory interfaces (DDR4, LPDDR5, GPDDR6, QSPI NOR, eMMC, etc.)
  - Power needs and PDNs for the associated ASICs
- Work alongside RF engineers, antenna engineers, ASIC engineers, packaging engineers, mechanical engineers, thermal engineers, software engineers, supply chain, and production engineers (among others) to architect new products which will employ novel channels, interfaces, and power delivery strategies
- Derive top level specifications for PCB materials and channel subcomponents
- Design and optimize transition structures for the entire channel from die bump to die bump
- Drive detailed component selection to accompany your PDN designs
- Root cause and fix issues found in PCB manufacturing, PCBA test, or satellite integration
- Define best practices, simulation workflows, test methodologies, signoff criteria, and lab equipment needs for all SI/PI needs on Starlink satellite payloads

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, or physics
- 5+ years of industry experience designing circuits, electronic products, or hardware
- 2+ years of experience using one of the 3D EM simulation tools and high-speed digital channel simulators (CST, HFSS, ADS etc.)
- 2+ years of research or industry experience with high-speed digital design or power integrity

##### PREFERRED SKILLS AND EXPERIENCE

- Master’s degree or PhD in electrical engineering, computer engineering with emphasis in electromagnetic theory, transmission line theory, wireline transceivers, or power integrity
- 5+ years of electronic product experience designing hardware from concept through production; strong emphasis on full life-cycle development of new hardware products and not small incremental updates to legacy hardware
- 5+ years of experience architecting, implementing, and debugging cutting edge DSP based SERDES products (i.e. 56Gbps, 112Gbps, 224Gbps) working across package and PCB
- 5+ years of experience specifying, analyzing, debugging, and working with high speed, high bandwidth memory interfaces
- 5+ years of experience designing, implementing, and debugging power delivery networks for large processors, FPGAs, SoC, or ASICs with complex power requirements
- Thorough understanding of wireline transceiver concepts, architectures, and circuits
- Strong understanding of computers and programming languages (Python, C/C++)
- Demonstrated ability to work in a highly cross-functional role
- Experience with low loss laminates, high volume PCB manufacturing, and high-speed connectors
- Experience debugging and resolving EMI/EMC de-sense problems
- Passion for working in dynamic cross-functional role to optimize package, PCB, ASIC, mixed signal circuit to deliver best in class products

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines
- Some travel may occasionally be required

### 3.148 Sr. Silicon Photonics Design Engineer (RFIC Engineering)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Sr. Silicon Photonics Design Engineer (RFIC Engineering) |
| 팀/조직 | RFIC Engineering |
| 근무지 | Redmond, WA; Palo Alto, CA |
| 경력 요건 | 5+ years of photonics or electro-optical integrated circuit design |
| 고용형태 | Regular |
| 게시일 | 2026-07-21 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8642116002?gh_jid=8642116002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8642116002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**SR. SILICON PHOTONICS DESIGN ENGINEER (RFIC ENGINEERING)**

At SpaceX we’re leveraging our experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers that allow users to connect within minutes of unboxing, and the software that brings it all together. We’ve only begun to scratch the surface of Starlink’s potential global impact and are looking for best-in-class engineers to help maximize Starlink’s utility for communities and businesses around the globe.

We are seeking a motivated, proactive, and intellectually curious photonics design engineer who will work alongside world-class cross-disciplinary teams (systems, firmware, architecture, design, validation, product engineering). In this role, you will be developing cutting-edge next-generation PIC for deployment in space and ground infrastructures around the globe. These chips are enabling connectivity in places it has not previously been available, affordable or reliable. Join us to help deliver cutting-edge solutions that will expand the performance and capabilities of the Starlink network.

##### RESPONSIBILITIES

- Design, analyze, and simulate optical building blocks such as MZM and Microring modulators, Ge Photo diodes, dWDM filters, waveguides, couplers, dividers and polarization management circuitry in different integrated platforms such as silicon photonics and InGaAs/InP
- Derive specifications for the Photonics IC systems and circuits
- Design and model package optical interface including edge coupler and grating couplers
- Familiar with RF, Analog and mixed signal circuits
- Work with system architects, DSP, electro-optics, and ASIC engineers to partition functions between hardware and software domains
- Perform IC floor planning and layout
- Evaluate, characterize and measure electrical and optical building blocks of a high-speed optical link solution
- Assist in the development of automated test lab equipment for lab measurements
- Work with manufacturing engineers on production testing and qualification of the PIC circuits and systems
- Experience using simulation tools such as Lumerical, COMSOL and HFSS

##### BASIC QUALIFICATIONS

- Bachelor's degree in electrical engineering, computer engineering, or computer science
- 5+ years of photonics or electro-optical integrated circuit design

##### PREFERRED SKILLS AND EXPERIENCE

- Master's degree or PhD in electrical engineering, computer engineering (with emphasis on electro-optics IC design), or applied physics
- Experience using electrical simulation tools such as Spectre, ADS
- Knowledge of advanced packaging for a co-package optics (CPO) solution
- Electrical circuit design skills, and experience performing analysis and simulation linear/non-linear circuits such as high bandwidth modulator drivers, TIAs, CTLEs, filters, low noise and power amplifiers.
- Experience working on wideband circuit designs supporting high speed Serdes links with more than 100Gbps data rate and BW exceeding 10s of GHz
- Familiarity with high speed SerDes architecture and modulation schemes such as NRZ/ PAM4 and link protocols
- Familiarity with optical and radio related test equipment such as spectrum analyzers, vector signal analyzers, vector signal generators, high speed oscilloscopes and BERTs
- Experience characterizing EIC/PIC performance for high speed optical Serdes

##### ADDITIONAL REQUIREMENTS

- Ability to work long hours and weekends as necessary to support critical milestones

### 3.149 Electrical Test Engineering Manager

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Electrical Test Engineering Manager |
| 팀/조직 | Starlink Engineering Bastrop - Dev Ops |
| 근무지 | Bastrop, TX |
| 경력 요건 | 5+ years of experience in high-volume electrical or manufacturing test (ICT, flying probe, functional, or equivalent production board test) |
| 고용형태 | Regular |
| 게시일 | 2026-09-22 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8831208002?gh_jid=8831208002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8831208002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**ELECTRICAL TEST ENGINEERING MANAGER (STARLINK)**

SpaceX is leveraging its experience in building rockets and spacecraft to deploy Starlink, the world’s most advanced broadband internet system. Starlink is the world’s largest satellite constellation and is providing fast, reliable internet to millions of users worldwide. We design, build, test, and operate all parts of the system – thousands of satellites, consumer receivers, and the software that brings it all together.

As Electrical Test Engineering Manager you will own high-volume PCB electrical test at the Starlink factory in Bastrop. You will build and lead a team of engineers and specialists and own yield, coverage, escapes, and tester throughput. You set the technical bar for test programs, multi-unit fixture and rack design, and test PCBA design and release. You partner with CAM, PCB operations, and SMT, and you are the person leadership calls for tester status.

##### RESPONSIBILITIES

- Own high-volume production test: yield, coverage, escape rate, first-pass yield, tester throughput, and tester uptime; drive cross-functional root cause with CAM, PCB operations, and SMT.
- Build and lead a team of engineers and specialists: hire, develop, and set performance expectations.
- Own test fixture and rack design for multi-unit production test: mechanical design of fixtures and racks that hold and present multiple units, plus the electrical interface, designed for production rate, changeover, and durability.
- Own test PCBA design and release: schematic, layout, bring-up, and fabrication/assembly of boards used in the test process.
- Set the bar for test programs, fixtures/racks, test boards, and equipment (ICT / Teradyne, flying probe, and related GSE); sign production readiness for new products and panel revisions.
- Set priorities and capacity across new-product introduction, sustaining, and debug.
- Provide leadership a clear operating picture: staffing, yield, downtime, and throughput.
- Partner with electrical test leaders at other SpaceX factories to transfer working production test capability.
- Travel to other sites as needed; this role is based on site in Bastrop.

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, mechanical engineering, or other engineering discipline.
- 5+ years of experience in high-volume electrical or manufacturing test (ICT, flying probe, functional, or equivalent production board test).
- 2+ years leading engineers, including hiring and performance management.

##### PREFERRED SKILLS AND EXPERIENCE

- Owned a production test process including yield, escapes, and throughput (units per hour or equivalent).
- Fixture and multi-unit rack design (mechanical and electrical) used in production — design, debug, and change control.
- Designed and released test PCBAs (schematic and layout) and owned fabrication and assembly, or managed engineers who did.
- Hands-on experience with in-circuit test (ICT / Teradyne or equivalent) and/or flying probe sufficient to hold the technical bar.
- Built or transferred a test capability (new product, new panel, or new tester) from empty or from another site into production.
- Clear written and verbal communication and regular presence on the production floor.
- Experience developing engineers.

##### ADDITIONAL REQUIREMENTS

- Ability to work extended hours or weekends as needed for mission critical deadlines.

### 3.150 Manager, Gateway Electronics Engineering (Starlink)

| 항목 | 내용 |
|---|---|
| 회사 | SpaceX (Starlink · Starshield) |
| 포지션명 | Manager, Gateway Electronics Engineering (Starlink) |
| 팀/조직 | Starlink Product Engineering |
| 근무지 | Bastrop, TX |
| 경력 요건 | 7+ years of professional experience with hardware design/development or electronics test engineering |
| 고용형태 | Regular |
| 게시일 | 2026-12-06 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://boards.greenhouse.io/spacex/jobs/8967878002?gh_jid=8967878002 |
| API/원본 URL | https://boards-api.greenhouse.io/v1/boards/spacex/jobs/8967878002 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

**MANAGER, GATEWAY ELECTRONICS ENGINEERING (STARLNK)**

Starlink believes in providing fast, reliable internet to serve populations with little or no connectivity. We design, build, launch, and operate the world's largest constellation of satellites, enabling us to operate a global internet network unbounded by traditional ground infrastructure limitations. Starlink also designs, builds, and delivers high-volume consumer hardware that allows users to connect to these satellites within minutes of unboxing, as well as our advanced gateways that we deploy regionally throughout the world. The root of SpaceX’s success so far lies in our mission to keep all engineering and production in-house, which enables a tight feedback loop, nimble decision-making, and speedy deliverables. With millions of daily users worldwide already online, Starlink is truly a game changer and levels the playing field for those who were previously unconnected.

As the Electronics Manager on the Starlink team, you will be responsible for the design, performance, and reliability of next-generation gateways - ultimately ensuring that our ground station antenna hardware can withstand the harshest environmental conditions while maintaining reliable communication with millions of users on a global scale. You will interact regularly with senior leadership to influence the fundamental operation of our constellation and network while collaborating with electrical, silicon, software, mechanical, and manufacturing teams to steer this project from initial concept development to full-scale production.

##### RESPONSIBILITIES

- Manage a team of 5-10 engineers to rapidly design, develop, and validate highly reliable electronics for our gateway systems
- Drive electrical architecture, specification, component selection, circuit board design, implementation, verification, board bring-up, and debugging
- Define and manage all key project milestones and deliverables
- Maintain alignment with key partners such as antenna, software, mechanical, networking, thermal, manufacturing, and production test teams to drive overall business success
- Compile and maintain lessons learned to influence future designs. Understand and implement long-term technical and business solutions that meet/exceed goals to deliver for our customers and Starlink’s vision
- Drive product architecture with a focus on innovative solutions to achieve low cost, greater performance, best user experience, and extended reliability. Implement automated design validation tests and production tests as necessary
- Recruit, develop, and promote a team of exceptional engineers and/or specialists responsible for designing, analyzing, building, and testing existing and new Starlink gateways. Set standards, and hold the team accountable to deliver with high technical rigor and discipline
- Own and build out associated engineering lab or development workspaces; hire necessary team members to deliver assets required, and efficiently manage associated capital spend
- Consistently contribute effort, leadership, and creative thinking to solving complex problems in a collaborative fashion and under tight deadlines. Above all, remain dependable, which means being unfazed by ambiguity or major changes in strategic direction
- Ensure a strong focus is placed on safety and maintain an excellent safety record

##### BASIC QUALIFICATIONS

- Bachelor’s degree in electrical engineering, computer engineering, physics, or other engineering/STEM discipline
- 7+ years of professional experience with hardware design/development or electronics test engineering
- 3+ years of management experience

##### PREFERRED SKILLS & EXPERIENCE

- Previous experience managing large and multidisciplinary technical projects, ideally driving hardware design from concept through production; strong emphasis on full life-cycle development of new hardware products and not small incremental updates to legacy hardware
- Significant experience rapidly designing and delivering highly-reliable products, especially for harsh or high stakes environments in the field
- Significant experience designing and implementing mixed-signal circuit boards from concept through production using processors, FPGAs, Ethernet, multi-GHz Serdes, DRAM interfaces (DDR4), I2C, SPI, operational amplifiers, analog to digital and digital to analog converters, and power supply components
- Significant experience testing, troubleshooting, and debugging electronics
- Strong problem-solving skills when designing and qualifying hardware for EMC/EMI compliance and thermal management
- Strong understanding of computers and programming languages (Python, C/C++)
- Strong understanding of computer networking and interfaces (10/100/400/800G networking/Tbps switches)
- Strong understanding of optical networking architectures and fundamentals
- Experience in desktop/server Linux and embedded operating systems
- Experience leading a diverse team of engineers, while providing technical direction and strong mentorship
- Ability to communicate complex concepts, problems, and solutions clearly and effectively to all levels within the organization
- Ability to manage multiple concurrent programs and be able to discuss configuration, execution, and results in a technical manner

##### ADDITIONAL REQUIREMENTS

- Must travel to other SpaceX sites (Hawthorne, CA and Redmond, WA) as needed to interface with team members and drive technical projects
- Ability to work long hours and weekends as necessary

## 4. 본문 미수록 관련 공고 (목록만)

수록 상한(회사당 150건)을 넘어 본문 없이 목록만 남긴 관련 공고다. 우선순위는 한국 근무지 → 커널·드라이버·펌웨어·시스템SW·인터커넥트 → 런타임·컴파일러 → HW 순이었다.

| # | 포지션 | 분야 | 팀/조직 | 근무지 |
|---|---|---|---|---|
| 1 | [Avionics Systems Engineer (Falcon & Dragon)](https://boards.greenhouse.io/spacex/jobs/8805284002?gh_jid=8805284002) | 보드·서버 HW·SI/PI | Falcon and Dragon Avionics & Software Engineering | Hawthorne, CA |
| 2 | [Avionics Systems Engineer (Special Programs)](https://boards.greenhouse.io/spacex/jobs/8929143002?gh_jid=8929143002) | 보드·서버 HW·SI/PI | Falcon and Dragon | Hawthorne, CA |
| 3 | [Avionics Systems Engineer (Special Programs) - Top Secret Clearance](https://boards.greenhouse.io/spacex/jobs/8929464002?gh_jid=8929464002) | 보드·서버 HW·SI/PI | Falcon and Dragon | Hawthorne, CA |
| 4 | [Avionics Systems Engineer (Starship)](https://boards.greenhouse.io/spacex/jobs/8739392002?gh_jid=8739392002) | 보드·서버 HW·SI/PI | Starship Avionics Engineering | Starbase, TX |
| 5 | [Electrical Design Engineer (Falcon & Dragon Avionics)](https://boards.greenhouse.io/spacex/jobs/8629130002?gh_jid=8629130002) | 보드·서버 HW·SI/PI | Falcon and Dragon Avionics & Software Engineering | Hawthorne, CA |
| 6 | [Electrical Design Engineer (Starfall Avionics)](https://boards.greenhouse.io/spacex/jobs/8957885002?gh_jid=8957885002) | 보드·서버 HW·SI/PI | Falcon and Dragon Avionics & Software Engineering | Hawthorne, CA |
| 7 | [Electrical Design Engineer (Starlink Mobile)](https://boards.greenhouse.io/spacex/jobs/8563212002?gh_jid=8563212002) | 보드·서버 HW·SI/PI | Starlink Mobile Engineering | Redmond, WA |
| 8 | [Electrical Design Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8676042002?gh_jid=8676042002) | 보드·서버 HW·SI/PI | Starshield Hardware Engineering | Hawthorne, CA |
| 9 | [Electrical Design Engineer, Gateways & Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700387002?gh_jid=8700387002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 10 | [Electrical Design Engineer, Satellites Payload (Starlink)](https://boards.greenhouse.io/spacex/jobs/8682184002?gh_jid=8682184002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Palo Alto, CA |
| 11 | [Electrical Engineer (Raptor Avionics)](https://boards.greenhouse.io/spacex/jobs/8971867002?gh_jid=8971867002) | 보드·서버 HW·SI/PI | Raptor Components - Engineering | Hawthorne, CA |
| 12 | [Electrical Engineer (Starship Avionics)](https://boards.greenhouse.io/spacex/jobs/8593382002?gh_jid=8593382002) | 보드·서버 HW·SI/PI | Starship Electronics | Hawthorne, CA |
| 13 | [Electrical Engineer (Starship Avionics)](https://boards.greenhouse.io/spacex/jobs/8882529002?gh_jid=8882529002) | 보드·서버 HW·SI/PI | Starship Avionics Engineering | Starbase, TX |
| 14 | [Electrical Engineer, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8928704002?gh_jid=8928704002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Redmond, WA |
| 15 | [Electrical Hardware Engineer, AI Satellites (Starmind)](https://boards.greenhouse.io/spacex/jobs/8930403002?gh_jid=8930403002) | 보드·서버 HW·SI/PI | Starmind - Compute and Payloads | Bastrop, TX |
| 16 | [Electrical Hardware Engineer, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8928696002?gh_jid=8928696002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Redmond, WA |
| 17 | [Electrical Systems Engineer (Falcon & Dragon)](https://boards.greenhouse.io/spacex/jobs/8957866002?gh_jid=8957866002) | 보드·서버 HW·SI/PI | Falcon and Dragon Avionics & Software Engineering | Hawthorne, CA |
| 18 | [Electrical Systems Engineer (Special Programs)](https://boards.greenhouse.io/spacex/jobs/8957867002?gh_jid=8957867002) | 보드·서버 HW·SI/PI | Falcon and Dragon | Hawthorne, CA |
| 19 | [Electronic Design Engineer, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8928709002?gh_jid=8928709002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Redmond, WA |
| 20 | [Hardware Development Electrical Engineer (Starlink Aviation)](https://boards.greenhouse.io/spacex/jobs/8975321002?gh_jid=8975321002) | 보드·서버 HW·SI/PI | Starlink Aviation Engineering | Woodinville, WA |
| 21 | [Hardware Engineer, Gateways & Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700410002?gh_jid=8700410002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 22 | [Lead Hardware Development Engineer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8722642002?gh_jid=8722642002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 23 | [Lead PCB Designer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8940602002?gh_jid=8940602002) | 보드·서버 HW·SI/PI | Starshield Hardware Engineering | Hawthorne, CA |
| 24 | [PCB Designer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8584326002?gh_jid=8584326002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX; Redmond, WA |
| 25 | [PCB Designer (Starmind)](https://boards.greenhouse.io/spacex/jobs/8888740002?gh_jid=8888740002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 26 | [PCB Designer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8676063002?gh_jid=8676063002) | 보드·서버 HW·SI/PI | Starshield Hardware Engineering | Hawthorne, CA |
| 27 | [PCB Designer (Starship)](https://boards.greenhouse.io/spacex/jobs/8726924002?gh_jid=8726924002) | 보드·서버 HW·SI/PI | Starship Electronics | Hawthorne, CA |
| 28 | [Principal Electrical Design Engineer, Gateways & Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700422002?gh_jid=8700422002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 29 | [Principal Electrical Engineer, AI Satellites (Starmind)](https://boards.greenhouse.io/spacex/jobs/8816454002?gh_jid=8816454002) | 보드·서버 HW·SI/PI | Starmind - Compute and Payloads | Bastrop, TX |
| 30 | [Principal Electrical Engineer, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8703623002?gh_jid=8703623002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Redmond, WA |
| 31 | [Principal Hardware Engineer, Gateways & Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700449002?gh_jid=8700449002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 32 | [Sr. Avionics Systems Engineer (Falcon & Dragon)](https://boards.greenhouse.io/spacex/jobs/8957868002?gh_jid=8957868002) | 보드·서버 HW·SI/PI | Falcon and Dragon Avionics & Software Engineering | Hawthorne, CA |
| 33 | [Sr. Avionics Systems Engineer (Special Programs)](https://boards.greenhouse.io/spacex/jobs/8929172002?gh_jid=8929172002) | 보드·서버 HW·SI/PI | Falcon and Dragon | Hawthorne, CA |
| 34 | [Sr. Avionics Systems Engineer (Special Programs) - Top Secret Clearance](https://boards.greenhouse.io/spacex/jobs/8929466002?gh_jid=8929466002) | 보드·서버 HW·SI/PI | Falcon and Dragon | Hawthorne, CA |
| 35 | [Sr. Electrical Design Engineer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8937178002?gh_jid=8937178002) | 보드·서버 HW·SI/PI | Starshield Hardware Engineering | Hawthorne, CA |
| 36 | [Sr. Electrical Design Engineer, Gateways & Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700489002?gh_jid=8700489002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 37 | [Sr. Electrical Design Engineer, Satellites (Starlink)](https://boards.greenhouse.io/spacex/jobs/8703636002?gh_jid=8703636002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Redmond, WA |
| 38 | [Sr. Electrical Design Engineer, Satellites Payload (Starlink)](https://boards.greenhouse.io/spacex/jobs/8627689002?gh_jid=8627689002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Palo Alto, CA |
| 39 | [Sr. Electrical Hardware Engineer, AI Satellites (Starmind)](https://boards.greenhouse.io/spacex/jobs/8931127002?gh_jid=8931127002) | 보드·서버 HW·SI/PI | Starmind - Compute and Payloads | Bastrop, TX |
| 40 | [Sr. Electrical Systems Engineer (Falcon & Dragon)](https://boards.greenhouse.io/spacex/jobs/8957870002?gh_jid=8957870002) | 보드·서버 HW·SI/PI | Falcon and Dragon Avionics & Software Engineering | Hawthorne, CA |
| 41 | [Sr. Hardware Design Engineer - Electrical, Satellites Payload (Starlink)](https://boards.greenhouse.io/spacex/jobs/8627691002?gh_jid=8627691002) | 보드·서버 HW·SI/PI | Satellite Payload Engineering | Palo Alto, CA |
| 42 | [Sr. Hardware Development Engineer, Gateways & Customer Hardware (Starlink)](https://boards.greenhouse.io/spacex/jobs/8700513002?gh_jid=8700513002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 43 | [Sr. PCB Designer (Starlink)](https://boards.greenhouse.io/spacex/jobs/8662843002?gh_jid=8662843002) | 보드·서버 HW·SI/PI | Starlink Product Engineering | Bastrop, TX |
| 44 | [Sr. PCB Designer (Starshield)](https://boards.greenhouse.io/spacex/jobs/8941867002?gh_jid=8941867002) | 보드·서버 HW·SI/PI | Starshield Hardware Engineering | Hawthorne, CA |
| 45 | [Sr. PCB Designer (Starship)](https://boards.greenhouse.io/spacex/jobs/8726753002?gh_jid=8726753002) | 보드·서버 HW·SI/PI | Starship Electronics | Hawthorne, CA |
