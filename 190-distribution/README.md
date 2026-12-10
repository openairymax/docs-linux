Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# 发行版管理设计
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）发行版管理工程体系主索引——RPM 打包、SBOM 生成、可重现构建、镜像构建、安装程序与发布流程\
> **文档版本**：v1.0.3\
> **最后更新**： 2026-12-10\
> **上级文档**：[AirymaxOS 总览](../README.md)

---

## 1. 模块概述

`190-distribution/` 是 AirymaxOS 文档体系中**操作系统作为产品发布的工程保障**。它继承 Linux 发行版 30+ 年沉淀的发行版管理哲学（版本号 + RPM 包 + ISO 镜像 + 仓库管理 + 签名验证），并在其上扩展智能体操作系统专属的 Agent 应用商店、记忆卷载分发、12 daemon 单元与服务编排包、多架构镜像、可重现构建、SBOM 生成等。

发行版管理不是「打包」的代名词，而是「版本化、可追溯、可验证」的工程体系。AirymaxOS 发行版管理的核心理念是：**每个版本必须可追溯，每个包必须可验证，每个镜像必须可重现构建**。这要求从源码到发布的全链路工程化，而非手工打包。

本模块承担七项核心职责：

1. **RPM 打包**：RPM 打包规范 + spec 模板 + GPG 签名 + `airymaxos-system` 编排包（12 daemon 单元）。
2. **dnf 仓库设计**：dnf 仓库分层（stable/testing/nightly）+ metadata 生成。
3. **安装程序**：三模式安装 + Btrfs 子卷 + LVM + Secure Boot + TPM + kickstart。
4. **更新机制**：内核热更新 + 原子更新 + Btrfs 快照回滚。
5. **可重现构建**：SOURCE_DATE_EPOCH + 编译器确定性标志 + 全产物可重现构建。
6. **SBOM 生成**：软件物料清单生成 + 供应链安全 + 跨架构验证。
7. **会话入口**：引导期 TUI/GUI 选择 + 运行期双向切换 + 注销回退。

---

## 2. 技术选型声明

agent-linux v1.0 在内核调度、IPC 传输、安全钩子、内存分配与同源代码共享五个维度做出**不可妥协**的技术选型。本目录所有打包与发布流程必须以本声明为基线——RPM 包不得依赖 sched_ext / page flipping / BPF LSM / DMA 一致性内存。

| # | 技术维度 | 选定方案 | 明确不采用 | 选定理由 |
|---|---------|---------|-----------|---------|
| 1 | **内核调度** | **sched_tac**：复用 Linux 6.6 原生 `SCHED_DEADLINE` / `SCHED_FIFO` / `EEVDF` 调度类，通过 `nice` / `sched_setattr` / `sched_setaffinity` 注入 Agent 感知策略，**不定义新的调度类宏** | **不使用 sched_ext**（不引入 eBPF 调度器、不依赖 `SCHED_EXT=7`、不使用 SCHED_AGENT 宏） | 内核 RPM 包基于 Linux 6.6 主线调度器，发行版无需打包 sched_ext 相关模块 |
| 2 | **IPC 零拷贝** | **IORING_OP_URING_CMD**：通过 io_uring 命令操作码实现内核↔用户态零拷贝传输，registered buffer + mmap 共享页 | **不使用 page flipping**（不交换物理页、不破坏内存布局稳定性） | IPC 模块 RPM 包基于 IORING_OP_URING_CMD，无需 page flipping 兼容代码 |
| 3 | **安全钩子** | **纯 C LSM**：以纯 C 实现的 Linux Security Module（`airy_lsm`），通过 `security_hook_list` 注册 | **不使用 BPF LSM**（不依赖 BPF LSM 框架、不通过 eBPF 程序挂载安全钩子） | 安全模块 RPM 包为纯 C LSM，无需打包 BPF LSM 依赖 |
| 4 | **内存分配** | **alloc_pages + mmap**：通过 `alloc_pages` 分配物理页后 `remap_pfn_range` 映射到用户态地址空间 | **不使用 DMA 一致性内存**（不调用 `dma_alloc_coherent`、不依赖硬件一致性缓存） | 内存模块 RPM 包基于 alloc_pages + mmap，跨架构一致 |
| 5 | **同源代码共享** | **IRON-9 v3 四层模型**：[SC] 共享契约层 + [SS] 语义同源层 + [IND] 独立实现层 + [DSL] 降级生存层 | v2 三层模型（升级为 v3，新增 [DSL] 降级生存层） | [DSL] 降级生存层确保 [SC] 损坏时系统仍可降级运行，RPM 包类型安全 |

> 详细技术选型声明见上级文档 [AirymaxOS 总览](../README.md) §2 与 [`10-architecture/10-unify-design.md`](../10-architecture/10-unify-design.md) SSoT 声明。

