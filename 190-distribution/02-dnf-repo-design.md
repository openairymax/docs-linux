Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）dnf 仓库设计
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）dnf 软件仓库工程设计文档，覆盖仓库分层、GPG 签名、metadata 生成、镜像与回退\
> **文档版本**：v1.0.2\
> **最后更新**： 2026-12-10\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0

---

## 1. 概述

### 1.1 设计目标

agent-linux（AirymaxOS）作为智能体操作系统发行版，其 dnf 软件仓库是包分发的核心基础设施。本文档定义 dnf 仓库工程设计，目标是：

1. **仓库分层清晰**：长期目标为 stable（稳定）/testing（测试）/nightly（每日构建）三层仓库，每层用途明确。**规划态（0.0.5 未实装）**，0.0.5 的实际仓库形态见 §2.4
2. **签名可验证**：自建仓具备 metadata 分离签名能力；已装系统当前使用的上游仓库无 PGP 签名，链路完整性由 HTTPS 保证。详见 §4
3. **metadata 高效生成**：使用 createrepo_c 生成 repodata，构建驱动已使用增量更新（`--update`）
4. **多架构支持**：构建驱动的 `--arch` 接受 x86_64 / aarch64 / riscv64 / ppc64le / loongarch64，自建仓目录按 `<stream>/<arch>` 组织

### 1.2 基线约束

本设计严格遵循 Linux 6.6 内核基线，并执行以下硬约束：

| 约束项 | 取值 | 说明 |
|--------|------|------|
| 仓库格式 | dnf/yum 仓库 | repodata + RPM 包 |
| metadata 工具 | createrepo_c | C 实现；本项目未做与旧版 createrepo 的性能对照测量 |
| 签名算法 | GPG 分离签名 | 自建仓只签 `repomd.xml`；已装上游仓库不签名（见 §4） |
| metadata 格式 | XML + SQLite | 由 createrepo_c 默认产出，构建脚本未显式切换格式 |
| 仓库管理实现 | shell | 0.0.5 的仓库相关逻辑在 `distro/scripts/` 与 `ci/gates/`，无 C 实现 |
| 仓库来源 | openEuler 24.03 LTS SP3 | 0.0.5 未自建面向发行的仓库，详见 §2.4 |

### 1.3 术语规范

本文档严格遵循术语规范：agentrt（用户态运行时）= 微核心（micro-core）；agent-linux（OS 发行版）= 微内核（micro-kernel）。仓库设计独立于 agentrt（[IND] 完全独立层），不与 agentrt 共享仓库基础设施。文中不使用 主流 Linux 发行版/主流 Linux 发行版 字样，仓库实践对照一律表述为"主流 Linux 发行版"。

---

## 2. 仓库分层架构

### 2.1 三层仓库模型

**规划态（0.0.5 未实装）**

agent-linux 的长期设计采用三层仓库模型，每层用途明确：

| 仓库层 | 用途 | 更新频率 | 保留策略 | 默认启用 |
|--------|------|----------|----------|----------|
| **stable** | 生产环境稳定包 | 季度 + 紧急安全修复 | 永久保留 | 是 |
| **testing** | 候选发布包 | 周度 | 保留 90 天 | 否 |
| **nightly** | 每日自动构建 | 每日 | 保留 14 天 | 否 |

现状：源码树中不存在 stable/testing/nightly 的目录、配置或流水线实现。自建仓的流（stream）取值为 `BaseOS|AppStream|updates`（`distro/scripts/build-rpms.sh` 的 `--stream`），与三层模型无关。

### 2.2 仓库升级路径

**规划态（0.0.5 未实装）**

包从 nightly 到 stable 的晋升路径：

```
源码提交 → CI 构建 → nightly 仓库
                        ↓
                    人工评审（1 周）
                        ↓
                    testing 仓库
                        ↓
                    灰度发布（2 周）
                        ↓
                    stable 仓库
```

现状：源码树没有实现上述晋升流水线。

### 2.3 仓库 URL 结构

**规划态（0.0.5 未实装）**

```
https://repo.airymaxos.dev/
├── 1.0/                          # 1.0 系列
│   ├── stable/
│   │   ├── x86_64/
│   │   ├── aarch64/
│   │   ├── riscv64/
│   │   └── source/               # SRPM
│   ├── testing/
│   │   └── ...
│   └── nightly/
│       └── ...
├── lts/
│   └── 1.0-lts/
│       └── stable/
│           └── ...
└── gpg/
    └── RPM-GPG-KEY-airymaxos     # 公钥
```

现状：源码树中不存在 `repo.airymaxos.dev` / `mirrors.airymaxos.dev` 的任何配置或代码，也不存在上述 URL 结构。

