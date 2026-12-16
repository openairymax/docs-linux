Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）可重现构建设计详细规范
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）可重现构建（Reproducible Builds）的工程设计，说明哪些产物已做确定性处理、由哪道门禁验证、哪些仍只是设计目标\\
> **文档版本**：v1.0.2\\
> **最后更新**： 2026-12-10\\
> **上级文档**：[agent-linux 设计文档](README.md)\\
> **同源映射**：agentrt 构建基线（IRON-9 v3 [IND] 完全独立层，构建工具链为 agent-linux 专属）\\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论\\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0\\
> **IRON-9 v3 层次**：[IND] 完全独立层（可重现构建为 agent-linux 发行版专属）

---

## 1. 范围、边界与当前状态

### 1.1 文档定位

本文只写源码树里能指到实现的部分。判定标准：每一处"已实现"必须对应 `ci/`、`distro/` 或 `.github/workflows/` 中的真实文件与命令；找不到实现的，标注为"设计目标（未实现）"或"未验证"，并说明替代做法。

当前保证分为四层：字节级确定性（双跑 `cmp`）、输入归一（固定时间/排序/属主/路径但无字节断言）、摘要自证（落盘后重算 SHA-256）、来源证明（in-toto / SLSA 说明字节由哪次运行产出）。

### 1.2 产物覆盖与当前状态

| 产物 | 实现入口 | 确定性处理 | 当前验证强度 |
|------|----------|------------|--------------|
| SDK 源码包 | `ci/gates/tool-pack.sh` | `tar --sort=name --mtime=@epoch --owner=0 --group=0`，`gzip -n -9` | 字节级：双跑 `cmp` |
| `airy-flash` 工具 | `ci/gates/tool-pack.sh` | ZIP 全 `ZIP_STORED`、成员排序、时间固定 1980-01-01、权限固定 | 字节级：双跑 `cmp` |
| defconfig 快照 | `ci/gates/release-config.sh` | `tar` 排序/固定 mtime/属主，`xz -T1 -9` | 字节级：双跑 `cmp` |
| 源码 tarball | `ci/gates/release-source.sh` | `git archive` + `tar --sort=name --mtime=@epoch`，`xz -6 -T4` | 输入归一 + 结构自证；无双跑 |
| SPDX SBOM | `ci/gates/release-sbom.sh`、`tools/release-engineering/merge_sbom.py` | `created` 由 epoch 派生，键与关系排序，`sort_keys=True` | 构造保证；不双跑 |
| Rust SBOM | `ci/gates/rust-sbom.sh`、`ci/lib/rust_sbom.py` | 成员排序、字段白名单、不写本机路径 | 字节级：`verify` 双跑 |
| ABI 报告 | `ci/gates/release-abi.sh` | 生成时间由 epoch 换算，仓库根前缀剥除 | 构造保证；不双跑 |
| 内核/用户态 RPM | `distro/scripts/build-kernel.sh`、`build-rpms.sh` | `KBUILD_BUILD_*`、`-ffile-prefix-map`、固定 locale | 输入归一；无双跑字节比对 |
| ISO | `ci/gates/assemble.sh` → `build-iso.sh` → `iso_post.sh` | 固定 epoch、`TZ=UTC`、`LC_ALL=C.UTF-8` | **未验证**；mkksiso/xorriso 未控制 |
| OCI 基础镜像 | `ci/gates/release-oci.sh`、`ci/container/Containerfile.agent-base` | `--build-arg SOURCE_DATE_EPOCH`，构建尾统一 `touch -d` | **未验证**；无双跑 |
| 载荷 OCI 分块 | `ci/gates/payload-publish.sh` | `tar --sort=name --mtime=@0 --owner=0 --group=0` | 同轮回读；无跨轮双跑 |
| QCOW2 发行镜像 | 无 | 无 | **未实现**；`qemu-img` 仅用于安装测试 |

### 1.3 与"全产物可重现"的差距

真正具备双跑字节断言的只有 SDK、`airy-flash`、defconfig 快照与 Rust SBOM。RPM、ISO、OCI、SPDX/ABI 报告依靠"输入归一 + 摘要 + 来源证明"，不能宣称第三方可重建出逐字节相同的发行物。这条边界必须写进发布说明。

---

## 2. 确定性原理与本项目的消解方式

### 2.1 五类不可重现来源

