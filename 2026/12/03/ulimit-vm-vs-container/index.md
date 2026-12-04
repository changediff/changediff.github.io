# 虚拟机的 ulimit 能超过宿主机，容器却不行？KVM / LXC / Docker 全实测

> 在一台 KVM 云主机上，用 KVM 虚机、LXC 特权/非特权容器、Docker 默认/特权容器五种环境，实测 RLIMIT_NOFILE、fs.nr_open 与 cgroup 的真实边界。

---

LLMS 索引： [llms.txt](/llms.txt)

---

待办里躺着一句话：「虚拟机的 ulimit 能否大于物理机配置」。直觉上的答案是「虚拟机可以、容器不行」，但这句话里的“上限”到底指哪个上限、对谁生效、需要什么权限，一直没被拆开过。本文在一台 10 vCPU / 8 GB 的 KVM 云主机上，用 **QEMU/KVM 虚机、LXC 特权容器、LXC 非特权容器、Docker 默认容器、Docker --privileged 容器** 五种环境逐条实测，把结论钉在命令输出上。

## 结论先行

| 环境 | 抬到 1M | 继续往上 / 改 sysctl | 真正的天花板 |
|---|---|---|---|
| 宿主 root | 可以 | 3,000,000,000 被拒（EPERM）；可改 sysctl | 全局 `fs.nr_open` = 2.1e9 |
| KVM 虚机 root（独立内核） | 可以 | 3,000,000 被本机 `fs.nr_open` 挡住；改小机自己的 sysctl 后可以，实开 20 万 fd | 虚机内核（默认 1 MiB）+ vCPU/内存 |
| LXC 特权（共享内核） | 可以 | 3,000,000,000 被拒；`/proc/sys` 只读 | 宿主 `fs.nr_open` + cgroup |
| LXC 非特权 | 不能 | — | 继承来的 rlimit + cgroup |
| Docker 默认 | 不能 | — | 继承来的 rlimit + cgroup |
| Docker `--privileged` | 可以 | 3,000,000,000 被拒；但**能改宿主**的 `fs.nr_open` | 宿主 `fs.nr_open` + cgroup |

一句话版本：**全虚拟化确实可以，因为它有独立内核，连 `fs.nr_open` 都是自己的一份；容器不行，因为 `fs.nr_open`、`fs.file-max`、`pid_max` 这些是全局内核参数，容器改了就是改宿主。** 但要补三个注脚：抬 hard limit 需要 `CAP_SYS_RESOURCE`（所以虚机里也得是 root）、特权容器可以抬到全局上限、以及特权容器真的能改全局 `fs.nr_open`（实测把宿主一起改了）。

## 先把“上限”拆开

`ulimit` 只是 `setrlimit(2)` 的壳，`RLIMIT_NOFILE` 的 hard 值在 `setrlimit` 时会被内核拿 `fs.nr_open` 再卡一道；而容器真正跑满时，先撞到的往往不是 rlimit，而是 cgroup。四层要分清：

| 层 | 参数 | 作用域 | 谁能改 |
|---|---|---|---|
| 进程 | `RLIMIT_NOFILE` soft/hard | 单个进程，可继承 | 本进程（抬 hard 需 `CAP_SYS_RESOURCE`） |
| 内核全局 | `fs.nr_open` / `fs.file-max` / `kernel.pid_max` | 整个内核（不随 namespace 隔离） | 有 `CAP_SYS_ADMIN` 且 `/proc/sys` 可写 |
| cgroup | `pids.max` / `memory.max` | 一个容器 | 运行时或编排层 |
| 用户 | `RLIMIT_NPROC` | 同一 real UID（**按线程计**） | 进程自身，但 `CAP_SYS_ADMIN` 会绕过 |

## 六个内核参数，各管一段

这些参数的定义分散在 `setrlimit(2)`、`proc_sys_fs(5)`、`proc_sys_kernel(5)` 和 cgroup v2 文档里。下面逐条抄官方原文，再翻译成"它到底数什么、默认多少、上限多少、撞上会怎样"。

