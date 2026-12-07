# 01. Target 커널 모듈 — NVMe 컨트롤러 직접 소유와 I/O 큐 생성

- 대상 코드: `mflashkv-study/target/mflashkv_target.c` (619줄), `target/dma_slots.h`, `target/nvme_qos.h`, `target/target_ctl.c`, `target/target_hbm.c`
- 상위 문서: [[README]] · 다음: [[02-target-rdma-regions]]
- 비교: BaM 커널 모듈 [[bam/06-kernel-module]], 리눅스 NVMe 드라이버 초기화 [[kernel/]]

이 모듈은 **유저스페이스 도움 없이 커널 안에서 NVMe 컨트롤러를 처음부터 초기화하는 미니 NVMe 드라이버**다.
리눅스 `drivers/nvme/host/pci.c`가 하는 일(컨트롤러 reset → admin 큐 → identify → I/O 큐 생성)을 약 250줄로 줄여 놓았고,
여기에 "만든 큐를 RDMA로 원격에 노출"하는 기능이 붙어 있다. 인터럽트, blk-mq, 네임스페이스 블록 디바이스는 **전부 없다**.

---

## 1. 실행 흐름 전체

```
insmod mflashkv_target.ko bdfs=0000:41:00.0 serials=XXXX hca=mlx5_0 gid_index=3 queue_count=1 queue_depth=256
  └─ target_init()                                  :549
       ├─ 파라미터 검증 (gid_index, queue_count ≤ 160, depth ∈ {256,512,1024,2048}, bdfs↔serials 개수 일치)
       ├─ mflashkv_qos_config()  (rr/wrr, 가중치 → Arbitration feature 값)
       ├─ misc_register("/dev/mflashkv_target", mode 0600)
       └─ for each SSD index i:
            nvme_start(&targets[i][0], i)            :221
              ├─ PCI claim, BAR0 map, CAP 검사
              ├─ CC.EN=0 → admin 큐 할당 → CC.EN=1
              ├─ Identify Controller (시리얼 대조) / Identify Namespace 1
              ├─ (WRR) Set/Get Features Arbitration
              ├─ Set Features Number of Queues
              └─ for qid in 1..queue_count:
                   SQ+CQ coherent 메모리, staging 풀(1MiB chunk), data_dma[] 채움
                   create_io_queues()  (DRAM 모드만 — HBM 모드는 PREPARE 때)   :203
       lifecycle = READY

target_ctl prepare 0 1 target.bin   →  ioctl(MFLASHKV_PREPARE)  → transport_prepare()   [02 문서]
target_ctl connect 0 1 peer.bin     →  ioctl(MFLASHKV_CONNECT)  → transport_connect()   [02 문서]
   ... 이후 데이터 경로에는 CPU 코드가 한 줄도 실행되지 않음 ...
target_ctl stop 0                   →  ioctl(MFLASHKV_STOP)     → target_stop()          :438
```

---

## 2. 전역 상태와 자료구조

### 2.1 모듈 파라미터 (`:34-110`)

| 파라미터 | 의미 | 쓰이는 곳 |
|---|---|---|
| `bdfs[]`, `serials[]` | SSD PCI 주소와 시리얼. 인덱스가 같으면 같은 SSD | `nvme_start()` |
| `hca`, `ssd_hcas[]` | 타겟 측 RDMA 장치 이름 (SSD별 지정 가능) | `transport_prepare()` |
| `gid_index`, `port`, `path_mtu`, `traffic_class`, `rd_atomic` | RoCEv2 QP 속성 | verbs 전송 |
| `hbm` | 큐·staging을 DRAM 대신 타겟 GPU HBM(DMA-BUF)에 둠 | `nvme_start`, `set_hbm` |
| `queue_count` (기본 160) | SSD당 만들 I/O 큐 쌍 수 | Set Features Number of Queues |
| `queue_depth`, `queue_depths[]` | 기본 깊이와 QID별 덮어쓰기 | `qid_depth()` `:165` |
| `arbitration`, `queue_priorities[]`, `*_weight`, `arbitration_burst` | NVMe WRR 중재 | `nvme_qos.h` |

