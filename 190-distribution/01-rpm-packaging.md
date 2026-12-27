Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）RPM 打包设计详细规范
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）发行版 RPM 包结构与打包规范详细设计\
> **文档版本**：v1.0.2\
> **最后更新**：2026-12-10\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0

---

## 1. 设计目标与范围

### 1.1 设计目标

agent-linux（AirymaxOS）RPM 打包设计旨在为发行版构建提供可追溯、可验证的包管理标准。本设计聚焦三大目标：

1. **以实际配方为唯一事实源**：包矩阵、子包拆分、依赖关系一律以 `distro/specs/` 下的配方内容为准；文档只描述配方已经产出或明确规划的内容，不预设配方中不存在的包。
2. **spec 文件规范统一**：所有 spec 共用 `distro/specs/airy-release` 的发行号来源、统一的前缀命名与文件系统落点。
3. **dnf 仓库可追溯**：RPM 包与仓库元数据带可核对的构建标识；签名策略随基底能力分阶段落地，当前阶段如实记录信任边界。

### 1.2 适用范围

0.0.5 的构建产物由 4 个配方决定：

- **内核配方**：`distro/specs/kernel/airymaxos-kernel.spec`，产出主包与 core / modules / headers / devel / tools 五个子包，共 6 个二进制 RPM（tools 仅原生构建产出）。
- **固件配方**：`distro/specs/airymaxos-firmware.spec`，产出 noarch 的 `airymaxos-firmware`。
- **发行标识配方**：`distro/specs/airymaxos-release.spec`，产出 noarch 的 `airymaxos-release`，提供 `/etc/os-release` 与 dnf 客户端仓库配置。
- **系统编排配方**：`distro/specs/airymaxos-system.spec`，产出 `airymaxos-system`，承载 systemd 单元、系统脚本、TUI/输入法/ASR 资产以及 12 个 daemon 单元。

以下内容属于 **规划态（0.1.x）**，0.0.5 不产出对应 RPM，也不存在对应 spec 文件：`airymaxos-services-*` 子包、`airymaxos-cognition`、`airymaxos-memory`、`airymaxos-security`、`airymaxos-cloudnative`、`airymaxos-fonts`、`airymaxos-sdk`、`airymaxos-tests-*`。

> **架构差异**：`airymaxos-kernel-tools`（perf/bpftool）只能在本机架构上运行，
> 因此仅在 `%{_target_cpu}` 与 `uname -m` 相同的原生构建中产出；交叉构建的其余
> 五个内核包照常产出，tools 包缺席不是缺陷。

### 1.3 术语规范

本设计严格遵守 agent-linux 术语规范：agentrt（用户态）称为**微核心**（micro-core），agent-linux（OS 发行版）称为**微内核**（micro-kernel）。所有外部 Linux 发行版统一表述为"主流 Linux 发行版"，禁止使用具体商业发行版名称。RPM 包与 agentrt 之间属于 IRON-9 v3 [IND] 完全独立层。

### 1.4 RPM 包分类矩阵

**0.0.5 实际产出**（以配方为准）：

| 配方 | 产物 | 架构 | 二进制 RPM 数 |
|------|------|------|---------------|
| `kernel/airymaxos-kernel.spec` | `airymaxos-kernel` + `-core` / `-modules` / `-headers` / `-devel` / `-tools` | x86_64 / aarch64 / riscv64 / loongarch64 | 6（原生）；5（交叉，无 tools） |
| `airymaxos-firmware.spec` | `airymaxos-firmware` | noarch | 1 |
| `airymaxos-release.spec` | `airymaxos-release` | noarch | 1 |
| `airymaxos-system.spec` | `airymaxos-system` | x86_64 / aarch64 | 1 |
| **合计** | **4 个配方** | — | **9（原生）/ 8（交叉）** |

三个顶层配方（firmware / release / system）均不含任何 `%package` 子包；只有内核配方拆分五个子包。**12 个 daemon 是 `airymaxos-system` 内的 systemd 单元，不是 12 个 RPM。**

**规划态（0.1.x）** 的进一步拆分目标如下，仅用于设计对齐，0.0.5 不产出这些包：

| 规划子包组 | 规划前缀 | 规划拆分 | 0.0.5 实际交付 |
|------------|----------|----------|----------------|
| 用户态服务 | `airymaxos-services-*` | 按 daemon 拆 12 个 | 单元在 `airymaxos-system`；3 个二进制随 system，其余 9 个二进制待 0.1.x |
| 认知运行时 | `airymaxos-cognition` | 3 个 | 二进制与数据在 `airymaxos-system` |
| 记忆卷载 | `airymaxos-memory` | 4 个 | 二进制与数据在 `airymaxos-system` |
| 安全穹顶 | `airymaxos-security` | 3 个 | 二进制与数据在 `airymaxos-system` |
| 云原生 | `airymaxos-cloudnative` | 4 个 | 二进制与数据在 `airymaxos-system` |
| SDK | `airymaxos-sdk` | 4 个语言包 | 不产出 |
| 字体 | `airymaxos-fonts` | 5 个 | 不产出 |
| 测试框架 | `airymaxos-tests-*` | 6 个 | 不产出 |

