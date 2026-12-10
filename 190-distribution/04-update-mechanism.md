Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）更新机制设计详细规范
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）内核热更新、原子更新与回滚机制详细设计\
> **文档版本**：v1.0.3\
> **最后更新**： 2026-12-10\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0

> **实装状态（0.0.5）**：本文是目标设计，未随 0.0.5 交付。0.0.5 的实际更新路径是 `dnf upgrade`（上游 openEuler 仓库 + 自建包），`kernel/arch/*/configs/airy_defconfig` 未启用 `CONFIG_LIVEPATCH`，`distro/ostree/` 只有 treefile 与 compose 说明、无 compose 产物。§1.1 的三项目标、§3 的 livepatch、§4 的 rpm-ostree 与 §6 的回滚均为**规划态**；0.0.x 的实际更新边界见 §2.1。

---

## 1. 设计目标与范围

### 1.1 设计目标

agent-linux（AirymaxOS）更新机制设计旨在为运行中的系统提供安全、原子、可回滚的更新能力。本设计聚焦三大目标：

1. **内核热更新（livepatch）支持**：通过 kpatch + livepatch 框架对运行中内核打补丁，无需重启
2. **rpm-ostree 原子更新**：整个系统（内核 + 用户态）作为单一原子事务更新，全有或全无
3. **回滚机制 100% 覆盖**：每次更新后系统保留前两版本，一键回滚至任意历史版本，回滚时间 ≤ 30 秒

### 1.2 适用范围

- Linux 6.6 内核基线 livepatch 子系统（CONFIG_LIVEPATCH=y）
- rpm-ostree 原子更新框架
- GRUB2 引导加载器的多版本管理
- 12 daemon 的滚动重启（systemd + livepatch）
- MemoryRovol 数据卷的版本兼容性

### 1.3 术语规范

本设计严格遵守 agent-linux 术语规范：agentrt（用户态）称为**微核心**（micro-core），agent-linux（OS 发行版）称为**微内核**（micro-kernel）。所有外部 Linux 发行版统一表述为"主流 Linux 发行版"，禁止使用 主流 Linux 发行版/主流 Linux 发行版 字样。更新机制与 agentrt 之间属于 IRON-9 v3 [IND] 完全独立层。

### 1.4 更新场景矩阵

| 场景 | 机制 | 重启需求 | 停机时间 | 适用 |
|------|------|----------|----------|------|
| 安全补丁（CVE） | livepatch | 无需重启 | 0 | 紧急修复 |
| 内核小版本（6.6.0 → 6.6.1） | rpm-ostree + 重启 | 需重启 | 5-10 分钟 | 定期更新 |
| 用户态 daemon 更新 | rpm-ostree + 滚动重启 | 部分重启 | 单服务 < 1 秒 | 应用更新 |
| 大版本升级（1.0 → 2.0） | rpm-ostree rebase | 需重启 | 5-15 分钟 | 年度升级 |
| 紧急回滚 | rpm-ostree rollback + 重启 | 需重启 | ≤ 30 秒 | 故障恢复 |
| 版本发现（0.0.x） | 发行通道清单 + `airy-update check` | 无需重启 | 0 | 全量系统 |

---

## 2. 更新通道与版本发现（0.0.x 落地）

### 2.1 能力边界

0.0.x 全系以 openEuler 为基底（决策 B-01），0.0.7 前自有包只随安装介质出厂，
装完的系统上没有承载 AirymaxOS 自身版本的软件源；自有仓库与签名自 0.0.8 起落地，
原子更新属 0.1.x（M-08/M-16，见 §4 与 §5）。因此 0.0.7 前的「更新」只有三项，
边界之外一律明示不可为——用提示代替能力，等于把「装得上」当成「升得了」：

| 能力 | 0.0.x 机制 | 明确不做 |
|------|-----------|----------|
| 版本发现 | 发行通道清单 + `airy-update check` | 不做增量差分、不做灰度发布 |
| 基底勘误升级 | `dnf upgrade --refresh`（四段 openEuler 源） | 不做基底版本跃迁（SP2→SP3）的自动升级 |
| 跨版本升级 | 重新烧录介质，清单给出 ISO 摘要 | 不做原地跨版本升级（无原子通道） |

「同版本不同构建」是 0.0.x 的真实形态：`airymaxos-release-0.0.3-19` 与
`-0.0.3-22` 的 `VERSION_ID` 完全相同而载荷不同。故版本身份必须是三元组；
只读 `VERSION_ID` 会把两次构建当成同一个系统，也会把一次重建说成升级。

### 2.2 本地版本身份（SSoT）

