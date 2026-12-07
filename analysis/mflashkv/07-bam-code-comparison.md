# 07. BaM vs MFlashKV — 코드 레벨 비교

- MFlashKV: `mflashkv-study/` (commit `d9abc9d`)
- BaM: `bam/` 원본 (주석 없는 버전), 주석판은 `bam-study/`
- 이전: [[06-ascend-backend]] · 관련: [[bam/04-parallel-queue]], [[bam/02-io-read-flow]], [[bam/09-thread-to-sq-mapping]]

같은 일을 하는 코드 조각을 짝지어 놓고, **왜 다르게 짰는지**를 설명한다.

---

## 1. 큐 상태 구조체

### BaM `nvm_queue_t` (`bam/include/nvm_types.h:90-127`)

```cpp
typedef struct {
    simt::atomic<uint32_t, thread_scope_device> head_lock;  uint8_t pad0[28];   // CQ/SQ head 전진 락
    simt::atomic<uint32_t, thread_scope_device> tail_lock;  uint8_t pad1[28];   // SQ tail 전진 + doorbell 락
    simt::atomic<uint32_t, thread_scope_device> head;       uint8_t pad2[28];
    simt::atomic<uint32_t, thread_scope_device> tail;       uint8_t pad3[28];
    ...
    simt::atomic<uint32_t, thread_scope_device> in_ticket;  uint8_t pad6[28];   // SQ 슬롯 번호표
    simt::atomic<uint32_t, thread_scope_device> cid_ticket;                     // CID 번호표
    padded_struct* tickets;      // 슬롯별 "몇 번째 바퀴 차례인가"
    padded_struct* head_mark;    // 슬롯별 "완료 처리됨" 표시
    padded_struct* tail_mark;    // 슬롯별 "SQE 복사 완료" 표시
    padded_struct* cid;          // CID별 사용중 락
    padded_struct* pos_locks;
    ...
    volatile uint32_t* db;       // NVMe BAR doorbell (GPU 매핑)
    volatile void*     vaddr;    // 큐 메모리 (GPU HBM)
} nvm_queue_t;
```

### MFlashKV `DeviceLink` 상태 (`mflashkv-study/include/mflashkv/cuda_link.hpp:84-110`)

```cpp
struct NvmeState  { uint32_t sq_tail = 0, cq_head = 0, cq_phase = 1; uint16_t next_cid = 0; };
struct NicState   { uint64_t sq_reclaim_index = 0; uint32_t sq_pending_blocks = 0; };
struct SubmitState{ uint32_t count = 0; uint16_t base_cid = 0; Operation op; uint64_t deadline_ns = 0; };
struct LinkStateDevice { NvmeState nvme; NicState nic; SubmitState submit; uint32_t fault = 0; };
```

| | BaM | MFlashKV |
|---|---|---|
| 필드 타입 | `simt::atomic` + 32B 패딩 (false sharing 방지) | 일반 정수 |
| 보조 배열 | tickets / head_mark / tail_mark / cid / pos_locks (각 큐 깊이 또는 65536개) | 없음 (`seen` 비트맵만 shared memory에 임시) |
| 쓰는 주체 | 큐를 공유하는 모든 GPU 스레드 | link를 독점한 warp의 lane 0 |

**왜**: BaM은 "어떤 스레드든 아무 큐에나 요청을 넣는다"는 모델이라 큐가 다중 생산자/다중 소비자다. MFlashKV는 "link 하나 = warp 하나"로 단일 생산자/단일 소비자로 만들어 동기화 문제를 없앴다.
병렬성의 단위가 BaM은 **스레드**, MFlashKV는 **큐(SSD × QID)**다.

---

## 2. CID 할당

### BaM `get_cid()` (`nvm_parallel_queue.h:25-38`)

```cpp
do {
    id = sq->cid_ticket.fetch_add(1, relaxed) & 65535;           // 번호표 뽑기
    uint64_t old = sq->cid[id].val.fetch_or(LOCKED, acquire);    // 그 CID가 비어있나?
    not_found = old == LOCKED;                                   // 사용중이면 다시
} while (not_found);
```
반납: `put_cid()` → `cid[id].store(UNLOCKED, release)` (`:40-43`), 완료 후 호출.

### MFlashKV (`batch.cuh:56-59`, `nvme.hpp`)

```cpp
const uint16_t cid = state.next_cid;
nvme::advance_cid(cid, i);              // (cid + i) % 65535
...
q->state.nvme.next_cid = nvme::advance_cid(cid, n);
```

