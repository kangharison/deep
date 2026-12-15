# AWS Nitro의 I/O 경로 분석

- 작성: 2026-12-15
- 관련: [[nitro-io-stack-jd-roadmap]] (JD 분석과 로드맵), [[daily-log]], [[nvme-sriov-qemu-vs-kernel]], [[13_dma_and_iommu]], [[14_interrupt_and_completion]], [[15_spdk_vs_kernel_comparison]]
- 목적: Nitro에서 게스트의 I/O 한 건이 어디를 거쳐 가는지를 공개 자료로 확인할 수 있는 만큼 정리하고, 각 구간을 로컬에 있는 오픈소스 코드와 대응시킨다.

## 출처

| 번호 | 자료 | 주소 |
|---|---|---|
| S1 | 백서 *The Security Design of the AWS Nitro System* — 구성 요소 | https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-components-of-the-nitro-system.html |
| S2 | 같은 백서 — EBS 볼륨 연결 과정 | https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/putting-the-pieces-together-ebs-volume-attachment.html |
| S3 | 같은 백서 — Nitro의 변천 | https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/the-nitro-system-journey.html |
| S4 | EBS 사용자 안내서 — NVMe로 보이는 EBS 볼륨 | https://docs.aws.amazon.com/ebs/latest/userguide/nvme-ebs-volumes.html |
| S5 | EBS 사용자 안내서 — NVMe 장치와 볼륨 대응 | https://docs.aws.amazon.com/ebs/latest/userguide/identify-nvme-ebs-device.html |
| S6 | EBS 사용자 안내서 — NVMe I/O 타임아웃 | https://docs.aws.amazon.com/ebs/latest/userguide/timeout-nvme-ebs-volumes.html |
| S7 | EBS 사용자 안내서 — Provisioned IOPS(io2 Block Express) | https://docs.aws.amazon.com/ebs/latest/userguide/provisioned-iops.html |
| S8 | EC2 사용자 안내서 — SSD 인스턴스 스토어 | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ssd-instance-store.html |
| S9 | EC2 사용자 안내서 — torn write prevention 블록 크기 | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/supported-block-sizes.html |
| S10 | EC2 사용자 안내서 — ENA | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/enhanced-networking-ena.html |
| S11 | EC2 사용자 안내서 — ENA Express | https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ena-express.html |
| S12 | Brooker 외, *Millions of Tiny Databases* (Physalia), NSDI 2020 | https://www.usenix.net/system/files/nsdi20-paper-brooker.pdf |
| S13 | Amazon 채용 공고(LibNVMe, ENA 등). 수집본은 [[nitro-io-stack-jd-roadmap]] §3 | — |

S1~S5, S8, S10은 2026-12-15에 원문을 읽었다. S6, S7, S9, S11, S12는 검색 결과의 요약으로 확인했다. 원문을 끝까지 읽지 않았으므로 숫자를 인용할 때는 다시 확인한다.

## 근거 등급

이 문서의 모든 주장에 아래 표시 중 하나를 붙였다. Nitro 카드의 펌웨어와 EBS 서버는 비공개라서, 표시 없이 읽으면 사실과 추정이 섞인다.

| 표시 | 뜻 |
|---|---|
| **[공개]** | AWS 문서나 논문에 적혀 있다 |
| **[코드]** | 로컬 소스에서 직접 확인했다 |
| **[추론]** | 공개 사실과 SR-IOV·KVM의 일반 동작에서 끌어낸 것이다. Nitro가 실제로 그렇게 한다는 확인은 없다 |
| **[미공개]** | 공개 자료에서 찾지 못했다 |

---

## 0. 요약

