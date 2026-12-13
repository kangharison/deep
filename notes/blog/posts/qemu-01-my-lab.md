# [QEMU] 1. 내 랩 소개 — 자료 묶음 (본문은 직접 작성)

- 작성: 2026-12-13
- 로드맵: [[tistory-career-roadmap]] §2.4-1, §6 1주차
- 예정 글 제목: `[QEMU][디바이스는 무엇을 하는가] 1. QEMU + 커널 디버깅 랩 만들기`
- 이 문서는 **글 본문이 아니다.** 사실 확인된 재료(경로·명령·실제 출력)만 모았다. 문장은 직접 쓴다.
- 아래 사실은 모두 2026-12-13에 `company/qemu-debug/`에서 직접 확인했다.

---

## 1. 이 글이 답할 질문 (하나만 고르기)

- 후보 A: "SSD 없이 NVMe 드라이버를 한 줄씩 멈춰 보려면 무엇이 필요한가?"
- 후보 B: "직접 빌드한 커널과 QEMU로, 전원 ON부터 `/dev/nvme0n1`까지를 어떻게 관찰하나?"

이 글은 이후 [Linux Boot]·[Linux Kernel]·[QEMU] 시리즈 실습의 공통 기반이다. 다른 글에서는 "환경은 QEMU 1편 참고"로 링크한다.

## 2. 한 장 그림 재료

```
 호스트 (Linux 7.0, x86_64)
 ┌───────────────────────────────────────────────────────────┐
 │ qemu-11.1.2/build/qemu-system-x86_64  (-accel tcg, -s)     │
 │   ├─ SeaBIOS → bzImage(-kernel) + initramfs(-initrd)       │
 │   ├─ -device nvme  ←── nvme.img (raw 파일 = 가상 SSD)       │
 │   └─ gdbstub :1234 ◄────────── gdb vmlinux (게스트 커널)     │
 │                                                           │
 │ gdb --args qemu-system-x86_64 ...  (QEMU 프로세스 자체)    │
 └───────────────────────────────────────────────────────────┘
   게스트 쪽 디버깅 = gdbstub(-s)      디바이스 쪽 디버깅 = QEMU를 gdb로 실행
```

그릴 때 핵심: **디버거가 두 개**다. 게스트 커널(`nvme_probe`)을 멈추는 gdb와, QEMU의 NVMe 에뮬레이션(`nvme_mmio_write`)을 멈추는 gdb. 이것이 이 랩의 특징이다 (6편 MSI-X 추적에서 둘을 동시에 씀).

## 3. 랩 구성 사실표 (확인 완료)

| 항목 | 값 | 근거 |
|---|---|---|
| QEMU | 11.1.2 tarball, git 관리. `x86_64-softmmu`만 빌드 | `qemu-debug/qemu-11.1.2/build/config-host.mak` `TARGET_DIRS=x86_64-softmmu` |
| QEMU 커밋 | `4fc49f46dc` 릴리스 위에 내 패치 2개: `045e8fd98f` (multi-PF SR-IOV), `43e5e6baec` (NSSR) | `git -C qemu-11.1.2 log` |
| 커널 | Linux 7.2 (`8d3ae59288f1`) | `git -C linux-7.2 log` |
| 커널 디버그 옵션 | `CONFIG_DEBUG_INFO=y`, `CONFIG_DEBUG_INFO_DWARF5=y`, `CONFIG_GDB_SCRIPTS=y` (→ `vmlinux-gdb.py` 생성됨) | `linux-7.2/.config` |
| NVMe 빌트인 | `CONFIG_NVME_CORE=y`, `CONFIG_BLK_DEV_NVME=y` (모듈 아님 → initramfs에 .ko 불필요) | 같음 |
| SR-IOV | `CONFIG_PCI_IOV=y` | 같음 |
| KASLR | `CONFIG_RANDOMIZE_BASE=y` **이지만** 부팅 인자에 `nokaslr` → gdb 심볼 주소가 그대로 맞음 | `run-qemu.sh` |
| 가속 | `-accel tcg` (KVM 아님) | `run-qemu.sh` |
| initramfs | 정적 busybox 1개 + `/init` 셸 스크립트 | `initramfs/bin/busybox` (statically linked) |
| 가상 SSD | `nvme.img` raw 파일 → `-device nvme,drive=nvm0,serial=deadbeef` | `run-qemu.sh` |

