Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# Logger Daemon 设计
> **文档定位**：A-ULP（统一日志与打印系统）Logger Daemon 的已实现设计——事件循环、只读 mmap 消费、格式化、过滤、落盘轮转与热重载\
> **文档版本**：v1.0.1-fix3\
> **最后更新**： 2026-12-28\
> **上级文档**：[Airymax Unify Design 总纲](../10-architecture/10-unify-design.md) §5\
> **设计依据**：综合修正方案 §4.2.2（A-ULP 设计）+ §6.2.1 C-07（DMA 一致性内存修正）

---

## SSoT 声明

> **单一权威源声明**：本文件是 **Logger Daemon 用户态消费侧** 的唯一权威源。`logger_d` 的进程模型、`/etc/agentrt/logger.conf` 严格 INI schema、eventfd 批量消费、格式化边界、按量/按时轮转与热重载语义以本文件为准；内核侧 Ring Buffer 布局与发布协议以 [05-ring-buffer-logging.md](05-ring-buffer-logging.md) 为准，128B 记录格式以 [09-sc-log-types-contract.md](../30-interfaces/09-sc-log-types-contract.md) 为准。
>
> 本文件只记录 0.0.5 已落地并受门禁保护的行为。未落地能力单列于 §8，不得以「设计已写」视为已实现。

---

## §1 进程与接口

### 1.1 职责边界

`logger_d` 是 `/dev/airy_log` 的消费者，不生产日志、不写共享头。它把内核
Ring Buffer 中的 128B 二进制记录格式化为纯文本行，按级别过滤后写入
`/var/log/agentrt/airy.log`，并执行按大小或按时间的轮转。内核 fastpath 只做
`reserve → memcpy → commit`，格式化、磁盘 IO 与轮转全部在用户态完成。

### 1.2 systemd 编排

unit 为 [`agentrt-logger.service`](../../../agent-linux/system/units/agentrt-logger.service)：

- 启动顺序：`After=` / `Requires=` `agentrt-audit.service`、`agentrt-firstboot.service`，
  `PartOf=agentrt.target`，`WantedBy=agentrt.target`。
- 进程：`Type=notify`，`ExecStart=/usr/sbin/logger_d --config=/etc/agentrt/logger.conf`，
  `ExecReload=/bin/kill -HUP $MAINPID`，`Restart=always`，`WatchdogSec=30s`。
- 运行身份：`User=airy`、`Group=airy`，附加组 `airy-alert airy-log`；
  `ProtectSystem=strict`、`ProtectHome=yes`、`PrivateTmp=yes`，
  `ReadWritePaths=/var/log/agentrt /var/lib/agentrt/log`，`NoNewPrivileges=yes`，
  仅保留实际需要的路径与权限。
- 资源边界：`MemoryMax=1G`、`MemoryHigh=800M`、`CPUQuota=100%`、
  `TasksMax=256`、`LimitNOFILE=131072`；`IOSchedulingClass=best-effort`、
  `IOSchedulingPriority=2`。
- 故障联锁：`OnFailure=airy-incident@%n.service`，连续失败窗口由
  `StartLimitBurst=5`、`StartLimitIntervalSec=300` 界定。

### 1.3 事件模型

进程通过 `libairy` 的 daemon 框架运行，事件源只有两个：

1. 日志环 eventfd：可读时调用 `logd_ring_drain()`，单次最多消费
   `LOGD_DRAIN_MAX`（4096）条；若本轮未取空，保留 eventfd 计数，下一轮事件
   循环立即再次唤醒。
2. 周期 tick：兜底排空、超时轮转、周期性 `fdatasync()`、向 systemd 发送
   `WATCHDOG=1` 与 `STATUS=lines=… ring_lost=… sink_lost=…`。

空闲时不做无谓唤醒；SIGHUP 重新校验整份配置，非法则整次拒绝并保留旧配置。

---

## §2 mmap 消费

### 2.1 整区只读映射

`logd_ring_open()` 先以 `AIRY_LOG_IOC_GEOM` 取几何，校验 ABI 版本、128B 记录
大小、2 的幂容量以及 `hdr_size + capacity * record_size <= ring_bytes`，再以
一次整区只读映射接入：

```c
map = mmap(NULL, (size_t)geom.ring_bytes, PROT_READ, MAP_SHARED, fd, 0);
if (map == MAP_FAILED) {
    close(fd);
    return -AIRY_EIO;
}
```

