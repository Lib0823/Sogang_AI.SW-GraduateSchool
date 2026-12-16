# AI Data System and Infrastructure

<br/>

서강대학교 AI·SW 대학원 **AI 데이터 시스템 및 인프라(GITF345)** 강의 내용을 정리한 저장소입니다.
담당 교수는 김영재(`youkim@sogang.ac.kr`)이며, 스토리지 하드웨어에서 시작해
파일 시스템 → 데이터베이스 → 클라우드·분산 스토리지 → VectorDB/RAG →
LLM/KV Cache → Cloud AI Infrastructure로 이어지는 데이터 시스템의 전체 계층을
한 학기에 훑는 과목입니다. 각 주차 노트는 `NN-주제.md` 형태의 단일 마크다운 파일로
정리합니다.

<br/>

> *이 저장소의 자료는 학습 및 개인 복습 목적으로 정리한 것이며, 실제 강의
> 내용과 표현상 차이가 있을 수 있습니다.*

<br/>

## 강의 개요

| 항목 | 내용 |
|------|------|
| 학수번호 | GITF345 |
| 학기 | 2026년 2학기 |
| 학점 | 2학점 |
| 시간 | 토 09:30~11:00 |
| 난이도 | 중급 이상 |
| 수업형태 | 강의 100% (대면/비대면 혼용) |
| 평가 | 중간고사 40% · 기말고사 50% · 기타(출석 포함) 10% |

**참고문헌**

- 강의노트 (cyber.sogang.ac.kr)
- *Database System Concepts*, Abraham Silberschatz et al. (7판)
- *Operating Systems: Three Easy Pieces*, Remzi & Andrea Arpaci-Dusseau (OSTEP)
- 국제 저명 학술대회 · 학술지

<br/>

## 목록

전반부는 스토리지·파일 시스템·데이터베이스, 후반부는 클라우드 스토리지와
AI 데이터 시스템·인프라를 다룹니다. 링크가 걸린 항목은 정리가 끝난 주차입니다.
실제 진행은 강의계획서와 달라, 1주차에 시작한 HDD(Magnetic Disk & HDD Controller
Architecture) 슬라이드를 2주차에 이어서 마치고, 3주차에 RAID로 넘어갔습니다.
반도체 기반 스토리지(계획서상 2주차)는 4~5주차에 걸쳐 다루었고, 6주차에는 SSD 펌웨어(FTL)를 다루었습니다.
중간고사는 계획서(8주차)보다 앞당겨 7주차에 치렀고, 계획서상 3주차였던 파일 시스템은 8주차에
시작해 10주차까지 이어갔습니다(OSTEP Ch.40 *File System Implementation*). 10주차에는 계획서상
6주차였던 데이터베이스 I(데이터 저장 구조와 인덱싱)도 함께 다루었습니다. 11주차에는 강의자료 7번
*AI Datacenter: Disaggregated Compute & Storage*로 AI 데이터센터와 disaggregation을 다루었고, 12주차에는
같은 자료의 1~21페이지(Part I Storage Disaggregation, Part II Checkpointing)를 수업 내용 중심으로 더 자세히 다루었습니다.
13주차에는 강의자료 9번(*AI Datacenter NFS*)과 10번(*KV Cache Storage*)의 Part 1~2를 다루었습니다(10번 Part 3~5는 예습 정리).
14주차에는 강의자료 10번(*KV Cache Storage*)과 11번(*VectorDB and Beyond*)을 다루었고, 12번(*GPUDirect*)은
기말 범위 밖이라 노트 끝에 간단히 정리했습니다.