| 编号 | 根源 | 典型表现 | 本项目对应手段 |
|------|------|----------|----------------|
| RB-01 | 时间戳嵌入 | `__DATE__`、归档 mtime、镜像创建时间 | `SOURCE_DATE_EPOCH`；`tar --mtime`；`touch -d`；`KBUILD_BUILD_TIMESTAMP` |
| RB-02 | 遍历顺序不固定 | 文件系统顺序、JSON 键顺序 | `tar --sort=name`；`LC_ALL=C sort`；`sort_keys=True`；SPDX 排序 |
| RB-03 | 随机或运行期量 | 临时名、主机名、随机 UUID | 固定 `KBUILD_BUILD_HOST`；未逐项消除 GNU build-id 等链接期量 |
| RB-04 | 构建路径嵌入 | 调试信息中的绝对路径 | `-ffile-prefix-map`；ABI 路径相对化；Rust SBOM 字段白名单 |
| RB-05 | 时区与 locale | 时间格式化随环境变化 | `TZ=UTC`、`LANG=C.UTF-8`、`LC_ALL=C.UTF-8` |

### 2.2 已落地的消解点

- **时间与属主**：发布流水线只有一个 epoch 来源，归档、报告、SBOM、容器文件时间均由其派生；归档统一 `--owner=0 --group=0 --numeric-owner`。
- **排序**：归档用 `--sort=name`；SBOM 按 SPDXID 与关系三元组排序；Rust SBOM 成员按名字排序。
- **路径与 locale**：内核 `-ffile-prefix-map`；ABI 报告剥除仓库根；Rust SBOM 只取名字、版本、许可证与锁摘要；`build-rpms.sh` 与 `build-iso.sh` 进入构建前导出 `TZ=UTC LANG=C.UTF-8 LC_ALL=C.UTF-8`。

### 2.3 尚未消解或未验证的部分

| 项 | 现状 | 说明 |
|----|------|------|
| RPM 头部 `BUILDTIME`/`BUILDHOST` | 未显式钳制 | 未设置 `use_source_date_epoch_as_buildtime`、`clamp_mtime_to_source_date_epoch` 等宏 |
| RPM 负载压缩 | 未单独固定 | 未设置 `%_binary_payload`，压缩器版本由构建机决定 |
| ISO 卷时间与目录记录 | 未控制 | `mkksiso`/`xorriso` 未固定卷日期或全部文件日期 |
| OCI image config `created` | 未控制 | `docker build` 不保证从 epoch 写 config |
| 链接期 build-id | 未固定 | 依赖工具链默认哈希，无显式约束 |
| 差异分析 | 未接入 | 仓库无 `diffoscope` 调用，失败时人工比较摘要与日志 |

---

## 3. SOURCE_DATE_EPOCH 单一来源

### 3.1 发布流水线取值

`.github/workflows/release.yml` 在检出后执行 `Compute SOURCE_DATE_EPOCH` 步骤，用 `git log -1 --pretty=%ct` 写入 `steps.epoch.outputs.value`。检出使用全量历史，保证能取到确定性提交时间。`tool-pack`、`release-sbom`、`release-config`、`release-source`、`release-abi`、`release-kernel`、`release-oci` 均显式接收该输出。

### 3.2 传播矩阵

| 门禁 | 传播方式 | 消费点 |
|------|----------|--------|
| `tool-pack` | 环境变量 | SDK tar 的 mtime；`airy-flash` 时间固定 1980，不依赖 epoch |
| `release-sbom` | 环境变量 | `merge_sbom.py` 的 `creationInfo.created` |
| `release-config` | 环境变量 | defconfig 快照 tar 的 mtime |
| `release-source` | 环境变量 | 源码 tarball 的 mtime |
| `release-abi` | 环境变量 | 报告头生成时间（`date -u -d @epoch`） |
| `release-kernel` | 环境变量经 `build-rpms.sh` 传给 `rpmbuild` | 内核 `%build` 的 `source_date_epoch` 与 `KBUILD_BUILD_TIMESTAMP` |
| `release-oci` | `--build-arg SOURCE_DATE_EPOCH` | 容器内 `touch -d` |
| `rust-sbom` | 不使用 | 产物无时间字段，确定性由排序与字段白名单保证 |

### 3.3 缺省值口径差异

