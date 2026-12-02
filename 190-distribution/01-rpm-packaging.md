Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）RPM 打包设计详细规范
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）发行版 RPM 包结构与打包规范详细设计\
> **文档版本**：v1.0.1\
> **最后更新**： 2026-07-21\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0

---

## 1. 设计目标与范围

### 1.1 设计目标

agent-linux（AirymaxOS）RPM 打包设计旨在为发行版构建提供可重现、可追溯、可验证的包管理标准。本设计聚焦三大目标：

1. **完整覆盖 8 子仓与 12 daemon**：将 kernel、services 等 8 子仓及其衍生的 12 个 daemon 完整打包为 RPM 包
2. **spec 文件规范统一**：所有 spec 文件遵循 K&R 风格 + Tab=8 缩进 + strscpy + goto out_free_xxx 的内核编码规范
3. **dnf 仓库可重现构建**：所有 RPM 包基于相同源码与构建环境可重现生成（reproducible build），SHA-256 一致

### 1.2 适用范围

- Linux 6.6 内核基线衍生包（kernel / core / modules / headers / devel / tools 共 6 个，配方见 `distro/specs/kernel/airymaxos-kernel.spec`）
- 12 daemon 用户态服务包（airymaxos-services-*）
- SDK 多语言包（Python / Rust / Go / TypeScript）
- CJK 字体包与 locale 数据包
- 多架构镜像构建（x86_64 / aarch64 / riscv64 / loongarch64）

> **架构差异**：`airymaxos-kernel-tools`（perf/bpftool）只能在本机架构上运行，
> 因此仅在 `%{_target_cpu}` 与 `uname -m` 相同的原生构建中产出；交叉构建的四架构
> 里其余五个内核包照常产出，tools 包缺席不是缺陷。

### 1.3 术语规范

本设计严格遵守 agent-linux 术语规范：agentrt（用户态）称为**微核心**（micro-core），agent-linux（OS 发行版）称为**微内核**（micro-kernel）。所有外部 Linux 发行版统一表述为"主流 Linux 发行版"，禁止使用 主流 Linux 发行版/主流 Linux 发行版 字样。RPM 包与 agentrt 之间属于 IRON-9 v3 [IND] 完全独立层。

### 1.4 RPM 包分类矩阵

| 类别 | 包名前缀 | 数量 | 备注 |
|------|----------|------|------|
| 内核 | airymaxos-kernel | 6 | 主包 / core / modules / headers / devel / tools（对齐 distro/specs/kernel/airymaxos-kernel.spec） |
| 用户态服务 | airymaxos-services | 12 | gateway_d / cogn_d / dev_d 等 |
| 认知运行时 | airymaxos-cognition | 3 | cognition / taskflow / mac |
| 记忆卷载 | airymaxos-memory | 4 | core / regions / forgetting / tiering |
| 安全穹顶 | airymaxos-security | 3 | cupolas / capability / lsm |
| 云原生 | airymaxos-cloudnative | 4 | container / k8s / etcd / cni |
| 系统编排 | airymaxos-system | 5 | systemd-units / init / config / docs / locales |
| 测试框架 | airymaxos-tests-linux | 6 | unit / perf / fuzz / integration / e2e / bench |
| SDK | airymaxos-sdk | 4 | python / rust / go / typescript |
| 字体 | airymaxos-fonts | 5 | cjk-zh-cn / cjk-zh-tw / cjk-ja / cjk-ko / common |
| 总计 | — | 52 | — |

---

## 2. RPM 包结构

### 2.1 顶层包结构

agent-linux 发行版顶层分为"内核"、"用户态"、"开发"三大组：