---

## 3. 文档索引

`190-distribution/` 由 8 个文档构成（含本 README）：

```
190-distribution/
├── README.md                       # 本文件 — 发行版管理主索引（v1.0）
├── 01-rpm-packaging.md             # RPM 打包规范 + spec 模板 + GPG 签名 + 12 daemon 包（v1.0）
├── 02-dnf-repo-design.md           # dnf 仓库设计（分层 stable/testing/nightly + metadata）（v1.0）
├── 03-installer-design.md          # 安装器设计（三模式 + Btrfs + LVM + Secure Boot + TPM）（v1.0）
├── 04-update-mechanism.md          # 更新机制（内核热更新 + 原子更新 + Btrfs 快照回滚）（v1.0）
├── 05-reproducible-build.md        # 可重现构建（SOURCE_DATE_EPOCH + 全产物可重现 + 跨架构）（v1.0）
├── 06-sbom-generation.md           # SBOM 生成（软件物料清单 + 供应链安全 + 跨架构验证）（v1.0）
└── 07-session-entry.md             # 会话入口与模式切换（引导期选择 + 运行期切换 + 注销回退）（v1.0）
```

### 3.1 各文档定位

| 文档 | 核心问题 | 主要产物 |
|------|---------|---------|
| README.md | 发行版管理全貌？ | 6 层分层 + 12 daemon 单元编排 + 技术选型声明 |
| 01-rpm-packaging.md | 包怎么打？ | RPM spec 模板 + GPG 签名 + 12 daemon 包清单 |
| 02-dnf-repo-design.md | 仓库怎么管？ | dnf 仓库分层 + metadata 生成 + 签名 |
| 03-installer-design.md | 系统怎么装？ | 三模式安装 + Btrfs + Secure Boot + kickstart |
| 04-update-mechanism.md | 系统怎么更新？ | 内核热更新 + 原子更新 + Btrfs 快照回滚 |
| 05-reproducible-build.md | 构建怎么重现？ | SOURCE_DATE_EPOCH + 全产物可重现 + 跨架构 |
| 06-sbom-generation.md | 物料清单怎么生成？ | SBOM 生成 + 供应链安全 + 跨架构验证 |
| 07-session-entry.md | 会话入口怎么选与切？ | 引导期选择 + 运行期 TUI↔GUI 切换 + 状态面契约 |

### 3.2 发行版分层

| 层级 | 类型 | 机制 | 范围 |
|------|------|------|------|
| L1 | 版本号 | 语义化版本 + LTS 策略 | 版本管理 |
| L2 | 包格式 | RPM + dnf | 包管理 |
| L3 | 镜像构建 | ISO + QCOW2 + Docker | 镜像分发 |
| L4 | 仓库管理 | dnf 仓库 + 签名 | 软件仓库 |
| **L5** | **Agent 应用商店** | **AirymaxOS 专属** | **Agent 应用分发** |
| **L6** | **记忆卷载分发** | **AirymaxOS 专属** | **记忆卷载包** |

### 3.3 12 daemon 单元与 airymaxos-system 编排包

AirymaxOS 不按 daemon 拆成 12 个 RPM：12 个 daemon 单元与 `agentrt.target`、首启与自检单元同由 `airymaxos-system` 一个包交付。拆包会让单元的 `ExecStart` 与二进制分属两次安装事务，先到的那一半就是开机 203/EXEC——0.0.5 收尾期 `session-choice` 单元先于二进制进镜像，正是这一形态。

| # | 单元 | 二进制 | 对应模块 | 0.0.5 交付 |
|---|------|--------|---------|-----------|
| 1 | `agentrt-macro-superv.service` | `macro_d` | A-ULS | 随包 |
| 2 | `agentrt-logger.service` | `logger_d` | A-ULP | 随包 |
| 3 | `agentrt-config.service` | `config_d` | A-UCS | 随包 |
| 4 | `agentrt-gateway.service` | `gateway_d` | A-IPC | 单元随包，二进制随 0.1.x |
| 5 | `agentrt-sched.service` | `sched_d` | A-ULS/sched_tac | 单元随包，二进制随 0.1.x |
| 6 | `agentrt-vfs.service` | `vfs_d` | services | 单元随包，二进制随 0.1.x |
| 7 | `agentrt-net.service` | `net_d` | services | 单元随包，二进制随 0.1.x |
| 8 | `agentrt-mem.service` | `mem_d` | memory | 单元随包，二进制随 0.1.x |
| 9 | `agentrt-cogn.service` | `cogn_d` | cognition | 单元随包，二进制随 0.1.x |
| 10 | `agentrt-sec.service` | `sec_d` | security | 单元随包，二进制随 0.1.x |
| 11 | `agentrt-audit.service` | `audit_d` | A-UEF/A-ULP | 单元随包，二进制随 0.1.x |
| 12 | `agentrt-dev.service` | `dev_d` | system | 单元随包，二进制随 0.1.x |