### ① `RLIMIT_NOFILE`：一个进程能开几个 fd

> This specifies a value one greater than the maximum file descriptor number that can be opened by this process. Attempts (open(2), pipe(2), dup(2), etc.) to exceed this limit yield the error EMFILE.
>
> — `setrlimit(2)`

- **数的是什么**：这个进程自己的 fd 表。进程退出，计数就没了，别的进程完全不受影响。
- **默认值**：soft 1024 / hard 524288。这是**发行版和登录系统**给的（`login.defs`、systemd、sshd 各管一段），不是内核常量。
- **能抬多高**：soft 只能抬到 hard；hard 只能由有 `CAP_SYS_RESOURCE` 的进程抬，且抬不过 `fs.nr_open`。
- **撞上**：`EMFILE: Too many open files`。
- **硬件成本**：每个 fd 在内核里挂着一个 `struct file`（打开文件的描述），实测 AF_UNIX socket 约 2.4 KB、`/dev/null` 约 263 B。

### ② `fs.nr_open`：全机"nofile 能设多高"的闸门

> This file imposes a ceiling on the value to which the RLIMIT_NOFILE resource limit can be raised (see getrlimit(2)). This ceiling is enforced for both unprivileged and privileged process. The default value in this file is 1048576. (Before Linux 2.6.25, the ceiling for RLIMIT_NOFILE was hard-coded to the same value.)
>
> — `proc_sys_fs(5)`

- **数的是什么**：它不数对象，是一条**校验线**——`setrlimit(RLIMIT_NOFILE, x)` 里 x 的上界。
- **默认值**：1048576。注意这是**发行版的默认值**，Ubuntu 的 systemd 会把它顶到 2147483584。
- **上限**：x86_64 是 2147483584，来自 `min(INT_MAX, SIZE_MAX/sizeof(void *)) & -BITS_PER_LONG`（内核 `fs/file.c`）；32 位约 10.7 亿。
- **撞上**：设 `RLIMIT_NOFILE` 超过它 → `EPERM`；往 `nr_open` 本身写超过 21 亿 → `EINVAL`（实测）。
- **关键**：它是**全机变量，不随 namespace 隔离**，容器里读到的就是宿主的值。

### ③ `fs.file-max`：整机一共能有多少个打开文件

> This file defines a system-wide limit on the number of open files for all processes. System calls that fail when encountering this limit fail with the error ENFILE. ... If you get lots of error messages in the kernel log about running out of file handles ... (look for "VFS: file-max limit <number> reached"), try increasing this value.
>
> — `proc_sys_fs(5)`

> The value in file-max denotes the maximum number of file-handles that the Linux kernel will allocate.
>
> — kernel docs, `admin-guide/sysctl/fs`

- **数的是什么**：整机所有进程加起来、内核已经分配的打开文件描述总数——就是 `fs.file-nr` 的第一个数。
- **默认值**：内核初始化时**按内存算**，约 `MemTotal(kB)/10`，也就是"每 1 KB 内存换 1 个文件句柄"：7.6 GB → 760007，2 GB → 202153（实测与公式一致）。但 systemd 240 起会把它改写成 `LONG_MAX`，所以在现代发行版上这个默认值基本见不到。
- **上限**：`LONG_MAX`（percpu 计数器是 `long`）。
- **撞上**：`ENFILE`（注意不是 `EMFILE`），内核日志打 `VFS: file-max limit N reached`。
- **和 `nr_open` 的分工**：一个管单进程（`nr_open`），一个管整机总量（`file-max`），互不替代。

### ④ `fs.file-nr`：只读计数器

> This (read-only) file contains three numbers: the number of allocated file handles; the number of free file handles; and the maximum number of file handles (i.e., the same value as /proc/sys/fs/file-max). ... Since Linux 2.6, the kernel does deallocate freed file handles, and the "free file handles" value is always zero.
>
> — `proc_sys_fs(5)`