1. Nitro는 장치 모델을 호스트 CPU에서 **Nitro 카드**(별도 SoC)로 옮긴 구조다. 게스트가 보는 장치는 PCIe SR-IOV 가상 기능(VF)이고, 블록 스토리지는 NVMe, 네트워크는 ENA 인터페이스다. [공개 S1]
2. 하이퍼바이저는 VF를 VM에 붙이고 핫플러그 이벤트를 보내는 일만 한다. 네트워크 스택, 파일 시스템, 주변 장치 드라이버가 없다. [공개 S1]
3. I/O 경로는 세 가지다: **EBS**(NVMe VF → 카드에서 암호화 → 네트워크 → EBS 서버), **인스턴스 스토어**(NVMe VF → 카드에서 암호화 → 호스트의 SSD), **네트워크**(ENA VF → 카드의 VPC 처리 → 물리 네트워크).
4. 게스트는 표준 NVMe 드라이버와 ENA 드라이버만 쓴다. Nitro 전용 처리는 커널 NVMe 드라이버의 48비트 DMA quirk 정도다. [코드]
5. 오픈소스로 가장 가까운 대응물은 **SPDK의 vfio-user NVMe + NVMe-oF 이니시에이터**다. 다만 그쪽은 장치 모델이 호스트 CPU에서 돌고 게스트 메모리를 공유 매핑으로 읽는다. Nitro는 카드가 PCIe 너머에서 DMA로 읽는다. 이 차이가 설계의 핵심이다.

---

## 1. 전체 그림

```
   ┌──────────────────────── 인스턴스 (게스트) ────────────────────────┐
   │  애플리케이션                                                      │
   │    │ read/write, io_uring              │ socket                    │
   │  블록 계층(blk-mq)                    네트워크 스택                │
   │    │                                   │                           │
   │  nvme 드라이버 (표준)                 ena 드라이버                 │
   │    │ SQ/CQ는 게스트 메모리              │ Tx/Rx SQ·CQ, LLQ         │
   └────┼───────────────────────────────────┼───────────────────────────┘
        │ 도어벨 MMIO, MSI-X                │ 도어벨 MMIO, MSI-X
   ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
   Nitro 하이퍼바이저: VF 할당, 핫플러그 이벤트, CPU·메모리 분할만.
   데이터 경로에는 끼지 않는다.
   ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─│─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─
        │ PCIe (SR-IOV VF)                  │ PCIe (SR-IOV VF)
   ┌────▼──────────┐  ┌──────────────┐  ┌───▼───────────┐  ┌────────────┐
   │ EBS용 카드    │  │ 로컬 NVMe용  │  │ VPC용 카드    │  │ Nitro      │
   │ NVMe 처리     │  │ 카드         │  │ ENA 처리      │  │ 컨트롤러   │
   │ AES-256 XTS   │  │ XTS-AES-256  │  │ VPC 데이터    │  │ (제어 평면 │
   │ 원격 프로토콜 │  │              │  │ 평면, 암호화  │  │  관문)     │
   └────┬──────────┘  └──────┬───────┘  └───┬───────────┘  └────────────┘
        │ 네트워크(SRD 등)   │ 호스트 내부   │ 네트워크
   ┌────▼──────────┐  ┌──────▼───────┐  ┌───▼───────────┐
   │ EBS 서버      │  │ NVMe SSD     │  │ 다른 인스턴스 │
   │ (복제)        │  │ (Nitro SSD)  │  │ ·서비스       │
   └───────────────┘  └──────────────┘  └───────────────┘
```

### 1.1 구성 요소 [공개 S1, S3]

| 구성 요소 | 하는 일 |
|---|---|
| Nitro 컨트롤러 | 주 카드. 하드웨어 신뢰의 기점이고, 다른 카드와 펌웨어를 관리한다. 호스트와 EC2·EBS·VPC 제어 평면 사이의 유일한 관문이다 |
| VPC용 카드 | 네트워킹. 게스트에는 ENA로 보인다 |
| EBS용 카드 | 원격 볼륨. 게스트에는 NVMe로 보인다 |
| 로컬 NVMe 스토리지용 카드 | 인스턴스 스토어. 게스트에는 NVMe로 보인다 |
| Nitro 하이퍼바이저 | KVM 기반의 작은 VMM. 컨트롤러의 명령으로 VM을 시작·정지하고, CPU와 메모리를 나누고, VF를 VM에 할당한다 |

- I/O 카드들은 컨트롤러와 같은 SoC, 같은 기본 펌웨어를 쓴다. 호스트와는 PCIe로 연결된다. [공개 S1]
- 카드의 PCIe 기능 하나를 SR-IOV로 여러 VF로 나눠 VM에 할당한다. [공개 S1]
- 2017년 C5부터 Xen의 Dom0가 없어졌다. Dom0가 하던 장치 모델 작업이 카드로 옮겨졌다. [공개 S3]
- 베어메탈 인스턴스는 같은 카드의 물리 기능(PF)을 직접 본다. 하이퍼바이저만 빠질 뿐 I/O 인터페이스는 같다. [공개 S2]

