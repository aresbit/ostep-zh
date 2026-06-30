# 第13章: I/O与磁盘 (I/O & Disks)

> 原书章节: OSTEP Ch35 (A Dialogue on Persistence) + Ch36 (I/O Devices) + Ch37 (Hard Disk Drives)
> 持久化三部曲的开端：从I/O设备架构到硬盘驱动的完整物理模型与性能分析

在CPU虚拟化和内存虚拟化之后，我们抵达操作系统的第三大支柱：**持久化**（Persistence）。本章从I/O设备的基本架构出发，深入硬盘驱动器的物理原理，并建立完整的磁盘性能数学模型——涵盖寻道、旋转、传输三大延迟成分，以及FIFO、SSTF、SCAN、C-SCAN、SPTF等调度策略的形式化分析。

---

## 13.1 对话：什么是持久化？

> **教授**：于是我们来到了操作系统四大支柱中的第三根——哦不，是三根支柱中的第三根：持久化。
> **学生**：您刚才说的是三根还是四根？第四根是什么？
> **教授**：不。只有三根，年轻的学生，只有三根。保持简单就好。
> **学生**：好吧。但什么是持久化，尊贵而优良的教授？
> **教授**：实际上，你可能已经知道它在传统意义上的含义，对吧？正如字典里说的："尽管面临困难或反对，仍坚定或顽固地继续一个行动过程。"
> **学生**：这有点像上您的课：需要一些顽固精神。
> **教授**：哈！是的。但这里的持久化有另一层意思。让我解释一下。想象你在户外，在一片田野里，你摘了一个——
> **学生**：（打断）我知道！一个桃子！从桃树上！
> **教授**：我本来想说苹果，从苹果树上。算了，随你的方式吧。
> **学生**：（茫然凝视）
> **教授**：总之，你摘了一个桃子；事实上，你摘了很多很多桃子，但你想让它们保存很长时间。威斯康星的冬天毕竟是严酷无情的。你该怎么办？
> **学生**：嗯，我想你可以做几件不同的事。你可以腌制它！或者烤个派。或者做成果酱。挺有趣的！
> **教授**：有趣？也许吧。当然，你必须做更多的工作来让桃子持久化。信息也是如此；让信息持久化——在计算机崩溃、磁盘故障或断电之后——是一个艰难而有趣的挑战。

让信息在机器和电源的变幻中存活下来，这就是I/O系统与存储设备所要完成的任务。

---

## 13.2 系统架构与I/O总线层级

### 13.2.1 为什么需要层级结构？

现代计算机系统采用**层级化I/O架构**，原因归结为两条：**物理**和**成本**。总线越快，其物理长度必须越短；高性能内存总线几乎没有空间插入额外设备。同时，工程化高性能总线极其昂贵。因此系统设计者采用了层级化策略：

```
          CPU ────────── 内存总线 (专有, 高速) ────────── Memory
           │
    ┌──────┴──────┐
    │  通用I/O总线  │ ← PCIe (高速外设: 显卡, NVMe存储, 网卡)
    │  (e.g., PCI) │
    └──────┬──────┘
           │
    ┌──────┴──────┐
    │  外设I/O总线  │ ← SCSI, SATA, USB (慢速外设: 磁盘, 键盘, 鼠标)
    └─────────────┘
```

性能需求越高的组件（如显卡）离CPU越近；性能需求越低的外设（如键盘、鼠标）挂得越远。这种结构允许在慢速总线上挂载大量设备而不会拖累高速通信。

### 13.2.2 现代架构：Intel Z270芯片组示例

在现代系统中，CPU 通过专有的 **DMI**（Direct Media Interface）连接到一个 I/O 芯片，其余设备通过多种互联方式接入该芯片：

- **PCIe** 通道连接高性能显卡、NVMe固态存储和高速网卡
- **eSATA** 用于外部磁盘驱动器（ATA → SATA → eSATA 的演进，每一代都提升了性能）
- **USB** 连接键盘、鼠标等低性能外围设备

---

## 13.3 规范设备模型

### 13.3.1 设备的两个组成部分

任何设备都有两个重要部分：

1. **硬件接口**（Interface）：设备向系统呈现的寄存器集合——状态寄存器（Status）、命令寄存器（Command）和数据寄存器（Data）
2. **内部结构**（Internals）：设备特定的实现——简单设备仅有一个或几个硬件芯片；复杂设备（如现代RAID控制器）包含自己的CPU、通用内存和数十万行固件代码

### 13.3.2 规范协议（轮询模式）

操作系统通过读写这些寄存器来控制设备行为。基本协议分为四步：

```
While (STATUS == BUSY)
    ; // 轮询等待，直到设备空闲
将数据写入 DATA 寄存器
将命令写入 COMMAND 寄存器
    (启动设备并执行命令)
While (STATUS == BUSY)
    ; // 轮询等待，直到操作完成
```

这种方式称为**可编程I/O**（Programmed I/O, PIO）——CPU 亲自参与每一次数据搬运。其优点是简单；缺点是CPU在等待慢速设备时被空耗。

---

## 13.4 中断驱动I/O：从轮询到重叠

