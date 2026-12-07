# 03. CUDA 호스트 셋업 — GPU가 NIC를 직접 구동하게 만드는 과정

- 대상 코드: `mflashkv-study/src/cuda/host.cc` (688줄), `src/cuda/host_internal.hpp`, `src/cuda/rdma_queue.hpp`, `include/mflashkv/cuda.hpp`, `include/mflashkv/cuda_link.hpp`, `examples/cuda/common.hpp`
- 이전: [[02-target-rdma-regions]] · 다음: [[04-issue-path]]

호스트 CPU는 **셋업과 정리만** 한다. 이 문서의 결과물은 GPU 메모리에 올라간 `DeviceLink` 구조체 하나이고,
그 안에 GPU 커널이 RNIC를 직접 구동하는 데 필요한 모든 포인터(WQE 버퍼, NIC doorbell, CQ, 원격 주소/rkey)가 들어 있다.

---

## 1. 사용 순서 (예제 `examples/cuda/common.hpp:50-98`)

```
create_context(gpu, hca, gid_index)            ← DOCA verbs 컨텍스트, PD
   │
prepare_link(context, {endpoint=target.bin})   ← 로컬 RC QP/CQ 생성 + RTR/RTS, GPU 메모리에 DeviceLink
   │   → peer.bin (내 QPN, GID, 협상 MTU) 출력
   │   ... 타겟에서 target_ctl connect peer.bin ...
activate_link(link)                            ← 상태 플래그만 Ready로
   │
cudaMalloc(page) + register_buffer(page)       ← payload GPU 메모리를 ibv_reg_mr → lkey
   │
IoBatch{link.device, {&req, &count, cap}, &result} 를 디바이스 메모리에 복사
   │
cudaStreamBeginCapture → submit_batches → finish_batches → EndCapture → cudaGraphLaunch
   │
close_context()                                ← QP를 ERR로 → 동기화 → 해제
```

예제는 블록 1개를 읽지만, `Input` 구조체(요청·개수·결과·IoBatch)를 통째로 디바이스 메모리에 두고 **그래프를 캡처**한다 (`:85-98`).
그래프를 다시 실행할 때 `count`와 `request`만 디바이스 메모리에서 바꾸면 된다는 설계를 예제부터 보여준다.

---

## 2. `create_context()` (`host.cc:449-515`)

```cpp
detail::checked(c, cudaDeviceGetAttribute(&major, cudaDevAttrComputeCapabilityMajor, options.gpu));
detail::require(major >= 9, ENOTSUP);                                         // Hopper(SM90) 이상
detail::require(cuDeviceGetAttribute(&ordering, CU_DEVICE_ATTRIBUTE_GPU_DIRECT_RDMA_WRITES_ORDERING, gpu) == CUDA_SUCCESS);
detail::require(ordering >= CU_FLUSH_GPU_DIRECT_RDMA_WRITES_TO_OWNER, ENOTSUP);
```

**`GPU_DIRECT_RDMA_WRITES_ORDERING ≥ TO_OWNER`가 왜 필요한가.**
RDMA READ의 응답 데이터는 NIC가 GPU 메모리에 PCIe write로 써 넣는다(GPUDirect RDMA). 그 뒤 NIC는 CQE를 (호스트 메모리의) CQ에 쓴다.
GPU 커널이 CQE를 보고 "완료"라고 판단한 순간, 앞서 NIC가 쓴 데이터가 **GPU 스레드에게도 보여야** 한다.
이 속성이 `OWNER` 이상이면 GPU가 자기 메모리에 대한 GPUDirect RDMA write의 순서를 보장한다(별도 flush 불필요). Hopper부터 지원.
BaM에는 이런 체크가 없다 — BaM은 SSD가 GPU 메모리에 쓰고, 같은 GPU가 GPU 메모리의 CQ를 보기 때문에 같은 문제가 PCIe 순서로 해결된다.