모든 파라미터가 `0400`(root read-only)이라 로드 후 변경 불가. 런타임 변경 시나리오가 아예 없다.

### 2.2 `struct kt_target` (`:122-153`) — "SSD 하나 × QID 하나"

```c
static struct kt_target targets[MFLASHKV_MAX_TARGETS /*8*/][MFLASHKV_QPS /*160*/];
```

정적 2차원 배열이다. `targets[i][0]`은 **컨트롤러 대표** 역할(BAR, admin 큐 소유)도 겸하고, `targets[i][j]`는 QID j+1의 I/O 큐를 나타낸다.

| 필드 | 설정자 | 의미 |
|---|---|---|
| `ssd`, `bar` | `nvme_start` | `pci_get_domain_bus_and_slot()` 결과, `pci_iomap(ssd,0,0)` (모든 QID가 같은 값 공유) |
| `admin`, `admin_dma` | `nvme_start` | 3페이지 coherent: [0]=admin SQ, [1]=admin CQ, [2]=identify 결과 버퍼 |
| `atail`, `ahead`, `acid`, `aphase` | `admin_submit` | admin 큐 소프트웨어 상태 (tail, head, CID 카운터, 기대 phase) |
| `admin_desynced` | `admin_submit` | 타임아웃/CID 불일치 발생 시 true → 이후 admin 명령 전부 거부 |
| `queues`, `queues_dma`, `sq_dma`, `cq_dma` | `nvme_start` (DRAM) / `set_hbm` (HBM) | I/O SQ(depth×64B) 바로 뒤에 CQ(depth×16B)가 붙은 단일 coherent 할당 |
| `data[]`, `data_dma[]`, `data_chunks` | `nvme_start` | staging 풀. 1MiB 단위 chunk로 쪼개 `dma_alloc_coherent` (큰 연속 할당 실패 회피) |
| `data_nic[]`, `data_nic_mapped` | `prepare_data_mr` | 같은 chunk를 **RNIC 기준**으로 다시 매핑한 주소 |
| `ep` (`struct mflashkv_endpoint`) | 여러 곳 | 원격에 내보낼 정보 전체. `ep.data_dma[i]` = 슬롯 i의 **SSD 기준** DMA 주소 |
| `state` | ioctl 경로 | `NVME_READY(0) → PREPARED(1) → CONNECTED(2)`, 실패 시 `FAULTED(3)` |
| `faulted` (atomic) | `qp_event` 콜백 | QP 비동기 에러. 락 없이 세팅되므로 atomic |
| `ibdev/pd/cq/qp/regions[5]` | verbs 전송 | 02 문서 |
| `hbm_buffer`, `hbm_ssd`, `hbm_nic`, `hbm_owner` | `set_hbm` | DMA-BUF 및 SSD용/NIC용 두 개의 attachment, 소유 file |

**핵심 포인트: 같은 staging 메모리에 주소가 두 개 있다.**
`data_dma[c]`는 `dma_alloc_coherent(&ssd->dev, ...)`가 돌려준 SSD 관점 IOVA, `data_nic[c]`는 `ib_dma_map_single(ibdev, ...)`가 돌려준 RNIC 관점 IOVA.
IOMMU가 켜져 있으면 두 값이 다르다. SQE의 PRP1에는 SSD 관점 주소를, RDMA WQE의 remote addr에는 MR의 iova를 써야 한다.
이 둘을 initiator에게 각각 `ep.data_dma[]`와 `ep.data.addr`로 따로 넘겨주는 이유다 ([[bam/05-dma-mapping]]의 IOVA 논의와 같은 문제).

### 2.3 라이프사이클 (`:158`)

```c
enum target_lifecycle { INITIALIZING, READY, RECOVERY_ONLY, DEAD };
```

- `INITIALIZING`: init 진행 중. `open()`이 `-EAGAIN` (`:544`)
- `READY`: 정상
- `RECOVERY_ONLY`: init 실패 후 `target_stop()`조차 실패 → 모듈은 남겨두고 `QUERY/STOP`만 허용 (`:497`). **DMA가 살아있을 수 있는 메모리를 해제하지 않기 위해** 모듈 언로드도 막는다(`__module_get` 유지)
- `DEAD`: init 실패 후 정리 완료

