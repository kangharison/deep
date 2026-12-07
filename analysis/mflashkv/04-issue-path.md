# 04. `issue` 경로 — GPU warp가 원격 NVMe SQ에 명령을 넣고 doorbell을 치기까지

- 대상 코드: `mflashkv-study/src/cuda/batch_kernels.cu:7-22`, `src/cuda/batch.cuh:7-80`, `src/cuda/rdma.cuh:1-131,155-174`, `include/mflashkv/nvme.hpp`
- 이전: [[03-cuda-host-setup]] · 다음: [[05-finish-path]]

---

## 0. 호출 체인

```
host: submit_batches(d_batches, n, stream, Read)                     batch_kernels.cu:68
  └─ issue<<<n, 32, 0, stream>>>(batches, op)                         batch_kernels.cu:7
       ├─ detail::group()                         // lane id, mask       rdma.cuh:14
       ├─ nvme::wave_size(count, depth)                                  nvme.hpp
       └─ detail::submit_wave(q, lanes, op, items, wave, results)        batch.cuh:30
            ├─ (write) enqueue(data, contiguous) | scatter_pages(...)    rdma.cuh:76 / batch.cuh:12
            │            └─ prepare_sgl()                                rdma.cuh:91
            ├─ nvme::fill_rw()  ×n (lane 병렬)                           nvme.hpp
            └─ publish_nvme_sq(q, lanes, sq, n, first)                   rdma.cuh:160
                 ├─ enqueue(RDMA WRITE  SQE[0..first) → remote SQ[tail])
                 ├─ enqueue(RDMA WRITE  SQE[first..n) → remote SQ[0])    (wrap 시)
                 ├─ enqueue(RDMA READ   remote SQ[last] 8B → ordering_scratch)
                 ├─ enqueue(RDMA WRITE  tail 4B → remote SQDB, FENCE)
                 └─ ring() → submit_wqes() → doca_gpu_dev_verbs_submit<…GPU_SM_DB>   rdma.cuh:69
```

커널은 이 체인을 게시한 뒤 **NIC 완료를 기다리지 않고 끝난다**. 기다리는 일은 finish 커널이 한다.

---

## 1. `issue` 커널 (`batch_kernels.cu:7-22`)

```cpp
__global__ void issue(const IoBatch* batches, Operation op) {
    const auto b = batches[blockIdx.x];                 // CTA 하나 = IoBatch 하나 = link 하나
    const auto lanes = detail::group();                 // blockDim=32 → warp 1개, mask=0xffffffff
    auto* q = static_cast<DeviceLink*>(b.link);         // GPU 메모리의 link 상태 (03 문서 §4)
    const uint32_t count = *b.requests.count;           // ★ 요청 개수를 디바이스 메모리에서 읽는다
    const uint32_t wave = nvme::wave_size(count, q->remote.nvme.depth);
    if (!lanes.rank)
        q->state.submit.count = 0;                      // "진행 중 wave 없음"으로 초기화 (finish가 확인)
    uint32_t issued = 0;
    if (wave && count <= b.requests.capacity &&
        detail::submit_wave(q, lanes, op, b.requests.items, wave, b.results))
        issued = wave;
    const auto code = q->state.fault ? IoCode::TransportError : IoCode::NotCompleted;
    for (size_t i = size_t(issued) + lanes.rank; i < min(count, b.requests.capacity); i += lanes.size)
        b.results[i] = {code, 0, 0, 0};                 // 이번에 안 보낸 요청은 일단 NotCompleted
}
```

- `<<<n, 32>>>`: **link당 warp 1개**. 한 커널 런치로 여러 SSD/큐의 배치를 동시에 처리한다(CTA끼리는 독립).
- `count`를 런치 인자가 아니라 **포인터로** 받는 것이 CUDA Graph 재사용의 열쇠다. 그래프에 박히는 건 `batches` 포인터뿐이고, 매 decode step마다 서빙 엔진의 다른 커널이 `*count`와 `items[]`를 갱신한다. 논문: "the host need not supply them as launch parameters ... replay the same graph across decode steps as the miss count varies".
- `nvme::wave_size(remaining, depth)` = `remaining < depth ? remaining : depth - 1`. NVMe 큐는 `tail+1 == head`이면 full이므로 한 번에 최대 depth-1개. 나머지 wave는 finish 커널 안에서 이어서 낸다([[05-finish-path]] §1).
- 결과 배열 초기화: 첫 wave는 `submit_wave` 안에서 `Pending`으로, 나머지는 여기서 `NotCompleted`로. finish가 wave를 진행하며 덮어쓴다.