> 글에 쓸 때 확인할 것: **왜 TCG인가?** 이 머신에서 KVM을 안 쓴 이유를 본인 말로 적기 (예: 결정적 실행·gdb 단일 스텝 편의 등). 이유를 추측으로 쓰지 말고 직접 KVM으로 바꿔 차이를 본 뒤 쓰는 것을 권장.

## 4. 실습 순서와 실제 출력

### 4.1 기본 부팅 (`run-qemu.sh`)

```bash
cd ~/company/qemu-debug && ./run-qemu.sh
```

스크립트 핵심 (전문은 `qemu-debug/run-qemu.sh`):

```
qemu-system-x86_64 -accel tcg -smp 4 -m 1024 \
  -kernel linux-7.2/arch/x86/boot/bzImage -initrd initramfs.cpio.gz \
  -append "console=ttyS0 earlyprintk=serial,ttyS0 nokaslr no_hash_pointers panic=-1" \
  -drive file=nvme.img,if=none,id=nvm0,format=raw \
  -device nvme,drive=nvm0,serial=deadbeef,id=nvme0 \
  -nographic -no-reboot -s [-S]
```

부팅 인자 설명 재료:

| 인자 | 의미 |
|---|---|
| `console=ttyS0` + `-nographic` | 커널 로그를 시리얼로 → 호스트 터미널에 그대로 |
| `earlyprintk=serial,ttyS0` | 콘솔 드라이버가 뜨기 전(압축 해제 단계) 로그까지 보기 |
| `nokaslr` | 커널 주소 랜덤화 끔 → gdb breakpoint가 맞는 주소에 걸림 |
| `no_hash_pointers` | `%p` 포인터를 해시하지 않고 실제 주소로 출력 |
| `panic=-1` + `-no-reboot` | 패닉 시 즉시 재부팅 시도 → QEMU 종료 (무한 재부팅 방지) |
| `-s` | gdbstub을 tcp:1234에 염 |
| `-S` (`./run-qemu.sh gdb`) | 첫 명령어 실행 전 CPU 정지 → gdb 연결 대기 |

실제 출력 (`qemu-debug/boot-7.2.log`에서 발췌, 글에는 직접 다시 찍은 것을 쓸 것):

```
SeaBIOS (version rel-1.17.0-0-gb52ca86e094d-prebuilt.qemu.org)
...
No EFI environment detected.
early console in extract_kernel
...
[    1.393390] nvme nvme0: pci function 0000:00:04.0
[    1.433904] nvme nvme0: 4/0/0 default/read/poll queues
...
================ USERSPACE REACHED ================
[block devices]
loop0    loop2    loop4    loop6    nvme0n1
loop1    loop3    loop5    loop7    sr0
[nvme]
nvme0
```

포인트로 쓸 만한 것:
- `4/0/0 default/read/poll queues` → `-smp 4`라서 I/O 큐가 4개. `-smp`를 바꾸면 이 숫자가 바뀐다 (직접 바꿔서 캡처하면 좋은 실험).
- `early console in extract_kernel` → `earlyprintk` 덕분에 보이는 줄. [Linux Boot] 3편(압축 해제)으로 링크.
- `0000:00:04.0` → [Linux Boot] 5편(PCIe 열거)으로 링크.

### 4.2 게스트 커널 gdb (`nvme_probe`에서 멈추기)

```bash
cd ~/company/qemu-debug && ./run-qemu.sh gdb
```

```bash
cd ~/company/qemu-debug/linux-7.2 && gdb vmlinux -ex "target remote :1234" -ex "b nvme_probe" -ex "c"
```

- `vmlinux-gdb.py` 자동 로드에 `add-auto-load-safe-path`가 필요할 수 있음 → 실제로 경고가 뜨는지 확인 후 글에 기록.
- 멈춘 뒤 찍을 것: `bt` (콜체인: `pci_device_probe` → `local_pci_probe` → `nvme_probe` 형태인지 직접 확인), `lx-dmesg`.

### 4.3 QEMU(디바이스) 쪽 gdb

```bash
cd ~/company/qemu-debug && gdb --args qemu-11.1.2/build/qemu-system-x86_64 -accel tcg -smp 4 -m 1024 -kernel linux-7.2/arch/x86/boot/bzImage -initrd initramfs.cpio.gz -append "console=ttyS0 nokaslr" -drive file=nvme.img,if=none,id=nvm0,format=raw -device nvme,drive=nvm0,serial=deadbeef -nographic -no-reboot
```