### 2.4 0.0.5 实际仓库形态

0.0.5 的仓库形态由两部分构成，分别面向「已装系统取包」与「本项目自建产物」：

**（1）已装系统：上游四段 + 多 baseurl 回退**

唯一事实源是 `distro/repo/airymax-os.repo`，由 `airymaxos-release` 包安装为 `/etc/yum.repos.d/airymaxos.repo`。它把已装系统指向 openEuler 24.03 LTS SP3 上游仓库，共五段：

| 段 | 路径基址 | 默认 |
|----|----------|------|
| `airymaxos-base` | `openEuler-24.03-LTS-SP3/OS/$basearch/` | enabled=1 |
| `airymaxos-updates` | `openEuler-24.03-LTS-SP3/update/$basearch/` | enabled=1 |
| `airymaxos-epol` | `openEuler-24.03-LTS-SP3/EPOL/main/$basearch/` | enabled=1 |
| `airymaxos-epol-updates` | `openEuler-24.03-LTS-SP3/EPOL/update/main/$basearch/` | enabled=1 |
| `airymaxos-everything` | `openEuler-24.03-LTS-SP3/everything/$basearch/` | enabled=0 |

每段的 `baseurl` 同时列出三个镜像（`repo.openeuler.org`、清华 TUNA、华为云），由 dnf 按顺序尝试，实现客户端侧的回退。全部段 `gpgcheck=0`、`repo_gpgcheck=0`：上游包与元数据无 PGP 签名，链路完整性只由 HTTPS 保证。

`distro/specs/airymaxos-release.spec` 的 `%check` 断言该文件的段集、版本串、镜像数与标志位，避免装机期（kickstart 的 `url`/`repo` 行）与装机后的仓库集合漂移。

**（2）自建仓：签名能力可用，但未随发行启用**

`distro/scripts/build-rpms.sh --repo --gpg-key <KEYID>` 会生成 `DIR/repo/<stream>/<arch>/`：先用 `createrepo_c --update` 生成 repodata，再用 `gpg --detach-sign --armor` 只对 `repodata/repomd.xml` 生成 `repomd.xml.asc`。缺 `--gpg-key` 时直接判负。该能力在构建驱动中可用，但 0.0.5 的发行镜像与已装系统并未使用它作为包来源。

发布物料另有独立签名入口 `ci/gates/release-sign.sh`，见 §4.3。

---

## 3. 仓库目录结构

> 以下目录为规划态示意（0.0.5 未实装）；0.0.5 自建仓的实际产出路径见 §2.4 与 §5.3。包名与版本号仅为示意，不代表 0.0.5 的实际包清单。

### 3.1 单仓库目录结构

以 stable 仓库 x86_64 架构为例：

```
/var/www/repo/airymaxos/1.0/stable/x86_64/
├── repodata/
│   ├── repomd.xml                          # metadata 索引
│   ├── repomd.xml.asc                       # repomd.xml 的 GPG 签名
│   ├── primary.xml.gz                        # 主 metadata（包信息）
│   ├── filelists.xml.gz                     # 文件列表
│   ├── other.xml.gz                         # 其他元数据（changelog）
│   ├── primary.sqlite.bz2                   # SQLite 格式
│   ├── filelists.sqlite.bz2
│   └── other.sqlite.bz2
├── airymaxos-kernel-1.0.1-1.x86_64.rpm
├── airymaxos-services-1.0.1-1.x86_64.rpm
├── airymaxos-sdk-python-1.0.1-1.noarch.rpm
├── airymaxos-sdk-go-1.0.1-1.noarch.rpm
├── airymaxos-sdk-rust-1.0.1-1.noarch.rpm
├── airymaxos-sdk-typescript-1.0.1-1.noarch.rpm
└── ...
```

> **签名范围**：自建仓的实际签名只有 `repomd.xml.asc` 一份，`primary`/`filelists`/`other` 各分片不单独签名；规划中的逐分片签名未实现（见 §4）。
>
> **包清单对齐**：SDK 组为 4 包（python / rust / go / typescript），与 [01-rpm-packaging.md §1.4](01-rpm-packaging.md) 一致；原文档中的 `airymaxos-sdk-java` 不在 SDK 清单内，已移除（Java SDK 未列入 SDK 支持矩阵）。

### 3.2 SRPM 仓库结构

**规划态（0.0.5 未实装）**

源码 RPM 仓库独立维护：

