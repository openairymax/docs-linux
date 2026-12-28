Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# Logger Daemon 模块设计

> **文档定位**：AirymaxOS（agent-linux）`logger_d` 模块级工程契约——systemd 编排、严格配置 schema、只读 mmap 消费、格式化/过滤、落盘轮转与安全边界\
> **文档版本**：v1.0.1-fix3\
> **最后更新**： 2026-12-28\
> **上级文档**：[Airymax Unify Design 总纲](../10-architecture/10-unify-design.md) §5（A-ULP 模块）\
> **设计依据**：综合修正方案 §4.2.2（A-ULP 设计）+ §6.2.1 C-07（DMA 一致性内存修正）+ [ADR-012](../10-architecture/05-adrs.md#adr-012-微内核化改造技术路线确认基于-linux-改造--sel4-思想非从零开发) + [ADR-014](../10-architecture/05-adrs.md#adr-014-微内核设计思想来源单一化仅-sel4不引入-zirconminix3)

---

## SSoT 声明

> **单一权威源声明**：本文件是 **`logger_d` 模块级设计** 的唯一权威源。systemd unit 编排、`/etc/agentrt/logger.conf` 配置 schema、进程内事件模型、文件接收器与安全边界以本文件为准；内核 Ring Buffer 布局与发布协议见 [05-ring-buffer-logging.md](../40-dataflows/05-ring-buffer-logging.md)，消费侧数据流细节见 [06-logger-daemon-design.md](../40-dataflows/06-logger-daemon-design.md)，128B 记录格式见 [09-sc-log-types-contract.md](../30-interfaces/09-sc-log-types-contract.md)。
>
> 本文件只记录 0.0.5 已实现并受门禁覆盖的能力；未实装能力集中列在 §8，不写成既有行为。

---

## §1 定位

`logger_d` 是 A-ULP 模块的用户态日志消费守护进程：从 `/dev/airy_log` 的只读
mmap 区读取内核 128B 日志记录，按级别过滤、格式化为纯文本行后写入
`/var/log/agentrt/airy.log`，并按大小或时间轮转。它不参与日志生产，不修改
共享环，不承担审计链签名；这些职责分别属于内核 Ring Buffer 与 `audit_d`。

核心约束：

- 内核 fastpath 只做 `reserve → memcpy → commit`，格式化与磁盘 IO 全部在
  用户态完成。
- 日志环内存采用 `alloc_pages(GFP_KERNEL)` + mmap，不使用 DMA 一致性内存；
  调度选型对齐 Unify Design，不引入 sched_ext、Zircon/Minix3。
- 守护进程自身崩溃不得阻塞内核生产者；消费游标为进程私有，重启后按内核
  `tail` 校正。

---

## §2 systemd 编排

物理单元：[`agentrt-logger.service`](../../../agent-linux/system/units/agentrt-logger.service)。

| 指令 | 值/语义 |
|---|---|
| `Description` | `AirymaxOS Unified Logging Daemon` |
| `After=` / `Requires=` | `agentrt-audit.service`、`agentrt-firstboot.service` |
| `PartOf=` / `WantedBy=` | `agentrt.target` |
| `Type=` | `notify`，启动排空后发送 `READY=1` |
| `ExecStart=` | `/usr/sbin/logger_d --config=/etc/agentrt/logger.conf` |
| `ExecReload=` | `/bin/kill -HUP $MAINPID` |
| `Restart=` / `RestartSec=` | `always` / `1s` |
| `WatchdogSec=` | `30s`，tick 发送 `WATCHDOG=1` |
| `OnFailure=` | `airy-incident@%n.service` |
| `StartLimitBurst=` / `StartLimitIntervalSec=` | `5` / `300`（[Unit] 段） |
| `User=` / `Group=` | `airy` / `airy`，附加组 `airy-alert airy-log` |
| `MemoryMax=` / `MemoryHigh=` | `1G` / `800M` |
| `CPUQuota=` / `TasksMax=` | `100%` / `256` |
| `LimitNOFILE=` | `131072` |
| `IOScheduling*` | `best-effort` / 优先级 `2` |
| `ProtectSystem=` / `ProtectHome=` | `strict` / `yes` |
| `PrivateTmp=` / `NoNewPrivileges=` | `yes` / `yes` |
| `CapabilityBoundingSet=` | 空集 |
| `ReadWritePaths=` | `/var/log/agentrt`、`/var/lib/agentrt/log` |

`logger_d` 只需读字符设备并向日志目录写文件，因此不授予 capability，写权限
通过 `ReadWritePaths=` 精确收窄；`OnFailure=` 把连续启动失败交给事件响应模板
单元处理。

---

## §3 配置文件

### 3.1 路径与格式

配置文件为 `/etc/agentrt/logger.conf`，采用**严格 INI**，只接受 `[logger]`
一个分组。未知分组、未知键、缺失 `=`、行超长、整数/大小/路径非法、轮转阈值
同时为 0 都判 schema 非法，守护进程报错退出或拒绝重载，不用默认值静默运行。

仓内默认文件：`services/daemons/logger_d/etc/logger.conf`；安装到
`/etc/agentrt/logger.conf`（由 system 包持有）。`ci/gates/logger-d.sh` 校验
默认文件与内置默认值逐键一致。

### 3.2 字段

| 键 | 默认值 | 合法范围/语义 |
|---|---|---|
| `device` | `/dev/airy_log` | 绝对路径；内核日志环字符设备 |
| `path` | `/var/log/agentrt/airy.log` | 绝对路径；父目录按 0750 逐级创建 |
| `level` | `info` | `debug`/`info`/`warn`/`error`/`fatal` 或 0–4 |
| `flush_ms` | `200` | 0–60000；周期 `fdatasync` 间隔，0 表示仅轮转/退出同步 |
| `max_bytes` | `100M` | 大小支持 K/M/G；单文件字节上限 |
| `max_age_s` | `86400` | 0–2592000；单文件打开时长上限秒 |
| `keep` | `16` | 1–1024；历史与当前文件合计保留数 |

`max_bytes` 与 `max_age_s` 至少启用一项；两者同时为 0 直接拒绝。

### 3.3 热重载

SIGHUP 触发 `logd_cfg_load()` 解析完整候选配置。校验失败时整次拒绝并保留
旧配置与旧接收器；校验通过后替换运行配置并把 `max_bytes`、`max_age_s`、
`flush_ms`、`keep` 应用到文件接收器。`device` 或 `path` 改变时重建会话，旧
映射与旧文件在确认新目标可用后关闭。

---

## §4 消费与格式化

- 事件源：环注册的 eventfd；可读时调用 `logd_ring_drain()`，单次最多
  `LOGD_DRAIN_MAX=4096` 条，未取空时保留计数让下一轮立即再唤醒。
- 映射：`mmap(NULL, ring_bytes, PROT_READ, MAP_SHARED, fd, 0)`；内核拒绝可写
  或可执行映射并清除 `VM_MAYWRITE | VM_MAYEXEC`，用户态不能改动共享头或记录。
- 消费：私有 `cursor` 先按 `tail` 校正，再消费 `[cursor, committed_head)` 中
  `slot_seq == cursor + 1` 的槽位；序号不符计入 `lost` 并跳过。
- 格式化：输出一行 `UTC RFC3339 纳秒时间戳 + 级别 + 设施 + 调用者 + 转义
  payload`；可打印 ASCII 原样输出，其余转义为 `\xNN`，末尾换行剥除。
- 过滤：仅按 `level` 阈值过滤，`lines` 计全部消费记录，`sink_lost` 计格式化
  或写盘失败。

---

## §5 落盘与轮转

写入采用全量 `write()` 循环（处理 `EINTR`，`ENOSPC`/`EIO` 按错误码返回），
tick 按 `flush_ms` 调用 `fdatasync()`。轮转条件二选一：

- 按量：`bytes + 待写行长度 > max_bytes` 时先轮转再写；
- 按时：当前文件非空且打开时长达到 `max_age_s` 时在 tick 轮转。

轮转顺序：同步关闭当前文件 → 删除序号 `keep` 的旧文件 → 将 `.keep-1`..`.1`
依次后移 → 当前文件改名为 `.1` → `fsync` 父目录 → 重开当前文件。保留窗口
内文件不截断、不压缩；当前路径始终是活跃文件，历史文件按 `.1`（最新）递增。

---

## §6 可观测与失败路径

- systemd 通知：`READY=1`、周期 `WATCHDOG=1`、
  `STATUS=lines=<n> ring_lost=<n> sink_lost=<n>`。
- stderr：首次写盘失败打印一次说明，后续只累计 `sink_lost`，避免日志风暴。
- 重启：`Restart=always`；进程重启后从当前 `tail` 开始消费，窗口内丢失记录
  计入 `ring_lost`，不阻塞内核生产者。
- 门禁/单测：`ci/gates/logger-d.sh` 覆盖默认配置一致、起停、落盘与轮转；
  `logd_cfg_test.c` 覆盖 schema 拒绝路径；`logd_file_test.c` 覆盖格式化、转义、
  按量/按时轮转与保留窗口。

---

## §7 安全边界

- 文件系统：`ProtectSystem=strict`、`ProtectHome=yes`、`PrivateTmp=yes`，
  仅 `/var/log/agentrt` 与 `/var/lib/agentrt/log` 可写；无 capability。
- 用户与组：`airy:airy`，附加组只给告警读取与日志写入所需的
  `airy-alert`、`airy-log`。
- 输入信任：共享环只读映射；payload 长度按记录上限截断并转义，任何不可打印
  字节不会原样进入日志文件，避免终端转义注入或二进制污染。
- 配置信任：根属主、只读配置由 systemd 单元和安装包权限保护；SIGHUP 校验
  不通过不改任何运行态字段。
- 故障隔离：`MemoryMax=1G`、`TasksMax=256`、`OnFailure=` 事件响应；日志守护
  异常不会反压内核 Ring Buffer。

---

## §8 未实现与后续规划

0.0.5 **未实现**以下内容，配置 schema 不接受对应键，验收与发行说明不得声称
已有能力：

- 按 facility/调用者/正则过滤；
- zstd/gzip 压缩归档、并行压缩与归档完整性哈希；
- 哈希链、SHA-256 + Ed25519 + TPM 2.0 签名校验（审计记录由 `audit_d` 独立
  管理，`logger_d` 不参与签名链）；
- 跨机集中转发、高可用多实例与磁盘剩余空间自适应策略；
- Capability Folding / badge 校验接入（当前无 capability 依赖）。

---

## §9 与其他模块的关系

- 内核：只通过 `/dev/airy_log` mmap、三条 ioctl 与 eventfd 交互；不直接调用
  内核内部符号。
- `agentrt-firstboot` / `agentrt-audit`：由 systemd `After=`/`Requires=` 保证
  先就绪；`logger_d` 不反向依赖它们的内部控制面。
- `audit_d`：独立审计子系统，`logger_d` 不写其存储、不共享哈希链密钥。
- `airy-incident@.service`：由 `OnFailure=` 触发的通用事件响应模板，不内嵌
  日志专属逻辑。
- `sec_d`：无直接 IPC；权限仅来自 systemd 用户、组与文件系统边界，不读取
  `agent_caps` 表。

---

## §10 相关文档

- [05-ring-buffer-logging.md](../40-dataflows/05-ring-buffer-logging.md)
- [06-logger-daemon-design.md](../40-dataflows/06-logger-daemon-design.md)
- [09-sc-log-types-contract.md](../30-interfaces/09-sc-log-types-contract.md)
- [10-unify-design.md](../10-architecture/10-unify-design.md)

---

## 修订历史

| 版本 | 日期 | 变更 |
|---|---|---|
| v1.0.1-fix3 | 2026-12-28 | 对齐 0.0.5 实际实现：`agentrt-logger.service`、`/etc/agentrt/logger.conf` 严格 INI、只读 mmap、eventfd 批量消费、按量/按时轮转、安全边界；未实现的压缩、内容过滤、审计哈希链、Capability Folding 移入 §8 |
| v1.0.1 | 2026-07-21 | 初稿 |