| 入口 | 缺省值 | 位置 |
|------|--------|------|
| `release.yml` | 末次提交时间 | `Compute SOURCE_DATE_EPOCH` |
| `tool-pack` / `release-config` / `release-source` | `0` | 门禁内 `${SOURCE_DATE_EPOCH:-0}` |
| `release-abi` | `0` | 参数初始化 |
| `build-rpms` / 内核 spec / `build-iso` | `1468923400` | 构建驱动与 `%build` 段 |
| `release-oci` | 末次提交时间 | `git log -1 --pretty=%ct` 回退 |
| `merge_sbom.py` | 当前 UTC | 未设 epoch 时 |

同一提交本地复跑不必然等于发布流水线字节：`0`、`1468923400` 与提交时间会给出不同的 mtime 和报告日期。复核时必须显式传入发布 epoch；本地缺省值只用于同环境下两次运行可比。

### 3.4 内核与容器的额外固定

- 内核 `%build` 导出 `KBUILD_BUILD_USER=airymax`、`KBUILD_BUILD_HOST=build`，由 epoch 生成 `KBUILD_BUILD_TIMESTAMP`；`KCFLAGS` 增加 `-ffile-prefix-map=<内核源码目录>=.`，避免构建目录进入调试信息。
- `Containerfile.agent-base` 在安装与展开 SDK 后对镜像内文件执行 `touch -h -d "@${SOURCE_DATE_EPOCH}"`。

---

## 4. RPM 路径

### 4.1 源码归档

内核源码先由 `git archive` 导出，再用 `gzip -n -9` 压缩。用户态源归档由 `build-rpms.sh` 的 `make_bundle()` 生成：

```
tar --sort=name --mtime=@${SOURCE_DATE_EPOCH} \
    --owner=0 --group=0 --numeric-owner \
    --exclude=__pycache__ --exclude='*.pyc' \
    --exclude=target --exclude=.git \
    -cf - <dir> | gzip -n
```

上游 tarball 先校验：spec 中的 `# spec-lint: source-url` 或 `source-rpm` 声明带 SHA-256，驱动校验通过后才送进 `rpmbuild`。

### 4.2 编译与打包

- `build-rpms.sh` 导出 `SOURCE_DATE_EPOCH`（缺省 `1468923400`）、`TZ=UTC`、`LANG=C.UTF-8`、`LC_ALL=C.UTF-8`。
- 内核 spec 在 `%build` 重读 epoch，设置 `KBUILD_BUILD_*` 与 `KCFLAGS` 后执行 `make`。
- 内核包设置 `debug_package %{nil}`，不生成 debuginfo 子包。
- 内核包用 `%global __spec_install_post %{nil}` 关闭后处理。直接动因是 `brp-strip` 会剥掉模块尾部签名，顺带消除该后处理引入的字节差异；perf 与 bpftool 在 `%install` 内显式 strip。

### 4.3 验证边界

RPM 路径**没有**双跑字节比对门禁：`build-rpms.sh` 只产出 `build-manifest.txt`，记录 `build_id`、`source_date_epoch` 与各包摘要；`release-verify` 重算已落盘 RPM 的 SHA-256，证明清单与文件一致；`kernel-refbuild` 校验 `airy_defconfig` 的 CONFIG、LSM 与 BTF 段，属于产物就绪检查；`alk-size` 只比较两次内核镜像字节数，用于体积守恒。因此只能表述为"输入已归一、同一轮清单可自证"。

### 4.4 四架构

`release-kernel` 固定构建 x86_64、aarch64、riscv64、loongarch64 四腿，共享同一配方与 epoch/locale 规则。非本机架构通过 `cross_prefix` 交叉编译；`perf` 与 `bpftool` 只在 `%{native}` 为真时构建，因此各架构包内容集合并不完全对称。

---

## 5. ISO 路径

### 5.1 组装链路

```
ci/ci.sh assemble
  → ci/suites/distro/run-image-ci.sh
  → distro/scripts/build-iso.sh（mkksiso）
  → distro/scripts/lib/iso_post.sh（xorriso 写回、isohybrid、implantisomd5）
```

### 5.2 已固定的输入

- `build-iso.sh` 导出 `SOURCE_DATE_EPOCH`（缺省 `1468923400`）、`TZ=UTC`、`LANG=C.UTF-8`、`LC_ALL=C.UTF-8`，并设 `umask 022`。
- `run-image-ci.sh` 的 `sde_env()` 优先使用调用方 epoch；未给出时取 `distro` 子仓末次提交时间，而非发布超项目提交时间。这与 `release.yml` 口径不同，跨仓库复核需注意。
- `build-iso.sh` 写出 `iso-manifest.txt`，记录 epoch、ISO 摘要、`ks.cfg` 摘要与底座 ISO 摘要。