BaM은 완료 순서가 제각각인 수천 요청의 CID 재사용을 관리해야 해서 65536개 락 배열이 필요하다. MFlashKV는 wave가 직렬이라 "이전 wave의 CID는 전부 반납됨"이 자명하므로 카운터 하나로 끝난다.
CQE의 CID → 요청 매핑도 BaM은 스레드가 자기 CID를 찾아다니고(`cq_poll`), MFlashKV는 `cid_slot(cid, base) = cid - base`로 바로 계산한다.

---

## 3. SQ 진입과 doorbell

### BaM `sq_enqueue()` (`nvm_parallel_queue.h:120-201`) — 요약

```cpp
ticket = sq->in_ticket.fetch_add(1, relaxed);                    // ① 번호표
pos = ticket & qs_minus_1;  id = get_id(ticket, qs_log2);        //    슬롯 위치와 "바퀴 번호"
while (sq->tickets[pos].val.load(acquire) != id) __nanosleep(ns); // ② 내 차례(이 슬롯이 비고 내 바퀴)까지 대기
queue_loc[i] = cmd_[i];  (ulonglong4 × 2)                        // ③ GPU 메모리 SQ에 64B 복사
sq->tail_mark[pos].val.store(LOCKED, release);                   // ④ "복사 끝" 표시
while (tail_mark[pos] == LOCKED) {                               // ⑤ 누군가 doorbell을 칠 때까지
    if (tail_lock.fetch_or(LOCKED, acquire) == UNLOCKED) {       //    락 잡은 스레드가 대표로
        count = move_tail(sq, cur_tail);                         //    연속된 tail_mark를 모아서
        asm volatile("st.mmio.relaxed.sys.global.u32 [%0], %1;" :: "l"(sq->db), "r"(new_db));  // doorbell 1번
        sq->tail.store(new_tail, release);
        tail_lock.store(UNLOCKED, release);
    }
    __nanosleep(ns);
}
sq->tickets[pos].val.fetch_add(1, acq_rel);                      // ⑥ 다음 바퀴에게 넘김 (실제론 sq_dequeue에서)
```

### MFlashKV `submit_wave()` + `publish_nvme_sq()` — 요약

```cpp
for (i = lane; i < n; i += 32) staging[i] = fill_rw(..., cid + i, data_dma[i], ...);   // ① lane 병렬 조립
sync(L);
enqueue(WRITE staging → remote SQ[tail]);                        // ② 한 번에 n개
enqueue(READ  remote SQ[last] → scratch);                        // ③ ordering
enqueue(WRITE tail → remote SQDB, FENCE);                        // ④ doorbell 1번
ring();                                                          // ⑤ NIC doorbell (GPU SM)
```

| | BaM | MFlashKV |
|---|---|---|
| 슬롯 확보 | atomic 번호표 + 대기 | 없음 (wave가 큐를 독점) |
| SQE 쓰기 | 스레드별 GPU 메모리 store | lane별 staging store → RDMA WRITE 1~2회 |
| doorbell 병합 | **동적**: 먼저 끝난 스레드들의 mark를 락 잡은 스레드가 수집 | **정적**: wave 전체에 1회 |
| doorbell 경로 | GPU → PCIe → SSD BAR | GPU → NIC BAR → 네트워크 → 타겟 NIC → SSD BAR |
| 대기 | ②, ⑤에서 `__nanosleep` 백오프 spin | 없음 |

BaM의 doorbell 병합은 "누가 마지막인지 모르는 수천 스레드"에서 MMIO 횟수를 줄이는 영리한 방법이다. MFlashKV는 그 문제 자체가 없다 — 배치 크기를 처음부터 안다(`*count`).
원격에서는 doorbell 하나가 RDMA WRITE(+ordering READ)라 비싸기 때문에 **배치가 전제**가 된다. 논문 Table 1: 16개를 직렬로 하면 802µs, 64개 배치는 137µs.

---

## 4. 완료 대기

### BaM `read_data()` (`page_cache.h:1605-1625`)

```cpp
uint16_t cid = get_cid(&(qp->sq));
nvm_cmd_header(&cmd, cid, NVM_IO_READ, qp->nvmNamespace);
nvm_cmd_data_ptr(&cmd, pc->prp1[pc_entry], prp2);                // page cache 슬롯으로 직접 DMA
nvm_cmd_rw_blks(&cmd, starting_lba, n_blocks);
uint16_t sq_pos = sq_enqueue(&qp->sq, &cmd);
uint32_t cq_pos = cq_poll(&qp->cq, cid, &head, &head_);          // ★ 같은 스레드가 완료까지 spin
qp->cq.tail.fetch_add(1, acq_rel);
cq_dequeue(&qp->cq, cq_pos, &qp->sq, head, head_);
put_cid(&qp->sq, cid);
```

