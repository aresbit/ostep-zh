# OSTEP 术语对照表 (Glossary)

## 核心概念

| 中文 | English |
|------|---------|
| 操作系统 | Operating System (OS) |
| 虚拟化 | Virtualization |
| 并发 | Concurrency |
| 持久化 | Persistence |
| 进程 | Process |
| 线程 | Thread |
| 地址空间 | Address Space |
| 上下文切换 | Context Switch |
| 系统调用 | System Call |
| 用户态/内核态 | User Mode / Kernel Mode |
| 陷阱 | Trap |
| 中断 | Interrupt |
| 调度 | Scheduling |
| 时间片 | Time Slice / Quantum |
| 周转时间 | Turnaround Time |
| 响应时间 | Response Time |
| 公平性 | Fairness |

## 内存管理

| 中文 | English |
|------|---------|
| 地址转换 | Address Translation |
| 分页 | Paging |
| 分段 | Segmentation |
| 页表 | Page Table |
| 页表项 | Page Table Entry (PTE) |
| TLB | Translation Lookaside Buffer |
| 页错误 | Page Fault |
| 交换 | Swapping |
| 页面置换 | Page Replacement |
| 工作集 | Working Set |
| 颠簸 | Thrashing |
| 伙伴分配器 | Buddy Allocator |
| 碎片 | Fragmentation |
| 虚拟内存 | Virtual Memory |
| 物理内存 | Physical Memory |

## 并发

| 中文 | English |
|------|---------|
| 临界区 | Critical Section |
| 互斥 | Mutual Exclusion |
| 锁 | Lock / Mutex |
| 条件变量 | Condition Variable |
| 信号量 | Semaphore |
| 死锁 | Deadlock |
| 活锁 | Livelock |
| 竞态条件 | Race Condition |
| 原子操作 | Atomic Operation |
| test-and-set | Test-And-Set |
| compare-and-swap | Compare-And-Swap (CAS) |
| futex | Futex |
| 屏障 | Barrier |
| RCU | Read-Copy-Update |

## 持久化

| 中文 | English |
|------|---------|
| 文件系统 | File System |
| inode | Index Node |
| 超级块 | Superblock |
| 日志 | Journal / Write-Ahead Log |
| 磁盘 | Hard Disk Drive (HDD) |
| 固态硬盘 | Solid State Drive (SSD) |
| 寻道时间 | Seek Time |
| 旋转延迟 | Rotational Delay |
| RAID | Redundant Array of Inexpensive Disks |
| MTTF/MTTDL | Mean Time To Failure / Data Loss |
| FTL | Flash Translation Layer |
| 磨损均衡 | Wear Leveling |
| 写入放大 | Write Amplification |
| 校验和 | Checksum |
| LFS | Log-Structured File System |
| NFS | Network File System |
| AFS | Andrew File System |

## 安全

| 中文 | English |
|------|---------|
| 机密性/完整性/可用性 | Confidentiality/Integrity/Availability (CIA) |
| 认证 | Authentication |
| 访问控制 | Access Control |
| 加密 | Encryption |
| RSA | Rivest-Shamir-Adleman |
| Diffie-Hellman | Diffie-Hellman Key Exchange |
| 数字签名 | Digital Signature |
| 证书 | Certificate |
| 哈希 | Hash / Digest |
| AES | Advanced Encryption Standard |

## 调度

| 中文 | English |
|------|---------|
| FIFO | First In First Out |
| SJF | Shortest Job First |
| STCF | Shortest Time-to-Completion First |
| RR | Round-Robin |
| MLFQ | Multi-Level Feedback Queue |
| CFS | Completely Fair Scheduler |
| 彩票调度 | Lottery Scheduling |
| 步幅调度 | Stride Scheduling |
| 工作窃取 | Work Stealing |
