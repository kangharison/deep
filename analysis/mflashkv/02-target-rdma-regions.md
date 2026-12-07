# 02. Target RDMA 노출 — 5개 MR과 "원격 doorbell" 트릭

- 대상 코드: `mflashkv-study/target/transport_verbs.h` (274줄), `target/transport_urma.h`, `include/mflashkv/target_uapi.h`
- 이전: [[01-target-kernel-module]] · 다음: [[03-cuda-host-setup]]

01에서 만든 NVMe I/O 큐 한 쌍을, 원격 GPU가 **one-sided RDMA만으로** 구동할 수 있게 노출하는 부분이다.
이 파일 하나가 MFlashKV를 "원격 BaM"으로 만드는 핵심이다.

---

## 1. 노출하는 5개 영역

`struct kt_mr regions[5]` (`mflashkv_target.c:109-116`)와 endpoint의 `sq, cq, data, sqdb, cqdb` (`target_uapi.h`):

| idx | 영역 | 물리적 실체 | 크기 | remote 권한 | initiator가 하는 일 |
|---|---|---|---|---|---|
| 0 | `sq` | I/O SQ (coherent DRAM 또는 타겟 GPU HBM) | depth×64B | WRITE+READ | SQE 쓰기, ordering용 8B 읽기 |
| 1 | `cq` | I/O CQ | depth×16B | READ | CQE 스냅샷 읽기 |
| 2 | `data` | staging 슬롯 풀 | depth×4KiB | READ+WRITE | read 결과 가져오기 / write payload 올리기 |
| 3 | `sqdb` | **SSD BAR0의 SQ tail doorbell** | 4B | WRITE | SQ tail 값 쓰기 → SSD에 명령 도착 통지 |
| 4 | `cqdb` | **SSD BAR0의 CQ head doorbell** | 4B | WRITE | CQ head 값 쓰기 → 슬롯 반납 |

```
     initiator RNIC ─── RoCEv2 ───▶ target RNIC ──PCIe──┬──▶ host DRAM: SQ / CQ / data   (MR 0,1,2)
                                                        └──▶ SSD BAR0 + 0x1000 + ...    (MR 3,4)  ← P2P MMIO write
```

MR 3·4가 이 프로젝트의 핵심 트릭이다. RDMA WRITE의 목적지가 메모리가 아니라 **다른 PCIe 디바이스의 레지스터**다.
타겟 RNIC는 받은 RDMA WRITE를 "MR의 DMA 주소로 PCIe memory write"로 내보낼 뿐이므로, 그 주소가 SSD BAR면 그대로 doorbell write가 된다.
CPU는 관여하지 않는다.

---

## 2. `prepare_mr()` — 일반 버퍼와 MMIO를 한 함수로 (`:40-62`)

```c
static int prepare_mr(struct kt_target *t,unsigned int i,void *cpu,dma_addr_t phys,
                      size_t bytes,int access,bool mmio,struct mflashkv_region *ep)
{
    r->bytes=bytes;r->mmio=mmio;r->access=IB_ACCESS_LOCAL_WRITE|access;
    if(mmio)r->dma=dma_map_resource(t->ibdev->dma_device,phys,bytes,DMA_BIDIRECTIONAL,DMA_ATTR_SKIP_CPU_SYNC);
    else    r->dma=ib_dma_map_single(t->ibdev,cpu,bytes,DMA_BIDIRECTIONAL);
```

- **일반 버퍼**: `ib_dma_map_single(ibdev, cpu_va, ...)` → 커널 가상주소를 RNIC 관점 DMA 주소로. (SSD용 `dma_alloc_coherent` 주소와는 별개의 매핑)
- **MMIO (doorbell)**: `dma_map_resource(rnic_dev, phys, ...)`. struct page가 없는 **물리 주소(PCI BAR)**를 다른 디바이스(RNIC)가 접근할 수 있도록 IOMMU에 매핑한다. 커널 문서 `Documentation/core-api/dma-api.rst`의 "for peer-to-peer MMIO" 용도 그대로.
  - IOMMU off면 거의 identity(버스 주소 = 물리 주소), on이면 RNIC용 IOVA가 생긴다.
  - `DMA_ATTR_SKIP_CPU_SYNC`: MMIO에 cache sync는 의미가 없으므로 생략.
  - 인자 `phys = pci_resource_start(ssd,0) + NVME_REG_DBS + (2*qid [+1]) * db_stride` (`:147-150`).

