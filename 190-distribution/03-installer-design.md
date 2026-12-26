Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）安装器设计
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）系统安装器工程设计文档，覆盖安装模式、分区方案、引导加载器配置、kickstart 自动化、ISO/QCOW2 镜像构建、介质写入、cloud-init 云定制、安装测试与错误处理\
> **文档版本**：v1.0.5\
> **最后更新**： 2026-12-10\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0

---

## 1. 概述

### 1.1 设计目标

agent-linux（AirymaxOS）作为智能体操作系统发行版，其安装器是用户首次接触产品的入口。本文档定义安装器工程设计，聚焦以下目标：

1. **双剖面无人值守安装**：0.0.5 实装最小安装（Minimal）与工作站安装（Workstation）两个 kickstart 剖面；三模式（Minimal / Full / Expert）是 1.0.x 目标，**规划态（0.0.5 未实装）**
2. **多场景覆盖**：0.0.5 实装裸机安装（ISO 与 U 盘）；QCOW2、Docker、cloud-init 云镜像与 PXE 网络安装属规划态（cloud-init 配置模板见 §8，未进入安装器）
3. **kickstart 自动化 100%**：两个剖面均由 kickstart 无人值守完成，开机参数与串口日志由构建脚本注入
4. **分区**：0.0.5 由 `distro/kickstart/disk-select.sh` 选一块内置盘，按 GPT 逐项 `--ondisk` 生成 ESP、`/boot`、swap、`/` 与独立 `/data`（§3.6），`/data` 可独立扩容；Btrfs 子卷、LVM、RAID、PMEM 持久化区域与 CXL 内存区域均为**规划态（0.0.5 未实装）**
5. **引导加载器**：0.0.5 使用底座 openEuler 的 shim/GRUB 签名链并做 ESP 品牌化（§4.6）；自建 Secure Boot 密钥、内核签名与 TPM 2.0 度量均为**规划态（0.0.5 未实装）**

### 1.2 基线约束

本设计严格遵循 Linux 6.6 内核基线，并执行以下硬约束：

| 约束项 | 取值 | 说明 |
|--------|------|------|
| 安装器框架 | Anaconda（openEuler 24.03 LTS-SP3 底座） | text 模式，无定制安装器二进制 |
| 文件系统 | ext4（0.0.5 实装）/ Btrfs、XFS（规划态） | 0.0.5 的 `/boot`、`/`、`/data` 均为 ext4 |
| 引导加载器 | GRUB 2.06+ + 底座 shim | 沿用 openEuler 签名链；自建签名属规划态 |
| 内核版本 | Linux 6.6 | agent-linux 1.0.1 锁定基线 |
| 字符串安全 | `strscpy` | 安装器相关代码（含构建与脚本）字符串操作必须安全（OS-BAN-004） |

### 1.3 术语规范

本文档严格遵循术语规范：agentrt（用户态运行时）= 微核心（micro-core）；agent-linux（OS 发行版）= 微内核（micro-kernel）。安装器设计独立于 agentrt（[IND] 完全独立层），不与 agentrt 共享安装器代码。文中不使用 主流 Linux 发行版/主流 Linux 发行版 字样，安装器实践对照一律表述为"主流 Linux 发行版"。

### 1.4 安装场景矩阵

| 场景 | 介质 | 自动化方式 | 适用 | 优先级 |
|------|------|------------|------|--------|
| 裸机安装 | ISO / U 盘 | kickstart | 物理机 | P0（实装） |
| 虚拟机部署 | QCOW2 | cloud-init | KVM / VMware | P0（**规划态**） |
| 容器化部署 | Docker 镜像 | Dockerfile | K8s / Podman | P0（**规划态**） |
| 云镜像部署 | raw 镜像 | cloud-init | AWS / 阿里云 | P1（**规划态**） |
| PXE 网络安装 | PXE + kickstart | 大规模部署 | 数据中心 | P1（**规划态**） |

0.0.5 只有第一行有实现依据：`distro/scripts/build-iso.sh` 产出可引导 ISO，`distro/scripts/install-test.sh` 以空 qcow2 从该 ISO 冷启动做验收。QCOW2 构建脚本、容器镜像与 PXE 配置在源码树中均不存在。

### 1.5 安装器组件

0.0.5 没有 `/usr/lib/airymaxos/installer/` 目录，也没有定制安装器二进制；安装器就是 openEuler 官方 ISO 里的 Anaconda，产品差异全部由配方与构建期注入表达。源码树中的安装器组件：

```text
distro/
├── scripts/build-iso.sh          # 以 openEuler ISO 为底座注入 kickstart 与控制台参数
├── scripts/install-test.sh       # 双固件、跨架构无人值守安装验收
├── kickstart/airymaxos-minimal.ks    # 最小剖面配方
├── kickstart/airymaxos-workstation.ks # 工作站剖面配方
├── kickstart/disk-select.sh      # 选盘、布局生成与选盘记录（唯一实现）
├── kickstart/install-lib.sh      # 安装段公共函数与串口标记
├── kickstart/onerror-dump.sh     # 安装失败取证：串口与本地控制台双落点（双剖面嵌入）
├── kickstart/rtc-sync.sh         # 装机末段 RTC 写入
├── tools/ks_embed.py             # 把共享脚本展开进 kickstart 脚本段
├── tools/ks_spec.py              # 构建期姿态到安装期配方的投影
├── tools/isohybrid_sync.py       # El Torito / MBR / GPT 三元一致性检查
├── boot/grub_args.sh             # 控制台集合、菜单停留与 grub.cfg 重建
├── boot/efi_brand.sh             # ESP 品牌目录与 NVRAM 引导项
├── comps/airymaxos-comps.xml     # 包组与环境定义
└── presets/boot-set              # 开机即启的单元清单（与升级路径共用）
```

`/usr/lib/airymaxos/` 下随包落盘的是运行期资产（`boot/grub_args.sh`、`boot/efi_brand.sh`、`scripts/boot_set.sh`、`scripts/firstboot.sh` 等），不是安装器程序。

---

## 2. 安装模式与剖面

### 2.1 模式概览

0.0.5 实装两个 kickstart 剖面，不是三种交互模式：

| 剖面 | 配方 | 用途 | 桌面 |
|------|------|------|------|
| **最小安装（Minimal）** | `distro/kickstart/airymaxos-minimal.ks` | 可引导、可远程接管、可时间同步的基线 | 无 |
| **工作站安装（Workstation）** | `distro/kickstart/airymaxos-workstation.ks` | UKUI 桌面与开发工作站 | UKUI 3.1 组件代 |

三模式中的「完整安装（Full）」与「自定义安装（Expert）」**规划态（0.0.5 未实装）**：源码树没有 `airymaxos-full.ks`，也没有交互式模式选择逻辑。0.0.5 实际做法是由构建方选择上述两份配方之一，经 `distro/tools/ks_spec.py install` 投影后交给 `build-iso.sh` 注入。

### 2.2 最小安装包列表

最小剖面以 `%packages --nocore` 关闭 Anaconda 隐式追加的 `@core`，实际清单如下（`airymaxos-minimal.ks`）：

```
@airymax-core                 # 基础用户空间：sshd、NetworkManager、chrony、引导器与磁盘工具
airymaxos-kernel              # 本产品内核，显式点名，绝不落到上游 kernel
airymaxos-firmware            # 固件闭包，与内核 ABI 同源
airymaxos-release             # system-release 与 /etc/os-release 的唯一提供者
airymaxos-system              # 编排单元、airy-disk、boot_set.sh、firstboot.sh
glibc-langpack-en
glibc-langpack-zh

-kernel                       # 排除上游同名包
-kernel-tools
-openEuler-release
-openEuler-latest-release
```

最小剖面不含 UKUI、lightdm、输入法与桌面组；桌面能力由工作站配方或首启 bootstrap 叠加。

### 2.3 工作站安装包列表（实装）

> **口径（2026-12-10）**：0.0.5 镜像只有 `airymax-core`、`airymax-desktop-core`、
> `airymax-desktop`、`airymax-desktop-extras`、`airymax-workstation` 五个 comps
> id（见 `distro/comps/airymaxos-comps.xml`，最后一个为 environment）。
> `airymaxos-cognition`／`memory`／`cloudnative`／`tests-linux`／`docs`／`sdk-*`
> 尚未打包（`distro/specs/` 仅有 release／system／firmware／kernel 四类），
> 属后续版本目标；0.0.5 不提供名为「完整安装」的第三种交互模式，工作站剖面
> 就是桌面交付形态。

工作站剖面在 `@airymax-core` 之外实际选择（`airymaxos-workstation.ks` 的 `%packages --nocore`）：

```
@airymax-core                 # 基础用户空间
@^airymax-workstation         # 工作站环境（环境语法用 @^）
airymaxos-kernel
airymaxos-firmware
airymaxos-kernel-devel        # /usr/src/kernels/<release>，供 dkms 与外部模块编译
airymaxos-system
alsa-utils                    # 语音采集（asr-gateway 经 arecord 落 WAV）
plymouth                      # 装机落盘但不参与启动（plymouth.enable=0）
elfutils                      # systemd-coredump 栈解析
glibc-langpack-en / -zh / -ja / -ko
-kylin-ai*                    # 桌面自带 AI 控制面一律排除
-kernel / -kernel-tools / -openEuler-release / -openEuler-latest-release
```

★ 规划态（0.0.5 未实装）：`airymaxos-cognition`、`airymaxos-memory`、`airymaxos-cloudnative`、`airymaxos-tests-linux`、`airymaxos-docs`、`airymaxos-sdk-*`。源码树没有对应 spec，`%packages` 也不引用它们。

---

## 3. 分区方案

> **口径（2026-12-10）**：0.0.5 实际只有一套分区实现，即
> `distro/kickstart/disk-select.sh` 生成的 GPT 显式分区（§3.6）。本节 §3.1~§3.5
> 是 1.0.x 的目标形态，全部为**规划态（0.0.5 未实装）**；源码树没有 Btrfs、LVM、
> RAID、PMEM 或 CXL 的安装期代码。示例中的 `/dev/sdaN` 只是示意，实装布局按现场
> 盘名逐项 `--ondisk` 生成。

### 3.1 默认分区方案（Btrfs 子卷，**规划态（0.0.5 未实装）**）

目标形态采用 Btrfs 子卷方案，支持快照回滚。0.0.5 实际做法是 §3.6 的 ext4 布局：