`target_lock`(mutex)이 모든 ioctl과 init을 직렬화한다. 데이터 경로는 이 락과 무관하다(데이터 경로에 CPU가 없으므로).

---

## 3. `nvme_start()` 라인 단위 (`:221-352`)

### 3.1 디바이스 확보

```c
if(strlen(bdfs[index])!=12 || sscanf(bdfs[index],"%x:%x:%x.%x",...)!=4 ...) return -EINVAL;   // "0000:41:00.0" 형식 강제
t->ssd=pci_get_domain_bus_and_slot(domain,bus,PCI_DEVFN(slot,fn));                           // refcount 증가
if(t->ssd->driver || (vendor != 0x1e3b && != 0x144d && != HUAWEI) ||
   t->ssd->class!=PCI_CLASS_STORAGE_EXPRESS) return -EBUSY;
```

- `t->ssd->driver`가 NULL이어야 한다 → **nvme 드라이버가 unbind된 상태**를 요구. 커널 nvme 드라이버와 동시에 같은 컨트롤러를 만지면 CC 리셋으로 서로의 큐를 날려버리기 때문.
- vendor 화이트리스트: 0x1e3b(DapuStor), 0x144d(Samsung), 0x19e5(Huawei). 실험한 SSD만 허용하는 안전장치.
- PCI class `0x010802`(NVMe)만 허용.

```c
pci_enable_device_mem(t->ssd);              // memory BAR만 enable (I/O BAR 불필요)
pci_request_region(t->ssd,0,"mflashkv_target"); // BAR0 독점 선언 — 다른 드라이버가 같은 BAR 잡는 것 방지
dma_set_mask_and_coherent(&t->ssd->dev,DMA_BIT_MASK(64));
t->bar=pci_iomap(t->ssd,0,0);               // BAR0 전체 ioremap
cap=readq(t->bar+NVME_REG_CAP);             // 0x00 CAP (64bit)
```

### 3.2 CAP 검사

```c
t->ep.db_stride=4U<<NVME_CAP_STRIDE(cap);       // CAP.DSTRD: doorbell 간격 = 4 << DSTRD 바이트
if(PAGE_SIZE!=4096 || NVME_CAP_MPSMIN(cap) ||   // 호스트 페이지 4K, 컨트롤러 최소 페이지 4K(MPSMIN=0)
   NVME_CAP_MQES(cap)<max_depth-1 ||            // MQES는 0-based. depth-1 이상이어야 depth 큐 생성 가능
   !(NVME_CAP_CSS(cap)&1) ||                    // NVM command set 지원
   pci_resource_len(t->ssd,0)<4096+2*(queue_count+1)*t->ep.db_stride) // BAR가 모든 doorbell을 포함할 만큼 큰가
    return -EINVAL;
```

마지막 조건이 중요하다. doorbell 레지스터는 `BAR0 + 0x1000 + (2*qid + is_cq) * stride`에 있다(NVMe Base Spec §3.1.x "SQyTDBL/CQyHDBL").
QID가 160까지 가면 BAR에 그만큼 공간이 있어야 한다.

### 3.3 컨트롤러 리셋과 admin 큐

```c
__module_get(THIS_MODULE);t->held=true;t->running=true;   // 여기부터는 SSD DMA가 켜질 수 있음 → 모듈 언로드 금지
writel(0,t->bar+NVME_REG_CC);ret=wait_ready(t,false);      // CC.EN=0 → CSTS.RDY=0 대기 (이전 상태 quiesce)
t->running=false;
t->admin=dma_alloc_coherent(&t->ssd->dev,3*PAGE_SIZE,&t->admin_dma,GFP_KERNEL);
t->aphase=1;                                               // 첫 바퀴 CQE의 phase bit는 1
pci_set_master(t->ssd);                                    // bus mastering ON — SSD가 DMA를 내보낼 수 있게
writel(~0U,t->bar+NVME_REG_INTMS);                         // ★ 모든 인터럽트 벡터 mask (INTMS = 0x0C)
writel((DEPTH-1)|((DEPTH-1)<<16),t->bar+NVME_REG_AQA);    // admin SQ/CQ 크기 16 (0-based 15)
writeq(t->admin_dma,t->bar+NVME_REG_ASQ);                  // admin SQ = page 0
writeq(t->admin_dma+PAGE_SIZE,t->bar+NVME_REG_ACQ);        // admin CQ = page 1
t->running=true;
writel(NVME_CC_ENABLE|(6U<<16)|(4U<<20)|(use_wrr?NVME_CC_AMS_WRRU:0),t->bar+NVME_REG_CC);
ret=wait_ready(t,true);
```