```cpp
for (int i = 0; i < count; ++i)
    if (!strcmp(ibv_get_device_name(list[i]), options.hca))
        opened = doca_verbs_bridge_verbs_context_create(list[i], 0, &c->verbs);   // ibv_device → DOCA verbs
c->nic = doca_verbs_bridge_get_ibv_ctx(c->verbs);                                 // 같은 장치의 ibv_context 뷰
const uint32_t active_mtu = 128U << port.active_mtu;                              // IBV_MTU_256=1 → 256B
c->max_path_mtu = options.path_mtu ? std::min(active_mtu, options.path_mtu) : active_mtu;
const auto ooo = doca_verbs_device_attr_get_is_ordering_semantic_supported(caps, OOO_RW, RC);
c->ooo_reads = ooo == DOCA_SUCCESS;
doca_verbs_pd_create(c->verbs, &c->verbs_pd);
c->pd = doca_verbs_bridge_verbs_pd_get_ibv_pd(c->verbs_pd);                       // ibv_reg_mr용 PD
```

- **DOCA verbs bridge**: QP/CQ는 DOCA verbs로 만들고(GPU에서 구동하기 위한 external datapath 기능), MR 등록은 표준 `ibv_reg_mr`을 쓰기 위해 같은 PD의 ibverbs 뷰를 꺼낸다.
- `ooo_reads`: NIC가 RDMA READ/WRITE 데이터를 **순서 무관하게 배치(OOO, out-of-order)**할 수 있으면 켠다. 성능용. 순서가 필요한 지점은 WQE FENCE로 명시한다([[04-issue-path]]).

---

## 3. `prepare_link()` (`host.cc:516-589`)

### 3.1 endpoint 검증 — `import_endpoint()` (`:350-386`)

```cpp
if (e.abi != MFLASHKV_ABI || !mflashkv_valid_path_mtu(e.path_mtu) || !e.qpn || !e.qid || e.qid > MFLASHKV_QPS ||
    !valid_queue_depth(e.depth) ||                     // 256/512/1024/2048 이고 빌드 상수 DEPTH 이하
    e.buffer_slots != e.depth ||                       // 슬롯 수 = 깊이 불변식
    (e.lba_bytes != 512 && ... 4096) ||
    !valid_region(e.sq, depth*64) || !valid_region(e.cq, depth*16) || !valid_region(e.data, depth*4096) ||
    e.sqdb.bytes != 4 || e.cqdb.bytes != 4)            // doorbell MR은 정확히 4바이트
    return -EINVAL;
const uint64_t total = e.ns_blocks / (kBlockBytes / e.lba_bytes);     // 네임스페이스 전체를 4KiB 블록 수로
n = {ssd_id, nsid, qid, lba_bytes, ns_blocks, depth, buffer_slots,
     first_block, block_count ? block_count : total - first_block};   // 0이면 나머지 전부
for (i < e.depth) { if (!e.data_dma[i] || (e.data_dma[i] & 4095)) return -EINVAL; m.data_dma[i] = e.data_dma[i]; }
```

`first_block`/`block_count`로 **link마다 네임스페이스의 일부 구간만** 할당할 수 있다. GPU 요청의 `block_id`는 이 구간 기준 상대 번호이고,
SQE의 SLBA는 `(first_block + block_id) * lbas`로 계산된다. 여러 GPU가 같은 SSD를 나눠 쓸 때 구간 격리 역할을 한다.

### 3.2 로컬 RC QP 만들기 — `configure_nic()` (`:228-346`)

```cpp
doca_verbs_cq_attr_set_external_datapath_en(cq_attr.value, 1);   // ★ CQ를 라이브러리가 아니라 외부(GPU)가 폴링
const uint32_t entries = kRnicRing;                              // = max(128, MFLASHKV_IO_DEPTH)
doca_verbs_cq_attr_set_cq_size(cq_attr.value, entries);
doca_verbs_qp_init_attr_set_qp_type(init, DOCA_VERBS_QP_TYPE_RC);
doca_verbs_qp_init_attr_set_external_datapath_en(init, 1);      // ★ SQ도 외부(GPU)가 WQE 작성/doorbell
doca_verbs_qp_init_attr_set_sq_wr(init, entries);
doca_verbs_qp_init_attr_set_send_max_sges(init, kReadSge);       // 16: WQE 하나에 최대 16 페이지
doca_verbs_qp_init_attr_set_send_dbr_mode(init, DOCA_VERBS_QP_SEND_DBR_MODE_DBR_VALID);  // GPU가 DBREC 먼저 갱신
if (c->ooo_reads) doca_verbs_qp_init_attr_set_ordering_semantic(init, DOCA_VERBS_QP_ORDERING_SEMANTIC_OOO_RW);
```