| 分区 | 挂载点 | 文件系统 | 大小 | 说明 |
|------|--------|----------|------|------|
| `/dev/sda1` | `/boot/efi` | FAT32 | 200MB | EFI 系统分区（UEFI） |
| `/dev/sda2` | `/boot` | XFS | 1GB | 内核与 initramfs |
| `/dev/sda3` | `/` | Btrfs | 剩余空间 | 根分区（含子卷） |

### 3.2 Btrfs 子卷布局（**规划态（0.0.5 未实装）**）

0.0.5 的 kickstart 没有 `btrfs` 指令，两个剖面都不创建子卷。目标形态如下：

```
/dev/sda3 (Btrfs)
├── @                          # 根子卷 → /
│   ├── usr/
│   ├── etc/
│   ├── var/
│   └── ...
├── @home                      # 用户家目录 → /home
├── @var                       # 可变数据 → /var
├── @opt                       # 第三方软件 → /opt
├── @srv                       # 服务数据 → /srv
├── @tmp                       # 临时文件 → /tmp
└── @snapshots                 # 快照 → /.snapshots
    ├── pre-install/            # 安装前快照
    └── post-install/           # 安装后快照
```

### 3.3 服务器分区方案（LVM + PMEM，**规划态（0.0.5 未实装）**）

服务器场景的目标形态是 LVM，便于动态调整分区大小并预留 PMEM 持久化区域。
0.0.5 没有 `volgroup`/`logvol` 指令，也没有 `pv.` 分区；单盘与双盘都按 §3.6
直接切分 ext4 分区。

| 逻辑卷 | 挂载点 | 文件系统 | 大小 |
|--------|--------|----------|------|
| `lv_root` | `/` | XFS | 100GB |
| `lv_home` | `/home` | XFS | 50GB |
| `lv_var` | `/var` | XFS | 200GB |
| `lv_var_lib_agentrt` | `/var/lib/agentrt` | Btrfs | 剩余空间 |
| `lv_swap` | swap | swap | 16GB |
| `lv_log` | `/var/log` | XFS | 20GB |
| `lv_tmp` | `/tmp` | XFS | 20GB |

### 3.4 PMEM 持久化分区（**规划态（0.0.5 未实装）**）

目标形态：系统配有 PMEM 设备时，MemoryRovol L1 原始卷独占一个 fsdax 命名空间，
以 XFS DAX 挂载到 `/var/lib/agentrt/memory_rovol/L1_raw`。

0.0.5 的实际形态：

- 安装器不检测、不创建、不挂载 PMEM 命名空间，kickstart 与共享脚本中都没有
  `ndctl`、`cxl` 或 `/dev/pmem*` 调用，也不向 `/etc/fstab` 写入 PMEM 条目；
- 运行期健康检查 `system/scripts/health_check.sh` 会在 `/dev/pmem0` 存在时检查
  `memoryrovol/pmem` 挂载，无设备则跳过；这是运行期探测，不是安装期配置。

### 3.5 大页（hugepage）分区配置（**规划态（0.0.5 未实装）**）

目标形态：安装期写入 `vm.nr_hugepages` 与 `hugetlbfs` 挂载。0.0.5 的
`%post` 不写 sysctl 大页参数、不写 hugetlbfs 条目，也不修改
`transparent_hugepage/enabled`。

### 3.6 0.0.5 交付布局（系统分区与数据分区分离）

> **交付态（2026-12-10）**：0.0.5 沿用 0.0.4 的选盘与分区实现。选盘与布局由
> `distro/kickstart/disk-select.sh` 单独定义，构建期以
> `# %airy-embed: disk-select.sh` 内嵌进 kickstart 的 `%pre` 与 `%post`，
> 源码区没有第二份手抄规则。§3.1~§3.5 仍是 1.0.x 的目标形态（Btrfs 子卷 /
> LVM / PMEM），0.0.5 不交付它们。

判据 DISK-01（《0.0.4 极境OS任务方案》§6.3 M-36）：装机后 `lsblk` 至少两个
独立分区，`/` 与 `/data` 各自挂载且 `findmnt` 可分别取证；`/data` 可独立扩容，
系统分区 UUID 与 `fsck` 结果不变；裸盘、多盘、双系统三种拓扑走同一条代码
路径；无盘符、机型或品牌硬编码。

#### 3.6.1 选盘

| 步骤 | 规则 | 实现 |
|------|------|------|
| 排除安装介质 | 由介质挂载点反查整盘，不进入候选 | `airy_medium` |
| 候选 | `TYPE=disk`、`RM=0`、`TRAN≠usb`、容量非零，按容量降序 | `airy_scan` |
| 系统盘 | 第一块未被占用的候选；全部被占用时退回容量最大者 | `airy_pick` |
| 数据盘 | 第一块既非系统盘、又未被占用的候选；没有则同盘切分 | `airy_data` |
| 容量下限 | 系统盘小于 32 GiB 时在分区之前中止安装 | `airy_pre` |

介质排除先以 `findmnt -no SOURCE` 取挂载源，再用 `lsblk -dno PKNAME` 求整盘：
BMC 虚拟光驱与内置盘上的 ISO 都表现为 `RM=0`，不排除会把安装源自己格式化。

"被占用"指该整盘自身或任一子分区的 `FSTYPE` 非空、存在分区号、或已挂载
（`airy_busy`）。双系统现场那块更大的盘往往已有 Windows，按容量直接选会清掉
既有系统，故空盘优先；全部盘都被占用时退回容量最大者，重装本系统的现场
因此仍然可用。

#### 3.6.2 布局

磁盘标签固定 GPT，两条固件腿使用同一份布局；`initlabel` 的默认标签随固件与
容量漂移，布局一旦随环境变化，两条腿就不再是同一种装机。

单盘（系统盘与数据分区同一块盘）：

| 分区 | 文件系统 | 大小 | 说明 |
|------|----------|------|------|
| `/boot/efi` | efi | 600 MiB | EFI 系统分区 |
| `/boot` | ext4 | 1024 MiB | 内核与 initramfs |
| swap | swap | 8192 MiB | `AIRY_SWAP_MIB` |
| `/` | ext4 | 定容 `airy_root_mib` | 系统分区 |
| `/data` | ext4 | 10240 MiB `--grow` | 数据分区 |

双盘（系统盘之外还有一块未被占用的内置盘）：

| 盘 | 分区 | 文件系统 | 大小 |
|----|------|----------|------|
| 系统盘 | `/boot/efi`、`/boot`、swap | efi / ext4 / swap | 600/1024/8192 MiB |
| 系统盘 | `/` | ext4 | `--size=1 --grow` |
| 数据盘 | `/data` | ext4 | `--size=1 --grow` |

- BIOS 腿在系统盘最前额外生成 1 MiB `biosboot`（`ef02`）：GPT 没有 MBR 之后
  那段空隙可放 `grub2-pc` 的 `core.img`，缺它时 anaconda 判存储配置无效并退回
  交互式主菜单，无头安装只能空耗整轮超时。UEFI 从 ESP 引导，多一个 biosboot
  是无用分区，故只在 BIOS 腿生成。
- 每条 `part` 都带 `--ondisk`，并以 `ignoredisk --only-use` 收敛作用域；不用
  `autopart`——它的引导设备选取会跨盘寻找既有 ESP、`/boot` 与 swap，
  `ignoredisk --only-use` 约束不到这条路径。
- `clearpart --all --initlabel --disklabel=gpt --drives=...` 只清作用域内的盘。

同盘切分时系统分区的定容公式（单位 MiB）：

```text
avail = 盘字节 / 1 MiB − AIRY_SWAP_MIB − 1625
half  = avail / 2
lo    = 20480            # AIRY_ROOT_MIB
hi    = avail − 10240    # AIRY_DATA_MIB
root  = half 夹逼到 [lo, hi]；hi < lo 时 root = half
```

1625 MiB 是 biosboot 1 + ESP 600 + `/boot` 1024 的定值余量。折半让系统与数据
两侧都不至于太窄；小盘上夹逼区间为空时退回折半，让 `/data` 仍拿得到可用空间，
而不是把余量全部塞进系统分区。

DISK-01 判据② 的依据：`/data` 独立挂载且位于系统分区之后，扩容只改数据分区
尾端，不移动系统分区起止扇区，系统分区 UUID 与 `fsck` 结果因此保持不变。

#### 3.6.3 选盘记录与装成后取证

| 阶段 | 动作 | 结论落点 |
|------|------|----------|
| `%pre` | 选盘、生成分区片段、写选盘记录 | 串口 `AIRYMAX-DISK-*` |
| `%post --nochroot` | `airy_keep` 复制记录进目标根 | 串口 `KEEP-*` |
| `%post` | `airy-disk persist` 判定 fstab | 串口 `DISK-OK` / `-DIAG` |

- `%pre` 成功打印 `AIRYMAX-DISK-OK` 及系统盘名、容量、总线、布局、固件、
  数据盘六个字段；无内置盘与容量不足时打印 `AIRYMAX-DISK-FAIL`，原因分别为
  `reason=no-internal-disk` 与 `reason=too-small`，都在分区之前终止安装。
- `%post --nochroot` 成功打印 `AIRYMAX-DISK-KEEP-OK` 与目标根内路径
  `/var/lib/airymaxos/install-disk.json`，失败为 `AIRYMAX-DISK-KEEP-FAIL`。
- `%post` 成功打印 `AIRYMAX-DISK-OK <persist>`；失败先打印
  `AIRYMAX-DISK-DIAG persist=…`，再以 `fail disk-fstab` 中止安装。

选盘记录 schema 1 字段：`disk`（选中的系统盘）、`bytes`、`bus`、`firmware`
（`uefi` / `bios`）、`layout`（`single` / `dual`）、`medium`（安装介质整盘）、
`data`（数据盘，单盘时为空）。装成后 `airy-disk status` 以它为基准比对现场
拓扑，结论为 `match` / `mismatch` / `absent` / `invalid` 之一。

装成后的取证命令（亦即验收冒烟 T17 的判据）：

```bash
findmnt -n -o SOURCE /           # 系统分区源
findmnt -n -o SOURCE /data       # 数据分区源，必须与上一行不同
lsblk -n -o TYPE <源>             # 两处都必须是 part
lsblk -n -o TYPE | grep -cx part  # 分区数 ≥2
airy-disk layout --fstab /etc/fstab
```