> 规划态的包名、数量与边界在 0.1.x 冻结时重新评审；本表不构成 0.0.5 的交付承诺。

---

## 2. RPM 包结构

### 2.1 顶层包结构

`distro/specs/` 的真实构成：

```bash
distro/specs/
├── airymaxos-firmware.spec      # → airymaxos-firmware (noarch)
├── airymaxos-release.spec       # → airymaxos-release (noarch)
├── airymaxos-system.spec        # → airymaxos-system (x86_64/aarch64)
├── kernel/
│   └── airymaxos-kernel.spec    # → airymaxos-kernel + 5 个子包
├── airy-release                 # 当前 RPM 发行号（纯文本，唯一事实源）
└── macros.airymax               # 供客户端 rpm 宏使用
```

依赖关系：

```bash
airymaxos-firmware (noarch)
  Provides: airymaxos-firmware-6.6.166
  Requires: linux-firmware, wireless-regdb, kmod

airymaxos-kernel (主包，install-only 身份声明)
├── airymaxos-kernel-core        # vmlinuz / config / System.map
├── airymaxos-kernel-modules     # /usr/lib/modules/<release>/
├── airymaxos-kernel-headers     # /usr/include/
├── airymaxos-kernel-devel       # /usr/src/kernels/<release>/
└── airymaxos-kernel-tools       # perf/bpftool，仅原生构建
  Requires: airymaxos-kernel-core, airymaxos-kernel-modules,
            airymaxos-firmware-6.6.166

airymaxos-release (noarch)
  Provides: system-release, system-release(releasever)
  Requires: airymaxos-system >= %{version}, systemd, dconf,
            shared-mime-info, desktop-file-utils, efibootmgr

airymaxos-system (x86_64/aarch64)
  Requires: bash, binutils, dnf, ncurses-libs, procps-ng, python3,
            rpm, rpm-build, systemd, xz, zstd
```

三个顶层配方均**不依赖** `airymaxos-services-*`、`airymaxos-cognition` 等规划包；`airymaxos-system` 也不依赖 `airymaxos-release`，依赖方向是 release → system。

### 2.2 文件系统布局

按各配方 `%files` 的关键落点（节选）：

```bash
/boot/
├── vmlinuz-<kernel_release>             # kernel-core
├── config-<kernel_release>              # kernel-core
├── System.map-<kernel_release>          # kernel-core
└── initramfs-<kernel_release>.img       # %post core 生成，不属于任何子包

/usr/lib/modules/<kernel_release>/       # kernel-modules
/usr/src/kernels/<kernel_release>/       # kernel-devel
/usr/include/                            # kernel-headers
/usr/bin/airymax-perf                    # kernel-tools（仅原生）
/usr/bin/airymax-bpftool                 # kernel-tools（仅原生）

/usr/lib/systemd/system/                 # airymaxos-system
├── agentrt-*.service / *.target / *.timer / *.path / *.slice
├── airymax-desktop.slice / airymax-desktop-ready.service
├── airymax-audio-init.service / airymax-net-ready.service
├── user.slice.d/*.conf
├── systemd-fsck-root.service.d/*.conf
├── systemd-fsck@.service.d/*.conf
├── dbus.socket.d/*.conf
├── lightdm.service.d/*.conf
├── airymax-desktop-ready.service.d/*.conf
└── plymouth-quit.service.d/*.conf
/usr/lib/systemd/system-preset/
├── 90-airymax.preset
└── 99-airymax-default-disable.preset
/usr/lib/udev/rules.d/60-airymax.rules

/usr/lib/airymaxos/                      # airymaxos-system 持有
├── scripts/*.sh
├── desktop/airy-session-*.sh
└── boot-set
/usr/lib/airymaxos/desktop/              # system 与 release 共同落点
├── desktop_ready.sh / net_ready.sh / audio_init.sh
├── boot_state.sh / display_mode.sh / session_env.sh
├── xserver / airy_record.sh / airy_observe.sh
└── airy_bench.py / airy_demo.py / airy_inspect.py / airy_status.py
/usr/lib/airymaxos/boot/                 # airymaxos-release
├── efi_brand.sh
└── grub_args.sh

/usr/libexec/airymaxos/fw-flat.sh        # airymaxos-firmware
/usr/share/airymaxos/firmware/           # airymaxos-firmware
├── fw-manifest.txt
├── fw-exempt.txt
├── kernel-abi
└── firmware-flat.list                   # %ghost，运行时生成

/usr/share/airymaxos/system/tui/themes/*.toml
/usr/share/airymaxos/ime/base.dict
/usr/share/airymaxos/asr/
/usr/share/airymaxos/distro/desktop/{70-airymax-ukui-policy.sh,console-font.sh}
/usr/share/airymax/crd/{manifests,examples}/*.yaml
/usr/share/airymax/alert/rules.d/10-default.json
/usr/share/airymax/landlock/agent.conf

/etc/agentrt/                            # airymaxos-system
├── agentrt.conf
├── logger.conf
├── devstation.conf
├── macro-superv.conf
└── charset.conf
/etc/                                    # airymaxos-release
├── os-release / airymaxos-release / system-release
├── airymaxos/{desktop-version,session.conf}
├── systemd/journald.conf.d/50-airymax-journald.conf
├── yum.repos.d/airymaxos.repo
├── rpm/macros.airymax
└── kernel/cmdline
/usr/lib/os-release

/usr/bin/airy-*                          # airymaxos-system 工具集
/usr/bin/{airy-record,airy-observe,airy-bench,airy-demo,
          airy-kernel,airy-os,airy-status}  # airymaxos-release
/usr/share/applications/airymax-status.desktop
/usr/local/share/dbus-1/system-services/com.ukui.search.qt.systemdbus.service
/usr/share/plymouth/themes/default.plymouth
/usr/share/backgrounds/airymaxos/*.jpg
/usr/share/ukui-background-properties/airymaxos-default.xml
/usr/share/glib-2.0/schemas/99-airymaxos-default.gschema.override
/etc/fonts/conf.d/{65-airymaxos-sans,66-airymaxos-monospace}.conf
/usr/lib/kbd/consolefonts/ter-132n.psf.gz

/usr/sbin/{config_d,logger_d,macro_d}    # airymaxos-system 交付的 3 个 daemon
/usr/sbin/{airy-reconcile,airy-crdctl,airy-shim,airy-cni,
           airy-supernode,airy-thinkdual,airy-cogflow}
/var/log/airymaxos/firmware-flat.log     # %ghost，airymaxos-firmware
```