---

## 2. 경로 1 — EBS (원격 블록 스토리지)

### 2.1 볼륨이 붙는 과정 (제어 경로) [공개 S2]

| 단계 | 누가 | 무엇을 |
|---|---|---|
| 1 | 고객 | `AttachVolume` 호출. IAM 인증·인가 |
| 2 | EC2·EBS 제어 평면 | 요청 처리 후 Nitro 컨트롤러의 암호화된 API를 호출 |
| 3 | EC2 제어 평면 | EBS용 카드의 PCIe 자원을 할당. VM이면 NVMe VF, 베어메탈이면 NVMe PF |
| 4 | EBS 제어 평면 | EBS 서버 접속 정보와 암호화된 볼륨 데이터 키를 전달 |
| 5 | AWS KMS | 고객 권한을 확인하고 데이터 키를 복호화한 뒤, 그 호스트의 공개 키로 다시 암호화해 전달 |
| 6 | EBS용 카드 | 키를 복호화해 휘발성 메모리에만 둔다. 볼륨이 붙어 있는 동안만 유지 |
| 7 | 컨트롤러 → 하이퍼바이저 | PCIe로 메시지를 보내 VF를 인스턴스에 할당하게 한다. 하이퍼바이저가 VM에 가상 핫플러그 이벤트를 보낸다. 베어메탈은 카드가 PCIe 핫플러그 이벤트를 호스트 CPU에 직접 보낸다 |
| 8 | 게스트 | 새 NVMe 블록 장치를 발견한다 |

게스트 쪽에서 이 과정은 PCIe 핫플러그로 보인다. 리눅스에서는 `qemu-debug/linux-7.2/drivers/pci/hotplug/pciehp_hpc.c:728`의 `pciehp_ist()`가 슬롯 이벤트를 받아 장치를 탐색하고, 이어서 `linux-study/drivers/nvme/host/pci.c`의 probe가 돈다. [코드, Nitro가 pciehp 경로를 쓴다는 것은 추론]

### 2.2 I/O 한 건의 경로 (데이터 경로)

| 단계 | 위치 | 동작 | 등급 |
|---|---|---|---|
| 1 | 게스트 커널 | 블록 요청을 NVMe 명령으로 만든다. `nvme_queue_rq()` — `linux-study/drivers/nvme/host/pci.c:2222` | [코드] |
| 2 | 게스트 커널 | SQ 엔트리를 게스트 메모리의 큐에 복사한다. `nvme_sq_copy_cmd()` — `pci.c:1369` | [코드] |
| 3 | 게스트 → VF | SQ tail 도어벨을 쓴다. `nvme_write_sq_db()` — `pci.c:1346`. VF의 BAR가 게스트에 직접 매핑돼 있으면 이 쓰기는 VM exit 없이 카드에 도달한다 | [코드] + [추론] |
| 4 | EBS용 카드 | 게스트 메모리에서 SQ 엔트리와 데이터(PRP가 가리키는 페이지)를 DMA로 읽는다. 카드의 펌웨어가 NVMe 명령을 처리한다 | [공개 S2: 펌웨어가 NVMe 명령 처리] + [추론: DMA 방식] |
| 5 | EBS용 카드 | 데이터를 AES-256 XTS로 암호화한다. 데이터가 카드를 떠나기 전에 한다 | [공개 S2] |
| 6 | EBS용 카드 → 네트워크 | SoC의 네트워크 인터페이스로 EBS 서비스와 통신한다. io2 Block Express는 SRD(Scalable Reliable Datagram) 프로토콜을 쓰고, SRD 로직이 EBS용 카드에서 돈다 | [공개 S2, S7] |
| 7 | EBS 서버 | 볼륨 데이터를 복제해 저장한다. 논문은 체인 복제(주 서버 + 복제본)와 설정 저장소 Physalia를 설명한다 | [공개 S12] |
| 8 | EBS용 카드 → 게스트 | 응답을 받아 CQ 엔트리를 게스트 메모리에 쓰고 MSI-X 인터럽트를 올린다 | [추론] |
| 9 | 게스트 커널 | `nvme_irq()` — `pci.c:2490`가 CQ를 훑어 요청을 완료한다 | [코드] |