`lsblk` 的 `TYPE` 判定不可省：挂载源字符串可能带子卷或子目录后缀（例如未来
启用 Btrfs 子卷时形如 `/dev/sda2[/@data]`），`/` 与 `/data` 虽然源字符串不同，
却仍可能落在同一个分区上。冒烟只看实际块层，不读安装期计划文件——计划与落地
不一致时，读计划会漏检。

---

## 4. 引导加载器配置

> **口径（2026-12-10）**：0.0.5 的引导链是「底座 openEuler 的已签名 shim/GRUB
> + 产品品牌目录」。§4.1 的目录与 §4.6/§4.7 是实装；§4.2~§4.5 中的自建密钥、
> 内核签名、TPM 度量与示例内核命令行均为 1.0.x 目标，**规划态（0.0.5 未实装）**。

### 4.1 GRUB 目录结构（实装）

0.0.5 不从零生成引导器，而是沿用底座已签名的二级加载器。`efi_brand.sh`
在 ESP 内建立 `/boot/efi/EFI/airymaxos/`，按源目录实际存在项整套复制：

```
/boot/efi/EFI/airymaxos/
├── shimx64.efi                 # 底座签名 shim（aarch64 为 shimaa64.efi）
├── grubx64.efi                 # GRUB EFI 主程序（aarch64 为 grubaa64.efi）
├── mmx64.efi                   # MokManager，存在则复制
├── fbx64.efi                   # 回退加载器，存在则复制
├── BOOTX64.CSV                 # 固件回退条目（aarch64 为 BOOTAA64.CSV）
├── grub.cfg                    # 活动配置，由 grub_args.sh 同步
└── fonts/unicode.pf2           # 引导菜单字体
```

shim 只从自身目录取 `grubx64.efi`，签名链在同一目录闭合，因此必须整套复制，
不能只放 shim。NVRAM 条目 `AirymaxOS` 指向该目录，实际读取的 `grub.cfg` 也就
是这一份（§4.6）。

### 4.2 GRUB 配置文件（实装行为 + 规划态目标）

0.0.5 的 `/etc/default/grub` 只由 `distro/boot/grub_args.sh` 收敛三项，不写
`crashkernel`、`agentrt.*`、IOMMU 或大页参数：

```bash
GRUB_TIMEOUT=1
GRUB_CMDLINE_LINUX="console=ttyS0,115200 console=tty0 loglevel=5 plymouth.enable=0"
GRUB_DISABLE_OS_PROBER=true
```

控制台集合按架构派生（x86_64 为 `ttyS0`，aarch64 为 `ttyAMA0`，串口在前、
`tty0` 在后）；参数行由 `grub_args.sh` 的常量重放，先摘掉所有旧 `console=`
与 `rhgb quiet`，再写入 `loglevel=5 plymouth.enable=0`。安装期 `bootloader
--append` 只提供初始值，装机末段以本脚本的收敛结果为准。产品不启用
`GRUB_ENABLE_BLSCFG`，`10_linux` 直接从该文件取参数生成 `menuentry`。

以下是 1.0.x 的目标形态，**规划态（0.0.5 未实装）**：

```bash
# /etc/default/grub —— 1.0.x 目标配置
GRUB_TIMEOUT=5
GRUB_DISTRIBUTOR="agent-linux (AirymaxOS)"
GRUB_DEFAULT=saved
GRUB_DISABLE_SUBMENU=true
GRUB_TERMINAL_OUTPUT="console"
GRUB_TERMINAL="console"
GRUB_CMDLINE_LINUX="crashkernel=auto agentrt.sched_cprime=1 \
    agentrt.memoryrovol=1 agentrt.cxl=1 agentrt.mglru=1 \
    transparent_hugepage=always rd.driver.pre=cxl_acpi,cxl_mem \
    intel_iommu=on iommu=pt loglevel=7"
GRUB_DISABLE_RECOVERY="true"
GRUB_ENABLE_BLSCFG=true
GRUB_ENABLE_CRYPTODISK=y
```

安装器不手工维护该文件：anaconda 安装引导装载程序时以 `/etc/system-release` 派生 `GRUB_DISTRIBUTOR`（`sed 's, release .*$,,g' /etc/system-release`）后写入，再调用 `grub-mkconfig`。因此该路径是安装期的硬依赖——`airymaxos-release` 必须同时提供 `/etc/airymaxos-release`（单行 `<NAME> release <VERSION>`，由 `release/os-release` 派生）与指向它的 `/etc/system-release`（上游 release 包已被 `Obsoletes` 排除，无人代为提供）。文件缺失时 `sed` 以非零退出，而 `grub-mkconfig` 以 `set -e` 运行并在开头 source `/etc/default/grub`，整次配置生成随之中止，anaconda 抛 `BootLoaderError` 并停在交互问句上。

### 4.3 GRUB 菜单条目（实装生成）

0.0.5 不手写 `grub.cfg`。anaconda 安装引导装载程序时生成一份，`grub_args.sh`
在装机末段改写 `/etc/default/grub` 后调用 `grub2-mkconfig` 重建，并把结果同步到
`/boot/efi/EFI/airymaxos/grub.cfg`。菜单只列本产品内核（`GRUB_DISABLE_OS_PROBER=true`），
根分区按 `PARTUUID` 定位，不存在 LVM `mapper` 路径。

结构示意（非逐字，实际内容由 `grub2-mkconfig` 与内核版本决定）：

```
menuentry "AirymaxOS ..." {
    linux /boot/vmlinuz-<内核版本> root=PARTUUID=<系统分区> ro \
        console=<串口>,115200 console=tty0 loglevel=5 plymouth.enable=0
    initrd /boot/initramfs-<内核版本>.img
}
```

### 4.4 Secure Boot 配置（**规划态（0.0.5 未实装）**）

目标形态：发行版自建 PK/KEK/db 密钥，`sbsign` 签名内核与 GRUB EFI 程序，
`mokutil` 导入密钥并由固件执行校验。

0.0.5 的实际形态：安装器不生成密钥、不签名、不导入 MOK；源码树的
`distro/boot/efi_brand.sh` 只做 ESP 目录与 NVRAM 条目的品牌化，复制的是底座
openEuler 已签名的 shim/GRUB 套件。Secure Boot 开关由固件决定，产品侧不做
自动配置。

### 4.5 TPM 2.0 度量（**规划态（0.0.5 未实装）**）

目标形态：引导各阶段向 TPM 2.0 PCR 记录度量值，并以 `tpm2_pcrread` 取证。

0.0.5 的实际形态：安装器与首启单元都不调用 `tpm2_*`，不注册 TPM 事件日志，
也没有 PCR 基线。源码树中没有任何 TPM 相关安装代码。

### 4.6 UEFI 品牌化（NVRAM 条目与 ESP 落点）

anaconda 由 `/etc/system-release` 派生 `GRUB_DISTRIBUTOR`，NVRAM 条目因此叫
`openEuler`，固件菜单与 `BootOrder` 都是上游名字。条目标签不能就地改名，
只能在装机段新建一条 `AirymaxOS` 并置顶，实现为
`distro/boot/efi_brand.sh`，做两件事：

1. 在 `${ESP}/EFI/airymaxos` 放一整套已签名的二级加载器
   （`shimx64.efi`/`grubx64.efi`/`mmx64.efi`/`fbx64.efi` 等，按源目录存在项
   复制）与 `BOOTX64.CSV`。shim 只从自身目录取 `grubx64.efi`，签名链也在同
   目录闭合，所以必须是完整一套，不能只放 shim。`grubx64.efi` 内嵌 prefix
   仍指向 `/EFI/openEuler`，生效的菜单配置不变。
2. 用 `efibootmgr -c` 新建条目（先删同名旧条目，避免重装后 `AirymaxOS0` 与
   `BootOrder` 指向旧路径），把新条目插到 `BootOrder` 首位，再回读断言首项。

**时机**：只有装机段可行。默认视图的 chroot 段看不到 ESP 与 NVRAM；首启
systemd 单元被 SELinux 拒绝（`init_t` 在 `dosfs_t` 上 `create`，验收 run
40574831975 的 AVC）。

**执行环境**：目标根而不是安装器环境。`efibootmgr`/`findmnt`/`lsblk` 由
被测系统提供，与真机一致；安装器自带的环境没有这些工具，早期版本直接调用
时脚本走进 skip 分支，而配方对退出码 0 无条件报 OK（验收 run 40587295652
的 ESP 内因此没有 `EFI/airymaxos`）。因此 `%post --nochroot` 段先把
efivarfs、ESP（按目标根 `/etc/fstab` 的 `/boot/efi` 来源挂回）与
`/dev /proc /sys` 挂进目标根，再 `chroot <root>` 执行脚本；段内挂载记入
owned 列表，`trap ... EXIT` 以 `umount -R` 还回，不污染安装器环境。

**判定**（脚本退出码 + 状态文件双重口径）：

| 情况 | 退出码 | 安装段行为 |
|------|--------|------------|
| 非 EFI 装机 | 0（skip） | 打 `AIRYMAX-EFI-SKIP`，继续安装 |
| 此前已品牌化（状态文件存在） | 0（skip） | 同上 |
| ESP 未挂载 / 缺 `efibootmgr` / 无签名 shim | 1 | 打 `AIRYMAX-EFI-FAIL`，`--erroronfail` 终止安装 |
| 退出码 0 但状态文件缺失 | 1（段内断言） | 同上 |

状态文件 `/var/lib/airymaxos/efi-brand` 是「已品牌化」的唯一事实；品牌日志
落 `/var/log/airymax/efi-brand.log`。`--log` 指定的文件在安装器环境，装机
结束即消失，不用于归因。验收侧 `ci/run-smoke.sh` 的 T11 同时断言 ESP 套件、
状态文件与 `BootOrder` 首位，失败诊断附 `state=` 与品牌日志末行。

### 4.7 启动画面（0.0.5 关闭）

0.0.5 不做图形启动画面。两份配方与 `distro/boot/grub_args.sh` 写的是同一组
参数：`loglevel=5 plymouth.enable=0`。目的是让 `/dev/console` 逐行输出内核与
systemd 阶段行，既不依赖 KMS，也不让 plymouthd 阻塞 `sysinit.target`。
285H 实测该机 iGPU 无 KMS，plymouth 只能在 simpledrm 的 2880×1800 上绘制，
且 plymouthd 不应答时 oneshot 会无界阻塞，网络与 SSH 一起不上线。