### BaM 비동기 변형 (`page_cache.h:1539-1557`, `benchmarks/iodepth-block/main.cu:128-137`)

```cpp
for (i < n) access_data_async(pc, qp, start_block, n_blocks, tid, NVM_IO_READ, cids+i, sq_poss+i);   // n개 먼저 제출
for (i < n) poll_async(qp, cids[i], sq_poss[i]);                                                     // 나중에 하나씩 폴링
```

BaM도 "제출과 폴링 분리"는 가능하다. 하지만:
- 폴링이 **같은 커널, 같은 스레드** 안에 있어야 한다. CID 락(`cid[]`)과 SQ 슬롯 티켓이 그 스레드의 `put_cid`/`cq_dequeue`로만 풀리기 때문.
- 커널을 끝냈다가 다른 커널에서 회수하려면 cid/pos를 메모리에 저장하고 넘겨야 하는데, 그런 API가 없다.
- 결과적으로 I/O가 진행되는 동안 그 스레드들이 속한 CTA가 SM에 남아 있다.

### MFlashKV

`issue` 커널은 doorbell까지 치고 **종료**한다. 큐 상태 전체(`NvmeState`, `SubmitState`)가 `DeviceLink`(GPU 전역 메모리)에 있어서 `finish` 커널이 이어받는다.
이게 논문이 BaM을 비판한 지점("synchronous lock-step model ... spinning threads occupy GPU compute resources")의 코드 레벨 실체다.

---

## 5. CQ 처리와 head 전진

### BaM `cq_dequeue()` + `move_head_cq()` (`nvm_parallel_queue.h:64-93, 268-353`)

```cpp
// cq_dequeue
while (pos_locks[pos] != 0) __nanosleep(ns);                     // 같은 CQ 위치를 다른 스레드가 처리 중이면 대기
cq->head_mark[pos].val.store(LOCKED, release);                   // "이 CQE 처리 끝" 표시
while (head_mark[pos] == LOCKED) {
    if (head_lock.fetch_or(LOCKED, acquire) == UNLOCKED) {
        count = move_head_cq(cq, cur_head, sq);                  // 연속 head_mark 수집 + SQ head 갱신
        asm volatile("st.mmio.relaxed.sys.global.u32 [%0], %1;" :: "l"(cq->db), "r"(new_db));   // CQ doorbell
        cq->head.store(new_head, release);
        head_lock.store(UNLOCKED, release);
    }
}
// move_head_cq: 마지막 CQE의 dword[2]에서 sq_head를 꺼내 sq->head까지 tickets++ (SQ 슬롯 재사용 허가)
```

### MFlashKV `consume_cq()` (`batch.cuh:94-140`) + CQDB (`:236-245`)

```cpp
live   = __ballot_sync(mask, phase_ok(lane));                    // 32개 CQE를 한 번에 판정
prefix = __ffs(~live) - 1;                                       // 연속 prefix
... cid_slot, 검증, seen ...
cq_head += prefix; phase ^= wrap;                                // leader만
...
enqueue(WRITE cq_head → remote CQDB);                            // wave 끝에 1번 (보통 unsignaled)
```

| | BaM | MFlashKV |
|---|---|---|
| CQE 판정 | 스레드마다 head부터 선형 스캔, 자기 CID만 찾음 | warp ballot으로 32개씩, 모든 CID를 슬롯에 매핑 |
| head 전진 | `head_mark` 수집 + `head_lock` | prefix 길이만큼 |
| SQ head 갱신 | CQE.sq_head로 `tickets` 진행 (SQ 슬롯 재사용 조건) | 안 함 (wave 직렬이라 불필요) |
| CQ doorbell | 락 잡은 스레드가 MMIO | wave당 RDMA WRITE 1회 |
| CQE 검증 | CID와 phase만 | sq_id, sq_head 범위, CID 범위, 중복, phase prefix |
| 에러 status | 무시 | `IoStatus{NvmeError, SCT, SC}` |

---

## 6. 메모리 배치와 데이터 경로

```
 BaM (로컬)                                   MFlashKV (원격, DRAM target)
 ┌───────────── GPU HBM ─────────────┐        ┌──── 서빙 GPU HBM ────┐         ┌────── 타겟 호스트 DRAM ──────┐
 │ NVMe SQ  NVMe CQ  page cache 슬롯 │        │ SQE staging          │──WRITE─▶│ NVMe SQ                       │
 └────▲────────┬──────────▲──────────┘        │ CQ snapshot ◀──READ──│─────────│ NVMe CQ                       │
      │fetch   │CQE       │data DMA           │ payload    ◀──READ──│─────────│ staging 슬롯[depth]           │
      │        ▼          │                   └──────────────────────┘         └──────▲────────▲───────────────┘
 ┌────┴───────────────────┴───┐                                                      │fetch   │data DMA, CQE
 │          NVMe SSD          │◀── doorbell (GPU MMIO)                         ┌─────┴────────┴──┐
 └────────────────────────────┘                                                │    NVMe SSD     │◀── doorbell (타겟 NIC P2P)
                                                                               └─────────────────┘
```