```bash
# 顶层组与依赖关系
airymaxos-base (虚拟组)
├── airymaxos-kernel              # 内核组（airymaxos-kernel.spec 6 包拆分）
│   ├── airymaxos-kernel          # 主包（身份与 install-only 声明）
│   ├── airymaxos-kernel-core     # vmlinuz 与安装期生成的 initramfs
│   ├── airymaxos-kernel-modules
│   ├── airymaxos-kernel-headers
│   ├── airymaxos-kernel-devel
│   └── airymaxos-kernel-tools    # 仅原生架构产出（perf/bpftool）
├── airymaxos-services            # 用户态服务组
│   ├── airymaxos-services-gateway
│   ├── airymaxos-services-cogn
│   ├── airymaxos-services-dev
│   ├── airymaxos-services-sched
│   ├── airymaxos-services-audit
│   └── ... (共 12 个)
├── airymaxos-cognition           # 认知运行时
├── airymaxos-memory              # 记忆卷载
├── airymaxos-security            # 安全穹顶
├── airymaxos-cloudnative          # 云原生
├── airymaxos-system              # 系统编排
├── airymaxos-fonts                # 字体
└── airymaxos-sdk                  # 开发组（可选）
```

### 2.2 文件系统布局

每个 RPM 包遵循主流 Linux 发行版的文件系统层次标准（FHS）：

```
/usr/lib/airymaxos/
├── kernel/                      # 内核镜像与模块
│   ├── vmlinuz-6.6.0-agentrt
│   ├── initramfs-6.6.0-agentrt.img
│   └── modules/6.6.0-agentrt/
├── services/                    # daemon 二进制
│   ├── gateway_d
│   ├── cogn_d
│   ├── dev_d
│   └── ...
├── cognition/                   # 认知运行时库
├── memory/                      # 记忆卷载库
└── security/                    # 安全穹顶库

/usr/lib/systemd/system/
├── agentrt-gateway.service
├── agentrt-cogn.service
└── ...

/etc/agentrt/
├── locale.conf
├── memory_tiering.conf
├── cxl.conf
├── pmem.conf
├── mglru.conf
└── ibus/config.ini

/usr/share/airymaxos/
├── locale/                      # 翻译文件
├── docs/                        # 文档
└── schemas/                     # 配置 schema

/var/lib/agentrt/
├── memoryrovol/                 # 记忆卷载数据
├── cognition/                   # 认知状态
└── logs/                        # 日志

/var/log/agentrt/              # 系统日志
```

---

## 3. spec 文件规范

### 3.1 spec 文件头部模板

所有 spec 文件必须包含以下头部信息：

```spec
# airymaxos-kernel.spec —— agent-linux 内核包 spec 文件
# SPDX-License-Identifier: AGPL-3.0-or-later OR Apache-2.0
# Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

%global airy_version 1.0.1
%{!?airy_release:%global airy_release 1}
%global kernel_version 6.6.0
%global kernel_patchlevel 0
%global sched_cprime_version 1

Name:           airymaxos-kernel
Version:        %{airy_version}
Release:        %{airy_release}%{?dist}
Summary:        agent-linux (AirymaxOS) Linux 6.6 kernel with sched_tac
License:        GPL-2.0-only OR AGPL-3.0-or-later
URL:            https://atomgit.com/openairymax/agent-linux
Source0:        airymaxos-kernel-%{version}.tar.gz
Source1:        airymaxos-kernel.config
Source2:        sched_agent_cprime.c

BuildRequires:  bc, binutils, elfutils-libelf-devel, gcc, make
BuildRequires:  bison, flex, openssl-devel
BuildRequires:  clang, llvm, libbpf-devel
Requires:       airymaxos-system >= %{version}

ExclusiveArch:  x86_64 aarch64 riscv64 loongarch64

%description
The agent-linux (AirymaxOS) kernel package contains the Linux 6.6 kernel
with sched_tac (SCHED_DEADLINE/SCHED_FIFO/EEVDF + seL4 MCS mapping) user-space
scheduler. This enables the stc_agent scheduling strategy for Agent workloads.

%package core
Summary:        agent-linux kernel core (vmlinuz + initramfs)
Requires:       airymaxos-kernel-modules = %{version}-%{release}

%package modules
Summary:        agent-linux kernel modules

%package headers
Summary:        agent-linux kernel headers for development
BuildArch:      noarch

%package devel
Summary:        agent-linux kernel development package
Requires:       airymaxos-kernel-headers = %{version}-%{release}

%package tools
Summary:        agent-linux kernel tools (perf, bpftool, etc.)
Requires:       airymaxos-kernel-core = %{version}-%{release}
```