### 13.4.1 中断机制

轮询的症结在于：CPU 反复检查设备状态寄存器时的每一纳秒都算作浪费。**中断**（Interrupt）提供的替代方案是：OS 发出 I/O 请求后，将发起进程置入睡眠态，切换到另一任务；当设备完成操作时，以硬件中断通知 CPU，CPU 跳入预设的**中断服务例程**（ISR）完成剩余工作并唤醒等待进程。

时间线对比（无中断 vs. 有中断）：

```
无中断:
  CPU:  1 1 1  1 1  p p p p p  1 1 1 1  1
  Disk:               1 1 1 1 1

有中断:
  CPU:  1 1 1  1 1  2 2 2 2 2  1 1 1 1  1
  Disk:              1 1 1 1 1
```

有中断时，CPU 和磁盘在中段实现了重叠——两者都被有效利用。

### 13.4.2 中断不是万能的

**快速设备场景**：如果设备执行任务极其迅速（第一次轮询就已完成），中断的开销（上下文切换 + 中断处理 + 再切换回来）反而令系统更慢。此时轮询反而更优。

**洪泛问题**：当大量数据包同时到达（如遭受Slashdot效应的Web服务器），中断洪泛可能导致**活锁**（livelock）——CPU 将所有时间花在中断处理上，用户进程永远得不到运行。此时混合策略（先轮询一段时间，未完成则用中断）或**中断合并**（coalescing——将多个中断合并为一次投递，以微小的延迟增加换取巨大的开销下降）更为合理 [A+11, MR96]。

> **设计原则**：慢速设备用中断，快速设备用轮询，速度不明确时用混合策略。

---

## 13.5 DMA：将CPU从数据搬运中解放出来

### 13.5.1 PIO的瓶颈

使用 PIO 传输大数据块时，CPU 逐字将数据从内存拷贝到设备，耗时巨大却不能做其他事：

```
PIO 时间线:
  CPU:  1 1 1  1 1  c c c  2 2 2 2 2  1 1
  Disk:                     1 1 1 1 1
```

其中 `c` 标记CPU亲自拷贝数据的时间。

### 13.5.2 DMA引擎

**直接内存访问**（Direct Memory Access, DMA）引擎是系统中一个专门设备，能协调设备与主存之间的数据传输，几乎无需CPU介入。OS 只需向 DMA 引擎编程：数据在内存中的位置、拷贝大小、目标设备——然后即可去做别的事。DMA完成后以中断通知OS。

```
DMA 时间线:
  CPU:  1 1 1  1 1  2 2 2 2 2 2 2 2  1 1
  DMA:               c c c
  Disk:                       1 1 1 1 1
```

CPU 在 DMA 搬运数据期间完全自由，可运行其他进程。

### 13.5.3 DMA 与 PIO 吞吐量对比的正式推导

设传输数据大小为 $$D$$ 字节，CPU 每条指令搬运 $$w$$ 字节（典型值为 4 或 8 字节），每条搬运指令需 $$c_{\text{pio}}$$ 个周期。PIO 的总 CPU 周期消耗为：

$$C_{\text{PIO}} = \frac{D}{w} \cdot c_{\text{pio}}$$

DMA 的总 CPU 周期消耗仅包含初始化开销（编程DMA引擎）和完成中断处理：

$$C_{\text{DMA}} = C_{\text{init}} + C_{\text{isr}}$$

其中 $$C_{\text{init}}$$ 为编程 DMA 控制器的常量周期数（通常约数百周期），$$C_{\text{isr}}$$ 为中断处理开销（通常约数百至数千周期）。

**DMA的收益比**（节省的CPU周期比例）：

$$\eta = 1 - \frac{C_{\text{DMA}}}{C_{\text{PIO}}} = 1 - \frac{C_{\text{init}} + C_{\text{isr}}}{\frac{D}{w} \cdot c_{\text{pio}}}$$

当 $$D$$ 较大时 $$\eta \to 1$$——几乎所有的 CPU 周期都被节省。对于小传输（$$D$$ 仅为几十字节），$$\frac{C_{\text{DMA}}}{C_{\text{PIO}}}$$ 可能接近甚至大于 1，此时 PIO 反而更优。**临界传输大小** $$D_{\text{crit}}$$（DMA 开始优于 PIO 的阈值）为：

$$D_{\text{crit}} = \frac{(C_{\text{init}} + C_{\text{isr}}) \cdot w}{c_{\text{pio}}}$$

典型值：$$C_{\text{init}} + C_{\text{isr}} \approx 1000$$ 周期，$$w = 4$$，$$c_{\text{pio}} \approx 10$$ 周期/字，得 $$D_{\text{crit}} \approx 400$$ 字节。这意味着仅当传输超过约 512-1024 字节时，DMA 才开始显著胜出。

---

## 13.6 设备交互方法：PMIO 与 MMIO

操作系统与设备通信有两种主要方式：

**端口映射I/O**（Port-Mapped I/O, PMIO）：使用显式的 I/O 指令。x86 上的 `in` 和 `out` 指令向特定端口发送数据。这些指令通常是特权指令——OS 是唯一允许直接与设备通信的实体。