| 字段 | 来源 | 用途 |
|------|------|------|
| `version` | `/usr/lib/os-release` 的 `VERSION_ID`（唯一事实源 `distro/release/os-release`） | 主版本比较 |
| `build` | `airymaxos-release` 的 `%{RELEASE}`（`rpm -q --qf '%{RELEASE}'`） | 同版本内区分构建 |
| `kernel` | `uname -r` | 诊断与清单对照 |

派生路径（`/etc/system-release`、`PRETTY_NAME`）不得参与解析：它们是
`VERSION_ID` 的投影，从投影反解版本等于把格式当成契约。

比较规则：先按三段数值比较 `version`；相等再比 `build` 的整数段。
`build` 不同只能得出「同版本重建」，不得表述为「有新版本」。

现有 tag 不带构建号：同一 tag 重建时 `version` 不变而 `build` 前进
（0.0.3 的 19 → 22 即此形态）。故「最新」只能指向 tag，「是不是
同一个系统」只能由三元组回答，两者不可互相替代。

### 2.3 发行通道清单

清单是发布流水线的确定性产出，不是手写文件，与 `.sha256sum` 同源：

| 项 | 取值 |
|----|------|
| 托管 | GitHub Release 资产 |
| 地址 | `https://github.com/openairymax/agent-linux/releases/latest/download/channel.json`（`x86_64`）；其余架构为同目录的 `channel-<arch>.json` |
| 选型理由 | 静态资产，无 API 配额、无需令牌、可被 CDN 缓存；不解析 HTML 页面 |
| 生成 | `tools/release-engineering/` 的清单生成器，与 `.sha256sum` 同一遍读文件产出 |
| 可见性 | 只有非 prerelease 的 Release 会被 `/releases/latest/download/` 命中，「未取证不得进 latest」由托管方机械保证，不靠人工置位 |
| 签名 | 0.0.x 由 HTTPS 保证链路；GPG 随 0.1.x 自有仓库签名一并引入 |
| 落地域名 | `github.com` 及其资产 CDN `release-assets.githubusercontent.com`、`objects.githubusercontent.com`；取件重定向后的最终地址与清单内的资产地址都按同一集合复核 |

清单按架构分名，同一 Release 页可并存多份：`x86_64` 沿用 `channel.json`，
其余架构为 `channel-<arch>.json`（`aarch64`、`riscv64`、`loongarch64`）。
`x86_64` 不改名是硬约束——0.0.5 装机端的取件地址写死在这个名字上，改名
等于让存量机器永远收不到更新；`schema_version` 与字段集不因架构而变，
架构只体现在文件名上。一份清单只声明一台架构的 `iso` 与 `kernel`：混装
两台架构的载荷，客户端就得按自己的架构做二次挑选，而清单校验是「整份
可信或整份不可信」，没有字段级的可选面。本机没有对应清单时走「尚未发
版」，不回落到 `x86_64`——把 x86_64 的 ISO 摘要在 aarch64 上渲染成「可
升级」，等于把机器引向一份装不上的介质。

`schema_version=1` 的最小形态：

```json
{
  "schema_version": 1,
  "channel": "stable",
  "version": "0.0.4",
  "build": 3,
  "released_at": "2026-11-20T00:00:00Z",
  "iso": {"name": "airymaxos-0.0.4.iso", "size": 0, "sha256": "..."},
  "kernel": {"nevra": "airymaxos-kernel-0.0.4-3.x86_64", "sha256": "..."},
  "notes_url": "https://github.com/openairymax/agent-linux/releases/tag/v0.0.4"
}
```

客户端只接受 `schema_version` 在白名单内、`sha256` 为 64 位十六进制、
`notes_url` 落在发行域白名单内的清单；任一字段缺失或越界即整份判不可信
并退出报错，不做「尽量理解」。清单若带 `iso.url`，其域名必须属于同一
白名单，否则不渲染也不下载：远端字段不得把客户端变成任意地址的下载器。

`channel` 的白名单在 0.0.x 只有 `stable` 一项，非 `stable` 一律判不可信。
字段为 0.1.x 预留，但本阶段不提供切换入口：让用户把 rc 当正式版装上的
代价，远大于少一个功能；而少一个开关可以用改代码补回来，装错系统不能。

生成器是「身份链」的末端，不是手写清单的替代品。它至少断言两条：
`iso.sha256` 等于 `iso-oci.txt` 记录的摘要，`build` 等于
`airymaxos-release` NEVRA 的 `Release`。缺这两条，清单只是又一组
看起来对的字符串——0.0.3 已付过一次代价：发布页描述的取件形态与线上
制品不一致（单层、无 `chunk-size`），而链路上没有任何环节把它判成错。

