Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）认知循环数据流
> **文档定位**：agent-linux（AirymaxOS）认知循环数据流的详细设计，刻画 System 1/2 双系统协同与 CoreLoopThree kthread 实现\
> **文档版本**：v1.0.1\
> **最后更新**： 2026-07-21\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **核心约束**：IRON-9 v3 同源且部分代码共享——[SC] cognition_types.h 落地于 include/uapi/linux/airymax/（CoreLoopThree 阶段枚举 + Thinkdual 模式枚举 + LLM 推理阶段枚举 + 上下文结构 + Token 能效指标 + GPU/NPU 描述符），[SS] CoreLoopThree/Thinkdual/LLM 推理 API 语义同源，[IND] kthread 内核态/Wasm runtime/GPU-NPU 驱动独立实现

> **实现状态（0.0.5）**：本文第 1-3 章的步骤由用户态 `airy-cogflow`
> （`cognition/flow/`）执行，模式判定由 `airy-thinkdual` 给出。第 4 章
> 的三 kthread 是设计目标，0.0.5 没有对应实现：内核不向树外模块导出
> 符号，551 只记录相位而不驱动循环（判据见
> `cognition/Documentation/coreloopthree.md` §2）。

---

## 1. 认知循环数据流概览

认知循环数据流是 agent-linux 区别于通用操作系统的核心特征，落地于 `cognition` 子仓（同源 agentrt coreloopthree 模块）。该数据流借鉴 Kahneman 双系统思维理论：

- **System 1（快思考）**：处理简单、低风险、模板化任务，直接走「快速响应」路径，避免 LLM 调度开销，延迟 < 10ms（满足 NFR-P-001 实时反馈场景）。
- **System 2（慢思考）**：处理复杂、高风险、需要规划的任务，走「认知层 → 增量规划 → 执行层 → 记忆卷载 → 反馈」完整闭环，延迟 < 100ms（满足 NFR-P-001 标准场景）。

双系统通过复杂度评估器自动切换，切换阈值由策略文件配置，支持运行时热更新（FR-050）。0.0.5 的循环由用户态 `airy-cogflow` 驱动，三相按序推进；内核只经系统调用 551 记录相位，不驱动循环。内核态 kthread 版本是设计目标，见第 4 章。

认知循环数据流涉及 3 个子仓协同：

| 子仓 | 角色 | 同源 agentrt |
|---|---|---|
| cognition | 认知 / 规划 / 执行编排 | coreloopthree + frameworks |
| memory | 记忆卷载 L1→L4 | memoryrovol + heapstore |
| kernel | kthread 调度 + IPC + capability | atoms/corekern |

---

## 2. Mermaid 流程图

下图为认知循环数据流的完整路径，包含 System 1/2 双系统切换、安全权限检查、增量规划、补偿事务、记忆卷载与反馈闭环：

```mermaid
flowchart TD
    A[用户提交意图] --> B{System 1 快思考}
    B -->|简单任务| C[快速响应]
    B -->|复杂任务| D{System 2 慢思考}
    D --> E[认知层理解意图]
    E --> F[生成任务 DAG]
    F --> G{安全权限检查}
    G -->|通过| H[增量规划器扩展 DAG]
    G -->|拒绝| Z[拒绝并审计]
    H --> I[执行层调度执行单元]
    I --> J{执行结果}
    J -->|成功| K[记忆卷载 L1→L4]
    J -->|失败| L{回退或重试}
    L -->|可回退| H
    L -->|不可恢复| M[终止并报告]
    K --> N[反馈到认知层]
    N --> O{任务完成?}
    O -->|是| P[返回结果]
    O -->|否| E
    C --> P

    style A fill:#e1f5fe
    style Z fill:#ffcdd2
    style P fill:#c8e6c9
    style M fill:#ffcdd2
```

---

## 3. 数据流详细步骤

下表描述认知循环数据流的 12 个关键步骤，每步包含输入 / 输出 / 约束：