`kRnicRing` 크기 근거 (`rdma_queue.hpp:9-13`):

```cpp
static_assert((kMaxWaveRequests / kReadSge + 1) * ((2 + kReadSge + 3) / 4) + 2 + 2 + 2 + 1 <= kRnicRing);
//   ├ 최대 wave(depth-1개) 페이지를 16개씩 SGL WQE로 → 각 WQE가 ceil((2+16)/4)=5 WQEBB
//   ├ + SQ write 2 (wrap) + ordering read 1 + doorbell 1   → "2 + 2" 
//   ├ + CQ read 2 (wrap)                                  → "+ 2"
//   └ + 직전 배치의 미회수 CQ head doorbell 1               → "+ 1"
```

한 wave의 issue 체인 + 첫 finish 체인이 **NIC SQ를 비우지 않고** 들어가도록 크기를 맞췄다. issue 커널이 NIC 완료를 기다리지 않고 바로 반환할 수 있는 근거다.

RC 상태 전이 (`:259-307`): 표준 ibverbs와 동일.

| 단계 | 핵심 속성 |
|---|---|
| INIT | port, pkey 0, remote read/write 허용 |
| RTR | AH(GID, sgid_index, hop_limit 64, TC), path_mtu = `ctz(bytes)-8`, dest_qp = 타겟 QPN, rq_psn 0, max_dest_rd_atomic |
| RTS | sq_psn 0, ack_timeout 14, retry 3, rnr_retry 3, **max_rd_atomic** (동시 RDMA READ 개수, 타겟과 동일해야) |

타겟 QPN을 이미 알고 있으므로(target.bin) **initiator 쪽은 prepare 단계에서 바로 RTS까지** 간다. 타겟 쪽은 peer.bin을 받은 뒤 connect에서 RTS가 된다.

### 3.3 WQ/CQ를 GPU 주소 공간에 매핑 (`:308-345`)

```cpp
doca_verbs_qp_get_wq(r->qp, &sq, &sq_entries, &rq, ...);            // libmlx5가 할당한 SQ 버퍼 (호스트 메모리)
doca_verbs_cq_get_wq(r->cq, &cq, &cq_entries, &cq_stride);
doca_verbs_cq_get_dbr_addr(r->cq, &cq_uar, &cq_ci, &cq_arm);
for (i < cq_entries) reinterpret_cast<mlx5_cqe64*>(cq)[i].op_own = 0xf1;   // opcode=0xF(INVALID), owner=1
```

`op_own = 0xf1`: mlx5 CQE의 마지막 바이트는 상위 4비트 opcode, 최하위 비트 owner. `0xF`=`MLX5_CQE_INVALID`로 초기화해 GPU 폴러가 쓰레기 값을 완료로 오인하지 않게 한다.

```cpp
n.sq_num_shift8      = n.sq_num << 8;                     // WQE ctrl seg의 qpn_ds 상위 24비트
n.sq_num_shift8_be_1ds .. _4ds = htobe32(sq_num<<8 | k);  // ds(16B 세그먼트 수) 1~4를 미리 빅엔디안으로
n.sq_wqe_daddr = map_gpu(r, sq, sq_entries * 64);          // SQ 버퍼 → GPU 포인터
n.sq_dbrec     = map_gpu(r, dbr_addr + MLX5_SND_DBR, 4);   // send doorbell record (호스트 메모리)
n.sq_db        = map_gpu(r, uar_addr, 8, true);            // ★ UAR (NIC BAR의 doorbell 페이지) — mmio=true
n.cq_sq.cqe_daddr = map_gpu(r, cq, cq_entries * 64);
n.cq_sq.dbrec     = map_gpu(r, cq_ci, 4);
n.cq_sq.mem_type  = DOCA_GPUNETIO_VERBS_MEM_TYPE_HOST;     // WQ/CQ가 호스트 메모리에 있음 → 시스템 스코프 펜스 필요
n.nic_handler     = DOCA_GPUNETIO_VERBS_NIC_HANDLER_GPU_SM_DB;   // GPU SM이 직접 NIC doorbell을 침
```