二进制未随包时单元不进入开机启用清单（`/usr/lib/airymaxos/boot-set`），首启按 `airyctl` 载荷判据报 `target=absent` 并跳过整栈拉起，不把「这一层还没装」写成一屏 failed。

### 3.4 多架构镜像

| 架构 | 本版交付 | 优先级 |
|------|---------|--------|
| x86_64 | 用户态 + 镜像 + 装机验收 | P0 |
| aarch64 | 用户态 + 镜像 + 装机验收 | P0 |
| riscv64 | 内核包构建；用户态移出本版 | P1 |
| loongarch64 | 内核包构建；无装机验收腿 | P1 |

---

## 4. Airymax Unify Design 映射

Airymax Unify Design 五模块（A-UEF/A-ULP/A-UCS/A-ULS/A-IPC）在发行版管理中的关系如下。发行版管理是 A-UCS 运行时配置打包与 A-ULS 12 daemon 单元编排的主要落地维度。

| Unify 模块 | 全称 | 在本目录的体现 | 对应单元与落点 |
|-----------|------|--------------|---------------|
| **A-UCS** | Unified Configuration Subsystem | 运行时配置落盘、sysctl/JSON 热重载 | `agentrt-config.service` + `/etc/agentrt/agentrt.conf` |
| **A-ULS** | Unified Lifecycle Supervision Framework | 12 daemon 单元编排、Macro-Supervisor 服务单元、8 态生命周期监管服务化 | `agentrt-macro-superv.service` / `agentrt-sched.service` / `agentrt-sec.service` |
| **A-ULP** | Unified Logging and Printk Subsystem | Logger Daemon 单元、128B 日志格式配置 | `agentrt-logger.service` + `/etc/agentrt/logger.conf` |
| **A-IPC** | Unified Airymax IPC Fabric | Agent 网关单元、IPC Ring Buffer 配置 | `agentrt-gateway.service` |
| **A-UEF** | Unified Error and Fault Framework | 错误码 [SC] 头文件打包（`error.h`）、审计单元 | `agentrt-audit.service` |

### 4.1 A-UCS 运行时配置打包

A-UCS 的运行时配置不是 `airy_defconfig`（那是内核构建配置，随内核源码树管理），而是 `/etc/agentrt/` 下的三份文件。它们由 `airymaxos-system` 以 0640 落盘，没有独立的配置包：

```bash
# 配置文件随 airymaxos-system 安装
rpm -ql airymaxos-system | grep '^/etc/agentrt/'

/etc/agentrt/agentrt.conf          # 全局共享参数（[SC] 布局项与 [SS] 语义项同处一份）
/etc/agentrt/logger.conf           # Logger Daemon 配置
/etc/agentrt/macro-superv.conf     # Macro-Supervisor 配置
```

`config_d` 以 `--root /etc/agentrt` 读取全局配置，文件缺失时拒绝启动；覆盖顺序为 `agentrt.conf` → `<daemon>.conf` → `conf.d/NN-*.conf`。

### 4.2 A-ULS 12 daemon 单元编排

12 个 daemon 各对应一个 `.service`，全部由 `airymaxos-system` 安装到 `/usr/lib/systemd/system/`，并由 `agentrt.target` 以 `Requires=` 聚合：

```bash
# systemd 服务单元示例
/usr/lib/systemd/system/agentrt-macro-superv.service
/usr/lib/systemd/system/agentrt-logger.service
/usr/lib/systemd/system/agentrt-sched.service
# ... 共 12 个 daemon 服务单元
```

哪些单元开机即跑不由 preset 决定：`90-airymax.preset` 把自有单元逐个 disable，启用位由 `/usr/lib/airymaxos/boot-set` 一份清单表达，装机与升级读同一路径。二进制尚未随包的单元（0.1.x 的九个 daemon）不进入该清单。

A-ULS 的双 Supervisor 模型在发行版中体现为：内核 Micro-Supervisor（冷酷执法，纯 C LSM 模块随内核 RPM）+ 用户态 Macro-Supervisor（温情裁决，`agentrt-macro-superv.service` 单元，二进制 `macro_d`）。Macro-Supervisor 单点故障时，内核 watchdog 直接重启。

### 4.3 12 daemon 与sched_tac 调度

12 daemon 的调度策略由sched_tac 承载（**不使用 sched_ext**）：

- `agentrt-sched`：通过 `sched_setattr` / `sched_setaffinity` 注入 Agent 感知策略
- `agentrt-cogn`：CoreLoopThree kthread 使用 SCHED_DEADLINE（实时确定性）
- `agentrt-macro-superv`：使用 SCHED_FIFO（高优先级监管）
- 其余 daemon：使用 EEVDF（Linux 6.6 默认）