`plymouth` 包与 `default.plymouth → tribar` 链接仍随工作站安装，但
`plymouth-start.service` 因 `plymouth.enable=0` 条件失配，不参与启动；等
KMS 覆盖到位后再移除该参数即可恢复画面。最小剖面不装桌面，同样关闭。
`loglevel=5` 保留 info 级消息，安装测试等待的 `login:` 哨兵来自 agetty，
不受影响。

---

## 5. kickstart 自动安装配置

> **0.0.5 交付态（2026-12-10）**：实际交付的配方只有
> `distro/kickstart/airymaxos-minimal.ks` 与 `airymaxos-workstation.ks`。
> 分区不走 `autopart`：`%pre` 调用 `disk-select.sh` 生成逐项 `--ondisk`
> 的片段并 `%include`，系统分区与数据分区分离（§3.6）。两份配方共用同一份
> 选盘规则，构建期由 `tools/ks_embed.py` 把 `install-lib.sh`、`disk-select.sh`
>（以及安装段的 `rtc-sync.sh` 与 `%onerror` 段的 `onerror-dump.sh`）展开进
> 脚本段。失败取证也只有 `onerror-dump.sh` 一份实现，两个剖面同批嵌入。
>
> **历史口径**：0.0.3 曾以 `cdrom` 源与 `autopart --type=plain --fstype=ext4`
> 收敛首版装机面；0.0.4 起改为 `url` 源 + 离线载荷仓库 + 显式分区。§5.2 的
> Btrfs/LVM 示例与 §5.3 的 PMEM 片段仍是 1.0 目标形态，**规划态（0.0.5 未实装）**；
> 账户、服务与包名一律以 §5.1/§5.4/§5.5 的交付配方为准。

### 5.1 最小安装 kickstart（实装）

安装界面为 Anaconda `text` 模式；安装器内核参数由 `build-iso.sh` 注入
`console=<串口>,115200 console=tty0 inst.lang=en_US.UTF-8`，因此**安装界面是英文**
（VT 字体 `latarcyrheb-sun16` 无 CJK 字形，285H 装机实测）；装出来的系统语言
仍由配方的 `lang zh_CN.UTF-8` 决定。交付配方的关键段落：

```kickstart
text
lang zh_CN.UTF-8
keyboard us
timezone Asia/Shanghai --utc

# 在线源 + ISO 内离线载荷仓库；airymaxos-kernel 优先从 cost=1 的离线仓库解析
url --url=https://repo.openeuler.org/openEuler-24.03-LTS-SP3/OS/$basearch/
repo --name=airymaxos-offline --baseurl=file:///run/install/repo/airymax/Packages --cost=1
repo --name=update --baseurl=https://repo.openeuler.org/openEuler-24.03-LTS-SP3/update/$basearch/ --cost=100

# 控制台集合不写进 --append（串口名随架构变化），安装器只给普通参数；
# 装机末段统一由 boot/grub_args.sh 按 uname -m 收敛 console 集合
bootloader --timeout=1 --append="loglevel=5 plymouth.enable=0"

# 选盘、布局与选盘记录的唯一实现
%pre --erroronfail --log=/tmp/airymax-disk.log
# %airy-embed: install-lib.sh
# %airy-embed: disk-select.sh
airy_pre /tmp/airymax-disk.ks /tmp/airymax-disk.json
%end
%include /tmp/airymax-disk.ks

network --bootproto=dhcp --activate --hostname=airymax-pc
rootpw --iscrypted $6$airy003root0x01$...
user --name=amuser --gecos="Airymax User" --groups=wheel --iscrypted --password=$6$airy003user0x01$...

firewall --enabled --service=ssh
firstboot --disable

%packages --nocore
@airymax-core
airymaxos-kernel
airymaxos-firmware
airymaxos-release
airymaxos-system
glibc-langpack-en
glibc-langpack-zh
-kernel
-kernel-tools
-openEuler-release
-openEuler-latest-release
%end

# 目标根：留存选盘记录
%post --nochroot --erroronfail --log=/mnt/sysroot/root/airymax-disk.log
# %airy-embed: install-lib.sh
# %airy-embed: disk-select.sh
airy_keep
%end

# 安装段八步：release → system → disk → accounts → target → boot-set → grub → rtc
%post --log=/root/airymax-post.log
set -eu
# %airy-embed: install-lib.sh
# %airy-embed: rtc-sync.sh
airy_trap INSTALL
...
set_default multi-user.target
boot_set.sh --root=/            # 服务启用清单 SSoT
grub_args.sh --append ''        # 收敛 console 集合与 1 秒菜单
%end
```

`%post` 依次断言 `airymaxos-release`、`airymaxos-system`、`/usr/bin/airy-disk`、
`/etc/fstab` 的 `persist` 结果与两个账户状态；任一步失败即写 `AIRYMAX-INSTALL-FAIL
reason=...` 并中止安装。最小剖面导出包清单到 `/etc/airymaxos-packages`。

工作站装机的系统编排名单后的收口段以 `--dry-run` 运行
`airymaxos-config-check --all --root /`：非零返回把校验器逐条输出以
`AIRYMAX-CONFIG-DIAG` 写入 `install.log`（同时落在
`/var/log/airymaxos/config-check.log`），退出码大于 1 时以串口
`AIRYMAX-INSTALL-FAIL reason=config-check` 中止安装；退出码 1 的告警
放行并记录。这样镜像配置不合格在安装阶段即失败，而不是重启后以
degraded 暴露，且 `install.log` 直接给出规则号、键名和实际值。

### 5.2 工作站安装 kickstart（实装）

0.0.5 的完整安装对应 `distro/kickstart/airymaxos-workstation.ks`，与最小剖面共用
同一套 `%pre` 选盘 / `%include` 布局、同一份 `boot_set.sh` 启用清单和同一段
`grub_args.sh` 收尾；差异只在包清单与图形会话。分区仍是 §3.6 的 ext4 布局，
**不是 LVM**，也没有 PMEM 预留。

```kickstart
text
lang zh_CN.UTF-8
keyboard us
timezone Asia/Shanghai --utc

url --url=https://repo.openeuler.org/openEuler-24.03-LTS-SP3/OS/$basearch/
repo --name=airymaxos-offline --baseurl=file:///run/install/repo/airymax/Packages --cost=1

bootloader --timeout=1 --append="loglevel=5 plymouth.enable=0"
%pre --erroronfail --log=/tmp/airymax-disk.log
# %airy-embed: install-lib.sh
# %airy-embed: disk-select.sh
airy_pre /tmp/airymax-disk.ks /tmp/airymax-disk.json
%end
%include /tmp/airymax-disk.ks

network --bootproto=dhcp --activate --hostname=airymax-pc
rootpw --iscrypted $6$airy003root0x01$...
user --name=amuser --gecos="Airymax User" --groups=wheel --iscrypted --password=$6$airy003user0x01$...
firewall --enabled --service=ssh
firstboot --disable

%packages --nocore
@airymax-core
@^airymax-workstation
airymaxos-kernel
airymaxos-firmware
airymaxos-kernel-devel
airymaxos-system
alsa-utils
plymouth
elfutils
glibc-langpack-en
glibc-langpack-zh
glibc-langpack-ja
glibc-langpack-ko
-kylin-ai*
-kernel
-kernel-tools
-openEuler-release
-openEuler-latest-release
%end

%post --log=/root/airymax-post.log
set -eu
# %airy-embed: install-lib.sh
# %airy-embed: rtc-sync.sh
airy_trap INSTALL
...
set_default graphical.target
boot_set.sh --root=/            # 含 lightdm、airymax-desktop-ready
grub_args.sh --append 'loglevel=5 plymouth.enable=0'
%end
```

配方不启用任何 `agentrt-*.service`；`agentrt.target` 的启用边界见 §5.6。
`localectl`/`timedatectl` 不在 `%post` 中调用，时区与语言由 `timezone`/`lang`
指令直接落盘，避免依赖目标根里不可用的 systemd 总线。MGLRU、大页与
`/dev/pmem0` 挂载均不在配方内（PMEM 见 §3.4 的规划态说明）。

### 5.3 PMEM 专用 kickstart 片段（**规划态（0.0.5 未实装）**）

目标形态：PMEM 机型追加 `%post`，经 `ndctl` 创建 fsdax 命名空间、`mkfs.xfs`
后写入独立挂载点，并用 `xfs_io statx` 校验 DAX 属性。

0.0.5 的实际形态：两份配方都没有 PMEM 片段，也没有 `ndctl`/`jq` 依赖；
`/dev/pmem0` 不进入 `/etc/fstab`。需要 PMEM 持久化的场景由运行期
（`health_check.sh` 探测）或后续版本的独立组件承担，不属安装器职责。

### 5.4 账户与初始凭据（SSoT）

0.0.5 的无人值守安装没有交互建号环节，账户必须在安装结束后立即可用，否则
控制台与 UKUI 桌面都没有入口。账户契约的唯一来源是
`distro/kickstart/airymaxos-minimal.ks` 与 `airymaxos-workstation.ks`，两剖面
保持一致：

| 项目 | 取值 | 约束 |
|------|------|------|
| root 口令 | SHA-512 crypt 哈希 + `--iscrypted` | 禁止明文；哈希盐后缀 `0x01` 标识初始代次 |
| root 首登策略 | 不强制改密 | 配方无 `chage`；交付口令为固定值，生产须立即轮换 |
| 初始用户 | `amuser`，`wheel` 组 | UKUI/lightdm 的登录主体；口令交付为空（`passwd -d amuser`） |
| sudo | 仅 `amuser` NOPASSWD | 由 `distro/login/90-airymax-sudoers` 随包落盘，非 kickstart，也不改 `%wheel` 默认语义 |
| 账户自检 | `%post` 中 `acct_req root sha512` 与 `acct_req amuser empty` | 失败即 `airy_fail INSTALL ...`，串口标记带 `reason=` 归因 |

初始口令哈希是仓库内的唯一凭据载体，明文不入库、不入文档。轮换初始凭据时
同时改写两份配方并递增哈希盐后缀，避免两剖面漂移。空口令的 `amuser` 仅用于
首启接管，生产环境应在首次登录后立即改密并收回免密 sudo。