**不存在** `/usr/lib/airymaxos/services`、`/usr/lib/airymaxos/kernel`、`/usr/lib/airymaxos/cognition`、`/usr/lib/airymaxos/memory`、`/usr/lib/airymaxos/security`、`/var/lib/agentrt` 等路径。daemon 二进制落 `/usr/sbin`，命令行工具落 `/usr/bin`。

---

## 3. spec 文件规范

### 3.1 spec 文件头部模板

以真实的内核配方为例（精简自 `distro/specs/kernel/airymaxos-kernel.spec`）：

```spec
# SPDX-License-Identifier: AGPL-3.0-or-later
# airymaxos-kernel — AirymaxOS 内核配方

%global airy_version 0.0.5
%{!?airy_release:%global airy_release 1}
%global kernel_version 6.6.166
%global kernel_local -alk.%{airy_release}
%global kernel_release %{kernel_version}%{kernel_local}
%global kernel_abi %{kernel_version}
%global ksrc %{_builddir}/airymaxos-kernel-%{kernel_version}
%global debug_package %{nil}
%global native %(test "%{_target_cpu}" = "$(uname -m)" && echo 1 || echo 0)

Name:           airymaxos-kernel
Version:        %{airy_version}
Release:        %{airy_release}%{?dist}
Summary:        AirymaxOS kernel with the airy security subsystem
License:        GPL-2.0-only OR AGPL-3.0-or-later
URL:            https://atomgit.com/openairymax/agent-linux
Source0:        airymaxos-kernel-%{kernel_version}.tar.gz

BuildRequires:  bc, binutils, elfutils-libelf-devel, gcc, make
BuildRequires:  bison, flex, openssl-devel
BuildRequires:  clang, llvm, libbpf-devel
Requires:       airymaxos-kernel-core = %{version}-%{release}
Requires:       airymaxos-kernel-modules = %{version}-%{release}
Requires:       airymaxos-firmware-%{kernel_abi}
Provides:       kernel = %{kernel_version}
Provides:       installonlypkg(kernel)
Obsoletes:      kernel

ExclusiveArch:  x86_64 aarch64 riscv64 loongarch64

%package core
Summary:        AirymaxOS kernel image
Requires:       airymaxos-kernel-modules = %{version}-%{release}

%package modules
Summary:        AirymaxOS kernel modules

%package headers
Summary:        AirymaxOS kernel UAPI headers
BuildArch:      noarch

%package devel
Summary:        AirymaxOS kernel development tree
Requires:       airymaxos-kernel-headers = %{version}-%{release}

%if %{native}
%package tools
Summary:        AirymaxOS kernel performance and BPF tools
Requires:       airymaxos-kernel-core = %{version}-%{release}
%endif
```

> **tools 子包的条件定义**：`%package tools` 与其余四个子包不同，配方用
> `%global native %(test "%{_target_cpu}" = "$(uname -m)" && echo 1 || echo 0)` 判定，
> 并把 `%package` / `%build` / `%install` / `%check` / `%files` 各段一并包在 `%if %{native}` 内；
> 交叉构建没有可执行的 perf/bpftool，不产出该包。