gp2·gp3 같은 다른 볼륨 유형이 카드와 EBS 서버 사이에서 어떤 프로토콜을 쓰는지는 찾지 못했다. [미공개]

### 2.3 게스트에서 보이는 것

| 항목 | 내용 | 등급 |
|---|---|---|
| 장치 이름 | `/dev/nvme0n1`, `/dev/nvme1n1` … 볼륨마다 컨트롤러 번호가 다르다. 탐색 순서대로 이름이 붙어서 블록 장치 매핑 순서와 다를 수 있다 | [공개 S4, S5] |
| PCI ID | 벤더 `0x1d0f`. 로컬 `pci.ids`에 `1d0f:8061`이 "NVMe EBS Controller"로 올라 있다 | [공개 S5] + [코드] |
| Identify Controller | 모델 `Amazon Elastic Block Store`, 일련번호 = 볼륨 ID(`vol-…`) | [공개 S5] |
| 벤더 고유 영역 | Identify Controller의 384~4095바이트에 블록 장치 매핑 이름(`/dev/sdf` 등)이 들어 있다. `ebsnvme-id`나 `nvme id-ctrl -V`로 읽는다 | [공개 S5] |
| 드라이버 | 표준 NVMe 드라이버 | [공개 S5] |
| DMA 제한 | 커널이 Amazon NVMe 장치(`0x0061`, `0x0065`, `0x8061`, `0xcd00`~`0xcd02`)에 `NVME_QUIRK_DMA_ADDRESS_BITS_48`을 걸어 DMA 마스크를 48비트로 낮춘다. 표는 `linux-study/drivers/nvme/host/pci.c:5767`, 적용은 `:5142` | [코드] |
| 타임아웃 | 리눅스 기본 30초. AWS는 `nvme_core.io_timeout`을 크게 잡도록 권한다 | [공개 S6] |

48비트 quirk가 들어간 이유(커밋 메시지)는 확인하지 않았다.

타임아웃 권고가 뜻하는 바: 로컬 SSD는 응답이 30초를 넘으면 고장으로 봐도 되지만, 원격 볼륨은 네트워크나 서버 쪽 사정으로 I/O가 오래 걸릴 수 있다. 게스트가 먼저 포기하고 컨트롤러를 리셋하면 볼륨을 잃는다. `nvme_timeout()`(`pci.c:2828`)이 어떤 순서로 abort와 리셋을 하는지 알아야 이 권고를 설명할 수 있다. [추론]

### 2.4 성능 수치 [공개 S7]

| 항목 | io2 Block Express |
|---|---|
| 볼륨당 최대 IOPS | 256,000 (Nitro 인스턴스에서. 다른 인스턴스는 32,000) |
| 볼륨당 최대 처리량 | 4,000 MB/s |
| 최대 용량 | 64 TiB |
| 평균 지연 | 16 KiB I/O에서 500 µs 미만 (설계 목표) |

500 µs 안에 게스트 스택, PCIe, 카드 펌웨어, 암호화, 네트워크 왕복, EBS 서버의 복제 쓰기가 모두 들어간다. 각 구간이 얼마씩 쓰는지는 공개되지 않았다. [미공개]

---

## 3. 경로 2 — 인스턴스 스토어 (로컬 NVMe)

```
게스트 nvme 드라이버 ─▶ NVMe VF ─▶ 로컬 NVMe용 카드 ─▶ 호스트에 장착된 NVMe SSD
                                    (XTS-AES-256)
```

| 항목 | 내용 | 등급 |
|---|---|---|
| 게스트 인터페이스 | NVMe. 하이퍼바이저가 인스턴스 스토어용 NVMe VF를 VM에 할당한다 | [공개 S1] |
| PCI ID | 로컬 `pci.ids`에 `1d0f:cd01`이 "NVMe SSD Controller"로 올라 있다 | [코드] |
| 암호화 | XTS-AES-256. 인스턴스의 하드웨어 모듈에서 한다. 키는 그 모듈이 만들고 장치마다 다르다 | [공개 S8] |
| 키 수명 | 인스턴스를 정지·종료하면 키를 없앤다. 끌 수 없고 고객 키도 못 쓴다 | [공개 S8] |
| 규격 | NVMe 1.0e 준수 | [공개 S8] |
| TRIM | 일부 인스턴스 유형에서 지원 | [공개 S8] |
| 성능 주의 | 볼륨이 찰수록 쓰기 IOPS가 떨어진다(가비지 컬렉션, 쓰기 증폭). 4,096바이트 배수가 아니거나 정렬이 안 맞는 쓰기는 더 느리다. 10%를 파티션하지 않고 남겨 두라고 권한다 | [공개 S8] |
| torn write 방지 | 4·8·16 KiB 블록. Nitro SSD를 쓰는 I 계열(I4i, Im4gn, Is4gen, I7i, I7ie, I8g, I8ge 등) | [공개 S9] |

