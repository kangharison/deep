# MFlashKV 코드 분석 — BaM과의 비교

- 원본 저장소: https://github.com/MiniMax-AI/MFlashKV (commit `d9abc9d`, "update ascend v2")
- 로컬 클론: `mflashkv-study/` (company/ 아래)
- 논문: *MFlashKV: LLM Model and Storage Infrastructure Co-Design for High-Performance Sparse Attention Serving* (MiniMax, 2026) — `mflashkv-study/docs/MFlashKV-MiniMax.pdf`
- 비교 대상: [[bam/README]] (BaM, ASPLOS'23), [[gids/README]]
- 코드 규모: C/C++/CUDA 약 4,300줄 (BaM의 수십 분의 1). 커널 모듈 1개 + CUDA 라이브러리 + Ascend 라이브러리 + 예제.

### 코드 레벨 상세 문서

| # | 문서 | 내용 |
|---|---|---|
| 01 | [[01-target-kernel-module]] | 타겟 커널 모듈: NVMe 컨트롤러 리셋/admin 큐/Identify/I/O 큐 생성, HBM(DMA-BUF), ioctl, STOP 순서. 리눅스 nvme 드라이버와 비교 |
| 02 | [[02-target-rdma-regions]] | 5개 FRWR MR, `dma_map_resource`로 SSD doorbell 4B를 RDMA에 노출, RC QP connect, URMA 변형 |
| 03 | [[03-cuda-host-setup]] | DOCA verbs QP/CQ, `map_gpu`(UAR를 `cudaHostRegisterIoMemory`), `DeviceLink` 필드 전체, 에러 모델 |
| 04 | [[04-issue-path]] | `issue` 커널 → `submit_wave` → `publish_nvme_sq`: SQE 조립, ordering READ + FENCE, mlx5 WQE/SGL 작성 |
| 05 | [[05-finish-path]] | `finish` 커널: CQ 스냅샷, warp ballot CQE 판정, Fused vs Pipelined, CQ doorbell 지연 회수 |
| 06 | [[06-ascend-backend]] | 같은 프로토콜의 AIV+UDMA 구현, Transport 템플릿 분리 |
| 07 | [[07-bam-code-comparison]] | BaM `nvm_parallel_queue.h`/`page_cache.h`와 함수 단위 대조 |

---

## 1. 한 줄 요약

**BaM은 GPU가 "같은 서버에 꽂힌" SSD의 NVMe 큐를 PCIe P2P로 직접 두드린다.
MFlashKV는 GPU가 "다른 서버에 있는" SSD의 NVMe 큐를 one-sided RDMA로 직접 두드린다.**

원격 스토리지 노드에는 CPU 프록시도, 폴링 스레드도 없다. 커널 모듈은 초기화 때 NVMe 큐를 만들고
SQ / CQ / staging 버퍼 / SQ doorbell / CQ doorbell 5개 영역을 RDMA MR(Memory Region)로 노출한 뒤 데이터 경로에서 빠진다.
그 뒤로는 서빙 GPU가 DOCA GPUNetIO로 자기 RNIC(RDMA NIC)를 직접 움직여 다음을 한다.

1. 원격 SQ에 64B NVMe 명령 쓰기 (RDMA WRITE)
2. 원격 NVMe BAR0의 SQ tail doorbell에 4B 쓰기 (RDMA WRITE → 원격 RNIC가 **PCIe P2P MMIO write**로 SSD 레지스터에 전달)
3. 원격 CQ 읽기 (RDMA READ)
4. 원격 staging 슬롯의 4KiB 데이터를 GPU HBM으로 읽기 (RDMA READ)
5. CQ head doorbell 쓰기 (RDMA WRITE)

---

## 2. 왜 만들었나 (논문 동기 요약)

| 항목 | 내용 |
|---|---|
| 워크로드 | MiniMax-M4 (3T급, 68 layer) 블록 sparse attention, 멀티턴 에이전트(DeepSWE). 요청당 평균 114.4K token prompt |
| 문제 | KV 히스토리가 수십 TB → HBM($220/GB)·DRAM($10–34/GB)으로 감당 불가 → 분산 SSD 풀($1.25/GB) 사용 |
| 원격 4KiB read 지연 | 로컬 fio QD1 P50 32.3µs → 원격 단건 65.6µs, 원격 64개 배치 137.0µs, 원격 16개 직렬 802.1µs (Table 1) |
| CPU 방식 한계 | fio 8 SSD: 20.6 MIOPS에서 포화, 코어 27.8→42.4개 써도 증가 없음 |
| GPU 방식 | GPU 발행 4K random read는 SSD 수에 거의 선형, 28.2 MIOPS |
| **BaM 비판** | "BaM은 동기 lock-step 모델: 각 GPU 스레드가 요청을 넣고 CQ를 spin한다. spin하는 스레드가 read 내내 SM을 점유하고, 원격 SSD는 지연이 길어 점유 시간이 더 길어진다." |
| 해법 | (1) 2-layer lookahead로 읽을 블록을 한 레이어 먼저 확정 → (2) `issue` 커널로 제출만 하고 즉시 반환 → (3) 레이어 연산이 진행되는 동안 SSD가 알아서 처리 → (4) 사용 직전 `finish` 커널이 완료·데이터 회수 |

실측 (논문 §8.5): 원격 SSD 1개에 64개 배치 = 단건의 2.1×, 192개 = 3.9× 시간. 64개 기준 블록당 2.14µs 상각.
150 read × 8 SSD에서 issue 16.22µs(15%), 즉시 finish 91.52µs(83%), 500µs 뒤 finish 43.01µs(39%).
end-to-end로는 Janus 대비 출력 throughput 1.5–1.8×, TPOT 48–52% 감소.

---

## 3. 전체 아키텍처

```
 ┌──────────────── 서빙 노드 (initiator) ────────────────┐            ┌────────────── 스토리지 노드 (target) ──────────────┐
 │                                                        │            │                                                    │
 │  CUDA Graph                                            │            │  mflashkv_target.ko  (초기화/STOP 때만 일함)        │
 │   ├─ issue<<<nLinks,32>>>   (warp 1개 = link 1개)      │            │   ├─ native nvme 드라이버 unbind 후 SSD 직접 소유   │
 │   ├─ ... layer ℓ-1 연산 ...                             │            │   ├─ admin 큐 / CC.EN / Identify / Set Features     │
 │   └─ finish<<<nLinks,32>>>                              │            │   ├─ I/O SQ/CQ 생성 (인터럽트 OFF, INTMS=~0)        │
 │        │                                                │            │   └─ 5개 RDMA MR 등록                               │
 │        │ WQE 작성 + NIC doorbell (GPU SM이 직접 MMIO)    │            │        sq   : DRAM(coherent) 또는 target GPU HBM   │
 │        ▼                                                │            │        cq   : 〃 (remote READ only)                │
 │  ┌──────────┐  DOCA GPUNetIO                            │  RoCEv2 RC │        data : 4KiB staging 슬롯 × depth           │
 │  │ RNIC(mlx5)│◀── NIC SQ/CQ는 호스트 DRAM(GPU가 매핑) ──┼───────────▶│        sqdb : BAR0 doorbell 4B (dma_map_resource) │
 │  └──────────┘                                           │            │        cqdb : BAR0 doorbell 4B                     │
 │        ▲  payload: GPU HBM ↔ (GPUDirect RDMA)           │            │                  ┌──────────┐                       │
 │  HBM: LocalStorage{SQ staging, CQ snapshot, db값}       │            │  RNIC ──P2P──▶   │ NVMe SSD │ ──DMA──▶ staging 슬롯  │
 │       사용자 payload 페이지 (register_buffer)            │            │                  └──────────┘                       │
 └────────────────────────────────────────────────────────┘            └────────────────────────────────────────────────────┘
          CPU: create_context / prepare_link / activate_link 만                CPU: insmod / target_ctl prepare·connect·stop 만
```

### 3.1 디렉토리 맵

```
mflashkv-study/
├── include/mflashkv/
│   ├── batch.hpp        ← 백엔드 공통 descriptor: IoRequest(24B) / IoStatus(64B) / RequestView / IoBatch
│   ├── nvme.hpp         ← NVMe SQE(64B)/CQE(16B) 레이아웃, CID 산술, fill_rw()
│   ├── target_uapi.h    ← 커널 모듈 ioctl ABI v6, mflashkv_endpoint (QPN, GID, 5 region, data_dma[2048])
│   ├── cuda_link.hpp    ← DeviceLink(GPU 상주 상태), LocalStorage, NvmeState/NicState/SubmitState
│   ├── cuda.hpp         ← 호스트 API: create_context/register_buffer/prepare_link/activate_link/submit_batches/finish_batches
│   ├── ascend.hpp, urma_uapi.h ← Huawei Ascend 950 AIV + UDMA/URMA 백엔드
├── src/cuda/
│   ├── host.cc          ← DOCA verbs QP/CQ 생성, GPU에 UAR/DBR 매핑(cudaHostRegisterIoMemory), endpoint import
│   ├── rdma_queue.hpp   ← RdmaQueue(doca_gpu_dev_verbs_qp + ordering_scratch), RNIC ring 크기 검증
│   ├── rdma.cuh         ← warp lane 헬퍼, WQE 작성(prepare/prepare_sgl), RNIC CQ poll(finish), publish_nvme_sq
│   ├── batch.cuh        ← submit_wave / consume_cq / fetch_ready / finish_wave  ★ 핵심 로직
│   └── batch_kernels.cu ← issue / finish<Pipelined> __global__ 커널, 호스트 launch 래퍼
├── src/ascend/          ← 같은 프로토콜을 AIV+UDMA로 (queue_protocol.hpp가 Transport 템플릿)
├── target/
│   ├── mflashkv_target.c← NVMe 컨트롤러 직접 초기화, 큐 생성, ioctl, STOP
│   ├── transport_verbs.h← ib_verbs: PD/CQ/RC QP, FastReg MR 5개, RoCE 경로 해석
│   ├── transport_urma.h ← ubcore 세그먼트 등록 (Ascend)
│   ├── target_hbm.c     ← target 측 GPU HBM을 DMA-BUF로 export해 큐/슬롯으로 쓰게 하는 owner 프로세스
│   ├── dma_slots.h, nvme_qos.h ← 슬롯 DMA 주소 배열, WRR 중재 설정
│   └── target_ctl.c     ← prepare / connect / query / stop CLI
└── examples/{cuda,ascend}/{read,write}.cc
```

---

## 4. 데이터 경로 상세 (CUDA 백엔드, Read)

### 4.1 `issue` 커널 — 제출만 하고 반환

`mflashkv-study/src/cuda/batch_kernels.cu:7` → `submit_wave()` `mflashkv-study/src/cuda/batch.cuh:30` → `publish_nvme_sq()` `mflashkv-study/src/cuda/rdma.cuh:160`

```
issue<<<num_batches, 32>>>          // CTA 1개 = IoBatch 1개 = link(=원격 NVMe QP 1쌍) 1개, warp 1개만 사용
 ├─ count = *b.requests.count        // ★ 개수를 디바이스 메모리에서 읽음 → CUDA Graph 재캡처 없이 replay 가능
 ├─ wave = wave_size(count, depth)   // 한 wave 최대 depth-1개 (NVMe 큐 full 조건 회피)
 └─ submit_wave()
     ├─ 32 lane이 block_id 범위 검사, __any_sync로 하나라도 bad면 전체 거부
     ├─ RNIC SQ 여유(WQEBB) 계산: SQ write 1~2 + ordering read 1 + doorbell 1 + CQ read 1~2 + scatter
     ├─ (Write면) payload를 먼저 원격 staging 슬롯에 RDMA WRITE (연속이면 1 WQE, 아니면 16-SGE scatter)
     ├─ lane i: SQE 작성 → LocalStorage.nvme_sq_staging[i]   (GPU HBM에 SQE 미리 조립)
     │     prp1 = remote.memory.data_dma[i]   ← 원격 staging 슬롯의 "SSD 기준 DMA 주소"
     │     slba = (first_block + block_id) * (4096/lba_bytes)
     │     CID  = (next_cid + i) % 65535      ← 0xFFFF 회피
     └─ publish_nvme_sq(): RNIC WQE 체인 1번에
          ① RDMA WRITE  SQE들 → 원격 SQ[tail..]           (링 wrap이면 2개)
          ② RDMA READ   원격 SQ 마지막 엔트리 8B → ordering_scratch   ← PCIe 순서 보장용 "readback"
          ③ RDMA WRITE  tail 값 4B → 원격 sqdb   (FENCE 플래그: ②가 완료돼야 ③ 실행)
          → 리더 lane이 NIC doorbell (GPU SM이 직접 UAR MMIO에 씀)
       모두 unsignaled. CQE는 finish의 첫 signaled WQE가 한꺼번에 회수.
```

**②+③의 의미**: RDMA WRITE는 posted write라 원격 RNIC가 SQ 메모리 쓰기를 "PCIe에 내보냈다"는 것과
"SSD가 SQ를 읽었을 때 보인다"는 것이 다르다. 같은 영역에 대한 RDMA READ는 앞선 write들이 메모리에 도달한 뒤에야 응답하므로
(PCIe ordering: read는 앞선 posted write를 추월하지 못함) 이 read 완료를 기다린 fenced doorbell은 SQE 가시성 이후에 SSD에 도착한다.
BaM에서는 SQ가 GPU 메모리에 있고 doorbell도 GPU가 직접 MMIO로 쓰므로, `simt::atomic`의 `memory_order_release`(시스템 스코프) 순서만으로 해결한다.

### 4.2 SSD가 혼자 처리 (CPU/GPU 모두 개입 없음)

- SSD가 원격 SQ(host DRAM 또는 target GPU HBM)에서 SQE fetch → NAND read → **원격 staging 슬롯에 DMA** → CQE post.
- 인터럽트는 꺼져 있음: `writel(~0U, bar+NVME_REG_INTMS)` (`mflashkv-study/target/mflashkv_target.c:268`), CQ도 IEN 없이 생성. 아무도 인터럽트를 받지 않는다.
- 이 사이 서빙 GPU는 layer ℓ-1 연산을 계속한다. **I/O 스레드가 SM을 붙잡고 있지 않다** ← BaM과의 결정적 차이.

### 4.3 `finish` 커널 — 완료 회수 + 데이터 이동

`mflashkv-study/src/cuda/batch_kernels.cu:24` → `finish_wave<Pipelined>()` `mflashkv-study/src/cuda/batch.cuh:190`

```
finish<Pipelined><<<n,32>>>
 └─ loop over waves:
     finish_wave()
      ├─ seen[] 비트맵(shared mem) 초기화 — CID 중복 CQE 검출
      ├─ while completed < count:
      │    ├─ deadline 초과 → TransportError (link.fault=1)
      │    ├─ RDMA READ 원격 CQ[head..] → LocalStorage.nvme_cq_snapshot   (wrap이면 2개)
      │    ├─ [Fused] 같은 체인에 pending 페이지 구간 [begin,end)를 scatter RDMA READ로 HBM에 같이 가져옴
      │    │          (첫 SGL WQE에 FENCE → CQ read 이후 데이터 read)
      │    ├─ ring → await_nic (RNIC CQ 1개 poll, deadline까지 반복)
      │    ├─ consume_cq(): 32 lane이 CQE 32개씩 병렬 판정
      │    │     phase 비트 == 기대 phase(wrap 고려) 인 연속 prefix만 채택 (__ballot_sync + __ffs)
      │    │     sq_id == qid, sq_head < depth, CID→slot 범위, seen 중복 검사 → 하나라도 이상하면 전체 실패
      │    │     status>>1 ≠ 0 → NvmeError(SCT/SC 기록), 아니면 Success(Fused) 
      │    └─ [Pipelined] fetch_ready(): 성공한 CQE의 페이지만 골라 RDMA READ, 완료 후 Success
      └─ RDMA WRITE cq_head → 원격 cqdb   (CQ head doorbell로 슬롯 반납)
     다음 wave가 남았으면 finish 안에서 바로 submit_wave → 반복
```

**Fused vs Pipelined** (`cuda::ReadPolicy`)

| | Fused (기본) | Pipelined |
|---|---|---|
| RDMA 체인 | CQ read + 데이터 read를 한 번에 | CQ read → 성공분만 데이터 read |
| 장점 | 이미 완료된 경우 1 RTT로 끝 (논문 "saves a round trip") | 불필요한 페이지 전송 없음 |
| 주의 | 아직 완료 안 된 페이지도 읽어오므로, 그 페이지는 다음 라운드에 다시 읽음. 결과는 finish 완료 후에만 신뢰 | RTT 1회 추가 |

데이터 가시성 근거: NVMe 스펙상 컨트롤러는 데이터 DMA를 끝낸 뒤 CQE를 쓴다. 같은 RC QP에서 CQ read 뒤에 fenced 데이터 read를 하면,
CQE가 보이는 페이지는 데이터도 이미 staging에 있다.

### 4.4 Write 경로

`submit_wave` 맨 앞에서 payload를 원격 staging 슬롯으로 RDMA WRITE → SQE write → ordering read → fenced doorbell.
ordering read가 payload write까지 함께 순서화한다. NVMe Write는 FUA(`control = 1<<14`) 고정. finish에서는 CQ만 읽는다.
논문에서는 write를 낮은 우선순위 큐(WRR 중재, `nvme_qos.h`)로 보내 read 크리티컬 패스와 분리한다.

---

## 5. Target 커널 모듈 (`mflashkv_target.ko`)

`nvme_start()` `mflashkv-study/target/mflashkv_target.c:221` — 사실상 **미니 NVMe 드라이버**다.

1. `bdfs=`로 지정한 PCI 디바이스가 드라이버에 묶여있지 않고, vendor가 0x1e3b/0x144d/0x19e5 인지 검사
2. `pci_enable_device_mem`, BAR0 `pci_iomap`, 64bit DMA mask
3. CAP 레지스터: DSTRD(doorbell stride), MQES ≥ depth-1, MPSMIN=0, PAGE_SIZE==4096 확인
4. `CC=0` → RDY=0 대기 (이전 상태 quiesce), admin SQ/CQ 16-entry `dma_alloc_coherent`, `INTMS=~0`
5. `AQA/ASQ/ACQ` 설정 → `CC.EN=1 | IOSQES=6 | IOCQES=4 | (AMS=WRR)` → RDY=1 대기
6. Identify Controller로 **시리얼 번호 대조** (`serials=` 파라미터 — 엉뚱한 SSD 덮어쓰기 방지)
7. Identify Namespace(NSID 1): 메타데이터/PI 없고 LBA 512B~4KiB 인지
8. Set Features: Number of Queues, (WRR이면 Arbitration)
9. QID별: SQ+CQ 메모리, staging 풀(1MiB chunk 단위 coherent) 할당 → `data_dma[]` 슬롯 주소 배열 → Create I/O CQ/SQ (`create_io_queues` `:203`)

admin 명령은 `admin_submit()` (`:179`)이 동기 폴링(50–100µs usleep)으로 처리한다. 인터럽트 핸들러 자체가 없다.

`transport_prepare()` (`mflashkv-study/target/transport_verbs.h:115`):
- RC QP 생성 (INIT, REMOTE_READ|WRITE)
- 5개 MR: `ib_alloc_mr(IB_MR_TYPE_MEM_REG)` + `ib_map_mr_sg` (FastReg)
  - sq: REMOTE_WRITE|READ, cq: REMOTE_READ, data: REMOTE_READ|WRITE
  - **sqdb/cqdb: `dma_map_resource(pci_resource_start(ssd,0) + 0x1000 + (2*qid[+1])*stride, 4)`** — SSD BAR의 doorbell 물리주소를 RNIC가 P2P로 접근하도록 매핑. MR 크기 정확히 4바이트 → 다른 큐 doorbell 접근 불가
- `transport_connect()` (`:203`): 피어 GID로 RoCE next hop 해석 → RTR → RTS → `IB_WR_REG_MR` 5개 post해서 MR 활성화. 이게 끝. "no request polling worker".

HBM 모드(`hbm=1`): `target_hbm`이 스토리지 노드 GPU에 `cuMemAlloc` → `cuMemGetHandleForAddressRange(DMA_BUF_FD)`로 export → `MFLASHKV_SET_HBM` ioctl.
커널은 `dma_buf_dynamic_attach(allow_peer2peer=true)` + `dma_buf_pin`으로 SSD용·NIC용 두 번 매핑. 즉 SQ/CQ/staging이 **target GPU HBM**에 있고 SSD·RNIC 둘 다 P2P로 접근.

---

## 6. BaM vs MFlashKV 비교

### 6.1 표

| 관점 | BaM | MFlashKV |
|---|---|---|
| 목표 | GPU 커널이 임의 데이터를 on-demand로 (그래프 분석, DB 등) | LLM sparse attention KV 블록 미스 배치 fetch |
| SSD 위치 | **같은 PCIe 패브릭** (로컬) | **원격 노드** (RoCEv2), Ascend는 로컬 UDMA |
| GPU→SSD 수단 | GPU SM이 BAR doorbell에 직접 MMIO, SQ/CQ는 GPU 메모리 | GPU SM이 **RNIC**에 WQE+doorbell, RNIC가 원격 SQ/doorbell에 RDMA |
| NVMe 큐 위치 | GPU HBM (nvidia_p2p로 SSD에 노출) | 원격 노드 DRAM 또는 원격 GPU HBM |
| 데이터 경로 | SSD → GPU HBM 직접 P2P DMA (1 hop) | SSD → 원격 staging → RDMA READ → 서빙 GPU HBM (**2 hop, bounce buffer**) |
| 큐 공유 모델 | 수많은 GPU 스레드가 한 SQ를 공유, **티켓 기반 lock-free** 슬롯 할당(atomic) | **link(큐 1쌍)당 warp 1개 독점**. 큐 내부 경쟁 없음 → atomic 거의 없음 (seen 비트맵 atomicOr 정도) |
| 제출/완료 | **동기**: 스레드가 넣고 CQ spin, 완료될 때까지 SM 점유 (`access_data_async`/`poll_async`로 제출·폴링 분리는 가능하나 같은 커널 안에서만) | **비동기 2단계**: issue 커널 반환 → 연산 진행 → finish 커널 |
| 배치 단위 | 스레드당 1 명령, doorbell은 `tail_lock` 잡은 스레드가 여러 스레드 몫을 모아 갱신 | wave 단위(≤depth-1)로 doorbell 1번 |
| CQ 처리 | 스레드가 자기 CID 위치 폴링, CQ head는 협력적으로 전진 | warp가 CQ 스냅샷을 통째로 RDMA READ, 32 lane ballot로 phase prefix 판정 |
| 캐시 | `page_cache.h` (GPU SW 캐시, 클럭 교체, 2천여 줄) | **라이브러리에 없음**. 캐시는 상위 서빙 엔진(논문의 cache planner, exact-LRU HBM 풀)의 몫 |
| 사용자 API | `bam::array<T>[i]` — 투명한 배열 접근 | `IoBatch{link, requests, results}` — 명시적 4KiB 블록 배치 |
| CUDA Graph | 사실상 불가 (on-demand 접근이 커널 안에 흩어짐) | **설계 목표**. 개수·요청을 디바이스 메모리에서 읽어 graph replay |
| 커널 모듈 역할 | `libnvm` 모듈: BAR mmap, DMA 매핑 ioctl, 큐 생성은 유저스페이스(libnvm)가 admin 명령으로 | 모듈이 컨트롤러 init + I/O 큐 생성 + RDMA MR 등록까지 전부 |
| 요구 HW | x86, IOMMU off/ACS off, P2P 가능한 GPU-SSD 토폴로지 | 서빙 측 Hopper+ + mlx5 RoCE NIC + DOCA GPUNetIO; 타겟 측 RNIC→SSD BAR P2P 가능해야 |
| 에러 처리 | 대부분 assert/무시 | per-request `IoStatus`(Pending/Success/NvmeError/TransportError/NotCompleted), link fault sticky, deadline timeout |
| 큐 깊이 | 설정 가능 (보통 1024) | 256/512/1024/2048 (빌드 상수 `MFLASHKV_IO_DEPTH`) |

### 6.2 구조적으로 같은 아이디어

둘 다 "CPU를 데이터 경로에서 빼고 가속기가 NVMe 프로토콜을 직접 말한다"는 같은 계보다. 구체적으로 겹치는 부분:

- **NVMe SQE를 가속기가 직접 조립**: BaM `nvm_cmd_rw_blks()` ↔ MFlashKV `nvme::fill_rw()` (`mflashkv-study/include/mflashkv/nvme.hpp`).
- **phase bit 기반 CQ 판정**: BaM `cq_poll()` ↔ MFlashKV `consume_cq()`.
- **MMIO를 GPU에 매핑하는 트릭**: BaM은 NVMe BAR를 `cudaHostRegister(..., cudaHostRegisterIoMemory)`로 GPU에 매핑.
  MFlashKV는 똑같은 API로 **mlx5 UAR(NIC doorbell 페이지)**를 GPU에 매핑 (`mflashkv-study/src/cuda/host.cc:159`, `NIC_HANDLER_GPU_SM_DB` `:344`).
  즉 BaM이 "GPU → SSD doorbell"이라면 MFlashKV는 "GPU → NIC doorbell → (네트워크) → 원격 NIC → SSD doorbell"이다.
- **인터럽트 없음, 폴링 전용** 큐.

### 6.3 결정적으로 다른 점 4가지

**(1) 원격성 — doorbell을 RDMA로 친다.**
BaM의 P2P는 한 PCIe 루트 컴플렉스 안에서만 성립한다. MFlashKV는 원격 RNIC가 RDMA WRITE를 받아 SSD BAR로 PCIe write를 내보내게 만들어서
"원격 doorbell 쓰기"를 one-sided로 구현했다. 이게 가능하려면 target에서 `dma_map_resource()`로 SSD BAR 주소를 RNIC의 DMA 주소 공간에 매핑해야 하며,
이 RNIC→SSD P2P 경로가 플랫폼(IOMMU/ACS/스위치)에서 허용돼야 한다. 이 프로젝트의 핵심 트릭이다.

**(2) 순서 보장을 네트워크 레벨에서 한다.**
BaM: SQE를 GPU 메모리에 쓰고 release 순서의 atomic 후 doorbell MMIO. 같은 GPU 안이라 메모리 순서 보장만으로 충분.
MFlashKV: SQE RDMA WRITE와 doorbell RDMA WRITE가 원격에서 서로 다른 PCIe 타겟(DRAM vs SSD BAR)으로 간다. 그래서 **8바이트 RDMA READ로 SQ를 되읽고
mlx5 FENCE 플래그로 doorbell을 그 뒤에 묶는** "ordering read" 패턴을 쓴다 (`mflashkv-study/src/cuda/rdma.cuh:160`).

**(3) 동기 spin → 비동기 issue/finish 분리.**
BaM 스레드는 I/O 내내 SM을 잡고 있다. 로컬 SSD ~30µs면 견딜 만하지만 원격 ~65µs + 대량 배치면 연산과 충돌한다.
MFlashKV는 issue에서 doorbell까지만 하고 커널을 끝낸다. 이건 BaM 코드 구조로는 하기 어렵다 — BaM의 큐 상태(티켓, CQ head)는 "스레드가 기다린다"는 전제로 설계돼 있다.
MFlashKV는 큐 상태(`NvmeState{sq_tail,cq_head,cq_phase,next_cid}`, `SubmitState`)를 `DeviceLink`에 영속 저장해서 두 커널 사이에 넘긴다.

**(4) 동시성 모델: 공유 큐 + atomic → 독점 큐 + warp.**
BaM은 수천 스레드가 한 SQ를 두고 경쟁해서 `nvm_parallel_queue.h`의 ticket/mark 배열·atomicAdd가 핵심이다 ([[bam/04-parallel-queue]], [[bam/09-thread-to-sq-mapping]]).
MFlashKV는 "IoLink 하나 = NVMe QP 하나 = RDMA QP 하나 = warp 하나"를 독점시켜 큐 경쟁을 원천 제거했다. 병렬성은 link 수(SSD×QID)로 확보하고,
한 link 안에서는 32 lane이 SQE 조립과 CQE 판정만 나눠 한다. 논문도 "Each GPU owns dedicated NVMe queue pairs", "stripe KV blocks across SSDs in 4KiB units".

### 6.4 MFlashKV가 대가로 치르는 것

- **Bounce buffer**: 원격 staging → HBM 복사가 반드시 있다(RDMA READ 1회 추가). 큐 깊이만큼만 슬롯이 있어 wave ≤ depth-1.
- **4KiB 고정**: 1 요청 = 1 페이지 = 1 SQE (PRP1만 사용, PRP2/SGL 없음). BaM은 페이지 크기 설정 가능하고 PRP list도 지원.
- **보안/격리**: endpoint 파일에 rkey가 들어있고, URMA는 doorbell 페이지 전체가 노출된다(README 경고). 신뢰된 클러스터 전제.
- **SSD 독점**: native nvme 드라이버를 unbind해야 함 → 그 SSD는 파일시스템으로 못 씀 (BaM도 동일하게 libnvm 모듈이 디바이스를 가져감).
- **링크 재사용 제약**(Ascend): 큐를 다시 쓰려면 target STOP/재초기화 필요.
- 캐시·스케줄링·LBA 매핑은 전부 라이브러리 밖. 라이브러리 자체는 "원격 NVMe 큐 드라이버"일 뿐이다.

---

## 7. 핵심 자료구조 관계

```
IoBatch (호스트가 만들어 디바이스 배열로 복사)
 ├─ link ─────────────▶ DeviceLink (GPU 메모리, cuda_link.hpp)
 │                       ├─ local.storage ──▶ LocalStorage (4KiB 정렬, GPU, ibv_mr 등록)
 │                       │                     ├─ nvme_sq_staging[depth]   SQE 조립 버퍼
 │                       │                     ├─ nvme_cq_snapshot[depth]  CQ RDMA READ 목적지
 │                       │                     └─ sq/cq_doorbell_value     doorbell RDMA WRITE 원본
 │                       ├─ remote.nvme   {nsid, qid, lba_bytes, depth, first_block, block_count}
 │                       ├─ remote.memory {sq,cq,data,sqdb,cqdb: (addr,rkey,bytes)}, data_dma[depth]
 │                       ├─ remote.connection ─▶ RdmaQueue {doca_gpu_dev_verbs_qp nic, ordering_scratch}
 │                       ├─ state {nvme{sq_tail,cq_head,cq_phase,next_cid}, nic{sq_reclaim_index,sq_pending_blocks},
 │                       │         submit{count,base_cid,op,deadline_ns}, fault}
 │                       └─ statistics
 ├─ requests {items[] : IoRequest{block_id, address(HBM 4KiB), lkey}, count*(디바이스), capacity}
 └─ results[] : IoStatus{code, nvme_sct, nvme_sc}  (64B 정렬 — Ascend AIV 캐시라인 분리)

target 쪽: kt_target[ssd][qid] {bar, queues/sq_dma/cq_dma, data[] chunks, ep(mflashkv_endpoint), qp, regions[5]}
```

`data_dma[i]`는 슬롯 i의 **SSD가 보는 DMA 주소**(PRP1에 들어감)이고, `remote.memory.data.addr + i*4096`은 같은 슬롯의 **RNIC가 보는 IOVA**다.
같은 물리 메모리를 두 디바이스가 서로 다른 주소로 본다는 점이 [[bam/05-dma-mapping]]의 IOVA 논의와 연결된다.

---

## 8. Ascend 백엔드 한 줄 정리

`src/ascend/queue_protocol.hpp`가 `Transport` 템플릿으로 같은 프로토콜(publish/retire)을 구현하고, `queue_udma.cpp`의 `UdmaTransfers`가
AIV 코어 1개로 UDMA WQE를 직접 쓰고 doorbell(`st_dev`)·CQ 폴링을 한다. 차이점: 단일 AIV 스칼라 루프(warp 병렬 없음), 캐시 일관성을 `dcci_*`로 수동 관리,
target이 **같은 호스트의 CPU URMA 엔드포인트**(원격 아님), 데이터는 성공한 CQE 페이지만 그룹 read(Pipelined와 유사).

---

## 9. 다음 분석 거리

- [x] `host.cc` 전체: DOCA verbs external datapath, `map_gpu()` 레퍼런스 카운팅 → [[03-cuda-host-setup]]
- [ ] RNIC→SSD BAR P2P가 실제로 어느 PCIe 스위치를 지나는지, ACS/IOMMU 설정 요구 — QEMU로 재현 가능한지 ([[kernel/]] 문서와 연결)
- [x] `consume_cq`의 phase prefix 판정과 BaM `cq_poll` 비교를 라인 단위로 → [[05-finish-path]], [[07-bam-code-comparison]]
- [ ] DOCA GPUNetIO `doca_gpu_dev_verbs_submit<GPU_SM_DB>` 내부(DBREC/UAR 순서)를 DOCA 헤더에서 직접 확인 — 현재 문서는 일반적인 mlx5 동작 기준 설명
- [ ] 논문 §5–6 (lookahead selection, cache planner) 정리 → `deep/papers/gpu-ssd/I-gpu-initiated/` 로
- [ ] 주석 작업 (company/CLAUDE.md 기준) — 대상 파일 우선순위: batch.cuh > rdma.cuh > mflashkv_target.c > transport_verbs.h > cuda_link.hpp