---

## 2. `submit_wave()` 라인 단위 (`batch.cuh:30-80`)

### 2.1 검증 — warp 투표로 "전부 아니면 전무" (`:32-42`)

```cpp
const bool write = op == Operation::Write;
bool bad = false, contiguous = true;
for (uint32_t i = L.rank; i < n; i += L.size) {                       // lane i, i+32, i+64 ... 를 검사
    bad |= req[i].block_id >= q->remote.nvme.block_count;              // link 구간 밖 블록
    if (write)
        contiguous &= req[i].lkey == req[0].lkey &&
                      uintptr_t(req[i].address) - uintptr_t(req[0].address) == uint64_t(i) * kBlockBytes;
}
if (__any_sync(L.mask, bad) || q->state.fault)                          // 한 lane이라도 bad면 전체 거부
    return false;
contiguous = write && __all_sync(L.mask, contiguous);                  // 모든 lane이 연속이어야 연속
```

- 거부 시 **아무것도 게시하지 않는다**(주석 "On rejection no command or payload has been posted"). 일부만 나가고 일부는 실패하는 상태를 만들지 않는다.
- write의 `contiguous` 판정: 요청 i의 GPU 주소가 `base + i*4096`이고 lkey가 같으면, payload를 **RDMA WRITE 1개**로 n×4KiB를 한 번에 올릴 수 있다(원격 슬롯도 0..n-1 연속이므로).

### 2.2 NIC SQ 공간 계산 (`:43-50`)

```cpp
const uint32_t first = min(n, nvme.depth - state.sq_tail);                       // wrap 전까지 들어갈 SQE 수
const uint32_t sq_writes = 1 + (first < n);                                      // wrap이면 SQ write 2개
const uint32_t cq_reads  = 1 + (n > nvme.depth - state.cq_head);                 // finish의 CQ read도 wrap이면 2개
const uint32_t required  = sq_writes + 2 + cq_reads + (contiguous ? 1 : scatter_blocks(n));
if (required + q->state.nic.sq_pending_blocks > min(uint32_t(nic.sq_wqe_num), nic.cq_sq.cqe_num))
    return false;
```

- `+2` = ordering READ 1 + SQ doorbell WRITE 1.
- **finish에서 쓸 CQ read WQE까지 미리 예약**한다. issue가 NIC를 비우지 않고 반환하므로, finish의 첫 체인(CQ read)이 들어갈 자리가 남아 있어야 한다.
- 단위는 WQE가 아니라 **WQEBB(64B basic block)**. SGL WQE는 여러 WQEBB를 차지한다(§4).
- `sq_pending_blocks`에는 직전 배치의 회수되지 않은 CQ head doorbell WQE가 남아 있을 수 있다([[05-finish-path]] §6).

### 2.3 write payload 업로드 (`:51-54`)

```cpp
if (contiguous)
    enqueue(q, L, true, q->remote.memory.data, 0, req[0].address, req[0].lkey, n * kBlockBytes, false);
else if (write)
    scatter_pages(q, L, req, 0, n, true);
```

read는 여기서 아무것도 안 한다. write는 SQE보다 **먼저** payload를 원격 staging 슬롯 0..n-1로 보낸다. 같은 RC QP에서 순서대로 실행되므로,
뒤의 ordering READ가 완료됐다는 것은 payload write도 원격 메모리에 도달했다는 뜻이다(§3.2). 논문: "the fenced readback also orders the payload before the doorbell".

### 2.4 SQE 조립 — lane 병렬 (`:55-63`)