### 5.5 工作站图形会话（lightdm + UKUI）

工作站剖面的验收判据是「会话定义 / lightdm 单元 / 登录会话」三级登录链成立。
第三级按座位策略取并集：启用 autologin 时 lightdm 不创建 greeter，直接以
`lightdm-autologin` 拉起 `Class=user` 的 X11 会话；未启用 autologin 才停在
`Class=greeter`。交付链路：

1. `%post` 以 `systemctl --root=/ set-default graphical.target` 设定默认目标，判据是
   `/etc/systemd/system/default.target` 的符号链接落盘状态（安装器 chroot 内没有
   systemd 总线，见 §9.3.9）；
2. 启用不写在 kickstart 的 `services` 指令里，而是由 `%post` 调用
   `boot_set.sh --root=/` 按 `/usr/lib/airymaxos/boot-set` 清单离线落位
   （含 lightdm 与 `airymax-desktop-ready`），经 `is-enabled` 回读判据；
   `%post` 另执行一次 `systemctl --root=/ preset-all`，包自身不做启用
   （OS-OPS-010 的同一条原则）；
3. `airymaxos-release` 安装 `/etc/lightdm/lightdm.conf.d/50-airymax.conf`，以
   `[Seat:*] user-session=ukui` 指定会话；`ukui-greeter` 自带
   `95-ukui-greeter.conf` 接入 lightdm；
4. `airymax-desktop-ready.service`（`Type=oneshot`，
   `ConditionFileIsExecutable=/usr/sbin/lightdm`，`After=`/`Wants=lightdm.service`，
   `TimeoutStartSec=180`，`WantedBy=graphical.target`）运行 `desktop_ready.sh`：
   先静态校验 `/usr/share/xsessions/ukui.desktop` 存在且其 `Exec` 可解析
   可执行，随后在 90 秒内每 2 秒轮询，要求 `lightdm` 处于 active 且存在
   `Service=lightdm*`、`Class∈{greeter,user}`、`Type=x11`、
   `State∈{active,online}` 的 logind 会话，成功打印
   `AIRYMAX-DESKTOP-READY`；会话定义不成立立即打印
   `AIRYMAX-DESKTOP-FAIL reason=session`，等待超时打印
   `AIRYMAX-DESKTOP-FAIL unit=lightdm wait=<n>s`。探针只判定「会话已建立」，
   桌面进程是否存活由 `run-smoke.sh` T1 单独取证，不设第二事实源。两种失败串均由
   `install-test.sh` 的 `BOOT_FAIL` 规则即时捕获；
5. 桌面自带 AI 控制面（`kylin-ai*`）在 `%packages` 中通配排除，agent 控制面
   唯一入口保持为 Gateway（R1-06 口径）。

该探针失败会让单元进入 failed，从而使镜像 CI 阻断——这是有意的验收语义，
不是可忽略的告警。桌面资产的安装归属、六条集成铁律与冻结点核对表见
`distro/desktop/README.md`。

### 5.6 启用边界（0.0.5 沿用，M-17）

`agentrt.target` 通过 `Requires=` 聚合 12 个 daemon 与 `agentrt-firstboot.service`。
0.0.5 只交付 systemd 单元与运行时脚本，12 个 `/usr/sbin/*_d` 随 0.1.x 的
`airymaxos-services` 交付，首启依赖的 LSM 就绪探针同样尚未闭环。此时若启用
任一单元，冷启动会因 `ExecStart` 缺失或探针未就绪进入 degraded，违背
「OS 能正常运行」的验收口径。

因此：

- `distro/presets/90-airymax.preset` 以 `disable` 钉住 `agentrt.target`、
  `agentrt-dsl.target` 与 `agentrt-*.service`，堵住 `systemctl preset-all`
  对含 `[Install]` 单元的默认 enable 语义（共 16 个单元；
  `airy-incident@.service` 无 `[Install]`，不列入）；
- `airymaxos-system` 的 `%post` 不调用 `systemctl preset`，安装器与管理员是
  唯一的显式启用入口；
- 工作站 kickstart 的 `%post` 不启用 `agentrt.target`，也不调用 `daemon-reload`
  （该动词依赖总线，对尚未启动的已安装系统没有意义）；OS-OPS-010 的启用动作随
  `airymaxos-services` 同版本落地；
- 启用边界由 `distro/tools/preset_lint.py`（P001~P006）静态校验，并纳入
  `ci/suites/distro/run-lint.sh` 统一门禁。

---

## 6. 安装流程

### 6.1 安装流程图

```
┌───────────────────────────────────────────────────────────────┐
│ 1. 固件引导（BIOS/UEFI）                                      │
│    └→ 底座 ISO 的 shim/GRUB → 内核 KARGS console=<串口>,115200 │
│       console=tty0 inst.ks=hd:LABEL=AIRYMAXOS:/ks.cfg          │
├───────────────────────────────────────────────────────────────┤
│ 2. Anaconda text 模式启动                                     │
│    └→ 读取注入的 kickstart，无人值守                           │
├───────────────────────────────────────────────────────────────┤
│ 3. 硬件探测                                                   │
│    └→ Anaconda 标准探测（CPU/内存/磁盘/NIC）；无 CXL/PMEM 探测 │
├───────────────────────────────────────────────────────────────┤
│ 4. 选盘                                                       │
│    └→ %pre：disk-select.sh 选出唯一内置盘，写 /tmp/airymax-disk.ks │
├───────────────────────────────────────────────────────────────┤
│ 5. 分区（§3.6）                                               │
│    └→ GPT：ESP 600M + /boot 1G + swap 8G + /（定容，折半夹逼、下限 20G）+ /data（grow），全 ext4；BIOS 腿另加 1M biosboot │
├───────────────────────────────────────────────────────────────┤
│ 6. 包安装                                                     │
│    └→ 安装源：openEuler url + ISO 内离线载荷仓库               │
├───────────────────────────────────────────────────────────────┤
│ 7. 引导装载器                                                 │
│    └→ 底座已签名 shim/GRUB 装入 ESP；无自签与 Secure Boot 配置 │
├───────────────────────────────────────────────────────────────┤
│ 8. %post 八步                                                 │
│    └→ release → system → disk(fstab) → accounts → target →     │
│       boot-set → grub → rtc                                    │
├───────────────────────────────────────────────────────────────┤
│ 9. 重启进系统                                                 │
│    └→ systemd（multi-user 或 graphical）；首启属系统镜像，不由安装器执行 │
└───────────────────────────────────────────────────────────────┘
```

### 6.2 安装日志

0.0.5 没有统一的 `/var/log/agentrt-install.log`。安装器只写 Anaconda 自身的
`/tmp/anaconda.log`、`/tmp/packaging.log`、`/tmp/storage.log` 等（安装器环境，
重启即消失），产品侧另有四类落点：

| 落点 | 内容 | 生命周期 |
|------|------|----------|
| 串口 / `tty0` | `AIRYMAX-*` 标记（`INSTALL`、`DISK-OK`、`BOOT-SET`、`GRUB`、`EFI-SKIP/FAIL`、`DESKTOP-READY/FAIL`）；安装失败时 `%onerror`（两个剖面共用嵌入的 `onerror-dump.sh`）另把 `storage`/`packaging`/`anaconda`/`program`/`airymax-disk` 五份日志尾部以 `AIRYMAX-INST-ERROR` 同时写串口与本地控制台 | 验收与本地现场即时捕获 |
| `/tmp/airymax-disk.log` | `%pre` 选盘过程 | 安装器环境，装完消失 |
| `/root/airymax-disk.log`、`/root/airymax-post.log` | 选盘记录副本与 `%post` 全程 | 随目标系统保留 |
| `/var/log/airymax/*.log` | 品牌化等分项日志（如 `efi-brand.log`） | 随目标系统保留 |

归因以串口标记为准：`%post` 的每一步都有 `airy_step <n> 8 <name>` 与失败时的
`AIRYMAX-INSTALL-FAIL reason=<token>`，不需要回读安装器日志。

---

## 7. ISO 与虚拟机镜像构建

### 7.1 ISO 构建（实装）

0.0.5 不做从零组装，而是以 openEuler 官方安装介质为底座注入产品配方。实际入口
是 `distro/scripts/build-iso.sh`：

```bash
distro/scripts/build-iso.sh \
    --iso <openEuler-24.03-LTS-SP3-*.iso> \
    --ks  <投影后的 kickstart> \
    --out <源码区之外的产物目录> \
    --arch x86_64
```

构建做的事（均为源码树行为）：

1. **内核参数**：未显式给 `--kargs` 时按架构派生
   `console=<串口>,115200 console=tty0 inst.lang=en_US.UTF-8`（x86_64 为
   `ttyS0`，aarch64 为 `ttyAMA0`），写入 BIOS 与 UEFI 两套引导项；
2. **kickstart 注入**：`mkksiso` 把配方按契约名映射到 ISO 根 `/ks.cfg`，
   引导项引用 `inst.ks=hd:LABEL=<卷标>:/ks.cfg`；`mkksiso` 需挂载源 ISO，
   实体机与 CI 均以 root 执行；
3. **卷标重建**：`xorriso` 以 `--volid AIRYMAXOS`（或 `--volid` 指定值）重写，
   保证引导项里的卷标与最终介质一致，并以 `volid_check` 复核；
4. **校验和**：`implantisomd5` 写入主卷描述符应用数据区，`checkisomd5` 复核，
   支持 dracut 的 `rd.live.check`；
5. **三元一致性**：`distro/tools/isohybrid_sync.py` 校验 El Torito、MBR 与 GPT
   三处引导记录的几何一致性，且必须早于校验块注入；
6. **签名**：可选分离签名，产物与 `.asc` 同目录。

命令依赖 `xorriso`、`implantisomd5`/`checkisomd5`、`isohybrid` 等工具，缺一即
在预检阶段报错，不做静默降级。

### 7.2 QCOW2 镜像构建（**规划态（0.0.5 未实装）**）

源码树没有 `build_qcow2.sh`，也没有 `qemu-img`/`virt-customize` 的镜像组装
步骤。0.0.5 的实际做法是用 `distro/scripts/install-test.sh` 创建空 qcow2，
挂载安装 ISO 冷启动完成真实安装，再由验收脚本从串口判定结果；该 qcow2 是
测试载体，不是可分发的云镜像。