> **发行号只有一个来源**：`distro/specs/airy-release` 存放当前 RPM 发行号，
> `distro/scripts/build-rpms.sh` 读取后以 `--define airy_release` 注入全部配方。
> 配方里的 `%{!?airy_release:%global airy_release 1}` 只是脱离构建驱动时的默认值：
> 抬号只改这一个文件，所有包的 NEVRA 同步前进，发行包载荷不会因 NEVRA 未变而被
> 包管理器当成「已安装」跳过。测试或复现单配方时也可显式 `--define "airy_release N"`。

> **版本事实源**：四个配方的 `Version` 都是 0.0.5（`airy_version`），内核稳定版是
> 6.6.166（`kernel_version`）。文档不另设版本号；改版必须同时改配方并重新构建。

### 3.2 %prep 阶段

```spec
%prep
%setup -q -n airymaxos-kernel-%{kernel_version}
cp configs/defconfig-agent airymax-agent.fragment
cp arch/%{kdir}/configs/airy_defconfig airymax-local.fragment
printf 'CONFIG_LOCALVERSION="%{kernel_local}"\n' >> airymax-local.fragment
```

内核配方不消费 `patches/`、`sched_agent_cprime.c` 或 `services/`；它们不在内核工作树中。基线与片段通过 `scripts/kconfig/merge_config.sh` 合并，合并动作在 `%build` 内完成。

### 3.3 %build 阶段

```spec
%build
cd %{ksrc}
SOURCE_DATE_EPOCH="${SOURCE_DATE_EPOCH:-1468923400}"
export SOURCE_DATE_EPOCH
export KBUILD_BUILD_USER=airymax
export KBUILD_BUILD_HOST=build
KBUILD_BUILD_TIMESTAMP="$(date -u -d "@${SOURCE_DATE_EPOCH}" \
    '+%Y-%m-%d %H:%M:%S')"
export KBUILD_BUILD_TIMESTAMP
export KCFLAGS="-ffile-prefix-map=%{ksrc}=."

%{kmake} %{kbase}
sh scripts/kconfig/merge_config.sh -m .config airymax-agent.fragment
sh scripts/kconfig/merge_config.sh -m .config airymax-local.fragment
%{kmake} olddefconfig
%{kmake} %{?_smp_mflags} all modules
%if %{native}
make -C tools/perf %{?_smp_mflags}
make -C tools/bpf/bpftool %{?_smp_mflags}
%endif
```

`%{kmake}` 统一定义为 `make -C %{ksrc} ARCH=%{karch} [CROSS_COMPILE=...]`，架构与交叉前缀只在此处出现一次。

### 3.4 %install 阶段

```spec
%install
img="$(%{kmake} -s image_name)"
install -d -m 0755 %{buildroot}/boot
install -m 0755 "%{ksrc}/${img}" %{buildroot}/boot/vmlinuz-%{kernel_release}
install -m 0644 %{ksrc}/.config \
    %{buildroot}/boot/config-%{kernel_release}
install -m 0644 %{ksrc}/System.map \
    %{buildroot}/boot/System.map-%{kernel_release}

%{kmake} INSTALL_MOD_PATH=%{buildroot}/usr INSTALL_MOD_STRIP=1 \
    modules_install
rm -f %{buildroot}/usr/lib/modules/%{kernel_release}/build \
      %{buildroot}/usr/lib/modules/%{kernel_release}/source

%{kmake} INSTALL_HDR_PATH=%{buildroot}/usr headers_install
rm -f %{buildroot}/usr/.install

ksrc_devel=%{buildroot}/usr/src/kernels/%{kernel_release}
install -d -m 0755 "$ksrc_devel"
for file in Makefile .config System.map Module.symvers; do
    install -m 0644 "%{ksrc}/${file}" "$ksrc_devel/${file}"
done
cp -a %{ksrc}/include "$ksrc_devel/include"
cp -a %{ksrc}/scripts "$ksrc_devel/scripts"
ln -sfn /usr/src/kernels/%{kernel_release} \
    %{buildroot}/usr/lib/modules/%{kernel_release}/build
ln -sfn /usr/src/kernels/%{kernel_release} \
    %{buildroot}/usr/lib/modules/%{kernel_release}/source

%if %{native}
install -d -m 0755 %{buildroot}%{_bindir}
install -m 0755 %{ksrc}/tools/perf/perf \
    %{buildroot}%{_bindir}/airymax-perf
install -m 0755 %{ksrc}/tools/bpf/bpftool/bpftool \
    %{buildroot}%{_bindir}/airymax-bpftool
%{__strip} -g %{buildroot}%{_bindir}/airymax-perf \
    %{buildroot}%{_bindir}/airymax-bpftool
%endif
```

内核配方不安装 `sched_agent_cprime`，也不创建 `/usr/lib/airymaxos/sched`；调度能力来自内核自身配置，用户态调度器不在 0.0.5 的包载荷内。

### 3.5 %files 段