```cpp
const uint32_t lbas = kBlockBytes / nvme.lba_bytes;               // 4KiB 블록당 LBA 수 (512B면 8)
const uint16_t cid = state.next_cid;                              // 이 wave의 base CID
for (uint32_t i = L.rank; i < n; i += L.size) {
    nvme::Command cmd{};
    nvme::fill_rw(cmd, write ? nvme::kWrite : nvme::kRead,
                  nvme::advance_cid(cid, i),                      // CID = (base + i) % 65535
                  nvme.nsid,
                  q->remote.memory.data_dma[i],                   // PRP1 = 슬롯 i의 SSD 기준 DMA 주소
                  nvme.first_block + req[i].block_id,             // link 구간 → 절대 블록
                  lbas);
    q->local.storage->nvme_sq_staging[i] = cmd;                   // GPU HBM의 staging 배열 i번에
    results[i] = {IoCode::Pending, 0, 0, 0};
}
```

`fill_rw()` (`nvme.hpp`):

```cpp
cmd.opcode = opcode;                                  // 0x02 Read / 0x01 Write
cmd.cid    = cid;
cmd.nsid   = nsid;                                    // 항상 1
cmd.prp1   = dma;                                     // 4KiB 정렬 슬롯 → PRP1 하나로 충분 (PRP2 불필요)
cmd.slba   = block * lbas;                            // CDW10-11
cmd.nlb    = uint16_t(lbas - 1);                      // CDW12[15:0], 0-based
cmd.control = opcode == kWrite ? kForceUnitAccess : 0;// CDW12[30] FUA: write는 휘발성 캐시를 거치지 않고 영속화 후 완료
```

`static_assert(offsetof(Command, prp1) == 24 && offsetof(Command, slba) == 40 ...)`로 NVMe SQE 레이아웃(DW6-7=PRP1, DW10-11=SLBA, DW12=NLB|control)을 컴파일 타임에 고정한다.

**슬롯 매핑 규칙: wave 내 순번 i ↔ 원격 staging 슬롯 i ↔ SQE i ↔ CID base+i.**
SQ 위치(tail)와 무관하게 슬롯은 항상 0부터다. 한 link에서 동시에 진행 중인 wave는 최대 1개이므로(finish가 끝나야 다음 wave) 슬롯 충돌이 없다.
그래서 슬롯 할당자도 CID 할당자도 필요 없다. BaM은 수천 스레드가 CID와 SQ 위치를 atomic으로 다투는데(`get_cid`, `sq_enqueue`), MFlashKV는 산술식 하나로 끝난다.

**CID 순환** (`nvme.hpp`):
```cpp
advance_cid(cid, count) = (cid + count) % 65535;          // 0xFFFF는 쓰지 않음 (일부 컨트롤러가 거부)
cid_slot(cid, base)     = cid == 65535 ? 65535 : (cid + 65535 - base) % 65535;   // CQE의 CID → wave 순번
```

### 2.5 doorbell 값 준비와 게시 (`:64-80`)

```cpp
const uint32_t tail = nvme::ring_advance(state.sq_tail, n, nvme.depth);     // (sq_tail + n) % depth
if (!L.rank)
    q->local.storage->sq_doorbell_value = tail;                             // RDMA WRITE의 원본 4B (GPU HBM)
sync(L);                                                                    // 모든 lane의 SQE store 완료
auto* sq = reinterpret_cast<unsigned char*>(q->local.storage->nvme_sq_staging);
publish_nvme_sq(q, L, sq, n, first);
if (!L.rank) {
    q->state.nvme.next_cid = nvme::advance_cid(cid, n);
    q->state.nvme.sq_tail = tail;
    q->state.submit = {n, cid, op, now_ns() + q->timeout_ns};               // ★ finish에게 넘길 바통 + 데드라인
    ...statistics
}
sync(L);
return true;
```

`state.submit.deadline_ns`가 issue 시점에 정해진다. README: "Each wave's timeout starts when its NVMe commands are published. For the first wave, this includes the interval between submit and finish." (기본 5초)
`now_ns()`는 `%globaltimer` PTX 레지스터(ns 단위 GPU 전역 타이머) (`rdma.cuh:34`).