- 三个数：**已分配 / 空闲 / 上限**。第二个数在现代内核上恒为 0，不是异常。
- 用法：第一个数贴近第三个数，就该查是谁在漏 fd 了。
- 容器里看到的是同一份计数器（实测宿主 2068 / LXC 2075 / Docker 2214，随进程活动浮动）。

### ⑤ `RLIMIT_NPROC`：同一 real UID 的线程数

> This is a limit on the number of extant process (or, more precisely on Linux, threads) for the real user ID of the calling process. So long as the current number of processes belonging to this process's real user ID is greater than or equal to this limit, fork(2) fails with the error EAGAIN.
>
> The RLIMIT_NPROC limit is not enforced for processes that have either the CAP_SYS_ADMIN or the CAP_SYS_RESOURCE capability, or run with real user ID 0.
>
> — `setrlimit(2)`

- **数的是什么**：按 **real UID** 聚合的活线程数。不是"你的进程"，是"你这个 uid 名下所有进程的线程总和"。
- **默认值**：发行版决定（常见普通用户 10813 一类），内核没有统一常量。
- **撞上**：`fork()` 返回 `EAGAIN`。
- **最大的坑**：root、`CAP_SYS_ADMIN`、`CAP_SYS_RESOURCE` **完全不检查**。实验 5 里非 root 第 48 个线程失败、同参数 root 开 80 个照常，就是这个原因。
- **硬件成本**：每个线程 ≈ `task_struct`（约 1–2 KB）+ 内核栈（默认 16 KB 虚拟地址），所以这条参数本质在防线程把内存吃光，真正的整机兜底是 `threads-max`。

### ⑥ `kernel.threads-max`：整机线程总数

> This value controls the maximum number of threads that can be created using fork(). During initialization the kernel sets this value such that even if the maximum number of threads is created, the thread structures occupy only a part (1/8th) of the available RAM pages.
>
> The maximum value that can be written to threads-max is given by the constant FUTEX_TID_MASK (0x3fffffff). If a value outside of this range is written to threads-max an EINVAL error occurs.
>
> — kernel docs, `admin-guide/sysctl/kernel`

> The value written is checked against the available RAM pages. If the thread structures would occupy too much (more than 1/8th) of the available RAM pages, threads-max is reduced accordingly.
>
> — `proc_sys_kernel(5)`

- **默认值**：内核按"线程结构最多占 1/8 RAM"反推（实测 8 GB → 40063，2 GB → 15593）。
- **上限**：1073741823（`FUTEX_TID_MASK`），写超了 `EINVAL`（实测）。
- **撞上**：`fork()` 返回 `EAGAIN`。
- **写了也会被砍**：man 页明说，写入值还要按可用 RAM 再校验一次，超出 1/8 就自动调低。

### ⑦ `kernel.pid_max`：PID 编号空间

> This file specifies the value at which PIDs wrap around (i.e., the value in this file is one greater than the maximum PID). PIDs greater than this value are not allocated; thus, the value in this file also acts as a system-wide limit on the total number of processes and threads.
>
> — `proc_sys_kernel(5)`

- **默认值**：内核取 `max(32768, 1024×CPU)`；man 页写的 32768 是老默认。systemd 241 之后一律设成 4194304。
- **上限**：64 位是 2²² = 4194304（`PID_MAX_LIMIT`）；32 位最大 32768。
- **纠正一个常见说法**：它**确实是**系统级进程数上限（PID 不能重复），只是这个数字比 `threads-max`（4 万）和内存能撑的量都大两个数量级，现实中永远轮不到它先响。想"支持更多进程"去调 `pid_max`，是拧错了旋钮。

### ⑧ cgroup `pids.max` / `memory.max`：容器真正撞的墙

> `pids.max`: Hard limit of number of processes.
>
> `memory.max`: Memory usage hard limit. ... If a cgroup's memory usage reaches this limit and can't be reduced, the OOM killer is invoked in the cgroup.
>
> — kernel docs, `admin-guide/cgroup-v2`