### 5.3 未验证的部分

ISO 的字节级确定性**未实现、未验证**：`mkksiso` 不承诺逐字节可重现，卷创建时间与目录记录顺序由工具内部决定；`iso_post.sh` 的 `xorriso -indev ... -outdev ... -boot_image any keep -map ...` 只做内容写回，未固定卷日期或全部文件日期；`isohybrid_sync.py` 重写分区表与引导表（位于 `distro/tools/`），`implantisomd5` 写入校验和，两者都改变字节且无"同输入两次写入是否相同"的断言；仓库没有 ISO 双跑比对门禁，也没有 xorriso 版本锁。

当前只能保证"同一份落盘 ISO 的摘要可被复核"，不能保证"两次组装得到同一份 ISO"。

### 5.4 当前替代保障

`build-iso.sh` 的 `write_manifest()` 写出 ISO 的 SHA-256 与 epoch；`iso-checksum` 校验上传下载后的字节；`release-verify` 核对 ISO、同名 `.sha256`、通道清单与载荷；`iso-publish` 以内容寻址校验远端分块；`attest --kind iso` 证明这盘 ISO 由哪个提交、哪次运行产出。五者共同回答"这份落盘字节是否完整、可归因"，都不回答"两次组装是否相同"。

---

## 6. OCI 镜像与载荷

### 6.1 基础镜像

`release-oci.sh` 以 `--build-arg SOURCE_DATE_EPOCH`、`AIRY_VERSION`、`RPM_ARCH`、`TZ=UTC`、`LC_ALL=C` 调用 `docker build`。`Containerfile.agent-base` 以 openEuler 24.03 LTS SP3 为基础镜像（tag 固定，未锁 digest），安装内核与 SDK，最后统一 `touch` 文件时间并清理 dnf 缓存。epoch 缺省取末次提交时间。

### 6.2 未验证边界

OCI 路径**没有**双跑字节比对：`docker build` 不保证 image config 的 `created` 字段来自 `SOURCE_DATE_EPOCH`；层摘要受基础镜像、构建器版本、文件系统与压缩实现影响，仓库未锁 `docker`/BuildKit 版本；`release-oci` 只导出并推送 `oci-image-<tag>.tar`，不比较两次构建的层 digest；`cosign sign` 绑定推送 digest，证明"签的是这份字节"，不证明"可被重建"。

### 6.3 载荷分块

`payload-publish.sh` 把 RPM 载荷打成 OCI 制品，打包参数固定为 `tar --sort=name --mtime=@0 --owner=0 --group=0 --numeric-owner`，mtime 归零而非取发布 epoch。推送前审计 `count=` 与逐包 SHA-256，推送后回读比对文件数、逐包摘要与层摘要。这保证同一批文件在本机与云端得到同一 tag 摘要，但不设跨轮双跑断言。

### 6.4 SDK 层

基础镜像展开的 SDK 来自同一发布批次的 `agent-linux-sdk-*.tar.gz`。SDK tar 有双跑字节断言，因此镜像内 SDK 文件字节与归档一致；镜像层仍受上述 OCI 未验证因素影响。

---

## 7. SDK 与烧录工具

### 7.1 打包确定性

`ci/gates/tool-pack.sh` 同时产出：

- `agent-linux-sdk-<ver>.tar.gz`：`tar --format=gnu --sort=name --mtime=@epoch --owner=0 --group=0 --numeric-owner`，再 `gzip -n -9`。
- `airy-flash-<ver>.pyz`：内联 Python 生成，成员按名字排序，时间固定 `(1980, 1, 1, 0, 0, 0)`，全部 `ZIP_STORED`，权限固定 `0755`/`0644`，`create_system=3`。

### 7.2 门禁内双跑

`tool-pack` 在临时目录再打包一次，逐文件 `cmp -s`，不一致直接失败：

```
cmp -s "${OUT}/${f}" "${work}/${f}" || die "${f} 两次打包不一致（确定性被破坏）"
```

随后执行 `python3 airy-flash-<ver>.pyz --version` 自检，确认 shebang + ZIP 结构可被 `zipimport` 正确加载。

### 7.3 范围说明