EBS 경로와 다른 점은 네트워크 구간이 없다는 것이다. 카드가 게스트와 SSD 사이에 있으므로 다음을 카드에서 할 수 있다. [추론]

- 암호화(위 표에서 확인됨)
- SSD 하나를 여러 인스턴스에 나눠 주기
- 인스턴스가 쓸 수 있는 I/O 양 제한

공고는 LibNVMe 팀을 EC2 인스턴스의 로컬·원격 스토리지에 대한 고객 대면 프런트엔드로 설명하고, HW/SW 공동 설계와 성능 최적화를 강조한다. [공개 S13] 게스트가 보는 NVMe 컨트롤러의 동작을 구현하는 층으로 읽힌다. [추론]

Nitro SSD의 FTL이 어디서 도는지, 카드와 SSD 사이의 인터페이스가 무엇인지는 찾지 못했다. [미공개]

---

## 4. 경로 3 — 네트워크 (ENA)

### 4.1 게스트 쪽 [코드]

코드는 `qemu-debug/linux-7.2/drivers/net/ethernet/amazon/ena/`(C 파일 합계 10,438줄), 설명은 `qemu-debug/linux-7.2/Documentation/networking/device_drivers/ethernet/amazon/ena.rst`에 있다.

| 항목 | 내용 | 위치 |
|---|---|---|
| PCI ID | PF `0x0ec2`, LLQ PF `0x1ec2`, VF `0xec20`, LLQ VF `0xec21` | `ena_pci_id_tbl.h:14` 이하 |
| 관리 경로 | Admin Queue로 명령을 보내고, AENQ로 장치가 보내는 비동기 알림(링크 변화, keep-alive 등)을 받는다 | `ena_com.c:1974` `ena_com_admin_init()`, `:2301` `ena_com_aenq_intr_handler()` |
| 데이터 경로 | Tx·Rx Submission Queue와 각각에 딸린 Completion Queue. 연속된 물리 메모리의 디스크립터 링이다 | `ena.rst:124` |
| 송신 | `ena_start_xmit()` → `ena_com_prepare_tx()` → 도어벨 | `ena_netdev.c:2622`, `ena_eth_com.c:388`, `ena_eth_com.h:152` |
| 수신·완료 | MSI-X → `ena_intr_msix_io()` → NAPI `ena_io_poll()` → `ena_clean_rx_irq()` | `ena_netdev.c:1537`, `:1449`, `:1196` |
| 큐 방식 | 다중 큐. 큐 쌍(Tx+Rx)마다 MSI-X 벡터 하나, 관리용(ACQ·AENQ)으로 하나 더 | `ena.rst:169` |

**LLQ(Low Latency Queue).** 일반 방식에서는 Tx SQ가 게스트 메모리에 있고 장치가 디스크립터와 패킷을 가져간다. LLQ 방식에서는 드라이버가 디스크립터와 패킷의 앞 96바이트를 장치의 메모리 공간에 직접 밀어 넣는다. write-combine으로 매핑한 전용 BAR를 쓴다. 나머지 페이로드만 장치가 가져간다(`ena.rst:141`, 구현은 `ena_eth_com.c:47` `ena_com_write_bounce_buffer_to_dev()`). [코드]

LLQ가 있는 이유: 카드가 패킷 헤더를 보려면 게스트 메모리를 DMA로 읽어야 한다. 헤더를 미리 받아 두면 그 읽기 한 번이 줄고, 카드는 헤더만으로 전달 결정을 시작할 수 있다. [추론]

NVMe와 구조가 닮았다. Admin 큐와 I/O 큐 쌍, 도어벨, MSI-X로 이뤄져 있고, 차이는 Rx 버퍼를 게스트가 미리 채워 준다는 점과 LLQ다.