```
/var/www/repo/airymaxos/1.0/stable/source/
├── repodata/
│   ├── repomd.xml
│   ├── repomd.xml.asc
│   ├── primary.xml.gz
│   ├── filelists.xml.gz
│   └── other.xml.gz
├── airymaxos-kernel-1.0.1-1.src.rpm
└── ...
```

---

## 4. GPG 签名

### 4.1 签名现状

0.0.5 的签名能力分三处，范围各不相同：

| 对象 | 实现位置 | 实际行为 |
|------|----------|----------|
| 已装系统的上游仓库 | `distro/repo/airymax-os.repo` | `gpgcheck=0`、`repo_gpgcheck=0`，不签名 |
| 自建 dnf 仓库 | `distro/scripts/build-rpms.sh` 的 `make_repo()` | 只签 `repodata/repomd.xml` → `repomd.xml.asc` |
| 发布物料 | `ci/gates/release-sign.sh` | 签 RPM、SDK 归档、pyz、defconfig 归档、ABI 报告及摘要清单，生成 `.asc`，并导出发行公钥 |

**双重签名策略（RPM 包 + 每个 metadata 文件逐一签名）为规划态（0.0.5 未实装）**：源码树中没有逐分片签名的实现。

### 4.2 metadata 签名（自建仓实际实现）

`distro/scripts/build-rpms.sh` 的 `make_repo()` 在 `--repo` 模式下执行：

```bash
# 1. 生成/增量更新 metadata
createrepo_c --update "$dest"

# 2. 只对 repomd.xml 做分离签名
gpg --batch --yes --armor --detach-sign --local-user "$GPG_KEY" \
    --output "$dest/repodata/repomd.xml.asc" \
    "$dest/repodata/repomd.xml"
```

约束：`--repo` 未同时给出 `--gpg-key` 时直接失败（`check_repo()` 判负）。

### 4.3 自动化签名入口

不存在 `system/repo_sign.sh` 这类脚本；签名入口是源码树中的真实脚本：

| 入口 | 用途 |
|------|------|
| `distro/scripts/build-rpms.sh --repo --gpg-key <KEYID>` | 构建自建仓并签 `repomd.xml` |
| `ci/gates/release-sign.sh probe` | 在长步骤前做一次真实签名自检 |
| `ci/gates/release-sign.sh key --ver VER` | 导出本次实际签名私钥对应的公钥 |
| `ci/gates/release-sign.sh artifacts --ver VER` | 签 RPM / SDK / pyz / defconfig / ABI 报告 |
| `ci/gates/release-sign.sh manifest --ver VER --tag TAG` | 生成校验和与 release notes 后签名 |

调用形态为 `ci/ci.sh release-sign <子命令>`。口令只经环境变量 `GPG_PASSPHRASE` 传入，不进入进程参数。

### 4.4 dnf 客户端配置

**实际配置（0.0.5）**：`distro/repo/airymax-os.repo` 的代表性片段如下（其余段同构，仅路径与 `metadata_expire` 不同）：

```ini
# /etc/yum.repos.d/airymaxos.repo（由 airymaxos-release 包提供）
[airymaxos-base]
name=AirymaxOS Base 24.03 - $basearch
baseurl=https://repo.openeuler.org/openEuler-24.03-LTS-SP3/OS/$basearch/ https://mirrors.tuna.tsinghua.edu.cn/openeuler/openEuler-24.03-LTS-SP3/OS/$basearch/ https://mirrors.huaweicloud.com/openeuler/openEuler-24.03-LTS-SP3/OS/$basearch/
enabled=1
gpgcheck=0
repo_gpgcheck=0
metadata_expire=6h
skip_if_unavailable=True
```

**规划态（0.0.5 未实装）**：带 `gpgkey=`、`repo_gpgcheck=1` 与 stable/testing/nightly 多段的客户端配置，需待自建仓库与密钥随发行启用后再落地。

---

## 5. metadata 生成

### 5.1 createrepo_c 实际用法

createrepo_c 是 C 实现的 metadata 生成工具（旧版 createrepo 为 Python 实现）；本项目未做两者性能对照测量。源码树中的实际调用点：

| 文件 | 调用 | 用途 |
|------|------|------|
| `distro/scripts/build-rpms.sh` | `createrepo_c --update "$dest"` | 自建仓增量更新 |
| `distro/scripts/build-desktop.sh` | `createrepo_c --general-compress-type gz --groupfile "$CL_COMPS" "$PKGDIR"` | 安装介质包目录 + comps 分组 |
| `distro/scripts/lib/closure.sh` | `createrepo_c --quiet --general-compress-type gz "$CL_POOL"` | 闭包缓存池索引 |

