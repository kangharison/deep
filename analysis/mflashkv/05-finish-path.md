# 05. `finish` 경로 — 원격 CQ 스냅샷, 데이터 회수, CQ doorbell

- 대상 코드: `mflashkv-study/src/cuda/batch_kernels.cu:24-57`, `src/cuda/batch.cuh:82-249`, `src/cuda/rdma.cuh:132-154`
- 이전: [[04-issue-path]] · 다음: [[06-ascend-backend]]

issue가 "명령을 넣고 떠난" 뒤, 서빙 엔진이 그 KV를 쓰기 직전에 finish를 실행한다.
finish는 원격 CQ를 **RDMA READ로 통째로 스냅샷**해서 판정하고, 데이터를 staging에서 GPU HBM으로 끌어오고, CQ head doorbell을 친다.

---

## 0. 호출 체인

```
host: finish_batches(d_batches, n, stream, ReadPolicy::Fused)          batch_kernels.cu:77
  └─ finish<Pipelined=false><<<n, 32>>>(batches)                        batch_kernels.cu:24
       └─ for each wave:
            finish_wave<Pipelined>(q, L, wave, items+first, results+first, seen)   batch.cuh:190
              ├─ loop until all CQEs consumed:
              │    ├─ enqueue(RDMA READ remote CQ[head..] → cq_snapshot)  ×1~2
              │    ├─ [Fused] scatter_pages(read, pending 구간)            batch.cuh:12
              │    ├─ ring()
              │    ├─ await_nic()  →  finish() (NIC CQ 1회 poll) 반복     batch.cuh:82 / rdma.cuh:136
              │    ├─ consume_cq()                                         batch.cuh:94
              │    └─ [Pipelined] fetch_ready()                            batch.cuh:148
              └─ enqueue(RDMA WRITE cq_head → remote CQDB) + ring (+ await if ack)
            다음 wave 남았으면 submit_wave() → 반복
```

---

## 1. `finish` 커널 — wave 루프 (`batch_kernels.cu:24-57`)

```cpp
template <bool Pipelined> __global__ void finish(const IoBatch* batches) {
    __shared__ uint32_t seen[(kQueueDepth + 31) / 32];   // CQE 중복 검출 비트맵 (depth 2048 → 64 word = 256B)
    const auto b = batches[blockIdx.x];
    auto* q = static_cast<DeviceLink*>(b.link);
    SubmitState wave = q->state.submit;                  // issue가 남긴 바통: {count, base_cid, op, deadline}
    if (!wave.count)
        return;                                          // issue가 거부됐거나 count=0 → 할 일 없음
    const uint32_t total = *b.requests.count;
    uint32_t first = 0;
    for (;;) {
        auto* results = b.results + first;
        const auto status = detail::finish_wave<Pipelined>(q, lanes, wave, b.requests.items + first, results, seen);
        if (status == detail::WaveResult::TransportError) {
            if (!lanes.rank) { q->state.fault = 1; ++q->statistics.failures; }   // link 영구 고장
            for (i ...) if (results[i].code == IoCode::Pending) results[i] = {IoCode::TransportError};
        }
        first += wave.count;
        if (status != detail::WaveResult::Success || first == total)
            break;                                       // NVMe 에러도 이후 wave 중단 (결과는 NotCompleted로 남음)
        const uint32_t next = nvme::wave_size(total - first, q->remote.nvme.depth);
        if (!detail::submit_wave(q, lanes, wave.op, b.requests.items + first, next, b.results + first))
            break;
        wave = q->state.submit;
    }
    if (!lanes.rank)
        q->state.submit.count = 0;                       // 진행 중 wave 없음
}
```

- **첫 wave만 issue와 finish 사이에 겹친다.** 2번째 wave부터는 finish 안에서 submit → 바로 완료 대기다. 그래서 논문은 SSD를 여러 개로 스트라이프해 link당 요청 수를 depth-1 이하로 유지한다("about 760 blocks per offloaded layer, or 24 reads per SSD per layer across 32 drives").
- `TransportError`는 sticky fault로 link를 죽인다. `NvmeError`는 link를 살려두되 남은 wave를 건너뛴다.
- 같은 스트림에서 issue 다음에 실행되므로 `q->state.submit`을 읽는 데 동기화가 필요 없다(커널 경계가 메모리 배리어).

---