### 2.4 客户端 airy-update

单文件 Python 3 实现，安装为 `/usr/bin/airy-update`，与 `airy-bench`
同族；目录与命名随 `50-engineering-standards/10-coding-style`。取件地址由
本机架构决定（`platform.machine()`）：`x86_64` 取 `channel.json`，其余取
`channel-<arch>.json`；拼名规则只在 `model.feed_url` 一处实现，取件层只
消费它的结果，不各自拼串。

| 子命令 | 网络 | 权限 | 行为 | 退出码 |
|--------|------|------|------|--------|
| `check` | 是 | 普通用户 | 取清单、比对、原子写状态 | 0 最新或远端未发版 / 10 有新版 / 1 失败 |
| `status` | 否 | 普通用户 | 只读状态与本地身份 | 0 有状态 / 1 无状态 |
| `apply` | 是 | `root` | 仅基底勘误的事务级升级 | 0 成功 / 1 失败 / 20 需重装介质 |
| `notify` | 否 | 会话用户 | 有新版且未提醒过则发桌面通知 | 0 |

状态文件 `/var/lib/airy-update/state.json` 只由 `check` 写：先写同目录
临时文件再 `rename`，读者不会看到半份 JSON。字段含 `last_ok`（最近一次
成功结论）、`last_error`（最近一次失败原因）、`notified`（已提醒过的
`version/build` 对）。失败不覆盖 `last_ok`：一次 DNS 故障不该让系统
「忘记」已知的新版本。

`apply` 先用 `--assumeno` 求解事务计划，再据同一计划执行；计划中出现
基底版本跃迁（包集合跨 SP 段迁移）即停止并返回 20，同时打印清单中的
`iso.sha256` 与介质名。判定只看事务内容，不看版本号猜测。

### 2.5 定时与提醒

| 单元 | 关键参数 | 说明 |
|------|----------|------|
| `airymax-update-check.timer` | `OnCalendar=daily`、`RandomizedDelaySec=6h`、`Persistent=true` | 随机化避免同一镜像的终端集中取件 |
| `airymax-update-check.service` | `Type=oneshot`、`After=network-online.target` | 失败只记 journal，不做重试风暴 |
| `airymax-update-notify.desktop` | 会话 autostart | 调用 `notify`，同一 `version/build` 只提醒一次 |

网络与状态属系统、提醒属会话，两者不共享凭据，也不要求用户会话常驻。

### 2.6 验收

| 层 | 用例 | 判据 |
|----|------|------|
| 单元 | 版本比较：同版本不同构建、跨段、前导零 | 三态结论正确，且不依赖字符串比较 |
| 单元 | 清单校验：缺字段、坏摘要、越界域名、未知 schema | 一律判不可信，错误定位到字段 |
| 单元 | 状态原子写与失败保留 | 注入异常后 `last_ok` 不被覆盖 |
| 发布 | 生成器交叉断言：`iso` 摘要对账本、`build` 对 NEVRA | 任一不等即不产出清单，发布判失败 |
| 装机 | `airy-update status` | 三元组与 `os-release`、`rpm -q`、`uname -r` 一致 |
| 装机 | `airy-update check` | 无网络时返回 2 且不改写 `last_ok`；有网络时给出确定结论 |

「没连上」必须有独立退出码：判通过会把「没连上」记成「已是最新」，是这
类功能最常见、也是唯一无法靠人工复核发现的假绿；判失败则把「这台机器此
刻没联网」写成产品故障——定时单元在离线机器上每次开机都执行，一个恒红的
单元会盖住真正的故障。故 `check` 对链路级失败（超时、连接被拒、域名解析
失败）退出 **2（未判定）**，原因照记 `last_error`，`last_ok` 不动；定时单
元以 `SuccessExitStatus=10 2` 把「有新版」与「未判定」都排除在 failed 之
外。走到对端而拿到坏东西（5xx/403、越界地址、超大响应、TLS 校验失败、清
单不可信）仍判 1——那是真故障，不能降级成环境状态。

「尚未发版」与「连不上」是两件事。清单地址形如
`releases/latest/download/channel.json`（`x86_64`；其余架构为
`channel-<arch>.json`），远端没有任何 Release、或最新 Release 未附带该
资产时都回 404；此时客户端连上了、只是还没有可比对象，属版本生命周期的
起点，`check` 退出 0 且不改写状态。若把 404 也算作失败，
每个版本装机后的第一次日常检查必然报错，用户会学会忽略这条告警。其余
HTTP 错误码（5xx、403 等）仍判 1：那是连上了却取不到东西，是真故障。

### 2.7 与 0.1.x 的衔接