SDK 目前以源码 tarball 与单文件 pyz 交付，**没有** Python wheel / Rust crate 的发布构建。wheel/crate 的字节级可重现构建是设计目标（未实现），不在现有门禁覆盖范围内。

---

## 8. 清单、SBOM 与 ABI 报告

### 8.1 SPDX SBOM

`release-sbom` 对内核子仓与 7 个用户态子仓分别跑 `syft -o spdx-json`，再由 `merge_sbom.py` 合并为 `sbom-agent-linux-<ver>.spdx.json`。确定性来自合并器：

- `creationInfo.created` 只从 `SOURCE_DATE_EPOCH` 派生，未设时取当前 UTC。
- `packages`、`files` 按 SPDXID 排序，关系按 `(from, type, to)` 去重排序。
- 序列化使用 `sort_keys=True`，物料路径相对子仓根。

门禁不设双跑步骤，确定性由构造保证；复核方式见 `06-sbom-generation.md` §8.5。

### 8.2 Rust 依赖 SBOM

`rust-sbom generate` 从 `cargo metadata` 取组件，只写名字、版本、许可证与锁内摘要；`rust-sbom verify` 在内存中生成两份清单并逐字节比较，同时检查组件数、许可证允许集与本地路径泄漏。该路径不读 `SOURCE_DATE_EPOCH`，因为不输出时间字段。

### 8.3 syscall ABI 报告

`release-abi` 调用 `tools/abi-check` 做真实判定，报告本身只做三件事：把 epoch 换算成 ISO-8601 UTC 时间写入报告头；把仓库根前缀剥掉、路径相对化；判定失败时不产出报告。仓库不设 ABI 报告双跑门禁，确定性依赖这三条构造约束。

### 8.4 摘要清单与签名

`release-sign` 对发布资产逐一计算 SHA-256 并写入清单，再对清单做 GPG 签名。`release-verify` 在另一台 runner 上重算摘要，断言清单文件存在且一致、ISO 与同名 `.sha256` 逐字一致、通道清单的内核摘要与同架构主包同字节、载荷清单中的内核包存在且摘要相等。这是"落盘字节未变"的证明，不是"跨轮构建相同"的证明。

---

## 9. 门禁与验证矩阵

### 9.1 调度方式

所有门禁由 `ci/ci.sh <gate>` 调度，实现在 `ci/gates/`，可对着产物在本地重放。发布与镜像工作流只负责检出、编排与上传，判定逻辑不写进 YAML。

### 9.2 与确定性相关的门禁

| 门禁 | 真正断言的内容 | 与可重现的关系 |
|------|----------------|----------------|
| `tool-pack` | 两次打包逐字节相同 | 字节级双跑 |
| `release-config` | 两次快照逐字节相同 | 字节级双跑 |
| `release-source` | 解包后哨兵、子仓文件、`.git` 残留 | 结构自证，无双跑 |
| `release-sbom` | 扫描成功、合并成功 | 构造保证，无双跑 |
| `rust-sbom verify` | 两次生成逐字节相同、无本机路径 | 字节级双跑 |
| `release-abi` | 判定通过、报告可写、溯源完整 | 构造保证，无双跑 |
| `release-verify` | 摘要清单与落盘文件一致 | 传输/落盘一致性 |
| `iso-checksum` | ISO 与摘要一致 | 传输/落盘一致性 |
| `build-provenance` | 指纹接线九段未断 | 来源可归因，不判字节 |
| `build-drift` | 单段耗时是否超基线 2 倍 | 性能告警，不判字节 |
| `build-budget` | 台账基线之和是否 ≥ 实测合计 ×1.2 | 预算棘轮，不判字节 |
| `kernel-refbuild` | CONFIG、LSM、BTF 段就绪 | 产物就绪，不判字节 |
| `alk-size` | 两次内核镜像字节数相同 | 体积守恒，不判字节 |
| `attest` | subject 摘要、buildId、提交、资产集合 | 来源证明，不判字节 |
| `payload-publish` / `iso-publish` | 推送后回读摘要与分块 | 内容寻址，不判跨轮 |

### 9.3 双跑字节比对覆盖