## 2. `finish_wave()` — 한 wave 완료 처리 (`batch.cuh:190-249`)

### 2.1 CQ 스냅샷 요청 (`:192-208`)

```cpp
const bool read = wave.op == Operation::Read, pipelined = Pipelined && read;
for (i = L.rank; i < (wave.count + 31) / 32; i += L.size) seen[i] = 0;     // 비트맵 초기화
sync(L);
uint32_t completed = 0, errors = 0;
while (completed < wave.count) {
    if (bcast(L, now_ns()) > wave.deadline_ns)                             // leader의 시각을 전 lane에 방송
        return WaveResult::TransportError;                                 // 5초(기본) 넘으면 타임아웃
    const uint32_t span = wave.count - completed, head = q->state.nvme.cq_head;
    const uint32_t first = min(span, q->remote.nvme.depth - head);         // wrap 전 구간
    auto* cq = reinterpret_cast<char*>(q->local.storage->nvme_cq_snapshot);
    const bool cq_only = !read || pipelined;                               // write 또는 Pipelined: CQ만 읽음
    enqueue(q, L, false, q->remote.memory.cq, head * 16, cq, q->local.lkey, first * 16,
            /*signal*/ cq_only && first == span);
    if (first < span)
        enqueue(q, L, false, q->remote.memory.cq, 0, cq + first * 16, q->local.lkey, (span - first) * 16,
                /*signal*/ cq_only);
```

- 아직 소비 안 된 **정확히 `span`개**의 CQ 엔트리만 읽는다. 이 wave의 CQE는 정확히 count개가 올 것이므로 그 이상 읽을 필요가 없다.
- snapshot 버퍼 인덱스 0 = 원격 CQ[head]. wrap이면 원격 CQ[0..]가 snapshot[first..]에 이어 붙는다 → GPU 쪽에선 선형 배열로 본다.
- 체인의 **마지막 WQE만 signaled**. cq_only면 CQ read가 마지막, Fused면 뒤따르는 데이터 read의 마지막 WQE가 signaled.

### 2.2 Fused: 데이터도 같은 체인에 (`:210-226`)

```cpp
if (!cq_only) {
    uint32_t begin = 0, end = wave.count;                     // 첫 라운드: 전체 [0, count)
    if (completed) {                                          // 이후 라운드: 아직 Pending인 구간만
        begin = wave.count; end = 0;
        for (j = 0; j < wave.count; j += L.size) {
            const uint32_t i = j + L.rank;
            const unsigned pending = __ballot_sync(L.mask, i < wave.count && results[i].code == IoCode::Pending);
            if (pending) {
                begin = min(begin, j + uint32_t(__ffs(pending) - 1));     // 32개 묶음 중 첫 Pending
                end   = max(end,   j + uint32_t(32 - __clz(pending)));    // 32개 묶음 중 마지막 Pending + 1
            }
        }
    }
    scatter_pages(q, L, req, begin, end, false);              // 첫 WQE FENCE, 마지막 WQE signaled
}
if (!L.rank) ++q->statistics.cq_reads;
ring(q, L);
```

결과적으로 NIC SQ에 올라가는 체인:

```
 [R: CQ[head..] → snapshot] [R: CQ[0..] (wrap)] [R(F): slots[begin..] → HBM ×16] ... [R: ... (signaled)]
                                                  ▲
                                          FENCE: 앞의 CQ READ 완료 후 실행
```

**Fused가 왜 맞는가 (데이터 일관성)**

1. SSD는 NVMe 규약상 데이터 DMA(staging 슬롯 write)를 끝낸 **뒤** CQE를 쓴다. 둘 다 SSD → DRAM posted write이고 같은 경로라 순서대로 메모리에 반영된다.
2. FENCE 때문에 데이터 READ는 CQ READ가 **완료된 뒤** 시작된다.
3. 따라서 스냅샷에서 완료로 보인 CQE의 슬롯은, 이어진 데이터 READ 시점에 이미 완료 데이터를 갖고 있다.
4. 스냅샷에서 완료가 아니었던 슬롯은 데이터를 읽었어도 Pending으로 남고, 다음 라운드에 다시 읽는다.