```c
    r->mr=ib_alloc_mr(t->pd,IB_MR_TYPE_MEM_REG,DIV_ROUND_UP(bytes+offset_in_page(r->dma),PAGE_SIZE));
    sg_init_table(&sg,1);sg_dma_address(&sg)=r->dma;sg_dma_len(&sg)=bytes;
    ret=ib_map_mr_sg(r->mr,&sg,1,&offset,PAGE_SIZE);
    if(ret!=1 || r->mr->length!=bytes)return ret<0?ret:-EIO;
    ib_update_fast_reg_key(r->mr,ib_inc_rkey(r->mr->rkey));
    ep->addr=r->mr->iova;ep->rkey=r->mr->rkey;ep->bytes=bytes;
```

- **FRWR(Fast Registration Work Request)** 방식의 MR이다. `ib_alloc_mr` → `ib_map_mr_sg`(DMA 주소 목록을 MR 페이지 테이블에 기록) → 나중에 QP에 `IB_WR_REG_MR`을 post해야 실제로 유효해진다.
  - 유저스페이스 `ibv_reg_mr`은 가상주소를 pin해서 등록하므로 MMIO BAR를 등록하기 어렵다(peer-mem/dma-buf 필요). 커널 FRWR은 **이미 만든 DMA 주소**를 그대로 받으므로 `dma_map_resource` 결과도 등록할 수 있다. 커널 모듈로 만든 이유 중 하나다.
- `ib_map_mr_sg`의 page_size가 4096이므로 MR은 페이지 단위로 매핑되지만, MR의 `length`가 **정확히 4바이트**다. RNIC는 `[iova, iova+length)` 밖의 접근을 remote access error로 거부하므로, rkey가 새어도 이 QID의 doorbell 4바이트만 쓸 수 있다. 주석 "The BAR MRs expose exactly one 32-bit doorbell each" (`:39`).
  - URMA 백엔드는 이 보호가 안 된다 — UMMU가 페이지 단위로 grant하므로 같은 페이지의 다른 doorbell도 열린다 (`transport_urma.h:73-80`, README 경고).
- `ib_inc_rkey`: rkey 하위 8비트(key byte)를 증가시켜, 이전 세션에 같은 MR 인덱스로 받았던 rkey가 무효화되게 한다.
- endpoint에는 `mr->iova`(RNIC가 보는 주소)를 넣는다. initiator는 이 값을 WQE의 `raddr`에 넣는다.

### 2.1 `prepare_data_mr()` — chunk 여러 개를 하나의 MR로 (`:63-86`)

```c
for(i=0;i<t->data_chunks;i++) {
    t->data_nic[i]=ib_dma_map_single(t->ibdev,t->data[i],bytes,DMA_BIDIRECTIONAL);   // chunk별 RNIC 매핑
    sg_dma_address(&sg[i])=t->data_nic[i];sg_dma_len(&sg[i])=bytes;
}
r->mr=ib_alloc_mr(t->pd,IB_MR_TYPE_MEM_REG,t->pool_bytes/PAGE_SIZE);
ret=ib_map_mr_sg(r->mr,sg,t->data_chunks,&offset,PAGE_SIZE);
```

1MiB chunk들이 물리적으로 흩어져 있어도, FRWR MR은 **가상적으로 연속인 iova 공간**을 만든다. 그래서 initiator는 슬롯 i를 `data.addr + i*4096`으로 계산할 수 있다
(주석 "the peer addresses slot i at data.addr + i * 4096 across chunk boundaries").
반면 SSD 쪽은 이런 가상화가 없으므로 슬롯별 실제 DMA 주소 `data_dma[i]`를 2048개 배열로 따로 넘긴다.

**정리: 같은 슬롯 i에 대해**
- SSD가 쓰는 주소 = `ep.data_dma[i]` (SQE의 PRP1)
- RNIC가 쓰는 주소 = `ep.data.addr + i*4096` (WQE의 raddr, MR iova 공간)

### 2.2 HBM 모드 — `prepare_hbm_mr()` (`:2-38`)

```c
for_each_sg(t->hbm_nic.sgt->sgl,sg,t->hbm_nic.sgt->nents,i) {
    ret=mflashkv_slice_dma_segment(sg_dma_address(sg),sg_dma_len(sg),skip,remaining,&part);
    ...
    sg_dma_address(&slice[n])=part.address; sg_dma_len(&slice[n++])=part.bytes;
}
```