自有基底与自有仓库落地后：清单增加 `repo` 段与分离签名，`apply` 改由
原子更新承担，`airy-update` 的子命令、退出码与状态 schema 保持不变——
变化在通道，不在接口。届时 §5 的回滚能力接管失败路径，本节的「需重装
介质」分支随之删除，而不是保留为兼容路径。

---

## 3. 内核热更新（livepatch）

### 3.1 livepatch 架构

Linux 6.6 内核基线原生支持 livepatch 子系统（CONFIG_LIVEPATCH=y），允许在不重启系统的情况下替换内核函数实现：

```kconfig
# kernel/.config（节选）
CONFIG_LIVEPATCH=y
CONFIG_HAVE_LIVEPATCH=y
CONFIG_LIVEPATCH_WW=y
CONFIG_KALLSYMS_ALL=y
CONFIG_KPROBES=y
CONFIG_FUNCTION_TRACER=y
CONFIG_FTRACE=y
```

### 3.2 livepatch 模块开发

```c
/* kernel/livepatches/lp_sched_agent_fix.c */
/* 示例：修复 sched_tac 用户态调度器的 vtime 计算错误 */
#include <linux/module.h>
#include <linux/kernel.h>
#include <linux/livepatch.h>
#include <linux/sched.h>
#include <airymax/airy_q16.h>   /* [IND] 规划态示例：airy_q16.h 为规划中的内部头文件（当前 Q16.16 定义在 [SC] cognition_types.h 的 airy_q16_t），非 [SC] 12 头文件之一 */

static struct klp_func lp_vtime_fix_funcs[] = {
	{
		.old_name = "airy_sched_agent_compute_weight",
		.new_func = airy_sched_agent_compute_weight_fixed,
	},
	{ }
};

static struct klp_object lp_vtime_fix_objs[] = {
	{
		.name = "airy_kernel",
		.funcs = lp_vtime_fix_funcs,
	},
	{ }
};

static struct klp_patch lp_vtime_fix_patch = {
	.mod = THIS_MODULE,
	.objs = lp_vtime_fix_objs,
};

/* 修复后的 vtime 权重计算（修复 Token 预算溢出问题） */
static airy_weight_t airy_sched_agent_compute_weight_fixed(
	const struct airy_task_meta *meta)
{
	airy_weight_t base = meta->base_weight;
	airy_weight_t stage = meta->stage_factor;
	airy_weight_t token;
	airy_q16_t w;

	/* 修复：增加 token_budget 上界检查，避免负值 */
	__u32 budget = meta->token_budget & 0x7F;  /* 屏蔽高位 */

	if (budget < 20) {
		token = 0x10000;
	} else if (budget < 50) {
		token = 0xC000;
	} else {
		token = 0x8000;
	}

	w = (airy_q16_t)((__s128)base * stage >> 16);
	w = (airy_q16_t)((__s128)w * token >> 16);
	if (w > 0xFFFF)
		w = 0xFFFF;
	return (airy_weight_t)w;
}

static int lp_vtime_fix_init(void)
{
	return klp_enable_patch(&lp_vtime_fix_patch);
}

static void lp_vtime_fix_exit(void)
{
}

module_init(lp_vtime_fix_init);
module_exit(lp_vtime_fix_exit);
MODULE_LICENSE("GPL");
MODULE_INFO(livepatch, "Y");
MODULE_DESCRIPTION("agent-linux stc_agent vtime fix");
```

### 3.3 livepatch 应用流程

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/apply_livepatch.sh
# 应用内核 livepatch

set -euo pipefail
LP_MODULE=$1

echo "[1/4] 编译 livepatch 模块"
make -C /lib/modules/$(uname -r)/build \
     M=$(pwd) modules

echo "[2/4] 加载 livepatch 模块"
insmod "$LP_MODULE".ko

echo "[3/4] 验证 livepatch 状态"
cat /sys/kernel/livepatch/"$LP_MODULE"/transition
# 输出：0（已完成过渡）

echo "[4/4] 查看已打补丁的函数"
cat /proc/kallsyms | grep airy_sched_agent_compute_weight
# 输出示例：
# ffffffffc0a12340 t airy_sched_agent_compute_weight_fixed [lp_vtime_fix]
# ffffffffc0a12380 t airy_sched_agent_compute_weight   [airy_kernel]