### 4.2 카드 쪽

| 항목 | 내용 | 등급 |
|---|---|---|
| 역할 | VPC 네트워킹. 고객 데이터가 인스턴스와 가상 I/O 장치 사이를 직접 오간다 | [공개 S1] |
| 암호화 | 최근 세 세대의 VPC용 카드는 지원되는 호스트 사이의 VPC 트래픽을 암호화한다. 일부 인스턴스 유형은 AES-256-GCM | [공개 S1] |
| ENA Express | SRD를 써서 단일 흐름 대역폭을 5 Gbps에서 25 Gbps로 올린다. 혼잡 제어, 다중 경로, 패킷 순서 복원을 카드가 한다. 양쪽 모두 켜져 있어야 하고 TCP나 UDP여야 한다 | [공개 S11] |
| VPC 처리의 세부 | 캡슐화, 보안 그룹, 라우팅, 속도 제한을 카드 안에서 어떻게 구현하는지 | [미공개] |

SRD는 TCP와 달리 패킷 순서를 보장하지 않고 여러 경로로 뿌린 뒤 위 계층이 순서를 맞춘다. [공개, AWS 블로그의 검색 요약으로 확인] EBS(io2 Block Express)와 ENA Express가 같은 전송 계층을 쓴다는 점이 스토리지 경로와 네트워크 경로의 접점이다.

---

## 5. 하이퍼바이저는 무엇을 하나

**하는 일** [공개 S1]: 컨트롤러의 명령으로 VM 시작·정지, 하드웨어 가상화로 CPU·메모리 분할, VF를 VM에 할당, GPU 같은 가속기 할당, 하드웨어 오류 복구, 실행 중인 인스턴스를 유지한 채 자신을 교체(live update).

**없는 것** [공개 S1]: 네트워크 스택, 범용 파일 시스템, 주변 장치 드라이버, 셸. EC2 네트워크에 접근하지 못한다.

IOMMU, 인터럽트 전달 방식, 게스트 메모리 고정에 대해서는 백서가 말하지 않는다. 리눅스 KVM에서 VF를 VM에 직접 할당할 때 쓰는 기법은 아래와 같고, Nitro도 같은 종류의 기법을 쓸 것으로 본다. [추론]

| 필요한 것 | 리눅스 KVM의 구현 | 위치 |
|---|---|---|
| 장치가 게스트 메모리에 DMA | 게스트 메모리를 고정하고 IOMMU에 게스트 물리 주소 → 호스트 물리 주소 매핑을 넣는다 | `qemu-debug/linux-7.2/drivers/vfio/vfio_iommu_type1.c:1680` `vfio_dma_do_map()`, `:675` `vfio_pin_pages_remote()` |
| 도어벨 쓰기가 VM exit 없이 장치에 도달 | VF의 BAR를 EPT로 게스트에 직접 매핑 | `qemu-debug/linux-7.2/drivers/vfio/pci/` |
| 인터럽트가 VM exit 없이 게스트에 도달 | VT-d posted interrupt. 인터럽트 리매핑 표가 vCPU의 PI 디스크립터를 가리키게 한다 | `qemu-debug/linux-7.2/arch/x86/kvm/vmx/posted_intr.c:305` `vmx_pi_update_irte()` |

이 구조의 결과로 I/O가 흐르는 동안 호스트 CPU는 게스트 코드만 실행한다. 하이퍼바이저는 VF를 붙이고 떼는 제어 경로에서만 일한다.

---

## 6. 왜 이렇게 만들었나 — 다른 방식과 비교

| 방식 | 장치 모델이 도는 곳 | I/O당 VM exit | 호스트 CPU 사용 | 로컬 코드 |
|---|---|---|---|---|
| QEMU 에뮬레이션 | 호스트의 QEMU 프로세스 | 도어벨마다 발생(ioeventfd로 줄일 수 있다) | 큼 | `qemu-debug/qemu-11.1.2/hw/nvme/ctrl.c:7922` `nvme_process_sq()` |
| virtio + vhost | 호스트 커널 스레드 | kick 때 발생 | 중간 | `qemu-debug/qemu-11.1.2/hw/block/virtio-blk.c` |
| vhost-user / vfio-user (SPDK) | 호스트의 별도 프로세스(폴링) | 폴링이면 거의 없음 | 폴링 코어를 통째로 씀 | `spdk-study/lib/vhost`, `spdk-study/lib/nvmf/vfio_user.c` |
| SR-IOV VF 직접 할당 (일반 SSD·NIC) | 장치 하드웨어 | 없음 | 없음 | `linux-study/drivers/vfio/pci` |
| **Nitro** | **Nitro 카드의 SoC 펌웨어** | 없음 [추론] | 없음 [공개 S1의 취지] | — |

