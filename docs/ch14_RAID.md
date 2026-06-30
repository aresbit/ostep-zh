# 第14章: RAID (Redundant Arrays of Inexpensive Disks)

当使用磁盘时，我们期望它更快——I/O 操作缓慢，往往成为整个系统的瓶颈。当使用磁盘时，我们期望它更大——越来越多的数据被放在线上，磁盘日益拥挤。当使用磁盘时，我们还期望它更可靠——一旦磁盘故障，若未备份，所有宝贵数据将灰飞烟灭。

**核心问题**：如何构建一个既大、又快、又可靠的存储系统？关键技术是什么？不同方案之间的权衡是什么？

本章介绍 **RAID（Redundant Array of Inexpensive Disks，廉价磁盘冗余阵列）** [P+88]，一种使用多个磁盘协同工作以构建更快、更大、更可靠磁盘系统的技术。该术语由加州大学伯克利分校的研究者（由 David Patterson 教授、Randy Katz 教授及当时的学生 Garth Gibson 领导）于 20 世纪 80 年代末提出 [P+88]。从外部看，RAID 如同一个磁盘——一组可读写的块；内部则是复杂的系统，包含多个磁盘、内存（易失与非易失）、以及一个或多个管理处理器。

RAID 相比单磁盘提供三大优势：**性能**（并行使用多磁盘加速 I/O）、**容量**（大数据集需要大磁盘）、**可靠性**（通过冗余容忍磁盘故障）。更为惊艳的是，RAID 对上层透明：宿主系统看到的只是一个"大磁盘"，无需任何软件修改。

---

## 14.1 接口与 RAID 内部结构

对上层文件系统而言，RAID 呈现为一个（希望）又大又快又可靠的磁盘。正如单磁盘，它表现为线性的块数组，每个块可被文件系统读写。

当文件系统向 RAID 发出逻辑 I/O 请求时，RAID 内部必须计算需要访问哪个（哪些）磁盘以完成请求，然后发出一个或多个物理 I/O。这些物理 I/O 的精确特性取决于 RAID 级别。举一个简单例子：如果一个 RAID 保持每个块的两个副本（镜像），则每个逻辑写操作需要在内部转换为两个物理写操作。

RAID 系统通常被构建为独立的硬件盒，通过标准连接（如 SCSI 或 SATA）连接至主机。内部则相当复杂：微控制器运行固件指挥 RAID 操作，DRAM 等易失内存缓冲数据块的读写，某些情况下还包含非易失内存用于安全缓冲写入，以及专门的硬件逻辑执行奇偶校验计算。

---

## 14.2 故障模型

要理解 RAID 并比较不同方案，必须先有一个清晰的故障模型。

### Fail-Stop 故障模型 [S84]

在此模型中，磁盘恰好处于两种状态之一：**工作 (working)** 或**故障 (failed)**。

- **工作磁盘**：所有块可正常读写。
- **故障磁盘**：永久丢失。

关键假设：当磁盘故障时，**故障检测是立即且确定的**。RAID 控制器硬件（或软件）能立即察觉到磁盘的故障。

在本章的初始讨论中，我们不考虑更复杂的"静默"故障（如磁盘数据损坏），也不考虑单个块无法访问但仍工作正常的磁盘（潜伏扇区错误，latent sector error）。我们将在数据完整性章节中处理这些更复杂（也更现实）的故障。

---

## 14.3 评估 RAID 的三个维度

我们沿着三个轴评估每种 RAID 设计：

**第一轴——容量 (Capacity)**：给定 $$N$$ 块磁盘，每块含 $$B$$ 个块，RAID 客户端可用的有效容量是多少？

- 无冗余（条带化）：$$N \cdot B$$
- 镜像（2 份副本）：$$(N \cdot B) / 2$$
- 奇偶校验方案：介于两者之间

**第二轴——可靠性 (Reliability)**：给定设计可容忍多少块磁盘故障？依据 fail-stop 模型，我们假设整块磁盘会完全故障。

**第三轴——性能 (Performance)**：取决于工作负载。我们将考虑两类工作负载：
- **顺序工作负载 (sequential)**：大量连续块的请求（如从块 $$x$$ 开始，请求 1 MB 数据）
- **随机工作负载 (random)**：小请求，各自指向磁盘上不同的随机位置

我们假设磁盘在顺序负载下的传输速率为 $$S$$ MB/s，随机负载下为 $$R$$ MB/s。一般而言，$$S \gg R$$。

### 推导——S 与 R 的计算

给定磁盘参数：
- 平均寻道时间：7 ms
- 平均旋转延迟：3 ms
- 传输速率：50 MB/s

对 10 MB 顺序传输：

$$
T_{\text{seq}} = 7\text{ ms} + 3\text{ ms} + \frac{10\text{ MB}}{50\text{ MB/s}} \cdot 1000 = 7 + 3 + 200 = 210\text{ ms}
$$

$$
S = \frac{10\text{ MB}}{210\text{ ms}} = \frac{10\text{ MB}}{0.21\text{ s}} = 47.62\text{ MB/s}
$$

对 10 KB 随机传输：

$$
T_{\text{rand}} = 7\text{ ms} + 3\text{ ms} + \frac{10\text{ KB}}{50\text{ MB/s}} \cdot 1000 = 7 + 3 + 0.195 = 10.195\text{ ms}
$$

$$
R = \frac{10\text{ KB}}{10.195\text{ ms}} = \frac{10\text{ KB}}{0.010195\text{ s}} = 0.981\text{ MB/s}
$$

注意到 $$S / R \approx 48.5$$，顺序访问效率远高于随机访问。

---

## 14.4 RAID 级别 0：条带化 (Striping)

