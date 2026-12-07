# 06. Ascend 백엔드 — 같은 프로토콜을 AIV + UDMA로

- 대상 코드: `mflashkv-study/src/ascend/queue_protocol.hpp` (163줄), `queue_udma.cpp` (154줄), `link.cc` (276줄), `queue.hpp`, `udma.hpp`, `urma_host.cc`, `queue_host.cc`, `include/mflashkv/ascend.hpp`, `include/mflashkv/urma_uapi.h`
- 이전: [[05-finish-path]] · 다음: [[07-bam-code-comparison]]

CUDA 백엔드와 **NVMe 프로토콜은 동일**하고, 전송 계층과 실행 모델만 다르다.
이 백엔드를 보면 MFlashKV에서 무엇이 "프로토콜"이고 무엇이 "전송"인지 경계가 선명해진다.

---

## 1. 구조 — 프로토콜과 전송을 템플릿으로 분리

```
 queue_protocol.hpp   template<class Transport>  publish / retire / submit / finish     ← NVMe 큐 로직 (전송 무관)
        │ uses
        ▼
 queue_udma.cpp       class UdmaTransfers { write_page, read_pages, write_sq, read_sq_word, read_cq, ring }
                      udma_submit_kernel / udma_finish_kernel  (AIV 커널, Bisheng)
```

`Transport` 인터페이스 6개가 곧 "원격 NVMe 큐를 구동하는 데 필요한 최소 연산"이다.

| 메서드 | 의미 | CUDA 백엔드 대응 |
|---|---|---|
| `write_page(slot, addr)` | payload 4KiB → 원격 슬롯 | `submit_wave`의 payload WRITE |
| `read_pages(reqs, slots, n)` | 원격 슬롯 n개 → 각 요청 주소 | `scatter_pages` / `fetch_ready` |
| `write_sq(tail, src, n)` | SQE n개 → 원격 SQ[tail] | `publish_nvme_sq` ① |
| `read_sq_word(slot, dst)` | 원격 SQ 4B 되읽기 | ordering READ ② |
| `read_cq(head, dst, n)` | 원격 CQ n개 스냅샷 | `finish_wave` CQ READ |
| `ring(sq, value)` | SQ/CQ doorbell 4B write | ③ / CQDB |

---

## 2. 자료구조 (`queue.hpp`, `udma.hpp`)

```cpp
constexpr unsigned depth = 256;                         // Ascend는 깊이 256 고정
struct Geometry { uint64_t first_block, block_count; uint32_t nsid, qid, lba_bytes; uint64_t slot_dma[depth]; };
struct Link {                                           // CUDA의 DeviceLink.state + LocalStorage에 해당
    Geometry geometry;
    uint32_t tail, head, phase, next_cid;               // NVMe SQ tail, CQ head/phase, 다음 CID
    uint32_t batch_count, count, base_cid, opcode, fault;   // 배치 총량, 진행 중 wave(=submit 바통)
    alignas(64) nvme::Command staging[depth];           // SQE 조립 버퍼
    alignas(64) nvme::Completion snapshot[depth];       // CQ 스냅샷
    Doorbell doorbell;                                  // alignas(64) uint32 — UDMA 원본
    alignas(64) uint32_t ordering_word;                 // ordering READ 목적지
};
struct UdmaEndpoint {
    UdmaRegion regions[MFLASHKV_URMA_DATA + 1];         // SQ, CQ, SQDB, CQDB, DATA: {eid, address, tid, token}
    UdmaOwnedQueue queue;                               // NPU 쪽 UDMA SQ/CQ 버퍼와 doorbell 주소, head/tail
    uint32_t tpn;                                       // transport path number (import 결과)
};
struct DeviceLink : IoLinkDevice { Link link; UdmaEndpoint endpoint; uint32_t max_polls; };
```

`alignas(64)`가 곳곳에 있는 이유: AIV(AI Vector core)의 캐시 라인이 64B이고 **하드웨어 캐시 일관성이 없어서** `dcci_*`로 수동 flush/invalidate한다. 다른 데이터와 캐시 라인을 공유하면 flush가 남의 값을 덮어쓸 수 있다.
`IoStatus`가 64B로 커진 것도 같은 이유 (`batch.hpp`: "One result per AIV cache line").

---

## 3. 프로토콜 — `publish()` (`queue_protocol.hpp:26-63`)

```cpp
const unsigned lbas = page_bytes / l->geometry.lba_bytes;
const unsigned tail = l->tail;
for (unsigned i = 0; i < n; ++i) {                                    // 단일 코어 스칼라 루프 (warp 병렬 없음)
    if (r[i].block_id >= l->geometry.block_count) return false;
    nvme::fill_rw(l->staging[i], op, nvme::advance_cid(l->next_cid, i), l->geometry.nsid,
                  l->geometry.slot_dma[i], l->geometry.first_block + block, lbas);   // CUDA와 같은 fill_rw
}
if (op == nvme::kWrite)
    for (i < n) if (!xfer.write_page(i, uintptr_t(r[i].address))) { l->fault = 1; return false; }
const unsigned first = n < depth - tail ? n : depth - tail;
l->doorbell.value = nvme::ring_advance(tail, n, depth);
// The SQ readback orders the command and payload before the doorbell.
if (!xfer.write_sq(tail, l->staging, first) ||
    (n > first && !xfer.write_sq(0, l->staging + first, n - first)) ||
    !xfer.read_sq_word(nvme::ring_advance(tail, n - 1, depth), &l->ordering_word) ||    // ordering READ
    !xfer.ring(true, &l->doorbell)) { l->fault = 1; return false; }
l->tail = l->doorbell.value; l->base_cid = l->next_cid; l->next_cid = advance_cid(next_cid, n);
l->count = n; l->opcode = op;
fill_status(s, n, Result::Pending);
```