- **默认值**：两个都是 `max`（不限制），必须显式设置。
- **数的是什么**：cgroup 子树内的任务数 / 被 charge 到该 cgroup 的内存页。
- **撞上**：`pids.max` → `fork` `EAGAIN`（实测 `--pids-limit 64` 时第 64 次失败）；`memory.max` → 进程被 OOM killer 杀掉（SIGKILL，退出码 137）。
- **与内核参数的区别**：这是"配额"，可以设得比内核总上限小得多。容器里先撞的一般就是这两个，而不是 `nr_open`。

### 一张表记住

| 参数 | 数的对象 | 作用域 | 默认 | 规则上限 | 错误 |
|---|---|---|---|---|---|
| `RLIMIT_NOFILE` | 本进程 fd | 进程 | 1024 / 524288 | 由 `fs.nr_open` 卡 | EMFILE |
| `fs.nr_open` | 不是计数，是校验线 | 全机 | 1048576 | 2147483584 | EPERM / EINVAL |
| `fs.file-max` | 整机 `struct file` | 全机 | 内存/10，systemd 改 LONG_MAX | LONG_MAX | ENFILE |
| `fs.file-nr` | 已用 / 空闲 / 上限 | 全机只读 | — | — | — |
| `RLIMIT_NPROC` | 同 real UID 的线程 | UID | 发行版定 | 无独立常数 | EAGAIN |
| `threads-max` | 整机线程 | 全机 | 按 1/8 RAM 反推 | 1073741823 | EAGAIN |
| `pid_max` | PID 编号空间 | 全机 | 32768 或 1024×CPU | 4194304 | 编号耗尽即回绕 |
| `pids.max` | cgroup 任务数 | cgroup | max | max | EAGAIN |
| `memory.max` | cgroup 内存 | cgroup | max | 物理内存 | OOM kill |

### 所谓"软硬件含义"，落在三种成本上

1. **fd 的成本**：每个打开的文件对应一个 `struct file`，还要挂 inode/dentry。实测 socket 约 2.4 KB/fd、`/dev/null` 约 263 B/fd——这是内存，不是磁盘。
2. **线程的成本**：`task_struct` 约 1–2 KB，加内核栈（默认 16 KB 虚拟地址，按需分页）。`threads-max` 用"1/8 RAM"给这笔开销兜底，`RLIMIT_NPROC` 则按 uid 限额。
3. **参数本身的成本**：零。`nr_open`、`file-max`、`pid_max` 都只是校验线或计数器，不预分配内存——所以"把上限调大"不会立刻吃掉内存，真正吃内存的是你随后打开的东西。

官方出处：`setrlimit(2)`、`proc_sys_fs(5)`、`proc_sys_kernel(5)`、`cgroups(7)`，以及内核文档 `admin-guide/sysctl/fs`、`admin-guide/sysctl/kernel`、`admin-guide/cgroup-v2`。

## 实验环境

- 宿主：10 vCPU / 8 GB，Ubuntu 26.04，内核 `7.0.0-44-generic`，Docker 29.10.1（cgroup v2），LXC 6.0.6。
- 虚机：QEMU 10.2.1 + KVM，Debian 13 cloud image，内核 `6.12.118+deb13-cloud-amd64`，2 vCPU / 2 GB，cloud-init 注入 SSH key。
- LXC：`lxc-create -t download -d debian -r trixie`，一份默认（特权），一份加 `lxc.idmap` 做非特权（容器内 uid 0 → 宿主 100000）。
- Docker：`python:3.13-slim`。

下面每张图都是 `tee` 下来的终端输出原样转录（不是屏幕拍照），命令与结果未做修饰。

## 实验 1：宿主基线

![宿主基线](01-host.png)

宿主 root 自己可以把 hard 抬到 1,000,000，因为 `fs.nr_open` 高达 2,147,483,584；抬到 3,000,000,000 就被拒绝——**这条拒绝线和 `ulimit` 无关，是内核在 `setrlimit` 里比对 `fs.nr_open`**。

注意这个 2147483584 不是内核常量：Debian 13 的默认值是 1,048,576（下一张图虚机里可以看到），这台 Ubuntu 被 systemd 抬过。所以「nofile 全局上限通常是 1048576」这句话是发行版默认值，不是通用事实。