**内存映射I/O**（Memory-Mapped I/O, MMIO）：硬件将设备寄存器映射为内存地址。访问特定寄存器等同于 `load`（读）或 `store`（写）对应的内存地址——硬件将访问路由到设备而非主存。

$$
\text{MMIO地址} = \text{MMIO基址} + \text{寄存器偏移量}
$$

$$PA_{\text{final}} =
\begin{cases}
\text{DRAM}[PA] & \text{若 } PA \notin [\text{MMIO\_BASE}, \text{MMIO\_BASE} + \text{MMIO\_SIZE}) \\
\text{DEVICE\_REG}[PA - \text{MMIO\_BASE}] & \text{若 } PA \in \text{MMIO 范围}
\end{cases}
$$

两种方法无绝对优劣。MMIO 的优点是不需要新指令；PMIO 的优点是不会消耗地址空间。

---

## 13.7 设备驱动：抽象之美

### 13.7.1 文件系统栈

为了让文件系统不感知底层磁盘的差异（SCSI vs. IDE vs. USB），OS 采用经典的**抽象分层**：

```
用户态:  Application → POSIX API [open, read, write, close]
                         ↓
内核态:  File System → 通用块接口 [block read/write]
                         ↓
         通用块层 →  特定块接口 [protocol-specific read/write]
                         ↓
         设备驱动 [SCSI, ATA, NVMe, ...]
```

文件系统（及其上的应用程序）完全不知道底层磁盘的类型；它只是向通用块层发出块读写请求，由通用块层路由到正确的设备驱动。

### 13.7.2 驱动代码的现实

设备驱动占据了Linux内核代码的 70% 以上 [C01]。对于任何给定的安装，大多数驱动代码可能处于非活跃状态。更令人沮丧的是，由于驱动通常由"业余者"编写（而非全职内核开发者），它们的缺陷密度远高于主线内核代码——是内核崩溃的主要贡献者 [S03]。

### 13.7.3 一个简单IDE驱动

IDE 磁盘呈现的接口包含四类寄存器：

| 寄存器类型 | 地址 | 描述 |
|-----------|------|------|
| 控制 | 0x3F6 | 重置、中断使能 |
| 命令块 | 0x1F0-0x1F7 | 数据端口、扇区计数、LBA地址、命令/状态 |
| 状态 | 0x1F7 | BUSY, READY, FAULT, SEEK, DRQ, ERROR |
| 错误 | 0x1F1 | BBK, UNC, IDNF, ABRT 等详细错误码 |

基本交互协议：

1. 等待驱动器就绪：读取状态寄存器（0x1F7）直到 READY 且非 BUSY
2. 写入参数到命令寄存器：扇区计数、LBA 地址、驱动器号
3. 启动 I/O：写入 READ 或 WRITE 命令
4. 数据传输（写操作）：等待 DRQ 信号，写数据到数据端口
5. 中断处理：每个扇区传输后或整批传输完成后处理中断
6. 错误检查：读取状态和错误寄存器

---

## 13.8 硬盘驱动器的物理基础

### 13.8.1 基本几何结构

硬盘驱动器由以下核心组件构成：

- **盘片**（Platter）：圆形硬质表面（通常为铝材），涂覆薄磁层以持久存储比特——即使断电也能保持
- **主轴**（Spindle）：所有盘片绑定在一起，电机以恒定速率旋转——典型值 7,200-15,000 RPM
- **磁道**（Track）：每个表面上编码数据的同心圆。一个表面包含成千上万条紧密排列的磁道
- **磁头**（Disk Head）：每个表面一个，负责感应（读）或诱导（写）磁性图案
- **磁盘臂**（Disk Arm）：磁头附着在臂上，臂在表面上移动以将磁头定位到目标磁道

### 13.8.2 单旋转时间的量纲分析

给定 RPM 值，单次旋转时间通过量纲分析直接求得：

$$\frac{\text{时间 (ms)}}{\text{1 次旋转}} = \frac{1 \text{ 分钟}}{RPM \text{ 次旋转}} \cdot \frac{60 \text{ 秒}}{1 \text{ 分钟}} \cdot \frac{1000 \text{ 毫秒}}{1 \text{ 秒}} = \frac{60000}{RPM} \text{ ms}$$

具体地，对于 10,000 RPM 磁盘：

$$T_{\text{rotation}} = \frac{60000}{10000} = 6 \text{ ms}$$

对于 15,000 RPM 磁盘：

$$T_{\text{rotation}} = \frac{60000}{15000} = 4 \text{ ms}$$

---

## 13.9 磁盘访问时间的完整数学推导

I/O 时间由三个主要组成部分构成：

$$T_{\text{I/O}} = T_{\text{seek}} + T_{\text{rotation}} + T_{\text{transfer}}$$

### 13.9.1 寻道时间 $$T_{\text{seek}}$$ 的形式化

寻道是将磁盘臂移动到目标磁道的过程，分为四个阶段：

1. **加速阶段**：臂从静止加速到最大速度
2. **匀速滑行阶段**：以最大速度前进
3. **减速阶段**：臂减速
4. **稳定阶段**（Settling）：磁头在目标磁道上精细定位