CUDA와 같은 "SQE write → 같은 SQ 되읽기 → doorbell" 순서다. 차이는 UDMA에 FENCE 플래그 대신 **각 transfer를 완료까지 기다리는 동기 호출**로 순서를 만든다는 점(§4).

## 4. 프로토콜 — `retire()` (`queue_protocol.hpp:66-125`)

```cpp
while (done < l->count && stale < max_polls) {                         // 시간 대신 "헛 폴링 횟수"로 제한
    const unsigned n = min(l->count - done, depth - l->head);          // wrap에서 끊음 → 한 스냅샷은 phase 하나
    if (!xfer.read_cq(l->head, l->snapshot, n)) break;
    for (; ready < n; ++ready) {
        const auto& c = l->snapshot[ready];
        if ((c.status & 1u) != l->phase) { ++stale; break; }           // 첫 non-live에서 끊음 (prefix 규칙)
        const unsigned slot = nvme::cid_slot(c.cid, l->base_cid);
        if (c.sq_id != qid || c.sq_head >= depth || slot >= l->count || (seen[slot/32] & bit)) { invalid = true; break; }
        seen[slot / 32] |= bit;
        if (c.status >> 1)              set_status(s[slot], Result::NvmeError, c.status);
        else if (l->opcode == kRead)    pages[page_count++] = slot;    // 성공한 read는 페이지 목록에
        else                            set_status(s[slot], Result::Success);
    }
    if (!xfer.read_pages(r, pages, page_count)) break;                 // 성공분만 그룹으로 가져옴 (≈Pipelined)
    for (i < page_count) set_status(s[pages[i]], Result::Success);
    if (invalid) break;
    done += ready; l->head += ready; if (l->head == depth) { l->head = 0; l->phase ^= 1; }
}
l->doorbell.value = l->head;
if (done != l->count || !xfer.ring(false, &l->doorbell)) { l->fault = 1; ... Pending → TransportError }
```

CUDA `consume_cq` + `fetch_ready`(Pipelined)와 같은 판정 규칙을 스칼라로 구현한 것. 차이:
- wrap에서 스냅샷을 끊어 phase 계산을 단순화 (CUDA는 `phase ^ (head+pos >= depth)`로 한 번에).
- 타임아웃이 시간(ns)이 아니라 `max_polls`(stale 횟수, 기본 100000).
- Fused 모드가 없다 — 항상 CQ 먼저, 데이터 나중.
- CQ doorbell을 **항상 동기적으로** 친다(CUDA처럼 다음 배치에 회수를 미루지 않음).

`submit()`/`finish()` (`:127-161`)는 CUDA의 `issue`/`finish` 커널 루프와 같은 구조: submit은 첫 wave만, finish는 retire → 다음 publish 반복.

---

## 5. 전송 — `UdmaTransfers` (`queue_udma.cpp:10-113`)

### 5.1 UDMA WQE 직접 작성 — `prepare()` (`:16-33`)

```cpp
auto* wqe = (__gm__ uint64_t*)(q.sq + (head % q.sq_depth) * 64);       // NPU UDMA SQ (64B WQEBB)
const uint32_t dw0 = (flags << 16) | (1u << 28) | (1u << 29);
const uint32_t dw1 = (write ? 3u : 6u) << 8;                            // opcode: 3=WRITE, 6=READ (UDMA 포맷)
const uint32_t dw2 = endpoint_.tpn | (1u << 24);                        // transport path number
wqe[0] = dw0 | dw1 << 32;   wqe[1] = dw2 | r.tid << 32;                 // 원격 세그먼트 token id
wqe[2] = r.eid[0]; wqe[3] = r.eid[1];                                   // 원격 EID (바이트 역순 저장, urma_host.cc:52)
wqe[4] = r.token;                                                       // 접근 토큰 (verbs의 rkey 역할)
wqe[5] = r.address + offset;  wqe[6] = bytes;  wqe[7] = (uint64_t)local;
```

CUDA가 DOCA 헬퍼로 mlx5 WQE를 만드는 것과 달리, 여기선 **UDMA 하드웨어 WQE 포맷을 직접** 비트로 조립한다. SGE는 1개뿐(scatter 없음).

### 5.2 `submit_and_wait()` — doorbell + CQ 폴링 (`:36-57`)