QCOW2 成品镜像（预装 cloud-init、压缩交付）属后续版本目标，本节不再保留
未经实现校验的脚本示例。

### 7.3 介质写入（烧录）

安装介质从 ISO 到 U 盘的这一段不属于「安装」，但它是整条交付链上唯一
由人手工接触块设备的环节，也是最容易把系统盘写掉的一步。本节只定设计，
操作步骤的唯一权威源是 `agent-linux` 仓的 `tools/flash/README.md`。

#### 7.3.1 自研工具还是用 `dd`

结论：**自研一个薄层，不引入第三方刻录器**。理由是发行物本身已经解决
了「怎么引导」，缺的是「这台设备能不能写、这个包是不是发布物、写完是否
逐字节一致、过程能否复盘」这四件事，而它们恰好都是有明确判据的判定：

| 备选 | 能解决 | 不解决 | 取舍 |
|---|---|---|---|
| `dd` 手写 | 顺序写入 | 写错盘、包不对、写完不知成没成、无记录 | 作为底层实现被封装，不作为操作入口 |
| Rufus / balenaEtcher 等 GUI | 介质发现与写入 | 无 `--json`、无退出码契约、不可在无人值守轮次复现，且引入一个不受本仓审计的二进制 | 仅在非 Linux 平台作为等价手段出现在对照表里 |
| 自研 `airy-flash` | 上述四项 + 机器可读结果 | 不重造分区与引导 | 采用 |

自研的边界写在工具入口注释里：**ISO 由 `mkksiso` 保留 isohybrid 分区表与
EFI 镜像，顺序写入即可双固件引导**。再加一套分区/引导引擎等于引入第二处
事实源，与 SSoT 原则冲突。

#### 7.3.2 可复现烧录的取证链

「可复现」在这里不是「每次烧出来的 U 盘字节相同」——那是 `sha256` 保证的
——而是**每块盘都能指回一次确定的流水线产出**。链条上的每一环都可独立验证：

| 环节 | 证据 | 由谁保证 |
|---|---|---|
| 源字节 | ISO 的 `sha256` | `image-build.yml` 产 `.sha256` |
| 取件无损 | `.sha256` 校验通过 | `sha256sum -c` |
| 取件同源 | `iso-oci.txt` 的 `sha256=` 等于本地 `.sha256` | `ci/ci.sh iso-publish` 写入 |
| registry 无损 | OCI layer digest 等于文件 `sha256` | `ci/gates/iso-publish.sh` 远端断言 |
| 写入正确 | 回读窗口逐字节一致 | `airy-flash` 的 `verify` 阶段 |
| 装机可用 | `AIRYMAX-SMOKE-PASS` / `AIRYMAX-DESKTOP-READY` | `ci/ci.sh accept --firmware both` |

任一环断裂即中止，不做「先烧了再说」。摘要来源缺失时工具默认拒绝写入，
`--allow-unverified` 只在调试时显式使用，且报告里该阶段标 `[SKIP]`。

取件通道不属于取证链的一环。同一 tag 的清单在任一 registry 镜像上都指向同
一个 layer digest，带宽差异只影响等多久，不影响取回的是什么，因此允许按可达
性择优（先试地区镜像，失败回落 `ghcr.io`），判据始终是「层摘要等于发布值」。
实测（B50，2026-10-28）直连 `ghcr.io` 为 21 KB/s（3.76 GB 需 49 小时），经
`ghcr.nju.edu.cn` 为 9.8 MB/s（6 分钟），两者清单里的 digest 完全相同，
落盘后 `sha256sum -c` 一致。把这条写进流程的意义是：出口带宽不可控时，
可复现性不跟着一起丢。

#### 7.3.3 与验收的分工

`airy-flash` 证明「盘上的字节对」，不证明「系统起得来」。两者不重叠、
也不能互相替代：

- 引导与桌面：QEMU 上以 `--firmware both` 跑 BIOS / UEFI 双固件冷启动，
  产品 ISO 另断言 `AIRYMAX-DESKTOP-READY`。
- 工具自身：`tools/flash/tests/` 在 `python-verify` 门禁里跑，用临时
  目录合成 sysfs 树与挂载表，不需要 root 与真实块设备。
- 真机：作为验收的最后一跳（`acceptance-report` 的真机小节），产出
  `flash-report.json` 与回读结论，随发行记录归档。

#### 7.3.4 通用化约束

工具不含验证机的分支：任何在 Linux 上以块设备出现的介质（U 盘、SD 卡、
USB 硬盘盒、NVMe 转接盘）走同一套预检与写入路径，节点名不做假设。系统盘
由 `/proc/mounts` 反查承载 `/`、`/boot`、`/boot/efi`、`/usr`、`/var` 的磁盘
得到，而不是靠 `sdX` 命名或设备型号猜测——这条约束保证换一台机器、换一种
介质，判定逻辑不变。非 Linux 平台不提供桩实现，只给出用平台原生工具复现
同一顺序的对照表，见 `tools/flash/README.md`。

#### 7.3.5 装机收尾与首次启动

写入正确只说明介质可用，能否进桌面还要看安装器收尾这一段。安装配方末行是
`reboot`，但「安装器请求重启」与「机器真的重启」是两件事：B50 实机
（2026-10-28）上 anaconda 收尾落到 `reboot: System halted`，机器停住 37
分钟，直到人工断电重上电。由此定下三条口径：

- 无人值守轮次不把「自重启」当作流程节点。串口终态出现即视为安装结束，
  后续引导由外部动作驱动：`efibootmgr -n <条目号>` 指定一次性启动项，再
  上电。用 `-n` 而不是改 `BootOrder`，是为了让写坏 `BootOrder` 时也不至于
  连同原系统一起锁死。
- 品牌化脚本在装机段把 `AirymaxOS` 条目置顶（§4.6），因此正常路径上一次性
  启动项与默认启动项指向同一条；`-n` 只是把「本次一定进安装器」这件事从
  固件默认值里摘出来。
- `halt` 与 `reboot` 只差一次 ACPI 事件，事后区分二者只能靠日志，因此持久
  日志是这条流程的前置条件而不是可选项：`airymaxos-release` 交付
  `/etc/systemd/journald.conf.d/50-airymax-journald.conf`（`Storage=persistent`），
  `journalctl -b -1` 才能回答「上一次启动停在哪」。

#### 7.4 站点派生介质（保留既有系统的装机）

产品 ISO 的分区策略是 `clearpart --all`，整盘归 AirymaxOS，这是发行物的正确
语义。但验证机与工作站常已有别的系统（例如前两个分区属于 Ubuntu），此时需要
的是「同一份字节，只改分区作用域」，而不是给产品 ISO 加一个分支开关。

做法是派生一份**站点介质**：除 `/ks.cfg` 外不改动任何字节。

```
xorriso -indev product.iso -outdev site.iso \
        -map site.ks /ks.cfg -boot_image any keep
truncate -s "$(stat -c %s product.iso)" site.iso   # 补回原长度，见下
```

不用 `mkksiso`：它会在产品 ISO 的每条 `append`/`linuxefi` 行尾再追加一个
`inst.ks=`，与产品 ISO 已有的同名键并存；重复键的解析结果在构建侧无法证伪，
且改动面不可逐字节复核。`xorriso -map` 只替换一个成员，卷标、分区项（含 ESP
的 `0xef` 项）与两个引导配置保持原样，派生后可挂载比对 `/ks.cfg` 与源逐字节
一致。

`truncate` 不是可有可无的收尾。isohybrid 镜像的 MBR/GPT 尾部项按输入长度
布局，而 `-outdev` 重新打包会丢掉末尾的填充扇区：2026-10-28 实测派生结果比
产品 ISO 短 1.98 MB（3755.9 MB vs 3763.8 MB），并触发 `libburn: SORRY: Read
start address ... larger than number of readable blocks`——被切掉的正是 ESP
所在的那一段。文件短了，`xorriso` 只是「容忍」这个问题，整盘写入后固件读
不到完整的 EFI 分区，介质直接不可引导。因此派生后一律补回原长度，`xorriso`
的 `SORRY` 消退、回读校验返回 0 才算通过。

站点 ks 的硬约束：

- `clearpart --none` 关闭整盘清除，每个分区行用 `--onpart=<disk>pN` 显式绑定，
  并加 `ignoredisk --only-use=<disk>` 把安装器能看到的盘收敛到目标盘；盘名与
  分区号是派生工具的显式输入，不由安装器猜。
- 派生之前先在机器上核对一遍：`lsblk` 的四个目标分区用途与容量、`blkid` 的
  标签与文件系统类型都要与输入一致，对不上就不派生。生成期的核对比装机期的
  失败更便宜——后者要等一个完整的安装事务跑完。
- 每个系统保留各自的 ESP，站点配方只写自己的那一个；向既有 ESP 叠加第二套
  引导会与固件里的既有启动项争用同一目录。
- 站点配方同样受 `ks_lint` 门禁约束（`%post` 首行 `set -eu` 等），派生后先跑
  门禁再写盘。

定位：站点介质是**装机现场产物**，不是发行物——它不进 `ghcr.io`、不入库，
也不作为验收证据；验收与发行使用的始终是流水线产出的原始 ISO。这条边界保证
「产品字节」与「某台机器的装法」不被混为一谈。

---

## 8. cloud-init 云镜像定制（**规划态（0.0.5 未实装）**）

0.0.5 不交付云镜像，`distro/` 下没有 cloud-init 配置模板，`airymaxos-cloud-init`
包也不存在。本章保留目标形态与字段口径，供后续版本实现时对照；示例中的
`airymaxos-services-*` 等包名同属规划态。

### 8.1 默认 cloud-init 配置（**规划态**）

```yaml
# /etc/cloud/cloud.cfg.d/99-airymaxos.cfg
# agent-linux cloud-init 配置

system_info:
  default_user:
    name: airymax
    groups: [wheel, airymaxos]
    sudo: ["ALL=(ALL) NOPASSWD:ALL"]
    shell: /bin/bash

cloud_init_modules:
  - seed_random
  - bootcmd
  - write_files
  - growpart
  - resizefs
  - disk_setup
  - mounts
  - set_hostname
  - update_hostname
  - update_etc_hosts
  - rsyslog
  - users_groups
  - ssh

cloud_config_modules:
  - locale
  - set_passwords
  - ssh-import-id
  - package_update_upgrade_install
  - timezone
  - runcmd

locale: zh_CN.UTF-8
timezone: Asia/Shanghai

packages:
  - airymaxos-services-gateway
  - airymaxos-services-cogn
  - airymaxos-services-dev
  - airymaxos-cognition-core

runcmd:
  - systemctl enable agentrt-kernel-load-bpf.service
  - systemctl enable agentrt-gateway.service
  - systemctl enable agentrt-cogn.service
  - systemctl enable agentrt-dev.service
  - |
    echo "y" > /sys/kernel/mm/lru_gen/enabled
    echo "1000" > /sys/kernel/mm/lru_gen/min_ttl_ms
```