CC 값 해석 (NVMe Base Spec, Controller Configuration):

| 비트 | 값 | 의미 |
|---|---|---|
| EN (bit 0) | 1 | 컨트롤러 enable |
| CSS (6:4) | 0 | NVM command set |
| MPS (10:7) | 0 | 메모리 페이지 4KiB (2^(12+0)) |
| AMS (13:11) | 0 또는 1 | Round Robin / Weighted Round Robin with Urgent |
| IOSQES (19:16) | 6 | I/O SQE 크기 2^6 = 64B |
| IOCQES (23:20) | 4 | I/O CQE 크기 2^4 = 16B |

`wait_ready()` (`:173`)는 `readl_poll_timeout(CSTS, s, s!=~0U && RDY==on, 1000us, 10s)`.
`s!=~0U` 체크는 디바이스가 PCIe에서 사라졌을 때(모든 비트 1) 잘못 ready로 판정하지 않기 위함.

**리눅스 nvme 드라이버와 비교**: `nvme_pci_configure_admin_queue()` → `nvme_disable_ctrl()` → `lo_hi_writeq(ASQ/ACQ)` → `nvme_enable_ctrl()`로 같은 순서다.
차이는 (1) 인터럽트 벡터를 아예 할당하지 않고 INTMS로 전부 마스크, (2) admin 큐도 폴링.

### 3.4 `admin_submit()` — 동기 폴링 admin 명령 (`:179-201`)

```c
cid=++t->acid;                                                  // admin CID 단순 증가
cmd->common.command_id=cpu_to_le16(cid);
((struct nvme_command*)t->admin)[t->atail]=*cmd;                // admin SQ[tail]에 64B 복사
dma_wmb();                                                      // SQE 쓰기가 doorbell보다 먼저 메모리에 보이도록
t->atail=(t->atail+1)%DEPTH;
writel(t->atail,t->bar+NVME_REG_DBS);                           // SQ0 tail doorbell (0x1000)
do {
    status=le16_to_cpu(READ_ONCE(cq[t->ahead].status));
    if((status&1)==t->aphase)break;                             // phase bit 뒤집힘 = 새 CQE 도착
    if(time_after(jiffies,end)){t->admin_desynced=true;return -ETIMEDOUT;}
    usleep_range(50,100);                                       // 5초까지 50~100us 간격 폴링
} while(1);
dma_rmb();                                                      // status를 본 뒤에 나머지 CQE 필드를 읽음
if(le16_to_cpu(cq[t->ahead].command_id)!=cid){t->admin_desynced=true;return -EIO;}
t->admin_result=le32_to_cpu(cq[t->ahead].result.u32);           // DW0 (Set Features 결과 등)
if(++t->ahead==DEPTH){t->ahead=0;t->aphase^=1;}                 // wrap 시 phase 반전
writel(t->ahead,t->bar+NVME_REG_DBS+t->ep.db_stride);           // CQ0 head doorbell (0x1000 + stride)
return (status>>1)?-EIO:0;                                      // status field(SC/SCT) ≠ 0 → 실패
```

- `dma_wmb()/dma_rmb()`: coherent 메모리 대상 배리어. 리눅스 `nvme_submit_cmd()`의 `writel` 앞 `wmb`와 같은 역할.
- `admin_desynced`: 타임아웃 뒤에 늦게 온 CQE가 다음 명령의 CQE로 오인되는 것을 막기 위해, 한 번이라도 어긋나면 이후 admin 명령을 전면 거부한다. 복구는 STOP(컨트롤러 리셋)뿐.
- 이 phase/head 로직은 GPU 쪽 `consume_cq()`([[05-finish-path]])가 하는 일의 단일 스레드·동기 버전이다.