**短寻道模型**（适用于移动少量磁道，$$n$$ 为跨越的磁道数）：

$$T_{\text{seek}}(n) = T_{\text{startup}} + n \cdot T_{\text{settle\_per\_cylinder}}$$

其中：
- $$T_{\text{startup}}$$：加速启动的常量开销（典型值 1-2 ms）
- $$T_{\text{settle\_per\_cylinder}}$$：每磁道的稳定时间（典型值 0.05-0.1 ms）

**非线性特性**：长距离寻道不能用线性模型，因为存在加速、滑行和减速阶段。完整模型为：

$$
T_{\text{seek}}(d) =
\begin{cases}
T_{\text{startup}} + d \cdot t_{\text{short}} & \text{若 } d \leq d_{\text{crit}} \\[4pt]
T_{\text{startup}} + a_{\text{full}} \cdot \sqrt{d} + T_{\text{settle}} & \text{若 } d > d_{\text{crit}}
\end{cases}
$$

其中 $$d$$ 为寻道距离（磁道数），$$a_{\text{full}}$$ 为全速寻道参数。平方根关系来自于物理上恒定加速度下的运动学方程：$$d = \frac{1}{2} a t^2 \implies t = \sqrt{2d/a}$$。

**平均寻道距离**：在所有可能寻道距离上的期望值。将磁盘视为从 0 到 $$N$$ 的磁道集合，任意两磁道 $$x$$ 和 $$y$$ 之间的寻道距离为 $$\vert x - y\vert $$：

$$\text{平均寻道距离} = \frac{1}{N^2} \sum_{x=0}^{N} \sum_{y=0}^{N} \vert x - y\vert $$

用积分近似求和：

$$\frac{1}{N^2} \int_{0}^{N} \int_{0}^{N} \vert x - y\vert  \,dy \,dx$$

拆分内层积分的绝对值：

$$\int_{0}^{x} (x - y) \,dy + \int_{x}^{N} (y - x) \,dy$$

求内层积分：

$$\left[ xy - \frac{1}{2}y^2 \right]_{0}^{x} + \left[ \frac{1}{2}y^2 - xy \right]_{x}^{N} = \left(x^2 - \frac{1}{2}x^2\right) + \left(\frac{1}{2}N^2 - Nx - \frac{1}{2}x^2 + x^2\right)$$

$$= x^2 - Nx + \frac{1}{2}N^2$$

求外层积分：

$$\int_{0}^{N} \left(x^2 - Nx + \frac{1}{2}N^2\right) dx = \left[ \frac{1}{3}x^3 - \frac{N}{2}x^2 + \frac{N^2}{2}x \right]_{0}^{N} = \frac{N^3}{3}$$

除以 $$N^2$$：

$$\text{平均寻道距离} = \frac{N^3/3}{N^2} = \frac{1}{3}N$$

**结论**：平均寻道距离为全程寻道距离的三分之一。这就是为什么磁盘规格表中"平均寻道时间"通常约为"最大寻道时间"的三分之一。

### 13.9.2 平均旋转延迟的形式化推导

磁盘以恒定角速度旋转。设旋转周期为 $$R$$（即完整一圈的时间），则盘片上的任意扇区到达磁头下的时间均匀分布在 $$[0, R)$$ 上。平均旋转延迟为期望值的一半：

$$T_{\text{avg\_rotation}} = \frac{R}{2}$$

用 RPM 表达：

$$R = \frac{60}{\text{RPM}} \text{ 秒}$$

$$T_{\text{avg\_rotation}} = \frac{1}{2} \cdot \frac{60}{\text{RPM}} = \frac{30}{\text{RPM}} \text{ 秒}$$

以 15,000 RPM 磁盘为例：

$$T_{\text{avg\_rotation}} = \frac{30}{15000} = 0.002 \text{ 秒} = 2 \text{ ms}$$

**证明（期望值计算）**：设随机变量 $$\Theta$$ 为磁头当前的角位置（均匀分布于 $$[0, 2\pi)$$），目标扇区的角位置为 $$\theta_{\text{target}}$$。需旋转的角度为：

$$\Delta\theta = (\theta_{\text{target}} - \Theta) \bmod 2\pi$$

由于 $$\Theta$$ 均匀分布在 $$[0, 2\pi)$$，$$\Delta\theta$$ 也均匀分布在 $$[0, 2\pi)$$。因此：

$$\mathbb{E}[T_{\text{rotation}}] = \mathbb{E}\left[\frac{\Delta\theta}{2\pi} \cdot R\right] = \frac{R}{2\pi} \cdot \mathbb{E}[\Delta\theta] = \frac{R}{2\pi} \cdot \pi = \frac{R}{2}$$

最坏情况（刚错过）：旋转延迟接近 $$R$$（几乎一整圈）。

### 13.9.3 传输时间的推导

传输时间是数据在磁头下通过的时间：

$$T_{\text{transfer}} = \frac{\text{传输的扇区数}}{\text{每磁道扇区数}} \cdot R$$

等价于：

$$T_{\text{transfer}} = \frac{\text{传输字节数}}{\text{峰值传输速率}}$$