RAID 级别 0 实际上根本不是 RAID，因为它**没有任何冗余**。但条带化作为性能和容量的上界，值得深入理解。

### 基本布局

最简单的条带化以轮询方式将块分布到各磁盘（假设 4 块磁盘系统）：

```
Disk 0  Disk 1  Disk 2  Disk 3
   0       1       2       3
   4       5       6       7
   8       9      10      11
  12      13      14      15
```

同一行中的块构成一个**条带 (stripe)**。上述例子中块 0、1、2、3 同属一条带。

### 块大小 (Chunk Size)

我们可以调整每条带在每个磁盘上放置的块数——称为**块大小**。例如，块大小为 2 个块（8 KB）的布局：

```
Disk 0  Disk 1  Disk 2  Disk 3
   0       2       4       6
   1       3       5       7
   8      10      12      14
   9      11      13      15
```

### 映射问题

给定逻辑块地址 $$A$$，如何找到物理磁盘和偏移？对于块大小 = 1 block 的情况：

$$
\text{Disk} = A \bmod N
$$

$$
\text{Offset} = \left\lfloor \frac{A}{N} \right\rfloor
$$

其中 $$N$$ 为磁盘数量，所有运算为整数运算。

例如，请求块 14（4 块磁盘系统）：
- $$\text{Disk} = 14 \bmod 4 = 2$$（磁盘 2）
- $$\text{Offset} = \lfloor 14 / 4 \rfloor = 3$$（块 3）

对于一般块大小 $$C$$ 个块：

$$
\text{Disk} = \left\lfloor \frac{A}{C} \right\rfloor \bmod N
$$

$$
\text{Offset} = \left\lfloor \frac{A}{C \cdot N} \right\rfloor \cdot C + (A \bmod C)
$$

### 性能分析

- **容量**：$$N \cdot B$$（完美，无冗余损耗）
- **可靠性**：$$0$$（任何一块磁盘故障导致数据丢失）
- **顺序读/写吞吐量**：$$N \cdot S$$ MB/s
- **随机读/写吞吐量**：$$N \cdot R$$ MB/s
- **延迟**：读 $$T$$，写 $$T$$（与单磁盘相同）

---

## 14.5 块大小选择与性能的数学分析

### 块大小对并行度的影响

设块大小为 $$C$$（字节），总磁盘数为 $$N$$，条带大小为 $$S_{\text{stripe}} = N \times C$$。

对于一个大小为 $$D$$ 字节的文件，覆盖的磁盘数为：

$$
N_{\text{utilized}} = \min\left(N, \left\lceil \frac{D}{C} \right\rceil\right)
$$

**推导——小 $$C$$ 的利弊**：

小 $$C$$ 意味着大文件将被条带化到更多磁盘，增加了单文件内的并行度。但同时，定位时间的开销增大——整个请求的完成时间由所有涉及磁盘中最慢的定位时间决定。

**推导——大 $$C$$ 的利弊**：

大 $$C$$ 减少了文件内并行度，依赖于多个并发请求来实现高吞吐。但每个请求涉及的磁盘更少，定位开销更小。

### 最优块大小的推导

设工作负载的特征为：

- 平均请求大小：$$R_{\text{avg}}$$ 字节
- 请求到达率：$$\lambda$$ 请求/秒
- 磁盘平均定位时间：$$T_{\text{pos}}$$

当 $$R_{\text{avg}} \ll S_{\text{stripe}}$$ 时（小型随机请求），选择 $$C$$ 使单个请求只触及一个磁盘可以最小化定位开销：

$$
C \ge R_{\text{avg}}
$$

当负载以大量顺序请求为主时，选择 $$C$$ 使得条带大小匹配典型的 I/O 大小：

$$
C_{\text{opt}} \approx \frac{\text{typical I/O size}}{N}
$$

在实践中，大多数 RAID 阵列使用 64 KB 到 256 KB 的块大小 [CL95]。

---

## 14.6 RAID 级别 1：镜像 (Mirroring)

在镜像系统中，我们对每个块保持多于一份副本，每份副本位于不同的磁盘上。

### 典型布局（RAID-10，即 Stripe of Mirrors）

```
Disk 0  Disk 1  Disk 2  Disk 3
   0       0       1       1
   2       2       3       3
   4       4       5       5
   6       6       7       7
```

磁盘 0 和 1 内容相同，磁盘 2 和 3 内容相同；数据在镜像对上条带化。这种布局称为 **RAID-10** (或 RAID 1+0)，因为它在镜像对上再进行条带化。另一种常见布局是 **RAID-01** (或 RAID 0+1)。

### 一致性更新问题 (Consistent-Update Problem)

镜像 RAID 面临一个核心挑战：一个逻辑写需要更新两块物理磁盘。如果在更新第一块后、更新第二块前发生掉电或崩溃，两块副本将不一致。

解决方案是使用**预写日志 (write-ahead log)**，通过非易失 RAM（如电池后备）记录即将执行的操作。崩溃后运行恢复过程，重放挂起的事务以确保一致性。

### 性能分析

- **容量**：$$(N \cdot B) / 2$$（50% 容量利用率）
- **可靠性**：可确实容忍 1 块故障，最好情况下可容忍 $$N/2$$ 块故障（取决于哪块磁盘故障）
- **顺序读吞吐量**：$$(N / 2) \cdot S$$ MB/s
- **顺序写吞吐量**：$$(N / 2) \cdot S$$ MB/s
- **随机读吞吐量**：$$N \cdot R$$ MB/s（最佳情形，可将读请求分发到所有磁盘）
- **随机写吞吐量**：$$(N / 2) \cdot R$$ MB/s
- **读延迟**：$$T$$
- **写延迟**：略大于 $$T$$（须等待两块磁盘的定位完成，取两请求中最差的寻道和旋转延迟）

