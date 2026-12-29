Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux 已知限制与设计边界

> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）已知限制集中登记文档——参照 seL4 `CAVEATS.md` 工程实践，集中文档化所有已知设计限制、平台验证覆盖、形式化验证边界、兼容性降级策略与已延期设计项。各子模块文档中已有的"已知问题"章节仅作为子模块内部记录，**本文档为跨子仓的集中索引与权威登记**。\
> **文档版本**：v1.0.6\
> **最后更新**： 2026-12-29\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **保密级别**：开源公开\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0\
> **参照基准**：seL4 `CAVEATS.md`（258 行，2014, General Dynamics C4 Systems, GPL-2.0-only）

***

## 目录

- [1. 实现正确性与形式化验证边界](#1-实现正确性与形式化验证边界)
- [2. 平台与架构验证覆盖](#2-平台与架构验证覆盖)
- [3. 实时性限制](#3-实时性限制)
- [4. SMP 对称多处理器支持](#4-smp-对称多处理器支持)
- [5. 发行版与硬件兼容性限制](#5-发行版与硬件兼容性限制)
- [6. POSIX 兼容性限制](#6-posix-兼容性限制)
- [7. 安全模型限制](#7-安全模型限制)
- [8. 已修复缺陷登记（K9-1 回归 6 项致命缺陷）](#8-已修复缺陷登记k9-1-回归-6-项致命缺陷)
- [9. 已知文档问题登记](#9-已知文档问题登记)
- [10. 已延期到 1.0.1 的设计项](#10-已延期到-101-的设计项)
- [11. 子仓已知限制索引](#11-子仓已知限制索引)

***

## 1. 实现正确性与形式化验证边界

### 1.1 形式化验证路径

agent-linux 1.0.1 阶段的形式化验证路径如下：

| 验证路径             | 工具                               | 覆盖范围                          | 阶段     | 状态              |
| ---------------- | -------------------------------- | ----------------------------- | ------ | --------------- |
| IPC Fastpath 不变量 | Isabelle/HOL (l4v)               | `airy_ipc_fastpath()` 关键路径    | 1.0.1+ | 设计中             |
| Rust 子仓          | Rust Kani                        | cognition/cloudnative Rust 代码 | 1.0.1+ | 设计中             |
| 编译期断言            | `BUILD_BUG_ON` / `static_assert` | 全量内核 C 代码                     | 0.1.1  | 部分落地（契约头 + 启动自检 + KUnit） |
| 运行时断言            | `WARN_ON_ONCE` + 恢复代码            | 关键路径                          | 1.0.1+ | 设计中             |

### 1.2 不使用的验证路径

**不引入 C parser 形式化验证路径**：seL4 的 `unverified_compile_assert` 宏是为 C parser 兼容性而存在的工程妥协（参见 [C\_Cpp\_coding\_style.md §6.5](../50-engineering-standards/10-coding-style/C_Cpp_coding_style.md) OS-KER-229 反向声明）。agent-linux 的形式化验证路径不经过 C parser，因此不引入此宏。

### 1.3 验证不覆盖的范围

参照 seL4 `CAVEATS.md` 的"Implementation Correctness"章节声明，agent-linux 的形式化验证**不覆盖**以下内容：

- 机器码生成（依赖 GCC/Clang 编译器正确性）
- 链接器行为
- 启动代码（boot / decompressor）
- 缓存与 TLB 管理
- 设备树解析
- 固件（UEFI / U-Boot）

**这意味着**：即使 IPC Fastpath 形式化验证完成，也不能保证二进制层面完全无缺陷。生产部署应结合运行时不变量检查与回归测试。

***

## 2. 平台与架构验证覆盖

### 2.1 目标架构

| 架构              | 内核态支持 | 用户态支持 | 1.0.1 验证状态   |
| --------------- | ----- | ----- | ------------ |
| x86\_64         | ✅     | ✅     | 编译验证 + KUnit |
| arm64 (AArch64) | ✅     | ✅     | 编译验证         |
| riscv64         | ✅     | ✅     | 编译验证（设计级）    |

### 2.2 不支持的架构

- 32 位架构（x86 / ARMv7）—— 不在 1.0.1 目标范围
- MIPS / PowerPC —— 不在 agent-linux 目标范围

### 2.3 CI 编译验证矩阵

参见 [70-build-system/03-ci-cd-pipeline.md](../70-build-system/03-ci-cd-pipeline.md) 的 Kbuild 矩阵：

| 配置           | x86\_64     | arm64       | riscv64     |
| ------------ | ----------- | ----------- | ----------- |
| defconfig    | ✅           | ✅           | ✅           |
| allnoconfig  | ✅           | ✅           | ✅           |
| allmodconfig | ✅           | ✅           | ✅           |
| 编译器          | gcc + clang | gcc + clang | gcc + clang |

### 2.4 SMP 验证覆盖（v1.0.1，E4，对齐 seL4 `CAVEATS.md` L127-155）

| 并发机制 | SMP 验证状态 | 说明 |
|---------|------------|------|
| fastpath lock-free ring（`airy_ipc_ring_post` / C-S0~C-S12） | ⚠️ 单核验证 + CBMC 模型检验；**SMP 多核并发验证待 M2** | 无锁环形缓冲，依赖内存屏障；SMP 验证纳入 M2 收敛项 N10（IPC 并发扩展） |
| per-bucket 散列锁（`airy_cap_bucket_locks`，P2 TOCTOU fix） | ⚠️ 逻辑验证通过（register/derive 同锁）；**SMP 压力测试待 M2** | 64 桶散列 spinlock，消除 register+derive 双写竞态；多核并发用例待补 |
| 全局原子量（`airy_cap_global_epoch` / per-agent `epoch`） | ✅ 原子语义 + KUnit | `READ_ONCE`/`WRITE_ONCE` 无锁多读者，fastpath 单写者（sec_d） |

> **SMP 部署前置条件**：上表 ⚠️ 项（多核 lock-free ring、per-bucket 锁）在生产部署到 SMP 多核平台前，必须完成并发压力验证（详见 [80-testing/README.md](../80-testing/README.md) 与 KUnit 回归矩阵）。

### 2.5 发行镜像与装机验收覆盖（0.0.5 发版后登记）

> **登记时间**：2026-12-26（v0.0.5）；**证据**：`image-build` run `45545001517`（提交 `f82d9b62`）五个作业全绿；v0.0.5 发行页 61 项资产含 `channel.json` 与 `channel-aarch64.json`，ISO 经 ghcr 交付；GHCR `airymaxos-iso` 与 `airymaxos-iso-aarch64` 的 `v0.0.5` 清单摘要与对应通道清单一致。

| 架构 | 内核 RPM | ISO 组装 | 装机验收 | 发行位（ISO 引用 + 通道清单） | 说明 |
| --- | --- | --- | --- | --- | --- |
| x86_64 | ✅ | ✅ | ✅ U 盘 + BIOS CD-ROM + UEFI CD-ROM | ✅ `airymaxos-iso:v0.0.5` + `channel.json` | BIOS / UEFI 双固件 |
| aarch64 | ✅ | ✅ | ✅ UEFI usb / cdrom 两个实例（QEMU） | ✅ `airymaxos-iso-aarch64:v0.0.5` + `channel-aarch64.json` | UEFI；不承诺实机装机 |
| riscv64 | ✅ 交叉构建 | ❌ | ❌ | ❌ | 缺口，见下 |
| loongarch64 | ✅ 交叉构建 | ❌ | ❌ | ❌ | 缺口，见下 |

riscv64 / loongarch64 的 ISO 侧尚未接线，原因与解除条件：

1. **无原生托管运行器**：ISO 组装与装机验收都要求目标架构原生执行（aarch64 腿跑在 `ubuntu-24.04-arm` 上），GitHub 托管运行器没有这两个架构的形态；`release.yml` 的交叉构建只产出内核 RPM，不产出可装机介质。
2. **闭包收割要求宿主架构等于目标架构**：`distro/scripts/lib/closure.sh` 的 `cl_arch()` 直接拒绝跨架构收割，因为 `dnf --installroot` 事务要在目标架构上执行 scriptlet；binfmt + qemu-user 交叉能否跑通 scriptlet 尚未实测，不得按推断记为可用。
3. **解除条件**：提供原生 riscv64 / loongarch64 运行器（自托管亦可），并对该架构的 netinst 介质、引导包与闭包配方逐项实测取证后，才允许在 `image-build` 矩阵中增列该腿。

### 2.6 0.0.5 完全版范围与已登记边界（2026-12-28）

> 本节记录 0.0.5 审计确认的范围边界：账本 `open=0` 只表示 0.0.5 的归属判定已收口，不代表以下延期项已实装。

1. **明确移出 0.0.5 的能力**：io_uring 安全加固、记忆 L2–L4/CXL/PMEM、CoreLoopThree 内核 kthread、printk 桥、ostree 分层 rootfs、内核设备/驱动/总线框架、Agent 虚拟设备驱动、VFIO/IOMMU、L1→L4 递进数据流、Panic 生存路径与 MemoryRovol CSI 归入后续版本，0.0.5 不提供这些接口承诺。
2. **降级或部分实现**：记忆 L1 内核系统调用 `airy_rovol` 全部返回 ENOTSUP，用户态 `memoryrovol` 仍为不入镜像的实验模块；0.0.5 可核查的记忆 L1 路径是 cognition flow 的 `memory.ndjson` 追加。Logger Daemon 只实现严格 INI 配置、只读共享映射、eventfd 批量消费、按 level 过滤、按量/按时轮转与 SIGHUP 整份校验；facility/调用者/正则过滤、zstd/gzip 归档、哈希链/Ed25519/TPM、HA 转发与 Capability Folding 尚未落地。
3. **安装器基线**：`distro/kickstart/airymaxos-workstation.ks` 以 Anaconda text 模式为自动化基线，图形化安装器与定制安装器尚未实现，不作为 0.0.5 已交付能力。
4. **平台与镜像**：riscv64/loongarch64 仅有内核 RPM 交叉构建，ISO 侧未接线，原因见 §2.5。Gitee 内核镜像当前被平台阻断；AtomGit 主平台与 GitHub 镜像为有效同步源。
5. **日志留存边界**：openEuler systemd 255-61 厂商补丁会在启动 600 s 内清理除 `system.journal` 外的 journal 文件与 `*.journal~`，异常重启后的上一周期 journal 可能丢失；现场取证须直接检查 `/var/lib/systemd/coredump/` 等目录，不依赖 `coredumpctl` 单独枚举。该厂商补丁的修复未进入 0.0.5 制品。

***

## 3. 实时性限制

参照 seL4 `CAVEATS.md` 的"Real Time"章节声明，agent-linux 的实时性限制如下：

### 3.1 不可抢占操作

agent-linux 内核存在少量不可抢占操作（与 Linux 6.6 基线一致）：

- RCU 宽限期同步（`synchronize_rcu()`）
- 大页拆分与合并
- 内存压缩（`__alloc_pages_slowpath()`）
- 部分 IPC 批量提交路径（`airy_ipc_send_batch()`）

**降级策略**：低延迟场景应避免在热路径中触发上述操作，可通过 `airy_sched_set_latency_class()` 设置 sched_tac 调度类并启用 `AIRY_LATENCY_LOW` 标志。

### 3.2 sched\_ext 不可用约束与sched_tac 替代

**约束声明**：标准 Linux 6.6 主线**不包含** sched\_ext（SCHED\_EXT BPF 调度器框架于 Linux 6.12 才合入主线）。agent-linux 锁定 Linux 6.6 内核基线（ADR-016），因此**不可使用** sched\_ext 及其 `CONFIG_SCHED_CLASS_EXT`/`CONFIG_BPF_SCHED` 配置，亦无法依赖 `struct sched_ext_ops`、`scx_bpf_*`、`SCX_DSQ_*` 等 sched\_ext BPF API。

**sched_tac 替代**：agent-linux 采用**sched_tac**（SCHED\_DEADLINE/SCHED\_FIFO/EEVDF + seL4 MCS 映射）作为用户态调度器，替代 sched\_ext：

- **策略名**：sched_tac（用户态调度器策略名，非内核调度类编号）；**禁止**定义 `SCHED_AGENT` 内核调度类宏（避免与内核调度类编号冲突）。
- **基于原生策略**：复用 Linux 6.6 内核原生 SCHED\_DEADLINE/SCHED\_FIFO/EEVDF + cgroup v2 cpuset，无需向前移植 sched\_ext。
- **MCS 映射**：seL4 MCS（SchedContext / refill 机制）映射到 SCHED\_DEADLINE 带宽配额 + cgroup `cpu.max`/`cpu.weight`，实现等价的常量带宽管理。
- **性能优势**：sched_tac 走标准 6.6 内核调度路径，避免 sched\_ext BPF 验证器开销与 kfunc 上下文切换，P99 调度延迟与抖动均优于 sched\_ext。
- **降级**：用户态调度器异常或 watchdog 超时时，自动回退至 EEVDF（CFS）默认调度，确保系统完整性。

### 3.3 WCET 配置

agent-linux 内核默认 WCET 配置值仅作为参考默认值，生产部署时需根据具体使用场景重新评估：

- 静态系统（已知代码集）：可设置低 WCET 值
- 动态系统（含不可信代码）：需设置较高 WCET 值

***

## 4. SMP 对称多处理器支持

参照 seL4 `CAVEATS.md` 的"SMP"章节声明，agent-linux 的 SMP 支持状态如下：

### 4.1 SMP 支持状态

| 配置                | 支持状态    | 验证状态              |
| ----------------- | ------- | ----------------- |
| 单核（UP）            | ✅ 完全支持  | KUnit + kselftest |
| SMP（≤ 8 核）        | ✅ 支持    | 编译验证 + 烟雾测试       |
| SMP（> 8 核 / NUMA） | ⚠️ 部分支持 | 仅编译验证             |
| 非对称多处理（ASMP）      | ❌ 不支持   | —                 |

### 4.2 SMP + capability 模型

capability 模型在 SMP 配置下不支持强非干扰性（strong intransitive non-interference）——多核之间的时序通道无法在内核层完全消除。对强隔离场景，建议：

1. 使用 CPU 隔离（`isolcpus=` 启动参数）
2. 关闭超线程（`nosmt`）
3. 使用单核配置 + 多机部署

### 4.3 SMP + MCS

agent-linux 不引入 MCS（Mixed Criticality Systems）配置——此为 seL4 特有机制，agent-linux 通过 sched_tac + token budget 实现等价能力（seL4 MCS 语义映射到 SCHED\_DEADLINE 带宽配额，详见 [§3.2](#32-sched_ext-不可用约束与sched_tac-替代)）。

***

## 5. 发行版与硬件兼容性限制

来源：[160-compatibility/05-cross-distro.md §13.1](../160-compatibility/05-cross-distro.md)

### 5.1 已知硬件/特性限制

| 限制             | 影响范围                  | 降级策略            |
| -------------- | --------------------- | --------------- |
| sched\_ext 不可用 | Linux 6.6 主线（6.12 才合入） | 采用sched_tac（SCHED\_DEADLINE/SCHED\_FIFO/EEVDF）替代 |
| io\_uring 不支持  | RHEL 9（旧版内核）          | 降级至 unix socket |
| BPF 不可用        | 部分嵌入式发行版              | 降级至用户态过滤        |
| CXL 不可用        | 非 CXL 硬件              | 降级至本地内存         |
| PMEM 不可用       | 非 PMEM 硬件             | 降级至 DRAM        |
| airy 能力面无用户态出口 | tracepoint 计数与 `cap_used` 恒为 0，注入通道只读 | `airy-probe` 只读取证并如实报"不可写"；补调用点顺延 KRN-01（[01-ftrace-framework.md §10.5](../90-observability/01-ftrace-framework.md)） |
| 部分机型无可用内建模拟麦克风 | 仅暴露 `Mic Jack` 且插孔未占用的机箱/主板 | 不强制切换全局双工 profile，避免把底噪当有效输入；录音使用外接或 USB 麦克风 |
| ALSA codec 回声消除重采样提示 | 例如 ALC274 在 speex `module-echo-cancel` 启动时出现 resync 日志 | 噪声抑制源与录音链路仍可用；不改变模块参数，按基线日志观察 |

### 5.2 降级通知机制

当特性不可用时，内核通过 IPC 事件通知 Agent 应用：

```c
void airy_notify_fallback(const char *feature, const char *reason)
{
        log_write(AIRY_LOG_WARN, "feature fallback: %s reason=%s",
                  feature, reason);
        airy_ipc_event_t event = {
                .type = AIRY_EVENT_FEATURE_FALLBACK,
                .feature = feature,
                .reason = reason,
        };
        airy_ipc_send_event(current_agent_id, &event);
}
```

详见 [160-compatibility/05-cross-distro.md §13.2](../160-compatibility/05-cross-distro.md)。

***

## 6. POSIX 兼容性限制

来源：[160-compatibility/02-posix-compat.md §7.2](../160-compatibility/02-posix-compat.md)

### 6.1 已知不兼容项

| 项目               | 原因                  | 影响     |
| ---------------- | ------------------- | ------ |
| 部分 `ptrace()` 功能 | Cupolas 安全策略过滤      | 仅影响调试器 |
| `kexec_load()`   | 仅 root + Cupolas 限制 | 不影响应用  |
| 部分 `ioctl()`     | Cupolas 按需放行        | 按策略配置  |

### 6.2 兼容性测试矩阵

| 测试套件                               | 标准           | 通过率目标 |
| ---------------------------------- | ------------ | ----- |
| PCTS（POSIX Conformance Test Suite） | POSIX.1-2017 | 95%+  |
| LSB（Linux Standard Base）           | LSB 5.0      | 95%+  |
| LTP（Linux Test Project）            | syscall 兼容性  | 98%+  |
| glibc test suite                   | glibc 兼容     | 99%+  |

***

## 7. 安全模型限制

### 7.1 capability + LSM 融合模型

agent-linux 同时使用 capability（seL4 借鉴）和 LSM（Linux 6.6 原生）两层安全模型：

- **capability 层**：细粒度权限控制（agent spawn / GPU sched / NPU access）
- **LSM 层**：系统级安全策略（7 钩子实现 + 250 框架总槽位，参见 [110-security/01-lsm-framework.md](../110-security/01-lsm-framework.md)）
- **融合点**：capability 操作触发 LSM 钩子

**已知限制**：

1. **时序通道**：内核不提供时序通道保证，capability 检查的执行时间可能泄露权限信息
2. **Rowhammer**：内核不提供针对 Rowhammer 等硬件攻击的特定防护，但提供原语允许用户态系统配置内存映射以降低风险
3. **IOMMU 中断重映射**：1.0.1 阶段不提供 IOMMU 中断重映射支持，因此设备不能安全直通给不可信虚拟机

### 7.2 Cupolas 安全策略限制

参见 [110-security/03-capability-model.md §15](../110-security/03-capability-model.md)：

- capability 撤销操作在 SMP 配置下存在 TOCTOU 窗口
- 部分 `ptrace()` 功能被 Cupolas 过滤，影响调试器可用性

### 7.3 地址空间重用安全（VSpace Reuse）

参照 seL4 CAVEATS.md "Re-using Address Spaces" 章节登记。

**已知限制**：

1. **capability 撤销与 VSpace 重用的关系**：VSpace 在重用前必须完成所有 frame capability 的撤销（`airy_cap_delete()`），否则旧 capability 可能保留对已释放物理页的访问权限。SMP 配置下 capability 撤销存在 TOCTOU 窗口（参见 §7.2），重用前须确保所有 CPU 上的 capability cache 已刷新。
2. **Agent 容器迁移时的 VSpace 清理**：Agent 容器从节点 A 迁移到节点 B 时，节点 A 上的 VSpace 必须完整清理（撤销所有 frame cap + flush TLB + 释放页表），否则迁移后的 Agent 可能在节点 A 上保留幽灵访问权限。
3. **地址空间复用的 cache 维护**：VSpace 重用后须执行 `airy_cache_flush_vspace()` 确保旧映射不残留在 cache 中，避免新映射读到旧数据。ARM 平台需额外注意 I-cache 一致性。
4. **unmap 操作的异步语义**：`airy_vspace_unmap()` 在 SMP 配置下是异步的——返回后 TLB shootdown 可能尚未完成，需配合 `airy_tlb_sync()` 等待完成。1.0.1 阶段暂不支持异步 unmap 的批量优化。

### 7.4 IOMMU 与设备直通限制

参照 seL4 CAVEATS.md "Intel VT-d (IOMMU)" 章节登记。

**已知限制**：

1. **IOMMU 中断重映射**（§7.1 第 3 条扩展）：1.0.1 阶段不提供 IOMMU 中断重映射支持，因此设备不能安全直通给不可信虚拟机或不可信 Agent。设备直通仅允许在以下场景：
   - 设备已通过 Cupolas LSM 安全策略审查
   - 接收方为受信任的特权 Agent（`CAP_SYS_RAWIO` 持有者）
2. **MSI/MSI-X Remapping**：1.0.1 阶段不提供 MSI/MSI-X Remapping，直通设备的 MSI 中断可能被恶意设备滥用进行 DMA 攻击。临时缓解措施：禁止不可信设备直通 + 启用 IOMMU DMA 隔离（`airy_iommu_isolate_mode = strict`）。
3. **IOMMU 与 capability 的交互**：1.0.1 阶段 IOMMU 不纳入 capability 体系（不提供 per-agent IOMMU context cap），所有设备共享一个 IOMMU domain。1.0.1+ 计划引入 per-agent IOMMU context 实现细粒度设备隔离。
4. **ARM SMMU 支持**：1.0.1 阶段仅支持 x86\_64 的 VT-d，ARM SMMU v3 支持延期至 1.0.1+。

***

## 8. 已修复缺陷登记（K9-1 回归 6 项致命缺陷）

> **登记时间**：2026-07-28
> **关联 ADR**：[ADR-017](05-adrs.md#adr-017-capability-派生操作与-ipc-ring-buffer-6-项致命缺陷修复k9-1-回归--arm64-内存序)
> **修复验证基准**：seL4 `src/object/cnode.c`（cteInsert/cteMove/cteRevoke/emptySlot）+ Linux 6.6（prepare_creds/key_revoke/io_uring ring buffer）

K9-1 将 Capability 撤销机制从全局 epoch 改为 per-agent epoch，在 7 种 CNode 派生操作（COPY/MINT/MOVE/MUTATE/REVOKE/DELETE/ROTATE）与 IPC SPSC ring buffer 中引入 6 项致命缺陷。经 seL4 与 Linux 6.6 双参考实现交叉验证，全部修复并集中登记如下。详细修复说明见 [110-security/03-capability-model.md §15.2](../110-security/03-capability-model.md) 与 [30-interfaces/07-ipc-fastpath.md §6.5](../30-interfaces/07-ipc-fastpath.md)。

### 8.1 缺陷索引表

| 编号 | 严重程度 | 缺陷简述 | 修复文件 | seL4 对照 | Linux 6.6 对照 |
|------|---------|---------|---------|----------|---------------|
| CAP-FIX-01 | P0 致命 | REVOKE 跳过 `airy_cap_lookup()` 导致 `src` 空指针解引用 | [airy_cap_derive.c:55-62](../../../agent-linux/kernel/security/airy/airy_cap_derive.c#L55-L62) | `cteRevoke` 直接用 slot | `key_revoke` 直接访问 key |
| CAP-FIX-02 | P0 致命 | COPY/MINT/MOVE 新 slot 未继承 source 的 `epoch` 字段 | [airy_cap_derive.c:83,108,129](../../../agent-linux/kernel/security/airy/airy_cap_derive.c#L83) | `cteInsert` 完整复制 | `prepare_creds` memcpy 全字段 |
| CAP-FIX-03 | P1 高危 | DELETE/MOVE 源失效未清除 `epoch`，存在信息泄漏 | [airy_cap_derive.c:137,175](../../../agent-linux/kernel/security/airy/airy_cap_derive.c#L137) | `cteMove`/`emptySlot` 清除所有字段 | `key_invalidate` 清零 |
| CAP-FIX-04 | P0 致命 | `airy_cap_register` 未从 badge 提取初始化 `epoch` | [airy_cap_array.c:64](../../../agent-linux/kernel/security/airy/airy_cap_array.c#L64) | `insertNewCap` 初始化所有字段 | `prepare_creds` 确定值 |
| CAP-FIX-05 | P0 致命 | `airy_cap_rotate` 无锁保护，与 `airy_cap_derive_lock` 竞态 | [airy_cap_rotate.c:32-35](../../../agent-linux/kernel/security/airy/airy_cap_rotate.c#L32-L35) | `preemptionPoint` 串行化 | `key_revoke` `down_write` 串行化 |
| IPC-FIX-01 | P0 致命 | SPSC ring buffer ARM64 内存序：memcpy+head 重排致消费者读旧数据 | [airy_ipc_ring.c](../../../agent-linux/kernel/kernel/corekern/ipc/airy_ipc_ring.c) | — | io_uring `smp_store_release/smp_load_acquire` 配对 |

### 8.2 修复完整性结论

| 维度 | 结论 |
|------|------|
| 缺陷真实性 | 6 项缺陷全部真实存在，经代码审查与 K9-1 重构历史确认 |
| 修复正确性 | 6 项修复全部正确，代码审查 + seL4/Linux 6.6 双参考交叉验证 |
| seL4 对齐 | CAP-FIX-01~05 对齐 seL4 `cteInsert`/`cteMove`/`cteRevoke`/`emptySlot`/`insertNewCap` 字段处理原则 |
| Linux 6.6 对齐 | CAP-FIX-01/04/05 对齐 `prepare_creds`/`key_revoke`；IPC-FIX-01 对齐 io_uring `smp_store_release` |
| 回归风险 | 低——6 项修复均为字段补全/内存序补全，未改变核心算法 |
| M1 补充任务 | 需为 REVOKE/COPY/MINT/MOVE/DELETE/ROTATE 6 条代码路径补充 KUnit 单元测试 |

### 8.3 已知遗留设计观察（非阻塞 M0）

以下设计观察在 6 项缺陷修复过程中识别，**不属于致命缺陷，不阻塞 M0 阶段验收**，登记备查供后续版本评估：

| 编号 | 观察 | 影响 | 处置建议 |
|------|------|------|---------|
| OBS-01 | ✅ 已修复：双锁不一致已消除，register 与 derive 共享 per-bucket 锁数组 | 原register 与 derive 间存在微小 TOCTOU 窗口 | **已修复**（v1.0.1 P1-11 fix）：commits `92026271464a` + `a417b129fdc8` 引入 `airy_cap_bucket_locks[AIRY_CAP_BUCKET_NR]` per-bucket hashed lock array，register（[airy_cap_array.c:85](../../../agent-linux/kernel/security/airy/airy_cap_array.c#L85)）与 derive（[airy_cap_derive.c:77](../../../agent-linux/kernel/security/airy/airy_cap_derive.c#L77)）共享同一锁数组，TOCTOU 窗口已关闭。详见 §8.4 P1-11 |
| OBS-02 | ✅ 已修复：REVOKE 现沿 MDB 派生树迭代级联撤销 | 原与 seL4 `cteRevoke` 递归撤销语义不同 | **已修复**（v1.0.1 K9-1 fix）：`airy_cap_revoke_subtree()` 以显式栈迭代撤销左孩子右兄弟树，栈深上限 `AIRY_CAP_MAX_AGENTS`，O(N) 复杂度，典型深度 ≤3。详见 [airy_cap_derive.c:249](../../../agent-linux/kernel/security/airy/airy_cap_derive.c#L249) |
| OBS-03 | ✅ 已修复：MDB 派生树已实现 | 原无法支持 OBS-02 的递归撤销 | **已修复**（v1.0.1 K9-1 fix）：`airy_cap_slot` 新增 `parent_agent`/`first_child`/`next_sibling`/`generation`/`revocable` 字段（[lsm_types.h:59-73](../../../agent-linux/kernel/include/uapi/linux/airymax/lsm_types.h#L59-L73)），COPY/MINT/MOVE 维护派生关系 |
| OBS-04 | freeze 状态分离：`airy_ipc_ring_freeze_state` 与 `airy_cap_slot` 分离存储 | freeze 与 cap 状态需双查询 | M1 评估是否合并到 `airy_cap_slot` |
| OBS-05 | 零拷贝 TOCTOU：用户态 mmap ring buffer 后，badge 字段可被用户态修改 | 用户态可在 fastpath 校验后篡改 badge | M1 评估是否引入 immutable badge region 或 copy-on-validate |
| OBS-06 | epoch 回绕：`__u16 epoch` 在 65535 次撤销后回绕到 0 | 理论上可能与未撤销 badge epoch 重合 | 实际影响极小（单 agent 65535 次撤销）；M3 评估是否扩展为 `__u32` |
| OBS-07 | 文件计数：M0 实际 .c 文件 36 个（v9.0 报告预期 37 个） | 因删除死代码 `airy_uring_cmd_handle` 等导致 | 文档已同步说明，无功能影响 |

### 8.4 v3.6 评审发现登记（2026-07-30 对照代码验证，2026-07-31 二轮验证）

> **验证方法**：逐项对照 `agent-linux/kernel/` 实际源代码确认真实性。
> **结论**：12 项发现已全部在代码中修复（文档同步）。
> **v3.6 二轮修复（2026-07-31）**：本轮 15 commits 一次性闭环 P0-1、P1-1、P1-2、P1-5、P1-6、P1-7、P1-8、P1-11，连同前序已修复的 P1-3、P1-4、P1-9、P1-10，12 项发现已全部修复。其中 P1-3（`airy_vtime_decay` 注释）由 commit `0d5b4b05ce68` 重写为"user-space vtime 近似（NOT 内核 EEVDF 内部算法）"，结束"待评估"状态。

| 编号 | 严重程度 | 发现简述 | 真实性 | 当前状态 | 处置 |
|------|---------|---------|--------|---------|------|
| P0-1 | P0 阻塞 | `syscall_64.tbl` 552-571 预留槽未登记 `sys_ni_syscall` | ✅ 已修复 | **✅ 已修复** | commit `de7e4c12a945` 将 552-571 显式登记为 `sys_ni_syscall`（命名 `airy_reserved_4`~`airy_reserved_23`），见 [syscall_64.tbl:395-414](../../../agent-linux/kernel/arch/x86/entry/syscalls/syscall_64.tbl#L395-L414) |
| P1-1 | P1 | `stc_dispatch.c` 用 `pr_info` 记录调度映射日志 | ✅ 已修复 | **✅ 已修复** | commit `6d06e2163767` 将 `pr_info` 改为 `pr_debug_ratelimited`（[stc_dispatch.c:152](../../../agent-linux/kernel/kernel/corekern/sched/stc_dispatch.c#L152)）；注：采用 `pr_debug_ratelimited` 而非 tracepoint，避免高频调度路径日志洪泛且保留可动态调试入口 |
| P1-2 | P1 | `stc_stats` 统计未暴露 debugfs | ✅ 已修复 | **✅ 已修复** | commit `8a288369a6ef` 新增 `debugfs_create_dir("airy_stc")` 及 per-policy 计数文件，见 [stc_stats.c:79](../../../agent-linux/kernel/kernel/corekern/sched/stc_stats.c#L79) |
| P1-3 | P1 | `airy_vtime_decay` 注释声称 EEVDF 实为旧 CFS | ✅ 已修复 | **✅ 已修复** | commit `0d5b4b05ce68` ("airy/sched: fix vtime_decay comment and _reserved naming") 重写注释，明确此为 user-space vtime 近似（NOT 内核 EEVDF 内部算法），并指出内核 EEVDF 在 `kernel/sched/fair.c` 使用 `vruntime += delta_exec * NICE_0_LOAD / load_weight` 与实际执行时间，本 UAPI helper 仅供静态估算的预计算表消费者使用。见 [sched.h:42-52](../../../agent-linux/kernel/include/uapi/linux/airymax/sched.h#L42-L52) |
| P1-4 | P1 | `task_kill`/`file_open` 仅检查 agent_state 缺 Badge 校验 | ✅ 已修复 | **✅ 已修复** | 代码已新增 Phase 2 Badge 校验（`airy_cap_badge_ok()`），见 [airy_lsm.c:66-129](../../../agent-linux/kernel/security/airy/airy_lsm.c#L66-L129) |
| P1-5 | P1 | `airy_ipc_capability.c` 用 `__aligned(64)` 违反 OS-IRON-016 | ✅ 已修复 | **✅ 已修复** | commit `a045bf7f0b21` 将 `__aligned(64)` 改为 `AIRY_ALIGNED(64)`，见 [airy_ipc_capability.c:30](../../../agent-linux/kernel/kernel/ipc/airy_ipc_capability.c#L30) |
| P1-6 | P1 | `airy_inode_sec` 未接线 VFS | ✅ 已修复 | **✅ 已修复** | commit `9b7429802898` 将 `.lbs_inode = sizeof(struct airy_inode_sec)` 接入 `airy_blob_sizes`，并注册 `inode_alloc_security`/`inode_free_security` 钩子（[airy_lsm.c:37,133-149,170-171](../../../agent-linux/kernel/security/airy/airy_lsm.c#L37)） |
| P1-7 | P1 | `fastpath_send` Badge 决策逻辑未文档化 | ✅ 已修复 | **✅ 已修复** | commit `9bd88dc11769` 在 [airy_ipc_fastpath.c:11-41](../../../agent-linux/kernel/kernel/corekern/ipc/airy_ipc_fastpath.c#L11-L41) 顶部添加"Badge Decision Path (P1-7)"注释块，明确 fastpath 不做 Badge 校验、由调用方经 C-S9 内联校验（`airy_cap_badge_ok()`）的决策路径 |
| P1-8 | P1 | 缺 `cancelBadgedSends` 实现 | ✅ 已修复 | **✅ 已修复** | commit `2990cec35394` 实现 `airy_ipc_cancel_badged_sends()`（[airy_ipc_ring.c:159-207](../../../agent-linux/kernel/kernel/corekern/ipc/airy_ipc_ring.c#L159-L207)）：扫描 ring 中待发送消息，匹配 badge 者将 magic 置零使其被跳过，对齐 seL4 `endpoint.c:476-489` 语义 |
| P1-9 | P1 | REVOKE 无级联撤销 | ✅ 已修复 | **✅ 已修复** | `airy_cap_revoke_subtree()` 沿 MDB 树递归级联（见 §8.3 OBS-02 修复），代码注释标注 "K9-1 fix" |
| P1-10 | P1 | COPY 不支持权限降级 | ✅ 已修复 | **✅ 已修复** | COPY 新增 `new_perms != 0` 时取 `new_perms & src->perms` 交集（权限子集降级），代码注释标注 "P1-10 fix"，见 [airy_cap_derive.c:184-187](../../../agent-linux/kernel/security/airy/airy_cap_derive.c#L184-L187) |
| P1-11 | P1 | `airy_cap_derive` 全局 spinlock 瓶颈 | ✅ 已修复 | **✅ 已修复** | commits `92026271464a` + `a417b129fdc8` 引入 `airy_cap_bucket_locks[AIRY_CAP_BUCKET_NR]` per-bucket hashed lock array（[airy_cap_array.c:27](../../../agent-linux/kernel/security/airy/airy_cap_array.c#L27)），register（[airy_cap_array.c:85](../../../agent-linux/kernel/security/airy/airy_cap_array.c#L85)）与 derive（[airy_cap_derive.c:77](../../../agent-linux/kernel/security/airy/airy_cap_derive.c#L77)）共享同一锁数组，关闭 register/derive TOCTOU 窗口；锁数组经 [airy_cap.h:56](../../../agent-linux/kernel/security/airy/airy_cap.h#L56) 暴露 |

***

### 8.5 任务2 实施登记（2026-07-31 openEuler 驱动复用层落地）

**任务**：创建 openEuler 驱动复用层（LAYER 方案），导入 sw_64 架构 + openEuler defconfig 底座 + IRON-7 覆盖 + 构建链产物。

**落地产物**：

| 仓库 | commit | 内容 |
|------|--------|------|
| kernel (ALK-6.6-dev) | `airy/arch: import sw_64 and add LAYER config fragments` | arch/sw_64/（367 文件）+ openeuler_defconfig 底座（x86/arm64）+ euler_hw 硬件碎片 + defconfig-agent IRON-7 覆盖 + Kconfig stale source 修复 |
| agent-linux (main) | `759b14ce`（"airy: 同步工程变更"，2026-07-31） | 当时随 `build/` 入库的 `airy-kernel.spec`、`meta-airymax/`（Yocto layer）、`custom/cfg_airymax/`、`ks-airymax.cfg` 已在 `1dbaa72e`（2026-08-16）移除；当前承载为 `distro/specs/kernel/airymaxos-kernel.spec`（内核包）、`distro/specs/airymaxos-system.spec`（系统编排包）与 `distro/kickstart/airymaxos-workstation.ks` / `airymaxos-minimal.ks`（装机 kickstart），不再维护 Yocto layer 与自定义 cfg 目录 |

**验证**：三架构 `make ARCH={sw_64,x86,arm64} airy_defconfig` 均生成有效 .config（CONFIG_SECURITY_AIRY=y）；x86 `make -j$(nproc)` 编译通过（bzImage ready）；arch/sw_64/ 无 `__KABI`/`Makefile.oever`/`kernel/sched`/`security` 引用。

**附带修复**：commit `1e61116e6153` 删除 `config/Kconfig.alk` 后遗留 stale `source` 行于顶层 Kconfig，导致所有 `make *defconfig` 失败；本次移除该 stale 引用，恢复配置生成能力。

**后续工作**：sw_64 交叉编译链配置、arm64 完整编译验证、drivers/hooks/ Vendor Hooks 甄别、OBS 多架构构建、CI diffconfig 门禁。

***

## 9. 已知文档问题登记

以下问题已在各子模块文档中登记，此处作为跨子仓索引：

### 9.1 P0 级问题（ABI 稳定性基础）

| 编号        | 问题                                            | 来源                                                                                                                | 状态  |
| --------- | --------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | --- |
| P0-SYS-01 | README syscall 编号冲突（1001-1004 vs 548-571 编号段） | [140-application-development/07-syscall-registry.md §11.1](../140-application-development/07-syscall-registry.md) | 已修复（v3.0） |

### 9.2 P1 级问题（文档同步/错误码一致性）

| 编号        | 问题                                      | 来源                                                                                                                | 状态                |
| --------- | --------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------- |
| P1-BUD-01 | SDK 错误码与系统调用错误码不一致（-401/-701 vs -15/-4） | [140-application-development/04-token-budget.md §16.1](../140-application-development/04-token-budget.md)         | ✅ 已修复（2026-08-07）：04-token-budget.md 与 02-sdk-integration.md 已统一为 `-AIRY_ESCHED_BUDGET`（幅值 122）/ `-AIRY_EPERM`（幅值 12），§16.1 已登记 `-401/-701` → `airy_errno_to_app()` 转换表 |
| P1-SYS-02 | 生命周期文档交叉引用错误                            | [140-application-development/07-syscall-registry.md §11.2](../140-application-development/07-syscall-registry.md) | ✅ 已修复（2026-07-09） |
| P1-CAP-01 | README 文档索引未更新                          | [110-security/03-capability-model.md §15.1](../110-security/03-capability-model.md)                               | ✅ 已修复（2026-08-07）：README.md §3 子仓清单/§4 文档索引已含 110-security 与 capability 模型条目 |

### 9.3 维护者声明

参见 [50-engineering-standards/07-maintainers-and-governance.md §6.2](../50-engineering-standards/07-maintainers-and-governance.md)：

> **已无已知严重问题**——0.1.1 阶段所有 P0-CRITICAL 问题已在前序审查中修复。

***

## 10. 已延期到 1.0.1 的设计项

以下设计项已明确延期到 1.0.1 阶段实现，**不属于 0.1.1 奠基版本范围**：

### 10.1 工程标准遗留项

| 编号   | 遗留项                        | 说明                  |
| ---- | -------------------------- | ------------------- |
| —    | `tests` 简写（49 文件 / 177 处）  | 需统一为 `tests-linux`  |
| —    | OS-STD-2xx 运维域残留           | 需重新编号或迁移            |
| —    | OS-KER-001\~008 SSoT 内部不一致 | 需修复注册表              |
| R-04 | seL4 借鉴深化                  | ES-SEL4-6\~10 P2 增强 |
| —    | Rust 编号登记缺口                | OS-RUST 编号前缀待建立     |
| —    | Rust 驱动规范（§8.3）            | 待 1.0.1 Rust 引入后补充  |

### 10.2 形式化验证遗留项

| 编号 | 遗留项                            | 说明                       |
| -- | ------------------------------ | ------------------------ |
| —  | IPC Fastpath Isabelle/HOL 完整证明 | 1.0.1+ 阶段实施              |
| —  | Rust Kani 验证框架                 | cognition/cloudnative 子仓 |
| —  | capability + LSM 融合模型完整论证      | 1.0.1 M1 阶段（\~10h）       |

### 10.3 服务用户态化风险评估

ES-SEL4-3（服务用户态化）的落地风险待 1.0.1 阶段评估：

| 服务   | 用户态化风险           | 建议          |
| ---- | ---------------- | ----------- |
| VFS  | 中（框架保留内核态，FS 实现可用户态化）    | 保留 VFS 框架在内核，具体 FS 通过 FUSE 模型用户态化 |
| 网络栈  | 高（性能影响 + 协议兼容性）  | 保留内核态       |
| 驱动   | 中（设备覆盖范围 + 性能影响） | 1.0.1 仅非热路径 |
| 日志服务 | 低                | 1.0.1 可用户态化 |
| 监控服务 | 低                | 1.0.1 可用户态化 |

***

## 11. 子仓已知限制索引

### 11.1 索引表

| 子仓          | 已知限制来源                   | 详见                     |
| ----------- | ------------------------ | ---------------------- |
| kernel      | IPC Fastpath 形式化验证未完成    | [§1](#1-实现正确性与形式化验证边界) |
| services    | daemon 用户态化风险待评估         | [§10.3](#103-服务用户态化风险评估) |
| security    | capability + LSM 融合模型待论证 | [§7](#7-安全模型限制)        |
| memory      | CXL/PMEM 降级策略            | [§5](#5-发行版与硬件兼容性限制)   |
| cognition   | Rust Kani 验证框架未建立        | [§10.2](#102-形式化验证遗留项)   |
| cloudnative | Rust Kani 验证框架未建立        | [§10.2](#102-形式化验证遗留项)   |
| system      | Go 子仓无形式化验证              | —                      |
| tests-linux | kselftest 覆盖率待提升         | [§4.1](#41-smp-支持状态)   |

### 11.2 项目风险登记

参见 [50-engineering-standards/50-project-erp/project\_erp.md §10.2](../50-engineering-standards/50-project-erp/project_erp.md) 的"已知风险登记"章节。

***

## 12. 相关文档

- [seL4 CAVEATS.md](https://github.com/seL4/seL4/blob/master/CAVEATS.md) —— 参照基准（258 行，GPL-2.0-only）
- [10-architecture/08-threat-model.md](08-threat-model.md) —— 安全威胁模型
- [10-architecture/05-adrs.md ADR-017](05-adrs.md) —— K9-1 回归 6 项致命缺陷修复架构决策
- [50-engineering-standards/10-coding-style/C\_Cpp\_coding\_style.md §6.5](../50-engineering-standards/10-coding-style/C_Cpp_coding_style.md) —— OS-KER-229 编译期断言
- [50-engineering-standards/04-engineering-philosophy.md](../50-engineering-standards/04-engineering-philosophy.md) —— OS-IRON-012 seL4 借鉴边界
- [160-compatibility/05-cross-distro.md §13](../160-compatibility/05-cross-distro.md) —— 发行版兼容性降级策略
- [160-compatibility/02-posix-compat.md §7](../160-compatibility/02-posix-compat.md) —— POSIX 兼容性
- [110-security/03-capability-model.md §15](../110-security/03-capability-model.md) —— capability 模型已知问题（含 §15.2 K9-1 6 项缺陷修复登记）
- [30-interfaces/07-ipc-fastpath.md §6.5](../30-interfaces/07-ipc-fastpath.md) —— SPSC ring buffer 内存序修复（IPC-FIX-01）

***

## 13. 版本历史

| 版本    | 日期         | 变更                |
| ----- | ---------- | ----------------- |
| 0.1.1 | 2026-07-16 | 初始创建，集中登记 9 类已知限制 |
| v1.0.1 | 2026-07-21 | 版本号统一：按 IRON-7 铁律，所有文档版本号统一为 v1.0.1（禁止 v1.0/v1.1/v1.1.1/v1.2/v2.0 中间过渡版本） |
| v1.0.1 | 2026-07-28 | 新增 §8 已修复缺陷登记（K9-1 回归 6 项致命缺陷：CAP-FIX-01~05 + IPC-FIX-01），关联 ADR-017；§8.3 登记 7 项非阻塞设计观察（OBS-01~07）；原 §8-12 顺延为 §9-13 |
| v1.0.1 | 2026-07-30 | §8.3 OBS-02/OBS-03 标记为已修复（MDB 派生树 + 级联 REVOKE 已在代码实现）；新增 §8.4 v3.6 评审发现登记（12 项逐项对照代码验证：8 项待修复、3 项已修复、1 项存疑） |
| v1.0.1 | 2026-07-31 | **§8.4 P1-3 闭环**：commit `0d5b4b05ce68` 重写 `airy_vtime_decay` 注释为 user-space vtime 近似（NOT 内核 EEVDF 内部算法），P1-3 由"待评估"转为"✅ 已修复"。§8.4 结论由"11/12 已修复，1 项存疑"更新为"12/12 已全部修复"。 |
| v1.0.2 | 2026-11-04 | §5.1 新增「airy 能力面无用户态出口」：tracepoint 计数与 `cap_used` 恒为 0、注入通道只读，补齐调用点顺延 KRN-01（对应 01-ftrace-framework.md §10.5） |
| v1.0.3 | 2026-11-25 | 新增 §2.5 发行镜像与装机验收覆盖（0.0.5 发版后登记）：x86_64 全链含发行位；aarch64 组装与两条 UEFI 装机腿已通过、独立发行位自 0.0.6 起；riscv64 / loongarch64 仅有交叉构建的内核 RPM，ISO 侧因无原生运行器与闭包宿主架构约束未接线 |
| v1.0.4 | 2026-12-10 | §8.5 落地产物行按源码树纠正：`build/airy-kernel.spec`、`meta-airymax/`、`custom/cfg_airymax/`、`ks-airymax.cfg` 已移除，改登记现承载路径 `distro/specs/kernel/airymaxos-kernel.spec`、`distro/specs/airymaxos-system.spec` 与 `distro/kickstart/*.ks` |
| v1.0.5 | 2026-12-28 | 新增 §2.6 0.0.5 完全版范围与已登记边界：明确移出能力、记忆 L1/Logger Daemon 降级项、Anaconda text 安装器基线、riscv64/loongarch64 ISO 缺口、journald 厂商补丁清理边界与 Gitee 内核镜像状态 |
| v1.0.6 | 2026-12-29 | §5.1 补记两项实机边界：仅有 `Mic Jack` 的机型不强制双工 profile、ALC274 echo-cancel 重采样提示（录音可用，纳入观测） |

***

> **文档结束** | agent-linux（AirymaxOS）已知限制与设计边界
> **参照基准**： seL4 `CAVEATS.md`（258 行，2014, General Dynamics C4 Systems）
> **维护原则**： 本文档为跨子仓集中索引；各子模块内部"已知问题"章节仍作为子模块内部记录保留，本文档不替代子模块记录，仅作为跨子仓权威登记。