| 产物 | 双跑字节比对 | 证据 |
|------|--------------|------|
| SDK tar | 是 | `tool-pack` 的 `cmp -s` |
| `airy-flash` pyz | 是 | `tool-pack` 的 `cmp -s` |
| defconfig 快照 | 是 | `release-config` 的 `cmp -s` |
| Rust SBOM | 是 | `rust_sbom.py` 两次生成比对 |
| 源码 tarball | 否 | 仅结构自证 |
| SPDX SBOM | 否 | 构造保证 |
| ABI 报告 | 否 | 构造保证 |
| RPM | 否 | 摘要与来源证明 |
| ISO | 否 | 摘要与来源证明 |
| OCI 镜像 | 否 | cosign digest 与摘要 |
| 载荷分块 | 否 | 同轮回读 |
| QCOW2 | 不适用 | 未实现 |

### 9.4 本地复放入口

```bash
export SOURCE_DATE_EPOCH="$(git log -1 --pretty=%ct)"
ci/ci.sh tool-pack --out out-a --version 1.0.2
ci/ci.sh tool-pack --out out-b --version 1.0.2
cmp out-a/agent-linux-sdk-1.0.2.tar.gz out-b/agent-linux-sdk-1.0.2.tar.gz
```

其余入口：`ci/ci.sh release-config snapshot --ver 1.0.2`、`release-source snapshot --ver 1.0.2`、`release-sbom --ver 1.0.2`、`rust-sbom verify`、`build-provenance --source .`。门禁自带的双跑断言会直接给出结论；手工 `cmp` 只用于独立复核 SDK。

---

## 10. 构建来源与证明

### 10.1 BUILD_ID 指纹

`distro/scripts/lib/buildid.sh` 按四级优先级取构建来源指纹：`AIRYMAX_BUILD_ID`（发布流水线显式指定，原样使用）；`AIRYMAX_RUN_ID` + `AIRYMAX_COMMIT`（生成 `r<run>-g<sha12>`）；git 短 sha（生成 `g<sha12>`，用于本地开发）；配方摘要（生成 `src-<sha12>`，用于无 git、无流水线变量的构建机）。

指纹以 `airy_build_id` 宏注入 `rpmbuild`，由 `airymaxos-release` 写入 os-release 的 `BUILD_ID` 与构建标记文件。镜像清单搬运该值，`image-verify` 比对镜像内外指纹，运行期探针 T18 回读。

### 10.2 `build-provenance` 的范围

`ci/gates/build-provenance.sh` 只做**静态接线断言**，不判定指纹取值：`buildid.sh` 仍有 `airy_build_id()` 与四级取值；`build-rpms.sh` 仍解析指纹、注入 `airy_build_id` 宏、写出 `build_id=`；`airymaxos-release.spec` 仍以 `unset` 为缺省并断言宏已注入、两处 `BUILD_ID` 逐字相等；镜像清单仍写出 `build_id=`，`image-verify` 仍比对，冒烟用例仍登记 T18。这条门禁回答"来源链有没有断口"，不回答"两份构建是否同字节"。

### 10.3 `attest` 的范围

`ci/gates/attest.sh` 生成 in-toto Statement / SLSA Provenance v1：

| 字段 | 内容 |
|------|------|
| `_type` | `https://in-toto.io/Statement/v1` |
| `predicateType` | `https://slsa.dev/provenance/v1` |
| `subject` | 单个 ISO 或整套发布资产的 `name + sha256` 集合 |
| `buildType` | `.../buildtypes/oci-iso/v1` 或 `.../buildtypes/release-assets/v1` |
| `externalParameters` | `tag`、`kind`、subject 数量；ISO 另含架构与介质相对路径 |
| `internalParameters` | `buildId`、`commit`、`repository`、`runId`、`ref` |
| `resolvedDependencies` | `git+<server>/<repo>@<commit>` 与 `gitCommit` |
| `runDetails` | builder URL 与 invocation ID |

证明不含时间戳，JSON 以 `sort_keys=True` 写出；同一组事实重复生成得到相同字节，发布时可以"保留原证明并跳过"而不是覆盖。发布后通过 OCI 注解携带 subject 摘要与 buildId，回读时校验。

### 10.4 与字节重现的边界

来源证明证明"谁在什么输入下产出了这批字节"，不证明"这批字节可被任何人重建"。当前只有 SDK、`airy-flash`、defconfig 与 Rust SBOM 具备字节级双跑证据；RPM、ISO、OCI 仍依赖摘要、签名与证明组成的信任链。

---

## 11. 跨架构

### 11.1 架构矩阵