> **tools 子包的条件定义**：模板中的 `%package tools` 与其余四个子包不同，实际配方用
> `%global native %(test "%{_target_cpu}" = "$(uname -m)" && echo 1 || echo 0)` 判定，
> 并把 `%package`/`%build`/`%install`/`%check`/`%files` 各段一并包在 `%if %{native}` 内；
> 交叉构建架构上没有可执行的 perf/bpftool，产不出该包。

> **发行号只有一个来源**：`distro/specs/airy-release` 存放当前 RPM 发行号，
> `distro/scripts/build-rpms.sh` 读取后以 `--define airy_release` 注入全部配方。
> 配方里的 `%{!?airy_release:%global airy_release 1}` 只是脱离构建驱动时的默认值：
> 抬号只改这一个文件，所有包的 NEVRA 同步前进，发行包载荷不会因 NEVRA 未变而被
> 包管理器当成「已安装」跳过。

### 3.2 %prep 阶段

```spec
%prep
%setup -q -n airymaxos-kernel-%{version}

# 应用sched_tac 内核支持补丁（暴露 SCHED_DEADLINE/SCHED_FIFO 调度类属性）
%patch0 -p1 -b .sched_cprime
%patch1 -p1 -b .sched_agent

# 准备用户态调度器源码
cp %{SOURCE2} services/sched_agent_cprime.c

# 复制默认内核配置
cp %{SOURCE1} .config
```

### 3.3 %build 阶段

```spec
%build
# 内核构建（使用 Tab=8 风格 + K&R C 风格）
make -j$(nproc) KCFLAGS="-Werror -Wmissing-prototypes" \
     HOSTCFLAGS="-Werror" \
     olddefconfig

make -j$(nproc) KCFLAGS="-Werror -Wmissing-prototypes" \
     HOSTCFLAGS="-Werror" \
     bzImage modules

# 构建 sched_agent 用户态调度器
make -C services \
     CC=gcc \
     sched_agent_cprime

# 构建内核工具
make -j$(nproc) -C tools/perf
make -j$(nproc) -C tools/bpf/bpftool
```

### 3.4 %install 阶段

```spec
%install
# 安装内核镜像
mkdir -p %{buildroot}/boot
install -m 644 arch/x86/boot/bzImage \
        %{buildroot}/boot/vmlinuz-%{kernel_version}-agentrt

# 安装内核模块
make INSTALL_MOD_PATH=%{buildroot} INSTALL_MOD_STRIP=1 \
     modules_install

# 安装内核头文件
make INSTALL_HDR_PATH=%{buildroot}/usr \
     headers_install

# 安装 sched_agent 用户态调度器
mkdir -p %{buildroot}/usr/lib/airymaxos/sched
install -m 755 services/sched_agent_cprime \
        %{buildroot}/usr/lib/airymaxos/sched/

# 安装内核工具
install -m 755 tools/perf/perf \
        %{buildroot}/usr/bin/airymax-perf
install -m 755 tools/bpf/bpftool/bpftool \
        %{buildroot}/usr/bin/airymax-bpftool

# 安装 systemd unit
mkdir -p %{buildroot}/usr/lib/systemd/system
install -m 644 agentrt-kernel-load-bpf.service \
        %{buildroot}/usr/lib/systemd/system/
```

### 3.5 %files 段