### 3.5 Identify와 안전장치

```c
cmd.identify.opcode=nvme_admin_identify;cmd.identify.cns=NVME_ID_CNS_CTRL;   // CNS=1
cmd.identify.dptr.prp1=cpu_to_le64(t->admin_dma+2*PAGE_SIZE);               // 결과를 admin page 2에
ctrl=t->admin+2*PAGE_SIZE;memcpy(serial,ctrl->sn,20);strim(serial);
if(strcmp(serial,serials[index]))return -ENODEV;                             // ★ 시리얼 불일치면 중단
```

BDF는 슬롯 교체·재부팅으로 바뀔 수 있다. 엉뚱한 SSD(예: 부트 디스크)를 덮어쓰지 않도록 **시리얼 번호까지 일치해야** 진행한다.
다만 이 시점에 이미 CC 리셋은 일어났다 — 데이터는 건드리지 않지만 그 SSD를 쓰던 드라이버가 있었다면 (driver==NULL 검사로 막혀 있음) 영향이 있다.

```c
cmd.identify.cns=NVME_ID_CNS_NS;cmd.identify.nsid=cpu_to_le32(1);           // NSID 1만 사용
ns=(void*)ctrl;fmt=nvme_lbaf_index(ns->flbas);
if(ns->dps || ns->lbaf[fmt].ms || ns->lbaf[fmt].ds<9 || ns->lbaf[fmt].ds>12)return -EINVAL;
t->ep.lba_bytes=1U<<ns->lbaf[fmt].ds;t->ep.ns_blocks=le64_to_cpu(ns->nsze);
```

- `dps≠0`(End-to-end Protection) 또는 `ms≠0`(메타데이터) 포맷은 거부 → SQE에 metadata 포인터/PI 필드를 채울 필요가 없게 만든다.
- LBA 크기 512B~4KiB만. 4KiB 블록 하나 = `4096/lba_bytes` LBA. GPU 쪽 `fill_rw()`의 `nlb = lbas-1`이 이 값을 쓴다.

### 3.6 Number of Queues

```c
cmd.features.fid=cpu_to_le32(NVME_FEAT_NUM_QUEUES);                          // FID 0x07
cmd.features.dword11=cpu_to_le32((queue_count-1)|((queue_count-1)<<16));     // NSQR | NCQR<<16 (0-based)
ret=admin_submit(t,&cmd);
if((t->admin_result&65535)<queue_count-1 || (t->admin_result>>16)<queue_count-1)return -ENOSPC;
```

컨트롤러가 실제 할당한 수(DW0)가 요청보다 적으면 실패. 리눅스 드라이버는 줄여서 진행하지만, 여기서는 QID 번호가 endpoint ABI에 고정되므로 부족하면 바로 실패시킨다.

### 3.7 QID별 메모리 할당 (`:309-341`)

```c
for(j=0;j<queue_count;j++) {
    struct kt_target *q=&targets[index][j];
    q->ssd=t->ssd;q->bar=t->bar;                                 // 컨트롤러 공용 자원 복사
    q->ep.qid=j+1; q->ep.depth=qid_depth(j); q->ep.buffer_slots=q->ep.depth;   // 슬롯 수 = 큐 깊이
    ...
    if(hbm) { q->pool_bytes=MFLASHKV_DATA_BYTES; }               // HBM은 나중에 SET_HBM으로
    else {
        q->queue_bytes=sq_bytes+(size_t)q->ep.depth*16;
        q->queues=dma_alloc_coherent(&t->ssd->dev,q->queue_bytes,&q->queues_dma,GFP_KERNEL);
        q->sq_dma=q->queues_dma;q->cq_dma=q->queues_dma+sq_bytes;  // SQ 바로 뒤에 CQ
        q->pool_bytes=(size_t)q->ep.buffer_slots*4096;
        for(c=0; c*1MiB < pool_bytes; c++) {
            q->data[c]=dma_alloc_coherent(&t->ssd->dev,bytes,&q->data_dma[c],GFP_KERNEL);
            memset(q->data[c],0xa5,bytes);                        // 디버깅용 패턴 — 안 읽힌 슬롯 식별
            mflashkv_append_dma_slots(q->ep.data_dma,&slots,MFLASHKV_DEPTH,q->data_dma[c],bytes);
        }
        ret=create_io_queues(t,q);
        live_qps[index]++;
    }
    created[index]++;
}
```