echo "[完成] livepatch 已应用，无需重启系统"
```

### 3.4 livepatch 回滚

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/revert_livepatch.sh
# 回滚 livepatch

set -euo pipefail
LP_MODULE=$1

echo "[1/3] 禁用 livepatch"
echo "0" > /sys/kernel/livepatch/"$LP_MODULE"/enabled

echo "[2/3] 等待过渡完成（最多 30 秒）"
for i in $(seq 1 30); do
    transition=$(cat /sys/kernel/livepatch/"$LP_MODULE"/transition 2>/dev/null || echo "GONE")
    if [ "$transition" = "GONE" ]; then
        break
    fi
    sleep 1
done

echo "[3/3] 卸载 livepatch 模块"
rmmod "$LP_MODULE"

echo "[完成] livepatch 已回滚"
```

---

## 4. rpm-ostree 原子更新

### 4.1 rpm-ostree 架构

rpm-ostree 将整个系统（内核 + 用户态 + 配置）作为不可变的"操作系统树"（ostree）管理。每次更新生成一棵新树，原子切换：

```
┌─────────────────────────────────────────────────────────┐
│                rpm-ostree 架构                          │
├─────────────────────────────────────────────────────────┤
│  /usr  （只读，由 ostree 管理）                        │
│    ├── bin/  lib/  share/  ...                          │
│    └── 由 commit hash 标识，原子切换                   │
├─────────────────────────────────────────────────────────┤
│  /etc  （可写，三路合并：default + 用户修改 + 新版本）  │
├─────────────────────────────────────────────────────────┤
│  /var  （可写，用户数据，跨版本保留）                  │
│    └── /var/lib/agentrt/  （MemoryRovol 数据）       │
├─────────────────────────────────────────────────────────┤
│  /sysroot/ostree/deploy/airymaxos/                     │
│    ├── deploy.<hash>.0/    ← 当前活跃部署              │
│    ├── deploy.<hash>.1/    ← 前一版本（回滚用）        │
│    └── deploy.<hash>.2/    ← 前两版本                  │
└─────────────────────────────────────────────────────────┘
```

### 4.2 系统初始化（首次安装）

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/ostree_init.sh
# 初始化 rpm-ostree 系统

set -euo pipefail
REMOTE_URL=https://ostree.airymaxos.org
BRANCH=airymaxos/1.0/x86_64

echo "[1/5] 初始化 ostree 仓库"
ostree init --repo=/sysroot/ostree/repo --mode=archive-z2

echo "[2/5] 添加远程仓库（GPG 签名验证）"
ostree remote add --repo=/sysroot/ostree/repo airymaxos \
    "$REMOTE_URL" --gpg-verify \
    --gpg-import=/usr/share/airymaxos/rpm-gpg/AIRYMAXOS-GPG-KEY
# 说明：rpm-ostree/ostree 更新链路强制 GPG 校验（与本文档 GPG 签名承诺一致），
# 不使用 --no-gpg-verify；密钥由 airymaxos-gpg-keys 包随系统安装。

echo "[3/5] 拉取初始操作系统树"
ostree pull --repo=/sysroot/ostree/repo airymaxos:"$BRANCH"

echo "[4/5] 部署操作系统树"
ostree admin deploy --os=airymaxos \
    --repo=/sysroot/ostree/repo \
    airymaxos:"$BRANCH"

echo "[5/5] 验证部署"
ostree admin status
# 输出示例：
# * airymaxos 1.0.1
#     Version: 1.0.1
#     Commit: 7a8b9c0d1e2f3a4b5c6d7e8f9a0b1c2d3e4f5a6b7c8d9e0f1a2b3c4d5e6f7a8b
#     Subject: agent-linux 1.0.1 release

echo "[完成] rpm-ostree 系统已初始化"
```

### 4.3 原子更新流程图

```
┌──────────────────────────────────────────────────────────┐
│ 1. rpm-ostree upgrade                                    │
│    └→ 拉取新 commit 到本地仓库                          │
├──────────────────────────────────────────────────────────┤
│ 2. 准备新部署                                            │
│    └→ 在 /sysroot/ostree/deploy/ 创建新 deploy.X.Y      │
├──────────────────────────────────────────────────────────┤
│ 3. 三路合并 /etc                                         │
│    └→ default /etc + 用户修改 + 新版本 /etc             │
├──────────────────────────────────────────────────────────┤
│ 4. 更新 GRUB 引导条目                                    │
│    └→ 新 deploy 设为默认，原 deploy 保留                │
├──────────────────────────────────────────────────────────┤
│ 5. 提示用户重启                                          │
│    └→ 重启后进入新部署                                  │
├──────────────────────────────────────────────────────────┤
│ 6. 重启后验证                                            │
│    └→ 健康检查：12 daemon + stc_agent + MemoryRovol   │
├──────────────────────────────────────────────────────────┤
│ 7a. 验证通过 → 保留新部署                                │
│ 7b. 验证失败 → 自动回滚到前一版本                       │
└──────────────────────────────────────────────────────────┘
```

### 4.4 原子更新命令

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/atomic_upgrade.sh
# 原子更新 agent-linux 系统

set -euo pipefail
LOG=/var/log/agentrt-upgrade.log

echo "[1/5] 检查可用更新" | tee -a "$LOG"
rpm-ostree upgrade --check | tee -a "$LOG"

echo "[2/5] 下载并准备新部署（不切换）" | tee -a "$LOG"
rpm-ostree upgrade --stage | tee -a "$LOG"

echo "[3/5] 切换到新部署（下次重启生效）" | tee -a "$LOG"
rpm-ostree upgrade | tee -a "$LOG"

echo "[4/5] 显示部署状态" | tee -a "$LOG"
rpm-ostree status | tee -a "$LOG"

echo "[5/5] 提示用户重启" | tee -a "$LOG"
echo "[完成] 请执行 reboot 进入新版本" | tee -a "$LOG"
echo ""
echo "当前部署状态："
rpm-ostree status
```