## 实验 2：KVM 虚机——独立内核，连 `fs.nr_open` 都是自己的

![KVM 虚机](02-vm.png)

关键几步：

1. 普通用户 `lab` 抬 hard：`Operation not permitted`。**虚机不等于免死金牌，抬 hard 一样要 `CAP_SYS_RESOURCE`。**
2. `sudo` 抬到 1,000,000：成功，而此时宿主 shell 的 hard 只有 524,288——宿主 `limits.conf`、sshd 的 `MaxSessions`/`ulimit` 设置都不会跨过 hypervisor。
3. 想抬到 3,000,000：先撞上虚机**自己的** `fs.nr_open=1048576`，EPERM。
4. `sysctl -w fs.nr_open=4000000` 之后，3,000,000 成功；紧接着真的开了 200,000 个 fd（`RLIMIT_NOFILE` 显示 3,000,000），不是把数字改大而已。
5. 回到宿主看 `fs.nr_open`，仍然是 2,147,483,584——**双向独立**。

这就是全虚拟化的本质：客户机跑自己的内核，进程表、文件表、sysctl 都是独立的。资源上的约束只剩 hypervisor 给的 vCPU / 内存 / 磁盘，以及客户机自己的 `fs.nr_open`、`fs.file-max`、`pid_max`。

## 实验 3：LXC——同一个内核，特权与非特权差一个 `CAP_SYS_RESOURCE`

![LXC 特权与非特权](03-lxc.png)

同一台宿主上：

- **特权 LXC**：`uname -r` 与宿主一致；root 带着 `CAP_SYS_RESOURCE`，所以能把 nofile 从 524,288 抬到 1,000,000；抬到 3,000,000,000 时 EPERM（超过宿主 `fs.nr_open`）；`sysctl -w fs.nr_open` 直接 `permission denied`。
- **非特权 LXC**：容器内 `id -u` 是 0，但 uid 0 在宿主上映射成 100000，没有初始 user namespace 的 `CAP_SYS_RESOURCE`，所以 600,000 都抬不上去，`ulimit -Hu 100000` 同样 EPERM。

所以「容器不行」要分情况：**非特权容器不行；特权容器能抬，但抬不过宿主内核的全局上限，也改不了那个上限。**

## 实验 4：Docker——默认 EPERM，`--privileged` 能把宿主一起改

![Docker 能力与 cgroup](04-docker.png)

- 默认容器：`nofile (1024, 524288)`，抬到 600,000 → `ValueError: not allowed to raise maximum limit`（就是 EPERM）。Docker 默认 capability 集里没有 `CAP_SYS_RESOURCE`。
- `--privileged`：2,000,000,000 可以，3,000,000,000 不行——仍是 `fs.nr_open` 挡着。
- 最有意思的一步：`--privileged` 容器里 `echo 4000000 > /proc/sys/fs/nr_open` **成功了**，回到宿主 `cat /proc/sys/fs/nr_open` 也是 4000000。容器没有自己的内核，这条 sysctl 改的是宿主。普通容器做同样的事得到 `Read-only file system`。（测试后已还原成 2147483584。）

这一条比“能不能抬 ulimit”更值得记住：**特权容器约等于宿主 root**，它不需要“突破”什么隔离，因为本来就没有。

## 实验 5：真实触顶——EMFILE、EAGAIN、OOM，以及 nproc 的线程口径

![真实触顶与全局计数](05-limits.png)