| | BaM | MFlashKV |
|---|---|---|
| 큐 메모리 | GPU HBM (`createDma(ctrl, ..., cudaDevice)`, `bam/include/queue.h:83-84`) | 타겟 DRAM 또는 타겟 GPU HBM |
| 데이터 착지 | page cache 슬롯(GPU HBM)에 SSD가 직접 | 타겟 staging → RDMA READ → 서빙 GPU HBM |
| 복사 횟수 | 0 (SSD → HBM 1 hop) | 1 (SSD → staging → HBM, 2 hop) |
| PRP 대상 | `pc->prp1[pc_entry]` — 캐시 슬롯마다 미리 계산된 IOVA | `data_dma[i]` — 큐 슬롯마다 |
| 캐시 | `page_cache_d_t` (GPU 소프트웨어 캐시, 클럭 교체) | 라이브러리에 없음 — 호출자(서빙 엔진)가 목적지 HBM 주소를 직접 지정 |

MFlashKV에서 사용자 버퍼(`IoRequest.address`)는 **RDMA 목적지**이지 SSD DMA 목적지가 아니다. 그래서 사용자 버퍼에 PRP 제약(4KiB 정렬, nvidia_p2p 매핑)이 없고 `ibv_reg_mr`만 하면 된다.
대가로 staging 왕복이 생기지만, 원격 SSD의 데이터를 서빙 GPU로 가져오려면 어차피 네트워크를 한 번 건너야 하므로 추가되는 것은 RDMA READ 하나다.
(HBM target 모드는 타겟 쪽 staging까지 GPU에 두어 타겟 DRAM을 안 거치게 한다.)

---

## 7. 동기화 프리미티브 사용 빈도 (요청 1개당, 대략)

| | BaM `read_data` | MFlashKV (wave n개, 요청당 환산) |
|---|---|---|
| 전역 atomic RMW | `cid_ticket` 1 + `cid` 1 + `in_ticket` 1 + `tickets` 1~2 + `tail_lock` ≥1 + `head_lock` ≥1 + `pos_locks` 1 + `cq.tail` 1 + mark exchange 여러 개 ≈ 10+ | 0 |
| `__nanosleep` 루프 | 최대 5곳 | 0 (issue) / NIC CQ 폴링 루프 1곳 (finish, warp 1개) |
| MMIO store | doorbell 2 (병합되면 그보다 적음) | NIC doorbell (n개당 2~3회) |
| shared atomic | 0 | `seen` atomicOr 1 |
| warp 투표 | 0 | ballot/any/all 몇 개 (32개 공유) |

---

## 8. 무엇을 가져가고 무엇을 버렸나

**BaM에서 가져온 것**
- GPU가 NVMe SQE를 직접 조립하고, phase bit로 CQE를 판정하는 기본 모델
- MMIO 레지스터를 `cudaHostRegisterIoMemory`로 GPU에 매핑해 SM이 직접 store하는 기법 (대상이 NVMe → NIC로 바뀜)
- 인터럽트 없는 폴링 큐, CPU 없는 데이터 경로

**버린 것**
- 스레드 단위 on-demand I/O와 그를 위한 lock-free 공유 큐 (→ 큐 독점 + 배치)
- GPU 소프트웨어 page cache (→ 호출자 책임)
- 동기 spin 완료 (→ issue/finish 분리)
- 로컬 PCIe P2P 전제 (→ RDMA)

**새로 더한 것**
- 원격 doorbell (`dma_map_resource` + 4B FRWR MR)
- ordering READ + NIC FENCE
- CQ 스냅샷 + prefix 판정 + 엄격한 CQE 검증
- Fused 완료 (CQ와 데이터를 한 RTT에)
- 타임아웃, per-request 상태, sticky fault, CUDA Graph 재사용

한 줄로: **BaM은 "GPU 스레드가 각자 SSD를 쓴다"는 범용 모델, MFlashKV는 "GPU가 미리 아는 배치를 원격 SSD 큐에 통째로 던지고 나중에 걷는다"는 특화 모델**이다.
LLM sparse attention처럼 읽을 블록 목록이 한 레이어 전에 확정되는 워크로드에서만 성립하는 설계이고, 그 확정을 만들어 주는 것이 논문의 lookahead selection이다.