内核 `airy_log_ring_mmap()` 只接受只读共享映射，可写/可执行映射返回
`-EACCES`，并通过清除 `VM_MAYWRITE | VM_MAYEXEC` 阻止映射后 `mprotect()`
升级权限（见 05 §1.2）。因此共享头与记录对所有用户态进程都不可写。

### 2.2 共享头与私有游标

映射布局与内核完全一致：偏移 0 是 40B `struct airy_log_ring_header`，`hdr_size`
之后是 `capacity` 个 128B 槽位。`head` / `committed_head` / `tail` / `frozen`
全部由内核生产者维护，`tail` 在生产者覆盖写时前移。守护进程只读共享头，把
消费位置保存在自己的 `struct logd_ring.cursor`，因此多个消费者之间没有写竞争。

### 2.3 批量消费算法

1. 以 `__ATOMIC_ACQUIRE` 读取 `committed_head` 与 `tail`。
2. 若私有 `cursor < tail`，说明槽位已被覆盖，差值计入 `lost`，`cursor = tail`；
   若 `cursor > head`，收敛到 `head`。
3. 逐条检查槽位 `slot_seq(rec) == cursor + 1`；不等于说明槽位已被覆盖，
   计入 `lost` 并跳过；相等才交给 `emit()`。
4. 消费到 `committed_head` 或达到 4096 条上限后返回；未取空时保留 eventfd
   计数触发下一轮。

消费者不做任何共享写操作，也不假设记录在映射区长期有效；每条记录都在回调
内完成格式化并拷贝到私有缓冲区后再写盘。

### 2.4 缓存一致性

用户映射与内核直接映射指向同一组已缓存物理页，x86_64 缓存一致；内核在
`committed_head` 发布前完成 `smp_wmb()`，消费者以 acquire 读取后即可看到
完整记录。

---

## §3 格式化

### 3.1 输出格式

`logd_fmt()` 把记录格式化为一行纯文本（UTC、RFC3339 纳秒精度）：

```
2026-12-28T05:50:27.123456789Z INFO  kern[12] message text
```

字段依次为 UTC 时间戳、5 级大写级别（`DEBUG`/`INFO`/`WARN`/`ERROR`/`FATAL`）、
设施名（`kern` 或 `fac-XXXX`）、调用者 ID 与转义后的 payload。

### 3.2 payload 边界

payload 按 `rec->payload_len` 读取，超过 `sizeof(rec->payload)` 时截断到记录
内长度，防止越界。可打印 ASCII（0x20–0x7e）原样输出，其余字节转义为
`\xNN`，并剥除末尾换行，保证落盘始终是纯文本、可直接被 `grep`/`awk` 处理。
当前不按 facility 注册结构化解析器；新增解析器必须带长度边界与畸形输入单测。

---

## §4 过滤与热重载

### 4.1 级别过滤

配置项 `level` 取 `debug`/`info`/`warn`/`error`/`fatal` 或 0–4 数字。记录级别
低于阈值时跳过落盘；`lines` 计数包含被过滤的记录，`sink_lost` 只统计格式化
或写盘失败。0.0.5 不支持按 facility、调用者或内容正则过滤，这些规则未在配置
schema 中开放。

### 4.2 SIGHUP 热重载

`ExecReload` 发送 SIGHUP 后，`logd_cfg_load()` 解析完整候选配置：未知分组、
未知键、非法取值、轮转阈值同时为 0 都会整次拒绝，运行中的旧配置保持不变。
校验通过后原子替换配置并应用到文件接收器：`max_bytes`、`max_age_s`、
`flush_ms`、`keep` 立即生效；设备或路径变化时先关闭旧会话再重开新目标。
`device` 或 `path` 非法时由解析阶段直接拒绝，不会半更新。

---

## §5 落盘与轮转

### 5.1 配置 schema

配置文件 `/etc/agentrt/logger.conf` 为严格 INI，只接受 `[logger]` 一个分组：

| 键 | 默认值 | 语义 |
|---|---|---|
| `device` | `/dev/airy_log` | 内核日志环字符设备，绝对路径 |
| `path` | `/var/log/agentrt/airy.log` | 落盘路径，父目录按 0750 逐级创建 |
| `level` | `info` | 最低落盘级别 |
| `flush_ms` | `200` | 周期 `fdatasync` 间隔毫秒，0 表示仅轮转/退出同步 |
| `max_bytes` | `100M` | 单文件大小上限，支持 K/M/G |
| `max_age_s` | `86400` | 单文件存活上限秒，最大 30 天 |
| `keep` | `16` | 轮转历史与当前文件合计保留上限，范围 1–1024 |