| # | 步骤 | 输入 | 输出 | 约束 | 同源 agentrt |
|---|------|------|------|------|--------------|
| 1 | 用户提交意图 | 用户自然语言意图 | 意图对象（含 trace_id） | trace_id 全链路唯一 | coreloopthree input |
| 2 | System 1 复杂度评估 | 意图对象 | 评估分数（0-100） | 评估延迟 < 1ms | coreloopthree router |
| 3 | 双系统切换决策 | 评估分数 | 路径选择（快/慢） | 切换无状态丢失 | coreloopthree switch |
| 4 | System 1 快速响应 | 简单意图 | 直接结果 | 延迟 < 10ms | coreloopthree fast |
| 5 | System 2 认知层理解 | 复杂意图 | 任务语义模型 | LLM 调用 < 200ms | coreloopthree cognition |
| 6 | 生成任务 DAG | 语义模型 | 任务有向无环图 | DAG 深度 ≤ 10 层 | coreloopthree planner |
| 7 | 安全权限检查 | DAG 节点权限 | 通过/拒绝决策 | capability + LSM 双检查 | cupolas permission |
| 8 | 增量规划器扩展 | 执行反馈 + DAG | 扩展后 DAG | 增量扩展无全量重算 | coreloopthree planner |
| 9 | 执行层调度执行单元 | DAG 节点 | 执行结果 | Wasm 3.0 沙箱隔离 | frameworks executor |
| 10 | 记忆卷载 L1→L4 | 执行结果 | 四层记忆记录 | L1 仅追加不可变 | memoryrovol |
| 11 | 反馈到认知层 | 记忆结果 | 认知调整信号 | 反馈延迟 < 5ms | coreloopthree feedback |
| 12 | 任务完成判断 | 任务状态 | 完成/继续 | P99 < 100ms | coreloopthree judge |

**步骤间数据传递**：

- 步骤 1-3 在用户态 SDK 完成，模式判定由 `airy-thinkdual` 给出。
- 步骤 4-12 在用户态 `airy-cogflow` 进程内按三相事件循环完成；
  0.0.5 不经内核 kthread，内核只在相位推进时记录（系统调用 551）。
- 步骤 7 的安全检查与步骤 9 的执行调度在进程内以函数调用同步衔接；
  0.0.5 没有 kfifo，kthread 间异步解耦属于设计目标。

---

## 4. 内核态三 kthread 数据流（设计目标，0.0.5 未实现）

内核态三 kthread 是认知循环的目标形态（FR-041），同源 agentrt
coreloopthree：在 `sched_tac` 策略下以 SCHED_FIFO 运行，省去用户态 ↔
内核态的往返。0.0.5 不提供该形态，本章保留为设计目标；恢复前提见
`cognition/Documentation/coreloopthree.md` §3。

### 4.1 三个 kthread 分工

| kthread | 职责 | 调度优先级 | 同源 |
|---|---|---|---|
| `coreloop_cognition_kthread` | 认知层：理解意图 + 生成 DAG | SCHED_FIFO 高优先级 | coreloopthree cognition |
| `coreloop_execution_kthread` | 执行层：调度执行单元 + 补偿事务 | SCHED_FIFO 中优先级 | coreloopthree execution |
| `coreloop_memory_kthread` | 记忆层：L1→L4 卷载 + 反馈 | SCHED_FIFO 低优先级 | coreloopthree memory |

### 4.2 kthread 间数据传递

三个 kthread 通过 kfifo 无锁环形队列 + wait_event_interruptible 传递数据（kthread 间天然共享内核地址空间，无需 io_uring——io_uring 是 userspace↔kernel syscall ABI，不适用于 kthread 间通信）：

```mermaid
sequenceDiagram
    participant U as 用户态
    participant C as cognition kthread
    participant E as execution kthread
    participant M as memory kthread
    
    U->>C: 1. airy_sys_call
    C->>C: 2. System 1/2 评估
    C->>E: 3. kfifo: 任务 DAG
    E->>E: 4. 调度执行单元
    E->>M: 5. kfifo: 执行结果
    M->>M: 6. L1→L4 卷载
    M->>C: 7. kfifo: 反馈信号
    C->>U: 8. 返回结果
    
    Note over C,M: trace_id 贯穿三个 kthread
```

### 4.3 kthread 唤醒机制

CoreLoopThree kthread 通过 `wait_event_interruptible` + `wake_up_interruptible` 唤醒机制（kfifo 数据就绪时由生产者 kthread 调用 wake_up），避免忙等消耗 CPU：