```spec
%files
%license COPYING

%files core
/boot/vmlinuz-%{kernel_release}
/boot/config-%{kernel_release}
/boot/System.map-%{kernel_release}

%files modules
%exclude /usr/lib/modules/%{kernel_release}/build
%exclude /usr/lib/modules/%{kernel_release}/source
/usr/lib/modules/%{kernel_release}/

%files headers
%{_includedir}/*

%files devel
/usr/src/kernels/%{kernel_release}/
/usr/lib/modules/%{kernel_release}/build
/usr/lib/modules/%{kernel_release}/source

%if %{native}
%files tools
%{_bindir}/airymax-perf
%{_bindir}/airymax-bpftool
%endif
```

`initramfs` 是安装期产物，不由任何子包拥有：`%post core` 调用 `dracut --force` 生成
`/boot/initramfs-%{kernel_release}.img`，`%posttrans core` 清理没有同名 `vmlinuz` 的孤儿镜像并重新生成引导菜单。

### 3.6 %check 与安装脚本

内核配方的 `%check` 以配置断言和产物断言为主，例如：

```spec
%check
assert_cfg 'CONFIG_SECURITY=y'
assert_cfg 'CONFIG_SECURITY_AIRY=y'
assert_cfg 'CONFIG_AIRY_SYSCALL=y'
assert_cfg 'CONFIG_AIRY_COREKERN=y'
assert_cfg 'CONFIG_AIRY_LOG=y'
assert_cfg 'CONFIG_AIRY_IPC=y'
assert_cfg 'CONFIG_AIRY_AGENT_TRACING=y'
assert_cfg 'CONFIG_AIRY_CAP_TABLE_SIZE=1024'
assert_cfg 'CONFIG_IO_URING=y'
assert_cfg 'CONFIG_USER_NS=y'
assert_cfg 'CONFIG_LOCALVERSION="%{kernel_local}"'
assert_cfg 'CONFIG_BPF_UNPRIV_DEFAULT_OFF=y'
assert_cfg_off CONFIG_RT_GROUP_SCHED
assert_cfg_off CONFIG_IMA_LOAD_X509
assert_cfg_off CONFIG_EVM_LOAD_X509
# 引导期驱动门禁（B50 为 NVMe-only 存储，I226-V 走 igc，RTL8852BE 走 rtw89）
assert_cfg '^CONFIG_BLK_DEV_NVME=[ym]$'
assert_cfg '^CONFIG_IGC=[ym]$'
assert_cfg '^CONFIG_RTW89_8852BE=[ym]$'
assert_cfg '^CONFIG_MFD_INTEL_LPSS_PCI=y$'
assert_cfg '^CONFIG_I2C_DESIGNWARE_PLATFORM=[ym]$'
assert_cfg 'CONFIG_DRM=y'
assert_cfg 'CONFIG_SYSFB_SIMPLEFB=y'
assert_cfg 'CONFIG_DRM_SIMPLEDRM=y'

assert_file %{buildroot}/boot/vmlinuz-%{kernel_release}
assert_file %{buildroot}/boot/config-%{kernel_release}
assert_file %{buildroot}/boot/System.map-%{kernel_release}
assert_file %{ksrc}/System.map
```

`assert_cfg` / `assert_cfg_off` / `assert_file` 在失败时把判据写到 stderr 再退出，避免 CI 只看到一行无上下文的 `Bad exit status (%check)`。

### 3.7 版本与 Release 流程

| 步骤 | 操作 | 事实源 |
|------|------|--------|
| 1 | 改 `Version`（`airy_version`） | 四个配方的头部 |
| 2 | 改内核稳定版与本地后缀 | `kernel_version`、`kernel_local` |
| 3 | 递增发行号 | `distro/specs/airy-release`（当前 `13`） |
| 4 | 构建内核 RPM | `distro/scripts/build-kernel.sh --out <dir>` |
| 5 | 构建产品 RPM | `distro/scripts/build-rpms.sh --out <dir> --spec-dir distro/specs` |
| 6 | 组装镜像 | `ci/gates/assemble.sh --out <dir> --skip-kernel --spec-dir /src/distro/specs`（仅 RPM 时） |
| 7 | 发行校验 | `ci/gates/release-verify.sh` 按 NVR 核对产物与配方 |

`build-rpms.sh` 默认以 `find "$dir" -maxdepth 1 -name '*.spec'` 收集顶层配方，因此不会把 `kernel/` 子目录里的内核配方重复纳入；内核由 `build-kernel.sh` 单独构建，镜像组装时以 `--skip-kernel` 复用已产出的内核 RPM。发行号只改 `airy-release` 一行，四个配方的 NEVRA 同步前进。

---

## 4. daemon 包 spec 文件示例

### 4.1 0.0.5 的实际交付方式

0.0.5 **没有** `airymaxos-services-cogn.spec` 之类的 daemon 配方。12 个 daemon 的 systemd 单元由 `airymaxos-system` 安装，其中 `config_d`、`logger_d`、`macro_d` 三个二进制也随 `airymaxos-system` 交付到 `/usr/sbin`。真实片段（精简自 `airymaxos-system.spec`）：