`doca_gpu_dev_verbs_qp` 구조체(DOCA 제공)를 호스트에서 채운 뒤 GPU 메모리(`RdmaQueue`)로 복사한다.

**물리적 배치 정리**:

```
 호스트 DRAM: [ NIC SQ (WQE 링) ][ NIC CQ ][ DBREC ]   ← libmlx5 할당. GPU는 cudaHostRegister로 매핑해 PCIe 너머로 읽고 씀
 NIC BAR    : [ UAR doorbell page ]                    ← GPU가 cudaHostRegisterIoMemory로 매핑, MMIO write
 GPU HBM    : [ LocalStorage: SQE staging | CQ snapshot | db values ] [ RdmaQueue ] [ DeviceLink ] [ payload ]
```

GPU가 WQE를 **호스트 메모리**에 쓰고(PCIe write), NIC doorbell을 **NIC BAR**에 친다(PCIe MMIO write). NIC는 호스트 메모리에서 WQE를 가져가고(PCIe read), 데이터는 GPU HBM과 주고받는다(GPUDirect RDMA).

### 3.4 `map_gpu()` — 페이지 단위 cudaHostRegister + 참조 카운트 (`:147-178`)

```cpp
const uintptr_t begin = address & ~4095, end = (address + bytes + 4095) & ~4095;
for (page = begin; page < end; page += 4096) {
    auto inserted = c->mappings.emplace(page, HostMapping{});         // 컨텍스트 전역 맵
    if (inserted.second)
        cudaHostRegister(page, 4096, cudaHostRegisterMapped | (mmio ? cudaHostRegisterIoMemory : 0));
    else
        require(m.mmio == mmio, EINVAL);                               // 같은 페이지를 mmio/일반으로 섞어 등록 금지
    ++m.references;
    r->mappings.push_back(page);
    if (!m.gpu) cudaHostGetDevicePointer(&m.gpu, page, 0);
    require(gpu == first_gpu + page - begin, ENOTSUP);                 // 여러 페이지의 GPU VA가 연속이어야
}
return first_gpu + address - begin;
```

- 페이지 단위로 등록하는 이유: DBREC·UAR 같은 작은 영역은 libmlx5가 **여러 QP에 같은 페이지를 공유**시킨다. 이미 등록된 페이지를 다시 `cudaHostRegister`하면 실패하므로 컨텍스트 전역 맵(`IoContext::mappings`)에 참조 카운트를 둔다.
- `cudaHostRegisterIoMemory`: BaM이 NVMe BAR를 GPU에 매핑할 때 쓰는 바로 그 플래그 (`bam/include/ctrl.h:155`). **여기서는 NVMe가 아니라 NIC의 BAR(UAR)를 매핑한다.**
- 마지막 연속성 검사: 페이지마다 따로 등록하면 GPU VA가 연속이 안 될 수 있다. SQ 링처럼 여러 페이지에 걸친 버퍼는 연속이어야 하므로 아니면 `-ENOTSUP`.

### 3.5 GPU 메모리 할당과 MR 등록 (`:540-563`)

```cpp
allocate_gpu(c, r->storage, sizeof(LocalStorage));     // cudaMalloc(bytes+4095) 후 4KiB 정렬
allocate_gpu(c, r->backend, sizeof(backend));          // RdmaQueue
cudaMemset(r->storage.address, 0, ...);
cuPointerSetAttribute(&1, CU_POINTER_ATTRIBUTE_SYNC_MEMOPS, storage.base);
cuPointerSetAttribute(&1, CU_POINTER_ATTRIBUTE_SYNC_MEMOPS, backend.base);
r->storage_mr = ibv_reg_mr(c->pd, storage.address, storage.bytes, IBV_ACCESS_LOCAL_WRITE);
r->backend_mr = ibv_reg_mr(c->pd, backend.address, backend.bytes, IBV_ACCESS_LOCAL_WRITE);
backend.lkey = r->backend_mr->lkey;
cudaMemcpy(r->backend.address, &backend, sizeof(backend), H2D);    // RdmaQueue → GPU
initial.local = {storage.address, storage_mr->lkey};
initial.remote.connection = backend.address;
cudaMalloc(&r->device, sizeof(DeviceLink));
cudaMemcpy(r->device, &initial, sizeof(initial), H2D);             // DeviceLink → GPU
```