未使用的参数：`--workers`、`--compress-type=zst`、`--changelog-limit`、`--database`（SQLite 依赖 createrepo_c 默认产出，脚本未显式指定）。这些参数出现在旧版本文档的命令示例中，不代表 0.0.5 的构建行为。

### 5.2 repomd.xml 结构

repomd.xml 是 metadata 的索引文件，定义了所有 metadata 文件的位置与校验和（以下为格式示意）：

```xml
<?xml version="1.0" encoding="UTF-8"?>
<repomd xmlns="http://linux.duke.edu/metadata/repo">
  <revision>1720497600</revision>
  <data type="primary">
    <location href="repodata/primary.xml.gz"/>
    <checksum type="sha256">a1b2c3d4...</checksum>
    <timestamp>1720497600</timestamp>
    <size>123456</size>
    <open-size>2345678</open-size>
  </data>
  <data type="filelists">
    <location href="repodata/filelists.xml.gz"/>
    <checksum type="sha256">e5f6g7h8...</checksum>
    <timestamp>1720497600</timestamp>
    <size>98765</size>
    <open-size>876543</open-size>
  </data>
  <data type="other">
    <location href="repodata/other.xml.gz"/>
    <checksum type="sha256">i9j0k1l2...</checksum>
    <timestamp>1720497600</timestamp>
    <size>54321</size>
    <open-size>432109</open-size>
  </data>
  <data type="primary_db">
    <location href="repodata/primary.sqlite.bz2"/>
    <checksum type="sha256">m3n4o5p6...</checksum>
    <timestamp>1720497600</timestamp>
    <size>234567</size>
    <open-size>1234567</open-size>
  </data>
</repomd>
```

### 5.3 自动化生成入口

不存在 `system/repo_generate.sh` 这类脚本。实际入口即 §5.1 表中的三个脚本：

- `distro/scripts/build-rpms.sh --repo --gpg-key <KEYID>`：产出 `DIR/repo/<stream>/<arch>/`（`stream` 取 `BaseOS|AppStream|updates`），并签 `repomd.xml`。
- `distro/scripts/build-desktop.sh`：为安装介质包目录生成带 comps 的 repodata。
- `distro/scripts/lib/closure.sh`：为闭包缓存池生成索引。

**规划态（0.0.5 未实装）**：跨 stable/testing/nightly × 多架构 × SRPM 的一键全量生成脚本未实现。

---

## 6. 仓库镜像与同步

### 6.1 镜像现状

0.0.5 没有自建镜像网络，镜像相关逻辑有两处：

1. **已装系统（客户端回退）**：`distro/repo/airymax-os.repo` 每段 `baseurl` 列出三个上游镜像，dnf 按书写顺序尝试。没有 `mirrorlist=` / `metalink=`，也没有 `failovermethod`。
2. **构建期闭包收割（镜像根表）**：`distro/repo/mirrors.list` 是镜像根的唯一声明处，列出 7 个 openEuler 24.03 LTS SP3 根（官方站、南京大学、清华 TUNA、中科大、阿里云、腾讯云、华为云）。`distro/scripts/lib/closure.sh` 读取该表，并在求解前用 `distro/tools/mirror_probe.py` 做定长抽样、按实测吞吐降序排序；排序只调整尝试顺序，不删减候选集合，求解时仍一次只用一个根，失败才换下一个。

### 6.2 rsync 同步

**规划态（0.0.5 未实装）**

源码树中不存在 rsync 镜像节点或同步脚本。旧版文档中的 `rsync://repo.airymaxos.dev/...` 无源码依据。

### 6.3 镜像列表

**规划态（0.0.5 未实装）**

不存在 `/etc/yum.repos.d/airymaxos-mirrors.repo`，也不存在 `mirrors.airymaxos.dev` 的 metalink 服务。实际镜像声明只有 §6.1 所述的上游多 `baseurl` 与构建期 `distro/repo/mirrors.list`。

---

## 7. 仓库管理测试

### 7.1 仓库健康检查

**实际实现**：

| 检查 | 位置 | 判据 |
|------|------|------|
| 客户端源配置一致性 | `distro/specs/airymaxos-release.spec` 的 `%check` | 五段段名齐全；不含 `$releasever`；三家镜像各出现 5 次；`gpgcheck=0`/`repo_gpgcheck=0` 各 5 处；`enabled=1` 4 处；`everything` 为 `enabled=0` |
| 源配置烟测 | `ci/suites/distro/run-smoke.sh` 的 `repo_rows` 等函数 | 启用段的 baseurl 必须是 https 的 openEuler 镜像目录，且所有段同源 |
| 安装介质包自校验 | `distro/scripts/build-desktop.sh` 的 `check_rpms()` 与 payload 清单 | 出镜像前逐个校验 RPM，坏包使构建失败 |
| 自建仓 metadata 存在性 | `distro/scripts/build-rpms.sh` 的 `make_repo()` | `repodata/repomd.xml` 必须存在 |
| 安装介质 comps | `distro/scripts/build-desktop.sh` 的 `make_repo()` | repomd 中必须含 `type="group"` |