- `--ulimit nofile=64`：打开第 62 个 fd 时 `EMFILE`。rlimit 是硬约束，不会“自动扩容”。
- `--ulimit nproc=48` **以非 root uid 运行**：第 48 个**线程**创建失败。`RLIMIT_NPROC` 数的是线程，不是进程。
- 同一个 `nproc=48` 换成 root：80 个线程照建不误。因为 `CAP_SYS_ADMIN` / `CAP_SYS_RESOURCE` 会绕过 `RLIMIT_NPROC` 检查——这也是为什么“在容器里给 root 设 nproc”通常是无效操作。
- `--pids-limit 64`：第 64 次 `fork` 返回 `EAGAIN`，`pids.current = 64 / 64`。**cgroup 的 `pids.max` 才是容器真正的进程上限。**
- `--memory 256m --memory-swap 256m`：写满 400 MB 直接被 OOM killer 杀掉，退出码 137。内存超限不是 EPERM，是 SIGKILL。
- 最后一行对比很直观：宿主、LXC、Docker 的 `fs.file-nr` 是同一个计数器（2068 / 2075 / 2214，随进程活动浮动），而虚机是独立的一份（640）。

## 真正的最大上限：内核定规则，硬件定跑多远

这是原问题里最有价值的一半。答案要拆成两个不同的"上限"：

![内核参数与硬上限](06-params.png)

### 1. 规则上限是内核里的常数，谁也改不动

| 参数 | 可写上限 | 怎么来的 |
|---|---|---|
| `fs.nr_open` | 2147483584（x86_64） | `min(INT_MAX, SIZE_MAX/sizeof(void *)) & -BITS_PER_LONG` |
| `kernel.threads-max` | 1073741823 | `FUTEX_TID_MASK`（0x3fffffff） |
| `kernel.pid_max` | 4194304 | `PID_MAX_LIMIT`（64 位、`CONFIG_BASE_SMALL=0`） |
| `fs.file-max` | `LONG_MAX` | percpu 计数器是 `long`，再大没有意义 |

实测把 `fs.nr_open` 写成 2147483585、把 `threads-max` 写成 1073741824，内核都直接 `EINVAL` 拒绝（截图里 E19 那段）。所以"能不能设成 10 亿个 fd"这类问题，答案在 `fs/file.c` 里，和你有多少内存无关。

顺带说明 2147483584 这个怪数字的来历：它不是 2 的整数次幂，而是 `INT_MAX` 向下按 64 对齐（x86_64 上 `-BITS_PER_LONG` 就是 `& -64`）。32 位内核上 `SIZE_MAX/sizeof(void *)` 更小，上限降到约 10.7 亿。

### 2. 默认值有一半是硬件算出来的

内核初始化时并不是随手写死这些值：

- `fs.file-max` ≈ `(总页数 - 预留) × (PAGE_SIZE/1024) / 10`，等价于"**每 1 KB 内存换 1 个文件句柄**"。7.6 GB 的宿主算出 760007，2 GB 的虚机算出 202153——和实测打印一致。
- `kernel.threads-max` 的设计目标是"即使线程开满，线程结构也只占 1/8 的 RAM"，所以它直接由物理页数推算：7.6 GB → 40063，2 GB → 15593。

这就是"上限取决于硬件"的那一半。但要注意，**默认值不等于实际值**：systemd 会把 `file-max` 改成 `LONG_MAX`、把 `pid_max` 改成 4194304，内核算出来的默认值当场作废（见截图 E20）。

### 3. 真正能跑多少，几乎总是内存先到

规则允许 21 亿个 fd，那只是"不禁止"，不代表"装得下"。每个打开的文件在内核里都有成本，2 GB 虚机里实测：

![每个 fd 的内核内存成本](07-fdmem.png)

| 打开的对象 | 数量 | Slab 增长 | 每个 fd |
|---|---|---|---|
| `/dev/null`（共享 inode） | 200000 | +50 MB | **263 B** |
| `socketpair`（AF_UNIX） | 50000 对 = 100000 fd | +234 MB | **2464 B** |

按这个单价推算：

- 8 GB 机器跑 socket 大约 **350 万个**，而 `fs.nr_open` 允许 **21 亿**——相差约 600 倍；
- 轻量的 `/dev/null` fd 能到 3000 万个，同样远低于 21 亿；
- 2 GB 虚机实际可用 1.75 GB，socket 上限约 **70 万个**，还不到 `nr_open` 的千分之一。