### 8.2 用户自定义 cloud-init 配置（**规划态**）

```yaml
# user-data 示例（用户上传到云平台）
#cloud-config
hostname: agentrt-node-01
fqdn: agentrt-node-01.example.com

users:
  - name: airymax
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: wheel,airymaxos
    shell: /bin/bash
    ssh_authorized_keys:
      - ssh-rsa AAAA... user@example.com

write_files:
  - path: /etc/agentrt/services/cogn_d.conf
    content: |
      [llm]
      provider = openai
      api_key = sk-xxxxxxxxxxxx
      locale = zh_CN.UTF-8

runcmd:
  - echo "agent-linux (AirymaxOS) cloud-init 完成"
  - systemctl restart cogn_d.service
```

---

## 9. 安装测试

### 9.1 测试矩阵

0.0.5 的验收由 `distro/scripts/install-test.sh` 承担，矩阵是两个正交维度
（架构 × 固件）而不是渲染模式：

| 架构 | 固件 | 文件系统 | Secure Boot | TPM | 通过标准 |
|------|------|----------|-------------|-----|----------|
| x86_64 | BIOS | ext4（§3.6） | 不配置 | 无 | 串口出现登录哨兵且首启单元成功 |
| x86_64 | UEFI | ext4（§3.6） | 不配置（底座 shim） | 无 | 同上，另断言 ESP 品牌目录 |
| aarch64 | UEFI | ext4（§3.6） | 不配置（底座 shim） | 无 | 同上 |

工作站剖面的 ISO 另有 `AIRYMAX-DESKTOP-READY` 断言。规划态（未进入测试
矩阵）：PMEM/DAX、TPM 2.0 度量、QCOW2 云镜像与 cloud-init 定制。

### 9.2 自动化安装测试

实际入口是 `distro/scripts/install-test.sh`，不依赖 `virt-install`/`virsh`/
SSH，直接以 QEMU 串口日志判定：

```bash
distro/scripts/install-test.sh \
    --iso <airymaxos-*.iso> \
    --out <源码区之外的产物目录> \
    --arch x86_64 \
    --firmware both
```

要点：

- `--firmware` 取 `bios`、`uefi` 或 `both`，缺省 `bios`；`both` 是「能测就测
  两条腿」的意图声明，宿主机缺 OVMF/AAVMF 时退回 bios 腿继续；单独指定
  `uefi` 且固件缺失才按跳过处理；
- 每条腿两阶段：先用空 40G qcow2 从 ISO 冷启动完成安装，再重启进入系统；
- 判定只读串口日志（`run-<固件>-<轮次>/*.log`），`BOOT_FAIL` 规则即时捕获
  `AIRYMAX-*FAIL` 标记，不轮询 virsh 状态、不回连 SSH；
- 缺 `qemu-system-<arch>` 或 `qemu-img` 时以退出码 77 跳过，产物目录必须位于
  源码区之外。

### 9.3 无人值守安装的串口判定契约

无头验收不依赖 virsh 状态轮询，也不依赖 SSH 回连，只读 QEMU 串口日志。这要求 kickstart 与判定脚本之间存在一份稳定契约，否则「安装成功」与「安装失败」都会退化为超时。

#### 9.3.1 `%post --log` 的输出不经过串口

anaconda 把 `%post --log=FILE` 指定的文件作为该节区的标准输出，脚本的 stdout 与 stderr 全部写入目标系统的 `FILE`（例如 `/root/airymax-post.log`）。该重定向发生在脚本执行之前，串口设备不在这条路径上。

因此下面这种写法在串口日志里看不到任何痕迹：

```bash
%post --log=/root/airymax-post.log
set -eu
echo "AirymaxOS install complete"
```

判定脚本按串口内容做 `grep` 时永远匹配不到，即使安装已经成功；唯一的退出方式是等待超时，代价是数十分钟的构建时间与无法区分「慢」和「坏」。

#### 9.3.2 完成标记必须显式写 `/dev/console`

`mark()` 同时写 stdout（保留在 `--log` 文件里供事后取证）与串口设备节点。安装器内核参数为 `console=<串口>,115200 console=tty0`（x86_64 的串口为 `ttyS0`，aarch64 为 `ttyAMA0`），末位是本地屏，写 `/dev/console` 的行会停在 `tty0` 上；因此串口节点（不经 console 层）恒为首选，只有命令行末位不是该串口时才补一份到 `/dev/console` 供本地屏阅读。任一设备可写即停止：

```bash
mark()
{
    local dev
    printf '%s\n' "$*"
    for dev in /dev/console /dev/ttyS0 /dev/ttyAMA0; do
        [ -w "${dev}" ] || continue
        if printf '%s\n' "$*" >"${dev}" 2>/dev/null; then
            break
        fi
    done
    return 0
}
```

#### 9.3.3 失败必须主动上报，而不是等超时

`set -eu` 让首条失败的断言立即终止节区，但 anaconda 仍会把安装判为完成。用 `trap` 在退出时补发失败标记，把「节区失败」转成「串口可见的失败」：

```bash
trap 'rc=$?; [ "${rc}" -eq 0 ] || mark "AIRYMAX-INSTALL-FAIL rc=${rc}"' EXIT
```

`trap` 只给出退出码，`rc=1` 无法区分是哪条断言失败。除兜底 `trap` 之外，所有
显式断言统一经 `fail()` 上报，标记携带 `reason=<断言名>`：

```bash
fail()
{
    trap - EXIT
    mark "AIRYMAX-INSTALL-FAIL reason=$1"
    exit 1
}
```

`reason` 取稳定的断言名（`release-pkg`、`system-release`、`system-pkg`、
`root-account`、`airymax-account`、`default-target`），与配方里的
检查项一一对应；读串口即可定位失败点，不必下载 `/root/airymax-post.log` 复现。
未预期的错误仍由 `trap` 以 `rc=N` 上报，两条路径互不影响。

判定侧把该标记纳入失败模式（与 `Kernel panic`、`Fatal glibc error`、`dracut-initqueue.*timeout` 同级），命中即判负并立即结束，不必等 `--install-timeout`：

```bash
readonly INST_FAIL='Kernel panic|Fatal glibc error|dracut-initqueue.*timeout|AIRYMAX-INSTALL-FAIL'
```

成功路径最后一步调用 `mark` 输出 `AirymaxOS <profile> install complete (baseline <date>)`，该字符串是判定侧唯一的成功依据。

#### 9.3.4 rpm 事务错误同样属于安装失败

`trap` 只能覆盖 kickstart 自身脚本的退出；rpm 在 `%pre`/`%post`/`%posttrans` 等
scriptlet 中失败时，anaconda 只打印错误并停在 `按 ENTER 退出:` 等待输入，进程
既不退出也不重启。此时串口上既无完成标记也无失败标记，判定侧只能等到
`--install-timeout` 才判负，失败原因被埋在数十分钟的超时里。

因此判定侧把 rpm 事务级错误与 `INST_FAIL` 合并为安装失败模式：

```bash
RPM_FAIL='Error in (PREIN|POSTIN|PREUN|POSTUN|PRETRANS|POSTTRANS|'
RPM_FAIL="${RPM_FAIL}TRIGGERIN|TRIGGERUN|TRIGGERPOSTUN) scriptlet|"
RPM_FAIL="${RPM_FAIL}An error occurred during the transaction"
readonly INST_ERR="${INST_FAIL}|${RPM_FAIL}"
```

`scriptlet` 前缀覆盖全部八个 scriptlet 类型，避免遗漏 `%trigger*`；事务级
错误覆盖依赖解析失败等不产生 scriptlet 报错的路径。命中任一即判负，脚本
同时回显串口尾行，使失败现场在 CI 日志中直接可读，不必下载 artifact 复现。

#### 9.3.5 交互问句同样是安装失败

anaconda 在配置阶段遇到无法自处理的错误时会转为交互问句，而不是退出进程：

```
安装引导装载程序时发生以下错误。系统将无法引导。要忽略该错误并继续安装吗？
failed to write boot loader configuration
请回答 'yes' 或 'no':
```

无头安装没有 stdin，问句永远等不到回答，串口上既无完成标记也无失败标记。这类问句本身即失败证据，判定侧与 `INST_ERR` 合并：

```bash
ASK_FAIL='failed to write boot loader configuration|'
ASK_FAIL="${ASK_FAIL}Please answer .yes. or .no.|"
ASK_FAIL="${ASK_FAIL}请回答 .yes. 或 .no."
readonly ASK_FAIL
readonly INST_ERR="${INST_FAIL}|${RPM_FAIL}|${ASK_FAIL}"
```

`trap` 与 rpm 事务规则都覆盖不到这条路径：前者只捕获 kickstart 自身脚本的退出，后者只匹配 scriptlet 报错，而 anaconda 自己抛出的异常两者都不产生。问句按中英文各留一条模式，避免安装界面语言或 TUI/文本模式差异导致漏判。

#### 9.3.6 安装腿失败时跳过启动腿

安装失败后磁盘不可引导，继续执行 `boot_run()` 只会在空盘上耗尽
`--boot-timeout`，并把一次失败拖成两次等待。判定侧在安装腿失败后为该轮
置 `skip` 标记：启动腿输出 `not ok`（保留 TAP 编号连续性）与
`skipped: install failed`，manifest 记 `boot=skip`，不再启动 QEMU。

#### 9.3.7 长耗时阶段必须回显进度

无头验收只读串口日志，安装与启动两条腿在失败前可能静默数十分钟，CI 日志
里看不到任何推进迹象。判定侧在等待循环内每 30 秒打印一次当前轮次、已耗时
与该日志最后一条非空行（剥除 ANSI 序列与回车覆盖），使「慢」与「卡死」在
日志中可区分，也便于在超时前终止明显走偏的运行。进度回显只读日志，不参与
判定。