用 RPM 和几何参数表达：

$$T_{\text{transfer}} = \frac{S_{\text{request}}}{\frac{\text{RPM}}{60} \cdot S_{\text{per\_track}}} \cdot 1000 \text{ ms}$$

其中 $$S_{\text{request}}$$ 为请求的扇区数，$$S_{\text{per\_track}}$$ 为每磁道扇区数，RPM/60 将转速转换为每秒圈数。

**示例**：对于 10,000 RPM 磁盘，每磁道 500 扇区，传输单个 4KB 块（8 个 512B 扇区）：

$$T_{\text{transfer}} = \frac{8}{\frac{10000}{60} \cdot 500} \cdot 1000 = \frac{8}{83333.3} \cdot 1000 \approx 0.096 \text{ ms}$$

传输时间通常比寻道时间和旋转延迟小几个数量级。

---

## 13.10 随机 vs. 顺序 I/O 的完整性能分析

### 13.10.1 两个典型负载

| 负载类型 | 请求大小 | 访问模式 | 典型应用 |
|---------|---------|---------|---------|
| **随机负载** | 4KB | 均匀随机分布于磁盘 | DBMS, KV存储 |
| **顺序负载** | 100MB | 连续扇区读取 | 视频流, 日志扫描 |

### 13.10.2 参考试验磁盘

以两块 Seagate 磁盘为例：

| 规格 | Cheetah 15K.5 (高性能SCSI) | Barracuda (高容量SATA) |
|------|---------------------------|----------------------|
| 容量 | 300 GB | 1 TB |
| RPM | 15,000 | 7,200 |
| 平均寻道 | 4 ms | 9 ms |
| 最大传输速率 | 125 MB/s | 105 MB/s |
| 缓存 | 16 MB | 16/32 MB |

### 13.10.3 随机负载的 I/O 时间

**Cheetah**：

$$T_{\text{seek}} = 4 \text{ ms}$$

旋转周期 = $$\frac{60000}{15000} = 4 \text{ ms}$$ → 平均旋转 = $$2 \text{ ms}$$

$$T_{\text{transfer}} = \frac{4 \text{ KB}}{125 \text{ MB/s}} = \frac{4096}{125 \times 10^6} \text{ s} = 32.768 \times 10^{-6} \text{ s} \approx 30 \text{ } \mu\text{s}$$

$$T_{\text{I/O}} \approx 4 + 2 + 0.03 = 6.03 \text{ ms}$$

**随机 I/O 速率**：

$$R_{\text{I/O}}^{\text{random}} = \frac{\text{传输大小}}{T_{\text{I/O}}} = \frac{4 \text{ KB}}{6.03 \text{ ms}} \approx 0.66 \text{ MB/s}$$

**Barracuda**：

$$T_{\text{seek}} = 9 \text{ ms}$$

旋转周期 = $$\frac{60000}{7200} \approx 8.33 \text{ ms}$$ → 平均旋转 ≈ $$4.17 \text{ ms}$$

$$T_{\text{transfer}} = \frac{4 \text{ KB}}{105 \text{ MB/s}} \approx 38 \text{ } \mu\text{s}$$

$$T_{\text{I/O}} \approx 9 + 4.17 + 0.038 \approx 13.21 \text{ ms}$$

$$R_{\text{I/O}}^{\text{random}} \approx 0.31 \text{ MB/s}$$

### 13.10.4 顺序负载的 I/O 时间

对于 100 MB 的顺序读取，仅有一次寻道和一次旋转，然后是非常长的传输：

**Cheetah**：

$$T_{\text{I/O}} = T_{\text{seek}} + T_{\text{rotation}} + \frac{100 \text{ MB}}{125 \text{ MB/s}} \approx 4 + 2 + 800 = 806 \text{ ms}$$

$$R_{\text{I/O}}^{\text{seq}} \approx \frac{100 \text{ MB}}{0.806 \text{ s}} \approx 124 \text{ MB/s} \approx 125 \text{ MB/s}$$（接近峰值速率）

**Barracuda**：

$$T_{\text{I/O}} \approx 9 + 4.17 + 952 = 965 \text{ ms}$$

$$R_{\text{I/O}}^{\text{seq}} \approx 104 \text{ MB/s} \approx 105 \text{ MB/s}$$

### 13.10.5 随机/顺序差距总结

| 磁盘 | 随机 I/O 速率 | 顺序 I/O 速率 | 差距倍数 |
|------|-------------|-------------|---------|
| Cheetah | 0.66 MB/s | 125 MB/s | ~189x |
| Barracuda | 0.31 MB/s | 105 MB/s | ~339x |

**关键洞察**：随机与顺序I/O之间的性能差距可达两个数量级以上。这是整个计算历史上最重要的设计提示之一——**尽可能以顺序方式传输数据**。

---

## 13.11 IOPS 推导

**每秒I/O操作数**（IOPS）是衡量磁盘处理小请求能力的核心指标：

$$\text{IOPS} = \frac{1}{T_{\text{I/O}}}$$

### 13.11.1 随机 IOPS 与顺序 IOPS

对于随机 4KB 读取（Cheetah）：