- cognition kthread 等待 `task_submit` 系统调用事件
- execution kthread 等待 cognition kthread 的 DAG 事件
- memory kthread 等待 execution kthread 的结果事件

---

## 5. 双系统切换阈值

System 1 与 System 2 的切换由复杂度评估器决定，评估维度与阈值如下：

### 5.1 复杂度评估维度

| 维度 | 权重 | System 1 阈值 | System 2 阈值 |
|---|---|---|---|
| 意图长度（字符数） | 0.2 | < 50 | ≥ 50 |
| 历史相似度 | 0.3 | > 0.85 | ≤ 0.85 |
| 风险等级 | 0.3 | low | medium/high |
| 资源需求（预估 Token） | 0.2 | < 1000 | ≥ 1000 |

**评估公式**：

```
complexity_score = 0.2 * norm(intent_length) +
                   0.3 * (1 - history_similarity) +
                   0.3 * risk_level_score +
                   0.2 * norm(estimated_tokens)
```

- `complexity_score < 0.3` → System 1 快速响应
- `complexity_score ≥ 0.3` → System 2 慢思考

### 5.2 切换机制

切换通过策略文件 `/etc/agentrt/cognition_policy.yaml` 配置，支持运行时热更新（FR-050）：

```yaml
# 认知循环策略配置
system1:
  enabled: true
  complexity_threshold: 0.3
  max_latency_ms: 10
  cache_ttl_s: 300

system2:
  enabled: true
  dag_max_depth: 10
  llm_timeout_ms: 200
  feedback_enabled: true

switching:
  strategy: "score_based"
  hot_reload: true
  audit: true
```

策略文件由 `airy-thinkdual` 解析并校验取值范围，`td_core_sync()`
重新读取文件即完成生效（无专用系统调用）；0.0.5 不做全量任务重评，
新策略只作用于后续判定（NFR-S-007 的重评能力未实现）。

---

## 6. 异常处理与回退路径

认知循环数据流采用补偿事务模式（FR-043）保证数据一致性，同源 agentrt coreloopthree execution 的补偿机制。

### 6.1 异常分类与处理

| 异常类型 | 检测方式 | 处理策略 | 回退路径 |
|---|---|---|---|
| LLM 调用超时 | watchdog > 200ms（L1 SLO 100ms 的 2 倍硬超时） | 重试 1 次，降级到本地模型 | 步骤 5 重试 |
| DAG 节点执行失败 | 执行返回非零 | 调用补偿事务回滚 | 步骤 8 重新规划 |
| 记忆卷载失败 | L1 写入失败 | 重试 3 次，告警 | 步骤 10 重试 |
| 安全权限拒绝 | capability 检查失败 | 拒绝并审计，不重试 | 步骤 7 终止 |
| kthread 崩溃（设计目标） | health check | 重启 kthread，恢复任务 | 步骤 1 重新提交 |
| 进程异常退出（0.0.5） | 退出码 `CF_EXIT_*` | 由守护进程拉起，账本保留现场 | 步骤 1 重新提交 |
| 资源不足 | ENOMEM | 触发 MGLRU 多代 LRU 回收 | 步骤 9 等待 |

### 6.2 补偿事务数据流

补偿事务采用 Saga 模式，每个执行节点记录补偿操作：

```mermaid
sequenceDiagram
    participant P as 增量规划器
    participant E1 as 执行节点 1
    participant E2 as 执行节点 2
    participant E3 as 执行节点 3
    
    P->>E1: 1. 执行（记录补偿）
    E1-->>P: 2. 成功
    P->>E2: 3. 执行（记录补偿）
    E2-->>P: 4. 成功
    P->>E3: 5. 执行（记录补偿）
    E3-->>P: 6. 失败！
    P->>E2: 7. 补偿回滚
    E2-->>P: 8. 已回滚
    P->>E1: 9. 补偿回滚
    E1-->>P: 10. 已回滚
    P->>P: 11. 重新规划或终止
```

补偿事务日志通过 SHA-256 哈希链保护（NFR-S-005），不可篡改。

---

## 7. 数据流性能约束

认知循环数据流满足以下非功能需求：