Nitro가 얻는 것:

- **호스트 CPU를 전부 고객에게 판다.** 장치 모델이 호스트 코어를 쓰지 않는다. [공개 S3의 취지]
- **보안 경계가 물리적이다.** 암호화 키가 카드의 휘발성 메모리에만 있고 호스트 CPU에서 도는 코드는 접근하지 못한다. [공개 S1]
- **베어메탈과 VM이 같은 장치를 본다.** PF냐 VF냐만 다르다. [공개 S2]
- **일반 SR-IOV 장치와 달리 장치 뒤가 소프트웨어다.** 게스트는 NVMe 장치를 보지만 뒤에는 SSD가 아니라 네트워크 스토리지가 있다. 볼륨 종류, 암호화, 제한을 펌웨어로 바꿀 수 있다. [추론]

치르는 값 [추론]:

- 게스트 메모리를 고정해야 하므로 메모리 과할당이 어렵다.
- VF를 직접 할당한 VM은 장치 상태가 카드에 있어서 라이브 마이그레이션이 까다롭다.
- 게스트와 맞닿는 NVMe·ENA 동작이 카드 펌웨어의 품질에 달려 있다. 게스트 OS와 드라이버 버전이 다양하므로 스펙 준수와 예외 처리가 중요하다. LibNVMe 공고가 NVMe 스펙 경험과 제어·상태 레지스터, 오류 처리 정의를 우대 요건으로 드는 것과 맞는다. [공개 S13]

---

## 7. 오픈소스로 대응시키기

Nitro 카드 내부는 볼 수 없지만, 같은 구조를 로컬에서 조립해 볼 수 있다.

```
Nitro                                   로컬에서 만들 수 있는 것
─────────────────────────────────────   ─────────────────────────────────────────
게스트 NVMe 드라이버                    게스트 리눅스 nvme 드라이버 (같음)
NVMe VF (EBS용 카드)                    SPDK vfio-user NVMe 컨트롤러 + QEMU vfio-user-pci
카드 펌웨어의 NVMe 명령 처리            spdk-study/lib/nvmf/vfio_user.c
AES-256 XTS                             SPDK crypto bdev
볼륨별 IOPS·처리량 제한                 SPDK bdev QoS
카드 → EBS 서버 (SRD 등)                SPDK bdev_nvme 이니시에이터 → NVMe-oF TCP
EBS 서버                                다른 호스트의 SPDK nvmf_tgt 또는 커널 nvmet
볼륨 연결·해제 (핫플러그)               QEMU device_add·device_del, SPDK RPC
```

| Nitro 구간 | 대응 코드 | 위치 |
|---|---|---|
| 도어벨 감지 | `handle_dbl_access()`, shadow doorbell은 `handle_sq_tdbl_write()` | `spdk-study/lib/nvmf/vfio_user.c:4894`, `:4314` |
| SQ 폴링과 명령 처리 | `nvmf_vfio_user_sq_poll()` → `handle_cmd_req()` | `vfio_user.c:8212`, `:8079` |
| 게스트 메모리 접근 | `memory_region_add_cb()` → `map_one()` | `vfio_user.c:4467`, `:1244` |
| 완료 기록과 인터럽트 | `post_completion()` | `vfio_user.c:3037` |
| 암호화 | crypto bdev | `spdk-study/module/bdev/crypto/` |
| 제한 | `bdev_qos_rw_iops_queue()` 등 | `spdk-study/lib/bdev/bdev.c:5909` |
| 원격 전송 | NVMe-oF TCP 타깃, bdev_nvme 이니시에이터 | `spdk-study/lib/nvmf/tcp.c`, `spdk-study/module/bdev/nvme/` |
| SR-IOV NVMe 장치 모델 | `nvme_init_sriov()`, `nvme_virt_mngmt()` | `qemu-debug/qemu-11.1.2/hw/nvme/ctrl.c:9123`, `:7373` (`qemu-dev` 브랜치 기준 줄 번호) |