**슬롯 수 = 큐 깊이**가 이 설계의 핵심 불변식이다. 큐에 동시에 들어갈 수 있는 명령이 최대 depth-1개이므로,
명령 i가 슬롯 i를 쓰면 슬롯 경합이 생기지 않는다. 슬롯 할당자가 필요 없다 — BaM의 page cache 슬롯 관리와 대조적이다.

`mflashkv_append_dma_slots()` (`dma_slots.h:10`): chunk 하나를 4KiB씩 쪼개 `slots[count++] = address + i*4096`.
"세그먼트 사이 연속성을 추론하지 말라"는 주석대로, 각 chunk 안에서만 연속을 가정한다. 그래서 endpoint에 슬롯별 주소 2048개를 통째로 싣는다(`data_dma[MFLASHKV_DEPTH]`, 16KiB).

### 3.8 `create_io_queues()` (`:203-219`)

```c
cmd.create_cq.opcode=nvme_admin_create_cq;                       // 0x05
cmd.create_cq.prp1=cpu_to_le64(q->cq_dma);
cmd.create_cq.cqid=cpu_to_le16(q->ep.qid);
cmd.create_cq.qsize=cpu_to_le16(q->ep.depth-1);                  // 0-based
cmd.create_cq.cq_flags=cpu_to_le16(NVME_QUEUE_PHYS_CONTIG);      // PC=1, IEN=0 ★ 인터럽트 OFF
...
cmd.create_sq.opcode=nvme_admin_create_sq;                       // 0x01
cmd.create_sq.cqid=cpu_to_le16(q->ep.qid);                       // SQ qid ↔ CQ qid 1:1
cmd.create_sq.sq_flags=cpu_to_le16(mflashkv_qos_sq_flags(use_wrr, prio)); // PC=1 | QPRIO<<1
```

- `cq_flags`에 `NVME_CQ_IRQ_ENABLED`가 없다. 리눅스 드라이버는 `NVME_QUEUE_PHYS_CONTIG | NVME_CQ_IRQ_ENABLED`에 `irq_vector`를 넣는다. 여기선 CQE가 와도 인터럽트가 안 나간다 → GPU가 RDMA READ로 CQ를 직접 확인하는 구조.
- PC(Physically Contiguous)=1: PRP list 없이 PRP1 하나로 큐 전체를 지정. HBM 모드에서 이를 위해 `mflashkv_contiguous_dma_slots()`로 SQ/CQ 영역의 연속성을 검사한다(`set_hbm` `:419`).
- 주석 "On failure the controller may still own the CQ: STOP must precede unmap" — Create SQ가 실패해도 CQ는 이미 컨트롤러에 등록됐을 수 있으므로, 메모리 해제 전에 반드시 CC 리셋(STOP)을 거쳐야 한다.

### 3.9 WRR 중재 (`nvme_qos.h`)

```c
*feature=((high-1)<<24)|((medium-1)<<16)|((low-1)<<8)|burst;     // Arbitration feature DW11: HPW|MPW|LPW|AB
return 1U|(wrr?priority<<1:0U);                                  // Create SQ DW11: PC | QPRIO(2:1)
```

논문: "Writes use low-priority queues separate from critical-path reads". 즉 KV write는 Low 큐, read는 High 큐로 보내 SSD 내부 중재에서 read가 우선 처리되게 한다.
`CAP.AMS bit 0`(=CAP bit 17)이 WRR 지원 여부. 지원 안 하면 컨트롤러 리셋 **전에** 실패시킨다(`:245`).

---

## 4. HBM 모드 — `set_hbm()` (`:387-436`)