$$\text{IOPS}_{\text{random}} = \frac{1}{6 \times 10^{-3} \text{ s}} \approx 167 \text{ IOPS}$$

对于顺序 4KB 读取（Cheetah，忽略寻道和旋转）：

$$\text{IOPS}_{\text{seq}} = \frac{1}{30 \times 10^{-6} \text{ s}} \approx 33{,}333 \text{ IOPS}$$

**IOPS 差距**：$$\frac{\text{IOPS}_{\text{seq}}}{\text{IOPS}_{\text{random}}} \approx \frac{33{,}333}{167} \approx 200$$ 倍——与速率差距完全对应，因为每次操作传输相同大小的数据。

### 13.11.2 IOPS 的通用上界

给定磁盘的平均访问时间 $$T_{\text{access}}$$：

$$\text{IOPS}_{\text{max}} \leq \frac{1}{T_{\text{access}}}$$

等号当且仅当每次 I/O 操作只涉及一次寻道和一次旋转延迟（即随机小请求场景）。对于仅含传输时间的大块顺序传输：

$$\text{IOPS}_{\text{seq\_max}} = \frac{\text{峰值传输速率}}{\text{块大小}}$$

---

## 13.12 磁盘调度算法

由于 I/O 的高昂代价，OS 在历史上一直扮演着决定各 I/O 请求服务顺序的角色。磁盘调度器检查挂起的请求集合，选择下一个服务对象。与作业调度不同（作业长度通常未知），磁盘调度可以**精确估计**每个请求的耗时。

### 13.12.1 FIFO（先来先服务）

最简单的调度策略：按到达顺序服务。

$$T_{\text{avg}}^{\text{FIFO}} = \mathbb{E}[T_{\text{seek}}] + \mathbb{E}[T_{\text{rotation}}]$$

在随机负载下，FIFO 的期望寻道距离为全程的三分之一，期望旋转延迟为半圈。FIFO 公平但不智能——它完全忽略请求的位置信息。

**优点**：绝对公平，无饥饿。
**缺点**：性能低下。反例：请求流为扇区 7, 30, 8 时，FIFO 强制在磁道间来回跳跃。

### 13.12.2 SSTF（最短寻道时间优先）

**算法**：选择与当前磁头位置最近的磁道（在块地址空间中，即**最近块优先** NBF）。本质上是 SJF（最短作业优先）在磁盘领域的近似。

**示例**：磁头在内侧磁道，请求为扇区 21（中间磁道）和 2（外侧磁道）。SSTF 先服务 21（距离更近），再服务 2。

**SSTF 非最优性的形式化证明（反例法）**：

假设磁盘有 $$N = 100$$ 个磁道，当前磁头在磁道 50。请求队列为 $$\{30, 70\}$$。SSTF 选择磁道 30（距离 20），然后磁道 70（从 30，距离 40），总寻道距离 = $$20 + 40 = 60$$。最优调度（服务 70 再 30）：总寻道距离 = $$20 + 40 = 60$$。此例两者等价。

考虑请求队列 $$\{20, 80, 40\}$$，磁头在 50：
- SSTF：50→40（10），40→20（20），20→80（60），总寻道 = 90
- 最优：50→80（30），80→40（40），40→20（20），总寻道 = 90。此例仍等价。

考虑请求队列 $$\{15, 85, 50\}$$，磁头在 50：
- SSTF：50→50（0），50→15（35），15→85（70），总 = 105
- 最优：50→15（35），15→85（70），85→50（35），总 = 140。SSTF更优。

然而，SSTF 的非最优性体现在**局部贪婪可能导致全局次优**的场景。经典反例：磁头在 0，请求为 $$\{98, 183, 37, 122, 14, 124, 65, 67\}$$（C-SCAN教材中的例子）：
- SSTF：0→14（14），14→37（23），37→65（28），65→67（2），67→98（31），98→122（24），122→124（2），124→183（59），总 = 183
- 考虑替代：0→67→65→37→14→98→122→124→183，在某些磁道布局中可能更优

SSTF 的根本问题在于：**贪婪选择无法保证全局最优**——这是 NP-hard 的旅行商问题的经典结论在磁盘调度的体现。

**致命缺陷——饥饿**：如果在当前磁头位置附近持续有新请求到达，远距离磁道的请求将被无限期推迟。SSTF（单独的）不是可接受的通用解决方案。

### 13.12.3 SCAN（电梯算法）

**算法**：磁盘臂在磁盘上来回扫描，按经过磁道的顺序服务请求。一次完整的跨盘扫描称为一个 **sweep**。

**特性**：如果当前扫描方向上已有请求被服务过（该磁道已被越过），即使请求在该方向上，也只能等待下一个 sweep。

**SCAN 对中间磁道的偏向性分析**：纯双向 SCAN 自然偏向中间磁道——服务完最外侧磁道后反向，会再次经过中间磁道，而最内侧/最外侧磁道每两个 sweep 只被服务一次。

**最坏情况等待时间**：

设磁盘有 $$N$$ 个磁道，最坏情况下请求所在的磁道恰好在反方向的最远端且刚刚被越过，需要等待两个 sweep：