---

## 14.7 RAID 级别 4：用奇偶校验节省空间 (Parity-Based Redundancy)

奇偶校验方法试图用更少的容量开销克服镜像的巨大空间代价，但以性能为代价。

### 布局

以 5 磁盘 RAID-4 为例：

```
Disk 0  Disk 1  Disk 2  Disk 3  Disk 4
   0       1       2       3      P0
   4       5       6       7      P1
   8       9      10      11      P2
  12      13      14      15      P3
```

每条数据带有一个额外的**奇偶校验块**存储冗余信息。校验块 $$P_1$$ 由块 4、5、6、7 计算得出。

### XOR (异或) 运算与奇偶校验

校验计算使用函数 **XOR（异或）**：对一组比特，XOR 返回 0（当 1 的个数为偶数）或 1（当 1 的个数为奇数）。

示例：

```
C0  C1  C2  C3  P
 0   0   1   1   0   (XOR: 偶数个1 → 0)
 0   1   0   0   1   (XOR: 奇数个1 → 1)
```

**不变式**：每行（含校验比特）中 1 的总数必须是偶数。

### 推导——XOR 的性质与单故障恢复

XOR（记为 $$\oplus$$）是一个在二元域 $$\mathbb{F}_2$$ 上的加法运算。它具有以下性质：

1. **交换律**：$$a \oplus b = b \oplus a$$
2. **结合律**：$$a \oplus (b \oplus c) = (a \oplus b) \oplus c$$
3. **恒等元**：$$a \oplus 0 = a$$
4. **逆元为自身**：$$a \oplus a = 0$$

对于一条带有数据块 $$D_0, D_1, \ldots, D_{N-2}$$ 和校验块 $$P$$，奇偶校验的定义为：

$$
P = \bigoplus_{i=0}^{N-2} D_i = D_0 \oplus D_1 \oplus \cdots \oplus D_{N-2}
$$

**故障恢复定理**：假设数据块 $$D_k$$ 丢失。则 $$D_k$$ 可通过下式恢复：

$$
D_k = P \oplus \bigoplus_{i=0, i \neq k}^{N-2} D_i
$$

**证明**：

$$
\begin{aligned}
P \oplus \bigoplus_{i \neq k} D_i &= \left(\bigoplus_{i=0}^{N-2} D_i\right) \oplus \bigoplus_{i \neq k} D_i \\
&= \left(D_k \oplus \bigoplus_{i \neq k} D_i\right) \oplus \bigoplus_{i \neq k} D_i \\
&= D_k \oplus \left(\bigoplus_{i \neq k} D_i \oplus \bigoplus_{i \neq k} D_i\right) \\
&= D_k \oplus 0 = D_k
\end{aligned}
$$

### 块级 XOR

对于 4KB 块，我们对两个块的每个对应比特位执行 XOR，结果放入校验块的对应比特位：

$$
P[j] = D_0[j] \oplus D_1[j] \oplus \cdots \oplus D_{N-2}[j], \quad \forall j \in [0, B \times 8 - 1]
$$

其中 $$B$$ 为块大小（字节），$$j$$ 为比特索引。

### 性能分析

- **容量**：$$(N-1) \cdot B$$（一块磁盘用作校验）
- **可靠性**：容忍恰好 1 块故障
- **顺序读吞吐量**：$$(N-1) \cdot S$$ MB/s
- **全条带写吞吐量**：$$(N-1) \cdot S$$ MB/s
- **随机读吞吐量**：$$(N-1) \cdot R$$ MB/s
- **随机写吞吐量**：$$R / 2$$ MB/s
- **读延迟**：$$T$$
- **写延迟**：$$2T$$

---

## 14.8 小写入惩罚的完整推导 (Small-Write Penalty)

RAID-4 的随机小写入是最令人感兴趣的情形。设我们要覆写块 1，则校验块 $$P_0$$ 也必须更新。

### 方法一：加法奇偶校验 (Additive Parity)

读取条带中所有**其他**数据块，与新数据一起 XOR 得到新校验：

$$
P_{\text{new}} = D_{\text{new}} \oplus \bigoplus_{i \neq k} D_i^{\text{old}}
$$

**I/O 代价**：读取 $$N-2$$ 个数据块 + 写 1 个数据块 + 写 1 个校验块 = **$$N$$ 次 I/O**（$$N-2$$ 读 + 2 写）。当 $$N$$ 很大时效率极低。

### 方法二：减法奇偶校验 (Subtractive Parity)

利用旧数据与旧校验的差异：

**关键公式**：

$$
P_{\text{new}} = (D_{\text{old}} \oplus D_{\text{new}}) \oplus P_{\text{old}}
$$

**推导**：

已知 $$P_{\text{old}} = D_{\text{old}} \oplus \bigoplus_{j \neq k} D_j$$，需要 $$P_{\text{new}} = D_{\text{new}} \oplus \bigoplus_{j \neq k} D_j$$。

$$
\begin{aligned}
P_{\text{new}} &= D_{\text{new}} \oplus \bigoplus_{j \neq k} D_j \\
&= (D_{\text{old}} \oplus D_{\text{old}}) \oplus D_{\text{new}} \oplus \bigoplus_{j \neq k} D_j \\
&= D_{\text{old}} \oplus \left(D_{\text{old}} \oplus D_{\text{new}} \oplus \bigoplus_{j \neq k} D_j\right) \\
&= D_{\text{old}} \oplus D_{\text{new}} \oplus P_{\text{old}}
\end{aligned}
$$

**I/O 代价**：读旧数据 + 读旧校验 + 写新数据 + 写新校验 = **4 次 I/O**。