하나의 DMA-BUF(SQ|CQ|data 연속 배치)를 RNIC 기준으로 매핑한 SG 리스트에서 `[skip, skip+bytes)` 구간만 잘라 MR을 만든다.
SQ는 skip=0, CQ는 skip=SQ_BYTES, data는 skip=QUEUE_BYTES. 세 MR이 같은 GPU 할당의 서로 다른 부분을 가리킨다.
`hbm_map(..., t->ibdev->dma_device, &t->hbm_nic)` (`:144`)로 **RNIC용 attachment를 따로** 만든 뒤라는 점에 주의 — SSD용 SG(`hbm_ssd`)와 주소가 다르다.

이 모드에서는 원격 initiator GPU → 타겟 RNIC → **타겟 GPU HBM**(SQ/CQ/data) 그리고 SSD → 타겟 GPU HBM이 모두 P2P다. 타겟 호스트 DRAM은 전혀 쓰이지 않는다.

---

## 3. `transport_prepare()` — QP 생성과 MR 준비 (`:115-160`)

```c
t->ibdev=ib_device_get_by_name(target_hca,RDMA_DRIVER_MLX5);   // mlx5 장치만
if(!dev_is_pci(t->ibdev->dma_device))return -EXDEV;            // dma_map_resource를 위해 PCI 디바이스여야
ret=ib_query_port(t->ibdev,port,&port_attr);
t->ep.path_mtu=ib_mtu_enum_to_int(port_attr.active_mtu);       // 로컬 MTU 상한을 endpoint로 제안
if(path_mtu)t->ep.path_mtu=min(t->ep.path_mtu,path_mtu);
ret=rdma_query_gid(t->ibdev,port,gid_index,&gid);              // RoCEv2 GID (IPv4-mapped IPv6 등)
memcpy(t->ep.gid,gid.raw,16);
t->pd=ib_alloc_pd(t->ibdev,0);
t->cq=ib_alloc_cq(t->ibdev,t,32,0,IB_POLL_DIRECT);             // 셋업 WR 완료 확인용, 직접 폴링
init.qp_type=IB_QPT_RC;
init.cap.max_send_wr=16;                                        // REG_MR 5개 post용. 데이터 경로에 send 없음
init.cap.max_recv_wr=1;
init.event_handler=qp_event;init.qp_context=t;
t->qp=ib_create_qp(t->pd,&init);
attr.qp_state=IB_QPS_INIT;attr.qp_access_flags=IB_ACCESS_REMOTE_READ|IB_ACCESS_REMOTE_WRITE;
ib_modify_qp(t->qp,&attr,IB_QP_STATE|IB_QP_PKEY_INDEX|IB_QP_PORT|IB_QP_ACCESS_FLAGS);
t->ep.qpn=t->qp->qp_num;
```

- 타겟 QP는 **responder 전용**이다. 데이터 경로의 모든 RDMA 연산은 initiator가 시작하고, 타겟 RNIC **하드웨어**가 응답한다(RC QP에서 RDMA READ/WRITE 응답은 원격 CPU 개입 없이 NIC가 처리). 그래서 `max_send_wr=16`이면 충분하다.
- `qp_access_flags`에 REMOTE_READ|WRITE: QP 단위 허용. 개별 MR 권한(`r->access`)과 AND 조건으로 적용된다.
- `IB_POLL_DIRECT`: 커널 CQ 폴링 컨텍스트(softirq/workqueue)를 만들지 않는다 — 데이터 경로에 타겟 CPU를 안 쓰겠다는 의도와 일치.

이어서 MR 5개 준비 (`:136-150`):

```c
if(hbm) { prepare_hbm_mr(0 sq), (1 cq), (2 data) }
else    { prepare_mr(t,0,t->queues,0,sq_bytes,WRITE|READ,false,&t->ep.sq);
          prepare_mr(t,1,t->queues+sq_bytes,0,depth*16,READ,false,&t->ep.cq);
          prepare_data_mr(t,&t->ep.data); }
prepare_mr(t,3,NULL,pci_resource_start(t->ssd,0)+NVME_REG_DBS+(2*t->ep.qid)*t->ep.db_stride,4,REMOTE_WRITE,true,&t->ep.sqdb);
prepare_mr(t,4,NULL,pci_resource_start(t->ssd,0)+NVME_REG_DBS+(2*t->ep.qid+1)*t->ep.db_stride,4,REMOTE_WRITE,true,&t->ep.cqdb);
t->state=MFLASHKV_PREPARED;
```

doorbell 주소 계산 (NVMe Base Spec "Submission Queue y Tail Doorbell"):