---

## 5. 回滚机制

### 5.1 回滚部署状态

```bash
# 查看所有部署版本
rpm-ostree status
# 输出示例：
# * airymaxos 1.0.2
#     Version: 1.0.2
#     Commit: 1a2b3c4d5e6f...
#     Subject: agent-linux 1.0.2 release
#   airymaxos 1.0.1
#     Version: 1.0.1
#     Commit: 7a8b9c0d1e2f...
#     Subject: agent-linux 1.0.1 release

# 当前活跃版本（* 标记）为 1.0.2，可回滚到 1.0.1
```

### 5.2 回滚命令序列

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/rollback.sh
# 回滚到前一版本

set -euo pipefail
TARGET=${1:-previous}  # previous | 1.0.1 | <commit-hash>

echo "[1/6] 显示当前部署状态"
rpm-ostree status

echo "[2/6] 回滚到目标版本"
case "$TARGET" in
    previous)
        rpm-ostree rollback
        ;;
    *)
        rpm-ostree deploy --os=airymaxos "$TARGET"
        ;;
esac

echo "[3/6] 验证回滚后状态"
rpm-ostree status

echo "[4/6] 提示重启"
echo "[完成] 请执行 reboot 进入回滚版本"
echo ""
echo "回滚后部署状态："
rpm-ostree status

echo "[5/6]（可选）自动重启"
read -p "立即重启？(y/N) " -n 1 -r
echo
if [[ $REPLY =~ ^[Yy]$ ]]; then
    reboot
fi

echo "[6/6] 重启后健康检查（在启动脚本中执行）"
# /usr/lib/airymaxos/scripts/health_check.sh
```

### 5.3 自动回滚机制

系统启动后执行健康检查，若失败则自动回滚到前一版本：

```bash
#!/bin/bash
# /usr/lib/systemd/system/agentrt-health-check.service
# 启动后健康检查（systemd 服务）

[Unit]
Description=agent-linux Health Check after Boot
After=multi-user.target
ConditionPathExists=/var/lib/agentrt/.pending-upgrade

[Service]
Type=oneshot
ExecStart=/usr/lib/airymaxos/scripts/health_check.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/health_check.sh
# 启动后健康检查脚本

set -euo pipefail
CHECK_PASSES=0
CHECK_FAILS=0
MAX_FAILURES=3

echo "[健康检查] 开始..."

# 检查 1：内核版本
KERNEL_VER=$(uname -r)
echo "  [1/5] 内核版本: $KERNEL_VER"

# 检查 2：sched_tac 用户态调度器
if systemctl is-active --quiet agentrt-sched-agent; then
    echo "  [2/5] stc_agent: OK"
    CHECK_PASSES=$((CHECK_PASSES + 1))
else
    echo "  [2/5] stc_agent: FAIL"
    CHECK_FAILS=$((CHECK_FAILS + 1))
fi

# 检查 3：12 个 daemon 状态
DOWN_DAEMONS=0
for svc in gateway_d cogn_d dev_d gateway_d sched_d audit_d \
           net_d logger_d sec_d mem_d vfs_d config_d; do
    if ! systemctl is-active --quiet "$svc.service"; then
        DOWN_DAEMONS=$((DOWN_DAEMONS + 1))
    fi
done
if [ $DOWN_DAEMONS -eq 0 ]; then
    echo "  [3/5] 12 daemon: OK"
    CHECK_PASSES=$((CHECK_PASSES + 1))
else
    echo "  [3/5] 12 daemon: FAIL ($DOWN_DAEMONS down)"
    CHECK_FAILS=$((CHECK_FAILS + 1))
fi