**대가**: README "Polling can reread pending pages and any pages between them", "With Fused, a destination can be modified before its final NVMe CQE arrives." —
아직 완료 안 된 슬롯의 옛 데이터(초기 패턴 0xa5 또는 이전 wave 데이터)가 사용자 버퍼에 잠시 써질 수 있다. finish가 끝난 뒤 Success인 것만 쓰면 문제없다.

**이득**: SSD가 이미 끝냈다면(issue 후 충분한 시간이 지났다면) **RTT 1번**에 CQ와 데이터를 다 가져온다. 논문 "saving a round trip", §8.5: 500µs 뒤 finish 43.01µs vs 즉시 finish 91.52µs.

### 2.3 NIC 완료 대기와 CQ 판정 (`:229-235`)

```cpp
if (!await_nic(q, L, wave.deadline_ns) ||
    !consume_cq(q, L, wave, seen, results, pipelined, completed, errors))
    return WaveResult::TransportError;
if (pipelined && !fetch_ready(q, L, wave, req, results, seen))
    return WaveResult::TransportError;
}   // while
```

`await_nic()` (`:82-90`):
```cpp
do {
    if (bcast(L, now_ns()) > deadline) return false;
    rc = finish(q, L);                 // NIC CQ를 딱 한 번 확인
} while (rc == EBUSY);                 // 아직 CQE 없음 → 다시
return rc == 0;                        // 0이 아니면 NIC 에러 CQE (RDMA 실패)
```

`finish()` (`rdma.cuh:136-154`):
```cpp
if (L.rank == 0) {
    auto* cq = &q->remote.connection->nic.cq_sq;
    rc = doca_gpu_dev_verbs_poll_one_cq_at<EXCLUSIVE>(cq, cq->cqe_ci);   // CQE[ci]의 owner bit/opcode 검사
    if (!rc) doca_gpu_dev_verbs_cq_update_dbrec<false>(cq, 0);           // CQ consumer index를 DBREC에 기록
    if (!rc) {
        const uint32_t n = wqes ? wqes : q->state.nic.sq_pending_blocks; // signaled CQE 하나가 앞선 unsignaled 전부를 회수
        q->state.nic.sq_reclaim_index += n;
        q->state.nic.sq_pending_blocks -= n;
    }
}
return bcast(L, rc);
```

- 이 루프가 MFlashKV에서 유일한 **GPU spin**이다. 다만 (1) finish 시점에만, (2) wave당 몇 번의 RTT 동안만, (3) link당 warp 1개만 돈다.
- 주석의 24비트 이야기: `cq_update_dbrec`가 consumer index를 24비트로 잘라 저장하므로, 별도 64비트 카운터로 폴링 위치를 관리하면 2^24개 완료 후 어긋난다. 그래서 DOCA 자신의 `cqe_ci`로 폴링한다. 장기 실행에서만 드러나는 버그를 피한 흔적.
- **NIC 완료 = RDMA 전송 완료**이지 NVMe 완료가 아니다. NVMe 완료 여부는 이제 스냅샷을 해석해야 안다.

---

## 3. `consume_cq()` — warp 32 lane이 CQE 32개를 동시에 판정 (`batch.cuh:94-140`)

```cpp
const uint32_t depth = q->remote.nvme.depth, head = state.cq_head, phase = state.cq_phase;
const auto* snapshot = q->local.storage->nvme_cq_snapshot;
uint32_t advance = 0;
const uint32_t span = wave.count - completed;
for (uint32_t round = 0; round < span; round += L.size) {
    const uint32_t pos = round + L.rank;                                    // lane별 스냅샷 위치
    uint64_t cqe = 0;
    if (pos < span)
        cqe = *reinterpret_cast<const volatile uint64_t*>(
                  reinterpret_cast<const char*>(snapshot + pos) + 8);       // CQE의 DW2-DW3 (상위 8바이트)
```

NVMe CQE 16바이트 중 뒤 8바이트를 한 번에 읽는다:

```
 DW2: [15:0] SQ Head Pointer  [31:16] SQ Identifier
 DW3: [15:0] Command Identifier [16] Phase Tag [31:17] Status Field
 → uint64 cqe:   bits 0-15 sq_head | 16-31 sq_id | 32-47 cid | 48 P | 49-63 status
 → status = cqe >> 48 : bit0 = Phase, bit1-8 = SC, bit9-11 = SCT, bit14 More, bit15 DNR
```