```
SQyTDBL = BAR0 + 0x1000 + (2y)   * (4 << CAP.DSTRD)
CQyHDBL = BAR0 + 0x1000 + (2y+1) * (4 << CAP.DSTRD)
  y         : 큐 ID (QID, 1부터)
  CAP.DSTRD : doorbell stride (01 문서 §3.2에서 db_stride로 저장)
```

CQ MR이 READ 전용인 점에 주목. initiator가 CQ를 망가뜨릴 수 없다. 반대로 SQ는 READ도 허용 — ordering read([[04-issue-path]]) 때문이다.

---

## 4. `transport_connect()` — RTR/RTS와 MR 활성화 (`:203-250`)

```c
if(peer->abi!=MFLASHKV_ABI || peer->qid!=t->ep.qid || !peer->qpn || peer->qpn>0xffffff)return -EINVAL;  // QPN 24비트
if(!mflashkv_valid_path_mtu(peer->path_mtu) || peer->path_mtu>t->ep.path_mtu)return -EINVAL;          // 협상된 MTU ≤ 내 상한
a.qp_state=IB_QPS_RTR;a.path_mtu=ib_mtu_int_to_enum(peer->path_mtu);a.dest_qp_num=peer->qpn;
a.max_dest_rd_atomic=clamp(rd_atomic,1,16);                    // responder 측 동시 RDMA READ 수용량
a.min_rnr_timer=12;
rdma_ah_set_grh(&a.ah_attr,&gid,0,gid_index,64,traffic_class); // RoCEv2: GRH(hop_limit 64, TC)
ret=resolve_peer(t,&gid,&a.ah_attr);                           // 다음 홉 MAC 해석
ib_modify_qp(... RTR ...);
a.qp_state=IB_QPS_RTS;a.timeout=14;a.retry_cnt=3;a.rnr_retry=3;a.max_rd_atomic=...;
ib_modify_qp(... RTS ...);
```

- `max_dest_rd_atomic`이 중요하다. initiator는 CQ read, ordering read, 데이터 scatter read를 연달아 날리므로, 타겟이 동시에 처리할 수 있는 READ 수(최대 16)와 initiator의 `max_rd_atomic`이 같아야 한다. README: "Configure the same value on both ends."
- `timeout=14`: 4.096µs × 2^14 ≈ 67ms ACK 타임아웃. `retry_cnt=3`.

`resolve_peer()` (`:172-201`): 커널 QP는 유저스페이스 rdma-cm처럼 자동으로 MAC을 채워주지 않는다. `rdma_gid2ip()`로 GID를 IP로 바꾸고, `rdma_resolve_ip()`(ARP/ND)로 다음 홉 MAC을 얻어 `ah->roce.dmac`에 넣는다.
비동기 콜백이므로 `completion`으로 기다리고, 끝나면 `rdma_addr_cancel()`로 콜백 완료를 동기화한 뒤 스택 변수를 버린다.

### 4.1 MR 활성화 — REG_MR WR 5개 (`:224-240`)

```c
for(i=0;i<5;i++) {
    struct ib_reg_wr wr={};
    wr.wr.opcode=IB_WR_REG_MR;wr.wr.send_flags=IB_SEND_SIGNALED;
    wr.mr=t->regions[i].mr;wr.key=wr.mr->rkey;wr.access=t->regions[i].access;
    ret=ib_post_send(t->qp,&wr.wr,&bad);
    do { n=ib_poll_cq(t->cq,1,&wc); ... usleep_range(50,100); } while(1);   // 5초 타임아웃
    if(wc.status || wc.wr_id!=i+1) ... -EIO;
    t->registered++;
}
t->state=MFLASHKV_CONNECTED;
pr_info("... 5 bounded MRs active; no request polling worker\n");
```

FRWR MR은 **이 QP에 REG_MR을 post하고 완료된 시점부터** 원격 접근이 허용된다. 그래서 connect 전에는 endpoint 파일이 새어도 접근할 수 없다.
마지막 로그 "no request polling worker"가 설계 의도를 요약한다 — 이 함수가 끝나면 타겟 CPU의 일은 STOP까지 없다.

### 4.2 장애 감지 — `qp_event()` / `target_state()` (`:87-114`)

```c
case IB_EVENT_QP_FATAL: case IB_EVENT_QP_REQ_ERR: case IB_EVENT_QP_ACCESS_ERR:
    atomic_set(&t->faulted,1);
```