---

## 3. `publish_nvme_sq()` — ordering read 패턴 (`rdma.cuh:160-174`)

```cpp
enqueue(q, L, true,  q->remote.memory.sq, q->state.nvme.sq_tail * 64, sq, q->local.lkey, first * 64, false);  // ①
if (count > first)
    enqueue(q, L, true, q->remote.memory.sq, 0, sq + first * 64, q->local.lkey, (count - first) * 64, false); // ①'
const uint32_t last_off = ((q->state.nvme.sq_tail + count - 1) % q->remote.nvme.depth) * 64;
auto* backend = q->remote.connection;
enqueue(q, L, false, q->remote.memory.sq, last_off, &backend->ordering_scratch, backend->lkey,
        sizeof(backend->ordering_scratch), false);                                                           // ②
enqueue(q, L, true,  q->remote.memory.sqdb, 0, &q->local.storage->sq_doorbell_value, q->local.lkey, 4,
        false, true);                                                                                        // ③ fence=true
ring(q, L);                                                                                                  // ④
```

| # | 연산 | remote | local | 플래그 |
|---|---|---|---|---|
| ① | RDMA WRITE | SQ[tail .. tail+first) | `nvme_sq_staging[0..first)` | unsignaled |
| ①' | RDMA WRITE | SQ[0 .. n-first) | `nvme_sq_staging[first..n)` | unsignaled (wrap일 때만) |
| ② | RDMA READ 8B | SQ[마지막 SQE] | `ordering_scratch` (값은 안 봄) | unsignaled |
| ③ | RDMA WRITE 4B | **SSD SQ tail doorbell** | `sq_doorbell_value` | unsignaled, **FENCE** |

### 3.1 왜 ②가 필요한가 — 타겟 측 PCIe 순서 문제

```
 타겟 RNIC 수신 순서:  ① WRITE(SQ@DRAM)   ③ WRITE(DB@SSD BAR)
                         │                    │
                         ▼                    ▼
                   Root Complex ──▶ DRAM    PCIe 스위치 ──▶ SSD
```

①과 ③은 **서로 다른 PCIe 목적지**로 간다. ①은 RNIC→RC→DRAM, ③은 RNIC→(스위치)→SSD. PCIe ordering 규칙은 같은 경로의 posted write끼리만 순서를 보장하고,
"DRAM에 쓴 것이 SSD가 DRAM을 읽을 때 보인다"는 것까지 보장하지 않는다. 최악의 경우 SSD가 doorbell을 받고 SQE를 fetch했는데 아직 이전 내용이 읽힌다.

해결: **같은 SQ 영역을 RDMA READ로 되읽는다(②).** PCIe에서 read 요청은 앞선 posted write를 추월할 수 없으므로(Producer-Consumer 모델), ②의 응답이 왔다면 ①이 DRAM에 커밋됐다.
그리고 ③에 **mlx5 FENCE** 플래그를 걸면 NIC는 "앞선 RDMA READ가 완료될 때까지" ③을 실행하지 않는다. 결과적으로 doorbell은 SQE가 메모리에 보인 뒤에만 SSD에 도착한다.

주석 (`:155-159`): "the small Read is the PCIe ordering round trip, and the fenced doorbell waits for it on NIC."

**OOO(out-of-order) 모드와의 관계**: 03 문서의 `ooo_reads`가 켜져 있으면 NIC가 RDMA 연산을 더 공격적으로 재배치할 수 있다. FENCE는 그런 모드에서도 지켜지는 명시적 장벽이다.

### 3.2 write에서 payload 순서

write 경로는 ① 앞에 payload WRITE(§2.3)가 있다. ②의 READ는 같은 QP의 앞선 모든 WRITE 뒤에 실행되므로, payload도 ② 시점에 이미 원격 메모리에 있다.
(같은 MR이 아니어도 같은 타겟 메모리 경로라 READ가 WRITE를 추월하지 못한다.) 그래서 doorbell → SSD가 SQE fetch → PRP1 슬롯에서 데이터 읽기 시점에 payload가 준비돼 있다.

### 3.3 BaM은 이 문제를 어떻게 피하나