`target_hbm.c`가 스토리지 노드의 GPU에 QID당 `MFLASHKV_HBM_BYTES`(SQ 128KiB + CQ 32KiB + data 8MiB, ABI 최대 depth 2048 기준)를 `cuMemAlloc`하고,
`cuMemGetHandleForAddressRange(..., CU_MEM_RANGE_HANDLE_TYPE_DMA_BUF_FD, CU_MEM_RANGE_FLAG_DMA_BUF_MAPPING_TYPE_PCIE)`로 DMA-BUF fd를 만든 뒤
`MFLASHKV_SET_HBM` ioctl로 넘긴다.

```c
t->hbm_buffer=dma_buf_get(r->dma_buf_fd);
ret=hbm_map(t->hbm_buffer,&t->ssd->dev,&t->hbm_ssd);       // SSD 디바이스 기준으로 attach+pin+map
for_each_sg(t->hbm_ssd.sgt->sgl,sg,...)                     // SG 리스트를 4KiB 슬롯 주소 배열로 전개
    mflashkv_append_dma_slots(dma,&slots,MFLASHKV_HBM_PAGES,sg_dma_address(sg),take);
mflashkv_contiguous_dma_slots(dma,slots,0,SQ_PAGES);        // SQ는 PC=1이므로 SSD 관점에서 연속이어야
mflashkv_contiguous_dma_slots(dma,slots,SQ_PAGES,CQ_PAGES); // CQ도 마찬가지
t->sq_dma=dma[0];t->cq_dma=dma[SQ_PAGES];
memcpy(t->ep.data_dma,dma+QUEUE_PAGES,...);                 // 나머지가 staging 슬롯
t->hbm_owner=owner;                                         // 이 fd를 연 프로세스가 소유자
```

`hbm_map()` (`:355`):
```c
map->attachment=dma_buf_dynamic_attach(buffer,device,&hbm_attach_ops,map);  // allow_peer2peer=true
dma_resv_lock(buffer->resv,NULL);
dma_buf_pin(map->attachment);                 // 하드웨어가 쓰는 동안 GPU 메모리 이동(migration) 금지
map->sgt=dma_buf_map_attachment(map->attachment,DMA_BIDIRECTIONAL);
```

- `allow_peer2peer=true`: 엑스포터(NVIDIA 드라이버)가 시스템 메모리 bounce 없이 GPU BAR1 주소를 그대로 돌려주도록 허락. SSD → GPU HBM P2P DMA가 된다.
- `move_notify`는 `WARN_ON_ONCE(map->sgt)`뿐 — pin했으므로 이동 통지가 오면 안 된다는 단언.
- 같은 DMA-BUF를 **SSD용(`hbm_ssd`)과 NIC용(`hbm_nic`, 02 문서) 두 번** attach한다. 디바이스마다 IOVA가 다르기 때문.
- `target_release()` (`:521`): HBM 소유 프로세스가 fd를 닫으면(죽으면) 자동으로 `target_stop()` → GPU 메모리가 해제되기 전에 SSD/NIC DMA를 끊는다.

HBM 모드에서는 큐 생성이 `PREPARE` ioctl 시점으로 미뤄진다 (`:502-507`) — `nvme_start()` 시점에는 아직 GPU 메모리가 없기 때문.

---

## 5. ioctl 인터페이스 (`:474-520`)

```c
if(!capable(CAP_SYS_RAWIO))return -EPERM;          // raw 디바이스 접근 권한 필요
r=memdup_user((void __user*)arg,sizeof(*r));      // mflashkv_request ≈ 16KiB+ → 스택에 두지 않음
```

`struct mflashkv_request`가 14비트 ioctl size 필드(최대 16383)를 넘기 때문에 `_IOC(..., 0)`으로 크기 0을 박아 두고 양쪽이 `sizeof`로 복사한다 (`target_uapi.h` 주석).

| cmd | 동작 |
|---|---|
| `MFLASHKV_QUERY` | 상태/endpoint만 반환 |
| `MFLASHKV_PREPARE` | (HBM이면 큐 생성) → `transport_prepare()` → endpoint 반환 |
| `MFLASHKV_CONNECT` | 피어 endpoint(QPN, GID, MTU) 받아 `transport_connect()` |
| `MFLASHKV_STOP` | SSD 단위 전체 정리 |
| `MFLASHKV_SET_HBM` | DMA-BUF fd 등록 |
| `MFLASHKV_URMA_PREPARE` | URMA 빌드 전용 |