- `SYNC_MEMOPS`: 이 할당에 대한 cudaMemcpy 등이 완료 후 반환되도록 강제. GPUDirect RDMA 문서에서 NIC가 접근하는 GPU 버퍼에 권장되는 설정 — 호스트 측 메모리 연산과 NIC DMA 사이의 일관성.
- `ibv_reg_mr(GPU 주소)`: nvidia-peermem(또는 dma-buf)으로 GPU 메모리를 NIC에 등록. **권한이 `LOCAL_WRITE`뿐**이다. initiator 메모리는 원격에서 접근 불가. 모든 전송을 initiator가 스스로 당기고(READ) 민다(WRITE).
- `LocalStorage` (`cuda_link.hpp:47-52`): `nvme_sq_staging[depth]`(64B×depth) + `nvme_cq_snapshot[depth]`(16B×depth) + doorbell 값 2개. 4KiB 정렬. 이 버퍼가 RDMA의 **local 쪽** 주소로 쓰인다.
- `RdmaQueue` (`rdma_queue.hpp:15-19`): `doca_gpu_dev_verbs_qp nic` + `ordering_scratch`(ordering READ의 의미 없는 목적지) + 그 lkey.

마지막으로 peer endpoint 작성 (`:573-578`): abi, 협상 MTU(`min(로컬 상한, 타겟 제안)`), qid, **내 QPN, 내 GID**. 이것이 peer.bin이 되어 타겟 `connect`에 들어간다.

---

## 4. `DeviceLink` — GPU에 상주하는 link 상태 (`cuda_link.hpp:104-110`)

```cpp
struct DeviceLink : IoLinkDevice {
    uint64_t link_id, timeout_ns;
    LinkLocalDevice  local {storage*, lkey};
    LinkRemoteDevice remote {RemoteNvme nvme; RemoteMemory memory; RdmaQueue* connection;};
    LinkStateDevice  state {NvmeState nvme; NicState nic; SubmitState submit; uint32_t fault;};
    LinkStatistics   statistics;
};
```

| 필드 | 설정자 | 읽는 자 | 의미 |
|---|---|---|---|
| `remote.nvme` | `import_endpoint` (호스트, 1회) | issue/finish | nsid, qid, lba_bytes, depth, first_block, block_count — 불변 |
| `remote.memory` | `import_endpoint` | issue/finish | 5개 region(addr,rkey,bytes) + `data_dma[]` — 불변 |
| `state.nvme.sq_tail` | `submit_wave` (leader) | `submit_wave`, `publish_nvme_sq` | 원격 NVMe SQ의 tail. GPU만 아는 진실 |
| `state.nvme.cq_head`, `cq_phase` | `consume_cq` (leader) | `finish_wave` | 원격 NVMe CQ 소비 위치와 기대 phase |
| `state.nvme.next_cid` | `submit_wave` | `submit_wave` | 다음 wave의 base CID. `[0,65534]` 순환 |
| `state.nic.sq_reclaim_index` | `finish()` (NIC CQ 폴링) | `enqueue`, `ring` | NIC가 완료를 보고한 WQEBB 위치 (NIC SQ consumer) |
| `state.nic.sq_pending_blocks` | `enqueue`, `scatter_pages`, `finish()` | 공간 계산 | 게시했지만 아직 회수 안 된 WQEBB 수 |
| `state.submit` | `issue`/`submit_wave` | `finish` 커널 | **issue→finish 커널 간 바통**: 진행 중 wave의 count, base_cid, op, deadline |
| `state.fault` | `finish` 커널 | 모든 경로 | sticky. 1이면 이후 submit 거부 |

동기화: link당 warp 1개가 독점하고, `issue`와 `finish`는 **같은 스트림에서 순차 실행**되므로 커널 간 경쟁이 없다. warp 안에서는 leader(lane 0)만 상태를 쓰고 `__syncwarp` + `__shfl_sync`로 다른 lane에 전파한다.
BaM의 `nvm_queue_t`가 수많은 스레드 사이에서 `simt::atomic`으로 tail/head/ticket을 관리하는 것과 정반대다 ([[07-bam-code-comparison]]).