BaM에서 SQ는 **GPU 메모리**, doorbell write도 **같은 GPU**가 낸다(`sq_enqueue` `bam/include/nvm_parallel_queue.h:179`).

```cpp
sq->tail_mark[pos].val.store(LOCKED, simt::memory_order_release);   // :160  SQE 복사 완료 표시
...
asm volatile ("st.mmio.relaxed.sys.global.u32 [%0], %1;" :: "l"(sq->db),"r"(new_db) : "memory");  // :179
```

SQE 쓰기(GPU 메모리)와 doorbell MMIO가 **같은 발신자(GPU)**에서 나가므로, release 순서 + 시스템 스코프 MMIO store로 충분하다.
MFlashKV는 발신자(원격 GPU)와 실제 PCIe 트랜잭션을 내는 주체(타겟 RNIC)가 다르고 목적지도 다르기 때문에 ordering READ라는 왕복 1회가 추가된다.

---

## 4. WQE 작성 프리미티브 (`rdma.cuh`)

### 4.1 `enqueue()` + `prepare()` — 단일 SGE WQE (`:50-84`)

```cpp
__device__ inline void enqueue(DeviceLink* q, const Lanes& L, bool write, mflashkv_region r, uint32_t off,
                               void* local, uint32_t key, uint32_t bytes, bool signal, bool fence = false) {
    if (L.rank == 0) {                                                            // leader만 WQE 작성
        prepare(q, q->state.nic.sq_reclaim_index + q->state.nic.sq_pending_blocks, // 다음 빈 WQEBB 인덱스
                write, r, off, local, key, bytes, signal, fence);
        q->statistics.rdma_ops++;
        ++q->state.nic.sq_pending_blocks;                                         // 단일 SGE WQE = 1 WQEBB
    }
}
```

`prepare()`:
```cpp
auto* w = doca_gpu_dev_verbs_get_wqe_ptr(n, pi);                                    // SQ 링[pi & mask] (호스트 메모리, GPU 매핑)
const auto completion = signal ? CQ_UPDATE : CQ_ERROR_UPDATE;                       // unsignaled: 에러일 때만 CQE
const auto flags = completion | (fence ? FENCE : 0);
if (write) doca_gpu_dev_verbs_wqe_prepare_write(n, w, pi, MLX5_OPCODE_RDMA_WRITE, flags, 0, r.addr + off, rkey, local, lkey, bytes);
else       doca_gpu_dev_verbs_wqe_prepare_read (n, w, pi, flags, r.addr + off, rkey, local, lkey, bytes);
```

- `pi`(producer index)를 따로 저장하지 않고 `sq_reclaim_index + sq_pending_blocks`로 계산한다. reclaim은 NIC CQE로 확인된 위치, pending은 그 뒤에 게시한 양.
- **Unsignaled + 마지막만 signaled** 패턴: RC QP는 WQE를 순서대로 완료하므로, signaled WQE의 CQE 하나가 그 앞의 unsignaled WQE들까지 모두 완료됐음을 뜻한다. CQE 수를 줄여 GPU 폴링 비용을 낮춘다. issue 체인은 **전부 unsignaled**이고, finish의 첫 signaled WQE가 함께 회수한다.

### 4.2 `ring()` → `submit_wqes()` — GPU가 NIC doorbell을 친다 (`:69-89`)

```cpp
__device__ inline void ring(DeviceLink* q, const Lanes& L) {
    if (L.rank == 0)
        submit_wqes(q, q->state.nic.sq_reclaim_index + q->state.nic.sq_pending_blocks);
    sync(L);
}
__device__ inline void submit_wqes(DeviceLink* q, uint64_t pi) {
    doca_gpu_dev_verbs_submit<RESOURCE_SHARING_MODE_EXCLUSIVE,    // QP를 이 warp만 씀 → 락/atomic 불필요
                              SYNC_SCOPE_SYS,                     // WQE가 호스트 메모리 → 시스템 스코프 fence
                              NIC_HANDLER_GPU_SM_DB>              // GPU SM이 직접 UAR에 doorbell
        (&q->remote.connection->nic, pi);
}
```