所以在真实机器上，先把人拦住的通常不是 `nr_open`，而是 OOM killer 或 cgroup 的 `memory.max`。CPU 也不是硬限制：fd 表查找是 O(1)，但每次 `open`/`accept` 都要进内核，几百万连接时先崩的是事件循环和内存带宽，不是 rlimit。

**一句话总结：规则上限由内核版本与架构决定（21 亿 fd / 10.7 亿线程 / 419 万 PID），可达上限由内存决定（8 GB 约 350 万 socket）。调参数只动前者，加内存才动后者。**

## 所以原命题哪里对，哪里要修正

**「全虚拟化可以」——对。** 补充两点：客户机里也得有 `CAP_SYS_RESOURCE`（通常是 root）才能抬 hard；客户机自己的 `fs.nr_open` 仍然是天花板，只是这个天花板归它自己管。

**「容器不行」——方向对，措辞要收紧。** 准确说法是三层约束叠加：

1. 进程从父进程继承 hard limit，没有 `CAP_SYS_RESOURCE` 就抬不动（Docker 默认、非特权 LXC 属于这类，直接 EPERM）；
2. 就算抬得动（特权容器），也抬不过内核全局的 `fs.nr_open`，而且改不了它；
3. 真正先撞上的往往是 cgroup：`pids.max` 给 EAGAIN，`memory.max` 给 OOM。

**「nofile 全局上限通常是 1048576」——是发行版默认值，不是内核常量。** Debian 13 是 1,048,576，这台 Ubuntu 宿主的 systemd 把它设成了 2,147,483,584，两者都合法。

## 内核版本与发行版要求

| 能力 | 起始版本 | 依据 |
|---|---|---|
| `fs.nr_open` 这个 sysctl | 2.6.25 | commit `9cfe015aa424`「get rid of NR_OPEN and introduce a sysctl_nr_open」 |
| `RLIMIT_NOFILE` 限制 `SCM_RIGHTS` 在途 fd | 4.5 | `setrlimit(2)`：since Linux 4.5, this limit also defines the maximum number of fds an unprivileged process may have "in flight" |
| cgroup pids 控制器（v1） | 4.3 | `CONFIG_CGROUP_PIDS`，见 `cgroups(7)` |
| cgroup v2 正式（pids / memory 可用） | 4.5 | 更早是 experimental，要挂 `-o __DEVEL__sane_behavior` |
| systemd 把 `file-max` 写成 `LONG_MAX`、`nr_open` 顶到上限 | 240 | 2018 年起，PID 1 的 `bump_file_max_and_nr_open()` |
| systemd 把 `pid_max` 设到上限 | 241+ | 现代发行版一律 4194304，内核默认是 1024×CPU（最小 32768） |
| Docker `--pids-limit` | 1.11+ | 依赖内核 cgroup pids（4.3+） |
| Docker 默认使用 cgroup v2 | 20.10+ | 更早的版本只支持 v1 |

**内核门槛其实很低。** `fs.nr_open` 的语义从 2.6.25 定下来就没有再变过；cgroup v2 从 4.5 起可用，pids 控制器 4.3 就有。也就是说，2.6.32 的老 CentOS 6 和 6.12 / 7.0 的新内核，跑的是同一套规则，只是默认值不同。

**真正让人困惑的是发行版，不是内核版本。** 同样是 systemd：Ubuntu 26.04（systemd 259）把 `fs.nr_open` 顶到 2147483584，Debian 13（systemd 257）停在 1048576；两边二进制里都能找到 bump 代码，Debian 上 `daemon-reexec` 也不会改。`fs.file-max` 则两家都是 `LONG_MAX`。所以"默认值是多少"这个问题，先看发行版打包，再看内核版本。

几个具体的版本坑：