- 걸어 볼 곳: `b nvme_mmio_write` (게스트의 BAR0 쓰기 = 레지스터/doorbell), `b nvme_process_sq`.
- 이 실습은 [QEMU] 3편의 예고편으로만 짧게. 자세한 내용은 `deep/analysis/kernel/nvme-io-path/06_qemu_nvme_device_emulation.md`.

### 4.4 QEMU trace (gdb 없이 보기)

```bash
cd ~/company/qemu-debug && ./run-qemu.sh -trace "pci_nvme_*" 2>&1 | head -50
```

> 주의: `run-qemu.sh`는 `$1`만 보고 나머지 인자를 넘기지 않는다. 위 명령은 그대로는 동작하지 않으니, 스크립트에 `"$@"` 전달을 추가하거나 QEMU 명령을 직접 실행할 것. (이 사실 자체가 글의 "헷갈렸던 점" 재료.)

### 4.5 다른 시나리오 스크립트 (소개만)

| 스크립트 | 무엇 |
|---|---|
| `run-q8.sh` | `-smp 8`, `nvme-subsys` + `nvme-ns`(nvmsetid=1), `max_ioqpairs=16` — NVM Set/큐 격리 실험용 |
| `run-qemu-multi.sh`, `run-multi.sh` | 여러 namespace/디바이스 |
| `run-scenario.sh`, `run-soak.sh` | 큐 삭제·재생성 반복 등 장시간 시나리오 |
| `run-user.sh` | 유저 도구(`csqtool`) 실험 |

글 1편에서는 "이 랩 위에 이런 실험들을 얹는다" 수준으로만 언급하고 상세는 각 편으로 미룬다.

## 5. 직접 해 볼 빌드 재현 (글에 넣을지 선택)

- 커널: `make defconfig` 후 위 표의 옵션 켜기 → `make -j$(nproc) bzImage`. 실제로 어떤 순서로 config를 만들었는지는 기록이 없다 → **다시 해 보고 쓴 것만 쓰기.**
- QEMU: `./configure --target-list=x86_64-softmmu` → `make -j`. (`config.status`에 원래 인자가 남아 있지 않음 — 재현 시 사용한 명령을 기록해 둘 것.)
- initramfs: `initramfs/`에 정적 busybox + `/init` → `find . | cpio -o -H newc | gzip > ../initramfs.cpio.gz`.

## 6. 헷갈리기 쉬운 점 (정리 섹션 재료)

1. `CONFIG_RANDOMIZE_BASE=y`인데 gdb가 맞는 이유 → `nokaslr`.
2. NVMe 드라이버를 빌트인으로 둬서 initramfs에 모듈을 넣지 않아도 `nvme0n1`이 보인다.
3. TCG는 느리다. 부팅 타임스탬프(`[1.39]`)는 실기와 비교용이 아니다.
4. `-S`로 멈춘 상태에서 gdb `c`를 하지 않으면 SeaBIOS 출력조차 안 나온다.

## 7. 링크할 다음 글 / 참고

- 다음 글: [Linux Boot] 1 전체 지도 (`deep/analysis/kernel/nvme-io-path/12_e2e_boot_to_first_io.md` §1)
- QEMU 문서: `docs/system/devices/nvme.rst` (`qemu-11.1.2/docs/system/devices/nvme.rst`)
- 커널 문서: `Documentation/process/debugging/gdb-kernel-debugging.rst` (v7.2 트리에서 위치 확인 후 링크)
- 메모리 노트: QEMU+kernel co-dev lab

## 8. 초안 검증 체크리스트 (글을 쓴 뒤 Claude에게 맡길 것)

- [ ] 명령어가 실제로 실행되는지 (특히 4.4 인자 전달)
- [ ] 출력이 **내가 이번에 찍은 것**인지 (`boot-7.2.log` 복사본이 아닌지)
- [ ] 커널/QEMU 버전·커밋 해시 일치
- [ ] gdb `bt` 콜체인 함수명이 v7.2 코드와 일치
- [ ] 패치 2개(`045e8fd98f`, `43e5e6baec`)를 언급한다면 [Dev Log] D1·D2 글로 링크