DOCA GPUNetIO 내부 동작 (DOCA 헤더는 직접 확인하지 않았고, 일반적인 mlx5 doorbell 절차 기준): `__threadfence_system()` → DBREC(호스트 메모리)에 새 pi를 빅엔디안으로 기록 → UAR(NIC BAR) 오프셋에 WQE ctrl seg 첫 8바이트를 MMIO store.
주석 "the doorbell orders every lane's WQE stores that happened before the sync preceding it (the release fence is cumulative)" — `prepare_sgl`처럼 여러 lane이 WQE를 나눠 쓴 경우에도 `__syncwarp` 뒤 leader의 시스템 펜스가 모든 lane의 store를 포함한다.

**BaM과 대응**: BaM의 `st.mmio.relaxed.sys.global.u32 [sq->db]`(NVMe doorbell) ↔ MFlashKV의 `GPU_SM_DB`(NIC doorbell). 둘 다 GPU SM이 PCIe MMIO store를 직접 낸다.

### 4.3 `prepare_sgl()` — 32 lane이 WQE 세그먼트를 나눠 쓰기 (`:91-131`)

여러 4KiB 페이지를 WQE 하나로 보낼 때 쓴다. 원격은 연속(slot first..first+n-1), 로컬은 요청마다 흩어진 GPU 주소.

```
 mlx5 RDMA WQE (n개 페이지, ds = 2 + n 세그먼트, 세그먼트 16B, WQEBB 64B = 세그먼트 4개)
 ┌──────── WQEBB 0 ────────┬──────── WQEBB 1 ────────┬── ...
 │ ctrl │ raddr │ data0 │ data1 │ data2 │ data3 │ data4 │ data5 │ ...
 │ s=0  │ s=1   │ s=2   │ s=3   │ s=4   │ s=5   │ s=6   │ s=7   │
 └──────┴───────┴───────┴───────┴───────┴───────┴───────┴───────┘
   lane0  lane1   lane2   lane3   lane4   lane5   lane6   lane7    ← s = lane 번호, 32 lane이 동시에
```

```cpp
const uint32_t ds = 2 + n;
for (uint32_t s = L.rank; s < ds; s += L.size) {
    if (s == 0) {                                                       // control segment
        cseg.opmod_idx_opcode = bswap32((uint16_t(pi) << WQE_IDX_SHIFT) | (write ? RDMA_WRITE : RDMA_READ));
        cseg.qpn_ds = bswap32(__ldg(&nic->sq_num_shift8) | ds);         // QPN<<8 | 세그먼트 수
        cseg.fm_ce_se = signal ? CQ_UPDATE : CQ_ERROR_UPDATE;
        if (fence) cseg.fm_ce_se |= FENCE;
    } else if (s == 1) {                                                // remote address segment
        rseg.raddr = bswap64(q->remote.memory.data.addr + uint64_t(first) * 4096);   // 원격 슬롯 first부터 연속
        rseg.rkey  = bswap32(q->remote.memory.data.rkey);
    } else {                                                            // data segment (local SGE)
        const auto& req = reqs[first + s - 2];
        dseg.byte_count = bswap32(4096);
        dseg.lkey = bswap32(req.lkey);                                  // 요청마다 다른 MR 가능
        dseg.addr = bswap64(uint64_t(req.address));
    }
    auto* w = doca_gpu_dev_verbs_get_wqe_ptr(nic, uint16_t(pi + s / 4));   // s번째 세그먼트가 속한 WQEBB
    doca_gpu_dev_verbs_store_wqe_seg((uint64_t*)&w->dseg0 + 2 * (s % 4), seg);  // WQEBB 안 16B 오프셋
}
return (ds + 3) / 4;                                                    // 차지한 WQEBB 수
```