# 检查 4：MemoryRovol PMEM 挂载
if mount | grep -q "/var/lib/agentrt/memoryrovol/pmem"; then
    echo "  [4/5] MemoryRovol PMEM: OK"
    CHECK_PASSES=$((CHECK_PASSES + 1))
else
    echo "  [4/5] MemoryRovol PMEM: FAIL"
    CHECK_FAILS=$((CHECK_FAILS + 1))
fi

# 检查 5：MGLRU 状态
if [ "$(cat /sys/kernel/mm/lru_gen/enabled)" != "0" ]; then
    echo "  [5/5] MGLRU: OK"
    CHECK_PASSES=$((CHECK_PASSES + 1))
else
    echo "  [5/5] MGLRU: FAIL"
    CHECK_FAILS=$((CHECK_FAILS + 1))
fi

echo "[健康检查] 通过: $CHECK_PASSES / 5，失败: $CHECK_FAILS"

# 如果失败超过阈值，自动回滚
if [ $CHECK_FAILS -ge $MAX_FAILURES ]; then
    echo "[健康检查] 失败次数 $CHECK_FAILS >= $MAX_FAILURES，触发自动回滚"
    rpm-ostree rollback
    rm -f /var/lib/agentrt/.pending-upgrade
    echo "[健康检查] 已回滚，系统将在下次重启时回到前一版本"
    exit 1
fi

# 检查通过，清除待升级标记
rm -f /var/lib/agentrt/.pending-upgrade
echo "[健康检查] 全部通过，本次升级固化"
exit 0
```

---

## 6. MemoryRovol 数据兼容性

### 6.1 数据版本化

MemoryRovol L1-L4 数据卷在更新过程中保留版本标记，确保跨版本兼容：

```yaml
# /var/lib/agentrt/memoryrovol/metadata.yaml
# MemoryRovol 元数据（跨更新保留）

version: 1.0.1
schema_version: 2
created_at: 2026-07-09T10:00:00Z
last_updated: 2026-07-09T15:30:00Z

layers:
  L1_raw:
    capacity_gb: 64
    used_gb: 32.5
    format: zstd_v1
    schema_compatible: [1.0.1, 1.0.2]
  L2_feat:
    capacity_gb: 64
    used_gb: 28.3
    format: hnsw_v1
    schema_compatible: [1.0.1, 1.0.2]
  L3_str:
    capacity_gb: 32
    used_gb: 12.1
    format: kg_v1
    schema_compatible: [1.0.1, 1.0.2]
  L4_pat:
    capacity_gb: 32
    used_gb: 8.5
    format: hdbscan_v1
    schema_compatible: [1.0.1, 1.0.2]
```

### 6.2 数据迁移

更新后若 schema 不兼容，自动执行数据迁移：

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/memoryrovol_migrate.sh
# MemoryRovol 数据迁移

set -euo pipefail
TARGET_VERSION=${1:-1.0.2}

echo "[1/4] 检查 MemoryRovol 元数据"
META=/var/lib/agentrt/memoryrovol/metadata.yaml
CURRENT_VER=$(yq '.version' "$META")

echo "  当前版本: $CURRENT_VER"
echo "  目标版本: $TARGET_VERSION"

if [ "$CURRENT_VER" = "$TARGET_VERSION" ]; then
    echo "[跳过] 版本已一致，无需迁移"
    exit 0
fi

echo "[2/4] 检查 schema 兼容性"
COMPATIBLE=$(yq ".layers.L1_raw.schema_compatible | index(\"$TARGET_VERSION\")" "$META")
if [ "$COMPATIBLE" = "null" ]; then
    echo "[失败] 当前数据不兼容目标版本 $TARGET_VERSION"
    exit 1
fi

echo "[3/4] 备份数据"
BACKUP_DIR=/var/lib/agentrt/memoryrovol-backup-$(date +%Y%m%d-%H%M%S)
cp -r /var/lib/agentrt/memoryrovol "$BACKUP_DIR"

echo "[4/4] 执行迁移"
airymax-memory migrate --from "$CURRENT_VER" --to "$TARGET_VERSION"

# 更新元数据
yq -i ".version = \"$TARGET_VERSION\"" "$META"
echo "[完成] MemoryRovol 数据已迁移至 $TARGET_VERSION"
```

---

## 7. 滚动重启机制

### 7.1 daemon 滚动重启

用户态 daemon 更新后，通过 systemd 滚动重启，避免全部服务同时下线：

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/rolling_restart.sh
# 12 daemon 滚动重启

set -euo pipefail

# 重启顺序：从底层到上层
# 1. 基础服务（memory_d / logger_d）
# 2. 中间服务（sched_d / audit_d / sec_d / mem_d）
# 3. 业务服务（gateway_d / cogn_d / dev_d / gateway_d / net_d / vfs_d / config_d）