```spec
%files
%{_unitdir}/*.service
%{_unitdir}/*.slice
%{_unitdir}/*.target
%{_unitdir}/*.timer
%{_unitdir}/*.path
%{_presetdir}/90-airymax.preset
%{_presetdir}/99-airymax-default-disable.preset

%{_sbindir}/config_d
%{_sbindir}/logger_d
%{_sbindir}/macro_d
%{_sbindir}/airy-reconcile
%{_sbindir}/airy-crdctl
%{_sbindir}/airy-shim
%{_sbindir}/airy-cni
%{_sbindir}/airy-supernode
%{_sbindir}/airy-thinkdual
%{_sbindir}/airy-cogflow

%attr(0640, root, airy) %config(noreplace) %{_sysconfdir}/agentrt/agentrt.conf
%attr(0640, root, airy) %config(noreplace) %{_sysconfdir}/agentrt/logger.conf
%attr(0640, root, airy) %config(noreplace) %{_sysconfdir}/agentrt/devstation.conf
%attr(0640, root, airy) %config(noreplace) %{_sysconfdir}/agentrt/macro-superv.conf
```

`%check` 对三个 daemon 二进制做 ELF 与权限断言，并要求对应配置同批落盘：

```spec
for airy_daemon in config_d logger_d macro_d; do
    airy_dbin="%{buildroot}%{_sbindir}/${airy_daemon}"
    test -x "${airy_dbin}"
    test ! -L "${airy_dbin}"
    test "$(od -An -tx1 -N4 "${airy_dbin}" | tr -d ' \n')" = 7f454c46
done
for airy_conf in agentrt.conf logger.conf macro-superv.conf; do
    test -s "%{buildroot}%{_sysconfdir}/agentrt/${airy_conf}"
done
```

12 个 daemon 单元的交付状态：

| 单元 | 二进制 | 0.0.5 交付 |
|------|--------|------------|
| `agentrt-macro-superv.service` | `macro_d` | `airymaxos-system` |
| `agentrt-logger.service` | `logger_d` | `airymaxos-system` |
| `agentrt-config.service` | `config_d` | `airymaxos-system` |
| `agentrt-gateway.service` | `gateway_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-sched.service` | `sched_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-vfs.service` | `vfs_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-net.service` | `net_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-mem.service` | `mem_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-cogn.service` | `cogn_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-sec.service` | `sec_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-audit.service` | `audit_d` | 单元随 system，二进制待 0.1.x |
| `agentrt-dev.service` | `dev_d` | 单元随 system，二进制待 0.1.x |

### 4.2 规划态（0.1.x）的 services 子包

下述示例只描述 0.1.x 的拆分方向，**0.0.5 不存在该 spec，也不产出该包**：

```spec
# 规划态：0.1.x 的 airymaxos-services-cogn.spec 草案，非 0.0.5 交付物
%global airy_version 0.1.0
%{!?airy_release:%global airy_release 1}

Name:           airymaxos-services-cogn
Version:        %{airy_version}
Release:        %{airy_release}%{?dist}
Summary:        AirymaxOS LLM inference daemon (cogn_d)
License:        AGPL-3.0-or-later
Source0:        airymaxos-services-%{version}.tar.gz

Requires:       airymaxos-system >= %{version}
Requires:       airymaxos-cognition >= %{version}
Requires:       airymaxos-memory >= %{version}
Requires(post): systemd
Requires(preun): systemd

%install
install -d -m 0755 %{buildroot}%{_sbindir}
install -m 0755 cogn_d %{buildroot}%{_sbindir}/cogn_d
install -d -m 0755 %{buildroot}%{_unitdir}
install -m 0644 agentrt-cogn.service %{buildroot}%{_unitdir}/
install -d -m 0755 %{buildroot}%{_sysconfdir}/agentrt
install -m 0640 cogn_d.conf %{buildroot}%{_sysconfdir}/agentrt/

%files
%{_sbindir}/cogn_d
%{_unitdir}/agentrt-cogn.service
%config(noreplace) %{_sysconfdir}/agentrt/cogn_d.conf
```

其依赖的 `airymaxos-cognition`、`airymaxos-memory` 同属规划态；0.0.5 中这些能力由 `airymaxos-system` 内的二进制与数据提供。

---

## 5. dnf 仓库管理

### 5.1 仓库结构（规划态，0.1.x）

> 0.0.5 的客户端不消费 AirymaxOS 自营仓库，直连 openEuler 镜像，见 §5.2。以下布局为 0.1.x 自有仓库的目标形态。

```bash
# AirymaxOS 自营仓库目标结构（0.1.x）
/var/www/airymaxos-repo/
├── 0.1/
│   ├── BaseOS/
│   │   └── <arch>/
│   │       ├── Packages/
│   │       └── repodata/
│   ├── AppStream/
│   └── updates/
└── testing/
```

### 5.2 客户端 dnf 仓库配置（0.0.5 实际）

0.0.5 的唯一源文件是 `/etc/yum.repos.d/airymaxos.repo`（由 `airymaxos-release` 提供，源文件为 `distro/repo/airymax-os.repo`）。它必须与安装期 kickstart 的仓库闭包逐项对齐：