### 4.4 同源 agentrt 版本管理（IRON-9 v3）

发行版管理遵循 **IRON-9 v3 四层模型**与 agentrt 版本管理同源：[SC] 共享头文件打包（`kernel/include/uapi/linux/airymax/` 12 个头文件随内核 RPM 分发），[SS] 语义同源（版本号策略协同），[IND] 各自独立实现（agentrt 用户态版本 ↔ AirymaxOS 发行版版本），[DSL] 降级生存块（#ifdef AIRY_SC_FALLBACK）。

---

## 5. 相关文档

### 5.1 上级与架构文档
- [AirymaxOS 总览](../README.md) —— 文档体系顶层纲领（v1.0）
- [10-architecture/10-unify-design.md](../10-architecture/10-unify-design.md) —— Airymax Unify Design 总纲（五模块 SSoT）
- [10-architecture/06-iron9-shared-model.md](../10-architecture/06-iron9-shared-model.md) —— IRON-9 v3 四层模型

### 5.2 模块与构建文档
- [20-modules/02-services.md](../20-modules/02-services.md) —— services 子仓（12 daemon）
- [20-modules/11-unified-config.md](../20-modules/11-unified-config.md) —— A-UCS 统一配置（airy_defconfig）
- [20-modules/09-kernel-agent-supervisor.md](../20-modules/09-kernel-agent-supervisor.md) —— A-ULS Micro-Supervisor
- [20-modules/10-user-supervisor-daemon.md](../20-modules/10-user-supervisor-daemon.md) —— A-ULS Macro-Supervisor
- [70-build-system/README.md](../70-build-system/README.md) —— 构建系统（Kbuild + Kconfig + RPM spec）

### 5.3 关联模块文档
- [100-operations/README.md](../100-operations/README.md) —— 部署运维
- [120-development-process/README.md](../120-development-process/README.md) —— 开发流程（稳定版维护）
- [160-compatibility/README.md](../160-compatibility/README.md) —— 兼容性管理（ABI + 跨发行版）
- [110-security/README.md](../110-security/README.md) —— 安全加固（Secure Boot + TPM + GPG 签名）
- [50-engineering-standards/07-maintainers-and-governance.md](../50-engineering-standards/07-maintainers-and-governance.md) —— 维护者治理

### 5.4 参考材料
- Linux 6.6 RPM 打包规范
- dnf 包管理器 + ISO 9660 镜像标准
- Reproducible Builds 项目 + SPDX/CycloneDX SBOM 标准
- agentrt 版本管理规范

---

## 6. 版本历史

| 版本 | 日期 | 变更 |
|------|------|------|
| 0.1.1 | 2026-07-13 | 初始版本，5/5 文档完成（RPM + dnf 仓库 + 安装器 + 更新 + 可重现构建） |
| v1.0 | 2026-07-17 | 升级为 v1.0：新增sched_tac 技术选型声明（不使用 sched_ext）；IORING_OP_URING_CMD（不使用 page flipping）；纯 C LSM（不使用 BPF LSM）；alloc_pages + mmap（不使用 DMA 一致性内存）；IRON-9 v3 四层模型（新增 [DSL] 降级生存层）；新增 12 daemon RPM 包清单（agentrt-macro-superv / agentrt-logger / agentrt-config / agentrt-gateway / agentrt-sched / agentrt-vfs / agentrt-net / agentrt-mem / agentrt-cogn / agentrt-sec / agentrt-audit / agentrt-dev）；补全 06-sbom-generation.md 文档索引；新增 Airymax Unify Design 五模块映射（A-UCS airy_defconfig 打包 / A-ULS 12 daemon systemd 服务打包） |
| v1.0.1 | 2026-07-21 | 版本号统一：按 IRON-7 铁律，所有文档版本号统一为 v1.0.1（禁止 v1.0/v1.1/v1.1.1/v1.2/v2.0 中间过渡版本） |
| v1.0.2 | 2026-11-23 | 新增《会话入口与模式切换》，覆盖引导期选择、运行期切换、注销回退与状态面契约 |
| v1.0.3 | 2026-12-10 | 按源码实测校正交付形态：12 daemon 由 `airymaxos-system` 单包交付（非 12 个独立 RPM）；删除不存在的 `agentrt-config` 包与 `/etc/agentrt/airy_defconfig`，改为 `/etc/agentrt/{agentrt,logger,macro-superv}.conf`；架构表改为 x86_64/aarch64 用户态与 riscv64/loongarch64 内核包 |

---

> **文档结束** | 发行版管理模块 v1.0.3 | 共 8 文档 | 维护者：开源极境工程与规范委员会 | 每个版本必须可追溯，每个包必须可验证