具体步骤：
1. 从数据磁盘读取旧数据块（1 次读）
2. 从校验磁盘读取旧校验块（1 次读）
3. 计算 $$P_{\text{new}} = D_{\text{old}} \oplus D_{\text{new}} \oplus P_{\text{old}}$$
4. 写入新数据块（1 次写）
5. 写入新校验块（1 次写）

### 校验磁盘瓶颈分析

假设数据磁盘可以并行处理请求，但所有小写入都必须访问校验磁盘：

```
Disk 0  Disk 1  Disk 2  Disk 3  Disk 4
  0       1       2       3      P0
  *                               +
  4       5       6       7      P1
  8       9       10      11     P2
          *                      +
  12      13      14      15     P3
```

当两个小写入（标记为 *）同时到达时，两者都需要读取并写入各自的校验块（标记为 +）。校验磁盘成为瓶颈——它将系统的随机写入能力限制为单磁盘随机写入性能的一半：

$$
\text{Throughput}_{\text{rand write}}^{\text{RAID-4}} = \frac{R}{2} \text{ MB/s}
$$

这是独立于磁盘数量的——**校验磁盘是一切写入的串行化点**。

---

## 14.9 RAID 级别 5：旋转奇偶校验 (Rotating Parity)

为解决 RAID-4 的校验磁盘瓶颈，RAID-5 将校验块**轮转**到不同磁盘上：

```
Disk 0  Disk 1  Disk 2  Disk 3  Disk 4
   0       1       2       3      P0
   5       6       7      P1       4
  10      11      P2       8       9
  15      P3      12      13      14
  P4      16      17      18      19
```

### 证明——RAID-5 消除校验磁盘瓶颈

设系统有 $$N$$ 块磁盘，条带索引为 $$s \in \{0, 1, \ldots\}$$。在 RAID-5 中，条带 $$s$$ 的校验盘位置为：

$$
\text{ParityDisk}(s) = s \bmod N
$$

**定理**：当随机写入的数目足够大时，RAID-5 中写入负载在所有 $$N$$ 块磁盘之间均匀分布。

**证明思路**：每个条带中校验块位于不同的磁盘。对于随机分布的写入目标，校验 I/O 均匀地分配给各磁盘，而非像 RAID-4 那样集中于单一校验盘。

设单位时间内有 $$W$$ 个随机小写入。每个小写入产生 4 次 I/O（2 读 + 2 写）。所有这些 I/O 均匀分散到 $$N$$ 块磁盘，因此每块磁盘的 I/O 速率为：

$$
\text{IOPS}_{\text{per disk}} = \frac{4W}{N}
$$

当 $$N = 4$$ 时，$$\text{IOPS}_{\text{per disk}} = W$$，刚好每块磁盘保有一定吞吐。

当总 I/O 负载接近系统总带宽极限时，最大随机写入吞吐量为：

$$
\text{Throughput}_{\text{rand write}}^{\text{RAID-5}} = \frac{N}{4} \cdot R \text{ MB/s}
$$

### 性能分析总结

- **容量**：与 RAID-4 相同 $$(N-1) \cdot B$$
- **可靠性**：1 块故障（与 RAID-4 相同）
- **顺序读吞吐量**：$$(N-1) \cdot S$$ MB/s
- **顺序写吞吐量**：$$(N-1) \cdot S$$ MB/s
- **随机读吞吐量**：$$N \cdot R$$ MB/s（现在可以利用所有磁盘）
- **随机写吞吐量**：$$\frac{N}{4} \cdot R$$ MB/s
- **读延迟**：$$T$$
- **写延迟**：$$2T$$

---

## 14.10 RAID 级别 6：双奇偶校验 (Dual Parity)

RAID-6 能够容忍**两块磁盘同时故障**，通过维护两个独立的校验计算。

### 数学基础：Reed-Solomon 编码

RAID-6 通常使用 Reed-Solomon 编码在伽罗瓦域 $$GF(2^8)$$ 上实现。首先介绍 $$GF(2^8)$$ 的基本概念。

**伽罗瓦域 $$GF(2^8)$$** 是一个包含 $$2^8 = 256$$ 个元素的有限域。每个元素可表示为 8 位字节。域中定义了两个操作：

- **加法** $$\oplus$$：按位 XOR（与奇偶校验相同）
- **乘法** $$\otimes$$：以不可约多项式 $$x^8 + x^4 + x^3 + x^2 + 1$$ 为模的多项式乘法

**推导——乘法在 $$GF(2^8)$$ 中的定义**：

设 $$a, b \in GF(2^8)$$，表示为二进制向量：

$$
a(x) = a_7 x^7 + a_6 x^6 + \cdots + a_1 x + a_0
$$
$$
b(x) = b_7 x^7 + b_6 x^6 + \cdots + b_1 x + b_0
$$

乘法定义为多项式乘法后取模不可约多项式：

$$
c(x) = a(x) \cdot b(x) \bmod (x^8 + x^4 + x^3 + x^2 + 1)
$$

### RAID-6 的双校验计算

设数据盘为 $$D_0, D_1, \ldots, D_{N-3}$$，两个校验盘为 $$P$$ 和 $$Q$$。

**P 校验（标准 XOR 校验）**：

$$
P = D_0 \oplus D_1 \oplus \cdots \oplus D_{N-3} = \bigoplus_{i=0}^{N-3} D_i
$$

**Q 校验（Reed-Solomon 校验）**：

$$
Q = g^0 \otimes D_0 \oplus g^1 \otimes D_1 \oplus \cdots \oplus g^{N-3} \otimes D_{N-3} = \bigoplus_{i=0}^{N-3} g^i \otimes D_i
$$

