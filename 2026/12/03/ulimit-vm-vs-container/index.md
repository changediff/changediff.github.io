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

## 所以原命题哪里对，哪里要修正

**「全虚拟化可以」——对。** 补充两点：客户机里也得有 `CAP_SYS_RESOURCE`（通常是 root）才能抬 hard；客户机自己的 `fs.nr_open` 仍然是天花板，只是这个天花板归它自己管。

**「容器不行」——方向对，措辞要收紧。** 准确说法是三层约束叠加：

1. 进程从父进程继承 hard limit，没有 `CAP_SYS_RESOURCE` 就抬不动（Docker 默认、非特权 LXC 属于这类，直接 EPERM）；
2. 就算抬得动（特权容器），也抬不过内核全局的 `fs.nr_open`，而且改不了它；
3. 真正先撞上的往往是 cgroup：`pids.max` 给 EAGAIN，`memory.max` 给 OOM。

**「nofile 全局上限通常是 1048576」——是发行版默认值，不是内核常量。** Debian 13 是 1,048,576，这台 Ubuntu 宿主的 systemd 把它设成了 2,147,483,584，两者都合法。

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