**커널과 SPDK 비교(대응 구조에서).** 게스트 쪽은 커널 NVMe 드라이버가 인터럽트로 완료를 받는다(`pci.c:2490`). 장치 쪽 역할을 하는 SPDK는 전용 코어에서 SQ를 폴링한다(`vfio_user.c:8212`). Nitro 카드의 펌웨어가 폴링인지 인터럽트인지는 공개되지 않았다. [미공개]

**대응이 깨지는 지점.** 이 차이를 말할 수 있어야 한다.

| 항목 | SPDK vfio-user | Nitro |
|---|---|---|
| 장치 모델이 도는 곳 | 호스트 CPU의 프로세스 | 카드의 SoC |
| 게스트 메모리 접근 | 공유 메모리(memfd)를 같은 호스트에서 매핑 | PCIe 너머에서 DMA, IOMMU 경유 [추론] |
| 도어벨 | QEMU가 소켓으로 전달하거나 shadow doorbell을 폴링 | 실제 MMIO 쓰기가 카드에 도달 [추론] |
| 격리 | 프로세스 경계 | 물리적으로 다른 컴퓨터 |

장치 모델이 DPU에서 돈다는 점까지 맞추려면 NVIDIA BlueField의 SNAP(SPDK 기반 NVMe 에뮬레이션)이 더 가깝다. 장비가 없으면 실습할 수 없다.

---

## 8. 공개되지 않은 것

| 구간 | 모르는 것 |
|---|---|
| 카드 펌웨어 | OS(리눅스인지 RTOS인지), 폴링 여부, 코어 배치, 구현 언어 |
| VF 규모 | 카드당 VF 수, 큐 수, 볼륨 수 한도가 정해지는 방식 |
| EBS 전송 | gp2·gp3의 카드 ↔ 서버 프로토콜, 재시도와 경로 전환 |
| 제한 | IOPS·처리량 제한과 버스트 크레딧을 어디서 집행하는지 |
| 지연 분해 | 500 µs가 구간별로 어떻게 나뉘는지 |
| 인스턴스 스토어 | Nitro SSD의 FTL 위치, 카드와 SSD 사이의 인터페이스 |
| 하이퍼바이저 | IOMMU 사용 방식, 인터럽트 전달, 메모리 고정, 라이브 마이그레이션에서 VF 상태 처리 |
| VPC 처리 | 캡슐화, 보안 그룹, 흐름 표의 구현 |

면접에서는 이 구간을 아는 척하지 않는다. "공개된 것은 여기까지이고, 같은 문제를 오픈소스에서는 이렇게 푼다"로 답한다.

---

## 9. 스스로 답해 볼 질문

1. EBS 볼륨을 붙이면 게스트에서 왜 PCIe 핫플러그로 보이나? 네임스페이스 추가(AEN)로 하지 않은 이유는 무엇일까?
2. VF의 도어벨 쓰기는 왜 VM exit을 일으키지 않나? MSI-X 표에 쓰는 것은 어떤가?
3. 카드가 게스트 메모리를 DMA로 읽을 수 있으려면 하이퍼바이저가 미리 무엇을 해 두어야 하나? 그 결과 못 하게 되는 일은?
4. EBS에서 `nvme_core.io_timeout`을 크게 잡으라고 하는 이유를 `nvme_timeout()`의 동작으로 설명하라.
5. ENA의 LLQ는 무엇을 줄이려는 것인가? NVMe에 비슷한 것이 있나?
6. SPDK vfio-user로 만든 "미니 EBS"와 Nitro의 차이 네 가지를 말하라.
7. 암호화를 게스트나 호스트가 아닌 카드에서 하면 위협 모델이 어떻게 달라지나?

## 10. 다음에 볼 것

- 2번과 3번 질문은 [[nitro-io-stack-jd-roadmap]] P1(KVM)과 P2(4경로 비교)에서 직접 측정한다.
- §7의 대응 구조가 P3 "미니 EBS" 실습의 설계도다.
- S6(타임아웃), S7(io2), S11(ENA Express), S12(Physalia) 원문을 읽고 이 문서의 해당 줄을 보강한다.