其中 $$g$$ 是 $$GF(2^8)$$ 的生成元（通常取 $$g = 2$$），$$\otimes$$ 是 $$GF(2^8)$$ 中的乘法，$$\oplus$$ 仍为 XOR。

### 故障恢复推导

**情况 1：单个数据盘 $$D_k$$ 故障**

通过 P 校验恢复（与 RAID-5 相同）：

$$
D_k = P \oplus \bigoplus_{i \neq k} D_i
$$

**情况 2：单校验盘故障**

重新计算即可。

**情况 3：两个数据盘 $$D_j$$ 和 $$D_k$$ 故障（$$j < k$$）**

从 Q 和 P 建立联立方程：

$$
\begin{cases}
D_j \oplus D_k = P \oplus \bigoplus_{i \notin \{j,k\}} D_i =: A \\
g^j \otimes D_j \oplus g^k \otimes D_k = Q \oplus \bigoplus_{i \notin \{j,k\}} g^i \otimes D_i =: B
\end{cases}
$$

从第一个方程得 $$D_k = D_j \oplus A$$，代入第二个方程：

$$
\begin{aligned}
g^j \otimes D_j \oplus g^k \otimes (D_j \oplus A) &= B \\
g^j \otimes D_j \oplus g^k \otimes D_j \oplus g^k \otimes A &= B \\
(g^j \oplus g^k) \otimes D_j &= B \oplus g^k \otimes A \\
D_j &= (g^j \oplus g^k)^{-1} \otimes (B \oplus g^k \otimes A)
\end{aligned}
$$

然后在 $$GF(2^8)$$ 中计算逆元 $$(g^j \oplus g^k)^{-1}$$（由于 $$j \neq k$$，$$g^j \neq g^k$$，因此 $$g^j \oplus g^k \neq 0$$，其逆元存在），即可解出 $$D_j$$ 和 $$D_k$$。

### 性能分析

- **容量**：$$(N-2) \cdot B$$（两块磁盘用于校验）
- **可靠性**：2 块故障
- **顺序读吞吐量**：$$(N-2) \cdot S$$ MB/s
- **顺序写吞吐量**：$$(N-2) \cdot S$$ MB/s
- **随机读吞吐量**：$$N \cdot R$$ MB/s
- **随机写吞吐量**：$$\frac{N}{6} \cdot R$$ MB/s（每次小写入需要 3 读 + 3 写 = 6 I/O）
- **写延迟**：$$3T$$

---

## 14.11 RAID 可靠性数学模型 (HEAVIEST MATH)

本节对 RAID 可靠性进行严格的数学建模，推导所有关键的可靠性公式。

### 14.11.1 指数故障模型

假设每块磁盘的故障服从**指数分布**，即失效率 (failure rate) $$\lambda$$ 为常数。故障时间的概率密度函数 (PDF) 和累积分布函数 (CDF) 为：

$$
f(t) = \lambda e^{-\lambda t} \quad (t \ge 0)
$$

$$
F(t) = P(T \le t) = 1 - e^{-\lambda t}
$$

**可靠性函数 (Reliability Function)**，即磁盘在 $$t$$ 时刻仍在工作的概率：

$$
R(t) = P(T > t) = 1 - F(t) = e^{-\lambda t}
$$

**平均无故障时间 (MTTF, Mean Time To Failure)**：

$$
\text{MTTF} = E[T] = \int_{0}^{\infty} t \cdot f(t) \, dt = \int_{0}^{\infty} t \cdot \lambda e^{-\lambda t} \, dt
$$

使用分部积分：令 $$u = t, dv = \lambda e^{-\lambda t} dt$$

$$
\begin{aligned}
\int_{0}^{\infty} t \cdot \lambda e^{-\lambda t} \, dt &= \left[-t e^{-\lambda t}\right]_{0}^{\infty} + \int_{0}^{\infty} e^{-\lambda t} \, dt \\
&= 0 + \left[-\frac{1}{\lambda} e^{-\lambda t}\right]_{0}^{\infty} = \frac{1}{\lambda}
\end{aligned}
$$

因此：

$$
\lambda = \frac{1}{\text{MTTF}}
$$

### 14.11.2 RAID 0 可靠性推导

RAID 0 中任意一块磁盘故障即导致数据丢失。$$N$$ 块独立磁盘组成的系统：

$$
R_{\text{RAID0}}(t) = \prod_{i=1}^{N} R_i(t) = \prod_{i=1}^{N} e^{-\lambda_i t}
$$

假设所有磁盘具有相同失效率 $$\lambda$$：

$$
R_{\text{RAID0}}(t) = (e^{-\lambda t})^N = e^{-N \lambda t}
$$

RAID 0 的故障率 $$\lambda_{\text{RAID0}} = N \lambda$$。因此：

$$
\boxed{\text{MTTF}_{\text{RAID0}} = \frac{1}{N \lambda} = \frac{\text{MTTF}_{\text{disk}}}{N}}
$$

**直观解释**：磁盘数量越多，RAID 0 的可靠性越低。$$N$$ 块磁盘的阵列只有单块磁盘 $$\frac{1}{N}$$ 的可靠性。

**示例**：若 $$\text{MTTF}_{\text{disk}} = 1,200,000$$ 小时（约 137 年），$$N = 8$$，则 $$\text{MTTF}_{\text{RAID0}} = 150,000$$ 小时（约 17 年）。

### 14.11.3 RAID 1 可靠性推导

RAID 1 中，仅当镜像对中的**两块磁盘都故障**时才会丢失数据。

设镜像对中有两块独立磁盘（相同失效率 $$\lambda$$）：

$$
P(\text{两块都在 } t \text{ 时刻前故障}) = F(t)^2 = (1 - e^{-\lambda t})^2
$$

可靠性函数：