| 주차 | 주제 | 정리 |
|------|------|------|
| 01 | [AI 데이터 시스템 및 스토리지 개요](./01-storage-overview-and-hdd.md) | 완료 (LLM/KV Cache 배경, 메모리 계층, HDD 기초) |
| 02 | [Magnetic Disk & HDD Controller Architecture](./02-hdd-controller-architecture.md) *(계획서: 반도체 기반 스토리지 및 차세대 메모리 기술)* | 완료 (Seek/Rotation/Transfer, I/O 스케줄링, HAMR/MAMR/SMR, RAID 개요) |
| 03 | [RAID — Reliability and Performance in Storage Systems](./03-raid.md) *(계획서: 파일 시스템 I)* | 완료 (RAID-0/1/4/5/6 성능 분석, Rebuild, Lustre, VAST/DASE 예습) |
| 04 | [NAND Flash SSD SoC Architecture](./04-nand-flash-ssd.md) *(계획서: 파일 시스템 II — Crash Consistency와 Journaling)* | 완료 (HDD→SSD 비교, eMMC/UFS, Interface vs Protocol(SATA/SAS/PCIe/NVMe), NAND cell 구조) |
| 05 | [SSD 내부 구조 — NAND Program/Erase, Flash Controller, Channel/Way](./05-ssd-internal.md) *(계획서: 파일 시스템 III — 로그 기반 파일 시스템과 SSD 최적화)* | 완료 (버스·메모리 대역폭, CPU vs GPU와 GPUDirect Storage, Program/Erase 비대칭, Page/Block, Channel×Way 병렬성, SLC~QLC) |
| 06 | [NAND Flash Management — Flash Translation Layer (FTL)](./06-nand-flash-management.md) *(계획서: 데이터베이스 I — 데이터 저장, 관리 및 인덱싱)* | 완료 (RMW와 Write Amplification, COW·Mapping Table, Page 상태·TRIM, GC·Cost-Benefit·Over-provisioning, Wear Leveling, Bad Block·Read Disturb) |
| 07 | 《중간고사》 *(계획서: 데이터베이스 II — 트랜잭션 및 동시성 제어)* | — |
| 08 | [File System Implementation](./08-file-system.md) *(계획서: 《중간고사》)* | 완료 (On-Disk 구조: Superblock·Bitmap·Inode Table, VSFS 예제, max file size·inode offset·최대 파일 수 계산, Multi-level Index, ext4 디렉터리 엔트리, Access Methods I/O 타임라인 예습, Page Cache) |
| 09 | [File System (2) — Superblock, inode, Indexed Allocation, Directory](./09-inode-directory.md) *(계획서: 데이터베이스 III — 로깅 및 복구 시스템)* | 완료 (inode 위치·sector 계산, direct/indirect 최대 파일 크기, 디렉터리 엔트리와 unlink·포렌식, Linear list vs HTree, ext4 rec_len, metadata-intensive 연산과 AI 학습·HPC 병목, Crash Consistency) |
| 10 | [File System Implementation & Database Storage](./10-file-system-database.md) *(계획서: 클라우드 스토리지 I — SAN 및 네트워크 스토리지)* | 완료 (Access Methods I/O 타임라인(open/create/write/read), Caching·Write Buffering·Page Cache, 크래시 시나리오와 쓰기 순서, 저널링 모드, 고정/가변 길이 레코드·Slotted Page, 단일/다단계 인덱스 계산, B+ tree vs LSM-tree) |
| 11 | [AI Data Centers and Disaggregated Architecture](./11-ai-data-center-architecture.md) *(계획서: 클라우드 스토리지 II — 분산·빅데이터 스토리지)* | 완료 (AI DC vs 전통 DC·3개 fabric, Resource stranding, Latency budget, Frontier·Lustre, DAS/SAN/NAS/NVMe-oF·GDS·Storage tiering, Checkpoint 크기와 Young/Daly 공식, CXL memory pooling, Prefill/Decode 분리·KV cache pool) |
| 12 | [AI Datacenter & Disaggregated Architecture (강의자료 7번 p.1–21)](./12-ai-data-center-disaggregated-architecture.md) *(계획서: AI 데이터 시스템 — VectorDB와 대규모 임베딩 검색)* | 완료 (Lustre 내부 RAID 6 (8+2)·full-stripe write, 큐잉 관점의 병목, DMA/RDMA/RoCE·cudaMemcpy 경로 vs GDS, DPU(BlueField·DOCA), HW vs SW failure, 8B 모델 checkpoint 예시, 로컬 NVMe P/E 수명, 인터커넥트 비교) |
| 13 | [NAS/NFS와 KV Cache Storage (강의자료 9·10번)](./13-ai-data-center-nfs-kv-cache.md) *(계획서: LLM 데이터 시스템 — RAG와 VectorDB)* | 완료 (DAS/NAS/SAN 비교, NFS 설계: VFS·RPC·멱등성·Stateless·NFSv2→v4.1, pNFS/Lustre/Ceph 메타데이터, N-N vs N-1 체크포인트, Prefill/Decode와 KV cache 크기 계산, RAG와 KV cache, G1~G4·G3.5와 NVIDIA CMX, DOCA Memos·NIXL) |
| 14 | [KV Cache Storage와 VectorDB and Beyond (강의자료 10·11번)](./14-kv-cache-storage-vector-db.md) *(계획서: LLM 서빙 시스템 — KV Cache와 AI 메모리/스토리지)* | 완료 (Prefill/Decode와 서빙 스케줄링(admission control·continuous batching·preemption), KV cache 크기 계산, MoE expert offloading, Block-level I/O trace, G1~G4·G3.5와 ICMS→CMX, DOCA Memos·BlueField-4·NIXL, RAG 파이프라인과 비용, 거리 척도·ANN 계열·Milvus, HNSW 빌드·검색·파라미터·메모리 한계, DiskANN, 필터·Hybrid·Re-rank, Knowledge Graph·GraphRAG, LMCache, GPUDirect(강의자료 12번, 기말 범위 외) 간단 정리) |
| 15 | Cloud AI Infrastructure 및 최신 AI 데이터센터 기술 | 예정 |
| 16 | 《학기말고사》 | — |

<br/>

### 복습 · 시험 대비

| 구분 | 문서 | 비고 |
|------|------|------|
| 시험 대비 | [중간고사 출제 유형별 학습 가이드](./midterm-study-guide.md) | 1~6주차 범위. 교수님 공지 출제 유형(T/F, HDD 계산, HDD 최적화, RAID 비교, SSD 구조, FTL 주소 변환) 기준 약 3시간. 강의자료 4종 대조 + 핵심 슬라이드 이미지 26장, 한국어 계산 문제, FTL trace 문제, 서술형 질문 20개, T/F 60문항 |
| 시험 대비 | [기말고사 핵심 가이드 (PDF)](./final-exam-core-guide.pdf) | 아래 학습 가이드에서 핵심만 추린 판. 범위는 같고 약 6시간 기준. 42쪽: 교수님 샘플 8문항과 모범 답안, 영어 지시어·함정 단어, 챕터 7개별 요점과 계산, T/F 95문항, 서술형 예상 문제 33개, 영어 모의고사(50점)와 한국어 해설, 2쪽 치트시트 |
| 시험 대비 | [기말고사 학습 가이드 (PDF)](./final-exam-study-guide.pdf) | 8~14주차 범위(강의자료 5~11번, 12번 GPUDirect 제외). 교수님 「기말고사-26 시험범위 및 샘플문제」 기준 약 8시간. 71쪽: 영어 문제 독해 키트, 챕터 7개(File System · DB Storage · Disaggregation/Checkpointing · SAN/NVMe-oF · NAS/NFS · KV Cache · VectorDB)별 핵심 문장 해석과 계산, T/F 190문항, 서술형 예상 문제 51개, 영어 모의고사(84점)와 한국어 해설, 2쪽 치트시트, 영어 용어집 |