```spec
%files core
/boot/vmlinuz-%{kernel_version}-agentrt
/boot/initramfs-%{kernel_version}-agentrt.img
%attr(0755, root, root) /usr/lib/airymaxos/sched/sched_agent_cprime
/usr/lib/systemd/system/agentrt-kernel-load-bpf.service

%files modules
/lib/modules/%{kernel_version}-agentrt/

%files headers
/usr/include/linux/
/usr/include/asm-generic/
/usr/include/uapi/

%files devel
/usr/lib/modules/%{kernel_version}-agentrt/build
/usr/lib/modules/%{kernel_version}-agentrt/source

%files tools
/usr/bin/airymax-perf
/usr/bin/airymax-bpftool

%changelog
* Wed Jul 09 2026 SPHARX <dev@spharx.com> - 1.0.1-1
- Initial agent-linux (AirymaxOS) 1.0.1 release
- 应用sched_tac（SCHED_DEADLINE/SCHED_FIFO/EEVDF + seL4 MCS 映射）
- Add stc_agent user-space scheduler with Q16.16 vtime
- Add MemoryRovol L1-L4 tiered memory with CXL/PMEM support
```

---

## 4. daemon 包 spec 文件示例

### 4.1 cogn_d daemon spec 文件

```spec
# airymaxos-services-cogn.spec —— cogn_d daemon 包
%global airy_version 1.0.1
%{!?airy_release:%global airy_release 1}

Name:           airymaxos-services-cogn
Version:        %{airy_version}
Release:        %{airy_release}%{?dist}
Summary:        agent-linux LLM Inference Daemon (cogn_d)
License:        AGPL-3.0-or-later
URL:            https://atomgit.com/openairymax/agent-linux
Source0:        airymaxos-services-%{version}.tar.gz

BuildRequires:  gcc, make, cmake
BuildRequires:  airymaxos-kernel-headers >= %{version}
BuildRequires:  airymaxos-sdk-python >= %{version}
BuildRequires:  openssl-devel, libcurl-devel, json-c-devel
Requires:       airymaxos-system >= %{version}
Requires:       airymaxos-cognition >= %{version}
Requires:       airymaxos-memory >= %{version}
Requires(post): systemd
Requires(preun): systemd

ExclusiveArch:  x86_64 aarch64

%description
The cogn_d daemon provides LLM inference proxy for agent-linux (AirymaxOS).
Features include multi-provider routing, token caching, billing, and
stc_agent-aware task scheduling.

%prep
%setup -q -n airymaxos-services-%{version}

%build
mkdir -p build && cd build
cmake .. \
    -DCMAKE_BUILD_TYPE=Release \
    -DCMAKE_INSTALL_PREFIX=/usr/lib/airymaxos/services \
    -DCMAKE_C_FLAGS="-Wall -Werror -Wmissing-prototypes" \
    -DAIRY_LOCALE_DEFAULT=zh_CN.UTF-8
make -j$(nproc)

%install
cd build
make DESTDIR=%{buildroot} install

# 安装 systemd unit
mkdir -p %{buildroot}/usr/lib/systemd/system
install -m 644 ../systemd/agentrt-cogn.service \
        %{buildroot}/usr/lib/systemd/system/

# 安装默认配置
mkdir -p %{buildroot}/etc/agentrt/services
install -m 644 ../config/cogn_d.conf \
        %{buildroot}/etc/agentrt/services/

# 安装 locale 数据
mkdir -p %{buildroot}/usr/share/locale/zh_CN/LC_MESSAGES
msgfmt ../po/zh_CN.po -o \
        %{buildroot}/usr/share/locale/zh_CN/LC_MESSAGES/airymaxos-cogn_d.mo

%post
%systemd_post agentrt-cogn.service

%preun
%systemd_preun agentrt-cogn.service

%postun
%systemd_postun_with_restart agentrt-cogn.service

%files
%defattr(-, root, root, -)
/usr/lib/airymaxos/services/cogn_d
/usr/lib/systemd/system/agentrt-cogn.service
%config(noreplace) /etc/agentrt/services/cogn_d.conf
/usr/share/locale/zh_CN/LC_MESSAGES/airymaxos-cogn_d.mo
/usr/share/locale/en_US/LC_MESSAGES/airymaxos-cogn_d.mo
/usr/share/locale/ja_JP/LC_MESSAGES/airymaxos-cogn_d.mo
```

---

## 5. dnf 仓库管理

### 5.1 仓库结构

