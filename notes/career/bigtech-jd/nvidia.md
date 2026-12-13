# NVIDIA — AI 가속기·시스템 스택 관련 공개 JD 추출

- **출처(공식 채용 페이지)**: https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite
- **데이터 소스**: Workday 공개 API (`POST /wday/cxs/nvidia/NVIDIAExternalCareerSite/jobs`, 상세 `GET .../job/<path>`)
- **확인 날짜**: 2026-12-13
- **본문 수록 공고**: 150건 / 본문 없이 목록만 수록: 951건 (§4)
- **회사·조직 메모**: 전 직군이 GPU 스택과 맞닿아 있어 관련 공고가 매우 많다. 한국(서울) 공고 13건 중 9건(자율주행 DRIVE/Tegra 시스템SW 2, Solutions Architect 3, DevTech, 기술지원, 연구) 본문 수록 — 커널·드라이버·스토리지·PCIe 직무는 한국에 없다.
- **범위·추출 방법**: 38개 검색어(linux kernel, kernel driver, device driver, firmware, bsp, hypervisor, virtualization, pcie, nvme, storage, gpudirect, rdma, infiniband, nvlink, system software, cuda driver, compiler, nccl, tensorrt, asic, design verification, korea 등)마다 상위 100건까지 수집 → 고유 1,395건 중 관련 1,101건. 본문 150건은 한국 → 커널·드라이버·가상화·PCIe·NVMe·스토리지·시스템SW·펌웨어·네트워크 → CUDA·컴파일러·NCCL·추론 런타임 → HW 대표 표본 순. 나머지 951건은 §4 목록(분야는 제목 자동 판정이라 오분류 가능). "system software"(1,417건)·"gpu architecture"(1,140건) 같은 넓은 검색어는 상위 100건만 봤으므로 목록이 전수는 아니다. 팀(job family)은 API가 공고별로 주지 않아 비어 있다. 미국 공고 85건에서 끝의 동일 EEO 문단만 잘랐고(본문에 생략 표기), 공고별 급여 범위와 "accepted at least until" 날짜는 남겼다.
- **원문 보존 원칙**: JD 본문은 번역·요약 없이 원문 그대로다. 같은 회사 공고의 40% 이상에 글자 그대로 반복되는 섹션(회사 소개·EEO·복리후생 등)만 §1에 한 번 싣고 각 공고에서는 생략했다.
- 관련 문서: [[README]] (빅테크 인덱스), 한국 NPU 회사 JD는 [[npu-company-jd/README]], 레이어별 공통 요구는 [[common-stack-requirements]]

## 1. 공통 안내 (여러 공고에 동일하게 반복되는 섹션)

반복 섹션 없음 — 각 공고 본문을 그대로 실었다.

## 2. 포지션 목록

| # | 포지션 | 분야 | 팀/조직 | 경력 | 근무지 | 관심매칭 |
|---|---|---|---|---|---|---|
| 1 | [Distinguished Engineer, Storage – AI Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Storage---AI-Cloud_JR2018037) | 커널·디바이스 드라이버·가상화 | - | minimum of 18+ years of practical engineering experience in storage technology is needed | US, CA, Santa Clara | S |
| 2 | [GPU PCIe and Boot Architect - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/GPU-PCIe-and-Boot-Architect---New-College-Grad-2027_JR2026276) | 커널·디바이스 드라이버·가상화 | - | New College Grad | US, CA, Santa Clara (+ US, TX, Austin) | S |
| 3 | [High-Performance Storage Architect, NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/High-Performance-Storage-Architect--NVIS_JR2024081) | 커널·디바이스 드라이버·가상화 | - | 5+ years of experience providing in-depth support | US, CA, Remote (+ US, IL, Remote; US, CO, Remote) | S |
| 4 | [PCIe Design Verification Intern - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/PCIe-Design-Verification-Intern---Summer-2027_JR2026708) | 커널·디바이스 드라이버·가상화 | - | Intern (student) | US, TX, Austin | S |
| 5 | [PCIe Post-Silicon Validation Engineer - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PCIe-Post-Silicon-Validation-Engineer---New-College-Grad-2027_JR2029108) | 커널·디바이스 드라이버·가상화 | - | New College Grad | US, CA, Santa Clara | S |
| 6 | [Principal Block and File Storage Software Engineer, Linux - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Block-File-Storage-Software-Engineer--Linux---DGX-Cloud_JR2024421) | 커널·디바이스 드라이버·가상화 | - | 15+ years of experience as a senior developer | US, CA, Santa Clara | S |
| 7 | [Principal Engineer, CUDA UMD - GPU Kernel Scheduling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Engineer--CUDA-UMD---Kernel-Scheduling_JR2014055) | 커널·디바이스 드라이버·가상화 | - | Minimum of 15+ years of related development experience | US, CA, Santa Clara | S |
| 8 | [Principal Storage Software Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Principal-Storage-Software-Engineer---DGX-Cloud_JR2019275) | 커널·디바이스 드라이버·가상화 | - | 15+ years of experience as a senior developer | Israel, Tel Aviv | S |
| 9 | [Principal System Software Engineer - CUDA Driver](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---CUDA-Driver_JR2027584) | 커널·디바이스 드라이버·가상화 | - | 15+ years of relevant systems software development experience | US, CA, Santa Clara | S |
| 10 | [Senior AI Storage Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-AI-Storage-Software-Architect_JR1997866) | 커널·디바이스 드라이버·가상화 | - | 5+ years of experience in a storage company as senior developer or an architec | Israel, Raanana (+ Israel, Tel Aviv; Israel, Yokneam) | S |
| 11 | [Senior Full-Stack Software Engineer, Storage Management Platform - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Kubernetes-and-Virtualization---DGX-Cloud_JR2007944) | 커널·디바이스 드라이버·가상화 | - | 8+ years of experience in web development | US, CA, Santa Clara (+ US, Remote) | S |
| 12 | [Senior GPU PCIe and Boot Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-PCIe-and-Boot-Architect_JR2008450) | 커널·디바이스 드라이버·가상화 | - | 8+ years of experience crafting production code in C or C++ | US, CA, Santa Clara (+ US, TX, Austin) | S |
| 13 | [Senior HPC Architect, Storage Management at Scale](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Architect--Storage-Management-at-Scale_JR2030470) | 커널·디바이스 드라이버·가상화 | - | 8+ years building and operating Linux HPC infrastructure | US, CA, Santa Clara (+ US, NY, Remote; US, OR, Remote; US, WA, Remote; US, CA, Remote; US, MA, Remote) | S |
| 14 | [Senior HPC Storage Engineer - EDA Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Storage-Engineer_JR2014997) | 커널·디바이스 드라이버·가상화 | - | 8+ years of experience with large-scale NFS and networked storage systems in L | US, CA, Santa Clara (+ US, Remote) | S |
| 15 | [Senior High-Performance Storage Architect - NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Mumbai/Senior-High-Performance-Storage-Architect---NVIS_JR2024694) | 커널·디바이스 드라이버·가상화 | - | 8+ years of experience providing in-depth support | India, Mumbai (+ India, Bengaluru; India, Remote; India, Pune) | S |
| 16 | [Senior Hypervisor and RTOS Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Hypervisor-and-RTOS-Engineer_JR2024462) | 커널·디바이스 드라이버·가상화 | - | 8+ years of experience | US, CA, Santa Clara (+ US, TX, Austin; US, OR, Hillsboro; US, Remote; US, CA, Remote; US, WA, Redmond) | S |
| 17 | [Senior Linux Kernel Systems Software Engineer – CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Kernel-Systems-Software-Engineer---CSP-Engagements_JR2015287) | 커널·디바이스 드라이버·가상화 | - | 10+ years of system software development experience | US, CA, Santa Clara (+ US, TX, Austin; US, WA, Redmond; US, WA, Seattle) | S |
| 18 | [Senior Networking PCIe Application Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Networking-PCIe-Application-Engineer_JR2012763) | 커널·디바이스 드라이버·가상화 | - | 8+ years’ experience with PCIe FW development | US, CA, Santa Clara | S |
| 19 | [Senior PCIe Post-Silicon Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-PCIe-Post-Silicon-Validation-Engineer_JR2009405) | 커널·디바이스 드라이버·가상화 | - | 5+ years of meaningful validation experience | US, CA, Santa Clara | S |
| 20 | [Senior Security Engineer, RTOS and Virtualization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Security-Engineer--RTOS-and-Virtualization_JR2023153) | 커널·디바이스 드라이버·가상화 | - | 8+ years of hands-on experience in systems | US, CA, Santa Clara (+ US, TX, Austin; US, OR, Hillsboro; US, Remote; US, WA, Redmond) | S |
| 21 | [Senior Site Reliability Engineer – Distributed Storage](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Site-Reliability-Engineer---Distributed-Storage_JR2029878) | 커널·디바이스 드라이버·가상화 | - | 8+ years of relevant experience in site reliability engineering | US, CA, Santa Clara (+ US, TX, Austin; US, TX, Remote) | S |
| 22 | [Senior Site Reliability Engineering - Storage](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Site-Reliability-Engineering---Storage_JR2023556) | 커널·디바이스 드라이버·가상화 | - | 12+ years of experience in Site Reliability | Israel, Yokneam | S |
| 23 | [Senior Software Engineer CUDA UMD - GPU Kernel Scheduling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer-CUDA-UMD---GPU-Kernel-Scheduling_JR2024920) | 커널·디바이스 드라이버·가상화 | - | Minimum of 4 years of related development experience | US, CA, Santa Clara | S |
| 24 | [Senior Software Engineer, AI Storage Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Storage-Infrastructure_JR2031191) | 커널·디바이스 드라이버·가상화 | - | 5+ years of strong coding experience using C | US, CA, Santa Clara (+ US, CA, Remote) | S |
| 25 | [Senior Software Engineer, Object Storage - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Object-Storage---DGX-Cloud_JR2025155) | 커널·디바이스 드라이버·가상화 | - | 명시 없음 | US, CA, Santa Clara (+ US, NC, Remote; US, TX, Remote; US, IL, Remote; US, Remote; US, CA, Remote) | S |
| 26 | [Senior Software Engineer, Virtualization and Linux Kernel](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Virtualization-and-Linux-Kernel_JR2028528) | 커널·디바이스 드라이버·가상화 | - | 12+ years of experience in Linux kernel development or virtualization | US, CA, Santa Clara (+ US, CO, Remote) | S |
| 27 | [Senior Software Engineer- Networking and Virtualization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer--Networking-and-Virtualization_JR2023360-1) | 커널·디바이스 드라이버·가상화 | - | 5+ years of practical experience | China, Shanghai (+ China, Beijing; China, Shenzhen) | S |
| 28 | [Senior Storage Production Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Production-Engineer---DGX-Cloud_JR2019643) | 커널·디바이스 드라이버·가상화 | - | 8+ years of practical experience | US, CA, Santa Clara (+ US, Remote) | S |
| 29 | [Senior Storage Software Engineer, DGXC Data Services](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Software-Engineer--DGXC-Data-Services_JR2020844) | 커널·디바이스 드라이버·가상화 | - | 5+ years of software engineering experience | US, CA, Santa Clara (+ US, NC, Remote; US, TX, Remote; US, WA, Remote; US, Remote; US, CA, Remote) | S |
| 30 | [Senior System Software Engineer - GPU Virtualization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---GPU-Virtualization_JR2012742) | 커널·디바이스 드라이버·가상화 | - | 5+ years of industry experience | India, Pune | S |
| 31 | [Senior System Software Engineer - vGPU Team](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---vGPU-Team_JR2028408) | 커널·디바이스 드라이버·가상화 | - | 12+ years of experience in system software development | India, Pune | S |
| 32 | [Senior System Software Engineer, CUDA Driver for Windows](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--CUDA-Driver-for-Windows_JR2022474) | 커널·디바이스 드라이버·가상화 | - | 8+ years of relevant industry experience or equivalent academic experience aft | US, CA, Santa Clara (+ US, TX, Austin; US, Remote) | S |
| 33 | [Senior System Software Engineer, Performance - CUDA Driver](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Performance---CUDA-Driver_JR2009423) | 커널·디바이스 드라이버·가상화 | - | at least 7+ years of relevant systems-software development experience | US, CA, Santa Clara | S |
| 34 | [Senior System Software Engineer, Vulkan Driver](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Vulkan-Driver_JR2030501) | 커널·디바이스 드라이버·가상화 | - | 8+ years of experience | US, CA, Santa Clara (+ US, WA, Seattle) | S |
| 35 | [Firmware Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Firmware-Engineer---GPU_JR2028887-1) | 펌웨어·부트·BSP·BMC | - | 5+ years’ experience in developing device BIOS | US, CA, Santa Clara | A |
| 36 | [Firmware System Integration Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Firmware-System-Integration-Engineer_JR2029711-1) | 펌웨어·부트·BSP·BMC | - | 3+ years of relevant experience and/or knowledge | US, CA, Santa Clara | A |
| 37 | [Principal Firmware Engineer – Server Manageability and Observability](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Firmware-Engineer---Server-Manageability-and-Observability_JR2001996) | 펌웨어·부트·BSP·BMC | - | 15+ years in the area of System architecture and design | US, CA, Santa Clara | A |
| 38 | [Principal Software Engineer, GPU Firmware and GPU System Software — CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--GPU-Firmware-and-GPU-System-Software---CSP-Engagements_JR2020319) | 펌웨어·부트·BSP·BMC | - | 15+ years of experience in GPU system software | US, CA, Santa Clara (+ US, TX, Austin; US, OR, Remote; US, CA, Remote) | A |
| 39 | [Senior Firmware Application Engineer - System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Firmware-Application-Engineer---System-Software_JR2029386) | 펌웨어·부트·BSP·BMC | - | 5+ years of relevant experience | Taiwan, Taipei (+ Taiwan, Hsinchu) | A |
| 40 | [Senior Firmware Architect, NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-Architect--NVLink_JR2020995) | 펌웨어·부트·BSP·BMC | - | 5+ years of practical experience in firmware design and/or firmware architectu | Israel, Tel Aviv | A |
| 41 | [Senior Firmware Engineer, NIC Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Seattle/Senior-Firmware-Engineer--NIC-Firmware_JR2024895-1) | 펌웨어·부트·BSP·BMC | - | 5+ years of professional software development experience | US, WA, Seattle (+ US, TX, Austin; US, TX, Remote; US, CA, Remote; US, CA, Santa Clara) | A |
| 42 | [Senior Firmware Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Engineer_JR2021053-1) | 펌웨어·부트·BSP·BMC | - | 5+ years of experience in performance analysis | Israel, Yokneam | A |
| 43 | [Senior Product Security Lead – NVIDIA Jetson](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Security-Lead---NVIDIA-Jetson_JR2025433) | 펌웨어·부트·BSP·BMC | - | 12+ years in security engineering | US, CA, Santa Clara | A |
| 44 | [Senior Software Engineer, BlueField platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--BlueField-platform_JR2024932) | 펌웨어·부트·BSP·BMC | - | 12+ years in embedded | Israel, Tel Aviv (+ Israel, Yokneam) | A |
| 45 | [Senior Software Engineer, Embedded Platform Middleware — Automotive and Robotics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Embedded-Platform-Middleware---Automotive-and-Robotics_JR2022103) | 펌웨어·부트·BSP·BMC | - | 8+ years of relevant software development experience | US, CA, Santa Clara | A |
| 46 | [Senior Software Firmware Architect, Host Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Firmware-Architect--Host-Management_JR2022470) | 펌웨어·부트·BSP·BMC | - | 12+ years of experience in system software | Israel, Tel Aviv (+ Israel, Raanana; Israel, Yokneam) | A |
| 47 | [Senior System Software Engineer - Tegra](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Tegra-Diagnostic-Software-Engineer_JR2011805) | 펌웨어·부트·BSP·BMC | - | 8+ years of experience | US, CA, Santa Clara | A |
| 48 | [Senior System Software Engineer - Tegra MODS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer---Tegra-MODS_JR2028565) | 펌웨어·부트·BSP·BMC | - | 5+ years of experience | India, Bengaluru | A |
| 49 | [Senior System Software Engineer – Linux-Tegra Power Management and Performance Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Linux-Tegra-Power-Management-and-Performance-Optimization_JR2025923) | 펌웨어·부트·BSP·BMC | - | 8+ years of software development experience with a significant focus on Linux | US, CA, Santa Clara | A |
| 50 | [Senior System Software Engineer, GPU Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--GPU-Firmware_JR2028136) | 펌웨어·부트·BSP·BMC | - | 5+ years’ experience in developing device BIOS | India, Bengaluru (+ India, Pune) | A |
| 51 | [Senior System Software Engineer, Platform - Server Embedded Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Platform---Server-Embedded-Firmware_JR2028401) | 펌웨어·부트·BSP·BMC | - | 5+ years of experience in low level microcontroller Firmware development on em | US, CA, Santa Clara | A |
| 52 | [Software Embedded Engineer, DOCA](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Software-Embedded-Engineer--DOCA_JR2027291-1) | 펌웨어·부트·BSP·BMC | - | 3+ years of experience in writing programs using C/C++ | Israel, Tel Aviv (+ Israel, Yokneam) | A |
| 53 | [Software Engineer, NIC firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Engineer--NIC-firmware_JR2030599) | 펌웨어·부트·BSP·BMC | - | 3+ years of experience in FW or embedded SW | Israel, Yokneam | A |
| 54 | [Software Technical Lead - BlueField Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/BlueField-Platform-Technical-Lead_JR2029293) | 펌웨어·부트·BSP·BMC | - | 12+ years of experience in embedded | Israel, Tel Aviv (+ Israel, Yokneam) | A |
| 55 | [Distinguished Engineer – Data Center System Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer---Data-Center-System-Software-Architect_JR1973423) | 시스템SW·플랫폼SW | - | 20+ years in the area of System architecture and design | US, CA, Santa Clara | A |
| 56 | [Principal System Software Engineer - AV Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---AV-Platform_JR2018839) | 시스템SW·플랫폼SW | - | 15+ years of substantial hands-on experience in systems software | US, CA, Santa Clara | A |
| 57 | [Senior GPU System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-System-Software-Engineer_JR2031309) | 시스템SW·플랫폼SW | - | 4+ years of relevant software development experience | India, Bengaluru | A |
| 58 | [Senior Linux Software Engineer - Chip System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Software-Engineer---Chip-System-Software_JR2023408) | 시스템SW·플랫폼SW | - | 12+ years of experience developing Linux system software or platform software | US, CA, Santa Clara | A |
| 59 | [Senior Software Engineer - GPU and SOC](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---GPU-and-SOC_JR2029706) | 시스템SW·플랫폼SW | - | 12+ years of meaningful software development experience | US, CA, Santa Clara | A |
| 60 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer_JR2028433) | 시스템SW·플랫폼SW | - | 8 + years of relevant systems software development experience | India, Bengaluru | A |
| 61 | [Senior System Software Engineer - Automotive](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer---Automotive_JR2017235) | 시스템SW·플랫폼SW | - | 5+ years of work experience in software development | Korea, Seoul | A |
| 62 | [Senior System Software Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/Senior-System-Software-Engineer---GPU_JR2028568) | 시스템SW·플랫폼SW | - | 5+ years of experience developing system software | India, Hyderabad (+ India, Bengaluru; India, Pune) | A |
| 63 | [Senior System Software Engineer - GPU MODS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---GPU-MODS_JR2026309) | 시스템SW·플랫폼SW | - | 5+ years' experience in a related hardware/software position | India, Pune | A |
| 64 | [Senior System Software Engineer - GPU SW](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---GPU-SW_JR2026393-1) | 시스템SW·플랫폼SW | - | 8+ years in systems software | US, CA, Santa Clara | A |
| 65 | [Senior System Software Engineer – Data Center GPU Compute Diagnostics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-NC-Durham/System-Software-Engineer---Data-Center-GPU-Compute-Diagnostics_JR2031159) | 시스템SW·플랫폼SW | - | 5+ years of experience in embedded software | US, NC, Durham | A |
| 66 | [Senior System Software Engineer, Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer--Autonomous-Vehicles_JR2028549) | 시스템SW·플랫폼SW | - | 5+ years of work related experience in software development related to embedde | Korea, Seoul | A |
| 67 | [Senior System Software Engineer, CPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-System-Software-Engineer--CPU_JR2025929) | 시스템SW·플랫폼SW | - | 5+ years of industry related experience | China, Shenzhen (+ China, Shanghai) | A |
| 68 | [Senior System Software Engineer, DRIVE OS - Linux and QNX](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--DRIVE-OS---Linux-and-QNX_JR2011677) | 시스템SW·플랫폼SW | - | 10+ years of overall experience and preferably with 4+ years of automotive indu | India, Bengaluru | A |
| 69 | [Senior System Software Engineer, GPU Server](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--GPU-Server_JR2026838) | 시스템SW·플랫폼SW | - | 8+ years experience in a related hardware/software position | US, CA, Santa Clara (+ US, OR, Hillsboro) | A |
| 70 | [Senior Systems Software Engineer – GPU Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer---GPU-Software_JR2020271) | 시스템SW·플랫폼SW | - | 5+ years of relevant software development experience | US, CA, Santa Clara | A |
| 71 | [Senior Technical Support Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-Technical-Support-Engineer_JR2030092-1) | 시스템SW·플랫폼SW | - | 7+ years of hands-on experience providing technical support and troubleshootin | Korea, Seoul | A |
| 72 | [Software Linux Engineer - Installation and Packaging](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Linux-Engineer---Installation-and-Packaging_JR2020906) | 시스템SW·플랫폼SW | - | 4+ years of software development experience | US, CA, Santa Clara (+ US, MA, Westford; US, MO, St. Louis; US, CO, Boulder; US, NY, New York) | A |
| 73 | [System Software Architecture Researcher - PhD Program](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Denmark-Roskilde/System-Software-Architecture-Researcher---PhD-Program_JR2022429) | 시스템SW·플랫폼SW | - | Intern (student) | Denmark, Roskilde | A |
| 74 | [System Software Engineer – GPU and SOC (2027 RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineer---GPU-and-SOC--2027-RDSS-Intern-_JR2023628) | 시스템SW·플랫폼SW | - | Intern (student) | Taiwan, Taipei | A |
| 75 | [System Software Engineering Intern, GPU and SOC - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineering-Intern--GPU-and-SOC---Summer-2027_JR2026406) | 시스템SW·플랫폼SW | - | Currently pursuing a BS, MS, or PhD in Computer Engineering, Computer Science, Electrical Engineering, or a related fiel | Taiwan, Taipei | A |
| 76 | [Principal Architect, AI Inference Networking - NIXL and Dynamo](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Principal-Architect--AI-Inference-Networking---NIXL-and-Dynamo_JR2026235) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 12+ years building or optimizing large scale distributed systems: AI inference | China, Shanghai (+ China, Beijing) | A |
| 77 | [Principal Architect, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Architect--AI-Networking_JR2016101) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 15+ years in systems software and/or networking with deep expertise in high-per | US, CA, Santa Clara (+ US, TX, Austin; US, TX, Remote; US, CO, Remote; US, OR, Remote) | A |
| 78 | [Principal Systems Software Architect - NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Systems-Software-Architect---NVLink_JR2031217) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 15+ years in system software | US, CA, Santa Clara (+ US, MA, Westford) | A |
| 79 | [Senior GPU Networking Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Zurich/Senior-GPU-Networking-Architect_JR2015083) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 5+ years of hands-on CUDA programming | Switzerland, Zurich | A |
| 80 | [Senior HPC Support Engineer, InfiniBand - NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-HPC-Support-Engineer--InfiniBand---NVLink_JR2022632) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 5+ years in providing in-depth Customer Support and debugging experience focus | US, MA, Westford (+ US, NC, Durham; US, WA, Redmond; US, CA, Santa Clara; US, NY, New York) | A |
| 81 | [Senior RDMA and Networking Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-RDMA-and-Networking-Architect_JR2024292) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 10 years of proven experience in networking protocols | Israel, Yokneam (+ Israel, Tel Aviv) | S |
| 82 | [Senior Security Lead, DOCA](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Security-Lead--DOCA_JR2030555) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 12+ years in software | Israel, Yokneam | A |
| 83 | [Senior Software Architect, AI Systems and Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Architect--AI-Networking_JR2008501) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 12+ years in systems software and/or networking with demonstrated ownership of | US, CA, Santa Clara (+ US, TX, Austin; US, CA, Remote) | A |
| 84 | [Senior Software Architect, GPU Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Architect--GPU-Networking_JR2023535) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 5+ years of relevant software development experience in Linux environments | Israel, Tel Aviv (+ Israel, Raanana; Israel, Yokneam) | A |
| 85 | [Senior Software Engineer - RDMA and Doca](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer---RDMA-and-Doca_JR2023358-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 5+ years of practical experience | China, Shanghai (+ China, Beijing) | S |
| 86 | [Senior Software Engineer, DOCA](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--DOCA_JR2028819) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 8+ years of systems software development experience in C/C++ on Linux | Israel, Yokneam (+ Israel, Raanana; Israel, Tel Aviv) | A |
| 87 | [Senior Software Engineer, DOCA HBN](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--DOCA-HBN_JR2028676) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | minimum of 5+ years of software development experience in areas such as data forwarding | Israel, Tel Aviv | A |
| 88 | [Senior Software Engineer, DOCA SDK](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Engineer--DOCA-SDK_JR2021322) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 8+ years of experience developing in C/C++ | Israel, Raanana (+ Israel, Yokneam) | A |
| 89 | [Senior System Software Architect, AI and GPU Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-System-Software-Architect--AI-and-GPU-Networking_JR2029853) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 5+ years of industry experience | Israel, Tel Aviv (+ Israel, Yokneam) | A |
| 90 | [System Software Architect, AI and GPU Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Beijing/System-Software-Architect--AI-and-GPU-Networking_JR2013092) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 5+ years of industry experience | China, Beijing (+ China, Shanghai) | A |
| 91 | [Developer Technology Engineer - Simulation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Developer-Technology-Engineer---HPC_JR2020295) | 런타임·SDK·연산커널 | - | 3+ years of relevant work | Korea, Seoul | B |
| 92 | [Inference Performance Engineer, Agent Driven Inference Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Inference-Performance-Engineer--AI-Inference-Configuration-Optimization_JR2021689) | 런타임·SDK·연산커널 | - | 3+ years of relevant engineering experience | US, CA, Santa Clara (+ US, CA, Remote) | B |
| 93 | [SWQA Test Development Intern, GPU Communications Libraries - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/SWQA-Test-Development-Intern--GPU-Communications-Libraries---2027_JR2023690) | 런타임·SDK·연산커널 | - | Currently pursuing a MS or higher degree in CS/EE/CE | China, Shanghai | B |
| 94 | [Senior AI-Native Systems Software Engineer, TensorRT](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-AI-Native-Systems-Software-Engineer--TensorRT_JR2016396) | 런타임·SDK·연산커널 | - | 4+ years of relevant software development experience | US, CA, Santa Clara | B |
| 95 | [Senior Inference Engineer, GPU Kernel Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Inference-Engineer--GPU-Kernel-Optimization_JR2021962) | 런타임·SDK·연산커널 | - | 6+ years of relevant industry experience | US, CA, Santa Clara (+ US, TX, Austin; US, NY, New York; US, WA, Seattle) | B |
| 96 | [Senior Software Engineer - CUDA and Unified Memory](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---CUDA-and-Unified-Memory_JR2014177) | 런타임·SDK·연산커널 | - | Minimum of 10+ years of related development experience | US, CA, Santa Clara (+ US, TX, Austin) | B |
| 97 | [Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--CUDA-UMD---Graphs-and-GPU-Sharing_JR2014056) | 런타임·SDK·연산커널 | - | 10 years of related development experience | US, CA, Santa Clara | B |
| 98 | [Senior System Software Engineer - CUDA Chips](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---CUDA-Chips_JR2013322) | 런타임·SDK·연산커널 | - | 5+ years of relevant systems software development experience | US, CA, Santa Clara | B |
| 99 | [Senior System Software Engineer - Dynamo-Triton Inference Server](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Dynamo-Triton-Inference-Server_JR2025165) | 런타임·SDK·연산커널 | - | 12+ years of professional experience working on deep learning software | US, CA, Santa Clara (+ US, CA, Remote; US, WA, Remote) | B |
| 100 | [Senior System Software Engineer – Accelerated Microservices and Libraries](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---Accelerated-Microservices-and-Libraries_JR2029168) | 런타임·SDK·연산커널 | - | 8+ years of overall experience in software development | India, Pune (+ India, Bengaluru) | B |
| 101 | [Senior System Software Engineer, Agentic Inference - Dynamo](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Inference---Dynamo_JR2021665-1) | 런타임·SDK·연산커널 | - | 10+ years in Computer Science | US, CA, Santa Clara (+ US, Remote) | B |
| 102 | [Senior System Software Engineer, Agentic Kernel Development](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Kernel-Development_JR2025621) | 런타임·SDK·연산커널 | - | 8+ years of software engineering experience | US, CA, Santa Clara | B |
| 103 | [Software Engineering Intern, AI Inference Systems - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Software-Engineering-Intern--AI-Inference-Systems---Summer-2027_JR2030447) | 런타임·SDK·연산커널 | - | Currently pursuing a Bachelor’s, Master’s, or PhD in Computer Science, Computer Engineering, Software Engineering, or a  | Canada, Toronto (+ Canada, Remote) | B |
| 104 | [Senior Applied Research Engineer - Accelerator Programming Model and Compiler](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Applied-Research-Engineer---Accelerator-Programming-Model-and-Compiler_JR2022416) | ML 컴파일러 | - | 10+ years of experience building high-performance | India, Bengaluru |  |
| 105 | [Senior Compiler Engineer – GPU Compute](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---GPU-Compute_JR2023068) | ML 컴파일러 | - | 5+ years of relevant work or research experience in compiler development | US, CA, Santa Clara (+ US, TX, Austin; US, WA, Redmond) |  |
| 106 | [Senior Compiler Engineer – Rust GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---Rust-GPU_JR2021852) | ML 컴파일러 | - | 5+ years of relevant work or research experience in compiler development | US, CA, Santa Clara (+ US, TX, Austin; US, TX, Remote; US, WA, Remote; US, CA, Remote; US, WA, Seattle) |  |
| 107 | [Senior GPU Compiler Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-Compiler-Development-Engineer_JR2026886) | ML 컴파일러 | - | 8+ years of experience in low-level system SW development and a minimum of 6 y | India, Bengaluru (+ India, Pune) |  |
| 108 | [Senior GPU Compiler Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-GPU-Compiler-Engineer_JR2027978) | ML 컴파일러 | - | 4+ years of compiler code generation experience | US, TX, Austin (+ US, TX, Remote; US, OR, Remote; US, CA, Remote; US, WA, Redmond; US, CA, Santa Clara) |  |
| 109 | [Senior Performance Compiler Engineer - Triton](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Redmond/Senior-Performance-Compiler-Engineer---Triton_JR2017806-1) | ML 컴파일러 | - | 8+ years of relevant industry experience in software development | US, WA, Redmond (+ US, TX, Remote; US, WA, Remote; US, CA, Remote; US, CA, Santa Clara; US, WA, Seattle) |  |
| 110 | [Senior Software Engineer, GPU Code Generation for Machine Learning Inference](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--GPU-Code-Generation-for-Machine-Learning-Inference_JR2028415) | ML 컴파일러 | - | 4+ years of relevant software development experience | US, CA, Santa Clara (+ US, CA, Remote) |  |
| 111 | [AI Research Scientist](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/AI-Research-Scientist_JR2028318) | ML 시스템 성능·인프라 | - | At least 4 years of relevant research experience | Korea, Seoul | B |
| 112 | [PhD Researcher Intern, World Foundation Models](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/PhD-Researcher-Intern--World-Foundation-Models_JR2028487) | ML 시스템 성능·인프라 | - | Currently pursuing a PhD in Computer Science, Computer Graphics, Computer Engineering, Robotics, or a closely related fi | Korea, Seoul | B |
| 113 | [Platform Performance Architect, GeForce Now](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Platform-Performance-Architect--GeForce-Now_JR2015003-1) | ML 시스템 성능·인프라 | - | at least 14+ years of related industry experience | US, CA, Santa Clara (+ US, CA, Remote) | B |
| 114 | [Senior Deep Learning Framework Communications Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Framework-Communications-Engineer_JR2011908) | ML 시스템 성능·인프라 | - | 명시 없음 | US, CA, Santa Clara (+ US, MA, Westford; US, TX, Austin; US, Remote; US, NC, Durham) | B |
| 115 | [Senior Performance Research and Analysis Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Research-and-Analysis-Engineer_JR2028611) | ML 시스템 성능·인프라 | - | 5+ years of experience in low-level networking | Israel, Yokneam (+ Israel, Raanana; Israel, Tel Aviv) | B |
| 116 | [Senior System Software Engineer - GPU Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Performance-Engineer_JR1997214) | ML 시스템 성능·인프라 | - | 명시 없음 | US, CA, Santa Clara (+ US, Remote) | B |
| 117 | [Senior System Software Engineer, Deep Learning Accelerator ](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--Deep-Learning-Accelerator-_JR2014631) | ML 시스템 성능·인프라 | - | 12+ years of experience developing and leading complex low-level or system soft | India, Bengaluru | B |
| 118 | [Senior System Software Engineer, GPU Performance Profiling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-System-Software-Engineer--GPU-Performance-Profiling_JR2013302) | ML 시스템 성능·인프라 | - | 5+ years of software development experience | US, TX, Austin (+ US, CA, Santa Clara) | B |
| 119 | [Senior System Software Engineer, Platform and Performance - GeForce Now](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Platform-and-Performance---GeForce-Now_JR2022872) | ML 시스템 성능·인프라 | - | 12+ years of experience in system software engineering for platform performance | US, CA, Santa Clara | B |
| 120 | [Senior Systems Software Engineer - GPU Performance at Scale](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Performance-Engineer_JR1996987) | ML 시스템 성능·인프라 | - | 8+ years of applicable experience | US, CA, Santa Clara (+ US, NC, Remote; US, TX, Remote; US, Remote; US, CA, Remote) | B |
| 121 | [Solutions Architect - AI Factory](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Factory_JR2020985) | ML 시스템 성능·인프라 | - | Minimum of 7 years of hands-on experience designing | Korea, Seoul | B |
| 122 | [Solutions Architect - AI Technology Center for Physical AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Technology-Center-for-Physical-AI_JR2018374) | ML 시스템 성능·인프라 | - | 5+ years of hands-on experience | Korea, Seoul | B |
| 123 | [Solutions Architect, Pre-training and Post-training](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect--Post-Training_JR2010147) | ML 시스템 성능·인프라 | - | 5+ years of hands-on experience in full AI model lifecycle | Korea, Seoul | B |
| 124 | [Hardware Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Hardware-Test-Engineer_JR2031020) | 실리콘/시스템 검증·테스트 | - | At least 3+ years of Extensive Test development | India, Bengaluru | B |
| 125 | [Hardware Design Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Design-Validation-Engineer_JR2029438) | 실리콘/시스템 검증·테스트 | - | 2+ years of hands-on board or system hardware validation | US, CA, Santa Clara | B |
| 126 | [GPU Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/GPU-System-Architect_JR2019269) | 칩·시스템 아키텍처 | - | 2+ years or more of relevant experience in system design and/or ASIC/SoC archi | India, Bengaluru |  |
| 127 | [Senior Software and System Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-and-System-Architect_JR2022247) | 칩·시스템 아키텍처 | - | 9+ years of experience in networking | Israel, Yokneam (+ Israel, Beer Sheva; Israel, Tel Aviv; Israel, Raanana) |  |
| 128 | [SoC Product Architect, Memory Ecosystem](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/SoC-Product-Architect--Memory-Ecosystem_JR2019756) | 칩·시스템 아키텍처 | - | 18+ years of experience in DRAM / memory subsystem architecture | US, CA, Santa Clara |  |
| 129 | [Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Architect_JR2022248) | 칩·시스템 아키텍처 | - | 1+ years of relevant experience | Israel, Yokneam (+ Israel, Tel Aviv) |  |
| 130 | [ASIC Design Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/ASIC-Design-Engineer---Hardware_JR2019840) | RTL·IP 설계 | - | 2+ years of relevant industry experience and strong coding skills in Perl/Pyth | US, TX, Austin |  |
| 131 | [Senior ASIC Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer_JR2014886) | RTL·IP 설계 | - | 5+ years of relevant / meaningful work experience | US, CA, Santa Clara |  |
| 132 | [Senior Digital Design Engineer - High-Speed I/O and Photonics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Digital-Design-Engineer---High-Speed-I-O-and-Photonics_JR2018150) | RTL·IP 설계 | - | 5+ years of experience in high-speed digital design | US, CA, Santa Clara |  |
| 133 | [PCIe IP Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/PCIe-IP-Verification-Engineer_JR2019919-1) | 설계 검증(DV) | - | 2+ years of relevant experience | India, Bengaluru |  |
| 134 | [Senior Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR2015245) | 설계 검증(DV) | - | 5+ years of relevant experience | India, Bengaluru |  |
| 135 | [Verification Engineer - PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---PCIE_JR2023400) | 설계 검증(DV) | - | 2+ years of relevant experience | India, Bengaluru |  |
| 136 | [Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer--PCIE_JR2018537) | 설계 검증(DV) | - | 2+ years of relevant experience | India, Bengaluru |  |
| 137 | [Physical Design Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Power-Integrity-Engineer_JR2012889) | DFT·PD·아날로그/PHY | - | 3+ years of experience in power integrity engineering: Proven experience in po | Israel, Tel Aviv (+ Israel, Yokneam) |  |
| 138 | [Senior Signal and Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer_JR2023494) | DFT·PD·아날로그/PHY | - | 4 years of experience as a SI/PI engineer | US, CA, Santa Clara |  |
| 139 | [Senior Signal and Power Integrity Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer---Hardware_JR2027748) | DFT·PD·아날로그/PHY | - | 3+ years of industry experience | US, CA, Santa Clara |  |
| 140 | [Hardware Systems Application Engineer - CSP](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Systems-Application-Engineer---CSP_JR2013593) | 보드·서버 HW·SI/PI | - | 5+ years of proven experience in system-level design and integration of server | US, CA, Santa Clara |  |
| 141 | [Senior Board Design Engineer, Electro Optical](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Board-Design-Engineer--Electro-Optical_JR2022715) | 보드·서버 HW·SI/PI | - | 10+ years experience with electro-optical and High-Speed Board Design | Israel, Yokneam |  |
| 142 | [Senior Board Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Board-Test-Engineer_JR2017923) | 보드·서버 HW·SI/PI | - | 5+ years of experience with post-silicon validation experience in Board or Sys | Taiwan, Taipei |  |
| 143 | [Director, Software Engineering - Nvlink and Infinband](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Director--Software-Engineering---Nvlink-and-Infinband_JR2028590) | 엔지니어링 매니저 | - | 15+ years of overall experience | Israel, Yokneam |  |
| 144 | [Manager, Linux GPU System Software Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Linux-GPU-System-Software-Engineering_JR2028173) | 엔지니어링 매니저 | - | 3+ years of meaningful software engineering management experience leading larg | US, CA, Santa Clara |  |
| 145 | [Manager, Software Verification](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Software-Verification_JR2029804) | 엔지니어링 매니저 | - | 2+ years as a team lead | Israel, Yokneam |  |
| 146 | [Manager, Systems Software Engineering - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Systems-Software-Engineering---GPU_JR2028913) | 엔지니어링 매니저 | - | at least 3+ years of management experience | US, CA, Santa Clara (+ US, CA, Remote) |  |
| 147 | [Senior Manager, GPU Compute System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--GPU-Compute-System-Software_JR2030180) | 엔지니어링 매니저 | - | 5+ years managing engineering teams | US, CA, Santa Clara (+ US, TX, Austin) |  |
| 148 | [Senior Manager, Storage Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Engineering_JR2024280) | 엔지니어링 매니저 | - | 12+ years of overall experience in large-scale storage architecture | US, CA, Santa Clara | S |
| 149 | [Senior Manager, Storage Production Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Production-Engineering_JR2021663) | 엔지니어링 매니저 | - | 6+ years of people management or technical leadership experience with storage | US, CA, Santa Clara (+ US, CA, Remote) | S |
| 150 | [Systems Software Manager, Display Driver](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Software-Manager--Display-Driver_JR2024205) | 엔지니어링 매니저 | - | 6+ years of experience in developing system software or equivalent | US, CA, Santa Clara | S |

관심매칭: S = 커널/드라이버/PCIe·NVMe/가상화/부트·스토리지 축과 직접 일치, A = 펌웨어·시스템SW·인터커넥트로 인접, B = 검증·런타임·성능 인프라로 진입 가능. 자동 규칙이며 기준은 [[README]] §4.

## 3. 포지션별 JD 원문

### 3.1 Distinguished Engineer, Storage – AI Cloud

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Distinguished Engineer, Storage – AI Cloud |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | minimum of 18+ years of practical engineering experience in storage technology is needed |
| 고용형태 | Full time |
| 게시일 | 2026-12-07 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Storage---AI-Cloud_JR2018037 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Storage---AI-Cloud_JR2018037 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

AI Cloud Data Storage

NVIDIA DGXC Storage org handles some of the fastest training and inference tasks. Every GPU cycle depends on a storage platform built to keep tens of thousands of accelerators continuously busy. It maintains exabytes of data securely and powers the largest AI workloads worldwide across cloud, neocloud, and on-prem setups. With the growth of accelerated computing, storage is essential. It can make the difference between effective GPU use and wasted potential and between launching a frontier model on time or missing the deadline by months. We seek a Distinguished Engineer to lead NVIDIA's storage strategy for AI Cloud across the Neocloud Provider (NCP) and Cloud Service Provider (CSP) ecosystem. You will direct the architecture of high-performance parallel file systems, object stores, and block storage at exabyte scale. You will stay hands-on, collaborating with engineers, SREs, partners, and storage vendors. You will apply NVIDIA's AI tools to increase your productivity and that of those you impact. This is a distinctive prospect to establish the storage framework of the AI era at the company that introduced accelerated computing.

**What you'll be doing:**

- Lead the multi-year technical plan for AI Cloud Storage expansion across NCPs — determine the reference architecture, capabilities, performance and durability SLOs, qualification methodology, and roadmap for the high-performance file, object, and block storage that each NCP must offer to qualify for NVIDIA GPU allocation.
- Serve as the chief storage architect with deep hands-on involvement. Lead key reviews of storage builds and investigate root causes of complex production problems. Develop prototype reference implementations to minimize risks in new initiatives. Make final technical decisions on NCP storage deliveries using measurable SLOs. Apply AI tools heavily to amplify your technical influence throughout the program.
- Define the standard for "production-ready" in NCP storage, including durability and availability SLOs measured in 9s. Ensure sustained efficiency per TiB, observability, blast-radius containment, and reduced operational toil. Influence GPU delivery gating by requiring AI Cloud to accept GPU capacity only after verifying storage-focused ancillary services.
- Develop and guide the architectural direction by working closely with collaborators in training, inference, and accelerated-computing product lines. Coordinate with site-reliability, operations, networking, and security colleagues. Work together with external cloud providers, neocloud operators, and storage vendors to align on a common architecture.
- Develop the open-source path forward for AI storage. Establish and guide an open-source strategy that broadens the AI storage ecosystem. Advocate for a GitHub-first, security-first stance. Engage deeply with upstream open-source communities. Formalize the APIs, SDKs, and protocols allowing partners and the industry to build, integrate, and create with NVIDIA at the AI storage level.
- Lead an engineering culture centered on AI tools. Regularly use modern AI coding and agentic tools in your daily tasks. Show what 10× engineering means at NVIDIA. Distribute patterns, prompts, and evaluation harnesses across the storage organization.
- Partner with peer Distinguished and Principal storage architects across the organization to tackle the most difficult, long-term technical challenges. Make automation the only acceptable solution for infrastructure management tasks like live software upgrades, node and drive replacements, capacity rebalancing, cross-DC data movement, and dataset lifecycle. Establish root-cause analysis and corrective action rigor on every major incident. Design the storage layer for workloads spanning the next several GPU generations, including disaggregated inference with storage-backed KV caching, large-scale write-once-read-many inference patterns, exabyte regional object stores, and cross-DC dataset versioning and copy management.
- Mentor and develop senior, principal, and distinguished engineers across the storage organization and nearby business units. Raise the technical bar broadly. Represent NVIDIA externally in standards bodies, open-source communities, customer briefings, and industry forums (FAST, SC, OCP, SNIA, Linux Storage Summit).

**What we need to see:**

- BS, MS, or PhD in Computer Science, Electrical Engineering, or a related field — or equivalent experience.
- A minimum of 18+ years of practical engineering experience in storage technology is needed. This involves extensive involvement with a high-performance parallel file system like Lustre, GPFS / Spectrum Scale, WEKA, VAST, BeeGFS, DAOS, or its equivalent, handling data at multi-petabyte scale. Candidates must also have wide-ranging expertise in object storage (S3 / Swift-class) and block storage (NVMe-oF, NVMesh-class, iSCSI).
- A track record of crafting and managing storage platforms at exabyte scale for performance-critical workloads — AI training, HPC, video, or hyperscale data lakes — including direct responsibility for durability, availability, and performance SLOs measured in 9s.
- Demonstrated ability to set technical strategy across business units and partner organizations. You have driven multi-year storage architectures adopted by multiple teams, vendors, or customers. You can point to measurable outcomes such as GPU utility lift, $/PB reduction, incidents eliminated, and time-to-bring-up compressed.
- You are 100% hands-on in engineering. You write and review production code yourself. When a bug requires it, you read Lustre, NFS, kernel, NVMe-oF, or SPDK source code. You also run scale tests or recovery drills personally instead of delegating.
- Strong proficiency in at least one systems language (C, C++, Rust, or Go) and proficiency in Python; comfortable in the Linux kernel storage and networking stacks (block layer, RDMA / RoCE / InfiniBand, NVMe, page cache, VFS, multipath).
- Frequent daily use of advanced AI coding and autonomous tools, including specific examples showing how you accelerated building, coding, debugging, validation, and operations. Also, share your perspective on future trends.
- Excellent written and verbal communication. You can write a one-pager that aligns a VP. You can also write a six-pager that aligns an entire org. You can explain a deep technical trade-off to an SRE, a vendor CTO, and an internal customer in the same week.
- Comfort operating in a 24/7 production environment where storage incidents directly impact GPU revenue, with a security-first approach baked into every build.

**Ways to stand out from the crowd:**

- Proven background in designing or managing storage solutions for AI training or inference at 10k+ GPU scale, demonstrating clear improvements in GPU utilization or reducing I/O bottlenecks.
- Open-source contributions or maintainership in Lustre, NFS, SPDK, NVMe / NVMe-oF, CSI, Ceph, MinIO, RocksDB, or related projects.
- Built or led a disaggregated-inference or Inference-Time-Compute storage architecture — KV caching to fast in-cluster or GPU-adjacent storage, WORM at scale, storage-aware scheduling, or database-integrated inference.
- Public technical contributions — patents, peer-reviewed papers (FAST, SOSP, NSDI, OSDI, ATC), keynote talks, or RFCs — that demonstrate expertise and leadership in storage for AI infrastructure.

NVIDIA led the way in accelerated computing. Today, our AI infrastructure drives global intelligence, changing industries worldwide. The AI Cloud Storage group forms the base that maintains the world's largest GPU fleet's productivity. Every model trained, every inference served, and every checkpoint saved passes through systems we develop, construct, and manage.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 360,000 USD – 650,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 11, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.2 GPU PCIe and Boot Architect - New College Grad 2027

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | GPU PCIe and Boot Architect - New College Grad 2027 |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin) |
| 경력 요건 | New College Grad |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/GPU-PCIe-and-Boot-Architect---New-College-Grad-2027_JR2026276 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/GPU-PCIe-and-Boot-Architect---New-College-Grad-2027_JR2026276 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Our work at NVIDIA is dedicated towards a computing model focused on visual and AI computing. For two decades, NVIDIA has pioneered visual computing, the art and science of computer graphics, with our invention of the GPU. The GPU has also shown to be spectacularly effective at solving some of the most complex problems in computer science. Today, NVIDIA’s GPU simulates human intelligence, running deep learning algorithms and acting as the brain of computers, robots and self-driving cars that can perceive and understand the world. We are looking to grow our company and teams with the smartest people in the world and there has never been a more exciting time to join our team! 

We are looking for a GPU PCIe and Boot Architect to design the architecture and infrastructure for boot, PCIe/CXL enumeration, and capability discovery.

**What you’ll be doing:**

- As a member of the architecture team, you will be responsible for understanding how the GPU sub-system modules interoperate and interact with overall system
- You will architect and plan features in concert with software, hardware, and verification teams across the globe to implement the next iteration of GPUs
- Create functional and performance models, often in C++, along with test plans to validate the features you design
- Actively support post-silicon validation activities

**What we need to see:**

- Pursuing or recently completed a BS or MS in Computer Architecture, Computer Science, or Electrical Engineering (or related degree) or equivalent experience
- Coursework in Computer Architecture, Operation systems, and/or system architecture
- Experience with HW/SW interactions
- Experience building software models, diagnostic tests, and/or directed function and performance tests.
- Strong Proficiency in C++ (previous project or internship experience is preferred)

**Ways to stand out from the crowd:**

- Knowledge of Advanced interconnects (PCIe, AXI, nvlink, or similar)
- Experience with scripting languages such as Perl
- Understanding of modern security constructs and/or encryption
- Knowledge of RiscV architecture and microcode development

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people in the world working for us. Are you creative and autonomous? Do you love the challenge of creating the highest performance chips in the industry? If so, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
108,750 USD – 214,500 USD for Level 1; and 120,000 USD – 247,000 USD for Level 2.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.3 High-Performance Storage Architect, NVIS

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | High-Performance Storage Architect, NVIS |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Remote (+ US, IL, Remote; US, CO, Remote) |
| 경력 요건 | 5+ years of experience providing in-depth support |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/High-Performance-Storage-Architect--NVIS_JR2024081 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Remote/High-Performance-Storage-Architect--NVIS_JR2024081 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

NVIDIA is seeking a High-Performance Storage Architect to join our Infrastructure Specialists team in Santa Clara, CA. Here, you'll be at the forefront of innovation, contributing to the development of the largest and fastest AI Factories in the world. This role offers an outstanding opportunity to work with modern technologies and interact with academic, commercial, and government groups globally. You'll be part of a dynamic, customer-focused team that thrives on flawless execution and remarkable collaboration!

**What you'll be doing:**

- Deploying, managing, and validating High-Performance Storage infrastructure within AI Factory Linux-based environments.
- Acting as the domain expert during customer planning calls through implementation phases.
- Crafting and handing over documentation and performing knowledge transfers to support customers.
- Providing feedback to internal teams by opening bugs, documenting workarounds, and suggesting improvements.

**What we need to see:**

- 5+ years of experience providing in-depth support, deployment, and validation services for hardware and software-based storage products.
- Solid understanding and experience with storage concepts and technologies, including SDS, NFS, S3, NVMeoF, Lustre, GPFS, and RMDA (RoCEv2/InfiniBand).
- Familiarity with storage benchmarking tools such as FIO, IO500, IOR, HPL, NCCL tests, and MLPerf storage.
- Proficiency in Linux system administration, performance reporting/optimization/logging, and network-routing/advanced networking (tuning and monitoring).
- A four-year degree in Computer Science, Electrical or Computer Engineering, or equivalent experience.
- Scripting proficiency in Bash, Python, Ansible, etc.
- Outstanding interpersonal skills and the ability to deliver resolutions for customer issues as they arise.
- Strong organizational skills and ability to prioritize and multi-task with limited supervision.
- Willingness to travel to customer sites within the region up to 20% of the time.

**Ways to stand out from the crowd:**

- Experience with parallel and distributed filesystem products (Ceph, Weka.io, Vast, DDN, etc.).
- Expertise in optimizing storage performance for AI training, checkpointing, inference, or large-scale data pipelines.
- Proven foundation in networking: Spectrum-X Ethernet, InfiniBand, NVLink Switch fab.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
123,750 USD – 234,000 USD for Level 3; and 150,000 USD – 286,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.4 PCIe Design Verification Intern - Summer 2027

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | PCIe Design Verification Intern - Summer 2027 |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, TX, Austin |
| 경력 요건 | Intern (student) |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/PCIe-Design-Verification-Intern---Summer-2027_JR2026708 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-TX-Austin/PCIe-Design-Verification-Intern---Summer-2027_JR2026708 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Today, NVIDIA is tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, encouraging environment where everyone is inspired to do their best work. Come join the team and see how we can make a lasting impact on the world. 

We are seeking to hire a PCIe Design Verification Intern in a six month role, working from May 2027 - December 2027.

In this role you will work in an SV/UVM test-bench, verifying PCIe and CXL hardware functionality and performance. Responsibilities may include enablement of new features (coding and debug), coding of coverage or checkers, simulation performance measuring/analysis/improvement, or automation of engineering processes and tools.

**What you’ll be doing:**

- Develop directed or random diagnostics to validate the processor Instruction Set Architecture (ISA), reference models, C simulation models, RTL models, HW emulators and real hardware.
- Write and review validation test plans.
- Debug of diagnostics on various platforms
- Collaborate with a worldwide team of engineers on planning, development, and deployment.

**What we need to see:**

- Pursuing a BS or MS in Computer Science, Computer Engineering, Electrical Engineering or related degree.
- Exposure to computer architecture, ASIC design,or verification methodology is required.
- Familiarity withObject Oriented programing and/or SystemVerilog
- Previous scripting experience in Python or Perl.

**Ways to stand out from the crowd:**

- Passionate about solving problems
- You're experienced with directed and random functional testing including writing test plans
- Familiar with automation of build, test, and other engineering processes
- Experience with hardware simulation and waveform debug tools

NVIDIA is widely considered one of the technology world’s most desirable employers. We employ some of the most forward-thinking and talented people in the world. Are you passionate about joining our life work to amplify human imagination and intelligence? If you are creative, collaborative, and have a real passion for design methodology and automation, we want to hear from you!

Our internship hourly rates are a standard pay based on the position, your location, year in school, degree, and experience. The expected hourly rate for this position is 20 USD – 71 USD.

You will also be eligible for Intern [benefits](https://www.nvidia.com/en-us/benefits/interns/). ​

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.5 PCIe Post-Silicon Validation Engineer - New College Grad 2027

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | PCIe Post-Silicon Validation Engineer - New College Grad 2027 |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | New College Grad |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PCIe-Post-Silicon-Validation-Engineer---New-College-Grad-2027_JR2029108 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PCIe-Post-Silicon-Validation-Engineer---New-College-Grad-2027_JR2029108 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Today, NVIDIA is tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, encouraging environment where everyone is inspired to do their best work. Come join the team and see how we can make a lasting impact on the world. 

We are looking for a PCIe Post-Silicon Validation Engineer - New College Grad to join our team!

**What you'll be doing:**

- You'll implement the design the industry’s leading processor for deep learning, gaming, and dedication computing.
- Responsible for validation of features on Silicon using hands-on lab equipment like logic analyzers etc.
- Responsible for understanding the design and implementation, define the validation scope, develop the post-silicon verification infrastructure (Testplans, Tests, Scripts to analyze data), implement test/coverage plans and validate correctness of the design.
- You will be working multi-functionally with ASIC, SW and System teams to accomplish your tasks.

**What we need to see:**

- Pursuing or recently completed a BS or MS in EE, ECE, CS or related field, or equivalent experience.
- Exposure to design and verification tools (VCS or equivalent simulation tools, debug tools like Debussy, GDB).
- Experience with bus protocol (e.g. PCI Express, SATA, USB) or interconnect verification
- Familiarity with lab equipment, oscilloscopes and logic analyzers is helpful.
- Proficiency in Python and/or Perl.
- Strong debugging and analytical skills.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you! 

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
97,500 USD – 195,000 USD for Level 1; and 112,500 USD – 227,500 USD for Level 2.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.6 Principal Block and File Storage Software Engineer, Linux - DGX Cloud

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Block and File Storage Software Engineer, Linux - DGX Cloud |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 15+ years of experience as a senior developer |
| 고용형태 | Full time |
| 게시일 | 2026-12-11 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Block-File-Storage-Software-Engineer--Linux---DGX-Cloud_JR2024421 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Block-File-Storage-Software-Engineer--Linux---DGX-Cloud_JR2024421 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a 100% hands-on Storage Services Software engineer to join the block storage group. You will be a member of a team that builds the next-generation block storage capabilities and architects a proprietary distributed file system solution from its inception. You will work closely with a variety of teams and architects including the networking team, and external customers. You will take part in defining the software architecture and implementation of the most advanced storage services! Services that will need to meet extreme performance and scalability demands! We have crafted a team of extraordinary people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform of tomorrow.

At NVIDIA, we work, think and learn as a team. We thrive in a deeply strong environment, and we're passionate about a culture that demands innovation and the highest standards. The rewards are sweet and include collaborating with some of the smartest people in the industry, an aggressive compensation plan that rewards top performers, and the opportunity to work on products that transform the way people work and play.

**What you’ll be doing:**

- 100% hands-on coding role in C language, Kernel and Userspace
- Access advanced AI tools and a token budget for code development provided by NVIDIA, the world's AI factory leader.
- Research, design, implement and test, new and existing, distributed storage services and features of NVIDIA’s block and file storage solution, in both Host and  DPU environments.
- Acquire understanding of the algorithms, the technicalities and the interaction with other components across NVIDIA’s block and file storage ecosystem.
- Analyze and solve challenging bugs and customer cases in large scale production systems, identifying issues in our or inbox the kernel modules and often in other components. Drive new solutions based on any issues that arise

**What we need to see:**

- B.Sc., M.Sc.. in Computer Science, Electrical Engineering or related discipline (or equivalent experience).
- 15+ years of experience as a senior developer, preferably in the domains of storage, networking, and/or operating-systems
- Strong proficiency in C/C++ programming.
- Experience with Linux block subsystem, File system and IO stack, Experience with storage protocols and standards, especially NVMe Comprehension of large and complexed systems|
- Proven professional experience in designing and developing distributed systems; advantage for experience in block and/or file storage and/or networking systems.
- Ability to work autonomously, with a proactive mindset and perseverance to solve day to day challenges. Ability to quickly adapt to new technology and go deep into new areas
- Excellent communication skills and a collaborative mindset.
- Innovative approach, identifying opportunities to improve, accelerate, and reuse existing solutions.
- Knowledge of cloud computing concepts, including virtualization, scalability, and data management.

**Ways to Stand Out From the Crowd:**

- Linux Kernel coding experience
- Linux Kernel internals knowledge including memory management, scheduling, etc.
- Linux File system experience

NVIDIA has continuously reinvented itself over two decades. NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. This is our life’s work — to amplify human imagination and intelligence.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 15, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.7 Principal Engineer, CUDA UMD - GPU Kernel Scheduling

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Engineer, CUDA UMD - GPU Kernel Scheduling |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | Minimum of 15+ years of related development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Engineer--CUDA-UMD---Kernel-Scheduling_JR2014055 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Engineer--CUDA-UMD---Kernel-Scheduling_JR2014055 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. We're looking to grow our company, and form teams with the smartest people in the world. Join us at the forefront of technological advancement.

Are you a motivated system software engineer with a deep understanding of device drivers who has phenomenal C/C++ skills? If so, this role might be for you. We are looking for a seasoned software professional to work on the CUDA Driver, a core component of our platform for accelerating general purpose computation on the GPU. You will be an integral part of a team that delivers features and improvements to better realize the potential of NVIDIA hardware for a growing range of computational workloads, ranging from deep learning, scientific computation, data science and self-driving cars to video games and virtual reality.

**What you'll be doing:**

As a member of our team, you will use your design abilities, coding expertise, and creativity to deliver the best compute platform in the world. You will craft elegant solutions to exciting problems and shape the future direction of CUDA as you collaborate with your peers across NVIDIA.

- Evangelize, architect, and implement new features
- Coordinate and drive development efforts across multiple teams
- Help define forward-looking improvements to the CUDA APIs and programming model
- Extend important CUDA programming models  and functionality such as CUDA Graphs
- Explore ways to use Graphs to improve the scheduling of AI/ML workloads on our GPUS to be more efficient and faster.
- Write effective, maintainable, and well-tested code
- Develop code for multiple operating systems

**What we need to see:**

- BS or MS degree in Computer Science, Electrical Engineering​ or related field (or equivalent experience)
- Strong C and C++ programming skills
- Minimum of 15+ years of related development experience (multiple positions for varying experience levels open)
- Experience driving projects across multiple teams
- Experience working with large codebases
- Background with operating system interfaces for threads, process control, and virtual memory
- Experience writing and debugging multithreaded programs
- Good written communication as well as presentation skills

**Ways to stand out from the crowd:**

- Prior experience with parallel computing - preferably writing CUDA Programs or Libraries that use CUDA
- Understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Knowledge of memory coherence and consistency models
- Background with kernel mode development
- Experience with Linux Systems Software development as well as experience maintaining and extending programming models or higher-level language support for similar environments

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.8 Principal Storage Software Engineer - DGX Cloud

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Storage Software Engineer - DGX Cloud |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv |
| 경력 요건 | 15+ years of experience as a senior developer |
| 고용형태 | Full time |
| 게시일 | 2026-11-03 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Principal-Storage-Software-Engineer---DGX-Cloud_JR2019275 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Principal-Storage-Software-Engineer---DGX-Cloud_JR2019275 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a 100% hands-on Principal Storage Services Software engineer to join the block storage group. You will be a member of a team that builds the next generation block storage capabilities. You will work closely with a variety of teams and architects including the networking team, HW team and external customers. You will define the Software architecture and implementation of the most advanced storage services! Services that will need to meet extreme performance and scalability demands! We have crafted a team of extraordinary people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform of tomorrow. At NVIDIA, we work, think and learn as a team. We thrive in a deeply strong environment, and we're passionate about a culture that demands innovation and the highest standards. The rewards are sweet and include collaborating with some of the smartest people in the industry, an aggressive compensation plan that rewards top performers, and the opportunity to work on products that transform the way people work and play.

**What you’ll be doing:**

- 100% hands-on coding role in C language
- Access advanced AI tools and a token budget for code development provided by NVIDIA, the world's AI factory leader.
- Research, design, implement and test, new and existing, distributed storage services and features of NVIDIA’s block storage solution, in both Host and  DPU environments, in a large scale production system
- Acquire understanding of the algorithms, the technicalities and the interaction with the other components
- Analyze challenging bugs and customer cases, identifying issues in the cluster-manager and often in other components
- Drive new solutions based on any issues that arise

**What we need to see:**

- B.Sc. or  M.Sc. in Computer Science or related discipline (or equivalent experience).
- 15+ years of experience as a senior developer, preferably in a storage company.
- Experience with storage protocols and standards
- Comprehension of large and sophisticated systems.
- Shows strong potential to become a tech leader.

**Ways to Stand Out From the Crowd:**

- Independence.
- Strong communication skills.
- Ability to work with customers and partners

NVIDIA has continuously reinvented itself over two decades. NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. This is our life’s work — to amplify human imagination and intelligence. With highly competitive salaries and a comprehensive benefits package, NVIDIA is widely considered to be one of the technology world’s most desirable employers.

### 3.9 Principal System Software Engineer - CUDA Driver

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal System Software Engineer - CUDA Driver |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 15+ years of relevant systems software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---CUDA-Driver_JR2027584 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---CUDA-Driver_JR2027584 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are hiring senior engineers to work on the CUDA driver, a core component of our platform for accelerating general purpose computation on the GPU. Our team delivers features and improvements to better realize the potential of NVIDIA hardware for a growing range of computational workloads, ranging from deep learning, scientific computation, and self-driving cars to video games and virtual reality!

CUDA defines a unified programming model across a range of system configurations and hardware capabilities. To accomplish this, the CUDA driver interacts with GPU hardware, kernel mode drivers, switches and the operating system.

**What you'll be doing:**

As a member of our team, you will use your design abilities, coding expertise, and creativity to deliver the best Compute platform in the world. You will craft elegant solutions to exciting problems and craft the future direction of CUDA as you collaborate with your peers across NVIDIA.

- You will evangelize, architect, and implement new CUDA features
- You'll oversee and drive development efforts across multiple teams
- Collaborate with members of hardware architecture teams
- Help define forward-looking improvements to the CUDA APIs and programming model
- Design and maintain performance and precision modeling
- Write effective, maintainable, and well-tested code
- Develop code for multiple operating systems

**What we need to see:**

- Bachelor of Science or Master of Science degree in Computer Science, Electrical Engineering, or related field (or equivalent experience)
- 15+ years of relevant systems software development experience
- Strong C programming skills
- Experience designing, debugging, and maintaining complex software stacks
- Background with operating system interfaces for threads, process control, and virtual memory
- Experience with HW/SW co-design, perf. modeling using emulation/simulation, creating SW programming model exposures for HW features
- Expert interpersonal, verbal, and written communications skills with a capability to achieve objectives under tight deadlines
- Strong collaborative and interpersonal skills, specifically a proven ability to effectively guide and influence within a dynamic matrix environment

**Ways to stand out from the crowd:**

- You have an understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Designing and implementing drivers programming rich HW acceleration engines and software verification testplans.
- Knowledge of CPU, GPU architectures, memory coherence and consistency models
- Some background with kernel mode development
- Some familiarity with C++

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars. NVIDIA is looking for phenomenal people like you to help us accelerate the next wave of artificial intelligence. NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.10 Senior AI Storage Software Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior AI Storage Software Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Raanana (+ Israel, Tel Aviv; Israel, Yokneam) |
| 경력 요건 | 5+ years of experience in a storage company as senior developer or an architec |
| 고용형태 | Full time |
| 게시일 | 2026-08-04 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-AI-Storage-Software-Architect_JR1997866 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-AI-Storage-Software-Architect_JR1997866 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Storage Software Architect to join the architecture group. You will be part of a team that shapes the next generation of storage for AI: training, inferencing, KV cache, RAG and more. Utilizing the best from NVIDIA's network products, DPUs and NICs, working closely with hardware architects, SW architects and external customers, defines the programming interfaces, protocols and management. We have crafted a team of extraordinary people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform of tomorrow. At NVIDIA, we work, think and learn as a team. We thrive in a deeply strong environment and we're passionate about a culture that demands innovation and the highest standards. The rewards are sweet and include collaborating with some of the smartest people in the industry, an aggressive compensation plan that rewards top performers, and the opportunity to work on products that transform the way people work and play.

**What you’ll be doing:**

- Define how storage for AI clusters should look like
- Research and analyze AI storage workloads, POC ways to optimize them
- Design the storage SW stack for AI, APIs, and offloads
- Lead hands-on POCs
- Drive HW features to next generation of DPUs and NICs

**What we need to see:**

- B.Sc., M.Sc. or Ph.D. in Computer Science or related discipline
- 5+ years of experience in a storage company as senior developer or an architect
- Experience with AI applications, training and inference, KV cache, RAG, vLLM, NIMs, etc
- Ability to quickly adapt to new technology and go deep into new areas
- Can work independently
- Strong communication skills
- Able to work with customers and partners
- Drive new solutions based on any issues that arise

NVIDIA has continuously reinvented itself over two decades. NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. This is our life’s work — to amplify human imagination and intelligence.

With highly competitive salaries and a comprehensive benefits package, NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people in the world working for us and, due to extraordinary growth, our elite engineering teams are fast-growing fast. If you're a creative and autonomous manager with a sincere real passion for technology, we want to hear from you.

### 3.11 Senior Full-Stack Software Engineer, Storage Management Platform - DGX Cloud

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Full-Stack Software Engineer, Storage Management Platform - DGX Cloud |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, Remote) |
| 경력 요건 | 8+ years of experience in web development |
| 고용형태 | Full time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Kubernetes-and-Virtualization---DGX-Cloud_JR2007944 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Kubernetes-and-Virtualization---DGX-Cloud_JR2007944 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Senior Software Engineer to become part of our storage management plane team. The management plane is a web-based application crafted to provide our storage customers the capabilities to handle and supervise our distributed storage infrastructure. Our team is continually dedicated to acquiring and implementing ground breaking technologies to overcome obstacles and innovate solutions for improving our ability to handle large clusters of machines efficiently.

**What You Will Be Doing:**

- Maintain and develop Kubernetes operators and our Container Storage Interface (CSI) plugin.
- Develop a web-based solution that manages, operates and monitors our distributed storage.
- Work closely with other teams to define and implement new APIs.

**What We Need to See:**

- B.Sc., M.Sc. or Ph.D. in Computer Science, or related discipline, or equivalent experience.
- 8+ years of experience in web development (both client and server)
- Proven experience with Kubernetes (K8s), including developing or maintaining operators and/or CSI plugins.
- Experience scripting with Python, Bash or similar. Experience with nodejs is a must
- At least 5 years of experience working in a Linux OS environment
- You’re smart and a quick learner
- You do what it takes to get the job done
- Passionate about coding and big challenges

**Ways to stand out from the crowd:**

- NodeJS for the server side: dominant modules are async & express. Kafka, MongoDB, K8s
- JavaScript frameworks: React, jQuery, c3j
- HTML5, CSS3, Bootstrap and Websockets; Scripting (Python and Bash) as well as Git and Linux

NVIDIA has continuously reinvented itself over two decades. NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. This is our life’s work — to amplify human imagination and intelligence.

With highly competitive salaries and a comprehensive benefits package, NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people in the world working for us and, due to extraordinary growth, our elite engineering teams are fast-growing fast. If you're a creative and autonomous manager with a sincere real passion for technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 7, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.12 Senior GPU PCIe and Boot Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior GPU PCIe and Boot Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin) |
| 경력 요건 | 8+ years of experience crafting production code in C or C++ |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-PCIe-and-Boot-Architect_JR2008450 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-PCIe-and-Boot-Architect_JR2008450 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Senior GPU PCIe and Boot architect. NVIDIA is seeking outstanding engineers to design the architecture and infrastructure for boot, PCIe/CXL enumeration, and capability discovery. This position offers the opportunity to have a real impact in a dynamic, technology-focused company affecting product lines ranging from consumer graphics, self-driving cars, and artificial intelligence. We have crafted a team of extraordinary people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform for the future of computing!

**What you’ll be doing:**

- As a member of the architecture team, you will be responsible for understanding how the GPU sub-system modules interoperate and interact with overall system
- You will architect and plan features in concert with software, hardware, and verification teams across the globe to implement the next iteration of GPUs
- Create functional and performance models, often in C++, along with test plans to validate the features you design
- Actively support post-silicon validation activities
- Constantly learning and growing!

**What we need to see:**

- BS or MS in compute architecture, Computer Science, or Electrical Engineering (or related degree) or equivalent experience
- 8+ years of experience crafting production code in C or C++
- Course work or industry experience in Computer Architecture, Operation systems, and/or system architecture

**Ways to stand out from the crowd:**

- Knowledge of Advanced interconnects (PCIe, AXI, nvlink, or similar)
- Experience with scripting languages such as Perl
- Understanding of modern security constructs and/or encryption
- Knowledge of RiscV architecture and microcode development

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people in the world working for us. Are you creative and autonomous? Do you love the challenge of creating the highest performance chips in the industry? If so, we want to hear from you!

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 187,500 USD – 364,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.13 Senior HPC Architect, Storage Management at Scale

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior HPC Architect, Storage Management at Scale |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, NY, Remote; US, OR, Remote; US, WA, Remote; US, CA, Remote; US, MA, Remote) |
| 경력 요건 | 8+ years building and operating Linux HPC infrastructure |
| 고용형태 | Full time |
| 게시일 | 2026-12-04 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Architect--Storage-Management-at-Scale_JR2030470 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Architect--Storage-Management-at-Scale_JR2030470 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for a hands-on storage architect to build and run the parallel file systems behind our newest GPU clusters. You will own Lustre services from design through retirement, resolve difficult I/O problems, and build automation that keeps storage reliable as clusters and workloads grow.

**What you’ll be doing:**

- Evaluate, design, deploy and expand Lustre and other parallel file systems across GPU clusters, balancing metadata performance, bandwidth, capacity, availability and cost.
- Own upgrades, failover testing, recovery and data migrations, with validated procedures that protect data and limit disruption to users.
- Trace I/O bottlenecks across applications, Linux clients, LNet/RDMA, storage servers and media; drive fixes with vendors and upstream developers.
- Build repeatable IOR, mdtest and fio tests, then validate improvements against AI data loading, checkpointing and HPC workloads.
- Automate stateless provisioning, node images, configuration and change validation with Python, Bash, Ansible and CI; manage health checks, quotas, capacity and data lifecycle policies.
- Work with researchers and cluster teams on storage choices and I/O patterns; document designs, incident findings and operating procedures.

**What we need to see:**

- 8+ years building and operating Linux HPC infrastructure, including direct ownership of production parallel file systems across multiple clusters or thousands of clients.
- Deep Lustre administration: metadata and object storage services, striping, LNet, client/server compatibility, failover and recovery.
- Hands-on experience with another parallel or distributed file system, such as IBM Spectrum Scale/GPFS, Weka, VAST or Ceph.
- Evidence of isolating performance limits through controlled tests of client concurrency, metadata operations, networking and storage hardware.
- Strong Linux, Python/Bash and infrastructure automation skills, with working knowledge of InfiniBand, Ethernet and Slurm-based environments.
- BS, MS or PhD in Engineering, Mathematics, Physics or Computer Science, or equivalent experience.

**Ways to stand out from the crowd:**

- Experience with Lustre on ZFS, NVMe storage, GPUDirect Storage or tuning AI checkpoint and small-file workloads.
- Data migration, tiering or archival experience using Lustre HSM, Robinhood or comparable tools.
- Contributions to storage or cluster administration tools, upstream fixes, or technical talks that share lessons from production.

NVIDIA is considered one of the world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 8, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.14 Senior HPC Storage Engineer - EDA Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior HPC Storage Engineer - EDA Infrastructure |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, Remote) |
| 경력 요건 | 8+ years of experience with large-scale NFS and networked storage systems in L |
| 고용형태 | Full time |
| 게시일 | 2026-12-06 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Storage-Engineer_JR2014997 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Storage-Engineer_JR2014997 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

As a member of the HW Infrastructure Storage Strategy team, you will be the bridge between storage infrastructure and the chip design (e.g. NVIDIA GPUs and CPUs) workloads that depend on it. You will focus on going hands-on to understand how storage behavior impacts EDA (Electronic Design Automation) and HPC workload performance in general — and what to do about it. You’ll evaluate next-generation storage technologies, design POCs grounded in real workload profiles, uncover gaps in observability, and drive strategic decisions like data placement during datacenter transitions.

This is a rare role where you’ll work at the intersection of storage systems and chip design workflows at a scale few companies reach — petabytes of active data, millions of files per job, and thousands of concurrent users. You’ll develop NVIDIA’s storage strategy and have a direct, measurable impact on engineering velocity.

**What you'll be doing:**

- Lead storage technology evaluations — design and execute POCs for platforms such as NetApp, VAST, and others, using real EDA workload profiles to benchmark performance, metadata behavior, and compatibility
- Analyze how storage configurations and architecture choices impact EDA workload runtime in production, and recommend tuning or architectural changes to reduce job execution time
- Identify gaps in storage telemetry and observability — define what metrics are needed and how to correlate storage behavior with jobs running on the environment
- Support datacenter lifecycle programs — expansions, technology refreshes, and site exits — by mapping workload placement, identifying required data, and minimizing data replication scope
- Define storage policies and best practices — data lifecycle, tiering strategies, snapshot/clone workflows (e.g., FlexClone for EDA workspace branching), and capacity planning recommendations
- Collaborate with IT, EDA tool teams, EDA operations, and networking to translate workload requirements into storage architecture guidance
- Investigate storage-related issues affecting production workloads — characterize the impact, identify causes, and recommend preventive measures or design changes
- Contribute to NVIDIA’s storage strategy and roadmap for next-generation compute, AI workloads, and cloud-hybrid infrastructure

**What we need to see:**

- Bachelor’s degree in Computer Science, Electrical Engineering, or related field (or equivalent experience)
- 8+ years of experience with large-scale NFS and networked storage systems in Linux environments
- Hands-on experience with at least one enterprise or HPC storage platform (NetApp, VAST, Pure, Lustre, GPFS, Ceph, Weka)
- Strong Linux systems skills and storage performance analysis — ability to characterize how storage behavior affects workload outcomes
- Proficient in Python and Bash scripting for automation and tooling
- Experience with cloud-based storage solutions (GCP Filestore, NetApp Cloud Volumes, AWS FSx, or similar)
- Experience with observability and metrics collection systems — building or leveraging dashboards, telemetry pipelines, and alerting to monitor storage health and performance (e.g., Prometheus, Grafana, Netdata, or similar)

**Ways to stand out from the crowd:**

- Experience with EDA infrastructure or semiconductor design workflows and their unique storage I/O patterns
- Familiarity with enterprise storage features such as instant clones, snapshots, caching tiers, and data tiering policies (e.g., NetApp FlexClone/FlexCache or equivalent)
- Experience correlating infrastructure telemetry with workload performance — e.g., tying storage metrics to job scheduler data (LSF, Slurm)
- Background in datacenter migration planning, capacity modeling, or data placement strategy at multi-petabyte scale
- Experience with container technologies (Docker, Enroot)

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s an outstanding legacy of innovation that’s motivated by great technology—and outstanding people. Widely considered to be one of the technology world’s most desirable employers, NVIDIA is an industry leader with groundbreaking developments in High-Performance Computing, Artificial Intelligence and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery and powers what were once science fiction inventions from artificial intelligence to autonomous cars.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 10, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.15 Senior High-Performance Storage Architect - NVIS

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior High-Performance Storage Architect - NVIS |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Mumbai (+ India, Bengaluru; India, Remote; India, Pune) |
| 경력 요건 | 8+ years of experience providing in-depth support |
| 고용형태 | Full time |
| 게시일 | 2026-09-01 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Mumbai/Senior-High-Performance-Storage-Architect---NVIS_JR2024694 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Mumbai/Senior-High-Performance-Storage-Architect---NVIS_JR2024694 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

NVIDIA is seeking a Senior High-Performance Storage Architect to join our Infrastructure Specialists team in Santa Clara, CA. Here, you'll be at the forefront of innovation, contributing to the development of the largest and fastest AI Factories in the world. This role offers an outstanding opportunity to work with modern technologies and interact with academic, commercial, and government groups globally. You'll be part of a dynamic, customer-focused team that thrives on flawless execution and remarkable collaboration!

**What you'll be doing:**

- Deploying, managing, and validating High-Performance Storage infrastructure within AI Factory Linux-based environments.
- Acting as the domain expert during customer planning calls through implementation phases.
- Crafting and handing over documentation and performing knowledge transfers to support customers.
- Providing feedback to internal teams by opening bugs, documenting workarounds, and suggesting improvements.

**What we need to see:**

- 8+ years of experience providing in-depth support, deployment, and validation services for hardware and software-based storage products.
- Solid understanding and experience with storage concepts and technologies, including SDS, NFS, S3, NVMeoF, Lustre, GPFS, and RMDA (RoCEv2/InfiniBand).
- Familiarity with storage benchmarking tools such as FIO, IO500, IOR, HPL, NCCL tests, and MLPerf storage.
- Proficiency in Linux system administration, performance reporting/optimization/logging, and network-routing/advanced networking (tuning and monitoring).
- A four-year degree in Computer Science, Electrical or Computer Engineering, or equivalent experience.
- Scripting proficiency in Bash, Python, Ansible, etc.
- Outstanding interpersonal skills and the ability to deliver resolutions for customer issues as they arise.
- Strong organizational skills and ability to prioritize and multi-task with limited supervision.
- Willingness to travel to customer sites within the region up to 20% of the time.

**Ways to stand out from the crowd:**

- Experience with parallel and distributed filesystem products (Ceph, Weka.io, Vast, DDN, etc.).
- Expertise in optimizing storage performance for AI training, checkpointing, inference, or large-scale data pipelines.
- Proven foundation in networking: Spectrum-X Ethernet, InfiniBand, NVLink Switch fabrics, congestion control, and datacenter topologies.

### 3.16 Senior Hypervisor and RTOS Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Hypervisor and RTOS Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, OR, Hillsboro; US, Remote; US, CA, Remote; US, WA, Redmond) |
| 경력 요건 | 8+ years of experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Hypervisor-and-RTOS-Engineer_JR2024462 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Hypervisor-and-RTOS-Engineer_JR2024462 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is a leading artificial intelligence computing company, and we are paving the way with innovations in self-driving cars, machine learning, supercomputing, gaming, and visualization. We give automakers, tier-1 suppliers, automotive research institutions, and start-ups the power and flexibility to develop and deploy breakthrough artificial intelligence systems for self-driving vehicles. Our unified computing architecture enables training deep neural networks in the data center, and then seamlessly runs them on NVIDIA DRIVE Platforms inside the vehicle.

The Hypervisor and RTOS Team within NVIDIA DRIVE Software plays a critical role in NVIDIA's expansion into the world of artificial intelligence and autonomous vehicles. Our job is to facilitate the sharing and separation of system resources while achieving real-time, safety, and security requirements. We develop Hypervisor and RTOS with a strong focus on automotive quality, safety and security needed for the real-time, highly available system level components of world-class Autonomous Vehicles. We are making extensive use of formal methods to automate our workflow and increase the quality of our SW. We are hiring now for the position of Senior System Software Engineer for Hypervisor and RTOS

**What you’ll be doing:**

- Design and develop new features for RTOS and hypervisor software stack.
- Bring up and optimize RTOS and hypervisor stacks on new NVIDIA Tegra SoCs.
- Develop high-integrity software using best-in-class engineering, safety, and security practices.
- Debug complex system-level issues across hardware, firmware, RTOS, and virtualization layers.
- Lead team-wide technical initiatives by building alignment, coordinating execution, and driving them to completion.

**What we need to see:**

- BS, MS in CS/CE/EE or a related engineering field or equivalent experience
- 8+ years of experience
- Strong technical leadership, collaboration, and communication skills, with experience driving cross-team initiatives.
- Strong systems programming experience in C/C++ and embedded software development.
- Deep understanding of RTOS concepts, operating-system internals, and hardware-assisted virtualization.

**Ways to stand out from the crowd:**

- Knowledge of Automotive quality standards, ASPICE, ISO 26262, ISO 21434
- A track record of influencing technical direction, aligning stakeholders, and driving complex, team-wide initiatives through completion.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and talented people in the world working for us. If you're creative and autonomous, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.17 Senior Linux Kernel Systems Software Engineer – CSP Engagements

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Linux Kernel Systems Software Engineer – CSP Engagements |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, WA, Redmond; US, WA, Seattle) |
| 경력 요건 | 10+ years of system software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Kernel-Systems-Software-Engineer---CSP-Engagements_JR2015287 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Kernel-Systems-Software-Engineer---CSP-Engagements_JR2015287 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking a Senior Software Engineer to join our CSP Engagements team, focusing on system software for Datacenter products such as GB200. This role combines deep technical expertise in embedded firmware, Linux kernel development, and middleware development, with customer-facing responsibilities to enable cloud service providers with next-generation computing platforms. You will work at the intersection of hardware and software, driving technical solutions from concept through deployment.

**What you’ll be doing:**

- Design and develop software solutions for data center servers including Linux kernel modifications, device drivers, and system optimizations for GB200 and next-gen platforms.
- Lead hardware bring-up activities, BSP development, and hardware-software co-design for Cloud Service Provider deployments.
- Partner directly with CSPs to deliver technical solutions, co-develop & co-debug features and optimizations, and provide support during new product introductions.
- Collaborate with cross-functional teams in designing end-to-end solutions spanning firmware, OS, middleware, and applications with focus on AI/ML and HPC workloads.
- Perform advanced system debugging, root cause analysis, and performance optimization for large-scale data center environments.
- Collaborate with AE, FAE, and Solution Architect teams to deliver integrated customer solutions and technical documentation.

**What we need to see:**

- Deep expertise in data center server architectures, HPC systems, and hardware-software co-design.
- Expert knowledge of Linux kernel internals, device drivers, communication protocols (PCIe, USB, Ethernet).
- Deep understanding of computer architecture, microprocessor concepts, and expert knowledge of ARM (aarch64) and x86 architectures.
- Ability to debug kernel crash dumps and all types of lock-up issues. Hands-on experience with GDB, kdump, and eBPF tracing to debug multiprocessor systems. Good understanding of ARM and Intel assembly.
- Strong understanding of PCIe virtualization and IOMMU.
- Deep understanding of NUMA architectures including memory topology, processor-memory locality, and performance optimization for multi-CPU systems in data center environments.
- Strong programming skills in C/C++, Python, plus experience with virtualization, Kubernetes, and cloud-native architectures.
- Skilled in complex system-level debugging, performance analysis, and test design.
- BS or MS in Computer Engineering, Computer Science, or related field (or equivalent experience). 10+ years of system software development experience.

**Ways to stand out from the crowd:**

- Experience with GPU computing (CUDA), deep learning workloads
- Expertise in Out of Band and In-band management architectures
- Knowledge of Memory fabric and CXL architectures

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative, hardworking and self-motivated, we want to hear from you!

Do you want to join a team of highly motivated and experienced program managers who drive the successful introduction of NVIDIA's next generation GPU/CPU based products? We work closely with internal leaders in Software, Hardware, Firmware, Marketing and Operations to ensure the SW team delivers outstanding products while operating across multiple functional units and all levels of management to achieve Time-To-Market. As part of the team, your knowledge of driver, firmware, diagnostics and the SW stack development processes and priorities will enable you to swiftly make the course adjustments needed to keep these complex projects on track!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.18 Senior Networking PCIe Application Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Networking PCIe Application Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 8+ years’ experience with PCIe FW development |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Networking-PCIe-Application-Engineer_JR2012763 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Networking-PCIe-Application-Engineer_JR2012763 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is the world-leader fast-growing company which supports the most powerful super computers and AI Factories in the world. We make outstanding artificial intelligence and make the most outstanding applications happen… just ask ChatGPT, Grok or any other AI tool one may use. We believe in our people and products and seek excellent people to join us! The Networking Application Engineering team is looking for a hardworking, keen PCIe FW engineer to join the team and support groundbreaking technology. As a PCIe Application Engineer one will have a real impact on the business, while working closely with our customers and R&D teams.

**What you’ll be doing:**

- Support new supercomputers and AI fabrics technologies.
- Gain our customers’ trust and understand their needs.
- Work closely with various R&D teams and develop features for our customers.
- Lead the way on cooperation’s between different teams within the company.
- Solve complex issues while leading highly visible customer issues.
- Provide constructive feedback to engineering and marketing regarding products’ requirements.

**What we need to see:**

- B.Sc. in Electrical Engineering or equivalent experience.
- 8+ years’ experience with PCIe FW development.
- High level communication and presentation skills.
- Strong interpersonal skills and an ability to work directly with customers and executives.

**Ways to stand out from the crowd:**

- Experience with PCIe switch.
- PCIe FW development experience in networking company.
- Knowledge of PCIe, networking, Linux, and scripting languages, along with experience in solving in-depth problems.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
172,500 USD – 325,000 USD for Level 4; and 217,500 USD – 416,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.19 Senior PCIe Post-Silicon Validation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior PCIe Post-Silicon Validation Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years of meaningful validation experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-PCIe-Post-Silicon-Validation-Engineer_JR2009405 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-PCIe-Post-Silicon-Validation-Engineer_JR2009405 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are now looking for a Senior Post-Silicon Validation Engineer to join our team!

NVIDIA has continuously reinvented itself over the past two decades. Our invention of the GPU in 1999 fueled the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing. This position offers the opportunity to have real impact in a multidimensional, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence. We have crafted an outstanding team of people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform for the future of computing. This is a dynamic team working with innovative, outstanding technology. If you are someone that loves a challenge, come join this complementary team and help move the needle!

**What you'll be doing:**

- You'll implement the design the industry’s leading processor for deep learning, gaming, and dedication computing.
- Responsible for validation of features on Silicon using hands-on lab equipment like logic analyzers etc.
- Responsible for understanding the design and implementation, define the validation scope, develop the post-silicon verification infrastructure (Testplans, Tests, Scripts to analyze data), implement test/coverage plans and validate correctness of the design.
- You will be working multi-functionally with ASIC, SW and System teams to accomplish your tasks.

**What we need to see:**

- BS or MS in EE, ECE, CS or equivalent experience.
- 5+ years of meaningful validation experience.
- Exposure to design and verification tools (VCS or equivalent simulation tools, debug tools like Debussy, GDB).
- Experience with bus protocol (e.g. PCI Express, SATA, USB) or interconnect verification is preferred.
- Background with lab equipment, oscilloscopes and logic analyzers is helpful.
- Expertise in Python and/or Perl.
- Strong debugging and analytical skills.
- Good interpersonal skills and ability & desire to work as a standout colleague are a must.
- Proven record to work multi-functionally and drive issues to closure

##### LI-Hybid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
138,750 USD – 266,500 USD for Level 3; and 172,500 USD – 325,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.20 Senior Security Engineer, RTOS and Virtualization

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Security Engineer, RTOS and Virtualization |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, OR, Hillsboro; US, Remote; US, WA, Redmond) |
| 경력 요건 | 8+ years of hands-on experience in systems |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Security-Engineer--RTOS-and-Virtualization_JR2023153 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Security-Engineer--RTOS-and-Virtualization_JR2023153 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is a leading artificial intelligence computing company, and we are paving the way with innovations in self-driving cars, machine learning, supercomputing, gaming, and visualization. We give automakers, tier-1 suppliers, automotive research institutions, and start-ups the power and flexibility to develop and deploy breakthrough artificial intelligence systems for self-driving vehicles. Our unified computing architecture enables training deep neural networks in the data center, and then seamlessly runs them on NVIDIA DRIVE Platforms inside the vehicle.

Within NVIDIA DRIVE Software, the Hypervisor and RTOS Team contributes significantly to NVIDIA's advancement in artificial intelligence and autonomous vehicles. Our mission is to manage system resource sharing and separation while fulfilling real-time, safety, and security needs. We design Hypervisor and RTOS focusing on automotive quality, safety, and security required by the real-time, highly reliable system parts of leading Autonomous Vehicles. We are hiring now for the position of Senior Security Engineer, RTOS and Virtualization

**What you’ll be doing:**

- Lead security engineering for RTOS, hypervisor, and embedded virtualization technologies across design, implementation, review, and verification.
- Collaborate on CPU and SoC architecture, including privilege levels, memory protection, DMA, interrupts, boot flows, debug controls, and hardware isolation.
- Build and implement defensive features such as strong partitioning, least-privilege access, secure communication, fault containment, secure updates, and recovery from malicious inputs.
- Perform threat modeling and automotive TARA, and connect risks, mitigations, requirements, tests, and evidence to security and safety standards.
- Review low-level C/C++ code, investigate vulnerabilities, build fuzzing and security test infrastructure, and drive fixes into production.

**What we need to see:**

- 8+ years of hands-on experience in systems, embedded, platform, product, or automotive security.
- BSEE/ BSCS degree or equivalent experience
- Experience securing RTOS, hypervisor, kernel, firmware, boot, driver, or other privileged software.
- Strong C/C++ skills, with focus on memory safety, concurrency, resource ownership, privilege boundaries, and isolation.
- Familiarity with CPU and SoC security concepts including MMU/SMMU or IOMMU, DMA, interrupts, boot, debug, and hardware-backed isolation.
- Experience with threat modeling, vulnerability analysis, exploitability assessment, fuzzing, static or dynamic analysis, and security remediation.
- Familiarity with automotive cybersecurity, safety, or process standards such as ISO/SAE 21434, UN R155, ISO 26262 interfaces, or Automotive SPICE.

**Ways to stand out from the crowd:**

- Drove adoption of Rust, Ada/SPARK, formal methods, or other memory-safe and analyzable systems approaches.
- Built capability-based or ownership-based security models for low-level systems.
- Built security automation, fuzzing infrastructure, review agents, or AI-assisted tools used by engineering teams.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.21 Senior Site Reliability Engineer – Distributed Storage

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Site Reliability Engineer – Distributed Storage |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, TX, Remote) |
| 경력 요건 | 8+ years of relevant experience in site reliability engineering |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Site-Reliability-Engineer---Distributed-Storage_JR2029878 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Site-Reliability-Engineer---Distributed-Storage_JR2029878 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

Want to combine software development with solving production challenges at a global scale? We develop and operate a distributed file storage and transfer platform that supports engineering and product testing across NVIDIA. Our services run using Docker deployed on dedicated hardware and in Kubernetes environments. We seek a Senior Site Reliability Engineer to help us strengthen reliability and support our users throughout US working hours. Together, we’ll turn production insights and user needs into new features, better automation, and lasting service improvements. Join us and help shape the platform as demand grows!

**What you’ll be doing:**

We take ownership from the first user report through investigation, mitigation, and a tested fix in production. Working alongside our global engineering team, you’ll:

- Lead technical support and incident response during US business hours, collaborating directly with users to restore service and keep engineering workflows running.
- Diagnose problems across application code, containers, Linux, networking, and storage; implement workarounds and permanent fixes.
- Develop platform features and automation in Go and Rust to address user needs, reduce recurring incidents, and simplify operations.
- Operate and improve services across bare-metal and Kubernetes environments, strengthening performance, capacity, and deployment pipelines.
- Build actionable monitoring and alerts, and share findings through code reviews, documentation, and clear operational handoffs.

**What we need to see:**

We’re looking for an engineer who enjoys understanding how systems work, helping users, and carrying solutions through to completion.

- Bachelor’s degree in Computer Science, Computer Engineering, or a related technical field, or equivalent experience.
- 8+ years of relevant experience in site reliability engineering, DevOps, or software engineering, including responsibility for production services.
- Strong programming and debugging skills in Linux, with capability to investigate unfamiliar code and deliver tested fixes and features.
- Practical experience with Docker on bare-metal Linux servers, Kubernetes, and configuration management or infrastructure automation tools such as Ansible, Puppet, or Salt.
- Understanding of HTTP APIs, Linux networking, and distributed systems; ability to use logs and metrics to diagnose issues and apply Git, code review, automated testing, and continuous integration and delivery practices.
- Independent judgment when prioritizing production issues, clear written and spoken technical English, and the ability to collaborate with users and colleagues across time zones while validating and documenting work.

**Ways to stand out from the crowd:**

- Experience with distributed storage, file transfer services, or Cassandra and similar distributed databases.
- Contributions to Kubernetes components, extensions, or automation, or experience analyzing high-throughput networks and Linux networking performance.
- Effective use of AI-assisted development and fixing tools, with careful validation of their output.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.22 Senior Site Reliability Engineering - Storage

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Site Reliability Engineering - Storage |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam |
| 경력 요건 | 12+ years of experience in Site Reliability |
| 고용형태 | Full time |
| 게시일 | 2026-08-24 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Site-Reliability-Engineering---Storage_JR2023556 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Site-Reliability-Engineering---Storage_JR2023556 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been redefining computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s an outstanding legacy of innovation that’s fueled by phenomenal technology – and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are seeking a Senior Site Reliability Engineer – Storage, you will own the reliability, performance, and scalability of our global NAS, SAN, and Object Storage platforms that power critical internal and external services. You will combine deep storage expertise with strong automation and SRE practices to design, build, and operate highly available storage systems at scale.

**What You Will Be Doing:**

- Lead design, deployment, and operations of production NAS, SAN, and Object Storage platforms, ensuring reliability, performance, and security.
- Capture requirements from partner teams, architect storage solutions, and drive end‑to‑end implementation for new and existing services.
- Develop, maintain, and improve automation for provisioning, configuration, monitoring, incident response, and lifecycle management of storage infrastructure.
- Participate in on‑call and incident response, lead troubleshooting of complex storage and performance issues, and drive root cause analysis and preventive actions.
- Define and track SLOs/SLIs and error budgets for storage services, using observability and analytics to continuously improve reliability and efficiency.
- Build and maintain runbooks, standard operating procedures, and comprehensive documentation for storage services and automation.
- Analyze capacity and usage trends, perform forecasting, and recommend scaling or optimization strategies to support business growth.
- Collaborate closely with SRE, infrastructure, networking, and application teams in a follow‑the‑sun model to deliver consistent, high‑quality service.
- Mentor junior engineers, share best practices, and help drive adoption of SRE principles across the team.

**What We Need to See:**

- 12+ years of experience in Site Reliability, DevOps, or Infrastructure Engineering, with significant focus on storage systems.
- Bachelor’s degree in Computer Science, Computer Engineering, or a related technical field or equivalent practical experience.
- Strong hands‑on experience with design, deployment, and operations of enterprise‑grade NAS, SAN, and/or Object Storage platforms.
- Solid understanding of SRE concepts (SLOs/SLIs, error budgets, incident management, observability, postmortems).
- Proficiency with Infrastructure as Code and configuration management tools (e.g., Terraform, Ansible, Puppet, SaltStack) and source control systems.
- Experience building and operating highly available, scalable infrastructure, including automation for provisioning, monitoring, and remediation.
- Experience with container and virtualization platforms (e.g., Docker, Kubernetes, hypervisors) and modern CI/CD and version control tools.
- Strong scripting or programming skills (e.g., Python, Go, Shell) to build tools, automate workflows, and integrate systems.
- Excellent communication and collaboration skills, with the ability to work effectively across distributed and cross‑functional teams.

**Ways to Stand Out from the Crowd:**

- Experience with storage for high‑performance computing, AI/ML workloads, or large‑scale data analytics.
- Proven ability to debug complex, distributed systems and storage performance issues.
- History of driving reliability improvements through data‑driven analysis and automation.
- Experience leading technical initiatives, mentoring engineers, or acting as a technical lead on critical projects.

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people in the world working for us. If you're creative and motivated, we want to hear from you!

### 3.23 Senior Software Engineer CUDA UMD - GPU Kernel Scheduling

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer CUDA UMD - GPU Kernel Scheduling |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | Minimum of 4 years of related development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer-CUDA-UMD---GPU-Kernel-Scheduling_JR2024920 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer-CUDA-UMD---GPU-Kernel-Scheduling_JR2024920 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. We're looking to grow our company, and form teams with the smartest people in the world. Join us at the forefront of technological advancement.

Are you a motivated system software engineer with a deep understanding of device drivers who has phenomenal C/C++ skills? If so, this role might be for you. We are looking for a seasoned software professional to work on the CUDA Driver, a core component of our platform for accelerating general purpose computation on the GPU. You will be an integral part of a team that delivers features and improvements to better realize the potential of NVIDIA hardware for a growing range of computational workloads, ranging from deep learning, scientific computation, data science and self-driving cars to video games and virtual reality.

**What you'll be doing:**

As a member of our team, you will use your design abilities, coding expertise, and creativity to deliver the best compute platform in the world. You will craft elegant solutions to exciting problems and shape the future direction of CUDA as you collaborate with your peers across NVIDIA.

- Evangelize, architect, and implement new features
- Coordinate and drive development efforts across multiple teams
- Help define forward-looking improvements to the CUDA APIs and programming model
- Extend important CUDA programming models  and functionality such as CUDA Graphs
- Explore ways to use Graphs to improve the scheduling of AI/ML workloads on our GPUS to be more efficient and faster.
- Write effective, maintainable, and well-tested code
- Develop code for multiple operating systems

**What we need to see:**

- BS or MS degree in Computer Science, Electrical Engineering​ or related field (or equivalent experience)
- Strong C and C++ programming skills
- Minimum of 4 years of related development experience (multiple positions for varying experience levels open)
- Experience driving projects across multiple teams
- Experience working with large codebases
- Background with operating system interfaces for threads, process control, and virtual memory
- Understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Experience writing and debugging multithreaded programs
- Good written communication as well as presentation skills

**Ways to stand out from the crowd:**

- Prior experience with parallel computing - preferably writing CUDA Programs or Libraries that use CUDA
- Knowledge of memory coherence and consistency models
- Background with kernel mode development
- Experience with Linux Systems Software development
- Experience maintaining and extending programming models or higher-level language support for similar environments

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.24 Senior Software Engineer, AI Storage Infrastructure

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, AI Storage Infrastructure |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CA, Remote) |
| 경력 요건 | 5+ years of strong coding experience using C |
| 고용형태 | Full time |
| 게시일 | 2026-12-08 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Storage-Infrastructure_JR2031191 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Storage-Infrastructure_JR2031191 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern deep learning — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. Today, we are increasingly known as “the AI computing company.” We're looking to grow our company and establish teams with the most inquisitive people in the world. Join us at the forefront of technological advancement.

**What** **you’ll** **be** **doing:**

- Work on first solutions in the industry that bring exceptional performance and security improvements to the infrastructure used by leading applications.
- Develop new features and enable various technologies around data storage for GPU IO.
- Develop advanced C++/CUDA libraries and algorithms for speed-of-light performance
- Remove performance bottlenecks by coming up with optimization(s) in the IO stack, frameworks, and applications.
- Work collaboratively with other specialists including the research teams and be willing to take on complex engineering tasks that progress towards the goals of the team and the company.

**What we need to see:**

- Good knowledge of Linux kernel internals, Filesystem, Object storage systems
- Good understanding of NVMe and related technologies
- Development experience in Cloud, Virtualization (VMware, KVM), Container technologies.
- Advanced knowledge in Computer Architecture
- Solid understanding in data structures and algorithms
- Bash and Python experience
- Excellent communication and planning skills.
- BS or MS or PhD in computer science or a related field or equivalent experience
- 5+ years of strong coding experience using C, C++

**Ways to stand out from the crowd:**

- Development experience in storage software such Key-Value, File systems object storage systems
- Exceptional CUDA programming skills
- Exceptional C++ programming skills

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and dedicated people on the planet working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 12, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.25 Senior Software Engineer, Object Storage - DGX Cloud

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, Object Storage - DGX Cloud |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, NC, Remote; US, TX, Remote; US, IL, Remote; US, Remote; US, CA, Remote) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Object-Storage---DGX-Cloud_JR2025155 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Object-Storage---DGX-Cloud_JR2025155 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for a Senior Software Engineer in Object Storage to design, implement, and extend the capabilities of our internal object storage system. This system is a core service that is critical to NVIDIA AI/ML research teams creating best of breed generative AI systems and pioneering world models. We are looking for a software developer who has a deep understanding of object storage, outstanding architecture and design skills and a track record in writing and delivering large-scale storage services.

**What You Will Be Doing:**

- Contributing to the design, development, and testing of our object storage system
- Developing storage capabilities to support NVIDIA research teams and other users
- Extending the availability and reliability of our deployments at scale – 10k+ nodes, exabytes of data
- Analyzing and improving system performance at all levels
- Automating storage infrastructure end-to-end including provisioning, management and monitoring
- Making contributions upstream to open source storage codebases

**What We Need To See:**

- Consistent track record of developing object storage services and an understanding of strategies for addressing data availability, durability, and fault tolerance
- History of ownership of product delivery from inception to support
- Great communication and presentation skills
- Prior experience developing distributed systems with Python, Go, C/C++, or similar
- Bachelor’s of Science in Computer Science, or related field or equivalent experience
- 8+ yrs of relevant experience

**Ways to stand out from the crowd:**

- You have developed and delivered major components of a distributed storage system that has been deployed at exabyte scale
- Strong experience with concurrency models and primitives (threads, event loops, distributed locking, etc.)
- Skilled with building and delivering cloud services, with specific focus on storage or data systems. You have made sustained contributions to open source projects

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing, and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars. We are looking for great people like you to help us accelerate the next wave of artificial intelligence.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.26 Senior Software Engineer, Virtualization and Linux Kernel

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, Virtualization and Linux Kernel |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CO, Remote) |
| 경력 요건 | 12+ years of experience in Linux kernel development or virtualization |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Virtualization-and-Linux-Kernel_JR2028528 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Virtualization-and-Linux-Kernel_JR2028528 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are looking for a Senior System Software Engineer to join the GPU Virtualization team and advance open-source Linux kernel support for NVIDIA GPUs. In this role, you will develop virtualization features in Rust and C, contribute to the upstream Linux kernel, and work directly with open-source maintainers and partners. You will help shape vGPU support in Nova, the upstream Rust driver for NVIDIA GPUs and the surrounding Linux virtualization stack. We are looking for someone who takes ownership of technical problems, communicates clearly, and works independently across globally distributed teams.

##### **What you’ll be doing:**

- Design, develop, test, document and maintain upstream Linux kernel support for NVIDIA GPU virtualization, including vGPU enablement in Nova.
- Work across the Linux virtualization stack, including KVM, QEMU and VFIO, on device assignment, PCIe SR-IOV, memory management and virtual-device lifecycle.
- Drive technical proposals and patch series through upstream design discussions, review and acceptance. Work with subsystem maintainers, address feedback and review contributions from others.
- Debug and resolve functional, performance and reliability issues across host drivers, hypervisors and GPU firmware interfaces.
- Collaborate with internal software, hardware, architecture and the open-source community to define features, validate integration and maintain support as the kernel evolves.

##### **What we need to see:**

- BS degree or higher in computer science, computer engineering or a related field, or equivalent experience.
- 12+ years of experience in Linux kernel development or virtualization.
- Record of relevant contributions accepted into the upstream Linux kernel, including experience preparing patch series, addressing review feedback and working with subsystem maintainers.
- Proficiency in Rust and C, with a strong understanding of Rust ownership, lifetimes, memory safety and interoperability with C.
- In-depth knowledge of Linux kernel internals, including the device-driver model, memory management, synchronization and concurrency.
- Strong understanding of virtualization, including host and guest interactions, memory translation, device assignment, interrupts and resource isolation.
- Strong debugging and analytical skills, with experience using tools such as GDB, KGDB, ftrace or perf to investigate complex kernel and system issues.
- Clear technical writing and communication skills, with the ability to explain design tradeoffs and work effectively with globally distributed engineering teams and open-source communities.

##### **Ways to stand out from the crowd:**

- Knowledge of GPU architecture, GPU drivers or GPU virtualization. Experience with DRM, Nouveau, Nova or similar graphics and compute driver stacks is a plus.
- Contributions to Rust-for-Linux, or experience developing in Rust for kernel subsystems.
- Hands-on development experience with KVM, QEMU, VFIO, IOMMU or PCIe SR-IOV.
- Experience as an open-source maintainer or reviewer, or leading patch series that span multiple kernel subsystems.
- Familiarity with device emulation, low-level firmware interfaces or virtual-device migration.

Join NVIDIA to develop Linux kernel and virtualization technologies that bring GPU computing to cloud and enterprise environments. You will work with experienced engineers and open-source communities, with opportunities to shape technical direction and grow your expertise.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
232,500 USD – 442,000 USD for Level 5; and 285,000 USD – 546,000 USD for Level 6.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.27 Senior Software Engineer- Networking and Virtualization

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer- Networking and Virtualization |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | China, Shanghai (+ China, Beijing; China, Shenzhen) |
| 경력 요건 | 5+ years of practical experience |
| 고용형태 | Full time |
| 게시일 | 2026-08-21 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer--Networking-and-Virtualization_JR2023360-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer--Networking-and-Virtualization_JR2023360-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking for an experienced Software Engineer with a strong background in networking and virtualization technologies. This full-time position requires close collaboration with other NVIDIA SW and SW architecture teams, pre-sale teams and different industry leading architecture and RnD teams to develop leading SW solutions and stack, to provide the full solution for NVIDIA's superior Connect-X NICs and Bluefield DPUs. The role requires a strong knowledge of server/Cloud networking and virtualization technologies and top SW development skills.

**What you’ll be doing:**

- Working with NVIDIA top customers RnD, getting familiar with their applications and needs with NVIDIA Product.
- Building cutting edge POC prototypes which later to be productize and delivered.
- Closely work with NVIDIA various development and architecture teams and take major part of SW development.

**What we need to see:**

- Bachelor or above in Computer Science or computer engineering or related discipline.
- 5+ years of practical experience.
- Strong C/C++ programming skills (user and/or kernel modes).
- Experiences using C/C++, Python in Linux hands-on development.
- Deep networking knowledge and familiar with protocols such as VLAN, GRE, VXLAN, MPLS, IPSEC, PSP, etc.
- Experience with cloud-networking and virtualization technologies.
- Strong design, coding, debugging and problem-solving skills.
- Advantage – knowledge at RDMA, OvS, DPDK, SRIOV, VIRTIO, Storage, etc.
- Advantage – System Arch knowledge, PCIe knowledge, system performance aspects.

**Ways to stand out from the crowd:**

- Demonstrated ability to work in a cross-functional team environment.
- Self-motivated, ability to work with little definition and supervision while multi-tasking and prioritizing across a number of projects and initiatives.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people on the planet working for us. If you're creative and autonomous, we want to hear from you!

##### LI-Hybrid

### 3.28 Senior Storage Production Engineer - DGX Cloud

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Storage Production Engineer - DGX Cloud |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, Remote) |
| 경력 요건 | 8+ years of practical experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Production-Engineer---DGX-Cloud_JR2019643 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Production-Engineer---DGX-Cloud_JR2019643 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Production engineering is a field that involves crafting, building, and maintaining large-scale production systems with high efficiency and availability. It encompasses various areas, including software and systems engineering practices, storage, data management, and services. Professionals in the role of Production Engineers hold specialized knowledge and expertise across various domains, including storage architecture, high-performance distributed storage, data management, systems, networking, coding, database management, prioritization, continuous delivery and deployment, along with open-source cloud-enabling technologies such as Kubernetes, containers, and virtualization. Their responsibilities include ensuring storage architectures are reliable, scalable, and efficient. They optimize data placement and access patterns. They manage large-scale distributed storage systems and ensure low-latency data access for HPC and AI/ML workloads.

Storage Production Engineers at NVIDIA ensure that our internal and external-facing GPU cloud services meet reliability and uptime goals as promised to the users while enabling developers to make changes to the existing system through careful preparation and planning while keeping an eye on capacity, latency, and performance. This role also requires a mindset focused on automating storage operations, improving data access efficiency, and optimizing storage performance. Much of our software development focuses on optimizing operations through automation, enhancing system responsiveness, and improving the efficiency of storage and production systems. Since Production Engineers are responsible for the big picture of how our systems interface with each other, we use a breadth of tools and approaches to tackle a broad spectrum of challenges. Practices such as proactive storage performance monitoring, automated fault detection and remediation, scalable data redundancy methods, and integration of intelligent caching mechanisms factor into iterative improvements that are key to system reliability and efficiency.

**What You Will Be Doing:**

- Design, implement, and support large-scale storage clusters, ensuring scalability, high availability, and data integrity.
- Develop and maintain storage monitoring, logging, and alerting systems to ensure proactive detection and resolution of performance issues.
- Work with AI/ML workloads to improve storage architectures for low-latency access, efficient caching, and high-throughput performance.
- Improve the lifecycle of storage services – from inception and design to deployment, operation, and continuous optimization. Support storage services before they become available through activities such as system build consulting, developing automation frameworks, capacity management, and launch reviews.
- Maintain production storage infrastructure by supervising availability, latency, and system health, leveraging predictive analytics and AI-driven automation.
- Optimize storage efficiency through compression, deduplication, tiering strategies, and intelligent workload placement.
- Scale storage systems sustainably using AI/ML-driven automation, policy-based tiering, and dynamic data migration techniques. Ensure data security and compliance by implementing encryption, access controls, and auditing mechanisms for storage systems.
- Practice sustainable incident response and blameless root cause analysis. Be part of an on-call rotation to support storage and production systems.

**What We Need To See:**

- BS degree or equivalent experience in Computer Science, Storage Systems, or a related technical field with 8+ years of practical experience.
- Experience with distributed and high-performance storage solutions, including clustered and parallel file systems, distributed object storage, and enterprise-grade storage systems.
- Solid understanding of block, file, and object storage technologies, including their scalability, reliability, and performance characteristics and standard processes.
- Experience with storage networking protocols such as NFS, SMB, iSCSI, S3, Fibre Channel, RDMA, and NVMe over Fabrics.
- Expertise in algorithms, data structures, complexity analysis, software design, and automating maintenance of large-scale Linux-based storage systems.
- Experience in one or more of the following: C/C++, Java, Python, Go, NodeJS, and Bash for storage automation, monitoring, and performance tuning.
- Hands-on experience with infrastructure configuration management tools like Ansible, Chef, Puppet, and Terraform for automating storage deployments. Experience with observability and tracing tools like InfluxDB, Prometheus, Grafana, and the Elastic stack for monitoring storage system health.
- You should possess excellent written and oral communication skills, excellent work ethics, a deep sense of teamwork, love to produce quality work and commitment to finishing your tasks every single day.

**Ways to stand out from the crowd:**

- Deep understanding of extensive distributed storage systems, replication strategies, and erasure coding techniques. Experience in capacity planning, performance tuning, and troubleshooting high-throughput storage systems.
- Experience with Git, code review, pipelines, and CI/CD for handling infrastructure as code. Experience in analyzing and improving distributed storage system performance at scale. Strong debugging skills with a systematic problem-solving approach to identify sophisticated storage issues. Proven understanding of network protocols, architectures, and troubleshooting techniques, especially as it relates to storage performance, stability, and availability.
- Experience using or operating private and public cloud storage solutions based on Kubernetes, OpenStack, or hybrid cloud architectures. Ability to design and implement automated storage migration, backup, and disaster recovery strategies. Thrive in collaborative environments and enjoy working with various teams to optimize storage performance. Flexible in adapting to different working styles and emerging storage technologies.

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing, and Visualization. Our invention serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars. NVIDIA is seeking exceptional individuals like you to help us drive the next wave of artificial intelligence.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
180,000 USD – 344,500 USD for Level 4; and 217,500 USD – 416,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.29 Senior Storage Software Engineer, DGXC Data Services

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Storage Software Engineer, DGXC Data Services |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, NC, Remote; US, TX, Remote; US, WA, Remote; US, Remote; US, CA, Remote) |
| 경력 요건 | 5+ years of software engineering experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Software-Engineer--DGXC-Data-Services_JR2020844 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Storage-Software-Engineer--DGXC-Data-Services_JR2020844 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

The NVIDIA DGXC Data Services team builds cloud-native systems, frameworks, and services for managing data across hybrid and multi-cloud infrastructure. We are building the next-generation data and storage infrastructure to solve some of the hardest problems in AI: storage, access, ingestion, governance, observability, and data management for exabyte-scale, high-performance GPU-based training and inference jobs. Our work gives NVIDIA teams the foundational capabilities they need to build, train, deploy, and operate AI products at scale without reinventing critical data infrastructure for every workload.

**What you will be doing:**

- Build storage technologies, client libraries, and filesystem frameworks that help AI workloads access data across object stores, file systems, and hybrid cloud infrastructure.
- Develop high-performance storage paths for training and inference workflows, including data loading, checkpointing, caching, POSIX-style access, and object-store integration.
- Build observability systems that diagnose storage bottlenecks, attribute GPU idle time to I/O behavior, and expose actionable telemetry through production monitoring stacks.
- Improve performance, scalability, and reliability of storage systems serving massive datasets, deep directory trees, and high-concurrency AI workloads.
- Work closely with internal AI teams, platform teams, SRE, and operations to validate storage behavior against real workloads and production environments.
- Use modern software engineering practices, including AI-assisted and agentic development workflows, while maintaining high standards for design, testing, security, performance, and verification.

**What we need to see:**

- BS in Computer Science, Information Systems, Computer Engineering, or equivalent experience, with 5+ years of software engineering experience.
- Strong foundation in algorithms, data structures, distributed systems, operating systems, and practical software design.
- Experience building performance-sensitive systems, storage, backend, or cloud-native software in languages such as Go, Python, Rust, C/C++, or Java.
- Experience with storage systems, object stores, caching, Linux systems, Kubernetes, or cloud infrastructure.
- Ability to reason about performance, scalability, concurrency, reliability, and operational tradeoffs in production systems.
- Ability to design APIs, document systems, communicate clearly, and break ambiguous infrastructure problems into practical execution plans.
- Curiosity and practical judgment around AI-assisted or agentic engineering workflows, including using clear intent, specifications, acceptance criteria, tests, and verification to guide development.

**Ways to stand out from the crowd:**

- Background with Linux kernel observability, eBPF, tracing, or low-overhead telemetry systems.
- Experience with FUSE, POSIX filesystems, object-store-backed filesystems, or filesystem metadata/indexing.
- Experience optimizing storage performance for AI training, checkpointing, inference, or large-scale data pipelines.

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing, and Visualization. Our invention, the GPU, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions, from artificial intelligence to autonomous cars. NVIDIA is seeking exceptional individuals like you to help us drive the next wave of artificial intelligence.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.30 Senior System Software Engineer - GPU Virtualization

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - GPU Virtualization |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Pune |
| 경력 요건 | 5+ years of industry experience |
| 고용형태 | Full time |
| 게시일 | 2026-07-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---GPU-Virtualization_JR2012742 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---GPU-Virtualization_JR2012742 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is groundbreaking on a variety of fronts, including artificial intelligence, deep learning, robotics, autonomous vehicles, computing and, of course, bringing GPU to cloud. It is a very exciting time to be at NVIDIA! NVIDIA is searching for a highly motivated, creative engineer with experience in system software to join the GPU Virtualization team. As a member of this core team, you will be working with highly motivated and hardworking engineers. As someone who is hardworking and passionate about their work, you must be proactive, able to work independently & multi-functionally, multi-task and thrive in a multifaceted work environment.

**What you’ll be doing:**

- Work closely with passionate engineers to design, develop, optimize, debug, unit test, document and maintain next-generation graphics and computing features for NVIDIA GPUs.
- We work on next-generation GPU hardware and software features through all phases of development, and you will get an opportunity to work across user and kernel stacks.
- Also work on customer issues and provide timely root cause of the problem and resolution.
- Collaborate with many internal teams (software, hardware, architecture, QA and OEM support), partners and customers to define new products and features, and resolve issues.

**What we need to see:**

- BS degree or higher or equivalent experience (computer science or related).
- 5+ years of industry experience.
- In depth understanding of Windows or Linux device drivers, PC architecture and ability to work close to the hardware.
- Proficient in C/C++ with strong software development, optimization and analytical skills.
- Strong debugging skills and extensive experience using gdb/kgdb/windbg to analyze complex pieces of software.
- Strong articulation skills for crafting and improving technical documents, and to engage globally distributed engineering team.

**Ways to stand out from the crowd:**

- Understanding of Virtualization concepts and system software for ESX, Hyper-V or KVM.
- Knowledge of DX/OGL graphics technologies, WDDM model.
- Familiarity with computer system architecture, microprocessor, and microcontroller fundamentals (caches, buses, memory controllers, DMA, etc.).

If you are driven to envision, define and deliver what’s next for the industry and your career while unlocking your full potential, come to NVIDIA. You will have the opportunity to grow in our flexible and multifaceted environment, challenge your thinking, and influence the future of technology. NVIDIA is an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, gender, sexual orientation, age, marital status, veteran status, or disability status.

### 3.31 Senior System Software Engineer - vGPU Team

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - vGPU Team |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Pune |
| 경력 요건 | 12+ years of experience in system software development |
| 고용형태 | Full time |
| 게시일 | 2026-11-16 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---vGPU-Team_JR2028408 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---vGPU-Team_JR2028408 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an experienced Principal System Software Engineer to lead the design, development, and optimization of next-generation GPU virtualization technologies. The role focuses on enabling efficient, secure, and scalable sharing of NVIDIA GPUs across virtual machines and virtualized computing environments.

As a technical leader, you will work across GPU hardware, kernel-mode drivers, user-mode software, hypervisors, and virtualization platforms to deliver high-performance graphics and GPU computing capabilities. You will drive architecture and implementation, resolve complex system-level issues, and collaborate with cross-functional engineering teams to bring new GPU features to market.

**What you will be doing:**

- Architecture and technical leadership: Define system software architecture for GPU virtualization, including GPU sharing, resource management, isolation, and virtualization support across multiple platforms.
- Kernel and user-mode development: Design, implement, debug, and optimize system software across kernel-mode GPU drivers and user-mode components. Drive new GPU virtualization features from architectural design through implementation, testing, validation, and production release.
- GPU virtualization: Develop and improve technologies that enable virtual machines to access GPU resources efficiently, including virtual GPU device management and GPU resource scheduling.
- Performance optimization: Analyze GPU utilization, latency, throughput, memory usage, and virtualization overhead to improve performance for graphics and compute workloads.
- Hypervisor integration: Work with virtualization technologies such as VMware ESXi, KVM, and other supported hypervisor environments to integrate GPU virtualization features.
- System-level debugging: Investigate complex issues involving GPU drivers, operating systems, hypervisors, GPU hardware, memory management, concurrency, and system stability.
- Cross-functional collaboration: Partner with GPU architecture, hardware, firmware, driver, QA, performance, and platform teams to resolve technical challenges.
- Technical mentorship: Mentor engineers, conduct design and code reviews, establish engineering best practices, and influence technical decisions across teams.

**What we need to see:**

- Bachelor’s or Master’s degree in Computer Science, Computer Engineering, Electrical Engineering, or a related field, or equivalent experience.
- 12+ years of experience in system software development, preferably at a senior staff, principal, or equivalent technical leadership level.
- Strong proficiency in C and C++, with experience developing complex, low-level system software. Experience in Rust programming will be an added advantage
- Deep understanding of operating system internals, kernel programming, device drivers, memory management, synchronization, interrupts, and concurrency.
- Experience with GPU architecture, GPU drivers, graphics or compute pipelines, and hardware–software interaction.
- Strong knowledge of virtualization concepts, including virtual machines, hypervisors, device virtualization, and I/O virtualization.
- Experience with Linux kernel internals and debugging tools; Windows driver development experience is an advantage.
- Demonstrated ability to lead complex technical projects, influence architecture decisions, and collaborate across engineering teams.
- Proficiency in the use of AI tools for end to end SDLC activities

**Ways to stand out from the crowd:**

- Hands-on experience with NVIDIA vGPU, GPU virtualization, or GPU passthrough technologies. VMware vSphere/ESXi, KVM, QEMU, VFIO, SR-IOV, or mediated device frameworks.
- Knowledge of GPU memory virtualization, DMA, IOMMU, PCIe, MMIO, and GPU scheduling and experience with GPU isolation, multi-tenant security, resource allocation, virtualization performance optimization, strong debugging skills using kernel debuggers, crash dumps, tracing, profiling, and hardware diagnostics.
- Familiarity with GPU compute technologies such as CUDA and graphics APIs such as DirectX, Vulkan, or OpenGL.
- A track record of delivering complex system software across multiple hardware generations and operating system platforms.

### 3.32 Senior System Software Engineer, CUDA Driver for Windows

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, CUDA Driver for Windows |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, Remote) |
| 경력 요건 | 8+ years of relevant industry experience or equivalent academic experience aft |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--CUDA-Driver-for-Windows_JR2022474 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--CUDA-Driver-for-Windows_JR2022474 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. We're looking to grow our company and form teams with the most inquisitive people in the world. Join us at the forefront of technological advancement. We are hiring software engineers to work on the CUDA driver for Windows. CUDA is NVIDIA’s platform for accelerating general purpose computation on the GPU. Our team delivers features and improvements to better realize the potential of NVIDIA hardware for a growing range of computational workloads, ranging from deep learning, scientific computation, and self-driving cars to video games and virtual reality. CUDA defines a unified programming model across a range of system configurations and hardware capabilities. To accomplish this, the CUDA driver interacts with GPU hardware, kernel mode drivers, user mode drivers, and the operating system.

**What you’ll be doing:**

As a member of our team, you will use your design abilities, coding expertise, and creativity to deliver the best compute platform in the world. You will craft elegant solutions to exciting problems and shape the future direction of CUDA as you collaborate with your peers across NVIDIA.

- You will architect and implement new features
- Coordinate development efforts across multiple teams
- Help define forward-looking improvement to the CUDA APIs and programming model
- Write effective, maintainable, and well-tested code
- Focus on developing code that targets the Microsoft Windows operating system

**What we need to see:**

- BS or MS degree in Computer Science, Electrical Engineering or related field (or equivalent experience)
- 8+ years of relevant industry experience or equivalent academic experience after BS
- Strong C and C++ programming skills
- Experience working with large codebases
- Experience with operating system interfaces for threads, process control, and virtual memory
- Experience writing and debugging multithreaded programs
- Understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Strong interest in system software
- Knowledge of memory coherence and consistency models
- Good written communication

**Ways to stand out from the crowd:**

- Windows Display Driver Model (WDDM) experience
- Experience with game development
- Background in computer graphics (OpenGL, Vulkan, DirectX)
- Experience writing Windows device drivers
- Experience with kernel mode development

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.33 Senior System Software Engineer, Performance - CUDA Driver

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Performance - CUDA Driver |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | at least 7+ years of relevant systems-software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Performance---CUDA-Driver_JR2009423 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Performance---CUDA-Driver_JR2009423 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for senior systems software engineers to make the CUDA Driver faster, more efficient, and ready for the next generation of accelerated computing. Our team develops performance-critical CUDA Driver features and systems software improvements that help AI, deep learning, HPC, and other CUDA-powered applications realize more of the performance available from NVIDIA GPUs!

Some of the hardest performance problems emerge not within one component, but at the boundaries among systems software, CPUs, interconnects, and GPUs. In this role, you will trace those problems from real workloads through the software and hardware stack, design and ship production features, and deliver validated optimizations for current and emerging platforms.

You will combine hands-on engineering with broad technical influence, collaborating across CUDA software, hardware architecture, frameworks, applications, product, and customer-facing teams. You will lead cross-layer investigations, mentor engineers, and help set performance direction. Your work will help developers get more useful computing from NVIDIA GPUs today while helping shape the CUDA software and GPU architectures NVIDIA builds next.

**What you'll be doing:**

- Develop and ship performance-centric CUDA Driver features and programming-model capabilities from design through validation.

- Diagnose complex performance problems through workload analysis, focused measurement and modeling, cross-layer root-cause isolation, and application-level validation.

- Optimize critical CUDA primitives, memory management and movement, CPU–GPU coordination, and interconnect paths for latency, throughput, bandwidth, efficiency, and scalability.

- Establish performance goals for current and future platforms, characterize as new platforms come online, close software and hardware gaps, and drive performance readiness through releases.

- Translate workload and platform evidence into CUDA API, programming model, system software, and future GPU architecture recommendations.

- Set subsystem performance direction and mentor engineers tackling complex systems and performance challenges.

- Influence technical decisions with clear performance evidence and tradeoffs and strengthen implementations through rigorous design and code reviews.

**What we need to see:**

- A BS, MS, or PhD in Computer Science, Computer Engineering, Electrical Engineering, or a related field—or equivalent practical experience — with at least 7+ years of relevant systems-software development experience.

- Strong production C/C++ systems-programming experience, including delivery of substantial features, optimizations, or production fixes in a complex codebase.

- Strong operating systems and concurrency foundations, including threads, synchronization, processes, virtual memory, and user/kernel interactions.

- Strong computer architecture foundations, including processors, memory hierarchy, caching and coherence, data movement, and system interconnects.

- Demonstrated success improving real software performance: measuring behavior, identifying bottlenecks, implementing optimizations, and profiling to prove their effectiveness.

- Sound technical judgment, ownership of ambiguous problems, and clear communication across organizational and disciplinary boundaries.

- Direct CUDA or GPU experience is valuable but is not required when accompanied by deep systems software, operating systems, computer architecture, and performance-engineering foundations.

**Ways to stand out from the crowd:**

- Experience developing GPU or accelerator drivers, runtimes, kernel software, firmware, compilers, or other performance-critical low-level systems.

- Experience with pre-silicon analysis, platform bring-up, performance modeling, or hardware/software co-design.

- Systems-level performance experience with AI/DL, HPC, graphics, automotive, robotics, or similarly demanding workloads.

- Evidence of technical inventions such as software-performance patents, novel production designs, or measurement-backed recommendations that influenced hardware revision or future architecture.

- Python or another scripting language used for focused experimentation, data analysis, or visualization.

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 7, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.34 Senior System Software Engineer, Vulkan Driver

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Vulkan Driver |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, WA, Seattle) |
| 경력 요건 | 8+ years of experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-29 |
| 분야 분류 | 커널·디바이스 드라이버·가상화 |
| 관심 분야 매칭 | **S** — 커널·드라이버·가상화 직접 일치 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Vulkan-Driver_JR2030501 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Vulkan-Driver_JR2030501 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people! As an OpenGL and Vulkan Driver Engineer, you will help build the graphics software that connects games and creative applications to NVIDIA GPUs. You will join a team responsible for developing robust, feature-rich graphics drivers, enabling new GPU capabilities, and delivering outstanding compatibility and reliability. You’ll work with some of the brightest minds in computer graphics and processor design to solve challenging problems across the graphics software and hardware stack. Join us!

**What you will be doing:**

- Designing and implementing OpenGL and Vulkan driver features for current and next-generation NVIDIA GPUs.
- Enabling new graphics API capabilities, extensions, and hardware features.
- Investigating and resolving complex driver defects involving rendering correctness, stability, synchronization, and application compatibility.
- Working across user-mode drivers, kernel interfaces, compilers, and GPU hardware to diagnose and solve problems.
- Collaborating with teams across NVIDIA and third-party developers to support games, creative applications, and graphics development tools.
- Improving driver architecture, maintainability, test coverage, and API conformance to deliver industry-leading graphics drivers.

**What we need to see:**

- A B.S. or higher degree in Computer Science, Computer Engineering, or a related field, or equivalent experience.
- 8+ years of experience, or equivalent, in graphics software, systems programming, driver development, or a related field.
- Strong understanding of graphics fundamentals, operating systems, and computer architecture.
- Experience with Vulkan, OpenGL, or DirectX and an understanding of graphics pipelines and GPU execution.
- Strong programming skills in C and C++, with familiarity with assembly code.
- Experience designing, developing, and debugging complex systems software.
- Ability to take ownership of technical problems and collaborate effectively across engineering teams.

**Ways to stand out from the crowd:**

- Experience implementing graphics APIs, extensions, or conformance requirements.
- Working knowledge of GPU architecture, shader compilation, memory management, or synchronization.
- Experience developing device drivers or working within operating system kernels.
- A creative, methodical approach to debugging complex, hard-to-reproduce issues.
- A strong interest and background in 3D graphics, with a track record of delivering reliable software.

With competitive salaries and a generous benefits package, NVIDIA offers the opportunity to work alongside talented engineers on technology that powers games, creative applications, and advanced visualization. If you’re a creative and autonomous engineer with a passion for graphics and systems software, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 3, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.35 Firmware Engineer - GPU

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Firmware Engineer - GPU |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years’ experience in developing device BIOS |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Firmware-Engineer---GPU_JR2028887-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Firmware-Engineer---GPU_JR2028887-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Do you enjoy hacking and tinkering at the lowest levels of software? Are you capable of crafting and implementing creative secure firmware solutions in heavily resource-constrained environments? If so, you’re primed to help develop the boot software that powers the world’s best GPUs.

We are searching for an outstanding software engineer to fill an exciting, yet fun role on our GPU Firmware team. You will be joining a team whose primary mission is solving the intricate enigma of securing and innovating the boot process for our GPUs, while working through the formidable constraints of boot-time and storage space. Every. Byte. Counts. This is your chance to create waves in the industry while directly working with and alongside some of the most top-valued diverse set of minds in the business. Your goal will be to shape the future of GPU technologies doing exactly what you enjoy: solving puzzles. If this sounds exciting and you’re up for the task, we’d certainly like to hear from you!

**What you’ll be doing:**

- Design, develop, test, debug, and optimize creative solutions for GPU firmware throughout the entire GPU lifecycle
- Work closely with hardware, software, infrastructure, and business teams to transform new firmware features from idea to reality
- Work with leading OS and PC vendors to improve and innovate on the startup experience
- Improve team software process and core infrastructure by enhancing build systems and regression farms

**What we need to see:**

- BS or MS degree in EE/CS/CE (or equivalent experience)
- 5+ years’ experience in developing device BIOS, firmware, or other low-level software
- Familiarity with industry standards and specifications such as SPI, I2C, PCIe, UEFI and PLDM
- Strong C skills
- Even stronger interpersonal skills
- Sense of humor heavily encouraged, but not required
- Deep understanding of software process
- Easy to work with, as you’ll constantly work closely with both hardware designers and other software engineers to design, develop, and debug functional (and non-functional!) aspects of GPU subsystems

**Ways to stand out from the crowd:**

- Experience in x86/RISCV/ARM assembly and knowledge of the PC/PCIe/UEFI architectures
- A background with display technologies such as DP, HDMI, and VGA/VESA specs
- EEPROM/Flash and storage device programming experience
- Experience with secure development techniques such as threat models, attack-trees, static/dynamic analysis, fuzzing, and negative testing
- Passion for your work

We are widely considered to be one of the technology world’s most desirable employers, and as a result have some of the most forward-thinking and hardworking people in the world working for us. If you're passionate, creative, and driven, we'd love to have you join the team. With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 157,500 USD – 299,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.36 Firmware System Integration Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Firmware System Integration Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 3+ years of relevant experience and/or knowledge |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Firmware-System-Integration-Engineer_JR2029711-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Firmware-System-Integration-Engineer_JR2029711-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Firmware System Engineer to develop and deliver robust, secure, and high-quality firmware solutions for NVIDIA’s next-generation product lines. Work closely with engineering, product management, and architecture teams to develop advanced NVIDIA networking and AI platforms. Your work will be key in ensuring a seamless, safe, and efficient firmware release process from development to mass production. The dynamic and fast-paced work environment will require you to excel in problem-solving and system-level debugging, all while fostering collaboration among exceptional engineers across NVIDIA's global sites.

**What you’ll be doing:**

- Identify, diagnose, and addressing high-value problems during the product onboarding process, such as software compatibility, PCIe, security, network interoperability and communication issues between components
- Verify that all integrated components interact as intended. This includes functional testing to ensure software components work correctly on various hardware testing platforms
- Validate firmware features at hardware power-on stage
- Bridge between software, architecture, HW and production engineering teams

**What we need to see:**

- BS.c in Electrical/Computer Engineering or equivalent experience
- 3+ years of relevant experience and/or knowledge
- Strong system-level understanding and hands-on lab experience
- Programming knowledge in Python/C/C++ or Perl
- Excellent interpersonal and intercultural skills, including written and verbal communication in English

**Ways to stand out from the crowd:**

- Knowledge in SW-HW interfaces, PCIe, memory subsystems, storage components, network applications, device drivers and real-time software
- Deep understanding of computing architectures, hardware systems block diagrams and schematic sheets understanding
- Previous roles in system validation positions or technical lead

With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you. NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most hard-working and talented people in the world working for us. If you're creative and passionate about developing cloud services we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
120,000 USD – 247,000 USD for Level 2; and 157,500 USD – 299,000 USD for Level 3.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.37 Principal Firmware Engineer – Server Manageability and Observability

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Firmware Engineer – Server Manageability and Observability |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 15+ years in the area of System architecture and design |
| 고용형태 | Full time |
| 게시일 | 2026-11-29 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Firmware-Engineer---Server-Manageability-and-Observability_JR2001996 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Firmware-Engineer---Server-Manageability-and-Observability_JR2001996 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA data center systems, such as DGX and HGX, have become core to NVIDIA's rapidly growing enterprise and cloud provider businesses. These platforms bring together the full power of NVIDIA GPUs, NVIDIA NVLink, NVIDIA InfiniBand networking, NVIDIA Grace CPUs, and a fully optimized NVIDIA AI and HPC software stack. We’re looking for a strong technical architect to own the end-to-end architecture of these products, at the system software level.

Including firmware, kernel drivers, operating systems, and user mode drivers. You will work with component leads internally and engage with industry leading cloud service providers on taking these products to market.

**What you’ll be doing:**

- Serve as the primary technical point of contact for major customers, leading technological discussions, defining KPIs, gathering requirements, and addressing complex technical queries.
- As a system software architect, lead technical innovation and strategic collaborations with major hyperscalers to architect next-generation data center products.
- Align NVIDIA's roadmap with major customers' requirements through direct engagement.
- Develop and drive adoption of new technologies and protocols.
- Make critical technical decisions in ambiguous situations, mitigating risks through left-shift strategies.

**What we need to see:**

- Deep expertise in scalable and performant server system architecture, focusing on SW/HW interfaces.
- Extensive experience with complex system software for accelerators (GPUs, DPUs, FPGAs).
- Mastery of system firmware (SBIOS, OpenBMC), embedded systems, and Linux kernel internals.
- Proficiency in Out-of-Band and In-Band management architectures, device management protocols (e.g., MCTP, PLDM, SPDM, RDE) and system management protocols (Redfish, IPMI).
- Extensive knowledge of networking technologies and protocols, including TCP/IP, Ethernet, InfiniBand, as well as advanced switching and routing concepts
- Experience collaborating with platform security experts to define tradeoffs between security and ease of use.
- Demonstrated success in leading complex, cross-functional projects to completion, showcasing the ability to influence and achieve results without direct authority in large-scale, collaborative environments. Demonstrable experience in implementing left shift strategy to de-risk program execution.
- BS or MS degree in Computer Science, Electrical Engineering or related field (or equivalent experience).
- 15+ years in the area of System architecture and design.

**Ways to stand out from the crowd:**

- Knowledge of cloud and cluster level deployment and management systems. Participation and contributions in standards bodies such as OCP and DMTF.
- Familiarity with NVIDIA HPC programming models and libraries (CUDA, cuDNN, DOCA)
- Knowledge of enterprise storage architectures and distributed parallel processing paradigms

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative, passionate and self-motivated, we want to hear from you!

NVIDIA’s invention of the GPU in 1999 fueled the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern deep learning — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. Today, we are increasingly known as “the AI computing company.” We're looking to grow our company and establish teams with the most thoughtful people in the world. Are you ready to change the next generation of computing? Join us at the forefront of technological advancement.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 3, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.38 Principal Software Engineer, GPU Firmware and GPU System Software — CSP Engagements

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Software Engineer, GPU Firmware and GPU System Software — CSP Engagements |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, OR, Remote; US, CA, Remote) |
| 경력 요건 | 15+ years of experience in GPU system software |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--GPU-Firmware-and-GPU-System-Software---CSP-Engagements_JR2020319 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--GPU-Firmware-and-GPU-System-Software---CSP-Engagements_JR2020319 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We're looking for a Principal Software Engineer to join our CSP Engagements team as the technical focal point for GPU firmware and GPU system software, working directly with engineering teams of key CSP / hyperscale customers to ensure they can reliably manage, update, and operate NVIDIA GPU firmware at fleet scale. You will drive work streams with engineering teams of key CSPs/hyperscale customers to build shared understanding of GPU firmware and system software integration, incorporate their feedback into NVIDIA's feature roadmap and delivery plan, and ensure customer-side automation and recovery procedures are ready before each firmware release. Your cross-CSP visibility enables you to identify patterns in GPU firmware operational challenges that drive systemic improvements no single customer engagement could surface alone.

**What you'll be doing:**

- Drive GPU firmware & siftware work streams with CSP engineering teams — ensuring they understand GPU firmware architecture (VBIOS, InfoROM, microcontroller firmware), update sequencing, recovery procedures, and GPU power management
- Gather and synthesize CSP feedback on GPU firmware/software — covering manageability, observability, security requirements (e.g., multi-tenancy isolation, secure boot, attestation), and performance — and champion those priorities into NVIDIA's GPU firmware/software feature roadmap and delivery plan
- Drive GPU firmware update orchestration for large-scale deployments — multi-GPU update sequencing, rollback strategy, failure handling, and validation across hundreds of GPUs per rack
- Serve as the technical focal point between NVIDIA and CSP firmware/software engineering — ensuring GPU behaviors (error recovery flows, thermal protection, power state transitions) are well-documented and accessible for customer integration
- Identify cross-CSP GPU SW/FW issue patterns — common update failures, recovery gaps, and configuration problems — and drive documentation, tooling, and test strategy improvements

**What we need to see:**

- 15+ years of experience in GPU system software, GPU firmware, or accelerator platform engineering. BS or MS in Computer Science, Electrical Engineering, or related field (or equivalent experience)
- Deep understanding of GPU architecture internals: streaming multiprocessors, GEMM execution, compute kernels, memory hierarchy, and how firmware/driver decisions impact GPU compute performance
- Understanding of multi-GPU fabric architectures (NVLink, or similar) and how firmware coordinates across multiple GPUs in a rack-scale system
- Understanding of GPU firmware architecture: VBIOS, GPU microcontroller firmware, InfoROM, and their interaction with the GPU driver stack
- Experience with firmware update lifecycle management at scale: multi-device update sequencing, A/B updates, rollback, staged rollout, emergency recovery
- Understanding of GPU error handling and recovery flows — how firmware-level errors propagate through the driver stack to application-visible failures
- Experience with GPU health monitoring and telemetry: Xid errors, thermal events, power events, ECC counters, and their significance for firmware/software teams
- Customer obsession — genuine passion for simplifying GPU firmware integration for fleet-scale customers. Proven success influencing engineering teams to improve quality and fleet manageability

**Ways to stand out from the crowd:**

- Direct experience with NVIDIA GPU VBIOS, GPU microcontroller firmware, or GPU driver internals
- Background in GPU fleet management at 10K+ GPU scale — firmware rollout, health-based remediation, fleet-wide configuration management
- Experience with GPU error taxonomy (Xid classification, NVLink error counters, ECC events) and building runbooks around GPU firmware behavior
- Understanding of GPU security: secure boot chain, code signing, attestation, debug authentication, multi-tenancy isolation at the firmware level
- Familiarity with GPU power management architecture and its impact on workload performance at fleet scale

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative, hardworking and self-motivated, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.39 Senior Firmware Application Engineer - System Software

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Firmware Application Engineer - System Software |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Taiwan, Taipei (+ Taiwan, Hsinchu) |
| 경력 요건 | 5+ years of relevant experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-09 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Firmware-Application-Engineer---System-Software_JR2029386 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Firmware-Application-Engineer---System-Software_JR2029386 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Join NVIDIA as a Senior System Software Application Engineer. NVIDIA leads the way in high-growth fields such as High-Performance Computing (HPC), Artificial Intelligence (AI), cloud data centers, and gaming.

In this role, you will leverage your deep expertise in system software, firmware, and Linux platforms to help bring next-generation data center products from development to production. You will collaborate across engineering, manufacturing, customers, and ecosystem partners to drive platform enablement, improve system manageability, and accelerate the adoption of OpenBMC-based solutions. This is a highly cross-functional role that offers opportunities to solve complex technical challenges, influence platform architecture, and contribute to the growth of NVIDIA's data center ecosystem.

**What you'll be doing:**

- Develop OpenBMC firmware and core features to support next-generation GPU server platforms.
- Participate in and upstream OpenBMC code, working with the open-source community to drive feature development and influence project direction.
- Build and implement manageability and monitoring solutions for enterprise components such as CPUs, GPUs, DIMMs, SSDs, NICs, PSUs, FPGAs, and CPLDs.
- Collaborate with manufacturing teams to support data center product production and provide on-site factory support as required.
- Adapt to evolving business priorities and demonstrate flexibility in taking on a broad range of technical responsibilities.
- Travel domestically and internationally as needed to support customer engagements, manufacturing activities, and product deployments.

**What we need to see:**

- Bachelor's degree or higher in Electrical Engineering, Computer Science, or equivalent practical experience.
- 5+ years of relevant experience, with a proven track record of delivering large-scale projects and collaborating across cross-functional teams.
- Deep knowledge of Linux, including command-line usage, driver architecture, and Linux kernel internals.
- Hands-on experience with board bring-up, device drivers (I2C/I3C, SPI, PCIe, SMBus, Mailbox, etc.), and device tree development for U-Boot and the Linux kernel.
- Proficiency in C/C++ programming, along with scripting experience in Python and/or Bash.
- Strong communication and collaboration skills, with the ability to work effectively in dynamic environments and translate technical requirements and challenges into actionable solutions.
- Ability to work independently, manage multiple priorities, and adapt to changing business needs.

**Ways to stand out from the crowd:**

- Deep expertise in system software, with strong debugging and problem-solving skills, and the ability to quickly learn and apply new technologies.
- Strong understanding of server architecture, platform management, and data center technologies.
- Passion for building ecosystems and bridging the gap between engineering teams, customers, partners, and the open-source community.

### 3.40 Senior Firmware Architect, NVLink

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Firmware Architect, NVLink |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv |
| 경력 요건 | 5+ years of practical experience in firmware design and/or firmware architectu |
| 고용형태 | Full time |
| 게시일 | 2026-07-13 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-Architect--NVLink_JR2020995 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-Architect--NVLink_JR2020995 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking a dedicated NVLink Firmware Architect to join our esteemed engineering team in Israel. This is an outstanding opportunity to impact the future of data centers and networking technology. As a key member of our team, you will play a crucial role in developing and crafting our NVLink firmware stack and GPU scale-up networking. Our collaborative environment, combined with ambitious goals, will enable you to collaborate closely with ASIC and software architecture/design teams to pioneer innovative solutions.

**What you'll be doing:**

- Lead design of new networking applications to craft new networking applications that address sophisticated problems in groundbreaking ways.
- Identifying and evaluating new technologies, innovations, and partner relationships to align with our strategic technology roadmap and enhance business value.
- Defining the architecture of NVLink firmware running on GPUs and switches, ensuring flawless integration and performance.
- Helping to determine and implement the strategic vision for NVIDIA networking alongside adjacent software and hardware architects.

**What we need to see:**

- 5+ years of practical experience in firmware design and/or firmware architecture.
- A B.Sc or equivalent experience in Computer Engineering, Electrical Engineering, or Computer Science with outstanding grades.
- Excellent verbal and written communication skills.
- Proven ability to work in a collaborative, team-oriented environment.

**Ways to stand out from the crowd:**

- Knowledge of Ethernet/IP technologies, cloud, or data-center technologies.
- Experience in programming computer networks.
- Strong understanding of system design principles.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and dedicated people in the world working for us. If you're creative and autonomous, we want to hear from you!

We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, sex, gender, gender expression, sexual orientation, age, marital status, veteran status, or disability status. We will ensure that individuals with disabilities are provided reasonable accommodation to participate in the job application or interview process, to perform essential job functions, and to receive other benefits and privileges of employment. Please contact us to request accommodation.

### 3.41 Senior Firmware Engineer, NIC Firmware

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Firmware Engineer, NIC Firmware |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, WA, Seattle (+ US, TX, Austin; US, TX, Remote; US, CA, Remote; US, CA, Santa Clara) |
| 경력 요건 | 5+ years of professional software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Seattle/Senior-Firmware-Engineer--NIC-Firmware_JR2024895-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-WA-Seattle/Senior-Firmware-Engineer--NIC-Firmware_JR2024895-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s invention of the GPU fueled the PC gaming market. The company’s groundbreaking work in accelerated computing—a supercharged form of computing at the intersection of computer graphics, high performance computing and AI—is reshaping industries, such as transportation, healthcare and manufacturing, and fueling the growth of others. In 2020, NVIDIA acquired Mellanox, a leading supplier of end-to-end Ethernet and InfiniBand intelligent interconnect solutions and services for servers, storage, and hyper-converged infrastructure. Mellanox increase data center efficiency by providing the highest throughput and lowest latency, delivering data faster to applications and unlocking system performance.

We are looking for an excellent Software Engineer to join the NIC Firmware team. The Firmware team develops innovative networking features for cloud, HPC and storage. We drive the data growth of the world’s biggest companies. With many dedicated engineers around the globe, the work environment is multifaceted, significant and fast paced.

**What you will be doing:**

- Work closely with the architecture and different software design teams.
- Implement new features in the core of Mellanox NIC firmware.
- Develop verification tests for advanced features in a highly complex and sophisticated Firmware testing environment.
- Gain a deep understanding of system debug, networking technology and stacks, as well as the HW/FW/SW relationship.
- You will learn how a big software project is operated, maintained, qualified and released, and how Hardware and Firmware are developed.

**What we need to see:**

- Bachelor’s degree in Computer Science, Computer Engineering, or a related field, or equivalent experience in the field.
- 5+ years of professional software development experience.
- Strong proficiency in C and C++.
- Solid understanding of networking protocols.
- Experience with PCIe and virtualization technologies.
- Excellent grasp of data structures and algorithms fundamentals.
- Scripting experience with Python and/or Bash.
- Strong analytical, debugging, and problem‑solving skills.
- Self‑motivated, independent, and a great teammate with excellent interpersonal skills.

**Ways to stand out from the crowd:**

- Deep familiarity with RDMA stacks (RoCE, InfiniBand) and low‑latency networking.
- Experience in high‑performance or large‑scale compute environments.
- Proven experience with distributed systems and scalability challenges.

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.42 Senior Firmware Performance Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Firmware Performance Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam |
| 경력 요건 | 5+ years of experience in performance analysis |
| 고용형태 | Full time |
| 게시일 | 2026-10-14 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Engineer_JR2021053-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Engineer_JR2021053-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking a highly skilled Senior Performance Engineer to join our Performance and R&D organizations. In this role, you will help build and evolve systems that support performance analysis, telemetry, and optimization for large-scale GPU- and CPU-based clusters used in AI and high-performance computing environments. You will work closely with hardware, networking, firmware, and software teams to collect, analyze, and interpret performance data from live systems. This is a fast-paced R&D environment where system behavior and requirements evolve rapidly, requiring adaptable engineering solutions and strong analytical thinking.

**What you’ll be doing:**

- Profile, benchmark, and analyze AI and HPC workloads on GPU and CPU clusters
- Explore performance characteristics of high-performance networking and collective communications (e.g., NCCL, RDMA, MPI, RoCE)
- Identify performance bottlenecks across networking, compute, memory, and system architecture
- Develop and enhance performance analysis, benchmarking, and diagnostic tools
- Define performance test plans and establish expectations for new technologies and platforms
- Collaborate across hardware, firmware, networking, systems, and software teams to provide actionable performance insights
- Support telemetry collection and data refinement efforts to enable accurate performance analysis
- Maintain high standards for data quality, reproducibility, and traceability of performance results

**What we need to see:**

- B.Sc. or M.Sc. in Computer Science, Computer Engineering, Software Engineering, or equivalent experience
- 5+ years of experience in performance analysis, systems engineering, or HPC/AI infrastructure
- Demonstrated expertise in performance analysis skills and methodologies
- Hands-on experience with high-performance networking (RDMA, MPI, NCCL, congestion control)
- Strong understanding of system performance metrics (latency, throughput, resource utilization)
- Exposure to hardware, firmware, or embedded telemetry environments
- Strong analytical, problem-solving, and communication skills
- Ability to work effectively in cross-functional, fast-paced R&D teams

**Ways to stand out from the crowd:**

- Knowledge of CUDA, NCCL internals, and congestion control algorithms
- Deep system-level understanding of CPU architectures, GPUs, HCAs, memory, and PCIe
- Experience with NVIDIA GPUs, CUDA, and deep learning frameworks such as PyTorch or TensorFlow
- Experience with cloud platforms
- Proficiency in Python; experience with Bash and C/C++ is a plus as well as a strong experience working in Linux environments

### 3.43 Senior Product Security Lead – NVIDIA Jetson

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Product Security Lead – NVIDIA Jetson |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 12+ years in security engineering |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Security-Lead---NVIDIA-Jetson_JR2025433 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Security-Lead---NVIDIA-Jetson_JR2025433 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

Join NVIDIA, where innovation opens doors! We need a Senior Product Security Lead to direct product-security strategy and delivery for NVIDIA Jetson, Linux for Tegra (L4T), and the JetPack software platform. Jetson drives next-generation robotics, autonomous machines, and edge-AI products. This role plays an important part in making sure these products stay secure, maintainable, and production-ready throughout their lifecycles. You will lead full product security for Jetson, covering architecture, development, release, vulnerability response, and customer productization. The position brings together security efforts across NVIDIA's silicon, firmware, OS, platform, and application teams and partners with key customers to set security responsibilities and guarantee production readiness.

**What you'll be doing:**

- Oversee and guide the entire product security strategy and roadmap for Jetson, L4T, and JetPack—from initial architecture and development through rollout and post-launch support—while establishing well-defined product-level security mandates, structural principles, release benchmarks, and lifecycle methodologies.
- Embed secure-by-design principles across firmware, boot software, the Linux kernel, device drivers, system software, containers, and platform services by providing hands-on security engineering mentorship and partnering with silicon, firmware, manufacturing, and platform-security teams on core capabilities (e.g., secure boot, hardware roots of trust, key provisioning, device identity, debug security, trusted execution, rollback protection, and secure update).
- Lead threat analysis and vulnerability assessments—including TAVA, threat modeling, risk analysis, attack-surface analysis, and security architecture reviews—while coordinating the triage and resolution of security findings with NVIDIA PSIRT and engineering teams to assess impact, prioritize risk, and drive mitigations to closure.
- Support NVIDIA and customer readiness for cybersecurity regulations, such as the EU CRA, by identifying technical gaps and coordinating evidence. Clarify shared responsibilities and work closely with legal, compliance, and cybersecurity teams on regulatory interpretation.
- Coordinate the creation and upkeep of product-security materials, including SBOMs, security white papers, secure-deployment mentorship, vulnerability-management documentation, and customer-facing security collateral.
- Serve as the primary product-security contact for Jetson engineering teams, program management, NVIDIA PSIRT, internal application teams, and selected strategic customers and partners.
- Develop scalable processes, reusable mentorship, and foundational security standards to align multiple development teams.
- Define and track operational metrics covering vulnerability response, security-requirement coverage, remediation progress, security collateral generation, and overall product-release readiness.

**What we need to see:**

- Bachelor’s or Master’s degree, or equivalent experience, in Computer Science, Electrical/Computer Engineering, Cybersecurity, or a related field. Applicants must have 12+ years in security engineering. At least 3 years should be in product-security, platform-security, security-architecture, or technical leadership.
- Experience securing complex embedded, Linux, robotics, edge-computing, automotive, or system-on-chip platforms, with a strong understanding of low-level systems software such as firmware, bootloaders, kernels, device drivers, system services, and containers.
- Solid platform-security fundamentals, including secure boot, roots of trust, trusted execution, key management, cryptography, secure provisioning, debug protection, and secure software update.
- Practical experience with threat modeling, security architecture reviews, vulnerability assessments, risk analysis, and security-requirement development.
- Experience integrating security practices into the software development lifecycle, encompassing code analysis, dependency management, vulnerability scanning, SBOM generation, and remediation workflows.
- Lead and influence across organizations without direct authority. Growing in a global engineering environment with competing product and release priorities.
- Excellent written and verbal communication skills, with the ability to explain complex security risks across engineers, executives, customers, and non-security partners.

**Ways to stand out from the crowd:**

- Hands-on experience with NVIDIA Jetson, Tegra, L4T, JetPack, or similar ARM-based embedded platforms within robotics, industrial systems, autonomous machines, automotive, or edge AI.
- Worked with CRA and security frameworks like NIST SSDF, IEC 62443, ISO/SAE 21434, ISO/IEC 27001, or ETSI EN 303 645. These covered lifecycle documentation, vulnerability handling, and regulatory evidence.
- Experience handling coordinated vulnerability disclosures, CVEs, embargoed responses, software-supply-chain security, open-source dependencies, container security, signing, attestation, and build provenance.
- Experience in C, C++, Python, or related programming languages for embedded systems and security analysis, accompanied by a background in developing customer-facing security white papers, guides, and threat assessments.
- Demonstrated ability to balance strong security principles alongside platform performance, power, and lifecycle requirements. You identify urgent findings and systemic risks to promote durable improvements across organizational boundaries and customer production deployments.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 232,500 USD – 442,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.44 Senior Software Engineer, BlueField platform

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, BlueField platform |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv (+ Israel, Yokneam) |
| 경력 요건 | 12+ years in embedded |
| 고용형태 | Full time |
| 게시일 | 2026-11-27 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--BlueField-platform_JR2024932 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--BlueField-platform_JR2024932 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are looking for a Senior Software Engineer to provide broad technical leadership for BlueField ARM processor platform boot, from early firmware through Linux login. Do you enjoy looking beyond the problem in front of you and asking how technology, tools, and engineering methods should evolve for the next generation of products? This is an opportunity to have an impact well beyond individual features! We value technical depth, curiosity, and practical innovation, and we want this role to help raise the technical capabilities of the entire organization. This senior individual-contributor position spans firmware, kernel, architecture, and product teams. You will help drive current product development while also shaping future technical direction, introducing new tools and methods, and improving how our teams develop, debug, validate, and understand complex systems.

**What you'll be doing:**

- Own the technical strategy and roadmap for BlueField platform boot integration, from early firmware through Linux login.
- Set the technical direction for platform boot integration in partnership with the architecture team, experienced domain experts, product teams, and firmware partners.
- Lead the most complex cross-layer technical issues and drive technical decisions with architecture and domain experts on reliability, security, performance, recovery, and platform readiness.
- Define the operating model for boot integration: interface contracts, qualification criteria, release decisions, technical risk management, and escalation paths across organizations.
- Identify and assess emerging technologies, development methods, and tools. Drive adoption where they improve product capability, quality, engineering efficiency, or time to debug.

**What we need to see:**

- Bachelor's degree or equivalent experience in Computer Science, Computer Engineering, Electrical Engineering, or a related field, with 12+ years in embedded, firmware, or Linux system software.
- Deep knowledge of ARM platform boot, including firmware, ATF, UEFI, bootloaders, Linux kernel bring-up, device tree, platform initialization, and userspace handoff.
- A record of leading difficult cross-organizational projects from definition through delivery, including decisions with material product or schedule impact.
- Experience influencing architecture and product direction through technical judgment, without relying on direct management authority.
- Strong C skills and practical experience with Linux development, debugging, and hardware/software integration.

**Ways to stand out from the crowd**

- Hands-on experience with ATF, UEFI/EDK II, Linux kernel, or complex ARM SoC/server boot flows.
- Experience with secure boot, measured boot, provisioning, firmware update, or recovery flows.
- Experience building automated test, simulation/emulation, observability, or failure-triage infrastructure.
- Experience introducing tools or engineering practices that significantly improved team efficiency or technical capability.
- Knowledge of PCIe, I2C/I3C, SPI, SMBus, BMC interactions, reset and power sequencing, and server-platform interfaces.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com](http://www.nvidiabenefits.com) 

NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.45 Senior Software Engineer, Embedded Platform Middleware — Automotive and Robotics

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, Embedded Platform Middleware — Automotive and Robotics |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 8+ years of relevant software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Embedded-Platform-Middleware---Automotive-and-Robotics_JR2022103 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Embedded-Platform-Middleware---Automotive-and-Robotics_JR2022103 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. Today, we're tapping into the unlimited potential of AI to define the next era of computing — where our GPUs act as the brains of computers, robots, and self-driving cars that understand the world. Doing what's never been done before takes vision, innovation, and the world's best talent. As an NVIDIAN, you'll be immersed in a diverse, supportive environment where everyone is inspired to do their best work.

Join NVIDIA's Embedded Platform Middleware team [NvSci Team] — the group building the foundational system software that enables safe, high-performance data sharing and synchronization across GPUs, CPUs, and specialized accelerators on NVIDIA DRIVE (autonomous vehicles) and Jetson (robotics & edge AI) platforms. Our middleware is the connective tissue that lets millions of safety-certified devices move data at silicon speed — deterministically, securely, and at scale. We work at the intersection of low-level systems software, safety-critical engineering, and ground breaking accelerator hardware. If you love shipping code that runs in real cars and real robots, this is your team.

**What You'll Be Doing:**

- Design and evolve middleware APIs for buffer sharing, cross-engine synchronization, streaming, and inter-process communication — with a relentless focus on developer experience, simplicity, and long-term maintainability.
- Lead end-to-end feature development that meets stringent automotive safety and security standards (ISO 26262, ASPICE, ISO 21434), aligned with product roadmaps and release cycles.
- Optimize performance in resource-constrained embedded environments; partner closely with hardware and firmware engineers to co-design solutions that unlock the full potential of NVIDIA accelerators.
- Drive technical direction across teams — collaborate with CUDA, graphics, camera, and AV framework engineers to simplify system architecture and elevate the platform.
- Modernize how we build software — introduce automation, static analysis, fuzzing, and generative-AI tooling to improve on reliability, velocity, and scalability.
- Mentor and influence — help grow the technical depth of the team and represent the platform in cross-org design discussions.

**What We Need to See:**

- BS or MS in CS, CE, EE, or related field — or equivalent experience.
- 8+ years of relevant software development experience.
- Strong proficiency in C and modern C++.
- Deep experience with embedded systems and system architecture — multi-threaded software spanning CPUs, accelerators, and heterogeneous chips.
- Strong understanding of operating systems internals: memory management, synchronization primitives, IPC, and drivers.
- Hands-on experience with the Linux kernel (drivers, subsystems, or kernel-space development).
- Experience delivering safety-critical software — ISO 26262, DO-178C, IEC 61508, or equivalent certified-software development processes.
- Proven track record of driving solutions from concept to production in cross-functional, distributed teams.

**Ways to Stand Out from the crowd:**

- Experience with automotive cybersecurity (ISO 21434) or ASPICE processes.
- Familiarity with QNX, Integrity, or other RTOSes.
- Background in GPU programming, CUDA, Vulkan, or graphics/compute driver stacks.
- Contributions to middleware, HAL layers, or system libraries at production scale.
- Experience with MISRA C/C++, Coverity, fuzzing, or formal verification.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.46 Senior Software Firmware Architect, Host Management

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Firmware Architect, Host Management |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv (+ Israel, Raanana; Israel, Yokneam) |
| 경력 요건 | 12+ years of experience in system software |
| 고용형태 | Full time |
| 게시일 | 2026-08-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Firmware-Architect--Host-Management_JR2022470 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Firmware-Architect--Host-Management_JR2022470 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Senior Software/Firmware Architect to join NVIDIA’s Host Management group. The architect will develop the next-generation management solutions for NVIDIA networking infrastructure environments. We are a team that values technical depth, clear ownership, and respectful collaboration. We believe great architecture is built through curiosity, rigorous thinking, and close partnership across disciplines. We welcome architects who bring different perspectives, ask hard questions, and want to build systems that matter at scale.

Our team handles the software and firmware that support host management flows throughout platform control software, baseboard management controllers, hardware interfaces, data monitoring, restoration processes, energy regulation, module management, and system orchestration. In this role, you will develop architecture, lead multi-departmental teams, and convert complex platform requirements into scalable, reliable, production-ready solutions.

**What you will be doing:**

- Lead architecture definition for Host Management SW and FW across NVIDIA networking platforms
- Define system flows across host software, embedded firmware, BMC, device firmware, and hardware interfaces
- Guide the development of architecture for telemetry, recovery, power management, module management, firmware update flows, and control protocols
- Convert product, customer, and platform needs into clear technical specifications and implementation plans
- Work closely with SW, FW, HW, validation, program, architecture, and customer-facing teams
- Provide technical leadership to engineers implementing complex cross-domain features
- Own architecture documentation and communicate technical direction clearly to engineering and leadership

**What we need to see:**

- B.Sc. or M.Sc. in Computer Science, Electrical Engineering, Computer Engineering, or equivalent experience
- 12+ years of experience in system software, firmware, embedded systems, platform management, or networking systems
- Strong background in SW/FW architecture for complex systems
- Deep understanding of firmware, embedded software, Linux, BMC, host interfaces, and system-level debug
- Experience with protocols or technologies such as PLDM, MCTP, NC-SI, PCIe, I2C, USB, CMIS, Ethernet, InfiniBand, or NVLink
- Strong communication skills and experience writing architecture documents, specifications, and technical proposals

**Ways to stand out from the crowd:**

- Experience with NVIDIA networking products, DPUs, NICs, Switches, CPO/NPO, or hyperscale data center platforms
- Background in host management, BMC architecture, platform firmware, data monitoring, system restoration, power/thermal management, or module management
- Experience defining SW/FW interfaces across large multi-team programs
- Hands-on background in bring-up, validation, production debug, or customer issue resolution
- Track record of leading architecture from early definition through successful product delivery

### 3.47 Senior System Software Engineer - Tegra

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - Tegra |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 8+ years of experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Tegra-Diagnostic-Software-Engineer_JR2011805 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Tegra-Diagnostic-Software-Engineer_JR2011805 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are now hiring a System Software Engineer to join the NVIDIA's System Software group focusing on Tegra Diagnostics. You will join a dynamic crew that builds and maintains software for complex heterogeneous computing systems that power sophisticated server/auto/embedded products used in ground breaking of diverse AI, HPC, and accelerated computing workloads. We have some of the best engineers in the world conceptualizing and taking these products to the finish line and these outstanding engineering teams are rapidly growing. If you're a creative software engineer with a real passion for developing products with new technology, we want to hear from you.

**What you’ll be doing:**

- Develop drivers/tests and frameworks that can most efficiently stress the SOC/System and to see them through the full software development lifecycle. This can include working in user-space, kernel, firmware or boot software of SOC.
- Participating in overall system architecture analysis and collaborate with internal software teams and define/design use cases that can push the SOC/system to hit limits of power, noise patterns and bandwidth metrics
- Spearhead various initiatives to improve efficiency, robustness and user friendliness of the software we deliver for design validation, thermal & power characterization, manufacturing screening, and external customers bring up.
- Understand and participate in the debug /root cause analysis of very complex data center module/rack level failures. Recommend remediations and drive SW architecture improvements when applicable.
- Communicate optimally with various teams throughout the company, as well as customers and partners.

**What we need to see:**

- BS/MS in EE/CS or equivalent experience.
- 8+ years of experience
- Strong C/C++ programming skills and object-oriented programming skills.
- Experience with low level / driver level programming.
- Understanding of processor architecture fundamentals, preferably arm.
- Strong problem-solving and debugging skills.
- Strong communication, interpersonal and planning skills.

**Ways to stand out from the crowd:**

- Knowledge of Linux kernel internals.
- Knowledge of Server / PC system architecture.
- Experience in Pre-Silicon / Post-Silicon bringup planning and execution of complex SoCs and platforms
- Consistent record of learning new technologies on the job in a time-bound manner.
- Experience working in teams on large SW project

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.48 Senior System Software Engineer - Tegra MODS

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - Tegra MODS |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 5+ years of experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-05 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer---Tegra-MODS_JR2028565 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer---Tegra-MODS_JR2028565 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are now looking for a Senior System Software Engineer to work in our Tegra system software group. The best candidates will have excellent C/C++, a thorough understanding of operating systems and kernel programming, a good understanding of computer architecture. You will join a dynamic crew that builds and maintains software for complex heterogeneous computing systems that power automotives. We have some of the best engineers in the world conceptualizing and taking these products to the finish line and these outstanding engineering teams are rapidly growing. If you're a creative software engineer with a real passion for developing products with new technology, we want to hear from you.

**What you’ll be doing:**

- Develop drivers/tests and frameworks that can most efficiently stress the SOC/System and to see them through the full software development lifecycle. This can include working in user-space, kernel, firmware or boot software of SOC.
- Participating in overall system architecture analysis and collaborate with internal software teams and define/design use cases that can push the SOC/system to hit limits of power, noise patterns and bandwidth metrics
- Spearhead various initiatives to improve efficiency, robustness and user friendliness of the software we deliver for design validation, thermal & power characterization, manufacturing screening, and external customers bring up.
- Understand and participate in the debug /root cause analysis of very complex data center module/rack level failures. Recommend remediations and drive SW architecture improvements when applicable.
- Communicate optimally with various teams throughout the company, as well as customers and partners.

**What we need to see:**

- BS/MS in computer science or other related fields
- Strong C/C++ programming skills.
- 5+ years of experience
- Familiarity with SOC architecture, and ability to work close to the hardware.
- Strong problem-solving and debugging skills.
- Excellent communication and planning skills.

**Ways to stand out from the crowd:**

- Solid understanding of ARM platform and Linux Kernel internals
- Experience in Pre-Silicon / Post-Silicon bringup planning, system validation testing, and execution of complex SoCs and platforms.
- Consistent record of learning new technologies on the job in a time-bound manner.
- Experience working in teams on large SW projects as well as an understanding of SW product release lifecycle

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and talented people in the world working for us and, due to unprecedented growth, our elite engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you!

### 3.49 Senior System Software Engineer – Linux-Tegra Power Management and Performance Optimization

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer – Linux-Tegra Power Management and Performance Optimization |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 8+ years of software development experience with a significant focus on Linux |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Linux-Tegra-Power-Management-and-Performance-Optimization_JR2025923 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Linux-Tegra-Power-Management-and-Performance-Optimization_JR2025923 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA's invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. Today, we are increasingly known as “the AI computing company”. We are looking to grow our company, and grow our teams with the smartest people in the world.

**What you’ll be doing:**

- You will work with ground breaking technologies for the Tegra SoC and various NVIDIA embedded platforms
- Implement power and thermal management software features in Linux Kernel and user space
- Collaborate with power architects, hardware and software engineers on platform power estimation and optimization
- Optimize the software stack to improve performance, efficiency, and responsiveness for edge AI and robotics use cases. Focus on improving compute and memory utilization, reducing latency and power consumption, and tuning system-level performance to deliver reliable and scalable AI workloads across demanding real-world edge environments.

**What we need to see:**

- MS in CS, CE, EE, Systems Engineering or related software/hardware engineering major, or equivalent experience
- 8+ years of software development experience with a significant focus on Linux
- Excellent C programming/debugging skills within Linux kernel and user space software
- Background with working on embedded systems and ARM processor specific
- System-level debugging experience and problem-solving skills
- Excellent communication skills

**Ways to stand out from the crowd:**

- Understanding of the Linux power and thermal management features (scheduler, dynamic frequency scaling, runtime power management, suspend to RAM, thermal-zones ..etc), factors influencing power efficiency at chip and platform.
- Experience in working with the Linux and open-source software communities

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the most desirable employers in the world. We have some of the most experienced and hardworking people in the world working for us. If you are creative, autonomous and love a challenge, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 187,500 USD – 364,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.50 Senior System Software Engineer, GPU Firmware

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, GPU Firmware |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru (+ India, Pune) |
| 경력 요건 | 5+ years’ experience in developing device BIOS |
| 고용형태 | Full time |
| 게시일 | 2026-10-28 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--GPU-Firmware_JR2028136 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--GPU-Firmware_JR2028136 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Do you enjoy hacking and tinkering at the lowest levels of software? Are you capable of designing and implementing clever firmware solutions in heavily resource-constrained environments? If so, you’re primed to help develop the boot software that powers the world’s best GPUs. We are searching for a top-notch software engineer to fill a challenging, yet fun role on our GPU Firmware team. You will be joining a team whose primary mission is solving the intricate enigma of securing and innovating the boot process for our GPUs, while dealing with the formidable constraints of boot-time and storage space. Every. Byte. Counts.

This is your chance to create waves in the industry while directly working with and alongside some of the most top-valued diverse minds in the GPU business. Your goal will be to shape the future of GPU technologies doing exactly what you enjoy: solving puzzles. If this sounds interesting and you’re up for the task, we’d certainly like to hear from you!

**What you’ll be doing:**

- Design, develop, test, debug, and optimize GPU firmware throughout the entire GPU lifecycle.
- Design and implement creative solutions for boot software.
- Collaborate with hardware, software, and business teams to transform new firmware features from idea to reality.
- Interact with leading OS and PC vendors to improve and innovate on the startup experience.
- Improve team software process and core infrastructure via projects dealing with build systems and regression farms.
- Continuously evaluate and improve security for firmware that functions as a root of trust for flash and boot security.
- Evaluate and improve control-plane and management interfaces of the GPU
- Work with hardware teams to improve NVIDIA’s GPU hardware security, manageability, etc.

**What we need to see:**

- BS or MS degree or equivalent experience in EE/CS/CE.
- 5+ years’ experience in developing device BIOS, firmware, or other low-level software.
- Strong C skills.
- Even stronger communication skills.
- Sense of humor heavily encouraged, but not required.
- Deep understanding of software process.
- Secure software fundamentals including cryptography, authentication/attestation, chains of trust, and understanding of common SW security vulnerabilities.
- Easy to work with, as you’ll constantly work closely with both hardware designers and other software engineers to design, develop, and debug functional (and non-functional!) aspects of GPU subsystems.

**Ways to stand out from the crowd:**

- Experience in x86 assembly and in-depth knowledge of the PC architecture.
- Expertise with RISCV and other microarchitectures.
- Proficient with PCI/PCIe architecture.
- Experience working on protocols like MCTP, PLDM, SPDM, etc
- Good knowledge on developing for UEFI environments.

We are widely considered to be one of the technology world’s most desirable employers, and as a result have some of the most brilliant and talented people in the world working for us. If you're clever, creative, and driven, we'd love to have you join the team.

### 3.51 Senior System Software Engineer, Platform - Server Embedded Firmware

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Platform - Server Embedded Firmware |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years of experience in low level microcontroller Firmware development on em |
| 고용형태 | Full time |
| 게시일 | 2026-12-09 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Platform---Server-Embedded-Firmware_JR2028401 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Platform---Server-Embedded-Firmware_JR2028401 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s invention of the GPU in 1999 fueled the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. Today, we are increasingly known as “the AI computing company.” We're looking to grow our company, and form teams with the smartest people in the world.

Are you ready to change the next generation of computing? Join us at the forefront of technological advancement.

**What you’ll be doing:**

- Design and implement Microcontroller Firmware for GPU Server platforms, focusing on but not limited to ARM M-class microcontrollers.
- Develop C/C++ server manageability features in an RTOS embedded-optimized environment.
- Perform hands-on work with microcontroller firmware bring-up, debugging, performance analysis, and coding manageability features for NVIDIA’s Server platforms.
- Develop embedded management software to enable reporting and connectivity between server management devices.
- Implement register-based communication and DMTF standard messaging protocols for seamless interaction between BMC, GPUs, switches, memory, I/O expanders, sensors, and local microcontroller peripherals.
- Design a highly portable microcontroller framework that will be implemented across a wide variety of server management subsystems. Develop and review code, write and review design documents, and collaborate with team members to meet product requirements.
- Instrument code for maximum coverage, automate unit tests, maintain detailed test case reports, and provide software quality reports based on static analysis, code coverage, and microcontroller load.
- Collaborate with security and hardware teams to ensure code aligns with security goals and influence hardware design and architecture review. Develop performance-optimized active monitoring BMC solutions using DMTF Standards such as MCTP, Redfish, SPDM, and PLDM specifications.

**What we need to see:**

- A Bachelor of Science Degree (or higher) in Electrical Engineering or Computer Science or equivalent experience.
- 5+ years of experience in low level microcontroller Firmware development on embedded microcontrollers using Zephyr or FreeRTOS
- Demonstrated experience in developing BMC and/or microcontroller firmware for managing CPU, GPU, Network and Storage Devices.
- Experience with the following embedded interfaces - USB and I3C. Sound experience working with ARM Integrated Development Environments (IDE), debuggers, logic and protocol analyzers, and oscilloscopes.
- A deep understanding of interrupt schemes, multi-threading, DMA, memory management, and working in resource restricted embedded environments.
- Strong embedded programming and scripting skills using C/C++, Bash, Python, Go, etc.
- Experience reviewing and using hardware schematics, reference manuals, and datasheets for embedded development.
- Expertise working with server manageability protocols such as MCTP, PLDM, SPDM, SMBUS, and OCP recovery.
- Solid understanding of Linux fundamentals, various distributions, packages, upgrade mechanisms, and image building/deployment.

**Ways to stand out from the crowd:**

- Hands on background working with microcontroller embedded firmware development and OOB management
- Hands-on experience implementing MCTP stack in embedded environments or FPGA. Contributor to industry groups like Open Compute, OpenBMC, DMTF and open source.
- Expertise in system software and platform security for x86/ARM based Rack/Blade server systems.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 13, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.52 Software Embedded Engineer, DOCA

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Software Embedded Engineer, DOCA |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv (+ Israel, Yokneam) |
| 경력 요건 | 3+ years of experience in writing programs using C/C++ |
| 고용형태 | Full time |
| 게시일 | 2026-11-03 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Software-Embedded-Engineer--DOCA_JR2027291-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Software-Embedded-Engineer--DOCA_JR2027291-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are seeking a highly motivated Software Engineer with expertise in embedded software development to join our Data Processing Unit (DPU) Software Group. We are looking for a candidate with the ability to thrive in an environment with sophisticated software and hardware designs, take ownership and lead the SW development of key components of the DPU. The role includes working closely with HW, FW, and SW teams all over the world, and take our product to next level.

**What you’ll be doing:**

- Design and develop high performance networking solutions based on NVIDIA's outstanding Bluefield networking cards hardware
- Engage closely with customers and partners.
- Collaborate with multiple teams in our multi-functional environment on developing new features/improvements.
- Stay up to date with industry best practices, new technologies, and emerging trends in software verification.
- Write fast, effective, maintainable, reliable and well documented code
- Innovate! Bring NVIDIA's DPU products to shine in customer's view

**What we need to see:**

- Bachelor's degree in Computer Science, Software Engineering, or a related field (or equivalent work experience)
- 3+ years of experience in writing programs using C/C++
- Experience with embedded SW development
- Good background in designing, implementing, and debugging Software
- Experience in development under a Linux environment
- Strong design, coding, analytical and problem-solving skills
- Ability to work concurrently with multiple groups in the organization
- Creative, motivated, and value driven person

**Ways to stand out from the crowd:**

- Experience with networking applications and protocols
- Expertise in driver development along with deep knowledge of modern C++ programming
- Proficiency in Python development
- Background in BMC, UEFI, Secure Boot, U-Boot, ATF, and Yocto
- Previous experience working closely with hardware and board design teams

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you. NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.53 Software Engineer, NIC firmware

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Software Engineer, NIC firmware |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam |
| 경력 요건 | 3+ years of experience in FW or embedded SW |
| 고용형태 | Full time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Engineer--NIC-firmware_JR2030599 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Engineer--NIC-firmware_JR2030599 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a talented experienced Firmware Engineer to join our Software Networking team. The team develops cutting edge networking features for AI, cloud, HPC and storage. We drive the data growth of the world’s biggest companies. With talented engineers around the globe, the work environment is dynamic, meaningful and fast paced.

##### **What you will be doing:**

- Work closely with the architecture and different software design teams.
- Implement new features in the core of NVIDIA NIC firmware.
- Implement verifiers for advanced features in our Firmware testing environment.
- Gain a deep understanding of system debug, networking technology and stacks, as well as the HW/FW/SW relationship.
- You will learn how a big software project is operated, maintained, qualified and released, and how Hardware and Firmware are developed.

##### **What we need to see:**

- Bachelor's degree in Computer Science/Engineering, or equivalent experience.
- 3+ years of experience in FW or embedded SW.
- Strong C/C++ capabilities.
- Excellent understanding of data structures and algorithms fundamentals.
- Well-rounded engineering skills, including technical investigation, design, testing, and agile software engineering process.
- Excellent written and oral communication skills (English).

##### **Ways to stand out from the crowd:**

- Motivated and independent with strong interpersonal skills
- Knowledge of Network Protocols L2/L3/L4 – Ethernet / IP / TCP / UDP.
- Real time programming.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative and autonomous, we want to hear from you! In 2020, NVIDIA acquired Mellanox, a leading supplier of end-to-end Ethernet and InfiniBand intelligent interconnect solutions and services for servers, storage, and hyper-converged infrastructure. Mellanox intelligent interconnect solutions increase data center efficiency by providing the highest throughput and lowest latency, delivering data faster to applications and unlocking system performance.

NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.54 Software Technical Lead - BlueField Platform

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Software Technical Lead - BlueField Platform |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv (+ Israel, Yokneam) |
| 경력 요건 | 12+ years of experience in embedded |
| 고용형태 | Full time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 펌웨어·부트·BSP·BMC |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/BlueField-Platform-Technical-Lead_JR2029293 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/BlueField-Platform-Technical-Lead_JR2029293 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a BlueField Platform Tech Lead — a senior individual contributor who will own the end-to-end technical architecture of the BF platform stack. This role is the single authoritative voice across both the ARM SoC / boot firmware layer (ATF, UEFI, Linux bring-up) and the BMC layer (Yocto, embedded Linux, platform management). You will guide current BlueField generations and set the technical direction for future ones. Do you enjoy leading the whole system rather than one piece of it, and making the decisions that keep it working together? This position is for you.

**What you’ll be doing:**

- Own the end-to-end technical architecture and roadmap for the BlueField platform. This covers SoC boot, platform firmware (ATF/UEFI), the DPU BMC, and the interfaces between the DPU, the host and the BMC.
- Set the platform’s technical direction with architecture, hardware, NIC firmware, software stack and product teams. Make sure decisions stay consistent across BlueField generations and product variants.
- Define and maintain platform interface contracts, including boot and reset flows, firmware update and recovery, platform management (Redfish, PLDM, MCTP, IPMI), and BMC–SoC communication.
- Own platform security architecture together with the security teams: secure boot, measured boot, attestation, key and provisioning flows, and secure firmware update.
- Act as the technical lead for new silicon and board bring-up. Assess hardware issues, define workarounds, and drive readiness criteria for achievements and releases.
- Serve as the technical reference for customers and partners. Translate platform requirements and use cases into architecture and design decisions.
- Assess emerging technologies, standards, tools and development methods, such as automation, emulation/simulation, observability and failure triage. Drive adoption where they improve product quality, engineering efficiency or time to debug.
- Raise the organization’s technical skills through build reviews, technical mentorship and collaborative discussions.

**What we need to see:**

- A bachelor’s degree or equivalent experience in Computer Science, Computer Engineering, Electrical Engineering or a related field.
- 12+ years of experience in embedded, firmware or Linux system software.
- Deep expertise in at least one of the two domains, and solid working knowledge of the other: 1) ARM platform boot: ATF, UEFI/EDK II, bootloaders, Linux kernel bring-up, device tree/ACPI, platform initialization. 2) BMC and platform management: OpenBMC, Redfish interface, PLDM protocol, MCTP communication, IPMI standards, firmware update flows.

- A strong grasp of platform security principles, including secure boot, chain of trust and firmware security.
- A record of leading difficult cross-organizational technical projects from definition through delivery, including decisions with material product or schedule impact.
- Experience influencing architecture and product direction through technical judgment, without relying on direct management authority.
- Strong C skills and practical experience in Linux development, debugging, and hardware/software integration.
- Excellent communication and technical presentation skills, including with customers and senior stakeholders.

**Ways to stand out from the crowd:**

- Hands-on experience with both ARM SoC/server boot flows (ATF, UEFI) and BMC software (OpenBMC, Yocto).
- Experience with trusted boot processes, attestation (SPDM), provisioning, firmware update or recovery architectures.
- Knowledge of server-platform interfaces: PCIe, I2C/I3C, SPI, SMBus, NC-SI, and reset and power sequencing.
- Experience with DPU, SmartNIC or data-center server platforms, and with networking protocols.
- Experience building automated test, emulation, observability or failure-triage infrastructure, or introducing tools that clearly improved team efficiency.

NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.55 Distinguished Engineer – Data Center System Software Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Distinguished Engineer – Data Center System Software Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 20+ years in the area of System architecture and design |
| 고용형태 | Full time |
| 게시일 | 2026-12-05 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer---Data-Center-System-Software-Architect_JR1973423 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer---Data-Center-System-Software-Architect_JR1973423 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA data center systems, such as DGX and HGX, have become core to NVIDIA's rapidly growing enterprise and cloud provider businesses. These platforms bring together the full power of NVIDIA GPUs, NVIDIA NVLink, NVIDIA InfiniBand networking, NVIDIA Grace CPUs, and a fully optimized NVIDIA AI and HPC software stack. We’re looking for a strong technical architect to own the end-to-end architecture of these products, at the system software level.

Including firmware, kernel drivers, operating systems, and user mode drivers. You will work with component leads internally and engage with industry leading cloud service providers on taking these products to market.

**What you’ll be doing:**

- Serve as the primary technical point of contact for major customers, leading technological discussions, defining KPIs, gathering requirements, and addressing complex technical queries.
- As a system software architect, lead technical innovation and strategic collaborations with major hyperscalers to architect next-generation data center products.
- Align NVIDIA's roadmap with major customers' requirements through direct engagement.
- Develop and drive adoption of new technologies and protocols.
- Make critical technical decisions in ambiguous situations, mitigating risks through left-shift strategies.

**What we need to see:**

- Deep expertise in scalable and performant server system architecture, focusing on SW/HW interfaces.
- Extensive experience with complex system software for accelerators (GPUs, DPUs, FPGAs).
- Mastery of system firmware (SBIOS, OpenBMC), embedded systems, and Linux kernel internals.
- Proficiency in Out-of-Band and In-Band management architectures, device management protocols (e.g., MCTP, PLDM, SPDM, RDE) and system management protocols (Redfish, IPMI).
- Extensive knowledge of networking technologies and protocols, including TCP/IP, Ethernet, InfiniBand, as well as advanced switching and routing concepts
- Experience collaborating with platform security experts to define tradeoffs between security and ease of use.
- Demonstrated success in leading complex, cross-functional projects to completion, showcasing the ability to influence and achieve results without direct authority in large-scale, collaborative environments. Demonstrable experience in implementing left shift strategy to de-risk program execution.
- BS or MS degree in Computer Science, Electrical Engineering or related field (or equivalent experience).
- 20+ years in the area of System architecture and design.

**Ways to stand out from the crowd:**

- Knowledge of cloud and cluster level deployment and management systems. Participation and contributions in standards bodies such as OCP and DMTF.
- Familiarity with NVIDIA HPC programming models and libraries (CUDA, cuDNN, DOCA)
- Knowledge of enterprise storage architectures and distributed parallel processing paradigms

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative, passionate and self-motivated, we want to hear from you!

NVIDIA’s invention of the GPU in 1999 fueled the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern deep learning — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. Today, we are increasingly known as “the AI computing company.” We're looking to grow our company and establish teams with the most thoughtful people in the world. Are you ready to change the next generation of computing? Join us at the forefront of technological advancement.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 360,000 USD – 650,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 9, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.56 Principal System Software Engineer - AV Platform

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal System Software Engineer - AV Platform |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 15+ years of substantial hands-on experience in systems software |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---AV-Platform_JR2018839 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---AV-Platform_JR2018839 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking a highly motivated Principal System Software Engineer to drive next-generation innovations in automotive platform software, system architecture, and performance engineering. In this highly visible technical leadership role, you will contribute directly to the architecture, development, optimization, and scaling of foundational software technologies powering NVIDIA automotive compute platforms.

You will work closely with hardware, architecture, kernel, AI, middleware, and platform teams to deliver high-performance, scalable, and safety-critical system software solutions. This role requires deep technical expertise, substantial proven hands-on engineering experience, and the ability to solve complex system-level challenges across the software stack.

**What you'll be doing:**

- Drive system software architecture and technical direction for next-generation automotive compute platforms.
- Lead performance optimization initiatives across CPU, GPU, memory, storage, networking, and platform subsystems.
- Design, develop, debug, and optimize low-level system software including kernel, drivers, middleware, runtime frameworks, and platform services.
- Collaborate closely with silicon, firmware, AI, and platform architecture teams to deliver optimized end-to-end solutions.
- Analyze complex system bottlenecks and develop scalable solutions to improve performance, reliability, determinism, and efficiency.
- Drive software bring-up, profiling, debugging, and performance tuning for new automotive platforms.
- Contribute hands-on to critical software development, architecture reviews, debugging, and system optimization efforts.
- Mentor engineers and help drive a culture of technical excellence, innovation, and execution.

**What We Need to See:**

- Bachelor’s, Master’s, or PhD in Computer Science, Computer Engineering, Electrical Engineering, or related field (or equivalent experience).
- 15+ years of substantial hands-on experience in systems software, embedded systems, platform software, kernel development, or performance engineering.
- Deep expertise in Linux system internals, kernel architecture, device drivers, and low-level system software development.
- Strong programming skills in C/C++ with experience in Python or scripting languages.
- Proven experience debugging and optimizing complex distributed or heterogeneous computing systems.
- Strong background in performance analysis and optimization across CPU, GPU, memory, storage, and interconnect subsystems.
- Experience with embedded Linux, RTOS, virtualization technologies, or multi-core system architectures.
- Demonstrated ability to lead technically while remaining deeply hands-on in development, debugging, and architecture activities.
- Experience collaborating across hardware and software organizations in highly matrixed environments.
- Strong communication, problem-solving, and technical leadership skills.

**Ways to stand out from the crowd:**

- Experience with automotive software platforms, ADAS, or autonomous driving systems.
- Familiarity with ISO 26262, AUTOSAR, ASPICE, or automotive cybersecurity frameworks.
- Experience with GPU-accelerated computing and AI/ML software platforms.
- Contributions to Linux kernel, open-source systems software, or performance tooling.
- Experience building scalable software architectures for centralized vehicle compute platforms.

##### AutonomousVehicles

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.57 Senior GPU System Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior GPU System Software Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 4+ years of relevant software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-12-10 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-System-Software-Engineer_JR2031309 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-System-Software-Engineer_JR2031309 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is searching for a creative and highly motivated engineer with expertise in system software to join the Tegra System Software organization. This position offers the opportunity to have real impact in a dynamic, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence.

**What you'll be doing:**

- Support development of (bare metal) firmware run on embedded microcontrollers within Nvidia GPUs.
- Collaborate with the hardware and software teams to architect new features and guide future development.
- Optimize software to improve system robustness, performance and security.
- Participate in testing new and existing firmware.
- Perform system bring-up, debug, and validation.
- Ensure compliance to functional safety standards (ISO 26262 and ASPICE). This includes defining requirements, architecture and design with end-to-end traceability, performing safety analyses - FMEA/DFA/FTA and ensuring code compliance to MISRA and Cert-C standards.

**What we need to see:**

- BS/BE/Btech or MS/ME/Mtech degree in Electronics/Computer Engineering, Computer Science, or related degree (or equivalent experience).
- 4+ years of relevant software development experience.
- Outstanding C programming and low-level driver experience.
- Understanding of the software development life-cycle, from requirements to testing closure and maintenance
- Familiarity with computer system architecture, microprocessors, and microcontroller fundamentals (caches, buses, DMA, etc).
- Familiarity with general HW concepts
- Excellent interpersonal skills and ability to collaborate with on-site and remote teams
- Strong debugging and analytical skills
- Self-starter and ability to work and communicate effectively across multiple geographies in a dynamic matrix organization

**Ways to stand out from the crowd:**

- Previous experience in firmware development for GPUs
- Understanding of GPU software kernel driver and firmware
- Experience in Pre-Silicon/Post-Silicon bring up of complex SoCs
- You can design simple systems that work reliably without needing much support
- SW development experience in accordance to ISO26262, ASPICE or similar standards

We are widely considered to be one of the technology world’s most desirable employers, and as a result have some of the most forward-thinking and hardworking people in the world working for us. So if you're clever, creative, and driven, we'd love to have you join the team.

### 3.58 Senior Linux Software Engineer - Chip System Software

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Linux Software Engineer - Chip System Software |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 12+ years of experience developing Linux system software or platform software |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Software-Engineer---Chip-System-Software_JR2023408 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Software-Engineer---Chip-System-Software_JR2023408 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

NVIDIA is seeking a Senior Software Engineer to join the Chip System Software team. The team develops Linux platform software for next-generation AI-RAN and Software-Defined RAN (SD-RAN) solutions, delivering production-ready software that integrates NVIDIA technologies with enterprise Linux distributions such as Canonical Ubuntu and Red Hat Enterprise Linux (RHEL). As a Senior Software Engineer, you will be responsible for building and maintaining the Linux software platform that powers NVIDIA AI-RAN and AI products. You will work across the complete software stack, including Linux distribution integration, software packaging, kernel and BSP validation, release engineering, and platform enablement. Working closely with Canonical, Red Hat, silicon vendors, and internal engineering teams, you will help deliver secure, reliable, and customer-ready software releases!

**What you'll be doing:**

- Build and maintain customer-ready Linux distributions, installation images (ISO), and software packages.
- Integrate NVIDIA software, drivers, and third-party components into Canonical Ubuntu and RHEL platforms.
- Develop and maintain build automation, CI/CD pipelines, and software release processes.
- Configure, integrate, and validate Linux kernels and BSPs for commercial SoC platforms.
- Troubleshoot and resolve Linux platform, kernel, driver, and software integration issues.
- Collaborate with Canonical, Red Hat, silicon vendors, and internal engineering teams to enable new platform capabilities.

**What we need to see:**

- Bachelor’s or Master’s degree in Computer Science, Computer Engineering, Electrical Engineering, or a related technical field or equivalent experience.
- 12+ years of experience developing Linux system software or platform software.
- Strong understanding of Linux operating systems, kernel architecture, and system internals!
- Experience with Linux package management (Debian/Ubuntu and/or RPM), software integration, and release engineering.
- Experience with Git, CI/CD pipelines, and software build systems.
- Experience debugging Linux kernel, boot, driver, or platform-related issues.
- Excellent problem-solving, communication, and collaboration skills.

**Ways to stand out from the crowd:**

- Experience with Canonical Ubuntu, Red Hat Enterprise Linux (RHEL), or other enterprise Linux distributions.
- Experience with Linux kernel configuration, BSP integration, or commercial SoC platforms.
- Experience working with hardware and software co-development teams.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 232,500 USD – 442,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.59 Senior Software Engineer - GPU and SOC

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer - GPU and SOC |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 12+ years of meaningful software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---GPU-and-SOC_JR2029706 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---GPU-and-SOC_JR2029706 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is searching for highly motivated, creative engineers to join the Platform Software team. You will work with a team of hardworking software engineers working on all aspects of SOC and system, and technology verticals. As someone who is hardworking and passionate about their craft, you will design key aspects of our SOC drivers, Firmware, BIOS, BSP, sophisticated CI/CD system, as well as collaborating with key partners and OEM customers. You should demonstrate the ability to excel in an environment with fast pace and agility.

**What you'll be doing:**

- Developing and triaging platform drivers which goes into SOCs
- Building sophisticated automation triage tools and, FW and OS-drivers issue packetizations
- Supporting OS driver development, bring up and triaging of Platform and Multimedia drivers
- Supporting the OEM ecosystem and providing innovative solutions
- Drive Startup and Shutdown Time KPIs goal & optimizations
- Supporting various ecosystems related verticals
- Full product lifecycle from pre-silicon to bringup to production, in products across different business verticals: FW and OS-driver verification on Pre-Silicon (emulation, simulation) platforms, Bring-up of FW & OS-drivers on silicon, Post-Silicon SW milestones execution and launching SW product.
- Be heavily involved in architecture definition and early modeling, simulation required to create our groundbreaking products
- Multiple opportunities to collaborate and communicate effectively with cross-functional teams from all around the globe

**What we need to see:**

- BS or MS degree in Computer Engineering, Computer Science, or equivalent experience with 12+ years of meaningful software development experience
- Strong understanding on ARM microarchitecture as well as understanding of ARM exception levels
- Strong understanding of Pre-OS Firmware, uP / subsystems Firmware and Software, peripherals
- Background in solving problems that apply to large complex systems deployed at scale.
- Strong C/C++ and Python programming skills as well as having shown initiative in pursuing independent coding projects
- Good understanding of ACPI as Device tree concepts
- Familiarity with computer system architecture, microprocessor, and microcontroller fundamentals (caches, buses, memory controllers, DMA, etc.)
- Strong Operating systems fundamentals with Kernel , Hypervisor experience on  Windows systems as well as Linux systems
- Hands on experience on debuggers like GDB, WinDBG as well compilers like GCC, MSVC, LLVM etc
- Good understanding of SOC architecture spanning across Boot, Security and OS

**Ways to stand out from the crowd:**

- Background and strength with sophisticated system-level issues (across SoC FW/SW, Platform FW, Windows/Linux OS drivers) debugging is invaluable
- Experience working on system level reliability and resiliency features.
- Familiarity with system level security concepts
- Experience with embedded system SW concepts.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative, passionate and self-motivated, we want to hear from you! NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 232,500 USD – 442,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.60 Senior System Software Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 8 + years of relevant systems software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-09 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer_JR2028433 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer_JR2028433 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are seeking a Senior Software Engineer to work in our CUDA system software team. You will have strong system software programming skills, a thorough understanding of operating systems and kernel programming, a deep understanding of hardware architecture, and excellent communication and planning skills. You will work closely with both hardware engineers and other software engineers to design, develop, debug and deploy many functional aspects of NVIDIA hardware and mobile system-on-chip (SOC) devices.

**What you'll be doing:**

You can expect be heavily involved through all aspects of development of our world-class products, ranging from design feedback, early modeling and simulation of hardware in pre-silicon environments, through early silicon bringup and finally deployment of features in production software that is delivered to end users. Be eager to learn about, and contribute to, the design of new compute and graphics drivers and new GPU architectures.

**What** **we** **need** **to** **see:**

- Bachelor or Masters of Science in Computer Science or Computer Engineering, (a PhD is a plus), with 8 + years of relevant systems software development experience
- You have excellent C programming skills, with strong knowledge of parallel programming
- Excellent knowledge of computer system architectures
- Low-level operating system knowledge a requirement
- You have experience with complex system-level development and debugging
- We would like to see applicants with a strong ability to multitask and perform well under pressure
- Self driven, with a focus on execution and quality, with great communication and planning skills.

**Ways** **to** **stand** **out** **from** **the** **crowd:**

- Engineers with CUDA experience are always a plus
- Hardware simulation, emulation, and bringup experience is desirable
- Kernel experience with Linux, Android, Chrome, or Windows systems is helpful

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people in the world working for us. If you're creative and autonomous, we want to hear from you!

### 3.61 Senior System Software Engineer - Automotive

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - Automotive |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | 5+ years of work experience in software development |
| 고용형태 | Full time |
| 게시일 | 2026-05-07 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer---Automotive_JR2017235 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer---Automotive_JR2017235 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a highly motivated Software Engineer to join its multi-layered, collaborative and fast-paced customer interfacing organization. In this role, you will be supporting our customers closely to adopt NVIDIA’s DRIVE OS software stack to the program requirements. This position requires a deep understanding of BSP, operating systems and device drivers, a strong experience in software development, ECU bring-up, profiling and debug, as well as excellent customer-facing and great teammate.

**What you’ll be doing:**

- Support the DRIVE OS part of the NVIDIA’s autonomous driving software stack.
- System & Vehicle Integration - Architecture & infrastructure for benches, HILs, SIL, Vehicle readiness for DC and Vehicle readiness for Function bringup
- Work closely with internal software groups to understand the requirements, design and implementation of the base software layer (Linux/QNX OS and device driver components).
- Support OEM customers to port DRIVE OS to their HW platform and ensure the program requirements and criteria are met.

**What we need to see:**

- BS Degree from a leading university or equivalent experience in an engineering or computer science related field (MS or PhD preferred).
- 5+ years of work experience in software development.
- Fundamental knowledge on SoC architectures and on-chip components.
- Understanding of autonomous vehicle system with sensors
- Strong knowledge of C/C++/Python, QNX and/or Linux OS.
- Understanding of CPU/GPU architectures, data structures, OS internals, multi-threading, inter-process communications, memory management techniques.
- Extensive hands-on experience in BSP porting and device driver internals.
- Knowledge and experience working in Multicore/heterogenous SoCs, camera/imaging/video/graphics/compute system.
- Prior experience of working in software development in complex automotive systems.
- Excellent communication and organization skills, with a logical approach to problem solving, good time management and task prioritization as well as interpersonal skills.
- Willingness to travel around worldwide to support NVIDIA partners.

**Ways to stand out from the crowd:**

- Experience with QNX OS for Safety (QOS).
- Background with autonomous vehicle system integration.
- Experience with Automotive SPICE and/or ISO26262 standards.
- Extensively supported customers both onsite and offsite.
- Self-motivated and work effectively across different functional teams.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative, hardworking and proactive, we want to hear from you! NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services.

### 3.62 Senior System Software Engineer - GPU

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - GPU |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Hyderabad (+ India, Bengaluru; India, Pune) |
| 경력 요건 | 5+ years of experience developing system software |
| 고용형태 | Full time |
| 게시일 | 2026-10-30 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/Senior-System-Software-Engineer---GPU_JR2028568 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Hyderabad/Senior-System-Software-Engineer---GPU_JR2028568 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an outstanding Senior System Software Engineer to join our Display Driver team. You will develop production-quality system software for next-generation NVIDIA GPU and Tegra platforms, working across operating systems such as Linux and Android.

The role combines broad kernel-mode driver development with opportunities to work on display security technologies, including High-bandwidth Digital Content Protection (HDCP). You will collaborate with hardware, firmware, security, and system software teams to deliver reliable and secure display solutions.

**What you’ll be doing**

- Design, develop, test, and maintain GPU/display kernel-mode drivers and embedded firmware.
- Develop system software across Linux, Android or similar operating system.
- Implement and maintain HDCP and related display-content-protection functionality.
- Debug interactions across software, firmware, hardware, and external display devices.
- Develop multithreaded, performance-sensitive software in C.
- Participate in design, code, and security reviews.
- Build automated tests and diagnostic tools to improve reliability and interoperability.
- Collaborate with teams across NVIDIA and external partners throughout the product lifecycle.

**What we need to see**

- BS or MS in Computer Science, Electrical Engineering, Computer Engineering, or equivalent experience.
- 5+ years of experience developing system software, embedded software, firmware, or kernel-mode drivers.
- Strong C programming and debugging skills.
- Solid understanding of operating-system fundamentals, computer architecture, memory management, synchronization, and concurrency.
- Experience developing low-level software on Linux, Android, or a similar operating system.
- Familiarity with secure protocols, cryptographic concepts, authentication, key management, or content-protection technologies.

- Strong analytical, communication, and collaboration skills.

**Ways to stand out from the crowd**

- Experience implementing or debugging HDCP 1.x/2.x authentication and content-protection flows.
- Knowledge of HDMI, DisplayPort, USB-C DisplayPort Alt Mode, DDC/I²C, or DisplayPort AUX protocols.
- Experience with Linux DRM/KMS or graphics/display kernel drivers.
- Familiarity with trusted execution environments, secure firmware, hardware security modules, or secure key provisioning.
- Experience in debugging display interoperability, or content-protection certification issues.

### 3.63 Senior System Software Engineer - GPU MODS

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - GPU MODS |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Pune |
| 경력 요건 | 5+ years' experience in a related hardware/software position |
| 고용형태 | Full time |
| 게시일 | 2026-09-22 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---GPU-MODS_JR2026309 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---GPU-MODS_JR2026309 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are seeking software engineers to work on next-generation graphics and computing products. Our charter is to build the most stressful set of applications a GPU or high performance computing server would see in its life cycle. The best candidates will have strong C/C++ programming skills, a solid foundation of systems software with emphasis on OS fundamentals, and a deep understanding of current generation PC/hardware architecture. Excellent communication skills and a dedication to meticulous engineering practices are a requirement. As a system software engineer, you will extensively use your knowledge of operating systems, algorithms, and computer architecture to provide robust and efficient solutions to validate and test next generation processors.

**What you'll be doing:**

- Working closely with architecture, hardware and driver teams through the product development lifecycle of computing and graphics processors, as well as compute products.
- Responsible for crafting software tools and infrastructure required for new chip development, validation, and productization.
- Assess new hardware features and architect manufacturing diagnostic solutions using pre-beta driver extensions.
- This job will require an understanding of our hardware and software architectures.

**What we need to see:**

- BTech or MTech degree in one of following areas: Electrical Engineering, Computer Engineering, Computer Science or equivalent experience.
- 5+ years' experience in a related hardware/software position.
- Strong C/C++ programming skills.
- Familiarity with PC architecture, and ability to work close to the hardware.
- Background with PCIE, Nvlink or server product technologies like Infiniband, Ethernet is a plus.
- Previous experience of working on a large system software code base is preferable.
- Very strong problem solving and debugging skills.
- Ability to self-manage, show leadership, and have good interpersonal skills.

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and talented people in the world working for us and, due to unprecedented growth, our elite engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you.

### 3.64 Senior System Software Engineer - GPU SW

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - GPU SW |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 8+ years in systems software |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---GPU-SW_JR2026393-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---GPU-SW_JR2026393-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking a Senior System SW Engineer with expertise in systems software, GPU drivers, embedded software, and platform security. You will provide technical leadership for security and architecture initiatives across production GPU kernel drivers, embedded software, and next-generation NVIDIA platforms.

You will strengthen the security, reliability, and performance of NVIDIA products across datacenter, gaming, and other compute markets. Working with hardware, software, and security teams, you will build secure, high-performance solutions from architecture through production.

**What you’ll be doing:**

- Architect, design, implement, and verify security and systems features for GPU kernel drivers, embedded software, and next-generation GPU architectures.
- Drive secure-design practices across code, development processes, and product architecture; lead adoption across partner engineering organizations.
- Conduct software and hardware security reviews, identify vulnerabilities and architectural risks, and guide mitigation strategies.
- Debug and resolve complex issues across drivers, operating-system kernels, embedded environments, hardware interfaces, and virtualization layers.
- Balance security, reliability, and performance requirements for datacenter-scale and performance-sensitive inference & training workloads.
- Define and execute long-term security roadmaps in collaboration with global software, hardware, and product teams.

**What we need to see:**

- BS/MS in Computer Engineering, Computer Science, Electrical Engineering, or a related field—or equivalent experience
- 8+ years in systems software, embedded development, or security engineering.
- Experience securing low-level software, including operating-system kernels, device drivers, embedded systems, or platform software.
- Strong C programming, low-level driver development, and system-level debugging skills.
- Experience with Linux, Windows, Android, ChromeOS, or comparable operating-system kernels.
- Solid understanding of computer architecture, including processors, caches, buses, memory controllers, DMA, interrupts, and memory protection.
- Demonstrated technical leadership, ownership, and ability to drive complex cross-functional projects.
- Clear written and verbal communication skills, including the ability to explain complex security and systems topics to varied audiences.

**Ways to stand out from the crowd:**

- Experience with offensive and defensive security, including threat modeling, vulnerability research, reverse engineering, and exploit mitigations.
- Familiarity with Confidential Computing technology
- Familiarity with virtualization and isolation technologies, including hypervisors, IOMMUs, and virtual machines.
- Experience with GPU-driver architecture, embedded firmware/software, RTOS environments, RISC-V, or resource-constrained systems.
- Proven ability to apply security principles across tightly integrated hardware and software systems.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most experienced and dedicated people in the world working for us. If you're creative and autonomous, we want to hear from you!

With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most experienced and hardworking people in the world working for us. Due to outstanding growth, our skilled engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 187,500 USD – 364,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.65 Senior System Software Engineer – Data Center GPU Compute Diagnostics

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer – Data Center GPU Compute Diagnostics |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, NC, Durham |
| 경력 요건 | 5+ years of experience in embedded software |
| 고용형태 | Full time |
| 게시일 | 2026-12-03 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-NC-Durham/System-Software-Engineer---Data-Center-GPU-Compute-Diagnostics_JR2031159 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-NC-Durham/System-Software-Engineer---Data-Center-GPU-Compute-Diagnostics_JR2031159 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are seeking a system software engineer to develop low-level diagnostic software for next-generation data center GPUs and rack-scale AI systems. Our team builds software that exercises and validates complex hardware, including compute engines, memory and cache subsystems, NICs, PCIe and NVLink interfaces, power delivery, and thermal behavior. This role is well suited to an embedded, firmware, device-driver, hardware-validation, or systems software engineer who enjoys working close to hardware. Relevant experience may come from GPUs, CPUs, networking, storage, servers, embedded systems, or other complex silicon-based products. Prior GPU, CUDA, or GEMM experience is helpful but not required; you will have the opportunity to learn GPU architecture and programming while working with experienced engineers. You will own well-scoped components of the diagnostic software from design through implementation, validation, productization, and field support. You will collaborate with hardware architects, driver developers, silicon-validation engineers, manufacturing teams, and field engineers to bring up new hardware and diagnose difficult system failures. Join an exciting, rewarding, and fast-moving environment building the systems that power modern AI.

**What you’ll be doing:**

- Developing diagnostic and stress software in C/C++ and Python for complex hardware systems.
- Interfacing with hardware blocks, firmware, Linux device drivers, registers, telemetry, and low-level debugging tools.
- Bringing up and validating new silicon and system features using pre-production hardware and software.
- Creating targeted tests for compute engines, memory and cache subsystems, DMA engines, PCIe/NVLink interfaces, power, and thermal behavior.
- Investigating hardware and software failures involving memory errors, ECC, data integrity, performance, thermals, voltage/frequency behavior, and high-speed interfaces.
- Contributing to diagnostic and stress workloads ranging from low-level tests for GPU hardware to higher-level AI workloads, with opportunities to develop expertise in CUDA programming, GEMM-style compute, NCCL, and PyTorch-based workloads.
- Using modern development and analysis tools, including AI-assisted tools where appropriate, to accelerate coding, debugging, test creation, and failure analysis.

**What we need to see:**

- BS or MS degree in Electrical Engineering, Computer Engineering, Computer Science, or a related field, or equivalent experience.
- 5+ years of experience in embedded software, firmware, Linux device drivers, systems software, hardware validation, diagnostics, or silicon bring-up.
- Strong programming skills in C and C++, plus working proficiency in Python.
- Experience developing software that interacts with hardware, firmware, device drivers, hardware registers, or low-level interfaces.
- Experience creating diagnostics, validation tests, stress tests, manufacturing tests, or other software used to isolate hardware or system failures.
- Understanding of fundamental computer architecture concepts such as memory, caches, interrupts, DMA, buses, and device I/O.
- Strong debugging and problem-solving skills, including the ability to investigate failures across hardware and software boundaries.
- Ability to take ownership of a well-scoped problem and drive it to completion while collaborating with a technical lead and cross-functional teams.
- Good written and verbal communication skills.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 157,500 USD – 299,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 7, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.66 Senior System Software Engineer, Autonomous Vehicles

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Autonomous Vehicles |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | 5+ years of work related experience in software development related to embedde |
| 고용형태 | Full time |
| 게시일 | 2026-11-02 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer--Autonomous-Vehicles_JR2028549 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-System-Software-Engineer--Autonomous-Vehicles_JR2028549 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Join the NVIDIA's Tegra Solutions Engineering team that is reshaping the future of driving! Our goal is to build and deploy scalable solutions for autonomous vehicles and as a result, create safer and more efficient roads. Our team is hands-on, passionate about practical results, and values diversity.

We are looking for solutions architects, who are experts, trusted technical advisors and leaders to our partners and customers, that believe in deep learning, data science, and artificial intelligence will transform autonomous driving. We need individuals who can enable customer productivity, develop positive relationships with our technology partners and collaborate with internal teams to develop the best solutions for partners working on our platform.

NVIDIA is widely considered to be one of the technology world’s most desirable employers, and is committed to fostering a diverse work environment and proud to be an equal opportunity employer. If you are passionate in bringing autonomous vehicles into the world and see the solution come together, we would like to hear from you!

##### What you'll be doing:

- Lead vehicle software integration and bring-up activities, collaborating with internal and external partner teams to develop and launch autonomous vehicle solutions.
- Drive use case analysis, functional requirements' definition, critical metric definition and testing of ADAS features
- Examine and diagnose the key factors driving these metrics, uncover trends, and prioritize engineering initiatives that will most improve the product experience.
- Customize, reconfigure and rebuild processing pipelines in the software stack.
- Integrate hardware and software components efficiently and build scalable solutions alongside our partners
- Collaborate with our global engineering teams in our US, APAC, and Europe locations to deploy solutions to our customers.

##### What we need to see:

- Well-rounded knowledge of how an autonomous vehicle stack—or any similarly complex system—functions, and real-world experience solving the challenges of bringing diverse components together into a scalable solution
- 5+ years of work related experience in software development related to embedded systems and/or autonomous driving technologies.
- BS/MS in computer science, robotics, electrical engineering, or related technical field (or equivalent experience).
- Excellent C/C++ development skills with good knowledge of Python.
- Established proficiency in system performance and complexity evaluation to optimize the system and resolve application issues.
- Experience with automotive design processes and standards (e.g. ISO 26262 FuSa, ISO 21448 SOTIF, ASPICE), including in-vehicle testing, simulation and development guided by measurable outcomes.
- Ability to adapt to fast paced development lifecycles and multi-functional organizations, new technologies and platforms.
- Strong analytical skills, strive for innovative solutions, with outstanding attention to details.

##### **Ways to stand out from the crowd:**

- Familiarity of NVIDIA DRIVE platform and NVIDIA GPU hardware and CUDA programming.
- Software development experience on QNX or equivalent RTOS.
- Prior experience in application development and familiarity with middleware frameworks and intricate system-level integrations.
- Experience as ADAS software engineer at a Tier 1 or OEM
- In-vehicle networking and application frameworks: CAN, Flexray, Ethernet, Some/IP, Classical and Adaptive AUTOSAR.

### 3.67 Senior System Software Engineer, CPU

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, CPU |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | China, Shenzhen (+ China, Shanghai) |
| 경력 요건 | 5+ years of industry related experience |
| 고용형태 | Full time |
| 게시일 | 2026-09-20 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-System-Software-Engineer--CPU_JR2025929 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-System-Software-Engineer--CPU_JR2025929 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are now looking for a System Software Engineer to work in our Chip system software group. The best candidates will have excellent C/C++, a thorough understanding of operating systems and kernel programming, a good understanding of computer architecture. You will work closely with both hardware engineers and other software engineers to design, develop, and debug the diagnostic software stack used for CPU (Tegra / Vera) chips / products. You will also be heavily involved with interacting with various teams and writing various device drivers to produce high-quality, reliable diagnostic software that is extensively used both within NVIDIA and for the customer data center and automotive products that are used throughout the world.

**What you’ll be doing:**

- Develop drivers and tests to see them through the full software development lifecycle.
- Work with software engineers, hardware, and arch teams to implement and optimize features for the diagnostic solutions used for various system-on-chip (SOC) use cases.
- Triage, debug, and implement fixes in the software stack.
- Communicate efficiently with peers throughout the company, as well as customers and partners.

**What we need to see:**

- BS or MS in EE/CS and 5+ years of industry related experience
- Strong C/C++ programming skills.
- Familiarity with SOC architecture, and ability to work close to the hardware.
- Previous experience of working on a large modular system software code base is preferable.
- Strong problem-solving and debugging skills.
- Excellent communication and planning skills.

**Ways to stand out from the crowd:**

- Have knowledge of Linux Kernel internals.
- Solid understanding of ARM platforms
- Experience working with diagnostic software solutions.

NVIDIA is widely considered to be one of the technology world's most desirable employers. We have some of the most forward-thinking and hardworking people on the planet working for us and, due to unprecedented growth, our special engineering teams are growing fast. If you're a creative and autonomous engineer with a genuine passion for technology, we want to hear from you!

### 3.68 Senior System Software Engineer, DRIVE OS - Linux and QNX

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, DRIVE OS - Linux and QNX |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 10+ years of overall experience and preferably with 4+ years of automotive indu |
| 고용형태 | Full time |
| 게시일 | 2026-01-29 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--DRIVE-OS---Linux-and-QNX_JR2011677 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--DRIVE-OS---Linux-and-QNX_JR2011677 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA's Deep Learning GPUs have ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. Today, we are increasingly known as “the AI computing company”. We are growing our company and the team with the smartest people in the world.

We are looking for extraordinary Software Engineers to develop and productize NVIDIA's DRIVE OS software. As a member of NVIDIA's Solution Engineering team, you will adapt DRIVE OS solutions to various car platforms equipped with different sensors. We are looking for a Senior System Software Engineer with  strong experience in Linux/QNX/Android operating system, Device Drivers development, virtualization, and ARM architecture

**What you will be doing:**

- Architecture, development, and enhancement of native/para-virtualized Linux/QNX device drivers
- Solve complex system issues on Linux/Android/QNX OS
- Lead the architecture discussions for SW components and interface with customers to support DRIVE software solutions.
- Continuously evolve and support requirements gathering process and traceability flow.
- Actively coordinate with cross-functional engineering teams to meet customer's requirements and to drive complex issues to closure.
- Participate in architectural explorations which include feasibility studies, safety evaluations and data analysis.
- Performance tuning of customer use-cases and functions on Drive OS software

**What we need to see:**

- BS/MS or equivalent experience.
- 10+ years of overall experience and preferably with 4+ years of automotive industry experience.
- In-depth understanding of the display software stack on Android and/or Linux including surface flinger, HW composer, DRM/KMS
- Should have worked on display drivers including DP/HDMI out, understanding/working experience on display serializer would be added advantage.
- Strong understanding of QNX/Linux/Android operating system and hands-on experience with QNX/Linux device driver development
- Strong C/C++ programming and debugging skills
- In-depth understanding of ARM processor architecture fundamentals
- Background in embedded software development and deep knowledge of product development lifecycle.
- Exposure to functional safety architecture to meet ISO26262 standard  would be a plus
- Effective written and verbal communication regardless of audience or issue complexity.

**Ways to stand out from the crowd:**

- Extensive experience on developing/debugging complex device drivers on Linux/QNX OS
- Possess in-depth expertise in embedded system-level debugging, with a focus on resolving complex performance bottlenecks and stress-related failures

NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression , sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.69 Senior System Software Engineer, GPU Server

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, GPU Server |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, OR, Hillsboro) |
| 경력 요건 | 8+ years experience in a related hardware/software position |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--GPU-Server_JR2026838 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--GPU-Server_JR2026838 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are seeking software engineers to work on next-generation high-speed interconnect technologies. Our charter is to develop the most demanding high-speed IO applications a GPU or high-performance computing server will encounter in its lifecycle, by collaborating closely with hardware architects, silicon designers, and platform software experts to support innovation in factories and data centers. The best candidates will have strong C++ programming skills, detailed knowledge of networking concepts and algorithms, a solid foundation of systems software with emphasis on OS fundamentals, and a deep understanding of current generation hardware architecture at systems level. Excellent communication skills and a dedication to meticulous engineering practices are a requirement. As a system software engineer, you will extensively use your knowledge of operating systems, algorithms, and computer architecture to provide robust and efficient solutions to validate and test next generation processors.

**What you'll be doing:**

- Working closely with architecture, hardware and driver teams through the product development lifecycle of computing and graphics processors, as well as compute products.
- Responsible for crafting software tools and infrastructure required for new chip development, validation, and productization.
- You will assess new hardware features and architect diagnostic software using pre-beta CUDA extensions.
- This job will require an understanding of our hardware and software architectures.

**What we need to see:**

- BS or MS degree in one of the areas of Electrical Engineering, Computer Engineering, Computer Science or equivalent experience
- 8+ years experience in a related hardware/software position
- Strong C/C++ programming skills
- Familiarity with computer architecture, and ability to work close to the hardware
- Background with PCIE, NVLink or server IO technologies like Infiniband, Ethernet is a plus
- Previous experience of working on a large system software code base is preferable
- Very strong problem solving and debugging skills
- Ability to self-manage, show leadership, and have good interpersonal skills

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.70 Senior Systems Software Engineer – GPU Software

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Systems Software Engineer – GPU Software |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years of relevant software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer---GPU-Software_JR2020271 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer---GPU-Software_JR2020271 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an innovative and highly motivated engineer with deep expertise in systems software to join our GPU Software team. In this role, you will help design and develop key components of our production GPU kernel drivers and embedded software, shaping products used across both datacenter and gaming markets.

**What you'll be doing:**

- Design, develop, and verify features for next-generation GPU driver architecture in close collaboration with hardware and software engineering teams
- Help identify and solve performance bottlenecks in our driver, both in markets of scale like datacenter as well in gaming markets where applications need to run as fast as possible; help shape robust, scalable driver solutions for both compute and graphics environments
- Collaborate with globally distributed teams to deliver scalable, reliable, and high-impact GPU software solutions

**What we need to see:**

- BS or MS degree in Computer Engineering, Computer Science, or related fields (or equivalent experience)
- 5+ years of relevant software development experience
- Proven leadership skills and strong ownership of past projects
- Hands on technical experience and demonstrated excellence in an environment with sophisticated software and hardware designs
- Exceptional C/C++ programming and low-level driver experience; background and strength with complex system-level debugging
- Kernel experience with Linux, Android, Chrome, or Windows systems
- Familiarity and comfort with computer system architecture, microprocessor, and microcontroller fundamentals (caches, buses, memory controllers, DMA, etc.)

**Ways to stand out from the crowd:**

- Experience as a maintainer or contributor to large open source software projects
- Experience with CI/CD pipelines, Containerization, Docker, Kubernetes, Environment provisioning, YAML-based pipeline configuration
- Knowledge of virtualization platforms (XenServer, KVM, Hyper-V)
- Familiarity with kernel level security concepts; this includes testing techniques and a familiarity with static code analysis, dynamic analysis, fuzzing, negative testing and other techniques

NVIDIA is broadly recognized as one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative, passionate and self-motivated, we want to hear from you! NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 157,500 USD – 299,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.71 Senior Technical Support Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Technical Support Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | 7+ years of hands-on experience providing technical support and troubleshootin |
| 고용형태 | Full time |
| 게시일 | 2026-11-17 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-Technical-Support-Engineer_JR2030092-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/Senior-Technical-Support-Engineer_JR2030092-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. Today, we are tapping into the potential of AI to define the next era of computing, where our GPUs serve as the brains of computers, robots, and self-driving cars that can understand the world. As an NVIDIAN, you will be immersed in a diverse and supportive environment where everyone is inspired to do their best work. Join the team and make a lasting impact on the world.

We are seeking a highly motivated Senior Technical Support Engineer with strong hands-on experience in InfiniBand, Ethernet, NVLink, and GPU technologies to provide exceptional technical support to customers across the APAC region. As a primary technical point of contact, you will troubleshoot complex customer issues, drive them to resolution, and ensure a high level of customer satisfaction. You will also collaborate closely with Engineering, Marketing, and Support teams to resolve technical challenges, improve supportability, and enhance product reliability.

**What You Will Be Doing:**

- Resolve complex escalations through systematic research, issue reproduction, log analysis, and in-depth troubleshooting of NVIDIA hardware and software solutions on Linux, with a strong focus on InfiniBand, Ethernet, NVLink, GPU, and AI/HPC infrastructure.
- Respond promptly and professionally to customer support inquiries through telephone, email, and conference calls.
- Diagnose and resolve issues involving installation, operation, maintenance, performance, product application, and interoperability with third-party technologies.
- Troubleshoot networking and fabric issues across switches, adapters, subnet management, routing, RDMA, and related infrastructure.
- Participate in cross-functional discussions and provide actionable feedback to Engineering and Marketing on product requirements, customer experience, supportability, and diagnostic tools.
- Develop, improve, and document troubleshooting methodologies, best practices, and knowledge for Support and R&D teams.
- Use modern AI-assisted engineering tools where appropriate to improve troubleshooting, analysis, documentation, and support efficiency.

**What We Need to See:**

- BS/MS/PhD or equivalent experience in Networking, Computer Science/Engineering, Electrical/Telecommunication Engineering, or a related field.
- 7+ years of hands-on experience providing technical support and troubleshooting for large-scale networking, data-center, HPC, or AI infrastructure, including both hardware and software.
- Strong practical knowledge of InfiniBand and/or Ethernet networking, including networking protocols, switching, routing, and RDMA technologies.
- Proven ability to analyze complex networking issues using tools such as tcpdump, Wireshark, or similar packet and protocol analysis tools.
- Hands-on configuration and troubleshooting experience with network switches, routers, and platforms such as InfiniBand, Cumulus Linux, SONiC, IOS, Junos OS, or EOS.
- Solid understanding of IP networking, Layer 2/Layer 3 technologies, routing, and Linux system administration, networking, and performance troubleshooting.
- Experience with containerization, virtualization, and cloud infrastructure such as Kubernetes/Docker, KVM/ESXi, AWS, or OCI.
- Demonstrated experience using established AI-assisted engineering tools such as Claude, Codex, Cursor, or similar tools in day-to-day technical work.
- Excellent interpersonal, communication, and presentation skills, with fluent verbal and written English and the ability to handle escalated customer situations.
- Strong organizational and problem-solving skills, with the ability to independently prioritize multiple issues and work effectively with limited supervision.

**Ways to Stand Out from the Crowd:**

- Deep hands-on experience with InfiniBand fabrics, RDMA/RoCEv2, Ethernet, NVLink, and GPU systems.
- Experience troubleshooting large-scale AI/HPC environments, including technologies such as NCCL, GDR, MPI, UFM, and job schedulers such as Slurm/SchedMD or PBS.
- Experience supporting NVIDIA DGX or other large-scale GPU infrastructure.
- Strong practical experience using AI-assisted tools such as Cursor, Codex, or Claude Code to improve engineering productivity.
- Industry-recognized Linux, networking, Kubernetes, or NVIDIA certifications, such as CCNP, CCIE, JNCIE-DC/ENT, RHCE, LFCS, CKA, or relevant NVIDIA certifications.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you.

We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, sex, gender, gender expression, sexual orientation, age, marital status, veteran status, or disability status. We will ensure that individuals with disabilities are provided reasonable accommodation to participate in the job application or interview process, to perform essential job functions, and to receive other benefits and privileges of employment. Please contact us to request accommodation.

### 3.72 Software Linux Engineer - Installation and Packaging

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Software Linux Engineer - Installation and Packaging |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, MA, Westford; US, MO, St. Louis; US, CO, Boulder; US, NY, New York) |
| 경력 요건 | 4+ years of software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-30 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Linux-Engineer---Installation-and-Packaging_JR2020906 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Linux-Engineer---Installation-and-Packaging_JR2020906 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA wants an outstanding Software Linux Engineer to strengthen our installation, packaging, and software delivery features for NVIDIA's networking software. In this role, you will craft, develop, and maintain user-space tools, packaging systems, software repositories, and installation flows across leading Linux distributions. These include traditional package ecosystems and modern declarative systems like NixOS (Nix package manager). This position allows you to make a tangible difference in a dynamic, technology-focused organization. Your contributions will support product lines powering the world’s most advanced data centers, cloud environments, and HPC systems.

Are you driven by Linux, system-level integration, and crafting seamless installation experiences? Do you want to play a role in promoting the deployment of high-speed networking solutions throughout multiple Linux systems, including developing declarative and reproducible package management methods? Are you enthusiastic about working on next-generation packaging technologies, automation, and AI-supported engineering solutions while enabling customers and internal teams to speed adoption?

**What you'll be doing:**

- Build, implement, and maintain installation, packaging, and software delivery workflows for NVIDIA networking software across major Linux distributions (Debian, Ubuntu, RHEL, SLES, NixOS, etc.).
- Develop and provide ongoing support for meta-packages, software repositories, release channels, profiles, and tools. These resources help streamline user-space installation and configuration on traditional and declarative package managers like DEB/RPM and Nix.
- Build and implement automation solutions to improve package validation, release quality, and engineering efficiency, including the adoption of AI-assisted development workflows.
- Work with distribution maintainers and ecosystem communities (including Nix/NixOS) to ensure compatibility and smooth delivery through native packaging systems.
- Perform system-level testing and verification of package installations on various platforms and OS versions.
- Collaborate with cross-functional teams (kernel, QA, release engineering, architecture, and support) to ensure installation quality, maintainability, and scalable software delivery.
- Contribute to Linux kernel driver development and backporting to support advanced networking features.

**What we need to see:**

- Bachelor’s degree in Computer Science, Computer/Software Engineering, or a related area (or equivalent experience).
- 4+ years of software development experience, with a strong focus on Linux system-level development.
- Skilled in Linux package management tools (dpkg, RPM, yum, apt, zypper, Nix) along with scripting languages like Python or Bash.
- Experience with packaging standards, repository management, release automation, and CI/CD workflows.
- Familiarity with kernel backporting, patch management, and driver installation (a plus).
- Excellent communication and collaboration skills with a customer-focused approach.
- Strong debugging and troubleshooting skills across diverse Linux environments.

**Ways to stand out from the crowd:**

- MS in Computer Science, Electrical Engineering, or a related field, or equivalent professional experience with deep knowledge of Linux operating systems and distribution lifecycle management.
- Experience crafting package repositories or software distribution infrastructure as well as working with the NixOS ecosystem and Nix package manager in live production settings.
- Experience applying AI tools to software development, testing, or automation workflows.
- Familiarity with cloud or containerized environments (e.g., Docker, Kubernetes).
- Experience supporting large-scale deployment environments in data center or HPC settings.

NVIDIA is widely regarded as one of the most sought-after employers in the tech industry. We employ many dedicated and innovative individuals worldwide. If you are passionate about Linux systems, enjoy solving real-world problems, and want to help develop the future of AI and networking infrastructure, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 4, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.73 System Software Architecture Researcher - PhD Program

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | System Software Architecture Researcher - PhD Program |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Denmark, Roskilde |
| 경력 요건 | Intern (student) |
| 고용형태 | Full time |
| 게시일 | 2026-11-02 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Denmark-Roskilde/System-Software-Architecture-Researcher---PhD-Program_JR2022429 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Denmark-Roskilde/System-Software-Architecture-Researcher---PhD-Program_JR2022429 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is searching for a PhD candidate to join our growing software architecture team in the context of the project SOVEREIGN-6G funded by the European Commission under the Horizon Europe research program. The ideal candidate will be conducting innovative research at the intersection of Networking, Security, and Communications, and working alongside top authorities in these fields. With incredible resources at your disposal, you will be able to impact, contribute and advance these exiting domains. Topics include but are not limited to remote direct memory access, hardware offloading and acceleration, AI for networking and security, storage management, cryptography, and architecture. With its unique open culture, NVIDIA is one of the best industry labs to do Accelerated Computing research.

DPU Data-Processing Units are the smallest form of a data center, and provide the foundation to implement accelerated computing, where both processing and networking experience a performance boost through the utilization of dedicated processors. DPUs started out as the engine for accelerated networking, but now they can run AI inference and training on-board, deep packet inspection and cryptography accelerations among others thanks to onboard GPUs and acceleration engines. In particular, this doctoral position will look at load balancing on storage servers access through high-capacity network interface cards.

Join us to research next-generation accelerated data-center architectures in a unique PhD program with NVIDIA partnership. The program is 36 months long and it includes enrollment in a PhD program at one of our partner Universities.

**What you’ll be doing:**

- Be at the forefront of modern data center research
- Partner and collaborate with forward-thinking industry leaders and external researchers
- Participate and speak at conferences and events
- Publish original research
- Work with intelligent networking machines powered by AI systems that can learn, reason and interact with other network components

**What we need to see:**

- Must hold a Master’s in Electrical Engineering, Computer Science or Computer Engineering
- General computer science background, preferably in algorithm design, system programming, networking, operating system, and computer architecture.
- Strong programming (C/C++/Python) and software development skills
- Low-level Linux
- Remote storage knowledge (e.g. NVMe-oF), RDMA ibverbs and operating systems research are a plus
- Good communications skills

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. Are you creative and autonomous? Do you love the challenge of crafting the highest performance & lowest power silicon possible? If so, we want to hear from you. Come, join our Networking Research Team and help build the real-time, cost-effective computing platform driving our success in this exciting and quickly growing field.

### 3.74 System Software Engineer – GPU and SOC (2027 RDSS Intern)

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | System Software Engineer – GPU and SOC (2027 RDSS Intern) |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Taiwan, Taipei |
| 경력 요건 | Intern (student) |
| 고용형태 | Full time |
| 게시일 | 2026-08-19 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineer---GPU-and-SOC--2027-RDSS-Intern-_JR2023628 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineer---GPU-and-SOC--2027-RDSS-Intern-_JR2023628 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

***By submitting your resume, you’re expressing interest in our 2027 RDSS (Research and Development Substitute Services) program. Please confirm your eligibility with the local district office before applying the role.***

NVIDIA is searching for a highly motivated, creative engineer with experience in system software to join the GPU Software team. As someone who is hardworking and passionate about their work, you will design key aspects of our production GPU kernel drivers and embedded SW. You should demonstrate the ability to excel in an environment with complex software and hardware designs.

**What you’ll be doing:**

- Define, design, develop and verify features our bleeding edge technology into our next-gen GPU chips or new SoCs platforms, collaborating with HW Arch/System engineers, SW fellow engineers, etc.
- Be heavily involved with the early modeling and simulation required to produce our world-class GPU chips.
- Follow the new GPU chips or SOC platforms all the way through the development process to the customer products that are used throughout the world.
- Be heavily involved with the early firmware, performance, power management, and all of system software required to produce our world-class products.
- Have multiple opportunities to collaborate and communicate effectively with teams across the globe.

**What we need to see:**

- Currently new BS, MS or PhD degree in Computer Engineering, Computer Science, or related degree, or equivalent experience.
- Strong C programming, C++, low-level driver and x86, ARM or SOC system platform experience.
- Familiarity with computer system architecture, microprocessor, and microcontroller fundamentals.
- Kernel experience with Linux, Android, Chrome, or Windows systems.
- Experience with complex system-level debugging is invaluable.

**Ways to stand out from the crowd:**

- Background and strength with complex SOC, AI & GPU computing system architecture design is invaluable.
- Deep understanding of device drivers, memory management, SOC firmware, power management, and performance.
- Experience on big complex system-level SW build flow/maintenance/Open Source Project.
- Platform SW, System SW and Device SW stack understanding on x86, ARM, or SOC.
- Experience or outstanding delivery with embedded system, x86, ARM or SOC system SW, e.g.: RTOS, performance tuning or power management.

NVIDIA is widely considered to be one of the technological world’s most desirable employers. We have some of the most forward-thinking and hardworking people on the planet working for us. If you're creative, passionate, and self-motivated, we want to hear from you!

 

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars. NVIDIA is looking for great people like you to help us accelerate the next wave of artificial intelligence.

### 3.75 System Software Engineering Intern, GPU and SOC - Summer 2027

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | System Software Engineering Intern, GPU and SOC - Summer 2027 |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Taiwan, Taipei |
| 경력 요건 | Currently pursuing a BS, MS, or PhD in Computer Engineering, Computer Science, Electrical Engineering, or a related fiel |
| 고용형태 | Full time |
| 게시일 | 2026-10-12 |
| 분야 분류 | 시스템SW·플랫폼SW |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineering-Intern--GPU-and-SOC---Summer-2027_JR2026406 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineering-Intern--GPU-and-SOC---Summer-2027_JR2026406 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is searching for a highly motivated, creative engineer with experience in system software to join the GPU Software team. In this role, you will contribute to key aspects of our production GPU kernel drivers, SoC platform software, and embedded system software. You should demonstrate the ability to excel in an environment with complex software and hardware designs. This internship is intended to provide hands-on experience across real system software challenges in GPU and SoC platforms. Depending on team priorities and internship timing, projects may focus on core GPU kernel software, SoC platform software, or adjacent areas such as platform security, confidential computing, AI-related system software, or developer tooling that helps improve product quality and engineering productivity.

**What you’ll be doing:**

- Define, design, develop, and verify features for next-generation GPU chips and SoC platforms, collaborating with hardware architects, system engineers, and software engineers across teams.
- Contribute to early modeling, simulation, bring-up, and validation required to deliver world-class GPU and SoC products.
- Develop and enhance low-level system software, including kernel drivers, firmware interfaces, platform software, performance features, and power management.
- Support project work across core GPU kernel software, SoC platform software, or related system software areas based on team needs and internship scope.
- Contribute to adjacent technical areas such as platform security, confidential computing, AI-related workflows, debugging, automation, telemetry analysis, or system software robustness when relevant to the assigned project.
- Collaborate and communicate effectively with teams across multiple geographic regions throughout the product development lifecycle.

**What we need to see:**

- Currently pursuing a BS, MS, or PhD in Computer Engineering, Computer Science, Electrical Engineering, or a related field.
- Strong programming skills in C and C++, with experience in low-level driver development and system software on x86, ARM, or SoC platforms.
- Familiarity with computer architecture, operating system fundamentals, microprocessors, and microcontrollers.
- Experience with Linux, Android, ChromeOS, or Windows kernel and system software environments.
- Knowledge of system-level debugging, root-cause analysis, and performance or stability troubleshooting in complex hardware/software systems.
- Exposure to or interest in software security, confidential computing, secure software design, or platform security concepts is a plus.
- Exposure to or interest in AI/ML workflows, AI infrastructure, data processing, or AI-assisted software development and debugging tools is a plus.

**Ways to stand out from the crowd:**

- Strong background in GPU, SoC, system architecture, or platform software.
- Deep understanding of device drivers, memory management, firmware, power management, performance tuning, and system reliability.
- Coursework, project, or internship experience in security-related areas such as secure boot, confidential computing, firmware security, trusted execution, or OS hardening.
- Familiarity with AI/ML frameworks, AI computing workloads, profiling, telemetry analytics, or using AI-based tools to improve engineering productivity.
- Experience building or maintaining complex system software, platform software, open-source software, or large-scale build and test flows and experience delivering embedded, platform, or system software in RTOS, Linux, Android, Windows, x86, ARM, or SoC environments.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you’re creative and autonomous, we want to hear from you!

### 3.76 Principal Architect, AI Inference Networking - NIXL and Dynamo

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Architect, AI Inference Networking - NIXL and Dynamo |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | China, Shanghai (+ China, Beijing) |
| 경력 요건 | 12+ years building or optimizing large scale distributed systems: AI inference |
| 고용형태 | Full time |
| 게시일 | 2026-11-13 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Principal-Architect--AI-Inference-Networking---NIXL-and-Dynamo_JR2026235 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/China-Shanghai/Principal-Architect--AI-Inference-Networking---NIXL-and-Dynamo_JR2026235 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Inference has become a networking problem. With disaggregated serving, where prefill runs on one set of GPUs, decode on another, and KV cache streams between them, performance depends on how fast you can move tensors between GPUs, across nodes, and in and out of storage. Performance is only half of it. These deployments are elastic, so the data path needs dynamic APIs that let workers join and leave, connections form and tear down, and transfers reroute at runtime without stalling the pipeline. NIXL, NVIDIA's open source Inference Xfer Library, is the layer that solves this, and it sits underneath NVIDIA Dynamo and a growing list of inference engines.

China is where some of the world's most demanding inference deployments are being built. We are hiring a senior architect to work directly with the platform teams building them, understanding what breaks at scale and turning that into upstream code and roadmap. You will work daily with core NIXL and Dynamo engineers in Israel and the US.

**What you'll be doing:**

- Drive NIXL adoption in China, from the first architecture conversation through prototype and benchmark to production rollout and upstream contribution.
- Profile customer inference stacks and fix what's costing throughput and TTFT: KV cache movement, memory registration, transfer scheduling.
- Write NIXL backends and plugins, extend Dynamo integrations, and contribute optimizations upstream to NIXL and GPUDirect class data paths.
- Help define the APIs that make the data path dynamic, supporting elastic scaling, worker churn and runtime rerouting in production inference clusters.
- Bring the region's requirements into NVIDIA's roadmap with enough technical authority to change it.
- Grow the local community around NIXL through talks, benchmarks and reference architectures.

**What we need to see:**

- M.Sc. or Ph.D. in CS/EE/CE, or equivalent depth earned in industry.
- 12+ years building or optimizing large scale distributed systems: AI inference or training infrastructure, communication libraries, high performance networking, or HPC runtimes.
- Strong systems programming in C++ and Python, with performance critical code shipped.
- Hands on experience with RDMA networking (InfiniBand or RoCE) and GPU memory movement.
- Working knowledge of modern LLM serving, including prefill/decode disaggregation, KV cache management, tensor and pipeline parallelism, and at least one serving stack (Dynamo, TensorRT-LLM, vLLM, SGLang, Triton).
- Strong communication skills, with the technical credibility to be taken seriously by customer engineering teams and by NVIDIA's core library maintainers.
- Fluent Mandarin and professional English, and comfortable working across China, Israel and US time zones.

**Ways to stand out from the crowd:**

- Open source contributions to NIXL, Dynamo, NCCL, vLLM, SGLang, TensorRT-LLM or Mooncake. We will read your commits.
- Inference at genuine scale: thousands of GPUs, multi tenant clusters, strict SLOs.
- CUDA, and comfort reading kernel and driver level code when the answer is down there.
- A community you've built: a project people adopted, a talk people still cite.

You will help shape how NIXL is adopted across China, working alongside the engineers who design the transport layer itself. The work is public, and disaggregated inference is being defined right now.

NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.77 Principal Architect, AI Networking

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Architect, AI Networking |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, TX, Remote; US, CO, Remote; US, OR, Remote) |
| 경력 요건 | 15+ years in systems software and/or networking with deep expertise in high-per |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Architect--AI-Networking_JR2016101 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Architect--AI-Networking_JR2016101 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

An applied research team within NVIDIA’s Networking Systems & Software Architecture group is solving some of AI’s hardest infrastructure problems. The team builds systems-level software that moves data between GPUs, nodes, and storage at the speed modern AI demands—spanning low-level transport optimization, hardware-software co-design, and communication frameworks that plug directly into production AI stacks. The team's charter expands into emerging domains including quantum computing interconnects.

This Principal Architect role leads the research agenda and architectural direction for how NVIDIA’s AI systems communicate at scale—across GPUs, DPUs, NICs, and heterogeneous storage. It requires someone who defines project scope from scratch, publishes original work, and translates research breakthroughs into production-grade software that ships industry-wide!

**What you will be doing:**

- Setting the long-term technical vision for distributed AI communication systems—GPU-to-GPU, GPU-to-storage, and cross-node data movement.
- Conducting original research and prototyping next-generation networking solutions over RDMA, NVLink, and GPUDirect.
- Driving hardware-software co-optimization with GPU, DPU, NIC, and network switch. Investigating fundamental bottlenecks in communication runtimes for large-scale AI workloads (KV cache transfer, disaggregated prefill/decode, model parallelism).
- Integrating networking capabilities into AI serving stacks such as vLLM, SGLang, and TensorRT-LLM.
- Publishing findings, representing NVIDIA in industry forums and standards bodies, and mentoring senior engineers across the organization.

**What we need to see:**

- 15+ years in systems software and/or networking with deep expertise in high-performance networking (InfiniBand, RoCE, RDMA, NVLink), communication libraries (e.g. NIXL, NCCL, UCX, MPI, NVSHMEM), and GPU accelerated systems, with track record of defining and delivering complex, cross-team technical initiatives from research concept to production.
- MS, PhD or equivalent experience in Computer Science, Computer Engineering, Electrical Engineering, or a related field.
- Deep understanding of computer architecture, memory hierarchies, DMA engines, and OS-level networking.
- Understanding of ML systems concepts—transformer architectures, KV cache mechanics, model parallelism, or distributed training and inference patterns.
- Proficiency in programming languages such as C, C++, Rust and Python.

**Ways to stand out from the crowd:**

- Knowledge of ML inference frameworks (vLLM, SGLang, TensorRT-LLM) and their communication requirements.
- CUDA programming and NVIDIA GPU architecture expertise.
- Proved experience influencing product strategy and technical roadmap at a senior level.
- Major open-source contributions.

With competitive salaries and a comprehensive benefits package, NVIDIA is widely regarded as one of the most desirable technology employers in the world. Our teams are composed of some of the most forward‑thinking and driven engineers in the industry, and we continue to grow rapidly. If you are a senior data engineer passionate about building large‑scale, high‑impact data platforms, we’d love to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.78 Principal Systems Software Architect - NVLink

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Principal Systems Software Architect - NVLink |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, MA, Westford) |
| 경력 요건 | 15+ years in system software |
| 고용형태 | Full time |
| 게시일 | 2026-12-08 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Systems-Software-Architect---NVLink_JR2031217 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Systems-Software-Architect---NVLink_JR2031217 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for a Principal Systems Software Architect to define the NVLink control plane for our next generations of rack-scale AI systems. NVLink and NVSwitch turn a rack of GPUs into one scale-up computer, in systems such as GB300 NVL72 and the Vera Rubin platform. As the architect, you will turn hard system problems into concrete, buildable proposals. You will define fabric and link-management architecture, propose hardware features that make firmware faster and leaner, and shape codebases that last across chip generations. You will work closely with GPU and switch architecture, ASIC design, firmware, driver, fabric management and data center operations teams.

**What you'll be doing:**

- Define the architecture and long-term direction of the NVLink control plane across current and future platforms.
- Propose end-to-end solutions to complex system problems that span hardware, firmware and software.
- Partner with hardware and software architects to shape features and microarchitecture that make the control plane faster, simpler and more efficient.
- Guide the structure of large, long-lived codebases so they scale cleanly across product generations.
- Bring networking expertise to make the fabric reliable, scalable and easy to manage.
- Lead the resolution of the hardest system issues, from pre-silicon through deployment, and turn the lessons into better designs.
- Write architecture specifications, review designs, mentor engineers, and champion modern practices, including AI-assisted development.

**What we need to see:**

- BS, MS or PhD in Computer Science, Computer Engineering, Electrical Engineering or a related field (or equivalent experience).
- 15+ years in system software, firmware or networking, including 5+ years as the architect or technical lead for shipped products.
- Expert C and strong C++ for embedded and system software, plus Python for tools and test.
- Deep knowledge of computer architecture and microarchitecture: interrupts, memory hierarchy, DMA and multicore synchronization, and how firmware uses them.
- A strong networking foundation: link and transport layers, switching and routing, flow and congestion control, and reliability in InfiniBand, Ethernet, PCIe or similar fabrics.
- Experience architecting control-plane or management software: fabric managers, device management, telemetry, configuration and recovery flows.
- A track record of reshaping large codebases across product generations, with measurable gains in quality, performance or delivery speed.
- Proven track record to drive decisions across hardware, firmware, software and systems teams in several sites and time zones, and to explain trade-offs clearly in writing.

**Ways to stand out from the crowd:**

- Hands-on work with NVLink and NVSwitch, Ethernet/InfiniBand subnet management, or another scale-up GPU fabric.
- Hardware features you proposed that shipped in silicon.
- Firmware solutions for RISC-V or Arm microcontrollers under tight memory and latency budgets. Fleet-scale RAS: error telemetry, health-based remediation and hitless firmware updates.
- Security and manageability standards such as secure boot, SPDM attestation, MCTP, PLDM and Redfish.
- Pre-silicon methods (functional models, emulation, system simulation) and AI agents for code, test and failure triage. Patents, publications or standards work in interconnects, GPU/CPU microarchitecture or networking.

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing, and Visualization. Our invention, the GPU, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables outstanding creativity and discovery, and powers what were once science fiction inventions, from artificial intelligence to autonomous cars. NVIDIA is looking for great people like you to help us accelerate the next wave of artificial intelligence. We need passionate, hard-working and creative people to help us take on more of these unique opportunities in deep learning cloud solutions. NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hard-working people in the world working for us. Are you creative and autonomous? Do you love a challenge? If so, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 12, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.79 Senior GPU Networking Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior GPU Networking Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Switzerland, Zurich |
| 경력 요건 | 5+ years of hands-on CUDA programming |
| 고용형태 | Full time |
| 게시일 | 2026-10-20 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Zurich/Senior-GPU-Networking-Architect_JR2015083 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Switzerland-Zurich/Senior-GPU-Networking-Architect_JR2015083 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are looking for a Senior GPU Networking Architect to join our networking software group, bringing strong GPU architecture and programming skills to build and improve GPU communication kernels. This role links GPU computing with networking by making sure communication primitives are carefully developed alongside GPU hardware capabilities. Join our team of engineers developing the software foundation for the largest AI systems globally.

**What you will be doing:**

- Build, implement, and optimize GPU communication kernels that underpin collective and point-to-point operations in large-scale AI systems.
- Leverage deep knowledge of GPU architecture—thread scheduling, memory hierarchy, execution pipelines—to improve kernel efficiency, minimize latency, and overlap computation with communication.
- Develop GPU-resident communication primitives and device-side APIs that enable fine-grained, kernel-initiated data movement across nodes and accelerators.
- Profile and tune GPU kernels end-to-end, identifying bottlenecks at the intersection of compute, memory, and network, and driving targeted optimizations.
- Collaborate with network software, hardware, and AI framework teams to co-design communication strategies that align with GPU execution patterns and emerging model architectures.
- Build proofs-of-concept, conduct experiments, and perform quantitative modeling to evaluate and validate new communication strategies before committing them to production.
- Contribute to the evolution of programming models that expose GPU-aware networking capabilities to application developers.

**What we need to see:**

- 5+ years of hands-on CUDA programming, including writing and optimizing non-trivial GPU kernels.
- M.Sc. or equivalent experience in computer science, computer engineering, or a closely related field.
- Strong understanding of GPU architecture fundamentals: warp scheduling, shared memory, L2 cache, memory coalescing, occupancy tuning, and asynchronous execution.
- Experience with systems-level C/C++ development in performance-critical environments.
- Familiarity with GPU data movement mechanisms such as GPUDirect RDMA and GPU-initiated communication.
- Ability to read and reason about GPU performance profiles (e.g., Nsight Compute, Nsight Systems) and translate observations into actionable optimizations.
- Strong collaboration skills in a multi-national, interdisciplinary environment.

**Ways to stand out from the crowd:**

- Experience developing or optimizing communication kernels in libraries such as NCCL, NVSHMEM, or similar GPU-aware communication frameworks.
- Understanding of distributed deep learning parallelism techniques, including data parallelism, tensor parallelism, pipeline parallelism, expert parallelism, and mixture-of-experts parallelism, and the communication patterns they impose on GPU kernels.
- Background in RDMA, InfiniBand, high-speed networking, and GPU system topology, including NVLink, NVSwitch, PCIe, and network fabrics, and their impact on communication kernel design.
- Experience with overlap techniques such as kernel pipelining, persistent kernels, or cooperative groups to hide communication latency behind compute.
- Proven experience evaluating and optimizing large-scale LLM training or inference workloads, including hands-on work with frameworks such as PyTorch, TensorRT-LLM, or vLLM, and familiarity with emerging serving architectures such as disaggregated serving.

At NVIDIA, you'll work alongside colleagues who demonstrate deep expertise and innovative thinking in the industry, pushing the boundaries of what's possible in AI and high-performance computing. If you're passionate about GPU architecture, low-level kernel optimization, and building the communication fabric for next-generation AI, we want to hear from you!

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family www.nvidiabenefits.com/

### 3.80 Senior HPC Support Engineer, InfiniBand - NVLink

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior HPC Support Engineer, InfiniBand - NVLink |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, MA, Westford (+ US, NC, Durham; US, WA, Redmond; US, CA, Santa Clara; US, NY, New York) |
| 경력 요건 | 5+ years in providing in-depth Customer Support and debugging experience focus |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-HPC-Support-Engineer--InfiniBand---NVLink_JR2022632 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-HPC-Support-Engineer--InfiniBand---NVLink_JR2022632 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are seeking a highly motivated Senior HPC Support Engineer focussing on InfiniBand and NVLink technology, passionate about data center and networking technologies, to provide comprehensive solutions for sophisticated installations, maintenance, or operations for a broad scope of groundbreaking networking products. As a primary point of contact for our customers; assisting them with technical questions, debugging and resolving their issues. As a member of our NVIDIA Experience (NVEX) Global Technical Support team, you are a conscientious, proficient communicator who is fundamentally interested in taking ownership in resolving issues, while ensuring that a high level of customer satisfaction is maintained and delivered. Significant part of the role is also to collaborate with Engineering, Marketing, and Support teams regularly on technical issues.

**What you will be doing:**

- Ability to resolve sophisticated customer concerns and technical issues through meticulous research, reproduction, and solving problems for customers installing our products and supporting systems using Linux Operating Systems (Multi-distro), with the focus on NVIDIA InfiniBand, NVLink and GPU Technology and our End-to-End Solutions
- Responding to customer product support inquiries via telephone, email, or conference calls
- Resolving customer issues during installation, operation, maintenance or product application or interoperability with other vendors
- Participate in multi-functional team meetings and giving feedback to engineering and marketing regarding product requirements, customer experience, support tools, etc.
- As a technical resource develop, re-define and document standard methodologies to provide to internal teams(Support/R&D) for support process and improvements

**What we need to see:**

- 5+ years in providing in-depth Customer Support and debugging experience focussed on large-scale networking and AI Infrastructure environments and products such as InfiniBand, Ethernet and GPU including infrastructure performance, strong interpersonal skills and ability to prioritize/multi-task easily with limited supervision.
- Shown use of established Agentic AI technologies (Claude, Codex, Cursor) in day-today job responsibilities.
- Excellent verbal and written English skills.
- An academic degree from an accredited university or college in Networking, Computer Science/Engineering, or Electrical/IT (or equivalent experience).
- Intellectual curiosity, positive attitude, flexibility, analytical ability, self-motivation, and team-oriented including professional-level communication skills, interpersonal skills with a passion to solve problems.

Profound knowledge and experience (solving) in the following skills:

- Networking Technology, protocols and routing including IP, L2 and L3 on a CCNP/CompTIA Networking+ and Cloud+ level
- Able to debug networking protocols using tools such as TCPDUMP and Wireshark or similar packet generation and analysis tools
- Configuration and operational expertise with traditional network switch/router and Open platforms
- Linux OS System Administration, Networking and Performance on a LFCS/RHCSA level
- Containerized solutions experience on a level of DCA and/or CKA, Virtualization and (KVM/ESXi) and Cloud Infrastructure (AWS/OCI) Technologies

**Ways to stand out from the crowd:**

Knowledge and working experience with the following:

- InfiniBand, RDMA/RoCEv2 and GPU Technology.
- Clustering or HPC Data-Center technologies including Upper Layer Protocols (i.e., NCCL, MPI, Slurm/SchedMD).
- Shell scripting (Bash/Python).
- Linux, Networking and NVIDIA AI Infrastructure and Operations Certifications such as CCNP, CCIE, JNCIE-DC/ENT, RHCE, LFCS, NCP-AII/AIO/AIN

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
105,000 USD – 201,500 USD for Level 3; and 127,500 USD – 247,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.81 Senior RDMA and Networking Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior RDMA and Networking Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam (+ Israel, Tel Aviv) |
| 경력 요건 | 10 years of proven experience in networking protocols |
| 고용형태 | Full time |
| 게시일 | 2026-09-03 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-RDMA-and-Networking-Architect_JR2024292 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-RDMA-and-Networking-Architect_JR2024292 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

At NVIDIA, we are building the networking technologies behind the world’s most demanding AI, cloud, and high-performance computing platforms. RDMA, congestion management, and multipath transport are central to that work, shaping protocol behavior, interoperability, reliability, and end-to-end performance at scale. We are looking for a senior architect or technical leader with deep expertise in networking protocols and the broader interconnect ecosystem to help define the next generation of capabilities across our platforms. This role is ideal for someone who combines strong protocol knowledge with architectural judgment, product sense, and credibility in industry forums. You may come from protocol architecture, NIC or switch design, systems research, or standards leadership, but in all cases you know how to turn technical insight into roadmap impact. In this role, you will work across architecture, hardware, firmware, software, product, and ecosystem partners to shape protocol direction, influence standards, and drive implementable innovation. If you want to help define the future of RDMA and AI networking, we’d love to hear from you!

**What you'll be doing:**

- Define and guide protocol and architecture direction for RDMA and sophisticated transport technologies across next-generation networking platforms, with particular focus on performance, scalability, interoperability, and adaptability.
- Lead technical work spanning RDMA semantics, congestion management, multipath transport, reliability, ordering, virtualization, and software-visible interfaces.
- Develop NVIDIA's viewpoint and contributions across major ecosystem and standards organizations, including UEC, IBTA, IEEE, and OCP.
- Work closely with architects, hardware, firmware, software, validation, and product teams to transform protocol concepts into practical features and prioritized roadmap investments.
- Evaluate standards proposals, protocol extensions, and ecosystem requirements; identify tradeoffs early and drive streamlined technical recommendations.
- Engage with contributors from inside and outside the organization to advance interoperability, performance portability, and adoption within the RDMA ecosystem.
- Use analysis, modeling, experimentation, traces, and system-level reasoning to validate architectural decisions and expose bottlenecks or protocol gaps.
- Represent the technical direction of the work clearly to senior leaders, engineering teams, and external collaborators.

**What we need to see:**

- B.Sc, M.Sc, or PhD in Computer Science, Electrical Engineering, Computer Engineering, or equivalent experience.
- More than 10 years of proven experience in networking protocols, interconnect architecture, systems research, or related areas.
- Strong technical knowledge in one or more fields such as RDMA technologies (InfiniBand, RoCE, verbs and transport semantics), NIC or switch architecture, congestion control algorithms, or multipath transport.
- Strong understanding of modern data center networking, including Ethernet, congestion management, routing and switching interactions, and large-scale system behavior.
- Proven background in protocol definition, contributing to standards, interoperability efforts, or technical leadership within an ecosystem.
- Ability to reason across hardware, firmware, software, and system architecture boundaries and make well-grounded technical tradeoffs.
- Strong record of influencing technical direction across multi-functional teams and aligning diverse collaborators around architecture decisions.
- Strong interpersonal skills, including the ability to convey complex technical perspectives clearly in both internal and external environments.

**Ways to stand out from the crowd:**

- Experience engaging in or leading initiatives in UEC, IBTA, IEEE, OCP, or comparable industry standards and ecosystem organizations.
- Expertise in SmartNICs, DPUs, NIC architecture, switch architecture, or hardware/software co-design for sophisticated networking systems.
- Deep background in congestion control — algorithm development, analysis, simulation, or deployment at scale in data center or HPC environments.
- Experience with multipath transport protocols, load balancing, or adaptive routing across large-scale fabrics.
- Familiarity with GPU networking, GPUDirect RDMA, collective communication patterns, or AI and HPC workload behavior over RDMA fabrics.

NVIDIA is committed to fostering a diverse work environment and is proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

We will ensure that individuals with disabilities are provided reasonable accommodation to participate in the job application or interview process, perform essential job functions, and receive other benefits and privileges of employment. Please contact us to request an accommodation.

### 3.82 Senior Security Lead, DOCA

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Security Lead, DOCA |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam |
| 경력 요건 | 12+ years in software |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Security-Lead--DOCA_JR2030555 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Security-Lead--DOCA_JR2030555 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s motivated by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

NVIDIA DOCA is the software framework behind NVIDIA BlueField networking platforms, used by cloud providers and enterprises to build accelerated, secure infrastructure. As DOCA’s scope, release cadence, and customer base keep growing, security has become an organization-wide focus area. We are looking for a Senior Security Engineer in Israel to serve as the DOCA Security Champion. This role sets the security bar for every DOCA release and connects engineering, release management, Product Security, and PSIRT.

**What you'll be doing:**

- Leading the security practices and processes of DOCA: defining the secure development lifecycle, policies and standards, and driving their adoption across teams.
- Owning security governance across DOCA SDK, Networking and Services, and coordinating the per-area Security Champions.
- Supervising the vulnerability management end-to-end: container and dependency scans, CVE triage, fix tracking to closure, and healthy nightly security tooling.
- Driving the exception and waiver process with Product Security, backed by documented risk analysis and expiry dates.
- Building security gates and SLAs into the release process with release managers.
- Leading critical-CVE response, from first report through fix ownership, release impact, and PSIRT customer communication. Joining architecture and threat-model reviews alongside the owning engineers
- Reporting on security posture to DOCA leadership, and building the practice through documentation, training and automation.

**What we need to see:**

- B.Sc. or M.Sc. in Computer Science, Electrical Engineering, or a related field (or equivalent experience).
- 12+ years in software, firmware or systems security, including ownership of a product security program for shipping software.
- Proven threat modeling and security architecture across layers, from embedded firmware and kernel drivers to services and applications.
- Hands-on vulnerability management: SCA and container scanning, CVE triage, CVSS scoring, SBOM, and waiver or exception processes.
- Strong Linux and systems background, enough to triage kernel, user-space and container issues with engineers.
- Experience defining or running a secure development lifecycle (SDL) and driving compliance through a release process.
- Ability to influence directors and senior engineers across teams without direct authority.

**Ways to stand out from the crowd:**

- Experience with embedded or firmware security, including secure boot and update flows.
- Background in PSIRT or product security incident response, including customer-facing advisories.
- A track record of training and mentoring Security Champions across engineering teams.
- Familiarity with open-source licenses and supply-chain compliance and with secure CI/CD pipelines.
- Experience supporting cloud service providers and their security requirements.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you. NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

##### LI-Hybrid

### 3.83 Senior Software Architect, AI Systems and Networking

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Architect, AI Systems and Networking |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, CA, Remote) |
| 경력 요건 | 12+ years in systems software and/or networking with demonstrated ownership of |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Architect--AI-Networking_JR2008501 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Architect--AI-Networking_JR2008501 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

An applied research team within NVIDIA’s Networking Systems & Software Architecture group is solving some of AI’s hardest infrastructure problems. The team builds systems-level software that moves data between GPUs, nodes, and storage at the speed modern AI demands—spanning low-level transport optimization, hardware-software co-design, and communication frameworks that plug directly into production AI stacks. The team's charter expands into emerging domains including quantum computing interconnects.

The Senior Architect role is to own modules and projects end-to-end—from scoping research questions to shipping production code. It calls for a recognized expert who drives technical decisions, pulls in ideas from research and industry, and regularly prototypes new approaches to prove a point. The work lives at the boundary of applied research and production engineering!

**What you will be doing:**

- Architecting and implementing high-performance communication and memory management libraries for distributed AI
- Driving hardware-software co-optimization with GPU, DPU, NIC, and switch teams through GPUDirect RDMA, NVLink, and next-generation interconnects
- Profiling and optimizing data movement across GPU memory, system DRAM, NVMe, and network fabrics
- Integrating networking capabilities into AI serving stacks such as vLLM, SGLang, and TensorRT-LLM
- Contributing to and maintaining open-source projects, mentoring engineers, conducting design reviews, and prototyping experimental technologies to evaluate their viability

**What we need to see:**

- 12+ years in systems software and/or networking with demonstrated ownership of complex projects.
- MS, PhD or equivalent experience in Computer Science, Computer Engineering, Electrical Engineering, or a related field.
- Solid understanding of high-performance networking: InfiniBand, RoCE, RDMA, NVLink, GPUDirect.
- Strong C/C++/Rust systems programming with comfort in performance profiling and low-level debugging.
- Understanding of ML systems concepts—transformer architectures, KV cache mechanics, model parallelism, or distributed training and inference patterns.

**Ways to stand out from the crowd:**

- Knowledge of ML inference frameworks (vLLM, SGLang, TensorRT-LLM) and their communication requirements.
- Knowledge of storage networking (NVMe-oF, GPUDirect Storage, S3).
- Background of Reinforcement Learning systems.

With competitive salaries and a comprehensive benefits package, NVIDIA is widely regarded as one of the most desirable technology employers in the world. Our teams are composed of some of the most forward‑thinking and driven engineers in the industry, and we continue to grow rapidly. If you are a senior data engineer passionate about building large‑scale, high‑impact data platforms, we’d love to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
232,500 USD – 442,000 USD for Level 5; and 285,000 USD – 546,000 USD for Level 6.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.84 Senior Software Architect, GPU Networking

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Architect, GPU Networking |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv (+ Israel, Raanana; Israel, Yokneam) |
| 경력 요건 | 5+ years of relevant software development experience in Linux environments |
| 고용형태 | Full time |
| 게시일 | 2026-09-03 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Architect--GPU-Networking_JR2023535 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Architect--GPU-Networking_JR2023535 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. The GPU Networking Software Architecture team is looking for a Senior Software Architect to help shape software for next-generation AI infrastructure. In this role, you will combine hands-on software architecture and development with system-level thinking. You will collaborate with experienced architects and engineering teams across NVIDIA while expanding your software architecture skills. Join us to help build the technologies that connect and manage large-scale accelerated computing systems.

**What you’ll be doing:**

- Contribute to the architecture and prototyping of GPU networking software for large-scale AI infrastructure.
- Analyze requirements, evaluate design alternatives, and document technical decisions and trade-offs.
- Develop proofs of concept to evaluate interfaces, performance, resiliency, and software-hardware interactions.
- Collaborate with GPU, switch, firmware, driver, networking software, product, and architecture teams to move concepts toward implementation.
- Build knowledge of the GPU networking software stack and take increasing ownership of well-defined architectural areas.

**What we need to see:**

- B.Sc. or M.Sc. in Computer Science, Electrical Engineering, Computer Engineering, or a related field, or equivalent experience.
- 5+ years of relevant software development experience in Linux environments.
- Strong understanding of software engineering fundamentals, including debugging, testing, data structures, concurrency, and operating-system concepts.
- Solid foundational knowledge of computer networking.
- Ability to understand complex systems, reason about component interfaces and design trade-offs, and communicate technical ideas clearly.
- Curiosity, initiative, collaborative problem-solving skills, and an eagerness to learn from experienced architects and engineers.
- Ability to work effectively with teams across locations and time zones.

**Ways to stand out from the crowd:**

- Knowledge in one or more of the following: Ethernet and IP datacenter protocols, management and telemetry protocols, GPU interconnects, Linux kernel or driver development, and network operating systems.
- Experience building prototypes or contributing to system-level architecture and design documents.
- Familiarity with AI communication libraries or programming models such as NCCL, UCX, MPI, CUDA, or equivalents.
- Knowledge of Kubernetes, containers, or cloud-native infrastructure.
- Experience analyzing performance, reliability, resiliency, or observability in complex software systems.

NVIDIA is widely considered one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you are creative, collaborative, and excited to grow from hands-on software development into software architecture, we want to hear from you.

### 3.85 Senior Software Engineer - RDMA and Doca

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer - RDMA and Doca |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | China, Shanghai (+ China, Beijing) |
| 경력 요건 | 5+ years of practical experience |
| 고용형태 | Full time |
| 게시일 | 2026-08-17 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer---RDMA-and-Doca_JR2023358-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer---RDMA-and-Doca_JR2023358-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking for an experienced Software Engineer with a strong background in networking and virtualization technologies. This full-time position requires close collaboration with other NVIDIA SW and SW architecture teams, pre-sale teams and different industry leading architecture and RnD teams to develop leading SW solutions and stack. The role requires a strong knowledge of server/Cloud networking and virtualization technologies and top SW development skills.

**What you’ll be doing:**

- Working with NVIDIA top customers RnD, getting familiar with their applications and needs.
- Building cutting edge POC prototypes which later to be productize and delivered.
- Closely work with various development and architecture teams and take major part of SW development.

**What we need to see:**

- Bachelor or above in Computer Science or computer engineering or related discipline
- 5+ years of practical experience
- Strong C/C++ programming skills
- Experiences using C/C++ in Linux (user and/or kernel modes)
- Good networking knowledge and be familiar with L2 bridging, L3 routing and protocols
- Advantage – knowledge at RDMA, congestion control, retransmission, collective communication lib
- advantage - triage and debug complicated system issue, performance tunning and bottleneck analysis

**Ways to stand out from the crowd:**

- Demonstrated ability to work in a cross-functional team environment
- Self-motivated, ability to work with little definition and supervision while multi-tasking and prioritizing across a number of projects and initiatives

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people on the planet working for us. If you're creative and autonomous, we want to hear from you!

##### LI-Hybrid

### 3.86 Senior Software Engineer, DOCA

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, DOCA |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam (+ Israel, Raanana; Israel, Tel Aviv) |
| 경력 요건 | 8+ years of systems software development experience in C/C++ on Linux |
| 고용형태 | Full time |
| 게시일 | 2026-11-06 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--DOCA_JR2028819 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--DOCA_JR2028819 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

Join NVIDIA's DOCA Security team and become a pivotal player in transforming the AI landscape! As a Senior Software Engineer, you will be at the forefront of developing NVIDIA Sentry, a groundbreaking security software framework. Our work encompasses DOCA Argus for host-memory introspection without agents and DOCA Tower, Sentry’s AI security gateway. This role provides a chance to define, implement, and test security features that protect AI agents at runtime, ensuring a flawless and secure computing environment.

**What you'll be doing:**

- Build and develop innovative runtime-security services on the BlueField DPU using C/C++ and Rust.
- Develop agentless host-memory introspection tools to uncover Linux process and container activity, allowing runtime threat detection.
- Develop gateway capabilities to inspect AI-agent requests and enforce access policies for models, tools, and data.
- Connect workload context with network controls to support AI-agent containment outside the host.
- Maintain host introspection accuracy across various Linux kernel versions, distributions, and host architectures, treating the observed host state as untrusted input.
- Test and optimize runtime monitoring and traffic enforcement for performance and reliability under load.
- Collaborate with security researchers and architects to transform threat models into effective runtime detections and enforcement features.
- Work closely with the DOCA SDK, drivers, Linux kernel, firmware, and hardware teams to deliver coordinated security features.

**What we need to see:**

- B.Sc. or M.Sc. in Computer Science, Software Engineering, or equivalent experience in a related field.
- 8+ years of systems software development experience in C/C++ on Linux, with a willingness to work in Rust.
- Strong understanding of Linux internals, including memory management, processes, and the networking stack.
- Solid networking fundamentals, including TCP/IP, HTTP, and TLS.
- Hands-on experience with Linux containers and Kubernetes.
- Proven experience in debugging, profiling, and building automated tests for Linux software.
- Strong analytical and communication skills, capable of explaining technical decisions across teams.

**Ways to stand out from the crowd:**

- Background in runtime security, memory forensics, or virtual-machine introspection.
- Experience with proxies, policy engines, or workload identity systems.
- Knowledge of IPsec/IKEv2 with strongSwan or a similar IKE daemon.
- Familiarity with NVIDIA OpenShell or similar sandbox runtimes for AI agents.
- Contributions to upstream open-source projects through code, reviews, testing, or maintenance.

NVIDIA is well known as one of the technology industry's most attractive places to work. We have some of the most creative and committed professionals globally on our team. If you have a passion for developing systems that secure AI workloads, we want to hear from you. Join us and make a lasting impact on the world! Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package.

### 3.87 Senior Software Engineer, DOCA HBN

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, DOCA HBN |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv |
| 경력 요건 | minimum of 5+ years of software development experience in areas such as data forwarding |
| 고용형태 | Full time |
| 게시일 | 2026-11-27 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--DOCA-HBN_JR2028676 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--DOCA-HBN_JR2028676 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is a leader in computer graphics, PC gaming, accelerated computing, and AI. Within NVIDIA, the Networking Business Unit is building chips, systems, and software that power the most advanced data center and hyper-converged networks of today and tomorrow. The NVIDIA BlueField® data processing unit (DPU) and NVIDIA ConnectX® series of SmartNICs ignite outstanding innovation for modern data centers by offloading, accelerating, and isolating a broad range of sophisticated networking, storage, and security services.

We are looking for a highly motivated software engineer with experience in data forwarding technologies, Linux kernel and container networking, network functions virtualization (NFV), and related areas to join our team and work on innovative offload solutions. You will develop software for various networking offload and virtualization use cases as well as data forwarding on Ethernet switching platforms. You will use the latest software development tools and techniques and gain extensive knowledge of modern data center architectures and workload acceleration.

**What you’ll be doing:**

- Design, develop, test, and maintain new functionality and improvements to existing functionality related to offloading various networking services.
- Design, develop, test, and maintain system software components related to networking.
- Work on data forwarding functionality on Ethernet switching platforms.
- Lead and guide cross-functional teams on large feature development activities.
- Collaborate with team members, architects, QA, and Support teams on feature definition, development, release, and bug fixing.

**What we need to see:**

- B.Sc. or M.Sc. degree in Computer Engineering, Computer Science, or a related field (or equivalent experience).
- A minimum of 5+ years of software development experience in areas such as data forwarding, NFV, SDN, kernel and container networking, SmartNICs, and offload solutions.
- Strong and validated experience in C programming.
- Strong technical abilities, problem-solving, design, coding, and debugging skills.
- Ability to lead feature development, take full ownership of tasks from A-Z, and deliver independently with minimal supervision.
- Quickly understand new requirements and technologies and swiftly prototype and implement solutions.

**Ways to stand out from the crowd:**

- Experience in virtualized networking and SRIOV, and packet processing using OpenVSwitch.
- Background in Linux kernel networking internals.
- Knowledge of routing and control plane technologies such as EVPN, Segment Routing, PIC, etc.
- Participation in the open-source community.
- Python, C++ and Rust programming skills.

 

With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and talented people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you.

### 3.88 Senior Software Engineer, DOCA SDK

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, DOCA SDK |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Raanana (+ Israel, Yokneam) |
| 경력 요건 | 8+ years of experience developing in C/C++ |
| 고용형태 | Full time |
| 게시일 | 2026-10-13 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Engineer--DOCA-SDK_JR2021322 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Engineer--DOCA-SDK_JR2021322 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Senior Software Engineer to join our team developing the core technologies behind NVIDIA's SmartNIC platform. Your work will directly impact next-generation AI infrastructure, cloud networking, and high-performance data centers used by customers around the world.

As part of the team, you will contribute to the NVIDIA DOCA SDK ([NVIDIA DOCA Software Framework](https://developer.nvidia.com/networking/doca)), enabling developers to build hardware-accelerated, cloud-native networking and security applications. You will also collaborate on the Linux Foundation's DPDK project, helping deliver industry-leading packet processing performance and scalable networking solutions.

**What you'll be doing:**

- Architect, design, and develop next-generation networking acceleration technologies.
- Build and enhance core software components within the NVIDIA DOCA SDK.
- Work closely with architects, customers, and engineering teams to understand requirements and deliver scalable, high-performance solutions.
- Collaborate across the software stack, including applications, virtualization, drivers, Linux kernel, firmware, and hardware teams.
- Drive technical decisions and contribute to the design of performant, maintainable software.

**What we need to see:**

- B.Sc. in Computer Science, Software Engineering, or equivalent practical experience.
- 8+ years of experience developing in C/C++
- Experience with Linux development tools and debugging.
- Solid understanding of networking concepts and protocols (such as Ethernet, TCP/IP, or similar).
- Experience with virtualization technologies.
- Strong analytical and problem-solving skills.
- Experience optimizing software performance.Good understanding of operating systems and computer architecture.

**Ways to stand out from the crowd:**

- Experience developing high-performance or low-latency software.
- Background with DPDK, RDMA, or similar networking technologies.
- Experience designing APIs or SDKs.
- Contributions to open-source projects such as DPDK, OVS, or the Linux Kernel.
- A collaborative mindset, curiosity, and excellent communication skills.

NVIDIA is widely considered to be one of the technology world's most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're passionate about solving complex technical challenges and building software that powers the future of AI and cloud infrastructure, we'd love to hear from you.

NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status, or any other characteristic protected by law.

### 3.89 Senior System Software Architect, AI and GPU Networking

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Architect, AI and GPU Networking |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv (+ Israel, Yokneam) |
| 경력 요건 | 5+ years of industry experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-System-Software-Architect--AI-and-GPU-Networking_JR2029853 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-System-Software-Architect--AI-and-GPU-Networking_JR2029853 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been defining computer graphics, PC gaming, and accelerated computing for more than 25 years. With an outstanding legacy of innovation, driven by phenomenal technology, and extraordinary people, NVIDIA is looking for a strong technical senior architect to join us in shaping the future. Senior Architects are innovators who can translate business needs into workable technology solutions. Their expertise is deep and broad. They are hands on, producing both detailed technical work and high-level architectural designs.

As a Senior architect in the AI Networking Research team, you will explore technological challenges on accelerated networking and building AI data centers. Research new transport functions and semantics for optimizing AI workloads, AI systems communication and accelerations and much more. You will also be leading architectural and development efforts across numerous technological fields, related to the modern AI data center, such as distributed AI and deep learning solutions, data analytics, High Performance Computing (HPC), Software Defined Networking (SDN), virtualization, storage, and more.

**What you’ll be doing:**

- Enhance NVIDIA’s GPU Networking offerings for accelerating AI workloads, such as NVIDIA Dynamo, NVIDIA NIXL and NVIDIA UCX, tailored to the unique requirements of AI workloads.
- Co-design hardware features (e.g., in GPUs, DPUs, or interconnects) that accelerate data movement and enable new capabilities for inference and model serving.
- Identify and evaluate new technologies, innovations and partner relationships for alignment with our technology roadmap and business value.
- Lead architecture and design of new technologies and innovations such as runtime systems, communication libraries, AI-specific technologies.
- Lead proof-of-concept development to evaluate and drive such technologies.

**What we need to see:**

- Hold a B.Sc., M.Sc. or Ph.D. in Computer Science, Electrical or Computer Engineering from a leading university (or equivalent experience).
- 5+ years of industry experience (or equivalent) in system architecture, AI systems architecture, scaling of AI, parallelism of A
- I frameworks, or deep learning training workloads.
- Experienced in algorithm design, system programming, computer architecture and operating systems.
- Experienced in virtualization, networking and storage.
- Deep understanding of performance profiling and optimization techniques, together with defining and using hardware features.
- Strong programming and software development skills.
- Ability and flexibility to work and communicate effectively in a multi-national, multi-time-zone corporate environment.

**Ways to stand out from the crowd:**

- Shown research track record.
- Have experience and passion for system architecture, CPU/GPU/memory/storage/networking.
- Stellar communication skills.
- Knowledge in Deep Learning frameworks and AI communication libraries (NCCL, UCX, MPI and equivalents).
- Deep understanding of Inference and Training workloads and optimizations, like Prefill/Decode, data parallelism, Tensor parallelism, **FSDP** and others.

### 3.90 System Software Architect, AI and GPU Networking

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | System Software Architect, AI and GPU Networking |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | China, Beijing (+ China, Shanghai) |
| 경력 요건 | 5+ years of industry experience |
| 고용형태 | Full time |
| 게시일 | 2026-02-26 |
| 분야 분류 | 인터커넥트·네트워크(RDMA/NIC/패브릭) |
| 관심 분야 매칭 | **A** — 펌웨어·시스템SW·인터커넥트로 인접 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Beijing/System-Software-Architect--AI-and-GPU-Networking_JR2013092 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/China-Beijing/System-Software-Architect--AI-and-GPU-Networking_JR2013092 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been defining computer graphics, PC gaming, and accelerated computing for more than 25 years. With an outstanding legacy of innovation, driven by phenomenal technology, and extraordinary people, NVIDIA is looking for a strong technical senior architect to join us in shaping the future. Senior Architects are innovators who can translate business needs into workable technology solutions. Their expertise is deep and broad. They are hands on, producing both detailed technical work and high-level architectural designs.

As an architect in the AI Networking Research team, you will explore technological challenges on accelerate networking and building AI data centers. Develop and research new transport functions and semantics for optimizing AI workloads, AI systems communication and accelerations and much more. You will also be part of architectural and development efforts across numerous technological fields, related to the modern AI data center, such as distributed AI and deep learning solutions, data analytics, High Performance Computing (HPC), Software Defined Networking (SDN), virtualization, storage, and more.

**What you’ll be doing:**

- Enhance NVIDIA's GPU Networking offerings for accelerating AI workloads, such as NVIDIA Dynamo, NVIDIA NIXL and NVIDIA UCX, tailored to the unique requirements of AI workloads.
- Design and prototype features and optimizations that accelerate data movement and enable new capabilities for inference and model serving - focusing on throughput, latency, and memory efficiency..
- Identify and evaluate new technologies, innovations and partner relationships for alignment with our technology roadmap and business value.
- Develop and evaluate innovative features with respect to runtime systems, communication libraries, AI-specific technologies.
- Develop and evaluate enhancements to communication libraries such as NIXL, UCX, and GPUnetIO, tailored to the unique demands of AI workloads.

**What we need to see:**

- Hold a M.Sc. or Ph.D. in Computer Science, Electrical or Computer Engineering from a leading university (or equivalent experience).
- 5+ years of industry experience (or equivalent) in system architecture, AI systems architecture, scaling of AI, Parallelism of AI frameworks, or deep learning training workloads.
- Experienced in algorithm design, system programming, computer architecture and operating systems.
- Experienced in virtualization, networking and storage.
- Deep understanding of performance profiling and optimization techniques, together with defining and using hardware features.
- Strong programming background in C++, Python, and ideally CUDA or other GPU programming models.
- Ability and flexibility to work and communicate effectively in a multi-national, multi-time-zone corporate environment.

**Ways to stand out from the crowd:**

- Shown research track record.
- Have experience and passion for system architecture, CPU/GPU/memory/storage/networking.
- Stellar communication skills.
- Knowledge in Deep Learning frameworks and AI communication libraries (NCCL, UCX, MPI and equivalents).
- Deep understanding of Inference and Training workloads and optimizations, like Prefill/Decode, data parallelism, Tensor parallelism, FDSP and others.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you! NVIDIA is committed to fostering a diverse work environment and proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.91 Developer Technology Engineer - Simulation

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Developer Technology Engineer - Simulation |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | 3+ years of relevant work |
| 고용형태 | Full time |
| 게시일 | 2026-09-19 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Developer-Technology-Engineer---HPC_JR2020295 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/Developer-Technology-Engineer---HPC_JR2020295 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

Join our global Developer Technology (DevTech) team at NVIDIA, where we drive innovation and improve the value of our platforms for developers. We are seeking a passionate colleague to work as a Developer Technology Engineer. Our DevTech team is a global organization dedicated to pushing the boundaries of computing. Would you enjoy researching parallel algorithms to accelerate HPC workloads on advanced computer architectures? Is it rewarding to investigate, find, and eliminate system bottlenecks to achieve the best possible performance of computer hardware? If so, we invite you to consider this role!

**What you'll be doing:**

- Collaborating closely with key application developers to understand and address their current and future challenges. Developing and optimizing core parallel algorithms and data structures, providing top solutions with GPUs through reference code and direct app contributions.
- Working intimately with diverse groups at NVIDIA including architecture, research, libraries, tools, and system software teams. Your insights will influence the development of next-generation architectures, software platforms, and programming models by investigating their impact on application performance and developer efficiency.
- Researching and developing innovative techniques in HPC or Physical AI. You'll conduct comprehensive analysis and optimization to ensure the best possible performance on current and next-generation GPU architectures.

**What we need to see:**

- PhD degree in high-performance computing or simulation field, or equivalent experience and 3+ years of relevant work.
- Strong communication and organization skills, with a logical approach to problem solving, good time management, and task prioritization skills.
- Strong knowledge of C++, software development, programming techniques, and algorithms.
- Strong knowledge of CUDA and parallel computing.
- Proficiency in Computational Science and Engineering, including numerical methods, physics-based simulation, HPC workflows, and simulation-based Physical AI applications.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

##### deeplearning

### 3.92 Inference Performance Engineer, Agent Driven Inference Optimization

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Inference Performance Engineer, Agent Driven Inference Optimization |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CA, Remote) |
| 경력 요건 | 3+ years of relevant engineering experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Inference-Performance-Engineer--AI-Inference-Configuration-Optimization_JR2021689 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Inference-Performance-Engineer--AI-Inference-Configuration-Optimization_JR2021689 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is recruiting a Senior Inference Performance Engineer to push NVIDIA's performance limits on large-scale AI inference benchmarks. This position provides an outstanding opportunity to employ your optimization knowledge in an autonomous optimization framework. AI agents use this framework to repeatedly run benchmark, profile, and tune processes, amplifying the impact of every technique you design. If you enjoy extracting maximum performance from GPUs and scaling your skills beyond your individual efforts, this role is a great fit!

**What you'll be doing:**

- Distill your performance instincts into reusable skills, workflows, and evidence-backed methodologies that AI agents can complete autonomously. Review agent-generated experiments, validate findings, and curate best-known configurations.
- Performance improvement of AI inference workloads that methodically increase throughput-per-GPU and user interactivity by exploring configuration options, parallelism techniques, batching, KV cache handling, quantization, and speculative decoding settings.
- Measure and optimize both aggregated and disaggregated serving architectures across TensorRT-LLM, SGLang, vLLM, and Dynamo on NVIDIA's latest GPU platforms.
- Profile workloads using Nsight Systems, kernel traces, and internal analysis tools. Use roofline and speed-of-light analysis to find credible headroom and drive fixes from hypothesis to measured wins.
- Land improvements upstream: serving framework patches, optimized kernels, and deployment recipes that advance the public Pareto frontier while maintaining strict model correctness.
- Collaborate with TensorRT-LLM, SGLang, vLLM, kernel, benchmarking, and GPU architecture teams to convert profiling insights into delivered performance improvements.

**What we need to see:**

- BS, MS, or PhD in Computer Science, Computer Engineering, Electrical Engineering, Applied Math, or a related field, or equivalent experience.
- 3+ years of relevant engineering experience.
- Must have: Extensive knowledge of the efficiency and optimization involved in AI model execution, covering continuous batching, throughput-latency tradeoffs, KV cache and memory limitations, parallel processing techniques, MoE serving, quantization, and meeting serving SLAs.
- Must have: Hands-on experience benchmarking and profiling GPU workloads using tools such as Nsight Systems, Nsight Compute, CUPTI, or PyTorch profiler, and interpreting kernel-level performance data.
- Strong Python engineering skills and the ability to navigate and modify large C++/CUDA serving codebases.
- Rigorous experimental methodology with controlled single-variable comparisons, reproducible benchmarks, and evidence-backed optimization decisions.
- Strong written and verbal communication skills to explain performance tradeoffs clearly to both humans and documentation for autonomous systems.

**Ways to stand out from the crowd:**

- Direct contributions to TensorRT-LLM, vLLM, SGLang, FlashInfer, Dynamo, or comparable inference frameworks.
- Experience with disaggregated serving, wide expert-parallel MoE inference, KV cache transfer, or NCCL/NIXL/NVSHMEM communication at multi-node scale.
- CUDA kernel authorship or optimization experience on Hopper/Blackwell architectures, focusing on Tensor Cores, TMA, and warp specialization.
- Proven results on public inference benchmarks such as MLPerf Inference or SemiAnalysis InferenceX.
- Experience building or operating agentic AI workflows to automate engineering tasks.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/) 

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
120,000 USD – 247,000 USD for Level 2; and 157,500 USD – 299,000 USD for Level 3.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.93 SWQA Test Development Intern, GPU Communications Libraries - 2027

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | SWQA Test Development Intern, GPU Communications Libraries - 2027 |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | China, Shanghai |
| 경력 요건 | Currently pursuing a MS or higher degree in CS/EE/CE |
| 고용형태 | Full time |
| 게시일 | 2026-08-20 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/SWQA-Test-Development-Intern--GPU-Communications-Libraries---2027_JR2023690 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/China-Shanghai/SWQA-Test-Development-Intern--GPU-Communications-Libraries---2027_JR2023690 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

**What you’ll be doing:**

- Be responsible for running test cases to validate NVIDIA GPU Communications Libraries (NCCL, NVSHMEM, UCX, GDRCopy, GPUDirect RDMA etc).
- Be responsible to automate test cases and maintain the automation scripts.
- Collaborate with Developer, PM, marketing, and engineering teams on crafting test plan and implementing validation.

**What we need to see:**

- Currently pursuing a MS or higher degree in CS/EE/CE
- Good experience using AI development tools to design and automate tests
- Experience with Linux OS
- Good at Shell/Python programming skills
- Fluent oral and written English
- Good QA sense, knowledge, and experience in software testing
- Great problem-solving skills with strong interpersonal skills, quick learner, proactive, innovative, and committed
- Strongly self-motivated with a passion to learn new hardcore technology
- Able to work 5 days every week with 12 months available

**Ways to stand out from the crowd:**

- Experience building AI-driven solutions that improve efficiency and enhance end-to-end QA workflows
- Experiences in C/C++ programming and debug skills
- Experience with CUDA programming and NVIDIA GPUs
- Knowledge of high-performance networks like InfiniBand, RoCE, etc

### 3.94 Senior AI-Native Systems Software Engineer, TensorRT

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior AI-Native Systems Software Engineer, TensorRT |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 4+ years of relevant software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-AI-Native-Systems-Software-Engineer--TensorRT_JR2016396 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-AI-Native-Systems-Software-Engineer--TensorRT_JR2016396 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Are you passionate about redefining how software is built in the age of Generative AI? Join NVIDIA’s TensorRT team to help lead a first-of-its-kind, AI-native initiative designed to make TensorRT the default entry point for out-of-framework inference globally. We are moving beyond traditional development cycles with a new framework built from the ground up to leverage swarms of AI agents to produce high-performance, high-quality, modern C++ software at an unprecedented scale.

If you are a systems-thinking C++ engineer who wants to help scale out an agentic development framework, stay on top of state-of-the-art deep learning breakthroughs, and improve users’ experience with lightning-fast model onboarding, we want to hear from you!

**What you'll be doing:**

- Architecting an AI-native framework: Help design and build a codebase and architecture that scales beyond human capacity, supporting large numbers of AI agents working in parallel to generate, test, and validate production-grade software.
- Scaling through agentic workflows: Improve the ratio of compute-to-software output by adopting and building AI-native tools, multi-agent orchestrators, and codebase harnesses that keep humans focused on the highest-value work..
- Rapid prototyping with SOTA models: Act as a technical scout, identifying industry and academic breakthroughs (e.g., new attention mechanisms, KV cache strategies) and dispatching AI agent swarms to prototype and integrate these capabilities into our framework.
- Delivering a great user experience: Ensure a seamless, high-performance path to production for the latest model families (LLMs, Diffusion, Audio, Vision and multi-modal models).
- Extreme performance optimization: Work at the intersection of Python orchestration and C++ engine-level optimizations to achieve major latency and throughput gains for critical customer use cases.

**What we need to see:**

- BS, MS, or PhD in Computer Science, Computer Engineering, AI, or equivalent experience.
- 4+ years of relevant software development experience.
- Strong modern C++ skills: Proficiency with C++11/14/17 (or newer) and the STL, with an emphasis on clean, maintainable, performant code.
- Deep learning familiarity: Experience with modern inference frameworks and an understanding of the architectural nuances of LLMs, Diffusion, and multi-modal models.
- Systems thinking: Interest in how software architecture must evolve to support automated, agent-driven development and indefinitely scaling codebases.
- End-to-end product sense: Ability to translate high-level customer needs into concrete technical requirements and user-centric solutions.
- Pragmatic execution: Demonstrated ability to go from customer requests to production-quality software on tight timelines.
- Collaborative mindset: Excellent communication skills and comfort working across internal organizations and with customers.

**Ways to stand out from the crowd:**

- Agentic framework experience: Hands-on work with AI agent orchestrators or multi-agent coding frameworks, or experience building custom agentic coding harnesses for production software.
- CUDA & kernel expertise: Experience with CUDA programming or exposure to kernel generation / autotuning efforts.
- High-velocity prototyping: A track record of rapidly turning state-of-the-art papers into working prototypes in days, not weeks.
- Performance profiling skills: Expertise in software performance analysis, profiling, and optimization (CPU and/or GPU), including using tooling to drive measurable wins.

NVIDIA is widely considered to be one of the technology world's most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative, autonomous, and love a challenge, come join our team and help us build the future of high-performance AI inference technology!

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.95 Senior Inference Engineer, GPU Kernel Optimization

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Inference Engineer, GPU Kernel Optimization |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, NY, New York; US, WA, Seattle) |
| 경력 요건 | 6+ years of relevant industry experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Inference-Engineer--GPU-Kernel-Optimization_JR2021962 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Inference-Engineer--GPU-Kernel-Optimization_JR2021962 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We're now looking for a Sr. Inference Engineer, for GPU Kernel Optimization! What does it take to push every LLM inference operation to its performance ceiling? Our LLM Inference Performance Analysis and Optimization team builds the answer from the ground up. We develop silicon-measured kernel benchmarking infrastructure, model-level performance projection tooling, and agentic optimization systems that improve GPU kernels at the assembly layer. Our team works closely with compiler, kernel, hardware, and framework organizations across NVIDIA to surface bottlenecks and ship measurable gains. If driving GPU performance at the frontier of LLM inference sounds like your kind of challenge, we'd love to meet you!

**What you'll be doing:**

The role drives three interconnected systems, all aimed at accelerating NVIDIA's LLM inference stack. The first is GPU kernel microbenchmarking: measuring competing kernel implementations at real-silicon fidelity across the full configuration space that production LLM deployments demand. The second is end-to-end model performance analysis: connecting performance evidence to model-level serving economics, surfacing high-value optimization opportunities, and producing optimization policies for production inference deployments. The third is agentic kernel optimization: applying AI-driven analysis to diagnose performance gaps, explore optimization opportunities across the kernel ecosystem, and validate findings with rigorous silicon measurements. All three streams converge in close collaboration with compiler, hardware, kernel, and framework teams to deliver upstream improvements and production-grade performance gains.

**What we need to see**

- Master's or PhD in Computer Science, Computer Engineering, or a related field, or equivalent experience.
- 6+ years of relevant industry experience.
- Experience building or directing agentic AI systems — code generation, automated optimization, or multi-step reasoning workflows.
- Strong Python and C++ skills with proven software engineering fundamentals.
- Hands-on GPU profiling with CUPTI, NSYS, and NCU; proven track record to attribute bottlenecks across kernel execution, compiler decisions, and runtime scheduling.
- Direct experience with LLM inference frameworks such as TRT-LLM, SGLang, or vLLM and clear understanding of how kernel selection drives model-level throughput and latency.
- Working knowledge of GPU kernel optimization — CUDA, CUTLASS, Triton, or equivalent — and the ability to read PTX or SASS output.

**Ways to stand out from the crowd**

- Deep knowledge of SASS/PTX-level kernel analysis, compiler middle-end optimization, or GPU code generation pipelines (LLVM, MLIR, ptxas, or similar).
- Track record shipping agentic systems end-to-end — tool invent, multi-agent orchestration, and silicon-verified validation — within a performance engineering or kernel optimization context.
- Active contributions to open-source LLM inference or GPU kernel libraries (FlashInfer, Triton, CUTLASS, or similar).

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 187,500 USD – 364,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.96 Senior Software Engineer - CUDA and Unified Memory

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer - CUDA and Unified Memory |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin) |
| 경력 요건 | Minimum of 10+ years of related development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---CUDA-and-Unified-Memory_JR2014177 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---CUDA-and-Unified-Memory_JR2014177 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are hiring software engineers to work on the CUDA driver, a core component of our platform for accelerating general purpose computation on the GPU. Our team delivers features and improvements to better realize the potential of NVIDIA hardware for a growing range of computational workloads, ranging from deep learning, scientific computation, and self-driving cars to video games and virtual reality!

CUDA defines a unified programming model across a range of system configurations and hardware capabilities. To accomplish this, the CUDA driver interacts with GPU hardware, kernel mode drivers, and the operating system. Unified Memory kernel driver provides kernel memory management that enables these advanced features.

**What you'll be doing:**

As a member of our team, you will apply your design, coding expertise, and creativity, and to collaborate with peers across NVIDIA to deliver upon the best compute platform in the world. You will craft sophisticated solutions to exciting problems shaping the future direction of CUDA!

- Architect, and implement new features for new chips and new kernel features
- Coordinate with other teams to accomplish your work daily
- Help define forward-looking improvements to the CUDA APIs and programming model
- Write effective, maintainable, and well-tested kernel and userspace code
- Develop code for multiple Linux operating systems

**What we need to see:**

- BS or MS degree in Computer Science, Electrical Engineering or related field (or equivalent experience)
- Strong C programming skills
- Minimum of 10+ years of related development experience
- Experience working with large codebases
- Background with operating system interfaces for threads, process control, and virtual memory
- Experience writing and debugging multithreaded programs
- Good written communication

**Ways to stand out from the crowd:**

- Understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Knowledge of memory coherence and consistency models
- Experience with kernel mode development
- Experience with Windows, Linux, or macOS driver development
- Some familiarity w C++​

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.97 Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, CUDA UMD - Graphs and GPU Sharing |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 10 years of related development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--CUDA-UMD---Graphs-and-GPU-Sharing_JR2014056 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--CUDA-UMD---Graphs-and-GPU-Sharing_JR2014056 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. We're looking to grow our company, and form teams with the smartest people in the world. Join us at the forefront of technological advancement.

Are you a motivated system software engineer with a deep understanding of device drivers who has phenomenal C/C++ skills? If so, this role might be for you. We are looking for a seasoned software professional to work on the CUDA Driver, a core component of our platform for accelerating general purpose computation on the GPU. You will be an integral part of a team that delivers features and improvements to better realize the potential of NVIDIA hardware for a growing range of computational workloads, ranging from deep learning, scientific computation, data science and self-driving cars to video games and virtual reality.

**What you'll be doing:**

As a member of our team, you will use your design abilities, coding expertise, and creativity to deliver the best compute platform in the world. You will craft elegant solutions to exciting problems and shape the future direction of CUDA as you collaborate with your peers across NVIDIA.

- Evangelize, architect, and implement new features
- Coordinate and drive development efforts across multiple teams
- Help define forward-looking improvements to the CUDA APIs and programming model
- Extend important CUDA programming models  and functionality such as CUDA Graphs and MPS (Multi-Process Service)
- Write effective, maintainable, and well-tested code
- Develop code for multiple operating systems

**What we need to see:**

- BS or MS degree in Computer Science, Electrical Engineering​ or related field (or equivalent experience)
- Strong C and C++ programming skills
- Minimum of 8-10 years of related development experience
- Experience driving projects across multiple teams
- Experience working with large codebases
- Background with operating system interfaces for threads, process control, and virtual memory
- Experience writing and debugging multithreaded programs
- Good written communication as well as presentation skills

**Ways to stand out from the crowd:**

- Prior experience with parallel computing - preferably writing CUDA Programs or Libraries that use CUDA
- Understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Knowledge of memory coherence and consistency models
- Background with kernel mode development
- Experience with Linux Systems Software development

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.98 Senior System Software Engineer - CUDA Chips

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - CUDA Chips |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years of relevant systems software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---CUDA-Chips_JR2013322 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---CUDA-Chips_JR2013322 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are hiring senior engineers to work on the CUDA driver, a core component of our platform for accelerating general purpose computation on the GPU. Our team delivers features and improvements to better realize the potential of NVIDIA hardware for a growing range of computational workloads, ranging from across deep learning, scientific computation, and self-driving cars, video games and virtual reality.

CUDA helps define a unified programming model across a range of system configurations and hardware capabilities accomplished through CUDA driver interaction with GPU hardware, kernel mode drivers, and the operating system. This role incorporates strong system software programming skills, a detailed understanding of operating systems and kernel programming, hardware architecture, as well as excellent communication and planning skills. You will work closely with both hardware engineers and other software engineers to craft, develop, debug and deploy many functional aspects of NVIDIA hardware and mobile system-on-chip (SOC) devices!

**What you'll be doing:**

You can expect be heavily involved through all aspects of development of our world-class products, ranging up front from design feedback, early modeling, simulation of hardware in pre-silicon environments, all the way through to early silicon bringup and final feature deployment in production software ultimately delivered to end users. You should be eager to learn about, and contribute to, the design of new compute and graphics drivers and new GPU architectures!

In this role, you will:

- Develop Software on Pre-Si environments(Simulation/Emulation)
- Own and drive CUDA enablement for new Silicon and Architecture
- Work with SW, HW and relevant teams to develop, stabilize and productize CUDA features for new chips and systems
- Promote, architect, and implement new features, as well as own contribution to bring up of CUDA on new chips
- Help define forward-looking improvements to the CUDA APIs and programming model, while driving development efforts across multiple teams
- Write effective, maintainable, and well-tested code
- Developing code for multiple operating systems

**What we need to see:**

- BS or MS degree in Computer Engineering, Computer Science, Electrical Engineering or equivalent experience
- 5+ years of relevant systems software development experience
- Strong C programming skills, knowledge of parallel programming
- Excellent knowledge of computer system architectures
- Experience with operating system interfaces for threads, process control, and virtual memory
- Experience writing and debugging multithreaded programs
- Background with working with large codebases
- Deep understanding of technology and passionate about what you do
- Good written communication as well as strong collaborative skills and ability to effectively guide and influence across groups

**Ways to stand out from the crowd:**

- Understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Knowledge of memory coherence and consistency models
- Background with kernel mode development
- Experience with Windows, Linux, or macOS driver development
- Some familiarity with C++, CUDA experience

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.99 Senior System Software Engineer - Dynamo-Triton Inference Server

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - Dynamo-Triton Inference Server |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CA, Remote; US, WA, Remote) |
| 경력 요건 | 12+ years of professional experience working on deep learning software |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Dynamo-Triton-Inference-Server_JR2025165 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Dynamo-Triton-Inference-Server_JR2025165 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Senior System Software Engineer to work on [Dynamo-Triton Inference Server](https://developer.nvidia.com/dynamo-triton). NVIDIA is hiring software engineers for its GPU-accelerated deep learning software team. Academic and commercial groups around the world are using GPUs to power a revolution in AI, enabling breakthroughs in problems from image classification to speech recognition to natural language processing. We are a fast-paced team building a highly-performant AI inference platform to make design and deployment of new AI models easier and accessible to all users.

**What you'll be doing:**

- Develop world-class GPU-accelerated AI inference serving software.
- Contribute to feature development and drive broad customer adoption.
- Drive the convergence of the Triton Inference Server and NVIDIA Dynamo stacks to establish a unified, high-performance inference platform. This platform will ensure feature parity and effectively serve both Large Language Model (LLM) and non-LLM workloads.
- Be an active member of the [open source deep learning software engineering community](https://github.com/triton-inference-server/server).
- Balance a variety of objectives such as building robust software designed to be deployed in production server or cloud environments, optimizing and balancing prediction throughput and latency, and developing and adopting the next generation of inference technologies.

**What we need to see:**

- MS or PhD in Computer Science or relevant field (or equivalent experience).
- 12+ years of professional experience working on deep learning software.
- Excellent Rust & C++ skills, familiarity with Python, and strong programming & software design skills including debugging, performance analysis, and test design.
- Experience with high-scale distributed systems and ML systems.
- Strong communication skills and ability to work in a fast-paced, agile team environment.

**Ways to stand out from the crowd:**

- Prior experience with AI frameworks and engines, such as TensorRT, PyTorch, ONNX, OpenVINO, vLLM, or TRT-LLM.
- Knowledge of GPU memory management, cache management, or high-performance networking.
- Experience with distributed systems programming.
- Experience in contributing to a large open source project: use of GitHub, bug tracking, branching and merging code, OSS licensing issues handling patches, etc.

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 232,500 USD – 442,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.100 Senior System Software Engineer – Accelerated Microservices and Libraries

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer – Accelerated Microservices and Libraries |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Pune (+ India, Bengaluru) |
| 경력 요건 | 8+ years of overall experience in software development |
| 고용형태 | Full time |
| 게시일 | 2026-11-03 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---Accelerated-Microservices-and-Libraries_JR2029168 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---Accelerated-Microservices-and-Libraries_JR2029168 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a senior software engineer to contribute to building accelerated microservices and libraries for our harnesses and agents.  In this role, you will be part of an engineering team designing and developing microservices and libraries and optimizing these for relevant metrics.

**What you will be doing:**

- Contribute to design and development of accelerated microservices and libraries

- Collaborate with peer engineering and Product Management teams to understand requirements and translate these into deliverables across milestones.

- Design, develop, and maintain real-time vision-language model inference microservices, from video ingestion and preprocessing through model serving and downstream integration.

- Develop automated functional, accuracy, and performance regression tests, and own component readiness through integration, release, and post-release debugging.

- Profile and optimize end-to-end latency, throughput, GPU memory usage, and concurrent user capacity across platforms.

**What we need to see:**

- Masters or Bachelors degree in Computer Science, or related engineering field

- 8+ years of overall experience in software development , a strong technical foundation in software design principles  and strong programming skills in C/C++ and Python.

- Hands-on experience building microservices using containers, REST APIs, and asynchronous messaging.

- Hands-on experience integrating and serving computer vision and vision-language models in production.

- Understanding of real-time video processing and the tradeoffs among latency, throughput, and resource utilization and strong debugging skills.

- Experience evaluating model quality and diagnosing accuracy or performance regressions across model, preprocessing, and inference-runtime changes.

**Ways to stand out from the crowd:**

- Experience delivering end-to-end video AI applications, including video ingestion, inference, tracking, analytics, and downstream integrations, using technologies such as RTSP and FFmpeg.

- Background with NVIDIA DeepStream, TensorRT, Triton Inference Server, CUDA, or comparable technologies.

- Experience optimizing and profiling GPU inference pipelines, including batching, memory management, and concurrent model execution.

- Experience with stateful streaming inference, KV-cache management, batching, quantization, and their impact on serving performance.

- Experience profiling GPU applications with tools such as NVIDIA Nsight Systems and deploying inference services across x86 and ARM platforms.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and passionate people in the world working for us. Are you a creative problem solver with a passion for solving real-world problems with AI? If so, we want to hear from you.

### 3.101 Senior System Software Engineer, Agentic Inference - Dynamo

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Agentic Inference - Dynamo |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, Remote) |
| 경력 요건 | 10+ years in Computer Science |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Inference---Dynamo_JR2021665-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Inference---Dynamo_JR2021665-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are now looking for a Senior System Software Engineer to work on [Dynamo](https://nam11.safelinks.protection.outlook.com/?url=https%3A%2F%2Fdeveloper.nvidia.com%2Fdynamo&data=05%7C02%7Cpvelasquez%40nvidia.com%7Ca51b8a633427445f569308dee423bb6a%7C43083d15727340c1b7db39efd9ccc17a%7C0%7C0%7C639199039317198740%7CUnknown%7CTWFpbGZsb3d8eyJFbXB0eU1hcGkiOnRydWUsIlYiOiIwLjAuMDAwMCIsIlAiOiJXaW4zMiIsIkFOIjoiTWFpbCIsIldUIjoyfQ%3D%3D%7C0%7C%7C%7C&sdata=VbtoerO2IbnuUy9XfH%2BuvJp%2Fb1MYVN%2BPk62cvQlKTK0%3D&reserved=0). NVIDIA is hiring software engineers for its GPU-accelerated deep learning software team. Academic and commercial groups around the world are using GPUs to power a revolution in AI, enabling breakthroughs in problems from image classification to speech recognition to natural language processing. We are a fast-paced team building Generative AI inference platform to make design and deployment of new AI models easier and accessible to all users.

**What you'll be doing:**

- In this role, you will develop open source software to serve inference of trained AI models running on GPUs.
- Contribute to the development of disaggregated serving for Dynamo-supported inference engines (vLLM, SGLang, TRT-LLM) and expand these capabilities to support agentic inference workloads, including long-horizon reasoning, tool calling, and stateful, multi-turn execution.
- Innovate in inference-state management for long-running agents, including KV- and prefix-cache reuse and transfer across heterogeneous memory and storage hierarchies with NIXL, to reduce repeated prompt processing, improve latency and token throughput, maximize GPU utilization, and lower per-token and per-task costs for self-hosted LLMs.
- Build and evolve Dynamo’s distributed inference frontend across vLLM, SGLang, and TensorRT-LLM, delivering day-0 support for new models, model-specific request parameters, upstream API compatibility, and stateful Responses API semantics.
- Balance a variety of objectives: build robust, scalable, high performance software components to support our distributed inference workloads; work with team leads to prioritize features and capabilities; load-balance asynchronous requests across available resources; optimize throughput under latency constraints; and integrate the latest open source technology.

**What we need to see:**

- Masters or PhD or equivalent experience
- 10+ years in Computer Science, Computer Engineering, or related field
- Ability to work in a fast-paced, agile team environment
- Excellent Rust/Python programming and software design skills, including debugging, performance analysis, and test design.
- Understanding of modern LLM API semantics, including structured outputs, tool calling, reasoning controls, token accounting, context management, and multimodal inputs.

**Ways to stand out from the crowd:**

- Prior contributions to open-source AI inference frameworks (e.g., vLLM, TensorRT-LLM, SGLang).
- Experience optimizing GPU memory, KV and prefix caches, or high-performance networking for long-context, reasoning, and tool-calling workloads.
- Understanding of LLM-specific inference challenges for agentic workloads, including context and reasoning-token growth, bursty tool-call-driven traffic, multi-turn state reuse, and scheduling across concurrent trajectories.
- Prior experience integrating self-hosted LLM serving stacks with agent harnesses such as OpenCode, Codex, Claude Code, and Pi, including compatibility for APIs, streaming, structured outputs, tool calls, and session semantics.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most expert and passionate people in the world working for us. Are you creative and autonomous? Do you love a challenge? If so, we want to hear from you. Come help us build the real-time, efficient computing platform driving our success in the multifaceted and quickly growing field Deep Learning and Artificial Intelligence.

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
232,500 USD – 442,000 USD for Level 5; and 285,000 USD – 546,000 USD for Level 6.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.102 Senior System Software Engineer, Agentic Kernel Development

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Agentic Kernel Development |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 8+ years of software engineering experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Kernel-Development_JR2025621 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Kernel-Development_JR2025621 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Join NVIDIA's GPU SW Kernel organization, where we're groundbreaking the next generation of outstanding AI systems to transform GPU software development. Our team leads the effort in crafting agentic AI systems that improve the quality and efficiency of GPU software. This is an outstanding opportunity to grow innovative systems from promising projects to critically important infrastructure. Be part of a dynamic team that impacts GPU release quality and establishes new standards in AI-enhanced automation!

**What you'll be doing:**

Compose, build, and productize agentic AI systems that operate directly on GPU software artifacts — source code, crash dumps, changelists, test results, and CI/CD signals

- Own the full lifecycle of agentic services: from prototype through evaluation, deployment, and continuous improvement
- Build robust LLM-powered pipelines for code generation, automated bug triage, regression detection, and intelligent test coverage analysis
- Develop the agentic knowledge layer and MCP-based infrastructure that allow agents to interact with internal developer systems (Gerrit, NVBugs, CI/CD, Perforce, Slack)
- Design and assess agent quality thoroughly — establish metrics, develop evaluations, measure precision/recall tradeoffs at each stage of the funnel
- Work closely with GPU SW kernel engineers to pinpoint high-impact automation opportunities and convert domain knowledge into effective agentic AI systems
- Drive adoption across GPU SW teams by shipping agentic services that are fast, reliable, and meaningfully better than the manual alternative!

**What we need to see:**

- BS/MS in Computer Science, Computer Engineering, or equivalent experience
- 8+ years of software engineering experience, including a minimum of 2 years developing production LLM or agentic AI systems
- Strong Python skills and experience with modern LLM frameworks (LangChain, LlamaIndex, or equivalent)
- Hands-on experience with RAG pipelines, tool-use / function-calling patterns, multi-step agentic services, and timely engineering at scale
- Proven experience delivering and refining agentic AI systems within a live production setting
- Solid software engineering fundamentals: system build, testing, observability, and scalable architecture
- Strong analytical skills — comfortable reasoning about precision/recall tradeoffs, false positive rates, and evaluation methods for agent outputs

**Ways to stand out from the crowd:**

- Experience building code agents — automated generation, review, or repair of real codebases
- Background in GPU, driver, or systems software (even as a user or collaborator) and familiarity with CUDA, kernel-mode software, or GPU driver development workflows
- Experience with MCP servers, tool-calling agents, or multi-agent orchestration frameworks
- Contributions to open-source AI tooling, agentic frameworks, or developer efficiency tools
- Familiarity with CI/CD systems, crash analysis pipelines, or automated regression triage

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.103 Software Engineering Intern, AI Inference Systems - Summer 2027

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Software Engineering Intern, AI Inference Systems - Summer 2027 |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Canada, Toronto (+ Canada, Remote) |
| 경력 요건 | Currently pursuing a Bachelor’s, Master’s, or PhD in Computer Science, Computer Engineering, Software Engineering, or a  |
| 고용형태 | Full time |
| 게시일 | 2026-12-02 |
| 분야 분류 | 런타임·SDK·연산커널 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Software-Engineering-Intern--AI-Inference-Systems---Summer-2027_JR2030447 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Canada-Toronto/Software-Engineering-Intern--AI-Inference-Systems---Summer-2027_JR2030447 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We’re looking for motivated interns to help build AI inference systems that serve large-scale models with exceptional efficiency. You’ll learn from and collaborate with engineers across inference, compiler, scheduling, and performance teams to push the frontier of accelerated computing for AI.

**What you’ll be doing:**

- Contribute features to vLLM that empower the newest models with the latest NVIDIA GPU hardware features; profile and optimize the inference framework (vLLM) with methods like speculative decoding, data/tensor/expert/pipeline-parallelism, prefill-decode disaggregation.
- Develop, optimize, and benchmark GPU kernels (hand-tuned and compiler-generated) using techniques such as fusion, autotuning, and memory/layout optimization; build and extend high-level DSLs and compiler infrastructure to boost kernel developer productivity while approaching peak hardware utilization.
- Define and build inference benchmarking methodologies and tools; contribute both new benchmark and NVIDIA’s submissions to the industry-leading MLPerf Inference benchmarking suite.
- Architect the scheduling and orchestration of containerized large-scale inference deployments on GPU clusters across clouds.
- Conduct and publish original research that pushes the pareto frontier for the field of ML Systems; survey recent publications and find a way to integrate research ideas and prototypes into NVIDIA’s software products.

**What we need to see:**

- Currently pursuing a Bachelor’s, Master’s, or PhD in Computer Science, Computer Engineering, Software Engineering, or a related field.
- Strong programming skills in Python and C/C++; experience with Go or Rust is a plus; solid CS fundamentals: algorithms & data structures, operating systems, computer architecture, parallel programming, distributed systems, deep learning theories.
- Knowledgeable and passionate about performance engineering in ML frameworks (e.g., PyTorch) and inference engines (e.g., vLLM and SGLang).
- Familiarity with GPU programming and performance: CUDA, memory hierarchy, streams, NCCL; proficiency with profiling/debug tools (e.g., Nsight Systems/Compute).
- Experience with containers and orchestration (Docker, Kubernetes, Slurm); familiarity with Linux namespaces and cgroups.
- Excellent debugging, problem-solving, and communication skills; ability to excel in a fast-paced, multi-functional setting.

**Ways to stand out from the crowd:**

- Experience building and optimizing LLM inference engines (e.g., vLLM, SGLang).
- Hands-on work with ML compilers and DSLs (e.g., Triton, TorchDynamo/Inductor, MLIR/LLVM, XLA), GPU libraries (e.g., CUTLASS) and features (e.g., CUDA Graph, Tensor Cores).
- Experience contributing to containerization/virtualization technologies such as containerd/CRI-O/CRIU.
- Experience with cloud platforms (AWS/GCP/Azure), infrastructure as code, CI/CD, and production observability.
- Contributions to open-source projects and/or publications; please include links to GitHub pull requests, published papers and artifacts.

At NVIDIA, we believe artificial intelligence (AI) will fundamentally transform how people live and work. Our mission is to advance AI research and development to create groundbreaking technologies that enable anyone to harness the power of AI and benefit from its potential. Our team consists of experts in AI, systems and performance optimization. Our leadership includes world-renowned experts in AI systems who have received multiple academic and industry research awards. If you’re excited to build systems, kernels, and tools that make large-scale AI faster, more efficient, and easier to deploy, we’d love to hear from you.

Our internship hourly rates are a standard pay based on the position, your location, year in school, degree, and experience. The expected hourly rate for this position is 29 CAD – 53 CAD.

You will also be eligible for Intern [benefits](https://www.nvidia.com/en-us/benefits/interns/). ​

Applications for this job will be accepted at least until December 6, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

##### deeplearning

### 3.104 Senior Applied Research Engineer - Accelerator Programming Model and Compiler

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Applied Research Engineer - Accelerator Programming Model and Compiler |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 10+ years of experience building high-performance |
| 고용형태 | Full time |
| 게시일 | 2026-07-30 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Applied-Research-Engineer---Accelerator-Programming-Model-and-Compiler_JR2022416 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Applied-Research-Engineer---Accelerator-Programming-Model-and-Compiler_JR2022416 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

As the world’s leading accelerated computing company, we are paving the way with innovations in self-driving cars, robotics, machine learning, super-computing, and visualization. We are building a team that will truly change the world and would love for you to join us. We are seeking a Sr Applied Research Engineer, Accelerator Programming Model and Compiler to work on the next generation programming model for NVIDIA’s Programmable Vision Accelerator (PVA) built for developers and AI coding agents. The PVA is a power-efficient, deterministic VLIW/SIMD processor used across NVIDIA DRIVE, Jetson, and IGX platforms.

This role sits at the boundary between research and production systems software. You will explore and innovate new methods for expressing PVA workloads through higher-level declarative abstractions, domain-specific languages, and compiler/runtime interfaces. These interfaces will provide well-defined targets for both developer-written and AI-generated code. The successful candidate will be comfortable moving across levels of abstraction: shaping public APIs, debugging code generation deep in an LLVM-based backend, and researching higher-level programming models. They will also integrate the compiler with agentic coding harnesses, evaluate AI-generated code for correctness and performance, and improve the compiler-feedback loops to help agents produce optimized implementations.

**What you will be doing:**

- Work on the next-generation PVA programming model for developers and AI coding agents, making it easier to build optimized algorithms for PVA.
- Enable AI agent–driven PVA development by abstracting hardware-specific details into agent accessible, declarative interfaces, supported by improvements to compile time, emulator speed, and diagnostic tooling.
- Help define the architecture, and feature set of the PVA SDK, runtime APIs and programming model.
- Define benchmarks and evaluations for agent-generated PVA code and use them to improve the compiler optimizations and diagnostics.
- Develop and actively improve the LLVM-based VPU compiler backend targeting VLIW/SIMD architecture.
- Research and define efficient integration models for PVA workloads in CUDA-based heterogeneous pipelines, including execution, memory movement and synchronization.
- Drive deep technical integrations with internal and external customers to improve adoption and shape PVA runtime API for real-world workloads.

**What we need to see:**

- BS, MS, or PhD in Computer Science, Computer Engineering, Electrical Engineering, or related field, or equivalent experience.
- 10+ years of experience building high-performance, low-level systems software, accelerator software, embedded software, or compiler/toolchain infrastructure.
- Experience building higher-level programming abstractions, DSLs or compiler IRs that abstract hardware complexity while preserving performance.
- Experience with compiler, debugger, linker, or toolchain development, particularly using LLVM.
- Experience developing code with agents — Claude Code, Cursor, Open AI and inference SDKs.
- Background integrating compilers and developer tools with AI coding agents or agentic development harnesses.
- Experience programming SIMD/VLIW processors.
- Excellent software development skills in C++, including low-level debugging and performance profiling.
- Experience with Linux or QNX development environments.
- Strong communication and social skills.

**Ways to stand out from the crowd:**

- Experience with CUDA, especially integrating accelerators into a CUDA-based heterogeneous compute pipeline.
- Background with OpenCL, MLIR, Halide, TVM, Triton, graph compilers, image-processing DSLs, or other declarative/compiler-based programming systems.
- Familiarity with ISO 26262 and IEC 61508 or equivalent quality/safety standards.
- Experience building agent harnesses and orchestrating long-running, stateful, multi-agent workflows

With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you. NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most hard-working and talented people in the world working for us. If you're creative and passionate about developing cloud services we want to hear from you!

### 3.105 Senior Compiler Engineer – GPU Compute

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Compiler Engineer – GPU Compute |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, WA, Redmond) |
| 경력 요건 | 5+ years of relevant work or research experience in compiler development |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---GPU-Compute_JR2023068 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---GPU-Compute_JR2023068 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is dedicated to reinventing accelerated computing. Reinvention requires great technology and amazing people. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world. We are searching for a Senior Compiler Engineer in our GPU Software organization. We deliver features and improvements that help NVIDIA hardware reach its full potential across a growing range of computational workloads, from deep learning and scientific computing to self-driving cars, video games, and virtual reality. Our compiler organization makes its mark on every GPU NVIDIA produces.

The CUDA programming language defines a unified programming model across a range of system configurations and hardware capabilities. The compiler translates parallel programs written in higher-level languages, like CUDA C++, into microcode optimized for fast execution on NVIDIA’s family of industry-leading GPU architectures. More and more of that code is now written with the help of AI agents, and the compiler front end is where developers and agents first meet the language. In this role, you will focus on the CUDA compiler front end, building language features, diagnostics, and capabilities that help both developers and agents write correct, high-performance GPU code. You’ll also have the opportunity to grow into other parts of the compiler stack, including the LLVM-based optimizer, code generation, and MLIR.

**What you'll be doing:**

- Build compiler capabilities that help AI agents generate high-performing, high-quality GPU code.
- Improve front-end diagnostics and compiler feedback so that developers and AI agents can understand and act on what the compiler tells them.
- Design and implement CUDA C++ language features and extensions in the compiler front end, including parsing, semantic analysis, and code generation to IR.
- Track and implement evolving C++ standards features, and make sure they work well with the CUDA programming model.
- Explore and contribute to all parts of the compiler stack, including optimization, back end, and MLIR, wherever the right solution lives.
- Partner and collaborate with other compiler, library, and developer tools teams in a dynamic environment to deliver high-quality, robust solutions.

**What we need to see:**

- Bachelor’s, Master’s, or Ph.D. in Computer Science, Computer Engineering, a related field, or equivalent experience.
- 5+ years of relevant work or research experience in compiler development.
- Hands-on experience with a production C or C++ compiler front end, such as Clang or GCC.
- Strong understanding of the C++ language, including templates, overload resolution, and modern C++ standards.
- Strong C/C++ programming and software design skills.
- Ability to work independently, define project goals and scope, and drive complex engineering efforts to production.
- Solid interpersonal skills and the ability to collaborate across teams.

**Ways to stand out from the crowd:**

- Clang development experience, including upstream contributions.
- Experience participating in programming language standards committees.
- Experience with LLVM optimization passes, code generation, or MLIR dialects.
- CUDA C++ application development experience and a deep understanding of parallel programming concepts.
- Experience with compiler diagnostics, static analysis, or language tooling such as clangd.

With highly competitive salaries and a comprehensive benefits package, NVIDIA is widely considered to be one of the technology industry's most desirable employers. We have some of the most brilliant and hardworking people in the world working with us and our product lines are growing fast in some of the hottest state of the art fields such as Virtual Reality, Artificial Intelligence, Deep Learning and Autonomous Vehicles.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 157,500 USD – 299,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.106 Senior Compiler Engineer – Rust GPU

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Compiler Engineer – Rust GPU |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin; US, TX, Remote; US, WA, Remote; US, CA, Remote; US, WA, Seattle) |
| 경력 요건 | 5+ years of relevant work or research experience in compiler development |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---Rust-GPU_JR2021852 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---Rust-GPU_JR2021852 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is dedicated to reinvent accelerated computing. Reinvention requires great technology and amazing people. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

NVIDIA is hiring a Senior Compiler Engineer to join our team driving the next generation of GPU systems programming. We are redefining how developers write high-performance GPU software by bringing the safety, expressiveness, and modern tooling of Rust to native GPU and CUDA development. On this team, you will build cutting-edge compiler pipelines, custom intermediate representation (IR) frameworks, and JIT compilation systems that bridge host and device execution—allowing developers to write memory-safe, high-performance GPU kernels in idiomatic Rust.

**What you’ll be doing:**

- Develop Rust-to-GPU Compiler Pipelines: Design, implement, and maintain custom compiler backends (such as rustc codegen backends and proc-macros) and Rust-native intermediate representation (IR) frameworks to compile standard Rust directly to high-performance CUDA PTX and machine code.
- Build compiler IRs and Optimizers: Work with modern compiler architectures to lower Rust AST and MIR into IRs including MLIR, PTX, and LLVM, including GPU-specific optimizations.
- Support complex ahead-of-time, just-in-time, and link time optimization workflows: Build state-of-the-art tooling to support users targeting a broad family of NVIDIA GPUs, host platforms, and feature sets.
- Define Safe Parallel Abstractions: Architect innovative compiler-enforced safety models that extend Rust's ownership, borrowing, and lifetime disciplines across the GPU launch boundary—preventing data races and enforcing memory safety during asynchronous GPU execution.
- Expose Next-Gen Hardware Features: Implement type-safe, ergonomic device-side abstractions in Rust for low-level GPU hardware primitives, including shared memory, barriers, scoped atomics, Tensor Memory Accelerator (TMA), and warp/cluster-level operations.
- Build the future: Supporting today’s accelerated computing applications is not sufficient. We have to build composable building blocks for others around us to build the applications of tomorrow.

**What we need to see:**

- Bachelor's, Master's, or Ph.D. in Computer Science, Computer Engineering, a related field, or equivalent experience.
- 5+ years of relevant work or research experience in compiler development, language design, or GPU code generation.
- Deep expertise in the Rust programming language, including a strong grasp of compiler internals (rustc), Rust MIR, procedural macros, and Rust's borrow-checker/lifetime model.
- Hands-on experience with compiler infrastructures, intermediate representations (IRs), and code generation (such as LLVM IR, MLIR, or custom IR systems).
- Solid understanding of parallel programming models, GPU architectures, and CUDA programming.
- Strong software design skills, including debugging, profiling, and benchmarking compilers and GPU kernels.
- Ability to orchestrate agents for product requirement design, architecture, code development, testing, code review, and issue triage.
- Ability to work independently, define project goals and scope, and drive complex compiler-engineering efforts from research to production.

**Ways to stand out from the crowd:**

- A track record of contributing to the Rust compiler (rustc), Cargo tooling, or open-source Rust-to-GPU projects.
- Experience building custom compiler front-ends, AST translators, or JIT engines.
- Familiarity with MLIR or other extensible compiler frameworks.
- Deep proficiency in low-level GPU programming, including the use of modern hardware features (e.g., Tensor Cores, warp-level shuffles, or asynchronous transfer pipelines).
- Experience designing Domain-Specific Languages (DSLs) or tile-based programming abstractions for tensor processing.

With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for programming languages and systems technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 157,500 USD – 299,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.107 Senior GPU Compiler Development Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior GPU Compiler Development Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru (+ India, Pune) |
| 경력 요건 | 8+ years of experience in low-level system SW development and a minimum of 6 y |
| 고용형태 | Full time |
| 게시일 | 2026-10-29 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-Compiler-Development-Engineer_JR2026886 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-Compiler-Development-Engineer_JR2026886 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for an experience compiler engineer for an exciting role in the GPU Assembler team. Join the GPU Assembler team and help build tools that enable creation of most performant applications and libraries for HPC, DL and Autonomous Driving domain. Work with key HPC developers around the world to help them achieve the best performance & efficiency on current and next generation NVIDIA GPUs by developing best in industry Assembler and Code Analysis Tools. We will be part of a team that develops a core component of our platform for accelerating general purpose computation on the GPU. Disassembler (NVDISASM) developed by the team is used by all the CUDA users worldwide to analyze their binaries with various code analysis features built into the disassembler. Assembler is used for achieving the best performance for key DL applications.

**What you will be doing:**

- Lead design and development of NVIDIA’s Assembler and Disassembler for GPU compute.
- Work on binary analysis & instrumentation features like call graphs generation, program register usage and patching of GPU binaries
- Work with GPU architecture and debugger/profiler development teams to understand their requirements and deliver new features & product improvements.
- Collaborate closely with teams developing other related components to ensure compatibility, reliability, and high-quality code generation
- Working with customers/partners to collect feedback and drive innovative ideas and features to incorporate into the product

**What we need to see:**

- BS or MS degree in Computer Science, Computer Engineering, or related fields with 8+ years of experience in low-level system SW development and a minimum of 6 years of development in compilers, assemblers, binary utilities, binary analysis tools.
- Good analytical and C/C++ programming skills
- Experience in any one area of compiler development including feature support, code generation and compiler infrastructure.
- Good understanding of Assembly Language, Processor ISA (GPU ISA a plus) and processor architecture.
- Knowledge of object file formats such as ELF and debugging formats (DWARF).

**Ways to stand out from the crowd:**

- Understanding of debugger / profiler tools / bintools / Linker internals, experience in binary analysis / instrumentation tools like BOLT etc.
- Usage of AI tools in everyday work like Cursor, Codex, Claude etc.
- Knowledge of GPU development and compute APIs such as CUDA and OpenCL.

### 3.108 Senior GPU Compiler Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior GPU Compiler Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, TX, Austin (+ US, TX, Remote; US, OR, Remote; US, CA, Remote; US, WA, Redmond; US, CA, Santa Clara) |
| 경력 요건 | 4+ years of compiler code generation experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-GPU-Compiler-Engineer_JR2027978 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-GPU-Compiler-Engineer_JR2027978 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are searching for a Backend Compiler Engineer for an exciting and fun role in our GPU Software organization. Our Compiler team is responsible for constructing and emitting the highest performance GPU machine instructions for Graphics (OpenGL, Vulkan, DX) and Compute (CUDA, PTX, OpenCL, Fortran, C++). This team is comprised of worldwide leading compiler engineering experts who provide leading edge performance and capabilities for NVIDIA's current and future complex parallel SIMT architectures.

**What you will be doing:**

- Understand, modify, and improve an NVIDIA proprietary GPU compiler backend written in C++
- Design and develop new compiler passes and optimizations to produce best-in-class, robust, supportable compiler and tools
- Work with global compiler, hardware and application teams to oversee improvements and problem resolutions
- Be part of a team that is at the center of deep-learning compiler technology spanning architecture design and support through functional languages

**What we need to see:**

- B.S. or degree in Computer Science/Engineering or equivalent experience
- 4+ years of compiler code generation experience
- Excellent hands-on C++ programming skills
- Strong background in software engineering principles with a focus on crafting robust and maintainable solutions to challenging problems
- Good communication and documentation skills and self-motivated

**Ways to stand out from the crowd:**

- M.S./PhD. with significant compiler related project or thesis work preferred
- Background in LLVM code generation including instruction scheduling, software pipelining, register allocation, GlobalISel, TableGen, LLVM IR, and Machine IR (MIR)
- Experience in developing CUDA, DirectX, OpenGL/Vulkan applications

With highly competitive salaries and a comprehensive benefits package, NVIDIA is widely considered to be one of the technology industry's most desirable employers. We have some of the most brilliant and hardworking people in the world working with us and our product lines are growing fast in some of the hottest state of the art fields such as Deep Learning, Artificial Intelligence, Autonomous Vehicles, Virtual Reality, etc. Our diverse team of talented, capable, and professional people are our greatest asset! If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 157,500 USD – 299,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.109 Senior Performance Compiler Engineer - Triton

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Performance Compiler Engineer - Triton |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, WA, Redmond (+ US, TX, Remote; US, WA, Remote; US, CA, Remote; US, CA, Santa Clara; US, WA, Seattle) |
| 경력 요건 | 8+ years of relevant industry experience in software development |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Redmond/Senior-Performance-Compiler-Engineer---Triton_JR2017806-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-WA-Redmond/Senior-Performance-Compiler-Engineer---Triton_JR2017806-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA's invention of the GPU 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing — with the GPU acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. Today, we are increasingly known as “the AI computing company”.

We're looking for a Senior Performance Compiler Engineer to join our team and work on the open-source Triton compiler project. This opportunity involves working with new technologies and using compilers to improve AI performance on NVIDIA GPUs. Your work will enable breakthroughs in large language models, agents, and other high-impact AI applications, accelerating both training and inference. You will be immersed in a diverse, supportive environment where everyone is inspired to do their best work, pushing the limits of what's possible.

**What you’ll be doing:**

- Investigating the latest and future NVIDIA GPU hardware architecture and programming models.
- Working on the frontier of AI by understanding advanced algorithms (like attention sinks and MoEs) and numerics (like block-scaled floating point) to identify new opportunities for optimization.
- Designing and implementing compiler technology using MLIR to optimize high-level kernel descriptions (written in Triton's Python DSL), with a focus on generating efficient, low-level GPU code. When vital, you'll also be able to use inline PTX to hand-tune critical code paths and extract peak performance from the hardware.
- Engaging in a dynamic, iterative process of optimization—sometimes starting with the kernel, sometimes with the compiler—to find the most efficient path to peak performance.
- Collaborating with teams across NVIDIA, including hardware architects and the CUDA compiler team, to influence future products and ensure we are always operating at maximum efficiency.

**What we need to see:**

- Bachelor, Masters or Ph.D. degree or equivalent experience in Computer Science, Computer Engineering, Applied Math, or a related field.
- 8+ years of relevant industry experience in software development.
- Demonstrated strong C++ programming and software design skills, with an emphasis on performance analysis and debugging.
- Experienced in parallel programming, including CUDA/OpenCL GPU programming or other parallel models such as OpenMP.
- Solid understanding of computer architecture and hands-on experience with assembly-level programming.

**Ways to stand out from the crowd:**

- Experience in tuning BLAS or deep learning library kernels.
- Background in numerics and linear algebra.
- Experience with machine learning compilers like TVM or MLIR.
- Contributions to open-source projects, especially in the AI/ML or compiler space.
- Familiarity with the latest research in AI algorithms and numerics as well as a strong track record of contributions to open-source projects, particularly in the AI/ML, compiler, or high-performance computing domains.

With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 187,500 USD – 364,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.110 Senior Software Engineer, GPU Code Generation for Machine Learning Inference

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software Engineer, GPU Code Generation for Machine Learning Inference |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CA, Remote) |
| 경력 요건 | 4+ years of relevant software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 컴파일러 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--GPU-Code-Generation-for-Machine-Learning-Inference_JR2028415 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--GPU-Code-Generation-for-Machine-Learning-Inference_JR2028415 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking talented engineers to join the TensorRT team and advance high-performance AI inference on NVIDIA GPUs. Our team develops software that accelerates state-of-the-art generative AI models for local and enterprise deployments. We solve challenging problems in GPU code generation, just-in-time compilation, and inference optimization to deliver high performance across diverse models and hardware configurations.

As a Senior Software Engineer, you will develop advanced GPU inference software for TensorRT. We’re looking for engineers with strong experience in GPU optimization and compiler development who can translate a deep understanding of GPU execution into efficient code generation and measurable improvements in generative AI inference.

**What you’ll be doing:**

- Design and implement efficient GPU code generation techniques in TensorRT that balance generated code performance, compilation overhead, and startup latency.
- Develop compiler optimizations, including operator fusion, dynamic scheduling, and specialization for model shapes, data types, and GPU architectures.
- Profile workloads and analyze generated GPU code to identify bottlenecks and guide compiler and runtime improvements.
- Develop robust, maintainable software in C++, and Python for tooling, testing, and performance analysis.
- Collaborate with GPU architects, kernel developers, compiler engineers, and deep learning experts to guide hardware and software design.

**What we need to see:**

- BS, MS, or PhD in Computer Science, Computer Engineering, or a related field, or equivalent experience.
- 4+ years of relevant software development experience, including contributions to a substantial codebase or project.
- Strong proficiency in C++ and experience building performance-critical software.
- Understanding of GPU architecture and parallel programming concepts, including memory hierarchies, thread execution, synchronization, and resource utilization.
- A rigorous approach to performance analysis and debugging, with the ability to validate numerical correctness and explain performance tradeoffs.
- Strong problem-solving and communication skills, and the ability to work independently and collaborate across teams.

**Ways to stand out from the crowd:**

- Experience developing or optimizing GPU kernels using CUDA, Triton, CuTe DSL, CUTLASS, or other GPU programming languages.
- Experience with MLIR compiler infrastructure, familiarity with intermediate representations, lowering, optimization passes, and GPU code generation.
- Familiarity with NVIDIA Tensor Core architecture, mixed-precision computation, quantization, or low-level GPU performance analysis using tools such as NVIDIA Nsight.
- Experience developing inference frameworks such as PyTorch, JAX, ONNX Runtime, TensorRT, TensorRT-LLM, vLLM, and SGLang.
- A track record of measurable performance improvements in production software or contributions to GPU programming and compiler projects.

At NVIDIA, you’ll work with engineers across GPU architecture, compilers, and AI software to solve demanding performance problems. If you are curious and enjoy understanding how hardware executes code and building software that pushes its capabilities, join us in shaping the future of generative AI inference.

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.111 AI Research Scientist

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | AI Research Scientist |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | At least 4 years of relevant research experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-11 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/AI-Research-Scientist_JR2028318 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/AI-Research-Scientist_JR2028318 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is searching for outstanding AI researchers to join the NVIDIA Research Korea team. Our mission is to advance the frontiers of foundation models and agentic AI through data-centric research. We focus on developing more capable, efficient, and self-improving AI systems by improving how models learn from data, spanning pre-training, post-training, and inference-time scaling. Our research explores synthetic data generation, data selection and curation, data-efficient learning, agentic reasoning, and iterative self-improvement.

A broader goal of our research is to advance Sovereign AI by developing generalizable methods and reproducible recipes that enable countries and language communities to build advanced AI systems without relying on massive amounts of human-annotated data. Building on NVIDIA Nemotron open models, we aim to make cutting-edge foundation models and agentic AI capabilities more accessible across languages, regions, and applications.

You will join a highly collaborative research team tackling fundamental challenges in foundation models and agentic AI. Our team aims to conduct groundbreaking research, contribute to the open-source AI ecosystem, and translate research innovations into NVIDIA technologies and products.

**What you'll be doing:**

- Conduct cutting-edge research in foundation models and agentic AI, including reasoning, planning, tool use, and autonomous problem-solving.
- Develop novel methods for data-efficient learning, data curation, and scalable model training for both pre-training and post-training.
- Explore self-improvement techniques, including RL, distillation, self-training, and learning from model-generated feedback.
- Advance the capabilities and efficiency of foundation models and agentic systems through innovative pre-training, post-training, and inference-time methods.
- Develop advanced Korean-language foundation models and agentic systems, establishing methods and training recipes that generalize to other languages and regions.
- Publish original research at leading conferences and contribute to open-source research.
- Collaborate with researchers across NVIDIA and external academic institutions.
- Mentor research interns from the NVIDIA-KAIST Joint AI Research Lab and contribute to a collaborative research environment with KAIST.
- Present research findings at conferences, workshops, and other scientific events.
- Transfer research innovations to NVIDIA product teams.

**What we need to see:**

- PhD in AI, Computer Science, Electrical Engineering, or a related field (or equivalent experience).
- At least 4 years of relevant research experience.
- Strong expertise in one or more of the following areas: LLMs, pre-training, agentic AI, reasoning, reinforcement learning, efficient model training, synthetic data generation, data-efficient learning, distillation, or self-improving AI.
- Publications at leading conferences such as NeurIPS, ICML, ICLR, COLM, ACL, EMNLP, or CVPR.
- Strong understanding of modern deep learning methods and foundation models.
- Excellent programming skills in Python and experience with deep learning frameworks such as PyTorch.
- Ability to identify important research problems, develop novel approaches, and conduct rigorous empirical evaluations.
- Excellent communication skills and ability to collaborate effectively across research teams in English.

**Ways to stand out from the crowd:**

- Research contributions to state-of-the-art foundation models, agentic systems, reasoning models, or autonomous AI.
- Experience with large-scale distributed pre-training, efficient post-training, or inference-time scaling.
- Impactful contributions to Korean-language AI, multilingual foundation models, or cross-lingual transfer.
- Significant open-source contributions to foundation models, datasets, or agentic AI frameworks.

NVIDIA is widely considered to be one of the technology world's most desirable employers. We have some of the most forward-thinking and productive people in the world working for us. Looking forward to hear from you!

### 3.112 PhD Researcher Intern, World Foundation Models

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | PhD Researcher Intern, World Foundation Models |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | Currently pursuing a PhD in Computer Science, Computer Graphics, Computer Engineering, Robotics, or a closely related fi |
| 고용형태 | Full time |
| 게시일 | 2026-11-17 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/PhD-Researcher-Intern--World-Foundation-Models_JR2028487 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/PhD-Researcher-Intern--World-Foundation-Models_JR2028487 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking PhD research intern to advance world foundation models within NVIDIA Cosmos for Physical AI. Our research explores new model architectures, training objectives, and efficient training and inference for multimodal generation and action-conditioned prediction. We are particularly interested in physical plausibility, spatial and temporal consistency, and the modeling of human appearance, motion, and interactions with objects and environments.

You will work with NVIDIA researchers and engineers to define and pursue a focused research project, develop new methods, and demonstrate measurable improvements through rigorous experimentation. Projects will reflect team priorities and your research strengths. We welcome candidates with relevant research experience in generative modeling, computer vision, multimodal learning, computer graphics, or robotics.

**What you'll be doing:**

- Research and develop model architectures, training objectives, and learning algorithms for video generation and world modeling, including diffusion or flow-matching approaches, multimodal conditioning, and spatial and temporal representations.
- Design controlled experiments and ablation studies, combining quantitative benchmarks with qualitative evaluation to diagnose model behavior, identify failure modes, and validate improvements.
- Explore training and inference efficiency through architectural changes, distillation, model compression, or other optimization techniques.
- Develop data curation and evaluation workflows, including model-assisted filtering, annotation, and quality assessment, and measure their impact on model performance.
- Throughout your project, you will collaborate with research and engineering teams and share findings through reproducible implementations, technical reports, and presentations.

**What we need to see:**

- Currently pursuing a PhD in Computer Science, Computer Graphics, Computer Engineering, Robotics, or a closely related field.
- Research experience in one or more relevant areas, such as generative modeling, computer vision, video understanding or generation, multi-modal learning, 3D vision, or robotics.
- Strong proficiency in Python and PyTorch, demonstrated through research implementations or substantial projects.
- Hands-on experience implementing, training or fine-tuning, and evaluating deep learning models.
- Ability to formulate research questions, design rigorous experiments, analyze results, and communicate findings clearly.
- Comfortable working in Linux and using standard development practices for ML research, including version control, testing, and experiment reproducibility.

**Ways to stand out from the crowd:**

- Publications at venues such as NeurIPS, ICML, ICLR, CVPR, ICCV, ECCV, or related conferences, or substantial research projects demonstrating original technical contributions.
- Background with human appearance or motion modeling, human-object interactions, 3D generative models, 3D/4D representations, or neural rendering.
- Experience assessing physical plausibility, diagnosing visual and temporal artifacts, or developing evaluations using perceptual metrics, human feedback, or learned evaluators.
- Experience with distributed training, GPU performance profiling, efficient data loading, or model acceleration.
- Prior experience with NVIDIA Cosmos is welcome but not required.

Join us to help build the next generation of world models for Physical AI!

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.113 Platform Performance Architect, GeForce Now

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Platform Performance Architect, GeForce Now |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CA, Remote) |
| 경력 요건 | at least 14+ years of related industry experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Platform-Performance-Architect--GeForce-Now_JR2015003-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Platform-Performance-Architect--GeForce-Now_JR2015003-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are now looking for a GeForce NOW Platform Architect. GeForce NOW is NVIDIA's Cloud Gaming service streaming games at the highest quality to any and every user regardless of their device types and capabilities – low-end PCs, Macs, or mobile devices. Using the most advanced GPUs and NVIDIA proprietary software, GeForce NOW transforms the gaming experience with always up-to-date games on always latest hardware, a streaming experience rivaling that of a local PC, and near-instant launch – just click and play!

For more details see http://www.geforce.com/geforce-now?nvid=nv-int-gn-4.

The GeForce NOW Platform Architecture team is responsible for the Architecture, Performance and Efficiency of Cloud Gaming Servers used in current and upcoming hardware generations.

**What you'll be doing:**

- Driving Performance analysis of current and next generation Cloud Gaming Hardware and finding bottlenecks.
- Improving Gaming performance by driving optimizations at different levels of the Software stack including but not limited to Hypervisor, Driver and Firmware.
- Influencing future system design.
- Engaging with ODM and driving design reviews.
- Enhancing Performance analysis tools and simulators.

**What we need to see:**

- MS or BS, CS/EE (or equivalent experience) and at least 14+ years of related industry experience
- Proven experience in System Software, Diagnostic Software, Hardware Reliability of GPU, CPU, Memory Controller, PCIe and Storage
- Experience with BIOS, BMC and Firmware
- Experience with Kernel Mode Drivers and OS/Hypervisor on Windows/Linux
- Strong problem solving and analytical skills

**Ways to stand out from the crowd:**

- Knowledge of Graphics APIs like Direct X, Vulkan and Metal
- Knowledge of CPU/GPU/Accelerator Profiling tools
- Development with C/C++
- Experience with virtualization technologies

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the technology industry's most desirable employers. We have some of the most forward-thinking and versatile people in the world working with us, and our engineering teams are growing fast in some of the most impactful fields of our generation: Cloud Systems, High-Performance Computing, and Cloud Gaming. If you're a creative engineer who enjoys autonomy and shares our passion for technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.114 Senior Deep Learning Framework Communications Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Deep Learning Framework Communications Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, MA, Westford; US, TX, Austin; US, Remote; US, NC, Durham) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Framework-Communications-Engineer_JR2011908 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Framework-Communications-Engineer_JR2011908 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars.

We are looking for a motivated Deep Learning engineer to bring advanced communication technologies into AI stacks, including PyTorch, TRT-LLM, vLLM, SGLang, JAX, etc. You will be working with the team that created communication libraries like NCCL, NVSHMEM & technology like GPUDirect -- for scaling Deep Learning and HPC applications. Your customers will have diverse multi-GPU demands, ranging from training on scales up to 100K GPUs to inference down at microsecond latency. Communication performance between the GPUs has a direct impact on AI applications. Your work in AI toolkits will make all of those easier for the community. This is an outstanding opportunity for someone with an AI background to advance the state of the art in this space. Are you ready to contribute to the development of innovative technologies and help realize NVIDIA's vision?

**What you will be doing:**

- Integrate new communication libraries features in AI frameworks: from PoC to performance analysis to production
- Perform deep analysis of AI workloads and frameworks to identify multi-GPU communication requirements and opportunities. Collaborate hands-on with teams working on the latest AI models.
- Improve AI compilers to hide communications or perform automatic fusion.
- Conduct in-depth AI workload performance characterization on multi-GPU clusters.
- Design fault-tolerant and elastic solutions for large-scale or dynamic AI workloads.
- Author custom communication or fused compute-communication kernels to showcase ultimate performance on NV platforms.
- Influence the roadmap of communication libraries - NCCL & NVSHMEM.
- Collaborate with a very dynamic team across multiple time zones.

**What we need to see:**

- B.S, M.S. or PHD in Computer Science, or related field (or equivalent experience) with 8+ software engineering and HPC/AI experience
- Development or integration experience with Deep Learning Frameworks such PyTorch, JAX, and Inference Engines such as TRT-LLM, vLLM, SGLang
- Rapid prototyping and development with Python, C++, CUDA or related DSLs (Triton, cuTe)
- Solid grasp of AI models, parallelisms, and/or compiler technologies (e.g. torch.compile)
- Experience conducting performance benchmarking on AI clusters. Familiarity with at least one performance profiler toolchain (PyTorch profiler, NVIDIA Nsight Systems)
- Understanding of HPC/AI communication concepts (1-sided v 2-sided communication, elasticity, resiliency, topology discovery, etc)
- Adaptability and passion to learn new areas and tools
- Flexibility to work and communicate effectively across different teams and timezones

**Ways to stand out from the crowd:**

- Experience with parallel programming on at least one communication runtime (NCCL, NVSHMEM, MPI). Good understanding of computer system architecture, HW-SW interactions and operating systems principles (aka systems software fundamentals)
- Expertise in one or more of these areas: Training, Distributed inference, MoE, Reinforcement Learning, kernel authoring (on CUDA, Triton, cuTe, etc). Experience with programming for compute & communication overlap in distributed runtimes
- Experience with AI compiler pattern matching and lowering. Solid understanding of memory hierarchy, consistency model, and tensor layout

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.115 Senior Performance Research and Analysis Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Performance Research and Analysis Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam (+ Israel, Raanana; Israel, Tel Aviv) |
| 경력 요건 | 5+ years of experience in low-level networking |
| 고용형태 | Full time |
| 게시일 | 2026-10-28 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Research-and-Analysis-Engineer_JR2028611 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Research-and-Analysis-Engineer_JR2028611 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s Performance Group is seeking a technical NIC & DPU Performance Research & Analysis Engineer to drive end-to-end performance strategy, characterization, optimization and HW offload accelerations for next-generation network interfaces and Data Processing Units (DPUs).

In this role, you will analyze and accelerate critical networking and storage technologies and protocols powering multi nodes AI clusters. You will profile performance across the complete hardware-to-software execution stack—stretching from DPU Arm CPU subsystems and PCIe to high-speed RDMA, SPDK, and DOCA acceleration pipelines.

**What You’ll Be Doing:**

- Data-Path Optimization: Drive end-to-end benchmark plans, performance characterization, expectations and optimizations for NICs and DPUs deployed in distributed AI and cloud data centers.
- Full-Stack Profiling: Profile low-level memory, PCIe, host CPU, and DPU ASIC execution paths to identify micro-architectural stragglers, queue bottlenecks, and tail-latency outliers.
- Storage & Network Acceleration: Hands-on acceleration and offloading of storage (SPDK, NVMe-oF, VirtIO) and networking protocols (RDMA/RoCEv2, TCP/IP, DOCA).
- AI-Assisted Workflow Automation: Leverage AI agents, autonomous scripts, and automated regression frameworks to scale continuous performance evaluation.
- Cross-Functional RCA**:** Partner closely with Architecture, ASIC, Firmware, and Software engineering groups to conduct rigorous Root Cause Analysis (RCA) and establish performance targets for upcoming pre- and post-silicon platforms.

**What We Need to See:**

- B.Sc. or M.Sc. in Computer Science, Computer/Electrical Engineering, Software Engineering, or equivalent practical experience.
- 5+ years of experience in low-level networking, storage acceleration, and systems-level performance tuning in cloud or HPC environments.
- Direct hands-on experience with at least two of the following: DOCA, SPDK, VirtIO, RDMA/RoCEv2, TCP/IP.
- Strong programming proficiency in C, Python, and Linux shell scripting (Bash).
- Micro-architectural understanding of modern CPU/ASIC memory hierarchies, PCIe Gen 5/6 interconnects, and Linux kernel networking stacks.
- Proven track record using AI coding agents or automated script generators to streamline daily engineering workflows.

**Ways to Stand Out from the crowd:**

- Deep hands-on experience tuning NVIDIA BlueField DPUs, ConnectX SmartNICs, or custom hardware offload engines.
- Mastery of the full SPDK & NVMe-oF (NVMe over Fabrics) storage stack over high-speed RDMA transport layers.
- Comprehensive system-level understanding across x86 (Intel/AMD) and Arm architectures, PCIe topology, and GPUDirect Storage (GDS).
- Proven experience isolating stragglers and tail latency in multi-tenant, cloud-scale environments.

### 3.116 Senior System Software Engineer - GPU Performance

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer - GPU Performance |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, Remote) |
| 경력 요건 | 본문에 연차 명시 없음 |
| 고용형태 | Full time |
| 게시일 | 2026-12-03 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Performance-Engineer_JR1997214 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Performance-Engineer_JR1997214 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars.

We are the GPU Communications Libraries and Networking team at NVIDIA. We deliver libraries like NCCL, NVSHMEM, UCX for Deep Learning and HPC. We are looking for a motivated Performance engineer to influence the roadmap of our communication libraries. The DL and HPC applications of today have a huge compute demand and run on scales which go up to tens of thousands of GPUs. The GPUs are connected with high-speed interconnects (eg. NVLink, PCIe) within a node and with high-speed networking (eg. Infiniband, Ethernet) across the nodes. Communication performance between the GPUs has a direct impact on the end-to-end application performance; and the stakes are even higher at huge scales! This is an outstanding opportunity for someone with HPC and performance background to advance the state of the art in this space. Are you ready for to contribute to the development of innovative technologies and help realize NVIDIA's vision?

##### **What you will be doing:**

- Conduct in-depth performance characterization and analysis on large multi-GPU and multi-node clusters.
- Study the interaction of our libraries with all HW (GPU, CPU, Networking) and SW components in the stack
- Evaluate proof-of-concepts, conduct trade-off analysis when multiple solutions are available
- Triage and root-cause performance issues reported by our customers
- Collect a lot of performance data; build tools and infrastructure to visualize and analyze the information
- Collaborate with a very dynamic team across multiple time zones

##### **What we need to see:**

- M.S. (or equivalent experience) or PhD in Computer Science, or related field with relevant performance engineering and HPC experience
- 3+ yrs of experience with parallel programming and at least one communication runtime (MPI, NCCL, UCX, NVSHMEM)
- Experience conducting performance benchmarking and triage on large scale HPC clusters
- Good understanding of computer system architecture, HW-SW interactions and operating systems principles (aka systems software fundamentals)
- Implement micro-benchmarks in C/C++, read and modify the code base when required
- Ability to debug performance issues across the entire HW/SW stack. Proficient in a scripting language, preferably Python
- Familiar with containers, cloud provisioning and scheduling tools (Kubernetes, SLURM, Ansible, Docker)
- Adaptability and passion to learn new areas and tools. Flexibility to work and communicate effectively across different teams and timezones

##### **Ways to stand out from the crowd:**

- Practical experience with Infiniband/Ethernet networks in areas like RDMA, topologies, congestion control
- Experience debugging network issues in large scale deployments
- Familiarity with CUDA programming and/or GPUs
- Experience with Deep Learning Frameworks such PyTorch, TensorFlow

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 7, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.117 Senior System Software Engineer, Deep Learning Accelerator 

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Deep Learning Accelerator  |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 12+ years of experience developing and leading complex low-level or system soft |
| 고용형태 | Full time |
| 게시일 | 2026-08-10 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--Deep-Learning-Accelerator-_JR2014631 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--Deep-Learning-Accelerator-_JR2014631 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are searching for an extraordinary Sr. System SW Engineer for an exciting and fun role in our Deep Learning Accelerator (DLA/NPU) team. Our team is responsible for the end-to-end DLA system sw stack including user mode drivers, kernel mode drivers, and the firmware, as well as the DLA compiler toolchain stack. DLA supports a growing range of deep-learning use-cases, ranging from self-driving cars, smart embedded systems, video game frameworks, and content creation.

You will be responsible for developing and maintaining system software drivers for next generation NVIDIA deep-learning hardware. A strong candidate will have good leadership, communication, organizational, and problem solving skills. Experience developing low level software drivers for programming rich HW acceleration engines is required. Familiarity with deep learning is desired.

**What you'll be doing:**

- Design and maintain low-level drivers for next generation NVIDIA hardware
- Layout and maintain software driver verification
- Design and sustain performance and precision modeling

**What we need to see:**

- You should have a Bachelor of Science or Master of Science degree in Computer Science, Electrical Engineering, or related field (or equivalent experience)
- 12+ years of experience developing and leading complex low-level or system software projects
- Strong interpersonal, verbal, and written communications skills with a capability to achieve objectives under tight deadlines
- Experience designing, developing, and maintaining complex system software stacks
- Need to demonstrate strong C programming skills with experience working with large codebases
- Background with operating system interfaces for threads, process control, and virtual memory
- Experience writing and debugging multithreaded programs

**Ways to stand out from the crowd:**

- Understanding of system level architecture, such as interconnects, memory hierarchy, interrupts, and memory-mapped IO
- Experience with kernel mode development
- Experience with Linux, Windows, or macOS driver development
- Familiarity with Deep Learning
- Some familiarity with C++

NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens up new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars. NVIDIA is looking for phenomenal people like you to help us accelerate the next wave of artificial intelligence. NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you!

### 3.118 Senior System Software Engineer, GPU Performance Profiling

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, GPU Performance Profiling |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, TX, Austin (+ US, CA, Santa Clara) |
| 경력 요건 | 5+ years of software development experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-System-Software-Engineer--GPU-Performance-Profiling_JR2013302 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-System-Software-Engineer--GPU-Performance-Profiling_JR2013302 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Join the NVIDIA Developer Tools team and empower engineers throughout the world developing innovative products in Automotive, VR, Gaming, Deep Learning, and High Performance Computing! See your efforts in action as developers use your tools to profile and analyze the performance of their applications and systems. Innovate as you develop the performance analysis capability of future generations of NVIDIA GPUs. The successful Profiling Tools Engineer will work with the NVIDIA Compute Tools team to build tools to enable developers worldwide to harness the full power of NVIDIA GPUs.

We are seeking a software developer to join our effort to advance the state of performance analysis and tuning for GPUs. You will apply knowledge of compute programming models and compute architecture to craft tools that provide useful feedback to compute developers. You will be working on our existing profiler stack and application code, interact with other teams within NVIDIA, as well as innovating the next big features in our tools.

**What you’ll be doing:**

- Develop compute performance analysis tools for GPUs running on Linux, Windows, and embedded operating systems.
- Work with tools, architecture, and driver teams to design, implement and verify new features in the compute profiler stack.
- Write fast, effective, maintainable, reliable, and well documented code.
- Work closely with internal and external partners including other peer organizations within NVIDIA.
- Provide peer reviews to other specialists including feedback on performance, scalability, and correctness.
- Document requirements and designs, and review documents with partners.
- Demonstrate growth in technical and non-technical abilities.

**What we need to see:**

- PhD or equivalent experience in Computer Engineering or Computer Science.
- 5+ years of software development experience.
- Strong programming ability in C, C++ and scripting languages.
- Strong software design and debugging skills.
- Extensive hands-on programming experience.
- Knowledge of a GPU Compute API such as CUDA, OpenCL, or similar.
- Experience of assembly code patching on CPUs or GPUs.
- Excellent communication and collaboration skills.

**Ways to stand out from the crowd:**

- Experience in writing performance or correctness tools.
- Familiarity with tools for performance analysis.
- Background in the field that requires high performance computing.
- Knowledge of GPU hardware architecture and compiler technologies.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hard-working people in the world working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
157,500 USD – 299,000 USD for Level 3; and 187,500 USD – 364,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.119 Senior System Software Engineer, Platform and Performance - GeForce Now

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior System Software Engineer, Platform and Performance - GeForce Now |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 12+ years of experience in system software engineering for platform performance |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Platform-and-Performance---GeForce-Now_JR2022872 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Platform-and-Performance---GeForce-Now_JR2022872 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

GeForce NOW, NVIDIA's next-generation gaming service powered by GPUs in the cloud, transforms a Mac, PC or mobile device into a high-performance gaming rig. GeForce NOW automatically keeps games up-to-date and lets users around the globe instantly stream the latest games in high-definition resolution at low latency and smooth frame-rates. Just click and play! Visit us at <https://www.nvidia.com/en-us/geforce-now>

We are looking for a versatile person to join our group of highly skilled and motivated engineers who bring GeForce NOW to life! As a member of the GeForce Now Platform Engineering team, you will help design, develop, and optimize high performant GeForce Now gaming servers with state-of-the-art NVIDIA GPUs. Are you passionate about working in a cross functional environment that makes cloud game streaming better than desktop gaming? If so, we want to hear from you.

**What you’ll be doing:**

- Game Performance optimization, Linux Kernel, KVM Hypervisor, System Software & optimization at scale
- Understand and apply gaming workloads, streaming software for kernel and user space interactions.
- Bridge the gap between software and hardware for a cloud streaming service.
- Understand and apply the factors that influence the performance and stability of a game.

**What we need to see:**

- BS, MS, or PhD in Computer Science, Electrical Engineering, Computer Engineering, or a related technical field, or equivalent experience.
- 12+ years of experience in system software engineering for platform performance
- Knowledge of OS kernel internals, memory management, computer architecture, CPU-to-Memory architecture
- Proficiency in Python/C/C++/Rust
- Experience working in performance critical software, tools, CPU/GPU scheduler.
- Passionate about software design and optimizing software performance.

**Ways to stand out from the crowd:**

- Excellent knowledge in x86 and ARM architecture
- Prior experience with hypervisors, game engines, virtualization platforms
- Prior experience with tools like GPUView, Kubernetes, Nvidia Nsight, Kernel shark, etc.
- Proficiency in debugging complex problems.

With a competitive salary package and benefits, NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. Are you a creative and autonomous Systems Software Engineer who loves challenges? Do you have a genuine passion for advancing the state of Computer Vision 3D across a variety of industries? If so, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 232,500 USD – 442,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.120 Senior Systems Software Engineer - GPU Performance at Scale

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Systems Software Engineer - GPU Performance at Scale |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, NC, Remote; US, TX, Remote; US, Remote; US, CA, Remote) |
| 경력 요건 | 8+ years of applicable experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Performance-Engineer_JR1996987 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Performance-Engineer_JR1996987 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are looking for a dedicated engineer for the Senior Systems Software Engineer role, focusing on GPU Performance at Scale. At NVIDIA, this role is uniquely positioned to drive innovation in AI and GPU computing. You will contribute to world-class computing hardware and software, fueling groundbreaking advancements in artificial intelligence. You will provide insights on large-scale system composition and tuning mechanisms for high-performance compute runs. Collaborate with researchers, developers, and customers to craft improved workflows and develop new, leading solutions. Engage with HPC, OS, CPU, GPU compute, and systems specialists to architect, build, and optimize large-scale performance platforms.

**What you'll be doing:**

- Lead the implementation of performance practices in large-scale GPU infrastructure, delivering powerful tools, methodologies, and flows to validate and improve multiple datacenter products concurrently.
- Align next-generation AI workloads with next-generation datacenter builds for NVIDIA GPUs, CPUs, and networking hardware. Engage early with HW/FW/SW/platform internal and customer teams.
- Develop engineering solutions that provide continuous insights into the performance of AI workloads in evolving environments, generating swift insights into improvements and regressions.
- Decompose high-complexity performance or stability issues into minimal reproduction cases, working towards identifying the root cause.
- Participate in collaborations with various SW and FW teams (BMC/SBIOS/OS/drivers, etc.) to develop outstanding methods and tools. Analyze, debug, and resolve critical firmware and software issues to achieve the highest AI workload performance at scale.

**What we need to see:**

- Proven understanding of accelerated computing software stacks (CUDA).
- Experience with modern cloud and container-based enterprise computing architectures, with Slurm preferred.
- Strong programming and scripting experience in C/C++/Python/Bash.
- Deep expertise in systems architecture and the impact of various components on performance.
- Experience with container technology and Linux-based OSes, with Docker preferred.
- Experience supporting high-performance computing or deep learning in engineering or academic research communities.
- Strong teamwork and communication skills, coupled with results-focused analytical abilities.
- BS in Engineering, Mathematics, Physics, or Computer Science (or equivalent experience); MS or PhD desirable with 8+ years of applicable experience.

**Ways to Stand Out From the Crowd**

- End-to-end GPU performance engineering from the profiler to systems analysis.
- Linux systems programming and optimization experience.
- Exposure to virtualization techniques and cloud platform solutions.
- Experience with scheduling and resource management systems.
- Experience with large-scale HPC environments.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 4; and 232,500 USD – 442,000 USD for Level 5.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.121 Solutions Architect - AI Factory

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Solutions Architect - AI Factory |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | Minimum of 7 years of hands-on experience designing |
| 고용형태 | Full time |
| 게시일 | 2026-07-10 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Factory_JR2020985 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Factory_JR2020985 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an outstanding Solutions Architect for AI Factory to assist and support customers that are building solutions with our newest AI technology. At NVIDIA, our Solutions Architects work across different teams and enjoy helping customers with the latest Accelerated Computing and Deep Learning software and hardware platforms. We're looking to grow our company, and build our teams with the smartest people in the world. Would you like to join us at the forefront of technological advancement?

You will become a trusted technical advisor with our customers and work on exciting projects and proof-of-concepts passionate about AI Factory. This role is an excellent opportunity to work in an interdisciplinary team with the latest technologies at NVIDIA!

**What you will be doing:**

- Maintain an up-to-date understanding of the philosophy, architecture, and deployment methods of various evolving NVIDIA Reference Architectures—e.g., NVIDIA DGX SuperPOD Reference Architecture, NVIDIA Cloud Partner Reference Design, and NVIDIA Enterprise Reference Architecture.
- Analyze and understand the requirements of customer-initiated AI training or inference clusters.
- Identify the NVIDIA Reference Architecture that best matches customer needs and effectively communicate its value proposition to collaborators.
- Facilitate seamless communication between NVIDIA's internal deployment teams and customers during the implementation of AI clusters based on Reference Architectures.
- Provide hands-on technical support to developers after the AI Factory has been deployed, ensuring that AI training and inference workloads run effectively on the infrastructure.

**What we need to see:**

- Bachelor’s degree or higher in Computer Science, Computer Engineering, or a related technical field.
- Minimum of 7 years of hands-on experience designing, deploying, and operating AI training or inference clusters with sever, storage, and network, that leverage Kubernetes with NVIDIA GPUs.
- Foundational knowledge and experience with networking technologies—such as InfiniBand and Ethernet—in AI cluster environments, including compute fabric interconnects between GPU servers, storage fabric integration, and out-of-band and in-band management fabrics.

**Ways to stand out from the crowd:**

- Proficiency in key technologies including: Container Runtime Interface (CRI), Container Network Interface (CNI), Calico, NVIDIA GPU Operator, NVIDIA Network Operator, and Kubeflow Training Operator.
- Knowledge and experience of facilities being used in building AI Factories, including cooling devices, power distribution, or plumbing.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative, passionate and self-motivated, we want to hear from you! NVIDIA is leading the way in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services.

### 3.122 Solutions Architect - AI Technology Center for Physical AI

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Solutions Architect - AI Technology Center for Physical AI |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | 5+ years of hands-on experience |
| 고용형태 | Full time |
| 게시일 | 2026-06-17 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Technology-Center-for-Physical-AI_JR2018374 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect---AI-Technology-Center-for-Physical-AI_JR2018374 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA AI Technology Center is seeking outstanding Senior Solutions Architects to catalyze the global research community by embedding NVIDIA as a core scientific collaborator. We move beyond standard technical support to act as elite research partners, driving the adoption of NVIDIA's platform through high-impact, co-authored breakthroughs and the shared pursuit of frontier AI discoveries. Primary focus on Physical AI technical engagements including Digital Twin and Robotics with researchers and developers at our key partner researcher from universities and joint labs. You will become a trusted technical advisor with our customers and work on exciting projects and proof-of-concepts dedicated to Physical AI. This role is an excellent opportunity to work in an interdisciplinary team with the latest technologies at NVIDIA!

**What you will be doing:**

- Understand NVIDIA’s methodology how to develop Physical AI, so called the three-computer problem, simulating in the virtual world, training a model, and deploying the trained model into the embedded system.
- Help researchers in the universities or enterprises in Korea build a virtual world using NVIDIA Omniverse platform based on OpenUSD (Universal Scene Description), generate synthetic data using NVIDIA Cosmos models, test robots using NVIDIA Isaac Sim, and fine-tune and deploy NVIDIA GR00T models, open humanoid foundation models.
- Review and rank proposals submitted by researchers from the universities or enterprises in Korea based on technical soundness, novelty, and the degree to which they demonstrate NVIDIA reference designs.
- Advise on the transition from experimental code to large-scale, production-ready research environments, demonstrating the performance leap provided by the NVIDIA technology stack.

**What we need to see:**

- PhD in Computer Science, Electrical/Computer Engineering, Physics, Mathematics, other Engineering or related fields (or equivalent experience)
- Proven experience in managing complex technical projects and navigating corporate strategic goals
- Solid understanding of basic deep learning including computer vision models, large language models, vision language models, or robot foundation models
- Strong technical background in 3D virtual reality, photorealistic technologies, and USD (Universal Scene Description)
- 5+ years of hands-on experience, primarily with Digital Twin and Robotics technologies, especially dexterous and bimanual manipulation, motion retargeting and teleoperation, humanoid whole-body control, ROS2, Isaac ROS, and NVIDIA Jetson and JetPack SDK
- Experience with NVIDIA GPUs and software libraries
- Strong problem-solving and debugging skills
- Excellent presentation, communication, and collaboration skills
- Strong written and oral communication skills in English.

**Ways to stand out from the crowd:**

- Good track record of academic research publications
- Experience working across academia, industry and the government
- Experience in the embedded system, especially NVIDIA Jetson platform, composed of ARM CPU, NVIDIA GPU, NVIDIA JetPack SDK, and NVIDIA Isaac ROS (Robot Operating System)

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant and talented people in the world working for us. If you are creative and autonomous, we want to hear from you!

NVIDIA is committed to encouraging a diverse work environment and is proud to be an equal opportunity employer. As we highly value diversity in our current and future employees, we do not discriminate (including in our hiring and promotion practices) on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status or any other characteristic protected by law.

### 3.123 Solutions Architect, Pre-training and Post-training

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Solutions Architect, Pre-training and Post-training |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Korea, Seoul |
| 경력 요건 | 5+ years of hands-on experience in full AI model lifecycle |
| 고용형태 | Full time |
| 게시일 | 2026-10-27 |
| 분야 분류 | ML 시스템 성능·인프라 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect--Post-Training_JR2010147 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Korea-Seoul/Solutions-Architect--Post-Training_JR2010147 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

At NVIDIA, we’re solving the world’s most challenging problems with our unique approach to accelerated computing. We’re looking for aggressive technologists with software and hardware. In this Solutions Architect role, you will help researchers and developers accelerating their key workloads by using NVIDIA platform. You'll define and deliver strategic partnerships, lead fruitful technical collaborations, provide first-line technical expertise and developer support, and guide NVIDIA's product strategy.

If you are passionate about AI and how it can be applied to address real-world problems, we should talk. NVIDIA is the world leader in GPU accelerated computing and AI and is looking for developers like you to design and build enterprise AI solutions using our newest technology. As a member of the Solution Architect team, you will work closely with customers and partners to solve hard problems in customizing and deploying AI workloads at scale.

**What you'll be doing:**

- Create fruitful technical engagements with AI development teams in frontier model makers in Korea and lead strategic relationships with top developers and influential researchers.
- Help them develop AI models more efficiently, including extending pre-training and post-training capabilities to multimodal models such as VLM and VLA, by proposing state-of-the-art training and optimization frameworks.
- Promote the results of the collaboration between NVIDIA and those teams with the support of marketing teams by publishing press releases and celebrate together by presenting them at GTC.
- Continuously keep up with the latest AI training and optimization technologies, including advances in multimodal models.

**What We Need To See:**

- MS/PhD in Computer Science or Engineering or equivalent experience.
- 5+ years of hands-on experience in full AI model lifecycle, including pre-training, supervised fine-tuning, post-training such as reinforcement learning, optimization, and evaluation.
- Strong software engineering skills, including debugging, performance analysis, and test development.
- Elite communication skills with a proven ability to articulate a value proposition to technical and non-technical audiences.

**Ways To Stand Out From The Crowd:**

- Excellent English communication skills
- Understanding of infrastructure factors that can affect AI model development such as GPU architecture, server block diagram, or networking bandwidth among GPU servers or between GPU servers and shared storage.
- Hands-on experience with multimodal model development, including VLMs, VLAs, or omni-modal models, with expertise in multimodal data processing, cross-modal alignment, or multimodal pre-training and post-training.

We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous person with a real passion for technology, we want to hear from you.

### 3.124 Hardware Test Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Hardware Test Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | At least 3+ years of Extensive Test development |
| 고용형태 | Full time |
| 게시일 | 2026-12-04 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Hardware-Test-Engineer_JR2031020 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Hardware-Test-Engineer_JR2031020 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for HWQA Engineer who is passionate to drive quality improvements. This essential role will give you an opportunity to collaborate with other test and development teams to build and qualify exceptional products. We value diversity, you will have the opportunity to develop your skillset and build domain expertise (SME) in the areas of SoC Hardware and Software.

**What you'll be doing:**

- Design, build and implement test cases and Test plans on Pre-Silicon(FPGA), Silicon on engineering Chip validation platforms using Data Center Server OS/ARM Linux.
- Test Plans development and validation  include various components of the platform including OS Kernel, CPU, Memory, IO interfaces(C2C ,USB, PCIe,  Ethernet).
- Designing and implementing automated testing frameworks to enhance verification processes, and reliability in our testing pipelines using LLM / Gen AI tools for Stress and Stability testing.
- Create workloads and identify appropriate tools to validate new chip features and functionalities.
- Work closely with Multi-functional teams like hardware ASIC, FPGA teams, SW development teams on new requirements, products or features/improvements of existing products, test plans and test methods.
- Troubleshoot bugs and provide resolution, you will play a key role in fixing bugs.

**What we need to see:**

- Graduate/Post Graduate in Computer Science/Electronics/Telecommunication
- At least 3+ years of Extensive Test development, execution/Validation experience on pre-silicon and Silicon in area of Embedded/SoC (Android/Linux/WOA) platforms
- Strong hands-on experience in Windows on Arm (WOA) and GPU validation, including test planning, execution, debug, and issue closure on SoC/platform bring-up.
- Solid understanding of SoC architecture, platform bring-up, and IP-level validation (e.g., USB, display, GPU, LSIO), with the ability to debug issues across HW, FW, and SW.
- Practical knowledge of AI/LLM fundamentals and how to apply them to validation — for example, test strategy, log/trace analysis, triage, and test-tool development.
- Proven ability to use GenAI and LLM tools to optimize test strategies, automate script/harness generation, and improve coverage, cycle time, and debug efficiency.
- Proven ability to design and develop custom validation tools, test frameworks, and automation infrastructure.
- Experience creating workloads and test methodologies to exercise chip features, including stress and stability testing.
- Hands-on validation experience on key interfaces such as PCIe, USB3, CPU, and memory, or equivalent SoC/platform interfaces.
- Strong knowledge of Linux kernel, bootloader, device-driver, and firmware testing, along with virtualization concepts and multicore/multiprocessing fundamentals.

**Ways to stand out from the crowd:**

- LLM, GenAI Experience (tools like Cursor / Codex etc)
- GPU validation experience
- Experience in using an Analyzer/Oscilloscope
- Show previous experience with IP-level test plan and test cases development with Embedded / Chipset / Data Center - Server Platforms.
- Proven track record of delivering complex projects and automation solutions — from planning through execution — with tangible, production-ready outcomes.

Intelligent machines powered by Artificial Intelligence computers that can learn, reason and interact with people are no longer science fiction. GPU Deep Learning has provided the foundation for machines to learn, perceive, reason and solve problems. Now, NVIDIA’s GPU runs Deep Learning algorithms, simulating human intelligence, and acts as the brain of computers, robots and self-driving cars that can perceive and understand the world. Come be a part of this exciting world, at NVIDIA.

We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, sex, gender, gender expression, sexual orientation, age, marital status, veteran status, or disability status. We will ensure that individuals with disabilities are provided reasonable accommodation to participate in the job application or interview process, to perform essential job functions, and to receive other benefits and privileges of employment. Please contact us to request accommodation.

### 3.125 Hardware Design Validation Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Hardware Design Validation Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 2+ years of hands-on board or system hardware validation |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 실리콘/시스템 검증·테스트 |
| 관심 분야 매칭 | **B** — 검증·런타임·성능 인프라로 진입 가능 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Design-Validation-Engineer_JR2029438 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Design-Validation-Engineer_JR2029438 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

NVIDIA's technology has an effect on people through the products developed around it. The System Product Team (SPT) transforms that technology into complete systems: data center servers and racks, laptops and PCs, graphics cards, consumer electronic devices, and SoC-based automotive ECUs. Partnering with silicon, software, manufacturing, and many other teams across NVIDIA, we guide products from first power-on to customers across the globe. If you want to be involved in that process, SPT is a wonderful place to do so. Validation is where hardware becomes real. Our team is responsible for the working hardware: that it powers up, performs to spec, holds up under stress and is ready for customers. We bring up new systems in the lab, push them to their limits, find what no one has seen before and drive every issue to a fix. Ultimately, we deliver the hardware. If you think like an owner and want your name behind something that works, you'll fit right in.

**What you will be doing:**

- Own validation: a module, board section or small product, partnering with the Lead Validation Engineer from first power-on to mass production. Support test plan development and run in one or more areas such as power, high-speed IO, low-speed IO (I2C, SPI, UART, SMBus, GPIO), clocks/resets, BMC, sensors, telemetry and firmware.

- Debug and root-cause: board, firmware and system issues from bring-up through production, using measurements and first-principles analysis.

- Power validation: sequencing, load, transient and protection testing.

- High-speed interfaces: PCIe, Ethernet and USB, using high-bandwidth scopes, TDR and protocol analyzers.

- System stress testing: thermal, power, IO, memory and voltage/frequency corners to expose marginal failures, with clear reports on status, issues and risks.

- Design review: schematics, layouts, BOMs and datasheets and giving timely feedback that improves the product.

- NPI and production support: builds and debug at manufacturing sites, locally and overseas to help products ship on time.

- Cross-functional and software work: partner with mechanical, design, industrial design, thermal, shock and vibration, EMI/EMC, software teams, plus JDM partners, vendors and teams in Asia and Europe, following issues through closure. Validate hardware with SBIOS, VBIOS, drivers, Windows, Linux, automotive OS and Android, and build test scripts and automation. Communicate status and risks and mentor interns and newer engineers.

**What we need to see:**

- BS or MS in EE/CE or equivalent experience, plus 2+ years of hands-on board or system hardware validation, bring-up or debug (internships and co-ops count).

- EE fundamentals: very strong circuit analysis, digital design, transmission lines and power supplies, shown through projects and work.

- Core validation: Strong hands-on experience in one or more areas such as power validation (regulators, sequencing, PDN, telemetry), high-speed IO validation (PCIe, Ethernet, USB, display or DDR), Low-speed IO (I2C, SPI, UART, SMBus, GPIO), system functional and stress testing.

- Lab skills: hands-on with oscilloscopes, power supplies, electronic loads, DMMs, TDR and logic/protocol analyzers.

- Design skills: working knowledge of schematics, PCB layout and BOM.

- Debug skills: root-cause failures across board, firmware and software using measurements and first-principles reasoning.

- Software skills: scripting or programming (Python or C/C++), comfortable in Linux and Windows. Android or automotive OS exposure is a plus.

- Soft skills and passion: quick learner and clear communicator across teams, JDM partners, vendors and time zones. Personal hardware projects and a genuine drive to build products.

- Logistics: on site in the Santa Clara lab five days a week and willing to travel to manufacturing sites near Santa Clara (typically up to 5%) to support NPI builds and un-gate factory.

**Ways to stand out from the crowd:**

- Breadth and platforms: hands-on expertise in more than one area (power, high-speed IO, low-speed IO or system stress testing), with bring-up or validation experience on GPU, server, automotive or embedded platforms.

- Deeper power validation: multi-phase VR design validation or PDN characterization. High-speed IO electrical validation: eye diagram, compliance test, BERT, PCIe link training or DDR.

- Automation and firmware: creating or automating system stress workloads, functional test suites or lab infrastructure, plus BMC/manageability or firmware debug.

- Manufacturing and projects: factory build or NPI support, and hobby builds you designed, built and debugged (racing, drones, robotics), or tutoring or teaching assistant experience in circuits.

- Able and willing to travel internationally (primarily to Asia mfg sites such as Taiwan, China mainland etc.), up to 8% during NPI peak, to support builds.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
108,750 USD – 221,000 USD for Level 2; and 138,750 USD – 266,500 USD for Level 3.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.126 GPU Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | GPU Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 2+ years or more of relevant experience in system design and/or ASIC/SoC archi |
| 고용형태 | Full time |
| 게시일 | 2026-09-05 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/GPU-System-Architect_JR2019269 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/GPU-System-Architect_JR2019269 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has continuously reinvented itself. Our invention of the GPU sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. Today, research in artificial intelligence is booming worldwide, which calls for highly scalable and massively parallel computation horsepower that NVIDIA GPUs excel. NVIDIA has continuously reinvented itself. Our invention of the GPU sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. Today, research in artificial intelligence is booming worldwide, which calls for highly scalable and massively parallel computation horsepower that NVIDIA GPUs excel.

We are seeking a GPU System/Fabrics Architect who will architect and design multi-GPU scale-up and scale-out systems for next-generation AI datacenter platforms. The architect in this role will explore and define architectures that tightly couple GPU compute, high-bandwidth memory, in-package interconnects, and GPU-to-GPU communication Fabric transport/routing subsystems to deliver industry-leading AI performance, scalability, and resilience.

**What you will be doing:**

- Architect multi-GPU systems for scale-up and scale-out configurations, balancing AI performance, scalability, and resilience for the Agentic era.
- Define, modify, and evaluate future architectures for high-speed interconnects such as NVLink and Ethernet co-designed with the GPU memory system and networking hardware.
- Architect RDMA-capable hardware and define transport layer optimizations for GPU-based large scale AI workload deployments.
- Explore and build novel high-density multi-chiplet, multi-package, multi-node rack-scale AI systems consisting of hundreds/thousands of copper and optically interconnected GPUs.
- Use and modify system models, perform simulations, and bottleneck analyses to guide design trade-offs.
- Work with GPU ASIC, compiler, library, and software teams to enable efficient hardware-software co-design across compute, memory, and communication layers.

**What we need to see:**

- BS/MS/PhD in Electrical Engineering, Computer Engineering, or equivalent area.
- 2+ years or more of relevant experience in system design and/or ASIC/SoC architecture for GPU, CPU, XPU, or networking products.
- Deep understanding of communication interconnect protocols such as Ethernet, InfiniBand, NVLink, CXL and PCIe.
- Proven ability to architect multi-GPU/multi-CPU topologies, with awareness of bandwidth scaling, NUMA, memory models, coherency, and resilience.
- Strong analytical and system modeling skills for performance, power, resilience.
- Excellent cross-functional collaboration and skills.

**Ways to stand out from the crowd:**

- Experience with NICs, DPUs, RDMA/RoCE or InfiniBand transport offload architectures.
- Expertise in chiplet interconnect architectures or multi-node fabrics and protocols for high-performance distributed computing.

##### LI-Hybrid

### 3.127 Senior Software and System Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Software and System Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam (+ Israel, Beer Sheva; Israel, Tel Aviv; Israel, Raanana) |
| 경력 요건 | 9+ years of experience in networking |
| 고용형태 | Full time |
| 게시일 | 2026-07-31 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-and-System-Architect_JR2022247 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-and-System-Architect_JR2022247 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for an outstanding Senior Networking Software Architect to join the NIC/DPU Software and Firmware Architecture group. In this role, you will help define the next generation of NVIDIA datacenter and AI networking platforms, with focus on DPU management, QoS, performance, telemetry, and software architecture across stacks. You will work closely with hardware designers, firmware/kernel driver teams, system engineers, validation, product management and customers. The role spans early architecture definition, pre-silicon design, bring-up, and production readiness for large-scale AI and cloud datacenter deployments.

**What You’ll Be Doing:**

- Own software and system architecture for next-generation DPU management, QoS, performance, telemetry, and observability features.
- Define end-to-end control and management flows across DOCA, host drivers, embedded firmware, BMC, management controllers and external management systems.
- Specify telemetry and observability requirements, including counters, logs, traces, events, health monitoring, debug data, and streaming telemetry.
- Define management interfaces and APIs for configuration, provisioning, lifecycle operations, diagnostics, and field serviceability.
- Write clear architecture specifications, interface definitions, flow diagrams, and design documents for software, firmware, and system teams.
- Partner with R&D teams to translate high-level architecture into implementable designs and guide features through development, validation, silicon bring-up, and production.
- Analyze system performance bottlenecks, interoperability issues, telemetry gaps, and customer-reported issues, then feed learnings into future architecture.
- Collaborate with system and cluster architects to ensure NIC/DPU features fit end-to-end AI datacenter and cloud networking designs.

**What We Need To See:**

- B.Sc. or M.Sc. in Computer Engineering, Computer Science, Electrical Engineering, or equivalent experience.
- 9+ years of experience in networking, system software, embedded software, firmware, or datacenter infrastructure.
- Proven experience in software architecture, or technical leadership roles.
- Deep understanding of networking concepts and protocols such as Ethernet, TCP/IP, RDMA/RoCE, congestion control, QoS, virtualization overlays, and traffic management.
- Strong background with DPUs, SmartNICs, or other high-performance networking devices.
- Experience with system management, provisioning, monitoring, telemetry, diagnostics, or lifecycle-management flows.
- Familiarity with management protocols and frameworks such as Redfish, PLDM, MCTP, IPMI, gNMI, SNMP, Netconf, REST, or gRPC-based APIs.
- Ability to lead cross-functional architecture discussions across software, firmware, hardware, validation, product, and customer-facing teams.
- Excellent written and verbal communication skills, including the ability to create clear architecture documents and present trade-offs.

**Ways To Stand Out From The Crowd:**

- Experience defining software architecture for DPU products, including management, telemetry, QoS, performance, security, virtualization, or offload features.
- Hands-on background with Linux networking, device drivers, firmware, embedded Linux, BMC software, DOCA, DPDK, OVS or Kubernetes networking.
- Experience with performance counters, profiling tools, eBPF, Prometheus, Grafana, dashboards, heat maps, or large-scale telemetry systems.
- Experience in defining and developing GAI-based analysis tools to extract insights from telemetry data and streams.
- Background in RAS, diagnosability, serviceability, field failure analysis, production debug, or customer escalation handling.

NVIDIA is widely considered one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the industry working with us, and we are building the networking platforms that power the AI revolution. If you are passionate about NICs, DPUs, system software, and large-scale AI networking, and you want to shape the management, telemetry, QoS, and performance architecture of future NVIDIA platforms, we want to hear from you.

### 3.128 SoC Product Architect, Memory Ecosystem

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | SoC Product Architect, Memory Ecosystem |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 18+ years of experience in DRAM / memory subsystem architecture |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/SoC-Product-Architect--Memory-Ecosystem_JR2019756 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/SoC-Product-Architect--Memory-Ecosystem_JR2019756 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA’s SoC Product Architecture team defines the platforms that power AI, graphics, and accelerated computing across data center, automotive, client, and edge products. As a Senior SoC Product Architect, Memory Ecosystem, you will drive NVIDIA’s external memory ecosystem across DRAM and non‑volatile flash, working with major memory vendors to align roadmaps, co‑innovate new technologies, and ensure our SoC portfolio delivers industry‑leading bandwidth, latency, power, and cost.

**What you’ll be doing:**

- Partner with all major memory vendors to understand their technology and product roadmaps (e.g., DDR/LPDDR, GDDR, HBM, NAND, emerging NVM) and align them with NVIDIA’s SoC and platform roadmaps.
- Steer vendor roadmaps by articulating NVIDIA’s performance, power, capacity, form‑factor, and reliability requirements, translating SoC and system needs into clear, data‑driven feedback and requests.
- Innovate new DRAM solutions in collaboration with vendors, exploring novel architectures, signaling, packaging, and power‑management techniques to meet the bandwidth, latency, and power requirements of future NVIDIA SoCs and systems.
- Work closely with SoC architects, memory controller designers, and board/system teams to co‑optimize SoC + memory subsystem architecture, including channel topologies, speed grades, rank/stack configurations, and error‑management strategies.
- Represent NVIDIA at regular vendor technical reviews and key technical/roadmap meetings, presenting consolidated SoC roadmap needs, performance data, and proposals, and driving clear follow‑ups and decisions.
- Collaborate with sourcing, operations, substrate and PCB design, and quality teams to factor supply, cost, and reliability considerations into memory technology choices and long‑term ecosystem strategy.

**What we need to see:**

- MS in Electrical Engineering, Computer Engineering, Physics, or related field, or equivalent experience.
- 18+ years of experience in DRAM / memory subsystem architecture, SoC or memory controller design, or closely related roles in semiconductor or system companies. Deep understanding of modern DRAM technologies (e.g., DDR, LPDDR, GDDR, HBM) and non‑volatile memories (e.g., NAND flash, managed NAND/SSD), including key tradeoffs in bandwidth, latency, power, capacity, packaging, and reliability.
- Proven experience working directly with memory vendors on product definition, bring‑up, or co‑development, and familiarity with how large‑scale customers influence vendor roadmaps.
- Solid background in SoC and system memory subsystems, including memory controllers, PHYs, signal integrity, power delivery, and how memory choices impact overall SoC and platform performance and power.
- Demonstrated ability to perform competitive analysis, including interpreting teardown data, benchmarking memory bandwidth/latency, and drawing clear architectural conclusions and recommendations.
- Strong communication and presentation skills, with experience representing technical positions in vendor meetings, technical reviews, and multi-functional internal reviews. Ability to work across functions (architecture, design, systems, sourcing, operations) and regions, driving alignment and decisions without direct authority.

**Ways to stand out from the crowd:**

- Direct experience defining or architecting HBM, GDDR, or high‑speed LPDDR solutions for GPUs, AI accelerators, or high‑performance SoCs.
- Hands‑on work with advanced packaging (e.g., 2.5D/3D, CoWoS, multi‑chip modules) involving high‑bandwidth memory interfaces.
- Prior ownership of memory‑related driven teardowns or benchmarking programs, with clear examples of how results influenced product or technology direction.
- Established relationships with major memory vendors and a history of successful roadmap or co‑development engagements.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward‑thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 360,000 USD – 650,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.129 Software Architect

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Software Architect |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam (+ Israel, Tel Aviv) |
| 경력 요건 | 1+ years of relevant experience |
| 고용형태 | Full time |
| 게시일 | 2026-07-31 |
| 분야 분류 | 칩·시스템 아키텍처 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Architect_JR2022248 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Architect_JR2022248 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, accelerated computing, and AI for more than 25 years. Today, we are defining the next era of computing, where AI datacenters, GPUs, networking, and accelerated infrastructure work together as one system. We are looking for an outstanding engineer to join our software architecture group and help shape the next generation of NVIDIA networking products, SmartNICs, and DPUs. In this role, you will work closely with system architects, software/firmware engineers, hardware designers and product stakeholders to define component-level and system-level solutions for advanced datacenter platforms.

You will join a team working at the intersection of AI networking, virtualization, operating systems, security, management, and programmable acceleration. Our mission is to push the boundaries of modern datacenter infrastructure and help define the platforms of tomorrow.

**What You’ll Be Doing:**

- Work with architects and engineers to define software architecture for NVIDIA networking devices, SmartNICs, and DPUs.
- Analyze system requirements across networking protocols, virtualization, operating systems, security, management, and services.
- Research new ideas, evaluate design alternatives, and build proof-of-concept models, simulations, and prototypes.
- Collaborate with software, firmware, and hardware teams on HW/SW co-design, performance, scale, and resource-utilization challenges.
- Learn complex datacenter technologies and turn them into clear architecture proposals, design documents, and technical presentations.

**What We Need To See:**

- Engineer holding a B.Sc. or M.Sc. in Computer Science, Electrical Engineering, Computer Engineering, or a related field.
- 1+ years of relevant experience
- Proven strong programming skills, in C/C++, preferably for large and complex embedded systems.
- Solid understanding of operating systems, multi-threading, computer architecture, and software fundamentals.
- Curiosity and ability to learn new technologies quickly, investigate deeply, and work through ambiguous problems.
- Independent problem solver who also works well in a team environment.
- Clear written and verbal communication skills.

**Ways To Stand Out From The Crowd:**

- Knowledge of networking protocols such as Ethernet, InfiniBand, RDMA, RoCE, TCP/IP, or congestion control.
- Experience with Linux, Linux kernel, device drivers, embedded systems, or system software.
- Experience building simulations, performance models, prototypes, or proof-of-concept software.
- Exposure to virtualization, security, programmable acceleration, SmartNICs, DPUs, or DOCA.
- Open-source contribution, previous internship experience, or hands-on project work in relevant technical domains.

NVIDIA is widely considered one of the technology world’s most desirable employers. We are made up of forward-thinking, hardworking people who are passionate about solving some of the world’s most important computing challenges.

NVIDIA is committed to fostering a diverse and inclusive work environment and is proud to be an equal opportunity employer. We do not discriminate on the basis of race, religion, color, national origin, gender, gender expression, sexual orientation, age, marital status, veteran status, disability status, or any other characteristic protected by law.

### 3.130 ASIC Design Engineer - Hardware

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | ASIC Design Engineer - Hardware |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, TX, Austin |
| 경력 요건 | 2+ years of relevant industry experience and strong coding skills in Perl/Pyth |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/ASIC-Design-Engineer---Hardware_JR2019840 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-TX-Austin/ASIC-Design-Engineer---Hardware_JR2019840 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Join the NVIDIA System-On-Chip (SOC) group as an ASIC Design Engineer and make a broad impact. You will focus on improving methodologies and delivering system-level IP to measure performance across multiple projects!

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world!

##### **What you'll be doing:**

- Be an integral part of the team defining, developing, and delivering system-level methodologies and RTL to measure performance on the industry's leading GPUs and SOCs
- Define, develop, and automate flows and methodologies to efficiently build, deliver, and support a system-level IP
- Deliver IP and support projects by applying the performance monitoring system
- Run and debug RTL checks to ensure design quality (e.g., cross clock domains (CDC), clocks, reset, latency, and more)
- Design and implement RTL features (microarchitecture and RTL)
- Work with architects, designers, and software engineers to accomplish your tasks

##### **What we need to see:**

- BS or equivalent experience in Electrical Engineering, Computer Engineer, or related degree required, advanced degrees (MS, PhD) a plus
- 2+ years of relevant industry experience and strong coding skills in Perl/Python or other industry-standard scripting languages
- Experience in RTL design (Verilog), verification (SystemVerilog), System-On-Chip design/implementation flow, and design automation
- Good understanding of SOC architecture, including CDC, multiple-power domains, performance analysis, latency, and data flow
- Excellent debugging and analytical skills
- Exposure to design and verification tools (dc\_shell or equivalent synthesis tools, VCS or equivalent simulation tools, debug tools like Debussy, GDB)
- Great communication and collaboration skills to interact within the team and with cross-functional teams

##### **Ways to stand out from the crowd:**

- Hands on experience in object-oriented programming
- Prior design on system level IP (Clocks/DFT/Resets)
- Experience developing methodologies used by others
- Hands- on silicon debug is a plus.
- Exposure to physical design

With competitive salaries and a generous benefits package, we are widely considered to be one of the technology world’s most desirable employers. We have some of the most brilliant people in the world working for us and, due to unprecedented growth, our teams are rapidly growing. Are you passionate about becoming a part of a best-in-class team supporting the latest in GPU and AI technology? If so, we want to hear from you.

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
112,500 USD – 227,500 USD for Level 2; and 138,750 USD – 266,500 USD for Level 3.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.131 Senior ASIC Design Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior ASIC Design Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years of relevant / meaningful work experience |
| 고용형태 | Full time |
| 게시일 | 2026-12-04 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer_JR2014886 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer_JR2014886 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking for a Sr. ASIC Design Engineer! NVIDIA is seeking best-in-class ASIC Design Engineers to design and implement the world’s leading SoC's and GPU's. This position offers the opportunity to have real impact in a multifaceted, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence. We have developed an outstanding team stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform for the future of computing.

**What you'll be doing:**

- You will document, implement, and deliver fully verified, high performance, area and power efficient RTL to achieve the design targets and specifications.
- Your responsibilities will include architecture and micro-architecture design, RTL design and synthesis, and logic and timing verification using pioneering CAD tools and semiconductor process technologies.
- In addition to the design role, you will participate in the verification of the design using sophisticated verification methodologies. You are expected to help define the verification scope and support the development of verification infrastructure.
- You will collaborate with several ASIC development teams and will need to communicate and coordinate with members of those teams, some of whom are in remote locations.

**What we need to see:**

- A Bachelors or Masters Degree (or equivalent experience)
- 5+ years of relevant / meaningful work experience
- Proven hardware engineering background with a concentration in VLSI and Computer Architecture
- Expertise in Verilog, System Verilog or similar HDL. Proficient programming in Perl/Python (or similar scripting languages).
- Experience with logic synthesis and timing analysis. Additional experience working on embedded processors is a plus.
- Exposure and firsthand work experience with design and verification tools (VCS or equivalent simulation tools, debug tools like Verdi, GDB)
- Experience with test bench environments for unit and system level verification. Your experience in verification using random stimulus along with functional coverage and assertion-based verification methodologies is a huge plus.
- Good debugging and analytical skills
- Strong interpersonal skills and ability to work with on-site and remote teams

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking people in the world working for us. We inspire our engineers to build solutions for the problems faced by our customers. Are you creative? Do you love the challenge of continuously crafting the fastest, most efficient GPUs while driving innovation across multiple fields? If so, we want to hear from you.

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
138,750 USD – 266,500 USD for Level 3; and 172,500 USD – 325,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until December 8, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.132 Senior Digital Design Engineer - High-Speed I/O and Photonics

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Digital Design Engineer - High-Speed I/O and Photonics |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years of experience in high-speed digital design |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | RTL·IP 설계 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Digital-Design-Engineer---High-Speed-I-O-and-Photonics_JR2018150 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Digital-Design-Engineer---High-Speed-I-O-and-Photonics_JR2018150 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has continuously reinvented itself over two decades. Our invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing. NVIDIA is a “learning machine” that constantly evolves by adapting to new opportunities that are hard to solve, that only we can take on, and that matter to the world. This is our life’s work, to amplify human creativity and intelligence. Make the choice to join us today.

The mixed-signal high-speed I/O group delivers innovative PHY designs that power the most powerful AI systems in the world today. Our portfolio includes PHY IPs and Chips for both copper and fiber channels, supporting NVIDIA's high-performance interconnect protocols: NVLINK, Ethernet, and InfiniBand. We recently delivered the industry's first 200G MRM-based silicon photonics chip, revolutionizing high-performance networking and enabling the era of Co-Packaged Optics (CPO) for NVIDIA. We enable groundbreaking technology that continually pushes the limits of wireline communication!

**What You'll Be Doing:**

While engaged in frontend development, your responsibilities will include working on a wide range of high-speed, powerful DSPs, silicon photonics IPs, and chips. You will participate in chip-level features, programming model and application interface definitions. You will collaborate closely with analog designers and system architects to develop micro-architecture specifications, calibration and adaptation algorithms, which then will be translated into RTL and firmware designs. For backend design, you will define, build synthesis constraints and drive timing closure. Evaluating PPA trade-offs based on synthesis and P&R feedbacks is a critical step toward the most optimized product. For post-silicon, you will actively participate in silicon bring-up, build testing scripts for debugging, characterization, performance tuning, and production. You will also work with cross-functional teams to ensure successful production.

**What We Need to See:**

- B.S. or M.S. degree in Electrical Engineering or equivalent experience.
- 5+ years of experience in high-speed digital design, proficient with front-end design flow and tools.
- Deep understanding of Verilog or System Verilog, logic design concepts, and typical structures.
- Good understanding of design for test, timing constraints, and static timing analysis.
- Experience with industry verification methodologies, such as UVM.

**Ways to stand out from the crowd:**

- Knowledge of optical transceiver devices and integrated components such as modulators, detectors, and TIAs.
- Experience with SerDes architecture and building blocks such as CDR, DFE, CTLE, TXFIR.
- Experience with digital assist analog designs, such as calibrations.
- Familiarity with mixed-signal circuit design concepts and experience in behavior modeling of mixed-signal circuits. Knowledge of physical layer and communication protocols, such as Ethernet, InfiniBand, PCIe, and USB.
- Understanding of on-chip microcontrollers and standard peripherals, with exposure to hardware and firmware co-design.

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
138,750 USD – 266,500 USD for Level 3; and 172,500 USD – 325,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.133 PCIe IP Verification Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | PCIe IP Verification Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 2+ years of relevant experience |
| 고용형태 | Full time |
| 게시일 | 2026-10-23 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/PCIe-IP-Verification-Engineer_JR2019919-1 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/PCIe-IP-Verification-Engineer_JR2019919-1 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an elite Senior Verification Engineer to verify the design and implementation of the next generation of PCI Express controllers for the world’s leading GPUs and SOCs. This position offers the opportunity to have real impact in a dynamic, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence. We have crafted a team of outstanding people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform for the future of computing. At NVIDIA, our employees are passionate about parallel and visual computing. We're united in our quest to transform the way graphics are used to solve some of the most complex problems in computer science.

The GPU started out as an engine for simulating human imagination, conjuring up the amazing virtual worlds of video games and Hollywood films. Today, NVIDIA’s GPU simulates human intelligence, running deep learning algorithms and acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. NVIDIA is increasingly known as “the AI computing company.”

**What you’ll be doing:**

- Be responsible for verification of the ASIC design, architecture, golden models and micro-architecture of PCIE controllers at IP/sub-system levels using state-of-the-art verification methodologies such as UVM.
- Build reusable bus functional models, monitors, checkers and scoreboards following coverage driven verification methodology.
- Expected to understand the design specification and implementation, define the verification scope, develop test plans, tests, and the verification infrastructure and verify the correctness of the design.
- You will be collaborating with architects, designers, and pre and post silicon verification teams to accomplish your tasks.

**What we need to see:**

- B.Tech./ M.Tech or equivalent experience
- 2+ years of relevant experience
- Experience in verification at Unit/Sub-system/SOC level and expertise in Verilog and SystemVerilog
- Expertise in comprehensive verification of IP or interconnect protocols (e.g. PCI Express, USB, SATA)
- Experience in developing and working in functional coverage based constrained random verification environments
- Background in DV methodologies like UVM/VMM and exposure to industry standard verification tools for simulation and debug

**Ways to stand out from the crowd:**

- Excellent knowledge of PCIE protocol - Gen3 and above
- Good understanding of the system level architecture of PCIE/CXL-based designs
- Perl, Python or similar scripting and SW programming language experience
- Good debugging and analytical skills
- Good interpersonal skills & dream to work as a great teammate

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the most desirable employers in the world. We have some of the most brilliant and talented people in the world working for us. If you are creative, autonomous and love a challenge, we want to hear from you. We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, gender, sexual orientation, age, marital status, veteran status, or disability status.

##### LI-Hybrid

### 3.134 Senior Verification Engineer, PCIE

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Verification Engineer, PCIE |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 5+ years of relevant experience |
| 고용형태 | Full time |
| 게시일 | 2026-03-25 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR2015245 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR2015245 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an elite Senior Verification Engineer to verify the design and implementation of the next generation of PCI Express controllers for the world’s leading GPUs and SOCs. This position offers the opportunity to have real impact in a dynamic, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence. We have crafted a team of outstanding people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform for the future of computing. At NVIDIA, our employees are passionate about parallel and visual computing. We're united in our quest to transform the way graphics are used to solve some of the most complex problems in computer science.

The GPU started out as an engine for simulating human imagination, conjuring up the amazing virtual worlds of video games and Hollywood films. Today, NVIDIA’s GPU simulates human intelligence, running deep learning algorithms and acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. NVIDIA is increasingly known as “the AI computing company.”

**What you’ll be doing:**

- Be responsible for verification of the ASIC design, architecture, golden models and micro-architecture of PCIE controllers at IP/sub-system levels using state-of-the-art verification methodologies such as UVM.
- Build reusable bus functional models, monitors, checkers and scoreboards following coverage driven verification methodology.
- Expected to understand the design specification and implementation, define the verification scope, develop test plans, tests, and the verification infrastructure and verify the correctness of the design.
- You will be collaborating with architects, designers, and pre and post silicon verification teams to accomplish your tasks.

**What we need to see:**

- B.Tech./ M.Tech or equivalent experience
- 5+ years of relevant experience
- Experience in verification at Unit/Sub-system/SOC level and expertise in Verilog and SystemVerilog
- Expertise in comprehensive verification of IP or interconnect protocols (e.g. PCI Express, USB, SATA)
- Experience in developing and working in functional coverage based constrained random verification environments
- Background in DV methodologies like UVM/VMM and exposure to industry standard verification tools for simulation and debug

**Ways to stand out from the crowd:**

- Excellent knowledge of PCIE protocol - Gen3 and above
- Good understanding of the system level architecture of PCIE/CXL-based designs
- Perl, Python or similar scripting and SW programming language experience
- Good debugging and analytical skills
- Good interpersonal skills & dream to work as a great teammate

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the most desirable employers in the world. We have some of the most brilliant and talented people in the world working for us. If you are creative, autonomous and love a challenge, we want to hear from you. We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, gender, sexual orientation, age, marital status, veteran status, or disability status.

##### LI-Hybrid

### 3.135 Verification Engineer - PCIE

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Verification Engineer - PCIE |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 2+ years of relevant experience |
| 고용형태 | Full time |
| 게시일 | 2026-10-23 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---PCIE_JR2023400 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---PCIE_JR2023400 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an elite Verification Engineer to verify the design and implementation of the next generation of PCI Express controllers for the world’s leading GPUs and SOCs. This position offers the opportunity to have real impact in a dynamic, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence. We have crafted a team of outstanding people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform for the future of computing.

At NVIDIA, our employees are passionate about parallel and visual computing. We're united in our quest to transform the way graphics are used to solve some of the most complex problems in computer science. The GPU started out as an engine for simulating human imagination, conjuring up the amazing virtual worlds of video games and Hollywood films. Today, NVIDIA’s GPU simulates human intelligence, running deep learning algorithms and acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. NVIDIA is increasingly known as “the AI computing company.”

**What you’ll be doing:**

- Responsible for verification of the ASIC design, architecture, golden models and micro-architecture of PCIE controllers at IP/sub-system levels using state-of-the-art verification methodologies such as UVM.
- Build reusable bus functional models, monitors, checkers and scoreboards following coverage driven verification methodology.
- Expected to understand the design specification and implementation, define the verification scope, develop test plans, tests, and the verification infrastructure and verify the correctness of the design.
- You will be collaborating with architects, designers, and pre and post silicon verification teams to accomplish your tasks.

**What we need to see:**

- B.Tech./ M.Tech. with 2+ years of relevant experience
- Experience in verification at Unit/Sub-system/SOC level using Verilog and SystemVerilog
- Background with verification of IP or interconnect protocols (e.g. PCI Express, USB, SATA)
- Experience in developing and working in functional coverage based constrained random verification environments
- Experience in DV methodologies like UVM/VMM and exposure to industry standard verification tools for simulation and debug

**Ways to stand out from the crowd:**

- Excellent problem solving skills
- Knowledge of PCIE protocol - Gen3 and above
- Proficiency in Testbench development using SystemVerilog
- Perl, Python or similar scripting and SW programming language experience
- Good debugging and analytical skills

With competitive salaries and a generous benefits package, Nvidia is widely considered to be one of the most desirable employers in the world. We have some of the most brilliant and talented people in the world working for us. If you are creative, autonomous and love a challenge, we want to hear from you.

We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, gender, sexual orientation, age, marital status, veteran status, or disability status.

##### LI-Hybrid

### 3.136 Verification Engineer, PCIE

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Verification Engineer, PCIE |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | India, Bengaluru |
| 경력 요건 | 2+ years of relevant experience |
| 고용형태 | Full time |
| 게시일 | 2026-10-23 |
| 분야 분류 | 설계 검증(DV) |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer--PCIE_JR2018537 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer--PCIE_JR2018537 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking an elite Senior Verification Engineer to verify the design and implementation of the next generation of PCI Express controllers for the world’s leading GPUs and SOCs. This position offers the opportunity to have real impact in a dynamic, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence. We have crafted a team of outstanding people stretching around the globe, whose mission is to push the frontiers of what is possible today and define the platform for the future of computing. At NVIDIA, our employees are passionate about parallel and visual computing. We're united in our quest to transform the way graphics are used to solve some of the most complex problems in computer science.

The GPU started out as an engine for simulating human imagination, conjuring up the amazing virtual worlds of video games and Hollywood films. Today, NVIDIA’s GPU simulates human intelligence, running deep learning algorithms and acting as the brain of computers, robots, and self-driving cars that can perceive and understand the world. NVIDIA is increasingly known as “the AI computing company.”

**What you’ll be doing:**

- Be responsible for verification of the ASIC design, architecture, golden models and micro-architecture of PCIE controllers at IP/sub-system levels using state-of-the-art verification methodologies such as UVM.
- Build reusable bus functional models, monitors, checkers and scoreboards following coverage driven verification methodology.
- Expected to understand the design specification and implementation, define the verification scope, develop test plans, tests, and the verification infrastructure and verify the correctness of the design.
- You will be collaborating with architects, designers, and pre and post silicon verification teams to accomplish your tasks.

**What we need to see:**

- B.Tech./ M.Tech or equivalent experience
- 2+ years of relevant experience
- Experience in verification at Unit/Sub-system/SOC level and expertise in Verilog and SystemVerilog
- Expertise in comprehensive verification of IP or interconnect protocols (e.g. PCI Express, USB, SATA)
- Experience in developing and working in functional coverage based constrained random verification environments
- Background in DV methodologies like UVM/VMM and exposure to industry standard verification tools for simulation and debug

**Ways to stand out from the crowd:**

- Excellent knowledge of PCIE protocol - Gen3 and above
- Good understanding of the system level architecture of PCIE/CXL-based designs
- Perl, Python or similar scripting and SW programming language experience
- Good debugging and analytical skills
- Good interpersonal skills & dream to work as a great teammate

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the most desirable employers in the world. We have some of the most brilliant and talented people in the world working for us. If you are creative, autonomous and love a challenge, we want to hear from you. We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, gender, sexual orientation, age, marital status, veteran status, or disability status.

##### LI-Hybrid

### 3.137 Physical Design Power Integrity Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Physical Design Power Integrity Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Tel Aviv (+ Israel, Yokneam) |
| 경력 요건 | 3+ years of experience in power integrity engineering: Proven experience in po |
| 고용형태 | Full time |
| 게시일 | 2026-02-08 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Power-Integrity-Engineer_JR2012889 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Power-Integrity-Engineer_JR2012889 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

For over two decades, NVIDIA has consistently reinvented itself. Our creation of the GPU in 1999 not only fueled the rise of the PC gaming industry but also transformed modern computer graphics and revolutionized parallel computing. In recent years, our work in GPU deep learning has driven the advancement of modern AI, marking the beginning of a new era in computing. NVIDIA is a "learning machine" that continually adapts to challenging new opportunities—ones that only we can solve and that have a global impact. This is our mission: to enhance human creativity and intelligence.

We are currently seeking a Power Integrity Engineer. You will collaborate closely with our teams in the USA and India, drawing on extensive knowledge, technologies, and tools. As part of our team, you will contribute to the development of our Ethernet switch system product line, supporting the process from concept through design, implementation, verification, and release to customers. If you enjoy working with talented individuals to achieve ambitious goals, NVIDIA could be the ideal place for you. Our team is dynamic, working with cutting-edge and unique technology. If you’re someone who thrives on challenges, we invite you to join this diverse team and make a significant impact!

**What you'll be doing:**

- Ensuring robust power integrity in physical design to optimize power delivery
- Design and optimize physical design solutions for power integrity.
- Perform power integrity analysis and mitigation.
- Focal point for PI for partitions owners.
- Collaborate with hardware and design teams on power delivery strategies.
- Utilize tools and flow in advance technology to meet project development

**What we need to see:**

- B.Sc. or higher in Electrical Engineering or related field: Solid educational foundation in electrical engineering  principles, particularly in power integrity and physical design.
- 3+ years of experience in power integrity engineering: Proven experience in power integrity analysis, mitigation, and optimization, especially in the context of high-performance computing or networking hardware.
- Proficiency with industry-standard PI tools: Hands-on experience with tools such as Cadence, Ansys, or other EM simulation tools, including power delivery network (PDN) analysis and design.
- Ability to collaborate across teams: Strong communication and teamwork skills, with a track record of working closely with hardware and design teams to implement power delivery strategies.
- Adaptability and problem-solving skills: Ability to thrive in a dynamic, fast-paced environment where quick thinking and creative solutions are often required.

**Ways to stand out from the crowd:**

- Advanced degree (M.Sc./Ph.D.) in Electrical Engineering: Specialization in power integrity, signal integrity, or related fields, with a focus on cutting-edge research or projects.
- Programming skills: Proficiency in Python, tcl, or other relevant programming languages for automating analysis or enhancing tool capabilities.
- Innovative mindset: A demonstrated ability to push the boundaries of what’s possible in power integrity design, contributing to NVIDIA’s legacy of continuous innovation.

NVIDIA has some of the most forward-thinking people in the world working for us. Are you a creative and autonomous engineer who loves a challenge? Are you ready to become the engineer you always wanted to be? Come and be part of the best physical design team in the industry!

### 3.138 Senior Signal and Power Integrity Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Signal and Power Integrity Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 4 years of experience as a SI/PI engineer |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer_JR2023494 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer_JR2023494 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has continuously reinvented itself over two decades. Our invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing. NVIDIA is a “learning machine” that constantly evolves by adapting to new opportunities that are hard to solve, that only we can tackle, and that matter to the world. This is our life’s work, to amplify human imagination and intelligence. This is a dynamic team working with state of the art, unique technology. If you are someone that loves a challenge, come join this diverse team and help move the needle! This position offers the opportunity to have real impact in a multifaceted, technology-focused company impacting product lines ranging from consumer graphics to self-driving cars and the growing field of artificial intelligence.

**What you'll be doing:**

- Lead board/system SI design activities, PCB stack up design, material selection, design guide implementation, layout review, and post-layout analysis.
- System-level signal integrity simulation of PCIE, LPDDR/DDR/GDDR, MIPI, HDMI, USB and other interfaces.
- Analyze and optimize Power delivery network (PDN) on PCBs.
- Work closely with Package and PCB Design teams crafting solutions for system SI/PI performance.
- Work with Application Engineering supporting customer board designs.
- TDR & VNA measurement for PKG/PCB material characterization and model correlation

**What we need to see:**

- BS/MS in Electrical Engineering (or equivalent experience) with minimum 4 years of experience as a SI/PI engineer
- Good understanding of electromagnetics, channel components and transmission line theory
- Experience with design and implementation of one or more high speed electrical interfaces, such as PCIE, LPDDR/DDR/GDDR, MIPI, HDMI, USB etc.
- Hands on experience with HFSS, Sigrity, Hspice or similar industry standard simulation tools
- Experienced with Cadence Allegro PCB designer and Constraints Manager and or other PCB stack up designer tools.
- Understanding of impacts of high-volume PCB manufacturing on channel signal integrity

**Ways to stand out from the crowd:**

- Expertise in one or more of the high-speed interface SI/PI designs on any industry standard system platforms.
- Exposure to package design, interface timing budgets and system modeling
- Familiarity with high-speed transmitter, receiver design and various equalization schemes
- Familiarity with various signaling schemes like NRZ, PAM4 is a plus.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
138,750 USD – 266,500 USD for Level 3; and 172,500 USD – 325,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.139 Senior Signal and Power Integrity Engineer - Hardware

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Signal and Power Integrity Engineer - Hardware |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 3+ years of industry experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | DFT·PD·아날로그/PHY |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer---Hardware_JR2027748 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer---Hardware_JR2027748 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are now looking for a Senior Signal & Power Integrity Engineer!

NVIDIA has continuously reinvented itself over two decades. Our invention of the GPU in 1999 sparked the growth of the PC gaming market, redefined modern computer graphics, and revolutionized parallel computing. More recently, GPU deep learning ignited modern AI — the next era of computing. NVIDIA is a “learning machine” that constantly evolves by adapting to new opportunities that are hard to solve, that only we can tackle, and that matter to the world. This is our life’s work, to amplify human imagination and intelligence. This is a dynamic team working with state of the art, unique technology. If you are someone that loves a challenge, come join this diverse team and help move the needle!

**What you'll be doing:**

- Work on crafting creative Signal Integrity solutions to complex system design problems
- System-level signal integrity simulations of high-speed NVlinks 200Gbs+, USB-4, PCIe5, GDDR6, LP5X
- Modeling of vias, connectors, sockets and various system components in 3D EM tools.
- Design and optimize Power Delivery Network (PDN) across packages and PCBs.
- Constant improvements of SI/PI models through lab measurements
- Simulation automation, data gathering, analysis and visualization using JMP, MATLAB or similar tools.
- Opportunity to work in dynamic cross-functional role to optimize package, PCB, ASIC, mixed signal circuit

**What we need to see:**

- BS/MS-Electrical Engineering or equivalent experience.
- 3+ years of industry experience.
- SI/PI work on one or more signaling standards like PCI express, USB, SATA, HDMI, HBM, DDR5, GDDR6, LPDDR5X
- Hands on use of 3-D modeling tools like ANSYS HFSS/Q3D and 2.5-D with ANSYS SIWAVE or similar.
- Experience with PDN evaluation using layout extraction tools for packages and PCBs and spice-based time domain simulations.
- Background with a system level timing or loss budget including silicon, package and board impairments.
- Familiarity  with use of VNA, TDR, DSO, ParBERT and use of applications like JMP, Matlab will be a plus

**Ways to stand out from the crowd:**

- Expertise in one or more of the high speed interface SI/PI design on any industry standard system platforms.
- Experience with lab measurements, debugging, SI lab correlation using oscilloscope/ spectrum analyzer/ VNA.
- Knowledge of circuit design, board/pkg component design,  link architecture, timing budget methodologies

##### LI-Hybrid

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
138,750 USD – 266,500 USD for Level 3; and 172,500 USD – 325,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.140 Hardware Systems Application Engineer - CSP

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Hardware Systems Application Engineer - CSP |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 5+ years of proven experience in system-level design and integration of server |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Systems-Application-Engineer---CSP_JR2013593 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Systems-Application-Engineer---CSP_JR2013593 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is seeking capable customer-facing hardware engineers to work directly with Cloud Scale Providers (CSP’s) deploying next generation AI-centric Data Centers. The HW Systems Engineer is front-and-center in deploying next generation NVIDIA MGX platforms, such as Grace-Blackwell and Vera Rubin NVL72 racks, at our largest customers.

As AI continues to evolve into the era of reasoning, Data Centers focused solely on AI, known as AI Factories, are vital to scale compute and networking infrastructure needed for agentic AI processing. The CSP HW Systems Engineer is the central point of contact for the team of Applications Engineers deploying these AI Factories. The ideal candidate is proactive, customer friendly, and able to lead large cross-functional teams to debug highly complex problems. The CSP Systems Engineering team is deploying the latest generation racks, so close collaboration with architecture and NPI engineering teams is required.

**What** **you’ll** **be doing:**

- Collaborate with major cloud service providers (CSP), their OEM/ODM’s, and internal teams to help deploy the latest NVIDIA Vera-Rubin AI rack’s
- Work with other domain expert teams at NVIDIA to ensure customer solutions are optimized for the highest performance servers in the world
- Solve deep server system technical issues at the hardware, software and application level, ensuring customer success and time to market
- Act as the central point of contact between CSP customers and NVIDIA architecture teams to develop future GPU-accelerated data center architectures and roadmaps
- Excellent verbal, written communication, and technical presentation skills in English.
- Up to 30% travel expected

**What we need to see:**

- Bachelor's or Master's degree in Computer Engineering, Electrical Engineering, or a related field (or equivalent experience).
- 5+ years of proven experience in system-level design and integration of server products from concept to deployment.
- Solid understanding of x86 server architecture, PCIe, DDR, Infiniband and high-speed interconnects
- Basic understanding of BMC (Baseboard Management Controller) architecture, I2C (SMBus), power management and system telemetry controls
- Familiarity with Linux OS and command line experience
- Knowledge of the latest PCIe Gen5 and Gen6 technical interface challenges
- Strong problem-solving and analytical skills as well as excellent communication and teamwork skills
- Strong analytical, problem-solving, time-management, and organizational skills, with the ability to manage multiple complex initiatives in dynamic environments.

**Ways to stand out from the crowd:**

- Self-motivated and eager to learn.
- Can work under high pressure and dynamic environments.
- In-depth understanding of CPU, GPU, Networking and architectural tradeoffs is a plus!
- A desire to understand technology deeply.
- Can communicate and explain clearly information relevant to your audience.

NVIDIA offers highly competitive salaries and a comprehensive benefits package. We have some of the most brilliant and talented people in the world working for us and, due to unprecedented growth, our world-class engineering teams are growing fast. If you're a creative and autonomous engineer with real passion for technology, we want to hear from you.

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
138,750 USD – 266,500 USD for Level 3; and 172,500 USD – 325,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.141 Senior Board Design Engineer, Electro Optical

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Board Design Engineer, Electro Optical |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam |
| 경력 요건 | 10+ years experience with electro-optical and High-Speed Board Design |
| 고용형태 | Full time |
| 게시일 | 2026-11-18 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Board-Design-Engineer--Electro-Optical_JR2022715 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Board-Design-Engineer--Electro-Optical_JR2022715 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

The company's Advanced Research (ARG) team in Yokneam is looking for a Senior Electro-Optical / Board Design Engineer for research and development. The ARG group is doing research and development of next-generation electro-optical devices and EO sub-systems for high-speed communication. Our solutions include laser diodes, photo-diodes, modulators, and electronics for use in optoelectronics. The selected candidate would work as part of a multi-disciplinary team, composed of engineers and researchers, supporting the development of future components and systems, for current and next generations.

**What you’ll be doing:**

- Take part in research and development of next-generation electro-optical devices and EO sub-systems for high-speed communication.
- The candidates tasks will include electrical specification of EO sub-systems and evaluation boards, schematic design, component selection and characterization, layout considerations and implementation, Fabrication and Assembly guidance.
- Hands-on development and testing within Data Center interconnect lab environment.

**What we need to See:**

- B.Sc./M.S.c.in Electrical Engineering or Practical Engineer certificate or equivalent experience.
- 10+ years experience with electro-optical and High-Speed Board Design.
- Strong background in high-frequency and broadband (>20GHz) design.
- Strong system-level understanding.
- Background in thermal and mechanical design considerations.
- Good SI/PI understanding in perspective of multi-layer PCB design.
- Experience in electro-optical and High-Speed lab environment – High-end measurements.
- Knowledge of electro-optical components: Drivers, CDR, Gearbox, DSP, Lasers, Detectors, Amplifiers…etc.
- Strong abilities to work as part of a team. Highly motivated.

**Ways to stand out from the crowd:**

- Design and knowledge with Data-Center environment [Switches/CPU/DPU/GPU]
- Experience in layout extraction and board-level simulation.
- Knowledge with board-design tools (Cadence environment).
- Familiar with NRZ/PAM-4 signaling schemes as well as familiar with various communication protocols: SPI, I2C, SerDes, PCIe, Ethernet.
- Previous experience as a technician\Practical Engineer at IDF technology units.

### 3.142 Senior Board Test Engineer

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Board Test Engineer |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Taiwan, Taipei |
| 경력 요건 | 5+ years of experience with post-silicon validation experience in Board or Sys |
| 고용형태 | Full time |
| 게시일 | 2026-07-01 |
| 분야 분류 | 보드·서버 HW·SI/PI |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Board-Test-Engineer_JR2017923 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Board-Test-Engineer_JR2017923 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

We are looking to hire a Senior Board Test Engineer who will work in the Test Solutions Group at NVIDIA developing manufacturing GPU/CPU test solutions for Data Center products. Through HW and SW expertise, you will explore significant areas of test coverage and test automation to find the right solutions.

NVIDIA is the leader in groundbreaking developments in Artificial Intelligence, High-Performance Computing and Visualization. The GPU, our invention, serves as the visual cortex of modern computers and is at the heart of our products and services. Our work opens new universes to explore, enables amazing creativity and discovery, and powers what were once science fiction inventions from artificial intelligence to autonomous cars. NVIDIA is looking for extraordinary people like you to help us accelerate the next wave of artificial intelligence. Make the choice to join our growing team today!

**What you will be doing:**

- Define manufacturing test solutions that translate into methodologies and processes applicable across Board and System product segments.
- Develop test strategies for new product features including identification, specification, design and qualification of test fixtures, test equipment and diagnostic software.
- Support the development of test content and solutions in Python.
- Collaborate with different teams to develop GPU and CPU testing coverage, including HW Design, Quality, Software Development
- Investigate and introduce new manufacturing test technology and methodology to improve production efficiency.
- Contribute to our automated Diag generation and validation infrastructure.
- Review and provide feedback for DFT in the early design stages.
- Debug complex hardware and software issues at our manufacturing locations in the US, Mexico and Taiwan

**What we need to see:**

- Bachelor's or Master's degree in Electrical Engineering, Computer Engineering or a related field
- 5+ years of experience with post-silicon validation experience in Board or System products.
- Experience working with manufacturing test programs at platform level.
- Background with Python programming and bash scripting.
- Experience working with different board or system level products.
- Solid Knowledge of IPMI, PCIE, BMC, and Thermal Solutions.
- Excellent problem-solving skills, attention to detail, and effective communication skills.

With competitive salaries and a generous benefits package, NVIDIA is widely considered to be one of the most desirable employers in the world. We have some of the most brilliant and talented people in the world working for us. If you are creative, autonomous and love a challenge, we want to hear from you. We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, gender, sexual orientation, age, marital status, veteran status, or disability status.

### 3.143 Director, Software Engineering - Nvlink and Infinband

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Director, Software Engineering - Nvlink and Infinband |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam |
| 경력 요건 | 15+ years of overall experience |
| 고용형태 | Full time |
| 게시일 | 2026-10-27 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Director--Software-Engineering---Nvlink-and-Infinband_JR2028590 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Director--Software-Engineering---Nvlink-and-Infinband_JR2028590 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for an excellent Software Director for the Switch Nvlink and Infinband SW Group. You will join the NVIDIA switch verification team and take our product to the next level, working closely with HW, FW, and verification teams and gain a deep understanding of NVIDIA’s products and technologies. NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us and, due to unprecedented growth, our exclusive engineering teams are rapidly growing. If you're a creative and autonomous engineer with a real passion for technology, we want to hear from you.

**What you'll be doing:**

- Be responsible for the verification and quality of features in switch OS, switch BMC and BSP Code
- Define, develop and design process, manage  teams of junior and experience  SW engineers.
- Work with a continuous integration system, regression tools A.I development systems
- Be responsible for NVIDIA IB and Nvlink switch product work closely with the testing team, support team and customers.
- Innovate! Bring NVIDIA's Switching products to shine in customer's view.

**What we need to see:**

- B.Sc. in SW / Computer / Electrical / Communication Engineering, or equivalent experience.
- 15+ years of overall experience.
- 7+ years of experience in managing medium teams (20 to 30 pepole) as second level manager or above
- Hands-on experience in Python development.
- Knowledge in Software / BSP verification.
- Creative, motivated, and value-driven person.

**Ways to stand out from the crowd:**

- Experience with appliance  systems, both in HW/SW.
- Background with Networking applications and protocols.
- Experience in verification and automation development.
- Experience in leading SW development teams.
- Ability to be hands-on and teach others on how to develop embedded SW.

### 3.144 Manager, Linux GPU System Software Engineering

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Manager, Linux GPU System Software Engineering |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 3+ years of meaningful software engineering management experience leading larg |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Linux-GPU-System-Software-Engineering_JR2028173 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Linux-GPU-System-Software-Engineering_JR2028173 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world. NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking people on the planet working for us.

Would you like to contribute to pioneering Linux device driver software used in our GPUs? If you're creative and autonomous, we would love to hear from you!

**What you’ll be doing:**

- Lead a team which designs, develops, optimizes and validates features and/or bug fixes for our Linux GPU Device drivers collaborating with fellow software engineers.
- Interact with internal and external partners to understand their use cases and requirements.
- Collaborate with engineering teams, program and product management, and partners to define the product roadmap.
- Continuously review and identify improvement opportunities in established processes, infrastructure, and practices to ensure the teams are executing in the most efficient and transparent manner.

**What we need to see:**

- BS or MS degree or equivalent experience in Computer Engineering, Computer Science, or related degree.
- Experience with Linux kernel / user mode device driver system software
- 8+ overall years industry experience and 3+ years of meaningful software engineering management experience leading large complex system software projects keeping functionality, security, performance and stability in mind.
- Strong understanding of computer system architecture, operating systems principles (aka systems software fundamentals), HW-SW interactions and performance analysis/optimizations.
- Excellent C/C++ programming and debugging skills in Linux.
- Experience balancing multiple projects with competing priorities.
- Flexibility to work and communicate effectively across different teams and time zones.
- Background and strength with complex system-level software debugging across functionality, performance, security, scalability issues

**Ways to stand out from the crowd:**

- Linux core/display kernel and user mode device driver experience
- Linux graphics experience with Vulkan/OpenGL etc. software stacks
- Open source contributions to the Linux kernel and/or other large software projects
- Proven experience working breadth-first in the design and development of large, cross-functional systems software
- Deep technical knowledge of system software, kernels, embedded systems

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 232,500 USD – 442,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.145 Manager, Software Verification

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Manager, Software Verification |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | Israel, Yokneam |
| 경력 요건 | 2+ years as a team lead |
| 고용형태 | Full time |
| 게시일 | 2026-11-11 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Software-Verification_JR2029804 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Software-Verification_JR2029804 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for a technical team lead to run a small, high-impact team of software verification engineers. The team owns functional and performance verification of high-profile features in the DOCA SDK. These features let GPUs and SmartNICs move data over the network directly, with no host CPU involved. They power AI, cloud and accelerated-computing data centers on BlueField DPUs and ConnectX SuperNICs.

This is a technical leadership role. You will define the verification strategy and take technical ownership of your feature areas, including design reviews, root-cause analysis of complex failures, and technical discussions with architects and SDK developers. You will combine strong engineering judgment with the ability to develop and guide a high-performing team.

**Why you’ll be doing:**

- Lead, mentor and grow a small team of verification engineers, and take hands-on technical ownership of the team's feature areas.
- Define test plans and verification strategy for new features from the design stage. Cover API contracts, capability discovery, negative and boundary paths, resource lifecycle and clean teardown.
- Drive functional verification (C/C++ and CUDA test suites, integration and system tests) for GPU-initiated networking, RDMA-style data movement and high-rate Ethernet packet paths.
- Drive performance verification: bandwidth, latency, scaling and regression tracking. Build repeatable benchmarks and interpret the results.
- Debug across the full stack (GPU, NIC, host, DPU, drivers and firmware).
- Lead technical discussions with SDK developers, architects and product management. Push back on design and testability and sign off on release readiness.
- leverage AI tools in verification process to speed up test development and failure triage.

**What we need to see:**

- BS in EE, CS, CE or equivalent experience, with and strong C/C++ and Linux. Experience writing production-quality test code is a must.
- 8+ overall years in software development or verification and 2+ years as a team lead, tech lead or manager of engineers, while staying technically hands-on
- Hands-on networking experience in RDMA / InfiniBand / RoCE (queue pairs, completion queues, memory registration) or in the Ethernet datapath (RX/TX queues, offloads, DPDK or similar).
- Experience with verification methodology and performance testing .
- Strong debugging and communication skills.

**Ways to stand out from the crowd:**

- GPU and CUDA experience: writing or debugging CUDA kernels, persistent kernels and CPU-GPU synchronization, GPUDirect RDMA, and GPU-initiated communication.
- System-level performance tuning: NUMA, PCIe topology, hugepages, IOMMU/ACS and NIC tuning, and their effect on GPU-to-NIC data paths.
- Familiarity with the NVIDIA stack: DOCA SDK, BlueField DPUs, ConnectX NICs, rdma-core/ibverbs, DPDK, or packet steering and offload frameworks.
- Experience with firmware, driver or hardware-adjacent verification.
- Experience with Git/Gerrit, Jenkins and CI at scale, and with AI-assisted development and test generation.

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. Are you a creative and autonomous engineer who loves a challenge? Come join our FW Verification team and help us build future interconnect architectures that will continue to drive us forward in the fields of High-Performance Computing, Graphics, AI and Networking.​​

We are an equal opportunity employer and value diversity at our company. We do not discriminate on the basis of race, religion, color, national origin, gender, sexual orientation, age, marital status, veteran status, or disability status. We will ensure that individuals with disabilities are provided reasonable accommodation to participate in the job application or interview process, to perform essential job functions, and to receive other benefits and privileges of employment. Please contact us to request accommodation.

### 3.146 Manager, Systems Software Engineering - GPU

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Manager, Systems Software Engineering - GPU |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CA, Remote) |
| 경력 요건 | at least 3+ years of management experience |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Systems-Software-Engineering---GPU_JR2028913 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Systems-Software-Engineering---GPU_JR2028913 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people. Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in an inclusive, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

This role is pivotal. You will manage the team responsible for maintaining the reliability, robustness, and pre-silicon readiness of GSP firmware. You will ensure flawless execution across our product lines. If you thrive in a dynamic environment and have a passion for modern technology, this is the opportunity for you!

**What you'll be doing:**

- Lead, mentor, and develop a multidisciplinary engineering team that owns GSP firmware stability, field debuggability, and resiliency, along with pre-silicon readiness for upcoming chips, from roadmap and architecture through development and validation.
- Own release execution for GSP firmware across concurrent release trains, dedication tracking, blocker burndown, and go/no-go readiness.
- Partner with the technical leads and architects, who own technical direction while you own team, execution, and delivery.
- Drive measurable improvement in test coverage and stability metrics, reported monthly.
- Coordinate architectural alignment, project scoping, prioritization, and execution accountability, ensuring that all projects are delivered on time, within scope, and to the highest quality standards.
- Champion the delivery of robust, high-quality GPU driver software by establishing thorough validation protocols, monitoring key performance indicators, and proactively addressing technical challenges.

**What we need to see:**

- Bachelors or master’s degree in Computer Science/ Electrical / Electronic engineering or related field (or equivalent experience)
- 6+ overall years of proven experience in related areas with at least 3+ years of management experience
- Strong systems-software background – hands-on C programming, debugging skills, kernel, driver, firmware, or embedded.
- Demonstrated ownership of release processes and quality metrics in a shipping product.
- Experience managing incident and critical issue response with customer exposure.

**Ways to stand out from the crowd:**

- Proven expertise in GPU driver development and validation.
- Experience leading distributed engineering teams across multiple time zones and regions.
- Outstanding leadership skills with a history of successfully implementing complex engineering projects.
- Collaboration and communication skills, able to effectively partner with collaborators at all levels.
- Experience bringing up software on pre-silicon platforms such as simulation or emulation.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
187,500 USD – 364,000 USD for Level 2; and 232,500 USD – 442,000 USD for Level 3.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.147 Senior Manager, GPU Compute System Software

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Manager, GPU Compute System Software |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, TX, Austin) |
| 경력 요건 | 5+ years managing engineering teams |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--GPU-Compute-System-Software_JR2030180 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--GPU-Compute-System-Software_JR2030180 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is looking for an engineering leader to shape the system software behind GPU-accelerated computing. Your team will develop Linux driver capabilities that connect CUDA applications to NVIDIA hardware, including GPU resource management, memory management, and synchronization.

You will guide technical direction, develop engineering talent, and lead software delivery on Linux. Working with teams across CUDA, Unified Memory, operating systems, firmware, and hardware architecture, you will help turn new computing capabilities into reliable software for customers.

**What You Will Be Doing:**

- Lead a team building Linux GPU compute drivers and foundational resource-management capabilities.
- Establish engineering priorities and development plans that balance product commitments with longer-term architectural improvements.
- Collaborate across software and hardware teams to define interfaces, resolve dependencies, and deliver capabilities across the compute stack.
- Guide software support for new GPU generations and host platforms through development, hardware bring-up, validation, and release.
- Drive improvements in memory management, synchronization, performance, scalability, and reliability.
- Help engineers investigate complex failures that span applications, drivers, the Linux kernel, firmware, and hardware.
- Set expectations for software design, testing, security, and maintainability, and measure progress against those expectations.
- Work with quality assurance, program management, and customer engineering teams to resolve deployment issues and meet release commitments.
- Hire and develop engineers and technical leaders, providing clear responsibilities, actionable feedback, and opportunities for growth.
- Improve engineering effectiveness through better tools, automation, and thoughtful adoption of AI-assisted development.

**What We Need To See:**

- A degree in Computer Science, Computer Engineering, Electrical Engineering, or equivalent experience.
- 12+ overall years of relevant systems-software engineering experience, including 5+ years managing engineering teams.
- Strong experience developing Linux systems software, with expertise in kernel internals or device drivers.
- Strong C/C++ skills and the technical depth to evaluate designs and guide debugging in a large codebase.
- A solid foundation in computer architecture, virtual memory, concurrency, synchronization, and hardware/software interactions.
- A record of leading teams through the development and delivery of production systems software.
- Experience setting technical priorities, planning engineering capacity, and coordinating work across organizational boundaries.
- Clear communication of architectural decisions, execution risks, and engineering tradeoffs to varied audiences.
- Demonstrated success hiring, coaching, and developing engineers and technical leaders.

**Ways To Stand Out From The Crowd**

- GPU drivers, CUDA, Unified Memory, or other accelerator software, including memory-management technologies such as CPU/GPU address translation, DMA, IOMMUs, and heterogeneous memory
- Integrating device drivers with the broader Linux ecosystem, including collaboration with kernel maintainers and distribution partners
- Pre-silicon development, hardware bring-up, or enablement of new processor architectures
- Performance analysis and optimization for AI, scientific computing, and other demanding compute workloads, with development across multiple CPU architectures such as x86-64, Arm64, or RISC-V

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 262,500 USD – 507,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.148 Senior Manager, Storage Engineering

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Manager, Storage Engineering |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 12+ years of overall experience in large-scale storage architecture |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Engineering_JR2024280 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Engineering_JR2024280 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA is the world leader in accelerated computing, inventing the GPU and pioneering the technologies that power modern AI, data science, autonomous vehicles, robotics, and high-performance computing. From the chips that run the world's fastest supercomputers to the software platforms that accelerate breakthroughs in science and industry, NVIDIA sits at the center of the most transformative technology shift of our time.

NVIDIA's IT Storage Engineering team architects, designs, deploys, and manages petabyte-scale storage infrastructure that serves as the foundation for some of the most demanding workloads in the industry. Our team is a critical enabler across a broad set of internal organizations — Hardware Engineering & Chip Design, Software Engineering, Manufacturing, AI/ML Research, and IT Operations — delivering reliable, high-performance storage solutions that keep NVIDIA's innovation engine running at full speed. As the Storage Deployment Manager, you will lead a team of storage engineers and collaborate across NVIDIA's global IT organization to ensure that our storage infrastructure scales with the company's relentless pace of innovation. You will own the full deployment lifecycle — from capacity planning and hardware procurement through rack-and-stack, configuration, integration, and ongoing operational health — across on-premises data centers and cloud service providers (CSPs).

**What You’ll Be Doing:**

- Lead petabyte-scale storage deployments across NVIDIA's on-premises data centers and major CSPs (AWS, Azure, GCP), owning the end-to-end lifecycle from design and procurement through physical installation, configuration, and production hand-off.
- Engineer and maintain automation pipelines that integrate deployed storage systems with interdependent tooling — including CMDB (asset tracking and dependency mapping), configuration management platforms, and observability stacks, ensuring a single source of truth across the entire storage fleet.
- Define and drive continuous improvement initiatives focused on data center efficiency: optimizing DC power consumption (PUE impact, drive density, power shelf utilization) and minimizing rack space footprint through high-density hardware selection and intelligent workload placement strategies.
- Develop and maintain self-service tools and dashboards that enable internal customers (EDA, Manufacturing, Software Engineering teams) to track real-time storage capacity availability, consumption trends, and projected growth, reducing friction and improving planning accuracy.
- Coordinate and partner with partner infrastructure teams — networking, compute, cloud, and Data center to present a unified capacity view, resolve cross-domain bottlenecks, and contribute to NVIDIA's holistic infrastructure capacity planning process.
- Manage vendor relationships and lead hardware refresh and EOL planning cycles across the storage portfolio, balancing performance requirements, cost efficiency, and supply chain constraints.
- Recruit, mentor, and grow a team of storage deployment engineers; establish engineering standards, runbooks, and on-call practices to ensure a high operational bar.
- Partner with architecture and security teams to evaluate new storage technologies, drive POCs, and translate findings into production-ready deployment standards.
- Own and engineer the full hardware and data lifecycle — from procurement, rack integration, and initial provisioning through capacity expansion, decommissioning, and secure data destruction — ensuring compliance, auditability, and zero unplanned data loss at every stage.
- Define and govern data lifecycle management policies in close collaboration with key stakeholders across Chip Design and Software Engineering teams, aligning retention, tiering, archival, and deletion standards to business workflows, improving overall storage efficiency, and reducing cost by eliminating stale or redundant data across the fleet.

**What We Need to See:**

- BS or MS in Computer Science, Storage Systems, or a related technical field, or equivalent experience.
- 12+ years of overall experience in large-scale storage architecture, operations, production engineering, or infrastructure. 6+ years of people management or technical leadership experience with storage, infrastructure, or site reliability teams.
- Deep, protocol-level knowledge of enterprise storage systems spanning block (/NVMe-oF), file (NFS, SMB/CIFS), object (S3-compatible), and high-performance parallel file systems (GPFS/IBM Spectrum Scale, Lustre).
- Hands-on experience deploying and operating solutions from multiple major storage vendors, including NetApp (ONTAP, StorageGRID), Pure Storage (FlashArray, FlashBlade), Cloudian HyperStore, and DDN (EXAScaler, A³I).
- Solid understanding of storage hardware internals — drive types and endurance profiles (NVMe, SAS, SATA, QLC/TLC/MLC NAND), controller architectures, shelf and enclosure design, cabling standards, and failure domain planning.
- Working knowledge of bare-metal server hardware (rack units, HBA/NIC selection, BMC/iDRAC/iLO, firmware management) and data center network hardware relevant to storage connectivity (ToR switches, fiber and copper interconnects, SFP/QSFP optics).
- In-depth expertise in observability tooling: building and maintaining Prometheus exporters, Grafana dashboards, and alerting rulesets for storage fleet health, performance SLOs, and capacity burn-rate tracking.
- Strong configuration management skills using Ansible (playbook authoring, role design, inventory management, Ansible Tower/AAP) for automated provisioning and day-2 operations of storage systems at scale.
- Scripting and automation proficiency in Python and/or Bash; experience integrating with REST APIs to drive CMDB updates, provisioning workflows, and reporting pipelines
- Proven track record of managing large-scale, multi-vendor storage environments (100 PB+) in a fast-paced, high-availability production setting.

**Ways to Stand Out from the Crowd:**

- Deep knowledge of Kubernetes storage integrations — CSI driver operations, persistent volume lifecycle management, StorageClass design for stateful workloads, and experience running storage-intensive workloads on K8s at scale.
- HPC systems expertise: experience deploying and tuning storage for HPC clusters, including parallel file system performance optimization (stripe tuning, client-side caching, OST/MDT balancing) and co-designing storage architectures with HPC compute and fabric teams.
- Familiarity with modern storage technologies (NVMe, RDMA, DPUs) and their impact on system performance, including kernel-level concepts around I/O subsystems and volumes
- Familiarity with HPC job schedulers such as IBM LSF or Slurm — understanding how job scheduling behavior (burst patterns, checkpoint I/O, scratch-space usage) drives storage design decisions, and experience implementing storage-aware scheduling policies.
- Experience building or scaling storage for AI/ML or HPC workloads, including hybrid or multi cloud setups (for example AWS S3, Azure Blob, or Google Cloud Storage), as well as on-prem infrastructure

NVIDIA is widely considered to be one of the technology world’s most desirable employers. We have some of the most forward-thinking and hardworking people in the world working for us. If you're creative and autonomous, we want to hear from you!

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 232,500 USD – 455,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.149 Senior Manager, Storage Production Engineering

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Senior Manager, Storage Production Engineering |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara (+ US, CA, Remote) |
| 경력 요건 | 6+ years of people management or technical leadership experience with storage |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Production-Engineering_JR2021663 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Storage-Production-Engineering_JR2021663 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

Today, we’re harnessing the boundless possibilities of AI to build the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be surrounded by a diverse, encouraging atmosphere in which all individuals are motivated to perform at their highest level. Join our team and discover how you can build a lasting impact on the world.

At NVIDIA, our storage platforms support some of the most advanced AI and high performance computing work in the world. In this role, you will lead the team that keeps these systems fast, reliable, and ready to scale. You will work closely with engineering and AI teams, help shape how data moves through our platforms, and guide decisions on new storage technologies. This is a chance to grow people, improve systems, and see your work have clear impact.

**What you’ll be doing:**

- Leading and coaching a team of Storage Production Engineers, creating a collaborative, inclusive, and learning focused environment.
- Designing, deploying, and improving large scale storage systems, including distributed storage, parallel file systems, and object storage.
- Using automation, monitoring, and analytics to make storage services more reliable, efficient, and easier to operate.
- Owning capacity planning, data lifecycle management, cost awareness, and high availability and disaster recovery plans for storage.
- Evaluating and adopting modern storage approaches such as NVMe over Fabrics, RDMA, high speed interconnects, and cloud based storage.
- Guiding incident response and root cause analysis for storage issues, and putting in place changes that prevent repeat problems.
- Partnering with engineering, DevOps, and AI/ML teams to improve data pipelines, access patterns, and workflow performance.

**What we need to see:**

- BS or MS in Computer Science, Storage Systems, or a related technical field, or equivalent experience.
- 12+ overall years of experience in large scale storage architecture, operations, production engineering, or infrastructure.
- 6+ years of people management or technical leadership experience with storage, infrastructure, or site reliability teams.
- Direct experience managing infrastructure operations including on-call rotations, incident response, ongoing maintenance, troubleshooting, and optimization of production systems, managing SLOs and operational KPIs
- Hands on experience with parallel file systems (such as Lustre or GPFS), distributed storage (such as Ceph or MinIO), and enterprise object or NAS platforms (such as S3 compatible systems, NetApp, or Pure Storage).
- Strong knowledge of block, file, and object storage, including how to tune performance, protect data, and design for high availability.
- Experience with storage networking and protocols like NFS, SMB, iSCSI, Fibre Channel, RDMA, and NVMe-oF.
- Practical experience with automation and infrastructure as code using tools such as Terraform, Ansible, or Puppet.
- Strong knowledge of monitoring and observability tools (for example Prometheus, InfluxDB, or Elastic stack), logging, and alerting used to operate and improve storage systems.

**Ways to stand out from the crowd:**

- Experience managing and scaling SRE/Production Engineering teams in large scale, mission critical environments with focus on operational excellence, service availability, and performance
- A track record of improving reliability, simplicity, and day to day operations for large, business critical storage systems.
- Experience building or scaling storage for AI/ML or HPC workloads, including hybrid or multi cloud setups (for example AWS S3, Azure Blob, or Google Cloud Storage), as well as on-prem infrastructure
- Experience with software defined storage, cloud native storage, and Kubernetes based storage orchestration.
- A visible passion for mentoring, career development, and building a supportive, high performing team culture.

NVIDIA offers a comprehensive benefits package designed to support your physical, mental, and financial well‑being. This may include medical, dental, and vision coverage, mental health resources, retirement and 401(k) plans, an employee stock purchase plan, paid time off and holidays, family and caregiving leave, and a range of wellness and development programs. Specific benefits vary by location, but all are built to help you do your life’s work and grow your career at NVIDIA.

##### LI-Remote

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary range for this position is 285,000 USD – 546,000 USD.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

### 3.150 Systems Software Manager, Display Driver

| 항목 | 내용 |
|---|---|
| 회사 | NVIDIA |
| 포지션명 | Systems Software Manager, Display Driver |
| 팀/조직 | 공고에 별도 표기 없음 |
| 근무지 | US, CA, Santa Clara |
| 경력 요건 | 6+ years of experience in developing system software or equivalent |
| 고용형태 | Full time |
| 게시일 | 2026-11-25 |
| 분야 분류 | 엔지니어링 매니저 |
| 관심 분야 매칭 | **S** — 제목에 커널/PCIe/NVMe/가상화/부트/스토리지 축 포함 |
| 공고 URL | https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Software-Manager--Display-Driver_JR2024205 |
| API/원본 URL | https://nvidia.wd5.myworkdayjobs.com/wday/cxs/nvidia/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Software-Manager--Display-Driver_JR2024205 |
| 확인 날짜 | 2026-12-13 |

#### JD 원문

NVIDIA has been transforming computer graphics, PC gaming, and accelerated computing for more than 25 years. It’s a unique legacy of innovation that’s fueled by great technology—and amazing people.

Today, we’re tapping into the unlimited potential of AI to define the next era of computing. An era in which our GPU acts as the brains of computers, robots, and self-driving cars that can understand the world. Doing what’s never been done before takes vision, innovation, and the world’s best talent. As an NVIDIAN, you’ll be immersed in a diverse, supportive environment where everyone is inspired to do their best work. Come join the team and see how you can make a lasting impact on the world.

We are looking for a software engineering manager for our Windows display driver team. NVIDIA GPUs render breathtaking images, but that wouldn’t matter if no one could see them!

The team is responsible for the getting those images onto a wide range of screens, from gaming monitors to laptop displays, to TVs and medical displays, serving both consumer and professional markets. We encompass a wide variety of standards and technologies, such as DP, HDMI, HDR, virtual reality and variable refresh rate, all while ensuring interoperability with the OS and a multitude of display manufacturers. You will be responsible for leading a team of hardworking engineers dedicated to this mission.

##### **What you’ll be doing:**

- Lead a team of 5-10 system software engineers to drive new feature development and general support for GPU device drivers.
- Balance priorities among end-user, partner, OS, and chip bring-up requirements.
- Develop ambitious but realistic engineering plans aligned with those priorities. You and your team will be accountable for plan development and execution.
- Contribute to our evolving process in the design, development, and implementation of high-quality, robust kernel mode device drivers.
- Coach the engineers in the team to increase their technical and leadership skill and help them identify and achieve career goals.
- Collaborate with teams across software, hardware, QA, marketing, and release planning to solve problems, release quality products, and influence GPU and SOC direction.

##### **What we need to see:**

- BSEE/CS or equivalent experience.
- 6+ years of experience in developing system software or equivalent, 2+ years managing software developers.
- Strong organizational, communication, and leadership skills.
- Consistent record of leading software projects with interrelated dependencies in a dynamic development environment.
- Low-level operating system knowledge, familiarity with development on prototype hardware, experience in memory/resource management in real-time systems.

##### **Ways to stand out from the crowd:**

- Familiarity with one or more of the following knowledge domains will further improve your fit for the position:
- Display subsystems, standards (e.g. HDMI, DP, USB-C), and technologies (e.g. colorimetry, HDR, VRR, video processing).
- Windows device driver development and the Windows display pipeline.
- Chip verification and bring-up.
- NVIDIA GPU programming.

Widely considered to be one of the technology world’s most desirable employers, NVIDIA offers highly competitive salaries and a comprehensive benefits package. As you plan your future, see what we can offer to you and your family [www.nvidiabenefits.com/](http://www.nvidiabenefits.com/)

Your base salary will be determined based on your location, experience, and other objective job-related factors. The expected base salary ranges for this position are:
232,500 USD – 442,000 USD for Level 3; and 285,000 USD – 546,000 USD for Level 4.

You will also be eligible for equity and [benefits](https://www.nvidia.com/en-us/benefits/).

Applications for this job will be accepted at least until November 29, 2026.

This posting is for an existing vacancy.

NVIDIA uses AI tools in its recruiting processes.

[trailing EEO statement omitted — identical NVIDIA boilerplate]

## 4. 본문 미수록 관련 공고 (목록만)

수록 상한(회사당 150건)을 넘어 본문 없이 목록만 남긴 관련 공고다. 우선순위는 한국 근무지 → 커널·드라이버·펌웨어·시스템SW·인터커넥트 → 런타임·컴파일러 → HW 순이었다.

| # | 포지션 | 분야 | 팀/조직 | 근무지 |
|---|---|---|---|---|
| 1 | [DGX NPI System Product Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/DGX-NPI-System-Product-Development-Engineer_JR2016407) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 2 | [Hardware Board Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Hardware-Board-Design-Engineer_JR2020207) | 보드·서버 HW·SI/PI | - | Israel, Yokneam |
| 3 | [L11 System Product Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/L11-System-Product-Development-Engineer_JR2019079) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 4 | [L11 System Product Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/L11-System-Product-Development-Engineer_JR2019072) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 5 | [PCB Design EDA and AI Engineer - New College Graduate 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/PCB-Design-EDA-and-AI-Engineer---New-College-Graduate-2027_JR2027611) | 보드·서버 HW·SI/PI | - | 2 Locations |
| 6 | [PCB Design Engineer - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/PCB-Design-Engineer---New-College-Grad-2027_JR2027612) | 보드·서버 HW·SI/PI | - | 2 Locations |
| 7 | [Senior ASIC Power and Thermal Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-ASIC-Power-and-Thermal-Engineer_JR2024964) | 보드·서버 HW·SI/PI | - | India, Bengaluru |
| 8 | [Senior Board Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Board-Design-Engineer_JR2029481) | 보드·서버 HW·SI/PI | - | Israel, Yokneam |
| 9 | [Senior Board Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Board-Design-Engineer_JR2022432) | 보드·서버 HW·SI/PI | - | Israel, Yokneam |
| 10 | [Senior Board Design Hardware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Board-Design-Hardware-Engineer_JR2027490-1) | 보드·서버 HW·SI/PI | - | Israel, Yokneam |
| 11 | [Senior Board Design Hardware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Board-Design-Hardware-Engineer_JR2025930) | 보드·서버 HW·SI/PI | - | 2 Locations |
| 12 | [Senior Board Design Hardware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Board-Design-Hardware-Engineer_JR2027819) | 보드·서버 HW·SI/PI | - | Taiwan, Taipei |
| 13 | [Senior Hardware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Hardware-Engineer_JR2021407) | 보드·서버 HW·SI/PI | - | 2 Locations |
| 14 | [Senior Hardware System Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-Hardware-System-Engineer_JR2027818) | 보드·서버 HW·SI/PI | - | China, Shenzhen |
| 15 | [Senior PCB DFx Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-PCB-DFx-Engineer_JR2027201) | 보드·서버 HW·SI/PI | - | China, Shenzhen |
| 16 | [Senior PCB DFx Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-SC-Remote/Senior-PCB-DFx-Engineer_JR2027199) | 보드·서버 HW·SI/PI | - | US, SC, Remote |
| 17 | [Senior PCB Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-PCB-Engineer_JR2021109) | 보드·서버 HW·SI/PI | - | China, Shenzhen |
| 18 | [Senior PCB Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-PCB-Engineer_JR2017724) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 19 | [Senior Product Quality Engineer, Board – Automotive](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Quality-Engineer--Board---Automotive_JR2021690) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 20 | [Senior SE-MEM Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-SE-MEM-Engineer_JR2011767) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 21 | [Senior Signal Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-Integrity-Engineer_JR2014626-1) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 22 | [Senior Signal Integrity Engineer – LPU Packaging](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-Integrity-Engineer---LPU-Packaging_JR2019832) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 23 | [Senior Signal Integrity and PCB Quality Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-Signal-Integrity-and-PCB-Quality-Engineer_JR2022495) | 보드·서버 HW·SI/PI | - | China, Shenzhen |
| 24 | [Senior System Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-System-Design-Engineer_JR2029833-1) | 보드·서버 HW·SI/PI | - | China, Shenzhen |
| 25 | [Senior System Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Design-Engineer_JR1997977) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 26 | [Senior System Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Design-Engineer_JR2002040) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 27 | [Senior Thermal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Thermal-Design-Engineer_JR2019916-1) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 28 | [Signal Integrity and PCB Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Signal-Integrity-and-PCB-Design-Engineer_JR2026807) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 29 | [System Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Design-Engineer_JR2014482-1) | 보드·서버 HW·SI/PI | - | Taiwan, Taipei |
| 30 | [System Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/System-Design-Engineer_JR2029832) | 보드·서버 HW·SI/PI | - | China, Shenzhen |
| 31 | [System Design Engineer - Components](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/System-Design-Engineer---Components_JR2020977) | 보드·서버 HW·SI/PI | - | China, Shenzhen |
| 32 | [Thermal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Thermal-Design-Engineer_JR2029574) | 보드·서버 HW·SI/PI | - | US, CA, Santa Clara |
| 33 | [AI Compiler Formal Verification Intern](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Zurich/AI-Compiler-Formal-Verification-Intern_JR2027025) | ML 컴파일러 | - | Switzerland, Zurich |
| 34 | [AI Compiler Intern, CUDA Tile IR - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Zurich/AI-Compiler-Intern--CUDA-Tile-IR---Summer-2027_JR2029069) | ML 컴파일러 | - | Switzerland, Zurich |
| 35 | [Backend Compiler Engineer - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Backend-Compiler-Engineer---New-College-Grad-2026_JR2021242) | ML 컴파일러 | - | US, CA, Santa Clara |
| 36 | [Compiler Engineer - AI Inference](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/UK-Remote/Compiler-Engineer---AI-Inference_JR2023372) | ML 컴파일러 | - | 2 Locations |
| 37 | [Compiler Software Engineering Intern - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Redmond/Compiler-Software-Engineering-Intern---Summer-2027_JR2028607) | ML 컴파일러 | - | US, WA, Redmond |
| 38 | [Deep Learning Compiler CI and Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Compiler-CI-Infrastructure-Engineer_JR2020326) | ML 컴파일러 | - | 2 Locations |
| 39 | [Deep Learning Compiler Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Compiler-Intern---2027_JR2026262) | ML 컴파일러 | - | 2 Locations |
| 40 | [GPU Compiler Intern](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Zurich/GPU-Compiler-Intern_JR2029779) | ML 컴파일러 | - | Switzerland, Zurich |
| 41 | [GPU Compiler LLVM Backend Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/GPU-Compiler-LLVM-Backend-Intern---2027_JR2026567) | ML 컴파일러 | - | China, Shanghai |
| 42 | [HPC Compiler Optimizations Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-OR-Hillsboro/HPC-Compiler-Optimizations-Engineer_JR2030926) | ML 컴파일러 | - | 2 Locations |
| 43 | [Managed Language Compiler Engineering Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Managed-Language-Compiler-Engineering-Intern---2027_JR2026437) | ML 컴파일러 | - | China, Shanghai |
| 44 | [Raytracing Compiler Engineer - Developer and Performance Technology](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Raytracing-Compiler-Engineer---Developer-and-Performance-Technology_JR2012859) | ML 컴파일러 | - | 6 Locations |
| 45 | [Senior AI Compiler Engineer, Algorithms and Code-Generation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-AI-Compiler-Engineer--Algorithms-and-Code-Generation_JR2021350) | ML 컴파일러 | - | 5 Locations |
| 46 | [Senior CPU Compiler Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-CPU-Compiler-Performance-Engineer_JR2021377) | ML 컴파일러 | - | India, Pune |
| 47 | [Senior CPU Compiler Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/UK-Cambridge/Senior-CPU-Compiler-Performance-Engineer_JR2021384) | ML 컴파일러 | - | UK, Cambridge |
| 48 | [Senior Compiler Engineer - AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---AI_JR2029239-1) | ML 컴파일러 | - | 3 Locations |
| 49 | [Senior Compiler Engineer - AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-Compiler-Engineer---AI_JR2018275) | ML 컴파일러 | - | 5 Locations |
| 50 | [Senior Compiler Engineer - Backend GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer---Backend-GPU_JR2014033-1) | ML 컴파일러 | - | 6 Locations |
| 51 | [Senior Compiler Engineer, AI Inference Platforms](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer--AI-Inference-Platforms_JR2013800) | ML 컴파일러 | - | 5 Locations |
| 52 | [Senior Compiler Engineer, Agentic Compiler Systems](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer--Agentic-Compiler-Systems_JR2029015) | ML 컴파일러 | - | 6 Locations |
| 53 | [Senior Compiler Engineer, Machine Learning – GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Compiler-Engineer--Machine-Learning---GPU_JR2030939-1) | ML 컴파일러 | - | India, Bengaluru |
| 54 | [Senior Compiler Optimization Engineer - MLIR](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Redmond/Senior-Compiler-Optimization-Engineer---MLIR_JR2021622) | ML 컴파일러 | - | 2 Locations |
| 55 | [Senior Compiler Optimization Engineer - MLIR](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Compiler-Optimization-Engineer---MLIR_JR2031379-1) | ML 컴파일러 | - | India, Bengaluru |
| 56 | [Senior Compiler Optimization Engineer – LLVM](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Compiler-Optimization-Engineer---LLVM_JR2014377) | ML 컴파일러 | - | 2 Locations |
| 57 | [Senior DL Compiler Engineer - CUDA Tile LPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-DL-Compiler-Engineer---CUDA-Tile-LPU_JR2020008) | ML 컴파일러 | - | 6 Locations |
| 58 | [Senior DL Compiler Engineer -CUDA Tile](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-DL-Compiler-Engineer--CUDA-Tile_JR2020007-1) | ML 컴파일러 | - | 6 Locations |
| 59 | [Senior Deep Learning Compiler Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Compiler-Engineer_JR2016814) | ML 컴파일러 | - | 6 Locations |
| 60 | [Senior Graphics Shader Compiler Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Graphics-Shader-Compiler-Engineer_JR2024686) | ML 컴파일러 | - | 4 Locations |
| 61 | [Senior LLVM Compiler Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-LLVM-Compiler-Engineer_JR2017389-1) | ML 컴파일러 | - | 6 Locations |
| 62 | [Senior LLVM Compiler Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-LLVM-Compiler-Engineer_JR2028806) | ML 컴파일러 | - | China, Shanghai |
| 63 | [Senior Machine Learning Applications and Compiler Engineer, LPX](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Senior-Machine-Learning-Applications-and-Compiler-Engineer_JR2012562) | ML 컴파일러 | - | 2 Locations |
| 64 | [Senior Machine Learning Applications and Compiler Engineer, LPX](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Machine-Learning-Applications-and-Compiler-Engineer_JR2012559) | ML 컴파일러 | - | 2 Locations |
| 65 | [Senior Machine Learning Applications and Compiler Engineer, LPX](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/UK-Cambridge/Senior-Machine-Learning-Applications-and-Compiler-Engineer_JR2013261) | ML 컴파일러 | - | 2 Locations |
| 66 | [Software Engineering Intern, Compiler Verification - Spring 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Beijing/Software-Engineering-Intern--Compiler-Verification---Spring-2027_JR2026177) | ML 컴파일러 | - | 2 Locations |
| 67 | [ASIC CAD Engineer, Clocks Methodology](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-CAD-Engineer--Clocks-Methodology_JR2025033) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 68 | [ASIC Design Engineer – Clocks IP](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Design-Engineer---Clocks-IP_JR2025580) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 69 | [ASIC Design Engineer, Clocks](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-Design-Engineer--Clocks_JR2029180) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 70 | [ASIC Design Engineer, Clocks](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Design-Engineer--Clocks_JR2030934) | DFT·PD·아날로그/PHY | - | China, Shanghai |
| 71 | [ASIC Design and STA Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-Design-and-STA-Engineer_JR2021789-1) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 72 | [ASIC Physical Design Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/ASIC-Physical-Design-Engineer--RDSS-Intern-_JR2024046) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 73 | [ASIC Physical Design Engineer - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Physical-Design-Engineer---New-College-Grad-2027_JR2028452) | DFT·PD·아날로그/PHY | - | China, Shanghai |
| 74 | [ASIC Physical Design Engineer - New College Graduate](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/ASIC-Physical-Design-Engineer---New-College-Graduate_JR2028466) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 75 | [ASIC Physical Design Engineer, Netlisting - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Physical-Design-Engineer--Netlisting---New-College-Grad-2026_JR2017681) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 76 | [ASIC Physical Design Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/ASIC-Physical-Design-Intern---2027_JR2024050) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 77 | [ASIC Physical Design Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Physical-Design-Intern---2027_JR2023914) | DFT·PD·아날로그/PHY | - | China, Shanghai |
| 78 | [ASIC Physical Design and Timing Engineer - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Timing-Engineer---New-College-Grad-2026_JR2013177) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 79 | [CPU Design Methodology Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-OR-Hillsboro/CPU-Design-Methodology-Engineer_JR2023733) | DFT·PD·아날로그/PHY | - | 4 Locations |
| 80 | [Circuit Validation Engineer Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Circuit-Validation-Engineer-Intern---2027_JR2024949) | DFT·PD·아날로그/PHY | - | China, Shanghai |
| 81 | [DFT Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/DFT-Engineer---Hardware_JR2018054) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 82 | [Distinguished Signal and Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Signal-and-Power-Integrity-Engineer_JR2029411-1) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 83 | [Mixed Signal Analog Circuit Designer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Mixed-Signal-Analog-Circuit-Designer--RDSS-Intern-_JR2030200) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 84 | [Mixed Signal Analog Circuit Designer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Mixed-Signal-Analog-Circuit-Designer--RDSS-Intern-_JR2030201) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 85 | [Mixed Signal Analog Circuit Designer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Mixed-Signal-Analog-Circuit-Designer--RDSS-Intern-_JR2030298) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 86 | [Mixed Signal Analog Circuit Designer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Mixed-Signal-Analog-Circuit-Designer--RDSS-Intern-_JR2030365) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 87 | [Mixed Signal Design Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Mixed-Signal-Design-Engineer--RDSS-Intern-_JR2031027) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 88 | [Mixed Signal Design Engineer (RDSS intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Mixed-Signal-Design-Engineer--RDSS-intern-_JR2030202) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 89 | [NVIDIA 2027 Internships: Hardware Physical Design / VLSI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Hardware-Physical-Design---VLSI_JR2023501) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 90 | [PCB Design Layout Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PCB-Design-Layout-Engineer_JR2020277) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 91 | [Package Design Methodology Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Package-Design-Methodology-Engineer_JR2030716) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 92 | [Package Design Methodology Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Package-Design-Methodology-Engineer_JR2021653) | DFT·PD·아날로그/PHY | - | 3 Locations |
| 93 | [Physical Design Backend Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Physical-Design-Backend-Engineer_JR2021981) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 94 | [Physical Design Backend Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Backend-Engineer_JR2026772) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 95 | [Physical Design Backend Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Backend-Engineer_JR2013310) | DFT·PD·아날로그/PHY | - | Israel, Tel Aviv |
| 96 | [Physical Design CAD Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Physical-Design-CAD-Engineer_JR2029951-1) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 97 | [Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Engineer_JR2022233) | DFT·PD·아날로그/PHY | - | Israel, Tel Aviv |
| 98 | [Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Design-Engineer_JR2027849) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 99 | [Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Physical-Design-Engineer_JR2030487) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 100 | [Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Physical-Design-Engineer_JR2030485-1) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 101 | [Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Physical-Design-Engineer_JR2030486) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 102 | [Physical Design Engineer, Synthesis and Implementation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Physical-Design-Engineer--Synthesis-and-Implementation_JR2022543-1) | DFT·PD·아날로그/PHY | - | US, MA, Westford |
| 103 | [Physical Design Intern, VLSI - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Physical-Design-Intern--VLSI---2027_JR2025022-1) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 104 | [Physical Design Power Optimization Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Physical-Design-Power-Optimization-Engineer_JR2029955) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 105 | [Physical Design STA CAD Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Physical-Design-STA-CAD-Engineer_JR2023081) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 106 | [Physical Design STA Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Physical-Design-STA-Engineer_JR2023082) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 107 | [Physical Design, VLSI - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Physical-Design--VLSI---New-College-Grad-2027_JR2024940) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 108 | [SOC Clocks RTL Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/SOC-Clocks-RTL-Design-Engineer_JR2022321) | DFT·PD·아날로그/PHY | - | 3 Locations |
| 109 | [SRAM Layout Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/SRAM-Layout-Design-Engineer_JR2030289) | DFT·PD·아날로그/PHY | - | 4 Locations |
| 110 | [Senior AI STA Engineer, Sub-chip](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-STA-Engineer--Sub-chip_JR2015231) | DFT·PD·아날로그/PHY | - | 3 Locations |
| 111 | [Senior ASIC Design Engineer - DFT](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer---DFX_JR2020883) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 112 | [Senior ASIC Design Engineer – Clocks IP](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer---Clocks-IP_JR2022532) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 113 | [Senior ASIC Engineer, Power Integrity](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-ASIC-Engineer--Power-Integrity_JR2014249) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 114 | [Senior ASIC Physical Design Engineer, Netlisting](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Physical-Design-Engineer--Netlisting_JR2021166) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 115 | [Senior ASIC Timing Engineer, DFT](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Timing-Engineer--DFT_JR2029094) | DFT·PD·아날로그/PHY | - | 4 Locations |
| 116 | [Senior CPU Physical Design and Timing Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-CPU-Physical-Design-and-Timing-Engineer_JR2031234) | DFT·PD·아날로그/PHY | - | 3 Locations |
| 117 | [Senior Circuit Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Circuit-Design-Engineer_JR2014593) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 118 | [Senior Circuit Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Circuit-Design-Engineer_JR2021805) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 119 | [Senior Custom Silicon Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Custom-Silicon-Design-Engineer_JR2030693) | DFT·PD·아날로그/PHY | - | China, Shanghai |
| 120 | [Senior DFT Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-DFT-Design-Engineer_JR2030558) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 121 | [Senior DTCO Engineer, CPU Physical Design](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-DTCO-Engineer--CPU-Physical-Design_JR2027716) | DFT·PD·아날로그/PHY | - | 3 Locations |
| 122 | [Senior Mixed Signal Circuit Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Mixed-Signal-Circuit-Design-Engineer_JR2027670) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 123 | [Senior Mixed Signal Circuit Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Mixed-Signal-Circuit-Design-Engineer_JR2026859) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 124 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Senior-Mixed-Signal-Design-Engineer_JR2028697) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 125 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Mixed-Signal-Design-Engineer_JR1966156) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 126 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Mixed-Signal-Design-Engineer_JR2017002) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 127 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Mixed-Signal-Design-Engineer_JR2020083) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 128 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Mixed-Signal-Design-Engineer_JR2021877-1) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 129 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Mixed-Signal-Design-Engineer_JR2016379) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 130 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Mixed-Signal-Design-Engineer_JR1987476) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 131 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Mixed-Signal-Design-Engineer_JR2015016) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 132 | [Senior Mixed Signal Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Mixed-Signal-Design-Engineer_JR2019412) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 133 | [Senior Mixed Signal Design Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Mixed-Signal-Design-Validation-Engineer_JR2013256) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 134 | [Senior Mixed Signal and Analog Circuit Designer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Mixed-Signal-and-Analog-Circuit-Designer_JR2021650-1) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 135 | [Senior PCB Design Layout Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-PCB-Design-Layout-Engineer_JR2028981) | DFT·PD·아날로그/PHY | - | Israel, Yokneam |
| 136 | [Senior PCB Layout Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-PCB-Layout-Engineer_JR2022809) | DFT·PD·아날로그/PHY | - | Israel, Yokneam |
| 137 | [Senior Package Layout Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Package-Layout-Engineer_JR2030197) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 138 | [Senior Package Layout Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Package-Layout-Engineer_JR2025722) | DFT·PD·아날로그/PHY | - | Israel, Yokneam |
| 139 | [Senior Package Layout Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Package-Layout-Engineer---Hardware_JR2028579-1) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 140 | [Senior Package Layout Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Package-Layout-Engineer---Hardware_JR2030728) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 141 | [Senior Package Layout Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Package-Layout-Engineer---Hardware_JR2022910-1) | DFT·PD·아날로그/PHY | - | 6 Locations |
| 142 | [Senior Physical Design Backend Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Physical-Design-Backend-Engineer_JR2029863) | DFT·PD·아날로그/PHY | - | Israel, Yokneam |
| 143 | [Senior Physical Design Backend Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Physical-Design-Backend-Engineer_JR2013712) | DFT·PD·아날로그/PHY | - | Israel, Tel Aviv |
| 144 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Physical-Design-Engineer_JR2027804) | DFT·PD·아날로그/PHY | - | Israel, Tel Aviv |
| 145 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Physical-Design-Engineer_JR2029857) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 146 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Physical-Design-Engineer_JR2017826) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 147 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Physical-Design-Engineer_JR2030490) | DFT·PD·아날로그/PHY | - | India, Bengaluru |
| 148 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/Senior-Physical-Design-Engineer_JR2030483) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 149 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Physical-Design-Engineer_JR2010157) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 150 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-Physical-Design-Engineer_JR2012396) | DFT·PD·아날로그/PHY | - | US, MA, Westford |
| 151 | [Senior Physical Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Physical-Design-Engineer_JR2012373) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 152 | [Senior Physical Design Interposer Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Interposer-Automation-Engineer_JR2021651) | DFT·PD·아날로그/PHY | - | 3 Locations |
| 153 | [Senior Physical Design Methodology Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Physical-Design-Engineer_JR2026183) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 154 | [Senior Physical Design Methodology Engineer, Innovus Flows](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Physical-Design-Methodology-Engineer--Innovus-Flows_JR2011617-1) | DFT·PD·아날로그/PHY | - | 4 Locations |
| 155 | [Senior Physical Design Methodology Engineer, PPA Improvement Technology Scaling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Physical-Design-Methodology-Engineer--PPA-Improvement-Technology-Scaling_JR2028321) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 156 | [Senior Physical Design and Timing Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Physical-Design-and-Timing-Engineer_JR2020717) | DFT·PD·아날로그/PHY | - | 4 Locations |
| 157 | [Senior Physical Design and Timing Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-ASIC-Timing-Engineer_JR2011363-1) | DFT·PD·아날로그/PHY | - | US, MA, Westford |
| 158 | [Senior Power Integrity Methodology CAD Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Power-Integrity-Methodology-CAD-Engineer_JR2030873) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 159 | [Senior Power Integrity Methodology CAD Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Power-Integrity-Methodology-CAD-Engineer_JR2030706) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 160 | [Senior RMA Customer Experience Manager](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-RMA-Customer-Experience-Manager_JR2019970-1) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 161 | [Senior RMA Customer Service Transformation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-RMA-Customer-Service-Transformation-Engineer_JR2021539) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 162 | [Senior SOC Clocks RTL Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-SOC-Clocks-RTL-Design-Engineer_JR2022323) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 163 | [Senior SOC Infrastructure and Methodology Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-SOC-Infrastructure-and-Methodology-Design-Engineer_JR2030570) | DFT·PD·아날로그/PHY | - | Taiwan, Hsinchu |
| 164 | [Senior Signal & Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Signal-Integrity---Power-Integrity-Engineer_JR2020853) | DFT·PD·아날로그/PHY | - | 4 Locations |
| 165 | [Senior Signal and Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer_JR2027751) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 166 | [Senior Signal and Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer_JR2010106) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 167 | [Senior Signal and Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Signal-and-Power-Integrity-Engineer_JR2029727) | DFT·PD·아날로그/PHY | - | 4 Locations |
| 168 | [Senior Signal and Power Integrity Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer---Hardware_JR2008387) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 169 | [Senior Signal and Power Integrity Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer---Hardware_JR2026902) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 170 | [Senior Signal and Power Integrity Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-and-Power-Integrity-Engineer---Hardware_JR1996397) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 171 | [Senior Silicon Validation Methodology Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Silicon-Validation-Methodology-Engineer_JR2025845) | DFT·PD·아날로그/PHY | - | China, Shanghai |
| 172 | [Senior Software R&D Engineer, VLSI Physical Design](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-R-D-Engineer--VLSI-Physical-Design_JR2015155) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 173 | [Senior Software R&D Engineer, VLSI Physical Design](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-R-D-Engineer--VLSI-Physical-Design_JR2013687) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 174 | [Senior VLSI Methodology Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-VLSI-Methodology-Engineer_JR2027437) | DFT·PD·아날로그/PHY | - | US, CA, Santa Clara |
| 175 | [Signal and Power Integrity Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Signal-and-Power-Integrity-Engineer_JR2014808) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 176 | [Signal and Power Integrity Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Signal-and-Power-Integrity-Engineer--RDSS-Intern-_JR2030717) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 177 | [SoC Clocks Design Automation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/SoC-Clocks-Design-Automation-Engineer_JR2029866) | DFT·PD·아날로그/PHY | - | 3 Locations |
| 178 | [Software R&D Engineer, Static Timing Analysis](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-R-D-Engineer--Static-Timing-Analysis_JR2030111) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 179 | [Software R&D Engineer, Timing and Physical Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-R-D-Engineer--Timing-and-Physical-Optimization_JR2030112) | DFT·PD·아날로그/PHY | - | 2 Locations |
| 180 | [ASIC Clocks Verification Engineer - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Clocks-Verification-Engineer---New-College-Grad-2026_JR2027579) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 181 | [ASIC Design and Verification Intern, SOC - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Design-and-Verification-Intern--SOC---2027_JR2024860) | 설계 검증(DV) | - | China, Shanghai |
| 182 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/ASIC-Verification-Engineer_JR2020484) | 설계 검증(DV) | - | 2 Locations |
| 183 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Verification-Engineer_JR2022280) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 184 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/ASIC-Verification-Engineer_JR2027791) | 설계 검증(DV) | - | India, Hyderabad |
| 185 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-Verification-Engineer_JR2024391) | 설계 검증(DV) | - | India, Bengaluru |
| 186 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-Verification-Engineer_JR2024390-1) | 설계 검증(DV) | - | India, Bengaluru |
| 187 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/ASIC-Verification-Engineer_JR2015873) | 설계 검증(DV) | - | US, TX, Austin |
| 188 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Verification-Engineer_JR2031029) | 설계 검증(DV) | - | China, Shanghai |
| 189 | [ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Verification-Engineer_JR2008448) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 190 | [ASIC Verification Engineer - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/ASIC-Verification-Engineer---New-College-Grad-2027_JR2026343) | 설계 검증(DV) | - | 2 Locations |
| 191 | [CPU Verification Infrastructure Tools Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/CPU-Verification-Infrastructure-Tools-Architect_JR2020428) | 설계 검증(DV) | - | 2 Locations |
| 192 | [CPU and SOC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/CPU-and-SOC-Verification-Engineer_JR2028596) | 설계 검증(DV) | - | India, Bengaluru |
| 193 | [Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Chip-Design-Verification-Engineer_JR2013845) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 194 | [Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Chip-Design-Verification-Engineer_JR2030733) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 195 | [Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Chip-Design-Verification-Engineer_JR2023454-1) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 196 | [Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Chip-Design-Verification-Engineer_JR2029934) | 설계 검증(DV) | - | 2 Locations |
| 197 | [DFT Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/DFT-Verification-Engineer_JR2020801) | 설계 검증(DV) | - | 2 Locations |
| 198 | [Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Design-Verification-Engineer_JR2030567) | 설계 검증(DV) | - | Taiwan, Hsinchu |
| 199 | [Design Verification Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Design-Verification-Intern---2027_JR2031097) | 설계 검증(DV) | - | China, Shanghai |
| 200 | [Digital Design Verification Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Digital-Design-Verification-Engineer--RDSS-Intern-_JR2030817-1) | 설계 검증(DV) | - | 2 Locations |
| 201 | [Emulation Front-End Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Emulation-Front-End-Infrastructure-Engineer_JR2023066) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 202 | [Formal Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Gurugram/Formal-Verification-Engineer_JR2025192) | 설계 검증(DV) | - | 2 Locations |
| 203 | [GPU Core Pipeline IP Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/GPU-Core-Pipeline-IP-Verification-Engineer_JR2020914) | 설계 검증(DV) | - | India, Bengaluru |
| 204 | [GPU Core Pipeline IP Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/GPU-Core-Pipeline-IP-Verification-Engineer_JR2024121) | 설계 검증(DV) | - | India, Bengaluru |
| 205 | [GPU Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/GPU-Verification-Engineer_JR2015943) | 설계 검증(DV) | - | US, MA, Westford |
| 206 | [IP Verification Engineer - GPU Core Pipeline](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/IP-Verification-Engineer---GPU-Core-Pipeline_JR2019962) | 설계 검증(DV) | - | India, Bengaluru |
| 207 | [Mixed Signal Design Verification Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Mixed-Signal-Design-Verification-Engineer--RDSS-Intern-_JR2030816) | 설계 검증(DV) | - | 2 Locations |
| 208 | [Mixed Signal Design Verification Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Mixed-Signal-Design-Verification-Intern---2027_JR2030726) | 설계 검증(DV) | - | 2 Locations |
| 209 | [Network Solution Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Network-Solution-Verification-Engineer_JR2021397) | 설계 검증(DV) | - | Israel, Raanana |
| 210 | [Principal Verification Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Principal-Verification-Chip-Design-Engineer_JR2013578) | 설계 검증(DV) | - | 2 Locations |
| 211 | [SOC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/SOC-Verification-Engineer_JR2023239) | 설계 검증(DV) | - | 2 Locations |
| 212 | [Senior AI Verification Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-AI-Verification-Chip-Design-Engineer_JR2020911) | 설계 검증(DV) | - | 2 Locations |
| 213 | [Senior ASIC Design Verification Engineer - LPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Verification-Engineer---LPU_JR2026352) | 설계 검증(DV) | - | 6 Locations |
| 214 | [Senior ASIC Design Verification Engineer - LPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Remote/Senior-ASIC-Design-Verification-Engineer_JR2013047) | 설계 검증(DV) | - | Canada, Remote |
| 215 | [Senior ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Verification-Engineer_JR2009482) | 설계 검증(DV) | - | 5 Locations |
| 216 | [Senior ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/Senior-ASIC-Verification-Engineer_JR2011237) | 설계 검증(DV) | - | 2 Locations |
| 217 | [Senior ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-NC-Durham/Senior-ASIC-Verification-Engineer_JR2022623-1) | 설계 검증(DV) | - | US, NC, Durham |
| 218 | [Senior ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-NC-Durham/Senior-ASIC-Verification-Engineer_JR2023472) | 설계 검증(DV) | - | 4 Locations |
| 219 | [Senior ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Verification-Engineer_JR2015157) | 설계 검증(DV) | - | 3 Locations |
| 220 | [Senior ASIC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-ASIC-Verification-Engineer_JR2005437) | 설계 검증(DV) | - | 2 Locations |
| 221 | [Senior ASIC Verification Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Verification-Engineer---GPU_JR2015047) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 222 | [Senior ASIC Verification Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Verification-Engineer---GPU_JR2016261-1) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 223 | [Senior ASIC Verification Engineer - HSIO](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-ASIC-Verification-Engineer---HSIO_JR2023479) | 설계 검증(DV) | - | 2 Locations |
| 224 | [Senior ASIC Verification Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-ASIC-Verification-Engineer---Hardware_JR2030721) | 설계 검증(DV) | - | China, Shanghai |
| 225 | [Senior ASIC Verification Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-ASIC-Verification-Engineer---Hardware_JR2030554-1) | 설계 검증(DV) | - | Taiwan, Hsinchu |
| 226 | [Senior ASIC Verification Engineer - PMU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-ASIC-Verification-Engineer---PMU_JR2030845-1) | 설계 검증(DV) | - | China, Shanghai |
| 227 | [Senior ASIC Verification Engineer, Coherent High Speed Interconnect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Verification-Engineer--Coherent-High-Speed-Interconnect_JR2017175-1) | 설계 검증(DV) | - | 4 Locations |
| 228 | [Senior ASIC Verification Engineer, Coherent High Speed Interconnect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Senior-ASIC-Verification-Engineer--Coherent-High-Speed-Interconnect_JR2017418) | 설계 검증(DV) | - | Canada, Toronto |
| 229 | [Senior ASIC Verification Engineer, Coherent High Speed Interconnect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-ASIC-Verification-Engineer--Coherent-High-Speed-Interconnect_JR2030279) | 설계 검증(DV) | - | 2 Locations |
| 230 | [Senior Chip Design Hardware Emulation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Hardware-Emulation-Engineer_JR2029748) | 설계 검증(DV) | - | 2 Locations |
| 231 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer_JR2015029) | 설계 검증(DV) | - | 2 Locations |
| 232 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Chip-Design-Verification-Engineer_JR2016427) | 설계 검증(DV) | - | 2 Locations |
| 233 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer_JR2029755) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 234 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Beer-Sheva/Senior-Chip-Design-Verification-Engineer_JR2015057) | 설계 검증(DV) | - | 2 Locations |
| 235 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer_JR2018350) | 설계 검증(DV) | - | 2 Locations |
| 236 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Beer-Sheva/Senior-Chip-Design-Verification-Engineer_JR2021491) | 설계 검증(DV) | - | Israel, Beer Sheva |
| 237 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer_JR2023453) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 238 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer_JR2028398) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 239 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer_JR2029749) | 설계 검증(DV) | - | 2 Locations |
| 240 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer_JR2029869) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 241 | [Senior Chip Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Chip-Design-Verification-Engineer_JR2013523) | 설계 검증(DV) | - | 2 Locations |
| 242 | [Senior Chip Design Verification Engineer, Port IP Group](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Verification-Engineer--Port-IP-Group_JR2018753) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 243 | [Senior Custom SOC IP Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Custom-SOC-IP-Verification-Engineer_JR2029470-1) | 설계 검증(DV) | - | China, Shanghai |
| 244 | [Senior Custom SOC IP Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Custom-SOC-IP-Verification-Engineer_JR2031147) | 설계 검증(DV) | - | China, Shanghai |
| 245 | [Senior Custom SOC IP Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Custom-SOC-IP-Verification-Engineer_JR2011519) | 설계 검증(DV) | - | India, Bengaluru |
| 246 | [Senior DFT Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-DFT-Verification-Engineer_JR2025937) | 설계 검증(DV) | - | 2 Locations |
| 247 | [Senior Design Verification Engineer - GPU Memory Subsystem](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-NC-Durham/Senior-Design-Verification-Engineer---GPU-Memory-Subsystem_JR2016485) | 설계 검증(DV) | - | US, NC, Durham |
| 248 | [Senior Design Verification Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Design-Verification-Engineer---Hardware_JR2024382-1) | 설계 검증(DV) | - | China, Shanghai |
| 249 | [Senior Digital Design Verification Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Digital-Design-Verification-Engineer---Hardware_JR2028075) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 250 | [Senior Digital Design Verification Engineer - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Digital-Design-Verification-Engineer---Hardware_JR2013257) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 251 | [Senior Firmware PHY Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-PHY-Verification-Engineer_JR2008166) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 252 | [Senior Firmware SerDes Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Firmware-SerDes-Verification-Engineer_JR2013648) | 설계 검증(DV) | - | Israel, Yokneam |
| 253 | [Senior Firmware Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Firmware-Verification-Engineer_JR2026206) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 254 | [Senior Formal Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Formal-Verification-Engineer_JR2029759) | 설계 검증(DV) | - | Israel, Tel Aviv |
| 255 | [Senior Formal Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Formal-Verification-Engineer_JR1997698) | 설계 검증(DV) | - | Israel, Yokneam |
| 256 | [Senior Full Chip Layout and Physical Verification CAD Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Full-Chip-Layout-and-Physical-Verification-CAD-Engineer_JR2019880) | 설계 검증(DV) | - | 2 Locations |
| 257 | [Senior Memory Controller Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Memory-Controller-Verification-Engineer_JR2021156) | 설계 검증(DV) | - | 5 Locations |
| 258 | [Senior Mixed Signal Design Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Mixed-Signal-Design-Verification-Engineer_JR2014002) | 설계 검증(DV) | - | 2 Locations |
| 259 | [Senior Physical Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Physical-Verification-Engineer_JR2027234) | 설계 검증(DV) | - | India, Bengaluru |
| 260 | [Senior Physical Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Physical-Verification-Engineer_JR2028106-1) | 설계 검증(DV) | - | 2 Locations |
| 261 | [Senior SOC Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-SOC-Verification-Engineer_JR2020497) | 설계 검증(DV) | - | 2 Locations |
| 262 | [Senior Software Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Verification-Engineer_JR2020974) | 설계 검증(DV) | - | Israel, Yokneam |
| 263 | [Senior Software Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Warsaw/Senior-Software-Verification-Engineer_JR1998674) | 설계 검증(DV) | - | 2 Locations |
| 264 | [Senior Software Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Performance-Engineer_JR2024413) | 설계 검증(DV) | - | Israel, Yokneam |
| 265 | [Senior System Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Verification-Engineer_JR2007608) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 266 | [Senior System Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-System-Verification-Engineer_JR2027898) | 설계 검증(DV) | - | 2 Locations |
| 267 | [Senior System Verification Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-System-Verification-Engineer_JR2027895) | 설계 검증(DV) | - | US, TX, Austin |
| 268 | [Senior Systems Prototyping and Emulation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Prototyping-and-Emulation-Engineer_JR2018195) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 269 | [Senior Verification Engineer -  ARM Fabric Unit Level](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer----ARM-Fabric-Unit-Level_JR2028795) | 설계 검증(DV) | - | 2 Locations |
| 270 | [Senior Verification Engineer - CPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Verification-Engineer---CPU_JR2002321) | 설계 검증(DV) | - | 2 Locations |
| 271 | [Senior Verification Engineer - HSIO Unit Level](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer---HSIO-Unit-Level_JR2028800) | 설계 검증(DV) | - | 2 Locations |
| 272 | [Senior Verification Engineer – High Speed Coherent Interconnect Hub](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Senior-Verification-Engineer---High-Speed-Coherent-Interconnect-Hub_JR2028443) | 설계 검증(DV) | - | Canada, Toronto |
| 273 | [Senior Verification Engineer – High Speed Coherent Interconnect Hub](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Verification-Engineer---High-Speed-Coherent-Interconnect-Hub_JR2028264) | 설계 검증(DV) | - | US, CA, Santa Clara |
| 274 | [Senior Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR2025156) | 설계 검증(DV) | - | India, Bengaluru |
| 275 | [Senior Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR2025140) | 설계 검증(DV) | - | India, Bengaluru |
| 276 | [Senior Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR2023405) | 설계 검증(DV) | - | India, Bengaluru |
| 277 | [Senior Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR1998093) | 설계 검증(DV) | - | India, Bengaluru |
| 278 | [Senior Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--PCIE_JR1998099) | 설계 검증(DV) | - | India, Bengaluru |
| 279 | [Senior Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/Senior-Verification-Engineer--PCIE_JR2009763) | 설계 검증(DV) | - | India, Hyderabad |
| 280 | [Senior Verification Engineer, Switch SoC](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Verification-Engineer--Switch-SoC_JR2022315) | 설계 검증(DV) | - | India, Bengaluru |
| 281 | [Software Verification Engineer - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Software-Verification-Engineer---Networking_JR2030671) | 설계 검증(DV) | - | US, MA, Westford |
| 282 | [Verification Engineer -  ARM Fabric Unit Level](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer----ARM-Fabric-Unit-Level_JR2028794) | 설계 검증(DV) | - | 2 Locations |
| 283 | [Verification Engineer - GPU Fullchip](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---GPU-Fullchip_JR2019165) | 설계 검증(DV) | - | India, Bengaluru |
| 284 | [Verification Engineer - PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---PCIE_JR2023399) | 설계 검증(DV) | - | India, Bengaluru |
| 285 | [Verification Engineer - PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---PCIE_JR2023394) | 설계 검증(DV) | - | India, Bengaluru |
| 286 | [Verification Engineer - PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer---PCIE_JR2023403) | 설계 검증(DV) | - | India, Bengaluru |
| 287 | [Verification Engineer, PCIE](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Verification-Engineer--PCIE_JR2029158) | 설계 검증(DV) | - | India, Bengaluru |
| 288 | [ASIC Design Engineer, BOOT and Power Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-Design-Engineer--BOOT-and-Power-Management_JR2028799-1) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 289 | [Firmware Core Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Hai/Firmware-Core-Engineer_JR1999896) | 펌웨어·부트·BSP·BMC | - | Israel, Tel Hai |
| 290 | [Firmware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Firmware-Engineer_JR2027933-1) | 펌웨어·부트·BSP·BMC | - | Israel, Yokneam |
| 291 | [Firmware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Firmware-Engineer_JR2028404) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 292 | [Firmware Engineer - Ethernet Switching](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Firmware-Engineer---Ethernet-Switching_JR2022412) | 펌웨어·부트·BSP·BMC | - | Israel, Raanana |
| 293 | [Firmware Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Firmware-Engineer---GPU_JR2027892) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 294 | [Firmware Engineer – Ethernet Switching](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Firmware-Engineer---Ethernet-Switching_JR2013842) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 295 | [Firmware Manager](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Firmware-Manager_JR2027786) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 296 | [GPU Firmware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/GPU-Firmware-Engineer_JR2028650) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 297 | [GPU Firmware Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/GPU-Firmware-Intern---2027_JR2029959) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 298 | [Lab Infrastructure and Integrated Systems Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Lab-Infrastructure-and-Integrated-Systems-Engineer_JR2028031) | 펌웨어·부트·BSP·BMC | - | Israel, Yokneam |
| 299 | [Memory Subsystem Firmware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Memory-Subsystem-Firmware-Engineer_JR2030702) | 펌웨어·부트·BSP·BMC | - | India, Bengaluru |
| 300 | [Principal Firmware Engineer - Data Center Server Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Platform-Software-Engineer---Data-Center-Server-Management_JR1978573) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 301 | [SPE Thermal Solutions Integration Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/SPE-Thermal-Solutions-Integration-Engineer_JR2023538) | 펌웨어·부트·BSP·BMC | - | Israel, Yokneam |
| 302 | [Senior ASIC Low-Power Integration and AI Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-ASIC-Low-Power-Integration-and-AI-Engineer_JR2029715) | 펌웨어·부트·BSP·BMC | - | 4 Locations |
| 303 | [Senior Embedded System Software Engineer - Camera and Display](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Embedded-System-Software-Engineer---Camera-and-Display_JR2022308) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 304 | [Senior Engineer, Math Libraries - Consumer and Embedded Platforms](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Engineer--Math-Libraries---Consumer-and-Embedded-Platforms_JR2026237-1) | 펌웨어·부트·BSP·BMC | - | 6 Locations |
| 305 | [Senior Firmware Application Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Firmware-Application-Engineer_JR2029707) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 306 | [Senior Firmware Architect, Management Power and Thermal](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-Architect--Management-Power-and-Thermal_JR2022985) | 펌웨어·부트·BSP·BMC | - | Israel, Tel Aviv |
| 307 | [Senior Firmware Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Firmware-Design-Engineer_JR2027785) | 펌웨어·부트·BSP·BMC | - | Israel, Yokneam |
| 308 | [Senior Firmware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Beijing/Senior-Firmware-Engineer_JR2021590) | 펌웨어·부트·BSP·BMC | - | China, Beijing |
| 309 | [Senior Firmware Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Firmware-Engineer_JR2029419) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 310 | [Senior Firmware Engineer – AI-Driven Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Firmware-Engineer---AI-Driven-Infrastructure_JR2028774) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 311 | [Senior Firmware Engineer – CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Firmware-Engineer---CSP-Engagements_JR1999599) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 312 | [Senior Firmware Engineer, Ethernet Switching](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Firmware-Engineer--Ethernet-Switching_JR2028815-1) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 313 | [Senior Firmware Security Architect, Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Firmware-Security-Architect--Networking_JR2023671) | 펌웨어·부트·BSP·BMC | - | 4 Locations |
| 314 | [Senior Firmware Security Architect, Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Firmware-Security-Architect--Networking_JR2027796) | 펌웨어·부트·BSP·BMC | - | 4 Locations |
| 315 | [Senior Firmware Security Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Firmware-Security-Engineer_JR2027698) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 316 | [Senior Firmware System Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Firmware-System-Engineer_JR2028598) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 317 | [Senior Firmware Verification and Bringup Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Firmware-Verification-and-Bringup-Engineer_JR2031470) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 318 | [Senior Hardware Integration and Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Hardware-Integration-and-Validation-Engineer_JR2025934-1) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 319 | [Senior Math Libraries Engineer - LLM Integration and Developer Experience](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Remote/Senior-Math-Libraries-Engineer---LLM-Integration-and-Developer-Experience_JR2025242) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 320 | [Senior Math Libraries Engineer - LLM Integration and Developer Experience](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Math-Libraries-Engineer---LLM-Integration-and-Developer-Experience_JR2019752-1) | 펌웨어·부트·BSP·BMC | - | 6 Locations |
| 321 | [Senior PHY System Integration Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-System-Optic-PHY-Engineer_JR2015229) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 322 | [Senior Security Firmware Engineer, Data Center Systems](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Security-Firmware-Engineer--Data-Center-Systems_JR2029570) | 펌웨어·부트·BSP·BMC | - | 6 Locations |
| 323 | [Senior Software Engineer, Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Firmware_JR2028805) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 324 | [Senior Software Engineer, NIC Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--NIC-Firmware_JR2022513) | 펌웨어·부트·BSP·BMC | - | Israel, Yokneam |
| 325 | [Senior Staff Software Engineer, Client Platforms - Firmware and Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Staff-Software-Engineer--Client-Platforms---Firmware-and-Hardware_JR2030695) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 326 | [Senior System Firmware Engineer - SOC and GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Firmware-Engineer---SOC-and-GPU_JR2026368) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 327 | [Senior System Integration and Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Integration-and-Validation-Engineer_JR2025466) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 328 | [Senior System Software Engineer - Boot SW Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Hyderabad/Senior-System-Software-Engineer---Boot-SW-Engineer_JR2023304) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 329 | [Senior System Software Engineer - Integration and Analytics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-System-Software-Engineer---Integration-and-Analytics_JR2028379) | 펌웨어·부트·BSP·BMC | - | 3 Locations |
| 330 | [Senior System Software Engineer, CUDA - Tegra](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer--CUDA---Tegra_JR2015568) | 펌웨어·부트·BSP·BMC | - | India, Bengaluru |
| 331 | [Senior System Software Engineer, Embedded Formal Methods](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Embedded-Formal-Methods_JR2030429) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 332 | [Senior System Software Engineer, Tegra Security Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/UK-Bristol/Senior-System-Software-Engineer--Tegra-Security-Software_JR2025852) | 펌웨어·부트·BSP·BMC | - | 2 Locations |
| 333 | [Senior Systems Firmware Engineer - SBIOS, Bringup](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Firmware-Engineer---SBIOS--Bringup_JR2028412) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 334 | [Server Firmware Developer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Server-Firmware-Developer--RDSS-Intern-_JR2028570) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 335 | [System Software Engineer - Embedded and Automotive (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineer---Embedded-and-Automotive--RDSS-Intern-_JR2026965) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 336 | [System Software Engineer - Tegra](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/System-Software-Engineer---Tegra_JR2007081) | 펌웨어·부트·BSP·BMC | - | US, CA, Santa Clara |
| 337 | [System Software Engineer Intern, Embedded - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/System-Software-Engineer-Intern--Embedded---2027_JR2028298) | 펌웨어·부트·BSP·BMC | - | China, Shanghai |
| 338 | [System Software Engineer – Embedded Power Management (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineer---Embedded-Power-Management--RDSS-Intern-_JR2023967) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 339 | [System Software Intern, Embedded Power Management - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Intern--Embedded-Power-Management---2027_JR2029153) | 펌웨어·부트·BSP·BMC | - | Taiwan, Taipei |
| 340 | [Tegra System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Tegra-System-Software-Engineer_JR2026588) | 펌웨어·부트·BSP·BMC | - | 4 Locations |
| 341 | [ASIC Engineering Intern, Networking Chip Design - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Engineering-Intern--Networking-Chip-Design---2027_JR2023920-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | China, Shanghai |
| 342 | [Architecture Technical Manager - NVLink Fusion](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Architecture-Technical-Manager---NVLink-Fusion_JR2026733) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 343 | [Board Design Engineer, NVLINK](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Board-Design-Engineer--NVLINK_JR2015270) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 344 | [DPU Performance Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/DPU-Performance-Validation-Engineer_JR2023305) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 345 | [Digital Design Engineer, Coherent High Speed Interconnect - New College Graduate](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Digital-Design-Engineer--Coherent-High-Speed-Interconnect---New-College-Graduate_JR2029164) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 346 | [Hardware Network Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Hardware-Network-Engineer_JR2029719) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 347 | [High-Speed Interconnect Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/High-Speed-Interconnect-Architect_JR2019821) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 348 | [Infiniband Network Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Infiniband-Network-Software-Engineer_JR2007263) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Raanana |
| 349 | [Interconnect Product Engineer - Manufacturing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Interconnect-Product-Engineer---Manufacturing_JR2027766) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 350 | [Interconnect Product Engineer - Manufacturing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Interconnect-Product-Engineer---Manufacturing_JR2027904) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | China, Shenzhen |
| 351 | [Network Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Network-Software-Architect_JR2020771) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 352 | [Network Solution Verification Manager](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Network-Solution-Verification-Manager_JR2021399) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Raanana |
| 353 | [Networking SW QA Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Hai/Networking-SW-QA-Engineer_JR2029939) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Tel Hai |
| 354 | [Networking Solution Test Engineer - AI IB and Ethernet Cluster Debugging](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Networking-Solution-Test-Engineer---AI-IB-and-Ethernet-Cluster-Debugging_JR2015389) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 355 | [PhD Research Intern, Electronic Design Automation - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PhD-Research-Intern--Electronic-Design-Automation---2027_JR2026471) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 356 | [Principal Software Engineer, E2E Performance and Goodput — CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--E2E-Performance-and-Goodput---CSP-Engagements_JR2020321) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 4 Locations |
| 357 | [Research Scientist, Electronic Design Automation - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Research-Scientist--Electronic-Design-Automation---New-College-Grad-2026_JR2012979) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 358 | [Senior AI Engineer and Agentic Platforms - Network Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Software-Engineer--AI-Agents-and-Software-Platforms_JR2018953) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 359 | [Senior ASIC Physical Design Engineer, Cache Coherent Interconnects](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Physical-Design-Engineer--Cache-Coherent-Interconnects_JR2023121) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 360 | [Senior Advanced Development Engineer, GPU Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Advanced-Development-Engineer--GPU-Networking_JR2000660) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 3 Locations |
| 361 | [Senior Architect, NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-Architect--NVLink_JR2022626) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, MA, Westford |
| 362 | [Senior Compiler Engineer, Network Programmability](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compiler-Engineer--Network-Programmability_JR2030091) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 363 | [Senior Design Engineer, Coherent High Speed Interconnect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Design-Engineer--Coherent-High-Speed-Interconnect_JR2015857) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 364 | [Senior Design Engineer, Coherent High Speed Interconnect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Design-Engineer--Coherent-High-Speed-Interconnect_JR2030648) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 365 | [Senior E2E Hardware Architect, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-E2E-Hardware-Architect--AI-Networking_JR2029469) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 366 | [Senior HPC Support Engineer - Ethernet and AI Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Redmond/Senior-HPC-Support-Engineer---Ethernet-and-AI-Infrastructure_JR2027094) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 4 Locations |
| 367 | [Senior HPC Support Engineer, InfiniBand - NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Redmond/Senior-HPC-Support-Engineer--InfiniBand---NVLink_JR2027093) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 4 Locations |
| 368 | [Senior Hardware Network Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Hardware-Network-Engineer_JR2024832-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 369 | [Senior Interconnect Product  Engineer - Manufacturing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-Interconnect-Product--Engineer---Manufacturing_JR2027901) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | China, Shenzhen |
| 370 | [Senior Interconnect Product Engineer - Manufacturing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Interconnect-Product-Engineer---Manufacturing_JR2027767) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 371 | [Senior Logic Design Engineer, Cache Coherent Interconnects](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Logic-Design-Engineer--Cache-Coherent-Interconnects_JR2014881) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 372 | [Senior Network Engineer, System Verification](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Network-Engineer--System-Verification_JR2018496) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 373 | [Senior Network Engineer, System Verification](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Network-Engineer--System-Verification_JR2015123) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Yokneam |
| 374 | [Senior Network Security Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Network-Security-Engineer---DGX-Cloud_JR2021512) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 375 | [Senior Networking ASIC Functional Characterization Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Networking-ASIC-Functional-Characterization-Engineer_JR2024604) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Yokneam |
| 376 | [Senior Networking Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Networking-Architect_JR2029426-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 377 | [Senior Networking Electrical Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Networking-Electrical-Validation-Engineer_JR2008783) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Yokneam |
| 378 | [Senior Networking Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Networking-Software-Architect_JR2028311) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 379 | [Senior Networking Solution Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Networking-Solution-Engineer_JR2027369) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 380 | [Senior Photonic Layout Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Photonic-Layout-Design-Engineer_JR2017453) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 381 | [Senior Product Architect - Data Center & Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Architect--Storage_JR2014812-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 382 | [Senior QA Automation Engineer, Network Simulation Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-QA-Automation-Engineer--Network-Simulation-Platform_JR2030741) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 383 | [Senior QA Automation Engineer, Network Simulation Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Ukraine-Kyiv/Senior-QA-Automation-Engineer--Network-Simulation-Platform_JR2018738) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 384 | [Senior QA Software Engineer, Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Warsaw/Senior-QA-Software-Engineer--Networking_JR2024418) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 385 | [Senior QA Software Engineer, Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Warsaw/Senior-QA-Software-Engineer--Networking_JR2024415-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 386 | [Senior SOC Design Engineer - Networking Group](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-SOC-Design-Engineer---Networking-Group_JR2019778) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | India, Bengaluru |
| 387 | [Senior Scale-Up Network System Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Scale-Up-Network-System-Architect_JR2026652) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 388 | [Senior Signal Integrity Engineer – Cryogenic Interconnects](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Signal-Integrity-Engineer---Cryogenic-Interconnects_JR2020264) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 389 | [Senior Silicon Architect – Cache Coherent Interconnects](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Silicon-Architect---Cache-Coherent-Interconnects_JR2029189) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 3 Locations |
| 390 | [Senior SoC Architect, Control Plane and Management Interconnect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-SoC-Architect--Control-Plane-and-Management-Interconnect_JR2027524) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | India, Bengaluru |
| 391 | [Senior Software Architect, AI Network](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Architect--AI-Network_JR2018051) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 392 | [Senior Software Architect, RISC-V Networking Accelerator](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Architect--RISC-V-Networking-Accelerator_JR2020499) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 5 Locations |
| 393 | [Senior Software Developer - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Developer---Networking_JR2030740) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 394 | [Senior Software Development Tech Lead – NVLink FW and NVOS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Development-Tech-Lead---NVLink-FW-and-NVOS_JR2019101) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 395 | [Senior Software Engineer - AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer---AI-Networking_JR2029073) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 396 | [Senior Software Engineer - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer---Networking_JR2007890) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Yokneam |
| 397 | [Senior Software Engineer - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Embedded-Engineer---Networking_JR2025643) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 398 | [Senior Software Engineer - Traffic and Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---Traffic-and-Networking_JR2023061) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 399 | [Senior Software Engineer, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Networking_JR2028144) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 400 | [Senior Software Engineer, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Seattle/Senior-Software-Engineer--AI-Networking_JR2021027-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, WA, Seattle |
| 401 | [Senior Software Engineer, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-Software-Engineer--AI-Networking_JR2018812) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 402 | [Senior Software Engineer, DOCA SDK](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--DOCA-SDK_JR2025266) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 403 | [Senior Software Engineer, DOCA Verification](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--DOCA-Verification_JR2026270) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 404 | [Senior Software Engineer, DOCA Verification](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--DOCA-Verification_JR2027450) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 405 | [Senior Software Engineer, NVLINK](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--NVLINK_JR2004601) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Yokneam |
| 406 | [Senior Software Engineer, Network System Validation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Engineer--Network-System-Validation_JR2030080) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Israel, Yokneam |
| 407 | [Senior Software Engineer, Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Linux-Kernel-Software-Engineer_JR2015068) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 408 | [Senior Software Engineer, RDMA Transport](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--RDMA-Transport_JR2027514) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 409 | [Senior Solution Engineer, Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Solution-Engineer--Networking_JR2026385) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 6 Locations |
| 410 | [Senior Solution Engineer, Switch Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Solution-Engineer--Switch-Networking_JR2020027-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 3 Locations |
| 411 | [Senior Switch Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Switch-Software-Architect_JR2022203-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, CA, Santa Clara |
| 412 | [Senior Switch Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Beijing/Senior-Switch-Software-Architect_JR2022202) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 413 | [Senior System Architect, High-Speed Interconnects](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-System-Architect--High-Speed-Interconnects_JR2011546) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 414 | [Senior System Software Architect, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-System-Software-Architect--AI-Networking_JR2007250) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 3 Locations |
| 415 | [Senior System Software Architect, AI Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-System-Software-Architect--AI-Networking_JR2029495) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 3 Locations |
| 416 | [Senior System Software Architect, AI and GPU Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-System-Software-Architect--AI-and-GPU-Networking_JR2013130) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 417 | [Senior System Software Engineer - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/Senior-System-Software-Engineer---Networking_JR2028076) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 418 | [Senior System Software Engineer, Software Defined Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Engineer-System-Software--SDN-Operations_JR2023005) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 419 | [Senior Technical Support Lead - Ethernet and AI Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Technical-Support-Lead---Ethernet-and-AI-Infrastructure_JR2027017-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 420 | [Senior Validation Architect, NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MA-Westford/Senior-Validation-Architect--NVLink_JR2003176-1) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | US, MA, Westford |
| 421 | [Software Architect, Network System Validation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Architect--Network-System-Validation_JR2023705) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 422 | [Software Engineer, Collective Communication and Network Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineer--Collective-Communication-and-Network-Performance_JR2030158) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 423 | [Software Engineer, DOCA Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Palestine-Rawabi/Software-Engineer--DOCA-Networking_JR2030579) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | Palestine, Rawabi |
| 424 | [Software Engineer, NVLink](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Software-Engineer--NVLink_JR2025935) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 2 Locations |
| 425 | [Software QA Engineer, DOCA Host](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Palestine-Rawabi/Software-QA-Engineer--DOCA-Host_JR2029966) | 인터커넥트·네트워크(RDMA/NIC/패브릭) | - | 3 Locations |
| 426 | [AI Computing Software Intern, GPU Kernel Libraries - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/AI-Computing-Software-Intern--GPU-Kernel-Libraries---2027_JR2026170) | 커널·디바이스 드라이버·가상화 | - | 2 Locations |
| 427 | [Senior High-Performance Storage Architect - NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Australia-Remote/Senior-High-Performance-Storage-Architect---NVIS_JR2024695) | 커널·디바이스 드라이버·가상화 | - | Australia, Remote |
| 428 | [Senior Software Engineer- Networking and Virtualization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer--Networking-and-Virtualization_JR2029178) | 커널·디바이스 드라이버·가상화 | - | 3 Locations |
| 429 | [Software Engineer Intern, AI and DL Kernel Libraries - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Engineer-Intern--AI-and-DL-Kernel-Libraries---2027_JR2026307) | 커널·디바이스 드라이버·가상화 | - | China, Shanghai |
| 430 | [Software Engineer, DL Kernel Libraries - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineer--DL-Kernel-Libraries---New-College-Grad-2027_JR2027337) | 커널·디바이스 드라이버·가상화 | - | US, CA, Santa Clara |
| 431 | [Campaign Manager, Cybersecurity](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Campaign-Manager--Cybersecurity_JR2019233) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 432 | [Director, Agent Security Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Director--Agent-Security-Engineering_JR2030820) | 엔지니어링 매니저 | - | Israel, Tel Aviv |
| 433 | [Director, Engineering - Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Director--Engineering---Autonomous-Vehicles_JR2023529) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 434 | [Director, Graphics Systems Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Director--Graphics-Systems-Software_JR2030917) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 435 | [Director, Networking AI and HPC Clusters Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Director--AI-and-HPC-Cluster_JR2027384) | 엔지니어링 매니저 | - | Israel, Yokneam |
| 436 | [Director, Rack Scale Software Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Director--Rack-Scale-Software-Architecture_JR2012499) | 엔지니어링 매니저 | - | 5 Locations |
| 437 | [Director, Server CPU Product Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Director--Server-CPU-Product-Architecture_JR2025321) | 엔지니어링 매니저 | - | 2 Locations |
| 438 | [Director, Service Operations Trade Compliance Operations](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Director--Service-Operations-Trade-Compliance-Operations_JR2030027) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 439 | [Director, Software Engineering – Cloud Compute and Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Director--Software-Engineering---Cloud-Compute-and-Infrastructure_JR2027691) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 440 | [Director, System Level Testing - Product Development Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Director--System-Level-Testing---Product-Development-Engineering_JR2023409) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 441 | [Engineering Manager - OpenBMC Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Engineering---Data-Center-Management_JR1997726) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 442 | [Engineering Manager, Deep Learning Inference](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Remote/Engineering-Manager--Deep-Learning-Inference_JR2031203) | 엔지니어링 매니저 | - | 3 Locations |
| 443 | [Engineering Manager, Deep Learning Inference](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Engineering-Manager--Deep-Learning-Inference_JR2021468) | 엔지니어링 매니저 | - | 6 Locations |
| 444 | [Engineering Manager, Graphics System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Engineering-Manager--Graphics-System-Software_JR2028533) | 엔지니어링 매니저 | - | 2 Locations |
| 445 | [Engineering Manager, Math Libraries Consumer and Embedded Platforms](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Engineering-Manager--Math-Libraries-Platform-Expansion-and-Readiness_JR2026005) | 엔지니어링 매니저 | - | 6 Locations |
| 446 | [Engineering Manager, Network System Validation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Engineering-Manager--Network-System-Validation_JR2025289) | 엔지니어링 매니저 | - | 2 Locations |
| 447 | [IP Manager, Design and Verification - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/IP-Manager--Design-and-Verification---Networking_JR2028608) | 엔지니어링 매니저 | - | India, Bengaluru |
| 448 | [Manager, AI Factory Deployment Data Center](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-VA-Remote/Manager--AI-Factory-Deployment-Data-Center_JR2029786) | 엔지니어링 매니저 | - | US, VA, Remote |
| 449 | [Manager, CUDA Systems Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--CUDA-Driver_JR2025632) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 450 | [Manager, Chip Design](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Manager--Chip-Design_JR2025826-1) | 엔지니어링 매니저 | - | Israel, Tel Aviv |
| 451 | [Manager, Chip Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Chip-Software_JR2022613) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 452 | [Manager, Client Platform Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Manager--Client-Platform-Firmware_JR2029034) | 엔지니어링 매니저 | - | Taiwan, Taipei |
| 453 | [Manager, Compiler Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-OR-Hillsboro/Manager--Compiler-Engineering_JR2015179) | 엔지니어링 매니저 | - | 3 Locations |
| 454 | [Manager, Customer Enablement Engineering - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Customer-Enablement-Engineering---Networking_JR2017184-1) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 455 | [Manager, Data Center MODS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Manager--Data-Center-MODS_JR2025526) | 엔지니어링 매니저 | - | Taiwan, Taipei |
| 456 | [Manager, Deep Learning – Autonomous Vehicles and Robotics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Deep-Learning---Autonomous-Vehicles-and-Robotics_JR2016768) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 457 | [Manager, Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Firmware_JR2019791) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 458 | [Manager, Firmware System Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Firmware-System-Engineering_JR2028599) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 459 | [Manager, GPU Accelerated Data Analytics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Developer-Technology_JR2011456-1) | 엔지니어링 매니저 | - | 3 Locations |
| 460 | [Manager, Hardware Product Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Hardware-Product-Engineering_JR2001290) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 461 | [Manager, NPI Materials Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Manager--NPI-Materials-Management_JR2023985) | 엔지니어링 매니저 | - | China, Shenzhen |
| 462 | [Manager, Networking Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Firmware-Verification-Infrastructure_JR2019532) | 엔지니어링 매니저 | - | Israel, Yokneam |
| 463 | [Manager, Networking Firmware Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Networking-Firmware-Engineering_JR2016333) | 엔지니어링 매니저 | - | Israel, Yokneam |
| 464 | [Manager, Performance Research and Analysis](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Performance-Research-and-Analysis_JR2021976) | 엔지니어링 매니저 | - | 2 Locations |
| 465 | [Manager, Physical Design Circuit and Signoff CAD](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Physical-Design-Circuit-and-Signoff-CAD_JR2019878) | 엔지니어링 매니저 | - | Israel, Yokneam |
| 466 | [Manager, Software Advanced Development](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Manager--Software-Advanced-Development_JR2028212) | 엔지니어링 매니저 | - | Israel, Yokneam |
| 467 | [Manager, Software Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Software-Architecture_JR2016110) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 468 | [Manager, Software Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Software-Engineering_JR2029432) | 엔지니어링 매니저 | - | 5 Locations |
| 469 | [Manager, Software Engineering - Cumulus Linux](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Software-Engineering---Cumulus-Linux_JR2018585) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 470 | [Manager, Software Engineering - NCCL](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Manager--Software-Engineering---NCCL_JR2016650) | 엔지니어링 매니저 | - | China, Shanghai |
| 471 | [Manager, Software Engineering - Networking](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Software-Embedded-Engineering_JR2025294) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 472 | [Manager, Software Verification](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Manager--Software-Verification_JR2029308) | 엔지니어링 매니저 | - | Israel, Raanana |
| 473 | [Manager, Systems Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Manager--Systems-Software_JR2028664) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 474 | [Manager, Technical Software Program Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Manager--Technical-Software-Program-Management_JR2028669) | 엔지니어링 매니저 | - | Taiwan, Taipei |
| 475 | [Senior Director, Board Product Development Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Director--Board-Product-Development-Engineering_JR2023311) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 476 | [Senior Director, Graphics Systems Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Director--Graphics-Systems-Software_JR2029216) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 477 | [Senior Engineering Manager - Containers, Kubernetes, and Confidential Computing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Engineering-Manager---Containers--Kubernetes--and-Confidential-Computing_JR2028451) | 엔지니어링 매니저 | - | 10 Locations |
| 478 | [Senior Engineering Manager, Graphics APIs and Platforms](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Engineering-Manager--Graphics-APIs-and-Platforms_JR2028696) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 479 | [Senior Engineering Manager, Object Storage - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CO-Remote/Senior-Engineering-Manager--Object-Storage---DGX-Cloud_JR2029460) | 엔지니어링 매니저 | - | 4 Locations |
| 480 | [Senior Manager, AI and HPC Cluster Engineering Enablement](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--AI-and-HPC-Cluster-Engineering-Enablement_JR2028678-1) | 엔지니어링 매니저 | - | 6 Locations |
| 481 | [Senior Manager, ASIC Chip Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--ASIC-Chip-Engineering_JR2022282) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 482 | [Senior Manager, Cloud Services Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Cloud-Services-Platform_JR2030416) | 엔지니어링 매니저 | - | 2 Locations |
| 483 | [Senior Manager, DPU Performance and System Validation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Manager--DPU-Performance-and-System-Validation_JR2017129) | 엔지니어링 매니저 | - | Israel, Yokneam |
| 484 | [Senior Manager, Developer Infrastructure and Build Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Developer-Infrastructure-and-Build-Engineering_JR2027687) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 485 | [Senior Manager, Embedded Imaging Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Embedded-Imaging-Software_JR2024977) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 486 | [Senior Manager, Engineering - Data Center Firmware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Engineering---Data-Center-Firmware_JR2019986) | 엔지니어링 매니저 | - | 2 Locations |
| 487 | [Senior Manager, PR - AI Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--PR---AI-Software_JR2026938) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 488 | [Senior Manager, Robotics Quality Assurance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Robotics-Quality-Assurance_JR2003248) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 489 | [Senior Manager, Silicon Bring-Up and Productization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Silicon-Bring-Up-and-Productization_JR2030685) | 엔지니어링 매니저 | - | 2 Locations |
| 490 | [Senior Manager, Technical Program Management - Image Quality](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Technical-Program-Management---Image-Quality_JR2027679) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 491 | [Senior Manager, Travel Operation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Manager--Travel-Operation_JR2030441) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 492 | [SoC Manager, Performance Verification - Networking group](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/SoC-Manager--Performance-Verification---Networking-group_JR2028606) | 엔지니어링 매니저 | - | India, Bengaluru |
| 493 | [Software Engineering Manager - GPU Communications Libraries](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineering-Manager---GPU-Communications-Libraries_JR1980109) | 엔지니어링 매니저 | - | US, CA, Santa Clara |
| 494 | [Software Engineering Manager - Image and Data Compression Libraries](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Software-Engineering-Manager---Image-and-Data-Compression-Libraries_JR1990877) | 엔지니어링 매니저 | - | US, CA, Remote |
| 495 | [Software Engineering Manager, Agentic Transformation for Graphics Systems](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Software-Engineering-Manager--Agentic-Transformation-for-Graphics-Systems_JR2024865) | 엔지니어링 매니저 | - | 2 Locations |
| 496 | [Software Verification Manager, Networking Switches, BSP and BMC](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Verification-Manager--Networking-Switches--BSP-and-BMC_JR2029993) | 엔지니어링 매니저 | - | Israel, Yokneam |
| 497 | [Systems Software Manager, CPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Systems-Software-Manager--CPU_JR2028899) | 엔지니어링 매니저 | - | Taiwan, Taipei |
| 498 | [AI Infrastructure Engineer - NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Remote/AI-Infrastructure-Engineer---NVIS_JR2030522) | ML 시스템 성능·인프라 | - | 6 Locations |
| 499 | [ASIC Design Engineer - Performance Monitoring](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-Design-Engineer---Performance-Monitoring_JR2027619) | ML 시스템 성능·인프라 | - | India, Bengaluru |
| 500 | [Applied Deep Learning Algorithm Intern – Autonomous Driving, 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Beijing/Applied-Deep-Learning-Algorithm-Intern---Autonomous-Driving--2027_JR2030779-1) | ML 시스템 성능·인프라 | - | 2 Locations |
| 501 | [Architect - Performance Verification and Analysis](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Architect---Performance-Verification-and-Analysis_JR2020222) | ML 시스템 성능·인프라 | - | India, Bengaluru |
| 502 | [CPU Performance Developer Technology Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/CPU-Performance-Developer-Technology-Engineer_JR2030220-1) | ML 시스템 성능·인프라 | - | 3 Locations |
| 503 | [Deep Learning Algorithm Engineering Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Warsaw/Deep-Learning-Algorithm-Engineering-Intern---2027_JR2031053-1) | ML 시스템 성능·인프라 | - | 2 Locations |
| 504 | [Deep Learning Applied Research Intern – Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Deep-Learning-Applied-Research-Intern---Summer-2027_JR2029214) | ML 시스템 성능·인프라 | - | Canada, Toronto |
| 505 | [Deep Learning Computer Architect - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Deep-Learning-Computer-Architect---New-College-Grad-2027_JR2030918) | ML 시스템 성능·인프라 | - | 2 Locations |
| 506 | [Deep Learning Performance Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Performance-Architect_JR2021807) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 507 | [Deep Learning Performance Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Performance-Intern---2027_JR2026743) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 508 | [Deep Learning Performance Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Performance-Intern---2027_JR2026880) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 509 | [Deep Learning Performance Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Performance-Intern---2027_JR2027348) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 510 | [Deep Learning Scientist Intern, LLM, Multimodal and Agentic AI - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Deep-Learning-Scientist-Intern--LLM--Multimodal-and-Agentic-AI---Summer-2027_JR2027548) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 511 | [Deep Learning Senior Engineer, End-To-End Autonomous Driving](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Senior-Engineer--End-To-End-Autonomous-Driving_JR2019758) | ML 시스템 성능·인프라 | - | 2 Locations |
| 512 | [Deep Learning Senior Engineer, End-To-End Autonomous Driving](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Deep-Learning-Senior-Engineer--End-To-End-Autonomous-Driving_JR2027161) | ML 시스템 성능·인프라 | - | 2 Locations |
| 513 | [Deep Learning Software Engineering Intern, Test Development - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Software-Engineering-Intern--Test-Development---2027_JR2023641) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 514 | [Deep Learning Software Engineering Intern, Test Development - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Software-Engineering-Intern--Test-Development---2027_JR2023639) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 515 | [Deep Learning Software Engineering Intern, Test Development - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Software-Engineering-Intern--Test-Development---2027_JR2023656) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 516 | [Deep Learning Software Engineering Intern, Test Development - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Deep-Learning-Software-Engineering-Intern--Test-Development---2027_JR2023658) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 517 | [Distinguished Engineer, End-to-End Scaling Performance Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--End-to-End-Scaling-Performance-Architecture_JR2021847) | ML 시스템 성능·인프라 | - | 3 Locations |
| 518 | [GPU Performance Profiling Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Austin/GPU-Performance-Profiling-Engineer_JR2001798-1) | ML 시스템 성능·인프라 | - | 2 Locations |
| 519 | [GPU System Performance Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/GPU-System-Performance-Architect_JR2025475) | ML 시스템 성능·인프라 | - | 3 Locations |
| 520 | [HPC Middleware Developer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/HPC-Middleware-Developer_JR2020918) | ML 시스템 성능·인프라 | - | 6 Locations |
| 521 | [HPC Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-OR-Remote/HPC-Performance-Engineer_JR2021671) | ML 시스템 성능·인프라 | - | 4 Locations |
| 522 | [Hardware Architect, Deep Learning GPU and System](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Hardware-Architect--Deep-Learning-GPU-and-System_JR2029852) | ML 시스템 성능·인프라 | - | Israel, Yokneam |
| 523 | [Hardware Architect, Deep Learning GPU and System](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Hardware-Architect--Deep-Learning-GPU-and-System_JR2010238) | ML 시스템 성능·인프라 | - | Israel, Yokneam |
| 524 | [NVIDIA 2027 Internships: Deep Learning](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning_JR2023497-1) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 525 | [NVIDIA 2027 Internships: Deep Learning Computer Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Deep-Learning-Computer-Architecture_JR2023491) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 526 | [NVIDIA 2027 New College Graduate: Deep Learning and High-Performance Computing Engineering - China](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/NVIDIA-2027-New-College-Graduate--Deep-Learning-and-High-Performance-Computing-Engineering---China_JR2024107) | ML 시스템 성능·인프라 | - | 3 Locations |
| 527 | [NVIDIA Spring 2027 Internships: Developer and Performance Technology](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-Spring-2027-Internships--Developer-and-Performance-Technology_JR2023499) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 528 | [Performance Engineering Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Performance-Engineering-Intern---2027_JR2027711) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 529 | [Performance Engineering Intern, Deep Learning and HPC - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Performance-Engineering-Intern--Deep-Learning-and-HPC---2027_JR2028299) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 530 | [Performance Testing Engineering Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Armenia-Yerevan/Performance-Testing-Engineering-Intern---2027_JR2028481-1) | ML 시스템 성능·인프라 | - | Armenia, Yerevan |
| 531 | [PhD Intern, AI ML in Wireless L1/L2 - Fall 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/PhD-Intern--AI-ML-in-Wireless-L1-L2---Fall-2026_JR2024423) | ML 시스템 성능·인프라 | - | India, Bengaluru |
| 532 | [Principal CPU Architect - High-Performance and Physical Design](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-CPU-Power-Architect_JR2018262) | ML 시스템 성능·인프라 | - | 3 Locations |
| 533 | [Principal Data Analytics and Machine Learning Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Principal-Data-Analytics-and-Machine-Learning-Engineer_JR2029286) | ML 시스템 성능·인프라 | - | Israel, Yokneam |
| 534 | [Principal Deep Learning Communication Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Deep-Learning-Communication-Architect_JR2015200) | ML 시스템 성능·인프라 | - | 3 Locations |
| 535 | [Principal High-Performance LLM Training Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-High-Performance-LLM-Training-Engineer_JR2017016) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 536 | [Principal System Power Management and Performance Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Power-Management-and-Performance-Architect_JR2022177) | ML 시스템 성능·인프라 | - | 3 Locations |
| 537 | [Research Scientist, Deep Learning and Computer Vision - New College Graduate](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Research-Scientist--Deep-Learning-and-Computer-Vision---New-College-Graduate_JR2018685) | ML 시스템 성능·인프라 | - | Taiwan, Taipei |
| 538 | [Senior AI Infrastructure Software Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-AI-Infrastructure-Software-Engineer---DGX-Cloud_JR2030904-1) | ML 시스템 성능·인프라 | - | 4 Locations |
| 539 | [Senior AI Training Performance Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-AI-Training-Performance-Architect_JR2021938) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 540 | [Senior AI and ML HPC Cluster Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-AI-and-ML-HPC-Cluster-Engineer_JR2016887-1) | ML 시스템 성능·인프라 | - | 6 Locations |
| 541 | [Senior Architect, Model Performance and Post-Training](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Architect--Model-Performance-and-Post-Training_JR2027887) | ML 시스템 성능·인프라 | - | 2 Locations |
| 542 | [Senior CPU Performance Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-CPU-Performance-Architect_JR2015950) | ML 시스템 성능·인프라 | - | 3 Locations |
| 543 | [Senior DFX Software Engineer - Machine Learning](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-DFX-Software-Engineer---Machine-Learning_JR2023503) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 544 | [Senior DGX Cloud AI Infrastructure Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-DGX-Cloud-AI-Infrastructure-Software-Engineer_JR1998048) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 545 | [Senior DGX Cloud AI Infrastructure Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-DGX-Cloud-AI-Infrastructure-Software-Engineer_JR2012361) | ML 시스템 성능·인프라 | - | 5 Locations |
| 546 | [Senior Data Infrastructure Engineer, AI Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Data-Infrastructure-Engineer--AI-Performance_JR2022970) | ML 시스템 성능·인프라 | - | 2 Locations |
| 547 | [Senior Deep Learning Algorithm Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Vietnam-Ho-Chi-Minh-City/Senior-Deep-Learning-Algorithm-Engineer_JR2001271) | ML 시스템 성능·인프라 | - | 2 Locations |
| 548 | [Senior Deep Learning Communication Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Communication-Architect_JR1997852-1) | ML 시스템 성능·인프라 | - | 2 Locations |
| 549 | [Senior Deep Learning Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Engineer_JR2029932) | ML 시스템 성능·인프라 | - | 3 Locations |
| 550 | [Senior Deep Learning Engineer, Cosmo 3D Spatial](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Engineer--Cosmo-3D-Spatial_JR2025745) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 551 | [Senior Deep Learning Frameworks Sustaining Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Frameworks-Sustaining-Engineer_JR2003385) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 552 | [Senior Deep Learning Hardware Modeling Architect - LPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Deep-Learning-Hardware-Modeling-Architect---LPU_JR2019216) | ML 시스템 성능·인프라 | - | 3 Locations |
| 553 | [Senior Deep Learning Performance Engineer - Training at Scale](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Warsaw/Senior-Deep-Learning-Performance-Engineer---Training-at-Scale_JR2031111) | ML 시스템 성능·인프라 | - | 3 Locations |
| 554 | [Senior Deep Learning Research Engineer – Multimedia GPU team](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Deep-Learning-Research-Engineer---Multimedia-GPU-team_JR2020216) | ML 시스템 성능·인프라 | - | 2 Locations |
| 555 | [Senior Deep Learning Software Engineer, DLSim](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Software-Engineer--DLSim_JR2024154) | ML 시스템 성능·인프라 | - | 3 Locations |
| 556 | [Senior Deep Learning Software Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Deep-Learning-Sofware-Infrastructure-Engineer_JR2022034) | ML 시스템 성능·인프라 | - | US, CA, Remote |
| 557 | [Senior Deep Learning Software Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Deep-Learning-Software-Infrastructure-Engineer_JR2027872) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 558 | [Senior GPU Architect, Deep Learning](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-GPU-Architect--Deep-Learning_JR2019902) | ML 시스템 성능·인프라 | - | 3 Locations |
| 559 | [Senior GPU Architect, Deep Learning](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-Architect--Deep-Learning_JR2009168) | ML 시스템 성능·인프라 | - | 3 Locations |
| 560 | [Senior HPC AI Cluster Delivery Engineer - NVIS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-HPC-AI-Cluster-Delivery-Engineer---NVIS_JR2031462) | ML 시스템 성능·인프라 | - | 6 Locations |
| 561 | [Senior HPC AI Cluster Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Zurich/Senior-HPC-AI-Cluster-Engineer_JR2018385) | ML 시스템 성능·인프라 | - | Switzerland, Zurich |
| 562 | [Senior HPC AI Cluster Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-AI-Cluster-Engineer_JR2023577) | ML 시스템 성능·인프라 | - | 2 Locations |
| 563 | [Senior HPC AI Cluster Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-HPC-and-AI-Cluster-Administrator_JR2012342) | ML 시스템 성능·인프라 | - | 3 Locations |
| 564 | [Senior HPC Architect, Identity and Security at Scale](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-HPC-Architect--Identity-and-Security-at-Scale_JR2030465) | ML 시스템 성능·인프라 | - | 6 Locations |
| 565 | [Senior HPC Site Reliability Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-HPC-Site-Reliability-Engineer_JR2014015) | ML 시스템 성능·인프라 | - | 2 Locations |
| 566 | [Senior Hardware Architect, Deep Learning GPU and System](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Hardware-Architect--Deep-Learning-GPU-and-System_JR2017164) | ML 시스템 성능·인프라 | - | Israel, Yokneam |
| 567 | [Senior High-Performance LLM Training Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-High-Performance-LLM-Training-Engineer_JR2015813) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 568 | [Senior Infrastructure Security Engineer – EDA Clusters](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Infrastructure-Security-Engineer---EDA-Clusters_JR2028279) | ML 시스템 성능·인프라 | - | 5 Locations |
| 569 | [Senior Machine Learning Engineer - Physical AI and Synthetic Data](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Machine-Learning-Engineer---Physical-AI-and-Synthetic-Data_JR2031064-1) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 570 | [Senior Machine Learning Engineer, Accelerated Apache Spark](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Machine-Learning-Engineer--Accelerated-Apache-Spark_JR2024455) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 571 | [Senior Machine Learning Engineer, Cosmos Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ML-Engineer--Metropolis_JR2023124) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 572 | [Senior Machine Learning Engineer, Perception - Autonomous Driving](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Machine-Learning-Engineer--Perception---Autonomous-Driving_JR2026973) | ML 시스템 성능·인프라 | - | 6 Locations |
| 573 | [Senior Machine Learning and Simulation Engineer - Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Machine-Learning-and-Simulation-Engineer---Autonomous-Vehicles_JR2010863) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 574 | [Senior Performance Architect - Heterogeneous Workload Optimization](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Performance-Architect---Heterogeneous-Workload-Optimization_JR2012988) | ML 시스템 성능·인프라 | - | 4 Locations |
| 575 | [Senior Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Remote/Senior-Performance-Engineer_JR2022529) | ML 시스템 성능·인프라 | - | 2 Locations |
| 576 | [Senior Performance Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Performance-Engineer---DGX-Cloud_JR2024012) | ML 시스템 성능·인프라 | - | 2 Locations |
| 577 | [Senior Performance Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Performance-Engineer---DGX-Cloud_JR2022185) | ML 시스템 성능·인프라 | - | 5 Locations |
| 578 | [Senior Performance Engineer - Deep Learning](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Performance-Engineer---Deep-Learning_JR2014047) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 579 | [Senior Performance Modeling Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Modeling-Engineer_JR2021706) | ML 시스템 성능·인프라 | - | 2 Locations |
| 580 | [Senior Power and Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Power-and-Performance-Engineer_JR2019066) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 581 | [Senior Silicon Product Architect, Performance and Power](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Silicon-Product-Architect--Performance-and-Power_JR2029162) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 582 | [Senior Software Architect - Deep Learning and HPC Communications](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Architect---Deep-Learning-and-HPC-Communications_JR2001099-1) | ML 시스템 성능·인프라 | - | 5 Locations |
| 583 | [Senior Software Engineer, AI Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--AI-Infrastructure_JR2025844) | ML 시스템 성능·인프라 | - | Israel, Tel Aviv |
| 584 | [Senior Software Engineer, AI Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--AI-Infrastructure_JR2028811) | ML 시스템 성능·인프라 | - | Israel, Tel Aviv |
| 585 | [Senior Software Engineer, AI Infrastructure Solutions](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-Software-Engineer--AI-Infrastructure-Solutions_JR2029182) | ML 시스템 성능·인프라 | - | India, Pune |
| 586 | [Senior Software Engineer, DGX Cloud AI Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--DGX-Cloud-AI-Infrastructure_JR2019246) | ML 시스템 성능·인프라 | - | 5 Locations |
| 587 | [Senior Software Performance Engineer - Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Performance-Engineer---AV-Platform_JR2016777) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 588 | [Senior Software Test Development Engineer - AI Infra, SDET](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Test-Development-Engineer---AI-Infra--SDET_JR2030094) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 589 | [Senior Software Test Development Engineer - Deep Learning](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Test-Development-Engineer---Deep-Learning_JR2030844) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 590 | [Senior System Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Performance-Engineer_JR2027734) | ML 시스템 성능·인프라 | - | India, Bengaluru |
| 591 | [Senior System Software Engineer - GPU Power and Performance Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---GPU-Power-and-Performance-Management_JR2026405-1) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 592 | [Senior System Software Engineer - Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Performance_JR2018642) | ML 시스템 성능·인프라 | - | 6 Locations |
| 593 | [Senior System Software Engineer, Platform and Performance - GeForce Now](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Platform-and-Performance---GeForce-Now_JR2028680-1) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 594 | [Senior System Software Engineer, SoC Power and Performance - O-RAN Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--SoC-Power-and-Performance---O-RAN-Infrastructure_JR2022490) | ML 시스템 성능·인프라 | - | 3 Locations |
| 595 | [Senior System Software Engineer, Workstation Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Graphics-Driver-Engineer_JR2025486) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 596 | [Senior System Software Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-System-Software-Performance-Engineer_JR2030312) | ML 시스템 성능·인프라 | - | Israel, Tel Aviv |
| 597 | [Senior Systems Performance Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Performance-Engineer_JR2029006) | ML 시스템 성능·인프라 | - | 2 Locations |
| 598 | [Senior Systems Performance Engineer ](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Performance-Engineer-_JR2015731) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 599 | [Senior Systems Software Engineer - Deep Learning Solutions](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer---Deep-Learning-Solutions_JR2014515) | ML 시스템 성능·인프라 | - | US, CA, Santa Clara |
| 600 | [Senior Systems Software Engineer - Machine Learning](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer---Machine-Learning_JR2024968) | ML 시스템 성능·인프라 | - | 2 Locations |
| 601 | [Service Operations Director of Fulfillment](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-TX-Remote/Service-Operations-Director-of-Fulfillment_JR2030026) | ML 시스템 성능·인프라 | - | 2 Locations |
| 602 | [Software Engineer, ML Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineer--ML-Performance_JR2028979) | ML 시스템 성능·인프라 | - | 2 Locations |
| 603 | [Software Engineer, Performance Instrumentation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineer--Performance-Instrumentation_JR2028980-1) | ML 시스템 성능·인프라 | - | 2 Locations |
| 604 | [System Software Architect, AI Hardware and Software Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/System-Software-Architect--AI-Hardware-and-Software-Performance_JR2027824) | ML 시스템 성능·인프라 | - | China, Shanghai |
| 605 | [System Software Engineer - Performance Verification Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/System-Software-Engineer---Performance-Verification-Infrastructure_JR2025205) | ML 시스템 성능·인프라 | - | India, Bengaluru |
| 606 | [ASIC Design Engineer - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Design-Engineer---New-College-Grad-2026_JR2020309) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 607 | [ASIC Design Engineer - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Design-Engineer---New-College-Grad-2027_JR2026277) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 608 | [ASIC Design Engineer, High Speed IO](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/ASIC-Design-Engineer--High-Speed-IO_JR2028798) | RTL·IP 설계 | - | 2 Locations |
| 609 | [ASIC Floorplan Design Engineer - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/ASIC-Floorplan-Design-Engineer---New-College-Grad-2026_JR2024651) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 610 | [ASIC Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Infrastructure-Engineer_JR2031082) | RTL·IP 설계 | - | China, Shanghai |
| 611 | [ASIC Intern - AI Design Agents, 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-Intern---AI-Design-Agents--2027_JR2031026) | RTL·IP 설계 | - | China, Shanghai |
| 612 | [ASIC TOP Floorplan Intern, 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/ASIC-TOP-Floorplan-Intern--2027_JR2027469) | RTL·IP 설계 | - | China, Shanghai |
| 613 | [Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Chip-Design-Engineer_JR2021923) | RTL·IP 설계 | - | Israel, Tel Aviv |
| 614 | [Chip Power Estimation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Chip-Power-Estimation-Engineer_JR2025565) | RTL·IP 설계 | - | India, Bengaluru |
| 615 | [Logic Design Engineer, CPU Core](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Logic-Design-Engineer--CPU-Core_JR2015261) | RTL·IP 설계 | - | Israel, Yokneam |
| 616 | [Low Power ASIC Engineer - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Low-Power-ASIC-Engineer---New-College-Grad-2027_JR2027850) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 617 | [NVIDIA 2027 Internships: Hardware ASIC Design](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Hardware-ASIC-Design_JR2023486) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 618 | [NVIDIA 2027 New College Graduate: Hardware ASIC Engineering - China](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/NVIDIA-2027-New-College-Graduate--Hardware-ASIC-Engineering---China_JR2024110) | RTL·IP 설계 | - | China, Shanghai |
| 619 | [Principal ASIC Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Principal-ASIC-Chip-Design-Engineer_JR2019911) | RTL·IP 설계 | - | 2 Locations |
| 620 | [Senior AI Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-AI-Chip-Design-Engineer_JR2015895) | RTL·IP 설계 | - | 2 Locations |
| 621 | [Senior ASIC Design Efficiency Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Efficiency-Engineer_JR2029076) | RTL·IP 설계 | - | 2 Locations |
| 622 | [Senior ASIC Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer_JR2030204) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 623 | [Senior ASIC Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer_JR1983620) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 624 | [Senior ASIC Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer_JR2009401) | RTL·IP 설계 | - | 2 Locations |
| 625 | [Senior ASIC Design Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-NC-Durham/Senior-ASIC-Design-Engineer---GPU_JR2011295) | RTL·IP 설계 | - | 3 Locations |
| 626 | [Senior ASIC Design Engineer - Memory Subsystem](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer---Memory-Subsystem_JR2027771) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 627 | [Senior ASIC Design Engineer - NOC IP](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-ASIC-Design-Engineer---NOC-IP_JR1998309) | RTL·IP 설계 | - | India, Bengaluru |
| 628 | [Senior ASIC Design Engineer - XBAR IP](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-ASIC-Design-Engineer---XBAR-IP_JR2020168) | RTL·IP 설계 | - | India, Bengaluru |
| 629 | [Senior ASIC Design Engineer, Memory Controller](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Design-Engineer--Memory-Controller_JR2029629) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 630 | [Senior ASIC Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-ASIC-Engineer_JR2029276) | RTL·IP 설계 | - | China, Shanghai |
| 631 | [Senior ASIC Floorplan Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Floorplan-Design-Engineer_JR2017652) | RTL·IP 설계 | - | 2 Locations |
| 632 | [Senior ASIC Floorplan Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Floorplan-Design-Engineer_JR2019990) | RTL·IP 설계 | - | 2 Locations |
| 633 | [Senior ASIC Floorplan Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Floorplan-Design-Engineer_JR2030686) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 634 | [Senior ASIC Floorplan Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-ASIC-Floorplan-Design-Engineer_JR2031267) | RTL·IP 설계 | - | China, Shanghai |
| 635 | [Senior ASIC Front End Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ASIC-Front-End-Infrastructure-Engineer_JR2018704-1) | RTL·IP 설계 | - | 4 Locations |
| 636 | [Senior ASIC Hardware Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Beer-Sheva/Senior-ASIC-Hardware-Design-Engineer_JR2020435-1) | RTL·IP 설계 | - | 2 Locations |
| 637 | [Senior CPU Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-OR-Hillsboro/Senior-CPU-Design-Engineer_JR2000303) | RTL·IP 설계 | - | 6 Locations |
| 638 | [Senior Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Engineer_JR2022408-1) | RTL·IP 설계 | - | Israel, Tel Aviv |
| 639 | [Senior Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Engineer_JR2021828) | RTL·IP 설계 | - | Israel, Tel Aviv |
| 640 | [Senior Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Engineer_JR2020876) | RTL·IP 설계 | - | Israel, Tel Aviv |
| 641 | [Senior Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Engineer_JR2018777) | RTL·IP 설계 | - | Israel, Tel Aviv |
| 642 | [Senior Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Chip-Design-Engineer_JR2012350) | RTL·IP 설계 | - | Israel, Tel Aviv |
| 643 | [Senior Chip Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Beer-Sheva/Senior-Chip-Design-Engineer_JR2025442) | RTL·IP 설계 | - | Israel, Beer Sheva |
| 644 | [Senior Design Engineer - Memory Subsystem](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Design-Engineer---Memory-Subsystem_JR2020816) | RTL·IP 설계 | - | India, Bengaluru |
| 645 | [Senior Full-Stack Software Engineer - VLSI Tools](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Full-Stack-Software-Engineer---VLSI-Tools_JR2012368) | RTL·IP 설계 | - | 4 Locations |
| 646 | [Senior GPU Floorplan Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-Floorplan-Design-Engineer_JR2020167) | RTL·IP 설계 | - | India, Bengaluru |
| 647 | [Senior Logic Design Engineer, CPU Core](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Logic-Design-Engineer--CPU-Core_JR2015264) | RTL·IP 설계 | - | Israel, Yokneam |
| 648 | [Senior Mask Design Engineer – Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/Senior-Mask-Design-Engineer---Hardware_JR2023287-1) | RTL·IP 설계 | - | Taiwan, Hsinchu |
| 649 | [Senior Mask Design Engineer – Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Mask-Design-Engineer---Hardware_JR2030663) | RTL·IP 설계 | - | India, Bengaluru |
| 650 | [Senior Memory Mask Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Memory-Mask-Design-Engineer_JR2016231) | RTL·IP 설계 | - | India, Bengaluru |
| 651 | [Senior QA Automation Engineer, ASIC Simulation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Ukraine-Kyiv/Senior-QA-Automation-Engineer--ASIC-Simulation_JR2024523-1) | RTL·IP 설계 | - | 2 Locations |
| 652 | [Senior SOC Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-SOC-Design-Engineer_JR2009350) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 653 | [Senior Systems Design Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Design-Engineer_JR2028130) | RTL·IP 설계 | - | US, CA, Santa Clara |
| 654 | [Senior VLSI Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-VLSI-Engineer_JR2022232) | RTL·IP 설계 | - | Israel, Tel Aviv |
| 655 | [VLSI Design Automation Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/VLSI-Design-Automation-Software-Engineer_JR2027412) | RTL·IP 설계 | - | 2 Locations |
| 656 | [AI Computing Development Intern, TensorRT-LLM - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/AI-Computing-Development-Intern--TensorRT-LLM---2027_JR2026160) | 런타임·SDK·연산커널 | - | China, Shanghai |
| 657 | [AI Computing Software Development Engineer, TensorRT-LLM](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/AI-Computing-Software-Development-Engineer--TensorRT-LLM_JR2022327) | 런타임·SDK·연산커널 | - | 2 Locations |
| 658 | [AI Computing Software Development Intern, LLM Inference - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/AI-Computing-Software-Development-Intern--LLM-Inference---2027_JR2026173) | 런타임·SDK·연산커널 | - | 2 Locations |
| 659 | [CUDA Full Stack & AI Test Dev Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/CUDA-Full-Stack---AI-Test-Dev-Intern---2027_JR2023666-1) | 런타임·SDK·연산커널 | - | China, Shanghai |
| 660 | [Deep Learning Software Engineer, Inference and Model Optimization - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Deep-Learning-Software-Engineer--Inference-and-Model-Optimization---New-College-Grad-2027_JR2030928) | 런타임·SDK·연산커널 | - | 2 Locations |
| 661 | [Distinguished Engineer - Dynamo](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Distinguished-Engineer---Dynamo_JR2009883) | 런타임·SDK·연산커널 | - | 6 Locations |
| 662 | [Math Device Extension Libraries Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Switzerland-Zurich/Math-Device-Extension-Libraries-Intern---2027_JR2028208) | 런타임·SDK·연산커널 | - | Switzerland, Zurich |
| 663 | [Math Device Extension Libraries Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Poland-Warsaw/Math-Device-Extension-Libraries-Intern---2027_JR2028206) | 런타임·SDK·연산커널 | - | 4 Locations |
| 664 | [Math Libraries Intern, cuEST - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Math-Libraries-Intern--cuEST---Summer-2027_JR2028449) | 런타임·SDK·연산커널 | - | US, CA, Santa Clara |
| 665 | [Performance Software Intern, Deep Learning Libraries - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Performance-Software-Intern--Deep-Learning-Libraries---2027_JR2026171) | 런타임·SDK·연산커널 | - | 2 Locations |
| 666 | [Senior CUDA Test Development Software Engineer, SDET](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-CUDA-Test-Development-Software-Engineer--SDET_JR2030492-1) | 런타임·SDK·연산커널 | - | China, Shenzhen |
| 667 | [Senior CUDA Test Development Software Engineer, SDET](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-CUDA-Test-Development-Software-Engineer--SDET_JR2031015) | 런타임·SDK·연산커널 | - | China, Shanghai |
| 668 | [Senior Deep Learning Software Engineer, Inference](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Deep-Learning-Software-Engineer--Inference_JR2030953) | 런타임·SDK·연산커널 | - | 6 Locations |
| 669 | [Senior Engineer - Quantum Error Correction Libraries](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Quantum-Computing-Libraries-Engineer_JR2012496) | 런타임·SDK·연산커널 | - | 6 Locations |
| 670 | [Senior Performance Engineer - LLM Inference Frameworks](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Performance-Engineer---LLM-Inference-Frameworks_JR2016624) | 런타임·SDK·연산커널 | - | 4 Locations |
| 671 | [Senior Software Engineer - AI Inference Performance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---AI-Inference-Performance_JR2024262) | 런타임·SDK·연산커널 | - | US, CA, Santa Clara |
| 672 | [Senior Software Engineer, CUDA Python Core Libraries](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--CUDA-Core-Libraries_JR2021172) | 런타임·SDK·연산커널 | - | 2 Locations |
| 673 | [Senior Software Engineer, CUDA Rust Core Libraries](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--CUDA-Core-Libraries_JR2021170) | 런타임·SDK·연산커널 | - | 2 Locations |
| 674 | [Senior Software Engineer, Deep Learning Inference - TensorRT](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Deep-Learning-Inference---TensorRT_JR2013020) | 런타임·SDK·연산커널 | - | US, CA, Santa Clara |
| 675 | [Senior Software Engineer, LLM Inference](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer--Deep-Learning-Inference_JR2016753) | 런타임·SDK·연산커널 | - | Israel, Tel Aviv |
| 676 | [Senior Software Engineer, NCCL](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Engineer--NCCL_JR2016055) | 런타임·SDK·연산커널 | - | China, Shanghai |
| 677 | [Senior System Software Engineer - Dynamo-Triton Inference Server](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Dynamo-Triton-Inference-Server_JR2013405) | 런타임·SDK·연산커널 | - | 3 Locations |
| 678 | [Software Engineering Intern, CUDA Test Development - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Engineering-Intern--CUDA-Test-Development---2027_JR2023645) | 런타임·SDK·연산커널 | - | China, Shanghai |
| 679 | [Software Engineering Intern, NCCL - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Engineering-Intern--NCCL---2027_JR2029488) | 런타임·SDK·연산커널 | - | 2 Locations |
| 680 | [Sparse Linear Algebra Libraries Intern - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Sparse-Linear-Algebra-Libraries-Intern---Summer-2027_JR2027429) | 런타임·SDK·연산커널 | - | US, CA, Santa Clara |
| 681 | [Architecture Energy Modeling Engineer - New College Grad 2026](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Architecture-Energy-Modeling-Engineer---New-College-Grad-2026_JR2023398) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 682 | [Computer Architecture Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Computer-Architecture-Intern---2027_JR2026052) | 칩·시스템 아키텍처 | - | 2 Locations |
| 683 | [Data Center Power Test Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Data-Center-Power-Test-Architect_JR2019987) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 684 | [Distinguished Engineer - Rack Scale Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer---Rack-Scale-Architecture_JR2012293) | 칩·시스템 아키텍처 | - | 2 Locations |
| 685 | [Distinguished Engineer, Power Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Power-Architecture_JR2018089) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 686 | [Distinguished Engineer, Security Architecture  - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Remote/Distinguished-Engineer--Security-Architecture----DGX-Cloud_JR2026131) | 칩·시스템 아키텍처 | - | US, WA, Remote |
| 687 | [GPU Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/GPU-Architect_JR2030227) | 칩·시스템 아키텍처 | - | China, Shanghai |
| 688 | [GPU Architect - New College Graduate 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/GPU-Architect---New-College-Graduate-2027_JR2022870) | 칩·시스템 아키텍처 | - | China, Shanghai |
| 689 | [GPU Power Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/GPU-Power-Architect_JR2030761) | 칩·시스템 아키텍처 | - | 3 Locations |
| 690 | [GPU/SOC Low-Power Feature Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/HSIO-Functional-and-Power-Management-Engineer_JR2013743) | 칩·시스템 아키텍처 | - | 6 Locations |
| 691 | [NVIDIA 2027 Internships: Computer Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Computer-Architecture_JR2023489) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 692 | [NVIDIA 2027 New College Graduate: GPU Architecture Engineering - China](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/NVIDIA-2027-New-College-Graduate--GPU-Architecture-Engineering---China_JR2024108) | 칩·시스템 아키텍처 | - | 3 Locations |
| 693 | [PhD Research Intern, Architecture – 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PhD-Research-Intern--Architecture---2027_JR2025395) | 칩·시스템 아키텍처 | - | 3 Locations |
| 694 | [PhD Research Intern, Hardware and Systems Architecture - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/PhD-Research-Intern--Hardware-and-Systems-Architecture---2027_JR2025893) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 695 | [Physical Layer Architecture Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Physical-Layer-Architecture-Engineer_JR2021592) | 칩·시스템 아키텍처 | - | 2 Locations |
| 696 | [Power Architect - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Power-Architect---New-College-Grad-2027_JR2027718) | 칩·시스템 아키텍처 | - | 2 Locations |
| 697 | [Power Architecture Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Power-Architecture-Engineer_JR2030662) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 698 | [Power Architecture Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Power-Architecture-Engineer_JR2028991) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 699 | [Power Architecture Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Power-Architecture-Engineer_JR2031433-1) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 700 | [Power Architecture Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Power-Architecture-Engineer_JR2005131) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 701 | [Power Architecture Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Power-Architecture-Engineer_JR2010141-1) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 702 | [Principal CPU Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-CPU-Software-Architect_JR2019801) | 칩·시스템 아키텍처 | - | 5 Locations |
| 703 | [Principal Engineer, Security Architecture - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-WA-Remote/Principal-Engineer--Security-Architecture---DGX-Cloud_JR2026132) | 칩·시스템 아키텍처 | - | US, WA, Remote |
| 704 | [Principal GPU Memory Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-GPU-Memory-Architect_JR2014031) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 705 | [Principal Software Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Principal-Software-Architect_JR2030793) | 칩·시스템 아키텍처 | - | Israel, Tel Aviv |
| 706 | [Principal Software Engineer, Retail and CPG Platform Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--Retail-and-CPG-Platform-Architecture_JR2023604) | 칩·시스템 아키텍처 | - | 2 Locations |
| 707 | [Senior ASIC Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Hardware-Architect_JR1990271) | 칩·시스템 아키텍처 | - | Israel, Tel Aviv |
| 708 | [Senior ASIC Power Management Micro Architect, Chip Design](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-ASIC-Power-Management-Micro-Architect--Chip-Design_JR2023127) | 칩·시스템 아키텍처 | - | 2 Locations |
| 709 | [Senior Applied Power Architect - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Applied-Power-Architect---GPU_JR1997556) | 칩·시스템 아키텍처 | - | 2 Locations |
| 710 | [Senior Architect - Data Processing Systems, Analytics and Data Intelligence](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Architect---Data-Processing-Systems--Analytics-and-Data-Intelligence_JR2028088-1) | 칩·시스템 아키텍처 | - | 3 Locations |
| 711 | [Senior Architect, GPU and SoC Modeling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Architect--GPU-and-SoC-Modeling_JR2024896) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 712 | [Senior Architect, GPU and SoC Modelling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Architect--GPU-and-SoC-Modelling_JR2021971) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 713 | [Senior Architect, IC-System](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Architect--IC-System_JR2023310) | 칩·시스템 아키텍처 | - | Israel, Tel Aviv |
| 714 | [Senior CPU Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-CPU-Architect_JR2029269) | 칩·시스템 아키텍처 | - | China, Shanghai |
| 715 | [Senior CPU Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-CPU-Architect_JR2029268-1) | 칩·시스템 아키텍처 | - | China, Shanghai |
| 716 | [Senior Chip Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Chip-Architect_JR2023093) | 칩·시스템 아키텍처 | - | 2 Locations |
| 717 | [Senior Chip Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Chip-Architect_JR2030397) | 칩·시스템 아키텍처 | - | Israel, Yokneam |
| 718 | [Senior Forward Deployed Architect, Generative AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Forward-Deployed-Architect--Generative-AI_JR2026694-1) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 719 | [Senior GPU Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-Architect_JR2015492) | 칩·시스템 아키텍처 | - | 4 Locations |
| 720 | [Senior GPU Architect, Simulation SystemC, TLM](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Architect--Simulation-Kernel-Modelling_JR2017737) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 721 | [Senior GPU Functional Modeling Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-Functional-Modeling-Architect_JR2013736-1) | 칩·시스템 아키텍처 | - | 2 Locations |
| 722 | [Senior GPU Memory Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-Memory-Architect_JR2018641) | 칩·시스템 아키텍처 | - | 3 Locations |
| 723 | [Senior GPU Memory Subsystem Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-GPU-Memory-Subsystem-Architect_JR2012902-1) | 칩·시스템 아키텍처 | - | India, Bengaluru |
| 724 | [Senior GPU System Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-System-Architect_JR2017254) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 725 | [Senior GPU System Architect, Context Management and Register Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-Architect--Performance-and-Scalability_JR2016562) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 726 | [Senior Hardware Architect Artificial Intelligence](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Hardware-Architect-Artificial-Intelligence_JR2020064) | 칩·시스템 아키텍처 | - | 2 Locations |
| 727 | [Senior Hardware Security Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Hardware-Security-Architect_JR2025548) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 728 | [Senior Hardware Security Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Beer-Sheva/Senior-Hardware-Security-Architect_JR2025563) | 칩·시스템 아키텍처 | - | 2 Locations |
| 729 | [Senior Hardware Security Architect, GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Hardware-Security-Architect--GPU_JR2022806) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 730 | [Senior I/O Subsystem Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-I-O-Subsystem-Architect_JR2012554) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 731 | [Senior Product Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Architect_JR2017653) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 732 | [Senior SOC Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-SOC-Architect_JR2028812) | 칩·시스템 아키텍처 | - | 3 Locations |
| 733 | [Senior Security Architect - Hardware](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Security-Architect---Hardware_JR2020941) | 칩·시스템 아키텍처 | - | 5 Locations |
| 734 | [Senior SoC Architect, RAS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-SoC-Architect--RAS_JR2029355) | 칩·시스템 아키텍처 | - | 3 Locations |
| 735 | [Senior SoC Architect, RAS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-SoC-Architect--RAS_JR2024446) | 칩·시스템 아키텍처 | - | 3 Locations |
| 736 | [Senior SoC Subsystem and I/O Architect - LPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-SoC-Subsystem-and-I-O-Architect---LPU_JR2020327) | 칩·시스템 아키텍처 | - | 3 Locations |
| 737 | [Senior Software Architect, AI Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Architect--AI-Cloud-Infrastructure_JR1998545) | 칩·시스템 아키텍처 | - | 5 Locations |
| 738 | [Senior Software Architect, Advanced Development](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Architect--Advanced-Development_JR1998551) | 칩·시스템 아키텍처 | - | 2 Locations |
| 739 | [Senior Software Architect, DSX AIR](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Architect--DSX-AIR_JR2028807) | 칩·시스템 아키텍처 | - | Israel, Raanana |
| 740 | [Senior System Management Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-System-Management-Architect_JR2022518) | 칩·시스템 아키텍처 | - | Israel, Yokneam |
| 741 | [Senior System Simulation Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Simulation-Architect_JR2017744-1) | 칩·시스템 아키텍처 | - | 4 Locations |
| 742 | [Senior System and Scheduling Architect – GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-and-Scheduling-Architect---GPU_JR2028422) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 743 | [SoC Power Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/SoC-Power-Architect_JR2009531-1) | 칩·시스템 아키텍처 | - | 2 Locations |
| 744 | [Systems Architect](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Architect_JR2019748) | 칩·시스템 아키텍처 | - | US, CA, Santa Clara |
| 745 | [AI Computing Software Developer - New College Graduate 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/AI-Computing-Software-Developer---New-College-Graduate-2027_JR2029372) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 746 | [AI Computing Software Development Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/AI-Computing-Software-Development-Intern---2027_JR2026164) | 시스템SW·플랫폼SW | - | 2 Locations |
| 747 | [AI Engineering Intern, Speech Recognition](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Vietnam-Ho-Chi-Minh-City/AI-Engineering-Intern--Speech-Recognition_JR2031298-1) | 시스템SW·플랫폼SW | - | Vietnam, Ho Chi Minh City |
| 748 | [AI Operations Technical Program Management Intern - Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-Operations-Technical-Program-Management-Intern---Summer-2027_JR2031058) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 749 | [AI and Quant DevTech Engineering Intern – Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/AI-and-Quant-DevTech-Engineering-Intern---Summer-2027_JR2030517) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 750 | [Advanced Software Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Advanced-Software-Development-Engineer_JR2020678) | 시스템SW·플랫폼SW | - | Israel, Yokneam |
| 751 | [Arch Intern, AI Video Enhancement - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Arch-Intern--AI-Video-Enhancement---2027_JR2031025) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 752 | [Arch Intern, CPU - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Arch-Intern--CPU---2027_JR2031028) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 753 | [Datacenter Software Systems Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Datacenter-Software-Systems-Engineer_JR2030349-1) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 754 | [Developer Technology Engineer Intern](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Japan-Tokyo/Developer-Technology-Engineer-Intern_JR2029575) | 시스템SW·플랫폼SW | - | Japan, Tokyo |
| 755 | [Distinguished Engineer, Scaled Out Inferencing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Distinguished-Engineer--Scaled-Out-Inferencing_JR2023118) | 시스템SW·플랫폼SW | - | 2 Locations |
| 756 | [GPU Profiling Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/GPU-Profiling-Software-Engineer_JR2016747) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 757 | [GPU SW Security PSIRT Lead](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/GPU-SW-Security-PSIRT-Lead_JR2026531) | 시스템SW·플랫폼SW | - | 2 Locations |
| 758 | [Hardware Applications Engineering Intern, Physical AI – Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Applications-Engineering-Intern--Physical-AI---Summer-2027_JR2029120) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 759 | [Humanoid Robot Learning Intern, Isaac Loco-Manipulation - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Humanoid-Robot-Learning-Intern--Isaac-Loco-Manipulation---2027_JR2025542) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 760 | [Infrastructure Tool Development Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Infrastructure-Tool-Development-Intern---2027_JR2025040) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 761 | [Manufacturing Automation Solution Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Manufacturing-Automation-Solution-Intern---2027_JR2028280) | 시스템SW·플랫폼SW | - | China, Shenzhen |
| 762 | [NVIDIA 2027 Internships: Software Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Software-Engineering_JR2023495) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 763 | [NVIDIA 2027 Internships: Systems Software Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/NVIDIA-2027-Internships--Systems-Software-Engineering_JR2023492) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 764 | [NVIDIA 2027 New College Graduate: Software Engineering - China](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/NVIDIA-2027-New-College-Graduate--Software-Engineering---China_JR2024111) | 시스템SW·플랫폼SW | - | 3 Locations |
| 765 | [Platform Software Validation Engineer - SDET](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Development-Engineer-in-Test---Datacenter-Server-OS_JR2011122) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 766 | [Principal Architect, System Software - Orbital Data Center](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Architect--System-Software---Orbital-Data-Center_JR2019010) | 시스템SW·플랫폼SW | - | 2 Locations |
| 767 | [Principal Software Engineer - Rack Scale Systems Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer---Rack-Scale-Systems-Infrastructure_JR2017966) | 시스템SW·플랫폼SW | - | 5 Locations |
| 768 | [Principal Software Engineer – CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer---CSP-Engagements_JR1998405) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 769 | [Principal Software Engineer — Agentic AI Applications and Foundations](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer---Agentic-AI-Applications-and-Foundations_JR2015726) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 770 | [Principal Software Engineer, Cloud Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--Cloud-Infrastructure_JR2029455) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 771 | [Principal Software Engineer, Rack-Scale System Software — CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--Rack-Scale-System-Software---CSP-Engagements_JR2020316) | 시스템SW·플랫폼SW | - | 4 Locations |
| 772 | [Principal System Software Engineer - AV Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---AV-Platform_JR2030679) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 773 | [Principal System Software Engineer - Data Center MODS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-System-Software-Engineer---Data-Center-MODS_JR2014384) | 시스템SW·플랫폼SW | - | 2 Locations |
| 774 | [Principal Systems Software Engineer, LPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Systems-Software-Engineer--LPU_JR2020546) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 775 | [Senior Automation Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Automation-Infrastructure-Engineer_JR2025805) | 시스템SW·플랫폼SW | - | 6 Locations |
| 776 | [Senior Automation Tools Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/SWQA-Tools-Development-Engineer_JR2028240) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 777 | [Senior Automation and Tools Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Automation-and-Tools-Development-Engineer_JR2030275-1) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 778 | [Senior C++ Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-C---Software-Engineer_JR2015699) | 시스템SW·플랫폼SW | - | 2 Locations |
| 779 | [Senior C++ Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-C---Software-Engineer_JR2022693) | 시스템SW·플랫폼SW | - | Israel, Tel Aviv |
| 780 | [Senior Cloud Software Engineer, DGXC Data Services](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--DGXC-Data-Services_JR2003389) | 시스템SW·플랫폼SW | - | 2 Locations |
| 781 | [Senior Cloud Software Engineer, Developer Tools](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Cloud-Software-Engineer--Developer-Tools_JR2027772) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 782 | [Senior Cloud Software Engineer, Developer Tools](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Cloud-Software-Engineer--Developer-Tools_JR2031218) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 783 | [Senior Compute System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Compute-System-Software-Engineer_JR2022574) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 784 | [Senior Compute System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Compute-System-Software-Engineer_JR2025828) | 시스템SW·플랫폼SW | - | India, Bengaluru |
| 785 | [Senior Compute System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Compute-System-Software-Engineer_JR2025832-1) | 시스템SW·플랫폼SW | - | India, Bengaluru |
| 786 | [Senior Cybersecurity AI Solutions Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Cybersecurity-AI-Solutions-Engineer_JR2024499-1) | 시스템SW·플랫폼SW | - | Israel, Yokneam |
| 787 | [Senior Distributed Software Engineer, Golang - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Distributed-Software-Engineer--Golang---DGX-Cloud_JR2024570-1) | 시스템SW·플랫폼SW | - | 2 Locations |
| 788 | [Senior GPU System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-GPU-System-Software-Engineer_JR2022837) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 789 | [Senior Infrastructure Engineer - Infrastructure Security and Core Services](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Infrastructure-Engineer---Infrastructure-Security-and-Core-Services_JR2030623) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 790 | [Senior Offensive Security Engineer – Data Center Systems](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Offensive-Security-Engineer---Data-Center-Systems_JR2029912) | 시스템SW·플랫폼SW | - | 5 Locations |
| 791 | [Senior Offensive Security Engineer, Automotive](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Offensive-Security-Engineer--Automotive_JR2022838-1) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 792 | [Senior Research Engineer - AI Coding Tools](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Research-Engineer---AI-Coding-Tools_JR2017020) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 793 | [Senior Research Scientist, System Software and I/O Architecture](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Research-Scientist--System-Software-and-I-O-Architecture_JR2009432) | 시스템SW·플랫폼SW | - | 3 Locations |
| 794 | [Senior SoC Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-SoC-Software-Engineer_JR2026509) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 795 | [Senior SoC Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-SoC-Software-Engineer_JR2027778) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 796 | [Senior Software Automation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Palestine-Rawabi/Senior-Software-Automation-Engineer_JR2031249) | 시스템SW·플랫폼SW | - | 2 Locations |
| 797 | [Senior Software Developer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Developer_JR2004997) | 시스템SW·플랫폼SW | - | 3 Locations |
| 798 | [Senior Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Software-Engineer_JR2016506) | 시스템SW·플랫폼SW | - | 2 Locations |
| 799 | [Senior Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Software-Engineer_JR1994007) | 시스템SW·플랫폼SW | - | Israel, Tel Aviv |
| 800 | [Senior Software Engineer - Applied Research in Robotics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Software-Engineer---Applied-Research-in-Robotics_JR2021411) | 시스템SW·플랫폼SW | - | India, Bengaluru |
| 801 | [Senior Software Engineer - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---DGX-Cloud_JR2028688-1) | 시스템SW·플랫폼SW | - | 2 Locations |
| 802 | [Senior Software Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---GPU_JR2027781) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 803 | [Senior Software Engineer - Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-Software-Engineer---Infrastructure_JR2029287-1) | 시스템SW·플랫폼SW | - | India, Pune |
| 804 | [Senior Software Engineer - Local AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---Local-AI_JR2021826) | 시스템SW·플랫폼SW | - | 2 Locations |
| 805 | [Senior Software Engineer - Quantum Simulations](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Engineer---Quantum-Error-Correction-Libraries_JR2028862) | 시스템SW·플랫폼SW | - | 6 Locations |
| 806 | [Senior Software Engineer - SOC Platforms](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---SOC-Platforms_JR2026394) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 807 | [Senior Software Engineer Aerial Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer-Aerial-Platform_JR2028821) | 시스템SW·플랫폼SW | - | 5 Locations |
| 808 | [Senior Software Engineer – Accelerated Quantum Chemistry and cuEST](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Software-Engineer---Accelerated-Quantum-Chemistry-and-cuEST_JR2019563) | 시스템SW·플랫폼SW | - | US, CA, Remote |
| 809 | [Senior Software Engineer — MD Simulation Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---MD-Simulation-Engineering_JR2018333) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 810 | [Senior Software Engineer — cuEquivariance](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer---cuEquivariance_JR2018334) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 811 | [Senior Software Engineer, AI Compute Scheduling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Compute-Scheduling_JR2029701) | 시스템SW·플랫폼SW | - | 4 Locations |
| 812 | [Senior Software Engineer, AI Data](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Data_JR2029702) | 시스템SW·플랫폼SW | - | 4 Locations |
| 813 | [Senior Software Engineer, AI Frameworks](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--AI-Frameworks_JR2015296) | 시스템SW·플랫폼SW | - | 2 Locations |
| 814 | [Senior Software Engineer, Agentic Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Agentic-Engineering_JR2018162) | 시스템SW·플랫폼SW | - | 2 Locations |
| 815 | [Senior Software Engineer, Bare Metal Infrastructure – DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Bare-Metal-Infrastructure---DGX-Cloud_JR2028557) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 816 | [Senior Software Engineer, Cloud-Native Stack – CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Cloud-Native-Stack---CSP-Engagements_JR2001098) | 시스템SW·플랫폼SW | - | 5 Locations |
| 817 | [Senior Software Engineer, Core Infrastructure Services - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-Remote/Senior-Software-Engineer--Core-Infrastructure-Services---DGX-Cloud_JR2022552) | 시스템SW·플랫폼SW | - | 5 Locations |
| 818 | [Senior Software Engineer, DSX OS Control Plane](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--DSX-OS-Control-Plane_JR2028497) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 819 | [Senior Software Engineer, End-to-End Model - Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Integration-Engineer--End-to-End-Model---Autonomous-Vehicles_JR2025038) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 820 | [Senior Software Engineer, Metropolis Vision AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--Metropolis-Vision-AI_JR2021019) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 821 | [Senior Software Engineer, Nix Packaging and Release Automation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Software-Engineer--Nix-Packaging-and-Release-Automation_JR2029346) | 시스템SW·플랫폼SW | - | US, CA, Remote |
| 822 | [Senior Software Engineer, SRE and Production Engineering - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Engineer--SRE-and-Production-Engineering---DGX-Cloud_JR2027658) | 시스템SW·플랫폼SW | - | 2 Locations |
| 823 | [Senior Staff Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Staff-Software-Engineer_JR2029897) | 시스템SW·플랫폼SW | - | 2 Locations |
| 824 | [Senior Staff Software Engineer - AI Agent Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Staff-Software-Engineer---AI-Agent-Platform_JR2027565) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 825 | [Senior System Security Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/System-Security-Software-Engineer_JR2026548) | 시스템SW·플랫폼SW | - | India, Pune |
| 826 | [Senior System Software Architect - Halos Core and Robotics Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Architect---Halos-Core-and-Robotics-Platform_JR2021346) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 827 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer_JR2011238-1) | 시스템SW·플랫폼SW | - | India, Bengaluru |
| 828 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer_JR2026404) | 시스템SW·플랫폼SW | - | India, Pune |
| 829 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer_JR2030938) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 830 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer_JR2026346) | 시스템SW·플랫폼SW | - | India, Pune |
| 831 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer_JR2011624) | 시스템SW·플랫폼SW | - | 3 Locations |
| 832 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer_JR2026342) | 시스템SW·플랫폼SW | - | 2 Locations |
| 833 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer_JR2028521) | 시스템SW·플랫폼SW | - | 2 Locations |
| 834 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer_JR2029360) | 시스템SW·플랫폼SW | - | India, Pune |
| 835 | [Senior System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer_JR2029610) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 836 | [Senior System Software Engineer -  Halos](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer----Halos_JR2021297) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 837 | [Senior System Software Engineer -  Halos Core and Robotics Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer----Halos-Core-and-Robotics-Platform_JR2021341) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 838 | [Senior System Software Engineer -  Halos Core and Robotics Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer----Halos-Core-and-Robotics-Platform_JR2021313) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 839 | [Senior System Software Engineer -  Halos Core and Robotics Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer----Halos-Core-and-Robotics-Platform_JR2021237) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 840 | [Senior System Software Engineer - AV Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---AV-Platform_JR2021284) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 841 | [Senior System Software Engineer - AV Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---AV-Platform_JR2029641) | 시스템SW·플랫폼SW | - | 2 Locations |
| 842 | [Senior System Software Engineer - Automotive](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer---Automotive_JR2014484) | 시스템SW·플랫폼SW | - | 2 Locations |
| 843 | [Senior System Software Engineer - Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/Senior-System-Software-Engineer---Autonomous-Vehicles_JR2029936) | 시스템SW·플랫폼SW | - | 2 Locations |
| 844 | [Senior System Software Engineer - Datacenter Power Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Datacenter-Power-Management_JR2026388) | 시스템SW·플랫폼SW | - | 4 Locations |
| 845 | [Senior System Software Engineer - Datacenter Power Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Datacenter-Power-Management_JR2028629) | 시스템SW·플랫폼SW | - | 4 Locations |
| 846 | [Senior System Software Engineer - Display](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Engineer---Display_JR2026345) | 시스템SW·플랫폼SW | - | India, Bengaluru |
| 847 | [Senior System Software Engineer - Factory Bringup](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Factory-Bringup_JR2029414-1) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 848 | [Senior System Software Engineer - GPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-System-Software-Engineer---GPU_JR2029975) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 849 | [Senior System Software Engineer - GPU Power Management](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---GPU-Power-Management_JR2026256) | 시스템SW·플랫폼SW | - | 4 Locations |
| 850 | [Senior System Software Engineer - GPU Server](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-System-Software-Engineer---GPU-Server_JR2030476) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 851 | [Senior System Software Engineer - GPU Server](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---GPU-Server_JR2001533) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 852 | [Senior System Software Engineer - GeForce NOW](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---GeForce-NOW_JR2024609-1) | 시스템SW·플랫폼SW | - | India, Pune |
| 853 | [Senior System Software Engineer - Local AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/System-Software-Engineer---Local-AI_JR2024810) | 시스템SW·플랫폼SW | - | India, Pune |
| 854 | [Senior System Software Engineer - Local AI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---Local-AI_JR2027806) | 시스템SW·플랫폼SW | - | India, Pune |
| 855 | [Senior System Software Engineer - LocalAI](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---LocalAI_JR2021897) | 시스템SW·플랫폼SW | - | India, Pune |
| 856 | [Senior System Software Engineer - Media and Broadcasting](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-System-Software-Engineer---Media-and-Broadcasting_JR2010160) | 시스템SW·플랫폼SW | - | India, Pune |
| 857 | [Senior System Software Engineer - Scientific Computing PaaS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Scientific-Computing-PaaS_JR2024331) | 시스템SW·플랫폼SW | - | 2 Locations |
| 858 | [Senior System Software Engineer - Security](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Security_JR2028417-1) | 시스템SW·플랫폼SW | - | 5 Locations |
| 859 | [Senior System Software Engineer - Signing Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-System-Software-Engineer---Signing-Platform_JR2025357-1) | 시스템SW·플랫폼SW | - | 3 Locations |
| 860 | [Senior System Software Engineer - SoC Power](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---SoC-Power_JR2023443) | 시스템SW·플랫폼SW | - | 2 Locations |
| 861 | [Senior System Software Engineer — CPU Platform Debugging](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-System-Software-Engineer---CPU-Platform-Debugging_JR2027488) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 862 | [Senior System Software Engineer, Agentic Retrieval](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Agentic-Retrieval_JR2026513) | 시스템SW·플랫폼SW | - | 5 Locations |
| 863 | [Senior System Software Engineer, CPU](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-System-Software-Engineer--CPU_JR2030951) | 시스템SW·플랫폼SW | - | 2 Locations |
| 864 | [Senior System Software Engineer, Chips Simulation and System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer---Simulation-Software_JR2022959) | 시스템SW·플랫폼SW | - | 4 Locations |
| 865 | [Senior System Software Engineer, Display Security](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Display-Security_JR2028224) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 866 | [Senior System Software Engineer, Enterprise MODS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Enterprise-MODS_JR2003636) | 시스템SW·플랫폼SW | - | 2 Locations |
| 867 | [Senior System Software Engineer, Enterprise MODS](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Enterprise-MODS_JR2004355) | 시스템SW·플랫폼SW | - | 2 Locations |
| 868 | [Senior System Software Engineer, Interactive World Models](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Interactive-World-Models_JR2021612) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 869 | [Senior System Software Engineer, NPI Data Center Diagnostics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--NPI-Data-Center_JR2029799) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 870 | [Senior System Software Engineer, Replay and Simulation](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Replay-and-Simulation_JR2027122) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 871 | [Senior System Software Engineer, SOC](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-System-Software-Engineer--SOC_JR2025811) | 시스템SW·플랫폼SW | - | 2 Locations |
| 872 | [Senior System Software Engineer, Telemetry at Scale](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Software-Engineer--Telemetry-at-Scale_JR2030471) | 시스템SW·플랫폼SW | - | 6 Locations |
| 873 | [Senior System Software Safety Engineer -  Halos Core and Robotics Platform](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-System-Software-Safety-Engineer----Halos-Core-and-Robotics-Platform_JR2023363-1) | 시스템SW·플랫폼SW | - | India, Bengaluru |
| 874 | [Senior Systems Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Tel-Aviv/Senior-Systems-Software-Engineer_JR2028775) | 시스템SW·플랫폼SW | - | Israel, Tel Aviv |
| 875 | [Senior Systems Software Engineer - Accelerated Spark Applications](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-IL-Champaign/Senior-Systems-Software-Engineer---Accelerated-Spark-Applications_JR2028114) | 시스템SW·플랫폼SW | - | 3 Locations |
| 876 | [Senior Systems Software Engineer - GPU Diagnostics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer---GPU-Diagnostics_JR2012287) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 877 | [Senior Systems Software Engineer - Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer---Infrastructure_JR2022763) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 878 | [Senior Systems Software Engineer, Compute Stack Acceleration](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer--Compute-Stack-Acceleration_JR2021549) | 시스템SW·플랫폼SW | - | 4 Locations |
| 879 | [Senior Systems Software Engineer, Containers, Kubernetes, and Confidential Computing](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Remote/Senior-Systems-Software-Engineer--Containers--Kubernetes--and-Confidential-Computing_JR2026957) | 시스템SW·플랫폼SW | - | 6 Locations |
| 880 | [Senior Systems Software Engineer, Workload Systems Engineering](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Systems-Software-Engineer--Workload-Systems-Engineering_JR2028215) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 881 | [Senior Test Development Engineer - Data Center System Software](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Test-Development-Engineer---Data-Center-System-Software_JR2030639) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 882 | [Senior Tools Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Senior-Tools-Development-Engineer_JR2023570) | 시스템SW·플랫폼SW | - | India, Pune |
| 883 | [Software Engineer - AI Solutions](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Engineer---AI-Solutions_JR2028393-1) | 시스템SW·플랫폼SW | - | Israel, Yokneam |
| 884 | [Software Engineer Intern, Robotics - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Engineer-Intern--Robotics---2027_JR2027630) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 885 | [Software Engineer, Data Center Compute Software Tools (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Software-Engineer--Data-Center-Compute-Software-Tools--RDSS-Intern-_JR2025645) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 886 | [Software Engineer, SRE and Production Engineering - DGX Cloud](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Software-Engineer--SRE-and-Production-Engineering---DGX-Cloud_JR2026802) | 시스템SW·플랫폼SW | - | 6 Locations |
| 887 | [Software Engineering Intern - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Engineering-Intern---2027_JR2026972) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 888 | [Software Engineering Intern, AI CI/CD Infrastructure – 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Engineering-Intern--AI-CI-CD-Infrastructure---2027_JR2026869) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 889 | [Software Engineering Intern, DLFW Comms - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Engineering-Intern--DLFW-Comms---2027_JR2025701) | 시스템SW·플랫폼SW | - | 3 Locations |
| 890 | [System Level Product Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/System-Level-Product-Engineer--RDSS-Intern-_JR2024119) | 시스템SW·플랫폼SW | - | Taiwan, Hsinchu |
| 891 | [System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/System-Software-Engineer_JR2030549) | 시스템SW·플랫폼SW | - | 2 Locations |
| 892 | [System Software Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/System-Software-Engineer_JR2016510) | 시스템SW·플랫폼SW | - | Israel, Yokneam |
| 893 | [System Software Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineer--RDSS-Intern-_JR2031194) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 894 | [System Software Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/System-Software-Engineer--RDSS-Intern-_JR2024500) | 시스템SW·플랫폼SW | - | Taiwan, Taipei |
| 895 | [System Software Engineer - GPU Profiling](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/System-Software-Engineer---GPU-Profiling_JR2020625) | 시스템SW·플랫폼SW | - | 2 Locations |
| 896 | [System Software Engineer Intern, Autonomous Vehicles - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shenzhen/System-Software-Engineer-Intern--Autonomous-Vehicles---2027_JR2028172) | 시스템SW·플랫폼SW | - | 2 Locations |
| 897 | [System Software Engineer,  Web Applications - New College Grad 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/System-Software-Engineer---Web-Applications---New-College-Grad-2027_JR2030462) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 898 | [System Software Engineer, Calibration - Autonomous Vehicles](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/System-Software-Engineer--Calibration---Autonomous-Vehicles_JR2014856) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 899 | [System Software Engineer, GPU Development Tools](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/System-Software-Engineer--GPU-Development-Tools_JR2022682) | 시스템SW·플랫폼SW | - | India, Bengaluru |
| 900 | [System Software Engineer, Video Chips](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/System-Software-Engineer--Video-Chips_JR2029548) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 901 | [System Software Manager - Power Profiling and Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/System-Software-Manager---Power-Profiling-and-Infrastructure_JR2025927) | 시스템SW·플랫폼SW | - | 2 Locations |
| 902 | [Systems Research Intern, Observability – Summer 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Research-Intern--Observability---Summer-2027_JR2026644) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 903 | [Systems Software Engineer - Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Software-Engineer---Infrastructure_JR2022783) | 시스템SW·플랫폼SW | - | US, CA, Santa Clara |
| 904 | [TPC Arch Intern, GPU SM - 2027](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/TPC-Arch-Intern--GPU-SM---2027_JR2024486) | 시스템SW·플랫폼SW | - | China, Shanghai |
| 905 | [ATE Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/ATE-Test-Engineer_JR2026410) | 실리콘/시스템 검증·테스트 | - | Taiwan, Hsinchu |
| 906 | [HSIO Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/HSIO-Validation-Lead---Silicon-Co-Design_JR2022037) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 907 | [Hardware Design Validation Engineer - Memory Subsystem](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Hardware-Design-Validation-Engineer---Memory-Subsystem_JR2020813) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 908 | [Hardware Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-OR-Hillsboro/Hardware-Validation-Engineer_JR2028411) | 실리콘/시스템 검증·테스트 | - | US, OR, Hillsboro |
| 909 | [Hardware Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Hardware-Validation-Engineer_JR2027271) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 910 | [High Speed IO Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/High-Speed-IO-Validation-Engineer_JR2025319) | 실리콘/시스템 검증·테스트 | - | India, Bengaluru |
| 911 | [IC Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Hsinchu/IC-Test-Engineer_JR2013860) | 실리콘/시스템 검증·테스트 | - | Taiwan, Hsinchu |
| 912 | [IC Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/IC-Test-Engineer_JR2023378) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 913 | [Lead Hardware Design Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Lead-Hardware-Design-Validation-Engineer_JR2018920) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 914 | [Lead Hardware Design Validation Engineer - Memory Subsystem](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-System-Products-Memory-Solutions-Engineer_JR2016726) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 915 | [Memory Silicon Validation Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Memory-Silicon-Validation-Engineer--RDSS-Intern-_JR2029362) | 실리콘/시스템 검증·테스트 | - | Taiwan, Taipei |
| 916 | [Principal Software Engineer, At-Scale Reliability and Fleet Intelligence — CSP Engagements](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Principal-Software-Engineer--At-Scale-Reliability-and-Fleet-Intelligence---CSP-Engagements_JR2020320) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 917 | [Product Quality Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Product-Quality-Engineer_JR2023432) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 918 | [Senior ATE Test Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-ATE-Test-Development-Engineer_JR2025678) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 919 | [Senior Hardware System Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Hardware-System-Validation-Engineer_JR2026000) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 920 | [Senior Hardware Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Hardware-Test-Engineer_JR2031484) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 921 | [Senior Hardware Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Raanana/Senior-Hardware-Validation-Engineer_JR2027906) | 실리콘/시스템 검증·테스트 | - | 2 Locations |
| 922 | [Senior High-Speed IO Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-High-Speed-IO-Validation-Engineer_JR2019306) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 923 | [Senior High-Speed IO Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-High-Speed-IO-Validation-Engineer_JR2001888) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 924 | [Senior IC System Level Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-IC-System-Level-Test-Engineer_JR2031467) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 925 | [Senior Post Silicon ATE Test Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Post-Silicon-ATE-Test-Development-Engineer_JR2023084) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 926 | [Senior Post Silicon HSIO Bringup Lead](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Post-Silicon-HSIO-Bringup-Lead_JR2016435) | 실리콘/시스템 검증·테스트 | - | 2 Locations |
| 927 | [Senior Product Quality Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Product-Quality-Engineer_JR2019253) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 928 | [Senior Product Quality Manager](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Product-Quality-Manager_JR2024516) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 929 | [Senior Product Quality Manager](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Product-Quality-Manager_JR2024517-1) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 930 | [Senior Product Quality and Reliability Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Product-Quality-and-Reliability-Engineer_JR2024867) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 931 | [Senior Silicon Product Definition Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Silicon-Product-Definition-Engineer_JR2026056) | 실리콘/시스템 검증·테스트 | - | India, Bengaluru |
| 932 | [Senior Site Reliability Engineer - Infrastructure](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Senior-Site-Reliability-Engineer---Infrastructure_JR2027831) | 실리콘/시스템 검증·테스트 | - | 2 Locations |
| 933 | [Senior Site Reliability Engineer – Backup and Data Protection](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Site-Reliability-Engineer---Backup-and-Data-Protection_JR2031312) | 실리콘/시스템 검증·테스트 | - | India, Bengaluru |
| 934 | [Senior Software Development Engineer in Test - SDET](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Development-Engineer-in-Test---SDET_JR2030644) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 935 | [Senior Software Development Engineer in Test, Confidential Computing - SDET](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Software-Development-Engineer-in-Test--Confidential-Computing---SDET_JR2030632) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 936 | [Senior Software QA Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Bengaluru/Senior-Software-QA-Engineer_JR2028491) | 실리콘/시스템 검증·테스트 | - | India, Bengaluru |
| 937 | [Senior Software Test Developer, SDET - Robotics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Senior-Software-Test-Developer--SDET---Robotics_JR2024853) | 실리콘/시스템 검증·테스트 | - | China, Shanghai |
| 938 | [Senior Software Test Development Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-Software-Test-Development-Engineer_JR2012897) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 939 | [Senior System Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Senior-System-Validation-Engineer_JR2009084) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 940 | [Senior Test Infrastructure Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Senior-Test-Infrastructure-Engineer_JR2023429) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 941 | [Silicon Validation Engineer (RDSS Intern)](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Taiwan-Taipei/Silicon-Validation-Engineer--RDSS-Intern-_JR2026767) | 실리콘/시스템 검증·테스트 | - | Taiwan, Taipei |
| 942 | [Software QA Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Palestine-Rawabi/Software-QA-Engineer_JR2030239) | 실리콘/시스템 검증·테스트 | - | Palestine, Rawabi |
| 943 | [Software Test Developer - Robotics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/India-Pune/Software-Test-Developer---Robotics_JR2030860) | 실리콘/시스템 검증·테스트 | - | India, Pune |
| 944 | [Software Test Developer, SDET - Robotics](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/China-Shanghai/Software-Test-Developer--SDET---Robotics_JR2024862) | 실리콘/시스템 검증·테스트 | - | China, Shanghai |
| 945 | [Solution Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Solution-Validation-Engineer_JR2027031) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 946 | [Staff Site Reliability Operations](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Canada-Toronto/Staff-Site-Reliability-Operations_JR2028170) | 실리콘/시스템 검증·테스트 | - | Canada, Toronto |
| 947 | [System Debug Lead Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/System-Debug-Lead-Engineer_JR1996871) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 948 | [System Level Test Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/System-Level-Test-Engineer_JR2026649) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 949 | [System Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/System-Validation-Engineer_JR2011194) | 실리콘/시스템 검증·테스트 | - | Israel, Yokneam |
| 950 | [Systems Validation Engineer](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-CA-Santa-Clara/Systems-Validation-Engineer_JR2002546) | 실리콘/시스템 검증·테스트 | - | US, CA, Santa Clara |
| 951 | [Technical Lead - ADAS Test Bench](https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Germany-Munich/Technical-Lead---ADAS-Test-Bench_JR2028407) | 실리콘/시스템 검증·테스트 | - | Germany, Munich |