| NFR | 指标 | 目标 | 验证方法 |
|---|---|---|---|
| NFR-P-001 | 调度延迟 | < 100ms（实时 < 10ms） | perf + ftrace |
| NFR-P-004 | Token 能效 | 吞吐 +30%，能效 +25% | Token 基准测试 |
| NFR-R-004 | 故障恢复 | MTTR < 5min | 故障注入测试 |
| NFR-R-001 | 持续运行 | 7 天无故障 | Soak Test |
| NFR-S-006 | 注入防御 | > 99.9% | 渗透测试 |

**性能分解（标准场景 P99）**：

| 阶段 | 目标延迟 | 占比 |
|---|---|---|
| 意图提交 + System 1 评估 | 5ms | 5% |
| System 2 认知层（LLM 调用） | 50ms | 50% |
| 安全权限检查 | 5ms | 5% |
| 增量规划 + DAG 扩展 | 10ms | 10% |
| 执行层调度执行单元 | 20ms | 20% |
| 记忆卷载 L1→L4 | 5ms | 5% |
| 反馈到认知层 | 5ms | 5% |
| **总计** | **100ms** | **100%** |

---

## 8. 可观测性

0.0.5 的认知可观测面是两类落盘账本加原子计数器，没有
OpenTelemetry span、Prometheus 端点与日志框架。目录由 `state` 参数
决定，默认 `/run/airymax/cognition-flow` 与 `/run/airymax/thinkdual`。

### 8.1 trace 标识贯穿

`cf_trace_gen()` 取 8 字节随机数生成 16 位十六进制标识，读不到
`/dev/urandom` 时退化为时钟与进程号的混合；该标识写入每条事件与
每条 L1 记忆记录，是同一轮运行的唯一关联键。

### 8.2 事件账本字段

`events.ndjson` 一行一个 JSON，只追加不改写：

| 字段 | 类型 | 说明 |
|---|---|---|
| `v` | int | 账本格式版本，当前 1 |
| `seq` | int | 本轮运行内递增序号 |
| `trace` | string | 16 位十六进制追踪标识 |
| `task` | string | 任务名 |
| `type` | string | 事件类型 |
| `mode` | string | `fast` / `slow` |
| `phase` | string | 相位名（PERCEPT/THINK/ACT） |
| `node` | string | DAG 节点名 |
| `result` | string | 节点结果 |
| `depth` | int | 节点在 DAG 中的深度 |
| `count` | int | 节点总数 |
| `attempt` | int | 重试次数 |
| `score` | 定点 | 复杂度评分（三位小数） |
| `budget_ms` | int | 本轮延迟预算 |
| `ts_ms` | int | 墙钟毫秒时间戳 |

`memory.ndjson` 记录 L1 追加：`trace`、`task`、`layer`（当前只有
`l1`）、节点数。

### 8.3 计数器与状态目录

| 文件 | 内容 |
|---|---|
| `flow-state` | `flows` / `fast` / `slow` / `nodes` / `repairs` / `aborts` |
| `thinkdual/` 状态文件 | `decisions` / `fast` / `slow` / `last` |

计数器单独原子落盘，读状态不必回扫全量账本；两个工具的标准输出各
打印一行汇总（`flows=… fast=… slow=…`，`decisions=… last=…`）。

### 8.4 尚未实现

OTel span 与属性、Prometheus 指标、分级日志（level/module/line）、
内核侧相位 span 均未实现；仓库内也没有对应目录。当前可用的替代是
`/proc/airy/fault_log`、`/sys/airy/{ipc,sched}/stats` 与上述账本。

---

## 9. IRON-9 v3 四层共享模型落地

认知循环数据流严格遵守 IRON-9 v3 四层共享模型：

### 9.1 [SC] 共享契约层（`include/uapi/linux/airymax/cognition_types.h`）

agentrt 与 agent-linux 完全共享的契约定义：

| 契约 | 内容 | 落地位置 |
|------|------|---------|
| Q16.16 定点类型 | `airy_q16_t` 与 `AIRY_Q16_*` 辅助宏 | `include/uapi/linux/airymax/cognition_types.h` |
| CoreLoopThree 阶段枚举 | `AIRY_COG_PERCEPT/THINK/ACT`（3 项） | `include/uapi/linux/airymax/cognition_types.h` |
| Thinkdual 模式枚举 | `AIRY_THINK_FAST/AIRY_THINK_SLOW`（2 项） | `include/uapi/linux/airymax/cognition_types.h` |
| CoreLoopThree 配置结构 | `struct airy_cog_config`（置信阈值、中断优先级） | `include/uapi/linux/airymax/cognition_types.h` |
| 降级块 | `AIRY_SC_FALLBACK`：CoreLoop→ACT-only、Thinkdual→FAST-only | `include/uapi/linux/airymax/cognition_types.h` |