$$T_{\text{worst}}^{\text{SCAN}} = 2 \cdot (N-1) \cdot (T_{\text{seek\_per\_track}} + T_{\text{max\_rotation}})$$

此保证确保 **无饥饿**——不同于 SSTF。

**F-SCAN** 是 SCAN 的变体：当前 sweep 期间到达的新请求被冻结在单独的队列中，下一个 sweep 才服务。这防止了"刚越过就到达的近距离请求"被插队而导致远处请求饥饿。

### 13.12.4 C-SCAN（循环扫描）

**算法**：仅单向扫描（例如总是从外向内），到达最内侧磁道后立即回到最外侧磁道（该返回行程不服务任何请求），重新开始下一次扫描。

**动机**：消除 SCAN 对中间磁道的偏向性，使所有磁道的等待时间分布更均匀。

### 13.12.5 SPTF（最短定位时间优先）

SCAN 和 SSTF 的共同问题是**忽略旋转**。在现代磁盘中，寻道和旋转延迟大约相当，因此两者都不可忽略。

**SPTF**（Shortest Positioning Time First），也称 SATF（Shortest Access Time First），选择**定位时间**（$$T_{\text{seek}} + T_{\text{rotation}}$$）最短的请求。

**定位时间的完整计算**：

对于请求目标位于磁道 $$t_{\text{target}}$$、扇区角位置 $$\phi_{\text{target}}$$（归一化到 $$[0, 2\pi)$$），当前磁道为 $$t_{\text{curr}}$$，当前角位置为 $$\phi_{\text{curr}}$$：

$$T_{\text{positioning}} = T_{\text{seek}}(\vert t_{\text{target}} - t_{\text{curr}}\vert ) + T_{\text{rotational}}$$

其中：

$$T_{\text{rotational}} = \frac{\Delta\phi}{2\pi} \cdot R$$

$$\Delta\phi = (\phi_{\text{target}} - \phi_{\text{curr}} - \omega \cdot T_{\text{seek}}) \bmod 2\pi$$

这里 $$\omega = 2\pi / R$$ 为角速度，$$\omega \cdot T_{\text{seek}}$$ 为寻道期间盘片旋转的角度。这是 SPTF 与 SSTF 的本质区别——SPTF 考虑寻道与旋转的**联合效应**。

**示例**（图 37.8 的场景）：磁头在内侧磁道扇区 30 上方。两个候选请求：扇区 16（中间磁道，需短寻道但长旋转）和扇区 8（外侧磁道，需长寻道但短旋转）。SPTF 选择后者当且仅当：

$$T_{\text{seek}}(d_{\text{outer}}) + T_{\text{rotation\_outer}} < T_{\text{seek}}(d_{\text{middle}}) + T_{\text{rotation\_middle}}$$

在旋转延迟占主导的现代磁盘中，此条件经常成立。

**实现挑战**：SPTF 需要知道精确的磁道边界和当前角位置——这些信息通常只在磁盘**内部控制器**才可用。因此，现代系统中 OS 负责粗粒度调度（选择 16 个左右的最佳候选请求），磁盘内部控制器再做 SPTF 精调度。

### 13.12.6 I/O 合并

调度器的另一个重要任务：将相邻扇区请求合并为单个多扇区请求。例如请求流 33, 8, 34 → 合并为 8 和 [33,34] 两个请求。合并在 OS 层面减少了发往磁盘的请求数，降低了开销。

### 13.12.7 工作保留 vs. 非工作保留

- **工作保留调度**（Work-Conserving）：只要有挂起请求，磁盘永不休眠
- **非工作保留调度**（Non-Work-Conserving）：有时选择等待——可能更好的请求即将到达，等待以提升整体效率 [ID01]（**预测性磁盘调度** Anticipatory Scheduling）

权衡：等待多久？太短——没有收益；太长——增加延迟。

---

## 13.13 其他磁盘设计细节

### 13.13.1 磁道偏移（Track Skew）

当磁头从一条磁道移动到相邻磁道时，磁盘仍持续旋转。若没有偏移，切换到相邻磁道后目标扇区已经越过磁头，必须等待整整一圈。磁道偏移通过将相邻磁道的扇区编号旋转一定数量（偏移量），使顺序跨道读取时无需额外旋转。

**最优偏移量的推导**：设切换到相邻磁道所需的时间为 $$T_{\text{switch}}$$（包含寻道+稳定），盘片旋转周期为 $$R$$。切换期间盘片旋转过的扇区数为：

$$S_{\text{skew}} = \left\lceil \frac{T_{\text{switch}}}{R} \cdot S_{\text{per\_track}} \right\rceil$$

### 13.13.2 多区记录（Multi-Zoned）

外侧磁道的物理周长大于内侧，因此可容纳更多扇区。现代磁盘将表面划分为多个区（zone），每个区内的磁道具有相同扇区数，外区扇区数多于内区。这使得传输速率在外侧磁道更高。

### 13.13.3 磁盘缓存（Track Buffer）

