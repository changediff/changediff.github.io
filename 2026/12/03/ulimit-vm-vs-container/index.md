# 虚拟机的 ulimit 能超过宿主机，容器却不行？KVM / LXC / Docker 全实测

> 在一台 KVM 云主机上，用 KVM 虚机、LXC 特权/非特权容器、Docker 默认/特权容器五种环境，实测 RLIMIT_NOFILE、fs.nr_open 与 cgroup 的真实边界。

---

LLMS 索引： [llms.txt](/llms.txt)

---

待办里躺着一句话：「虚拟机的 ulimit 能否大于物理机配置」。直觉上的答案是「虚拟机可以、容器不行」，但这句话里的“上限”到底指哪个上限、对谁生效、需要什么权限，一直没被拆开过。本文在一台 10 vCPU / 8 GB 的 KVM 云主机上，用 **QEMU/KVM 虚机、LXC 特权容器、LXC 非特权容器、Docker 默认容器、Docker --privileged 容器** 五种环境逐条实测，把结论钉在命令输出上。

## 结论先行

| 环境 | 抬到 100 万 | 继续往上 / 改 sysctl | 真正的天花板 |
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

上面是概念分层，具体落到参数上，一共就这几个：

| 参数 | 作用域 | 默认值 | 撞上时发生什么 |
|---|---|---|---|
| `RLIMIT_NOFILE`（`ulimit -n`，分 soft / hard） | 单个进程，可继承 | 登录会话常见 1024 / 524288 | `EMFILE: Too many open files` |
| `fs.nr_open` | 全机内核，**不随 namespace 隔离** | 1048576；可写上限 x86_64 = 2147483584 | `setrlimit` 返回 `EPERM` |
| `fs.file-max` | 全机内核 | 内核按内存算（约 `MemTotal(kB)/10`）；systemd 启动时写 `LONG_MAX` | `ENFILE`，内核日志 `VFS: file-max limit reached` |
| `fs.file-nr` | 只读计数器：已分配 / 未使用 / 上限 | — | 用来看"离整机上限还有多远" |
| `RLIMIT_NPROC`（`ulimit -u`） | 同一 real UID，**按线程计** | 视发行版 | `fork` 返回 `EAGAIN`；root 与 `CAP_SYS_ADMIN`/`CAP_SYS_RESOURCE` 不检查 |
| `kernel.threads-max` | 全机内核 | 启动时按 RAM 的 1/8 推算 | `fork` 返回 `EAGAIN` |
| `kernel.pid_max` | 全机内核 | 1024×CPU（最小 32768）；systemd 241 后设为 4194304 | **不限制进程数**，只决定 PID 何时回绕 |
| cgroup `pids.max` / `memory.max` | 单个 cgroup | 无 | `fork` 返回 `EAGAIN`；内存超限被 OOM kill（退出码 137） |

几条容易混淆的关系：

**谁卡谁。** `ulimit -Sn` 是实际生效的软限，`ulimit -Hn` 是软限能抬到的顶，而 hard 的顶是 `fs.nr_open`。三层是"小于等于"的关系，任何一层更小就先撞到那一层。

**两个"全机"参数不隔离。** `fs.nr_open` 和 `fs.file-max` 在内核里是全局变量，不是 per-netns、per-cgroup 的：容器里读到的就是宿主的值；而写它（如果写得动）改的也是宿主。这是"容器逃不出宿主内核"的根本原因，和 cgroup 无关。

**`file-max` 与 `nr_open` 分工不同。** `nr_open` 管单个进程能有多少 fd，`file-max` 管整机 `struct file` 总数（超了是 `ENFILE`）。现代 systemd 直接把 `file-max` 推到 `LONG_MAX`，等于关掉这道闸门，只留 `nr_open` 这一道。

**`pid_max` 不是进程数上限。** 它只决定 PID 用满一圈后从哪儿重新开始。把 `pid_max` 当"最多能开多少进程"是很常见的误读——进程/线程数由 `threads-max`、`RLIMIT_NPROC` 和 cgroup `pids.max` 管。

**`nproc` 对 root 无效。** man 7 写得很直白：`RLIMIT_NPROC` 对拥有 `CAP_SYS_ADMIN` 或 `CAP_SYS_RESOURCE`、或 real UID 为 0 的进程不生效。这就是实验 5 里 root 设 48 却能开 80 个线程的原因，也是"在容器里给 root 配 `ulimit -u`"基本无意义的依据。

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

- 8 GB 机器跑 socket 大约 **350 万个**，而 `fs.nr_open` 允许 **21 亿**——差三个数量级；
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
| `fs.nr_open` 这个 sysctl | Linux 2.6.25 | commit `9cfe015aa424`「get rid of NR_OPEN and introduce a sysctl_nr_open」，更早的内核只有固定的 `NR_OPEN` |
| `RLIMIT_NOFILE` 同时限制 `SCM_RIGHTS` 在途 fd | Linux 4.5 | `setrlimit(2)`：since Linux 4.5, this limit also defines the maximum number of file descriptors an unprivileged process may have "in flight" |
| cgroup pids 控制器（v1） | Linux 4.3 | `CONFIG_CGROUP_PIDS`，见 `cgroups(7)` |
| cgroup v2 正式（pids / memory 可用） | Linux 4.5 | 4.5 之前是 experimental，要挂 `-o __DEVEL__sane_behavior` |
| systemd 把 `fs.file-max` 写成 `LONG_MAX`，并把 `fs.nr_open` 顶到内核上限 | systemd 240（2018） | PID 1 的 `bump_file_max_and_nr_open()` |
| systemd 把 `pid_max` 设到上限 | systemd 241 之后 | 所以现代发行版都是 4194304，而内核默认是 1024×CPU（最小 32768） |
| Docker `--pids-limit` | Docker 1.11 + 内核 4.3 | 依赖 cgroup pids 控制器 |
| Docker 默认使用 cgroup v2 | Docker 20.10+ | 更早的版本只支持 v1 |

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