`volatile`: NIC가 쓴 GPU 메모리를 컴파일러가 캐시/재배치하지 않도록. (데이터 가시성 자체는 03 문서의 `GPU_DIRECT_RDMA_WRITES_ORDERING`이 보장)

```cpp
    const uint32_t status = cqe >> 48;
    const unsigned live = __ballot_sync(L.mask,
        pos < span && (status & 1) == (phase ^ (head + pos >= depth)));     // 기대 phase와 일치하는가
    const unsigned prefix = ~live ? __ffs(~live) - 1 : 32u;                 // 앞에서부터 연속으로 live인 lane 수
    const bool take = L.rank < prefix;                                      // 그 prefix만 채택
```

**phase 판정**: 원격 CQ에서 head부터 pos번째 엔트리의 위치는 `head+pos`. 이게 depth를 넘으면 한 바퀴 돈 것이므로 기대 phase가 뒤집힌다.
**prefix 규칙**: NVMe 컨트롤러는 CQ 엔트리를 순서대로 채운다. 하지만 RDMA READ 스냅샷은 원자적이지 않아서 "뒤 엔트리는 보이는데 앞 엔트리는 아직 옛 값"인 순간을 잡을 수 있다.
그래서 **처음으로 live가 아닌 위치에서 끊는다**. 그 뒤에 live처럼 보이는 것은 다음 라운드에 다시 본다. `__ffs(~live)`가 첫 0비트(첫 non-live lane)를 찾는다.

```cpp
    const uint32_t i = nvme::cid_slot(uint16_t(cqe >> 32), wave.base_cid);   // CID → wave 내 순번
    bool bad = take && (uint16_t(cqe >> 16) != q->remote.nvme.qid ||          // 다른 큐의 CQE?
                        uint16_t(cqe) >= depth ||                             // sq_head 범위 밖?
                        i >= wave.count);                                     // 이 wave의 CID가 아님?
    if (take && !bad) {
        const uint32_t bit = 1u << (i % 32);
        bad = (atomicOr(&seen[i / 32], bit) & bit) != 0;                      // 같은 CID 두 번 → 프로토콜 위반
    }
    if (__any_sync(L.mask, bad))
        return false;                                                         // 하나라도 이상하면 TransportError
```

- **완료 순서 ≠ 제출 순서**. SSD는 명령을 아무 순서로 끝낼 수 있으므로 CQ 위치가 아니라 CID로 슬롯을 찾는다(`cid_slot`). 주석 "CIDs, including wrapped ones, identify request slots independently of completion order".
- `seen`은 shared memory, `atomicOr`: 같은 라운드 안의 두 lane이 같은 슬롯을 가리키는 경우까지 잡기 위해 atomic. warp 내부 경쟁만 있으므로 shared memory atomic이면 충분.
- 검증이 매우 엄격하다. 이상한 CQE 하나면 link 전체를 fault로 만든다. 원격 큐 상태를 GPU가 "추정"하고 있으므로, 추정이 틀렸다는 신호가 오면 계속하는 것보다 멈추는 게 안전하다.

```cpp
    if (take) {
        if (status >> 1)                                                      // Status Field ≠ 0
            results[i] = {IoCode::NvmeError, uint8_t((status >> 9) & 7) /*SCT*/, uint8_t(status >> 1) /*SC*/, 0};
        else if (!pipelined)
            results[i] = {IoCode::Success, 0, 0, 0};                          // Fused/write: 지금 바로 Success
    }                                                                         // Pipelined read: 데이터 가져온 뒤에
    errors += __popc(__ballot_sync(L.mask, take && (status >> 1)));
    advance += prefix;
    if (prefix < L.size)
        break;                                                                // 32개 다 live가 아니면 여기서 끝
}
completed += advance;
sync(L);
if (!L.rank) {
    state.cq_head  = nvme::ring_advance(head, advance, depth);
    state.cq_phase = phase ^ (head + advance >= depth);                       // wrap했으면 phase 반전
}
sync(L);
```

`uint8_t(status >> 1)`: SC는 bit 1-8이므로 하위 8비트만 취하면 SC.

---

## 4. Pipelined: `fetch_ready()` (`batch.cuh:148-185`)

CQE로 **성공이 확인된 슬롯만** 골라 데이터를 가져온다.