| 段名 | 上游路径（`openEuler-24.03-LTS-SP3`） | 默认 |
|------|----------------------------------------|------|
| `airymaxos-base` | `OS` | 启用 |
| `airymaxos-updates` | `update` | 启用 |
| `airymaxos-epol` | `EPOL/main` | 启用 |
| `airymaxos-epol-updates` | `EPOL/update/main` | 启用 |
| `airymaxos-everything` | `everything` | 关闭 |

每条 `baseurl` 列三个镜像（`repo.openeuler.org`、清华 TUNA、华为云），顺序与 `ci/gates/media-fetch.sh` 一致；单个上游故障不应让系统失去升级能力。

三条硬约束由 `distro/specs/airymaxos-release.spec` 的 `%check` 断言，漂移在构建期失败：

- **不用 `$releasever`**：dnf 中它展开为产品版本，不是基底发行版版本，拼出的路径必然 404；基底版本由 `%global oe_base` 显式书写。改这一处必须同时改 kickstart 的 `url`/`repo` 行。
- **`gpgcheck=0` 与 `repo_gpgcheck=0`**：openEuler 24.03 LTS SP3 的软件包与仓库元数据均无 PGP 签名（`rpm -q --qf '%{SIGPGP:pgpsig}'` 为 `(none)`），非零取值会让 dnf 拒绝每一个包。链路完整性只由 HTTPS 保证。
- **段集与 kickstart 一一对应**：装机期的 `url`/`repo` 行与装完之后的客户端配置分属两层，两层错位就是「装得进去、装完装不了」。

**0.1.x（规划态）**：自有仓库与 `airymaxos-keyring` 落地后，段名改为 `BaseOS`/`AppStream`/`updates`/`testing`，`gpgcheck` 与 `repo_gpgcheck` 恢复为 1。

### 5.3 生成仓库与签名

仓库元数据由构建脚本生成，实际入口是 `distro/scripts/build-rpms.sh`：

```bash
# 构建 RPM 并生成已签名的 repodata（--repo 时必须给 --gpg-key）
distro/scripts/build-rpms.sh \
    --out <dir> \
    --spec-dir distro/specs \
    --arch x86_64 \
    --repo \
    --gpg-key <KEYID>
```

脚本行为：`createrepo_c --update "$dest"` 生成 `repodata/`，随后仅对 `repodata/repomd.xml` 做 `gpg --armor --detach-sign`，产出 `repomd.xml.asc`。仓库不逐个重签 RPM；上游包本身无签名，包级信任只能在 0.1.x 自有基底上建立。

0.0.5 客户端配置 `gpgcheck=0`、`repo_gpgcheck=0`，因此即便构建时用 `--repo --gpg-key` 签了元数据，客户端也不校验证书链；密钥分发与强制校验属于 0.1.x 的 `airymaxos-keyring` 目标态。发布侧另有 `ci/gates/release-sign.sh` 对制品清单与校验和签名，与 dnf 元数据签名是两条独立的信任链。

---

## 6. 可重现构建

### 6.1 可重现构建配置

内核配方在 `%build` 内固定时间戳与路径前缀（真实片段见 §3.3）：

```spec
SOURCE_DATE_EPOCH="${SOURCE_DATE_EPOCH:-1468923400}"
export SOURCE_DATE_EPOCH
export KBUILD_BUILD_USER=airymax
export KBUILD_BUILD_HOST=build
KBUILD_BUILD_TIMESTAMP="$(date -u -d "@${SOURCE_DATE_EPOCH}" '+%Y-%m-%d %H:%M:%S')"
export KBUILD_BUILD_TIMESTAMP
export KCFLAGS="-ffile-prefix-map=%{ksrc}=."
```

`SOURCE_DATE_EPOCH` 默认取 1468923400，可由构建环境覆盖；`KBUILD_BUILD_USER`、`KBUILD_BUILD_HOST` 固定，避免编译器把构建机用户名与主机名写入内核版本串。

### 6.2 构建环境标准化

0.0.5 的**可执行要求**只有三条：

- 固定 `TZ=UTC`、`LANG=C.UTF-8`、`LC_ALL=C.UTF-8`，避免 locale 与时间影响输出。
- 使用配方声明的工具链（gcc、clang/llvm、rust、cargo、python3-devel）；编译器版本由构建容器与 lockfile 约束，不写死在 spec。
- 交叉构建通过 `--define "cross_prefix <前缀>"` 传入工具链前缀，不在配方里硬编码路径。

环境由构建驱动与容器镜像提供，不设额外的构建环境配置文件。

### 6.3 可重现构建验证

0.0.5 **不做逐字节双次构建门禁**。现有校验是产物级而非字节级：

- `%check` 断言配置项、二进制存在性、ELF 魔数、单元引用路径与配置落盘。
- `ci/gates/release-verify.sh` 按 NVR 核对配方产物、单元与交付路径。
- `ci/gates/release-sign.sh` 对发布制品生成校验和并签名。

逐字节可重现（两次构建 SHA-256 相同）是 0.1.x 的规划目标，届时才需要固定工具链镜像摘要并引入双构建比对；0.0.5 不以未落地的字节级门禁作为发布条件。