- mlx5 하드웨어 포맷이라 모든 필드가 **빅엔디안**(`bswap`).
- RDMA READ with SGL: 원격 연속 구간 n×4KiB를 읽어 로컬 n개 주소로 **scatter**. RDMA WRITE with SGL: 로컬 n개를 모아(**gather**) 원격 연속 구간에 씀.
- `kReadSge = 16`: SGE 최대 16 → WQE 하나 최대 18 세그먼트 = 5 WQEBB. `scatter_blocks(n)` (`batch.cuh:7`)이 n페이지에 필요한 총 WQEBB 수를 계산.
- 각 lane이 서로 다른 16B를 쓰므로 경쟁 없음. CPU에서 WQE 하나 만드는 걸 32 lane이 한 사이클에 나눠 하는 셈.

### 4.4 `scatter_pages()` (`batch.cuh:12-26`)

```cpp
uint64_t pi = sq_reclaim_index + sq_pending_blocks;
for (j = begin; j < end; j += kReadSge) {
    const uint32_t n = min(kReadSge, end - j);
    pi += prepare_sgl(L, q, pi, req, j, n,
                      /*signal*/ !write && j + n == end,      // read면 마지막 WQE만 signaled
                      write,
                      /*fence*/  !write && j == begin);       // read면 첫 WQE에 fence
}
sync(L);
if (!L.rank) sq_pending_blocks = pi - sq_reclaim_index;
```

read에서 첫 WQE의 FENCE는 "앞선 CQ read가 끝난 뒤에 데이터를 읽어라"는 의미다 — fused 완료 경로([[05-finish-path]] §3)에서 CQE와 데이터의 일관성을 만든다.
write에서는 signal도 fence도 없다(뒤에 ordering READ와 fenced doorbell이 따라오므로).

---

## 5. 한 번의 issue가 만드는 NIC SQ 모습 (read, n=100, wrap 없음)

```
 NIC SQ 링 (WQEBB 단위)
 ... │ reclaim_index ──────────────────────────────────────────────── pending ──▶│
     │ [prev CQDB?] │ W:SQE×100 │ R:SQ 8B │ W:SQDB 4B (F) │                       │
     │  unsignaled  │ unsig.    │ unsig.  │ unsig.        │  ← issue 반환 시점    │
                                                           ▲
                                              GPU leader가 UAR doorbell (pi 갱신)
```

이 시점에서 GPU 커널은 끝난다. NIC가 체인을 실행하고, 타겟 RNIC가 doorbell을 SSD로 전달하면 SSD가 100개 read를 처리해 staging 슬롯 0..99에 DMA하고 CQE 100개를 쓴다.
그 사이 서빙 GPU의 SM은 모델 연산(layer ℓ-1)에 쓰인다.

논문 §8.5 실측: 8 SSD에 150 read를 issue하는 데 **16.22µs**(전체의 15%).

---

## 6. BaM 제출 경로와 나란히 보기

| 단계 | BaM `read_data()` (`page_cache.h:1605`) | MFlashKV `submit_wave()` |
|---|---|---|
| 실행 단위 | 스레드 1개 = 요청 1개 | warp 1개 = 요청 최대 depth-1개 |
| CID | `get_cid()`: `cid_ticket.fetch_add` + `cid[id].fetch_or(LOCKED)` 재시도 루프 | `next_cid + i` (산술) |
| SQ 위치 | `sq_enqueue()`: `in_ticket.fetch_add` → `tickets[pos]` 대기(`__nanosleep` 백오프) | `sq_tail` (leader만 갱신) |
| SQE 쓰기 | 스레드가 GPU 메모리 SQ[pos]에 `ulonglong4`×2 store | lane이 staging[i]에 store → RDMA WRITE 1~2개로 원격 SQ에 |
| PRP | `pc->prp1[pc_entry]` (page cache 슬롯의 IOVA) | `data_dma[i]` (원격 staging 슬롯) |
| doorbell 병합 | `tail_mark[pos]=LOCKED` 후 `tail_lock` 잡은 스레드가 `move_tail()`로 연속 mark를 모아 한 번에 MMIO | wave 전체에 doorbell RDMA WRITE 1개 |
| 순서 보장 | `memory_order_release` + `st.mmio.sys` | ordering RDMA READ + FENCE |
| 반환 | doorbell 후 바로 `cq_poll()` 진입 (같은 스레드가 대기) | 커널 종료 |