```cpp
q.head = head;
dcci_cacheline((GM_ADDR)&q.head);                       // 캐시 라인 flush
st_dev(head, (__gm__ uint32_t*)q.sqdb, 0);              // ★ AIV가 UDMA SQ doorbell에 직접 store (GPU_SM_DB 대응)
auto* cqe = (__gm__ volatile uint32_t*)(q.cq + (tail % q.cq_depth) * 64);
for (retry < 1000000) {
    dcci_cacheline((GM_ADDR)cqe);                       // 캐시 무효화 후 다시 읽기 (하드웨어 일관성 없음)
    if (((word >> 2) & 1) == ((tail / q.cq_depth) & 1)) continue;   // owner bit 아직
    if (word >> 16) return false;                       // 에러 status
    q.tail = tail + 1;
    st_dev(q.tail & 0xffffff, (__gm__ uint32_t*)q.cqdb, 0);          // UDMA CQ consumer doorbell
    return true;
}
```

**모든 transfer가 완료까지 동기**다. `write_sq` → 완료 → `read_sq_word` → 완료 → `ring` 순이므로 FENCE가 필요 없지만, RTT가 연산마다 쌓인다.
CUDA는 체인을 한 번에 게시하고 NIC FENCE로 순서를 맞춰 RTT를 아낀다 — 원격 노드(RoCE, 수 µs RTT)에서는 이 차이가 크고, Ascend는 같은 호스트(UB, 짧은 RTT)라 단순함을 택한 것으로 보인다.

### 5.3 캐시 관리

```cpp
dcci_cachelines((GM_ADDR)local, bytes - 1);             // DMA 전: 로컬 소스 flush
...
if (!write) dcci_cachelines((GM_ADDR)local, bytes - 1); // DMA 후: 로컬 목적지 invalidate
// read_pages (여러 페이지):
dcci_entire_cache();                                    // 페이지가 여러 할당에 흩어져 있으니 전체 캐시
```

NVIDIA GPU는 GPUDirect RDMA write의 가시성을 하드웨어(`WRITES_ORDERING`)로 보장하지만, AIV는 소프트웨어 캐시 관리가 필요하다. BaM/CUDA 계열 코드에는 없는 부분.

---

## 6. 링크 셋업 — `open_link()` (`link.cc:214-247`)

```
initialize_udma_link(wire endpoint 검증, Geometry/UdmaEndpoint 채움)      urma_host.cc:8
find_source(NPU EID 찾기: RaGetDevEidInfoList)                            link.cc:30
open_cpu(CPU URMA context, jfc/jfr/jetty)                                 link.cc:55   ← 타겟 측 로컬 CPU 엔드포인트
open_npu(HCCP RaCtxInit, CQ, QP(jetty) 생성 → sq/cq 버퍼·doorbell 주소)    link.cc:102
import_target(CTP(Compact Transport Path) 조회 양쪽 → RaCtxQpImport → tpn) link.cc:146
aclrtMemcpy(storage ← DeviceLink image)                                    ← 대칭 HBM(ACLSHMEM)에 link 상태 업로드
```

- **타겟과 initiator가 같은 호스트**다. CPU URMA 장치가 SSD의 SQ/CQ/data/doorbell 세그먼트를 내보내고(`transport_urma.h`), 같은 호스트의 NPU가 UDMA로 접근한다.
- 커널 모듈의 `transport_connect`가 `-EOPNOTSUPP`인 이유: jetty import는 NPU 쪽 HCCP 런타임(유저스페이스)이 처리한다.
- `link_storage_bytes()` = `sizeof(DeviceLink)`를 **ACLSHMEM 대칭 HBM**에 둬야 한다. UDMA가 접근할 수 있는 등록된 메모리이기 때문.
- 큐 재사용 불가: 새 link는 NVMe 큐 초기 상태(tail=0, phase=1, cid=0)를 가정한다. 이전 link가 쓰던 큐를 다시 쓰려면 타겟 STOP → 재초기화가 필요하다(CUDA 쪽도 `DeviceLink` 초기값이 같으므로 동일한 제약이 있다 — endpoint는 큐의 **현재** 상태를 싣지 않는다).

---

## 7. 비교 요약

| | CUDA | Ascend |
|---|---|---|
| 실행 단위 | warp(32 lane) per link | AIV 코어 1개 per link (`core_ratio(0,1)`) |
| 병렬화 | SQE 조립/CQE 판정/WQE 세그먼트를 lane 분할 | 스칼라 루프 |
| 전송 | RoCEv2 RC QP (DOCA GPUNetIO), 원격 노드 | UDMA jetty (HCCP), 같은 호스트 |
| 순서 보장 | 체인 게시 + ordering READ + NIC FENCE | transfer별 동기 완료 + ordering READ |
| 완료 모드 | Fused / Pipelined | Pipelined만 |
| scatter | SGL 최대 16 | 페이지당 WQE 1개 (그룹 게시, 마지막만 completion) |
| CQ doorbell | 보통 unsignaled, 다음 배치가 회수 | 매번 동기 |
| 타임아웃 | ns deadline | stale poll 횟수 |
| 캐시 | 하드웨어 일관 | `dcci_*` 수동 |
| 깊이 | 256~2048 | 256 고정 |
| 보호 | doorbell MR 4B | doorbell 페이지 전체 노출 |