> 目标态，自 0.0.8 自有仓库起生效；自有基底发布形态自 0.0.30 起。0.0.7 前不运营自有仓库，见 §5.2。

```bash
# agent-linux 官方仓库结构
/var/www/airymaxos-repo/
├── 1.0/                          # 1.0 系列
│   ├── 1.0.1/                    # 1.0.1 版本（首个开发版本）
│   │   ├── BaseOS/
│   │   │   ├── x86_64/
│   │   │   │   ├── Packages/
│   │   │   │   │   ├── airymaxos-kernel-1.0.1-1.x86_64.rpm
│   │   │   │   │   └── ...
│   │   │   │   └── repodata/
│   │   │   │       ├── repomd.xml
│   │   │   │       └── primary.xml.gz
│   │   │   └── aarch64/
│   │   │       └── ...
│   │   ├── AppStream/
│   │   └── updates/
│   └── 1.0.2/                    # 1.0.2 版本（补丁版本）
│       └── ...
├── 1.0-lts/                      # 1.0 LTS 长期支持
│   └── ...
└── testing/                      # 测试版
    └── ...
```

### 5.2 客户端 dnf 仓库配置

**0.0.x（当前）：客户端直连 openEuler 镜像。** 已装系统的唯一源文件是
`/etc/yum.repos.d/airymaxos.repo`（由 `airymaxos-release` 提供，源文件
`distro/repo/airymax-os.repo`）。它必须与安装期 kickstart 的仓库闭包逐项
对齐，不得有独立演化：

| 段名 | 上游路径（`openEuler-24.03-LTS-SP2`） | 默认 |
|------|----------------------------------------|------|
| `airymaxos-base` | `OS` | 启用 |
| `airymaxos-updates` | `update` | 启用 |
| `airymaxos-epol` | `EPOL/main` | 启用 |
| `airymaxos-epol-updates` | `EPOL/update/main` | 启用 |
| `airymaxos-everything` | `everything` | 关闭 |

每条 `baseurl` 列三个镜像（`repo.openeuler.org`、清华 TUNA、华为云），顺序与
`ci/gates/media-fetch.sh` 一致；单个上游故障不应让系统失去升级能力。

三条硬约束由 `specs/airymaxos-release.spec` 的 `%check` 断言，漂移在构建期
失败：

- **不用 `$releasever`**：dnf 中它展开为产品版本（`0.0.3`），不是基底发行版
  版本，拼出的路径必然 404；基底版本由 `%global oe_base` 显式书写。改这一处
  必须同时改 kickstart 的 `url`/`repo` 行。
- **`gpgcheck=0` 与 `repo_gpgcheck=0`**：openEuler 24.03 LTS SP2 的软件包与
  仓库元数据均无 PGP 签名（`rpm -q --qf '%{SIGPGP:pgpsig}'` 为 `(none)`），
  非零取值会让 dnf 拒绝每一个包。链路完整性只由 HTTPS 保证。
- **段集与 kickstart 一一对应**：装机期的 `url`/`repo` 行与装完之后的客户端
  配置分属两层，两层错位就是「装得进去、装完装不了」。

**1.0（目标）：自有仓库 + 签名强制。** 布局见 §5.1。`repo.airymaxos.org` 上线
与 `airymaxos-keyring` 落地后，段名改为 `BaseOS`/`AppStream`/`updates`/
`testing`，`gpgcheck` 与 `repo_gpgcheck` 恢复为 1。

### 5.3 创建本地仓库

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/create_repo.sh
# 创建本地 dnf 仓库

set -euo pipefail
REPO_DIR=${1:-/var/www/airymaxos-repo/1.0.1}
VERSION=1.0.1

mkdir -p "$REPO_DIR"/{BaseOS,AppStream}/{x86_64,aarch64}

# 复制 RPM 包到对应目录
find /root/rpmbuild/RPMS -name "*.rpm" -exec cp {} \
    "$REPO_DIR/BaseOS/x86_64/" \;