| 架构 | 交叉前缀 | 备注 |
|------|----------|------|
| x86_64 | 本机 | 参考配置构建 `kernel-refbuild` 也固定 x86_64 |
| aarch64 | `aarch64-linux-gnu-` | 同一配方与 epoch |
| riscv64 | `riscv64-linux-gnu-` | 同一配方与 epoch |
| loongarch64 | `loongarch64-linux-gnu-` | 同一配方与 epoch |

### 11.2 共享的确定性输入

各架构共享同一份 `SOURCE_DATE_EPOCH`、`TZ`、`LC_ALL`；同一套 `build-rpms.sh` 打包规则（源归档排序、固定 mtime、属主归零）；同一份内核 spec 的 `KBUILD_BUILD_*` 与 `-ffile-prefix-map`；同一套 `build_id` 注入与清单字段。

### 11.3 跨架构验证状态

跨架构、跨机器的字节一致性**未验证**：没有"两台不同架构机器构建同一输入并比对字节"的门禁；`kernel-refbuild` 只验证配置与产物就绪；`alk-size` 只验证同配置两次构建的镜像字节数相等；交叉编译与原生编译工具链不同，`perf`/`bpftool` 只在原生架构构建，包内容集合并不完全对称；各架构 RPM 只做摘要清单与来源证明，不做双跑比对。因此跨架构目前是"输入与流程统一"，不是"输出逐字节统一"。

---

## 12. 未实现与未验证清单

| 项 | 状态 | 当前替代或后续动作 |
|----|------|--------------------|
| RPM 双跑字节比对 | 未实现 | `build-manifest.txt` 摘要、`release-verify` 重算、`attest` 来源证明 |
| ISO 双跑字节比对 | 未实现 | `iso-manifest.txt`、`iso-checksum`、`release-verify`、`iso-publish` 内容寻址 |
| xorriso / mkksiso 确定性参数 | 未实现、未验证 | 仅固定 epoch、时区与 locale；需固定卷日期与工具版本 |
| OCI 层与 image config 字节重现 | 未验证 | `touch -d` 归一文件时间；cosign 绑定发布 digest |
| SPDX SBOM 双跑门禁 | 未设 | 合并器构造保证；按 `06-sbom-generation.md` §8.5 手工复核 |
| 源码 tarball 双跑门禁 | 未设 | 解包结构自证与摘要 |
| ABI 报告双跑门禁 | 未设 | epoch 换算时间、路径相对化 |
| 载荷分块跨轮双跑 | 未设 | 推送前审计、推送后回读 |
| QCOW2 发行镜像 | 未实现 | 无发行产物；`qemu-img` 仅用于安装测试 |
| wheel / crate 字节级重现 | 未实现 | SDK 以源码 tarball 与 pyz 交付 |
| 跨架构 / 跨机器字节一致性 | 未验证 | 各架构独立构建与摘要 |
| diffoscope 差异分析 | 未接入 | 失败时人工比较摘要、清单与日志 |
| RPM 头部时间与负载压缩固定 | 未实现 | 依赖 `rpmbuild` 默认行为，未设相关宏 |

---

## 13. 安全与供应链含义

可重现构建把"信任构建者"降为"验证产物"。本项目当前处于分层中间状态：SDK、`airy-flash`、defconfig 与 Rust SBOM 可字节级双跑；RPM、ISO、OCI 通过 SHA-256 清单、GPG 签名与 SLSA 证明锁定"字节出自哪次运行、哪个提交"；但尚无证据表明第三方能从源码重建出相同字节。发布说明必须保持这三层措辞，不能把第 2 层写成第 1 层。下游验证路径：校验 GPG 签名与摘要清单；核对证明中的 `subject` 摘要、`buildId` 与提交；仅对已声明支持双跑的产物主张字节一致性；对 RPM/ISO，把重建结果作为差异分析输入，而不是"不一致即造假"的判据。

---

## 14. 相关文档

`190-distribution/README.md`（模块索引）、`01-rpm-packaging.md`（RPM 打包与 spec 约定）、`06-sbom-generation.md`（SBOM 可重复性与复核命令）、`09-release-process.md`（发布物料、epoch 与流水线阶段）、`50-engineering-standards/09-ssot-registry.md`（规则编号与权威来源）；外部参考为 Reproducible Builds 项目、Linux 6.6 `Documentation/kbuild/reproducible-builds.rst` 与 SOURCE_DATE_EPOCH 规范。

---

> **文档结束** | v1.0.2 | 190 模块 5/5 文档全部完成（100%）