现代磁盘配备约 8-32 MB 的缓存：
- **预读**（Read-ahead）：读取目标扇区时，同时将整个磁道读入缓存
- **写回缓存**（Write-back Caching）：写入数据到达缓存即报告完成（快速但存在数据丢失风险）
- **写穿缓存**（Write-through Caching）：数据实际写入盘面后才报告完成（安全但较慢）

写回缓存可能破坏文件系统的正确性保证（如日志写入顺序），因此现代系统通常使用 FUA（Force Unit Access）等命令来绕过缓存。

---

## 13.14 磁盘性能模型的总结方程

将以上分析汇总为统一的性能模型。

**访问时间**：

$$T_{\text{I/O}} = T_{\text{seek}}(d) + \frac{30}{\text{RPM}} + \frac{S_{\text{xfer}} \cdot B_{\text{sector}}}{B_{\text{peak}}}$$

其中 $$d$$ 为寻道距离，$$S_{\text{xfer}}$$ 为传输扇区数，$$B_{\text{sector}}$$ 为每扇区字节数（通常 512），$$B_{\text{peak}}$$ 为峰值传输速率（字节/秒）。

**随机 IOPS**：

$$\text{IOPS}_{\text{random}} = \frac{1}{T_{\text{seek}}^{\text{avg}} + \frac{30}{\text{RPM}} + \frac{S_{\text{xfer}} \cdot B_{\text{sector}}}{B_{\text{peak}}}}$$

**顺序吞吐量**：

$$\text{Throughput}_{\text{seq}} = \frac{S_{\text{xfer}} \cdot B_{\text{sector}}}{T_{\text{seek}}(1) + T_{\text{rotation}} + \frac{S_{\text{xfer}} \cdot B_{\text{sector}}}{B_{\text{peak}}}} \to B_{\text{peak}} \text{ 当 } S_{\text{xfer}} \text{ 大}$$

**随机/顺序差距**（对于大顺序传输）：

$$\frac{T_{\text{random}}}{T_{\text{seq}}} \approx \frac{T_{\text{seek}}^{\text{avg}} + T_{\text{rotation}}^{\text{avg}}}{T_{\text{transfer}}(S_{\text{xfer}})} \gg 100$$

---

## 13.15 总结

I/O 系统是操作系统中代码量最大的子系统（驱动代码占内核 70% 以上），但其核心原理清晰明了：

1. **设备和总线采用层级架构**——物理和成本驱动设计
2. **中断和 DMA** 是使 CPU 与慢速 I/O 设备重叠运行的关键发明
3. **设备驱动** 通过抽象隐藏设备差异，使文件系统无需感知底层硬件
4. **硬盘访问时间 = 寻道 + 旋转 + 传输**——前两者主导随机负载的性能
5. **顺序 I/O 比随机 I/O 快 100-300 倍**——这是所有存储系统设计的核心原则
6. **磁盘调度算法** 从简单的 FIFO 演进到考虑联合定位时间的 SPTF——在现代系统中 OS 与磁盘控制器共同参与调度
7. **物理现实不可逃避**：旋转延迟由 RPM 决定（物理限制），寻道时间由机械臂运动学决定——这些是 SSD 革命的根本动力

---

## 参考

- [A+11] Ahmad et al., "vIC: Interrupt Coalescing for Virtual Machine Storage Device IO", USENIX '11.
- [ADR03] Anderson, Dykes, Riedel, "More Than an Interface: SCSI vs. ATA", FAST '03.
- [C01] Chou et al., "An Empirical Study of Operating System Errors", SOSP '01.
- [CKR72] Coffman, Klimko, Ryan, "Analysis of Scanning Policies for Reducing Disk Seek Times", SIAM Journal of Computing, 1972.
- [H17] Hruska, "Intel Core i7-7700K review: Kaby Lake Debuts for Desktop", 2017.
- [ID01] Iyer, Druschel, "Anticipatory Scheduling: A Disk-scheduling Framework To Overcome Deceptive Idleness In Synchronous I/O", SOSP '01.
- [JW91] Jacobson, Wilkes, "Disk Scheduling Algorithms Based On Rotational Position", HP Technical Report, 1991.
- [MR96] Mogul, Ramakrishnan, "Eliminating Receive Livelock in an Interrupt-driven Kernel", USENIX '96.
- [RW92] Ruemmler, Wilkes, "An Introduction to Disk Drive Modeling", IEEE Computer, 1994.
- [S03] Swift, Bershad, Levy, "Improving the Reliability of Commodity Operating Systems", SOSP '03.
- [S08] Smotherman, "Interrupts", 2008.
- [SCO90] Seltzer, Chen, Ousterhout, "Disk Scheduling Revisited", USENIX '90.
- [SG04] Schlosser, Ganger, "MEMS-based storage devices and standard disk interfaces", FAST '04.
- [W+95] Wilson et al., "Dynamic Storage Allocation: A Survey and Critical Review", IWMM '95.

---

<!-- chapter-nav -->
<div style="display:flex; justify-content:space-between; align-items:center; padding:1em 0;">
  <div><a href="ch12_文件与目录.md">← 第12章 文件与目录</a></div>
  <div><a href="index.md">↑ 目录</a></div>
  <div><a href="ch14_文件系统实现.md">第14章 文件系统实现 →</a></div>
</div>