上下文结构、Token 能效指标与 GPU/NPU 描述符目前不在该头文件中，
属后续版本契约（`cognition_types.h` 现无对应声明）。

### 9.2 [SS] 语义同源层（高层 API 语义同源（概念操作一致），签名因抽象层级不同而独立演进）

下表右侧一列为设计目标；0.0.5 只有 551 相位记录落地，其余内核态
入口尚未提供。

| API | agentrt（用户态） | agent-linux（内核态） | 同源语义 |
|-----|------------------|---------------------|---------|
| `airy_clt_run()` | 用户态事件循环 | 内核 kthread 主循环 | 三阶段循环 |
| `airy_clt_notify_phase()` | 同步通知 | 内核记录认知阶段（551，不决策） | 阶段切换通知 |
| `airy_thinkdual_switch()` | 协程切换 | kthread 优先级切换 | System 1/2 切换 |
| `airy_llm_scheduler_submit()` | 用户态队列 | io_uring 提交 | LLM 推理提交 |
| `airy_clt_query_phase()` | atomic 读取 | 内核 `atomic64_read()` | 当前阶段查询 |
| `airy_token_efficiency_record()` | 用户态 metric | 内核 perf_event | 能效指标记录 |
| `airy_gpu_npu_schedule()` | 用户态 ioctl | 内核 accel ops | GPU/NPU 调度 |
| `airy_wasm_runtime_instantiate()` | 用户态 Wasm | 内核 eBPF 验证器风格 | Wasm 实例化 |

### 9.3 [IND] 完全独立层

| 机制 | agent-linux 独立设计 | 独立原因 |
|------|-------------------|---------|
| kthread 创建 | `kthread_run()`（内核原生） | 用户态无 kthread |
| GPU/NPU 驱动 | `drivers/accel/`（habanalabs/ivpu/qaic） | 用户态无硬件驱动 |
| drm_sched 调度 | `drm_gpu_scheduler`（DRM 框架） | 用户态无 DRM |
| 超节点沙箱 | 内核 capability + cgroup | agent-linux 专属 |
| 具身智能 | 内核 sensorio + 工业总线 | agent-linux 专属 |
| KVC-Gateway | 内核 LLMCache + Bifrost | agent-linux 专属 |

### 9.4 同源红利示例

```
agentrt CoreLoopThree（用户态，跨平台）
   ├── 阶段枚举: AIRY_COG_PERCEPT/THINK/ACT（同源 [SC]）
   ├── 模式枚举: AIRY_THINK_FAST/AIRY_THINK_SLOW（同源 [SC]）
   ├── 上下文: airy_clt_ctx_t（同源 [SC]）
   └── API: airy_clt_run / notify_phase / thinkdual_switch（同源 [SS]）
       │
       └── 在 agent-linux 上:
           ├── 作为用户态进程运行（标准 libc/POSIX）
           │   └── 天然更高效 ← 同源契约一致
           │
           └── 可选使用内核 kthread 加速路径（同源红利）
               ├── kthread_run() 创建持久化内核 kthread
               ├── 享受 sched_tac 调度优先级（SCHED_DEADLINE/SCHED_FIFO/EEVDF）
               └── 与 GPU/NPU drm_sched 协同（无需适配层）
```

---

## 10. agentrt 一致性检查

agentrt 一致性检查遵循"全面推理 → 系统验证 → 确认不合理则提出修改意见"三段式方法。本节列出认知循环数据流与 agentrt 用户态 coreloopthree 模块的一致性验证结果。