---

## 7. 多架构构建

### 7.1 多架构支持矩阵

| 架构 | 优先级 | 状态 | 备注 |
|------|--------|------|------|
| x86_64 | P0 | 主架构 | 默认构建，system 与 kernel 均支持 |
| aarch64 | P0 | 主架构 | system 与 kernel 均支持 |
| riscv64 | P1 | 次架构 | 仅 kernel；system 未声明该架构 |
| loongarch64 | P1 | 次架构 | 仅 kernel；system 未声明该架构 |
| ppc64le | P2 | 工具链可传参 | `build-rpms.sh --arch` 接受，内核配方未声明 |

### 7.2 多架构构建命令

多架构由 `build-rpms.sh` 与 `build-kernel.sh` 的 `--arch` 参数驱动：

```bash
# 内核：按架构构建六个（或交叉五个）内核 RPM
distro/scripts/build-kernel.sh --out <dir> --arch aarch64

# 产品配方：按架构构建 firmware / release / system
distro/scripts/build-rpms.sh --out <dir> --spec-dir distro/specs --arch aarch64

# 镜像组装：复用已构建的内核 RPM
ci/gates/assemble.sh --out <dir> --arch aarch64 --skip-kernel \
    --spec-dir /src/distro/specs
```

`airymaxos-system` 的 `ExclusiveArch` 为 `x86_64 aarch64`；在 riscv64 / loongarch64 上只产出内核与 noarch 包。`airymaxos-kernel-tools` 仅在原生构建产出，交叉构建不生成空壳包。

---

## 8. 错误码体系对接

发行版管理错误码纳入 agent-linux 统一错误码体系（`kernel/include/uapi/linux/airymax/error.h`，[SC] 共享契约层）。**`AIRY_E*` 常量为正数幅值（如 POSIX errno），调用方返回 `-AIRY_E*` 产生负错误值**；[SC] error.h 中**不存在** `AIRY_DIST_*` 专用段（原虚构的 -1000~-1099 段已废弃，见 [160-compatibility/05-cross-distro.md §15.1](../160-compatibility/05-cross-distro.md)），打包管理场景复用既有段码，未来发行版专属错误码向 error.h 保留段 262-300 申请：

| 错误码 | 数值 | 含义 |
|--------|------|------|
| AIRY_EIO | 6 | 包构建/安装失败（子进程或 I/O 失败） |
| AIRY_EEXIST | 2 | 依赖冲突（包已存在且版本不兼容） |
| AIRY_EPERM | 12 | GPG 验证失败（签名/密钥校验拒绝） |
| AIRY_ENOTSUP | 11 | 可重现构建失败（构建工具不支持） |
| AIRY_EINVAL | 5 | 架构不匹配（包与平台不兼容） |
| （保留段） | 262-300 | 后续发行版专属错误码向 [SC] error.h 申请注册 |

集中错误处理示例：

```c
int airy_pkg_install(const char *package_name)
{
	char cmd[PATH_MAX];
	int ret;

	if (!package_name)
		return -AIRY_EINVAL;

	ret = airy_pkg_check_dep(package_name);
	if (ret < 0)
		return -AIRY_EEXIST;

	ret = airy_pkg_verify_gpg(package_name);
	if (ret < 0)
		return -AIRY_EPERM;

	if (snprintf(cmd, sizeof(cmd), "dnf install -y %s", package_name)
	    >= (int)sizeof(cmd))
		return -AIRY_EINVAL;

	ret = system(cmd);
	if (ret != 0)
		return -AIRY_EIO;

	return 0;
}
```

---

## 9. 五维原则映射

| 原则 | 在本设计的体现 |
|------|---------------|
| **S-4 涌现性管理** | 版本化 RPM 包管理涌现性 |
| **C-2 增量演化** | 语义化版本 + 增量发布 |
| **E-6 错误可追溯** | RPM 包 NVR + 构建标识 + 签名 |
| **E-7 文档即代码** | spec 文件即文档 |
| **E-8 可测试性** | `%check` 产物断言与发布门禁 |

---

## 10. IRON-9 v3 同源映射

| 组件 | agent-linux（[IND]） | agentrt（[IND]） |
|------|--------------------------|------------------|
| RPM 包 | spec 文件、二进制 | 无（用户态运行时） |
| 字体包 | 规划态（0.1.x） | 无 |
| locale 数据 | 规划态（0.1.x） | 用户态资源文件 |
| 仓库生成 | `build-rpms.sh` + `createrepo_c` | 无 |

agent-linux 的 RPM 包与 agentrt 完全独立（[IND] 完全独立层），各自演进。

---

## 11. 相关文档

- `190-distribution/README.md`（发行版管理主索引）
- `190-distribution/02-dnf-repo-design.md`（dnf 仓库设计）
- `190-distribution/03-installer-design.md`（安装器设计）
- `190-distribution/04-update-mechanism.md`（更新机制设计）
- `190-distribution/05-reproducible-build.md`（可重现构建）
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