PHASE1="memory_d logger_d"
PHASE2="sched_d audit_d sec_d mem_d"
PHASE3="gateway_d cogn_d dev_d gateway_d net_d vfs_d config_d"

restart_phase() {
    local phase_name=$1
    local services=$2
    echo "[$phase_name] 重启服务: $services"
    for svc in $services; do
        systemctl restart "$svc.service"
        sleep 2
        if ! systemctl is-active --quiet "$svc.service"; then
            echo "[失败] $svc 重启失败，触发回滚"
            exit 1
        fi
        echo "  $svc: OK"
    done
}

restart_phase "阶段 1/3" "$PHASE1"
restart_phase "阶段 2/3" "$PHASE2"
restart_phase "阶段 3/3" "$PHASE3"

echo "[完成] 12 daemon 滚动重启完成"
```

---

## 8. 错误码体系对接

更新机制错误码纳入 agent-linux 统一错误码体系（`include/uapi/linux/airymax/error.h`，[SC] 共享契约层）。**`AIRY_E*` 常量为正数幅值（如 POSIX errno），调用方返回 `-AIRY_E*` 产生负错误值**；[SC] error.h 中**不存在** `AIRY_DIST_*` 专用段（原虚构的 -1000~-1099 段已废弃，见 [160-compatibility/05-cross-distro.md §15.1](../160-compatibility/05-cross-distro.md)），更新机制场景复用既有段码，未来发行版专属错误码向 error.h 保留段 241-300 申请：

| 错误码 | 数值 | 含义 |
|--------|------|------|
| AIRY_ENOTSUP | 11 | livepatch 应用失败（内核不支持） |
| AIRY_EIO | 6 | rpm-ostree 更新失败 / 数据迁移失败（I/O 失败） |
| AIRY_EBUSY | 16 | 回滚失败（目标状态忙） |
| AIRY_EAGAIN | 35 | 健康检查失败（可重试） |
| AIRY_EEXIST | 2 | 依赖冲突（更新包已存在且不兼容） |
| （保留段） | 241-300 | 后续发行版专属错误码向 [SC] error.h 申请注册 |

集中错误处理示例：

```c
int airy_update_atomic(const char *target_version)
{
	int ret;

	if (!target_version) {
		ret = -EINVAL;
		goto out_err;
	}

	ret = airy_update_ostree_upgrade(target_version);
	if (ret < 0) {
		ret = -AIRY_EIO;
		goto out_err;
	}

	ret = airy_update_reboot_and_check();
	if (ret < 0) {
		ret = -AIRY_EAGAIN;
		goto out_rollback;
	}
	return 0;

out_rollback:
	airy_update_rollback();
out_err:
	return ret;
}
```

---

## 9. 五维原则映射

| 原则 | 在本设计的体现 |
|------|---------------|
| **S-1 反馈闭环** | 健康检查 + 自动回滚形成闭环 |
| **S-4 涌现性管理** | 多版本部署管理更新涌现性 |
| **E-1 安全内生** | GPG 签名 + 安全启动链 |
| **E-3 资源确定性** | 原子更新保证全有或全无 |
| **E-6 错误可追溯** | 完整更新日志 + 健康检查日志 |
| **E-8 可测试性** | 健康检查脚本可独立测试 |

---

## 10. IRON-9 v3 同源映射

| 组件 | agent-linux（[IND]） | agentrt（[IND]） |
|------|--------------------------|------------------|
| livepatch | 内核热更新 | 无 |
| rpm-ostree | 原子更新 | 无 |
| 回滚机制 | GRUB 多版本 | 无 |
| 数据迁移 | MemoryRovol schema 迁移 | 用户态数据迁移 |

agent-linux 的更新机制与 agentrt 完全独立（[IND] 完全独立层），各自演进。

---

## 11. 相关文档

- `190-distribution/README.md`（发行版管理主索引）
- `190-distribution/01-rpm-packaging.md`（RPM 打包设计）
- `190-distribution/03-installer-design.md`（安装器设计）
- `120-development-process/09-release-process.md`（发布流程，通道清单的产出方）
- `100-operations/README.md`（部署运维）
- `170-performance/02-memory-performance.md`（MemoryRovol 配置）

---

## 12. 参考材料

- Linux 6.6 `kernel/livepatch/`（livepatch 子系统）
- rpm-ostree 项目文档
- ostree 项目文档
- kpatch 工具文档
- systemd 服务管理文档
- 主流 Linux 发行版原子更新方案

---

> **文档结束** | agent-linux（AirymaxOS）更新机制设计详细规范 