**规划态（0.0.5 未实装）**：`repoclosure` 依赖闭合检查、`dnf check`、`rpm -K` 逐包验签、逐分片 `.asc` 验签等命令未接入流水线。

### 7.2 性能测试

0.0.5 **未测量**可复现的仓库性能数据。旧版文档中的全量生成、增量更新、签名、`dnf makecache`、单包安装耗时数字无源码或基线依据，已删除。构建耗时仅以 `build-manifest.txt` 的 `started_at` / `finished_at` / `elapsed_s` 作台账，不作为本节性能指标。

---

## 8. 错误处理

### 8.1 仓库不可用时的降级

**实际实现**：dnf 对同一段内的多个 `baseurl` 按顺序尝试，配合 `skip_if_unavailable=True` 跳过不可达的段。没有 `failovermethod`（该键在 dnf 中已不生效）。

**规划态（0.0.5 未实装）**：旧版文档中带 `mirror.cn.airymaxos.dev` / `mirror.eu.airymaxos.dev` 等地址与 `failovermethod=priority` 的配置不存在于源码树。

### 8.2 错误码

**规划态（0.0.5 未实装）**：源码树中没有 `AIRY_REPO_*` 之类的 C 错误码，也没有定义它们的共享契约实现。实际可观察的是 shell 退出码：

- `distro/scripts/build-rpms.sh`：0 成功；2 `AIRY_EEXIST`；5 `AIRY_EINVAL`；6 `AIRY_EIO`；11 `AIRY_ENOTSUP`；12 `AIRY_EPERM`。
- `ci/gates/release-sign.sh`：0 通过；1 签名或物料失败；5 参数不满足。

### 8.3 集中错误处理

**规划态（0.0.5 未实装）**：不存在 `airy_repo_publish()` 之类的 C 函数及 `goto out_free_*` 清理链。实际实现是 shell 的 `set -euo pipefail` 加统一的 `die` 退出函数；构建失败立即终止，不带病产出镜像。

---

## 9. 五维原则映射

| 原则 | 在 dnf 仓库设计中的体现 |
|------|----------------------|
| **S-4 涌现性管理** | 长期以三层仓库分层管理包涌现性（规划态）；0.0.5 以单一上游四段 + 可选 everything 收敛源集合 |
| **E-3 资源确定性** | metadata 校验和 + 构建期 `%check` 断言源配置 |
| **E-6 错误可追溯** | 自建仓 `repomd.xml.asc`、发布物料 `.asc`、构建清单 |
| **K-2 接口契约化** | repomd.xml 是仓库契约；`airymax-os.repo` 的段集与版本串在构建期钉住 |
| **IRON-9 v3 [IND]** | 仓库设计独立于 agentrt |

---

## 10. 相关文档

- `190-distribution/README.md`（发行版管理主索引）
- `190-distribution/01-rpm-packaging.md`（RPM 打包设计）
- `190-distribution/03-installer-design.md`（安装器设计）
- `100-operations/README.md`（部署运维）
- `120-development-process/README.md`（开发流程）
- `160-compatibility/README.md`（兼容性管理）

---

## 11. 参考材料

- Linux 6.6 dnf 包管理器文档
- createrepo_c 项目
- RPM Repository Format 规范
- Reproducible Builds 项目
- 主流 Linux 发行版仓库实践
- metalink 标准

---

## 12. 版本演进

| 版本 | 仓库分层 | metadata | 签名 | 镜像 | 备注 |
|------|---------|----------|------|------|------|
| 0.1.1 | 设计 | — | — | — | 仅文档 |
| 1.0.1 | 三层 | createrepo_c | GPG | 5 节点 | 开发 |
| 1.1.0 | + lts | + 增量 | GPG | +10 节点 | LTS 支持 |
| 2.0.0 | + lts-longterm | + delta | GPG + cosign | 全球 CDN | 完整 |
| 0.0.5（文档 v1.0.2） | 未实装（上游四段） | createrepo_c（自建仓） | 仅 `repomd.xml`（自建仓） | 多上游 baseurl 回退 | 按源码树复核，规划项已标注 |

---

> **文档结束** | agent-linux（AirymaxOS）dnf 仓库设计 v1.0.2