```cpp
const uint32_t room = min(uint32_t(nic.sq_wqe_num), nic.cq_sq.cqe_num);
uint32_t i = 0;
while (i < wave.count && !ready(seen, results, i)) ++i;                // ready = seen이고 아직 Pending
while (i < wave.count) {
    const uint32_t begin = i, budget = room - q->state.nic.sq_pending_blocks;   // 이번 체인에 쓸 수 있는 WQEBB
    uint32_t used = 0, pages = 0;
    uint64_t pi = sq_reclaim_index + sq_pending_blocks;
    do {
        const uint32_t limit = min(kReadSge, (budget - used) * 4 - 2);  // 남은 WQEBB로 담을 수 있는 SGE 수
        const uint32_t first = i++;
        while (i < wave.count && i - first < limit && ready(seen, results, i)) ++i;   // 연속 ready 구간
        const uint32_t n = i - first;
        while (i < wave.count && !ready(seen, results, i)) ++i;          // non-ready 건너뜀
        used += prepare_sgl(L, q, pi + used, req, first, n,
                            /*signal*/ i == wave.count || used + scatter_blocks(n) == budget, false);
        pages += n;
    } while (i < wave.count && used < budget);
    ... sq_pending_blocks += used; ring(q, L);
    if (!await_nic(q, L, wave.deadline_ns)) return false;
    for (j = begin + L.rank; j < i; j += L.size)
        if (ready(seen, results, j)) results[j] = {IoCode::Success, 0, 0, 0};   // 데이터 도착 후 Success
}
```

원격 슬롯이 연속인 ready 구간마다 SGL WQE 하나(최대 16페이지). 중간에 non-ready가 있으면 WQE를 끊는다.
CQ read → 대기 → 판정 → 데이터 read → 대기 순이라 **RTT가 최소 2번**이지만 불필요한 페이지 전송이 없다.

| | Fused | Pipelined |
|---|---|---|
| RDMA 체인/라운드 | CQ read + 데이터 read (1 체인) | CQ read (1 체인) → 데이터 read (1 체인) |
| 이미 완료된 경우 RTT | 1 | 2 |
| 낭비 전송 | Pending 구간 페이지 재전송 | 없음 |
| Success 시점 | CQE 판정 즉시 | 데이터 RDMA 완료 후 |

---

## 5. CQ head doorbell과 지연 회수 (`batch.cuh:236-248`)

```cpp
const auto& nic = q->remote.connection->nic;
const bool ack = errors == wave.count ||
                 min(uint32_t(nic.sq_wqe_num), nic.cq_sq.cqe_num) <= q->state.nic.sq_pending_blocks;
if (!L.rank) {
    q->local.storage->cq_doorbell_value = q->state.nvme.cq_head;
    ++q->statistics.cq_doorbells;
}
enqueue(q, L, true, q->remote.memory.cqdb, 0, &q->local.storage->cq_doorbell_value, q->local.lkey, 4,
        /*signal*/ ack);
ring(q, L);
if (ack && !await_nic(q, L, wave.deadline_ns))
    return WaveResult::TransportError;
return errors ? WaveResult::NvmeError : WaveResult::Success;
```

- CQ head doorbell(원격 SSD BAR)에 새 head를 RDMA WRITE. SSD는 이걸 보고 CQ 엔트리를 재사용할 수 있게 된다.
- **보통은 unsignaled로 던지고 기다리지 않는다.** 이 WQE는 다음 배치 finish의 첫 signaled WQE가 함께 회수한다(RC 순서 보장). `kRnicRing` 크기 계산의 "+1 (beside the previous batch's CQ head update)"이 바로 이것.
  CQ doorbell 완료를 기다리지 않으므로 finish 꼬리 지연에 RTT가 하나 줄어든다.
- 예외적으로 기다리는 경우(`ack`):
  - RNIC SQ가 꽉 찬 경우 — 다음 배치가 넣을 자리가 없으니 지금 회수해야 한다.
  - wave의 모든 요청이 NVMe 에러인 경우 — 코드에 이유가 적혀 있지는 않다. finish 루프가 여기서 멈추므로 미회수 WQE를 남기지 않으려는 보수적 처리로 보인다(추정).
- **SQ head는 따로 추적하지 않는다.** 다음 wave는 이전 wave의 CQE가 모두 온 뒤에만 나가고, CQE가 왔다는 것은 해당 SQE를 컨트롤러가 이미 가져갔다는 뜻이다. CQE의 `sq_head`는 범위 검사에만 쓴다.