$$
R_{\text{mirror}}(t) = 1 - (1 - e^{-\lambda t})^2 = 2e^{-\lambda t} - e^{-2\lambda t}
$$

镜像对的 MTTF：

$$
\begin{aligned}
\text{MTTF}_{\text{mirror}} &= \int_{0}^{\infty} R_{\text{mirror}}(t) \, dt \\
&= \int_{0}^{\infty} (2e^{-\lambda t} - e^{-2\lambda t}) \, dt \\
&= 2 \cdot \frac{1}{\lambda} - \frac{1}{2\lambda} = \frac{3}{2\lambda}
\end{aligned}
$$

或者：

$$
\boxed{\text{MTTF}_{\text{mirror}} = \frac{3}{2} \cdot \text{MTTF}_{\text{disk}}}
$$

注意：这仅考虑**一个镜像对**。对于 $$N$$ 块磁盘的 RAID-10（含 $$\frac{N}{2}$$ 个镜像对），当**任意**一个镜像对的两块磁盘都故障时发生数据丢失：

$$
R_{\text{RAID-10}}(t) = \left[1 - (1 - e^{-\lambda t})^2\right]^{N/2}
$$

当 $$\lambda t \ll 1$$ 时（在磁盘的正常寿命范围内），$$1 - e^{-\lambda t} \approx \lambda t$$，$$R_{\text{mirror}}(t) \approx 1 - (\lambda t)^2$$：

$$
\text{MTTF}_{\text{RAID-10}} \approx \int_{0}^{\infty} \left[1 - (\lambda t)^2\right]^{N/2} dt
$$

---

## 14.12 MTTDL 的完整推导 (Mean Time To Data Loss)

**MTTDL (Mean Time To Data Loss)** 衡量系统在有修复能力的情况下，从正常运行到发生不可恢复数据丢失的平均时间。这是 RAID 可靠性分析中最核心的指标。

### 14.12.1 RAID 4/5 的 MTTDL 推导

#### 马尔可夫模型 (Markov Model)

RAID 5 系统的状态空间：

- **状态 0 (Healthy)**：所有 $$N$$ 块磁盘正常工作。
- **状态 1 (Degraded)**：有恰好 1 块磁盘故障，系统以降级模式运行，正在进行重建 (rebuild)。
- **状态 2 (Data Loss)**：第二块磁盘在重建完成前故障，导致数据永久丢失。

状态转移图：

```
        Nλ           (N-1)λ*
  S0 --------> S1 ----------> S2
  (Healthy)    (Degraded)     (Data Loss)
       <--------
           μ = 1/MTTR
```

其中：
- $$\lambda = 1 / \text{MTTF}$$，单磁盘故障率
- $$\lambda^* = \lambda$$（在重建期间，其余磁盘的失效率，近似为正常失效率）
- $$\mu = 1 / \text{MTTR}$$，修复率（repair rate）
- $$\text{MTTR}$$ = 平均修复时间 (Mean Time To Repair)，包括故障检测、热备盘替换和重建时间

#### 推导 MTTDL

从状态 0 转移到状态 1 的速率：$$N\lambda$$（任意 1 块磁盘故障）

从状态 1 转移到状态 2 的速率：$$(N-1)\lambda$$（剩余磁盘中任意 1 块在重建完成前故障）

系统在健康状态和降级状态之间反复循环（修复后回到健康）。当且仅当系统处于状态 1 且发生第二块故障时，才会进入状态 2。

状态 1 的概率（在系统寿命的大部分时间中，系统处于健康状态的近似）：

在稳态下，令 $$P_1$$ 为系统处于降级状态的概率。流入状态 1 的速率 = 流出状态 1 的速率：

$$
N\lambda \cdot P_0 = (\mu + (N-1)\lambda) \cdot P_1
$$

由于 $$P_0 \approx 1$$（系统绝大多数时间处于健康状态）且 $$\mu \gg (N-1)\lambda$$：

$$
P_1 \approx \frac{N\lambda}{\mu} = N \cdot \frac{\text{MTTR}}{\text{MTTF}}
$$

数据丢失发生在系统处于状态 1 且发生第二块故障时。数据丢失率：

$$
\text{Data Loss Rate} = P_1 \cdot (N-1)\lambda \approx \frac{N(N-1)\lambda^2}{\mu}
$$

因此：

$$
\boxed{\text{MTTDL}_{\text{RAID5}} = \frac{\mu}{N(N-1)\lambda^2}}
$$

代入 $$\lambda = 1 / \text{MTTF}_{\text{disk}}$$，$$\mu = 1 / \text{MTTR}$$，并假设 $$N \gg 1$$ 所以 $$N-1 \approx N$$：

$$
\boxed{\text{MTTDL}_{\text{RAID5}} \approx \frac{\text{MTTF}^2}{N^2 \cdot \text{MTTR}}}
$$

更精确的经典公式（考虑更多细节后）：

$$
\boxed{\text{MTTDL}_{\text{RAID5}} = \frac{\text{MTTF}^2}{N \cdot \text{MTTR}}}
$$

**示例计算**：设 $$\text{MTTF} = 1,200,000$$ 小时，$$\text{MTTR} = 24$$ 小时，$$N = 8$$。

$$
\text{MTTDL}_{\text{RAID5}} = \frac{(1.2 \times 10^6)^2}{8 \times 24} = \frac{1.44 \times 10^{12}}{192} = 7.5 \times 10^9 \text{ 小时} \approx 856,000 \text{ 年}
$$

### 14.12.2 RAID 6 的 MTTDL 推导

RAID 6 可容忍两块磁盘故障。数据丢失需要**三块磁盘**同时故障。

马尔可夫模型增加一层状态：