| # | 检查项 | agentrt（用户态） | agent-linux（内核态） | 一致性结论 |
|---|--------|------------------|---------------------|-----------|
| 1 | [SC] 阶段枚举 | `AIRY_COG_PERCEPT/THINK/ACT` | 同源 `enum airy_cog_phase` | PASS 完全共享 |
| 2 | [SC] 模式枚举 | `AIRY_THINK_FAST/AIRY_THINK_SLOW` | 同源 `enum airy_think_mode` | PASS 完全共享 |
| 3 | [SC] Q16.16 定点类型 | `airy_q16_t` | 同源 `airy_q16_t` | PASS 完全共享 |
| 4 | [SC] 配置结构 | `struct airy_cog_config` | 同源结构 | PASS 完全共享 |
| 5 | [SC] 降级块 | `AIRY_SC_FALLBACK` | 同源宏 | PASS 完全共享 |
| 6 | [SS] CLT_run 签名 | `airy_clt_run(ctx)` | 语义等价，实现独立 | PASS 语义同源 |
| 7 | [SS] notify_phase 签名 | `airy_clt_notify_phase(ctx, phase)` | 语义等价 | PASS 语义同源 |
| 8 | [SS] thinkdual_switch 签名 | `airy_thinkdual_switch(ctx, mode)` | 语义等价 | PASS 语义同源 |
| 9 | [SS] llm_scheduler_submit 签名 | `airy_llm_scheduler_submit(req)` | 语义等价 | PASS 语义同源 |
| 10 | [SS] query_phase 签名 | `airy_clt_query_phase(ctx)` | 语义等价 | PASS 语义同源 |
| 11 | [IND] kthread 实现 | 不涉及（用户态无 kthread） | `kthread_run()` 独立 | PASS 独立正确 |
| 12 | [IND] GPU/NPU 驱动 | 不涉及（用户态无驱动） | `drivers/accel/` 独立 | PASS 独立正确 |
| 13 | [IND] drm_sched 实现 | 不涉及（用户态无 DRM） | `drm_gpu_scheduler` 独立 | PASS 独立正确 |
| 14 | [IND] Wasm runtime | 用户态 Wasm 3.0（wasmtime） | 内核 eBPF 验证器风格独立实现 | PASS 独立正确 |
| 15 | 跨平台兼容性 | 跨 Linux/macOS/Windows | 仅 Linux（agent-linux 专属） | PASS agentrt 保持跨平台，agent-linux 仅 Linux |

**结论**：15 项检查全部 PASS。本表核对的是同源设计的一致性，不是
0.0.5 的实现清单：右侧内核态各项除 551 相位记录外均为设计目标。
[SC] 共享契约层 5 项（定点类型/阶段/模式/配置/降级）已落在
`cognition_types.h`；[SS] 语义同源层 5 项 API 语义等价；[IND] 独立层
正确分离，内核专属机制不污染 agentrt。

---

## 11. 相关文档

- [数据流程设计概览](README.md)：4 大数据流分类
- [记忆卷载数据流](02-memory-flow.md)：L1→L4 四层递进
- [调度数据流](04-scheduling-flow.md)：sched_tac（SCHED_DEADLINE/SCHED_FIFO/EEVDF）
- [认知模块设计](../20-modules/05-cognition.md)：CoreLoopThree + Wasm + LLM 调度
- [IPC 协议](../30-interfaces/02-ipc-protocol.md)：128B 消息头结构
- [系统调用](../30-interfaces/01-syscalls.md)：airy_sys_call（统一 capability invocation）
- [功能需求 FR-041~FR-050](../00-requirements/02-functional-requirements.md)

---

## 12. 文档变更记录

| 版本 | 日期 | 变更内容 | 变更人 |
|---|---|---|---|
| 0.1.1 | 2026-07-06 | 初始版本，定义认知循环数据流 12 步与双系统切换 | 工程规范委员会 |
| 0.1.1 | 2026-07-07 | 新增 Copyright 头 + §9 IRON-9 v3 四层共享模型落地 + §10 agentrt 一致性检查（15 项全 PASS） | 工程规范委员会 |
| 0.1.2 | 2026-12-12 | 按 0.0.5 实现订正：增实现状态块；第 4 章三 kthread 标为设计目标；§5.2 改为策略文件重读；§8 改为 NDJSON 账本与计数器；§9.1 删除头文件中不存在的契约 | 工程规范委员会 |

---

© 2025-2026 SPHARX Ltd. All Rights Reserved.
"From data intelligence emerges."