`max_bytes` 与 `max_age_s` 至少启用一项。仓内默认文件与内置默认值逐键一致，
由 `ci/gates/logger-d.sh` 固化为判据。

### 5.2 写入与同步

每条格式化行通过 `write()` 全量写入，处理 `EINTR`；`ENOSPC` 映射为
`-AIRY_ENOSPC` 并计入 `sink_lost`，其他 IO 错误映射为 `-AIRY_EIO`。首次写入
前创建父目录与文件（0640、父目录 0750）；tick 按 `flush_ms` 调用 `fdatasync()`，
轮转和退出时强制同步。

### 5.3 按量/按时轮转

- 按量：当前字节数加待写行长度超过 `max_bytes` 时先轮转再写。
- 按时：当前文件非空且打开时长达到 `max_age_s` 时在 tick 中轮转。
- 轮转顺序：同步关闭当前文件 → 删除序号 `keep` 的旧文件 → 将 `.keep-1` 到
  `.1` 依次后移 → 将当前文件改名为 `.1` → `fsync` 父目录 → 重开新文件。
  保留窗口内的文件不做截断，编号从 `.1`（最新）递增。

0.0.5 不压缩归档、不删除「超过保留数量的活跃文件」以外的旧数据、不做磁盘
剩余空间预测；压缩与归档策略属于后续版本规划（§8）。

---

## §6 崩溃与恢复

- `logger_d` 自身不持久化消费游标。进程重启后 `cursor` 从 0 开始，先按内核
  当前 `tail` 校正，避免读到已覆盖槽位；重启窗口内未落盘的记录可能计入
  `ring_lost`，但不会阻塞内核生产者。
- 守护进程崩溃由 `Restart=always` 拉起；启动时 `on_start()` 先排空一次环并
  发送 `READY=1`，因此 systemd 就绪不等于环已空。
- 内核 Ring Buffer 位于 `alloc_pages()` 连续页，不随守护进程退出释放；系统
  挂起/恢复不重置环状态。用户态映射只读，崩溃不会破坏共享头。
- 落盘文件在轮转中先写新文件再重命名，崩溃最坏损失当前未 `fdatasync` 的尾部
  记录，不会产生半截已轮转归档。

---

## §7 可观测面

- systemd 通知：`READY=1`、周期 `WATCHDOG=1`，以及
  `STATUS=lines=<n> ring_lost=<n> sink_lost=<n>`。
- stderr：首次落盘失败打印一次提示，后续只计数，避免日志风暴。
- 门禁与单测：`ci/gates/logger-d.sh` 校验默认配置一致性、起停与落盘轮转；
  `logd_cfg_test.c` 覆盖严格 schema 与非法配置拒绝；`logd_file_test.c` 覆盖
  格式化、转义、轮转与保留窗口。
- 性能指标（吞吐、CPU、延迟）尚未建立在册实机基线；0.0.5 不发布未实测数字，
  后续用统一 soak 采样补齐。

---

## §8 未实现与后续规划

以下内容在 0.0.5 **未实现**，不得在配置、文档或验收中当作已有能力：

- 按 facility、调用者或正则的内容过滤；
- zstd/gzip 压缩归档与并行压缩；
- 哈希链、SHA-256 + Ed25519 + TPM 2.0 审计签名与链尾校验（`audit_d` 独立
  承担审计记录，不与 `logger_d` 共享哈希链）；
- 多守护进程 HA、跨机集中转发与磁盘剩余空间自适应降级；
- capability badge 校验与 Capability Folding 接入。

上述能力若在后续版本落地，必须同时补配置 schema、失败路径用例、门禁与实机
证据，再回填本文件与功能归属账本。

---

## §9 相关文档

- 内核 Ring Buffer：[05-ring-buffer-logging.md](05-ring-buffer-logging.md)
- 记录格式契约：[09-sc-log-types-contract.md](../30-interfaces/09-sc-log-types-contract.md)
- 模块级说明：[12-logger-daemon-module.md](../20-modules/12-logger-daemon-module.md)
- 运行单元：[agentrt-logger.service](../../../agent-linux/system/units/agentrt-logger.service)

---

## 修订历史

| 版本 | 日期 | 变更 |
|---|---|---|
| v1.0.1-fix3 | 2026-12-28 | 对齐 0.0.5 实现：整区只读 mmap、eventfd 批量消费、严格 INI、按量/按时轮转、SIGHUP 整份校验；把压缩归档、内容过滤、审计哈希链、Capability Folding 移入 §8 未实现清单并删除虚构性能数字 |
| v1.0.1 | 2026-07-21 | 初稿 |