비동기 이벤트 콜백은 `target_lock` 없이 불리므로 atomic으로 sticky fault를 세운다. `target_state()`는 QUERY 때 `ib_query_qp`로 실제 QP 상태(RTS인지)를 다시 확인해, 이벤트가 아직 전달되지 않은 하드웨어 오류도 잡는다.
여기서 fault는 **보고용**일 뿐, 데이터 경로를 멈추는 건 RC QP 자체가 ERR 상태로 가는 하드웨어 동작이다.

---

## 5. `transport_stop()` (`:251-273`)

```c
t->state=MFLASHKV_FAULTED;
ib_destroy_qp(t->qp);                  // ① QP 파괴 → 이후 들어오는 RDMA는 전부 NAK
for(i=0;i<5;i++) { ib_dereg_mr; dma_unmap_resource / ib_dma_unmap_single; }   // ② MR/매핑 해제
for(...) ib_dma_unmap_single(data_nic[i]);
hbm_unmap(t->hbm_buffer,&t->hbm_nic);
ib_free_cq; ib_dealloc_pd; ib_device_put;
```

QP를 먼저 없애야 원격 GPU가 doorbell을 더 칠 수 없다. 그 다음 01 문서 §6의 SSD disable이 이어진다.

---

## 6. URMA(Ascend) 변형 — `transport_urma.h`

| | verbs | URMA |
|---|---|---|
| 장치 | mlx5 RoCE NIC | Huawei UB(UnifiedBus) CPU UDMA 장치 |
| 등록 | FRWR MR + REG_MR WR | `ubcore_register_seg()` (`non_pin=1`, 토큰 랜덤) |
| 키 | rkey | `token_id` + `token_value` (평문 토큰 정책) |
| doorbell 노출 | 정확히 4B (MR length) | **페이지 전체** (UMMU 페이지 단위 grant) — 같은 페이지의 다른 QID doorbell도 노출 |
| data | 하나의 FRWR MR로 chunk 연결 | chunk마다 세그먼트 (`MFLASHKV_URMA_DATA + i`) |
| connect | 커널이 RTR/RTS | `-EOPNOTSUPP` — jetty import는 유저스페이스(NPU HCCP)가 담당 |
| 위치 | 원격 노드 | **같은 호스트** (NPU ↔ 로컬 CPU 엔드포인트) |

```c
db=(void *)t->bar+NVME_REG_DBS+(2*t->ep.qid+i)*t->ep.db_stride;      // ioremap된 커널 VA
urma_region(t,eid_index,MFLASHKV_URMA_SQDB+i,(void *)((uintptr_t)db&PAGE_MASK),PAGE_SIZE,db,4,READ|WRITE);
```

URMA는 DMA 주소가 아니라 **커널 가상주소(VA) + 길이**로 세그먼트를 등록한다. BAR의 ioremap VA를 페이지 정렬해 등록하고, 논리적 주소(`addr`)와 크기(`bytes=4`)는 메타데이터로만 넘긴다.

---

## 7. BaM과 비교 — "doorbell을 누가 어떻게 치는가"

| | BaM | MFlashKV (verbs) |
|---|---|---|
| doorbell 접근 주체 | GPU SM | 원격 GPU SM → 로컬 RNIC → 네트워크 → **타겟 RNIC** |
| 매핑 방법 | 유저스페이스: libnvm 커널 모듈이 BAR를 mmap → `cudaHostRegister(bar, cudaHostRegisterIoMemory)` → `cudaHostGetDevicePointer` (`bam/include/ctrl.h:155`, `queue.h:140`) | 커널: `dma_map_resource(rnic, bar_phys)` → FRWR MR(4B) → rkey |
| 실제 PCIe 트랜잭션 | GPU → (PCIe 스위치/RC) → SSD BAR, posted MWr | 타겟 RNIC → (PCIe) → SSD BAR, posted MWr |
| 필요한 P2P 경로 | GPU ↔ SSD | 타겟 RNIC ↔ SSD (+ 데이터용 RNIC ↔ DRAM 또는 RNIC ↔ 타겟 GPU) |
| 보호 범위 | BAR 전체가 GPU에 노출 (`NVM_CTRL_MEM_MINSIZE`) | 해당 QID doorbell 4B만 |
| SQ 메모리 위치 | GPU HBM (SSD가 P2P로 SQE fetch) | 타겟 DRAM/HBM (RNIC가 쓰고 SSD가 읽음) |

BaM은 "SSD 레지스터를 GPU 주소 공간으로 끌어온다"면, MFlashKV는 "SSD 레지스터를 네트워크 주소 공간(rkey)으로 내보낸다". 둘 다 결국 **SSD 입장에서는 그냥 PCIe posted write 한 개**다.