---

## 5. `register_buffer()` (`:390-421`)

```cpp
check_gpu_range(c, address, bytes);                         // cudaPointerGetAttributes: 이 GPU의 device 메모리인지
cuMemGetAddressRange(&allocation, &allocation_bytes, address);
cuPointerSetAttribute(&1, CU_POINTER_ATTRIBUTE_SYNC_MEMOPS, allocation);
r->mr = ibv_reg_mr(c->pd, address, bytes, IBV_ACCESS_LOCAL_WRITE);
buffer->view = {address, bytes, r->mr->lkey};
```

payload 페이지의 lkey는 요청마다 `IoRequest.lkey`로 넘긴다. 그래서 **한 배치가 여러 등록 영역에 걸친 페이지를 섞어도** 된다 (예: 서빙 엔진의 HBM KV 캐시 풀 여러 개). WQE의 data segment마다 lkey가 따로 들어가기 때문이다.

---

## 6. 에러 모델과 정리 (`:25-94`, `:612-687`)

`cuda_failure()`는 CUDA 에러를 세 종류로 분류한다.

| 종류 | 예 | 처리 |
|---|---|---|
| 일시적 | `cudaErrorMemoryAllocation`, stream capture 관련 | `-ENOMEM` / `-ECANCELED` 반환, 컨텍스트 유지 |
| 컨텍스트 손상(sticky) | `IllegalAddress`, `LaunchFailure`, `ECCUncorrectable` 등 | `process_exit_required=true` → 이후 모든 close가 `-EOWNERDEAD` |
| 그 외 | | `closing=true`, 모든 QP 격리 |

어떤 경우든 먼저 `isolate_context()` → 모든 QP를 **ERR 상태**로 전이(`isolate_qp` `:25`). ERR 상태 QP는 게시된 WQE를 처리하지 않으므로,
GPU가 망가져도 NIC가 원격 SSD에 doorbell을 계속 쏘거나 해제될 GPU 메모리에 DMA하는 일을 막는다.
CUDA 컨텍스트가 죽으면 `cudaFree`도 신뢰할 수 없으므로, 메모리는 잡아둔 채 프로세스 종료로 정리하라는 것이 `-EOWNERDEAD`의 의미다.

`close_context()` 순서: QP 격리 → `cudaDeviceSynchronize` → link별 `release_link`(GPU 매핑 해제 → QP/CQ destroy → MR dereg → GPU free) → buffer MR dereg → PD/context destroy.
`release_link` 주석 "Unmap before libmlx5 frees its backing pages" — `cudaHostUnregister`를 QP destroy보다 먼저 해야 libmlx5가 해제한 페이지를 GPU가 계속 매핑하고 있는 상황을 피한다.

---

## 7. BaM 초기화와 비교

| | BaM (`bam/include/ctrl.h`, `queue.h`) | MFlashKV CUDA |
|---|---|---|
| 커널 모듈 | libnvm 모듈이 BAR mmap, DMA 매핑 ioctl 제공 | 없음 (initiator 쪽). 타겟에만 있음 |
| NVMe 큐 생성 | 유저스페이스 libnvm이 admin 명령으로 직접 (`nvm_admin_cq_create`, `queue.h:134`) | 타겟 커널 모듈이 생성, initiator는 endpoint만 받음 |
| GPU에 매핑하는 MMIO | NVMe BAR (doorbell) — `cudaHostRegister(mm_ptr, ..., IoMemory)` (`ctrl.h:155`) | NIC UAR (NIC doorbell) — 같은 API |
| 큐 메모리 | SQ/CQ를 GPU 메모리에 두고 nvidia_p2p로 SSD에 노출 | NIC SQ/CQ는 호스트 메모리(libmlx5), NVMe SQ/CQ는 원격 |
| 디바이스 상태 구조체 | `QueuePair`(`d_qps`) — `nvm_queue_t sq, cq` | `DeviceLink` |
| 버퍼 등록 | `createDma` → nvidia_p2p_get_pages → PRP용 IOVA | `ibv_reg_mr` → lkey |