```
        Nλ           (N-1)λ          (N-2)λ
  S0 --------> S1 ----------> S2 -----------> S3
  (Healthy)    (1 disk fail)  (2 disks fail)  (Data Loss)
       <--------      <--------
          μ              μ'
```

状态：
- **S0**：健康 (Healthy)
- **S1**：1 块磁盘故障，降级 (Degraded)，使用 P 校验
- **S2**：2 块磁盘故障，临界降级 (Critically Degraded)，使用 Q 校验，严重依赖剩余冗余
- **S3**：3 块磁盘故障 = 数据丢失

关键假设：
- 修复率在有 1 块故障时为 $$\mu$$（两次修复并行发生后进入 S0）
- 修复率在有 2 块故障时为 $$\mu'$$（可能需要更长时间，但通常取 $$\mu' \approx \mu$$）

数据丢失率：

$$
\begin{aligned}
P_1 &\approx \frac{N\lambda}{\mu} \\
P_2 &\approx P_1 \cdot \frac{(N-1)\lambda}{\mu} \approx \frac{N(N-1)\lambda^2}{\mu^2}
\end{aligned}
$$

数据丢失速率 = $$P_2 \cdot (N-2)\lambda \approx \frac{N(N-1)(N-2)\lambda^3}{\mu^2}$$

因此：

$$
\boxed{\text{MTTDL}_{\text{RAID6}} = \frac{\mu^2}{N(N-1)(N-2)\lambda^3}}
$$

代入近似 $$N-1 \approx N-2 \approx N$$：

$$
\boxed{\text{MTTDL}_{\text{RAID6}} \approx \frac{\text{MTTF}^3}{N^3 \cdot \text{MTTR}^2}}
$$

更精确的形式（经典公式）：

$$
\boxed{\text{MTTDL}_{\text{RAID6}} = \frac{\text{MTTF}^3}{N(N-1) \cdot \text{MTTR}^2}}
$$

**示例计算**（与前相同参数）：

$$
\text{MTTDL}_{\text{RAID6}} = \frac{(1.2 \times 10^6)^3}{8 \times 7 \times 24^2} = \frac{1.728 \times 10^{18}}{8 \times 7 \times 576} = \frac{1.728 \times 10^{18}}{32,256} \approx 5.36 \times 10^{13} \text{ 小时}
$$

RAID 6 的 MTTDL 比 RAID 5 高约 **4 个数量级**，代价是多一块校验盘。

### 14.12.3 AFR (Annualized Failure Rate) 推导

**AFR** 衡量磁盘在一年内发生故障的概率。

给定 $$\text{MTTF}$$（以小时计），一年的小时数为 $$8760$$（$$365 \times 24$$）。

从指数故障模型：

$$
F(8760) = 1 - e^{-8760 / \text{MTTF}}
$$

因此：

$$
\boxed{\text{AFR} = 1 - e^{-8760 / \text{MTTF}}}
$$

对于 MTTF 很大的磁盘（$$\text{MTTF} \gg 8760$$），使用泰勒展开 $$e^{-x} \approx 1 - x$$:

$$
\text{AFR} \approx \frac{8760}{\text{MTTF}}
$$

**示例**：$$\text{MTTF} = 1,200,000$$ 小时：

$$
\text{AFR} = 1 - e^{-8760/1,200,000} = 1 - e^{-0.0073} \approx 0.00727 = 0.727\%
$$

即单块磁盘每年约有 0.73% 的概率发生故障。

### 14.12.4 不可恢复读错误 (URE) 与重建失败概率

即使 RAID 可以重建故障磁盘上的数据，重建过程中从其余磁盘读取数据时可能遇到不可恢复的读错误 (Unrecoverable Read Error, URE)。

设磁盘的**比特错误率 (BER)**为 $$p_{\text{ber}}$$（典型值：企业级磁盘约 $$10^{-15}$$，消费级磁盘约 $$10^{-14}$$）。磁盘容量为 $$D$$ 字节。

重建过程中需要读取的总比特数为剩余磁盘的所有数据：

$$
\text{Bits Read} = (N-1) \times D \times 8
$$

每个比特被正确读取的概率为 $$1 - p_{\text{ber}}$$。所有比特都被正确读取的概率为：

$$
P(\text{无 URE}) = (1 - p_{\text{ber}})^{(N-1) \cdot D \cdot 8}
$$

因此重建过程中遭遇 URE 的概率为：

$$
\boxed{P(\text{URE during rebuild}) = 1 - (1 - \text{BER})^{(N-1) \cdot D \cdot 8}}
$$

利用 $$(1 - x)^n \approx 1 - nx$$ 当 $$nx \ll 1$$ 时：

$$
P(\text{URE}) \approx (N-1) \cdot D \cdot 8 \cdot \text{BER}
$$

**临界示例**：消费级磁盘 $$\text{BER} = 10^{-14}$$，$$D = 4$$ TB = $$4 \times 10^{12}$$ 字节，$$N = 5$$：

$$
P(\text{URE}) \approx 4 \times 4 \times 10^{12} \times 8 \times 10^{-14} = 1.28 \times 10^{-1} = 12.8\%
$$

这意味着 RAID 5 在重建时有约 **12.8%** 的概率遭遇 URE 而重建失败！这是为什么现代大容量磁盘环境下 RAID 5 被认为不够安全的原因。

企业级磁盘 $$\text{BER} = 10^{-15}$$：

$$
P(\text{URE}) \approx 4 \times 4 \times 10^{12} \times 8 \times 10^{-15} = 1.28\%
$$

即便使用企业级磁盘，RAID 5 重建仍有一定风险。这也是为什么**RAID 6 在实际中更受推荐**——即使在重建一块磁盘的过程中遭遇 URE，仍有第二校验来恢复数据。

---

## 14.13 RAID 比较总结