#### 9.3.8 图形会话需要 DRM/KMS 设备

安装成功只证明用户态可引导；UKUI 会话还要求 lightdm 能拿到一个 DRM/KMS 节点。本项目内核基线 `arch/x86/configs/x86_64_defconfig` 只启用 `CONFIG_DRM_VIRTIO_GPU=y`，未启用 `DRM_BOCHS`，也没有 `FB_VESA`；`openeuler_defconfig` 中的 `DRM_BOCHS=m` 不参与本项目的 x86_64 构建（spec 以 `make defconfig` 加 `airy_defconfig` 片段配置）。

缺省 std VGA 因此没有驱动，`/dev/dri/card0` 不会出现，T1 图形会话必败。两种架构都接入 virtio-gpu：

| 架构 | QEMU 参数 | 说明 |
|------|-----------|------|
| x86_64 | `-vga virtio` | 替换缺省的 std VGA，而不是并列追加第二个显示设备 |
| aarch64 | `-machine virt -device virtio-gpu-pci` | `virt` 机型没有缺省 VGA，直接追加 PCI 显示设备 |

`DRM_VIRTIO_GPU` 的 Kconfig 依赖为 `DRM && VIRTIO_MENU && MMU`，并 `select VIRTIO`、`DRM_KMS_HELPER`、`DRM_GEM_SHMEM_HELPER`、`VIRTIO_DMA_SHARED_BUFFER`；这些在基线配置中均已满足，无需追加片段。

#### 9.3.9 安装器 chroot 内没有 systemd 总线

`%post` 运行在目标系统的 chroot 里，此时 systemd 尚未启动、`/run/systemd/system`
不存在。`systemctl` 的单元文件类动词（`set-default`、`enable`、`disable`、`mask`）
会尝试连接总线并以非零码失败；不同 systemd 版本对此的退出码与报错并不一致，
既可能让 `set -e` 中断安装，也可能静默留下未生效的配置。规则：

| 约束 | 做法 |
|------|------|
| 单元文件动词 | 一律显式 `systemctl --root=/ <verb> ...`，走离线（文件）语义，不依赖总线 |
| 默认 target | 由各剖面 kickstart 唯一设定（工作站 `graphical.target`、最小化 `multi-user.target`），`airymaxos-release` 的策略脚本不重复设定（SSoT） |
| 成功判据 | 不看 `systemctl` 退出码，看落盘事实：`readlink -f /etc/systemd/system/default.target` 必须指向 `/usr/lib/systemd/system/<target>`，否则 `fail default-target` |
| `daemon-reload` | 总线动词，对尚未启动的已安装系统没有意义，`%post` 不调用 |

`set-default` 工具退出码不可信时先回显 `AIRYMAX-INSTALL-NOTE set-default rc=N`，
再以符号链接判定，使「工具语义差异」与「真实失败」在串口上可区分。

---

## 10. 错误处理

> **口径（2026-12-10）**：0.0.5 没有自研安装器的 C 代码，也没有 `AIRY_INST_*`
> 错误码。实际失败判据是 `%post` 的 `airy_fail` 断言加串口 `AIRYMAX-*` 标记
> （§6.2、§9.3）。§10.1 中 Secure Boot 与 PMEM 两行、§10.2/§10.3 全部为
> **规划态（0.0.5 未实装）**。

### 10.1 安装失败处理

| 错误场景 | 处理方式 |
|---------|---------|
| 磁盘空间不足 | 提示用户调整分区 |
| 网络不可用 | 安装中止并提示检查网络；ISO 内离线仓库（`/airymax/Packages`，cost=1）只承载 `airymaxos-*` 自有包，基础用户空间与 UKUI 闭包来自 kickstart 声明的 openEuler 网络仓库，完整离线闭包随 M-12 落地 |
| Secure Boot 校验失败 | 提示用户禁用 Secure Boot 或注册密钥 |
| 包签名验证失败 | 中止安装，提示仓库损坏 |
| GRUB 安装失败 | 回滚分区变更，提示用户手动安装 |
| PMEM 配置失败（**规划态**） | 目标为跳过 PMEM 挂载并继续（降级模式） |

### 10.2 错误码定义（**规划态（0.0.5 未实装）**）

以下错误码是目标契约，0.0.5 的安装器（Anaconda）不引用它们；installer 子系统
错误码遵循 ErrorCodeSystem，定义于 [SC] 共享契约层：

```c
#define AIRY_INST_EDISK      (-940)  /* 磁盘错误 */
#define AIRY_INST_EPART      (-941)  /* 分区错误 */
#define AIRY_INST_EBOOT      (-942)  /* 引导加载器错误 */
#define AIRY_INST_ENET       (-943)  /* 网络错误 */
#define AIRY_INST_EPKG      (-944)  /* 包安装错误 */
#define AIRY_INST_ESIGN     (-945)  /* 签名校验失败 */
#define AIRY_INST_ESECURE   (-946)  /* Secure Boot 错误 */
#define AIRY_INST_ETPM      (-947)  /* TPM 错误 */
#define AIRY_INST_EPMEM     (-948)  /* PMEM 配置错误 */
#define AIRY_INST_EKICKSTART (-949) /* kickstart 解析错误 */
```

### 10.3 集中错误处理（**规划态（0.0.5 未实装）**）

目标形态的自研安装器代码采用 `goto out_free_xxx` 集中错误处理
（OS-KER-003/004）。0.0.5 没有这份 C 代码，失败即由 `set -eu` 加 `trap`
把节区失败转成串口标记：

```c
int airy_installer_run(struct install_config *cfg)
{
    struct install_ctx *ctx;
    int err;

    ctx = installer_alloc_ctx();
    if (!ctx)
        return -ENOMEM;

    err = installer_init_network(ctx, cfg);
    if (err)
        goto out_free_ctx;

    err = installer_partition_disk(ctx, cfg);
    if (err)
        goto out_free_network;

    err = installer_install_packages(ctx, cfg);
    if (err)
        goto out_free_partition;

    err = installer_configure_grub(ctx, cfg);
    if (err)
        goto out_free_packages;

    err = installer_enable_services(ctx, cfg);
    if (err)
        goto out_free_grub;

    err = installer_create_snapshot(ctx);
    if (err)
        goto out_free_services;

    pr_info("agent-linux: 安装完成\n");
    return 0;

out_free_services:
    installer_release_services(ctx);
out_free_grub:
    installer_release_grub(ctx);
out_free_packages:
    installer_release_packages(ctx);
out_free_partition:
    installer_release_partition(ctx);
out_free_network:
    installer_release_network(ctx);
out_free_ctx:
    kfree(ctx);
    return err;
}
```

---

## 11. 五维原则映射

| 原则 | 在安装器设计中的体现 |
|------|---------------------|
| **S-4 涌现性管理** | 两个剖面覆盖基线/工作站（三模式与五种场景为规划态） |
| **C-2 增量演化** | kickstart 模板按版本演进 |
| **E-1 安全内生** | 0.0.5 沿用底座 shim 签名链并做 ESP 品牌化；自签、GPG 与 TPM 度量属**规划态** |
| **E-3 资源确定性** | 0.0.5 保证 `/data` 独立与 `persist` 判据；PMEM/CXL/大页属**规划态** |
| **E-6 错误可追溯** | 安装日志全程记录 + 分级错误码 |
| **E-7 文档即代码** | kickstart 配置即安装契约文档 |
| **E-8 可测试性** | 自动化无人值守安装 + 测试矩阵 |
| **K-2 接口契约化** | kickstart 是安装接口契约 |
| **IRON-9 v3 [IND]** | 安装器独立于 agentrt |

---

## 12. IRON-9 v3 同源映射

| 组件 | agent-linux（[IND]） | agentrt（[IND]） |
|------|--------------------------|------------------|
| 安装器 | Anaconda + kickstart（实装） | 无（用户态运行时） |
| 引导加载器 | 底座 shim + GRUB2（实装） | 无 |
| cloud-init | 无（**规划态**） | 无 |
| ISO | 实装；QCOW2 属于**规划态** | 无 |
| Secure Boot | 底座签名链（实装）；自签属**规划态** | 无 |
| TPM 度量 | 无（**规划态**） | 无 |

agent-linux 的安装器与 agentrt 完全独立（[IND] 完全独立层），各自演进。

---

## 13. 相关文档

- `190-distribution/README.md`（发行版管理主索引）
- `190-distribution/01-rpm-packaging.md`（RPM 打包设计）
- `190-distribution/02-dnf-repo-design.md`（dnf 仓库设计）
- `190-distribution/04-update-mechanism.md`（更新机制设计）
- `100-operations/README.md`（部署运维）
- `110-security/README.md`（Secure Boot 与 TPM）
- `170-performance/02-memory-performance.md`（PMEM/CXL 分区）
- `agent-linux` 仓 `tools/flash/README.md`（介质写入的操作权威源，§7.3 只定设计）

---

## 14. 参考材料

- Anaconda 安装器文档
- pykickstart 项目
- GRUB 2 手册
- UEFI Secure Boot 规范
- TPM 2.0 规范
- Btrfs 文件系统手册
- cloud-init 项目
- mkisofs / xorriso 文档
- qemu-img 工具文档
- 主流 Linux 发行版安装器实践

---

## 15. 版本演进

| 版本 | 安装模式 | 分区 | 引导 | kickstart | 备注 |
|------|---------|------|------|-----------|------|
| 0.0.4 | 无人值守 | 系统/数据双分区（§3.6） | GRUB + ESP 品牌化 | 选盘器嵌入 | 285H 实机验收 |
| 0.0.5 | 无人值守（最小/工作站两剖面） | ext4 系统/数据双分区（§3.6） | 底座 shim + ESP 品牌化 | 选盘器嵌入 + mkksiso 注入 | 口径对齐源码树；三模式/Btrfs/LVM/SB 自签/TPM/PMEM 标为规划态 |
| 0.1.1 | 设计 | — | — | — | 仅文档 |
| 1.0.1 | 三模式 | Btrfs/LVM | GRUB + SB + TPM | 完整 | 开发 |
| 1.1.0 | + Cloud | + RAID | + Measured Boot | + 模板 | 云环境 |
| 2.0.0 | + Container | + OverlayFS | + AI 辅助 | + 智能配置 | 完整 |

---

> **文档结束** | agent-linux（AirymaxOS）安装器设计 v1.0.5