- **2.6.25 之前没有 `fs.nr_open`**，进程的 fd 上限只受 `RLIMIT_NOFILE` 和一个编译期常量 `NR_OPEN` 约束；那些内核的 fdtable 扩容还出过乘法溢出问题（后来在 `copy_fdtable()` 里修掉）。老系统上讨论"ulimit 超过宿主"没有意义，因为根本没有这道全机闸门。
- **32 位内核**的 `nr_open` 上限只有约 10.7 亿（公式里的 `SIZE_MAX/sizeof(void *)` 变小了），迁移老 32 位服务时容易踩。
- **cgroup v1 与 v2 的 pids 语义一致**（都是 `pids.max`），但 v2 需要 runtime 正确启用控制器；Docker 20.10 之前不支持 cgroup v2，在纯 v2 的发行版上会退化成 v1 或者直接报错。
- **systemd 的自动抬高是"发行版行为"**：同一个 systemd 版本，编译选项不同结果就不同。要看实际值，别查文档，直接 `cat /proc/sys/fs/nr_open`。

## 落地核对清单

```bash
# 1. 进程实际生效的 rlimit（软/硬）
cat /proc/<PID>/limits | grep -E 'Max open files|Max processes'

# 2. 内核全局上限（容器里看到的就是宿主的值）
sysctl fs.nr_open fs.file-max kernel.pid_max

# 3. 系统级 fd 用量：已分配 / 未使用 / 上限
cat /proc/sys/fs/file-nr

# 4. cgroup v2：容器真实上限与当前值
cat /sys/fs/cgroup/pids.max /sys/fs/cgroup/pids.current
cat /sys/fs/cgroup/memory.max

# 5. 判断自己在哪种环境里
uname -r                      # 与宿主相同 → 共享内核
cat /proc/self/cgroup
grep CapEff /proc/self/status # 有没有 CAP_SYS_RESOURCE(bit 24)
```

几条实践经验：

- 容器要高并发文件句柄，别在容器里 `ulimit`，在**启动时**给：`docker run --ulimit nofile=65536:65536`，compose 用 `ulimits:`，k8s 走运行时/kubelet 配置。
- 容器要更多进程，调 `--pids-limit`，不是 `ulimit -u`；给 root 设 `nproc` 基本没用。
- 需要“自己的内核、自己的 sysctl、自己的 `fs.nr_open`”，只有虚机这条路；容器给不了，`--privileged` 给的是“宿主 root”，不是隔离。
- 别在生产上 `--privileged`。这次实验里它一条 `echo` 就改掉了宿主的 `fs.nr_open`，没有任何提示。

## 附录：实验脚本

虚机侧（Debian 13 cloud image，cloud-init 注入 SSH key）：

```bash
qemu-system-x86_64 -enable-kvm -cpu host -smp 2 -m 2048 \
  -display none -serial file:serial.log \
  -drive file=vm01.qcow2,if=virtio,format=qcow2 \
  -drive file=seed.iso,if=virtio,format=raw,readonly=on \
  -netdev user,id=n0,hostfwd=tcp:127.0.0.1:2222-:22 \
  -device virtio-net-pci,netdev=n0 -daemonize -pidfile vm01.pid
```

LXC：

```bash
lxc-create -n lab-unpriv -t download -- -d debian -r trixie -a amd64
lxc-start  -n lab-unpriv -d
lxc-attach -n lab-unpriv -- bash -c 'ulimit -Hn 1000000 && ulimit -Hn'

# 非特权：加 idmap 并 chown rootfs
# lxc.idmap = u 0 100000 65536
# lxc.idmap = g 0 100000 65536
```

cgroup 触顶：

```bash
echo 40 > /sys/fs/cgroup/lxc.payload.lab-unpriv/pids.max
docker run --rm --pids-limit 64 python:3.13-slim python3 -c '<fork 循环>'
docker run --rm --memory 256m --memory-swap 256m python:3.13-slim python3 -c '<写满 400MB>'
```

一句提醒：`--memory` 单独给时，Docker 在 cgroup v1 语义下会把 swap 也算进去（总可用约 2×），这次必须同时 `--memory-swap` 才是真正的 256 MB 硬顶——第一轮实验我漏了这一点，400 MB 分配“成功”了，第二轮补上才拿到 137。

<style>
.td-content table { overflow-wrap: normal; }
.td-content table th, .td-content table td { overflow-wrap: normal; word-break: normal; }
.td-content table th { white-space: nowrap; }
</style>