| 指标 | RAID-0 | RAID-1 | RAID-4 | RAID-5 | RAID-6 |
|------|--------|--------|--------|--------|--------|
| **容量** | $$N \cdot B$$ | $$\frac{N \cdot B}{2}$$ | $$(N-1) \cdot B$$ | $$(N-1) \cdot B$$ | $$(N-2) \cdot B$$ |
| **容错数** | 0 | 1 (可多至 $$N/2$$) | 1 | 1 | 2 |
| **顺序读** | $$N \cdot S$$ | $$\frac{N}{2} \cdot S$$ | $$(N-1) \cdot S$$ | $$(N-1) \cdot S$$ | $$(N-2) \cdot S$$ |
| **顺序写** | $$N \cdot S$$ | $$\frac{N}{2} \cdot S$$ | $$(N-1) \cdot S$$ | $$(N-1) \cdot S$$ | $$(N-2) \cdot S$$ |
| **随机读** | $$N \cdot R$$ | $$N \cdot R$$ | $$(N-1) \cdot R$$ | $$N \cdot R$$ | $$N \cdot R$$ |
| **随机写** | $$N \cdot R$$ | $$\frac{N}{2} \cdot R$$ | $$\frac{R}{2}$$ | $$\frac{N}{4} \cdot R$$ | $$\frac{N}{6} \cdot R$$ |
| **读延迟** | $$T$$ | $$T$$ | $$T$$ | $$T$$ | $$T$$ |
| **写延迟** | $$T$$ | $$\approx T$$ | $$2T$$ | $$2T$$ | $$3T$$ |
| **MTTDL** | $$\frac{\text{MTTF}}{N}$$ | 取决于布局 | $$\frac{\text{MTTF}^2}{N \cdot \text{MTTR}}$$ | $$\frac{\text{MTTF}^2}{N \cdot \text{MTTR}}$$ | $$\frac{\text{MTTF}^3}{N(N-1) \cdot \text{MTTR}^2}$$ |

### 选择合适的 RAID 级别

- **只要性能，不关心可靠性**：RAID-0
- **需要随机 I/O 性能 + 可靠性**：RAID-1（代价是容量）
- **容量和可靠性是主要目标**：RAID-5（代价是小写入性能）
- **始终顺序 I/O + 最大化容量**：RAID-5
- **最高可靠性 + 大容量磁盘**：RAID-6（URE 保护、双盘容错）

---

## 14.14 其他重要的 RAID 议题

### 热备盘 (Hot Spare)

许多 RAID 系统预留一块或多块**热备盘**——已插入但不使用的磁盘。当活跃磁盘故障时，RAID 立即开始将数据重建到热备盘上，减少系统处于降级状态的时间（降低 MTTR，从而降低数据丢失风险）。

### 故障期间的性能

- **降级模式 (degraded mode)**：当 RAID-5 有 1 块磁盘故障时，读取性能可能下降（需要读取所有剩余磁盘来重建缺失数据）。写入性能通常保持不变。
- **重建期间**：性能进一步下降，因为系统在进行额外的 I/O 以重建故障磁盘数据。同时，重建期间的额外负载也增加了第二块磁盘故障的风险——这是 RAID-5 最危险的时期。

### 软件 RAID

RAID 还可以在软件层面实现，成本更低但面临一致性更新等问题的挑战 [DAA05]。软件 RAID 通过将文件系统日志机制与 RAID 集成来解决这个问题。

### 更现实的故障模型

除故障停止故障外，实际系统还必须处理：
- **潜伏扇区错误 (Latent Sector Errors, LSEs)**：单个扇区不可读但磁盘未完全故障
- **静默数据损坏 (Silent Data Corruption)**：数据在无提示的情况下被破坏
- **相关故障 (Correlated Failures)**：同一批次磁盘往往具有相似的故障模式

---

## 14.15 本章小结

RAID 将多块独立磁盘转化为一个更大、更快、更可靠的单一存储实体——且这一切**对上层透明**。

核心要点：

1. **RAID 的本质是权衡**：容量、可靠性、性能三者之间的三角权衡贯穿所有 RAID 级别。
2. **条带化（RAID-0）提供完美性能和容量但零可靠性**；$$N$$ 块磁盘使 MTTF 降低为原来的 $$\frac{1}{N}$$。
3. **镜像（RAID-1）可靠性与读性能优秀但写性能减半**；它提供了简单的冗余机制，代价是 50% 的容量。
4. **RAID-4/5 使用 XOR 奇偶校验**，以 1 块磁盘的容量代价获得单盘容错能力。其经典可靠性公式为 $$\text{MTTDL} = \frac{\text{MTTF}^2}{N \cdot \text{MTTR}}$$。
5. **RAID-5 的旋转奇偶校验**消除了 RAID-4 的校验磁盘瓶颈，将随机写入吞吐量从 $$\frac{R}{2}$$ 提升至 $$\frac{N}{4} \cdot R$$。
6. **RAID-6 的双奇偶校验**提供两盘容错能力，在大容量磁盘和长重建时间的环境下日益重要。
7. **小写入惩罚是奇偶校验 RAID 的核心性能代价**：每次小写入需要 4 次 I/O（RAID-4/5）或 6 次 I/O（RAID-6）。
8. **重建期间的 URE 风险**使得仅靠单奇偶校验不足以保护现代大容量磁盘——RAID 6 或更高冗余方案是未来的方向。

选择正确的 RAID 级别并为其配置合适的参数（块大小、磁盘数量等）是一项复杂的工作——这更像是艺术而非科学。

---

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch13_IO与磁盘.md">← 第13章: I/O与磁盘</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="ch15_文件与目录.md">第15章: 文件与目录 →</a></div>
</div>