`target_ctl`은 endpoint 파일을 `O_CREAT|O_EXCL, 0600`으로 만든다 — **endpoint에 rkey가 들어 있어 이 파일이 곧 SSD에 대한 쓰기 권한**이기 때문이다.

---

## 6. `target_stop()` — 정리 순서가 곧 안전성 (`:438-473`)

```c
for(i=0;i<queue_count;i++) transport_stop(&targets[index][i]);   // ① RDMA 접근자 먼저 차단 (QP destroy, MR dereg)
if(t->running) {
    writel(0,t->bar+NVME_REG_CC);ret=wait_ready(t,false);         // ② 컨트롤러 disable
    pci_clear_master(t->ssd);                                     //    bus master OFF — 더 이상 DMA 못 냄
    if(ret){ret=pci_reset_function(t->ssd);...}                   //    disable 실패 시 FLR
    if(!pci_wait_for_pending_transaction(t->ssd))return -EBUSY;   //    in-flight PCIe 트랜잭션 소진 대기
}
for(...) { hbm_unmap; dma_free_coherent(data chunks); dma_free_coherent(queues); }   // ③ 이제서야 메모리 해제
dma_free_coherent(admin); pci_iounmap; pci_release_region; pci_disable_device; pci_dev_put;
if(held)module_put(THIS_MODULE);
```

순서의 이유: 원격 GPU가 아직 RDMA로 doorbell을 칠 수 있는 상태에서 메모리를 해제하면, SSD가 해제된(다른 용도로 재할당된) 메모리에 DMA를 할 수 있다.
그래서 (1) 원격 접근 차단 → (2) SSD DMA 차단 → (3) 메모리 해제. 어느 단계든 실패하면 즉시 반환하고 **메모리를 붙잡은 채로 둔다**(재시도 가능).
리눅스 nvme 드라이버의 `nvme_dev_disable()` → `nvme_free_queues()` 순서와 같은 원리.

---

## 7. 리눅스 NVMe 드라이버 대비 정리

| 단계 | 리눅스 `drivers/nvme/host/pci.c` | mflashkv_target |
|---|---|---|
| 디바이스 바인딩 | `pci_driver.probe` (id_table 매칭) | 모듈 파라미터 BDF로 직접 `pci_get_domain_bus_and_slot` |
| admin 큐 | `nvme_pci_configure_admin_queue` + MSI-X 벡터 0 | 16-entry, 인터럽트 없음, `usleep` 폴링 |
| identify | `nvme_init_ctrl_finish` → `nvme_identify_ctrl` | 시리얼 대조용으로만 |
| I/O 큐 수 | `nvme_set_queue_count` (부족하면 축소) | 부족하면 실패 |
| I/O 큐 생성 | `nvme_create_queue` → `adapter_alloc_cq(IEN=1, vector)` | `IEN=0`, 인터럽트 벡터 없음 |
| I/O 제출 | blk-mq `nvme_queue_rq` → `nvme_sq_copy_cmd` → `nvme_write_sq_db` | **없음** (원격 GPU가 RDMA로) |
| 완료 | `nvme_irq` → `nvme_poll_cq` → `blk_mq_complete_request` | **없음** (원격 GPU가 RDMA READ로) |
| 블록 디바이스 | `nvme_alloc_ns` → gendisk | 없음 |
| 종료 | `nvme_dev_disable` | `target_stop` (RDMA 차단이 앞에 추가됨) |

SPDK와 비교하면, SPDK `nvme_pcie_ctrlr_construct` + `nvme_ctrlr_process_init` 상태 머신을 커널 공간에서 직선적으로 구현한 것에 가깝다.
SPDK도 인터럽트 없이 폴링하지만, SPDK는 **같은 호스트의 CPU 스레드**가 폴링하고, 여기서는 **원격 GPU**가 폴링한다.