# 生成仓库元数据
for arch in x86_64 aarch64; do
    for stream in BaseOS AppStream; do
        createrepo_c --update \
            "$REPO_DIR/$stream/$arch/"
    done
done

# 签名仓库元数据（GPG）
for arch in x86_64 aarch64; do
    for stream in BaseOS AppStream; do
        cd "$REPO_DIR/$stream/$arch/repodata/"
        gpg --detach-sign --armor repomd.xml
        cd -
    done
done

echo "[完成] 仓库已创建于 $REPO_DIR"
```

---

## 6. 可重现构建

### 6.1 可重现构建配置

```spec
# 可重现构建（reproducible build）配置
%global source_date_epoch 1468923400

%build
# 设置 SOURCE_DATE_EPOCH（确定性时间戳）
export SOURCE_DATE_EPOCH=%{source_date_epoch}

# 禁用构建路径嵌入
export CFLAGS="-ffile-prefix-map=$PWD=."
export KCFLAGS="-ffile-prefix-map=$PWD=."

# 禁用调试信息中的构建路径
make -j$(nproc) KCFLAGS="$KCFLAGS -fdebug-prefix-map=$PWD=." \
     HOSTCFLAGS="$CFLAGS" \
     bzImage modules

# 设置 RPM 构建时间戳为固定值
export TZ=UTC
```

### 6.2 构建环境标准化

```bash
# /etc/agentrt/buildenv.conf —— 可重现构建环境
# 所有构建必须在相同环境进行

# 构建容器镜像版本
BUILD_IMAGE=airymaxos-buildenv:1.0.1

# 固定编译器版本
GCC_VERSION=13.2.1
CLANG_VERSION=17.0.6
RUSTC_VERSION=1.75.0

# 固定构建参数
export SOURCE_DATE_EPOCH=1468923400
export TZ=UTC
export LANG=C.UTF-8
export LC_ALL=C.UTF-8

# 禁用并行构建的不确定性
export MAKEFLAGS="-j$(nproc) --no-print-directory"
```

### 6.3 可重现构建验证

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/verify_reproducible.sh
# 验证 RPM 包可重现构建

set -euo pipefail
PACKAGE=$1
EXPECTED_SHA256=$2

# 重新构建
rpmbuild -bb /root/rpmbuild/SPECS/$PACKAGE.spec
NEW_RPM=$(find /root/rpmbuild/RPMS -name "$PACKAGE-*.rpm" | head -1)

# 计算 SHA-256
ACTUAL_SHA256=$(sha256sum "$NEW_RPM" | awk '{print $1}')

if [ "$ACTUAL_SHA256" = "$EXPECTED_SHA256" ]; then
    echo "[OK] $PACKAGE 可重现构建验证通过"
    echo "SHA-256: $ACTUAL_SHA256"
    exit 0
else
    echo "[FAIL] $PACKAGE 可重现构建验证失败"
    echo "期望: $EXPECTED_SHA256"
    echo "实际: $ACTUAL_SHA256"
    exit 1
fi
```

---

## 7. 多架构构建

### 7.1 多架构支持矩阵

| 架构 | 优先级 | 状态 | 备注 |
|------|--------|------|------|
| x86_64 | P0 | 主架构 | 默认构建 |
| aarch64 | P0 | 主架构 | ARM 服务器 |
| riscv64 | P1 | 次架构 | RISC-V 实验 |
| ppc64le | P2 | 实验架构 | PowerPC |

### 7.2 多架构构建脚本

```bash
#!/bin/bash
# /usr/lib/airymaxos/scripts/build_multiarch.sh
# 多架构 RPM 构建

set -euo pipefail
PACKAGE=$1
VERSION=1.0.1

for arch in x86_64 aarch64 riscv64; do
    echo "[构建] $PACKAGE for $arch"
    mock -r airymaxos-$arch-$VERSION \
         --rebuild /root/rpmbuild/SRPMS/$PACKAGE-$VERSION-1.src.rpm \
         --resultdir=/var/tmp/airymaxos-build/$arch/
done

# 验证架构特定包
for arch in x86_64 aarch64 riscv64; do
    RPM=$(find /var/tmp/airymaxos-build/$arch/ \
           -name "$PACKAGE-*.$arch.rpm" | head -1)
    if [ -z "$RPM" ]; then
        echo "[失败] $arch 构建失败"
        exit 1
    fi
    echo "[成功] $arch: $RPM"
done
```