---

## 6. 상태 머신 요약

```
                 issue 커널                                   finish 커널
 state.submit:  {0} ──submit_wave──▶ {n, base_cid, op, deadline} ──finish_wave──▶ (다음 wave면 다시 submit) ──▶ {0}
 state.nvme:    sq_tail += n, next_cid += n                     cq_head += n, phase ^= wrap
 state.nic:     pending += (SQE W + ordering R + SQDB W)        CQ R + data R → await → reclaim 전부
                                                                + CQDB W (unsignaled, 다음 배치가 회수)
 results[i]:    NotCompleted → Pending                          → Success | NvmeError | TransportError
```

---

## 7. BaM 완료 경로와 나란히 보기

BaM `read_data()` (`bam/include/page_cache.h:1605-1625`):
```cpp
uint16_t sq_pos = sq_enqueue(&qp->sq, &cmd);
uint32_t cq_pos = cq_poll(&qp->cq, cid, &head, &head_);       // 스레드가 자기 CID를 찾을 때까지 spin
qp->cq.tail.fetch_add(1, simt::memory_order_acq_rel);
cq_dequeue(&qp->cq, cq_pos, &qp->sq, head, head_);           // head_mark 표시 → head_lock 잡은 스레드가 CQ doorbell
put_cid(&qp->sq, cid);
```

BaM `cq_poll()` (`nvm_parallel_queue.h:237-266`):
```cpp
while (true) {
    uint32_t head = cq->head.load(relaxed);
    for (i = 0; i < cq->qs_minus_1; i++) {                    // head부터 선형 탐색
        bool search_phase = ((~(cur_head >> cq->qs_log2)) & 0x01);
        uint32_t cpl_entry = ((nvm_cpl_t*)cq->vaddr)[loc].dword[3];   // GPU 메모리의 CQ를 직접 읽음
        if ((cid == search_cid) && (phase == search_phase)) return loc;
        if (phase != search_phase) break;
    }
    __nanosleep(ns); ns = min(ns*2, 256);                     // 지수 백오프
}
```

| 관점 | BaM | MFlashKV |
|---|---|---|
| CQ 위치 | GPU 메모리 (SSD가 P2P로 CQE write) | 원격 DRAM/HBM → RDMA READ로 GPU에 스냅샷 |
| 폴링 주체 | **요청마다 스레드 하나**가 자기 CID 탐색 | link당 warp 하나가 스냅샷 전체 판정 |
| 폴링 비용 | 수천 스레드가 같은 CQ를 반복 스캔 (O(스레드 × 큐 길이)) | 라운드당 RDMA READ 1회 + 32-lane ballot |
| 완료 순서 처리 | 각 스레드가 CID로 자기 것 찾음 | `cid_slot`으로 슬롯 매핑, `seen` 비트맵 |
| head 전진 | `head_mark[pos]=LOCKED` → `head_lock` 획득 스레드가 `move_head_cq()`로 연속 mark를 모아 전진 + `st.mmio` CQ doorbell | leader가 prefix만큼 전진, CQDB RDMA WRITE 1회 |
| SQ head 추적 | `move_head_cq`에서 CQE의 sq_head로 `sq->head`와 `tickets` 갱신 (SQ 슬롯 재사용 위해) | 불필요 (wave 직렬) |
| CID 반납 | `put_cid()` | 불필요 (산술 CID) |
| 대기 중 SM 점유 | 요청 수만큼의 스레드 | 0 (issue 후 finish 전까지) / finish 중 warp 1개 |
| 타임아웃 | 없음 (무한 대기) | wave deadline, sticky fault |
| 에러 보고 | 없음 (status 무시) | per-request SCT/SC |

BaM에도 `access_data_async()`/`poll_async()` (`page_cache.h:1539,1545`)가 있어 한 스레드가 여러 명령을 먼저 넣고 나중에 폴링할 수 있다(`benchmarks/iodepth-block`).
하지만 **같은 커널 안에서** 폴링해야 하고, 큐 상태(`cid` 락, `tickets`)가 그 스레드의 완료 처리를 전제로 묶여 있어서 "커널을 끝내고 나중에 다른 커널이 회수"하는 구조는 아니다. 이 차이는 [[07-bam-code-comparison]]에서 다시 정리한다.
