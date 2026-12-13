# Apple — AI 가속기·시스템 스택 관련 공개 JD 추출

- **출처(공식 채용 페이지)**: https://jobs.apple.com
- **데이터 소스**: jobs.apple.com 공개 검색 페이지(임베디드 결과 데이터)와 공고 상세 페이지
- **확인 날짜**: 2026-12-13
- **본문 수록 공고**: 150건 / 본문 없이 목록만 수록: 538건 (§4)
- **회사·조직 메모**: 관련 공고 대부분이 Hardware Technologies 실리콘(SerDes, DDR PHY, 타이밍/EMIR CAD, GPU/CPU DV, 실리콘 검증)이고 거점은 Cupertino·Austin·이스라엘(Haifa/Herzliya)·뮌헨이다. 사용자 관심과 가장 가까운 것은 Core OS(Separation Kernel, Exclaves·Secure IPC, Darwin, USB4/Thunderbolt, 가상화(London, KVM/QEMU), Linux 드라이버/커널(Beaverton·Dublin))와 Private Cloud Compute(cloudOS, 서버 BMC 펌웨어, 데이터센터 HW 통합) 계열이다. NVMe·스토리지 직무는 SSD Validation SW(Herzliya)·NAND ATE 정도로 드물다. 한국(서울) 기술 직무는 Packaging Assembly Engineer 1건뿐.
- **범위·추출 방법**: 검색어(silicon, SoC, RTL, "design verification", DFT, "physical design", firmware, kernel, "device driver", boot, PCIe, "neural engine", compiler, "private cloud compute" 등)로 고유 1,885건 → 관련 1,136건. 커널·드라이버·펌웨어·시스템SW·인터커넥트만으로 본문 150건 중 149건이 차서, 런타임·컴파일러는 1건, 실리콘 설계·DV·PD·DFT는 한국 패키징 1건 외 전부 §4 목록에 있다(지역만 다른 중복 448건 제외 후 538건). §4 분야는 제목·팀·요약만 보고 정했다. DFT(6,653건)·driver(371건)처럼 느슨하게 걸리는 검색어는 관련도 상위 300건만 봤다. 경력 미기재 67건. 제거한 공통 문구: EEO, Accessibility, "ongoing basis"만 적힌 Application Deadline. 공고별 급여(Pay & Benefits)는 남겼다.
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로다. 같은 회사 공고의 40% 이상에 글자 그대로 반복되는 섹션(회사 소개·EEO·복리후생 등)만 §1에 한 번 싣고 각 공고에서는 생략했다.
- 관련 문서: [[README]] (빅테크 인덱스), 한국 NPU 회사 JD는 [[npu-company-jd/README]], 레이어별 공통 요구는 [[common-stack-requirements]]

## 1. 공통 안내 (여러 공고에 동일하게 반복되는 섹션)

반복 섹션 없음 — 각 공고 본문을 그대로 실었다.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [Core Bring Up Engineer, Core OS](https://jobs.apple.com/en-us/details/200695317/core-bring-up-engineer-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 2 | [Core OS Software Engineer - USB4/Thunderbolt](https://jobs.apple.com/en-us/details/200685812/core-os-software-engineer-usb4-thunderbolt) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 3 | [Darwin Runtime Engineer, Core OS](https://jobs.apple.com/en-us/details/200678840/darwin-runtime-engineer-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 0-3+ years of relevant industry experience in low level systems programming | Cupertino, United States | S |
| 4 | [Darwin Runtime Engineer, Core OS](https://jobs.apple.com/en-us/details/200691491/darwin-runtime-engineer-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 6+ years of Experience with UNIX-like systems | Cupertino, United States | S |
| 5 | [Embedded OS Software Engineer, Separation Kernel, Core OS](https://jobs.apple.com/en-us/details/200695580/embedded-os-software-engineer-separation-kernel-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Ottawa, Canada | S |
| 6 | [Embedded SOC Drivers Engineer](https://jobs.apple.com/en-us/details/200693191/embedded-soc-drivers-engineer) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 7 | [Embedded Software Engineer - Always On Platforms, Core OS](https://jobs.apple.com/en-us/details/200695375/embedded-software-engineer-always-on-platforms-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 8 | [GPU Performance Modeling Driver Engineer](https://jobs.apple.com/en-us/details/200660064-0157/gpu-performance-modeling-driver-engineer) | 커널·디바이스 드라이버·가상화 | Hardware | 명시 없음 | Austin, United States; Cambridge, United States; Cupertino, United States; San Diego, United States | S |
| 9 | [Graphics (GPU) Driver Development Engineer](https://jobs.apple.com/en-us/details/200698029-0157/graphics-gpu-driver-development-engineer) | 커널·디바이스 드라이버·가상화 | Hardware | Minimum BS and 3+ years of relevant industry experience | Austin, United States; Orlando, United States; Santa Clara, United States | S |
| 10 | [Internship - Display Driver Engineer](https://jobs.apple.com/en-us/details/200694489/internship-display-driver-engineer) | 커널·디바이스 드라이버·가상화 | Students | Internship (student) | London, United Kingdom | S |
| 11 | [Kernel Driver Engineer - Graphics, Games, & ML](https://jobs.apple.com/en-us/details/200699346/kernel-driver-engineer-graphics-games-ml) | 커널·디바이스 드라이버·가상화 | Software and Services | 5 plus years of Kernel-mode device-driver development and debugging experience | Cupertino, United States | S |
| 12 | [Kernel Driver Engineer - Graphics, Games, & ML](https://jobs.apple.com/en-us/details/200679763/kernel-driver-engineer-graphics-games-ml) | 커널·디바이스 드라이버·가상화 | Software and Services | 5 plus years of strong programming skills in C/C++ | Cupertino, United States | S |
| 13 | [Linux Kernel Engineer](https://jobs.apple.com/en-us/details/200651433/linux-kernel-engineer) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Dublin, Ireland | S |
| 14 | [Offensive Security Researcher, Kernel & Embedded Security](https://jobs.apple.com/en-us/details/200667546/offensive-security-researcher-kernel-embedded-security) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | New York City, United States | S |
| 15 | [Product Display Driver Engineer, Graphics, Games, and ML](https://jobs.apple.com/en-us/details/200693806/product-display-driver-engineer-graphics-games-and-ml) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 16 | [Secure Kernel Engineering Intern, Sydney](https://jobs.apple.com/en-us/details/200680345/secure-kernel-engineering-intern-sydney) | 커널·디바이스 드라이버·가상화 | Software and Services | Internship (student) | Sydney, Australia | S |
| 17 | [Software Development Engineer - Core OS](https://jobs.apple.com/en-us/details/200689475/software-development-engineer-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Prague, Czechia | S |
| 18 | [Software Development Engineer - Security, Core OS](https://jobs.apple.com/en-us/details/200689992/software-development-engineer-security-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 19 | [Software Engineer (Virtualisation)](https://jobs.apple.com/en-us/details/200686352/software-engineer-virtualisation) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | London, United Kingdom | S |
| 20 | [Software Engineer - Darwin Server, Core OS](https://jobs.apple.com/en-us/details/200674361/software-engineer-darwin-server-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 21 | [Software Engineer Intern - Core OS](https://jobs.apple.com/en-us/details/200683709/software-engineer-intern-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | Internship (student) | Taipei, Taiwan | S |
| 22 | [Software Engineer Intern(Core OS)-Shanghai](https://jobs.apple.com/en-us/details/200494844/software-engineer-intern-core-os-shanghai) | 커널·디바이스 드라이버·가상화 | Software and Services, Students | Internship (student) | Shanghai, China | S |
| 23 | [Software Engineer: Linux Driver and Kernel Developer](https://jobs.apple.com/en-us/details/200686659-0157/software-engineer-linux-driver-and-kernel-developer) | 커널·디바이스 드라이버·가상화 | Hardware | Bachelor's degree in Electrical Engineering, Mechanical Engineering, Computer Science, or a related field and 10+ years  | Austin, United States; Beaverton, United States; Cupertino, United States; San Diego, United States | S |
| 24 | [Software Performance Engineer for Memory, CoreOS](https://jobs.apple.com/en-us/details/200687840/software-performance-engineer-for-memory-coreos) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 25 | [Systems Software Engineer, Core OS](https://jobs.apple.com/en-us/details/200676717/systems-software-engineer-core-os) | 커널·디바이스 드라이버·가상화 | Software and Services | 명시 없음 | San Diego, United States | S |
| 26 | [Virtualization Software Engineering Internship, CoreOS](https://jobs.apple.com/en-us/details/200694316/virtualization-software-engineering-internship-coreos) | 커널·디바이스 드라이버·가상화 | Software and Services | Internship (student) | London, United Kingdom | S |
| 27 | [5G/4G Physical Layer Firmware Verification and Integration Engineer](https://jobs.apple.com/en-us/details/200698859/5g-4g-physical-layer-firmware-verification-and-integration-engineer) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | San Diego, United States | A |
| 28 | [5G/4G Physical Layer Firmware Verification and Integration Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200684158/5g-4g-physical-layer-firmware-verification-and-integration-engineer-m-f-d) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | Munich, Germany | A |
| 29 | [Bluetooth Firmware Engineer, Wireless Technologies & Ecosystems](https://jobs.apple.com/en-us/details/200680267/bluetooth-firmware-engineer-wireless-technologies-ecosystems) | 펌웨어·부트·BSP·BMC | Software and Services | Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, with 2+ years o | San Diego, United States | A |
| 30 | [Bluetooth/Thread Embedded Software Engineer, Wireless Technologies & Ecosystems](https://jobs.apple.com/en-us/details/200695275/bluetooth-thread-embedded-software-engineer-wireless-technologies-ecosystems) | 펌웨어·부트·BSP·BMC | Software and Services | 3+ years of embedded software development experience | Cupertino, United States | A |
| 31 | [Camera Embedded Software Engineer](https://jobs.apple.com/en-us/details/200699190/camera-embedded-software-engineer) | 펌웨어·부트·BSP·BMC | Hardware | BS and a minimum of 3 years relevant industry experience | Cupertino, United States | A |
| 32 | [Camera Embedded Software Engineer](https://jobs.apple.com/en-us/details/200688295/camera-embedded-software-engineer) | 펌웨어·부트·BSP·BMC | Hardware | BS and a minimum of 3 years relevant industry experience | Cupertino, United States | A |
| 33 | [Camera Embedded Software Engineer](https://jobs.apple.com/en-us/details/200687837/camera-embedded-software-engineer) | 펌웨어·부트·BSP·BMC | Hardware | BS and a minimum of 10 years relevant industry experience | Sunnyvale, United States | A |
| 34 | [Cellular 5G /4G Physical Layer Firmware Engineer](https://jobs.apple.com/en-us/details/200647482/cellular-5g-4g-physical-layer-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | Bengaluru, India | A |
| 35 | [Cellular Layer-1 Control Software Development Engineer, Wireless Technologies & Ecosystems](https://jobs.apple.com/en-us/details/200681316/cellular-layer-1-control-software-development-engineer-wireless-technologies-ecosystems) | 펌웨어·부트·BSP·BMC | Software and Services | 0-5+ years of relevant industry experience | Sunnyvale, United States | A |
| 36 | [Core Wi-Fi Embedded Software Engineer, Wireless Technologies & Ecosystems](https://jobs.apple.com/en-us/details/200657812/core-wi-fi-embedded-software-engineer-wireless-technologies-ecosystems) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | San Diego, United States | A |
| 37 | [DSP Real-time Embedded Engineer - Q](https://jobs.apple.com/en-us/details/200665695/dsp-real-time-embedded-engineer-q) | 펌웨어·부트·BSP·BMC | Software and Services | 10+ years of professional experience in embedded firmware development, with a significant focus on DSP implementation, i | Herzliya, Israel | A |
| 38 | [Display Firmware Engineer](https://jobs.apple.com/en-us/details/200688544/display-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | Bachelor's degree in EE/CS/CSE with a minimum of 3 years of professional experience | San Francisco Bay Area, United States | A |
| 39 | [Early Career - 5G/4G Physical Layer Firmware Verification and Integration Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200684164/early-career-5g-4g-physical-layer-firmware-verification-and-integration-engineer-m-f-d) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | Munich, Germany | A |
| 40 | [Embedded 5G/4G Cellular Physical Layer Data Path Signal Processing Firmware Engineer](https://jobs.apple.com/en-us/details/200697751-3543/embedded-5g-4g-cellular-physical-layer-data-path-signal-processing-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | San Diego, United States; Sunnyvale, United States | A |
| 41 | [Embedded Engineer for the Silicon validation team](https://jobs.apple.com/en-us/details/200694733-1451/embedded-engineer-for-the-silicon-validation-team) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | Haifa, Israel; Herzliya, Israel | A |
| 42 | [Embedded Engineer for the Silicon validation team](https://jobs.apple.com/en-us/details/200686347-1451/embedded-engineer-for-the-silicon-validation-team) | 펌웨어·부트·BSP·BMC | Hardware | 3+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments | Haifa, Israel; Herzliya, Israel | A |
| 43 | [Embedded FW Engineer](https://jobs.apple.com/en-us/details/200611225/embedded-fw-engineer) | 펌웨어·부트·BSP·BMC | Software and Services | At least 5 years of embedded software/firmware design and implementation | Herzliya, Israel | A |
| 44 | [Embedded Firmware Engineer - Image Signal Processor (ISP)](https://jobs.apple.com/en-us/details/200691079-0836/embedded-firmware-engineer-image-signal-processor-isp) | 펌웨어·부트·BSP·BMC | Hardware | 3+ years of experience developing multi-threaded software within embedded RTOS environments | Cupertino, United States; San Diego, United States | A |
| 45 | [Embedded Firmware Verification Engineer](https://jobs.apple.com/en-us/details/200684253/embedded-firmware-verification-engineer) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | San Diego, United States | A |
| 46 | [Embedded Machine Learning Engineer, Wireless Technologies & Ecosystems](https://jobs.apple.com/en-us/details/200626983/embedded-machine-learning-engineer-wireless-technologies-ecosystems) | 펌웨어·부트·BSP·BMC | Software and Services | Bachelor’s degree (3+ years experience) or Master’s degree (2+ year experience) in CS, EE, or a related technical field | Seattle, United States | A |
| 47 | [Embedded Platform Engineer](https://jobs.apple.com/en-us/details/200672340/embedded-platform-engineer) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | Herzliya, Israel | A |
| 48 | [Embedded Real Time Critical Control Firmware Engineer](https://jobs.apple.com/en-us/details/200697761-3543/embedded-real-time-critical-control-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | San Diego, United States; Sunnyvale, United States | A |
| 49 | [Embedded SW Engineer -  System & Firmware Diagnostics](https://jobs.apple.com/en-us/details/200659630/embedded-sw-engineer-system-firmware-diagnostics) | 펌웨어·부트·BSP·BMC | Hardware | 4 years of embedded software design and implementation | Herzliya, Israel | A |
| 50 | [Embedded Software Engineer](https://jobs.apple.com/en-us/details/200615795/embedded-software-engineer) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | Shenzhen, China | A |
| 51 | [Embedded Software Engineer - Thermal Management](https://jobs.apple.com/en-us/details/200698588/embedded-software-engineer-thermal-management) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | San Diego, United States | A |
| 52 | [Embedded Software Engineer, Audio & Media Technologies](https://jobs.apple.com/en-us/details/200624275/embedded-software-engineer-audio-media-technologies) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | Cupertino, United States | A |
| 53 | [Embedded Software Infrastructure Engineer](https://jobs.apple.com/en-us/details/200697615/embedded-software-infrastructure-engineer) | 펌웨어·부트·BSP·BMC | Hardware | Minimum of 3+ years of experience in software development or validation | Cupertino, United States | A |
| 54 | [Embedded Systems Engineer](https://jobs.apple.com/en-us/details/200694977/embedded-systems-engineer) | 펌웨어·부트·BSP·BMC | Hardware, Software and Services | BS or equivalent experience in CS/CE/EE or related fields plus 4yrs experience | Cupertino, United States | A |
| 55 | [Firmware Bluetooth Engineer](https://jobs.apple.com/en-us/details/200697816/firmware-bluetooth-engineer) | 펌웨어·부트·BSP·BMC | Software and Services | 5+ years of real-time embedded software development experience (design and implementation) | Haifa, Israel | A |
| 56 | [Firmware Embedded - MSP](https://jobs.apple.com/en-us/details/200694473/firmware-embedded-msp) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | Herzliya, Israel | A |
| 57 | [Firmware Engineer](https://jobs.apple.com/en-us/details/200671374/firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | 6+ years of professional experience in firmware and device driver development | Cupertino, United States | A |
| 58 | [Firmware Engineer - Instrument Engineering](https://jobs.apple.com/en-us/details/200694039/firmware-engineer-instrument-engineering) | 펌웨어·부트·BSP·BMC | Hardware | BS Degree in Telecommunications/Electrical Engineering or similar degree with at least 2 years work experience | Madrid Metro, Spain | A |
| 59 | [Firmware Engineer - Server BMC](https://jobs.apple.com/en-us/details/200690553-0157/firmware-engineer-server-bmc) | 펌웨어·부트·BSP·BMC | Hardware | 7+ years of experience in embedded Linux development with strong C/C++ programming skills, plus scripting in Bash and Py | Austin, United States; Seattle, United States; Sunnyvale, United States | A |
| 60 | [Firmware Security Researcher, SEAR](https://jobs.apple.com/en-us/details/200696297/firmware-security-researcher-sear) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | Cupertino, United States | A |
| 61 | [Firmware Validation Engineer](https://jobs.apple.com/en-us/details/200693294/firmware-validation-engineer) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | San Francisco Bay Area, United States | A |
| 62 | [HID Firmware Engineer](https://jobs.apple.com/en-us/details/200697328/hid-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | BS in Computer Science, Engineering, or related field with 3+ years of relevant industry experience | Cupertino, United States | A |
| 63 | [Lab Systems Engineer, Silicon Bring-Up & Automation Platforms](https://jobs.apple.com/en-us/details/200678014/lab-systems-engineer-silicon-bring-up-automation-platforms) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | San Francisco Bay Area, United States | A |
| 64 | [Mixed-Signal IP Firmware Engineer](https://jobs.apple.com/en-us/details/200629450/mixed-signal-ip-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | BS degree in technical discipline with minimum 10 years of relevant experience | Cupertino, United States | A |
| 65 | [Offensive Security Researcher - Embedded Security, SEAR](https://jobs.apple.com/en-us/details/200699058/offensive-security-researcher-embedded-security-sear) | 펌웨어·부트·BSP·BMC | Software and Services | 명시 없음 | Zurich, Switzerland | A |
| 66 | [PHY Firmware Design & Development Engineer](https://jobs.apple.com/en-us/details/200696454-0881/phy-firmware-design-development-engineer) | 펌웨어·부트·BSP·BMC | Hardware, Software and Services | 5+ years of experience in low-level real-time/embedded programming and firmware architecture – mandatory | Israel, Israel; Herzliya, Israel | A |
| 67 | [Real - Time Embedded Engineer - Q](https://jobs.apple.com/en-us/details/200665701/real-time-embedded-engineer-q) | 펌웨어·부트·BSP·BMC | Software and Services | 10+ years of professional experience in embedded firmware development | Herzliya, Israel | A |
| 68 | [Senior Cellular Layer-1 Control Software Development Engineer, Wireless Technologies & Ecosystems](https://jobs.apple.com/en-us/details/200681318/senior-cellular-layer-1-control-software-development-engineer-wireless-technologies-ecosystems) | 펌웨어·부트·BSP·BMC | Software and Services | 5-10 years of relevant industry experience | Sunnyvale, United States | A |
| 69 | [Senior Embedded Engineer for the Silicon validation team](https://jobs.apple.com/en-us/details/200686344-1451/senior-embedded-engineer-for-the-silicon-validation-team) | 펌웨어·부트·BSP·BMC | Hardware | 10+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments | Haifa, Israel; Herzliya, Israel | A |
| 70 | [Senior Firmware Engineer](https://jobs.apple.com/en-us/details/200690910-0836/senior-firmware-engineer) | 펌웨어·부트·BSP·BMC | Software and Services, Hardware | 5+ years of professional experience in embedded firmware development for high-volume consumer accessories or mobile hard | Cupertino, United States; San Jose, United States | A |
| 71 | [Silicon Validation Embedded Engineer - GPU IP](https://jobs.apple.com/en-us/details/200666054/silicon-validation-embedded-engineer-gpu-ip) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | Jerusalem, Israel | A |
| 72 | [SoC Embedded Software Engineer for Factory](https://jobs.apple.com/en-us/details/200694412/soc-embedded-software-engineer-for-factory) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | Cupertino, United States | A |
| 73 | [SoC Firmware Engineer](https://jobs.apple.com/en-us/details/200656978/soc-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | Minimum of BS + 0 years relevant industry experience | Cupertino, United States | A |
| 74 | [Software Engineer, Embedded Software](https://jobs.apple.com/en-us/details/200696251/software-engineer-embedded-software) | 펌웨어·부트·BSP·BMC | Hardware | 명시 없음 | Cupertino, United States | A |
| 75 | [WiFi FW Engineer](https://jobs.apple.com/en-us/details/200688385/wifi-fw-engineer) | 펌웨어·부트·BSP·BMC | Hardware | with 3 plus years of industry experience | Herzliya, Israel | A |
| 76 | [Wireless Firmware Engineer](https://jobs.apple.com/en-us/details/200692146/wireless-firmware-engineer) | 펌웨어·부트·BSP·BMC | Hardware | BS and 3+ years of relevant industry experience | Shanghai, China | A |
| 77 | [Cellular Baseband Security Research Intern](https://jobs.apple.com/en-us/details/200693660/cellular-baseband-security-research-intern) | 시스템SW·플랫폼SW | Software and Services | Internship (student) | Paris, France | A |
| 78 | [Client Software Engineer - Private Cloud Compute](https://jobs.apple.com/en-us/details/200673602/client-software-engineer-private-cloud-compute) | 시스템SW·플랫폼SW | Software and Services | 5+ years of Software Engineering experience with strong programming skills in Objective-C and/or Swift | Seattle, United States | A |
| 79 | [Core Audio System Software Engineer](https://jobs.apple.com/en-us/details/200666534/core-audio-system-software-engineer) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Cupertino, United States | A |
| 80 | [Graduate Systems Software Engineer – File Provider Sync (CoreOS)](https://jobs.apple.com/en-us/details/200695891/graduate-systems-software-engineer-file-provider-sync-coreos) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Paris, France | A |
| 81 | [HW/SW Interface Software Engineer](https://jobs.apple.com/en-us/details/200696349-0157/hw-sw-interface-software-engineer) | 시스템SW·플랫폼SW | Hardware, Software and Services | 명시 없음 | Austin, United States; Cupertino, United States | A |
| 82 | [Machine Learning System Software Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200686167/machine-learning-system-software-engineer-m-f-d) | 시스템SW·플랫폼SW | Hardware | BS and a minimum of 10 years relevant industry experience | Munich, Germany | A |
| 83 | [OS Performance Engineer](https://jobs.apple.com/en-us/details/200697241/os-performance-engineer) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Cupertino, United States | A |
| 84 | [Offensive Security Researcher - Server Platform & Secure Computing, SEAR](https://jobs.apple.com/en-us/details/200683450/offensive-security-researcher-server-platform-secure-computing-sear) | 시스템SW·플랫폼SW | Machine Learning and AI | 명시 없음 | Paris, France | A |
| 85 | [Offensive Security Researcher - Userland & Kernel Security](https://jobs.apple.com/en-us/details/200687699/offensive-security-researcher-userland-kernel-security) | 시스템SW·플랫폼SW | Machine Learning and AI | 명시 없음 | Paris, France | S |
| 86 | [Red Team Platform and Hardware Security Researcher, SEAR](https://jobs.apple.com/en-us/details/200691889/red-team-platform-and-hardware-security-researcher-sear) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Paris, France | A |
| 87 | [Security Software Engineer, OS Security, SEAR](https://jobs.apple.com/en-us/details/200667231/security-software-engineer-os-security-sear) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Cupertino, United States | A |
| 88 | [Senior Cellular Virtual Platform Developer](https://jobs.apple.com/en-us/details/200688686/senior-cellular-virtual-platform-developer) | 시스템SW·플랫폼SW | Software and Services | 4 to 14 years of experience in virtual platform development, including Virtual Prototyping, IP modeling (e | Bengaluru, India | A |
| 89 | [Senior Linux System Engineer - ACS](https://jobs.apple.com/en-us/details/200440680/senior-linux-system-engineer-acs) | 시스템SW·플랫폼SW | Hardware, Software and Services | 명시 없음 | Seattle, United States | A |
| 90 | [Senior Software Engineer, ML Build & Release Quality - Private Cloud Computing](https://jobs.apple.com/en-us/details/200676213/senior-software-engineer-ml-build-release-quality-private-cloud-computing) | 시스템SW·플랫폼SW | Software and Services | 10 or more years in release engineering, build infrastructure and production releases | Seattle, United States | A |
| 91 | [Senior Software Engineer, System Performance](https://jobs.apple.com/en-us/details/200695312/senior-software-engineer-system-performance) | 시스템SW·플랫폼SW | Software and Services | 5 years of Software Development Experience | Seattle, United States | A |
| 92 | [Senior Software Engineer: CloudOS Build Quality and Release](https://jobs.apple.com/en-us/details/200695247/senior-software-engineer-cloudos-build-quality-and-release) | 시스템SW·플랫폼SW | Software and Services | 8+ years of experience in software quality engineering, release engineering, or build and release management | Seattle, United States | A |
| 93 | [Senior System Security Software Engineer, Platform Attestation](https://jobs.apple.com/en-us/details/200684879/senior-system-security-software-engineer-platform-attestation) | 시스템SW·플랫폼SW | Software and Services | 7+ years of experience | Seattle, United States | A |
| 94 | [Software Engineer - Private Cloud Compute, On-Device Client Frameworks](https://jobs.apple.com/en-us/details/200670286/software-engineer-private-cloud-compute-on-device-client-frameworks) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | London, United Kingdom | A |
| 95 | [Software Engineer — Triage Intelligence and Debug Engineering](https://jobs.apple.com/en-us/details/200677256/software-engineer-triage-intelligence-and-debug-engineering) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | London, United Kingdom | A |
| 96 | [Software Engineer, OS and System Services](https://jobs.apple.com/en-us/details/200676709/software-engineer-os-and-system-services) | 시스템SW·플랫폼SW | Software and Services | 5+ years of software engineering experience | Seattle, United States | A |
| 97 | [Sr. System Software Engineer](https://jobs.apple.com/en-us/details/200640729/sr-system-software-engineer) | 시스템SW·플랫폼SW | Hardware | 5+ years of hands-on experience designing, building, and deploying robotic systems that encompass both hardware and soft | Sunnyvale, United States | A |
| 98 | [Staff/Sr. Software Engineer, Performance Testing Platform](https://jobs.apple.com/en-us/details/200686889-3760/staff-sr-software-engineer-performance-testing-platform) | 시스템SW·플랫폼SW | Machine Learning and AI | 5+ years of experience in software development, including designing, building, and operating large-scale distributed sys | Santa Clara, United States; Seattle, United States | A |
| 99 | [System Software Engineer](https://jobs.apple.com/en-us/details/200676716/system-software-engineer) | 시스템SW·플랫폼SW | Software and Services | 4+ years of software engineering experience | Seattle, United States | A |
| 100 | [System Software Engineer](https://jobs.apple.com/en-us/details/200657776/system-software-engineer) | 시스템SW·플랫폼SW | Hardware | 명시 없음 | Cambridge, United Kingdom | A |
| 101 | [System Software Engineer - Debug Technologies](https://jobs.apple.com/en-us/details/200688603/system-software-engineer-debug-technologies) | 시스템SW·플랫폼SW | Software and Services | 3+ years working on operating system level features or equivalent experience | Beaverton, United States | A |
| 102 | [Systems Power Engineer](https://jobs.apple.com/en-us/details/200698281-0836/systems-power-engineer) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Cupertino, United States; San Diego, United States | A |
| 103 | [Systems Power Engineer](https://jobs.apple.com/en-us/details/200681350/systems-power-engineer) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Cupertino, United States | A |
| 104 | [Systems SW Engineer](https://jobs.apple.com/en-us/details/200672373/systems-sw-engineer) | 시스템SW·플랫폼SW | Hardware | 명시 없음 | Madrid, Spain | A |
| 105 | [Systems Software Engineer](https://jobs.apple.com/en-us/details/200697244/systems-software-engineer) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Cupertino, United States | A |
| 106 | [Systems Software Engineer](https://jobs.apple.com/en-us/details/200683808/systems-software-engineer) | 시스템SW·플랫폼SW | Hardware | BS in CS/CE/EE and 0-2+ years of software engineer career experience | San Diego, United States | A |
| 107 | [Systems Software Engineer - Human Interface Devices](https://jobs.apple.com/en-us/details/200693935/systems-software-engineer-human-interface-devices) | 시스템SW·플랫폼SW | Hardware | BS and 3 years of relevant industry experience | Sunnyvale, United States | A |
| 108 | [Systems Software Engineer – File Provider Sync (CoreOS)](https://jobs.apple.com/en-us/details/200690097/systems-software-engineer-file-provider-sync-coreos) | 시스템SW·플랫폼SW | Software and Services | 명시 없음 | Paris, France | A |
| 109 | [Systems Software Engineer, Compute](https://jobs.apple.com/en-us/details/200699187/systems-software-engineer-compute) | 시스템SW·플랫폼SW | Software and Services | BS in Computer Science / related fields and 6+ years of experience or MS with 4+ years of experience | Cupertino, United States | A |
| 110 | [Systems Software Engineer, Wireless Technologies & Ecosystems](https://jobs.apple.com/en-us/details/200671985/systems-software-engineer-wireless-technologies-ecosystems) | 시스템SW·플랫폼SW | Software and Services | 3+ years of experience writing drivers for large operating systems or strong equivalent academic background | Cupertino, United States | A |
| 111 | [iPhone Hardware Systems Engineer - SOC & System Performance](https://jobs.apple.com/en-us/details/200694588/iphone-hardware-systems-engineer-soc-system-performance) | 시스템SW·플랫폼SW | Hardware | BS in Electrical Engineering, Computer Engineering, Computer Science, and 3+ years of industry experience | Cupertino, United States | A |
| 112 | [Cloud Network Platform Software Engineer](https://jobs.apple.com/en-us/details/200652884/cloud-network-platform-software-engineer) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Software and Services | 명시 없음 | Sunnyvale, United States | A |
| 113 | [Embedded Engineer for Networking Silicon Validation Team](https://jobs.apple.com/en-us/details/200676944-1451/embedded-engineer-for-networking-silicon-validation-team) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Hardware | 5+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments | Haifa, Israel; Herzliya, Israel | A |
| 114 | [Embedded Networking Engineer](https://jobs.apple.com/en-us/details/200691243/embedded-networking-engineer) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Software and Services | At least 5+ years of real time embedded software (firmware) development experience (design and implementation) | San Diego, United States | A |
| 115 | [Senior High-Speed I/O Engineer](https://jobs.apple.com/en-us/details/200677121/senior-high-speed-i-o-engineer) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Hardware | 7+ years of relevant professional experience | Cupertino, United States | A |
| 116 | [SoC QoS/Fabric Performance Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200691669-0157/soc-qos-fabric-performance-architect-platform-architecture) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Hardware | 명시 없음 | Austin, United States; Cambridge, United States; Cupertino, United States | A |
| 117 | [SoC QoS/Fabric Performance Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200691662/soc-qos-fabric-performance-engineer-platform-architecture) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Hardware | 명시 없음 | Cupertino, United States | A |
| 118 | [Software Engineer, Core Networking](https://jobs.apple.com/en-us/details/200618355/software-engineer-core-networking) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | Software and Services | 명시 없음 | San Francisco Bay Area, United States | A |
| 119 | [Senior Software Engineer,  Private Cloud Compute Inference Routing](https://jobs.apple.com/en-us/details/200690248-0836/senior-software-engineer-private-cloud-compute-inference-routing) | 런타임·SDK·연산커널 | Software and Services | 3+ years of professional experience designing, building and operating large distributed systems in production | Cupertino, United States; Seattle, United States | B |
| 120 | [Server ML Frameworks Engineer](https://jobs.apple.com/en-us/details/200690554/server-ml-frameworks-engineer) | 런타임·SDK·연산커널 | Software and Services | 3–5 years of experience as a manager or technical leader | Cupertino, United States | B |
| 121 | [Sr. Machine Learning Engineer, Foundation Models Inference - Cloud OS & Inference](https://jobs.apple.com/en-us/details/200681444/sr-machine-learning-engineer-foundation-models-inference-cloud-os-inference) | 런타임·SDK·연산커널 | Machine Learning and AI | 명시 없음 | Paris, France | B |
| 122 | [Sr. Machine Learning Engineer, Foundation Models Inference - Cloud OS & Inference](https://jobs.apple.com/en-us/details/200677962-3760/sr-machine-learning-engineer-foundation-models-inference-cloud-os-inference) | 런타임·SDK·연산커널 | Machine Learning and AI | 5+ years of experience leading complex, ambiguous technical projects from end to end | Santa Clara, United States; Seattle, United States | B |
| 123 | [On-Device ML Compiler Engineer, Model Compilation](https://jobs.apple.com/en-us/details/200696080/on-device-ml-compiler-engineer-model-compilation) | ML 컴파일러 | Machine Learning and AI, Software and Services | 3-5 years working on MLIR-based compilers | Cupertino, United States |  |
| 124 | [Core Firmware Quality Engineer, Core OS](https://jobs.apple.com/en-us/details/200695579/core-firmware-quality-engineer-core-os) | 실리콘/시스템 검증·테스트 | Software and Services | 명시 없음 | Austin, United States | B |
| 125 | [Embedded QA Engineer - Camera,  ISP FW & Driver](https://jobs.apple.com/en-us/details/200690499/embedded-qa-engineer-camera-isp-fw-driver) | 실리콘/시스템 검증·테스트 | Hardware | BS and a minimum of 3 years relevant industry experience | Cupertino, United States | B |
| 126 | [NAND ATE Test Engineer](https://jobs.apple.com/en-us/details/200683113/nand-ate-test-engineer) | 실리콘/시스템 검증·테스트 | Hardware | 명시 없음 | Cupertino, United States | B |
| 127 | [SW Developer For Validation-SSD](https://jobs.apple.com/en-us/details/200623639/sw-developer-for-validation-ssd) | 실리콘/시스템 검증·테스트 | Software and Services | 명시 없음 | Herzliya, Israel | B |
| 128 | [Senior Software Developer in Test - Embedded Sensors QE, Core OS](https://jobs.apple.com/en-us/details/200693977/senior-software-developer-in-test-embedded-sensors-qe-core-os) | 실리콘/시스템 검증·테스트 | Software and Services | 5+ years of experience with testing or debugging embedded systems or device drivers | Cupertino, United States | B |
| 129 | [Software Development Engineer in Test - CoreOS Quality Engineer](https://jobs.apple.com/en-us/details/200678849/software-development-engineer-in-test-coreos-quality-engineer) | 실리콘/시스템 검증·테스트 | Software and Services | 3+ years of experience with programming languages such as C and Python, and experience developing automated tests and te | Cupertino, United States | B |
| 130 | [Systems Debug Engineer – Data Center HWE](https://jobs.apple.com/en-us/details/200677784/systems-debug-engineer-data-center-hwe) | 실리콘/시스템 검증·테스트 | Hardware | 3–8 years in systems engineering, hardware integration, or manufacturing engineering in a server or HPC environment | Sunnyvale, United States | B |
| 131 | [Test Engineer, Custom Overlay Development and Station Bring-Up](https://jobs.apple.com/en-us/details/200695214/test-engineer-custom-overlay-development-and-station-bring-up) | 실리콘/시스템 검증·테스트 | Software and Services | 4+ years of experience developing, supporting, or qualifying manufacturing or validation test stations | Sunnyvale, United States | B |
| 132 | [Embedded CPU Performance Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200687374-0505/embedded-cpu-performance-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | 명시 없음 | Beaverton, United States; Santa Clara, United States |  |
| 133 | [Embedded CPU Performance Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200687373-0505/embedded-cpu-performance-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | 명시 없음 | Beaverton, United States; Santa Clara, United States |  |
| 134 | [Packaging Assembly Engineer](https://jobs.apple.com/en-us/details/200660418/packaging-assembly-engineer) | DFT·PD·아날로그/PHY | Hardware | 5+ years of extensive experience in Semiconductor Packaging field | Seoul, Korea (Republic of) |  |
| 135 | [Data Center Hardware Engineering - Hardware System Integration Engineer](https://jobs.apple.com/en-us/details/200672785/data-center-hardware-engineering-hardware-system-integration-engineer) | 보드·서버 HW·SI/PI | Hardware | 7+ years of relevant industry work experience in hardware or systems engineering | Sunnyvale, United States |  |
| 136 | [Data Center Hardware Engineering — Hardware System Integration Engineer](https://jobs.apple.com/en-us/details/200683623/data-center-hardware-engineering-hardware-system-integration-engineer) | 보드·서버 HW·SI/PI | Hardware | 3+ years of relevant industry work experience in hardware or systems engineering | Austin, United States |  |
| 137 | [Senior Hardware Systems Engineer – Data Center HWE](https://jobs.apple.com/en-us/details/200680270/senior-hardware-systems-engineer-data-center-hwe) | 보드·서버 HW·SI/PI | Hardware | 12+ years of systems engineering experience on complex, multi-domain hardware programs that have shipped | Sunnyvale, United States |  |
| 138 | [Systems Electrical Engineer - Data Center Hardware](https://jobs.apple.com/en-us/details/200692842/systems-electrical-engineer-data-center-hardware) | 보드·서버 HW·SI/PI | Hardware | 4-8 years in systems engineering, hardware integration, or manufacturing engineering in a server or HPC environment | Taipei, Taiwan |  |
| 139 | [Audio Firmware Engineering Manager](https://jobs.apple.com/en-us/details/200697377/audio-firmware-engineering-manager) | 엔지니어링 매니저 | Software and Services | 5+ years of embedded firmware/software engineering experience, with 2+ years successfully managing or leading technical  | Boulder, United States |  |
| 140 | [Embedded QA Engineering Lead - Camera,  ISP FW & Driver](https://jobs.apple.com/en-us/details/200699072/embedded-qa-engineering-lead-camera-isp-fw-driver) | 엔지니어링 매니저 | Hardware | BS and a minimum of 10 years relevant industry experience | Cupertino, United States | S |
| 141 | [Engineering Manager, Private Cloud Compute Inference Routing](https://jobs.apple.com/en-us/details/200695783/engineering-manager-private-cloud-compute-inference-routing) | 엔지니어링 매니저 | Software and Services | 명시 없음 | Seattle, United States |  |
| 142 | [Engineering Manager, Systems Test Automation](https://jobs.apple.com/en-us/details/200688614/engineering-manager-systems-test-automation) | 엔지니어링 매니저 | Hardware | 8+ years of experience in quality, test, or software engineering, including 2+ years managingengineers | Sunnyvale, United States |  |
| 143 | [Manager, Software Development Engineer in Test](https://jobs.apple.com/en-us/details/200697505/manager-software-development-engineer-in-test) | 엔지니어링 매니저 | Software and Services | 명시 없음 | Cupertino, United States |  |
| 144 | [Offensive Security Research Manager](https://jobs.apple.com/en-us/details/200657190/offensive-security-research-manager) | 엔지니어링 매니저 | Software and Services | 명시 없음 | Paris, France |  |
| 145 | [Secure IPC Manager- Core OS](https://jobs.apple.com/en-us/details/200678859/secure-ipc-manager-core-os) | 엔지니어링 매니저 | Software and Services | Minimum 3 years of experience managing a systems software or infrastructure engineering team | Cupertino, United States |  |
| 146 | [Security Software Engineering Manager - Systems & Kernel](https://jobs.apple.com/en-us/details/200692562/security-software-engineering-manager-systems-kernel) | 엔지니어링 매니저 | Software and Services | 명시 없음 | Cupertino, United States | S |
| 147 | [Software Development Engineer in Test - Manager](https://jobs.apple.com/en-us/details/200693638/software-development-engineer-in-test-manager) | 엔지니어링 매니저 | Software and Services | 10+ years in Quality roles testing and automating large scale customer-facing systems with sophisticated distributed int | Hyderabad, India |  |
| 148 | [Software Engineering Manager, Security, SEAR](https://jobs.apple.com/en-us/details/200589802/software-engineering-manager-security-sear) | 엔지니어링 매니저 | Software and Services | 5+ years leading security/software teams | Cupertino, United States |  |
| 149 | [Software Engineering Manager, cloudOS Core Systems](https://jobs.apple.com/en-us/details/200694835/software-engineering-manager-cloudos-core-systems) | 엔지니어링 매니저 | Software and Services | 8+ years of proven excellence in system software development, or equivalent experience | Seattle, United States |  |
| 150 | [Software QE Engineering Manager](https://jobs.apple.com/en-us/details/200672193/software-qe-engineering-manager) | 엔지니어링 매니저 | Software and Services | 10+ years of experience in software quality assurance, platform validation, or systems testing | Sunnyvale, United States |  |

관심매칭: S = 커널/드라이버/PCIe·NVMe/가상화/부트·스토리지 축과 직접 일치, A = 펌웨어·시스템SW·인터커넥트로 인접, B = 검증·런타임·성능 인프라로 진입 가능. 자동 규칙이며 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 Core Bring Up Engineer, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Core Bring Up Engineer, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-17 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695317/core-bring-up-engineer-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you a big-picture thinker who loves setting ambitious goals? Do you have a passion for understanding how each line of code affects all the others? The Core Operating Systems group (CoreOS) delivers an OS that is inseperable from each Apple device's identity as a whole; We achieve this by integrating hardware, software, and applications into a single Apple experience. Your dedication to cross-disciplinary collaboration will help develop groundbreaking technologies that provide the platform that Apple software resides on. By crafting these distinct, holistic user experiences, you’ll continue to uphold and advance the excellence people expect from Apple devices.  The Core Platform Bringup team within Apple's CoreOS organization is looking for an extraordinary software engineer to work on state-of-the art technology, debug, and bring-up of next generation of Apple devices, with a focus on Apple Private Cloud Compute hardware platforms. We work on a core technology for Apple. In this role you will have the chance to make a major impact in the way that Apple develops and ships products. Our working environment fosters product innovation, rapid product iteration, and a liberating amount of autonomy.

##### Description

Our team plays a key part in all phases of the Private Cloud Compute hardware life cycle, from initial concept through shipping and beyond. You will collaborate with both software and hardware teams to capture requirements, define software features, and design APIs to ensure successful product delivery. Your role spans the a variety of software layers - ranging debugging firmware to developing system daemons and frameworks, culminating in a software platform for server hardware orchestration. As one of the first engineers to bring up new platforms, you'll work directly with hardware subsystems, implementing the critical software infrastructure that manages hardware lifecycle, firmware updates, and system diagnostics. Throughout the product lifespan, you'll drive feature development while maintaining cross-functional partnerships to deliver robust, scalable solutions for Apple's server platforms.

##### Minimum Qualifications

- Fluent in any of the following higher-level programming languages: C/C++, Go, Rust, Swift
- Strong understanding of operating systems architecture and systems programming fundamentals
- Familiarity with software design patterns and data structures

##### Preferred Qualifications

- Experience with system daemon, library development, or API design
- Demonstrated ability to build maintainable, testable, and scalable system software
- Background with embedded systems or real-time programming
- Bachelor’s degree or equivalent experience in computer science or a related field

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.2 Core OS Software Engineer - USB4/Thunderbolt

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Core OS Software Engineer - USB4/Thunderbolt |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-01 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200685812/core-os-software-engineer-usb4-thunderbolt |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you a big-picture thinker who loves setting ambitious goals? Do you have a passion for
understanding how each line of code affects all the others? In the Core Operating Systems
group, you'll ensure the OS is inseparable from each device's identity as a whole. That's
because this group is committed to building fully integrated operating systems that combine
hardware, software, and apps into a single Apple experience. Your dedication to cross-
disciplinary collaboration will help develop groundbreaking technologies, such as iOS, macOS.
By crafting these distinct, holistic user experiences, you'll continue to uphold and advance the
excellence people expect from Apple devices!

In Core I/O, we're revolutionizing connectivity by pushing the boundaries of I/O technology to
deliver incredibly fast data transfer, seamless device integration, and the magical user
experiences our customers love across Mac, iPad, and beyond.

##### Description

Weʼre looking for a motivated engineer with excellent programming, problem solving, and
communication skills to join our experienced team. As a USB4 and Thunderbolt software
engineer, you'll be at the forefront of implementing industry standard protocols that power
everything from pro video workflows to everyday file transfers. Join the team responsible for
shipping code that runs on nearly every Apple product, and collaborate with brilliant engineers
to unlock the potential of the USB4 ecosystem.

##### Responsibilities

- Develop new, innovative Apple products across a fast-paced roadmap.
- Influence the definition of Apple Silicon and hardware, implementing new features and supporting product bring-up.
- Contribute to USB4 and Thunderbolt kernel driver extensions across Appleʼs operating systems.
- Build breakthrough capabilities like RDMA over Thunderbolt, enabling distributed AI inference across clusters of Thunderbolt-connected Macs.
- Implement new features and enhancements in software as the specifications evolve over time.
- Debug, root cause, and develop solutions to enhance the USB4 and Thunderbolt customer experience.
- Collaborate with vendors to drive improvement of the USB4 and Thunderbolt ecosystems, and to ensure interoperability with Appleʼs solutions.

##### Minimum Qualifications

- Strong expertise in C and C++ programming languages.
- Strong understanding of computer science fundamentals, with expertise in operating systems and device driver models.
- Bachelor’s degree in Computer Science/Computer Engineering, or equivalent experience/skills.

##### Preferred Qualifications

- Expertise in Thunderbolt and/or USB4.
- Expertise in related technologies, e.g. USB, USB-C, USB-PD, DisplayPort, and/or PCI.
- 2+ years of relevant industry experience in software development.
- Development experience in IOKit/macOS/iOS, or equivalent OS driver environment.
- Experience debugging and contributing to complex technology stacks.
- Experience using logic analyzers, protocol analyzers, or oscilloscopes for data collection and
- debugging.
- Self-motivated and able to work independently.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.3 Darwin Runtime Engineer, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Darwin Runtime Engineer, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 0-3+ years of relevant industry experience in low level systems programming |
| 고용형태 | Standard |
| 게시일 | 2026-11-11 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200678840/darwin-runtime-engineer-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The people here at Apple don’t just build products, we build the kind of wonder that revolutionise entire industries. Imagine what you could do here! Do you have a passion for understanding how each line of code affects all the others? In the Core Operating Systems group ensuring the OS is inseparable from each device’s identity as a whole. That’s because this group is committed to building fully integrated operating systems that combine hardware, software, and apps into a single Apple experience. Your dedication to cross-disciplinary collaboration will help develop groundbreaking technologies, such as iOS, macOS, watchOS, and tvOS. By crafting these distinct, complete user experiences, you’ll continue to uphold and advance the excellence people expect from Apple devices! The Darwin Runtime team in Core OS is looking for enthusiastic engineers interested in developing low-level system technologies for Apple’s operating systems.

##### Description

The Darwin Runtime team is responsible for building the low-level runtime technologies like Grand Central Dispatch (GCD), secure inter-process communication systems, memory allocator, threading library, and concurrency and synchronization primitives. The team operates at the intersection of operating systems, programming language design, systems security, and high-performance computing. As a Software Engineer on the team, you'll work closely with kernel engineers, security architects, and framework developers to deliver foundational technologies that enable Apple's next-generation computing platforms.The ideal candidate should be self-motivated and effective in operating independently, with a desire to learn and develop technical leadership. Team members are welcome and encouraged to participate in design discussions, code reviews, and development across multiple technologies. Our environment fosters technical innovation, meaningful technology ownership, and a liberating amount of autonomy.

##### Responsibilities

- You will be responsible for working on a range of technologies that form the foundation of Apple’s operating systems. The work would include responsibilities such as:
- Design and implement new features and APIs for Darwin Runtime technologies like GCD, XPC, pthread, and malloc
- Design and implement IDL compiler frontend and backend systems, including lexical analysis, parsing, semantic analysis, and code generation for both C and Swift targets
- Develop and maintain high-performance runtime libraries that handle secure communication, memory management, and component lifecycle across different execution environments
- Optimize code generation, runtime performance, and memory usage to meet strict performance requirements for low-level systems
- An engineer in the Secure Runtime team would regularly:
- Participate in all phases of software development cycle: from problem definition and design, through implementation, testing, and debugging
- Diagnose and resolve issues across different layers of the stack
- Work with cross functional teams to enable developer and product requirements

##### Minimum Qualifications

- BS or MS in Computer Science or equivalent degree
- 0-3+ years of relevant industry experience in low level systems programming
- Passion for low-level system technologies
- Fluency in the C programming language
- Experience with UNIX-like systems
- System design and architecture skills
- Strong understanding of operating system fundamentals like threading, synchronization primitives, inter-process communication, scheduling, and virtual memory
- Excellent collaborative skills, with the ability to work with a team to design system architecture

##### Preferred Qualifications

- Experience with compiler design, including lexical analysis, parsing, semantic analysis, and code generation
- Knowledge of capability-based security models, sandboxing, and secure IPC mechanisms
- Knowledge of operating system implementation, hardware architecture and assembly programming
- Knowledge of Swift or Objective-C
- Skilled at interface and/or API design
- Experience with lldb or gdb

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.4 Darwin Runtime Engineer, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Darwin Runtime Engineer, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 6+ years of Experience with UNIX-like systems |
| 고용형태 | Standard |
| 게시일 | 2026-10-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200691491/darwin-runtime-engineer-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

For the engineer who obsesses over the butterfly effect of a single line of code, there is no greater stage than Apple's Core OS! Core OS builds uncompromising, lightning-fast foundation that iOS, macOS, watchOS, tvOS, and visionOS stand upon. We don't just write software; we forge the soul of the machine, ensuring the operating system and the hardware breathe as one to create a seamless device identity.

At the center of it all is Darwin, the UNIX-like heartbeat of Apple's operating systems, spanning from the deepest levels of the kernel up through critical low-level user components. The Darwin Runtime team is seeking visionary engineers to push the boundaries of low-level system technologies. If you obsess over performance, security, and the massive cascading impact of your code, your life's best work is waiting for you here!

##### Description

The Darwin Runtime team is responsible for the development and evolution of low-level user space libraries such as Grand Central Dispatch (GCD), Inter-Process Communication (IPC) technologies like XPC, pthread, and malloc, among others. The foundational libraries built by our team are the invisible engines powering the iPhone, iPad, Mac, Apple Watch, Apple TV, and the groundbreaking Vision Pro. We want an engineer with the drive to operate autonomously, the hunger to master new domains, and the ambition to step into technical leadership. Here, your voice shapes the future. You will drive critical design discussions, elevate peers through code reviews, and push the boundaries across a spectrum of technologies. Our environment fosters a culture of deep technical innovation, massive autonomy, and true ownership.

##### Responsibilities

- Design and implement new features and APIs for Darwin Runtime technologies like GCD, XPC, pthread, and malloc, among others
- Develop and maintain high-performance runtime libraries that handle memory management, and component lifecycle across different execution environments
- Optimize code generation, runtime performance, and memory usage to meet strict performance requirements for low-level systems
- Participate in all phases of software development cycle: from problem definition and design, through implementation, testing, and debugging
- Diagnose and resolve issues across different layers of the stack
- Write unit and integration tests for new and existing code
- Work with cross functional teams to enable developer and product requirements

##### Minimum Qualifications

- Passion for low-level system technologies
- Fluency in the C programming language
- 6+ years of Experience with UNIX-like systems
- System design and architecture skills
- Strong understanding of operating system fundamentals like threading, synchronization primitives, inter-process communication, scheduling, and virtual memory
- Excellent collaborative skills, with the ability to work with a team to design system architecture
- BS or MS in Computer Science or equivalent degree

##### Preferred Qualifications

- Knowledge of operating system implementation, hardware architecture and assembly programming
- Knowledge of Swift or Objective-C
- Skilled at interface and/or API design
- Experience with lldb or gdb
- Experience using Gen AI tools for Software Development

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.5 Embedded OS Software Engineer, Separation Kernel, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded OS Software Engineer, Separation Kernel, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Ottawa, Canada |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-19 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695580/embedded-os-software-engineer-separation-kernel-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

We are a small team of OS engineers building the kernel and operating system that other Apple firmware teams build their products on. Our kernel splits small resource-constrained cores into strongly isolated partitions, so that independent firmware can share hardware safely and securely. Join us, and you will work across the kernel with the rest of the team, write code where every byte and cycle counts, and ship it on millions of devices.

##### Description

This role focuses on designing, implementing, and maintaining the separation kernel and the OS services around it, from the reset vector to the APIs our client firmware teams use. You will combine deep low-level technical work on constrained hardware with close collaboration with the firmware and hardware teams who depend on the kernel.

##### Responsibilities

- Design and implement new features in the separation kernel and the OS services around it, such as partition scheduling, inter-partition communication, interrupt and exception handling, and memory protection.
- Bring up the kernel on new cores and SoCs, using emulation and early silicon alongside hardware and firmware teams.
- Analyze and debug complex low-level issues, from bug triage to root cause, such as faults, races, timing problems, and memory corruption, using JTAG/SWD, trace, and disassembly.
- Analyze and optimize performance, adding benchmarks and measuring code size, RAM footprint, latency, and jitter on resource-constrained cores.
- Write and maintain the tests and CI that keep the kernel correct across many products and configurations.
- Maintain and improve the build system and developer tooling around the kernel, including debugging and performance-analysis tools used by the team and client firmware teams.
- Strengthen the kernel's security and robustness by hardening partition boundaries and applying secure coding practices.
- Collaborate with client firmware teams and other cross-functional partners to solve problems across the system.

##### Minimum Qualifications

- Bachelor's degree in Computer Science, Computer Engineering, Electrical Engineering, or a related field, or equivalent practical experience.
- Proficiency in C and Python.
- Experience writing low-level software, such as kernels, RTOSes, bare-metal firmware, drivers, bootloaders, or hypervisors, gained through industry, research, coursework, or projects.
- Understanding of computer architecture: privilege levels, exceptions and interrupts, memory hierarchy, and how C is compiled to machine code.

##### Preferred Qualifications

- Experience with Arm Cortex-M/Cortex-R, RISC-V, or similar microcontroller-class cores, especially MPU- or PMP-based memory protection.
- Familiarity with OS design concepts such as microkernels, separation kernels, hypervisors, and partitioning, or experience with embedded RTOS (e.g., FreeRTOS, Zephyr).
- Working knowledge of assembly, toolchain internals (linker scripts, startup code, ABIs, code-size optimization), and hardware debug tools such as JTAG/SWD debuggers and GDB/LLDB.
- Interest in security and correctness techniques such as memory-safe languages, static analysis, fuzzing, or formal methods.
- Familiarity with functional safety (e.g., IEC 61508, ISO 26262) and quality management systems such as ISO 9001.
- Experience using AI coding tools to develop software, with the judgment to review, verify, and debug what they produce in low-level code.
- Curiosity and depth on hard problems, and comfort navigating ambiguity and learning unfamiliar codebases and hardware quickly.
- Experience partnering effectively with cross-functional teams, and clear written and verbal communication of technical trade-offs.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $119,100 and $230,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple Inc.’s discretionary employee stock programs. Employees are eligible for discretionary restricted stock unit award recommendations, and can purchase Apple Inc. stock at a discount if voluntarily participating in Apple Inc.’s Employee Stock Purchase Plan. Participation in Apple Inc.’s discretionary stock programs is governed by Apple Inc.’s stock plans and agreements and are not part of local employment contracts or compensation.  
  
You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/ca/benefits.html)  
  
Note: Apple benefit and compensation programs are subject to eligibility requirements and other terms of the applicable plan or program.

##### Compliance Statement

This posting is for an existing opportunity at Apple.  
  
Qualified candidates can expect a hiring rate up to the midpoint of the pay range. On an exceptional basis, candidates with significant experience and skills for the role may be paid up to the range maximum.

### 3.6 Embedded SOC Drivers Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded SOC Drivers Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-04 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200693191/embedded-soc-drivers-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do at Apple! Every day, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Do you bring passion and dedication to your job? If so, we are looking for individuals like you. Media, Graphics Compute Technologies (MCG) provides the audio foundation across all of Apple's innovative products, including iPhone, Vision Pro, iPad, Apple TV, Apple Watch, HomePod and Macs. 

MGCs Audio team provides the audio foundation for various high-profile features like Game Audio, Siri, FaceTime, media capture, playback and APIs for third-party developers to enrich our platforms. The team is looking for talented engineers who are passionate about building audio features and products for millions of customers and care about overall user experience. You will revolutionize the audio experience for the game and future audio

##### Description

Apple’s MGC Audio group is seeking an experienced software engineer with strong low-level development skills who can bridge the gap between hardware and software. This position will work with the Audio Design, Silicon Engineering, and Silicon Validation Teams, prototyping hardware sequences, designing and developing drivers for audio hardware peripherals, and expanding internal tools to facilitate bring-up for new SoC and hardware designs. Responsibilities will span pre-silicon development and all aspects of project-based audio driver design and software development. Your dedication to cross-disciplinary collaboration will help develop groundbreaking technologies, such as iOS, visionOS, macOS, watchOS, and tvOS.

##### Minimum Qualifications

- Experience in embedded device driver development.
- Experience in silicon and pre-silicon bring-up.
- Excellent programming (C/C++/Assembly) and scripting skills (Python).
- Solid profiling skills with proficiency in debugging large, complex system software.
- Background in low-level software development and system integration.
- Ability to translate hardware data sheets into software.
- Understanding of multi-core embedded HW Systems and RTOS
- BE/ME, BS/MS in Computer Science, or Equivalent.

##### Preferred Qualifications

- Good understanding of uboot and Jtag a plus Knowledge power management, ARM, X86 architectures a plus.
- An interest in audio and improving audio on Mac and iOS platforms a plus Translation of HW specifications into bring-up/run/tear-down sequences in software.
- Experience in profiling and optimizing power and performance of software/hardware.
- Experience in participating in hardware and software design reviews.
- Ability to review hardware engineering schematics nice to have.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.7 Embedded Software Engineer - Always On Platforms, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Software Engineer - Always On Platforms, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-17 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695375/embedded-software-engineer-always-on-platforms-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Every time your iPhone detects a car crash and calls for help, your Apple Watch notices you’ve started a workout before you tell it to, or “Hey Siri” wakes up without you touching a thing, there’s a tiny, always-on processor making it happen. At Apple, the Always-On Processor (AOP) firmware team builds the software that runs on that silicon. We write the firmware that listens to the world through accelerometers, gyroscopes, barometers, magnetometers, and more, while sipping just microwatts of power. 

Our work sits underneath features people rely on every day, from emergency response and fitness tracking to camera image stabilization, spatial audio, intuitive device interactions, and all-day battery life. Because the same platform spans iPhone, Apple Watch, iPad, Mac, AirPods, and Vision Pro, a line of code you write can ship in products used by hundreds of millions of people. Here, you’ll do more than join something — you’ll add something!

##### Description

The Core Operating Systems (Core OS) team is responsible for the foundational software used in Apple’s most iconic and beloved products. We’re looking for a talented Embedded Software Engineer to join the Always On Platform Systems team. This team is uniquely positioned to contribute to all Apple products and has a wide range of responsibilities including: pre-silicon software development, hardware bringup, sensor driver development and integration, as well as future framework and feature development for the Always On technology area. The team also has oversight responsibilities in architecture, compute and memory resourcing, and cross-functional feature deployment. 

The ideal candidate must possess a genuine passion for hardware/software integration, software quality, and the ability to collaborate and communicate effectively across teams. This is a rare opportunity to help build cutting-edge foundational technologies and have a direct impact on Apple’s widely loved products across the globe.

##### Responsibilities

- Design, develop, and test embedded software for low-power, resource-constrained environments.
- Optimize code for performance, power consumption, and memory footprint.
- Collaborate with silicon and hardware engineers to define and implement system-level capabilities.
- Contribute to the architecture and design of the Always-On platform.
- Debug and troubleshoot complex software issues in a real-world context.
- Participate in code reviews and contribute to best practices.
- Work closely with other teams across Apple to integrate your work seamlessly into the broader ecosystem.
- Stay up-to-date with the latest advancements in embedded systems technology.

##### Minimum Qualifications

- Proven experience in embedded software development.
- Strong proficiency in C/C++ programming.
- Excellent problem-solving and analytical skills.
- BS degree in Computer Engineering, Computer Science, a related field, or equivalent skills/experience.

##### Preferred Qualifications

- Experience with real-time operating systems (RTOS).
- Familiarity with hardware architectures (ARM preferred).
- Solid Hardware and Software debugging skills.
- Understanding of common peripheral busses (SPI/I2C/USB)
- Experience with sensor integration.
- Knowledge of Apple platforms and technologies.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.8 GPU Performance Modeling Driver Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | GPU Performance Modeling Driver Engineer |
| 팀/조직 | Hardware |
| 근무지 | Austin, United States; Cambridge, United States; Cupertino, United States; San Diego, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-04-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200660064-0157/gpu-performance-modeling-driver-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here! At Apple, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Bring passion and dedication to your job and there's no telling what you could accomplish. Dynamic, hard-working people and inspiring, innovative technologies are the norm here. The people who work here have reinvented entire industries with all Apple hardware products. Join us to help deliver the next groundbreaking Apple product!

We are seeking a highly motivated, innovative, and dedicated engineer to join the Platform Architecture GPU Modeling Team; we are a group that is driving advanced exploration for next generation GPU architectures in iPhone, iPad and Mac products. We rely on strong analytical skills and close collaboration to deliver the best overall solution to our customers. In this highly visible role, you will be at the center of a chip design effort working with all disciplines, with a critical impact on getting highly performant products to millions of customers quickly. This is an opportunity to join Apple’s world-class GPU team to collaborate, develop and improve GPU simulators for research, performance analysis, and architectural tuning.

##### Description

As part of the Platform Architecture GPU Modeling team, you will be working with architecture, design and software partners on the definition and tuning of Apple’s future GPU architectures.

The role involves the creation and maintenance of C++ code modeling the software stack for next gen GPUs. You will be responsible for implementing new and existing Metal APIs to interact with a functional and performance model of the GPU. Implementing a custom driver stack to allow the model to interact with modern workloads using ray tracing, mesh shading, and more, is critical to evaluation of new GPU features. Additionally, you will be working in the model itself, implementing the functional and performance aspects of the various graphics and compute APIs. You will collaborate with experienced architects, modeling engineers, compiler engineers, and software teams to assess the feasibility of new hardware and software features, running performance experiments and analyzing results.

##### Minimum Qualifications

- Bachelor's degree
- Software skills and proficiency developing in C++
- GPU driver implementation related experience
- Graphics API familiarity with one or more of: Metal, DirectX, Vulkan, OpenGL

##### Preferred Qualifications

- MS or PhD degree
- 10+ years of relevant experience
- Knowledge of drivers and implementation details of graphics and compute APIs
- Familiarity with GPU performance models and ISS simulators
- Experience working with cutting edge graphics applications/games/benchmarks
- Familiarity with compilers, operating systems and GPU/CPU architecture
- Troubleshooting skills and attention to detail
- Creative problem-solving skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.9 Graphics (GPU) Driver Development Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Graphics (GPU) Driver Development Engineer |
| 팀/조직 | Hardware |
| 근무지 | Austin, United States; Orlando, United States; Santa Clara, United States |
| 경력 요건 | Minimum BS and 3+ years of relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-12-05 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200698029-0157/graphics-gpu-driver-development-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you love creating elegant solutions to highly complex challenges? In our Silicon Technologies group we help design and manufacture our next-generation, high-performance, power-efficient processor, system-on-chip (SoC). You’ll ensure Apple products and services can seamlessly and efficiently handle the tasks that make them beloved by millions. Joining this group means you’ll be responsible for crafting and building the technology that fuels Apple’s devices! 

Together, you and your team will enable our customers to do all the things they love with their devices. In this role as part of the GPU team, the Graphics Driver Development Engineer will be responsible for software tasks required for the development and verification of a GPU design.

##### Description

As a Graphics Driver Development Engineer, your responsibilities will include the following: 
• Define, write, and debug API for GPU features that target architectural, functional, and performance features
• Create production quality automated flows for graphics core verification
• Support GPU hardware teams during model and design bring-up pre / post silicon
• Support GPU software teams during driver bring-up

##### Minimum Qualifications

- Minimum BS and 3+ years of relevant industry experience
- Experience with C/C++ programming
- Experience with at least one of the following: ARM firmware, GPU driver, or compiler development

##### Preferred Qualifications

- Ability to work well in a team and be productive under aggressive schedules
- Expertise and knowledge of graphics rendering algorithms
- Experience with GPU APIs like Metal, OpenGL, and Vulkan
- Architectural validation and design verification knowledge a plus
- Hardware architecture experience a plus, graphics hardware experience a plus
- Experience with scripting, continuous integration systems, and automated build and regression systems

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.10 Internship - Display Driver Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Internship - Display Driver Engineer |
| 팀/조직 | Students |
| 근무지 | London, United Kingdom |
| 경력 요건 | Internship (student) |
| 고용형태 | Intern |
| 게시일 | 2026-11-12 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694489/internship-display-driver-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's GCA (Graphics and Compute Acceleration) Software team provides the graphics software foundation for all of Apple's innovative products, including iPhone, iPad, Mac, Apple TV, HomeView, Vision, and Watch. Our responsibilities encompass the frameworks, developer tools, and hardware drivers for the GPU and Display devices for all of Apple's hardware.

The Framebuffer driver team is looking for enthusiastic embedded software engineer intern to join our team in London. You'll have the opportunity to contribute to core technologies in macOS display Software stack and work closely with the framebuffer display driver team in Cupertino.

##### Description

The Apple Framebuffer Driver team develops the display software driver for Apple's high performance hardware technologies. We are looking for an engineer intern who is highly driven, curious, collaborative, and passionate about being on the cutting edge of the display technology.

##### Minimum Qualifications

- Solid C/C++ programming skills
- Ability to work in large C/C++ codebases
- Understanding of OS fundamentals
- Problem solving and debugging skills

##### Preferred Qualifications

- Driver or similar kernel mode development experience
- Experience working with embedded systems
- Kernel mode debugging skills
- Experience programming multi-threaded systems

### 3.11 Kernel Driver Engineer - Graphics, Games, & ML

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Kernel Driver Engineer - Graphics, Games, & ML |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 5 plus years of Kernel-mode device-driver development and debugging experience |
| 고용형태 | Standard |
| 게시일 | 2026-12-11 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200699346/kernel-driver-engineer-graphics-games-ml |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Want your code to run on billions of devices? We're hiring a Display Driver Engineer at Apple!

Our Display Driver team within (Media, Graphics & Compute Technologies) is looking for a passionate, driven engineer to help shape the future of display technology across Mac, iPhone, iPad, Apple Watch, Vision Pro, and Apple TV.

This isn't just any driver role. You'd be working on the software that powers some of the most visually stunning and advanced displays ever built — from HDR and Color Management to next-gen panel technologies and power management. Our team sits right at the heart of what makes Apple products visually extraordinary.

You'll work PreSilicone alongside our Display Silicon team, owning features end-to-end from concept to product release, leading complex HW/SW debug efforts, and collaborating across teams to push the boundaries of what's possible.

##### Description

We're looking for a talented engineer with a passion for low-level systems work — someone who can partner with silicon teams, lead complex debug efforts, and own features from the ground up.

Core requirements: display driver experience, C/C++, kernel-mode development, and solid OS fundamentals. Pre-silicon and embedded systems experience is a huge plus.

As a Display Technologies & Driver engineer, you will have responsibilities spanning all aspects of display driver including architecture, design, code development, debug and deployment.

##### Responsibilities

- Drive advances in display technologies, power management, Color Management, HDR, and next-generation panel technologies.
- Partner with internal Display Silicon teams and external vendors to architect the next generation of display pipelines for Apple SoCs across all product lines.
- Lead and resolve highly complex hardware and software debug efforts.
- Implement user-facing critical features, perform advanced troubleshooting, and own defect resolution.
- Own feature design, implementation, debug, and delivery across Mac, iPhone, iPad, Apple Watch, Vision Pro, and Apple TV.

##### Minimum Qualifications

- 5 plus years of Kernel-mode device-driver development and debugging experience
- Development experience on MacOS X, Unix, Linux, Solaris, IRIX, or Windows
- Excellent programming skills in C/C++
- Strong software design, problem-solving, and debugging skills
- Experience with systems engineering or low-level hardware, firmware, and driver programming
- Proven track record delivering software to customers
- Bachelor’s or Master’s Degree in Computer Science or related field

##### Preferred Qualifications

- Experience with  firmware development, and hardware simulators is a plus
- Experience implementing device drivers for display devices is a plus
- HW bring up and debugging is a plus
- HDR, Color Management, video formats, power management, backlight, or content- protection technologies are a plus

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.12 Kernel Driver Engineer - Graphics, Games, & ML

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Kernel Driver Engineer - Graphics, Games, & ML |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 5 plus years of strong programming skills in C/C++ |
| 고용형태 | Standard |
| 게시일 | 2026-08-24 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200679763/kernel-driver-engineer-graphics-games-ml |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other's ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. It's the diversity of our people and their thinking that inspires the innovation that runs through everything we do. When we bring everybody in, we can do the best work of our lives. Here, you'll do more than join something — you'll add something.

##### Description

Apple's GPU Software team which is a part of the Graphics, Games, & ML organization gives developers the tools and APIs to harness the power of the GPU across every Apple product — iPhone, iPad, Apple Watch, Apple TV, and Mac. As part of the GPU Kernel/Firmware team, you'll help design and build the low-level software that powers graphics, machine learning, and compute experiences across our entire platform lineup.

The GPU Kernel/Firmware team builds the kernel and firmware drivers that connect the operating system to the GPU on every Apple product. As a system software engineer on this team, you'll design and build features spanning memory management, power management, asynchronous command processing, and error concealment for workloads ranging from games to machine learning to image processing. You'll apply deep knowledge of low-level system architecture to deliver reliable, high-performance drivers. You'll partner with a world-class team to integrate the kernel and firmware into the graphics platform, maximizing graphics and compute potential across iOS and macOS.

##### Responsibilities

- Drive hardware and software roadmap decisions for ML acceleration
- Designs and builds kernel and firmware drivers for the GPU
- Develops memory management features for GPU kernel and firmware
- Implements power management capabilities across the GPU software stack
- Builds asynchronous command processing systems for GPU workloads
- Designs error concealment mechanisms to improve driver reliability
- Partners with cross-functional engineering teams to integrate kernel and firmware into the graphics platform
- Collaborates with engineers across Apple to maximize graphics and compute performance on iOS and macOS

##### Minimum Qualifications

- 5 plus years of strong programming skills in C/C++
- Solid understanding of computer system architecture
- Experience with driver development or operating system concepts
- Bachelor's degree in Computer Science, Computer Engineering, or a related technical field, or equivalent work experience

##### Preferred Qualifications

- Master's degree in Computer Science, Computer Engineering, or a related technical field
- Experience with power management and control theory
- Experience with GPU architecture or graphics/compute driver development

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.13 Linux Kernel Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Linux Kernel Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Dublin, Ireland |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-08-26 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200651433/linux-kernel-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, we craft experiences that have transformed entire industries. The diversity of our people and ideas fuels innovation in everything we do. Imagine what you could build here.

Join our Linux Kernel Engineering team and play a central role in the reliability, performance, and evolution of Apple’s platforms. As a Linux Kernel Engineer, you will own the kernel lifecycle end to end, from CI infrastructure and automated validation to driver enablement, debugging, and production-quality releases.

You will partner closely with platform, infrastructure, and SRE teams to ensure every kernel we ship is stable, observable, and ready for real world workloads at scale.

##### Description

In this role, you will design, build, and operate CI and validation pipelines that compile, test, and release Linux kernels across multiple hardware platforms and Linux distributions. You will lead triage of kernel regressions, investigate crashes and performance issues, drive fixes to resolution, and qualify new hardware at the kernel layer.

You will collaborate with engineers across Apple to port, maintain, and upstream device drivers, shepherd kernel changes into production, and continuously raise the bar on kernel quality, automation, and release discipline. Your work will have direct impact on the stability, performance, and debuggability of systems that power critical Apple services.

If you enjoy deep kernel debugging, building robust CI systems, and owning kernel releases from development through production, we would like to hear from you.

##### Minimum Qualifications

- Experience developing or maintaining the Linux kernel or low-level system software (e.g., kernel modules, device drivers, or core OS components).
- Proven ability to debug kernel level issues (panics, hangs, performance regressions) using tools such as perf, ftrace, bpftrace, crash, gdb, or similar.
- Deep understanding of kernel tuning for stability and performance across many subsystem domains.
- Hands-on experience developing CI/CD systems integrating operating system components and managing kernel releases.
- Strong programming skills in C, plus proficiency in at least one of Rust, Go, Python, or Bash.
- Solid understanding of operating system fundamentals: processes, memory management, filesystems, networking, scheduling, interrupts, and hardware/driver interactions.
- Experience working in a RHEL based Linux environment, including RPM packaging and the RHEL kernel back port and release process.
- Strong collaboration and communication skills; comfortable working with cross-functional teams (SRE, platform, hardware, security).

##### Preferred Qualifications

- Proven track record of upstream contributions to the Linux kernel project or similar upstreams.
- Bachelor of Computer Science or equivalent skills and work experience.

### 3.14 Offensive Security Researcher, Kernel & Embedded Security

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Offensive Security Researcher, Kernel & Embedded Security |
| 팀/조직 | Software and Services |
| 근무지 | New York City, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-07-06 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200667546/offensive-security-researcher-kernel-embedded-security |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Security Engineering & Architecture organization is responsible for the security of all Apple products. Passionate about safeguarding our users, we take an offensive approach to defense — finding and fixing vulnerabilities before they can be exploited. When it comes to securing more than a billion devices running the world's most sophisticated operating systems, that means finding vulnerabilities first.  

Can you make a difference on this scale? Join our extraordinary team of security researchers and help protect all Apple users.

##### Description

We engage in various activities, including vulnerability research, binary exploitation, security tooling development, fuzzing, machine learning, and many more. By developing and harnessing state-of-the-art technologies, we amplify our impact on Apple's product security.  

In this role, your primary focus will be on the kernel and embedded layers of Apple platforms. You will conduct offensive security research across operating system kernels, boot ROMs, firmware, secure enclaves, and other low-level components that form the foundation of our security architecture. You will work in cross-functional teams alongside other researchers and engineering teams to evaluate and strengthen the most privileged layers of our products.  

This job is for individuals with outstanding technical skills, grit, and a genuine passion for breaking systems — so we can build them stronger.  

If this is you, we'd love to hear from you.

##### Minimum Qualifications

- Proven experience in vulnerability research targeting operating system kernels, firmware, or embedded components
- Strong understanding of low-level vulnerability classes and exploitation techniques, such as memory corruption, race conditions, and use-after-free
- Ability to apply AI techniques and tools, such as LLMs or Machine Learning, for security research
- Outstanding collaboration skills

##### Preferred Qualifications

- Deep knowledge of kernel internals, including virtual memory management, system call interfaces, and driver frameworks
- Experience with firmware and boot ROM security analysis, including secure boot chains and hardware trust anchors
- Familiarity with embedded processors and coprocessors security (e.g., Secure Enclave, DMA-capable peripherals, baseband)
- Fluency with tool development, using programming languages such as C, C++, Python, Swift, or Objective-C
- Experience with reverse-engineering techniques and tools like IDA or Ghidra
- Knowledge of Apple operating systems like iOS or macOS is nice-to-have, but not required

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.15 Product Display Driver Engineer, Graphics, Games, and ML

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Product Display Driver Engineer, Graphics, Games, and ML |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-06 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200693806/product-display-driver-engineer-graphics-games-and-ml |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Media, Graphics & Compute Technologies "MG/CT" group provides the media, Display  and graphics software foundation across all of Apple's innovative products, from iPhone, iPad, Mac, to Apple TV, iTunes, and Mac OS X, as well as Apple’s professional and consumer applications from Final Cut and Aperture to iLife and iWork. GGD drives Apple’s media experiences with core technologies such as Metal, QuickTime, OpenGL, OpenCL, Core Audio, Quartz Composer, Core Video, Core Animation, and more.

##### Description

The Graphics Acceleration Software team within MG/CT delivers the software for GPU, display, power-management, content-protection, and other technologies for Apple's existing and future iOS and macOS products. We are looking for an outstanding, driven, diligent, and dedicated engineer to join the team.

##### Responsibilities

The successful candidate will be a high-energy problem solver with a passion for excellence and quality and a track record for getting the job done. We are looking for people who are excellent colleagues to collaborate with and who also work well on individual assignments.

##### Minimum Qualifications

- Excellent programming skills and knowledge of C/C++
- Development experience on Unix, Linux or Mac OS
- Excellent software design, problem solving and debugging skills
- Experience using and implementing general operating system concepts and strong kernel-mode device driver development skills
- Experience with systems engineering or low-level hardware & firmware/ driver programming
- Technical BS/MS degree

##### Preferred Qualifications

- Knowledge of display technology Experience with embedded systems
- Experience with parallel and asynchronous processing
- Experience with HW bring up and debugging.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $194,700, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.16 Secure Kernel Engineering Intern, Sydney

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Secure Kernel Engineering Intern, Sydney |
| 팀/조직 | Software and Services |
| 근무지 | Sydney, Australia |
| 경력 요건 | Internship (student) |
| 고용형태 | Intern |
| 게시일 | 2026-08-27 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200680345/secure-kernel-engineering-intern-sydney |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The people here at Apple don’t just build products, we build the kind of wonder that revolutionize entire industries. Imagine what you could do here!  

Do you have a passion for understanding how each line of code affects all the others? In the Core Operating Systems group ensuring the OS is inseparable from each device’s identity as a whole. That’s because this group is committed to building fully integrated operating systems that combine hardware, software, and apps into a single Apple experience. Your dedication to cross-disciplinary collaboration will help develop ground-breaking technologies, such as iOS, macOS, watchOS, and tvOS. By crafting these distinct, holistic user experiences, you’ll continue to uphold and advance the excellence people expect from Apple devices.   

We are seeking enthusiastic engineering students to work on Apple’s operating systems, including the kernel, runtime, and low-level system services. We work on core technology that powers Apple’s operating systems, including iOS, macOS, watchOS, tvOS, as well as subsystems such as the Secure Enclave Processor OS.

##### Description

Design and implementation of secure operating systems, including kernel, runtime, and system services. Work with multi-functional teams to bring up, test, debug, and verify software for new platforms and products. Contribute to security requirements and features for future hardware.

##### Minimum Qualifications

- Currently pursuing Bachelor's or Master’s degree in computer science or related fields.
- Able to commit to a 4-months of internship, preferably starting in January 2027.

##### Preferred Qualifications

- Background in operation systems development. This may include areas such as the kernel, low-level runtime, system services, driver frameworks, and component models.
- Understanding of system construction principles in the context of a microkernel-based environment.
- Understanding of computer architecture - how CPUs, memory, caches, and interrupts behave in response to code running at the instruction level.
- Proficiency in languages commonly used in systems, such as C.
- Habitual practice of good software engineering principles, such as using type systems, identification and prevention of undefined behaviour, property-based testing, and formal verification. Keen eye for security flaws such as buffer overruns.
- Strong communication and collaboration skills, working within an established team and with people across different teams.

### 3.17 Software Development Engineer - Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Development Engineer - Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Prague, Czechia |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-20 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200689475/software-development-engineer-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Designing and developing software for hundreds of millions of users. For people who love the products you make. Being surrounded by the most creative, passionate, talented engineers in the industry. Constantly being challenged to go beyond the norm to find new, innovative ways of solving problems and to make software safer, easier, and more fun to use. Not many jobs can offer all of these things. Software Engineering jobs at Apple do, and much more.

The Core Biometrics team in Core OS software engineering organization is responsible for development and integration of biometric technologies into Apple products. If you love using Touch ID or Face ID in your Apple device, joining our team will give you an opportunity to work on future development of these technologies. We are also involved in Apple Pay architecture and software development.

##### Description

We are looking for a skilled software engineer, capable of both larger scale and detail oriented thinking, with affinity for system level programming and with passion for quality. You will work in a fast paced environment interacting directly with engineering teams within the organization as well as cross-functional teams. The nature of the position requires the candidate to have excellent communication skills, strong programming and debugging skills, along with a drive to make a difference.

##### Responsibilities

- You will help with the architecture and design of biometric technologies for Apple platforms, including iPhone, iPad, Mac and Apple Vision Pro.
- The code you write will run on iOS, iPadOS, macOS, visionOS and/or embedded platforms.
- Bring up biometric technologies on future Apple products.
- You will work not only with your team, but cross-functionally with teams throughout Apple on different technologies.

##### Minimum Qualifications

- Excellent C programming skills
- Creative and critical thinking capabilities and troubleshooting skills
- High standards of professionalism and a strong sense of responsibility and ownership
- Excellent teamwork

##### Preferred Qualifications

- Experience with Objective-C or Swift
- Experience with writing and debugging drivers and related frameworks
- Experience with kernel and embedded development
- Solid OS fundamentals (experience with iOS or macOS as a developer)
- Passion for test driven development
- Knowledge of cryptography and data security
- Proven track record in driving engineering excellence and quality on large scale projects

### 3.18 Software Development Engineer - Security, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Development Engineer - Security, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-17 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200689992/software-development-engineer-security-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Core Platform team within Apple's CoreOS organization brings Apple’s iPhone, iPad, iWatch, Mac, and Home products to life. The ROMs and firmware we develop are at the foundation our devices’ security. We are looking for a motivated software engineer to bring our firmware security to the next level. Your work will have a real impact on Apple products and features, from the software down to the silicon. As an Apple employee, you'll be part of a company whose commitment to user privacy is at the heart of everything we do. You'll be surrounded by the most creative, passionate, and talented engineers in the industry, constantly being challenged to go beyond the norm to find new, innovative ways of solving problems and to make devices safer and secure.

##### Description

Work with the Product & System Security teams in implementing the security patches.
Contribute to the software and hardware roadmap for new security features on a range of platforms, including iPhone, iPad, Mac, Apple Watch, and Home products. 
Assist with audit of security critical code and hardware, review and implement patches.
Create tools that help automate security verification, testing. 
Improve firmware architecture and APIs to build security into the core. 
Deploy security mitigations suitable for use in an embedded environment. 
Work with multi-functional teams to extend secure boot technologies. 
Collaborate with testing organizations to verify security features and fuzz for vulnerabilities.

##### Minimum Qualifications

- A passion for embedded development and security
- Understanding of software vulnerabilities and mitigations
- Experience with secure boot and related cryptographic applications for platform security, principles and use of cryptographic primitives and protocols.
- Background in secure coding and code auditing.

##### Preferred Qualifications

- Direct experience in the overlap between software and hardware security, and firmware/software technologies.
- Familiarity with modern processor architecture.
- Experience designing and architecting systems with security in mind.
- Have an understanding of past, current, and emerging security exploit types.
- Experience in creating working proof of concepts from found vulnerabilities on systems with advanced anti
- Exposure to kernel programming.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.19 Software Engineer (Virtualisation)

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer (Virtualisation) |
| 팀/조직 | Software and Services |
| 근무지 | London, United Kingdom |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200686352/software-engineer-virtualisation |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to
great work. Every new product we build, service we create, or Apple Store experience we
deliver is the result of us making each other’s ideas stronger. That happens because every one
of us shares a belief that we can make something wonderful and share it with the world,
changing lives for the better. It’s the diversity of our people and their thinking that inspires the
innovation that runs through everything we do. When we bring everybody in, we can do the
best work of our lives. Here, you’ll do more than join something — you’ll add something.
Join the Virtualisation team and work on projects that span the entire system, from the kernel
to libraries, frameworks, and applications. As a Virtualisation engineer, you will have a major
impact on the design and implementation of Apple's virtual machines and virtualisation
frameworks. You will also collaborate with experts across Apple's software and hardware
organizations to virtualise operating system products. We are looking for a passionate
candidate who wants to work on products that aﬀect the lives of millions of users.

##### Description

The Virtualisation team is looking for a talented systems engineer to join the virtualised devices
group. Our team builds the foundational technologies for supporting external devices within
virtual machines, spanning hardware passthrough and software device emulation. We've
shipped USB passthrough support in the Virtualisation framework and created the
AccessoryAccess framework, and we're expanding the scope of both. This role touches kernel,
user-space, and guest OS boundaries, and we value broad systems fluency and the ability to
pick up new device technologies over deep prior expertise in any single one.

##### Responsibilities

- Contribute to the Virtualisation and AccessoryAccess frameworks.
- Design and implement support for external devices in virtual machines.
- Write high-quality, well-tested, maintainable code in C++ and Swift.
- Design and implement test suites to ensure reliability and correctness across the stack.
- Debug complex issues spanning kernel, user-space, and guest operating system layers.
- Optimize performance of virtualised devices.
- Work cross-functionally with drivers, frameworks, and QA teams to deliver integrated solutions.
- Participate in code reviews and technical design discussions.
- Pick up new subsystems and device technologies as team priorities evolve.

##### Minimum Qualifications

- Strong C++ programming skills.
- Strong understanding of operating systems internals and systems programming.
- Demonstrated ability to work effectively across different layers of a software stack (e.g., kernel, user-space, framework, application).
- Excellent collaborative skills, with strong written and verbal communication.
- Bachelor's degree or equivalent experience in computer science or a related field.

##### Preferred Qualifications

- Knowledge of USB or other device/bus technologies.
- Familiarity with virtualisation/hypervisor concepts.
- Experience with device emulation or hardware passthrough/redirection.
- Driver development experience.
- Swift programming skills.

### 3.20 Software Engineer - Darwin Server, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer - Darwin Server, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-07-28 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200674361/software-engineer-darwin-server-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Darwin Server team in Core OS is looking for enthusiastic engineers interested in developing system software for Apple’s operating systems. Darwin is the UNIX-like foundation at the heart of all Apple’s operating systems, stretching from the kernel up through low-level user components. The Darwin Server team is responsible for ensuring this foundation is adaptable for use in server environments, such as with the Private Cloud Compute service that powers Apple Intelligence. 

In this role, you’ll have an opportunity to dive into complex technical challenges, shaping OS architecture and design of cross-functional features, actively influencing our technical direction. We are seeking candidates who are eager to learn, tackle new problems, and drive innovation through their work, while actively mentoring and supporting each other in our quest to learn and grow as technical leaders. Our environment values diverse perspectives, ideas, and collaborative styles, with the goal of creating opportunities for everyone to thrive and grow.

##### Description

You will be responsible for working on a range of technologies that form the foundation of Apple’s operating systems, with a focus on improving these technologies for use in server and cloud environments. Projects you work on as part of the Darwin Server team could include:

* Building technologies to enable server application packaging and distribution (like OCI images or Flatpak)
* Enabling Darwin to be integrated with cloud management and orchestration technologies (similar to cloud-init or Kubernetes)
* Improving Darwin’s support for observability at scale (e.g. OpenTelemetry)
* Developing new security or privacy features to improve Private Cloud Compute

An engineer on the Darwin Server team would regularly:

* Participate in all phases of the software development cycle: from problem definition and design, through implementation, testing, and debugging
* Work with client teams to build the features required for Darwin to meet their development and product requirements
* Partner with technology owners throughout Apple to enable their technologies for use in server environments
* Engage cross-functionally to effect technical change across Apple

##### Minimum Qualifications

- Experience with UNIX-like systems
- Strong understanding of operating systems architecture and systems programming fundamentals
- Proficient in a systems programming language such as Swift, C, Rust, or Go (much of our newer work is in Swift).
- Familiarity with how operating systems integrate with cloud infrastructure — such as provisioning and orchestration (cloud-init, Kubernetes), application packaging (OCI, containers), and server observability/diagnostics
- Experience developing system daemons/services (e.g., launchd-managed services), libraries, or designing APIs
- BS/MS in Computer Science or equivalent knowledge and experience

##### Preferred Qualifications

- Experience building operating system infrastructure to support cloud computing
- Practical understanding of security and trust principles such as certificates, software signing, attestation, and policy-based configuration validation.
- Ability to systematically troubleshoot issues across the entire technology stack
- Perspective on how successful teams build and operate cloud technologies
- Involvement in open source technologies and development communities such as Darwin, FreeBSD, Linux, etc
- Passion for raising the bar for privacy and security in cloud computing

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.21 Software Engineer Intern - Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer Intern - Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | Internship (student) |
| 고용형태 | Standard |
| 게시일 | 2026-09-15 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200683709/software-engineer-intern-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The people here at Apple don't just build products - they build the kind of wonder that's revolutionized entire industries. It's the diversity of those people and their ideas that encourages the innovation that runs through everything we do, from amazing technology to industry-leading environmental efforts. Join Apple, and help us leave the world better than we found it.

Passion works here. Apple is a place where extraordinary people gather to do their best work. Our community is made up of every kind of individual: artists and designers, engineers and scientists, problem solvers and doers. To- gather we create things and experiences people once couldn’t have imagined — and now can’t imagine living without. So if you’re excited by the idea of making a real impact, a career with Apple might be your dream job. Just be ready to dream big.

##### Description

Apple’s CoreOS organisation is looking for an exceptional engineer intern to support and develop tools. For this position you need to work with multiple software teams to make sure all the software (BIOS, FWs, Mac OS X, diags, tools, etc.) in Macintosh system (MacBook Pro/Air, iMac, Mac mini, etc.) works well in all of the developing phases, including live debug in line, working with all software related teams to root cause and fix issues, and developing debug tools and new software functionality.

##### Responsibilities

- Develop, debug, and optimize low-level system components
- Analyze system telemetry, crash logs, and performance data to triage bugs, improve power efficiency, and enhance overall OS stability
- Work closely with full-time engineers and cross-functional teams to integrate new features, participate in code reviews, and contribute to Apple's internal testing and automation infrastructure
- Take end-to-end ownership of a targeted technical project, culminating in a final presentation that demonstrates your architecture decisions, implementation, and impact to the team

##### Minimum Qualifications

- Have development and debugging experience on at least one platform
- Have development or debugging experience in EFI BIOS/Linux Kernel developing/EC FWs/Solari or other UNIX/Windows/Mac OS X.
- Good at communication in English and Mandarin

##### Preferred Qualifications

- Have relevant work experience in PC industry (notebook, desktop, server platform or embedded system)
- Ambitious and willing to take on responsibility, real passion for work is very important
- Excellent teammate

### 3.22 Software Engineer Intern(Core OS)-Shanghai

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer Intern(Core OS)-Shanghai |
| 팀/조직 | Software and Services, Students |
| 근무지 | Shanghai, China |
| 경력 요건 | Internship (student) |
| 게시일 | 2026-07-21 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200494844/software-engineer-intern-core-os-shanghai |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The people here at Apple don't just build products - they build the kind of wonder that's revolutionized entire industries. It's the diversity of those people and their ideas that encourages the innovation that runs through everything we do, from amazing technology to industry-leading environmental efforts. Join Apple, and help us leave the world better than we found it.

Passion works here. Apple is a place where extraordinary people gather to do their best work. Our community is made up of every kind of individual: artists and designers, engineers and scientists, problem solvers and doers. To- gather we create things and experiences people once couldn’t have imagined — and now can’t imagine living without. So if you’re excited by the idea of making a real impact, a career with Apple might be your dream job. Just be ready to dream big.

Get to know more about Apple Autumn Recruitment Events and Intern Program, welcome to join our upcoming sessions (Online & Offline @Beijing Time Zone)!

💚 Chat with the Recruiting Team (Session 1)
Wednesday, September 2 | 18:30 – 19:30
Sign up link: https://s.apple.com/dN9R6v6Sy5

💙 Chat with the Recruiting Team (Session 2)
Tuesday, September 15 | 9:00 – 10:00
Sign up link: https://s.apple.com/dG5g8D6FA5

##### Description

Apple’s CoreOS organisation is looking for an exceptional engineer intern to support and develop tools. For this position you need to work with multiple software teams to make sure all the software (BIOS, FWs, Mac OS X, diags, tools, etc.) in Macintosh system (MacBook Pro/Air, iMac, Mac mini, etc.) works well in all of the developing phases, including live debug in line, working with all software related teams to root cause and fix issues, and developing debug tools and new software functionality.

##### Minimum Qualifications

- Have development and debugging experience on at least one platform
- Have development or debugging experience in EFI BIOS/Linux Kernel developing/EC FWs/Solari or other UNIX/Windows/Mac OS X.
- Good at communication in English and Mandarin
- Willing to travel and work in factory

##### Preferred Qualifications

- Have relevant work experience in PC industry (notebook, desktop, server platform or embedded system)
- Ambitious and willing to take on responsibility, real passion for work is very important
- Excellent teammate

### 3.23 Software Engineer: Linux Driver and Kernel Developer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer: Linux Driver and Kernel Developer |
| 팀/조직 | Hardware |
| 근무지 | Austin, United States; Beaverton, United States; Cupertino, United States; San Diego, United States |
| 경력 요건 | Bachelor's degree in Electrical Engineering, Mechanical Engineering, Computer Science, or a related field and 10+ years  |
| 고용형태 | Standard |
| 게시일 | 2026-10-01 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200686659-0157/software-engineer-linux-driver-and-kernel-developer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here. At Apple, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Bring passion and dedication to your job and there's no telling what you could accomplish. Dynamic, smart people and inspiring, innovative technologies are the norm here. The people who work here have reinvented entire industries with all Apple hardware products. The same passion for innovation that goes into our products also applies to our practices, strengthening our commitment to leave the world better than we found it. Join us to help deliver the next groundbreaking Apple product.

Are you passionate about changing the world? We have a critical impact on getting high-quality, functional products to millions of customers quickly, and we are hiring at all levels — from junior to senior roles. As part of the Silicon Validation team, you will develop Linux device drivers and user-land tests for exercising and validating the various subsystems in complex SoCs.

##### Description

Work closely with designers and architects to understand functional IP blocks and their use cases
Implement BSP and perform software bring-up on pre- and post-silicon platforms
Develop Linux device drivers and user-land tests for exercising and validating the various subsystems in complex SoCs
Debug and root-cause a variety of hardware and software issues

##### Minimum Qualifications

- Bachelor's degree in Electrical Engineering, Mechanical Engineering, Computer Science, or a related field and 10+ years of relevant industry experience
- Experience in embedded Linux kernel development
- Experience in C programming

##### Preferred Qualifications

- Experience with ARM architecture
- Familiarity with the Linux graphics stack (Mesa, Vulkan/OpenGL, GPU compute)
- Experience validating GPUs with graphics and compute workloads, stress tests, or conformance suites (e.g., Vulkan CTS, igt-gpu-tools)
- Knowledge of Linux kernel internals (process scheduler, memory management, concurrency/synchronization, memory allocation, and file systems) and networking or storage subsystem architecture
- Device driver development and support across one or more of the following: USB, networking, graphics, video, storage, and power management
- Debugging skills in kernel space
- Experience exercising and validating systems from user space, including knowledge of user space APIs
- Experience porting and/or maintaining a Linux distribution for a platform

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.24 Software Performance Engineer for Memory, CoreOS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Performance Engineer for Memory, CoreOS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200687840/software-performance-engineer-for-memory-coreos |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The OS Performance team is responsible for making your iPhone, iPad, Mac and Apple Watch run smoothly and speedily release after release. Come join us if you're interested in making Apple's products run as quickly and smoothly as possible while learning about a large variety of software components.

##### Description

Make a difference to iOS, macOS and watchOS by collaborating with software teams all over Apple. This position will require engaging with other engineering teams to gain a deep understanding of problem domains when developing features and helping them solve those problems with performance in mind. We evangelize best practices, help teams measure and understand their performance as well as optimize their existing software. To do that, as well as to help build the tools needed for analysis, a moderate amount of coding experience is required.

##### Minimum Qualifications

- At least one object oriented language and at least one scripting language such as Python or Ruby
- Enjoys debugging or analysis work
- Experience writing native apps for (or debugging) iOS, macOS or watchOS preferred
- BS/MS in CS/CE or equivalent

##### Preferred Qualifications

- Experience with Xcode Instruments suite
- Skills for understanding large system architectures
- Interested in several areas of software (operating systems, graphics, UI Applications, ML, compilers, etc)
- Excellent spoken and written communication skills
- Enjoys working in a team environment
- Competent and has delivered software written in Swift/SwiftUI/Objective-C

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.25 Systems Software Engineer, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Software Engineer, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | San Diego, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-08-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200676717/systems-software-engineer-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join the Core Platform & Systems Technology team and help build the code that drives our operating systems on iPhone, iPad, Apple Watch, and Mac. You’ll deliver a unified solution used across the entire company — daemons, frameworks, certification test suites, command line tools, and even bits of UI. Your code will run on every device we ship. This role offers a rare view into true cross-functional engineering, where your work touches nearly every part of the system.

##### Description

As a Systems Software Engineer on this team, you’ll contribute to Apple’s firmware update solutions, working primarily on middleware — frameworks and daemons that keep devices current and reliable. The programming languages we use on this team are C, Objective-C, and Swift, with C being the primary language. A working knowledge of low-level programming and the kernel is a plus, as is familiarity with I/O protocols — USB, Bluetooth, Ethernet, and Inductive — since these are how accessories connect to our devices.

##### Responsibilities

- Develop new features and drive incremental improvements to existing systems
- Maintain and evolve the existing code base
- Triage and resolve incoming issues
- Build and strengthen cross-functional partnerships across engineering teams

##### Minimum Qualifications

- Programming experience in C
- Knowledge of OS fundamentals
- Experience designing and developing production-level software
- Bachelor’s degree in Computer Science, Computer Engineering, Electrical Engineering, or equivalent experience

##### Preferred Qualifications

- Programming experience in Objective-C or Swift
- Analytical thinking skills
- Ability to work independently
- Spoken and written communication skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.26 Virtualization Software Engineering Internship, CoreOS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Virtualization Software Engineering Internship, CoreOS |
| 팀/조직 | Software and Services |
| 근무지 | London, United Kingdom |
| 경력 요건 | Internship (student) |
| 게시일 | 2026-11-10 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694316/virtualization-software-engineering-internship-coreos |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here. At Apple, new ideas quickly become products, services and experiences that people love. As an intern in the Core Virtualization team, you'll do real engineering work alongside experienced engineers on technology that ships across the Apple ecosystem.

The Core Virtualization team builds features that bring hardware, system software and apps together into one Apple experience. If you like to know how things work at the lowest level, from CPU architecture to the kernel to the frameworks developers use, this internship is a chance to learn from the people who build them.

##### Description

The Virtualization team builds the core technology that lets developers and users run macOS and other operating systems and environments reliably on their Mac. Our work covers kernel-level support, the Hypervisor framework and the Virtualization framework.
As an intern, you'll own a meaningful project with guidance from a dedicated mentor and support from the wider team. Depending on your interests and the team's needs, you might:
- Explore, prototype and build new features in Apple's Hypervisor or Virtualization frameworks.
- Help improve existing features in the Apple virtualization stacks.
- Write tests and test tools that improve the reliability and correctness of virtualization components.
- Investigate and debug issues that span the kernel, the hypervisor, user space and guest operating systems.
- Measure and analyse virtual machine performance and look for ways to improve it.
- Take part in code reviews and design discussions, and present your work to the team at the end of your internship.

You'll write production-quality C and C++, learn how a modern OS and hypervisor work on Apple silicon, and see how hardware and software teams work together to deliver new features.

##### Minimum Qualifications

- Exposure to virtualization technologies (for example KVM, QEMU, Xen, Hyper-V or similar) through coursework, research, open source or personal projects.
- Familiarity with the Arm architecture (Armv8/Armv9) or experience with any assembly language.
- Experience with kernel development, device drivers or bare-metal / embedded programming.
- Experience debugging low-level software with tools such as LLDB/GDB.
- Interest in software testing and in designing systems that are easy to test.
- Curiosity, eagerness to learn, and clear written and verbal communication.

##### Preferred Qualifications

- Currently enrolled in a Bachelor's, Master's or PhD programme in Computer Science, Computer Engineering, Electrical/Electronic Engineering or a related field.
- Solid programming skills in C and/or C++.
- Coursework or project experience in at least one of: operating systems, computer architecture, systems programming or compilers.
- Understanding of core OS concepts such as processes, memory management, and interrupts/exceptions.

### 3.27 5G/4G Physical Layer Firmware Verification and Integration Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | 5G/4G Physical Layer Firmware Verification and Integration Engineer |
| 팀/조직 | Hardware |
| 근무지 | San Diego, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-09 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200698859/5g-4g-physical-layer-firmware-verification-and-integration-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other’s ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. It’s the diversity of our people and their thinking that inspires the innovation that runs through everything we do. When we bring everybody in, we can do the best work of our lives. Here, you’ll do more than join something — you’ll add something.

##### Description

Join Apple's innovative team where you will contribute to the development and verification of cutting-edge wireless technologies. We are seeking a highly skilled Firmware Verification and Integration Engineer to play a critical role in ensuring the quality and performance of our 4G/5G firmware. You will be a key member of a cross-functional team, collaborating with component validation, integration, protocol test, firmware development, and system engineering teams.

##### Responsibilities

- Designing and developing robust validation frameworks and comprehensive test cases for 4G/5G firmware.
- Implementing and maintaining test automation for 4G/5G User Equipment (UEs), test simulators, and carrier OTA drops.
- Verifying critical protocol, signal processing, and numerical algorithms, ensuring performance within stringent time, latency, and energy budgets.
- Debugging and analyzing issues identified during testing, working closely with firmware development and systems design teams to drive resolution.
- Evaluating and implementing advanced tools for build, formal verification, and testing processes.

##### Minimum Qualifications

- Minimum requirement of a bachelors degree.
- Strong understanding of wireless and digital communication theory and concepts such as Modulation, channel coding techniques and digital signal processing.
- Good knowledge of wireless signal propagation, channels fading and RF concepts.
- Understanding of basic Cellular communication systems and various division multiple access techniques.
- Good programming/Coding ability using C/C++, Python or any other language.
- Analytical and debugging skills, with the ability to diagnose complex issues and collaborate effectively with development/design teams for resolution.
- Knowledge of source code control tools.
- Ability to quickly adapt and learn new architectures and frameworks.
- Familiarity with AI/ML tools and techniques for test optimization, data analysis, or complex system verification.

##### Preferred Qualifications

- Master's degree in Electrical Engineering, Computer Science, or a related field.
- Basic Knowledge of 4G/5G 3GPP physical layer and protocol stack procedures and configurations.
- Experience with network emulators, silicon prototyping, emulation systems, and virtual platforms.
- Proficiency in automation tools and scripting languages (e.g., Python, C/C++, Java).

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $122,700 and $214,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.28 5G/4G Physical Layer Firmware Verification and Integration Engineer (m/f/d)

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | 5G/4G Physical Layer Firmware Verification and Integration Engineer (m/f/d) |
| 팀/조직 | Hardware |
| 근무지 | Munich, Germany |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-16 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200684158/5g-4g-physical-layer-firmware-verification-and-integration-engineer-m-f-d |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other’s ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. It’s the diversity of our people and their thinking that inspires the innovation that runs through everything we do. When we bring everybody in, we can do the best work of our lives. Here, you’ll do more than join something — you’ll add something.

##### Description

Join Apple's innovative team where you will contribute to the development and verification of cutting-edge wireless technologies. We are seeking a highly skilled Firmware Verification and Integration Engineer to play a critical role in ensuring the quality and performance of our 4G/5G firmware. You will be a key member of a cross-functional team, collaborating with component validation, integration, protocol test, firmware development, and system engineering teams.

##### Responsibilities

- Designing and developing robust validation frameworks and comprehensive test cases for 4G/5G firmware.
- Implementing and maintaining test automation for 4G/5G User Equipment (UEs), test simulators, and carrier OTA drops.
- Verifying critical protocol, signal processing, and numerical algorithms, ensuring performance within stringent time, latency, and energy budgets.
- Debugging and analyzing issues identified during testing, working closely with firmware development and systems design teams to drive resolution.
- Evaluating and implementing advanced tools for building, formal verification, and testing processes.

##### Minimum Qualifications

- Expertise in 4G/5G 3GPP physical layer and protocol stack procedures and configurations.
- Demonstrated experience in Modem system test plan and feature release planning for 4G/5G functional and performance scenarios.
- Strong understanding of 4G/5G signaling and physical layer test equipment, including their automation interfaces.
- Excellent analytical and debugging skills, with the ability to diagnose complex issues and collaborate effectively with development/design teams for resolution.
- Proficiency with source code control tools.
- Ability to quickly adapt and learn new architectures and frameworks.
- Familiarity with AI/ML tools and techniques for test optimization, data analysis, or complex system verification.
- Fluent English language skills are required for this position.

##### Preferred Qualifications

- Bachelor’s, Master’s degree, or higher degree in Electrical and/or Communication Engineering and/or Computer Science, or a related field, paired with several years of relevant industry work experience.
- Experience with network emulators, silicon prototyping, emulation systems, and virtual platforms would be a plus
- Proficiency in automation tools and scripting languages (e.g., Python, C/C++, Java) is beneficial.
- Apple is an Equal Opportunity Employer that is committed to inclusion and diversity. We also take affirmative action to offer employment and advancement opportunities to all applicants, including minorities, women, protected veterans, and individuals with disabilities. Apple will not discriminate or retaliate against applicants who inquire about, disclose, or discuss their compensation or that of other applicants.

### 3.29 Bluetooth Firmware Engineer, Wireless Technologies & Ecosystems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Bluetooth Firmware Engineer, Wireless Technologies & Ecosystems |
| 팀/조직 | Software and Services |
| 근무지 | San Diego, United States |
| 경력 요건 | Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, with 2+ years o |
| 고용형태 | Standard |
| 게시일 | 2026-10-05 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200680267/bluetooth-firmware-engineer-wireless-technologies-ecosystems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join the Wireless Technologies and Ecosystems organization and be part of an outstanding team of engineers driving innovation and developing products used by millions worldwide. Our team seeks a highly motivated embedded software engineer to design and develop Bluetooth Firmware for Apple’s next-generation products.

##### Description

At Apple, creative thinking and thoughtful insights quickly transform into extraordinary products. Our successes are the result of highly skilled teams working in an environment that nurtures creativity, partnership and growth to produce novel solutions to tough problems. As a firmware engineer in the Bluetooth Controller Team, you will be responsible for the design, development, testing of firmware, and bringup of innovative, fresh wireless silicon for various Apple products - the iPhone, Mac and more! New challenges arise every day that require the sharp problem-solving skills of passionate individuals dedicated to excellence. Are you ready to take on this challenge?

##### Minimum Qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, with 2+ years of hands-on industry experience in embedded systems or related disciplines
- Deep expertise in Bluetooth technologies, including protocol stack internals, wireless communication standards, and experience optimizing for power, performance, and reliability
- Strong proficiency in C and C++ programming, with the ability to write clean, efficient, and maintainable code for resource-constrained environments
- Solid foundation in embedded hardware platforms

##### Preferred Qualifications

- You're able to communicate clearly and thrive in a collaborative, demanding environment
- You're passionate about solving engineering challenges
- You strive for perfection in all tasks and initiatives
- You can navigate ambiguity with clarity, flexibility, and effective decisions
- You focus on actions that drive the most significant impact

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.30 Bluetooth/Thread Embedded Software Engineer, Wireless Technologies & Ecosystems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Bluetooth/Thread Embedded Software Engineer, Wireless Technologies & Ecosystems |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 3+ years of embedded software development experience |
| 고용형태 | Standard |
| 게시일 | 2026-11-16 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695275/bluetooth-thread-embedded-software-engineer-wireless-technologies-ecosystems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join Apple's wireless connectivity software engineering organization and help develop the Bluetooth MAC layer and Thread software that runs on custom silicon like Apple N1 and ships in nearly every Apple product. We're looking for a highly motivated embedded software engineer to help turn new ideas into wireless features that make Apple products work better together.

##### Description

Our team develops the Bluetooth MAC layer and Thread software that runs on custom silicon like Apple N1, H2, and S11 and ultimately powers wireless connectivity across nearly every Apple product. We own development end-to-end, from early feature design through chip and platform bring-up, development, and debug. Apple's vertical integration and ecosystem scale let us build wireless features that ship to hundreds of millions of devices and shape the connectivity experience our customers rely on every day.

You will develop Bluetooth MAC layer and Thread features from concept through production, working closely with PHY layer firmware engineers, Bluetooth/Thread stack software teams, hardware design teams, and other cross-functional partners across Apple.

##### Responsibilities

- Designing, implementing, and debugging Bluetooth MAC layer and Thread software
- Bringing up new chips and platforms
- Debugging complex issues across hardware and software boundaries
- Collaborating with cross-functional teams to define and deliver connectivity features
- Contributing to the architecture of next-generation wireless technologies

##### Minimum Qualifications

- Bachelor's degree in Computer Science, Computer Engineering, Electrical Engineering, or equivalent experience
- 3+ years of embedded software development experience
- Strong proficiency in C programming
- Experience designing and developing embedded software for real-time operation on ARM processors
- Working knowledge of Bluetooth/Thread protocols and standard

##### Preferred Qualifications

- Excellent analytical and debugging skills, including experience with debuggers and protocol analyzers
- Experience with chip/platform bring-up
- Proven track record of shipping consumer products
- Strong communication and collaboration skills in cross-functional team environments
- Passion for solving complex engineering challenges and delivering exceptional user experience

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.31 Camera Embedded Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Camera Embedded Software Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS and a minimum of 3 years relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-12-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200699190/camera-embedded-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Camera Firmware team is looking for an extraordinary firmware engineer to drive groundbreaking technologies for Apple products! As part of the team you would work on core camera/ISP/Machine learning technologies, including Apple crafted Image signal processing pipeline and HW components, where you will have the chance to define the way that Apple develops, tests and manufactures all of its products. Our close-knit team champions an environment of product innovation, rapid product iteration and collaboration at both team and multi-functional levels with a liberating amount of autonomy!

##### Description

In this role you will implement, maintain and pursue problems in our firmware. This is a highly multi-functional product development role and you will work closely with various teams, like Silicon Design, QA team and the Machine Learning algorithm team! The environment is multifaceted, fast-paced and requires a self-starter demeanor.

##### Responsibilities

- Develop low level device drivers for sophisticated image processing pipeline in embedded systems for the latest SoC blocks, chipsets in Apple.
- Work with algorithm team to design and develop algorithms to control CMOS image sensors, ISP pipeline and machine learning pipeline.
- Design and implement camera features in embedded systems for Apple products. You will work with other teams to define features and communication protocols and detail the requirements clearly with implementation specifications.
- Optimize image processing algorithms to improve system performance.
- Work on HW validation and provide firmware support to factory testing. You will also implement features to support hardware testing and diagnosis.

##### Minimum Qualifications

- BS and a minimum of 3 years relevant industry experience
- 3+ years of embedded software development experience
- Proficiency in C/C++
- Proficiency in development of multi-thread software within embedded RTOS system
- Hands-on experience using AI-assisted development tools (e.g. coding assistants, agentic AI tools) to speed up software development, debugging and testing.

##### Preferred Qualifications

- Familiarity with camera pipeline and HW components
- Hands-on experience of build MultiAgentic AI workflows.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.32 Camera Embedded Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Camera Embedded Software Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS and a minimum of 3 years relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-10-13 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200688295/camera-embedded-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, we don't just build products — we craft experiences that redefine what's possible. The Video Engineering team is behind the cutting-edge camera and imaging technologies that power hundreds of millions of iPhones, iPads, and Macs around the world. From capturing cinematic video to enabling breakthrough computational photography, we're shaping how people see and share their world.

##### Description

This role sits at the intersection of real-time embedded systems, silicon design, and computational imaging — a rare opportunity to influence camera technology at a scale no other company can match. If you're passionate about building software that blends hardware innovation with algorithmic intelligence, we'd love to have you on our team.

Who you are:

You thrive on solving complex technical challenges and turning ideas into elegant, efficient software.
You take pride in writing clean, maintainable, high-performance code — and you enjoy helping others do the same.

You're curious, collaborative, and motivated by impact — you want your work to matter, and here, it ships to hundreds of millions of people.

You're energized by working across disciplines — partnering with silicon architects, algorithm researchers, and systems engineers to build something none of you could alone.

##### Responsibilities

- Own the architecture and implementation of next-generation camera firmware — from early prototyping through mass production.
- Develop and optimize ISP and ML algorithms powering Apple's most advanced photo and video features.
- Profile, debug, and drive improvements in performance, latency, and power efficiency across the full camera stack.
- Partner directly with silicon, algorithms, and systems teams to co-design hardware-software interfaces that unlock new imaging capabilities.
- Drive architectural decisions that scale across Apple's entire device portfolio — your designs ship in hundreds of millions of devices.
- Contribute to a culture of technical excellence through design reviews, mentorship, and cross-functional collaboration.

##### Minimum Qualifications

- BS and a minimum of 3 years relevant industry experience.
- Proficiency in C/C++ with a strong emphasis on performance, memory safety, and code quality.
- Experience developing and debugging on ARM-based SoCs or DSPs.
- Familiarity with real-time operating systems (RTOS) or bare-metal environments.
- Excellent analytical, debugging, and problem-solving skills.

##### Preferred Qualifications

- 6+ years of experience in embedded software development.
- Deep understanding of image and video signal processing, including ISP tuning pipelines or camera HAL development.
- Experience with camera systems, machine learning for imaging, or sensor data processing.
- Exposure to multi-camera systems or computational photography features such as HDR, Night Mode, or depth sensing.
- Interest in or experience with AI-assisted development tools and workflows.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.33 Camera Embedded Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Camera Embedded Software Engineer |
| 팀/조직 | Hardware |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | BS and a minimum of 10 years relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-10-07 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200687837/camera-embedded-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's ISP team is looking for an extraordinary Embedded Software Engineer to drive pioneering technologies for Apple products. As part of the team you will work on core camera and ISP technologies, including Image Signal Processing Pipeline and hardware components, where you will have the chance to define the way that Apple develops, tests and manufactures all of its products. Our close-knit team cultivates an environment of product innovation, rapid product iteration and collaboration at both team and multi-functional levels with a liberating amount of autonomy.

##### Description

This is a highly multi-functional product development role and you will work closely with various teams such as the Silicon Design, QA team and the machine learning algorithm team. The environment is multifaceted, fast-paced and requires a self-starter demeanor.

##### Responsibilities

- Develop low level device drivers for sophisticated image processing pipeline in embedded systems for the latest SoC blocks, chipsets in Apple.
- Work with high level software clients who are using camera, understanding their requirement, use case, limitation, then design, implement and test our camera software stack.
- Design and implement camera features in embedded systems for Apple products. You will work with other teams to define features and communication protocols and detail the requirements clearly with implementation specifications.
- Optimize and improve system performance in term of power, usage, latency, jitter, etc.
- Work on HW validation and provide software support to factory testing. You will also implement features to support hardware testing and diagnosis.

##### Minimum Qualifications

- BS and a minimum of 10 years relevant industry experience
- Proficiency in C/C++
- Proficiency in the development of multi-thread software within embedded RTOS system
- Hands-on experience using AI-assisted development tools (e.g. coding assistants, agentic AI tools) to speed up software development, debugging and testing

##### Preferred Qualifications

- A passion for embedded software development
- Familiarity with camera pipeline and video processing
- Familiarity with SoC and H/W layer knowledge such as bring up, hardware driver and firmware development
- Familiarity with memory management and optimization, performance tuning in embedded system

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.34 Cellular 5G /4G Physical Layer Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Cellular 5G /4G Physical Layer Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | Bengaluru, India |
| 경력 요건 | 본문에 연차 명시 없음 |
| 게시일 | 2026-02-23 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200647482/cellular-5g-4g-physical-layer-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you have a passion for invention and self-challenge? Do you thrive on pushing the limits of what’s considered feasible? As part of an extraordinary modem team, you’ll craft sophisticated & pioneering embedded firmware that deliver more performance in our products than ever before. You’ll work across subject areas to transform improved hardware elements into a single, integrated design. Join us, and you’ll help us innovate new wireless systems technologies that continually outperform the previous iterations! By collaborating with other product development groups across Apple, you’ll push the industry boundaries of what wireless systems can do and improve the product experience for our customers across the world.

##### Description

-  Implement key 3GPP protocols and control/data path processing algorithms with very tight time, latency and energy budgets by interfacing to specialized cellular ASIC hardware. 

-  Examples of processing include 3GPP channels and procedures such as PDCCH, PDSCH, PBCH, PUCCH, PUSCH, PRACH, UL/DL HARQ, Tracking loops.

-  Examples of 3GPP algorithmic areas include:

                   -  Channel Estimation

                   -  Channel State Feedback

                   -  Interference Cancellation

                   -  Cell Search and Measurement

                   -  Beam Measurement

-  Work with systems engineers to refine signal processing algorithms for efficient firmware/hardware execution 

-  Work with silicon designers to define HW interfaces, processors, bus, DMA, accelerator, and memory subsystems. 

-  Specify, design, and implement the firmware architecture of an innovative mobile wireless communications system. 

-  Assist in the development of pre-silicon emulation systems/virtual platforms and use them for pre-silicon FW design and HW verification. 

-  Evaluate and implement pioneering tools for build, formal verification and test.

-  Define methodologies and best practices.

##### Responsibilities

As a Senior Cellular 5G/4G Physical Layer Firmware Engineer on this team, you will be at the center of the embedded 5G/4G/multimode cellular firmware effort within a silicon design group responsible for crafting and productizing state-of-the-art cellular SoCs. We are looking for someone with 10+yrs experience across all aspects of embedded software development, who thrives in a dynamic multi-functional organisation, is not afraid to debate ideas openly, and is flexible enough to pivot on constantly evolving requirements.

##### Minimum Qualifications

- Experience with hardware control for physical layer4G/5G data path processing
- Understanding of 5G and 4G 3GPP protocols
- Experience implementing digital signal processing algorithms using special purpose digital signal processing HW.
- Strong understanding of linear algebra and digital signal processing principles.
- Deep understanding of software engineering principles, and core computer science fundamentals.
- Fundamental facility with C and C++, compilers, build and source code control tools.
- Significant experience with memory constrained Real Time Operating Systems (RTOS) and concurrent programming.
- Solid understanding of computer architecture with particular emphasis on the HW/SW interfaces of high speed communication subsystems.
- Experience with silicon prototyping, emulation systems, and virtual platforms.
- Proficiency debugging embedded software systems. Familiarity with UARTs, JTAG, and oscilloscopes.
- Some mainstream OS application level development and Python or Perl scripting experience.

##### Preferred Qualifications

PhD/Master's/Bachelor’s degree in electrical engineering, electronics and telecommunications, computer engineering or computer science is required.

### 3.35 Cellular Layer-1 Control Software Development Engineer, Wireless Technologies & Ecosystems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Cellular Layer-1 Control Software Development Engineer, Wireless Technologies & Ecosystems |
| 팀/조직 | Software and Services |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 0-5+ years of relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-09-01 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200681316/cellular-layer-1-control-software-development-engineer-wireless-technologies-ecosystems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join our Wireless Technologies and Ecosystems (WTE) team and drive innovation that matters! We build and seamlessly integrate technologies that enrich people’s lives and deliver the best user-experience. We're a passionate and critical team that designs, develops and integrates software for cellular chipsets in Apple products. You will join a hands-on development team that nurtures creativity and generates novel solutions to deliver engineering perfection.

Do you have a passion for invention and self-challenge? Do you thrive on pushing the limits of what’s considered feasible. As part of a world class cellular team, you’ll craft sophisticated groundbreaking embedded software that deliver more performance in our products than ever before. Join us, and you’ll help us innovate new cellular technologies that continually outperform the previous iterations! By collaborating with other product development groups across Apple, you’ll push the industry boundaries, redefine what wireless systems can do and improve the product experience for our customers across the world.

##### Description

Apple’s Cellular Software team is seeking talented, highly motivated and disciplined engineers to work across layers on groundbreaking cellular technologies. The position involves identifying and/or developing core cellular technologies that solves everyday problems for customers using iPhone, iPad, Watch and other wireless product lines. We are passionate about keeping our users connected 24/7 wherever they go. This team takes pride in not just coming up with proven software designs but also in disrupting traditional models of the cellular ecosystem. We do whatever it takes to bring user experience to the next level.

##### Responsibilities

- Specify, design, and implement PHY/Layer1 Control Software/Firmware of a state-of-the-art mobile wireless communications system.
- Implement key scheduling, control processing in tight timeline, latency, and energy constraints.
- Assist in the development of pre-silicon emulation systems/virtual platforms and use them for pre-silicon Layer1 Control SW design and verification.
- Evaluate and implement leading edge tools for build, formal verification, and test.
- Define methodologies and standards.

##### Minimum Qualifications

- Bachelors and/or Masters degree in Computer Science, Computer Engineering, Electrical Engineering, or related field.
- 0-5+ years of relevant industry experience.
- Strong understanding of software engineering principles using C and/or C++, Real Time Operating Systems (RTOS) and concurrent programming.

##### Preferred Qualifications

- Deep understanding of cellular uplink procedure - RACH, Scheduling Request, SRS, CSI, Antenna selection algorithms.
- Working knowledge of computer architecture with particular emphasis on the HW/SW interfaces of high-speed communication subsystems.
- Experience with silicon prototyping, emulation systems, and virtual platforms.
- Experience in SW verification and HW validation utilizing scripting and/or automation frameworks with strong experience debugging embedded software systems using system simulators, spectrum analyzers, oscilloscopes, JTAG debuggers.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.36 Core Wi-Fi Embedded Software Engineer, Wireless Technologies & Ecosystems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Core Wi-Fi Embedded Software Engineer, Wireless Technologies & Ecosystems |
| 팀/조직 | Software and Services |
| 근무지 | San Diego, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200657812/core-wi-fi-embedded-software-engineer-wireless-technologies-ecosystems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join our Core Wi-Fi team and drive innovation that matters! We build and seamlessly integrate technologies that enrich people’s lives and deliver the absolute best user-experience. As part of the Wi-Fi software development team, we make decisions that influence the connectivity experience on products people use every single day, across the world! Are you a software development enthusiast that is passionate about internet-enabled devices, Wi-Fi, wireless technologies and networking protocols? If your answer is yes, we may have the job for you.

##### Description

As Wi-Fi team member, you'll be responsible for crafting, developing and optimizing Wi-Fi networking subsystem software across Apple products including iPhone, Mac, Apple Watch and Apple TV. You will also be working across software stacks (Frameworks and API, UI, OS services, and drivers) to maintain and productize features collaboratively with the hardware and software teams within all of Apple. You will own, drive and execute the full software development cycle - from the ideation, design, implementation, to testing and measuring the success of the feature you develop. We want you to make intelligent compromises between several contradictory factors such as ease of use, performance and efficiency.

##### Minimum Qualifications

- You have proven knowledge of data structures and their applications
- You’re experienced developing software using C/C++, Objective-C, or Java
- You have strong competency and experience in Layer 2, Layer 3 networking, and QoS
- You have excellent analytical, problem-solving skills, programming and debugging skills
- You thrive in a collaborative environment and can clearly communicate while driving multiple projects across teams
- Bachelor’s Degree in Computer Science
- English language proficiency is required for this position

##### Preferred Qualifications

- You enjoy taking on new opportunities and tough challenges with a sense of urgency, high energy, and enthusiasm
- You build partnerships and work collaboratively with others to meet shared objectives
- Developing and delivering multi-mode communications that convey a clear understanding of the unique needs of different audiences
- You consistently achieve results, even under tough circumstances
- You handle conflict situations effectively, with a minimum of noise
- You have experience developing software using embedded SDKs, frameworks and/or BSPs
- You have knowledge and experience of different LAN and WAN technologies
- You have knowledge of IEEE 802.11/Wi-Fi Protocols
- Linux / Unix kernel networking stack knowledge and understanding of operating system fundamentals
- You're experienced with hands-on development and troubleshooting on embedded targets. e.g., GDB, shell scripting, packet tracing (tcpdump, Wireshark)

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.37 DSP Real-time Embedded Engineer - Q

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | DSP Real-time Embedded Engineer - Q |
| 팀/조직 | Software and Services |
| 근무지 | Herzliya, Israel |
| 경력 요건 | 10+ years of professional experience in embedded firmware development, with a significant focus on DSP implementation, i |
| 게시일 | 2026-05-29 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200665695/dsp-real-time-embedded-engineer-q |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Our team is new, growing, and evolving quickly, and we are hiring across multiple disciplines. We work at the intersection of machine learning, hardware, and software, creating technologies that reshape how people communicate and experience the world around them in everyday life.

##### Description

We are seeking a highly skilled and motivated DSP real-time embedded Engineer to join our firmware team. In this role, you will be responsible for implementing cutting-edge digital signal processing algorithms for our next-generation products.
In this role, you will be responsible for implementing cutting-edge digital signal processing algorithms for our next-generation products. You will be a key contributor to the entire product development lifecycle, from concept to deployment, ensuring that our products are intelligent, efficient, and provide a seamless user experience.

##### Responsibilities

- Implement, deploy and optimize real-time DSP algorithms for various sensor data streams (e.g., audio, vision, motion, etc.) on resource-constrained embedded platforms.
- Collaborate with algorithm and software teams to integrate DSP algorithms into the firmware.
- Profile and optimize code to meet strict performance, power, and memory requirements.
- Develop and maintain firmware in C/C++ for embedded systems.
- Participate in the entire software development lifecycle, including requirements gathering, design, implementation, testing, and deployment.
- Stay up-to-date with the latest advancements in DSP, and embedded systems.

##### Minimum Qualifications

- Bachelor's or Master's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field
- 10+ years of professional experience in embedded firmware development, with a significant focus on DSP implementation, including: Deep understanding of Floating-point & fixed-point calculations
- Experience with common DSP functionalities (e.g. FFT, Filters, etc.) together with compiler trade-offs to provide desired results
- Deep understanding of DSP operation-level semantics
- Experience in developing and implementing real-time DSP algorithms in close collaboration with algorithm teams
- Strong programming skills in C/C++ for embedded systems, along with proficiency in Python
- Extensive experience with embedded hardware and systems
- Strong familiarity with microcontrollers and embedded processors
- Hands-on experience with real-time operating systems (RTOS)
- Proven skills in low-power design and optimization techniques

##### Preferred Qualifications

- Excellent problem-solving and debugging skills
- Experience with agile development methodologies
- Excellent communication and teamwork skills
- A passion for building innovative products

### 3.38 Display Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Display Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | San Francisco Bay Area, United States |
| 경력 요건 | Bachelor's degree in EE/CS/CSE with a minimum of 3 years of professional experience |
| 고용형태 | Standard |
| 게시일 | 2026-10-12 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200688544/display-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Display Silicon Architecture team is looking for a firmware engineer to work on the next generation of displays. Join us in crafting solutions the world doesn't know of yet. To be successful, you should be able to thrive in a dynamic, agile, multi-disciplinary, and hands-on environment that values engineering excellence, creativity, and innovation.

##### Description

This role requires a strong embedded firmware development background and the ability to collaborate cross-functionally. You will work with display firmware and silicon architects, electrical engineers, pixel pipeline, software and security architects and external vendors to develop display configurations, firmware and productize with emphasis on top-notch quality.

##### Responsibilities

- Develop and tune highly efficient firmware and custom display silicon configurations - optimized for performance, power, memory footprint, and latency - based on requirements from internal and external teams
- Develop scripts and automation to integrate, test, validate, and release firmware builds
- Debug and troubleshoot issues to identify the root cause, and create detailed reports or presentations to share with stakeholders

##### Minimum Qualifications

- Bachelor's degree in EE/CS/CSE with a minimum of 3 years of professional experience
- Experience developing firmware/software in C/C++ for ARM or similar embedded processors
- Experience with hardware bring up, configuration and debug, low level firmware or driver development and expertise with associated tools and methodologies
- Experience with interprocessor communication, interrupts, memory management, integrating peripherals or non-volatile memory (NOR, NAND Flash)
- Experience with various industry standard communication protocols such as I2C, SPI, UART, USB, etc.

##### Preferred Qualifications

- Master's in EE/CS/CSE
- Solid understanding of Python or other scripting languages
- Experience with Git (or similar) client source code repository operations and work flows
- Good knowledge of Test Driven Firmware Development Methodology with continuous integration and releases
- Good knowledge of Display Technologies
- Good understanding of MATLAB or similar tools
- Experience with implementation of image processing and pixel manipulation algorithms is a plus
- Strong sense of responsibility and ownership, with a proven ability to drive technical solutions with good written and verbal communication skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,334 and $225,300 annualized, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.39 Early Career - 5G/4G Physical Layer Firmware Verification and Integration Engineer (m/f/d)

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Early Career - 5G/4G Physical Layer Firmware Verification and Integration Engineer (m/f/d) |
| 팀/조직 | Hardware |
| 근무지 | Munich, Germany |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-16 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200684164/early-career-5g-4g-physical-layer-firmware-verification-and-integration-engineer-m-f-d |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other’s ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. It’s the diversity of our people and their thinking that inspires the innovation that runs through everything we do. When we bring everybody in, we can do the best work of our lives. Here, you’ll do more than join something — you’ll add something.

##### Description

Join Apple's innovative team where you will contribute to the development and verification of cutting-edge wireless technologies. We are seeking a highly skilled Firmware Verification and Integration Engineer to play a critical role in ensuring the quality and performance of our 4G/5G firmware. You will be a key member of a cross-functional team, collaborating with component validation, integration, protocol test, firmware development, and system engineering teams.

##### Responsibilities

- Designing and developing robust validation frameworks and comprehensive test cases for 4G/5G firmware.
- Implementing and maintaining test automation for 4G/5G User Equipment (UEs), test simulators, and carrier OTA drops.
- Verifying critical protocol, signal processing, and numerical algorithms, ensuring performance within stringent time, latency, and energy budgets.
- Debugging and analyzing issues identified during testing, working closely with firmware development and systems design teams to drive resolution.
- Evaluating and implementing advanced tools for building, formal verification, and testing processes.

##### Minimum Qualifications

- Expertise in 4G/5G 3GPP physical layer and protocol stack procedures and configurations.
- Experience in the Modem system test plan and feature release planning for 4G/5G functional and performance scenarios.
- Good understanding of 4G/5G signaling and physical layer test equipment, including their automation interfaces.
- Great analytical and debugging skills, with the ability to diagnose complex issues and collaborate effectively with development/design teams for resolution.
- Some proficiency with source code control tools.
- Fluent English language skills are required for this position.

##### Preferred Qualifications

- Bachelor’s, Master’s, or higher degree in Electrical and/or Communication Engineering and/or Computer Science, or similar, paired with some industry work experience (either through internships or full-time work experience).
- The ability to quickly adapt and learn new architectures and frameworks is beneficial.
- Familiarity with AI/ML tools and techniques for test optimization, data analysis, or complex system verification.
- Experience with network emulators, silicon prototyping, emulation systems, and virtual platforms would be a plus
- Proficiency in automation tools and scripting languages (e.g., Python, C/C++, Java) is beneficial.
- Apple is an Equal Opportunity Employer that is committed to inclusion and diversity. We also take affirmative action to offer employment and advancement opportunities to all applicants, including minorities, women, protected veterans, and individuals with disabilities. Apple will not discriminate or retaliate against applicants who inquire about, disclose, or discuss their compensation or that of other applicants.

### 3.40 Embedded 5G/4G Cellular Physical Layer Data Path Signal Processing Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded 5G/4G Cellular Physical Layer Data Path Signal Processing Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | San Diego, United States; Sunnyvale, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-04 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697751-3543/embedded-5g-4g-cellular-physical-layer-data-path-signal-processing-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other’s ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. It’s the diversity of our people and their thinking that inspires the innovation that runs through everything we do. When we bring everybody in, we can do the best work of our lives. Here, you’ll do more than join something — you’ll add something. 

As a Wireless Embedded Physical Layer Data Path Signal Processing Firmware Engineer on this team, you will be at the center of the embedded 4G/5G/6G multimode cellular firmware effort within a silicon design group responsible for crafting and productizing powerful cellular SoCs. This position requires someone comfortable with all aspects of embedded software development, has experience writing firmware, which is tightly coupled to hardware, is not afraid to debate ideas openly, and is flexible enough to shift on constantly evolving requirements.

##### Description

In this role, you will implement cellular physical layer algorithms on digital and vector signal processors with tight time, latency, memory, and energy budgets, interfacing with specialized cellular ASIC hardware. With a strong understanding of hardware programming, you will develop firmware for 3GPP channels and procedures such as PDCCH, PDSCH, PBCH, PUCCH, PUSCH, PRACH, and UL/DL HARQ. With a background in linear algebra and signal processing, you may also implement algorithms for channel estimation, channel state feedback, interference cancellation, cell search and measurement, and beam measurement.

##### Responsibilities

- Work with systems engineers to refine signal processing algorithms for efficient firmware and hardware execution
- Specify, design, and implement the firmware architecture for superior power, performance, and cost
- Analyze, refine, and implement fixed-point firmware, and validate bit-exactness against the algorithmic reference
- Assist in developing pre-silicon emulation systems and virtual platforms, and use them for verification
- Evaluate and implement new tools for build, formal verification, and test
- Define methodologies and standard processes

##### Minimum Qualifications

- Minimum requirement of a bachelors degree.
- Experience either with implementing digital signal processing algorithms using special purpose digital/vector signal processing HW -OR- wireless physical layer channels by interfacing to special purpose hardware.
- Deep understanding of software engineering principles, and core computer science fundamentals.
- Fundamental facility with C and C++, compilers, build and source code control tools.
- Experience with silicon prototyping, emulation systems, and virtual platforms.
- Solid understanding of computer architecture with particular emphasis on the HW/SW interfaces of high-speed communication subsystems.
- Some scripting experience (Python) for developing automation tooling

##### Preferred Qualifications

- Understanding of 3GPP cellular standards (4G/5G physical layer aspects).
- Familiarity with digital/wireless communications.
- Significant experience with memory constrained Real Time Operating Systems (RTOS) and concurrent programming.
- Familiarity with machine learning (ML) concepts and generative AI

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $122,700 and $214,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.41 Embedded Engineer for the Silicon validation team

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Engineer for the Silicon validation team |
| 팀/조직 | Hardware |
| 근무지 | Haifa, Israel; Herzliya, Israel |
| 경력 요건 | 본문에 연차 명시 없음 |
| 게시일 | 2026-11-12 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694733-1451/embedded-engineer-for-the-silicon-validation-team |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Would you like to work on SW that runs on every Apple phone, pad, and Mac computer in the world? Join our team of experienced SW engineers and debuggers in validating Apple's world class silicon. In this highly visible role you will be writing functional validation SW for the CPUs, caches, and memory subsystem of our SoCs, with the aim of identifying logic design and circuit bugs. You will be a SW developer for a system validation tool used widely across Apple's Silicon Engineering group, and will collaborate with SoC design and product engineering teams to debug and drive silicon issues to root-cause.

##### Description

Work with designers and architects to understand the functionality of various blocks in the SoC 
Create validation test plans, ensuring all key features are covered
Develop SW workloads to validate various CPU and memory subsystem features - Integration of these workloads into an existing system validation tool
Make enhancements to the tool's SW framework to support new CPU architectures
Drive the bring-up and execution of our validation SW in pre-silicon (FPGAs) and post-silicon (development boards)
Debug workload failures using a variety of tools and hooks
Release and distribute our system validation SW to cross-functional teams across Apple

##### Minimum Qualifications

- Experienced C and assembly programmer.
- Experience with scripting languages such as Python, Perl, or Tcl
- Knowledge of software tool chains including including compilers, assemblers, and source control tools
- Experience with GenAI tools (like Claude code)
- Ability to work well in a team, but to be responsible and self-driven
- Strong understanding of micro-processor architecture - a plus
- Good knowledge of ARM or another CPU instruction set architecture - a plus
- Familiarity with memory technologies and power management - a plus
- Background in silicon bring-up and debug experience - a plus

##### Preferred Qualifications

A minimum of a BS degree and a minimum of 3 years of relevant industry experience in silicon validation software engineering or related field.

### 3.42 Embedded Engineer for the Silicon validation team

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Engineer for the Silicon validation team |
| 팀/조직 | Hardware |
| 근무지 | Haifa, Israel; Herzliya, Israel |
| 경력 요건 | 3+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments |
| 게시일 | 2026-09-29 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200686347-1451/embedded-engineer-for-the-silicon-validation-team |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you driven by the thrill of solving unprecedented challenges and redefining what's possible at the very foundation of computing? At Apple, you won't just contribute; you'll innovate, impacting over 1.8 billion devices and delighting millions globally. This is your chance to gain an insider's perspective on how we craft groundbreaking products by ensuring the integrity of our cutting-edge silicon.

##### Description

We're seeking a passionate and skilled Embedded Firmware Engineer to play a pivotal role in delivering the next generation of Apple silicon. In this highly visible position, you'll be at the intersection of hardware and software, collaborating closely with logic designers to deeply understand system-level operations and performance requirements for hardware validation.  In this role, you will develop critical low-level embedded firmware specifically designed to validate hardware functionality, ensure conformance, and drive performance during the bring-up and testing phases of new silicon. This involves designing, developing, and integrating complex drivers, diagnostic tests, and infrastructure essential for SoC bring-up, post-silicon validation, and debugging activities. Ultimately, you'll lead hands-on firmware development, system-level validation, and problem-solving at the hardware-software interface in a dynamic, collaborative environment, with your work directly enabling the successful launch of future Apple products by ensuring our silicon meets the highest standards.

##### Minimum Qualifications

- 3+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments
- Strong proficiency in C, with a deep understanding of hardware-software interaction
- Hands-on expertise with Hardware-Software integrations, particularly for silicon validation and bring-up
- Exceptional debugging skills at the firmware and hardware level
- Bachelor's or Master's degree in Electrical Engineering, Computer Engineering, or equivalent practical experience

##### Preferred Qualifications

- Experience with pre-silicon and post-silicon validation methodologies
- Familiarity with CPU architectures (e.g., ARM) and low-level system programming
- Direct experience with System-on-Chip (SoC) development or validation

### 3.43 Embedded FW Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded FW Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Herzliya, Israel |
| 경력 요건 | At least 5 years of embedded software/firmware design and implementation |
| 게시일 | 2026-07-19 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200611225/embedded-fw-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

In this role, you will join a team of embedded/FW engineers focusing on system management, power, and thermal problems, working on most of Apple’s products. You’ll collaborate with various teams around the world (mainly in the US) from different disciplines and organizations (architects, HW engineers, chip designers, SW engineers, etc.). You’ll play a key role in bringing up FW in Apple’s SoCs as well as develop features for upcoming products. This role requires excellent interpersonal and collaboration skills, the ability to solve and debug complex problems, and to push forward significant projects to completion.

##### Description

Are you a big-picture thinker who loves setting ambitious goals? 
Do you have a passion for understanding how each line of code affects all the others? Your dedication to cross-disciplinary collaboration will help develop groundbreaking technologies, such as iOS, macOS, watchOS, and tvOS. 
By crafting these distinct, holistic user experiences, you’ll continue to uphold and advance the excellence people expect from Apple devices.   The job requires design and implement firmware for different processors in Apple’s next-generation chips.
Work closely with hardware and system teams to accomplish software/hardware integration
Actively participate in the bringup of new products (might require international travel).
Debug complex system-wide issues
The people who work here have reinvented and defined entire industries with our products and services. The same passion for innovation also applies to our practices — strengthening our commitment to leave the world better than we found it. You should join us if you want to help deliver the next amazing Apple product.

##### Minimum Qualifications

- At least 5 years of embedded software/firmware design and implementation
- Experience and proficiency in C
- Significant experience in writing low-level drivers for hardware.
- We’re looking for someone who is creative, critical thinking, and has proven troubleshooting skills.
- You should be highly professional, with the ability to deliver proven work on tight schedules, have excellent collaborative skills, and the ability to work closely with Silicon design and HW design engineers
- Self-driven and independent that can push forward projects

##### Preferred Qualifications

Bachelor’s degree or equivalent experience in Computer Engineering or Computer Science or a related field.

### 3.44 Embedded Firmware Engineer - Image Signal Processor (ISP)

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Firmware Engineer - Image Signal Processor (ISP) |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States; San Diego, United States |
| 경력 요건 | 3+ years of experience developing multi-threaded software within embedded RTOS environments |
| 고용형태 | Standard |
| 게시일 | 2026-10-23 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200691079-0836/embedded-firmware-engineer-image-signal-processor-isp |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's ISP team is seeking an exceptional Embedded Firmware Engineer to drive pioneering camera technologies for Apple products. Y ou will work on core camera and ISP technologies, including Apple's custom image signal processing pipeline and hardware components. In this role, you will help define how Apple develops, tests, and manufactures its products. Our team
fosters an environment of product innovation, rapid iteration, and collaboration across multiple functions while providing meaningful autonomy to deliver impactful work.

##### Description

This is a highly cross-functional product development role where you will partner closely with silicon design, silicon validation, and machine learning algorithm teams. The work spans the full product lifecycle from pre-silicon emulation through silicon bring-up and production. The environment is fast-paced and multifaceted, requiring initiative, technical curiosity , and comfort navigating ambiguity .

##### Responsibilities

- Develop low-level ISP firmware for sophisticated image processing pipelines running on Apple's latest system-on-chip designs.
- Drive ISP hardware validation, feature bring-up, and camera software stack integration on emulators during pre-silicon development and on silicon during initial bring-up.
- Identify and resolve system performance challenges including power consumption, memory utilization, latency , and timing jitter.
- Collaborate with silicon designers to debug hardware-firmware interactions and contribute to architecture decisions that shape future camera capabilities.

##### Minimum Qualifications

- BS or MS in Computer Science, Electrical Engineering, or a related field
- 3+ years of experience developing multi-threaded software within embedded RTOS environments
- Strong proficiency in C and C++

##### Preferred Qualifications

- 5+ years of embedded firmware development experience
- Experience with camera pipelines, image signal processors, or video processing systems
- Track record of bringing up firmware on new silicon or hardware platforms, Familiarity with pre-silicon development
- environments including emulators and FPGA prototypes
- Experience with firmware performance tuning, memory optimization, and power management
- Proficiency with AI-assisted development tools and workflows
- Understanding of low-level hardware interfaces and register-level programming
- Ability to debug complex systems using hardware and software tools
- Strong communication skills and ability to work effectively across teams

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.45 Embedded Firmware Verification Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Firmware Verification Engineer |
| 팀/조직 | Hardware |
| 근무지 | San Diego, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-24 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200684253/embedded-firmware-verification-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you have a passion for invention and self-challenge? Do you thrive on pushing the limits of what’s considered feasible? As part of our Battery Engineering group, you’ll help craft creative battery solutions that deliver more energy in smaller spaces than ever before.

##### Description

In this role, you will work with multi-functional teams to architect, implement, and maintain a verification system to support testing of complex firmware/software. You'll help us innovate new battery technologies that continually outperforms the previous iterations. By collaborating with other product development groups across Apple, you’ll push the industry boundaries of what batteries can do and improve the product experience for our customers across the world.

##### Responsibilities

- Write clean, easy to understand, robust, testable, reusable, and sustainable code tailored for embedded test systems.
- Develop and maintain various automated engineering tools used to debug, analyze, and test embedded products.
- Work with project leaders to define assignments, schedules, quality expectations, and other project criteria.
- Present results and recommendations.
- Quickly debug and effectively close out system issues related to the product firmware, software, and systems.

##### Minimum Qualifications

- Experience programming in C and Python.
- Experience working with micro-controllers.
- Experience with development tools such as JTAG, SWD, oscilloscopes, or logic analyzers.

##### Preferred Qualifications

- BS degree and 3+ years relevant industry experience.
- Experience designing, developing, or maintaining test suits using Pytest or other framework.
- Experience setting up, integrating, or maintaining continuous integration and deployment pipelines using tools such as Jenkins.
- Experience in low-pin-count communication buses such as I2C, UART, SPI.
- RTOS experience.
- Understanding of ARM architecture.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $214,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.46 Embedded Machine Learning Engineer, Wireless Technologies & Ecosystems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Machine Learning Engineer, Wireless Technologies & Ecosystems |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | Bachelor’s degree (3+ years experience) or Master’s degree (2+ year experience) in CS, EE, or a related technical field |
| 고용형태 | Standard |
| 게시일 | 2026-12-04 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200626983/embedded-machine-learning-engineer-wireless-technologies-ecosystems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join Apple's innovative iOS Robotics team within Wireless Technologies and Ecosystems (WTE). We're expanding the DockKit Framework's focus on accessories, algorithms, and user experiences to make iOS a leading platform for Perception Algorithm development. As an Embedded Machine Learning Engineer, you'll deploy efficient, low-power ML models directly onto embedded hardware, driving advanced, on-device intelligent experiences for millions of users in robotics and intelligent systems.

##### Description

This role offers a unique opportunity to innovate at the intersection of AI and embedded hardware. You will transform advanced ML algorithms into highly optimized, power-efficient code for custom silicon and microcontrollers in Apple products, specifically for robotics. You'll tackle complex challenges like memory constraints, computational budgets, and real-time performance, ensuring ML models deliver exceptional user experiences while adhering to Apple’s privacy and power efficiency standards.

##### Responsibilities

- Design and implement efficient ML inference pipelines on resource-constrained embedded hardware.
- Optimize neural network models (e.g., quantization, pruning) for performance, memory, and power on edge devices.
- Develop and integrate robust C/C++ low-level software for deploying ML models on microcontrollers, DSPs, and ML accelerators.
- Analyze and debug performance bottlenecks and power consumption across the hardware/software stack for ML workloads.
- Collaborate with ML researchers, hardware engineers, and platform teams to deliver high-quality, power-efficient edge AI solutions.
- Evaluate and recommend embedded platforms, toolchains, and ML frameworks for on-device intelligence applications.

##### Minimum Qualifications

- Bachelor’s degree (3+ years experience) or Master’s degree (2+ year experience) in CS, EE, or a related technical field.
- Familiar in C/C++ for embedded systems development, including RTOS, microcontrollers, and low-level hardware interactions.
- Proven ability to optimize and deploy ML models for resource-constrained edge devices using techniques like - quantization/pruning and frameworks (e.g., TensorFlow Lite, ONNX Runtime, Core ML).
- Strong analytical and debugging skills to resolve performance bottlenecks across hardware, firmware, and ML inference.

##### Preferred Qualifications

- Experience with ML inference hardware acceleration (DSPs, NPUs, ASICs).Familiarity with diverse neural network architectures and training methodologies for efficient edge deployment.
- Knowledge of computer vision, NLP, or audio processing in an embedded/robotics context.
- Experience with embedded Linux or other RTOS in a production environment.
- Contributions to open-source embedded ML projects or relevant publications.
- Proficiency with Python for automation and data analysis.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.47 Embedded Platform Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Platform Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Herzliya, Israel |
| 경력 요건 | 본문에 연차 명시 없음 |
| 게시일 | 2026-07-15 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200672340/embedded-platform-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you a big-picture thinker who loves setting ambitious goals?. 
Do you have a passion for understanding how each line of code affects all the others?. 

The Core Platform organization of the CoreOS group is committed to building fully integrated operating systems that combine hardware, software, and apps into a single Apple experience. Your dedication to cross-disciplinary collaboration will help develop groundbreaking technologies, such as iOS, watchOS, and tvOS. By crafting these distinct, holistic user experiences, you’ll continue to uphold and advance the excellence people expect from Apple devices. The Embedded Platform Team within Apple's CoreOS organization is looking for a talented embedded software engineer to help with pre-silicon simulation, early silicon support and development of the boot-loader, device drivers and platform software for future generations of iOS devices. Working on a core technology, you have the opportunity to make a major impact in the way that Apple develops and ships iOS products. 
Our environment fosters product innovation, rapid product iteration, and a liberating amount of autonomy. Weʼre looking for detail-oriented engineers with exceptional problem-solving skills and a passion for quality who want to define and build future iOS systems.

##### Description

You will play a central role in building the support for iOS/watchOS/macOS/VisionOS system development ranging from the pre-silicon and early silicon phases, including involvement in specification review for new SoC’s, work with system simulation technologies, boot firmware, low-level device drivers, and new system bring up. You will work closely with internal and external teams to enable firmware development long before first hardware availability and will continue to work on system software until the product ships. The ideal candidate should be comfortable working on a large spectrum of issues ranging from hardware/silicon issues to overall system operation, performance and power management.

##### Minimum Qualifications

- A genuine passion for embedded development:
- Vast understanding on how computer system works , boots and executes code.
- Highly proficient in C/C++.
- Extensive knowledge of hardware platforms & processor architectures, previous exposure to hardware and processor. simulation, solid experience in hands-on development and troubleshooting of boot-loaders, and device drivers.
- Previous experience with JTAG and other debuggers.
- We’re looking for someone who is creative, critical thinking and has proven troubleshooting skills.
- You should be highly professional, with the ability to deliver proven work on tight schedules, have excellent collaborative skills and the ability to work closely with Silicon design and HW design engineers  local and abroad.
- Master’s (preferred) or Bachelor’s degree or equivalent experience in Computer Engineering or Computer Science or a related field.

##### Preferred Qualifications

Understanding of ARM and RISC-V assembly is a plus.

### 3.48 Embedded Real Time Critical Control Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Real Time Critical Control Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | San Diego, United States; Sunnyvale, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-04 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697761-3543/embedded-real-time-critical-control-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other’s ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. It’s the diversity of our people and their thinking that inspires the innovation that runs through everything we do. When we bring everybody in, we can do the best work of our lives. Here, you’ll do more than join something — you’ll add something. 

As an Embedded Firmware Engineer passionate about real time critical control on this team, you will be at the center of the embedded 5G/4G/multimode cellular firmware effort within a silicon design group responsible for crafting and productizing powerful cellular SoCs. This position requires someone comfortable with all aspects of embedded firm development, that thrives in a multifaceted multi-functional organization, is not afraid to debate ideas openly, and is flexible enough to shift on constantly evolving requirements.

##### Description

Design and implement algorithms using minimal memory and cycles with rigid real time deadlines. Use AI/ML as a tool for improved productivity and work on system architectures that implement algorithms using AI/ML principles.

##### Responsibilities

- Implement algorithms such as power gating, tracking loops, spec based physical layer procedures.
- Build validation framework for validation of implemented algorithms.
- Assist in the development of pre-silicon emulation systems/virtual platforms and use them for pre-silicon FW design and HW verification.
- Evaluate and implement powerful tools for build, formal verification and test.

##### Minimum Qualifications

- Minimum requirement of a bachelors degree.
- Understanding of design and implementation of bare metal control firmware which is highly optimized for cycles and memory.
- Understanding of the difference between design for a software platform and a highly constrained firmware environment.
- Understanding of leading feature delivery for a complete firmware/software life cycle.
- Understanding of architecting system level features.
- Fundamental facility with C and C++, compilers, build and source code control tools.
- Understanding of computer architecture with particular emphasis on the HW/SW interfaces of high-speed communication subsystems.
- Some mainstream OS application-level development and Python or Perl scripting experience.
- Foundational knowledge in Machine Learning and Deep Learning: ML algorithms and deep learning architectures (e.g., CNNs, RNNs, Transformers) -AND- using generative AI as a tool for design and implementation.

##### Preferred Qualifications

- Theoretical understanding of the implementation of AI/ML Algorithms: Knowledge of the mathematical foundations of various AI/ML algorithms and how to apply to parameter estimation algorithms -AND- understanding of HW architectures and programming models for how to target algorithms to AIML acceleration HW.
- Understanding of design for asymmetric multiprocessing solutions.
- Understanding of 5G and 4G 3GPP protocols.
- Some familiarity with wireless communications.
- Understanding of silicon prototyping, emulation systems, and virtual platforms.
- Understanding of memory constrained Real Time Operating Systems (RTOS) and concurrent programming.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $122,700 and $214,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.49 Embedded SW Engineer -  System & Firmware Diagnostics

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded SW Engineer -  System & Firmware Diagnostics |
| 팀/조직 | Hardware |
| 근무지 | Herzliya, Israel |
| 경력 요건 | 4 years of embedded software design and implementation |
| 게시일 | 2026-04-23 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200659630/embedded-sw-engineer-system-firmware-diagnostics |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

If you have the passion for understanding how your code affects real hardware, and the ambition to take part and influence large scale, groundbreaking projects, we have a role for you. 
The System & Firmware Diagnostics team is looking for an exceptional embedded software engineer to join our SoC bringup team in Israel. 
We work on all the forefront technologies with Apple SoC for our next generation products and have a major impart on the way Apple develops and manufactures its products. 
Our Environment fosters product innovation, rapid product iteration and a vibrating amount of autonomy.

Our team is responsible for SoC bringup for Apple’s internal UEFI software used across a wide range of Apple products. 
This software is key for Apple in manufacturing all our high quality and amazing products 

As a member of the team you will design and implement drivers and software on lower-layers for our UEFI environment, debug complex cross-functional issues and support the manufacturing process of our products. You will have deep and broad view into Apple SoCs and technologies, how we design test and manufacture our products. 
You will work closely with hardware, silicon and system teams in Israel and across the globe to accomplish software-hardware integration and participate in bringing up our software on new Apple products from pre-silicon phase to product release.

##### Description

Apple designs consumer electronics that have touched millions and changed Imagine what you could do here. 
At Apple, new insights have a way of becoming extraordinary products, services, and customer experiences very quickly. 
Bring passion and dedication to your job and there's no telling what you could accomplish. Dynamic, hard-working people and inspiring, innovative technologies are the norm here.
The people who work here have reinvented entire industries with all Apple products.

##### Minimum Qualifications

- 4 years of embedded software design and implementation.
- Excellent C programming skills.
- Significant experience in writing low-level drivers for hardware.
- Proficiency with debugging large, complex software.
- We’re looking for someone who is creative, critical thinking and has proven troubleshooting skills.
- You should be highly professional, with the ability to deliver confirmed work on tight schedules.
- Excellent collaborative skills and the ability to work closely with Silicon design and HW design engineers.
- Master or Bachelor’s degree or equivalent experience in Computer Engineering or Computer Science from a University is required.

##### Preferred Qualifications

Experience in ARM architecture, UEFI, PCIE, Wifi and BT is a big plus.

### 3.50 Embedded Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Software Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Shenzhen, China |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2025-10-28 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200615795/embedded-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you a big-picture thinker who loves setting ambitious goals? Do you have a passion for understanding how each line of code affects all the others? In the Core Operating Systems group we ensure the OS is inseparable from each device’s identity as a whole. We work on a core technology that is committed to building fully integrated operating systems which combines hardware, software, and apps into a single Apple experience. Your dedication to cross-disciplinary collaboration will help develop groundbreaking technologies, such as iOS, macOS, watchOS, tvOS and visionOS. By crafting these distinct and holistic user experiences, you’ll continue to uphold and advance the excellence people expect from Apple devices.

The CoreOS Asia team within Apple's CoreOS organization is looking for an extraordinary software engineer to work on state-of-the art technology, bring-up and triage of next generation Apple devices under rapid product iteration. In this role you will have the opportunity to make a major impact in the way that Apple develops and ships our products. We strive to create and foster a friendly environment that welcomes innovation and liberating amount of autonomy.

##### Description

-You will support product requirements for iPhone/iPad/Mac/Apple Watch/AppleTV/Apple Vision Pro - Bring-up, verification, and triage of new hardware platforms - Work cooperatively with other parts of Apple to diagnose and triage new product introduction (NPI) issues in factory.
-You will work with cross-functional teams and help delivering high quality software at fundamental layer of operating system including frameworks, daemons, drivers for both factory and consumers.
-You need to keep security and performance in mind, enabling key features while protecting privacy and preventing fraudulence.
-Working on technology you will have the opportunity to have a major impact on the implementation and quality of Apple's next generation products.
-Up to 10-20% travel.

##### Minimum Qualifications

- Bachelor’s/Master's degree or equivalent experience in computer science or a related field
- Highly proficient in C/C++ and object oriented programming
- Profound understanding on Operating System concept
- Experience with programming on embedded system
- Fluent in both oral and written English

##### Preferred Qualifications

- 5+ years' work experience as a system or embedded software engineer
- Experience with operating systems design and kernel/bootloader development
- Experience with platform bring-up or porting of operating systems
- Experience with writing embedded device drivers
- Experience with programing on cryptography
- Experience with coding on server client mode software with enhanced security
- Extensive knowledge of hardware platforms & processor architectures
- Proven creative, critical logical thinking and troubleshooting skills
- Highly self-motivated and capable of finishing tasks alone
- Strong communication and interpersonal skills
- Abilities to work in a fast paced environment
- Apple is an Equal Opportunity Employer that is committed to inclusion and diversity. We also take affirmative action to offer employment and advancement opportunities to all applicants, including minorities, women, protected veterans, and individuals with disabilities. Apple will not discriminate or retaliate against applicants who inquire about, disclose, or discuss their compensation or that of other applicants.

### 3.51 Embedded Software Engineer - Thermal Management

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Software Engineer - Thermal Management |
| 팀/조직 | Software and Services |
| 근무지 | San Diego, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-09 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200698588/embedded-software-engineer-thermal-management |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

What would it feel like to keep Apple products cool? Join the CoreOS Thermal Management team to find out! The Core OS Thermal Management Software Technologies group is looking for a hardworking software engineer to join the team designing and implementing thermal management control algorithms across all iOS, macOS, WatchOS and Apple TV products. Our environment fosters innovation and rapid product iteration within a creative solution space and the product of your work will have direct customer impact on the next generation of Apple products. If this describes you, we would love to hear from you! Our systems are ever more powerful and our industrial design requires our products to be controlled under extremely tight and state of the art thermal management. In this unique and highly visible role, working closely with system architecture teams, product design, system software, field diagnostics, and several other technology groups at Apple, you will develop and productize novel thermal management monitoring and control algorithms in embedded firmware and high level OS system software; seeking to invent a roadmap of scalable system thermal solutions with the amazing customer experience always in mind.

##### Description

Work cross-functionally with system architects, thermal product design and other system software engineers

Invent new thermal management algorithms under tight product physical enclosure constraints

Explore novel thermal management software solutions for concrete customer facing challenges

Design, implement and optimize system software and embedded firmware

Analyze telemetry and control loop responses

Demonstrate and explain cross functionally system thermal/power/performance trade-offs

Influence long term software design and specifications of future HW products to deliver a roadmap of innovative software solutions to very challenging system problems

##### Responsibilities

- Develop C/C++ firmware code under tight cycles and memory constraints
- Enable the necessary telemetry to develop the thermal control software
- Troubleshoot issues that arise during development and in the field
- Engage with cross-functional team members to drive design and implementation
- Contribute to the evolution of the thermal control design
- Develop tools to aid the day-to-day activities

##### Minimum Qualifications

- BS/MS in Computer Science, Electrical Engineering, Computer Engineering or equivalent experience in related field
- Fluent in C and C++

##### Preferred Qualifications

- Proven experience in writing complex system software and embedded firmware
- Passionate about designing effective algorithms, inspired by the analysis of big data
- Experience with Generative AI tools for coding and debugging
- Demonstrated innovative, critical thinking and troubleshooting skills
- Highly professional, with the ability to deliver solid work on tight schedules
- Excellent collaborative skills
- Outstanding written and verbal communication

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.52 Embedded Software Engineer, Audio & Media Technologies

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Software Engineer, Audio & Media Technologies |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2025-10-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200624275/embedded-software-engineer-audio-media-technologies |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other’s ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. Do you bring passion and dedication to your job? If so, we are looking for individuals like you. The Audio and Media Technologies Group (AMT) is at the center of audio, video and graphics support in Apple’s innovative products, including the AirPods, HomePod, Mac, iPhone, iPad, Apple Watch, Apple TV. 

AMT’s Audio team provides the audio foundation for various high profile features like Game Audio, Siri, FaceTime, media capture, playback and API’s for third party developers to enrich our platforms. The team is looking for talented engineers who are passionate about building audio features and products for millions of customers and care about overall user experience. You will revolutionize the audio experience for game and future audio technologies.

##### Description

We are looking for an audio enthusiast senior engineer with strong programming skills to work on upcoming Apple products. In this role, you will be responsible for design and development of audio drivers for new Apple products and maintaining existing drivers. If you are curious for new Apple products and dedicated for quality and timely delivery, this is a place for you. You will enjoy team collaboration and be able to push yourself to solve challenging problems. This role provides a perfect and balanced opportunity if you are interested in working close to hardware and love to write software. 

RESPONSIBILITIES INCLUDE: 
Design, develop and debug audio drivers and tools
Driver bringup for new platforms and audio peripherals 
Participate in audio hardware design reviews 
Create and maintain engineering documents

##### Minimum Qualifications

- Experience in software development, device bringup, debugging and testing
- Experience with kernel level programming, device drivers and/or firmware development
- Experience with bug triaging, regression testing and commercialization support
- Excellent programming skills with knowledge of C++, C or Objective-C
- Audio domain knowledge of ADC/DAC, amplifiers and I2S/TDM/SPI/SoundWire interfaces is a plus
- Good understanding of computer architecture
- BS in computer science or engineering (or equivalent experience)

##### Preferred Qualifications

- Cooperation in defining and updating team testing, processes, procedures
- Understanding of multi-core embedded HW System and RTOS

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.53 Embedded Software Infrastructure Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Software Infrastructure Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | Minimum of 3+ years of experience in software development or validation |
| 고용형태 | Standard |
| 게시일 | 2026-12-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697615/embedded-software-infrastructure-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you love crafting elegant solutions to highly sophisticated challenges? As part of our Silicon Technologies group, you’ll help design and manufacture our next-generation, high-performance, power-efficient processor, system-on-chip (SoC). You’ll ensure Apple products and services can seamlessly and efficiently handle the tasks that make them beloved by millions. Joining this group means you’ll be responsible for crafting and building the technology that fuels Apple’s devices. Together, we will enable our customers to do all the things they love with their devices!

At Apple, we go beyond the industry norm and demonstrate creativity in problem solving, ability to think dynamically and outside of standard convention, and adapt quickly to new technical areas. We promote innovation and new technology. The people who work here have reinvented and defined entire industries with the Mac, iPhone, iPad, Apple Watch, Vision, Apple TV, AirPods, HomePod and a multitude of groundbreaking Accessories. We have done the same with services, including iTunes, the App Store, Apple Music, and Apple Pay. The same passion for innovation that goes into our products also applies to our practices — strengthening our dedication to leave the world better than we found it. You should join us to help deliver the next amazing Apple product!

Joining Apple as an Embedded Software Engineer for SoC Factory Support, you will craft and implement embedded software for System on a Chip (SoC) bring up and test. You will write software for Apple silicon in a production boot loader environment. You will work closely with the Product Engineering teams to bring up new silicon on device and ensure the SoC quality when manufactured.

##### Description

- Design and implementation of firmware for SoC bring up, validation, and test. 
- Identify, analyze and root-cause SoC failures in the factory.
- Enhance and maintain the development and debug environments, tools and methodologies. 
- Support of functional test environment for device characterization, failure analysis, and mass production. 
- Generate post-silicon directed diagnostic and stress test cases and debugging failure cases using multiple HW and low level SW platforms. 
- Use of soft skills and data driven approach to effectively collaborate and participate in multi-team discussions and decision-making.

##### Minimum Qualifications

- Bachelor's degree in electrical engineering, computer engineering, or related field.
- Minimum of 3+ years of experience in software development or validation.

##### Preferred Qualifications

- Embedded software experience, including debugging and characterization
- Experience with embedded C programming
- Experience on SoC silicon bring up/power up
- Experience with problem solving and delivery of high volume and high quality SW
- Experience debugging boot loader is a plus
- Experience using laboratory equipment (e.g., logic analyzer, digital oscilloscope) is a plus
- Strong communication skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.54 Embedded Systems Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Systems Engineer |
| 팀/조직 | Hardware, Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS or equivalent experience in CS/CE/EE or related fields plus 4yrs experience |
| 고용형태 | Standard |
| 게시일 | 2026-11-13 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694977/embedded-systems-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you love poking around and reverse engineering hardware and software products? 

We are looking for talented, team oriented software, firmware and embedded systems engineers to work cross-functionally to analyze system level issues, debug and ship the next generation of Apple products. We need problem solvers with excellent written and verbal communication skills, both one-on-one and in group settings. Our products include the next generations of all Apple hardware products including iPhone, iPad, and Mac. Join us as we continually push the envelope to create the future of personal computing for Apple’s customers.

##### Description

We work on products from the initial system bring-up phase, through all of the pre-production factory build phases, through when they “ramp” and afterward during early field return periods, participating in every phase of the development life cycle. Join our team and make a huge impact on the quality, performance, and successful shipment of future iPhones, iPads, and Macs!

##### Responsibilities

You will be responsible for hands-on failure analysis and debugging to find the “root cause” of system hardware or software problems & develop various tools used company-wide to enable this work. You will typically be the broader system team’s software & firmware expert on the ground during factory build phases, resolving issues ranging from low-level firmware and silicon bring-up all the way through to MacOS, iOS and iPadOS. You’ll be asked to provide leadership resolving open-ended problems that sit at the boundary between hardware, silicon, and software.

##### Minimum Qualifications

- BS or equivalent experience in CS/CE/EE or related fields plus 4yrs experience
- Experience in embedded software development using version control and modern software development practices.
- Experience with software failure analysis using standard debugging tools.
- Proficient in use of JTAG software debug tools and symbol level debug environments (gdb/lldb/Trace32).
- Comfortable with programming in low level languages like C (memory & pointer management).
- Comfortable with programming in scripting languages (Python, Lua, Perl, Tcl, or similar).
- Persistence to drive towards solutions of sophisticated problems across multiple teams and domains.
- Embedded systems knowledge: Boot-up processes, OS/RTOS concepts, boot-loaders, OS drivers.

##### Preferred Qualifications

- MS or equivalent experience in CS/CE/EE or related fields plus 4yrs + experience
- Hands-on experience with board bring-up & debugging of hardware system problems such as unexpected resets, system hangs, and others.
- Experience building and debugging code with embedded OS tools & environments (such as iOS/Android/QNX).
- Driver development experience on HW interfaces: UART, USB, I2C, SPI, SPMI.
- Experience with assembly language programming.
- Familiarity with ARM or other embedded SoCs.
- Basic web tools and web development skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.55 Firmware Bluetooth Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Firmware Bluetooth Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Haifa, Israel |
| 경력 요건 | 5+ years of real-time embedded software development experience (design and implementation) |
| 게시일 | 2026-12-04 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697816/firmware-bluetooth-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The people here at Apple don’t just build products — they craft the kind of wonder that’s revolutionised entire industries.  It’s the diversity of those people and their ideas that inspires the innovation that runs through everything we do, from amazing technology to industry-leading environmental efforts.   Join Apple, and help us leave the world better than we found it.  In this role, you will be responsible to design, developing, and implementing sophisticated FW modules for embedded systems.

##### Description

Your responsibilities are likely to include:  Take part in sophisticated FW design sessions (detailed designs involving System understanding)  Lead coding of sophisticated FW modules  Debug complicated (system-wide) bugs. Lead HW-SW integrations. Apple is an equal opportunity employer that is committed to inclusion and diversity.  We also take affirmative action to offer employment and advancement opportunities to all applicants.  Apple is committed to working with and providing reasonable accommodation to applicants with physical and mental disabilities.

##### Minimum Qualifications

- Minimum Qualifications
- 5+ years of real-time embedded software development experience (design and implementation).
- Coding skills in C.
- Self-motivated and proactive with shown creative thinking capabilities.
- Excellent verbal and written communication skills.
- Ability to lead tasks, prioritize work accordingly, and meet deadlines.
- Experience in firmware systems developed to work closely with the underlying SoC .
- B.Sc/ M.Sc in EE/CS/CE.

##### Preferred Qualifications

- Experience in wireless MAC layer implementation.
- Experience with GenAI code analysis and code generation.

### 3.56 Firmware Embedded - MSP

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Firmware Embedded - MSP |
| 팀/조직 | Software and Services |
| 근무지 | Herzliya, Israel |
| 경력 요건 | 본문에 연차 명시 없음 |
| 게시일 | 2026-11-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694473/firmware-embedded-msp |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Our team is looking for an FW engineer to design, develop, and implement complex SW modules for the Apple production line. The integration will require cooperation with other teams and vendors abroad. You’ll be part of a team developing complex and versatile hardware/software integrated solutions for mission-critical tasks in future Apple products. 
Are you a big-picture thinker who loves setting ambitious goals?
Do you have a passion for understanding how each line of code affects all the others? 
Your dedication to cross-disciplinary collaboration will help develop groundbreaking technologies like iOS, macOS, watchOS, and tvOS. By crafting these distinct, holistic user experiences, you’ll continue to uphold and advance the excellence people expect from Apple devices.

##### Description

Take part in SW design sessions (detailed designs involving system understanding), provide HLD and LLD documentation of central SW modules, participate in the coding of complex SW modules, debug complicated (system-wide) bugs, and lead HW-SW integrations.

##### Minimum Qualifications

BS in Computer Science / Electrical Engineering / Computer Engineering or equivalent experience

##### Preferred Qualifications

- Low-level embedded software/firmware development and firmware architecture - Advantage
- Experience and proficiency in C++ development
- Exceptional problem-solving and debugging skills
- Independent, highly motivated, with good interpersonal skills

### 3.57 Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | 6+ years of professional experience in firmware and device driver development |
| 고용형태 | Standard |
| 게시일 | 2026-07-15 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200671374/firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Apple Beats team is seeking a highly motivated Firmware Engineer with a strong foundation in engineering principles and a deep passion for new technologies. In this role, you will be at the forefront of researching, developing, and innovating solutions for the next generation of Apple audio products. You will play a critical role in the product development lifecycle, turning early concepts into fully realized, world-class audio devices. This role requires an energetic individual who thrives in a fast-paced, rapid-development environment and is ready to innovate.

##### Description

The Firmware Engineer will be part of a team that architect, design, develop, and maintain hardware and software systems for audio products. This engineer will also perform characterization, test and validation of each design; analyze results and create reports/presentations when needed.

##### Responsibilities

- System Integration & Delivery: Driving overall system delivery and ensuring all components integrate successfully on schedule.
- Hardware Bring-Up: Taking ownership of initial hardware bring-up. When receiving new hardware for the first time, you will read schematics, validate board designs, and methodically test different chips and components to ensure they are functioning and communicating correctly.
- Cross-Functional Coordination: Coordinating seamlessly across numerous engineering teams to align hardware and software efforts.
- Software Development: Executing software feature design, development, and rapid prototyping.
- Testing & Validation: Performing characterization, testing, and validation of each design. You will analyze test results and create detailed reports or presentations to share with stakeholders.

##### Minimum Qualifications

- BS in Electrical Engineering (EE), Computer Engineering (CE), Computer Science (CS), or an equivalent field with a strong software focus.
- 6+ years of professional experience in firmware and device driver development.
- Strong, demonstrable coding skills with a heavy emphasis on C
- Extensive experience in hardware bring-up, reading schematics, and debugging chip-level functionality on new hardware builds.
- Proven experience in software feature design, development, and rapid prototyping.
- Hands-on experience with standard bus interfaces (I2C, SPI, UART, USB).
- Familiarity with compilers and toolchains targeting ARM Cortex-M/R/A architectures.

##### Preferred Qualifications

- MS in Electrical Engineering (EE), Computer Engineering (CE), or equivalent.
- A genuine, deep-seated passion for innovation and embedded systems development.
- Familiarity with Bluetooth (BT) and Bluetooth Low Energy (BLE) technologies and protocols is a strong plus.
- Experience with C++ is a nice-to-have.
- Excellent interpersonal and communication skills, with the ability to collaborate effectively with multiple cross-functional groups under minimal supervision.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.58 Firmware Engineer - Instrument Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Firmware Engineer - Instrument Engineering |
| 팀/조직 | Hardware |
| 근무지 | Madrid Metro, Spain |
| 경력 요건 | BS Degree in Telecommunications/Electrical Engineering or similar degree with at least 2 years work experience |
| 고용형태 | Standard |
| 게시일 | 2026-11-10 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694039/firmware-engineer-instrument-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

This small team of extraordinary engineers designs and produces precision RF and Analog Test Equipment for use in calibrating and testing cellular, 5G, WiFi, BT, mmWave, UWB, NFC and other proprietary technology in millions of iPhones, iPads, Macs and Watches. All members of the team bring their own unique expertise to collectively take internal Apple products from concept to mass production. Each internal product is designed to Apple's exacting standards resulting in breathtaking test equipment that maintains the quality, accuracy and function of commercially available offerings.

##### Description

As a Firmware Engineer, you will work on the next generation wireless communication products. Our products are based on platforms that run RTOS, embedded Linux and bare metal firmware on ARM based processors.  You will work with other cross-functional team members such as RF system engineers, software engineers, DSP engineers, FPGA logic designers and hardware engineers to design and develop embedded software that is instrumental in creating products loved all over the globe.

##### Minimum Qualifications

- BS Degree in Telecommunications/Electrical Engineering or similar degree with at least 2 years work experience.
- Experience designing embedded firmware in C and C++ on ARM processors.
- Recent development experience in 4 or more of the following areas: Embedded Linux, RTOS, resource efficient firmware design, hardware driver development (e.g. CPU/FPGA Interface), macOS DriverKit, multi-core or multi-threaded software development.
- International travel of 10% is required.

##### Preferred Qualifications

- Passionate to learn and work in an agile environment
- Experience developing multithreaded firmware for real time applications
- Experience with hardware bringup, debug and basic lab instruments such as JTAG, Logic Analyser, Oscilloscope, Spectrum Analyser etc...
- Experience developing firmware for one or more of the following chip level interface standards is desirable: USB, SPI, I2C, UART, SDIO, PCIe, CAN.
- Experience with firmware development infrastructure - toolchains, compilers, debuggers, CI/CD, etc.
- Strong interpersonal skills.
- Familiarity with industry standards and best practices for code quality and maintainability

### 3.59 Firmware Engineer - Server BMC

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Firmware Engineer - Server BMC |
| 팀/조직 | Hardware |
| 근무지 | Austin, United States; Seattle, United States; Sunnyvale, United States |
| 경력 요건 | 7+ years of experience in embedded Linux development with strong C/C++ programming skills, plus scripting in Bash and Py |
| 고용형태 | Standard |
| 게시일 | 2026-10-20 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200690553-0157/firmware-engineer-server-bmc |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

We are seeking a curious and self-motivated BMC Firmware Engineer to join our team and contribute to the development of next-generation industry-standard server platforms. Our work focuses on improving the manageability and security of Apple data center systems. You will work alongside highly skilled engineers who are committed to engineering excellence, and your work will have a direct impact on the platforms we deliver.

##### Description

As a BMC Firmware Engineer, you will design, implement, test, and maintain BMC firmware features for server platforms. You will bring up BMC software on new hardware, work with ODM, OEM, and silicon vendor partners, and help ensure the firmware is robust against security threats. Your work will support strong infrastructure manageability, serviceability, and security.

##### Responsibilities

- Develop and maintain BMC firmware features, including services, APIs, and management interfaces (Redfish, IPMI).
- Design scalable, maintainable BMC software that supports new hardware through configuration. Upstream changes to the OpenBMC community where appropriate and maintain downstream patches across releases.
- Bring up BMC firmware on new hardware: kernel, drivers, device trees, and board support. Strong embedded firmware knowledge and hands on experience in embedded firmware to support BMCs on devices other than DCSCM module.
- Implement and debug low-level drivers and hardware interfaces in collaboration with hardware engineers.
- Debug issues across hardware, firmware, and software boundaries using serial console, JTAG, and bus analyzers.
- Support EVT, DVT, and PVT builds, and work with global ODM, OEM, and contract manufacturing partners to resolve issues.
- Contribute to firmware security: secure boot, firmware signing, vulnerability triage, and patching.
- Write unit tests for new features, and support system-level validation by reproducing and fixing defects.
- Write clear technical documentation and contribute to design discussions.
- Stay current on new vulnerabilities, attack methods, and security standards (NIST, FIPS).

##### Minimum Qualifications

- Bachelor’s degree in Engineering, Computer Science, Computer Engineering, or a related field, or equivalent practical experience.
- 7+ years of experience in embedded Linux development with strong C/C++ programming skills, plus scripting in Bash and Python.
- Hands-on experience with OpenBMC including IPMI, systemd and D-Bus services, Redfish, sensors and telemetry, and firmware update frameworks.
- Experience porting OpenBMC to new platforms, including build configuration, kernel and device tree changes, and platform-specific services.
- Experience integrating and scaling sensors in OpenBMC, with attention to service count, memory, and boot-time cost.
- Working knowledge of server platform interfaces such as I2C/I3C, SPI, PMBus, UART, GPIO, and Ethernet controllers.
- Experience taking firmware through product development stages, ideally EVT/DVT/PVT with ODM or OEM partners.

##### Preferred Qualifications

- Familiarity with PLDM and MCTP, and with PECI/APML.
- Experience with BMC security features such as secure or verified boot, firmware signing, root of trust, SPDM, and vulnerability management.
- Strong debugging and problem-solving skills across hardware, firmware, and software, with effective collaboration with vendor and hardware teams.
- Experience supporting BMC software on new hardware, including low-level debugging (JTAG, serial, oscilloscope, I2C analyzer).
- Exposure to EDKII/BIOS and platform enablement.
- Familiarity with RAS concepts (fault management, telemetry, recovery).
- Familiarity with cloud-scale operations and fleet management of BMC firmware.
- Ability to work in a fast-paced, dynamic, and sometimes ambiguous environment, and to identify and raise technical and schedule risks early.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.60 Firmware Security Researcher, SEAR

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Firmware Security Researcher, SEAR |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-20 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200696297/firmware-security-researcher-sear |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Embedded within Apple’s Security Engineering & Architecture organization, our team’s mission is to ensures secure runtime environments for our firmware, constrained, and isolated compute environments, so that we can protect sensitive user assets and prevent advanced attacks against our customers. We're looking for an outstanding Firmware Security Researcher to join our exceptional team whose focus is on securing the lowest level of our system to create secure and privacy preserving products that billions of users trust. 

As a Firmware Security Researcher, you will work with cutting edge technology alongside some of the most creative, passionate, hardworking engineers in the industry; collaborating with teams from software, hardware, user privacy, design, and more. Your influence will be felt throughout Apple's extraordinary products, including: the iPhone, Apple Vision Pro, Mac and Apple TV. Our team challenge and learn from each other to go beyond the norm to find new, innovative ways of solving problems and making our software, hardware, and customers safer. Not many jobs can offer all of these things. Security engineering jobs at Apple do, and much more.

##### Description

The role of a Firmware Security Researcher is as diverse as it is essential, you will lead research and analysis in identifying vulnerabilities and trends across our platforms, invent new defensive technologies to eliminate entire classes of issues, and drive the delivery of security mitigations in collaboration with our partner engineering teams. 

A typical day in the role may include: 

* Evaluating security-critical aspects of our products, from system architecture to code review, from product features definition to circuit layout 
* Providing security focused consultations to partner teams on new features and technologies 
* Developing intelligent automated tools for security analysis, verification, and regression defence 
* Identifying threats and driving the development of mitigations to prevent them 
* Challenging existing mitigation techniques through evaluation and proof of concept exploitation * reverse engineering exploits, if necessary 

This position may require some travel to other Apple sites and vendors.

##### Minimum Qualifications

- Familiarity with firmware and embedded system technologies
- Experience with secure programming and code auditing
- Knowledge of modern anti-exploitation mitigations and their effectiveness
- Background in firmware or systems programming, ideally in C, C++, or another systems programming language
- Excellent communication skills

##### Preferred Qualifications

- Ideas and enthusiasm for using AI to fundamentally change the field of security engineering
- Proficiency with threat modelling complex systems
- Background in software exploitation
- Familiarity with operating system internals, especially macOS, iOS, or other flavours of UNIX
- Experience with memory safe programming languages and/or techniques

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.61 Firmware Validation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Firmware Validation Engineer |
| 팀/조직 | Hardware |
| 근무지 | San Francisco Bay Area, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-05 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200693294/firmware-validation-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Would you like to join Apple’s growing wireless silicon development team? Our wireless SOC organization is responsible for all aspects of wireless silicon development with a particular emphasis on highly energy efficient design and new technologies that transform the user experience at the product level, all of which is driven by a world-class vertically integrated engineering team spanning RF/Analog architecture and design, Systems/PHY/MAC architecture and design, VLSI/RTL design and integration, Emulation, Design Verification, Test and Validation, and FW/SW engineering.

##### Description

In this highly visible role, you will be at the center of a silicon design group with a critical impact on getting functional wireless products to hundreds of millions of customers quickly.

Responsible for developing and executing firmware test cases for System on a Chip (SoC) in wireless application, you will work closely with the Software Engineering team ensuring the quality of their firmware for manufacturability and improved user experience.

##### Responsibilities

- Develop firmware test plans and implement test cases based on requirements from system and product teams.
- Automate test cases and develop test tools on various hardware platforms including development boards and products.
- Partner with development teams and multi-functional QA team to triage, diagnose, debug issues, and derive root-cause.
- Drive continuous improvement of firmware test coverage and firmware release quality.

##### Minimum Qualifications

Bachelor's degree.

##### Preferred Qualifications

- Highly motivated and passionate about SW/firmware testing.
- Proficiency in programming with python and C.
- Knowledgable with hardware/firmware development life cycle.
- Experienced with test bringup on FPGA and SoC silicon hardware.
- Exposure to CI process and familiar with automation test framework development and tools such as Jenkins.
- Experienced with various wireless technologies such as WiFi/Bluetooth/UWB and integration issues.
- Strong written and verbal communication skills.
- Able to work with test equipment (i.e., oscilloscope, logic analyzer).

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.62 HID Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | HID Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS in Computer Science, Engineering, or related field with 3+ years of relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-12-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697328/hid-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, innovation happens when people from diverse backgrounds come together to solve tough problems and push technology forward. Our team is a vibrant group of creative, driven, and passionate firmware engineers powering the next generation of Wireless Charging technology. We’re looking for bold thinkers who love working close to the metal—writing firmware for microcontrollers, rapidly prototyping new ideas, exploring cutting-edge technologies, and transforming concepts into world-class products.

This is your chance to sit at the heart of cross-functional collaboration, partnering with teams across Hardware, Algorithm, Software, Quality Engineering, and Product Design to bring Apple’s iconic experiences to life.

Ready to create what’s next? Come join us and make an impact on the future.

##### Description

As a Firmware Engineer on Apple’s Human Interface Devices (HID) Wireless Charging team, you’ll play a key role in developing embedded firmware for next-generation wireless charging interfaces.
- You’ll help bring up new microcontrollers, implement and influence wireless charging specifications, design reliable firmware, and troubleshoot complex system issues.
- You will help define how different parts of the system communicate and manage power, working closely with teams across Hardware, Software, Algorithms, and Quality.
- Your work will directly shape the performance, reliability, and user experience of Apple’s iconic products.

##### Minimum Qualifications

- BS in Computer Science, Engineering, or related field with 3+ years of relevant industry experience
- Proficient in C/C++ for bare-metal and RTOS-based firmware development
- Hands-on experience with microcontrollers, sensors, and communication protocols (UART, I2C, SPI, etc.)
- Strong grasp of software engineering best practices for reliable, maintainable firmware
- Experience leveraging AI-powered development tools to streamline daily workflows, accelerate coding and debugging, analyze architectural trade-offs, create test frameworks and improve overall code quality

##### Preferred Qualifications

- MS or PhD in Computer Science, Engineering, or related field
- Strong experience with wireless charging protocols (such as Qi2 MPP), 32-bit microcontrollers, and board bring-up/debug
- Hands-on experience with embedded compilers, linkers, and low-level startup routines for system bring-up
- Proficient in firmware architecture, debugging tools (JTAG, oscilloscope, logic analyzers), and low-level system troubleshooting
- Development experience on Unix/Linux/MacOS platforms
- Effective communicator with a track record of solving complex problems in cross-functional teams

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.63 Lab Systems Engineer, Silicon Bring-Up & Automation Platforms

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Lab Systems Engineer, Silicon Bring-Up & Automation Platforms |
| 팀/조직 | Hardware |
| 근무지 | San Francisco Bay Area, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-08-14 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200678014/lab-systems-engineer-silicon-bring-up-automation-platforms |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

In this highly visible role, you will bring up and validate new Apple Silicon at the bench while building the internal software platforms the broader hardware and lab organization relies on daily. At Apple, we work every day to craft products that enrich people’s lives and as part of an extremely dynamic, forward-thinking team, you’ll have the rare opportunity to build nuanced tools that help delight millions of Apple’s customers. If you love debugging silicon that has never run before, tackling challenges no one has solved yet, and automating tasks that span multiple continents, building the tools that make everyone else’s debug faster, this is the role for you.

##### Description

In this role, you will bring up and validate new Apple Silicon at the bench, debugging silicon that has never run before and tackling hardware issues as they surface in the lab. Alongside this hands-on validation work, you'll develop methods to improve and automate the collection, storage, processing, and visualization of silicon validation data from labs worldwide. You’ll build and deploy scalable data pipelines using scheduling systems and design infrastructure to support distributed validation across bare metal macOS, Docker, and Kubernetes environments.  You will also automate the setup of silicon validation environments and manage data migration across systems. A part of the role includes instrument tracking and network automation—integrating with lab hardware to configure devices, manage network environments, monitor instrument status, and collect validation data securely and at scale.   For efficient and insightful data analytics, you’ll build AI/ML based tools that accelerate data analysis and integrate with existing data analysis platforms. This includes tracking power utilization of lab equipment, identifying patterns in usage, and optimizing for future demand through predictive modeling.  This work involves close collaboration with hardware, software, and infrastructure teams to enable rapid data exploration, debug large-scale systems, and implement alerting mechanisms that enhance observability and transparency across automation workflows.

##### Responsibilities

- Execute bring-up of new SoCs and boards from first power-on through validation sign-off, register-level debug, protocol analysis, and root-causing issues across hardware, software, and test infrastructure
- Run validation test plans against design specs and triage failures at the bench with lab instrumentation (scopes, logic analyzers, power analyzers), collaborating with design teams to drive issues through to closure
- Build and maintain internal tools, dashboards, and automation that give hardware and lab engineers visibility into lab state, device health, and validation progress
- Develop shared instrumentation/automation libraries used across lab teams, and APIs/data pipelines that tie lab instrumentation and validation tooling into a coherent platform
- Apply AI-assisted development to lab tooling, including plugins, custom skills, and agentic workflows
- Deploy and operate the Kubernetes infrastructure these tools run on, working closely with hardware, software, and lab infrastructure teams to reduce manual toil and improve observability across bring-up and lab automation workflows

##### Minimum Qualifications

Bachelor’s degree required.

##### Preferred Qualifications

- BS in Electrical Engineering, Computer Engineering, or a related field with 3+ years of experience
- Strong Python fundamentals, proven ability to build production-quality internal tools, APIs, and services
- Proven collaborator across teams, with clarity, ownership, and timely communication
- Familiarity with databases (SQL/NoSQL), file systems, and object storage
- Direct experience with silicon bring-up or hardware validation, including register-level debug
- Experience with Docker and deploying/operating Kubernetes-based infrastructure for lab or validation services, CI/CD pipelines and version control systems
- Hands-on experience with lab/test instrumentation (scopes, logic analyzers, power analyzers) and instrument automation
- Experience automating network configuration and diagnostics for lab environments
- Experience maintaining shared internal instrumentation/automation libraries
- Experience with device/fleet monitoring systems (topology, MAC/port tracking, calibration tracking)
- Experience with AI-assisted development, plugins, custom skills/agents, or agentic workflows
- Experience developing, deploying, and maintaining applied ML or statistical modeling pipelines to analyze lab and system data at scale
- Experience implementing alerting and monitoring systems for workflow health and failure detection
- Prior experience publishing papers, posters, or other technical work in relevant conferences or venues

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.64 Mixed-Signal IP Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Mixed-Signal IP Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS degree in technical discipline with minimum 10 years of relevant experience |
| 고용형태 | Standard |
| 게시일 | 2025-10-31 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200629450/mixed-signal-ip-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, we work every single day to craft products that enrich people’s lives. Do you love working on challenges that no one has solved yet? Do you like changing the game? We have an opportunity for a results-oriented and extraordinarily hardworking FW Design Engineer. As a member of our multifaceted group, you will have the outstanding and great opportunity to craft upcoming products that will delight and encourage millions of Apple’s customers every single day.

##### Description

In this job you will be responsible to develop firmware in C to implement critical FW features for IPs inside SOC.

##### Responsibilities

- You will be required to understand IPs by reading their specifications.
- You will also be responsible to support post-silicon bringup, validation, performance characterization, system integration and debugging.

##### Minimum Qualifications

BS degree in technical discipline with minimum 10 years of relevant experience.

##### Preferred Qualifications

- Proven excellence in FW development using C and assembly language with ARM CPUs.
- Solid understanding of MCUs and ISR.
- Solid understanding of computer architecture.
- Experience with version control tools (git, Perforce) is a plus.
- Experience with real-time operation system is a plus.
- Understanding of mixed signal concepts is a plus.
- Familiarity with RTL or Verilog is a plus.
- Strong communication and presentation skills.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.65 Offensive Security Researcher - Embedded Security, SEAR

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Offensive Security Researcher - Embedded Security, SEAR |
| 팀/조직 | Software and Services |
| 근무지 | Zurich, Switzerland |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-10 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200699058/offensive-security-researcher-embedded-security-sear |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Security Engineering & Architecture organization is responsible for the end-to-end security of Apple products, which are in use on over 2 billion active devices around the world. That mission is at the heart of everything we do, and our team approaches it from the offensive side by finding and helping eliminate vulnerabilities across Apple's hardware and software ecosystem, before adversaries can exploit them.

You would be joining an extraordinary group of researchers who bring a range of backgrounds and perspectives to the work, and who are driven by curiosity, passion, and genuine engagement with what they do. If you think you can make a difference at this scale, join us in protecting all Apple users.

##### Description

We engage in various activities, including vulnerability research, binary exploitation, security tooling development, fuzzing, machine learning, and many more. By developing and harnessing state-of-the-art technologies, we amplify our impact on Apple's product security.

In this role, your primary focus will be on the trusted execution layers and embedded components of Apple platforms, including coprocessors and wireless chipsets. You will conduct offensive security research spanning their firmware, microkernels, isolation boundaries, and the interfaces they expose to the rest of the system. These components form the foundation of our security architecture: some safeguard the most sensitive assets and operations on our devices, while others are reachable over the air and represent some of the most exposed attack surfaces on our platforms. You will work in cross-functional teams alongside other researchers and engineering teams to identify and help eliminate vulnerabilities before they can be exploited. Knowledge of Apple operating systems such as iOS or macOS is a plus, but not required.

This job is for individuals with outstanding technical skills, grit, and a genuine passion for breaking systems, so we can build them stronger.

If this is you, we'd love to hear from you.

In-office roles in Paris, Cupertino, Zurich, and other locations. Remote considered for experienced candidates.

##### Minimum Qualifications

- Proven experience in vulnerability research targeting embedded and low-level components, such as trusted execution environments (TEEs), coprocessor firmware, or wireless chipsets and their protocol stacks
- Strong understanding of vulnerability classes and exploitation techniques relevant to these systems, such as memory corruption, race conditions, parsing or state-machine flaws, cryptographic and authentication weaknesses, and logic bugs, as well as how they can be leveraged to cross privilege and isolation boundaries
- Fluency in applying AI techniques and tools, such as LLMs and Machine Learning, to security research

##### Preferred Qualifications

- Knowledge of trusted execution environment (TEE) internals and inter-domain communication interfaces, as well as hardware-enforced isolation mechanisms
- Experience analyzing the security of coprocessors (e.g., Secure Enclave, DMA-capable peripherals, basebands), including their firmware, real-time operating systems, secure boot chains, and their communication interfaces with other processors
- Experience analyzing wireless technologies such as Wi-Fi, Bluetooth/BLE, Thread, NFC, or UWB, from chipset firmware and host-controller interfaces to over-the-air protocol behavior

### 3.66 PHY Firmware Design & Development Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | PHY Firmware Design & Development Engineer |
| 팀/조직 | Hardware, Software and Services |
| 근무지 | Israel, Israel; Herzliya, Israel |
| 경력 요건 | 5+ years of experience in low-level real-time/embedded programming and firmware architecture – mandatory |
| 게시일 | 2026-11-22 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200696454-0881/phy-firmware-design-development-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, new ideas have a way of becoming products, services and customer experiences very quickly. Every single day, people do amazing things at Apple. Imagine what you could do here! Do you want to impact billions of users by developing an extraordinary product with a prime focus on accuracy, understandability and performance of the product? Will you help us design future generations of revolutionary Apple products? 
The PHY Firmware team is seeking a firmware engineer with demonstrable passion for building new technologies. The team designs and develops the Physical Layer Firmware for Wireless Communication Systems. You will become part of a hands-on development team that fosters engineering perfection, creativity and innovation. Dynamic, encouraging people and innovative technologies are the norm here. If you are a resourceful engineer with the desire to research and develop solutions that do not yet exist, we want you to join our team.

##### Description

Develop communication firmware for best-in-class implementation of various wireless standards basic research of existing solutions in literature. 
Involvement in design of firmware architecture, from top-level down to block-level. 
Define and write high-level design documents that will enable firmware coding for micro-controller and fine-tune the firmware for spec compliance on silicon in an RF lab environment. 
The people who work here have reinvented and defined entire industries with our products and services. The same passion for innovation also applies to our practices — strengthening our commitment to leave the world better than we found it. You should join us if you want to help deliver the next amazing Apple product.

##### Minimum Qualifications

- 5+ years of experience in low-level real-time/embedded programming and firmware architecture – mandatory
- Experience and proficiency in C programming language – mandatory
- B.Sc / M.Sc. degree in Electrical Engineering, Computer Engineering, or related discipline

##### Preferred Qualifications

- Knowledge in wireless protocols: BlueTooth or WLAN (IEEE 802.11) - highly preferred
- Knowledge in digital signal processing algorithms - highly preferred
- Knowledge in RF systems - highly preferred
- Experience with AI agentic flow - highly preferred
- Experience in RF lab work and testing equipment (Spectrum, Analyser, Signal Generator, etc.) - preferred
- Experience and proficiency in ARM CPU processors architecture - preferred
- Experience with programming in assembly language on industry standard CPUs and DSP processors - preferred
- Experience and proficiency in Python language - preferred

### 3.67 Real - Time Embedded Engineer - Q

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Real - Time Embedded Engineer - Q |
| 팀/조직 | Software and Services |
| 근무지 | Herzliya, Israel |
| 경력 요건 | 10+ years of professional experience in embedded firmware development |
| 게시일 | 2026-05-29 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200665701/real-time-embedded-engineer-q |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Our team is new, growing, and evolving quickly, and we are hiring across multiple disciplines. We work at the intersection of machine learning, hardware, and software, creating technologies that reshape how people communicate and experience the world around them in everyday life.

##### Description

We are seeking a highly skilled and motivated real-time embedded Engineer to join our firmware team. In this role, you will be responsible for implementing cutting-edge technology for our next-generation products. You will be a key contributor to the entire product development lifecycle, from concept to deployment, ensuring that our products are intelligent, efficient, and provide a seamless user experience.

##### Responsibilities

- Implement, deploy and optimize real-time state machines, operate various sensors streams (e.g., audio, vision, motion, etc.) on resource-constrained embedded platforms.
- Design, develop, and maintain real-time firmware for embedded systems
- Optimize code for performance, memory usage, and power consumption
- Develop and execute comprehensive testing strategies for embedded systems
- Develop and maintain firmware in C/C++ for embedded systems
- Work with cross-functional teams including software, hardware, and systems engineers
- Participate in the entire software development lifecycle, including requirements gathering, design, implementation, testing, and deployment
- Stay up-to-date with the latest advancements in embedded systems

##### Minimum Qualifications

- Bachelor's or Master's degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field
- Extensive experience in low-level firmware development, real-time operating systems, and hardware-software integration for resource-constrained environments
- 10+ years of professional experience in embedded firmware development. Including:
- Deep understanding of real-time constraints and deterministic systems
- Memory management in resource-constrained environments
- Power optimization techniques
- Programming Languages: Expert-level C, Assembly language, proficiency in Python
- Real-time OS: RTOS, Linux
- Microcontrollers/Processors: ARM Cortex-M/A, RISC-V or equivalent architectures
- Development Tools: Version control (Git), JTAG/SWD debuggers, Hardware debugging tools (oscilloscopes, logic analyzers)
- Experience with continuous integration/continuous deployment (CI/CD) for embedded systems
- Excellent problem-solving and debugging skills.
- Experience with agile development methodologies.

##### Preferred Qualifications

- Excellent communication and teamwork skills
- A passion for building innovative products

### 3.68 Senior Cellular Layer-1 Control Software Development Engineer, Wireless Technologies & Ecosystems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Cellular Layer-1 Control Software Development Engineer, Wireless Technologies & Ecosystems |
| 팀/조직 | Software and Services |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 5-10 years of relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-09-01 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200681318/senior-cellular-layer-1-control-software-development-engineer-wireless-technologies-ecosystems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join our Wireless Technologies and Ecosystems (WTE) team and drive innovation that matters! We build and seamlessly integrate technologies that enrich people’s lives and deliver the best user-experience. We're a passionate and critical team that designs, develops and integrates software for cellular chipsets in Apple products. You will join a hands-on development team that nurtures creativity and generates novel solutions to deliver engineering perfection.

Do you have a passion for invention and self-challenge? Do you thrive on pushing the limits of what’s considered feasible. As part of a world class cellular team, you’ll craft sophisticated groundbreaking embedded software that deliver more performance in our products than ever before. Join us, and you’ll help us innovate new cellular technologies that continually outperform the previous iterations! By collaborating with other product development groups across Apple, you’ll push the industry boundaries, redefine what wireless systems can do and improve the product experience for our customers across the world.

##### Description

Apple’s Cellular Software team is seeking talented, highly motivated and disciplined engineers to work across layers on groundbreaking cellular technologies. The position involves identifying and/or developing core cellular technologies that solves everyday problems for customers using iPhone, iPad, Watch and other wireless product lines. We are passionate about keeping our users connected 24/7 wherever they go. This team takes pride in not just coming up with proven software designs but also in disrupting traditional models of the cellular ecosystem. We do whatever it takes to bring user experience to the next level.

##### Responsibilities

- Specify, design, and implement PHY/Layer1 Control Software/Firmware of a state-of-the-art mobile wireless communications system.
- Implement key scheduling, control processing in tight timeline, latency, and energy constraints.
- Assist in the development of pre-silicon emulation systems/virtual platforms and use them for pre-silicon Layer1 Control SW design and verification.
- Evaluate and implement leading edge tools for build, formal verification, and test.
- Define methodologies and standards.

##### Minimum Qualifications

- Bachelors and/or Masters degree in Computer Science, Computer Engineering, Electrical Engineering, or related field.
- 5-10 years of relevant industry experience.
- Strong understanding of software engineering principles using C and/or C++, Real Time Operating Systems (RTOS) and concurrent programming.

##### Preferred Qualifications

- Deep understanding of cellular uplink procedure - RACH, Scheduling Request, SRS, CSI, Antenna selection algorithms.
- Working knowledge of computer architecture with particular emphasis on the HW/SW interfaces of high-speed communication subsystems.
- Experience with silicon prototyping, emulation systems, and virtual platforms.
- Experience in SW verification and HW validation utilizing scripting and/or automation frameworks with strong experience debugging embedded software systems using system simulators, spectrum analyzers, oscilloscopes, JTAG debuggers.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.69 Senior Embedded Engineer for the Silicon validation team

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Embedded Engineer for the Silicon validation team |
| 팀/조직 | Hardware |
| 근무지 | Haifa, Israel; Herzliya, Israel |
| 경력 요건 | 10+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments |
| 게시일 | 2026-09-29 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200686344-1451/senior-embedded-engineer-for-the-silicon-validation-team |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you driven by the thrill of solving unprecedented challenges and redefining what's possible at the very foundation of computing? At Apple, you won't just contribute; you'll innovate, impacting over 1.8 billion devices and delighting millions globally. This is your chance to gain an insider's perspective on how we craft groundbreaking products by ensuring the integrity of our cutting-edge silicon.

##### Description

We're seeking a passionate and skilled Embedded Firmware Engineer to play a pivotal role in delivering the next generation of Apple silicon. In this highly visible position, you'll be at the intersection of hardware and software, collaborating closely with logic designers to deeply understand system-level operations and performance requirements for hardware validation.

In this role, you will develop critical low-level embedded firmware specifically designed to validate hardware functionality, ensure conformance, and drive performance during the bring-up and testing phases of new silicon. This involves designing, developing, and integrating complex drivers, diagnostic tests, and infrastructure essential for SoC bring-up, post-silicon validation, and debugging activities. Ultimately, you'll lead hands-on firmware development, system-level validation, and problem-solving at the hardware-software interface in a dynamic, collaborative environment, with your work directly enabling the successful launch of future Apple products by ensuring our silicon meets the highest standards.

##### Minimum Qualifications

- 10+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments
- Strong proficiency in C, with a deep understanding of hardware-software interaction
- Hands-on expertise with Hardware-Software integrations, particularly for silicon validation and bring-up
- Exceptional debugging skills at the firmware and hardware level
- Bachelor's or Master's degree in Electrical Engineering, Computer Engineering, or equivalent practical experience

##### Preferred Qualifications

- Experience with pre-silicon and post-silicon validation methodologies
- Familiarity with CPU architectures (e.g., ARM) and low-level system programming
- Direct experience with System-on-Chip (SoC) development or validation

### 3.70 Senior Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Firmware Engineer |
| 팀/조직 | Software and Services, Hardware |
| 근무지 | Cupertino, United States; San Jose, United States |
| 경력 요건 | 5+ years of professional experience in embedded firmware development for high-volume consumer accessories or mobile hard |
| 고용형태 | Standard |
| 게시일 | 2026-10-22 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200690910-0836/senior-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Accessories team is seeking a highly motivated Firmware Engineer with a strong foundation in engineering principles and a deep passion for new technologies. In this role, you will be at the forefront of researching, developing, and innovating solutions for the next generation of Apple and Beats accessory products. You will play a critical role in the product development lifecycle, turning early concepts into fully realized, world-class devices. This role requires an energetic individual who thrives in a fast-paced, rapid-development environment and is ready to innovate.

##### Description

The Firmware Engineer will be part of a team that architect, design, develop, and maintain hardware and software systems for Accessory products. This engineer will also perform characterization, test and validation of each design; analyze results and create reports/presentations when needed.

This role requires an energetic and motivated individual ready to innovate.  Experience in a quick paced rapid development group is highly desired.

##### Minimum Qualifications

- BS in Electrical Engineering (EE), Computer Engineering (CE), Computer Science (CS), or an equivalent field with a strong software focus.
- 5+ years of professional experience in embedded firmware development for high-volume consumer accessories or mobile hardware.
- Demonstrable coding skills with a heavy emphasis on C.
- Extensive hands-on experience in hardware bring-up, reading schematics, and debugging chip-level functionality on new hardware builds.
- Proven experience with system integration and prototyping on low-power microcontrollers (ARM Cortex-M/R/A architectures).
- Hands-on experience with standard bus interfaces (I2C, SPI, UART, USB).
- Excellent interpersonal and communication skills, with the ability to collaborate effectively with multiple cross-functional groups under minimal supervision.

##### Preferred Qualifications

- MS in Electrical Engineering (EE), Computer Engineering (CE), or equivalent.
- Background in power delivery, power management, battery charging architectures, or sensor integration (accelerometers, thermal sensors).
- Familiarity with Bluetooth (BT) and Bluetooth Low Energy (BLE) technologies, or proprietary short-range wireless protocols.
- Experience working with compiler toolchains, RTOS environments, and automated firmware test frameworks.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.71 Silicon Validation Embedded Engineer - GPU IP

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Silicon Validation Embedded Engineer - GPU IP |
| 팀/조직 | Hardware |
| 근무지 | Jerusalem, Israel |
| 경력 요건 | 본문에 연차 명시 없음 |
| 게시일 | 2026-06-01 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200666054/silicon-validation-embedded-engineer-gpu-ip |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you love creating elegant solutions to highly complex challenges? Do you intrinsically see the importance in every detail? As part of our Silicon Technologies group, you’ll help design and manufacture our next-generation, high-performance, power-efficient processor, system-on-chip (SoC). You’ll ensure Apple products and services can seamlessly and efficiently handle the tasks that make them beloved by millions. Joining this group means you’ll be responsible for crafting and building the technology that fuels Apple’s devices. Together, you and your team will enable our customers to do all the things they love with their devices! Join a team of expert software engineers with diverse backgrounds (graphics, video encoding, video processing, file systems, CPUs and caching, kernel programming, embedded systems) to develop graphics validation software and integrate it into system level test environment.

##### Description

We're seeking a passionate and skilled Embedded Firmware Engineer to play a pivotal role in delivering the next generation of Apple silicon. In this highly visible position, you'll be at the intersection of Hardware and Software, collaborating closely with logic designers to deeply understand system-level operations and performance requirements for hardware validation.

You will be writing shaders that stress the GPU and cause high bandwidth traffic to and from the memory subsystem. You will use the necessary driver and firmware APIs to compile shaders and prime operations to move data around in the SoC using the GPU threads/SIMD groups. You will understand the different levels of GPU memory hierarchy (Shared, Global, etc.) You will debug SoC software and hardware issues, and perform system level validation.

##### Minimum Qualifications

Bachelor's degree in Electrical Engineering, Computer Engineering, or related field

##### Preferred Qualifications

- 5+ years of experience with Pre/Post validation or embedded development
- Strong C/C++, Python programming skills
- Deep understanding of compute systems, operating systems, and computer architecture
- In-depth knowledge and experience in SoC system level validation and debugging of SoC software and hardware issues
- SoC DI/DV background - Advantage
- Experience in HW-SW integrations - Advantage
- Experience with GPU architecture, image processing, memory hierarchies, and compilers- Advantage

### 3.72 SoC Embedded Software Engineer for Factory

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | SoC Embedded Software Engineer for Factory |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694412/soc-embedded-software-engineer-for-factory |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you love crafting elegant solutions to highly sophisticated challenges? As part of our Silicon Technologies group, you’ll help design and manufacture our next-generation, high-performance, power-efficient processor, system-on-chip (SoC). You’ll ensure Apple products and services can seamlessly and efficiently handle the tasks that make them beloved by millions. Joining this group means you’ll be responsible for crafting and building the technology that fuels Apple’s devices. Together, we will enable our customers to do all the things they love with their devices!

At Apple, we go beyond the industry norm and demonstrate creativity in problem solving, ability to think dynamically and outside of standard convention, and adapt quickly to new technical areas. We promote innovation and new technology. The people who work here have reinvented and defined entire industries with the Mac, iPhone, iPad, Apple Watch, Vision, Apple TV, AirPods, HomePod and a multitude of groundbreaking Accessories. We have done the same with services, including iTunes, the App Store, Apple Music, and Apple Pay. The same passion for innovation that goes into our products also applies to our practices — strengthening our dedication to leave the world better than we found it. You should join us to help deliver the next amazing Apple product!

Joining Apple as an Embedded Software Engineer for SoC Factory Support, you will craft and implement embedded software for System on a Chip (SoC) bring up and test. You will write software for Apple silicon in a production boot loader environment. You will work closely with the Product Engineering teams to bring up new silicon on device and ensure the SoC quality when manufactured.

##### Description

- Design and implementation of firmware for SoC bring up, validation, and test. 
- Identify, analyze and root-cause SoC failures in the factory.
- Enhance and maintain the development and debug environments, tools and methodologies. 
- Support of functional test environment for device characterization, failure analysis, and mass production. 
- Generate post-silicon directed diagnostic and stress test cases and debugging failure cases using multiple HW and low level SW platforms. 
- Use of soft skills and data driven approach to effectively collaborate and participate in multi-team discussions and decision-making.

##### Minimum Qualifications

Bachelor's degree in electrical engineering, computer engineering, or related field.

##### Preferred Qualifications

- Embedded software experience, including debugging and characterization
- Experience with embedded C programming
- Experience on SoC silicon bring up/power up
- Experience with problem solving and delivery of high volume and high quality SW
- Experience debugging boot loader is a plus
- Experience using laboratory equipment (e.g., logic analyzer, digital oscilloscope) is a plus
- Strong communication skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $194,700, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.73 SoC Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | SoC Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | Minimum of BS + 0 years relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-04-09 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200656978/soc-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Does making the next great technology product excite you? Imagine what you could do here. At Apple, our new ideas have a way of becoming great products, services, and customer experiences very quickly. We bring passion and dedication to our job and when you are a part of that team there's no telling what you could accomplish. SoC Firmware engineers at Apple implement new features/functionalities  of Apple’s premier SoCs. This is a critical job within Apple's Hardware Technology organization, and we'd love to have you join us.

##### Description

You will partner closely with various team members on activities ranging from processor sub-system design, algorithm development, firmware development to system debug, root cause analysis, and corrective action. You will be developing embedded software solutions for our current and future products. We are seeking an individual with firmware, device driver or equivalent development experience. Work with the silicon team to craft specifications for future chips, building software to run on these new chips and boards. Develop drivers for various IP blocks in embedded environments. Work closely with multi-functional teams to provide system-level API and firmware functionality to meet product requirements; coding, debugging and hardware/software integration testing; and communicating results and recommendations.

##### Minimum Qualifications

Minimum of BS + 0 years relevant industry experience.

##### Preferred Qualifications

- Software development experience using C and assembly language with ARM CPUs.
- Experience in SW development and testing in FPGA environment
- Experience in developing low-level drivers and HW bring-up, using test tools and interacting with HW design teams.
- Exposure to multiple high-level programming languages, including C, C++.
- Experience with Configuration Management tools (git, Subversion, Perforce).
- Experience with scripting languages (i.e. Bash/shell, Perl, Python).
- Experience with MCUs, peripherals, features, and development environments is also valuable.
- Proven ability to design and integrate code into a shipping product against aggressive timelines.
- Strong software debugging skills are critical.
- Proficiency in Verilog/System Verilog.
- Experience with FW development/debugging in pre-silicon environment (simulation/emulation).
- Proven excellence in firmware, device driver, or equivalent experience?

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $194,700, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.74 Software Engineer, Embedded Software

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer, Embedded Software |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-21 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200696251/software-engineer-embedded-software |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here. At Apple, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Bring passion and dedication to your job and there's no telling what you could accomplish. Dynamic, smart people and inspiring, innovative technologies are the norm here. The people who work here have reinvented entire industries with all Apple Hardware products. The same passion for innovation that goes into our products also applies to our practices strengthening our commitment to leave the world better than we found it. Join us to help deliver the next groundbreaking Apple product. As a member of our dynamic group, you will have the unique and rewarding opportunity to craft upcoming products that will delight and inspire millions of Apple's customers every single day.

##### Description

We are looking for an embedded engineer at heart who is just as comfortable in the higher layers of the stack. You are happiest when you are bringing up a new board, reading a datasheet, and chasing a bug with a scope and a debugger. You also know that a working system needs more than firmware: host-side software, tooling, automation, and data flow. You will write low-level code in C and the surrounding software in Python and C++, and you will connect the two. You are not a specialist in one layer. You are the person who learns whatever the problem requires, integrates the hardware and software that need to work together, and delivers a working solution end to end.

##### Responsibilities

- Develop embedded software and firmware in C for custom hardware, including drivers, peripheral interfaces, and communication protocols.
- Bring up new hardware platforms and debug across the hardware/software boundary using oscilloscopes, logic analyzers, and JTAG/SWD debuggers.
- Build the host-side software that talks to embedded targets: tools, libraries, test automation, and data-collection software in Python and C++.
- Integrate diverse systems, devices, sensors, and tools, including ones that were never designed to work together.
- Build and maintain automated hardware-in-the-loop test and CI infrastructure.
- Make advanced AI coding tools a core part of how you build and help set the standard for how a small team moves fast with them.
- Participate in design and code reviews, and write clear, maintainable, well-documented code.

##### Minimum Qualifications

- BS or higher in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent practical experience.
- Proficiency in C with strong embedded software experience, including work close to the hardware (microcontrollers, drivers, or board bring-up).
- Working knowledge of Python and C++ for tooling, test automation, and host-side software.
- Experience with common hardware interfaces and protocols (e.g., SPI, I2C, UART, USB).

##### Preferred Qualifications

- 3+ years of software engineering experience with a track record of shipping production code, including embedded or firmware-adjacent systems.
- Experience with RTOS or bare-metal development on ARM Cortex-M/A platforms (e.g., FreeRTOS, Zephyr), and with low-latency or timing-critical code.
- Experience with embedded Linux, kernel drivers, or cross-compilation toolchains and build systems.
- Experience with sensors, signal acquisition, or DSP, and with wireless protocols such as BLE.
- Experience developing host-side applications on macOS or iOS (Swift or Objective-C).
- Experience building hardware-in-the-loop test systems, CI/CD, and automated validation.
- Background in startups, research environments, or small teams.
- Fluent with git and modern development workflows (testing, code review).

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.75 WiFi FW Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | WiFi FW Engineer |
| 팀/조직 | Hardware |
| 근무지 | Herzliya, Israel |
| 경력 요건 | with 3 plus years of industry experience |
| 게시일 | 2026-10-11 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200688385/wifi-fw-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, new way of thinking and insights can turn in to extraordinary products very quickly. The success we are striving will be result of highly skilled team working in an environment that nurtures creativity, partnership and novelty in solving tough problems. As a firmware engineer in the Wireless Connectivity Silicon Team, you will be responsible for the design, development, and bringup of innovative wireless silicon for various Apple’s products. Bringing your passion and dedication will lead to innovative silicon solutions for Apple products. Join us! We are looking for a forward-thinking, dedicated, highly competent, experienced firmware engineers to design, develop and bringup fresh silicon for Apple's products - the iPhone, Mac and more! New challenges arise every day that require sharp problem-solving skills of individuals. Are you ready to take on this challenge?

##### Description

We are seeking talented, creative and disciplined engineers to join the best-in-class team that plays a significant part in the development of new silicon for Apple eco-systems by engaging in a dynamic, highly collaborative environment with the focus on the following goals.

Deep understanding of components/modules within wireless communication systems and the corresponding calibration and impairment reduction techniques - Develop methods/algorithms to alleviate hardware induced impairments by calibration, cancellation and other applicable techniques - PHY firmware architecture and design, including calibrations, real-time processing flows, collaboration with RF hardware, microcode, and MAC layer.

Develop highly efficient designs delivering outstanding performance, optimizing power and memory footprints while meeting hard-realtime latency requirements.

Debug real-time systems with limited visibility, working hands-on with development boards and lab equipment.

Collaborate with Radio, MAC, and Systems engineering teams to architect, define and implement innovative algorithms, calibrations, and protocols.

Support pre-silicon validation efforts, including simulation, emulation, and FPGA prototyping.

Develop SoC test and calibration capabilities for chip, module, and product factories.

Support post-silicon bringup, validation, performance characterization, system integration and debugging. - Repeatedly measure and optimize results using various test harnesses - Automate calibration and verification processes

##### Minimum Qualifications

- B.Sc. with 3 plus years of industry experience
- Hands-on experience and working knowledge of wireless systems and protocols such as LTE/NR/WiFi/Bluetooth
- Excellent problem-solving skills to address technical issues during design, development and maintenance phases
- Strong embedded SW fundamentals, including knowledge of design and development-flows, real-time constraints, concurrency, multi-processor systems, caching and virtual memory
- Deep understanding of data structures, object-oriented design, and system architecture in an embedded environment
- Strong software engineering skills including design, development (using C, C++), scripting (Python), and debugging
- Familiarity with low-level hardware interfaces, register and interrupt programming, bare-metal software development, clock and power management
- Experience with configuration (GIT, Perforce) and release management, continuous integration, unit and regression testing

##### Preferred Qualifications

- Strong understanding of design strategies for maintainability, scalability, and code reuse
- Excellent communication skills, both written and oral
- Highly organized, motivated and passionate about driving results

### 3.76 Wireless Firmware Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Wireless Firmware Engineer |
| 팀/조직 | Hardware |
| 근무지 | Shanghai, China |
| 경력 요건 | BS and 3+ years of relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-10-29 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200692146/wireless-firmware-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Would you like to join Apple’s growing Wireless Connectivity Silicon team? Our wireless System on a Chip (SoC) organization is responsible for all aspects of wireless silicon development with a particular emphasis on highly energy efficient design and new technologies that transform the user experience at the product level, all of which is driven by a world-class vertically integrated engineering team spanning RF/Analog architecture and design, Systems/PHY/MAC architecture and design, VLSI/RTL design and integration, Emulation, Design Verification, Test and Validation, and FW/SW engineering. In this highly visible role, you will be at the center of a silicon design group with a critical impact on getting functional wireless products to hundreds of millions of customers! Responsible for crafting and implementing embedded firmware for SoC bring up and wireless connectivity enablement. You will work closely with product software and manufacturing teams to enable RF and PHY calibrations, algorithms and testing to enable productization of the silicon / system.

##### Description

As an Embedded FW Engineer, the individual will be a core member of a Wireless SoC firmware team, with emphasis on PHY bring up, RF calibrations, signal processing algorithm implementation and performance tuning 
Work closely with product SW and manufacturing teams to provide system-level API and firmware functionality to meet productization needs. Develop SoC test and calibration capabilities for wafer, module, and system factories. 
Collaborate with RF/Radio design, DVT, PHY and System engineering teams to architect, define and implement innovative algorithms, calibrations and protocols. 
Debug realtime systems with limited visibility, working hands-on with development boards and lab equipment. 
Support pre-silicon validation efforts, including simulation, emulation, and FPGA prototyping. 
Support post-silicon bringup, validation, performance characterization, system integration and debug.

##### Minimum Qualifications

- BS and 3+ years of relevant industry experience
- Embedded systems knowledge including:
- multi thread environment
- Interrupt thread processing/latency
- Multi core environment
- HW/FW semaphores/resource management

##### Preferred Qualifications

- Strong background in embedded FW development using C and assembly languages, familiarity with ARM CPUs and its internals.
- Good understanding of embedded wireless communication systems, Radio and PHY fundamentals and key RF performance metrics. Familiarity with digital signal processing algorithms
- Understanding python match library like numpy/SciPy and how to convert it to embedded C.
- Understanding difference between fix point and floating points and how to make arithmetic tradeoff and simplify embedded usage.
- Experience with low-level hardware interfaces, register and interrupt programming, bare-metal software development, clock and power management.
- Solid understanding of basic embedded concepts such as RTOS, concurrency, multi-processor systems.
- Fluency in using lab equipment such as logic analyzers, oscilloscopes, network analyzers, spectrum analyzers, signal generators, power meters etc.
- Experience implementing diagnostics, manufacturing tests, and protocol compliance software.
- Knowledgeable of industry standards for wireless communications such as Bluetooth, WLAN, Zigbee, UWB is a plus.
- Proficient in at least one of the scripting languages such as Python, Perl, or Tcl
- Excellent communication skills – both written and oral.

### 3.77 Cellular Baseband Security Research Intern

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Cellular Baseband Security Research Intern |
| 팀/조직 | Software and Services |
| 근무지 | Paris, France |
| 경력 요건 | Internship (student) |
| 고용형태 | Intern |
| 게시일 | 2026-11-05 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200693660/cellular-baseband-security-research-intern |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Security Engineering & Architecture organization is responsible for the end-to-end security of Apple products, which are in use on over 2 billion active devices around the world. That mission is at the heart of everything we do, and our team approaches it from the offensive side by finding and helping eliminate vulnerabilities across Apple's hardware and software ecosystem, before adversaries can exploit them.

We are seeking a motivated student for a Cellular Baseband Security Research internship. The team you will join conducts full-stack security research across all major wireless technologies, including cellular, Wi-Fi, Bluetooth, Thread and satellite, covering both SoC firmware and host-side services. As a member of the team, you will work on developing emulation and AI-assisted analysis tools that support cellular baseband vulnerability discovery, crash triage, and fix verification.

You would be joining an extraordinary group of researchers who bring a range of backgrounds and perspectives to the work, and who are driven by curiosity, passion and genuine engagement with what they do. If you have strong technical experience and a passionate desire to secure systems, join us in protecting all Apple users.

##### Description

Our group engage in various activities, including vulnerability research, binary exploitation, security tooling development, fuzzing, machine learning and more. By developing and harnessing state-of-the-art technologies, we amplify our impact on Apple's product security.

In this internship, you will explore new ways to research the security of cellular baseband firmware without depending on complex hardware and RF test setups. You will survey the state of the art in baseband emulation, firmware rehosting and AI-based security research, and assess existing internal tooling to find opportunities for improvement. Building on these findings, you will help design and prototype an emulation-based framework that combines traditional and AI-assisted analysis, with the goal of making vulnerability discovery, triage and fix verification easier and more scalable. You will work closely with experienced security researchers on technically challenging problems at the intersection of wireless systems, firmware and AI. Knowledge of Apple operating systems such as iOS or macOS is a plus, but not required.

##### Minimum Qualifications

- Familiarity with cellular technologies, 3GPP standards (2G/3G/4G/5G) and baseband architectures
- Solid understanding of low-level systems, including embedded OS internals and ARM architecture, with hands-on experience in C, C++ and Python
- Ability to apply AI techniques and tools, such as LLMs, to security research and software development

##### Preferred Qualifications

- Experience with tools and techniques for firmware emulation, rehosting and instrumentation
- Experience in vulnerability research on wireless protocol stacks, including firmware, host-controller interfaces and over-the-air behavior, and familiarity with relevant vulnerability classes such as parsing, state-machine, downgrade and logic flaws
- Familiarity with binary reverse engineering using tools like IDA and Ghidra, as well as the practical RF and over-the-air toolset, such as software-defined radio (SDR) and other equipment for capturing and injecting wireless signals

### 3.78 Client Software Engineer - Private Cloud Compute

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Client Software Engineer - Private Cloud Compute |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 5+ years of Software Engineering experience with strong programming skills in Objective-C and/or Swift |
| 고용형태 | Standard |
| 게시일 | 2026-08-04 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200673602/client-software-engineer-private-cloud-compute |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is seeking an experienced Software Engineer to contribute to the development of the next generation of cloud services infrastructure. You will be responsible for designing and implementing key components of the iCloud platform, integrating novel fundamental capabilities deeply into the core of Apple’s operating systems. 

Your work will enable the creation of entirely new applications and the scaling of existing ones, including iCloud Drive, Photos, Notes, FaceTime, and many more. This is an opportunity to make a significant impact. You will collaborate with highly skilled teams dedicated to engineering excellence and deliver features that uphold strong privacy guarantees for end users.

##### Description

Our team is responsible for building the on-device software that makes iCloud work. This role is focused on Private Cloud Compute, Apple’s platform for running workloads that gives users enforceable guarantees about the privacy and security of their data. This system underlies many Apple Intelligence features. We need an engineer to design and build the frameworks and daemons that support Private Cloud Compute; to work closely with other engineering teams around the company who are adopting this technology, and with our colleagues who build dependencies on the client and the server. 

A strong candidate will have engineering experience and interest on the Apple platforms, so that they are prepared to approach problems such as protocol design, interprocess communication, device resource management, API design, reliability and performance. And since so much of the user experience we build depends on services, we are also looking for engineers who are passionate about building complex distributed systems.

##### Responsibilities

- Work with adopters to craft flexible and ergonomic APIs
- Work with OS partners to build performant architectures
- Work with our server counterparts to design scalable features and protocols
- Work with teammates to help maintain and evolve test automation

##### Minimum Qualifications

- 5+ years of Software Engineering experience with strong programming skills in Objective-C and/or Swift
- Bachelor's Degree in an engineering-related field or equivalent related experience

##### Preferred Qualifications

- Experience building system-level frameworks and APIs
- Ability to build relationships with diverse groups of people
- Self-motivated
- Excellent communication skills
- Interested in building system-level frameworks and APIs
- Interested in Swift concurrency

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $214,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.79 Core Audio System Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Core Audio System Software Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-06-03 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200666534/core-audio-system-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here at Apple. Every day, bold ideas become extraordinary products, services, and customer experiences faster than anywhere else in the world. We are looking for passionate, dedicated individuals who bring both technical depth and creative thinking to their work.
The Audio and Media Technologies (AMT) team sits at the heart of audio, video, and graphics support across Apple's most innovative products, including HomePod, AirPods, iPhone, iPad, Apple Watch, and Apple TV.
Our Audio team provides the foundational audio infrastructure that powers technologies such as FaceTime, Camera, AirPlay, Siri, Pro Audio, Streaming, and Music playback. The work you do here will be heard by hundreds of millions of people around the world.

##### Description

As a member of the Audio HAL (Hardware Abstraction Layer) team, you will be on the front lines of building the systems that define Apple's audio experience. You will solve complex engineering challenges, develop new features and capabilities, and maintain and evolve the developer-facing APIs used by both application and driver developers across the ecosystem.
We are looking for a self-starter who communicates with clarity and precision, pays close attention to detail, and approaches hard problems with creativity and rigor. You will thrive in a fast-paced, high-impact environment where your work ships to customers globally. Above all, you are someone who genuinely cares about delivering an exceptional audio experience, for both Apple customers and the broader developer community.

##### Responsibilities

- Design, develop, and maintain core components of the Audio HAL and related audio subsystems.
- Collaborate with driver, audio stack, and application teams to define and implement new audio features.
- Own and evolve developer-facing APIs, ensuring they are robust, performant, and intuitive.
- Debug complex audio issues spanning hardware, drivers, and software layers.
- Conduct thorough code reviews and contribute to a culture of engineering excellence.

##### Minimum Qualifications

- Strong C++ programming skills; familiarity with Swift.
- Solid understanding of multi-threaded programming and operating systems concepts.
- Experience with digital audio systems.
- Proven debugging skills across complex software stacks.

##### Preferred Qualifications

- BS or MS in Computer Science, Electrical Engineering, or equivalent experience.
- 5+ years of experience with real-time audio software.
- Familiarity with real-time constraints and low-latency systems.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.80 Graduate Systems Software Engineer – File Provider Sync (CoreOS)

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Graduate Systems Software Engineer – File Provider Sync (CoreOS) |
| 팀/조직 | Software and Services |
| 근무지 | Paris, France |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-19 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695891/graduate-systems-software-engineer-file-provider-sync-coreos |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Every day, hundreds of millions of people trust their documents to iCloud Drive, Dropbox, OneDrive, Google Drive and Box on Apple platforms. These services rely on a common foundation built at the core of our operating systems, the File Provider framework, APIs and daemons developed by a Core OS team in Paris. We are responsible for keeping users’ files consistent across their devices and services, and the deep system integration that provides the best local user experience with cloud-backed files.

We are looking for a systems engineer who wants to work where distributed state meets the operating system. You do not need to have sync experience. You do need to care deeply about getting things right, because at our scale, rare bugs have the potential to cause dataloss for many users.

##### Description

You will join the team that owns the sync engine: the system that detects, tracks and applies changes flowing in both directions between a device and the cloud. The central problem is reconciling two trees that change independently: the local filesystem where users save their files, and remote services we don't control. The engine plans and executes a graph of dependent operations to apply each change to the other tree, in an order that never breaks the folder structure, even through concurrent edits, crashes and conflicts. The workload is heavily bursty: we track millions of files, and a single event can change a large share of them at once. On iPhone and iPad, absorbing those bursts means competing with apps and daemons for memory, CPU, battery and storage.

You will contribute to a system that walks a constant tightrope: careful enough that it never loses data, fast enough that sync feels instant, and light enough that nobody notices it running. Day to day, you will design, implement, test and debug new features, quality safeguards and performance improvements. Initially, you will be paired with experienced engineers who will mentor you through well-scoped assignments, and you will build autonomy and ownership from there. You will collaborate closely with engineering teams worldwide, from kernel to cloud, across our operating systems and services stack, and external developers adopting our APIs throughout the industry.

We do not expect any candidate to tick every preferred box. If you meet the minimum qualifications and the problem space excites you, apply.

##### Minimum Qualifications

- Solid programming experience with at least one language such as C, C++, Objective-C or Swift
- Good understanding of operating systems concepts, such as processes, memory management, concurrency, file I/O and filesystems
- Methodical approach to debugging: forming hypotheses, reproducing issues and verifying fixes rather than relying on trial and error
- Clear written and verbal communication in English, and a collaborative approach to working across teams
- Curiosity about how things work beneath the abstractions, and the drive to keep digging until you understand the root cause of a problem

##### Preferred Qualifications

- Reasoning about stateful systems that must stay correct across crashes, restarts, partial failures or concurrent changes
- Distributed systems concepts such as eventual consistency, change tracking, reconciliation and conflict resolution
- Contributing to large, long-lived software projects
- Performance, memory or energy profiling, using tools such as Instruments, perf or Valgrind
- Using AI-assisted coding tools as part of your development workflow

### 3.81 HW/SW Interface Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | HW/SW Interface Software Engineer |
| 팀/조직 | Hardware, Software and Services |
| 근무지 | Austin, United States; Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-20 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200696349-0157/hw-sw-interface-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join Apple’s Hardware group and help develop innovative solutions that drive the seamless integration of hardware and software. In this role, you will contribute to building the technology that powers Apple’s products—ensuring they deliver the performance, reliability, and user experience loved by millions around the world. You’ll work at the intersection of hardware and software, solving complex challenges in a highly collaborative and uniquely Apple environment.

##### Description

In this role, you will develop the tools and flows for managing a single, authoritative description of the hardware/software interface. This includes capturing new architectural requirements from Apple's hardware designs in the common description format and its compiler, ensuring every generated output reflects them correctly, and keeping hardware interface data flowing continuously to software teams for all Apple hardware projects.

This visible and cross-functional role also covers services that make this data accessible across the organization: tracking, searching, browsing, and comparing interface descriptions across projects and releases. The work is full-stack, from low-level C++ development to hosted web services and client user interfaces. It's a close partnership with the designers and software engineers who rely on these tools every day.

##### Responsibilities

- Collaborating with internal hardware design teams and the broader software organization to enable co-development and integration.
- Defining and evolving an IP-XACT-compatible register description format.
- Designing, developing, and maintaining robust, scalable, and intelligent HW/SW interface tools and infrastructure.
- Automating data exchange pipelines to enhance collaboration within Apple and with external vendors.

##### Minimum Qualifications

- Bachelor’s degree in Computer Science, Electrical Engineering, or related field
- Experience in C++ and Python programming
- Experience with git, perforce, or other version control systems

##### Preferred Qualifications

- 3+ years of relevant industry experience
- Knowledge of hardware development fundamentals and chip design concepts
- Experience with IP-XACT, SystemRDL, or other hardware register description standards
- Comfortable developing in macOS and Linux environments
- Experience with CI/CD pipelines and automated build systems (GitLab CI, TeamCity, etc.)
- Proven ability to work collaboratively across hardware and software teams
- Strong communication skills and ability to articulate technical and architectural concepts
- Understanding of RTL development and design verification methodologies

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.82 Machine Learning System Software Engineer (m/f/d)

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Machine Learning System Software Engineer (m/f/d) |
| 팀/조직 | Hardware |
| 근무지 | Munich, Germany |
| 경력 요건 | BS and a minimum of 10 years relevant industry experience |
| 게시일 | 2026-09-28 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200686167/machine-learning-system-software-engineer-m-f-d |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, we're on the cutting edge of delivering transformative experiences through Artificial Intelligence. If you're passionate about pushing the boundaries of AI and hardware optimization, we want you to join our team! As a Machine Learning System Software Engineer on the Apple Neural Engine (ANE) team, you'll work to bring high-performance, low-power AI solutions to life on iconic Apple products like the Vision Pro, iPhone, iPad, Mac, and more.

##### Description

This is a dynamic opportunity to work in a creative, collaborative environment while developing groundbreaking technologies that will shape the future of computing!  We are looking for an engineer with deep expertise in system software technology who is eager to tackle new challenges and responsibilities as the role evolves. As the position progresses, there will be opportunities to demonstrate technical leadership, influence key design decisions, collaborate with and support other engineers, and help guide the direction of Apple's AI-driven capabilities across the ecosystem.  Are you ready to help us deliver the next groundbreaking Apple products?

##### Responsibilities

- Design and implement API's for Apple's Neural Engine - defining how clients load, compile, schedule and execute models on device
- Architect APIs which provide client control of model lifecycle management, memory allocation strategies, multi-model scheduling, and concurrent execution — ensuring the runtime scales with new hardware capabilities
- Collaborate deeply with driver, firmware and compiler teams to co-design the runtime-to-silicon interface, ensuring new hardware features are exposed with correct abstractions
- Profile and optimize end-to-end inference paths, identifying bottlenecks in scheduling, compilation, and inference execution
- Support clients in adopting APIs and ensuring efficient integration

##### Minimum Qualifications

- BS and a minimum of 10 years relevant industry experience
- Experience defining interfaces that are used by other teams or external developers, with attention to lifecycle, error handling, and forward compatibility
- Deep proficiency in C and C++ in large, production system software
- Understanding of runtime systems: process/thread models, memory management, IPC/RPC, and resource lifecycle
- Understanding of software-hardware interfaces: registers, DMA, command queues, or similar accelerator interaction patterns
- Experience shipping production system software

##### Preferred Qualifications

- Experience building or extending ML runtimes, inference engines, or accelerator driver stacks (e.g., TensorRT, ONNX Runtime, XLA, Metal, Vulkan compute, or similar)
- Familiarity with Swift/Rust or another memory-safe systems language
- Familiarity with ML model compilation pipelines and how runtime APIs interact with compiler outputs (graph IR, compiled binaries)
- Experience with multi-client runtime scenarios: arbitrating hardware access, managing priority/QoS, and handling client lifecycle (ex: connect, disconnect, crash recovery)
- Knowledge of neural network inference: operator execution, tensor memory layout, pipelining, and batching strategies
- Strong communication skills and experience working across team boundaries (framework teams, compiler teams, hardware teams)

### 3.83 OS Performance Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | OS Performance Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-07 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697241/os-performance-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The OS Performance team at Apple is seeking a talented engineer to drive performance improvements on Apple's next-generation hardware. This position requires optimizing performance on pre-release devices and unleashing the full potential of cutting-edge hardware. You will ensure that Apple's operating systems deliver the best-in-class, fluid and responsive experience our customers expect from every new product. Your work will shape how millions of people around the world use their devices every day.

##### Description

This role puts you at the forefront of the industry, working on software for new hardware long before it reaches customers. You will characterize the performance of emerging SoCs and devices early in development and steer the platform to help them meet their launch goals. You'll dive deep into complex performance issues that affect responsiveness, develop innovative optimizations, and partner with cross-functional teams across hardware and software. You will also keep engineering teams and leadership informed of key findings and progress.

##### Minimum Qualifications

- BS in Computer Science, Computer Engineering, Electrical Engineering, or equivalent experience
- Strong understanding of operating system internals and hardware/software interaction
- Ability to tackle open-ended problems
- Experience analyzing and debugging performance in complex systems
- Excellent written and verbal communication skills
- Proficiency in C or C++

##### Preferred Qualifications

- Knowledge of CPU microarchitecture and memory hierarchies
- Experience with performance tracing, profiling and hardware performance counters
- Proven ability to lead cross-team technical work and influence without authority
- Experience collaborating directly with hardware or silicon teams

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.84 Offensive Security Researcher - Server Platform & Secure Computing, SEAR

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Offensive Security Researcher - Server Platform & Secure Computing, SEAR |
| 팀/조직 | Machine Learning and AI |
| 근무지 | Paris, France |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-14 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200683450/offensive-security-researcher-server-platform-secure-computing-sear |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Security Engineering & Architecture organization keeps the users of over 2.35 billion active devices around the world safe. That mission is at the heart of everything we do, and our team approaches it from the offensive side by finding and helping eliminate vulnerabilities in one of the most sophisticated ecosystems ever built, before adversaries can exploit them.

You would be joining an extraordinary group of researchers who bring a range of backgrounds and perspectives to the work, and who are driven by curiosity, passion, and genuine engagement with what they do. If you think you can make a difference at this scale, join us in protecting all Apple users.

##### Description

You will join a team whose work spans vulnerability research, binary exploitation, security tooling development, fuzzing, machine learning, and much more. By harnessing state-of-the-art technologies, and developing new ones where they don't yet exist, we amplify our impact on the security of Apple products.

In this role, your primary focus will be on the infrastructure attack surface of Apple platforms and services. You will conduct end-to-end offensive research against the custom server platforms behind those services, from coprocessor firmware and bootrom, through the operating system and its multiple layers of defense-in-depth and privacy protections, up to the user space applications running on top. These systems are built to stay trustworthy even against an attacker with privileged access, and represent some of the most security-critical infrastructure we operate. Knowledge of Apple operating systems such as iOS or macOS is a plus, but not required.

This role is for individuals with outstanding technical skills, grit, and a genuine passion for breaking systems in order to make them stronger. You will work alongside other researchers to identify vulnerabilities and partner with cross-functional teams to get fixes deployed quickly.

In-office roles in Paris, Zurich, Cupertino, and other locations. Remote considered for experienced candidates.

##### Minimum Qualifications

- Proven track record in full-stack vulnerability research, from low-level platform components such as firmware, secure boot, and hardware roots of trust to kernel and user space attack surfaces.
- Strong understanding of vulnerability classes and exploitation techniques relevant to these systems, such as memory corruption, parsing and state-machine flaws in boot and certificate handling, cryptographic-protocol flaws and authentication weaknesses, and rollback or logic attacks.
- Fluency in applying AI techniques and tools, such as LLMs and Machine Learning, to security research.

##### Preferred Qualifications

- Deep knowledge of remote and local attestation protocols, HSM and key management architecture, and platform trust boundaries.
- Hands-on Linux security experience, from the kernel to user space, and familiarity with server platform internals such as baseboard management controllers (BMC), remote management planes, and confidential computing technologies.
- Experience with datacenter and cloud infrastructure, including orchestration, network fabric, and provisioning systems.

### 3.85 Offensive Security Researcher - Userland & Kernel Security

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Offensive Security Researcher - Userland & Kernel Security |
| 팀/조직 | Machine Learning and AI |
| 근무지 | Paris, France |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-07 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://jobs.apple.com/en-us/details/200687699/offensive-security-researcher-userland-kernel-security |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Security Engineering & Architecture organization keeps the users of over 2.35 billion active devices around the world safe. That mission is at the heart of everything we do, and our team approaches it from the offensive side by finding and helping eliminate vulnerabilities in one of the most sophisticated ecosystems ever built, before adversaries can exploit them.

You would be joining an extraordinary group of researchers who bring a range of backgrounds and perspectives to the work, and who are driven by curiosity, passion, and genuine engagement with what they do. If you think you can make a difference at this scale, join us in protecting all Apple users.

##### Description

You will join a team whose work spans vulnerability research, binary exploitation, security tooling development, fuzzing, machine learning, and much more. By harnessing state-of-the-art technologies, and developing new ones where they don't yet exist, we amplify our impact on the security of Apple products.

In this role, your primary focus will be on the userland software stack and the kernels of Apple platforms. You will conduct offensive security research across system services, apps, the kernel and drivers, hypervisors, or other components essential to the security of Apple users. You will work in cross-functional teams alongside other researchers and engineering teams to evaluate and strengthen every layer of our products.

This job is for individuals with outstanding technical skills, grit, and a genuine passion for breaking systems — so we can build them stronger.

If this is you, we'd love to hear from you.

In-office roles in Paris and other locations. Remote considered for experienced candidates.

##### Minimum Qualifications

- Proven track record in vulnerability research targeting operating systems for local privilege escalation (LPE), across both kernel and userland attack surfaces
- Strong understanding of vulnerability classes and exploitation techniques, such as memory corruption, race conditions, and use-after-free
- Fluency in applying AI techniques and tools, such as LLMs and Machine Learning, to security research.

##### Preferred Qualifications

- Deep knowledge of kernel internals, including virtual memory management, system call interfaces, and driver frameworks
- Understanding of state-of-the-art userland vulnerabilities and exploitation techniques
- Familiarity with recent mitigations such as PAC or MTE
- Fluency with tool development, using programming languages such as C, C++, Python, Swift, or Objective-C
- Knowledge of Apple operating systems like iOS or macOS is nice-to-have, but not required

### 3.86 Red Team Platform and Hardware Security Researcher, SEAR

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Red Team Platform and Hardware Security Researcher, SEAR |
| 팀/조직 | Software and Services |
| 근무지 | Paris, France |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-03 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200691889/red-team-platform-and-hardware-security-researcher-sear |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Red Team Platform and Hardware secures the hardware/software boundary for all of Apple’s products, focusing on operating systems, kernel, firmware, and user data protection. We’re looking for a skilled, driven engineer inspired to leverage the most powerful technologies in the industry to secure this boundary. This will mean applying, extending, and building on the latest AI-powered tools to design and implement key systems, owning their architecture, implementation decisions, and validation methodology across new and existing designs.

You’ll become part of an outstanding team dedicated to securing low-level technologies such as the boot ROMs, firmware, and iOS and macOS kernel in our Apple Silicon and wireless chipsets. You’ll work with a wide variety of teams and vendors who are equally committed to great work, and your influence will be felt throughout Apple's extraordinary products, such as the iPhone, iPad, Mac and AirPods.

##### Description

Our team focuses on security improvements for Apple’s various platforms and the hardware that supports them, as well as building security tools to provide high assurance. We leverage the best tools available to reverse engineer exploits, provide insightful analysis, implement innovative security features, consult with other teams on both hardware and software, audit code, and review designs. We are seeking someone with strong technical expertise and a passionate desire to secure low-level systems by showing how they can be broken.

You’ll be working alongside teammates with diverse technical backgrounds including mobile and console research, binary instrumentation, SoC microarchitecture, compiler development, applied fault injection, and more. If you have your own area of fascination and a love of low-level security, you’ll find yourself right at home!

In this role you will...

* Mature our team’s AI-based capabilities for augmenting security reviews.
* Provide direct hardware and firmware security design assistance.
* Create tools that help automate security verification and testing.
* Audit security critical firmware and hardware.
* Reverse engineer exploits, if necessary.

Candidates must be able to support full collaboration with partners in Greenwich Mean Time and Central European Time. This position may require occasional travel to other Apple sites, vendors, and security conferences.

##### Minimum Qualifications

- Deep understanding of applied LLM technologies and principles (agent architectures, context management, prompting frameworks, MCP and Skill application).
- Experience applying LLMs to validation tooling, vulnerability remediation, or in systems-level security research.
- A proven track record in finding security vulnerabilities in shipping products and/or designing platform security countermeasures.
- Programming background in C, C++, and/or Objective-C. Additionally, must have proficiency in scripting language(s) such as Python.

##### Preferred Qualifications

- Proficiency with assembly languages, ARM a big plus.
- Familiarity with modern processor and SoC architecture.
- Background in secure programming patterns and code auditing.
- Have an understanding of past, current, and emerging security exploit classes.
- Proficiency with operating system internals, especially macOS, iOS, or other flavors of UNIX.
- Have the ability to track and lead multiple parallel projects.
- Familiarity with collaborating with partner teams in hardware, software, and product groups to define and deliver rigorous security features.
- Familiarity with wireless technologies including Bluetooth, Wi-Fi, NFC, UWB, cellular, GNSS, etc.
- Exposure to AI model optimizations and performance evaluation (KV-cache optimization, retrieval metrics).
- Experience creating working proof of concepts from found vulnerabilities on systems with advanced countermeasures (ASLR, TZ, PAC, etc).
- Exposure to kernel or driver programming.
- Reverse engineering using tools such as IDA Pro.
- Familiarity with the principles and use of cryptographic primitives and protocols.

### 3.87 Security Software Engineer, OS Security, SEAR

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Security Software Engineer, OS Security, SEAR |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-06-08 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200667231/security-software-engineer-os-security-sear |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple’s OS Security team is looking for a motivated software engineer to design, build, and deploy world-class containment and isolation mechanisms throughout our operating systems. As part of the Security Engineering and Architecture group, you will develop the foundational technologies—including compartmentalization, mandatory access control, and robust policy engines—that ensure our platforms are resilient and never just one mistake away from compromise. Our goal is for users to feel confident that our devices have their back every time they interact with an Apple product.

##### Description

In this hands-on software engineering role, you will design robust software systems and craft secure, high-performance code, collaborating across the company with everyone from our Silicon Engineering group to our Human Interface designers. We build technology deep within macOS and iOS internals, but we also lift it up through the software stack, creating ergonomic APIs that connect world-class security engineering directly to developers and users. You will have the autonomy to invest your time into the most promising areas of research and development, seeing your work scale to protect millions of people in their daily lives. Come help us push the boundaries of pragmatic, user-focused security.

##### Responsibilities

- Design and implement state-of-the-art isolation and compartmentalization mechanisms for iOS and macOS internals.
- Develop and maintain label-based and mandatory access systems, alongside the sophisticated policy languages and engines that enforce them.
- Build secure, usable APIs that allow both first-party and third-party developers to easily adopt our containment technologies.
- Analyze high-level frameworks and apps to ensure our security models apply pragmatically across the entire system, while operating mostly at the OS and systems programming level.
- Balance security, performance, and ease of use by breaking down ambitious, multi-year security goals into tangible, deployable steps.
- Collaborate across Apple to ensure our security technologies are not just built, but actively and correctly used by other teams to protect what matters most.

##### Minimum Qualifications

- BS in Computer Science or equivalent experience/skills in systems programming and security.
- Strong C and low-level systems programming skills.
- Understanding of operating system internals (macOS, iOS, BSD, or Linux).
- Ability to navigate and understand code up and down the software stack (comfortable diving into kernel, low-level userland, framework, and application code).
- Familiarity with past, current, and emerging security exploits and mitigation techniques.
- Demonstrated readiness to balance concurrent priorities, manage technical debt, and deliver on tight schedules.
- Excellent partnership and communication skills to collaborate with a broad range of engineering teams.

##### Preferred Qualifications

- Exposure to iOS and macOS (end user, administrator, and/or developer).
- Involvement in open source technologies and development communities such as FreeBSD and Linux.
- Real world kernel and/or hypervisor programming experience.
- Experience designing and implementing security policy languages.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.88 Senior Cellular Virtual Platform Developer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Cellular Virtual Platform Developer |
| 팀/조직 | Software and Services |
| 근무지 | Bengaluru, India |
| 경력 요건 | 4 to 14 years of experience in virtual platform development, including Virtual Prototyping, IP modeling (e |
| 고용형태 | Standard |
| 게시일 | 2026-10-15 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200688686/senior-cellular-virtual-platform-developer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The people here at Apple don’t just build products— they craft the kind of wonder that has revolutionized entire industries. It’s the diversity of those people and their ideas that inspires the innovation that runs through everything we do, from amazing technology to industry-leading environmental efforts. Imagine what you could do here. Join Apple, and help us leave the world better than we found it. A job at Apple is unlike any other you’ve had. You will be challenged. You will be inspired. And you’ll be proud. At Apple, great ideas have a way of becoming great products, services, and customer experiences very quickly. Bring passion and dedication to your job and there's no telling what you could accomplish. 

Join the Wireless Technologies and Ecosystems Engineering (WTE) team and be part of an outstanding team of engineers, working with multi-functional teams to drive innovation and develop products used by millions worldwide We build and seamlessly integrate technologies that enriches peoples' lives and deliver the best user-experience.

##### Description

We are looking for an experienced virtual prototype engineer who can help us in deploying virtual prototype solutions for next generation cellular and connectivity products. Candidate must have an excellent record of efficiently developing Virtual Platform IP models for complex SOCs.

##### Responsibilities

As a member of the simulation team you will be involved in the Virtual Prototype development for the SoC for the purpose of cellular software development. You will closely collaborate with system engineering, SOC and SW teams. Job also includes integration of cycle accurate CPU subsystems for profiling activities, performance modelling, creation of hybrid simulation and speed optimisation. You will be involved in the IP modelling, test bench development, subsystem integration and developing low level driver for VP platform verification. Additionally, you will closely engage in the SW bring-up on the simulation platform and provide support to the SW team. Candidate should possess strong interpersonal skills and the ability to thrive in dynamic work environment.

##### Minimum Qualifications

- BE/B.Tech or M.Tech in Electronics Engineering, or an equivalent degree.
- 4 to 14 years of experience in virtual platform development, including Virtual Prototyping, IP modeling (e.g., SystemC or similar languages), platform integration, and verification for complex SoCs.
- Strong programming proficiency in C/C++ and scripting experience with Python.
- Hands-on experience with test bench development, subsystem integration, and developing test cases for VP platform verification.
- Proven ability to support software bring-up on simulation platforms and assist software teams in a dynamic environment.
- Strong debugging, analytical, and problem-solving skills.
- Excellent interpersonal and collaboration skills, with a track record of working effectively across multiple cross-functional teams (such as System Engineering, SoC, and SW teams).
- Proficient in using AI tools like Claude for coding, debugging, and automation, with hands-on experience building AI agents that make simulation workflows faster and more efficient
- Strong experience with Git and GitHub, including branching, code reviews, and CI/CD

##### Preferred Qualifications

- Deep understanding of CPU architectures and subsystems, complex SoC architecture, and hardware/software interfaces.
- Experience with the integration of cycle-accurate CPU subsystems for profiling activities, performance modeling, hybrid simulation, and simulation speed optimization
- Understanding of cellular domain concepts is an added advantage, including familiarity with 3GPP standards or working experience with L1/L2 layers.

### 3.89 Senior Linux System Engineer - ACS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Linux System Engineer - ACS |
| 팀/조직 | Hardware, Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2022-10-31 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200440680/senior-linux-system-engineer-acs |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Build and solve Linux production systems at scale. Multi-datacenter deployment and supporting a large-scale Linux environment with heterogeneous hardware. Build automation tools and scripts using Bash, Python, Go, etc. Design and support orchestration pipeline using Ansible and Puppet. Familiarity with Hadoop and its ecosystem Hive, Pig, Spark, HDFS, HBase, Oozie, Zookeeper, etc will be useful in this role. Fix and address issues with UNIX and TCP/IP network stack components. Design and support Linux systems (RedHat/OEL/CentOS etc) including automated OS installation, Linux certification, compile and validate various kernels, package management, OS lifecycle management, diagnostic, and performance troubleshooting/profiling.

##### Description

- This is Senior Linux system Engineer position with dedicated focus on E2E system validation

- Build, Automate and support critical infrastructure supporting applications used across multiple teams

- Run different automation pipelines in the large ecosystem, including provision, orchestration, and monitoring on  
   Linux baremetal and Linux Virtual Machines

- Collaborate across teams to run workloads and analyze/debug data

- Evolve and modify the Analytics Platform based on requirements

- Write code, tests, documentation, participate in code reviews

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.90 Senior Software Engineer, ML Build & Release Quality - Private Cloud Computing

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Software Engineer, ML Build & Release Quality - Private Cloud Computing |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 10 or more years in release engineering, build infrastructure and production releases |
| 고용형태 | Fixed |
| 게시일 | 2026-08-06 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200676213/senior-software-engineer-ml-build-release-quality-private-cloud-computing |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple Service Engineering is seeking an exceptional Senior Software Release Engineer to take on a high visibility, high impact role at the center of our next-generation datacenter and Private Cloud Compute initiatives. This is a role for a senior engineer who wants to define how world-class distributed systems are tested, validated, and scaled at one of the most ambitious infrastructure efforts in the industry.

You will be a technical leader and key contributor to the foundation of Apple's future cloud architecture, working directly with the systems that power Apple Intelligence and Private Cloud Compute. You will drive critical testing and validation initiatives across highly performant, energy efficient platforms built on Apple Silicon, and will play a central role in ensuring the quality, reliability, and scalability of next-generation datacenter technology that reaches hundreds of millions of people.

##### Description

As a Senior Software Release Engineer on the Private Cloud Compute team, you will be responsible for driving the test strategy, automation infrastructure, and validation frameworks that underpin some of Apple's most critical and technically complex distributed systems. You will operate at the intersection of hardware and software, working across the full stack to ensure that next-generation datacenter technology is performant, reliable, and ready to scale.

You will be expected to bring senior-level technical leadership to every initiative you own, from defining test architecture to driving resolution of the most complex system-level issues. You will collaborate directly with hardware and platform teams to validate novel compute platforms before they reach production and will build the tooling and automation infrastructure that enables the broader engineering organization to move with speed and confidence.

In this highly collaborative and cross-functional role, you will partner with architecture teams, SOC architects, platform engineers, and software teams across Apple to adapt, validate, and scale software on novel compute platforms. If you are a senior engineer who thrives on solving hard problems, owning critical initiatives end-to-end, and building systems that have never been built before, this is the role for you.

##### Responsibilities

- Responsible for daily build qualification and recommendations to staging and production
- Own the build pipeline for LLM on Private Cloud Compute
- Manage model weights across OS release trains and faster server-side model updates
- Automate staged rollouts across OS releases and Private Cloud Compute releases
- Partner with Foundation Models, AIML, evals, privacy, security, and OS release teams on major launches
- Lead incident response and postmortems for inference release issues

##### Minimum Qualifications

- 10 or more years in release engineering, build infrastructure and production releases
- BS in Computer Science or equivalent experience. MS or PhD a plus.
- Expertise with large-scale build systems and C++/Swift/Python toolchains
- CI/CD at scale with sharp judgment on cost, cache, and flake reduction
- Track record shipping on tight, non-negotiable deadlines tied to OS or hardware launches

##### Preferred Qualifications

- Experience validating ML or LLM workloads running on hardware accelerators  such as GPUs, NPUs, or Apple Silicon in a cloud or datacenter environment.
- Familiarity with Apple development tools, Swift, or Objective-C.
- Experience building test infrastructure for systems at the hardware-software  boundary, including firmware, drivers, or low-level platform software.
- Knowledge of energy efficiency and performance profiling techniques for high performance computing workloads.
- Experience contributing to or defining test strategy at an organizational  level, not just within a single team or product area.
- Prior experience working in a private cloud, hyperscale datacenter, or edge compute environment.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.91 Senior Software Engineer, System Performance

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Software Engineer, System Performance |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 5 years of Software Development Experience |
| 고용형태 | Fixed |
| 게시일 | 2026-11-16 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695312/senior-software-engineer-system-performance |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The cloudOS Engineering team is looking for an exceptional system software engineer with a focus on performance to develop and optimize software and services that power the next generation of server platforms powering Apple Services.

In this highly collaborative role, you will be at the center of multiple efforts that utilize hardware acceleration for machine learning and high-performance computing workloads hosted on Apple’s Private Cloud Compute Infrastructure and powering pivotal end-user experiences such as Apple Intelligence. You will be part of a team whose work spans across the stack, from firmware to the full stack of software and application services. You will partner with teams across Apple to adapt, tailor, and scale software and influence hardware platforms for novel compute platforms and will help to build the foundation of our future cloud architecture.

We are looking for someone with proven mastery at understanding performance-critical interactions and building scalable, highly performant, energy-efficient systems.

##### Description

The cloudOS System Performance team is responsible for developing software, services and tools that enable our clients to build and run highly available, performant and scalable software for all our supported OSes.

We do this by building observability to identify aspects that are critical to performance and then driving efforts to optimize for performance. We work across the software and services stack, collaborating with teams who develop and run services for Apple as well as core platform teams responsible for providing the OS. We leverage the experience gained from this collaborative process of continuous improvement to influence our partner teams in hardware, architecture, software and services areas to share future platforms to meet our customer needs.

This is a unique opportunity to work across the firmware, software and services areas in Apple’s data-center platform stack. This role will entail identifying, isolating and resolving aspects of systems performance across all layers of the stack from microcontroller firmware level all the way up to the services application layer. You will work in a collaborative, fast-paced team, delving into areas across the software and services stack, with the goal of maximizing the operational capacity and efficiency for the platform.

We're looking for someone with a strong foundation in systems programming, a genuine interest and curiousity in the area of system performance paired with the drive to learn quickly and join a high-paced and experienced team.

You should have a strong mix of education and practical experience with a real passion for diving head first into challenging problems.

You are skilled at the art of communicating and enjoy it.

##### Responsibilities

- Analyze software and hardware execution logs to identify regions critical to performance.
- Associate a root-cause or identify interactions that result in reduced performance.
- Collaborate with partner teams to identify approaches to address reduction in performance.
- As applicable, develop new software or modify existing software such that performance issues are addressed.
- Execute the performance improvement roadmap and provide periodic updates to leadership and cross functional teams.

##### Minimum Qualifications

- 5 years of Software Development Experience.
- Bachelors or Masters in Computer Science, Computer Engineering, or equivalent experience.
- Experience in developing System Software.
- Strong knowledge of Operating Systems and Computer Architecture.
- Passion for Building and Optimizing High Performance, Energy Efficient Services (at Data-Center Scale).
- Excellent communication skills.
- Creative, collaborative, and product-focused.

##### Preferred Qualifications

- Experience with maximizing inference performance at data-center scale.
- Familiarity with performance aspects of virtualization and containerization technologies.
- Experience with building performance-oriented observability services.
- Experience with building software to optimize for perf/watt and perf/capacity.
- Experience with Linux-based AI accelerator (GPUs, TPUs, ASICs) platforms.
- Experience with Swift and Apple development tools.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.92 Senior Software Engineer: CloudOS Build Quality and Release

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Software Engineer: CloudOS Build Quality and Release |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 8+ years of experience in software quality engineering, release engineering, or build and release management |
| 고용형태 | Fixed |
| 게시일 | 2026-11-16 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695247/senior-software-engineer-cloudos-build-quality-and-release |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple Service Engineering is seeking an exceptional Senior Software Release Engineer for a high-visibility, high-impact role at the center of our next-generation datacenter and cloudOS initiatives.

This role is for a senior engineer who wants to define how world-class distributed systems are built, tested, validated, and released at scale. You will be a technical leader and key contributor to the foundation of Apple's future cloud architecture, working directly with the systems that power Apple Intelligence and Private Cloud Compute. 

You will drive critical testing, validation, and release initiatives across highly performant, energy-efficient platforms built on Apple Silicon. You will play a central role in ensuring the quality, reliability, and scalability of datacenter technology that reaches hundreds of millions of people.

##### Description

As a Senior Software Release Engineer on the cloudOS release team, you will drive the test strategy, automation infrastructure, and validation frameworks behind some of Apple's most critical and technically complex distributed systems.
You will work at the intersection of hardware and software, across the full stack, to ensure that next-generation datacenter technology is performant, reliable, and ready to scale. You will bring senior-level technical leadership to every initiative you own, from defining test architecture to resolving the most complex system-level issues. You will partner with hardware, platform, architecture, and SOC architecture teams, as well as software teams across Apple, to adapt, validate, and scale software on novel compute platforms before they reach production. You will also build the tooling and automation frameworks that lets the broader engineering organization move with speed and confidence.
If you are a senior engineer who thrives on hard problems, owns critical initiatives end-to-end, and wants to build systems that have never been built before, this is the role for you.

##### Responsibilities

- Own daily build qualification and issue go/no-go recommendations for staging and production.
- Identify gaps in the quality and release process, and drive continuous improvements that increase efficiency.
- Developing automated verification of the product using agentic AI.
- Keep releases on schedule by proactively surfacing and resolving risks before they cause slips.
- Design and build highly efficient systems that shift quality left and catch issues earlier in the development cycle.
- Partner with cross-functional teams to deliver smooth, high-quality releases.
- Lead incident response and postmortems for inference release issues, and drive follow-up actions to closure.
- Represent the team in cross-org forums, as expected of a senior role.
- Originate ideas for improvement and carry them through to completion.
- Utilizing agentic coding, including experience designing, building, and operating AI agents that write, modify, and test code with minimal human intervention.

##### Minimum Qualifications

- Bachelor's degree in Computer Science, Engineering, or a related field, or equivalent experience.
- 8+ years of experience in software quality engineering, release engineering, or build and release management.
- Proven experience designing and developing test and automation frameworks (for example, in Python, Swift, or Go) that scale across teams.
- Building and operating agentic and verification systems at massive scale, including experience with high-volume parallel execution, reliability, observability, and cost control across large codebases and fleets.
- Hands-on experience with CI/CD pipelines, build qualification, and release processes for staging and production environments.
- Hands-on experience building Test frameworks and Tool development.
- Good understanding of AI/ML concepts, with experience applying AI to improve efficiency, such as automated triage, failure analysis, test generation, or release-risk prediction.
- Strong debugging and root-cause analysis skills across complex distributed systems.
- Experience leading incident response and writing blameless postmortems, with follow-ups driven to closure.
- Track record of shifting quality left by building tooling and checks that catch issues early in the cycle.
- Excellent communication skills, with the ability to represent the team in cross-functional and leadership forums.
- Demonstrated ownership: able to take an idea from proposal through delivery.
- Experience building evaluation harnesses, test oracles, and validation pipelines that confirm correctness before changes are accepted.

##### Preferred Qualifications

- Familiarity with observability and log analytics tools such as Splunk, Grafana, or Prometheus.
- 5+years of experience working with a building or testing Operating Systems
- Familiarity with infrastructure as code and datacenter or cloud operating environments.
- Experience building dashboards and reporting for release health, quality trends, and executive visibility.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.93 Senior System Security Software Engineer, Platform Attestation

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior System Security Software Engineer, Platform Attestation |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 7+ years of experience |
| 고용형태 | Standard |
| 게시일 | 2026-09-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200684879/senior-system-security-software-engineer-platform-attestation |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The cloudOS System Software Engineering team is at the forefront of developing secure server software and is responsible for building the Apple Silicon server platform that powers Private Cloud Compute. We own the trust boundary between the physical hardware in our data centers and the services that run on it: before a node can serve a user request, we cryptographically prove its authenticity and integrity. We are looking for an exceptional security engineer with experience architecting and developing low-level, secure software to build new technologies to support Apple’s product security and customer privacy principles.

In this role, you will be part of a team that builds and maintains system software such as kernel drivers, runtime libraries, frameworks, and daemons, and you will own the attestation architecture for the server platform. You will bring new chassis designs into attestation from the ground up, defining what is measured, how component identities are sealed during manufacturing, and how they are verified after deployment. And you will build the services that turn those measurements into one authoritative answer to whether every machine in our data centers is in a known good state.

The right candidate will have a successful track record of securing compute platforms and building end-to-end security solutions. You should have a strong mix of educational and practical experience, be comfortable working from silicon and firmware up through the services that verify them, and have a passion for diving head first into challenging problems.

##### Description

You will work cross-functionally with security teams throughout Apple as well as system software, platform design, SOC architects, manufacturing, data center operations, and cloud services teams to develop and integrate best in class hardware, software, and services. You will be responsible for the security of the platform that powers the next generation of data centers.

This position requires someone with strong technical strengths and an enthusiastic drive to secure systems by showing how they can be broken. Our controls have to hold against a remote attacker and against someone with physical access to a chassis who wants a modified machine to look genuine.

We are a dynamic, growing team spanning many disciplines, and we expect members to be willing to step out of their comfort zones to contribute to team objectives. A successful engineer in this role is one that is happy to have a wide breadth of influence as well as deep focus areas in the context of a rapidly evolving project.

##### Responsibilities

- Own the attestation architecture and strategy for the server platform, and extend the chassis attestation chain to every component that carries firmware.
- Bring new chassis designs into attestation from the ground up, working with silicon, platform design, and manufacturing partners to define measurements, seal component identities into a signed manifest, and verify them in the field.
- Develop the on-node attestation software, and partner with the teams building the services that verify its results continuously across the fleet.
- Review code and designs, document end-to-end security models, and perform security assessments on systems software and services.

##### Minimum Qualifications

- 7+ years of experience.
- Proficiency in C/C++.
- Background in developing and maintaining code security-critical codebases.
- Understanding of applied cryptography, cryptography hardware, and key management, including PKI and HSM-backed certificate issuance.
- Experience with mutual authentication and hardware-based attestation, including Secure Boot, firmware measurement, and challenge-response protocols.
- Strong understanding of hardware/software interactions and low-level software.

##### Preferred Qualifications

- Background in definition and design of secure embedded systems, and in bringing new hardware platforms from manufacturing into production.
- Experience with server component firmware, such as ARM SoC architecture, baseboard management controllers, system-management microcontrollers, and power delivery.
- Understanding of past, current, and emerging security exploit types targeting low-level systems, including physical and insider attacks on data center hardware.
- Experience building and operating production services that verify security posture across a large fleet and detect drift over time.
- Experience with Swift, Objective-C, and Apple development tools.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.94 Software Engineer - Private Cloud Compute, On-Device Client Frameworks

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer - Private Cloud Compute, On-Device Client Frameworks |
| 팀/조직 | Software and Services |
| 근무지 | London, United Kingdom |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-26 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200670286/software-engineer-private-cloud-compute-on-device-client-frameworks |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Private Cloud Compute (PCC) team builds Apple's privacy-preserving cloud inference platform — the system that lets generative-AI features on iPhone, iPad, Mac, and Vision Pro reach into the cloud without compromising user privacy. We are looking for a Software Engineer to join the team that builds the on-device client side of that pipeline: the system frameworks and sandboxed services that every Apple Intelligence and Foundation Models request flows through before it ever leaves the device.

This is system-level Apple platform work. You will design and ship the Swift frameworks that turn high-level inference requests into a compact wire protocol, manage long-lived connections, stream multimodal output back to client apps - all under strict process isolation and privacy guarantees. Your code will run on every device that uses Apple Intelligence — and the bar for correctness, performance, and privacy is set accordingly.

##### Description

You will be a key contributor to the Swift frameworks and XPC services that connect on-device apps and system daemons to PCC. Day-to-day responsibilities include:

Designing and evolving the on-device client SDKs and the XPC services they sit behind, balancing API ergonomics for client teams with the strict process-isolation and attestation guarantees required by PCC.
Implementing high-throughput, low-latency request paths: protobuf serialization of inference payloads, payload compression, multi-turn session state and lifecycle, retry/cancellation semantics, and streaming of incremental model output back to clients.
Owning concurrency and resource management across async/await, AsyncStream, and GCD — including correct cancellation, back-pressure, and lifetime management of long-lived XPC connections.
Building the telemetry, signposts, and privacy-audited logging that let on-call engineers diagnose request failures across device, cloud, and inference layers without exposing user data.
Collaborating closely with the PCC server-side, Foundation Models, attestation, and platform-frameworks teams; writing design documents, leading reviews, and mentoring engineers on Apple platform fundamentals.
Profiling on real hardware with Instruments and driving down memory, latency, and energy costs in the request path — these libraries run on every device, on every inference, so every microsecond matters.

##### Minimum Qualifications

- Experience developing complex, system-level frameworks, daemons, or background services for iOS and macOS (beyond standard UI-focused app development).
- Strong programming proficiency in Swift, alongside experience with Objective-C or C/C++ for lower-level system integration.
- Deep understanding of concurrency (Swift Concurrency, GCD), memory management, and asynchronous network programming.

##### Preferred Qualifications

- Experience designing or evolving wire protocols (e.g., Protocol Buffers), data-streaming pipelines, or connection management.
- Hands-on experience with Apple's Inter-Process Communication (XPC) to bridge sandboxed applications and system services.
- Familiarity with secure communication protocols, cryptography, or privacy-preserving architectures.
- Working knowledge of ML concepts and frameworks and proficiency in performance profiling with Instruments, and experience implementing robust client-side telemetry and logging using native Apple APIs.
- Familiarity with end-to-end systems that span device, network, and server tiers, and comfort reasoning about failure modes across that boundary.

### 3.95 Software Engineer — Triage Intelligence and Debug Engineering

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer — Triage Intelligence and Debug Engineering |
| 팀/조직 | Software and Services |
| 근무지 | London, United Kingdom |
| 경력 요건 | 본문에 연차 명시 없음 |
| 게시일 | 2026-08-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200677256/software-engineer-triage-intelligence-and-debug-engineering |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Triage Intelligence and Debug Engineering team operates at the deepest layers of Apple's software stack, with a mandate that spans the entire product ecosystem. The work we do directly shapes the reliability of over 2 billion active Apple devices — every crash triaged, every panic root-caused, and every automated pipeline we build contributes to the OS stability that hundreds of millions of people depend on every day. We partner closely with engineering teams across Apple to drive that reliability end-to-end, influencing how the entire organization detects, understands, and resolves systemic failures.

##### Description

We are looking for a curious and motivated Software Engineer with a passion for OS internals, automation, and intelligent systems. The impact of this role is broad and direct — your investigations will uncover failures affecting Apple's entire device ecosystem, your contributions will touch software running across iPhone, Mac, and Apple Silicon, and the automation pipelines you help build will shape how reliability engineering scales across Apple. You will dig into the operating system to understand the true origin of crashes and panics — not just the symptom at the top of a stack trace, but the underlying system-level conditions that caused it. You will operationalize that understanding by encoding triage logic into automation pipelines, and explore how ML and AI techniques can make those pipelines smarter over time. You will collaborate across Software, Hardware, and Silicon Engineering teams to drive issues all the way to resolution. This role is a strong fit for an engineer who is eager to learn how operating systems work at a deep level, excited to build scalable automation and intelligent tooling, and motivated by seeing their work have real, measurable impact.

##### Responsibilities

- Triage crashes and panics across Apple's OS stack by analyzing crash logs, kernel panics, and core dumps to isolate root cause
- Collaborate with Software, Hardware, and Silicon teams to propose fixes, close coverage gaps, and drive issues to resolution
- Encode triage logic into automation pipelines so future instances are classified and escalated without manual intervention
- Apply ML and AI techniques — crash clustering, anomaly detection, pattern recognition — to build smarter triage pipelines
- Build debug tooling, scripts, and CI/CD integrations that surface OS-level signals and validate platform stability at scale

##### Minimum Qualifications

- Foundational understanding of OS internals: process and thread lifecycle, virtual memory, scheduling, synchronization, and system calls
- Ability to read and reason through crash reports and kernel panics — backtraces, register state, and basic memory analysis
- Hands-on experience with debugging tools such as LLDB, GDB, or InstrumentsProficiency in Python for scripting, automation, and test infrastructure

##### Preferred Qualifications

- Working knowledge of C and/or Swift for debug tooling or system-level development
- Exposure to automation frameworks, CI/CD pipelines, or scalable test systems
- Experience applying ML or AI techniques to systems problems — crash clustering, log anomaly detection, failure classification, or intelligent alert prioritization
- Familiarity with LLMs or generative AI tooling in an engineering context — prompt engineering, RAG pipelines, or AI-assisted debugging workflows
- Prior coursework or project experience in OS internals, systems programming, or low-level debugging
- Familiarity with Apple platform internals: XNU kernel, Darwin subsystems, IOKit, libdispatch, or dyld
- Contributions to automation frameworks or developer tooling that improved engineering productivity
- Experience or interest in collaborating across silicon, firmware, or platform systems teams
- Enthusiasm for building tools and systems that empower other engineers

### 3.96 Software Engineer, OS and System Services

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer, OS and System Services |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 5+ years of software engineering experience |
| 고용형태 | Standard |
| 게시일 | 2026-08-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200676709/software-engineer-os-and-system-services |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Apple Cloud Engineering team is looking for an exceptional software engineer to build and integrate software to orchestrate workloads across highly performant and energy efficient systems that will power the next generation of data centers. 

In this highly collaborative role, you will be at the center of multiple efforts to utilize hardware acceleration for machine learning and high performance computing workloads. You will be part of a team that builds and maintains system software such as kernel drivers, runtime libraries, frameworks, and daemons that will power the next generations of data centers. You will partner with teams across Apple to adapt, tailor, and scale software on a novel compute platform and will help to build the foundation of our future cloud architecture. 

We are looking for someone with proven mastery building and managing scalable, resilient systems. You should have a strong mix of education and practical experience with a real passion for diving head first into challenging problems.

##### Description

We are seeking a skilled Software Engineer to join our System Software Team focused on optimizing and maintaining the core infrastructure of our data center environments. You will work cross-functionally with architecture, platform design, SOC architects, and software teams to develop and integrate best in class hardware, software, and services. You will be responsible for building and maintaining system infrastructure that powers the next generation of data centers. You will ensure high quality and agility with unit tests, integration tests and performance tests. You will occasionally go on-call to support the high quality software you deploy.

You are the right match if: 

You possess strong skills in software design and programming. 
You are passionate about developing new features, maintaining existing code, fixing bugs. 
You have strong problem-solving skills.
You are skilled at the art of communicating and enjoy it

##### Minimum Qualifications

- 5+ years of software engineering experience
- Proficiency in C/C++
- Strong knowledge of operating system and firmware development fundamentals
- Passion for software architecture, APIs, and high performance extensible software
- Excellent communication skills
- Creative, collaborative, and product-focused
- Bachelors or Masters in Computer Science, Computer Engineering, or equivalent experience.

##### Preferred Qualifications

- Good grasp of system integration and passion for new hardware bringup
- Experience with fleet software management (configuration management, software deployment, OTA) and debugging software at scale
- Experience with AI accelerators (GPUs, TPUs, ASICs)
- Good understanding of networking protocols, crypto key exchange algorithms, and/or distributed systems is a plus
- Experience with Swift, Objective-C and Apple development tools
- Demonstrated innovative and creative thinking capabilities

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.97 Sr. System Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Sr. System Software Engineer |
| 팀/조직 | Hardware |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 5+ years of hands-on experience designing, building, and deploying robotic systems that encompass both hardware and soft |
| 고용형태 | Standard |
| 게시일 | 2026-01-12 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200640729/sr-system-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join a team of passionate and creative engineers dedicated to building technologies that will shape the future. We are a cross-functional group that thrives on collaboration, innovation, and tackling challenging problems to create products that are both profoundly useful and delightful to use. Our work lies at the intersection of groundbreaking hardware, software, and design, and we are looking for a key contributor to help us explore what's possible.

We are seeking a versatile Sr. Software System Engineer with end-to-end expertise to accelerate the exploration of new concepts. In this role, you will be responsible for the entire lifecycle of complex concepts, from initial hardware design and sensor integration to software development and the application of machine learning. You are a builder at heart, someone who can seamlessly navigate the stack from low-level firmware to high-level applications to bring innovative ideas to life.

##### Description

As a Sr. Software Systems Engineer, you will be a critical member of a multi-disciplinary team, responsible for rapidly prototyping and validating novel concepts. Your work will directly influence future product direction by demonstrating the viability and potential of new technologies.

##### Responsibilities

- Designing, integrating, and testing multimodal sensor systems (e.g., cameras, LiDAR, IMUs)
- Developing and implementing low-latency perception and sensor fusion algorithms.
- Designing and building precision electromechanical systems for actuation and control.
- Writing low-level firmware, device drivers, and working with real-time operating systems (RTOS).
- Applying machine learning (ML) models to solve complex problems in perception, calibration, and control.
- Rapidly prototyping intuitive user interfaces for human-device interaction
- Collaborating closely with experts in machine learning and mechanical design to define and achieve project goals.

##### Minimum Qualifications

- Bachelor’s degree in Robotics, Mechatronics, Mechanical Engineering, Electrical Engineering, Computer Science, or equivalent practical experience.
- 5+ years of hands-on experience designing, building, and deploying robotic systems that encompass both hardware and software components.
- Experience programming in C++ and/or Python for robotics applications.

##### Preferred Qualifications

- Proven experience in system integration, bringing together complex hardware (sensors, actuators) and software (firmware, control, perception) into a functional whole.
- Experience with a variety of sensor modalities (e.g., cameras, LiDAR, IMUs, depth sensors) and developing perception algorithms for object detection, tracking, or localization.
- Strong understanding of electromechanical systems, motor control theory, and implementation of real-time control systems.
- Proficiency with embedded systems development, including firmware, real-time operating systems (RTOS), and low-level device drivers.
- Experience applying machine learning (ML) techniques to robotics problems such as perception, sensor fusion, or adaptive control.
- Experience in rapid prototyping and building user interfaces or interaction models for human-robot interaction (HCI).
- Master’s or PhD in Robotics, Mechatronics, Computer Science, or a related field.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.98 Staff/Sr. Software Engineer, Performance Testing Platform

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Staff/Sr. Software Engineer, Performance Testing Platform |
| 팀/조직 | Machine Learning and AI |
| 근무지 | Santa Clara, United States; Seattle, United States |
| 경력 요건 | 5+ years of experience in software development, including designing, building, and operating large-scale distributed sys |
| 고용형태 | Standard |
| 게시일 | 2026-10-01 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200686889-3760/staff-sr-software-engineer-performance-testing-platform |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Performance Team within Developer Experience builds the infrastructure that lets developers test, measure, and trust the performance of Apple's search capabilities before they ship. We're looking for an experienced software engineer to help build and scale a performance testing platform used across the org — one that gives developers confidence that results measured in a dev environment reflect what will happen in production. You'll work closely with product and information intelligence teams to deliver infrastructure that's reliable, scalable, and efficient, powering Apple products for billions of users.

##### Description

We build the infrastructure that lets developer teams across Search test, measure, and validate the performance of features before they reach billions of Siri users. Our platform captures and replays production-scale traffic so developers can load-test changes in a dev environment and trust that the results are indicative of production behavior. We apply statistical analysis to model how latency, throughput, and resource usage shift from dev to production, helping teams catch performance regressions before they ship. You'll have the opportunity to work with systems processing massive volumes of traffic and results data, with a scale and complexity few teams encounter.

##### Responsibilities

- Design, develop, and operate the performance testing platform that lets developers across Search load-test and validate infrastructure changes before they reach production
- Build and improve traffic capture/replay and load-generation tooling, along with the pipelines that process the resulting performance data at scale
- Apply statistical analysis to project how performance results measured in dev environments will translate to production, and to detect regressions before rollout
- Collaborate closely with product, search, and information intelligence teams to define infrastructure requirements and deliver robust solutions
- Ensure the health and performance of critical infrastructure by monitoring key metrics, troubleshooting complex issues, and participating in an on-call rotation

##### Minimum Qualifications

- 5+ years of experience in software development, including designing, building, and operating large-scale distributed systems and backend infrastructure
- Strong interest in building performance tooling
- Strong software engineering fundamentals in data structures, algorithms, and system design
- Excellent communication and collaboration skills to work effectively with cross-functional teams
- BS, MS, or Ph.D. in Computer Science or a related field, or equivalent experience

##### Preferred Qualifications

- Statistical/analytical experience projecting how dev-environment results map to production behavior (regression analysis, capacity modeling)
- Hands-on experience designing load test frameworks: traffic capture/replay, configurable load shapes, concurrency control
- Experience with observability tooling for root-causing performance regressions
- Familiarity with Kubernetes, workflow orchestration and CI/CD pipelines for automating test infrastructure

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.99 System Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | System Software Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 4+ years of software engineering experience |
| 고용형태 | Standard |
| 게시일 | 2026-08-10 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200676716/system-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The cloudOS team is responsible for all facets of delivering OS and system services on Apple silicon servers, including driving hardware and software initiatives to enable new Apple silicon-based systems in data centers.

##### Description

The Cloud OS System Software Team is looking for an exceptional software engineer to build and integrate software to orchestrate workloads across highly performant and energy efficient systems that will power the next generation of data centers. 

In this highly collaborative role, you will be at the center of multiple efforts to utilize hardware acceleration for machine learning and high performance computing workloads. You will be part of a team that builds and maintains system software such as  runtime libraries, frameworks, and daemons that will power the next generations of data centers. You will partner with teams across Apple to adapt, tailor, and scale software on a novel compute platform and will help to build the foundation of our future cloud architecture. 

We are seeking a skilled Software Engineer to join our System Software Team focused on optimizing and maintaining the core infrastructure of our data center environments. You will work on enhancing operating system performance, scalability, and reliability, ensuring seamless operations for large-scale distributed systems.

If you’re passionate about  system engineering and optimizing OS performance at scale, we’d love to hear from you!

##### Responsibilities

- Develop, maintain, and optimize  OS-level components for data center infrastructure.
- Collaborate with cross-functional teams to improve performance, security, and resource efficiency across distributed systems.
- Troubleshoot and resolve low-level OS issues, networking bottlenecks, and hardware-software integration challenges.
- Contribute to the development of automation, monitoring, and diagnostic tools to improve system reliability.
- Participate in code reviews, design discussions, and architectural decisions related to OS-level services.
- Stay up to date with emerging OS technologies, virtualization, and containerization trends in data center environments.
- Design, implement, and maintain system daemons that manage hardware components and host processes
- Implement robust fault detection and recovery mechanisms for hardware and daemon failures.

##### Minimum Qualifications

- 4+ years of software engineering experience
- Proficiency in one of C/C++, Obj-C, Swift
- Strong knowledge of OS architecture, and low-level system components.
- Passion for software architecture, APIs, and high performance extensible software
- Excellent communication skills
- Creative, collaborative, and product-focused
- Solid understanding of Linux or Apple OS system programming, including process management, IPC, signals, and daemon lifecycle.
- Bachelors or Masters in Computer Science, Computer Engineering, or equivalent experience.

##### Preferred Qualifications

- Familiarity with init systems (systemd, launchd, upstart) and service orchestration.
- Knowledge of distributed systems, cloud computing, and large-scale data center infrastructure is a plus.
- Experience with Swift, Objective-C and Apple development tools
- Experience with AI accelerators (GPUs, TPUs, ASICs) or distributed systems
- Knowledge of container technologies (Docker, Kubernetes) and AI workload orchestration.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.100 System Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | System Software Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cambridge, United Kingdom |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-04-14 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200657776/system-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you can do here. At Apple, new ideas have a way of becoming extraordinary products very quickly. Bring passion and dedication to your job, and there’s no telling what we can accomplish together.. Do you love crafting elegant solutions to highly complex challenges? Can you intrinsically see the importance in every detail? At Apple, our Platform Architecture group is responsible for connecting our hardware and software into one unified system. Join this team, and you’ll collaborate with engineers across Apple to build and deploy forward-looking prototype systems that contribute to the development of our world renowned hardware and software architecture. You and your team will confirm that every product we make performs exactly as intended. Together, our work will be the reason millions of customers feel they can trust their devices every single day.

##### Description

Apple’s Platform Architecture group is seeking a systems engineer to build high performance functional models of advanced SoC designs and to help bridge the gap between Software and Hardware, influencing performance improvements, power efficiency, security, and the programming ease of Apple products.

##### Minimum Qualifications

- Prototype and analyze architecture and operating system proposals.
- Interface kernels and drivers with processor & SoC models.
- Work closely with cross-functional teams across product groups.

##### Preferred Qualifications

Promote new opportunities and techniques with other groups.

### 3.101 System Software Engineer - Debug Technologies

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | System Software Engineer - Debug Technologies |
| 팀/조직 | Software and Services |
| 근무지 | Beaverton, United States |
| 경력 요건 | 3+ years working on operating system level features or equivalent experience |
| 고용형태 | Standard |
| 게시일 | 2026-10-12 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200688603/system-software-engineer-debug-technologies |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Debug Technologies team builds the in-system debugging and failure observability solutions that keep every Apple platform running reliably — from pre-silicon simulation through shipped products. 

We're looking for software and firmware engineers with operating systems experience who want to work hands-on across the Core OS stack. You'll help shape how Apple diagnoses and resolves issues, both inside our development workflows and out in the field with customers.

##### Description

You'll develop silicon- and system-level features that make debugging and field failure diagnostics faster and more precise, build and improve low-level debugging tools, and strengthen the infrastructure that supports system-level debugging at scale. Your work will touch every phase of a system's life — from pre-silicon simulation and new silicon bring-up to systems already in customers' hands — and you'll help define future system architectures with observability and diagnosability in mind.

##### Responsibilities

- Write code and develop new operating system features that improve internal debugging experiences and customer crash diagnostics
- Debug and root-cause real-world failures alongside other engineers
- Recommend future system and software architectures with failure observability in mind
- Build and improve internal infrastructure to scale the capture, triage, and reporting of customer issues
- Interview candidates to help grow the team

##### Minimum Qualifications

- 3+ years working on operating system level features or equivalent experience
- Solid understanding of operating systems fundamentals
- Experience developing or debugging on embedded systems
- Proficiency in C, C++, or Swift programming
- Experience working with GenAI
- Bachelor's degree in Computer Science, Computer Engineering, Electrical Engineering, or equivalent experience/skills

##### Preferred Qualifications

- Strong communication and interpersonal skills
- Ability to navigate ambiguity and constraints as a self-starter

### 3.102 Systems Power Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Power Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States; San Diego, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-08 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200698281-0836/systems-power-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

If you are passionate about power efficiency and shaping the future of Apple’s products, then this is the role for you!

In this role, you’ll play a key part in influencing the design and implementation of Apple’s latest features, technologies, and platforms, ensuring they are optimized for power efficiency. You’ll work closely with cross-functional teams as new hardware and software is designed and collaborate to reduce power consumption without compromising performance or user experience.

Our mission is to innovate continuously in the area of power efficiency, enabling developers to build powerful apps on a robust platform - while helping our customers get the most out of every charge. The energy savings you help achieve will contribute to a better experience for our users and a more sustainable planet!

##### Description

As a member of the System Power team, you’ll collaborate closely with cross-functional teams across hardware and software to optimize power usage for Apple products. Your work will directly influence how hardware and software are developed to be energy efficient at scale. You’ll champion power efficiency for new products, technologies, and features through data analysis, well-crafted experimentation, and power modeling. You’ll also develop tools to triage power issues, analyze larger-scale analytics data to identify trends and hotspots impacting battery life.

##### Responsibilities

- Champion power efficiency across Apple’s products to ensure best-in-class battery life and thermals for new products and software.
- Shape product development throughout the design lifecycle, ensuring power-conscious implementation decisions from concept to launch.
- Lead cross-functional investigations to identify and eliminate power inefficiencies, driving measurable battery life gains and enabling new user experiences.
- Identify critical battery life opportunities for unreleased features and spearhead high-impact engineering initiatives using advanced power modeling.
- Deliver actionable optimization strategies to ensure features and products achieve ambitious power targets.
- Design well-crafted experiments and instrument builds on prototype hardware to validate models and quantify power impact.
- Identify, triage, and debug power regressions from bringup to launch. Drive root cause to resolution with HW, FW, and SW teams.

##### Minimum Qualifications

- Strong understanding of hardware components and hardware/software interactions
- Experience with embedded systems
- Excellent debugging/triaging skills
- Excellent spoken and written communication skills
- Ability to independently learn new technologies

##### Preferred Qualifications

- Deep understanding of operating systems and firmware abstractions
- Experience working with many cross-functional teams
- Experience developing scripts/tools to distill and visualize data
- Excellent prioritization skills and focus
- Experience with battery, charging, or thermal behavior

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $142,300 and $263,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.103 Systems Power Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Power Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-01 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200681350/systems-power-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

If you are passionate about energy efficiency, shaping the future of Apple’s software, and want to gain insight into the inner workings of Apple’s operating systems and services, then this is the role for you!

In this role, you’ll play a key part in influencing the design and implementation of Apple’s latest features and technologies, ensuring they are optimized for energy efficiency. You’ll work closely with cross-functional teams to analyze how system services and features consume power and collaborate to make improvements that preserve battery life without compromising performance or user experience.

Our mission is to innovate continuously in the area of energy efficiency, enabling developers to build powerful apps on a robust platform - while helping our customers get the most out of every charge. The energy savings you help achieve will contribute to a better experience for our users and a more sustainable planet!

##### Description

As a member of the System Power team, you’ll collaborate closely with cross-functional teams across hardware and software to optimize power usage for Apple products. Your work will directly influence how hardware and software are developed to be energy efficient at scale. You’ll champion power efficiency for new products, technologies, and features through data analysis, well-crafted experimentation, and power modeling. You’ll also develop tools to triage power issues, analyze larger-scale analytics data to identify trends and hotspots impacting battery life.

##### Responsibilities

- Champion power efficiency across Apple’s products to ensure best-in-class battery life and thermals for new products and software.
- Shape product development throughout the design lifecycle, ensuring power-conscious implementation decisions from concept to launch.
- Lead cross-functional investigations to identify and eliminate power inefficiencies, driving measurable battery life gains and enabling new user experiences.
- Identify critical battery life opportunities for unreleased features and spearhead high-impact engineering initiatives using advanced power modeling.
- Deliver actionable optimization strategies to ensure features and products achieve ambitious power targets.
- Design well-crafted experiments and instrument builds on prototype hardware to validate models and quantify power impact.
- Identify, triage, and debug power regressions from bringup to launch. Drive root cause to resolution with HW, FW, and SW teams.

##### Minimum Qualifications

- Strong understanding of hardware components and hardware/software interactions
- Experience with embedded systems
- Excellent debugging/triaging skills
- Excellent spoken and written communication skills
- Ability to independently learn new technologies

##### Preferred Qualifications

- Deep understanding of operating systems and firmware abstractions
- Experience working with many cross-functional teams
- Experience developing scripts/tools to distill and visualize data
- Excellent prioritization skills and focus
- Experience with battery, charging, or thermal behavior

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.104 Systems SW Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems SW Engineer |
| 팀/조직 | Hardware |
| 근무지 | Madrid, Spain |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-07-14 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200672373/systems-sw-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Human Interface Devices Software team is responsible for delivering high-quality drivers, frameworks and tools supporting sensing technologies across all Apple products. We have deep experience developing systems software and building stacks that enable the best user-experience for Apple’s premiere input sensors. We work closely with Algorithms, Firmware, Design, and UI teams to ensure sensor and software performance is optimized across all layers of the stack.

##### Description

We are looking for an engineer to work on drivers, frameworks, and tools for iOS, macOS, tvOS, watchOS and visionOS. In this role, you will maintain existing software and design new software stacks for future products and sensing technologies. Ideally, you have experience dealing with human factors, care deeply about user experience, enjoy supporting technology investigations, and are comfortable jumping between multiple levels of the software stack.

##### Minimum Qualifications

- Deep experience developing system software such as drivers, libraries or firmware.
- Strong C/C++ and object-oriented programming skills.
- Excellent debugging skills
- Experience with profiling code in both kernel and userspace
- Hands-on experience using agentic AI coding tools (e.g., Claude Code, Copilot Workspace, Cursor, or similar) to write, review, debug, or refactor production code
- Self advised, analytical, and work well in a team environment
- Strong verbal and written communications skills
- Proficiency in English
- BS or MS in CS/CE/EE

##### Preferred Qualifications

- Ability to quickly familiarize yourself with code you've never seen before, and understand the pertinent functionality
- Comfortable working at both higher and lower levels of software
- Experience designing prompts, workflows, or guardrails for agentic AI tools in a systems/firmware context

### 3.105 Systems Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Software Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-02 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697244/systems-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple devices shine by making the most of their resources, constantly deciding what
deserves priority right now and what can wait. The Contextual Power Management
team builds the software that makes those decisions. We use on-device context and
usage forecasts to balance performance, power, and thermals, so customers get the
right experience for the moment without ever having to think about it. Our work spans
customer-facing features like Low Power Mode and the Always-On display, as well as
behind-the-scenes policies that keep devices cool and responsive while also shaping
how they charge and perform background work. Join us, and you'll build the policies
and system primitives behind these experiences, partnering closely with hardware
and software teams across Apple.

##### Description

We are looking for a highly motivated systems software engineer who excels at
understanding and designing complex systems, with strong analytical and
communication skills. You will design and implement the policy infrastructure that
turns on-device context into system-wide decisions, integrating closely with
performance, thermal, and charging software. You will also analyze performance data
from large fleets of devices to tune the power and performance balance of features
like Low Power Mode and Adaptive Power, uncover new opportunities, and drive
improvements with partner teams across hardware and software.

##### Responsibilities

- Design and implement policy infrastructure that turns on-device context into system-wide decisions across Apple platforms.
- Investigate how performance, power, thermal, and charging systems interact under real-world use, and turn that understanding into policies that make the right trade-offs.
- Enrich the on-device context layer with new signals and usage forecasts so policies can be more nuanced.
- Build and evolve OS primitives and APIs that client teams use to signal their needs and participate in sleep and wake.
- Analyze and present field performance data for highly visible features like Low Power Mode and Adaptive Power, and drive mitigation when issues surface.
- Prototype new ideas rapidly and validate them through on-device experimentation.
- Partner with hardware and software teams to understand their needs, influence their designs, and drive adoption of new APIs.

##### Minimum Qualifications

- Bachelor's degree in Computer Science, Computer Engineering, or a related field, or equivalent practical experience.
- Strong foundation in operating systems, computer architecture, data structures, and algorithms.
- Proficiency in at least one programming language such as C, C++, or Swift.
- Experience building, debugging, and shipping production-quality software.
- Eagerness to learn how complex software systems work and how they interact with the systems around them.
- Strong data analysis skills, with the ability to draw clear conclusions from real-world data and use them to guide decisions.
- Experience using AI coding tools as part of your regular workflow, with the ability to critically review, verify, and debug AI-generated code.

##### Preferred Qualifications

- Experience with operating systems or systems software development, such as kernel, daemons, or low-level frameworks.
- Familiarity with power management, performance, thermal, or charging technologies.
- Experience with Objective-C and Apple platforms and frameworks.
- Experience using data to drive design decisions and trade-offs, such as analyzing field data from devices.
- Experience designing and running experiments, such as on-device or A/B experiments, to validate ideas and measure impact.
- Experience partnering across teams to influence designs and drive adoption of new technologies.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.106 Systems Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Software Engineer |
| 팀/조직 | Hardware |
| 근무지 | San Diego, United States |
| 경력 요건 | BS in CS/CE/EE and 0-2+ years of software engineer career experience |
| 고용형태 | Standard |
| 게시일 | 2026-09-15 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200683808/systems-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Product Integrity group is looking for a Systems Software Engineer to develop future products. As a member of the OS Diagnostics team you will develop and maintain software used to characterize, calibrate and test new hardware, debug software and hardware both independently and multi-functionally, and work with many other teams at Apple and at various contract manufacturers. Your experience writing and debugging software on different hardware platforms will be meaningful to your success.

##### Description

In this role you will be responsible for developing, debugging and maintaining internal software running on many Apple products. You will have the opportunity to work with a wide variety of worldwide cross-functional teams including Hardware Engineering, Software Engineering, Operations, and our Contract Manufacturing partners. You will engage with many products from early development through mass production where your contributions will directly impact hardware quality and end user experiences.

##### Responsibilities

- Solving complex problems that will require multi-functional engagement and support. Developing applications, frameworks, and command line utilities. Maintaining critical manufacturing software running on millions of Apple devices.
- Completing work with effective prioritization, communication, and multitasking abilities. Reviewing and implementing hardware test specifications.
- Supporting hardware production locally and remotely (travel up to 25%).

##### Minimum Qualifications

- BS in CS/CE/EE and 0-2+ years of software engineer career experience
- Expertise in at least one of C++/Objective-C/Swift
- Experience developing drivers/applications in Unix, Linux, or macOS

##### Preferred Qualifications

- Experience with building embedded system architectures and using interfaces such as I2C, USB, PCIe
- Experience building and debugging distributed applications
- Experience debugging at all levels of an operating system
- Experience with Python/Lua/Bash
- Proven task management
- Effective communication skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $122,700 and $214,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.107 Systems Software Engineer - Human Interface Devices

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Software Engineer - Human Interface Devices |
| 팀/조직 | Hardware |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | BS and 3 years of relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-11-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200693935/systems-software-engineer-human-interface-devices |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Our Human Interface Devices Software team delivers high-quality drivers, frameworks and tools supporting sensing technologies across all Apple products. Primarily supporting the multi-touch technology, we have deep experience developing systems software and building stacks that enable the best user-experience! We work closely with Algorithms, Firmware, Design, and UI teams to ensure sensor and software performance is optimized across all layers of the stack.

##### Description

We are looking for an engineer to work on drivers, frameworks, and tools for iOS. In this role, you will maintain existing software and design new software stacks for future products and sensing technologies. Ideally, you have experience dealing with human factors, care deeply about user experience, enjoy supporting technology investigations, and are comfortable jumping between multiple levels of the software stack.

##### Minimum Qualifications

- BS and 3 years of relevant industry experience
- Experience developing system software; such as drivers or frameworks
- Strong C/C++ and object-oriented programming skills
- Excellent debugging skills
- Ability to quickly familiarize yourself with code you’ve never seen before, and understand the pertinent functionality
- Comfortable working at both higher and lower levels of software
- Experience using AI-assisted development tools to enhance productivity in system software development flows, creating test frameworks and tooling, and improve overall code quality.

##### Preferred Qualifications

- 6 years of experience in developing embedded software, including firmware and device drivers
- Using C/C++ for low level systems, and experience designing and implementing system software for drivers
- Experience in Kernel driver development, including designing and implementing kernel drivers for various hardware sensors in Unix, Linux or iOS
- Experience in designing and implementing SW interfaces/APIs among software, firmware and algorithms modules
- Experience with profiling code in both kernel and userspace
- Experience in debugging embedded system issues with hardware, assembly and software tracers
- Strong verbal and written communications skills
- Self-advised, analytical, and works well in a team environment

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.108 Systems Software Engineer – File Provider Sync (CoreOS)

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Software Engineer – File Provider Sync (CoreOS) |
| 팀/조직 | Software and Services |
| 근무지 | Paris, France |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-19 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200690097/systems-software-engineer-file-provider-sync-coreos |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Every day, hundreds of millions of people trust their documents to iCloud Drive, Dropbox, OneDrive, Google Drive and Box on Apple platforms. These services rely on a common foundation built at the core of our operating systems, the File Provider framework, APIs and daemons developed by a Core OS team in Paris. We are responsible for keeping users’ files consistent across their devices and services, and the deep system integration that provides the best local user experience with cloud-backed files.

We are looking for a systems engineer who wants to work where distributed state meets the operating system. You do not need to have sync experience. You do need to care deeply about getting things right, because at our scale, rare bugs have the potential to cause dataloss for many users.

##### Description

You will join the team that owns the sync engine: the system that detects, tracks and applies changes flowing in both directions between a device and the cloud. The central problem is reconciling two trees that change independently: the local filesystem where users save their files, and remote services we don’t control. The engine plans and executes a graph of dependent operations to apply each change to the other tree, in an order that never breaks the folder structure, even through concurrent edits, crashes and conflicts. The workload is heavily bursty: we track millions of files, and a single event can change a large share of them at once. On iPhone and iPad, absorbing those bursts means competing with apps and daemons for memory, CPU, battery and storage.

You will contribute to a system that walks a constant tightrope: careful enough that it never loses data, fast enough that sync feels instant, and light enough that nobody notices it running. Day to day, you will design, implement, test and debug new features, quality safeguards and performance improvements. Initially, you will be paired with experts who will accompany you on scoped assignments, and you will build autonomy and ownership from there. You will collaborate closely with engineering teams worldwide, from kernel to cloud, across our operating systems and services stack, and external developers adopting our APIs throughout the industry.

##### Minimum Qualifications

- Solid programming skills in a systems language such as C, C++, Objective-C or Swift
- Working understanding of operating system fundamentals: processes, concurrency, memory, file I/O
- Demonstrated ability to debug methodically
- Clear written and verbal communication in English, and a collaborative approach to working across teams
- Curiosity about how systems actually work underneath the abstractions

##### Preferred Qualifications

- Experience reasoning about stateful systems that must stay correct across crashes, restarts, partial failures or concurrent mutation
- Exposure to distributed systems concepts: eventual consistency, change tracking, reconciliation, conflict resolution
- Familiarity with filesystems, APFS or otherwise, or with filesystem-adjacent system components
- Experience with performance, memory or energy profiling
- Experience maintaining an API or library that other developers depend on
- Experience with agentic coding
- Contributions to a large, long-lived codebase

### 3.109 Systems Software Engineer, Compute

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Software Engineer, Compute |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS in Computer Science / related fields and 6+ years of experience or MS with 4+ years of experience |
| 고용형태 | Standard |
| 게시일 | 2026-12-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200699187/systems-software-engineer-compute |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is looking for a Software Development Engineer to work on its internal device cloud, supporting all of Apple’s hardware, software & services. Your work will help Apple ship entirely new products and features, as well as providing critical infrastructure to ensure existing ones continue to meet a high standard.

##### Description

You will join a high-performing software development team within the Services engineering organization building lifecycle management software providing the core provisioning functionality for our device cloud. The engineers on our team possess a broad variety of expertise ranging from low-level kernel debugging including USB, virtualization, power, and networking subsystems, to high-level system design and nuanced understanding of end-user experience. This broad and ambitious role will allow you to work with all of Apple’s hardware from the earliest phases of prototypes all the way through to their launch date; You will have exposure to the latest and greatest software features from their initial concepts on Apple’s iOS, watchOS, tvOS, visionOS, and macOS platforms and work on integrating our software with features in these operating systems. You will get to collaborate with teams across the globe from nearly all engineering organizations at Apple in this role with broad cross-functional exposure.

##### Minimum Qualifications

- Languages: Familiarity with a programming language well suited to systems programming; like C, C++, Rust, or Swift (for Servers)
- Programming, Networking (HTTP, TCP/UDP, DNS, TLS), Distributed System Design
- Resourcefulness: Excellent analytical, problem-solving, and debugging skills
- End-to-end ownership: management of projects from low-level technical design up to the interface and user experience
- BS in Computer Science / related fields and 6+ years of experience or MS with 4+ years of experience.

##### Preferred Qualifications

Knowledge: Strong foundation in a few of Operating System Fundamentals, Systems Programming, Networking (HTTP, TCP/UDP, DNS, TLS), Distributed System Design

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.110 Systems Software Engineer, Wireless Technologies & Ecosystems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Software Engineer, Wireless Technologies & Ecosystems |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 3+ years of experience writing drivers for large operating systems or strong equivalent academic background |
| 고용형태 | Standard |
| 게시일 | 2026-07-13 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200671985/systems-software-engineer-wireless-technologies-ecosystems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join Apple’s Wireless Technologies & Ecosystems team, the group behind the innovations that make Apple products Apple. We develop core wireless technologies, like our N1 networking chip, that power Wi‑Fi 7, Bluetooth 6, and Thread—enhancing features like AirDrop and Personal Hotspot with speed and reliability.

Our work touches every Apple device—from iPhone and iPad to AirPods, Apple Watch, and AirTag. We create seamless connections, enable immersive experiences, and help set industry standards. If you love solving complex technical problems and want to shape how people interact with technology, we’d love to have you on the team.

##### Description

As a Software Engineer in WTE, you’ll design and build next‑generation wireless and connectivity solutions that bring Apple products to life. You’ll work where hardware meets software—writing drivers, developing embedded firmware, and building full‑stack systems that deliver high performance with low power. Your work will impact hundreds of millions of users around the world.

##### Responsibilities

- Design and develop drivers for custom wireless hardware.
- Implement system‑level boot, reset, and recovery flows for wireless chipsets.
- Build robust debug tools and diagnostic systems for complex wireless platforms.
- Develop full‑stack solutions for inter‑chip communication.
- Optimize data paths for maximum speed and minimal latency.
- Debug and resolve critical issues across the technology stack.
- Collaborate closely with hardware, OS, and technology teams.

##### Minimum Qualifications

- Bachelor’s degree in Computer Science, Computer Engineering, or equivalent experience.
- 3+ years of experience writing drivers for large operating systems or strong equivalent academic background
- Proficiency in programming in C and/or C++.
- Solid understanding of system programming (memory, process management).
- Strong debugging skills in complex environments.

##### Preferred Qualifications

- Experience with embedded firmware development.
- Knowledge of communication buses (UART, USB, SPI, PCIe).
- Knowledge of Wi‑Fi, Bluetooth, or other wireless protocols.
- Familiarity with low‑power optimization in embedded systems.
- Experience with real‑time operating systems and low‑level programming.
- Proven analytical skills across hardware/software boundaries.
- Excellent communication and collaboration skills.
- Passion for innovative problem‑solving and finding elegant solutions.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.111 iPhone Hardware Systems Engineer - SOC & System Performance

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | iPhone Hardware Systems Engineer - SOC & System Performance |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS in Electrical Engineering, Computer Engineering, Computer Science, and 3+ years of industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-11-11 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694588/iphone-hardware-systems-engineer-soc-system-performance |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, people don't just build products. They build the kind of wonder that has reshaped entire industries. The diversity of our people and ideas drives the innovation behind everything we do, from breakthrough technology to industry-leading environmental efforts. Join Apple and help us leave the world better than we found it.

The iPhone System Engineering team is looking for an Engineer who is passionate about how iPhone performs. You will measure, model, and tune the power, performance, and thermal behavior of future iPhone SoCs and systems. You will work with a collaborative team that cares about getting the details right and about making the right architectural trade-offs

Our team is collaborative and we are passionate about what we do. Come join us!

##### Description

In this role, you will:

Get your hands on real SOC silicon and real iPhone systems: Run hands-on performance and power measurements with hardware and software tools. Dig into the data, find the root cause of unexpected behavior, and turn what you learn into clear optimization opportunities.

Architect for the trade-off: Analyze system behavior across the CPU, GPU, Neural Engine, and memory subsystem. Weigh power, performance, and thermal constraints against each other, and help decide where the next iPhone SoC and system should invest its power and silicon budget.

Project the future: Build models, analyses, and simulations that project performance for upcoming iPhone products. Use them to influence architectural decisions across the hardware and software stack.

Sweat the details: Correlate models with measurements and question assumptions. Make sure the numbers behind each design decision hold up to scrutiny.

Partner broadly: Work with silicon, hardware, and software teams, and present findings and recommendations to engineering and executive leadership to guide product direction.

##### Minimum Qualifications

- BS in Electrical Engineering, Computer Engineering, Computer Science, and 3+ years of industry experience.
- Experience in computer, SoC, or system architecture for mobile devices.
- Hands-on experience measuring performance with hardware and software tools.
- Experience in performance modeling, analysis, and debug.
- Strong programming skills in Python, and experience using AI tools to accelerate analysis and development.
- A detail-driven mindset, with the rigor to validate data and models before drawing conclusions.
- Genuine passion for system performance and for building great products.

##### Preferred Qualifications

- MS/PhD in Electrical Engineering, Computer Engineering, Computer Science
- 7+ years of industry experience in performance modeling and/or analysis
- Deep understanding of the hardware that drives performance, including the CPU, GPU, Neural Engine, and memory
- Strong grasp of how power and thermal limits shape system performance, and experience architecting trade-offs among power, performance, and thermal at the SoC or system level
- Hands-on experience developing simulators or performance analysis tools
- Good interpersonal, communication, and presentation skills, including the ability to explain complex trade-offs clearly to both technical and executive audiences

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.112 Cloud Network Platform Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Cloud Network Platform Software Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-03-20 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200652884/cloud-network-platform-software-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is where individual imaginations gather together, committing to the values that lead to great work. Every new product we build, service we create, or Apple Store experience we deliver is the result of us making each other’s ideas stronger. That happens because every one of us shares a belief that we can make something wonderful and share it with the world, changing lives for the better. It’s the diversity of our people and their thinking that inspires the innovation that runs through everything we do. When we bring everybody in, we can do the best work of our lives. Here, you’ll do more than join something — you’ll add something.

The Apple Cloud Networking team builds software-defined network infrastructure as a part of Apple Cloud. Our infrastructure is a critical foundation in delivering Apple’s services (such as iCloud, iTunes, Siri, Maps) to billions of customers. We are a fast paced organization where drive and collaboration are the keys to success. Teams across Apple rely critically on us for infrastructure that help them build services that scale globally, are highly available, and “just work”. We listen to different perspectives, help surface innovative ideas, and drive decisions that move us forward.

##### Description

As a part of the Apple Cloud Network team, you will build and operationalize platforms and solutions that will craft the future of our hyper-scale network infrastructure. We are looking for candidates who have a strong passion in building, deploying, and operating platforms that are part of large scale systems for high performance and reliability with broad experience in site reliability engineering, observability, distributed systems architecture, and networking.

##### Responsibilities

- The cloud network engineering team is looking for an experienced platform engineer with experience in developing, deploying, and supporting foundational platforms for large scale distributed systems. You will contribute to the end-to-end design, development, and support of these systems including, but not limited to, observability, support documentation, architecture, design, and development.
- In an organization with daring goals and autonomy, you will engage in providing technical leadership on high impact projects, influence and drive multi-functional teams, facilitate alignment and clarity across teams, and balance priorities, deadlines and deliverables. You will be encouraged to practice and champion foundational software and systems development principles.
- The role requires utmost ownership and a hands-on leader who has a steadfast passion and enthusiasm for building sophisticated and powerful systems and platforms for solving sophisticated problems at scale.

##### Minimum Qualifications

- Software development skills in compiled languages (Golang, etc), version control systems (Git), and CI systems (Jenkins, etc)
- Understanding of virtualization and containerization technologies (Docker, VMs, Kubernetes, etc.)
- Solid understanding of networking fundamentals: TCP/IP, routing protocols (BGP, OSPF), and network troubleshooting
- Familiarity with cloud platforms, architectures, and APIs.
- Experience with Integration / interactions of tooling with APIs
- Hands-on experience with large-scale production systems
- Strong debugging and problem-solving skills
- Strong and proven record of working with cross-functional teams
- Outstanding communication skills with the ability to articulate concepts, designs, and decisions

##### Preferred Qualifications

- BS in Computer Science, Engineering, or equivalent experience
- Experience working with infrastructure-as-code / configuration management tools and  APIs (Ansible, Puppet, Terraform)
- Experience building monitoring, alerting, and observability for large scale distributed   systems
- Experience working with bare metal systems and knowledge of operating systems
- In-depth knowledge on networking protocols and packet forwarding architecture
- Knowledge of SDN protocols and APIs (NETCONF, gRPC, gNMI, OpenFlow, etc.)
- Experience building monitoring and observability platforms (Prometheus, Grafana, time-series databases)
- Knowledge of data center networking and network virtualization (VXLAN, VRFs, overlays)

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.113 Embedded Engineer for Networking Silicon Validation Team

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Engineer for Networking Silicon Validation Team |
| 팀/조직 | Hardware |
| 근무지 | Haifa, Israel; Herzliya, Israel |
| 경력 요건 | 5+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments |
| 게시일 | 2026-08-26 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200676944-1451/embedded-engineer-for-networking-silicon-validation-team |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you driven by the thrill of solving unprecedented challenges and redefining what's possible at the very foundation of computing? At Apple, you won't just contribute; you'll innovate, impacting over 1.8 billion devices and delighting millions globally. This is your chance to gain an insider's perspective on how we craft groundbreaking products by ensuring the integrity of our cutting-edge silicon.

Apple is an Equal Opportunity Employer that is committed to inclusion and diversity. We also take affirmative action to offer employment and advancement opportunities to all applicants, including minorities, women, protected veterans, and individuals with disabilities. Apple will not discriminate or retaliate against applicants who inquire about, disclose, or discuss their compensation or that of other applicants.

##### Description

We're seeking a passionate and skilled experienced Networking Embedded Firmware Engineer to play a pivotal role in delivering the next generation of Apple silicon. In this highly visible position, you'll be at the intersection of hardware and software, collaborating closely with logic designers to deeply understand system-level operations and performance requirements for hardware validation.

In this role, you will develop critical low-level embedded firmware specifically designed to validate hardware functionality, ensure conformance, and drive performance during the bring-up and testing phases of new silicon. This involves designing, developing, and integrating complex drivers, diagnostic tests, and infrastructure essential for SoC bring-up, post-silicon validation, and debugging activities. Ultimately, you'll lead hands-on firmware development, system-level validation, and problem-solving at the hardware-software interface in a dynamic, collaborative environment, with your work directly enabling the successful launch of future Apple products by ensuring our silicon meets the highest standards.

##### Minimum Qualifications

- 5+ years of experience in embedded firmware development within Real-Time (RT) or Embedded environments
- Strong proficiency in C, with a deep understanding of hardware-software interaction
- Hands-on expertise with Hardware-Software integrations, particularly for silicon validation and bring-up
- Exceptional debugging skills at the firmware and hardware level
- Experience in packet processing, data path, packet buffering, scheduler, networking protocols offload engine.
- Experience in High speed protocols like PCIe, USB, Ethernet.
- Bachelor's or Master's degree in Electrical Engineering, Computer Engineering, or equivalent practical experience

##### Preferred Qualifications

- Knowledge of Ethernet SerDes , Media Access Control+Physical Coding Sublayer, TCP/IP, UDP, RDMA
- Experience in Networking or switching ASIC SW development
- Knowledge in Ethernet switching or packet processing
- Experience with pre-silicon and post-silicon validation methodologies
- Familiarity with CPU architectures (e.g., ARM) and low-level system programming
- Direct experience with System-on-Chip (SoC) development or validation

### 3.114 Embedded Networking Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded Networking Engineer |
| 팀/조직 | Software and Services |
| 근무지 | San Diego, United States |
| 경력 요건 | At least 5+ years of real time embedded software (firmware) development experience (design and implementation) |
| 고용형태 | Standard |
| 게시일 | 2026-10-23 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200691243/embedded-networking-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here. At Apple, extraordinary ideas have a way of becoming phenomenal products, services, and customer experiences very quickly. Bring passion and dedication to your job and there’s no telling what you could accomplish.  Apple is looking for a talented and energetic software engineer for the Core Networking team to lead and participate in the architecture and development of next generation networking technologies. The team is responsible for crafting and improving the operating system networking components across Apple’s range of products including all iOS, macOS, watchOS, tvOS and visionOS based products!  In this role, you will design and develop innovative systems firmware to enable TCP/IP Networking on a co-processor so that Networking connectivity is provided in a very power and thermal efficient manner. This capability forms the bedrock of Apple’s next generation of technologies and allows Apple to provide new user experiences and refresh its device roadmap. You will be a mentor to the junior members of the team and will have the opportunity to lead cross-functional design. The ideal candidate should possess an excellent conceptual understanding and working knowledge of TCP/IP and related networking technologies, excellent system level architectural thinking along with low-level firmware programming skills, excellent communication and leadership skills, and the ability to work in a fast-paced environment!

##### Description

The candidate needs to be able to work in a fast paced environment, operate gracefully under stress, balance multiple assignments in parallel, and be self driven to be effective in an environment with little overhead. The candidate also needs to show initiative, be able to take ownership of a problem area, and demonstrate an ability to understand the role of the group’s technology in the larger context of the product and network environment. The position has cross- functional aspects and the candidate will need to show excellent interpersonal and communication skills

##### Minimum Qualifications

- At least 5+ years of real time embedded software (firmware) development experience (design and implementation)
- Proficiency in C or C++ on resource-constrained embedded platforms
- BS in Computer Science, Electrical Engineering or equivalent networking software development experience

##### Preferred Qualifications

- Experience with Embedded Operating Systems or Micro Kernels (Embedded Linux, QNX, VxWorks, L4 etc.)
- Experience with Networking stack implementations (BSD, Linux/ Android, Solaris, lwIP, sevenstax, mbedTLS etc.)
- Familiarity with link-layer technologies (Ethernet, Wi-Fi, Cellular etc.)

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.115 Senior High-Speed I/O Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior High-Speed I/O Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | 7+ years of relevant professional experience |
| 고용형태 | Standard |
| 게시일 | 2026-08-10 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200677121/senior-high-speed-i-o-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's products touch hundreds of millions of people - and the interfaces that connect them to the world depend on getting every signal right. The Hardware Test Engineering group is the team that makes sure they do.

As a Senior High-Speed I/O Engineer, you'll own the design, development, and deployment of metrology and test instrumentation systems for Apple's most advanced hardware, spanning the full breadth of Apple's product portfolio. From the earliest NPI milestones through mass production, your work will directly shape the quality and reliability of products used by people everywhere.

##### Description

In this role, you will develop and deploy automated instrumentation systems that validate the electrical function and performance of Apple’s high-speed I/O technologies across the entire product lifecycle. You'll partner deeply with System EE, Signal Integrity, Firmware, Software, Silicon Engineering, and Operations to define test strategies, drive instrumentation architecture, analyze complex system behavior, and improve engineering workflows through automation and AI-assisted analytics. You'll bring the communication skills, analytical rigor, and cross-functional instincts to make those partnerships count.

This position requires strong technical depth in high-speed electrical systems, software development, system debugging, and cross-functional leadership to solve challenging engineering problems at scale.

##### Responsibilities

- Design, specify, bring up, validate, and deploy automated instrument systems for high-speed I/O interfaces (USBC, HDMI, Thunderbolt, and more) across Apple's entire product lineup - from NPI through mass production
- Partner with System EE, Signal Integrity, Architecture, Firmware, Operations, and Logistics teams to gather requirements and drive test system strategy
- Collaborate with contract manufacturers and vendors; author SOPs, debug instructions, and technical documentation
- Own test station development and coverage; support hardware bring-up with deep technical dives into open issues
- Apply data-driven and AI-assisted approaches to analyze large-scale instrument data and solve complex engineering challenges
- Perform failure mode and root cause analysis, debugging from system level down to component level
- Manage escalations and communicate findings to engineering teams and executive stakeholders
- Support domestic and international travel as needed (up to 20%)

##### Minimum Qualifications

- BS in Computer Science, Electrical Engineering, or a related field
- 7+ years of relevant professional experience
- Strong software development background, including C, Objective-C, and/or Lua-based library, API, or framework development; application-specific firmware; and scripting
- Solid command of hardware fundamentals: architecture, block diagrams, schematics, and debug interfaces
- Experience with high-speed interconnects and signal integrity (USB, Thunderbolt, DisplayPort, HDMI, PCIe)
- Proven ability to design, bring up, debug, and automate electrical systems

##### Preferred Qualifications

- MS in Computer Science, Electrical Engineering, or a related field
- Familiarity with test methodology, statistical analysis, and Gauge R&R (GRR)
- Consumer electronics manufacturing experience is a plus
- Demonstrated ability to build meaningful cross-functional partnerships and manage competing priorities across disciplines
- Experience developing or integrating AI tooling to improve engineering workflow quality and efficiency
- Exceptional communicator - written, verbal, and visual - able to convey complex technical topics to diverse audiences including executive leadership

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.116 SoC QoS/Fabric Performance Architect, Platform Architecture

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | SoC QoS/Fabric Performance Architect, Platform Architecture |
| 팀/조직 | Hardware |
| 근무지 | Austin, United States; Cambridge, United States; Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-26 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200691669-0157/soc-qos-fabric-performance-architect-platform-architecture |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here! At Apple, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Bring passion and dedication to your job and there's no telling what you could accomplish!

In this role, you will be a member of the Platform Architecture team, working with hardware and software engineering groups to shape the architecture of Apple's future System-on-Chips (SoC). We are seeking an energetic and highly motivated SoC performance engineer to drive development of our on-chip communication interconnect and memory Quality-of-Service features.

##### Description

You will help create a full-chip C++ simulator for iPhone/iPad/Mac/Watch SoCs. You will model new, emerging workloads such as Augmented Reality (AR) and Machine Learning (ML). You will use these models to study a range of performance and power trade-offs in our SoCs. Your work will be highly visible and critical for driving architecture improvements in Apple’s future products.

##### Responsibilities

- Learning about the state of the art in SoC IP and chip-level architecture including network-on-chip
- C++ modeling of graphics, camera, and ML dataflow, network-on-chip and integration with other SoC models
- Running performance simulation of future applications
- Careful analysis and presentation of simulation results
- Tuning and validating future SoC HW/SW for the best user experience
- Collaboration with cross-functional modeling, hardware, and software teams
- Some international travel is required for this position

##### Minimum Qualifications

- BS degree
- C++ programming experience
- Experience in computer architecture and the HW/SW stack
- Experience with performance modeling and debugging

##### Preferred Qualifications

- 20+ years of relevant experience
- Examples of substantial HW or SW projects brought to completion
- Coursework and/or practical experience with scripting for automation and data visualization
- Coursework and/or practical experience with network-on-chip architecture and design is a big plus
- Ability to study a problem in depth, design experiments, analyze data, and present results
- Experience with Cellular/5G modem architecture
- Communication and documentation skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $216,200 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.117 SoC QoS/Fabric Performance Engineer, Platform Architecture

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | SoC QoS/Fabric Performance Engineer, Platform Architecture |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-26 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200691662/soc-qos-fabric-performance-engineer-platform-architecture |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here! At Apple, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Bring passion and dedication to your job and there's no telling what you could accomplish!

In this role, you will be a member of the Platform Architecture team, working with hardware and software engineering groups to shape the architecture of Apple's future System-on-Chips (SoC). We are seeking an energetic and highly motivated SoC performance engineer to drive development of our on-chip communication interconnect and memory Quality-of-Service features.

##### Description

You will help create a full-chip C++ simulator for iPhone/iPad/Mac/Watch SoCs. You will model new, emerging workloads such as Augmented Reality (AR) and Machine Learning (ML). You will use these models to study a range of performance and power trade-offs in our SoCs. Your work will be highly visible and critical for driving architecture improvements in Apple’s future products.

##### Responsibilities

- Learning about the state of the art in SoC IP and chip-level architecture including network-on-chip
- C++ modeling of graphics, camera, and ML dataflow, network-on-chip and integration with other SoC models
- Running performance simulation of future applications
- Careful analysis and presentation of simulation results
- Tuning and validating future SoC HW/SW for the best user experience
- Collaboration with cross-functional modeling, hardware, and software teams
- Some international travel is required for this position

##### Minimum Qualifications

- BS degree
- C++ programming experience
- Coursework and/or experience in computer architecture and the HW/SW stack
- Coursework and/or experience with performance modeling and debugging

##### Preferred Qualifications

- Examples of substantial HW or SW projects brought to completion
- Coursework and/or practical experience with scripting for automation and data visualization
- Coursework and/or practical experience with network-on-chip architecture and design
- Ability to study a problem in depth, design experiments, analyze data, and present results
- Experience with Cellular/5G modem architecture
- Communication and documentation skills

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $129,300 and $225,300, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.118 Software Engineer, Core Networking

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineer, Core Networking |
| 팀/조직 | Software and Services |
| 근무지 | San Francisco Bay Area, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-01-21 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://jobs.apple.com/en-us/details/200618355/software-engineer-core-networking |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Core Networking team is responsible for developing, deploying and operating Apple’s networking software. Whether it’s TCP/IP networking stack software that powers billions of iPhones, or high performance kernel bypass and hardware offload running on Apple Silicon servers powering Private Cloud Compute, our work covers the entire network lifecycle, including silicon/hardware design, driver and runtime.

##### Description

The candidate needs to be able to work in a fast paced environment, operate gracefully
under stress, handle multiple assignments in parallel, and be self driven to be effective
in an environment with little overhead. The candidate also needs to show initiative, be
able to take ownership of a problem area, and demonstrate an ability to understand the
role of the group's technology in the larger context of the product and network
environment. The position has cross-functional aspects and the candidate will need to
show excellent interpersonal and communication skills.

##### Responsibilities

- Design and implement core networking functionality that enables high performance networking, including DPDK, OpenvSwitch and RDMA.
- Collaborate with Apple Silicon, hardware engineering and data center teams, and/or external partners in building scalable networking infrastructure.
- Work with cross functional teams through software releases to production, troubleshooting and monitoring.

##### Minimum Qualifications

- BS in Computer Science, Electrical Engineering or equivalent networking software development experience
- Skill in C/C++, software build toolchain and utilities
- Knowledge and experience with TCP/IP networking

##### Preferred Qualifications

- Experience in advanced networking architecture (DPDK, RDMA, HW offload, network virtualization)
- Experience in RDMA/RoCE networks
- Experience with NIC HW offloads
- Experience with Collectives and GPU communication for AI workloads
- Experience with kernel and driver development

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.119 Senior Software Engineer,  Private Cloud Compute Inference Routing

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Software Engineer,  Private Cloud Compute Inference Routing |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States; Seattle, United States |
| 경력 요건 | 3+ years of professional experience designing, building and operating large distributed systems in production |
| 고용형태 | Standard |
| 게시일 | 2026-10-19 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200690248-0836/senior-software-engineer-private-cloud-compute-inference-routing |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple is looking for a senior software engineer to build the next generation of inference routing for Private Cloud Compute, the backbone of Siri AI and Apple Intelligence. You'll design distributed systems that direct inference requests across a global fleet of inference servers, balancing latency, availability, and compute efficiency while preserving PCC's privacy guarantees. Your work will directly shape how reliably and efficiently Apple delivers cloud inference at scale.

You'll join iCloud Platform Engineering team. We build the server stack behind Push Notifications, iMessage, FaceTime, iCloud, iCloud Private Relay and Private Cloud Compute. Our internet scale distributed systems deliver real-time experiences with very low latency and very high availability. They reach hundreds of millions of users across a billion devices worldwide and help them connect and share their lives securely and privately. Our work spans identity, messaging, queueing, presence, routing, relays, developer APIs and much more. We're a small, highly collaborative team with a large impact.

##### Description

Routing LLM inference at Apple's scale requires systems that adapt to changing demand, available capacity, and failures while maintaining low latency and high utilization. PCC adds a fundamental architectural requirement: request content remains encrypted outside trusted compute nodes. You'll develop routing and scheduling strategies within this privacy model, working with inference and security teams to evaluate techniques such as cache aware request placement and prefill/decode disaggregation.

You'll design system architectures, specify custom network protocols and write high performance code. You'll also build scaling strategies for services used by hundreds of millions of people. Our team is small and highly visible, so your chances to make an impact are wide open. If you take opportunities like that and run with them, you'll enjoy working here.

You'll own technical decisions from early design through production, using benchmarks and operational evidence to evaluate tradeoffs. You'll work closely with model serving, infrastructure, security, and SRE engineers to turn new inference requirements into reliable routing capabilities.

##### Responsibilities

- Design, build, and operate PCC's inference routing and request scheduling services, including global traffic management, capacity aware request placement, load balancing, and failover.
- Develop adaptive routing strategies that respond to changing demand, fleet health, and available compute capacity while maintaining latency and availability objectives.
- Build admission control, prioritization, and overload management mechanisms that keep the service responsive and allocate capacity fairly across competing workloads.
- Partner with model serving and infrastructure teams to evaluate and develop routing strategies for prefill/decode disaggregation and cache locality optimizations within PCC’s privacy architecture.
- Design network protocols and implement high-performance server software for inference request dispatch and response streaming.
- Define performance metrics and benchmark routing strategies under realistic workloads, using queueing delay, request latency, throughput, and fleet utilization to guide improvements.
- Own projects from architecture through production rollout, partnering with Siri AI, Apple Intelligence, infrastructure, security, and SRE teams to deliver new capabilities and improve reliability.

##### Minimum Qualifications

- 3+ years of professional experience designing, building and operating large distributed systems in production
- Server development in Java, C/C++, C#, Go or Swift
- Knowledge of LLM inference serving, including inference request routing, KV-cache placement and reuse (e.g., prefix-aware routing), prefill/decode disaggregation, and the tradeoffs between latency, throughput and accelerator use
- Experience with network protocols, application level networking and client-server architectures, including request routing, load balancing or scheduling at scale
- Experience benchmarking, debugging and tuning the performance of distributed systems, plus knowledge of Unix system internals
- Experience with cloud deployment and observability technologies such as Kubernetes
- Bachelor's degree in an engineering related field or equivalent experience

##### Preferred Qualifications

- Experience building LLM inference serving or routing systems such as llm-d, NVIDIA Dynamo, vLLM, SGLang or similar
- Familiarity with KV cache aware routing, prefix caching, prefill/decode disaggregation and accelerator capacity placement
- Experience with TLS, X.509 certificate evaluation or other secure protocols, and awareness of recent developments in standard protocols
- Understanding of cryptographic protocols, encryption, key management and privacy-preserving system design (e.g., Oblivious HTTP, remote attestation)
- Experience leading a substantial engineering project from design through production, resolving technical tradeoffs and coordinating across teams.
- Ability to explain technical tradeoffs, collaborate across engineering teams, and make progress on problems with incomplete requirements.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.120 Server ML Frameworks Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Server ML Frameworks Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 3–5 years of experience as a manager or technical leader |
| 고용형태 | Standard |
| 게시일 | 2026-10-21 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200690554/server-ml-frameworks-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple’s Server ML Frameworks team in Intelligent System Experience works on enabling Apple Intelligence through high-performance, distributed inference of GenAI applications (such as LLMs) on Private Cloud Compute. You will get to work on custom-built server hardware that brings the power and security of Apple silicon to the data center. We are looking for a senior technical leader with strong technical background who is deeply passionate about building scalable, efficient, and production-grade solutions tailored for high-throughput GPU execution and to partner with software and hardware leaders to define Server Apple Intelligence roadmap.

##### Description

As a senior technical leader on Apple's Server ML Frameworks team, you will set the technical direction and software architecture for the frameworks that power Apple Intelligence at scale. You will partner with teams across Apple to propose, develop, and evaluate features in new Apple Intelligence models; collaborate closely with our hardware organizations to influence the design of next-generation silicon; and help define the compute and programming models for future server architectures. You will also grow and mentor a team of engineers, establish engineering best practices, and build the cross-functional relationships needed to deliver complex, multi-team initiatives.

##### Responsibilities

- Adding optimized GPU compute kernels across Machine Learning, Image Processing, Linear Algebra and Computer Vision.
- Defining and implementing APIs in Metal Performance Shaders.
- Performing in-depth analysis, compiler and kernel level optimizations to ensure the best possible performance across hardware families.
- Partnering with Platform Architecture teams to define Apple GPU's compute hardware roadmap. Working with hardware team to analyze performance on future silicon
- Tune GPU-accelerated compute across products.

##### Minimum Qualifications

- BS/MS/PhD in Computer Science or a related field, or equivalent practical experience
- 3–5 years of experience as a manager or technical leader
- Experience with GPU kernel development and optimization using compute programming models such as Metal, CUDA, or similar
- Experience with distributed training or inference techniques
- Strong system-level programming skills in C/C++, with a solid understanding of operating systems and computer architecture

##### Preferred Qualifications

- Track record in strategic leadership and decision-making
- Familiarity with Apple framework and API design patterns
- Experience with graph compilers such as CuTE, CuTile, Triton, OpenXLA or LLVM is a plus
- Good understanding of LLM and Diffusion based model architectures

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.121 Sr. Machine Learning Engineer, Foundation Models Inference - Cloud OS & Inference

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Sr. Machine Learning Engineer, Foundation Models Inference - Cloud OS & Inference |
| 팀/조직 | Machine Learning and AI |
| 근무지 | Paris, France |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-02 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200681444/sr-machine-learning-engineer-foundation-models-inference-cloud-os-inference |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

We are the Foundation Model Inference team within Cloud OS and AI Inference organization. We are on a mission to build the most highly performant, secure and private inference stack that powers Siri AI, Apple Intelligence and Apps that are powered with the largest foundation models. Our systems serve billions of queries daily across Siri AI, Apple Intelligence, Apple Search, Apple Music, Apple TV, App Store, iMessage, Photos, Camera, Spotlight & Safari, at remarkably low latency with every ounce of compute extracted from the hardware beneath them. We optimise language, vision, and speech models with billions of parameters using state-of-the-art techniques and ship them at Apple scale. This is a rare opportunity to directly shape how AI reaches billions of people worldwide.

##### Description

You will work at the intersection of research and production, partnering closely with the Foundation Model Research team and our external partners to bring cutting-edge model architectures from prototype to planetary-scale deployment. You will own hard problems in inference efficiency, hardware/software codesign, systems architecture, and tooling, and help set the technical direction for the engineers around you. This role sits within CloudOS and Private Cloud Compute (PCC) — Apple's purpose-built, privacy-preserving cloud infrastructure for AI workloads. PCC represents a first-of-its-kind approach to running foundation models in the cloud with verifiable privacy guarantees, and CloudOS is the systems foundation that makes it possible. You will be building and optimising inference systems on top of this infrastructure, working closely with platform and security teams to deliver both performance and trust at scale.

##### Responsibilities

- Partner with the Foundation Model Research team and our external partners to optimise inference for the latest model architectures across language, vision, and speech.
- Design and ship production-grade inference systems serving millions of customers in real time.
- Build profiling tools and simulators to identify and resolve performance bottlenecks across different hardware configurations and use cases.
- Drive technical decisions on high-throughput, low-latency serving at supercomputing scale.
- Mentor and grow engineers across the organisation.

##### Minimum Qualifications

- Experience leading complex ambiguous Machine learning projects end to end.
- Proficiency in PyTorch or JAX
- Experience working with Inference frameworks
- Experienced in Python / Rust / Go lang or similar programming languages
- Proficiency in deploying applications on cloud platforms (AWS, GCP or equivalent) using K8S and docker.

##### Preferred Qualifications

- Hands-on experience with LLM inference stacks.
- Working knowledge of GPU or TPU programming concepts.
- Experience building and operating high-throughput services at large distributed scale.
- Experience building productions systems in Go or Python.
- Strong knowledge of deep learning architectures including Transformers, encoder/decoder models, and multimodal variants.
- Experience with inference optimization frameworks such as TensorRT-LLM, vLLM, SGLang, TGI, or Nvidia Triton Server.
- MS in Computer Science, Machine Learning, Artificial Intelligence, Data Science, or a related field

### 3.122 Sr. Machine Learning Engineer, Foundation Models Inference - Cloud OS & Inference

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Sr. Machine Learning Engineer, Foundation Models Inference - Cloud OS & Inference |
| 팀/조직 | Machine Learning and AI |
| 근무지 | Santa Clara, United States; Seattle, United States |
| 경력 요건 | 5+ years of experience leading complex, ambiguous technical projects from end to end |
| 고용형태 | Standard |
| 게시일 | 2026-08-13 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200677962-3760/sr-machine-learning-engineer-foundation-models-inference-cloud-os-inference |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

We are the Foundation Model Inference team within Cloud OS and AI Inference organization. We are on a mission to build the most highly performant, secure and private inference stack that powers Siri AI, Apple Intelligence and Apps that are powered with the largest foundation models.

Our systems serve billions of queries daily across Siri AI, Apple Intelligence, Apple Search, Apple Music, Apple TV, App Store, iMessage, Photos, Camera, Spotlight & Safari, at remarkably low latency with every ounce of compute extracted from the hardware beneath them. We optimize language, vision, and speech models with billions of parameters using state-of-the-art techniques and ship them at Apple scale.

This is a rare opportunity to directly shape how AI reaches billions of people worldwide.

##### Description

You will work at the intersection of research and production, partnering closely with the Foundation Model Research team and our external partners to bring cutting-edge model architectures from prototype to planetary-scale deployment. You will own hard problems in inference efficiency, hardware/software codesign, systems architecture, and tooling, and help set the technical direction for the engineers around you.

This role sits within CloudOS and Private Cloud Compute (PCC) — Apple's purpose-built, privacy-preserving cloud infrastructure for AI workloads. PCC represents a first-of-its-kind approach to running foundation models in the cloud with verifiable privacy guarantees, and CloudOS is the systems foundation that makes it possible. You will be building and optimizing inference systems on top of this infrastructure, working closely with platform and security teams to deliver both performance and trust at scale.

##### Responsibilities

- Partner with the Foundation Model Research team and our external partners to optimize inference for the latest model architectures across language, vision, and speech.
- Design and ship production-grade inference systems serving millions of customers in real time.
- Build profiling tools and simulators to identify and resolve performance bottlenecks across different hardware configurations and use cases.
- Drive technical decisions on high-throughput, low-latency serving at supercomputing scale.
- Mentor and grow engineers across the organization.

##### Minimum Qualifications

- 5+ years of experience leading complex, ambiguous technical projects from end to end.
- Hands-on experience with LLM inference stacks.
- Working knowledge of GPU or TPU programming concepts.
- Proficiency with PyTorch, JAX, or TensorFlow.
- Experience building and operating high-throughput services at large distributed scale.
- Proficiency deploying applications on cloud platforms (AWS, GCP, or equivalent) using Kubernetes and Docker.
- BS in Computer Science, Machine Learning, Artificial Intelligence, Data Science, or a related field.

##### Preferred Qualifications

- Experience building productions systems in Go or Python.
- Strong knowledge of deep learning architectures including Transformers, encoder/decoder models, and multimodal variants.
- Experience with inference optimization frameworks such as TensorRT-LLM, vLLM, SGLang, TGI, or Nvidia Triton Server.
- Experience authoring custom CUDA kernels using CUDA C++ or OpenAI Triton.
- MS in Computer Science, Machine Learning, Artificial Intelligence, Data Science, or a related field.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,000 and $308,500, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.123 On-Device ML Compiler Engineer, Model Compilation

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | On-Device ML Compiler Engineer, Model Compilation |
| 팀/조직 | Machine Learning and AI, Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 3-5 years working on MLIR-based compilers |
| 고용형태 | Standard |
| 게시일 | 2026-11-20 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://jobs.apple.com/en-us/details/200696080/on-device-ml-compiler-engineer-model-compilation |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine being at the forefront of an evolution where innovative AI meets the elegance of Apple silicon. The On-Device Machine Learning team transforms groundbreaking research into practical applications, enabling billions of Apple devices to run powerful AI models locally, privately, and efficiently. We stand at the unique intersection of research, software engineering, hardware engineering, and product development, making Apple the leading destination for machine learning innovation.

Our team builds the essential infrastructure that enables machine learning at scale on Apple devices. This involves onboarding innovative architectures to embedded systems, developing optimization toolkits for model compression and acceleration, building ML compilers and runtimes for efficient execution, and creating comprehensive benchmarking and debugging toolchains. This infrastructure forms the backbone of Apple’s machine learning workflows across Camera, Siri, Health, Vision, and other core experiences, contributing to the overall Apple Intelligence ecosystem.

If you are passionate about the technical challenges of running sophisticated ML models across all devices, from resource-constrained devices to powerful clusters, and eager to directly impact how machine learning operates across the Apple ecosystem, this role presents a great opportunity to work on the next generation of intelligent experiences on Apple platforms.

Our group is looking for an ML Compiler Engineer. The role entails working closely with model authoring, runtime, and performance teams to ensure that models can bring to bear the full capabilities of the hardware.

##### Description

We’re building an end-to-end developer experience for machine learning development that employs Apple’s vertical integration. This allows developers to iterate on model authoring, optimization, transformation, execution, debugging, profiling, and analysis. This role focuses on better targeting the Apple Neural Engine.

We’re seeking a highly motivated software engineer who is creative, versatile, and passionate about machine learning, compiler, optimizations, and system software engineering in the fast-paced and dynamic field of machine learning. Our MLIR-based compiler stack targets the neural engine, GPU, and CPU in order to harness the full capabilities of the system for ML workflows and execution.

##### Responsibilities

- Own core pieces of the MLIR-based compiler and runtime stack, with a focus on Apple Neural Engine support. Design and implement changes for a novel approach to target the Apple Neural Engine.
- Expose compiler and runtime changes through our Python modules to enable new features for users. Connect the features to other Apple tracks, including agentic exploration, to optimize existing and new workflows
- Work closely with hardware, software, and performance teams across the company to accelerate and optimize execution by taking advantage of the latest features in the hardware, OS, and drivers.
- Propose upstream changes in MLIR to better support new features and workflows in the hardware that lead to more optimal execution performance across all types of devices and device clusters.

##### Minimum Qualifications

- 3-5 years working on MLIR-based compilers.
- Familiarity with common ML model architectures, execution schemes, and operations.
- Familiarity with C++, Python
- Familiarity with PyTorch

##### Preferred Qualifications

- Familiarity with Swift.
- Familiarity with programming paradigms for the GPU, CPU, and Neural Engine.
- Familiarity with writing kernels for ML model execution.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.124 Core Firmware Quality Engineer, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Core Firmware Quality Engineer, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Austin, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-20 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695579/core-firmware-quality-engineer-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you a big-picture thinker who loves setting ambitious goals? Do you have a passion for understanding how each line of code affects all the others? In the Core Operating Systems group, we ensure that the OS is inseparable from each device’s identity as a whole. That’s because this group is committed to building fully integrated operating systems that combine hardware, software, and apps into a single Apple experience. 

The Core Firmware team in Core OS is looking for an exceptional quality engineer to join a team responsible for ensuring the quality of key firmware and software technologies for the Mac, iPad, iPhone, Apple Watch, Apple TV, and HomePod product lines. We are responsible for the firmware frameworks, device firmware, and OS loaders that load Apple’s operating systems, including the development and extension of iBoot and Apple’s UEFI stack, and we lead cross-functional debug and optimization efforts across hardware and software teams.

##### Description

The Core Firmware Quality Engineer is responsible for designing test plans, developing tests and supporting diagnostics, and automating test flows for our firmware test lab. You will collaborate daily with firmware and systems-software engineers to drive workflow changes and test-coverage increases that are critical to ensuring the quality of Apple’s OS-loader firmware and related technologies. Additionally, you will work closely with customer-focused teams to prioritize quality improvements and feature enhancements for future hardware and firmware updates.

##### Minimum Qualifications

- A passion for quality in consumer products
- Strong Python programming skills with a focus on system management; Python 3 experience is a plus
- Strong understanding of system management via a command-line interface
- Experience with development and deployment of automated test suites
- Proven track record of accomplishing test campaigns on time
- Proven track record of capturing meaningful test results
- Strong written and oral communication skills
- Bachelor’s degree in CS, CE, or EE, or equivalent industry experience

##### Preferred Qualifications

- Experience with test development for firmware, device drivers, and/or kernels
- Experience with AI-assisted development tools
- Familiarity with both Unix and Windows software environments
- Familiarity with continuous-integration best practices
- Experience with C/C++

### 3.125 Embedded QA Engineer - Camera,  ISP FW & Driver

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded QA Engineer - Camera,  ISP FW & Driver |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS and a minimum of 3 years relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-10-27 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200690499/embedded-qa-engineer-camera-isp-fw-driver |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

We are looking for an experienced and outcome-driven Embedded Quality Engineer to help deliver a best-in-class camera solution for iOS products. You will qualify ISP firmware and camera drivers across every hardware platform we ship, ensuring millions of Apple customers get a camera experience that just works — through every new sensor, every new feature, and every commit that touches the stack.  This is a fast-paced, high-performing team, and the work spans new hardware bring-up, new feature enablement, and continuous regression testing on every ISP code change.

##### Description

In this role, you will: 

Own regression testing for every ISP code change across multiple projects and active trains — discover regressions, triage failures, and catch issues before they land in the main codebase.
Drive parity feature validation on new hardware platforms — independently own re-validation of existing camera/ISP features against new sensors, proving nothing regressed.
Design test plans and test cases for new camera/ISP features — functionality, performance, power, stability, and image quality, and validate them end-to-end as they’re enabled, in parallel with development.
Build and maintain automated tests so test coverage keeps pace as hardware and feature count grow.
Collaborate with development and cross-functional QA teams to triage, diagnose, and debug issues to root cause; file high-quality, reproducible radars.
Identify coverage gaps and flag risks and trends to leadership.

##### Minimum Qualifications

- BS and a minimum of 3 years relevant industry experience.
- 3+ years of QA experience testing embedded system products.
- Proficiency in Python or a similar scripting language.
- Experience developing system and feature level test plans and test cases.
- Experience developing automated tests for embedded systems or mobile devices.
- Hands-on experience leveraging AI-based tools to build and automate workflows.

##### Preferred Qualifications

- Understanding of camera technologies, the ISP pipeline, 3A, video formats, and color space.
- Experience with quality test gating in a large, multi-repo embedded codebase.
- Experience designing, developing, or maintaining test suites using Pytest or other framework.
- Experience setting up, integrating, or maintaining continuous integration and deployment pipelines using tools such as Jenkins.
- Comfort working across many concurrent trains/hardware platforms at once.
- Strong verbal and interpersonal skills, especially triaging with dev teams.
- Experience on successful, large-volume consumer products.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $144,600 and $263,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.126 NAND ATE Test Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | NAND ATE Test Engineer |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-09-16 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200683113/nand-ate-test-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you love crafting elegant solutions to highly sophisticated challenges? Do you intrinsically see the importance in every detail? As part of this group, you’ll ensure Apple products and services can seamlessly and efficiently handle the tasks that make them beloved by millions. Joining this group means you’ll be responsible for crafting and building the technology that fuels Apple’s devices. Together, you and your team will enable our customers to do all the things they love with their devices.

##### Description

As a NAND ATE Test Engineer you will lead and support the testing, failure analysis and qualification of various programs using SSD (solid-state drive). A strong candidate will have experience with NAND validation, and reliability testing. You will be part of a world class team of HW Engineers who identify and resolve potential risks for all aspects of NAND qualification and testing, including generating test programs and scripts. You will have direct impact on Apple's future products by ensuring world-class solutions to demanding test and engineering challenges

##### Responsibilities

- Support qualification and testing of NAND solution
- Create test validation checklists and work in cross-functional teams to ensure quality and performance
- Support internal engineering teams in system and component failure analysis and defining corrective actions.
- Manage and run SSD/NAND stress test rack qualification testing at the system level

##### Minimum Qualifications

- BS degree in Electrical Engineering, Computer Engineering, or related field
- Experience with memory automated test equipment (ATE), including Advantest, Teradyne, or equivalent platforms
- Experience in C/C++ and scripting languages such as Python, Lua, MATLAB, or similar tools

##### Preferred Qualifications

- 3+ years of relevant experience
- Experience with memory systems, preferably NAND
- Experience in coding scripts necessary to enable ATE test solutions
- Understanding of Electronic Engineering fundamentals
- Ability to work with test equipment (i.e., oscilloscope, logic analyzer)
- Experience with failure analysis and troubleshooting
- Experience with embedded system integration and development
- Coding experience and understanding of SW FTL
- Experience with PCIe, SSD controllers and firmware

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $144,600 and $263,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.127 SW Developer For Validation-SSD

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | SW Developer For Validation-SSD |
| 팀/조직 | Software and Services |
| 근무지 | Herzliya, Israel |
| 경력 요건 | 본문에 연차 명시 없음 |
| 게시일 | 2026-08-17 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200623639/sw-developer-for-validation-ssd |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join Apple's Storage Products group to develop advanced automation tools, testing infrastructure and tests for storage subsystems. You'll work with a collaborative team to build scalable lab automation, debug tools, and validation systems that ensure the excellence users expect from Apple devices. This role offers the opportunity to impact the entire design-to-implementation process while leveraging cutting-edge AI tools.

##### Description

Develop version control software packages for large-scale validation labs • Build lab automation infrastructure and debug tools for storage validation • Design and implement test flows for storage modules and performance validation • Collaborate across multiple teams to deliver innovative storage solutions • Utilize advanced AI tools • Work on Unix-based environment • Apply deep understanding of storage behavior to real-world testing scenarios

##### Minimum Qualifications

- Bachelor's degree in CS/ CE/ EE
- Proficiency in Python or similar
- Failure analysis and troubleshooting with high debug capabilities
- Familiar with integrating AI with testing and automation

##### Preferred Qualifications

- Experience with Object-Oriented Programming- Advantage
- Experience in tool development for testing environments - Advantage
- Experience in working with databases - Advantage.

### 3.128 Senior Software Developer in Test - Embedded Sensors QE, Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Software Developer in Test - Embedded Sensors QE, Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 5+ years of experience with testing or debugging embedded systems or device drivers |
| 고용형태 | Standard |
| 게시일 | 2026-11-07 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200693977/senior-software-developer-in-test-embedded-sensors-qe-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Join the team responsible for ensuring the highest quality for technologies at the heart of products known to surprise and delight our customers. 

The Embedded Sensors Quality Engineering team owns and drives the excellence of quality for the Always On Platform (AOP) which enables multiple features - from driving motion sensors like accelerometers, gyroscopes and IMUs to detecting “Hey Siri” and more on all Apple products like the iPhone, Apple Watch, AirPods and Apple Vision Pro and more!

##### Description

This is a highly entrepreneurial team, always looking for innovative ways to improve status quo and solve difficult problems in new and better ways. You will work in a fast paced environment, interacting directly with development teams within the organization as well as cross-functional teams. The nature of the position requires excellent communication skills, strong technical and debugging skills, and a drive to make a difference.

##### Responsibilities

- Own overall testing and quality of the Always On Platform (AOP) and related technologies
- Design, develop, and own automated tests for new and existing technologies
- Proactively triage and investigate difficult problems
- Work closely with engineering and project management teams to ensure quality releases

##### Minimum Qualifications

- 5+ years of experience with testing or debugging embedded systems or device drivers.
- Strong understanding of software test and validation methodologies
- Solid OS fundamentals
- Programming experience with C/C++, Python and Shell scripting
- Strong verbal and written communication skills
- Bachelor’s degree in CS/CE/EE (or equivalent, or related field)

##### Preferred Qualifications

Experience with developing, testing or debugging device drivers, firmware, other low level software, embedded systems or sensors

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.129 Software Development Engineer in Test - CoreOS Quality Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Development Engineer in Test - CoreOS Quality Engineer |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 3+ years of experience with programming languages such as C and Python, and experience developing automated tests and te |
| 고용형태 | Standard |
| 게시일 | 2026-08-20 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200678849/software-development-engineer-in-test-coreos-quality-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Are you a big-picture problem solver who loves setting high-reaching goals? Do you have a passion for understanding how each line of code affects all the others? In the Core Operating Systems group, you'll help make the operating system inseparable from the identity of every device it runs on. This group brings hardware, software, and apps together into one seamless Apple experience and your commitment to cross-disciplinary collaboration will help validate the foundational Darwin runtimes and system services that every Apple operating system, from iOS and macOS to watchOS, tvOS, and visionOS, is built upon. Apple's CoreOS organization is seeking a highly motivated Software Development Engineer in Test to join the Darwin Ecosystem Quality Engineering team. We recognize that the quality of our software is only as good as that of our testing. The right candidate for this position enjoys finding creative and unexpected ways to torture bits.

##### Description

We are seeking a Software Development Engineer in Test (SDET) to help drive quality across the Darwin Ecosystem of projects. Our QE team owns the quality of features and projects across the userspace runtime and concurrency libraries (libdispatch/GCD, libpthread, libplatform, libmalloc, libSystem), inter-process communication (XPC), process lifecycle and launch (launchd, RunningBoard), diagnostics and unified logging (os_log/libtrace, sysdiagnose), app installation and runtime services (MobileInstallation, MobileContainerManager, InstallCoordination), server operating system foundations and the BSD userland that ships across every Apple platform.

In this role, you will partner closely with these development teams to proactively define test strategy, develop robust automation, execute validation plans, and deliver clear, trustworthy quality signals for complex, low-level systems. You will be responsible for investigating and triaging test failures, diagnosing issues that span userspace and kernel boundaries and the test infrastructure itself, extending our shared test frameworks, and building automation that enables fast, reliable feedback throughout the development lifecycle.

This role requires strong technical depth, excellent communication skills, and a systems-level mindset. You will work independently on ambiguous problems, influence quality decisions across teams, and help raise the overall bar for Darwin Ecosystem validation. The ideal candidate is technically curious, detail-oriented, and motivated to make a measurable impact on the stability and reliability of Apple's system software.

##### Responsibilities

- Develop a deep understanding of ongoing development efforts across the Darwin Ecosystem teams
- Partner closely with development teams to understand system architecture, feature design, and subsystem interactions across the userspace runtime, concurrency and IPC libraries, process lifecycle, diagnostics, and app installation
- Design and implement integration, system, and end-to-end test coverage, with targeted unit testing where appropriate, using languages such as C and Python
- Build, maintain, and extend automated test harnesses and validation infrastructure which includes shared frameworks to enable scalable, high-signal testing across the development lifecycle
- Investigate, triage, and root cause complex test failures spanning userspace, kernel, hardware, and infrastructure layers, driving issues to resolution
- Analyze quality data and trends to identify systemic risks, gaps in coverage, and opportunities for increased confidence in release readiness
- Communicate quality status, key risks, and strategic focus areas to engineering leadership and stakeholders through clear, data-driven reporting
- Operate effectively in ambiguous environments, independently prioritizing work and influencing quality outcomes across a large, multi-team organization

##### Minimum Qualifications

- Solid understanding of the fundamentals of operating systems and UNIX, with excellent analytical, problem-solving, and debugging skills
- 3+ years of experience with programming languages such as C and Python, and experience developing automated tests and test infrastructure
- Skilled in testing methodologies, test planning, and defining validation strategies, with the ability to independently manage QA efforts across cross-functional teams
- Excellent collaborative skills with outstanding verbal and written communication abilities, including communicating quality status to stakeholders
- Bachelor's or Master's degree in Computer Science, Computer Engineering, Electrical Engineering, or a related field, or equivalent experience

##### Preferred Qualifications

Experience using a debugger (e.g., LLDB) to diagnose low-level failures across userspace/kernel boundaries, and familiarity with security testing practices and tools

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.130 Systems Debug Engineer – Data Center HWE

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Debug Engineer – Data Center HWE |
| 팀/조직 | Hardware |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 3–8 years in systems engineering, hardware integration, or manufacturing engineering in a server or HPC environment |
| 고용형태 | Standard |
| 게시일 | 2026-12-03 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200677784/systems-debug-engineer-data-center-hwe |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

As a Systems Debug Engineer, you will provide hands-on support for our data center development programs and labs. You’ll work in a cross-functional lab that acts as the on-ramp for silicon validation, software, hardware test, and reliability teams to access new systems in development. Partnering with electrical engineering teams and other subject-matter experts, you will triage, debug, perform failure analysis, and manage the hardware deployed in these labs. You will be a crucial technical resource, leveraging your expertise in server platforms and electrical engineering to tackle complex problems. Join us and be a part of our dynamic team!

##### Description

You will support early product development life-cycle by setting up data center hardware, running tests on pre-production hardware and document results. Build, maintain, and debug both custom and OEM hardware to support multiple programs. Deploy proof of concept hardware, software setup, and/or piloting of new hardware for use at scale in the data center. This includes testing under various environmental conditions for power and temperature. You will collaborate cross functionally with multiple teams, including hardware development, validation, data center, logistics, software development, etc.

##### Responsibilities

- Handle data center escalations end-to-end—analyze, reproduce, and root-cause complex issues across design, prototyping, validation, and production (e.g., SoC, firmware, or interconnect issues manifesting as misconfiguration, performance degradation, or connectivity failures).
- Pilot proof-of-concept hardware and software, and prepare new platforms for at-scale deployment in the data center.
- Build scripts and tools to provision hardware, analyze large data sets and logs, and run benchmarking frameworks.
- Support early product development by setting up custom and OEM data center hardware, running functional checks, documenting results, creating triage runbooks, and enabling critical lab deployments across multiple programs.
- Ensure downstream teams successfully adopt and integrate new hardware platforms.
- Support physical and remote lab activities to enable new programs and cross-functional teams.
- Create reports, dashboards and presentations for high priority escalations. Includes presenting status, debug/failure analysis efforts, findings, and other information to leadership teams.

##### Minimum Qualifications

- BS in Electrical Engineering, Computer Engineering, or equivalent practical experience.
- 3–8 years in systems engineering, hardware integration, or manufacturing engineering in a server or HPC environment.
- Hands-on experience with SoC troubleshooting, board-level debug, failure analysis and diagnostics, including low- and high-speed system interconnects, memory subsystem, power management, and distribution.
- Experience working in lab environments.
- Hands-on component- and signal-level debug experience, including use of lab instrumentation (e.g., oscilloscopes, logic analyzers, multimeters) and reading schematics and board layouts.
- Experience troubleshooting elusive issues that present as software problems but originate in server hardware or firmware, including debugging interactions between high-speed buses, firmware, and OS behavior.
- Strong server architecture expertise, including component firmware upgrade processes.
- Hardware, firmware and OS-level debugging experience using SEL, kernel logs, system logs, and debug commands.
- Working knowledge of Python and Bash (or equivalent) for log analysis and debug automation.

##### Preferred Qualifications

- MS degree with 3–5 years of relevant experience.
- NPI experience with data center server hardware, custom ASICs/SoCs, or high-density server environments.
- Experience working in lab environments at scale, supporting physical and remote lab activities to enable new programs and cross-functional teams.
- Experience setting up custom and OEM data center hardware, piloting proof-of-concept hardware and software, and preparing new platforms for at-scale deployment in the data center.
- Working knowledge of provisioning and boot processes (UEFI, DHCP, DNS, PXE/Netboot).
- Experience building scripts and tools to provision hardware, analyze large data sets and logs, and run benchmarking frameworks, and automating infrastructure provisioning, configuration management, and validation workflows (e.g., with Ansible).

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $150,400 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.131 Test Engineer, Custom Overlay Development and Station Bring-Up

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Test Engineer, Custom Overlay Development and Station Bring-Up |
| 팀/조직 | Software and Services |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 4+ years of experience developing, supporting, or qualifying manufacturing or validation test stations |
| 고용형태 | Standard |
| 게시일 | 2026-12-02 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695214/test-engineer-custom-overlay-development-and-station-bring-up |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

When a product reaches customers, our job is to make sure it works the way they expect. Early Field Failure Analysis (EFFA) is how we find and understand issues in the first weeks after a launch. Our team brings up factory-equivalent test stations in our lab, so devices returned from customers can be tested the same way they were at the factory and compared directly against factory results, helping us understand what customers are experiencing and respond quickly. Many of our stations use custom fixture designs, and each one needs software built around it. We are looking for a test engineer to develop that software: the custom overlays that run these stations, owned as the software DRI (directly responsible individual) in close partnership with the engineers who design the fixtures. You will understand how your software interacts with the hardware, from fixture control to device communication to image capture, take stations from first bring-up through reliable, sustained operation, and keep them correlated with their factory counterparts. If you want to be part of what helps Apple deliver the high level of quality our customers expect across every product we make, we would like to hear from you.

##### Description

As a software DRI, you will own overlay development and support. Hardware owners design the custom fixtures; you develop the software that supports them. An overlay is the complete software package for a station: test tables and definitions, Lua actions, limits, and configuration. You will design, build, sign, and verify overlays, support them once deployed, and keep them matched to their factory counterparts. Because the software drives real hardware, you will need to understand hardware and software interactions well enough to debug across that boundary (fixture and motion control, IO, device communication, and camera capture) and to turn a fixture design into working station software. You will also lead bring-up so stations are ready when returned devices arrive, and travel as needed to support station bring-up.

##### Responsibilities

- Serve as a software DRI: own the overlay's design, development, and support from bring-up through sustained operation
- Develop custom overlays: test sequences (MainTable and YAML test definitions), Lua actions, limits, and station configuration
- Build, sign, verify, and release overlays, managing versions, dependencies, and change control
- Support deployed stations: respond to issues, debug failures to root cause, and ship fixes through the source and release process
- Debug hardware and software interactions, including fixture and motion control, IO, controller settings, device communication, and image capture and processing
- Develop the software that supports custom fixture designs, working from the hardware owners' designs and specifications
- Translate hardware changes (a new axis, sensor, chart, or working distance) into software changes, partnering with the hardware owners who design the fixtures
- Keep lab stations equivalent to their factory counterparts: the same coverage, limits, and algorithm versions
- Correlate lab stations to factory counterparts, including repeatability and gauge R&R studies, and resolve the differences found
- Lead software bring-up of EFFA stations to launch milestones, and maintain uptime during and after launch
- Build and maintain strong relationships with cross-functional partners, including hardware owners, algorithm teams, and factory counterparts, and communicate status, risks, and changes clearly
- Travel as needed to support station bring-up
- Document overlay designs, procedures, and results so stations can be supported by others

##### Minimum Qualifications

- 4+ years of experience developing, supporting, or qualifying manufacturing or validation test stations
- Hands-on experience developing and supporting station software or overlays: test sequences or test definitions, limits, and configuration
- Experience writing test software or scripts in Lua, Python, or a similar language
- Working knowledge of hardware and software interactions: experience integrating and debugging software with fixtures, motion control, instruments, or device communication
- Experience root-causing issues across the hardware and software boundary in a station
- Strong written and verbal communication skills, and the ability to build relationships with cross-functional partners
- Ability and willingness to travel as needed to support station bring-up
- BS or MS in Engineering, Computer Science, or a related field, or equivalent experience

##### Preferred Qualifications

- Experience with Atlas2 and Schooner, or comparable test automation and sequencing frameworks
- Experience building, signing, and releasing station software, including dependency management and versioning
- Experience as the owner or DRI of station software for custom or one-off stations
- Ability to read fixture drawings, electrical schematics, and IO maps well enough to work with hardware owners
- Experience with camera, optical, or imaging test systems and image-processing pipelines
- Experience with gauge R&R, correlation between stations, and statistical analysis of test data
- Experience with git-based development, code review, and automated testing or linting of test software
- Experience managing station uptime across a large fleet of stations

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $144,600 and $263,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.132 Embedded CPU Performance Architect, Platform Architecture

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded CPU Performance Architect, Platform Architecture |
| 팀/조직 | Hardware |
| 근무지 | Beaverton, United States; Santa Clara, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-06 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.apple.com/en-us/details/200687374-0505/embedded-cpu-performance-architect-platform-architecture |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you get more energy from the hardest problem in the room than the easiest one? Do you want a hand in shaping the CPUs that run quietly inside nearly every Apple product from the one your iPhone relies on to capture the perfect photo, to the one guarding your Apple Watch? The CPU Platform Architecture team exists to push the limits of power-efficient CPU performance, and we hold ourselves to a standard most teams wouldn’t bother with. We’re a tight-knit group obsessed with squeezing every drop of performance out of every milliwatt, bringing together deep expertise in microarchitecture, ISA definition, performance modeling, power modeling, and workload analysis. 

We’re looking for a highly motivated and innovative Embedded CPU Architect to join us. In this role, you’ll drive performance and efficiency optimization and explore architectural features for Apple’s embedded CPUs that power critical functions across Apple’s entire product line.

##### Description

As an Embedded CPU Performance Architect, you will help define CPUs that are specifically designed for running embedded applications across iPhone, iPad, Mac, and many other Apple products. Your focus will be to seek out areas for improvement in the unique constraints of varied embedded use cases, and model solutions that balance performance, power efficiency, and area.

To do this you will collaborate with experienced CPU designers in micro-architecture and RTL to assess the feasibility of ideas through modeling and refine those ideas to make them implementable. You will also correlate RTL with the CPU performance simulator to ensure that the design meets targets and that the model is accurate. The role requires the analysis of specific workloads across a wide variety of existing and new product categories to identify bottlenecks and opportunities for improvement. We collaborate as a larger CPU architecture and performance team to maintain and improve the simulation and correlation environments to enable data driven decisions and look for ways to boost the productivity of the entire team.

##### Minimum Qualifications

- BS degree
- Experience in CPU and SOC architecture and micro-architecture
- Experience with performance simulation environments
- Object-oriented programming skills in C/C++
- Experience in a scripting language such as Perl or Python

##### Preferred Qualifications

- Expertise in CPU microarchitecture in one or more of the following areas: branch prediction, prefetching, pipeline optimization, datapath, memory hierarchy
- 20+ years of relevant industry experience
- MS or PhD in Electrical or Computer Engineering or Computer Science
- Understanding of common data structures and algorithms
- Familiarity with SIMD, vector, or accelerator architectures
- Understanding of: power-performance trade-offs in CPU designs, system-level power management, and low-power design techniques
- Comfortable in an environment of uncertainty and able to navigate through ambiguities
- Experience in a research-driven environment

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $216,200 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.133 Embedded CPU Performance Engineer, Platform Architecture

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded CPU Performance Engineer, Platform Architecture |
| 팀/조직 | Hardware |
| 근무지 | Beaverton, United States; Santa Clara, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-10-06 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://jobs.apple.com/en-us/details/200687373-0505/embedded-cpu-performance-engineer-platform-architecture |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you get more energy from the hardest problem in the room than the easiest one? Do you want a hand in shaping the CPUs that run quietly inside nearly every Apple product from the one your iPhone relies on to capture the perfect photo, to the one guarding your Apple Watch? The CPU Platform Architecture team exists to push the limits of power-efficient CPU performance, and we hold ourselves to a standard most teams wouldn’t bother with. We’re a tight-knit group obsessed with squeezing every drop of performance out of every milliwatt, bringing together deep expertise in microarchitecture, ISA definition, performance modeling, power modeling, and workload analysis. 

We’re looking for a highly motivated and innovative Embedded CPU Engineer to join us. In this role, you’ll drive performance and efficiency optimization and explore architectural features for Apple’s embedded CPUs that power critical functions across Apple’s entire product line.

##### Description

As an Embedded CPU Performance Engineer, you will help define CPUs that are specifically designed for running embedded applications across iPhone, iPad, Mac, and many other Apple products. Your focus will be to seek out areas for improvement in the unique constraints of varied embedded use cases, and model solutions that balance performance, power efficiency, and area.

To do this you will collaborate with experienced CPU designers in micro-architecture and RTL to assess the feasibility of ideas through modeling and refine those ideas to make them implementable. You will also correlate RTL with the CPU performance simulator to ensure that the design meets targets and that the model is accurate. The role requires the analysis of specific workloads across a wide variety of existing and new product categories to identify bottlenecks and opportunities for improvement. We collaborate as a larger CPU architecture and performance team to maintain and improve the simulation and correlation environments to enable data driven decisions and look for ways to boost the productivity of the entire team.

##### Minimum Qualifications

- BS degree
- Experience in CPU and SOC architecture and micro-architecture
- Experience with performance simulation environments
- Object-oriented programming skills in C/C++
- Experience in a scripting language such as Perl or Python

##### Preferred Qualifications

- Expertise in CPU microarchitecture in one or more of the following areas: branch prediction, prefetching, pipeline optimization, datapath, memory hierarchy
- 10+ years of relevant industry experience
- MS or PhD in Electrical or Computer Engineering or Computer Science
- Understanding of common data structures and algorithms
- Familiarity with SIMD, vector, or accelerator architectures
- Understanding of: power-performance trade-offs in CPU designs, system-level power management, and low-power design techniques
- Comfortable in an environment of uncertainty and able to navigate through ambiguities
- Experience in a research-driven environment

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $277,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.134 Packaging Assembly Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Packaging Assembly Engineer |
| 팀/조직 | Hardware |
| 근무지 | Seoul, Korea (Republic of) |
| 경력 요건 | 5+ years of extensive experience in Semiconductor Packaging field |
| 고용형태 | Standard |
| 게시일 | 2026-04-30 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://jobs.apple.com/en-us/details/200660418/packaging-assembly-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Do you like to work on ground breaking technologies that enable amazing new products? Do you have the attention for details and love for excellence to work towards an extraordinary result? We are looking for a hardworking and passionate IC Packaging Assembly Engineer to join our team. In this highly visible role, you will own development, optimization and sustaining the advanced flip-chip BGA (FCBGA) assembly process from pathfinding, NPI through high-volume manufacturing by defining assembly baseline processes, deciding package BOM, establishing package design rules that are optimized for performance, reliability, yield and cost for a variety of projects including SoC.

##### Description

Responsible to lead packaging assembly technology development. Work with cross functional team and lead SoC Package development efforts. Package architecture / Package integration Innovation Work with foundry and OSAT to bring packaging solution from concept to HVM. Drive industry with advanced Package solutions, new material development, and specs. Minimum 5% International travel.

##### Responsibilities

- Define and optimize end‑to‑end FCBGA assembly process flow (wafer back‑end interface, flip‑chip attach, underfill, lid/heat spreader attach, ball attach, singulation, final inspection).
- Develop and maintain process documentation including process specs, work instructions, control plans, PFMEA, and process flow diagrams.
- Plan and execute DOEs to improve yield, quality, and cost; analyze data using SPC and other statistical tools, and drive closure on findings.
- Lead root‑cause analysis and corrective actions for assembly excursions, yield issues, and customer returns, in collaboration with quality, reliability, and FA teams.
- Partner with substrate and package design teams to provide DFM input on pad/bump design, stack‑up, warpage control, and assembly design rules for FCBGA packages.
- Support NPI builds and ramp at OSAT sites: process window definition, buy‑off criteria, and transfer to volume manufacturing.
- Drive continuous improvement projects for cycle time, throughput, equipment uptime, and cost reduction while maintaining quality and reliability targets.
- Interface with equipment and materials suppliers to evaluate new tools, materials (underfill, solder, flux, lid attach, etc.), and technologies relevant to FCBGA assembly.

##### Minimum Qualifications

- 5+ years of extensive experience in Semiconductor Packaging field.
- Working knowledge in materials characterization and analysis.
- Working knowledge of large FCBGA package, MCM package, 2.5D packaging and 3D packaging technology.
- General understanding of packaging technologies, assembly processes, IC packaging materials, reliability standards, FA techniques, etc.
- Good communication skills that can enable you to work well with internal multi-functional teams and overseas suppliers.
- Ability to work independently and take on projects with minimum supervision.
- Good engineering problem solving skills with strong engineering physics and fundamentals.
- Can use package design softwares, APD, Virtuoso, etc.
- Working knowledge in memory packaging.
- Good program management skill.
- M.S. or PhD in Materials Science, Mechanical Engineering, Chemical Engineering, Electrical Engineering or an equivalent field desired.

##### Preferred Qualifications

None

### 3.135 Data Center Hardware Engineering - Hardware System Integration Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Data Center Hardware Engineering - Hardware System Integration Engineer |
| 팀/조직 | Hardware |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 7+ years of relevant industry work experience in hardware or systems engineering |
| 고용형태 | Standard |
| 게시일 | 2026-07-16 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://jobs.apple.com/en-us/details/200672785/data-center-hardware-engineering-hardware-system-integration-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, we push the boundaries of what's possible — and nowhere is that more evident than in the infrastructure that powers our most ambitious technologies. The Data Center Hardware Engineering Team designs and delivers the high-performance compute solutions that underpin Apple's services and products at scale. From custom silicon to full-system integration, our work ensures that Apple's global infrastructure is fast, efficient, and built to last. Every system we ship reflects our relentless commitment to engineering excellence and our belief that great hardware is the foundation of great experiences.

The Hardware System Integration team sits at the heart of this mission, owning the design and realization of customized compute platforms from concept to mass production. We're looking for a Hardware System Integration Engineer who thrives in a highly collaborative environment, enjoys working across disciplines, and is energized by the challenge of bringing cutting-edge hardware to life.

##### Description

As a Hardware System Integration Engineer, you will own the end-to-end hardware engineering lifecycle for high-performance compute designs — from initial specification and schematic capture through board bring-up, validation, and factory build support. You will serve as a critical cross-functional partner to mechanical, power, software, firmware, silicon, and reliability teams, ensuring design requirements are met with precision and at scale. This role demands both deep technical expertise and strong communication skills to drive alignment across a broad set of stakeholders.

##### Responsibilities

- Lead hardware system design and schematic capture for high-performance compute platforms, including board layout guidance and design constraint management
- Perform signal integrity simulation, board bring-up, and hands-on debug from system-level down to the transistor level
- Develop and maintain functional specifications, validation procedures, and integration documentation for complex system designs
- Execute validation of high-speed digital interfaces (PCIe, Ethernet, USB, DDR, and others) including compliance testing and protocol analysis
- Partner cross-functionally with mechanical, firmware, software, silicon, and reliability teams to balance design tradeoffs and meet program requirements
- Support factory builds and sustaining engineering activities through mass production
- Drive issues to root cause through systematic debugging using EE lab equipment (oscilloscope, logic analyzer, spectrum analyzer, DMM)

##### Minimum Qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, or equivalent work experience
- 7+ years of relevant industry work experience in hardware or systems engineering
- Working knowledge of common low-speed and high-speed digital interfaces: I2C/SMBus, SPI, JTAG, USB, PCIe, Ethernet (SGMII, RMII, QSFP), and DDR memory
- Broad circuit design experience across multiple domains: power, digital, analog, high-speed communications, and/or programmable logic
- Experience with PCB bring-up and characterization using standard EE lab equipment (soldering, DMM, oscilloscope, logic analyzer, spectrum analyzer)
- Demonstrated ability to debug complex hardware issues from the system level down to the circuit/transistor level
- Outstanding written, verbal, and visual communication skills, with experience producing functional specs, integration procedures, and technical documentation

##### Preferred Qualifications

- High-speed PCB design experience with 10+ layer boards, including PCB material selection and stackup definition
- Proficiency with schematic entry and high-speed PCB layout constraint management using Cadence tools or equivalent
- Hands-on PCIe, 100-GbE, USB3/USB4, or similar high-speed serial protocol experience, including compliance testing and protocol analyzer debug
- Familiarity with computer architecture concepts and hardware design tradeoffs
- Experience developing automation or data manipulation scripts
- Master's degree in Electrical Engineering or Computer Engineering
- 10+ years of relevant industry work experience in hardware or systems engineering

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $184,700 and $324,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.136 Data Center Hardware Engineering — Hardware System Integration Engineer

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Data Center Hardware Engineering — Hardware System Integration Engineer |
| 팀/조직 | Hardware |
| 근무지 | Austin, United States |
| 경력 요건 | 3+ years of relevant industry work experience in hardware or systems engineering |
| 고용형태 | Standard |
| 게시일 | 2026-09-14 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://jobs.apple.com/en-us/details/200683623/data-center-hardware-engineering-hardware-system-integration-engineer |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, we push the boundaries of what's possible and nowhere is that more evident than in the infrastructure that powers our most ambitious technologies. The Data Center Hardware Engineering Team designs and delivers the high-performance compute solutions that underpin Apple's services and products at scale. From custom silicon to full-system integration, our work ensures that Apple's global infrastructure is fast, efficient, and built to last. Every system we ship reflects our relentless commitment to engineering excellence and our belief that great hardware is the foundation of great experiences.

The Hardware System Integration team is central to this mission, owning the design and realization of customized compute platforms from concept through mass production. We're looking for a Hardware System Integration Engineer who thrives in a highly collaborative environment, enjoys working across disciplines, and is energized by the challenge of bringing cutting-edge server hardware to life.

##### Description

As a Hardware System Integration Engineer, you will contribute to the end-to-end hardware engineering lifecycle for high-performance server compute designs from specification and schematic capture through board bring-up, validation, and factory build support. Working alongside senior engineers on the team, you will grow into board-level design ownership while partnering closely with mechanical, power, software, firmware, silicon, manufacturing, and reliability teams to ensure design requirements are met with precision and at scale. This role demands both technical depth and strong communication skills to drive alignment across a broad set of stakeholders.

##### Responsibilities

- Hardware system design and schematic capture for server main logic boards and companion boards, including board layout guidance and design constraint management
- Perform signal integrity simulation, board bring-up, and hands-on debug from the system level down to the component or circuit level
- Develop and maintain functional specifications, validation plans and procedures, and integration documentation for complex system designs
- Execute validation of high-speed digital interfaces (PCIe, Ethernet, USB, DDR, and others), including compliance testing and protocol analysis
- Partner cross-functionally with mechanical, firmware, software, silicon, manufacturing, and reliability teams to balance design tradeoffs and meet program requirements
- Support New Product Introduction (NPI) and factory builds, including travel to overseas build sites, and sustaining engineering activities through mass production
- Drive issues to root cause through systematic debugging using standard EE lab instrumentation (oscilloscope, logic analyzer, spectrum analyzer, DMM)
- Apply DFM/DFT/DFA principles throughout the design cycle to support reliable, cost-effective manufacturability at scale

##### Minimum Qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, or equivalent
- 3+ years of relevant industry work experience in hardware or systems engineering
- Working knowledge of common low-speed and high-speed digital interfaces: I2C/SMBus, SPI, JTAG, USB, PCIe, Ethernet (SGMII, RMII, QSFP), and DDR memory
- Broad circuit design experience across multiple domains: power, digital, analog, high-speed communications, and/or programmable logic
- Experience with PCB bring-up and characterization using standard EE lab equipment (soldering, DMM, oscilloscope, logic analyzer, spectrum analyzer)
- Demonstrated ability to debug complex hardware issues from the system level down to the circuit level
- Outstanding written, verbal, and visual communication skills, with experience producing functional specs, integration procedures, and technical documentation

##### Preferred Qualifications

- High-speed PCB design experience with 10+ layer boards, including PCB material selection and stack-up definition
- Proficiency with schematic entry and high-speed PCB layout constraint management using Cadence tools or equivalent
- Hands-on PCIe, 100-GbE, USB3/USB4, or similar high-speed serial protocol experience, including compliance testing and protocol analyzer debug
- Server or data center platform experience in board-level design, BMC/management subsystems, or rack-level integration
- Familiarity with computer architecture concepts and hardware design tradeoffs
- Experience scripting in Python or similar languages for test automation, data analysis, or lab instrumentation control
- Experience engaging vendors and ODM/CM partners, including component vendors and reference design partners
- Master's degree in Electrical Engineering or Computer Engineering
- 7+ years of relevant industry work experience in hardware or systems engineering

### 3.137 Senior Hardware Systems Engineer – Data Center HWE

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Senior Hardware Systems Engineer – Data Center HWE |
| 팀/조직 | Hardware |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 12+ years of systems engineering experience on complex, multi-domain hardware programs that have shipped |
| 고용형태 | Standard |
| 게시일 | 2026-08-28 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://jobs.apple.com/en-us/details/200680270/senior-hardware-systems-engineer-data-center-hwe |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Data Center Hardware Engineering team builds the custom compute platforms behind Apple's services. We design circuits and boards, own rack integration, and deliver complete hardware systems that extend what user devices can do, host the content people love, and enable the capabilities Apple is bringing to customers now and in the future.

Delivering those experiences requires systems that grow more complex with every program. They span multiple physical racks, high-speed networking, tiered data storage, energy storage, and custom compute from different teams and vendors. Every piece must work together as one. System engineering work happens across the organization today, but no single person owns it end to end. As platform scope grows and programs multiply, that gap matters more.

The Senior Hardware Systems Engineer closes that gap. This role owns the system: the requirements that define it, the interfaces between its parts, and the documentation that holds it together from the first architecture conversation to handoff to sustaining operations. If that kind of ownership is what you're built for, we want to talk.

##### Description

You will own the system as a whole: the requirements that define it, the interfaces that connect it, the documentation that captures it, and the evidence that proves every part of it works.

You'll work with our architecture team to turn high-level platform goals into a complete, verifiable set of hardware requirements. Then you'll deliver those requirements to the teams responsible for each piece: custom PCBs, rack enclosures, power delivery and energy storage, networking, data storage, mechanical systems, firmware, and software. You won't build each of those pieces, but you'll know each domain well enough to write requirements they can actually build to, catch problems at boundaries before they become integration surprises, and get every team aligned on what the system needs.

Our platforms integrate custom, semi-custom, and off-the-shelf hardware across multiple programs running in parallel. Requirements take shape during the architecture and high-level design process, and one of the most important things this role does is pull that work as early as possible. A requirement discovered during detailed design is expensive, and one discovered during validation testing is far more disruptive. Your job is to lead the requirements process at the system level from the very start: make decisions, document them with enough rigor that a sustaining team can depend on them years from now, and keep the whole picture in focus while everyone else is heads-down in their domain.

The right person for this role has done it before, though not necessarily in a datacenter. We'd rather hire someone who has already lived through a fundamental shift in what a system needs to be. Fields like defense, aerospace, automotive, and industrial systems have been solving exactly this class of problem for decades. What we need is someone who can write a requirement that can be tested, own a room full of specialists and drive them to agreement, and see three moves ahead when a change in one sub-system creates a problem somewhere else. This is a role for someone who measures success in decisions that stick and hardware that ships.

##### Responsibilities

- Define and maintain the full set of system-level hardware requirements for Apple's custom infrastructure platforms, covering the full lifecycle from initial architecture through program close
- Write and own the system engineering document set that defines the platform — including system requirements specifications, interface control documents, verification and validation plans, requirements traceability, and trade study records — and specify the interfaces between all sub-systems and vendors across electrical, power, thermal, mechanical, optical, and protocol domains
- Own the closure of trade studies for major platform decisions across rack architecture, power delivery, energy storage, networking, and data storage: define the evaluation criteria, coordinate the technical analysis across contributing teams, and maintain the formal record of what was decided and why
- Deliver requirements to sub-system technical owners, internal teams, and external suppliers with enough precision that each team can design, validate, or procure their piece of the platform without ambiguity
- Drive alignment across hardware, mechanical, firmware, software, and operations teams when requirements conflict, interfaces are unclear, or integration risks surface
- Review and approve sub-system V&V (verification and validation) plans to ensure they cover all system-level requirements, and integrate the results into a complete, cross-functional record that demonstrates the platform performs to specification
- Flag when a design choice today limits what the current platform or a future one can do, and raise it before the team is committed
- Work with the architecture team at the start of each program to make sure high-level requirements are complete and specific enough for each team to design to before work begins
- Own the handoff package from New Product Introduction (NPI) development to sustaining operations, ensuring everything the sustaining team needs is written down and verified, not just understood
- Identify gaps in software and mechanical systems engineering coverage and raise them clearly enough that the organization can act on them
- Help build the systems engineering practices, document standards, and review processes this organization needs as it grows

##### Minimum Qualifications

- Bachelor's degree in Electrical Engineering, Computer Engineering, Systems Engineering, Mechatronics Engineering, or a related field
- 12+ years of systems engineering experience on complex, multi-domain hardware programs that have shipped
- A track record of owning system-level technical documentation, including requirements specs, interface definitions, verification and validation records, traceability matrices, and trade study documentation, through formal review and approval across a full program from concept to sustaining handoff
- Strong written and verbal communication skills, with experience driving technical alignment across hardware, software, and mechanical teams at all levels

##### Preferred Qualifications

- Experience writing and managing interface control documentation and system specifications across multi-vendor hardware integrations
- Experience breaking system requirements into sub-system allocations and building V&V strategies that close at the system level
- Systems engineering experience on programs in defense, aerospace, automotive, semiconductor capital equipment, or similar fields where existing standards didn't apply and specs had to be written from scratch
- Working knowledge of a recognized systems engineering framework or handbook (for example INCOSE, ISO/IEC 15288, or an equivalent internal program standard)
- Deep familiarity with high-power, complex power delivery systems: power architecture, power budgeting, and system-level power integrity
- Familiarity with system-level signal integrity for high-speed digital interconnects
- Experience with system reliability engineering, including FMEA/FMECA, reliability allocation, and failure mode analysis across complex integrated systems
- Working knowledge of AI/ML accelerator interconnects, including PCIe Gen5/6, CXL, NVLink, or comparable high-bandwidth fabrics
- Experience defining data storage requirements across latency tiers, from fast local storage through disaggregated or tiered architectures
- Familiarity with rack and row-level thermal management, including direct liquid cooling and immersion cooling tradeoffs
- Experience managing suppliers as a technical owner, holding them to requirements and managing interface compliance
- Experience assessing the systems engineering coverage of an active program, identifying gaps in process or documentation, and driving practical improvements that work within the constraints of a real team on a real schedule
- Master's degree in Electrical Engineering, Computer Engineering, or Systems Engineering

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $216,200 and $394,000, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.138 Systems Electrical Engineer - Data Center Hardware

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Systems Electrical Engineer - Data Center Hardware |
| 팀/조직 | Hardware |
| 근무지 | Taipei, Taiwan |
| 경력 요건 | 4-8 years in systems engineering, hardware integration, or manufacturing engineering in a server or HPC environment |
| 고용형태 | Standard |
| 게시일 | 2026-11-02 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://jobs.apple.com/en-us/details/200692842/systems-electrical-engineer-data-center-hardware |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

As a Manufacturing Systems EE, you will be at the forefront of Apple's New Product Introduction (NPI) builds in Taiwan, ensuring the engineering health and manufacturing success of our newest hardware. Acting as the primary technical bridge between the factory and global engineering teams, you will lead system-level bring-up, triage, and root-cause failure analysis on newly manufactured systems. You will partner with Silicon Validation, Software, Hardware Test, Reliability, and Systems EE teams to isolate complex electrical, firmware, and integration defects weeks before hardware reaches the U.S. By driving rapid issue resolution and feeding critical insights back into the design and manufacturing pipeline, your work will directly accelerate product readiness across every time zone. Come join us!

##### Description

Leveraging your expertise in server platforms and electrical engineering, you will work closely with the in-region System Electrical Engineering team on debugging and triaging hardware issues, serving as the on-site directly responsible individual (DRI) for the labs at this facility. You will be the execution arm for NPI programs, coordinating with our CM partner to move assets from the manufacturing line into lab environments under the direction of the System EPM. This requires hands-on ability to lead root cause analysis, rework, and change management with in-region teams.

You will coordinate and track the movement of factory servers from the manufacturing line to all lab environments, partnering with U.S.-based System EPMs and in-region team members spanning software, reliability, diagnostics, test, and EE.

This is a highly collaborative role requiring partnership with cross-functional organizations, including U.S.-based teams in Hardware Engineering, Reliability, Software, Test, Validation, Thermal, Product Design, Diagnostics, and Engineering Program Management.

##### Minimum Qualifications

- BS in Electrical Engineering, Computer Engineering, CS, or equivalent practical experience
- 4-8 years in systems engineering, hardware integration, or manufacturing engineering in a server or HPC environment
- Demonstrate capability in circuit and ARM system architecture, schematic, layout, BOM analysis
- Technical knowledges in low/high speed signal protocols
- Experience in I2C, USB, PCIE, Ethernet failure analysis
- Hands-on experience with SOC troubleshooting, board-level debug/diagnostics, firmware, low- and high-speed system interconnects, and power management and distribution
- Demonstrated ownership of a lab or production hardware environment: asset tracking, configuration management, and system disposition
- Experience directing CM or vendor teams in a manufacturing or lab environment
- Ability to operate effectively across time zones in a globally distributed, matrixed organization
- On-site at Taiwan manufacturing facility as primary work location
- Written and verbal communication fluency in English and Mandarin

##### Preferred Qualifications

- M.S. degree with 5~10 years of experience
- NPI experience on data center server hardware, custom ASICs and SOCs, or high-density server environments
- AI Scripting or automation skills (Python, Bash) applied to asset management, system monitoring, or lab tooling
- High-touch lab or early-access hardware environment experience
- Experience troubleshooting elusive issues that manifest as software problems but originate in server hardware or firmware, including debugging interactions between high-speed buses, firmware, and OS behavior

### 3.139 Audio Firmware Engineering Manager

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Audio Firmware Engineering Manager |
| 팀/조직 | Software and Services |
| 근무지 | Boulder, United States |
| 경력 요건 | 5+ years of embedded firmware/software engineering experience, with 2+ years successfully managing or leading technical  |
| 고용형태 | Standard |
| 게시일 | 2026-12-04 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697377/audio-firmware-engineering-manager |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do at Apple! Every day, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. We are looking for an experienced, technically grounded Audio Firmware Engineering Manager to lead our team in Boulder, Colorado.
The Media, Graphics, and Compute (MGC) Audio team delivers the low-level firmware and software foundation powering audio experiences across Apple’s ecosystem—including AirPods, Apple Watch, Mac, iPhone, iPad, HomePod, and Apple TV.
As the Boulder site lead, you will manage a focused, high-leverage team of senior firmware engineers and dedicated triage engineering. You will provide architectural guidance, advocacy, and strategic alignment for senior engineers carrying broad system responsibilities across multiple product lines, champion system stability and triage operations, and take ownership of bringing our Boulder audio hardware & firmware lab fully online. This role is ideal for a hands-on technical manager who thrives at the intersection of embedded systems, remote site leadership, and physical lab bring-up.

##### Description

In this role, you will lead Apple’s Audio Firmware engineering presence in Boulder, CO. The local team operates as an agile, high-impact group with broad technical scope across Apple’s product portfolio:
People & Technical Leadership: Manage and mentor a team consisting of senior firmware engineers and triage specialists. Given the senior nature of the team, members carry broad, end-to-end responsibilities across multiple product architectures and features. Your focus will be on providing high-level strategic and architectural direction, facilitating cross-functional alignment, removing technical roadblocks, and connecting local achievements into broader Apple-wide audio initiatives.
Boulder Audio Lab Bring-Up & Operations: Take operational ownership of the Boulder audio lab. Drive the setup, instrumentation, equipment procurement, and automation benches necessary to bring the facility fully online for local hardware bring-up, firmware validation, and issue reproduction.
System Triage & Fleet Stability: Partner with the local triage engineer and cross-functional teams across Apple to triage regressions, analyze crash/panic signatures, and drive fast, data-driven root-cause isolation for audio firmware issues across shipping and unreleased products.
Cross-Functional Bridge: Serve as the primary liaison between the Boulder site and Cupertino engineering groups (Audio Design, DSP, Silicon, OS/Kernel, and QA). Ensure clear visibility into project milestones, risks, and resource requirements.

##### Minimum Qualifications

- 5+ years of embedded firmware/software engineering experience, with 2+ years successfully managing or leading technical teams.
- Demonstrated experience leading senior engineers: Proven ability to manage high-autonomy technical leaders with broad project scope—guiding technical direction, conducting rigorous architectural reviews, and effectively unblocking complex cross-functional dependencies.
- Deep technical foundation in embedded systems: Strong fluency in C/C++, RTOS concepts, multi-core SoC architectures, memory constraints, and low-level hardware bring-up.
- Lab bring-up & operational experience: Practical experience planning, outfitting, and operating an embedded hardware/firmware test lab (DUT setups, debug probes, instrumentation, and test automation).
- Firmware triage & quality leadership: Familiarity with triage workflows, root-cause investigation of complex system/hardware regressions, and driving issues across cross-functional teams.
- Exceptional cross-site collaboration: Ability to build strong partnerships across remote sites (specifically Cupertino), advocating for local team initiatives and aligning on roadmap priorities.
- BS or MS in Computer Science, Computer Engineering, Electrical Engineering, or equivalent industry experience.

##### Preferred Qualifications

- Experience with audio protocols and subsystems (I2S, TDM, SoundWire, low-latency audio pipelines, or Bluetooth audio).
- Experience with JTAG/SWD debuggers, logic analyzers, and core-dump analysis.
- Hands-on familiarity with scripting and automation (Python, shell) for test infrastructure and lab tooling.
- Self-starter attitude comfortable managing local site logistics alongside technical team deliverables.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $185,400 and $320,700, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.140 Embedded QA Engineering Lead - Camera,  ISP FW & Driver

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Embedded QA Engineering Lead - Camera,  ISP FW & Driver |
| 팀/조직 | Hardware |
| 근무지 | Cupertino, United States |
| 경력 요건 | BS and a minimum of 10 years relevant industry experience |
| 고용형태 | Standard |
| 게시일 | 2026-12-10 |
| 분야 분류 | 엔지니어링 매니저 |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://jobs.apple.com/en-us/details/200699072/embedded-qa-engineering-lead-camera-isp-fw-driver |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

We are looking for an experienced and outcome-driven Embedded Quality Engineering lead to help deliver a best-in-class camera solution for iOS products. You will qualify ISP firmware and camera drivers across every hardware platform we ship, ensuring millions of Apple customers get a camera experience that just works — through every new sensor, every new feature, and every commit that touches the stack.  This is a fast-paced, high-performing team, and the work spans new hardware bring-up, new feature enablement, and continuous regression testing on every ISP code change.

##### Description

In this role, you will: 

Own regression testing for every ISP code change across multiple projects and active trains — discover regressions, triage failures, and catch issues before they land in the main codebase.
Drive parity feature validation on new hardware platforms — independently own re-validation of existing camera/ISP features against new sensors, proving nothing regressed.
Design test plans and test cases for new camera/ISP features — functionality, performance, power, stability, and image quality, and validate them end-to-end as they’re enabled, in parallel with development.
Build and maintain automated tests so test coverage keeps pace as hardware and feature count grow.
Collaborate with development and cross-functional QA teams to triage, diagnose, and debug issues to root cause; file high-quality, reproducible radars.
Identify coverage gaps and flag risks and trends to leadership.

##### Minimum Qualifications

- BS and a minimum of 10 years relevant industry experience
- 10+ years of QA experience testing embedded system products.
- Proficiency in Python or a similar scripting language.
- Experience applying AI-assisted development and testing tools — including prompt construction for test authoring, log analysis, and debugging.
- Experience developing system and feature level test plans and test cases.
- Experience developing automated tests for embedded systems or mobile devices.

##### Preferred Qualifications

- Understanding of camera technologies, the ISP pipeline, 3A, video formats, and color space.
- Experience with quality test gating in a large, multi-repo embedded codebase.
- Experience designing, developing, or maintaining test suites using Pytest or other framework.
- Experience setting up, integrating, or maintaining continuous integration and deployment pipelines using tools such as Jenkins.
- Comfort working across many concurrent trains/hardware platforms at once.
- Strong verbal and interpersonal skills, especially triaging with dev teams.
- Strong leadership and interpersonal skills, with the ability to guide teams through ambiguous and complex technical challenges.
- Experience on successful, large-volume consumer products.
- Passion to collaborate and iterate on ideas in a cross-functional team.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $175,500 and $311,700, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.141 Engineering Manager, Private Cloud Compute Inference Routing

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Engineering Manager, Private Cloud Compute Inference Routing |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-11-18 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200695783/engineering-manager-private-cloud-compute-inference-routing |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, iCloud Platform Engineering builds the server stack behind Push Notifications, iMessage, FaceTime, iCloud, iCloud Private Relay and Private Cloud Compute (PCC), the backbone of Siri AI and Apple Intelligence. We are looking for an Engineering Manager to lead PCC inference routing. These systems send every inference request to the right compute across a global, multi-region fleet, while keeping latency low, availability high and PCC's privacy guarantees intact.

This is a technically grounded leadership role for someone who thrives at scale, can bring clarity to complex and fast-changing environments, and is energized by building both systems and teams. You'll guide architectural direction, scale operational practices and develop the engineers and leaders who will shape how Apple delivers cloud inference.

##### Description

Routing LLM inference at Apple's scale takes systems that adapt to changing demand, available capacity and failures while keeping latency low and accelerator utilization high. As the fleet grows across regions and cells, routing must account for capacity and health across the whole fleet, not just a single site. PCC adds a basic architectural requirement: request content stays encrypted outside trusted compute nodes. You'll lead the design of routing and scheduling strategies within this privacy model. Together with inference and security teams, you'll evaluate techniques such as cache-aware request placement and prefill/decode disaggregation. Your scope includes the inference AI gateway layer, where requests are authenticated, metered, prioritized and streamed back to clients, all without exposing request content.

This work has broad reach. Every improvement to routing makes Siri AI and Apple Intelligence faster and more reliable, and makes better use of Apple's inference capacity. In your first year, you'll be expected to grow a high-performing organization, set a clear technical roadmap, and measurably improve routing latency, availability and fleet utilization.

##### Responsibilities

- Direct the recruitment, development, and leadership for engineers and engineering managers responsible for PCC’s inference routing and request scheduling services, fostering an inclusive culture
- Establish technical strategy with senior engineers, guiding architectural decisions and complex trade-offs in global traffic management, capacity-aware placement, load balancing, and failover
- Translate organizational objectives into actionable roadmaps, execution plans, and measurable results
- Oversee delivery of adaptive routing, admission control, prioritization, and overload management to maintain service responsiveness and share capacity fairly across competing workloads
- Evolve inference AI gateway capabilities, including —including authentication, token-aware rate limiting and quotas, model and version routing, fallback and retries, and streaming response delivery—operating on request metadata to preserve end-to-end encryption
- Collaborate with model serving and infrastructure leaders to assess prefill/decode disaggregation and cache locality optimizations within PCC’s privacy architecture
- Develop and scale robust operations through observability, service-level objectives (SLOs), testing, safe deployment, and incident management in partnership with Site Reliability Engineering (SRE)
- Enhance efficiency via benchmarking and capacity-aware scheduling, leveraging queueing delay, latency, throughput, and utilization to guide investment
- Provide senior leadership with transparent updates on team health, technical risk, and strategic trade-offs, converting complex technical issues into actionable decisions
- Partner with Siri AI, Apple Intelligence, infrastructure, security, and SRE teams to deliver well-integrated routing capabilities

##### Minimum Qualifications

- Extensive software engineering experience with a demonstrated track record of leading teams that design, build, and operate large-scale distributed systems in production environments—whether through direct management, indirect oversight, or a combination thereof
- Proven ability to recruit, develop, and retain high-performing engineers and leaders
- Experience delivering API gateways (preferably inference AI gateways), request routing, load balancing, scheduling, or traffic management systems at scale
- Expertise of LLM inference serving, including request routing, KV-cache placement and reuse, prefill/decode disaggregation, and the tradeoffs between latency, throughput and accelerator use
- A record of shipping highly reliable systems in high-availability environments, including leading incident management, on-call and reliability practices
- Strong technical depth: capable of contributing meaningfully to architectural and design discussions with senior engineers, with a server development background in Java, C/C++, Go or Swift
- Ability to drive alignment and execution across teams in complex, matrixed environments
- Bachelor’s degree in an engineering discipline or equivalent professional experience

##### Preferred Qualifications

- Proven leadership in developing LLM inference serving or routing platforms (e.g., llm-d, NVIDIA Dynamo, vLLM, SGLang, or managed inference services)
- Experience building or running inference AI gateways and their core behaviors: token-based rate limiting and usage metering, multi-model routing with fallback, retries and circuit breaking, and streamingresponse handling
- Track record of scaling teams and organizations during rapid growth while maintaining top-tier hiring and engineering standards
- Experience delivering capacity tiers, reservations or QoS for high-volume workloads, and improving accelerator utilization through cross-region, capacity-aware routing
- Understanding of privacy-preserving system design: TLS, X.509, key management, Oblivious HTTP, remote attestation
- Experience designing and maturing observability practices, including SLO/SLI frameworks, distributed tracing and on-call culture
- Experience with container orchestration systems such as Kubernetes
- Demonstrated ability to build psychologically safe, high-trust team environments that attract and retain top talent
- Experience formulating multi-year roadmaps in collaboration with product, research, and senior leadership within large organizations that prioritize quality and reliability

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $225,600 and $381,600, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.142 Engineering Manager, Systems Test Automation

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Engineering Manager, Systems Test Automation |
| 팀/조직 | Hardware |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 8+ years of experience in quality, test, or software engineering, including 2+ years managingengineers |
| 고용형태 | Standard |
| 게시일 | 2026-10-14 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200688614/engineering-manager-systems-test-automation |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here. At Apple, quality is what makes our products feel like magic. ProductSystems Quality (PSQ) tests Apple products where hardware, firmware, and software meet. We testunder real-world conditions, from the first prototypes through launch, so customers can trust ourproducts with what matters most. Our work helps Apple ship products that set the industry standardfor quality, with hardware and software designed together so everything works seamlessly, day afterday. You’ll join a collaborative team of engineers who hold themselves to a high technical standard and who rely on evidence, not opinion, to decide when a product is ready.

We’re hiring a technically grounded engineering manager to lead a team of quality engineers. Yourteam will measure system, sensor, and feature performance across Apple’s shipping and exploratoryhardware programs. You’ll advise leadership on whether each product is ready to ship.

##### Description

In this role, you’ll lead a team of engineers, decide what gets tested and how, and set the technicaldirection for test frameworks and infrastructure. You’ll lead code reviews, guide test architecture andsystem design, and give engineers clear technical direction. You’ll work closely with hardware,firmware, and software teams and turn test results into clear, evidence-based recommendations onproduct readiness.

##### Responsibilities

- Own a portfolio spanning test automation, firmware automation, and manual end-to-end testing of integrated software and hardware experience.
- Set technical direction for test frameworks and infrastructure.
- Lead architecture and design reviews, and give engineers direct feedback on code and test designs.Partner with hardware, firmware, and software teams to define test strategy, coverage, and exit riteria.
- Lead validation of shipping and exploratory hardware programs from early prototype through launch.
- Hire, manage, and develop the team, including mentoring junior engineers. Plan staffing and priorities across concurrent programs.
- Define and track quality metrics, and report status, risks, and a clear ship recommendation toleadership.

##### Minimum Qualifications

- Bachelor’s degree in Computer Science, Computer Engineering, Electrical Engineering, or a related field, or equivalent work experience
- 8+ years of experience in quality, test, or software engineering, including 2+ years managingengineers
- Experience as a senior or lead engineer designing test automation frameworks or infrastructure
- Experience setting test strategy for embedded firmware or system software
- Ability to review code and designs in Python and at least one of Swift, Objective-C, or C/C++

##### Preferred Qualifications

- Experience validating health, fitness, or sensor-based features, including supporting user studies or testing in regulated environments
- Experience with Apple test frameworks such as XCTest or XCUITest
- Experience debugging embedded firmware (real-time operating systems, bootloaders, sensor drivers) using logs, traces, and instrumented builds
- Experience with hardware-in-the-loop (HIL) testing, test fixtures, and lab instrumentation
- Experience with early hardware bring-up and shipping high-volume consumer hardware

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $183,700 and $319,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.143 Manager, Software Development Engineer in Test

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Manager, Software Development Engineer in Test |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-03 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200697505/manager-software-development-engineer-in-test |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what we could do together. At Apple, new ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Bring passion and dedication to your job, and there’s no telling what we could accomplish!

The Apple Services Engineering team is one of the most exciting examples of Apple’s long-held passion for combining art and technology. We are the people who power the App Store, Apple TV, Apple Music, Apple Podcasts, and Apple Books. And we do it on a massive scale, meeting Apple’s high standard for quality and excellence, to deliver a huge variety of entertainment in over 35 languages to more than 150 countries.

##### Description

We are seeking an experienced and highly motivated manager to lead an automation platform development team within Core Data and Intelligence QA organization. We are looking for a strong leader with a proven track record of developing people, processes, and teams. This role requires a deep understanding of test automation and test framework development from client to server. Additionally, you have a passion for developing the highest standards and quality of products. You are also a team player, eager to collaborate and establish partnerships with other quality and engineering organizations.

##### Minimum Qualifications

- Bachelor’s degree in a quantitative field, such as computer science, engineering, or mathematics.
- Experience leading a Software QA or Software Development team.
- In-depth knowledge and experience on building and operating scalable, effective client to server automation systems.
- Strong technical leadership and keen architecture sense.
- Honed practice of recruiting and developing employees, setting clear direction and goals, and establishing effective teams.
- Experience leading distributed teams across cultures and locations.
- High value for teamwork, collaboration, and driving cross-functional alignment. Comfortable influencing without control.
- Strong practice in stakeholder management.
- Ability to drive clarity in the midst of ambiguity.
- Superb communication skills. Ability to convey complicated concepts concisely, and tailor messaging to different audiences.

##### Preferred Qualifications

- Experience planning and leading software release cycles preferred.
- Experience with OS automation preferred (Swift, Python)
- AIML experience preferred.
- Experience with data quality and big data technologies preferred (e.g. SQL, Spark, Hadoop, Kafka, Flink).

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $206,200 and $356,400, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.144 Offensive Security Research Manager

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Offensive Security Research Manager |
| 팀/조직 | Software and Services |
| 근무지 | Paris, France |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-04-10 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200657190/offensive-security-research-manager |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Apple's Security Engineering & Architecture organization is responsible for the security of all Apple products. Passionate about safeguarding our users, we take an offensive approach to defense — finding and fixing vulnerabilities before they can be exploited. When it comes to securing more than a billion devices running the world's most sophisticated operating systems, that means finding vulnerabilities first.

Can you make a difference on this scale?  Join our extraordinary team of security researchers and help protect all Apple users.

##### Description

We engage in various activities, including vulnerability research, binary exploitation, security tooling development, fuzzing, machine learning, and many more. By developing and harnessing state-of-the-art technologies, we amplify our impact on Apple's product security. Our scope spans the full stack — from silicon, boot ROMs, and firmware to kernels, browsers, messaging applications, and beyond.

As an Offensive Security Research Manager, you will lead a team of security researchers working across these domains. You will be responsible for building and maintaining a high-performing team, setting technical direction, and ensuring your team's work has maximum impact on Apple's product security. You will help your engineers grow technically and professionally, remove obstacles, and create an environment where ambitious research can thrive.

You will also play a key role in defining research priorities, coordinating with partner teams across Apple, and communicating your team's findings and strategy to senior leadership. This role requires someone who can bridge deep technical expertise with strong people management — someone who understands the work, empowers the people doing it, and keeps the team focused on what matters most.

If this is you, we'd love to hear from you.

In-office roles in Paris, Cupertino, and other locations.

##### Minimum Qualifications

- Demonstrated experience leading and growing teams of offensive security researchers or engineers
- Broad technical understanding of vulnerability research, exploitation techniques, and security tooling across multiple domains (e.g., browsers, messaging, kernels, firmware, embedded systems)
- Proven ability to define and drive a technical strategy while balancing short-term deliverables with long-term research goals
- Outstanding communication and collaboration skills, with experience partnering across engineering organizations

##### Preferred Qualifications

- Hands-on background in offensive security research or exploitation
- Experience managing teams working across different security domains and locations, and balancing priorities accordingly
- Track record of recruiting, mentoring, and retaining top security talent
- Ability to apply AI techniques and tools, such as LLMs or Machine Learning, to scale security research
- Familiarity with Apple operating systems like iOS or macOS is nice-to-have, but not required

### 3.145 Secure IPC Manager- Core OS

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Secure IPC Manager- Core OS |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | Minimum 3 years of experience managing a systems software or infrastructure engineering team |
| 고용형태 | Standard |
| 게시일 | 2026-08-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200678859/secure-ipc-manager-core-os |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The Core OS software team is looking for an exceptional software engineering manager to lead a team focused on secure inter-process communication (IPC) technologies for Apple's operating systems. This team is responsible for the design, development, and evolution of next-generation secure communication mechanisms that underpin trust boundaries across Apple's platforms. The team's work spans multiple confidential, early-stage engineering initiatives that are foundational to the future security and integrity of iPhone, iPad, Mac, Watch, Apple TV, and Vision Pro product lines. This role requires close collaboration with security, kernel, and platform teams to ensure these technologies are robust, performant, and ready to support Apple's OS roadmap.

##### Description

Leadership and management of a team of engineers building secure, low-level communication infrastructure in a fast-paced environment
Ownership of the technical direction and delivery of multiple concurrent engineering initiatives 
Working with cross-functional and cross-organizational teams — including security, kernel, and platform architecture groups 
Building a technical roadmap that will help influence Apple's next-generation security architecture
Creating and promoting an engineering culture that encourages innovation while maintaining high standards for quality and productivity
Identifying and mitigating technical and resourcing risks across all initiatives owned by the team
Balancing priorities and staffing across multiple projects at different stages of maturity
Strengthening the team by hiring and retaining top engineering talent

##### Responsibilities

- Minimum Qualifications
- B.S. in Computer Science or equivalent experience
- Experience managing a systems software or infrastructure engineering team
- Direct experience with low-level systems software, IPC mechanisms, or security-critical infrastructure
- Deep understanding of operating system fundamentals
- Proven track record of successful and timely delivery of complex systems software
- Strong written and verbal communication skills, able to tailor messaging for technical and non-technical audiences

##### Minimum Qualifications

- Deep understanding of the C programming language
- Knowledge of Swift, Objective-C, or C++
- Knowledge of compiler design, implementation, or toolchain development
- Experience with UNIX systems and low-level IPC primitives
- Minimum 3 years of experience managing a systems software or infrastructure engineering team
- History of shipping complex initiatives on schedule despite ambiguous or shifting requirements
- Skilled at running effective status reviews, escalations, and alignment meetings across teams

##### Preferred Qualifications

- Deep understanding of the C programming language
- Knowledge of Swift, Objective-C, or C++
- Knowledge of compiler design, implementation, or toolchain development
- Experience with UNIX systems and low-level IPC primitives
- History of shipping complex initiatives on schedule despite ambiguous or shifting requirements
- Skilled at running effective status reviews, escalations, and alignment meetings across teams

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $206,200 and $356,400, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.146 Security Software Engineering Manager - Systems & Kernel

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Security Software Engineering Manager - Systems & Kernel |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Standard |
| 게시일 | 2026-12-01 |
| 분야 분류 | 엔지니어링 매니저 |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://jobs.apple.com/en-us/details/200692562/security-software-engineering-manager-systems-kernel |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The SPEAR team in Apple’s Security Engineering & Architecture organization is hiring a collaborative system software engineering manager with a drive to improve the security of end-user devices.

SPEAR is a dedicated team of software engineers who make highly impactful security improvements across all of Apple’s operating systems. We operate as a tiger team to do hands-on work making security improvements in Apple's kernel, drivers, and coprocessor firmware. These improvements include accelerating the transition to memory-safe languages and undertaking deep refactors to reorient key system components to build security into their core. Our work results in significant improvements to the security of Apple’s products without compromising the stability and performance that over a billion users rely on every day.

##### Description

As an engineering manager in SPEAR, you will lead projects in collaboration with other teams across the lower levels of Apple’s software stack to harden the security of our operating systems. Your team will deliver well-designed, robust, and maintainable system software features that meaningfully improve end-user security. The team will be on the leading edge of responsible AI adoption, unlocking new possibilities to achieve ambitious security goals with higher quality than was previously attainable. As a leader in a growing organization, you will hire and develop talented engineers who will help set the standard for cross-functional collaboration and engineering excellence.

As a result of the collective effort of dedicated engineers like yourself, Apple’s products are the most secure consumer devices on the market. Our mission is to continue to advance the state of the art in software security. Our goal isn’t simply to be the most secure: we’re working to ensure the safety of every user’s digital life, even against the most malicious and well-resourced adversaries.

##### Responsibilities

- Lead and manage a team of collaborative software engineers improving the security of critical low-level operating system software.
- Grow the team by hiring and developing top engineering talent at all experience levels.
- Manage ambitious software security projects through their entire lifecycle, including concept, design, implementation, testing, and integration.
- Provide technical oversight of the team’s projects to ensure they are delivering significant and durable improvements to the security and quality of Apple’s operating system software.
- Foster a collaborative team culture, leading by example to approach every challenge as an opportunity to deepen mutual understanding and respect through creative problem solving.
- Drive continuous improvement within the team, analyzing every project for improvement opportunities and following through to ensure they are implemented.
- Guide the team in integrating AI into the software development process, raising the bar on testing and tooling to both accelerate progress and improve the quality of our results.
- Partner with other security engineering leaders to develop your team’s roadmap and respond to emerging threats.

##### Minimum Qualifications

- Experience leading a low-level system software team developing kernel, device driver, firmware, or hypervisor software with stringent security requirements
- Deep understanding of operating system fundamentals
- Understanding of software security principles
- Knowledge of hardware and CPU architecture
- Experience building a strong and diverse team, promoting healthy team culture, driving process improvements, and supporting career growth of team members
- Proven track record of owning and leading successful delivery of software projects
- Enthusiastic, empathetic, and collaborative approach to multi-functional projects

##### Preferred Qualifications

- Experience hardening system software through memory-safe language or low-level security mitigations
- Enthusiasm to apply AI to problems requiring engineering rigor and high-quality outcomes

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $206,200 and $356,400, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.147 Software Development Engineer in Test - Manager

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Development Engineer in Test - Manager |
| 팀/조직 | Software and Services |
| 근무지 | Hyderabad, India |
| 경력 요건 | 10+ years in Quality roles testing and automating large scale customer-facing systems with sophisticated distributed int |
| 고용형태 | Standard |
| 게시일 | 2026-11-12 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200693638/software-development-engineer-in-test-manager |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Imagine what you could do here. At Apple, new ideas have a way of becoming outstanding products, services, and customer experiences very quickly. Bring passion and dedication to your job, and there's no telling what you could accomplish.
Apple’s Sales organization generates the revenue needed to fuel our ongoing development of products and services. This, in turn, enriches the lives of hundreds of millions of people around the world. We are, in many ways, the face of Apple to our largest customers.
We’re looking for a talented individual who is passionate about crafting, implementing, and operating AI solutions that have a direct and measurable impact on Apple Sales and its customers.
We’re seeking a visionary Software Development Engineer in Test (SDET)/QE Engineering Manager to own and test end-to-end application workflows using AI. This role will focus on implementing and maintaining QE frameworks, instrumentation, and workflows that help us understand how well our applications perform, where they fail, and how they improve over time.
This role will operate in both capacities, to augment existing AI roadmap, as well as innovate and trailblazing new frontier tech projects, crafting AI experiences that reduce time to insights and catalyze decision making.

##### Description

As a QE manager, you will build and lead a team of engineers as a part of a global horizontal Quality Engineering group focused on a breadth of technologies and applications including very highly scalable distributed applications, No-SQL platforms, internal search platforms, end customer facing websites and services, critical security systems, machine learning and anomaly detection systems, software-load balancing, among others. 
Build, develop, innovate, and retain a hard-working team of quality engineers and build an environment where they can thrive and succeed. Act as a role model for your team when it comes to getting things done and exceeding expectations. 
Your skills in relationship management and partnership should be outstanding as this role requires to quickly understand and respond to peer teams’ needs and work with management and engineering leadership, developers, quality engineers, project managers, and multi-functional teams who take ownership in building outstanding scalable solutions. You will work in a fast-paced software development environment and continuously enhance our automation infrastructure to move towards continuous deployment where every code change is thoroughly tested and considered ready to be deployed. 
You will be the quality DRI on product features. To be successful, you will need to supervise and communicate release readiness, identify any gaps, and consistently assess new and innovative ways to improve automation solutions. While the primary role is leading/managing employees, you should have deep technical knowledge of distributed systems and cloud computing, platform as a service, and microservices architecture. We expect that you have strong experience working with short release cycles, do not hesitate to code, and actively participate in design and code reviews.

##### Responsibilities

- Design robust test plans with a broad system understanding and in close collaboration with development and product management.
- Own regression testing for the Agile releases — defining and executing the regression suite needed before each release ships.
- Sign off on quality at go/no-go, acting as the final quality gate before release.
- Triage the Ready-for-Release defect queue, prioritizing and driving defects to closure ahead of each release.
- Test management: Manage a single place where test cases live, maintaining it as the one source of truth for the team's test coverage.
- Communicate status and quality metrics to all project status stakeholders in a timely manner. Drive issue resolution.
- Refine and expand existing test automation infrastructure and strategies with a focus on configurability, scalability, low complexity and reuse.
- Define automation best practices for the team and mentor junior team members on automation techniques and technology. Perform peer code reviews.
- Champion best software testing practices within the team and evangelise software development practices that improve software quality across the organisation.
- Be hands-on: participate in various testing activities, including manual testing, automating test cases, and troubleshooting issues.

##### Minimum Qualifications

- 10+ years in Quality roles testing and automating large scale customer-facing systems with sophisticated distributed integrations
- 3+ years managing quality engineers responsible for qualifying features through the complete software development life cycle
- Ability to act as a leader to increase efficiency through process improvements and automation, increase test coverage through automation, reduce customer-impacting defects, make informed risk-based decisions, and improve chances of success and promote software testing standards and mentor engineers in the team
- Ability to build, drive and support automation test strategy. Dedication to delivering great software and releasing it quickly, efficiently, and with growing quality. (white box + black box, automation, functional, performance, stress testing)
- Excellent knowledge of QE automation architecture, methodologies, processes, and tools.
- Hands on in automating functional, system and integration tests. Experience in tools like Playwright, Selenium WebDriver, Cucumber-JVM, Appium for API, Web, iOS and MacOS platforms.
- Experience creating multiple test frameworks from scratch. Experience in Java or Python, familiar with databases, SQL, and scripting languages.
- Understanding of REST and RESTful services.
- Applied knowledge of GenAI, micro-services, recommendation systems, and context engineering.
- Familiarity with AI evaluation concepts such as Golden datasets, LLM-as-judge and experience with different LLM ecosystems (OpenAI, Anthropic, Gemini, etc.)
- Experience with CI/CD or release validation workflows, deployment process and code quality checking tools.
- Knowledge of project management, and productivity tools such as Wrike and Miro.
- Strong time management skills with the ability to collaborate across multiple teams.
- Able to balance competing priorities, long-term projects, and ad hoc requirements.
- Ability to work in a fast-paced, dynamic, constantly evolving business environment.
- Working across global teams to ensure alignment of product development.
- We're looking for someone with an eagerness and ability to learn new skills and solve dynamic problems in an encouraging and expansive environment.
- Ability to collaborate and influence multi-functional teams within your area of responsibility.
- Excellent interpersonal communication skills, both verbal and written.
- Collaborate with multi-functional and globally distributed teams

##### Preferred Qualifications

- Highly organised, creative, motivated, and passionate about achieving results.
- Creative thinker and strong problem solver with meticulous attention to detail.
- Experience working in Unix/Linux environments
- An enthusiasm for user-focused design & high-quality products.
- Excellent written and verbal communication skills to facilitate close interaction with development teams, management, and other teams within Apple

### 3.148 Software Engineering Manager, Security, SEAR

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineering Manager, Security, SEAR |
| 팀/조직 | Software and Services |
| 근무지 | Cupertino, United States |
| 경력 요건 | 5+ years leading security/software teams |
| 고용형태 | Standard |
| 게시일 | 2026-03-27 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200589802/software-engineering-manager-security-sear |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

Embedded within Apple’s Security Engineering & Architecture organization, the Data Protection team’s mission is to keep our customer’s on-device content secure even when lost, stolen, or confiscated. We are seeking an experienced security engineering manager to lead this team of talented engineers responsible for designing, developing, and maintaining Data Protection technologies while balancing security, performance, and usability.
These technologies comprise content encryption at rest, passcode security, software attestation, key management, boot security, and more. They span from system-on-a-chip and accessory hardware through Secure Enclave, kernel, and userland software. The team works closely with other engineering teams across Apple to ensure seamless integration of Data Protection into all of our products: Mac, iPhone, iPad, Apple Watch, Apple TV, Vision Pro.
We design and secure software for hundreds of millions of users. We make products that people LOVE. We are committed to user privacy and security. We have some of the most creative, passionate, hardworking engineers in the industry. We challenge each other to go beyond the norm to find new, innovative ways of solving problems and to make software safer, easier, and more fun to use. Not many jobs can offer all of these things. Security engineering jobs at Apple do, and much more.

##### Description

As the leader of this team, you will push Data Protection technologies to the next level. You will:
Work with cross-functional teams across Silicon Engineering, Software Engineering, and Product Management, to define and implement security solutions that balance competing factors such as ease of use, performance, and of course security.
Collaborate with our Silicon Engineering group on new hardware and products.
Create practices that set new benchmarks in software assurance.
Transform the developer experience to ensure the application of the highest content protection possible.
Anticipate and stay ahead of evolving threats and vulnerabilities.
Build robust recovery mechanisms that safeguard customer data.
Encourage and guide your team members to reach their full potential in impact, influence, and long-term career success.

##### Minimum Qualifications

- 5+ years leading security/software teams
- Excellent skills for coaching team members and fostering partnerships across organizational boundaries
- Track record of shipping pragmatic security technologies in customer-facing services or products
- Highly professional attitude, with the ability to deliver solid work on tight schedules with a high bar for quality

##### Preferred Qualifications

- Strong understanding of operating systems internals, and experience with systems programming
- Strong understanding of applied cryptography, access control, and other security mechanisms
- Programming background, in C, C++, Objective-C, and/or Swift
- An understanding of past, current, and emerging security exploit trends

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $206,200 and $356,400, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.149 Software Engineering Manager, cloudOS Core Systems

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software Engineering Manager, cloudOS Core Systems |
| 팀/조직 | Software and Services |
| 근무지 | Seattle, United States |
| 경력 요건 | 8+ years of proven excellence in system software development, or equivalent experience |
| 고용형태 | Standard |
| 게시일 | 2026-11-12 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200694835/software-engineering-manager-cloudos-core-systems |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

The cloudOS Core Systems team is looking for an energetic, hands-on technical leader to join us as a manager.
You will be part of a team that builds and maintains system software such as  runtime libraries, frameworks, and daemons that will power the next generations of data centers. We provide one reliable, secure abstraction layer so clients can manage hardware and run applications across different Apple silicon hardware, including Private Cloud Compute (PCC), Apple cloud, and 3P use cases. Our work sits at the intersection of cloud services, software experiences, and future Apple silicon. We deliver the server software that powers Apple Intelligence. We are seeking a deeply experienced software engineering manager who stays close to the technology to help drive our technical roadmap and software delivery.

##### Description

Our team abstracts the management of Apple silicon hardware (APB, BMC and compute node), the OS platform functionality workloads need on the compute node, and observability across hardware and clients.
As a technical manager, you will lead a team of engineers across the stack, from low-level OS and OS services to data center services, and APIs. You will stay close to architecture, design reviews, and trade-offs, and partner with teams in Cupertino, Seattle, and London to deliver high quality, privacy- and security-first features on tight timelines, from concept to production.
You will hire and grow engineers, shape the team's roadmap, and represent the team to senior leadership and partners. You should be motivated, comfortable with uncertainty and competing priorities, and an excellent communicator. This position requires a self-motivated individual with strong technical depth, exceptional people management skills, and the ability to navigate ambiguity in a fast-paced environment.

##### Responsibilities

- Build, mentor, and manage an inclusive team of high-performing engineers
- Foster talent by driving hiring and onboarding, managing performance, and prioritizing team health and growth paths
- Define the strategic vision and technical roadmap for the team's system software and services
- Drive the execution of complex, multi-year projects end-to-end, balancing rapid iteration with long-term architectural stability
- Partner closely with cross-functional hardware, product, security, privacy, and cloud teams to deliver secure and reliable experiences
- Foster a culture of engineering excellence, with a focus on system reliability, scalable architecture, observability, performance, and cost efficiency
- Spot problems before they occur, proactively resolve cross-functional bottlenecks, and present your team's work to executive leadership to advocate for resources and technical direction
- Champion the security and privacy of user content, ensuring the team consistently applies secure-by-design and privacy-by-design principles in all architecture and delivery

##### Minimum Qualifications

- 8+ years of proven excellence in system software development, or equivalent experience
- 3+ years of engineering management experience, with a proven track record of delivering complex, large-scale engineering projects across multiple teams or organizations.
- Experience building and shipping OS-level software on an operating system team, with observability for systems at scale (telemetry, logging, metrics, and diagnostics) and datacenter platforms (server platform, BMC, or hardware management software)
- BS or M.S. in Computer Science, Computer Engineering, Electrical Engineering, or equivalent experience
- Self-directed: the ability to drive a strategy or project from a simple idea to production
- Proven track record of strong execution: setting clear priorities, holding the team to a high quality bar, and consistently delivering complex projects on schedule with measurable outcomes

##### Preferred Qualifications

- Passion for product ownership and track record of product development
- Proven ability to coordinate the efforts of multiple teams and drive alignment across organizations
- Experience building operating systems, kernels, drivers, daemons, frameworks
- Expertise and proficiency in C, C++, Objective-C, or Swift
- Experience with hardware management and bring-up software, such as BMC, firmware, or embedded and platform software, and with observability and diagnostics across hardware and OS
- Experience with designing, implementing and operating large scale distributed systems and networking protocols
- Experience growing a team and leading change across multiple sites
- Knowledge: Networking Protocols, Security, Privacy, Cryptography (TLS, cryptographic chain of trust, data encryption at rest, Key Transparency, end to end encryption)
- Track record of hiring, developing, and retaining strong engineers

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $195,700 and $338,400, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

### 3.150 Software QE Engineering Manager

| 항목 | 내용 |
|---|---|
| 회사 | Apple |
| 포지션명 | Software QE Engineering Manager |
| 팀/조직 | Software and Services |
| 근무지 | Sunnyvale, United States |
| 경력 요건 | 10+ years of experience in software quality assurance, platform validation, or systems testing |
| 고용형태 | Standard |
| 게시일 | 2026-09-04 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://jobs.apple.com/en-us/details/200672193/software-qe-engineering-manager |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

##### Summary

At Apple, great ideas have a way of becoming extraordinary products, services, and customer experiences very quickly. Claris International Inc., an Apple company, is seeking a Manager of Software Quality (QE) to lead a team of quality engineers responsible for validating and ensuring the reliability of mission-critical server and data platform technologies for client-facing solutions.

In this role, you will combine deep expertise in quality engineering, platform validation, automation strategy, and release readiness with strong execution leadership. You will ensure complex platform initiatives are delivered on time, meet production-grade quality standards, and provide exceptional customer reliability and operational resilience. You will partner closely with engineering, cloud, infrastructure, and product teams to translate technical requirements into scalable validation strategies while fostering a culture of accountability, operational excellence, and continuous improvement.

##### Description

As an Software Quality Engineering (QE) Manager, you will lead the quality strategy, validation architecture, and release readiness for mission-critical server and FileMaker platform technologies. You will own the end-to-end quality lifecycle, partnering with cross-functional teams to ensure scalable, resilient, and secure capabilities are delivered. Your leadership will drive technical quality direction, enabling reliable data services and world-class customer experiences across the ecosystem.

##### Responsibilities

- Lead teams of quality assurance engineers to design, execute, and evolve comprehensive quality strategies for FileMaker Server and platform technologies.
- Define test architecture and establish scalable automation frameworks across Server, Client, WebDirect, APIs, and cloud or on-premises deployments.
- Partner with engineering and product management teams to ensure clear quality requirements, acceptance criteria, and release readiness standards.
- Drive performance, scalability, failover, backup, and high-availability validation for production-scale environments.
- Lead root-cause analysis efforts for defects, coordinate cross-functional resolution strategies, and enforce quality standards for security, compliance, and disaster recovery.
- Manage dependencies, risks, schedules, and tradeoffs proactively to support committed delivery timelines.
- Coach engineers to think from a customer-impact perspective, fostering a culture of execution excellence and continuous improvement.
- Design autonomous frameworks and leverage AI-powered tools to generate test suites, measure hallucination rates, and ensure ethical AI deployments.

##### Minimum Qualifications

- Bachelor’s degree in Computer Science, Engineering, or equivalent experience.
- 10+ years of experience in software quality assurance, platform validation, or systems testing.
- 5+ years of leadership experience managing technical quality assurance (QA), quality engineering (QE) or platform validation teams supporting enterprise-scale or client-facing systems.
- Experience validating scalable architectures across Server, Client, WebDirect, APIs, and cloud or on-premises deployments.
- Experience delivering releases on schedule while maintaining quality standards.
- Experience with test planning, automation strategies, regression management, and release readiness processes.
- Experience with performance, scalability, failover, backup, recovery, and resiliency testing.
- Experience preparing and presenting technical quality risks and release status reports to cross-functional stakeholders.

##### Preferred Qualifications

- Experience with the Claris FileMaker platform, including Server, Pro, WebDirect, and Data API.
- Knowledge of modern cloud platforms such as AWS, Azure, or Google Cloud, including hybrid deployment models.
- Knowledge of security validation, compliance standards, and enterprise operational requirements such as SOC 2, GDPR, or HIPAA.
- Experience transitioning teams from traditional QA to AI-driven workflows and validating complex, multi-step AI reasoning systems.
- Ability to coach and develop team members while fostering an inclusive environment that encourages diverse perspectives and collaboration.
- Expertise leading design of autonomous frameworks using self-healing scripts and AI-First Automation tools to drastically reduce manual maintenance and speed up delivery.
- Experience directing adoption of AI-powered automation frameworks (e.g., self-healing test scripts, AI-generated test suites) to reduce manual maintenance and accelerate release velocity across the team.
- Expertise with AI-powered tools to rapidly generate comprehensive test suites and edge cases directly from code and user stories.
- Experience establishing organizational rigorous testing standards for bias detection, safety, and regulatory compliance to ensure ethical AI deployments across the enterprise.

##### Pay & Benefits

At Apple, base pay is one part of our total compensation package and is determined within a range. This provides the opportunity to progress as you grow and develop within a role. The base pay range for this role is between $212,600 and $319,800, and your base pay will depend on your skills, qualifications, experience, and location.  
  
Apple employees also have the opportunity to become an Apple shareholder through participation in Apple’s discretionary employee stock programs. Apple employees are eligible for discretionary restricted stock unit awards, and can purchase Apple stock at a discount if voluntarily participating in Apple’s Employee Stock Purchase Plan. You’ll also receive benefits including: Comprehensive medical and dental coverage, retirement benefits, a range of discounted products and free services, and for formal education related to advancing your career at Apple, reimbursement for certain educational expenses — including tuition. Additionally, this role might be eligible for discretionary bonuses or commission payments as well as relocation. [Learn more about Apple Benefits](https://www.apple.com/careers/us/benefits.html)  
  
Note: Apple benefit, compensation and employee stock programs are subject to eligibility requirements and other terms of the applicable plan or program.

## 4. 본문 미수록 관련 공고 (목록만)

수록 상한(회사당 150건)을 넘어 본문 없이 목록만 남긴 관련 공고다. 우선순위는 한국 근무지 → 커널·드라이버·펌웨어·시스템SW·인터커넥트 → 런타임·컴파일러 → HW 순이었다.

| # | 포지션 | 분야 | 팀/조직 | 근무지 |
|---|---|---|---|---|
| 1 | [CPU Power Engineer](https://jobs.apple.com/en-us/details/200657951/cpu-power-engineer) | 보드·서버 HW·SI/PI | Hardware | Beaverton, United States of America |
| 2 | [CPU Power Engineer](https://jobs.apple.com/en-us/details/200668092/cpu-power-engineer) | 보드·서버 HW·SI/PI | Hardware | Beaverton, United States of America |
| 3 | [Digital Hardware Engineer](https://jobs.apple.com/en-us/details/200657758/digital-hardware-engineer) | 보드·서버 HW·SI/PI | Hardware | Sunnyvale, United States of America |
| 4 | [Electrical Engineer - Strategic Design](https://jobs.apple.com/en-us/details/200697290/electrical-engineer-strategic-design) | 보드·서버 HW·SI/PI | Hardware | San Jose, United States of America |
| 5 | [Electrical Engineer - Test and Instrumentation](https://jobs.apple.com/en-us/details/200635833/electrical-engineer-test-and-instrumentation) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 6 | [GPU Power Efficiency Engineer](https://jobs.apple.com/en-us/details/200641944/gpu-power-efficiency-engineer) | 보드·서버 HW·SI/PI | Hardware | Austin, United States of America |
| 7 | [Graphics Power Analysis & Optimization Engineer](https://jobs.apple.com/en-us/details/200657605/graphics-power-analysis-optimization-engineer) | 보드·서버 HW·SI/PI | Hardware | Santa Clara, United States of America |
| 8 | [Hardware  System Design Electrical Engineer - iPhone Devboard](https://jobs.apple.com/en-us/details/200698528/hardware-system-design-electrical-engineer-iphone-devboard) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 9 | [Hardware System Engineer – iPhone System Technologies — SoC](https://jobs.apple.com/en-us/details/200691530/hardware-system-engineer-iphone-system-technologies-soc) | 보드·서버 HW·SI/PI | Hardware | Shanghai, China |
| 10 | [Hardware System Integration Electrical Engineer - Mac](https://jobs.apple.com/en-us/details/200672821/hardware-system-integration-electrical-engineer-mac) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 11 | [Hardware System Integration Electrical Engineer - Mac](https://jobs.apple.com/en-us/details/200677520/hardware-system-integration-electrical-engineer-mac) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 12 | [Hardware System Integration Electrical Engineer - Mac](https://jobs.apple.com/en-us/details/200689200/hardware-system-integration-electrical-engineer-mac) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 13 | [Hardware Systems Engineer](https://jobs.apple.com/en-us/details/200689616/hardware-systems-engineer) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 14 | [Hardware Systems Engineer - Board Design](https://jobs.apple.com/en-us/details/200657291/hardware-systems-engineer-board-design) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 15 | [Hardware Systems Integration (iPhone)](https://jobs.apple.com/en-us/details/200693800/hardware-systems-integration-iphone) | 보드·서버 HW·SI/PI | Hardware | San Diego, United States of America |
| 16 | [Hardware Systems Integration Engineer](https://jobs.apple.com/en-us/details/200648249/hardware-systems-integration-engineer) | 보드·서버 HW·SI/PI | Hardware | Sunnyvale, United States of America |
| 17 | [Hardware Systems Integration Engineer](https://jobs.apple.com/en-us/details/200674463/hardware-systems-integration-engineer) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 18 | [SoC Power Analysis and Optimization Engineer](https://jobs.apple.com/en-us/details/200645454/soc-power-analysis-and-optimization-engineer) | 보드·서버 HW·SI/PI | Hardware | Austin, United States of America |
| 19 | [SoC Power Spec Engineer](https://jobs.apple.com/en-us/details/200645447/soc-power-spec-engineer) | 보드·서버 HW·SI/PI | Hardware | Austin, United States of America |
| 20 | [System Engineer - Q](https://jobs.apple.com/en-us/details/200665610/system-engineer-q) | 보드·서버 HW·SI/PI | Hardware | Herzliya, Israel |
| 21 | [iPad Hardware System EE](https://jobs.apple.com/en-us/details/200679839/ipad-hardware-system-ee) | 보드·서버 HW·SI/PI | Hardware | Shenzhen, China |
| 22 | [iPad Hardware Systems Integration Engineer](https://jobs.apple.com/en-us/details/200237136/ipad-hardware-systems-integration-engineer) | 보드·서버 HW·SI/PI | Hardware | Shenzhen, China |
| 23 | [iPhone Hardware System Design Electrical Engineer](https://jobs.apple.com/en-us/details/200683882/iphone-hardware-system-design-electrical-engineer) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 24 | [iPhone Hardware System Design Electrical Engineer](https://jobs.apple.com/en-us/details/200694618/iphone-hardware-system-design-electrical-engineer) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 25 | [iPhone System Electrical Engineer](https://jobs.apple.com/en-us/details/200685012/iphone-system-electrical-engineer) | 보드·서버 HW·SI/PI | Hardware | Shenzhen, China |
| 26 | [iPhone System Engineer – Power & Charging](https://jobs.apple.com/en-us/details/200676487/iphone-system-engineer-power-charging) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 27 | [iPhone System Integration EE](https://jobs.apple.com/en-us/details/200685887/iphone-system-integration-ee) | 보드·서버 HW·SI/PI | Hardware | Cupertino, United States of America |
| 28 | [GPU Compiler Engineer](https://jobs.apple.com/en-us/details/200687712/gpu-compiler-engineer) | ML 컴파일러 | Software and Services | London, United Kingdom |
| 29 | [GPU Compiler Engineer](https://jobs.apple.com/en-us/details/200692943/gpu-compiler-engineer) | ML 컴파일러 | Software and Services | Cupertino, United States of America |
| 30 | [Internship - Compiler Engineering](https://jobs.apple.com/en-us/details/200690664/internship-compiler-engineering) | ML 컴파일러 | Software and Services | London, United Kingdom |
| 31 | [JavaScript Virtual Machine Compiler Engineer](https://jobs.apple.com/en-us/details/200631874/javascript-virtual-machine-compiler-engineer) | ML 컴파일러 | Software and Services | Cupertino, United States of America |
| 32 | [AI Research Engineer - Chip Design](https://jobs.apple.com/en-us/details/200693100/ai-research-engineer-chip-design) | DFT·PD·아날로그/PHY | Machine Learning and AI | Haifa, Israel |
| 33 | [AMS Lab Validation Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200687226/ams-lab-validation-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 34 | [AMS STA / Timing Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200687195/ams-sta-timing-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 35 | [AMS SerDes Robustness Analysis Validation Architect](https://jobs.apple.com/en-us/details/200642087/ams-serdes-robustness-analysis-validation-architect) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 36 | [ASIC Design & Integration Engineer - Pixel IP](https://jobs.apple.com/en-us/details/200696537/asic-design-integration-engineer-pixel-ip) | DFT·PD·아날로그/PHY | Hardware | Waltham, United States of America |
| 37 | [ASIC Design Engineer — IP Integration & Implementation](https://jobs.apple.com/en-us/details/200673851/asic-design-engineer-ip-integration-implementation) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 38 | [ASIC Design and Integration Engineer](https://jobs.apple.com/en-us/details/200643608/asic-design-and-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 39 | [ASIC Design and Integration Engineer](https://jobs.apple.com/en-us/details/200690231/asic-design-and-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 40 | [ASIC Design and Integration Engineer – Silicon Security](https://jobs.apple.com/en-us/details/200652708/asic-design-and-integration-engineer-silicon-security) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 41 | [Advanced Package Development Engineer](https://jobs.apple.com/en-us/details/200693023/advanced-package-development-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 42 | [Advanced Packaging Development Engineer](https://jobs.apple.com/en-us/details/200693794/advanced-packaging-development-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 43 | [Analog ASIC Architect](https://jobs.apple.com/en-us/details/200687522/analog-asic-architect) | DFT·PD·아날로그/PHY | Hardware | Austin Metro Area, United States of America |
| 44 | [Analog Design Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200693399/analog-design-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 45 | [Analog Design Engineer - Advanced Technologies Group](https://jobs.apple.com/en-us/details/200691527/analog-design-engineer-advanced-technologies-group) | DFT·PD·아날로그/PHY | Hardware | Haifa, Israel |
| 46 | [Analog Design Engineer - SERDES](https://jobs.apple.com/en-us/details/200687222/analog-design-engineer-serdes) | DFT·PD·아날로그/PHY | Hardware | Dublin, Ireland |
| 47 | [Analog Design Lead - Custom Silicon Management](https://jobs.apple.com/en-us/details/200669866/analog-design-lead-custom-silicon-management) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 48 | [Analog Design Lead - Power Management](https://jobs.apple.com/en-us/details/200677137/analog-design-lead-power-management) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 49 | [Analog IC Design Intern](https://jobs.apple.com/en-us/details/200685852/analog-ic-design-intern) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 50 | [Analog Layout Automation Engineer](https://jobs.apple.com/en-us/details/200687006/analog-layout-automation-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 51 | [Analog Layout Automation Engineer (f/m/d)](https://jobs.apple.com/en-us/details/200687202/analog-layout-automation-engineer-f-m-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 52 | [Analog Mixed Signal IP Post Silicon Validation](https://jobs.apple.com/en-us/details/200675107/analog-mixed-signal-ip-post-silicon-validation) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 53 | [Analog Mixed-Signal Design Software Engineer](https://jobs.apple.com/en-us/details/200684916/analog-mixed-signal-design-software-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 54 | [Analog Mixed-Signal Modeling Software Engineer](https://jobs.apple.com/en-us/details/200654396/analog-mixed-signal-modeling-software-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 55 | [Analog Mixed-Signal Modeling Software Engineer](https://jobs.apple.com/en-us/details/200672633/analog-mixed-signal-modeling-software-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 56 | [Analog Mixed-Signal Modeling Software Engineer  (m/f/d)](https://jobs.apple.com/en-us/details/200687229/analog-mixed-signal-modeling-software-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 57 | [Analog Mixed-Signal Validation System Lead](https://jobs.apple.com/en-us/details/200591218/analog-mixed-signal-validation-system-lead) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 58 | [Analog Simulation/Env Automation CAD Engineer](https://jobs.apple.com/en-us/details/200656322/analog-simulation-env-automation-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 59 | [Analog Simulation/Env Automation CAD Engineer](https://jobs.apple.com/en-us/details/200656670/analog-simulation-env-automation-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 60 | [Analog/Custom Design Automation Intern (m/f/d)](https://jobs.apple.com/en-us/details/200697238/analog-custom-design-automation-intern-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 61 | [Analog/Mixed-Signal  IC Design Engineer](https://jobs.apple.com/en-us/details/200596888/analog-mixed-signal-ic-design-engineer) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 62 | [Battery Management Systems IC Engineer](https://jobs.apple.com/en-us/details/200675356/battery-management-systems-ic-engineer) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 63 | [CAD -Physical Design](https://jobs.apple.com/en-us/details/200697012/cad-physical-design) | DFT·PD·아날로그/PHY | Hardware | Herzliya, Israel |
| 64 | [CAD Automation and ML Engineer](https://jobs.apple.com/en-us/details/200694953/cad-automation-and-ml-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 65 | [CAD Automation and Mixed-Signal Simulation Engineer](https://jobs.apple.com/en-us/details/200680364/cad-automation-and-mixed-signal-simulation-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 66 | [CAD Engineer - Custom EMIR Methodology](https://jobs.apple.com/en-us/details/200658002/cad-engineer-custom-emir-methodology) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 67 | [CAD Engineer - Signoff Infrastructure](https://jobs.apple.com/en-us/details/200684809/cad-engineer-signoff-infrastructure) | DFT·PD·아날로그/PHY | Hardware | San Jose, United States of America |
| 68 | [CAD Engineer - Timing for Gate-Level Flows & Methodologies](https://jobs.apple.com/en-us/details/200657612/cad-engineer-timing-for-gate-level-flows-methodologies) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 69 | [CAD Engineer – EMIR Signoff](https://jobs.apple.com/en-us/details/200687318/cad-engineer-emir-signoff) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 70 | [CAD Engineer, Static Timing Analysis and Silicon Optimization](https://jobs.apple.com/en-us/details/200696547/cad-engineer-static-timing-analysis-and-silicon-optimization) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 71 | [CAD Extraction Engineer](https://jobs.apple.com/en-us/details/200692223/cad-extraction-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 72 | [CAD Extraction Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200696907/cad-extraction-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 73 | [CAD Flow Automation and AI Engineer](https://jobs.apple.com/en-us/details/200658691/cad-flow-automation-and-ai-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 74 | [CAD Virtuoso Engineering Intern](https://jobs.apple.com/en-us/details/200693133/cad-virtuoso-engineering-intern) | DFT·PD·아날로그/PHY | Hardware | Swindon, United Kingdom |
| 75 | [CPU CDC/RDC/STA Engineer](https://jobs.apple.com/en-us/details/200657914/cpu-cdc-rdc-sta-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 76 | [CPU CDC/STA Engineer](https://jobs.apple.com/en-us/details/200657910/cpu-cdc-sta-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 77 | [CPU Clock Implementation Engineer](https://jobs.apple.com/en-us/details/200657955/cpu-clock-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 78 | [CPU Clock Implementation Engineer](https://jobs.apple.com/en-us/details/200697173/cpu-clock-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 79 | [CPU Design Timing Engineer](https://jobs.apple.com/en-us/details/200657853/cpu-design-timing-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 80 | [CPU Design Timing Engineer](https://jobs.apple.com/en-us/details/200659970/cpu-design-timing-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 81 | [CPU Full Chip Physical Integration Engineer](https://jobs.apple.com/en-us/details/200658995/cpu-full-chip-physical-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 82 | [CPU Full-chip Physical Integration Engineer](https://jobs.apple.com/en-us/details/200668110/cpu-full-chip-physical-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 83 | [CPU Gate Level Synthesis Engineer](https://jobs.apple.com/en-us/details/200657960/cpu-gate-level-synthesis-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 84 | [CPU Implementation Engineer](https://jobs.apple.com/en-us/details/200657359/cpu-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 85 | [CPU Implementation Engineer](https://jobs.apple.com/en-us/details/200657373/cpu-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 86 | [CPU Implementation Engineer](https://jobs.apple.com/en-us/details/200668278/cpu-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 87 | [CPU Implementation Engineer](https://jobs.apple.com/en-us/details/200696216/cpu-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 88 | [CPU Implementation Feasibility Engineer](https://jobs.apple.com/en-us/details/200677138/cpu-implementation-feasibility-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 89 | [CPU Implementation Lead Engineer](https://jobs.apple.com/en-us/details/200657365/cpu-implementation-lead-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 90 | [CPU Implementation Methodology Engineer](https://jobs.apple.com/en-us/details/200657977/cpu-implementation-methodology-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 91 | [CPU Implementation Methodology Engineer](https://jobs.apple.com/en-us/details/200696134/cpu-implementation-methodology-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 92 | [CPU Implementation Silicon Correlation Engineer](https://jobs.apple.com/en-us/details/200657959/cpu-implementation-silicon-correlation-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 93 | [CPU Logic Equivalence Check (LEC) Engineer](https://jobs.apple.com/en-us/details/200657863/cpu-logic-equivalence-check-lec-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 94 | [CPU Logic Equivalence Check (LEC) Engineer](https://jobs.apple.com/en-us/details/200696137/cpu-logic-equivalence-check-lec-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 95 | [CPU Physical Design Engineer](https://jobs.apple.com/en-us/details/200657366/cpu-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 96 | [CPU Physical Design Methodology and Optimization Engineer](https://jobs.apple.com/en-us/details/200657946/cpu-physical-design-methodology-and-optimization-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 97 | [CPU Physical Design and Integration Engineer](https://jobs.apple.com/en-us/details/200657369/cpu-physical-design-and-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 98 | [CPU Physical Electrical Analysis Engineer](https://jobs.apple.com/en-us/details/200637236/cpu-physical-electrical-analysis-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 99 | [CPU Physical Electrical Analysis Engineer](https://jobs.apple.com/en-us/details/200659000/cpu-physical-electrical-analysis-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 100 | [CPU Physical Electrical Analysis Engineer](https://jobs.apple.com/en-us/details/200668106/cpu-physical-electrical-analysis-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 101 | [CPU Technology Feasibility Engineer](https://jobs.apple.com/en-us/details/200668108/cpu-technology-feasibility-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 102 | [CPU Technology Feasibility Implementation Engineer](https://jobs.apple.com/en-us/details/200659001/cpu-technology-feasibility-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 103 | [Circuit Design Automation Engineer](https://jobs.apple.com/en-us/details/200658420/circuit-design-automation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 104 | [Circuit Design Engineer - Library](https://jobs.apple.com/en-us/details/200657022/circuit-design-engineer-library) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 105 | [Circuit Design Engineer - Library/Process Monitor](https://jobs.apple.com/en-us/details/200675904/circuit-design-engineer-library-process-monitor) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 106 | [Circuits Implementation Engineer](https://jobs.apple.com/en-us/details/200657358/circuits-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 107 | [Custom Circuit RTL Design Engineer](https://jobs.apple.com/en-us/details/200695365/custom-circuit-rtl-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 108 | [Custom Circuits Design Engineer](https://jobs.apple.com/en-us/details/200657368/custom-circuits-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 109 | [Custom Library Design Lead](https://jobs.apple.com/en-us/details/200685325/custom-library-design-lead) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 110 | [Custom Silicon Management Analog Design Lead - Sensors](https://jobs.apple.com/en-us/details/200661024/custom-silicon-management-analog-design-lead-sensors) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 111 | [DDR Mixed-Signal Circuit Design Engineer](https://jobs.apple.com/en-us/details/200662899/ddr-mixed-signal-circuit-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Melbourne, United States of America |
| 112 | [DFT CAD Engineer](https://jobs.apple.com/en-us/details/200672651/dft-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 113 | [DFT Engineer (M, F, D)](https://jobs.apple.com/en-us/details/200665411/dft-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 114 | [Design For Test Engineer](https://jobs.apple.com/en-us/details/200696226/design-for-test-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 115 | [Design for Test Intern (m/f/d)](https://jobs.apple.com/en-us/details/200686350/design-for-test-intern-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 116 | [Digital Circuit Design Engineer](https://jobs.apple.com/en-us/details/200696174/digital-circuit-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 117 | [Digital Mixed Signal Design and Modeling Engineer](https://jobs.apple.com/en-us/details/200692500/digital-mixed-signal-design-and-modeling-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 118 | [Digital Mixed-Signal Modeling Engineer](https://jobs.apple.com/en-us/details/200689643/digital-mixed-signal-modeling-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 119 | [ESD Engineer](https://jobs.apple.com/en-us/details/200628172/esd-engineer) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 120 | [Early Career - Front-End Implementation Engineer (Synthesis)](https://jobs.apple.com/en-us/details/200688187/early-career-front-end-implementation-engineer-synthesis) | DFT·PD·아날로그/PHY | Hardware | London, United Kingdom |
| 121 | [Early Career - GPU Physical Design Engineer](https://jobs.apple.com/en-us/details/200687224/early-career-gpu-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cambridge, United Kingdom |
| 122 | [Early Career - GPU Top Level Physical Design Engineer](https://jobs.apple.com/en-us/details/200687412/early-career-gpu-top-level-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cambridge, United Kingdom |
| 123 | [Early Career Analog Mixed-Signal Modeling Software Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200687414/early-career-analog-mixed-signal-modeling-software-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 124 | [Early Careers - Design for Test Engineer](https://jobs.apple.com/en-us/details/200682351/early-careers-design-for-test-engineer) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 125 | [Experienced AMS Digital Design Engineer](https://jobs.apple.com/en-us/details/200687198/experienced-ams-digital-design-engineer) | DFT·PD·아날로그/PHY | Hardware | London, United Kingdom |
| 126 | [Experienced AMS Digital Design Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200687191/experienced-ams-digital-design-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 127 | [Experienced Analog Design Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200687221/experienced-analog-design-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 128 | [Experienced ESD Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200605057/experienced-esd-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 129 | [Experienced GPU Electrical Analysis Engineer](https://jobs.apple.com/en-us/details/200694491/experienced-gpu-electrical-analysis-engineer) | DFT·PD·아날로그/PHY | Hardware | Cambridge, United Kingdom |
| 130 | [Experienced GPU Top Level Physical Design Engineer](https://jobs.apple.com/en-us/details/200619403/experienced-gpu-top-level-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cambridge, United Kingdom |
| 131 | [FE Engineer](https://jobs.apple.com/en-us/details/200696191/fe-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 132 | [FE RTL - CAD Engineer](https://jobs.apple.com/en-us/details/200697568/fe-rtl-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 133 | [FE STA Engineer](https://jobs.apple.com/en-us/details/200694494/fe-sta-engineer) | DFT·PD·아날로그/PHY | Hardware | Herzliya, Israel |
| 134 | [FE integration & STA IP Lead- Advanced Technologies Group](https://jobs.apple.com/en-us/details/200688377/fe-integration-sta-ip-lead-advanced-technologies-group) | DFT·PD·아날로그/PHY | Hardware | Haifa, Israel |
| 135 | [Foundry Interface Engineer – Display / Mixed Signal Technologies](https://jobs.apple.com/en-us/details/200693857/foundry-interface-engineer-display-mixed-signal-technologies) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 136 | [Front-End Implementation (Synthesis) Engineer](https://jobs.apple.com/en-us/details/200688145/front-end-implementation-synthesis-engineer) | DFT·PD·아날로그/PHY | Hardware | London, United Kingdom |
| 137 | [Functional Integration Engineer](https://jobs.apple.com/en-us/details/200688119/functional-integration-engineer) | DFT·PD·아날로그/PHY | Software and Services | Hyderabad, India |
| 138 | [GPU Electrical Analysis Engineer](https://jobs.apple.com/en-us/details/200638494/gpu-electrical-analysis-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 139 | [GPU Physical Design Clocking Engineer](https://jobs.apple.com/en-us/details/200646346/gpu-physical-design-clocking-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 140 | [GPU Physical Design Engineer](https://jobs.apple.com/en-us/details/200627128/gpu-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | London, United Kingdom |
| 141 | [GPU Physical Design Engineer](https://jobs.apple.com/en-us/details/200657689/gpu-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 142 | [GPU Physical Design Engineer, STA/Timing](https://jobs.apple.com/en-us/details/200672948/gpu-physical-design-engineer-sta-timing) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 143 | [GPU Top Level Physical Design Engineer](https://jobs.apple.com/en-us/details/200657705/gpu-top-level-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 144 | [GPU Top Level Physical Design Engineer](https://jobs.apple.com/en-us/details/200657709/gpu-top-level-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 145 | [Gate-level IR/EM CAD/NLP Engineer](https://jobs.apple.com/en-us/details/200685870/gate-level-ir-em-cad-nlp-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 146 | [Gate-level Noise (Signal Integrity) / STA CAD Engineer](https://jobs.apple.com/en-us/details/200692988/gate-level-noise-signal-integrity-sta-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 147 | [Gate-level SigEM/SEB/FIT CAD Engineer](https://jobs.apple.com/en-us/details/200658135/gate-level-sigem-seb-fit-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 148 | [Graphics FE Implementation Engineer](https://jobs.apple.com/en-us/details/200630319/graphics-fe-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 149 | [Graphics FE Integration Engineer](https://jobs.apple.com/en-us/details/200630324/graphics-fe-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 150 | [Hardware PCB Layout Engineer](https://jobs.apple.com/en-us/details/200682647/hardware-pcb-layout-engineer) | DFT·PD·아날로그/PHY | Hardware | Swindon, United Kingdom |
| 151 | [Hardware System Engineer - iPhone System Technologies - SI](https://jobs.apple.com/en-us/details/200664656/hardware-system-engineer-iphone-system-technologies-si) | DFT·PD·아날로그/PHY | Hardware | Shanghai Metro Area, China |
| 152 | [Hardware Systems Signal Integrity Engineer - iPad](https://jobs.apple.com/en-us/details/200669916/hardware-systems-signal-integrity-engineer-ipad) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 153 | [High Speed Analog/RF/Mixed-Signal Design Engineer](https://jobs.apple.com/en-us/details/200642556/high-speed-analog-rf-mixed-signal-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 154 | [IC Package Design Engineer](https://jobs.apple.com/en-us/details/200684933/ic-package-design-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 155 | [IC Package Integration Lead](https://jobs.apple.com/en-us/details/200693639/ic-package-integration-lead) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 156 | [IC Packaging Integration Engineer](https://jobs.apple.com/en-us/details/200694416/ic-packaging-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 157 | [IP Integration Engineer](https://jobs.apple.com/en-us/details/200664831/ip-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 158 | [Implementation Engineer](https://jobs.apple.com/en-us/details/200696214/implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 159 | [Integration Engineer](https://jobs.apple.com/en-us/details/200657026/integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 160 | [Logic Library Development Lead](https://jobs.apple.com/en-us/details/200682084/logic-library-development-lead) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 161 | [Mixed Signal RTL Design Engineer](https://jobs.apple.com/en-us/details/200671341/mixed-signal-rtl-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 162 | [Mixed-Signal Behavioral Modeling Engineer](https://jobs.apple.com/en-us/details/200629023/mixed-signal-behavioral-modeling-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 163 | [Mixed-Signal Behavioral Modeling Engineer](https://jobs.apple.com/en-us/details/200658810/mixed-signal-behavioral-modeling-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 164 | [Mixed-Signal IC Design Engineer](https://jobs.apple.com/en-us/details/200644551/mixed-signal-ic-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 165 | [PHY RTL Design Engineer](https://jobs.apple.com/en-us/details/200660228/phy-rtl-design-engineer) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 166 | [PLL Design Engineer](https://jobs.apple.com/en-us/details/200636057/pll-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 167 | [PMU Analog Layout Design Intern (m/f/d)](https://jobs.apple.com/en-us/details/200681245/pmu-analog-layout-design-intern-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 168 | [Package Integration Engineer](https://jobs.apple.com/en-us/details/200652031/package-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 169 | [Packaging Engineer](https://jobs.apple.com/en-us/details/200679730/packaging-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 170 | [Packaging Substrate Engineer](https://jobs.apple.com/en-us/details/200691323/packaging-substrate-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin Metro Area, United States of America |
| 171 | [Physical Design Engineer](https://jobs.apple.com/en-us/details/200657228/physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 172 | [Physical Design Engineer](https://jobs.apple.com/en-us/details/200696233/physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 173 | [Physical Design Engineer, Machine Learning](https://jobs.apple.com/en-us/details/200607680/physical-design-engineer-machine-learning) | DFT·PD·아날로그/PHY | Hardware | San Jose, United States of America |
| 174 | [Physical Design Lead – Custom Silicon Management](https://jobs.apple.com/en-us/details/200659712/physical-design-lead-custom-silicon-management) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 175 | [Physical Design Methodology CAD Engineer](https://jobs.apple.com/en-us/details/200657603/physical-design-methodology-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 176 | [Physical Design Signoff Engineer](https://jobs.apple.com/en-us/details/200683267/physical-design-signoff-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 177 | [Physical Synthesis CAD Engineer](https://jobs.apple.com/en-us/details/200627202/physical-synthesis-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 178 | [Power Integrity Engineer](https://jobs.apple.com/en-us/details/200626273/power-integrity-engineer) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 179 | [Power System Design and Integration Engineer](https://jobs.apple.com/en-us/details/200637981/power-system-design-and-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 180 | [Power Technology Development Engineer](https://jobs.apple.com/en-us/details/200673478/power-technology-development-engineer) | DFT·PD·아날로그/PHY | Hardware | San Jose, United States of America |
| 181 | [Process Technologist](https://jobs.apple.com/en-us/details/200686914/process-technologist) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 182 | [Product Engineer - Custom Silicon Management](https://jobs.apple.com/en-us/details/200635866/product-engineer-custom-silicon-management) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 183 | [RF PLL Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200693107/rf-pll-silicon-validation-engineer) | DFT·PD·아날로그/PHY | Hardware | Linz, Austria |
| 184 | [RF PLL Silicon Validation Engineer (Early Careers)](https://jobs.apple.com/en-us/details/200693108/rf-pll-silicon-validation-engineer-early-careers) | DFT·PD·아날로그/PHY | Hardware | Linz, Austria |
| 185 | [RF PLL Silicon Validation Engineer (Early Careers) (m/f/d)](https://jobs.apple.com/en-us/details/200693105/rf-pll-silicon-validation-engineer-early-careers-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 186 | [RF PLL Silicon Validation Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200693104/rf-pll-silicon-validation-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 187 | [RF/Analog IC design (Internship or Working Student)](https://jobs.apple.com/en-us/details/200696896/rf-analog-ic-design-internship-or-working-student) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 188 | [RF/Analog Mixed Signal Design Engineer](https://jobs.apple.com/en-us/details/200688296/rf-analog-mixed-signal-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 189 | [RF/Analog/Mixed Signal Engineer](https://jobs.apple.com/en-us/details/200696204/rf-analog-mixed-signal-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 190 | [SOC Automation Flow Engineer](https://jobs.apple.com/en-us/details/200691487/soc-automation-flow-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 191 | [SOC Thermal Engineer](https://jobs.apple.com/en-us/details/200692354/soc-thermal-engineer) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 192 | [SRAM Circuit Design Engineer](https://jobs.apple.com/en-us/details/200651482/sram-circuit-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 193 | [STA & Custom Logic Design Engineer](https://jobs.apple.com/en-us/details/200688290/sta-custom-logic-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Sunnyvale, United States of America |
| 194 | [STA Engineer](https://jobs.apple.com/en-us/details/200656987/sta-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 195 | [Senior CAD Automation and Mixed-Signal Simulation Engineer](https://jobs.apple.com/en-us/details/200680373/senior-cad-automation-and-mixed-signal-simulation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 196 | [SerDes Circuit Design Engineer](https://jobs.apple.com/en-us/details/200657161/serdes-circuit-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Melbourne, United States of America |
| 197 | [SerDes Circuit Design Engineer](https://jobs.apple.com/en-us/details/200685889/serdes-circuit-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 198 | [SerDes Design and Validation Engineer](https://jobs.apple.com/en-us/details/200674914/serdes-design-and-validation-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 199 | [SerDes Micro Architect](https://jobs.apple.com/en-us/details/200627922/serdes-micro-architect) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 200 | [SerDes System Validation Engineer](https://jobs.apple.com/en-us/details/200632192/serdes-system-validation-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin Metro Area, United States of America |
| 201 | [SerDes System Validation Engineer](https://jobs.apple.com/en-us/details/200686291/serdes-system-validation-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 202 | [Signal Integrity Engineer](https://jobs.apple.com/en-us/details/200695716/signal-integrity-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 203 | [Signal Integrity Engineer – Memory Interface](https://jobs.apple.com/en-us/details/200693584/signal-integrity-engineer-memory-interface) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 204 | [Signal Integrity Engineer – Memory Interface](https://jobs.apple.com/en-us/details/200693691/signal-integrity-engineer-memory-interface) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 205 | [Silicon Photonics & Optical Packaging Eng](https://jobs.apple.com/en-us/details/200692076/silicon-photonics-optical-packaging-eng) | DFT·PD·아날로그/PHY | Hardware | San Francisco Bay Area, United States of America |
| 206 | [Silicon Photonics Process Integration Engineer](https://jobs.apple.com/en-us/details/200693031/silicon-photonics-process-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 207 | [SoC Characterization Product Engineer](https://jobs.apple.com/en-us/details/200593548/soc-characterization-product-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 208 | [SoC Correlation Product Engineer](https://jobs.apple.com/en-us/details/200657289/soc-correlation-product-engineer) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 209 | [SoC DFT Engineer](https://jobs.apple.com/en-us/details/200657010/soc-dft-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 210 | [SoC DFT Engineer](https://jobs.apple.com/en-us/details/200657015/soc-dft-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 211 | [SoC Design and Integration Engineer](https://jobs.apple.com/en-us/details/200665882/soc-design-and-integration-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 212 | [SoC FE Implementation Engineer](https://jobs.apple.com/en-us/details/200624398/soc-fe-implementation-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 213 | [SoC PD Methodology Silicon Correlation Engineer](https://jobs.apple.com/en-us/details/200656702/soc-pd-methodology-silicon-correlation-engineer) | DFT·PD·아날로그/PHY | Hardware | San Jose, United States of America |
| 214 | [SoC Packaging Engineer](https://jobs.apple.com/en-us/details/200624996/soc-packaging-engineer) | DFT·PD·아날로그/PHY | Hardware | Taipei, Taiwan |
| 215 | [SoC Physical Design Engineer](https://jobs.apple.com/en-us/details/200691528/soc-physical-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Jerusalem, Israel |
| 216 | [SoC Physical Design Engineer (M, F, D)](https://jobs.apple.com/en-us/details/200642449/soc-physical-design-engineer-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 217 | [SoC Physical Design Engineer - Power Delivery](https://jobs.apple.com/en-us/details/200671433/soc-physical-design-engineer-power-delivery) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 218 | [SoC Physical Design Engineer, Electrical Analysis](https://jobs.apple.com/en-us/details/200609322/soc-physical-design-engineer-electrical-analysis) | DFT·PD·아날로그/PHY | Hardware | San Jose, United States of America |
| 219 | [SoC Physical Design Engineer, PnR](https://jobs.apple.com/en-us/details/200604432/soc-physical-design-engineer-pnr) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 220 | [SoC Physical Design Engineer, PnR](https://jobs.apple.com/en-us/details/200641520/soc-physical-design-engineer-pnr) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 221 | [SoC Physical Design Engineer, STA/Timing](https://jobs.apple.com/en-us/details/200657915/soc-physical-design-engineer-sta-timing) | DFT·PD·아날로그/PHY | Hardware | San Jose, United States of America |
| 222 | [SoC Physical Design Engineer, Top Level](https://jobs.apple.com/en-us/details/200645433/soc-physical-design-engineer-top-level) | DFT·PD·아날로그/PHY | Hardware | San Jose, United States of America |
| 223 | [SoC Physical Design Intern (m/f/d)](https://jobs.apple.com/en-us/details/200684438/soc-physical-design-intern-m-f-d) | DFT·PD·아날로그/PHY | Hardware | Munich, Germany |
| 224 | [SoC Physical Design Lead](https://jobs.apple.com/en-us/details/200697007/soc-physical-design-lead) | DFT·PD·아날로그/PHY | Hardware | Jerusalem, Israel |
| 225 | [SoC Power Flow Methodology Engineer](https://jobs.apple.com/en-us/details/200657084/soc-power-flow-methodology-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 226 | [SoC Power Flow Methodology Engineer](https://jobs.apple.com/en-us/details/200657085/soc-power-flow-methodology-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 227 | [SoC UPF Methodology Engineer](https://jobs.apple.com/en-us/details/200657086/soc-upf-methodology-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 228 | [Sr. SoC Physical Design Methodology Engineer](https://jobs.apple.com/en-us/details/200656418/sr-soc-physical-design-methodology-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 229 | [Standard Cell Design Methodology & Flow Engineer](https://jobs.apple.com/en-us/details/200657030/standard-cell-design-methodology-flow-engineer) | DFT·PD·아날로그/PHY | Hardware | Santa Clara, United States of America |
| 230 | [TCAD Engineer – Memory Compiler Wrappers & VLSI Methodology](https://jobs.apple.com/en-us/details/200697420/tcad-engineer-memory-compiler-wrappers-vlsi-methodology) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 231 | [Test Engineer (Packaging Design)](https://jobs.apple.com/en-us/details/200668745/test-engineer-packaging-design) | DFT·PD·아날로그/PHY | Hardware | Shanghai, China |
| 232 | [Test Engineer, Packaging Product Design](https://jobs.apple.com/en-us/details/200665154/test-engineer-packaging-product-design) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 233 | [Timing Design Engineer](https://jobs.apple.com/en-us/details/200631583/timing-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 234 | [Timing Design Engineer](https://jobs.apple.com/en-us/details/200631604/timing-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Austin, United States of America |
| 235 | [Timing Design Engineer](https://jobs.apple.com/en-us/details/200642251/timing-design-engineer) | DFT·PD·아날로그/PHY | Hardware | San Diego, United States of America |
| 236 | [VLSI CAD Engineer](https://jobs.apple.com/en-us/details/200696186/vlsi-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 237 | [VLSI Product Engineer](https://jobs.apple.com/en-us/details/200695423/vlsi-product-engineer) | DFT·PD·아날로그/PHY | Hardware | Haifa, Israel |
| 238 | [Virtuoso Custom CAD Engineer](https://jobs.apple.com/en-us/details/200658103/virtuoso-custom-cad-engineer) | DFT·PD·아날로그/PHY | Hardware | Beaverton, United States of America |
| 239 | [iPhone Analog & Power Systems Engineer](https://jobs.apple.com/en-us/details/200667484/iphone-analog-power-systems-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 240 | [iPhone Analog Design Engineer](https://jobs.apple.com/en-us/details/200676489/iphone-analog-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 241 | [iPhone Analog Design Engineer](https://jobs.apple.com/en-us/details/200696388/iphone-analog-design-engineer) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 242 | [iPhone Analog System EE](https://jobs.apple.com/en-us/details/200669448/iphone-analog-system-ee) | DFT·PD·아날로그/PHY | Hardware | Cupertino, United States of America |
| 243 | [Analog Design Automation and Functional Verification Intern](https://jobs.apple.com/en-us/details/200686117/analog-design-automation-and-functional-verification-intern) | 설계 검증(DV) | Hardware | Munich, Germany |
| 244 | [CAD Design Verification Engineer](https://jobs.apple.com/en-us/details/200686340/cad-design-verification-engineer) | 설계 검증(DV) | Hardware | Herzliya, Israel |
| 245 | [CPU DFT Verification Engineer](https://jobs.apple.com/en-us/details/200628297/cpu-dft-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 246 | [CPU Debug and Power Management Verification Engineer](https://jobs.apple.com/en-us/details/200605122/cpu-debug-and-power-management-verification-engineer) | 설계 검증(DV) | Hardware | Beaverton, United States of America |
| 247 | [CPU Design Verification Engineer](https://jobs.apple.com/en-us/details/200635650/cpu-design-verification-engineer) | 설계 검증(DV) | Hardware | Beaverton, United States of America |
| 248 | [CPU Design Verification Engineer](https://jobs.apple.com/en-us/details/200657532/cpu-design-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 249 | [CPU Processor Performance Verification Engineer](https://jobs.apple.com/en-us/details/200619509/cpu-processor-performance-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 250 | [CPU Processor Power Management Verification Engineer](https://jobs.apple.com/en-us/details/200628290/cpu-processor-power-management-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 251 | [CPU Top-Level Design Verification Engineer](https://jobs.apple.com/en-us/details/200620483/cpu-top-level-design-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 252 | [CPU Verification Engineer](https://jobs.apple.com/en-us/details/200692784/cpu-verification-engineer) | 설계 검증(DV) | Hardware | Israel, Israel |
| 253 | [CPU Verification ML Tool Engineer](https://jobs.apple.com/en-us/details/200687964/cpu-verification-ml-tool-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 254 | [Custom Circuits Design Verification Engineer](https://jobs.apple.com/en-us/details/200657352/custom-circuits-design-verification-engineer) | 설계 검증(DV) | Hardware | Austin Metro Area, United States of America |
| 255 | [Design Verification](https://jobs.apple.com/en-us/details/200696195/design-verification) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 256 | [Design Verification Engineer](https://jobs.apple.com/en-us/details/200626979/design-verification-engineer) | 설계 검증(DV) | Hardware | Waltham, United States of America |
| 257 | [Design Verification Engineer](https://jobs.apple.com/en-us/details/200630984/design-verification-engineer) | 설계 검증(DV) | Hardware | Waltham, United States of America |
| 258 | [Design Verification Engineer](https://jobs.apple.com/en-us/details/200688954/design-verification-engineer) | 설계 검증(DV) | Hardware | San Diego, United States of America |
| 259 | [Design Verification Engineer](https://jobs.apple.com/en-us/details/200690048/design-verification-engineer) | 설계 검증(DV) | Hardware | Herzliya, Israel |
| 260 | [Design Verification Engineer](https://jobs.apple.com/en-us/details/200690051/design-verification-engineer) | 설계 검증(DV) | Hardware | Haifa, Israel |
| 261 | [Design Verification Engineer](https://jobs.apple.com/en-us/details/200696177/design-verification-engineer) | 설계 검증(DV) | Hardware | Waltham, United States of America |
| 262 | [Design Verification Engineer](https://jobs.apple.com/en-us/details/200697741/design-verification-engineer) | 설계 검증(DV) | Hardware | San Diego, United States of America |
| 263 | [Design Verification Engineer - Camera](https://jobs.apple.com/en-us/details/200692787/design-verification-engineer-camera) | 설계 검증(DV) | Hardware | Israel, Israel |
| 264 | [Design Verification Engineer - Power Management (Early Career or Experienced)](https://jobs.apple.com/en-us/details/200690694/design-verification-engineer-power-management-early-career-or-experienced) | 설계 검증(DV) | Hardware | Swindon, United Kingdom |
| 265 | [Design Verification Engineer for Cellular Baseband (m/f/d)](https://jobs.apple.com/en-us/details/200679163/design-verification-engineer-for-cellular-baseband-m-f-d) | 설계 검증(DV) | Hardware | Munich, Germany |
| 266 | [Design Verification Lead](https://jobs.apple.com/en-us/details/200627142/design-verification-lead) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 267 | [Design Verification Lead](https://jobs.apple.com/en-us/details/200635870/design-verification-lead) | 설계 검증(DV) | Hardware | Cupertino, United States of America |
| 268 | [Digital/Mixed Signal Modeling/Verification Engineer](https://jobs.apple.com/en-us/details/200683595/digital-mixed-signal-modeling-verification-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 269 | [Early Career - Design Verification Engineer for Cellular Baseband (m/f/d)](https://jobs.apple.com/en-us/details/200697482/early-career-design-verification-engineer-for-cellular-baseband-m-f-d) | 설계 검증(DV) | Hardware | Munich, Germany |
| 270 | [Early Career CAD Automation Engineer (Design Verification)](https://jobs.apple.com/en-us/details/200698713/early-career-cad-automation-engineer-design-verification) | 설계 검증(DV) | Hardware | Saint Albans, United Kingdom |
| 271 | [Emulation Engineer](https://jobs.apple.com/en-us/details/200641377/emulation-engineer) | 설계 검증(DV) | Hardware | London, United Kingdom |
| 272 | [Emulation Engineer](https://jobs.apple.com/en-us/details/200645545/emulation-engineer) | 설계 검증(DV) | Hardware | Cupertino, United States of America |
| 273 | [Emulation Verification Engineer](https://jobs.apple.com/en-us/details/200607781/emulation-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 274 | [Emulation Verification Engineer](https://jobs.apple.com/en-us/details/200692308/emulation-verification-engineer) | 설계 검증(DV) | Hardware | San Diego, United States of America |
| 275 | [Emulation Verification Engineer (Japan Design Center)](https://jobs.apple.com/en-us/details/200694238/emulation-verification-engineer-japan-design-center) | 설계 검증(DV) | Hardware | Minato, Japan |
| 276 | [Experienced AMS Design Verification Engineer](https://jobs.apple.com/en-us/details/200687932/experienced-ams-design-verification-engineer) | 설계 검증(DV) | Hardware | London, United Kingdom |
| 277 | [Experienced AMS Design Verification Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200687940/experienced-ams-design-verification-engineer-m-f-d) | 설계 검증(DV) | Hardware | Munich, Germany |
| 278 | [Experienced CAD Automation Engineer (Design Verification)](https://jobs.apple.com/en-us/details/200691907/experienced-cad-automation-engineer-design-verification) | 설계 검증(DV) | Hardware | Saint Albans, United Kingdom |
| 279 | [Formal Verification - AI/ML Engineer](https://jobs.apple.com/en-us/details/200661334/formal-verification-ai-ml-engineer) | 설계 검증(DV) | Hardware | Cupertino, United States of America |
| 280 | [Formal Verification Engineer](https://jobs.apple.com/en-us/details/200620855/formal-verification-engineer) | 설계 검증(DV) | Hardware | Saint Albans, United Kingdom |
| 281 | [Formal Verification Engineer](https://jobs.apple.com/en-us/details/200657278/formal-verification-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 282 | [Formal Verification Engineer](https://jobs.apple.com/en-us/details/200685650/formal-verification-engineer) | 설계 검증(DV) | Hardware | Munich, Germany |
| 283 | [Formal Verification Framework for Hardware IPs Validation](https://jobs.apple.com/en-us/details/200688723/formal-verification-framework-for-hardware-ips-validation) | 설계 검증(DV) | Hardware | London, United Kingdom |
| 284 | [Formal Verification Technical Lead](https://jobs.apple.com/en-us/details/200692923/formal-verification-technical-lead) | 설계 검증(DV) | Hardware | Herzliya, Israel |
| 285 | [Front-End CAD Methodology Engineer – Design/DV Interface](https://jobs.apple.com/en-us/details/200649228/front-end-cad-methodology-engineer-design-dv-interface) | 설계 검증(DV) | Hardware | San Francisco Bay Area, United States of America |
| 286 | [GPU DFT Design Verification Engineer](https://jobs.apple.com/en-us/details/200657007/gpu-dft-design-verification-engineer) | 설계 검증(DV) | Hardware | Cupertino, United States of America |
| 287 | [GPU Design Verification Engineer](https://jobs.apple.com/en-us/details/200605389/gpu-design-verification-engineer) | 설계 검증(DV) | Hardware | London, United Kingdom |
| 288 | [GPU Design Verification Engineer](https://jobs.apple.com/en-us/details/200646522/gpu-design-verification-engineer) | 설계 검증(DV) | Hardware | Orlando, United States of America |
| 289 | [GPU Design Verification Engineer](https://jobs.apple.com/en-us/details/200647230/gpu-design-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 290 | [GPU Design Verification Engineer](https://jobs.apple.com/en-us/details/200647233/gpu-design-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 291 | [GPU Physical Verification Design Engineer](https://jobs.apple.com/en-us/details/200643264/gpu-physical-verification-design-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 292 | [GPU Physical Verification Design Engineer](https://jobs.apple.com/en-us/details/200694480/gpu-physical-verification-design-engineer) | 설계 검증(DV) | Hardware | Cambridge, United Kingdom |
| 293 | [GPU Top Level Design Verification Engineer](https://jobs.apple.com/en-us/details/200588521/gpu-top-level-design-verification-engineer) | 설계 검증(DV) | Hardware | Cambridge, United Kingdom |
| 294 | [Graphics (GPU) Design Verification Engineer](https://jobs.apple.com/en-us/details/200657669/graphics-gpu-design-verification-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 295 | [Graphics Cache Hierarchy Design Verification Engineer](https://jobs.apple.com/en-us/details/200647234/graphics-cache-hierarchy-design-verification-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 296 | [Graphics Design Verification Engineer](https://jobs.apple.com/en-us/details/200647222/graphics-design-verification-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 297 | [Graphics Design Verification Flow Engineer](https://jobs.apple.com/en-us/details/200694960/graphics-design-verification-flow-engineer) | 설계 검증(DV) | Hardware | Santa Clara, United States of America |
| 298 | [Graphics Emulation Engineer](https://jobs.apple.com/en-us/details/200640842/graphics-emulation-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 299 | [Graphics Emulation Test Bench and Infrastructure Architect](https://jobs.apple.com/en-us/details/200657659/graphics-emulation-test-bench-and-infrastructure-architect) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 300 | [Graphics Verification Software Engineer](https://jobs.apple.com/en-us/details/200640847/graphics-verification-software-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 301 | [IP Design Verification Engineer](https://jobs.apple.com/en-us/details/200692205/ip-design-verification-engineer) | 설계 검증(DV) | Hardware | Israel, Israel |
| 302 | [Junior Design Verification Engineer](https://jobs.apple.com/en-us/details/200696958/junior-design-verification-engineer) | 설계 검증(DV) | Hardware | Herzliya, Israel |
| 303 | [Junior Wireless SoC Design Verification Engineer](https://jobs.apple.com/en-us/details/200694073/junior-wireless-soc-design-verification-engineer) | 설계 검증(DV) | Hardware | Israel, Israel |
| 304 | [MAC Design Verification Engineer](https://jobs.apple.com/en-us/details/200688959/mac-design-verification-engineer) | 설계 검증(DV) | Hardware | San Diego, United States of America |
| 305 | [Mixed Signal Verification Engineer](https://jobs.apple.com/en-us/details/200686375/mixed-signal-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 306 | [Mixed-Signal Verification Engineer](https://jobs.apple.com/en-us/details/200688947/mixed-signal-verification-engineer) | 설계 검증(DV) | Hardware | San Diego, United States of America |
| 307 | [PHY Design Verification Engineer](https://jobs.apple.com/en-us/details/200688957/phy-design-verification-engineer) | 설계 검증(DV) | Hardware | San Diego, United States of America |
| 308 | [PMU Design Verification Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200695788/pmu-design-verification-engineer-m-f-d) | 설계 검증(DV) | Hardware | Munich, Germany |
| 309 | [PMU Design Verification Engineer: Analog & Mixed Signal Engineer](https://jobs.apple.com/en-us/details/200658493/pmu-design-verification-engineer-analog-mixed-signal-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 310 | [PMU Design Verification Intern](https://jobs.apple.com/en-us/details/200691915/pmu-design-verification-intern) | 설계 검증(DV) | Hardware | Livorno, Italy |
| 311 | [PMU Digital Design Verification Intern (m/f/d)](https://jobs.apple.com/en-us/details/200687727/pmu-digital-design-verification-intern-m-f-d) | 설계 검증(DV) | Hardware | Nabern, Germany |
| 312 | [Pre-Silicon Digital Verification Engineer](https://jobs.apple.com/en-us/details/200691538/pre-silicon-digital-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 313 | [SOC Design Verification Engineer](https://jobs.apple.com/en-us/details/200689562/soc-design-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 314 | [Senior Wireless SoC Design Verification Engineer](https://jobs.apple.com/en-us/details/200687696/senior-wireless-soc-design-verification-engineer) | 설계 검증(DV) | Hardware | Israel, Israel |
| 315 | [SoC DFT DV Engineer](https://jobs.apple.com/en-us/details/200657002/soc-dft-dv-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 316 | [SoC Design Verification Engineer](https://jobs.apple.com/en-us/details/200691230/soc-design-verification-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 317 | [SoC Digital Verification Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200669121/soc-digital-verification-engineer-m-f-d) | 설계 검증(DV) | Hardware | Munich, Germany |
| 318 | [SoC Digital Verification Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200693137/soc-digital-verification-engineer-m-f-d) | 설계 검증(DV) | Hardware | Munich, Germany |
| 319 | [SoC Full Chip DV Engineer](https://jobs.apple.com/en-us/details/200657234/soc-full-chip-dv-engineer) | 설계 검증(DV) | Hardware | Cupertino, United States of America |
| 320 | [SoC Physical Design Verification Engineer](https://jobs.apple.com/en-us/details/200665552/soc-physical-design-verification-engineer) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 321 | [SoC Physical Design Verification Engineer (M, F, D)](https://jobs.apple.com/en-us/details/200661327/soc-physical-design-verification-engineer-m-f-d) | 설계 검증(DV) | Hardware | Munich, Germany |
| 322 | [Verification Platform Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200681120/verification-platform-engineer-platform-architecture) | 설계 검증(DV) | Hardware | Austin, United States of America |
| 323 | [WiFi MAC Design Verification Engineer](https://jobs.apple.com/en-us/details/200692296/wifi-mac-design-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 324 | [Wireless Design Verification Engineer](https://jobs.apple.com/en-us/details/200692276/wireless-design-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 325 | [Wireless MAC Design Verification Engineer](https://jobs.apple.com/en-us/details/200688960/wireless-mac-design-verification-engineer) | 설계 검증(DV) | Hardware | Waltham, United States of America |
| 326 | [Wireless PHY Design Verification Engineer](https://jobs.apple.com/en-us/details/200692282/wireless-phy-design-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 327 | [Wireless PHY Systems Engineer — Pre-Silicon Emulation](https://jobs.apple.com/en-us/details/200689125/wireless-phy-systems-engineer-pre-silicon-emulation) | 설계 검증(DV) | Hardware | San Francisco Bay Area, United States of America |
| 328 | [Wireless SOC Design Verification Engineer](https://jobs.apple.com/en-us/details/200690898/wireless-soc-design-verification-engineer) | 설계 검증(DV) | Hardware | Sunnyvale, United States of America |
| 329 | [Wireless SOC Design Verification Engineer](https://jobs.apple.com/en-us/details/200690900/wireless-soc-design-verification-engineer) | 설계 검증(DV) | Hardware | Irvine, United States of America |
| 330 | [AMS Validation Manager](https://jobs.apple.com/en-us/details/200674926/ams-validation-manager) | 엔지니어링 매니저 | Hardware | San Diego, United States of America |
| 331 | [ASIC Design Engineering Lead - SoC IP DMA](https://jobs.apple.com/en-us/details/200686858/asic-design-engineering-lead-soc-ip-dma) | 엔지니어링 매니저 | Hardware | Sunnyvale, United States of America |
| 332 | [ASIC Design Manager](https://jobs.apple.com/en-us/details/200678972/asic-design-manager) | 엔지니어링 매니저 | Hardware | Cupertino, United States of America |
| 333 | [CAD RTL/FE Manager](https://jobs.apple.com/en-us/details/200692786/cad-rtl-fe-manager) | 엔지니어링 매니저 | Hardware | Herzliya, Israel |
| 334 | [Design Verification Senior Manager](https://jobs.apple.com/en-us/details/200692916/design-verification-senior-manager) | 엔지니어링 매니저 | Hardware | San Diego, United States of America |
| 335 | [Hardware Systems Engineering Manager](https://jobs.apple.com/en-us/details/200692094/hardware-systems-engineering-manager) | 엔지니어링 매니저 | Hardware | Cupertino, United States of America |
| 336 | [On-Device ML Engineering Manager (Tools & Services)](https://jobs.apple.com/en-us/details/200672748/on-device-ml-engineering-manager-tools-services) | 엔지니어링 매니저 | Machine Learning and AI | Seattle, United States of America |
| 337 | [Wireless Silicon Debug and Characterization Engineering Manager](https://jobs.apple.com/en-us/details/200686355/wireless-silicon-debug-and-characterization-engineering-manager) | 엔지니어링 매니저 | Hardware | Shanghai, China |
| 338 | [AIML - Apple Foundation Model - Senior ML/RL Training Infrastructure Engineer](https://jobs.apple.com/en-us/details/200634821/aiml-apple-foundation-model-senior-ml-rl-training-infrastructure-engineer) | ML 시스템 성능·인프라 | Machine Learning and AI | Zurich, Switzerland |
| 339 | [AIML - Staff ML Infrastructure Engineer, ML Platform & Technology - Pre-training Infrastructure](https://jobs.apple.com/en-us/details/200680978/aiml-staff-ml-infrastructure-engineer-ml-platform-technology-pre-training-infrastructure) | ML 시스템 성능·인프라 | Machine Learning and AI | San Francisco Bay Area, United States of America |
| 340 | [ML Compute Efficiency Automation Engineer, Infrastructure & Planning](https://jobs.apple.com/en-us/details/200669000/ml-compute-efficiency-automation-engineer-infrastructure-planning) | ML 시스템 성능·인프라 | Machine Learning and AI | Cupertino, United States of America |
| 341 | [Machine Learning Compute Efficiency Lead, Infrastructure & Planning](https://jobs.apple.com/en-us/details/200659537/machine-learning-compute-efficiency-lead-infrastructure-planning) | ML 시스템 성능·인프라 | Machine Learning and AI | Cupertino, United States of America |
| 342 | [Machine Learning Systems Engineer](https://jobs.apple.com/en-us/details/200694562/machine-learning-systems-engineer) | ML 시스템 성능·인프라 | Machine Learning and AI | Cupertino, United States of America |
| 343 | [On-device ML Performance Engineer, Graphics, Games and Machine Learning](https://jobs.apple.com/en-us/details/200680833/on-device-ml-performance-engineer-graphics-games-and-machine-learning) | ML 시스템 성능·인프라 | Machine Learning and AI | Seattle, United States of America |
| 344 | [SW Optimization Engineer AI/ML](https://jobs.apple.com/en-us/details/200625319/sw-optimization-engineer-ai-ml) | ML 시스템 성능·인프라 | Machine Learning and AI | Neubiberg, Germany |
| 345 | [SW Optimization Engineer AI/ML](https://jobs.apple.com/en-us/details/200687019/sw-optimization-engineer-ai-ml) | ML 시스템 성능·인프라 | Hardware | Cupertino, United States of America |
| 346 | [Staff ML Engineer, Training Services, Apple Cloud AI](https://jobs.apple.com/en-us/details/200694844/staff-ml-engineer-training-services-apple-cloud-ai) | ML 시스템 성능·인프라 | Software and Services | Seattle, United States of America |
| 347 | [ASIC Design Engineer](https://jobs.apple.com/en-us/details/200628815/asic-design-engineer) | RTL·IP 설계 | Hardware | Santa Clara, United States of America |
| 348 | [ASIC Design Engineer](https://jobs.apple.com/en-us/details/200690122/asic-design-engineer) | RTL·IP 설계 | Hardware | Israel, Israel |
| 349 | [ASIC Design Engineer - Cache Controller](https://jobs.apple.com/en-us/details/200624401/asic-design-engineer-cache-controller) | RTL·IP 설계 | Hardware | Santa Clara, United States of America |
| 350 | [ASIC Design Engineer - Pixel IP ANE](https://jobs.apple.com/en-us/details/200681013/asic-design-engineer-pixel-ip-ane) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 351 | [ASIC Design Engineer - Pixel IP DMA](https://jobs.apple.com/en-us/details/200660772/asic-design-engineer-pixel-ip-dma) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 352 | [ASIC Design Engineer – Fabric/Interconnect](https://jobs.apple.com/en-us/details/200641505/asic-design-engineer-fabric-interconnect) | RTL·IP 설계 | Hardware | Austin, United States of America |
| 353 | [ASIC Design Engineer —  Pixel IP](https://jobs.apple.com/en-us/details/200680542/asic-design-engineer-pixel-ip) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 354 | [ASIC Design Engineer — Neural Engine DMA](https://jobs.apple.com/en-us/details/200670676/asic-design-engineer-neural-engine-dma) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 355 | [ASIC Design Engineer — Neural Engine DMA](https://jobs.apple.com/en-us/details/200670680/asic-design-engineer-neural-engine-dma) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 356 | [ASIC Digital Design Engineer Lead](https://jobs.apple.com/en-us/details/200674873/asic-digital-design-engineer-lead) | RTL·IP 설계 | Hardware | San Diego, United States of America |
| 357 | [ASIC Logic Design Engineer for Wireless Group](https://jobs.apple.com/en-us/details/200697691/asic-logic-design-engineer-for-wireless-group) | RTL·IP 설계 | Hardware | Herzliya, Israel |
| 358 | [ASIC Power Engineer](https://jobs.apple.com/en-us/details/200690904/asic-power-engineer) | RTL·IP 설계 | Hardware | San Diego, United States of America |
| 359 | [Baseband Hardware Design Engineer](https://jobs.apple.com/en-us/details/200688759/baseband-hardware-design-engineer) | RTL·IP 설계 | Hardware | Shanghai, China |
| 360 | [Baseband Hardware Design Engineer](https://jobs.apple.com/en-us/details/200693237/baseband-hardware-design-engineer) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 361 | [CPU Cache Microarchitect/RTL Engineer](https://jobs.apple.com/en-us/details/200657380/cpu-cache-microarchitect-rtl-engineer) | RTL·IP 설계 | Hardware | Beaverton, United States of America |
| 362 | [CPU Design CDC/RDC Engineer](https://jobs.apple.com/en-us/details/200696139/cpu-design-cdc-rdc-engineer) | RTL·IP 설계 | Hardware | Austin, United States of America |
| 363 | [CPU ML Microarchitect/RTL Engineer](https://jobs.apple.com/en-us/details/200657635/cpu-ml-microarchitect-rtl-engineer) | RTL·IP 설계 | Hardware | Santa Clara, United States of America |
| 364 | [CPU MicroArchitect / RTL Engineer - Site Lead](https://jobs.apple.com/en-us/details/200651082/cpu-microarchitect-rtl-engineer-site-lead) | RTL·IP 설계 | Hardware | Beaverton, United States of America |
| 365 | [CPU Microarchitect/RTL Engineer](https://jobs.apple.com/en-us/details/200657875/cpu-microarchitect-rtl-engineer) | RTL·IP 설계 | Hardware | Santa Clara, United States of America |
| 366 | [CPU Microarchitect/RTL Engineer](https://jobs.apple.com/en-us/details/200657892/cpu-microarchitect-rtl-engineer) | RTL·IP 설계 | Hardware | Austin, United States of America |
| 367 | [CPU Microarchitect/RTL Engineer](https://jobs.apple.com/en-us/details/200692783/cpu-microarchitect-rtl-engineer) | RTL·IP 설계 | Hardware | Israel, Israel |
| 368 | [CPU Microarchitect/RTL Engineer - Execution, Load/Store](https://jobs.apple.com/en-us/details/200657634/cpu-microarchitect-rtl-engineer-execution-load-store) | RTL·IP 설계 | Hardware | Waltham, United States of America |
| 369 | [CPU Microarchitect/RTL Engineer - Fetch, Out of Order](https://jobs.apple.com/en-us/details/200657881/cpu-microarchitect-rtl-engineer-fetch-out-of-order) | RTL·IP 설계 | Hardware | Santa Clara, United States of America |
| 370 | [CPU Power Management Microarchitect/RTL Engineer](https://jobs.apple.com/en-us/details/200657885/cpu-power-management-microarchitect-rtl-engineer) | RTL·IP 설계 | Hardware | Santa Clara, United States of America |
| 371 | [Camera Image Sensor Digital Design Engineer Lead](https://jobs.apple.com/en-us/details/200570689/camera-image-sensor-digital-design-engineer-lead) | RTL·IP 설계 | Hardware | Cupertino, United States of America |
| 372 | [Cellular ASIC Design Engineer](https://jobs.apple.com/en-us/details/200620219/cellular-asic-design-engineer) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 373 | [DDR Design Engineer](https://jobs.apple.com/en-us/details/200631625/ddr-design-engineer) | RTL·IP 설계 | Hardware | Austin, United States of America |
| 374 | [DDR Design Engineer](https://jobs.apple.com/en-us/details/200631700/ddr-design-engineer) | RTL·IP 설계 | Hardware | Cupertino, United States of America |
| 375 | [DDR Design Engineer](https://jobs.apple.com/en-us/details/200697106/ddr-design-engineer) | RTL·IP 설계 | Hardware | San Diego, United States of America |
| 376 | [Design Engineer](https://jobs.apple.com/en-us/details/200690124/design-engineer) | RTL·IP 설계 | Hardware | Haifa, Israel |
| 377 | [Design Engineer for SOC Group](https://jobs.apple.com/en-us/details/200690137/design-engineer-for-soc-group) | RTL·IP 설계 | Hardware | Israel, Israel |
| 378 | [Digital ASIC Architect](https://jobs.apple.com/en-us/details/200687992/digital-asic-architect) | RTL·IP 설계 | Hardware | Austin Metro Area, United States of America |
| 379 | [Digital Design Engineer Lead - Custom Silicon Management](https://jobs.apple.com/en-us/details/200681995/digital-design-engineer-lead-custom-silicon-management) | RTL·IP 설계 | Hardware | Cupertino, United States of America |
| 380 | [Early Career -  Power/EMIR Design Engineer (M, F, D)](https://jobs.apple.com/en-us/details/200655484/early-career-power-emir-design-engineer-m-f-d) | RTL·IP 설계 | Hardware | Munich, Germany |
| 381 | [Early Career - SoC Digital Design Engineer (M, F, D)](https://jobs.apple.com/en-us/details/200690954/early-career-soc-digital-design-engineer-m-f-d) | RTL·IP 설계 | Hardware | Munich, Germany |
| 382 | [Experienced Power/EMIR Design Engineer (M, F, D)](https://jobs.apple.com/en-us/details/200655452/experienced-power-emir-design-engineer-m-f-d) | RTL·IP 설계 | Hardware | Munich, Germany |
| 383 | [Experienced SoC Digital Design Engineer (M, F, D)](https://jobs.apple.com/en-us/details/200690953/experienced-soc-digital-design-engineer-m-f-d) | RTL·IP 설계 | Hardware | Munich, Germany |
| 384 | [GPU Design Engineer – Memory Hierarchy](https://jobs.apple.com/en-us/details/200657624/gpu-design-engineer-memory-hierarchy) | RTL·IP 설계 | Hardware | Santa Clara, United States of America |
| 385 | [GPU RTL Design Engineer](https://jobs.apple.com/en-us/details/200658123/gpu-rtl-design-engineer) | RTL·IP 설계 | Hardware | San Diego, United States of America |
| 386 | [GPU RTL Design Engineer](https://jobs.apple.com/en-us/details/200677996/gpu-rtl-design-engineer) | RTL·IP 설계 | Hardware | Orlando, United States of America |
| 387 | [GPU Top Design Engineer](https://jobs.apple.com/en-us/details/200623637/gpu-top-design-engineer) | RTL·IP 설계 | Hardware | Cambridge, United Kingdom |
| 388 | [Graphics (GPU) RTL Design Engineer](https://jobs.apple.com/en-us/details/200692248/graphics-gpu-rtl-design-engineer) | RTL·IP 설계 | Hardware | Austin, United States of America |
| 389 | [Hardware Design Engineer](https://jobs.apple.com/en-us/details/200689106/hardware-design-engineer) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 390 | [Hardware Technologies Masters Engineering Internships](https://jobs.apple.com/en-us/details/200664383/hardware-technologies-masters-engineering-internships) | RTL·IP 설계 | Students | United States, United States of America |
| 391 | [Hardware Technologies PhD Internships](https://jobs.apple.com/en-us/details/200664414/hardware-technologies-phd-internships) | RTL·IP 설계 | Students | United States, United States of America |
| 392 | [Hardware Technologies Undergrad Engineering Internships](https://jobs.apple.com/en-us/details/200663968/hardware-technologies-undergrad-engineering-internships) | RTL·IP 설계 | Students | United States, United States of America |
| 393 | [IP Engineer](https://jobs.apple.com/en-us/details/200663938/ip-engineer) | RTL·IP 설계 | Hardware | Beaverton, United States of America |
| 394 | [IP Logic Design Engineer - Advanced Technologies Group](https://jobs.apple.com/en-us/details/200688378/ip-logic-design-engineer-advanced-technologies-group) | RTL·IP 설계 | Hardware | Haifa, Israel |
| 395 | [IP Pixel RTL Design Engineer](https://jobs.apple.com/en-us/details/200692785/ip-pixel-rtl-design-engineer) | RTL·IP 설계 | Hardware | Israel, Israel |
| 396 | [Junior RTL Power Optimisation Engineer](https://jobs.apple.com/en-us/details/200608562/junior-rtl-power-optimisation-engineer) | RTL·IP 설계 | Hardware | London, United Kingdom |
| 397 | [Low Power Design Engineer](https://jobs.apple.com/en-us/details/200690906/low-power-design-engineer) | RTL·IP 설계 | Hardware | Irvine, United States of America |
| 398 | [Mac Hardware System Design Engineer Intern (AI Tools for Hardware Engineering)](https://jobs.apple.com/en-us/details/200686707/mac-hardware-system-design-engineer-intern-ai-tools-for-hardware-engineering) | RTL·IP 설계 | Hardware | Shanghai, China |
| 399 | [PMU Hardware Electrical Design Engineer](https://jobs.apple.com/en-us/details/200684452/pmu-hardware-electrical-design-engineer) | RTL·IP 설계 | Hardware | Cupertino, United States of America |
| 400 | [RTL Design Engineer](https://jobs.apple.com/en-us/details/200627267/rtl-design-engineer) | RTL·IP 설계 | Hardware | Waltham, United States of America |
| 401 | [RTL Design Engineer](https://jobs.apple.com/en-us/details/200627269/rtl-design-engineer) | RTL·IP 설계 | Hardware | Beaverton, United States of America |
| 402 | [RTL Design Engineer](https://jobs.apple.com/en-us/details/200628683/rtl-design-engineer) | RTL·IP 설계 | Hardware | London, United Kingdom |
| 403 | [Secure Design Engineer, SEAR](https://jobs.apple.com/en-us/details/200670923/secure-design-engineer-sear) | RTL·IP 설계 | Software and Services | Cupertino, United States of America |
| 404 | [Senior ASIC Logic Design Engineer for Wireless SoC Group](https://jobs.apple.com/en-us/details/200692416/senior-asic-logic-design-engineer-for-wireless-soc-group) | RTL·IP 설계 | Hardware | Israel, Israel |
| 405 | [Senior GPU Top Design Engineer](https://jobs.apple.com/en-us/details/200644753/senior-gpu-top-design-engineer) | RTL·IP 설계 | Hardware | Cambridge, United Kingdom |
| 406 | [Senior RTL Power Optimisation Engineer](https://jobs.apple.com/en-us/details/200608563/senior-rtl-power-optimisation-engineer) | RTL·IP 설계 | Hardware | London, United Kingdom |
| 407 | [Sensing & Imaging FPGA Engineer](https://jobs.apple.com/en-us/details/200677662/sensing-imaging-fpga-engineer) | RTL·IP 설계 | Hardware | San Diego, United States of America |
| 408 | [SoC Machine Learning Design Engineer](https://jobs.apple.com/en-us/details/200623433/soc-machine-learning-design-engineer) | RTL·IP 설계 | Hardware | Cupertino, United States of America |
| 409 | [SoC RTL Design Engineer](https://jobs.apple.com/en-us/details/200695464/soc-rtl-design-engineer) | RTL·IP 설계 | Hardware | Austin, United States of America |
| 410 | [Wireless MAC Design Engineer](https://jobs.apple.com/en-us/details/200648053/wireless-mac-design-engineer) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 411 | [Wireless MAC Design Engineer](https://jobs.apple.com/en-us/details/200659450/wireless-mac-design-engineer) | RTL·IP 설계 | Hardware | Sunnyvale, United States of America |
| 412 | [Wireless RTL Design Engineer](https://jobs.apple.com/en-us/details/200688315/wireless-rtl-design-engineer) | RTL·IP 설계 | Hardware | Irvine, United States of America |
| 413 | [Wireless SoC Design Engineer](https://jobs.apple.com/en-us/details/200688940/wireless-soc-design-engineer) | RTL·IP 설계 | Hardware | San Diego, United States of America |
| 414 | [AIML - Machine Learning Engineer for MLX, MLR](https://jobs.apple.com/en-us/details/200650849/aiml-machine-learning-engineer-for-mlx-mlr) | 런타임·SDK·연산커널 | Machine Learning and AI | Cupertino, United States of America |
| 415 | [GPU ML Engineer](https://jobs.apple.com/en-us/details/200672759/gpu-ml-engineer) | 런타임·SDK·연산커널 | Software and Services | Cupertino, United States of America |
| 416 | [Graphics Software Content Engineer](https://jobs.apple.com/en-us/details/200689345/graphics-software-content-engineer) | 런타임·SDK·연산커널 | Hardware | Orlando, United States of America |
| 417 | [Graphics Software Engineer](https://jobs.apple.com/en-us/details/200688303/graphics-software-engineer) | 런타임·SDK·연산커널 | Hardware | Austin, United States of America |
| 418 | [Graphics Software Engineer](https://jobs.apple.com/en-us/details/200695611/graphics-software-engineer) | 런타임·SDK·연산커널 | Hardware | Austin, United States of America |
| 419 | [Internship - Swift Runtimes Engineer](https://jobs.apple.com/en-us/details/200692438/internship-swift-runtimes-engineer) | 런타임·SDK·연산커널 | Software and Services | London, United Kingdom |
| 420 | [ML Framework (MetalLM) Engineer, Graphics, Game and ML](https://jobs.apple.com/en-us/details/200572773/ml-framework-metallm-engineer-graphics-game-and-ml) | 런타임·SDK·연산커널 | Software and Services | Cupertino, United States of America |
| 421 | [Senior Software Engineer, AI Inference Asset Delivery Platform](https://jobs.apple.com/en-us/details/200694541/senior-software-engineer-ai-inference-asset-delivery-platform) | 런타임·SDK·연산커널 | Software and Services | Seattle, United States of America |
| 422 | [Applied Machine Learning Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200678264/applied-machine-learning-engineer-platform-architecture) | 칩·시스템 아키텍처 | Machine Learning and AI | Cupertino, United States of America |
| 423 | [CPU Performance & Workload Analysis Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200687385/cpu-performance-workload-analysis-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 424 | [CPU Performance & Workload Analysis Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200687383/cpu-performance-workload-analysis-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 425 | [CPU Performance Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200687379/cpu-performance-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 426 | [CPU Performance Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200688789/cpu-performance-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 427 | [CPU Performance Engineer](https://jobs.apple.com/en-us/details/200658988/cpu-performance-engineer) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 428 | [CPU Performance Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200687376/cpu-performance-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Beaverton, United States of America |
| 429 | [CPU Performance Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200690244/cpu-performance-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cambridge, United States of America |
| 430 | [CPU Performance and Workload Analysis Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200687384/cpu-performance-and-workload-analysis-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Beaverton, United States of America |
| 431 | [Camera Power & Performance Engineer](https://jobs.apple.com/en-us/details/200684845/camera-power-performance-engineer) | 칩·시스템 아키텍처 | Software and Services | Cupertino, United States of America |
| 432 | [Display Architect - Features and Technologies](https://jobs.apple.com/en-us/details/200646270/display-architect-features-and-technologies) | 칩·시스템 아키텍처 | Hardware | San Francisco Bay Area, United States of America |
| 433 | [Display Feature Architect](https://jobs.apple.com/en-us/details/200683594/display-feature-architect) | 칩·시스템 아키텍처 | Hardware | San Francisco Bay Area, United States of America |
| 434 | [Display Silicon Architect](https://jobs.apple.com/en-us/details/200677953/display-silicon-architect) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 435 | [Display System Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200687993/display-system-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 436 | [Display System Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200695822/display-system-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | San Diego, United States of America |
| 437 | [Exploratory Design Scientist - Platform Architecture](https://jobs.apple.com/en-us/details/200693262/exploratory-design-scientist-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 438 | [GPU Architect - Platform Architecture](https://jobs.apple.com/en-us/details/200592741/gpu-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | London, United Kingdom |
| 439 | [GPU Benchmark Analysis Architect](https://jobs.apple.com/en-us/details/200635043/gpu-benchmark-analysis-architect) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 440 | [GPU Energy Modeling and Analysis Engineer](https://jobs.apple.com/en-us/details/200629692/gpu-energy-modeling-and-analysis-engineer) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 441 | [GPU Performance Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200694453/gpu-performance-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | San Diego, United States of America |
| 442 | [GPU Performance Modeling Engineer](https://jobs.apple.com/en-us/details/200631411/gpu-performance-modeling-engineer) | 칩·시스템 아키텍처 | Hardware | San Diego, United States of America |
| 443 | [Graphics (GPU) Architectural Modeling Engineer](https://jobs.apple.com/en-us/details/200640846/graphics-gpu-architectural-modeling-engineer) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 444 | [Graphics (GPU) Performance Analysis Architect](https://jobs.apple.com/en-us/details/200657300/graphics-gpu-performance-analysis-architect) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 445 | [Graphics (GPU) Performance Analysis Engineer](https://jobs.apple.com/en-us/details/200657599/graphics-gpu-performance-analysis-engineer) | 칩·시스템 아키텍처 | Hardware | Orlando, United States of America |
| 446 | [Graphics (GPU) Performance Modeling Engineer](https://jobs.apple.com/en-us/details/200670552/graphics-gpu-performance-modeling-engineer) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 447 | [Graphics Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200690279/graphics-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 448 | [Graphics Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200690263/graphics-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Orlando, United States of America |
| 449 | [Mac Architecture Design Engineer](https://jobs.apple.com/en-us/details/200646234/mac-architecture-design-engineer) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 450 | [Mac Systems Power Delivery Architect](https://jobs.apple.com/en-us/details/200676423/mac-systems-power-delivery-architect) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 451 | [Machine Learning Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200693511/machine-learning-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 452 | [Machine Learning Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200693487/machine-learning-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 453 | [Media-IP SoC Performance Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200690797/media-ip-soc-performance-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 454 | [Media-IP SoC Performance Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200695477/media-ip-soc-performance-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 455 | [Modeling Software Intern](https://jobs.apple.com/en-us/details/200690119/modeling-software-intern) | 칩·시스템 아키텍처 | Hardware | Munich, Germany |
| 456 | [Performance Analysis Engineer](https://jobs.apple.com/en-us/details/200609542/performance-analysis-engineer) | 칩·시스템 아키텍처 | Hardware | London, United Kingdom |
| 457 | [Performance Architect– Platform Architecture](https://jobs.apple.com/en-us/details/200626037/performance-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | London, United Kingdom |
| 458 | [Performance Control Architect - Platform Architecture](https://jobs.apple.com/en-us/details/200683657/performance-control-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Beaverton, United States of America |
| 459 | [Performance Control Software Engineer - Platform Architecture](https://jobs.apple.com/en-us/details/200683654/performance-control-software-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 460 | [Performance Modeling Architect](https://jobs.apple.com/en-us/details/200625322/performance-modeling-architect) | 칩·시스템 아키텍처 | Hardware | Haifa, Israel |
| 461 | [Performance Modeling Software Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200695054/performance-modeling-software-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Beaverton, United States of America |
| 462 | [Performance Modeling Software Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200695045/performance-modeling-software-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 463 | [Performance Modelling Architect - Platform Architecture](https://jobs.apple.com/en-us/details/200665591/performance-modelling-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | London, United Kingdom |
| 464 | [Performance Modelling Engineer](https://jobs.apple.com/en-us/details/200622957/performance-modelling-engineer) | 칩·시스템 아키텍처 | Hardware | Cambridge, United Kingdom |
| 465 | [Power & Performance Engineer - Platform Architecture](https://jobs.apple.com/en-us/details/200660153/power-performance-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 466 | [Power & Performance Hardware Engineer - Platform Architecture](https://jobs.apple.com/en-us/details/200685669/power-performance-hardware-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 467 | [Power Performance Modeling Architect - Platform Architecture](https://jobs.apple.com/en-us/details/200694567/power-performance-modeling-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Beaverton, United States of America |
| 468 | [Power Performance Modeling Engineer - Platform Architecture](https://jobs.apple.com/en-us/details/200693603/power-performance-modeling-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 469 | [Power, Performance and Thermal Architect - Platform Architecture Team](https://jobs.apple.com/en-us/details/200683642/power-performance-and-thermal-architect-platform-architecture-team) | 칩·시스템 아키텍처 | Hardware | San Diego, United States of America |
| 470 | [Prototyping Systems Engineer - Platform Architecture](https://jobs.apple.com/en-us/details/200660403/prototyping-systems-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 471 | [Senior GPU Top Micro-Architect](https://jobs.apple.com/en-us/details/200622517/senior-gpu-top-micro-architect) | 칩·시스템 아키텍처 | Hardware | London, United Kingdom |
| 472 | [SoC Audio Architect, Platform Architecture](https://jobs.apple.com/en-us/details/200683637/soc-audio-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 473 | [SoC Audio Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200683639/soc-audio-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 474 | [SoC Performance Analysis Engineer](https://jobs.apple.com/en-us/details/200664288/soc-performance-analysis-engineer) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 475 | [SoC Power Modeling Engineer](https://jobs.apple.com/en-us/details/200645442/soc-power-modeling-engineer) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 476 | [SoC Security Architect - Platform Architecture](https://jobs.apple.com/en-us/details/200683640/soc-security-architect-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 477 | [Software Modeling Engineer](https://jobs.apple.com/en-us/details/200680164/software-modeling-engineer) | 칩·시스템 아키텍처 | Software and Services | Cupertino, United States of America |
| 478 | [System Architecture & Product Lead - Q](https://jobs.apple.com/en-us/details/200695122/system-architecture-product-lead-q) | 칩·시스템 아키텍처 | Hardware | Herzliya, Israel |
| 479 | [System Performance Engineer - AI/ML, Platform Architecture](https://jobs.apple.com/en-us/details/200687724/system-performance-engineer-ai-ml-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Santa Clara, United States of America |
| 480 | [Systems Architect](https://jobs.apple.com/en-us/details/200694622/systems-architect) | 칩·시스템 아키텍처 | Hardware | San Jose, United States of America |
| 481 | [Systems Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200684914/systems-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 482 | [Systems Software Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200685673/systems-software-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Austin, United States of America |
| 483 | [Systems Software Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200687597/systems-software-engineer-platform-architecture) | 칩·시스템 아키텍처 | Hardware | Cupertino, United States of America |
| 484 | [BT SW Engineer in Test](https://jobs.apple.com/en-us/details/200692858/bt-sw-engineer-in-test) | 실리콘/시스템 검증·테스트 | Software and Services | Herzliya, Israel |
| 485 | [Bluetooth SW Developer Engineer in Test](https://jobs.apple.com/en-us/details/200695805/bluetooth-sw-developer-engineer-in-test) | 실리콘/시스템 검증·테스트 | Software and Services | Herzliya, Israel |
| 486 | [CPU Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200657888/cpu-silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Santa Clara, United States of America |
| 487 | [DRAM Design Validation Engineer](https://jobs.apple.com/en-us/details/200622450/dram-design-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 488 | [DRAM Design Validation Engineer](https://jobs.apple.com/en-us/details/200676915/dram-design-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Shanghai, China |
| 489 | [Display Architecture Validation Engineer, Platform Architecture](https://jobs.apple.com/en-us/details/200683837/display-architecture-validation-engineer-platform-architecture) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 490 | [GPU Power and Performance Characterization Engineer](https://jobs.apple.com/en-us/details/200657964/gpu-power-and-performance-characterization-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Austin, United States of America |
| 491 | [GPU Silicon Triage Engineer](https://jobs.apple.com/en-us/details/200695623/gpu-silicon-triage-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Austin, United States of America |
| 492 | [GPU Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200695518/gpu-silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Austin, United States of America |
| 493 | [Hardware System Validation Engineer](https://jobs.apple.com/en-us/details/200694620/hardware-system-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | San Jose, United States of America |
| 494 | [Hardware Systems Validation & Test Automation Engineer](https://jobs.apple.com/en-us/details/200698391/hardware-systems-validation-test-automation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 495 | [Hardware Systems Workload and Characterization Engineer - iPad](https://jobs.apple.com/en-us/details/200694234/hardware-systems-workload-and-characterization-engineer-ipad) | 실리콘/시스템 검증·테스트 | Hardware | Austin, United States of America |
| 496 | [Hardware Test Engineer-iPhone](https://jobs.apple.com/en-us/details/200695137/hardware-test-engineer-iphone) | 실리콘/시스템 검증·테스트 | Hardware | Shenzhen, China |
| 497 | [PMU Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200686732/pmu-silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Swindon, United Kingdom |
| 498 | [PMU Silicon Validation Intern (m/f/d)](https://jobs.apple.com/en-us/details/200682232/pmu-silicon-validation-intern-m-f-d) | 실리콘/시스템 검증·테스트 | Hardware | Munich, Germany |
| 499 | [PMU Silicon Validation Intern (m/f/d)](https://jobs.apple.com/en-us/details/200687726/pmu-silicon-validation-intern-m-f-d) | 실리콘/시스템 검증·테스트 | Hardware | Nabern, Germany |
| 500 | [Post Silicon Performance Architect](https://jobs.apple.com/en-us/details/200692193/post-silicon-performance-architect) | 실리콘/시스템 검증·테스트 | Hardware | Haifa, Israel |
| 501 | [Pre-Silicon Engineer](https://jobs.apple.com/en-us/details/200355493/pre-silicon-engineer) | 실리콘/시스템 검증·테스트 | Machine Learning and AI | Cupertino, United States of America |
| 502 | [Quality Automation Engineer- Silicon Engineering](https://jobs.apple.com/en-us/details/200619641/quality-automation-engineer-silicon-engineering) | 실리콘/시스템 검증·테스트 | Hardware | Cambridge, United Kingdom |
| 503 | [Reliability Engineer Lead – Custom Silicon Management](https://jobs.apple.com/en-us/details/200628499/reliability-engineer-lead-custom-silicon-management) | 실리콘/시스템 검증·테스트 | Hardware | San Diego, United States of America |
| 504 | [Senior Software Engineer in Test, Distributed Systems - ACS](https://jobs.apple.com/en-us/details/200442381/senior-software-engineer-in-test-distributed-systems-acs) | 실리콘/시스템 검증·테스트 | Software and Services | Seattle, United States of America |
| 505 | [Silicon Characterization Engineer (m/f/d)](https://jobs.apple.com/en-us/details/200669535/silicon-characterization-engineer-m-f-d) | 실리콘/시스템 검증·테스트 | Hardware | Livorno, Italy |
| 506 | [Silicon Debug Engineer](https://jobs.apple.com/en-us/details/200696038/silicon-debug-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Santa Clara, United States of America |
| 507 | [Silicon Prototyping Engineer](https://jobs.apple.com/en-us/details/200698943/silicon-prototyping-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 508 | [Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200596645/silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | San Diego, United States of America |
| 509 | [Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200632868/silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | San Francisco Bay Area, United States of America |
| 510 | [Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200678021/silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | San Francisco Bay Area, United States of America |
| 511 | [Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200678537/silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Sunnyvale, United States of America |
| 512 | [Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200689051/silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Livorno, Italy |
| 513 | [Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200696194/silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Austin, United States of America |
| 514 | [Silicon Validation Engineer Early Career or Experienced - Power Management (m/f/d)](https://jobs.apple.com/en-us/details/200688685/silicon-validation-engineer-early-career-or-experienced-power-management-m-f-d) | 실리콘/시스템 검증·테스트 | Hardware | Nabern, Germany |
| 515 | [Silicon Validation Software Engineer - GPU IP Validation and Integration](https://jobs.apple.com/en-us/details/200660621/silicon-validation-software-engineer-gpu-ip-validation-and-integration) | 실리콘/시스템 검증·테스트 | Hardware | Austin, United States of America |
| 516 | [Silicon Validation Software Engineer - IO and Thermal Control Validation](https://jobs.apple.com/en-us/details/200632595/silicon-validation-software-engineer-io-and-thermal-control-validation) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 517 | [Silicon Validation Software Engineer- GPU IP Validation and Integration](https://jobs.apple.com/en-us/details/200664013/silicon-validation-software-engineer-gpu-ip-validation-and-integration) | 실리콘/시스템 검증·테스트 | Hardware | Beaverton, United States of America |
| 518 | [Silicon Validation Software Engineer: CPU and Memory Hierarchy](https://jobs.apple.com/en-us/details/200638267/silicon-validation-software-engineer-cpu-and-memory-hierarchy) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 519 | [SoC - ATE Test Engineer](https://jobs.apple.com/en-us/details/200368831/soc-ate-test-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Taipei, Taiwan |
| 520 | [SoC Power Validation Engineer](https://jobs.apple.com/en-us/details/200657081/soc-power-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 521 | [SoC Silicon Reliability Engineer](https://jobs.apple.com/en-us/details/200657320/soc-silicon-reliability-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 522 | [SoC Test Engineer](https://jobs.apple.com/en-us/details/200657328/soc-test-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 523 | [SoC Validation Engineer](https://jobs.apple.com/en-us/details/200698551/soc-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Beaverton, United States of America |
| 524 | [Software Developer in Test - Core I/O](https://jobs.apple.com/en-us/details/200692119/software-developer-in-test-core-i-o) | 실리콘/시스템 검증·테스트 | Software and Services | Cupertino, United States of America |
| 525 | [Software Development Engineer in Test](https://jobs.apple.com/en-us/details/200673774/software-development-engineer-in-test) | 실리콘/시스템 검증·테스트 | Software and Services | Singapore, Singapore |
| 526 | [Software Development Engineer in Test](https://jobs.apple.com/en-us/details/200677065/software-development-engineer-in-test) | 실리콘/시스템 검증·테스트 | Software and Services | Seattle, United States of America |
| 527 | [Software Development Engineer in Test](https://jobs.apple.com/en-us/details/200686513/software-development-engineer-in-test) | 실리콘/시스템 검증·테스트 | Software and Services | Shanghai, China |
| 528 | [Software Development Engineer in Test - Platform System Validation](https://jobs.apple.com/en-us/details/200686912/software-development-engineer-in-test-platform-system-validation) | 실리콘/시스템 검증·테스트 | Software and Services | San Diego, United States of America |
| 529 | [Software Development Engineer in Test, Systems & Algorithms Evaluation, Sensing & Connectivity](https://jobs.apple.com/en-us/details/200686221/software-development-engineer-in-test-systems-algorithms-evaluation-sensing-connectivity) | 실리콘/시스템 검증·테스트 | Software and Services | Cupertino, United States of America |
| 530 | [Software Engineer - SoC Level Validation Engineer](https://jobs.apple.com/en-us/details/200690747/software-engineer-soc-level-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | San Diego, United States of America |
| 531 | [Software Engineer - Test and Validation](https://jobs.apple.com/en-us/details/200677738/software-engineer-test-and-validation) | 실리콘/시스템 검증·테스트 | Hardware | San Diego, United States of America |
| 532 | [Sr. Software Development Engineer in Test](https://jobs.apple.com/en-us/details/200683947/sr-software-development-engineer-in-test) | 실리콘/시스템 검증·테스트 | Software and Services | San Diego, United States of America |
| 533 | [Test Engineer (R&D)](https://jobs.apple.com/en-us/details/200661306/test-engineer-r-d) | 실리콘/시스템 검증·테스트 | Hardware | Singapore, Singapore |
| 534 | [Validation & Characterization HW Engineer - Q](https://jobs.apple.com/en-us/details/200665683/validation-characterization-hw-engineer-q) | 실리콘/시스템 검증·테스트 | Hardware | Herzliya, Israel |
| 535 | [Wireless Silicon Validation Engineer](https://jobs.apple.com/en-us/details/200688284/wireless-silicon-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Waltham, United States of America |
| 536 | [Wireless SoC RF Integration and Validation Engineer](https://jobs.apple.com/en-us/details/200688938/wireless-soc-rf-integration-and-validation-engineer) | 실리콘/시스템 검증·테스트 | Hardware | Irvine, United States of America |
| 537 | [iPhone Hardware Test Engineer – iPhone System EE Team](https://jobs.apple.com/en-us/details/200698511/iphone-hardware-test-engineer-iphone-system-ee-team) | 실리콘/시스템 검증·테스트 | Hardware | Cupertino, United States of America |
| 538 | [iPhone System Hardware Validation Engineer-Shenzhen](https://jobs.apple.com/en-us/details/200639223/iphone-system-hardware-validation-engineer-shenzhen) | 실리콘/시스템 검증·테스트 | Hardware | Shenzhen, China |