---

## 8. 错误码体系对接

发行版管理错误码纳入 agent-linux 统一错误码体系（`include/uapi/linux/airymax/error.h`，[SC] 共享契约层）。**`AIRY_E*` 常量为正数幅值（如 POSIX errno），调用方返回 `-AIRY_E*` 产生负错误值**；[SC] error.h 中**不存在** `AIRY_DIST_*` 专用段（原虚构的 -1000~-1099 段已废弃，见 [160-compatibility/05-cross-distro.md §15.1](../160-compatibility/05-cross-distro.md)），打包管理场景复用既有段码，未来发行版专属错误码向 error.h 保留段 241-300 申请：

| 错误码 | 数值 | 含义 |
|--------|------|------|
| AIRY_EIO | 6 | 包构建/安装失败（子进程或 I/O 失败） |
| AIRY_EEXIST | 2 | 依赖冲突（包已存在且版本不兼容） |
| AIRY_EPERM | 12 | GPG 验证失败（签名/密钥校验拒绝） |
| AIRY_ENOTSUP | 11 | 可重现构建失败（构建工具不支持） |
| AIRY_EINVAL | 5 | 架构不匹配（包与平台不兼容） |
| （保留段） | 241-300 | 后续发行版专属错误码向 [SC] error.h 申请注册 |

集中错误处理示例：

```c
int airy_pkg_install(const char *package_name)
{
	int ret;

	if (!package_name) {
		ret = -EINVAL;
		goto out_err;
	}

	ret = airy_pkg_check_dep(package_name);
	if (ret < 0) {
		ret = -AIRY_EEXIST;
		goto out_err;
	}

	ret = airy_pkg_verify_gpg(package_name);
	if (ret < 0) {
		ret = -AIRY_EPERM;
		goto out_err;
	}

	ret = system("dnf install -y %s", package_name);
	if (ret != 0) {
		ret = -AIRY_EIO;
		goto out_err;
	}
	return 0;

out_err:
	return ret;
}
```

---

## 9. 五维原则映射

| 原则 | 在本设计的体现 |
|------|---------------|
| **S-4 涌现性管理** | 版本化 RPM 包管理涌现性 |
| **C-2 增量演化** | 语义化版本 + 增量发布 |
| **E-6 错误可追溯** | RPM 包 SHA-256 + GPG 签名 |
| **E-7 文档即代码** | spec 文件即文档 |
| **E-8 可测试性** | 可重现构建验证 |

---

## 10. IRON-9 v3 同源映射

| 组件 | agent-linux（[IND]） | agentrt（[IND]） |
|------|--------------------------|------------------|
| RPM 包 | spec 文件、二进制 | 无（用户态运行时） |
| 字体包 | RPM 打包 | 无 |
| locale 数据 | RPM 打包 | 用户态 .mo 文件 |
| 可重现构建 | mock + createrepo_c | 无 |

agent-linux 的 RPM 包与 agentrt 完全独立（[IND] 完全独立层），各自演进。

---

## 11. 相关文档

- `190-distribution/README.md`（发行版管理主索引）
- `190-distribution/03-installer-design.md`（安装器设计）
- `190-distribution/04-update-mechanism.md`（更新机制设计）
- `100-operations/README.md`（部署运维）
- `120-development-process/README.md`（开发流程）

---

## 12. 参考材料

- RPM Packaging Guide（Fedora 项目）
- dnf 包管理器文档
- createrepo_c 项目
- Reproducible Builds 项目
- mock 构建工具文档
- 主流 Linux 发行版 RPM 规范

---

> **文档结束** | agent-linux（AirymaxOS）RPM 打包设计详细规范 
