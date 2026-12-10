Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.

# agent-linux（AirymaxOS）SBOM 生成与分发方案
> **文档定位**：agent-linux（AirymaxOS，极境智能体操作系统）软件物料清单（Software Bill of Materials，SBOM）生成、校验、分发与消费的工程设计规范，覆盖 SPDX 2.3 格式规范、组件清单、生成工具链、CI 集成、随产物分发、漏洞关联与可重复构建验证\
> **文档版本**：v1.0.2\
> **最后更新**： 2026-12-10\
> **上级文档**：[agent-linux 设计文档](README.md)\
> **同源映射**：agentrt 构建基线（IRON-9 v3 [IND] 完全独立层，SBOM 工具链为 agent-linux 专属）\
> **理论根基**：Linux 6.6 内核基线工程思想 + seL4 微内核设计思想 + Airymax 体系并行论 + NTIA Minimum Elements 标准\
> **SPDX-License-Identifier**：AGPL-3.0-or-later OR Apache-2.0\
> **SSoT 依赖声明**：本文档所引用的全部规则编号（`OS-IRON-*`、`OS-BAN-*`、`OS-STD-*`、`OS-ACC-*` 等）权威定义见 `50-engineering-standards/09-ssot-registry.md`，本文档不私自定义新规则编号。\
> **IRON-9 v3 层次**：[IND] 完全独立层（SBOM 为 agent-linux 发行版专属）\
> **参照基线**：openEuler 24.03 LTS（SBOM 工程实践参照）+ NTIA Minimum Elements v1.0

---

## 1. 设计目标

### 1.1 设计背景

软件物料清单（SBOM）是现代软件供应链安全的核心机制，要求对软件构成要素进行机器可读、可验证、可追溯的完整记录。NTIA（美国国家标准与技术研究院下属技术管理局）于 2021 年发布 *Minimum Elements for a Software Bill of Materials (SBOM)* 标准，定义了 SBOM 的最小要素集合。openEuler 24.03 LTS 已建立 SBOM 工程实践，参照该标准为发行版提供组件溯源能力。

agent-linux（AirymaxOS）作为基于 Linux 6.6 完整 fork（Model A）构建的智能体操作系统，包含 8 个子仓（kernel / services / security / memory / cognition / cloudnative / system / tests-linux），通过 git submodule 管理，采用双许可证（AGPL-3.0-or-later + Apache-2.0）策略，并集成国密算法（SM2/SM3/SM4）。其复杂性要求建立一套完整、可机器校验、随产物分发的 SBOM 工程体系，作为漏洞响应、许可证合规、供应链审计的工程基石。

### 1.2 设计目标

本方案达成以下核心目标：

1. **符合 NTIA Minimum Elements 标准**：完整覆盖 NTIA 规定的 SBOM 最小要素（供应商名称、组件名称、版本字符串、唯一标识符、依赖关系、SBOM 作者、时间戳），并对每个要素提供机器可读字段
2. **SPDX 2.3 格式**：以 SPDX 2.3 JSON 交付，业界工具链支持最广；不产出 RDF
3. **覆盖 8 子仓全部组件**：将 kernel / services / security / memory / cognition / cloudnative / system / tests-linux 8 个子仓的全部源文件、二进制产物、第三方依赖完整纳入 SBOM
4. **可机器校验（JSON）**：物料以 SPDX 2.3 JSON 交付，可被下游漏洞扫描器直接消费；结构校验由 `merge_sbom.py` 的字段级判负承担，同一 SPDXID 冲突即失败
5. **CI 自动生成，随发布产物分发**：token 触发的发布轮由 `release.yml` 生成并签名，与内核包、ISO、SDK 一并作为发布资产分发

### 1.3 NTIA Minimum Elements 映射

| NTIA 要素 | SPDX 2.3 字段 | agent-linux 实现 |
|-----------|---------------|---------------------|
| 供应商名称（Supplier Name） | `Package.originator` / `Package.supplier` | "SPHARX Ltd."（自有组件）/ 上游供应商（第三方依赖） |
| 组件名称（Component Name） | `Package.name` | 子仓/包名（如 `airymaxos-kernel`） |
| 版本字符串（Version String） | `Package.version` | 语义化版本 + git commit hash |
| 唯一标识符（Unique Identifier） | `Package.SPDXID` + `Package.externalRefs` | `SPDXRef-Package-kernel` + purl/cpe23 |
| 依赖关系（Dependency Relationship） | `Relationship.type=DEPENDS_ON` | 见 §2.3 组件关系 |
| SBOM 作者（SBOM Author） | `CreationInfo.creators` | "Tool: merge_sbom.py" + "Organization: SPHARX Ltd." |
| 时间戳（Timestamp） | `CreationInfo.created` | `SOURCE_DATE_EPOCH` 派生（见 §8） |

### 1.4 适用范围

- 8 子仓的源码 SBOM（pre-build SBOM）
- RPM 包的构建产物 SBOM（post-build SBOM）
- ISO/QCOW2/OCI 镜像的镜像 SBOM（image SBOM）
- SDK tarball 的 SDK SBOM
- dnf 仓库的聚合 SBOM（aggregate SBOM）

### 1.5 不适用范围

- agentrt 用户态运行时（独立 SBOM 体系，由 `agentrt` 仓库自行生成）
- 第三方上游项目的内部 SBOM（仅记录外部依赖 SBOM 的引用，不重复生成）
- 源文件内容哈希的逐行哈希（性能开销过大，仅记录文件级 SHA-256）

---

## 2. SBOM 格式规范

### 2.1 SPDX 2.3 JSON 格式

agent-linux SBOM 主格式为 SPDX 2.3 JSON。SPDX 2.3 由 SPDX 规范组织于 2023 年发布，是当前业界最广泛支持的版本，被 Linux Foundation OpenChain、CycloneDX 工具链、openEuler SBOM 工具链共同支持。

#### 2.1.1 必填字段

SPDX 2.3 JSON 顶层结构包含以下必填字段：

| 字段 | 类型 | 说明 |
|------|------|------|
| `spdxVersion` | string | SPDX 版本，固定 `"SPDX-2.3"` |
| `dataLicense` | string | SPDX 文档许可证，固定 `"CC0-1.0"`（SBOM 文档本身不限制使用） |
| `SPDXID` | string | SPDX 文档唯一标识符，格式 `SPDXRef-DOCUMENT` |
| `name` | string | SBOM 文档名称（对应 `DocumentName`），如 `"agent-linux-1.0.1"` |
| `documentNamespace` | string | 文档命名空间，URI 格式，如 `https://airymaxos.com/spdx/agent-linux-1.0.1-{commit}` |
| `creationInfo` | object | 创建信息（对应 `CreatorInfo` + `Created`） |
| `creationInfo.creators` | array | 创建者列表，格式 `"Organization: SPHARX Ltd."` / `"Tool: merge_sbom.py"` |
| `creationInfo.created` | string | 创建时间，ISO 8601 格式（基于 `SOURCE_DATE_EPOCH`） |
| `packages` | array | 包列表（对应 `PackageInfo`） |
| `files` | array | 文件列表（对应 `FileInfo`，大型 SBOM 中可选） |
| `relationships` | array | 关系列表（对应 `RelationshipInfo`） |

#### 2.1.2 agent-linux 扩展字段

为表达 agent-linux 特有的工程语义，本方案定义 3 个扩展字段，使用 `airymax:` 命名空间前缀，置于 `package.annotations` 中，遵循 SPDX 2.3 § 8.9 Annotation 机制：

| 扩展字段 | 类型 | 说明 | 示例值 |
|---------|------|------|--------|
| `airymax:submodule` | string | 标识组件所属的 git submodule | `"kernel"` / `"services"` |
| `airymax:homologousModule` | string | 标识同源 agentrt 用户态模块（IRON-9 v3 [SS] 语义同源层） | `"gateway_d"` / `"cogn_d"` |
| `airymax:scLayer` | enum | 标识 IRON-9 v3 四层共享模型层次 | `"[SC]"` / `"[SS]"` / `"[IND]"` |

> **规则引用**：扩展字段命名遵循 SSoT 注册表 §13 其他 `OS-*` 工程规则扩展登记约定，新增扩展字段须先在 `50-engineering-standards/09-ssot-registry.md` 登记。

#### 2.1.3 SPDX 2.3 JSON 完整示例

```json
{
  "spdxVersion": "SPDX-2.3",
  "dataLicense": "CC0-1.0",
  "SPDXID": "SPDXRef-DOCUMENT",
  "name": "agent-linux-1.0.1",
  "documentNamespace": "https://airymaxos.com/spdx/agent-linux-1.0.1-7f3a2c9b8e",
  "creationInfo": {
    "creators": [
      "Organization: SPHARX Ltd.",
      "Tool: merge_sbom.py"
    ],
    "created": "2026-07-15T08:00:00Z",
    "licenseListVersion": "3.23"
  },
  "packages": [
    {
      "SPDXID": "SPDXRef-Package-agent-linux",
      "name": "agent-linux",
      "versionInfo": "1.0.1",
      "supplier": "Organization: SPHARX Ltd.",
      "originator": "Organization: SPHARX Ltd.",
      "downloadLocation": "git+https://atomgit.com/openairymax/agent-linux.git@7f3a2c9b8e",
      "filesAnalyzed": true,
      "packageVerificationCode": {
        "packageVerificationCodeValue": "8a4f2e1c0d6b7a3f5e9c1d2b4a8f0e6c3d7b5a9f"
      },
      "licenseConcluded": "AGPL-3.0-or-later OR Apache-2.0",
      "licenseDeclared": "AGPL-3.0-or-later OR Apache-2.0",
      "copyrightText": "Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved.",
      "externalRefs": [
        {
          "referenceType": "purl",
          "referenceLocator": "pkg:github/openairymax/agent-linux@1.0.1"
        },
        {
          "referenceType": "cpe23Type",
          "referenceLocator": "cpe:2.3:a:spharx:agent-linux:1.0.1:*:*:*:*:*:*:*"
        }
      ],
      "annotations": [
        {
          "annotationType": "OTHER",
          "annotator": "Tool: merge_sbom.py",
          "annotationDate": "2026-07-15T08:00:00Z",
          "comment": "airymax:submodule=root"
        },
        {
          "annotationType": "OTHER",
          "annotator": "Tool: merge_sbom.py",
          "annotationDate": "2026-07-15T08:00:00Z",
          "comment": "airymax:scLayer=[IND]"
        }
      ]
    },
    {
      "SPDXID": "SPDXRef-Package-kernel",
      "name": "airymaxos-kernel",
      "versionInfo": "1.0.1+linux6.6.0-airy.1",
      "supplier": "Organization: SPHARX Ltd.",
      "originator": "Organization: SPHARX Ltd.",
      "downloadLocation": "git+https://atomgit.com/openairymax/agent-linux.git@7f3a2c9b8e#kernel",
      "filesAnalyzed": true,
      "packageVerificationCode": {
        "packageVerificationCodeValue": "2c9b5e7a3f1d8b4c6e0a2d5f7b9c1e3a"
      },
      "licenseConcluded": "GPL-2.0-only AND AGPL-3.0-or-later OR Apache-2.0",
      "licenseDeclared": "GPL-2.0-only",
      "copyrightText": "Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved. Copyright (c) Linus Torvalds and others.",
      "externalRefs": [
        {
          "referenceType": "purl",
          "referenceLocator": "pkg:github/openairymax/agent-linux@1.0.1#kernel"
        }
      ],
      "annotations": [
        {
          "annotationType": "OTHER",
          "annotator": "Tool: merge_sbom.py",
          "annotationDate": "2026-07-15T08:00:00Z",
          "comment": "airymax:submodule=kernel"
        },
        {
          "annotationType": "OTHER",
          "annotator": "Tool: merge_sbom.py",
          "annotationDate": "2026-07-15T08:00:00Z",
          "comment": "airymax:scLayer=[SC]"
        }
      ]
    },
    {
      "SPDXID": "SPDXRef-Package-memory",
      "name": "airymaxos-memory",
      "versionInfo": "1.0.1",
      "supplier": "Organization: SPHARX Ltd.",
      "originator": "Organization: SPHARX Ltd.",
      "downloadLocation": "git+https://atomgit.com/openairymax/agent-linux.git@7f3a2c9b8e#memory",
      "filesAnalyzed": true,
      "licenseConcluded": "AGPL-3.0-or-later OR Apache-2.0",
      "licenseDeclared": "AGPL-3.0-or-later OR Apache-2.0",
      "copyrightText": "Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved."
    },
    {
      "SPDXID": "SPDXRef-Package-cognition",
      "name": "airymaxos-cognition",
      "versionInfo": "1.0.1",
      "supplier": "Organization: SPHARX Ltd.",
      "originator": "Organization: SPHARX Ltd.",
      "downloadLocation": "git+https://atomgit.com/openairymax/agent-linux.git@7f3a2c9b8e#cognition",
      "filesAnalyzed": true,
      "licenseConcluded": "AGPL-3.0-or-later OR Apache-2.0",
      "licenseDeclared": "AGPL-3.0-or-later OR Apache-2.0",
      "copyrightText": "Copyright (c) 2025-2026 SPHARX Ltd. All Rights Reserved."
    }
  ],
  "relationships": [
    {
      "spdxElementId": "SPDXRef-DOCUMENT",
      "relationshipType": "DESCRIBES",
      "relatedSpdxElement": "SPDXRef-Package-agent-linux"
    },
    {
      "spdxElementId": "SPDXRef-Package-agent-linux",
      "relationshipType": "CONTAINS",
      "relatedSpdxElement": "SPDXRef-Package-kernel"
    },
    {
      "spdxElementId": "SPDXRef-Package-cognition",
      "relationshipType": "DEPENDS_ON",
      "relatedSpdxElement": "SPDXRef-Package-memory"
    }
  ]
}
```

### 2.2 许可证标识

#### 2.2.1 许可证 SPDX 标识符

agent-linux 涉及的许可证 SPDX 标识符如下表：

| 许可证 | SPDX 标识符 | 适用范围 |
|--------|-----------|---------|
| AGPL-3.0 及以上版本 | `AGPL-3.0-or-later` | agent-linux 自有源码（默认许可证） |
| Apache-2.0 | `Apache-2.0` | agent-linux 自有源码（双许可证路径） |
| GPL-2.0 仅本版本 | `GPL-2.0-only` | Linux 6.6 上游内核源码 |
| CC0-1.0 | `CC0-1.0` | SBOM 文档本身（dataLicense） |
| MIT | `MIT` | liburing 等第三方库 |
| BSD-3-Clause | `BSD-3-Clause` | Rust crate 依赖 |
| MPL-2.0 | `MPL-2.0` | 部分 Rust crate 依赖 |
| ISC | `ISC` | 部分用户态工具 |

#### 2.2.2 双许可证声明

agent-linux 自有源码采用双许可证策略，允许接收方在两条许可证路径中任选其一：

```
AGPL-3.0-or-later OR Apache-2.0
```

此声明在 SPDX 中表达为 `licenseConcluded` 与 `licenseDeclared` 字段同时设置为 `"AGPL-3.0-or-later OR Apache-2.0"`，其中 SPDX License Expression 语法使用 `OR` 关键字（大写）表示许可证选择关系。

> **规则引用**：双许可证策略的合规边界由 SSoT 注册表中 `OS-BAN-*`（禁止规则）相关条目约束，详见 §4.3。

#### 2.2.3 Linux 6.6 上游许可证保留

Linux 6.6 内核源码树遵循 `GPL-2.0-only` 许可证。对 kernel 子仓中 fork 自上游的源文件，必须保留其原始 `GPL-2.0-only` 许可证声明，不得在文件级覆盖为 AGPL/Apache 双许可证。在 SBOM 中，此类文件的 `licenseDeclared` 字段为 `GPL-2.0-only`，而包级 `licenseConcluded` 表达双许可证组合：

```
licenseConcluded = "GPL-2.0-only AND (AGPL-3.0-or-later OR Apache-2.0)"
```

其中 `AND` 表示许可证同时满足（GPL-2.0 文件与双许可证文件共存于同一包），`OR` 表示双许可证路径选择。

### 2.3 组件关系

agent-linux SBOM 的 `relationships` 字段定义以下 4 类关系：

| 关系类型 | 方向 | 说明 | 示例 |
|---------|------|------|------|
| `DESCRIBES` | SBOM 文档 → 主体 | SBOM 文档描述的目标 | `SPDXRef-DOCUMENT DESCRIBES SPDXRef-Package-agent-linux` |
| `CONTAINS` | 父组件 → 子组件 | 父包包含子包 | `SPDXRef-Package-agent-linux CONTAINS SPDXRef-Package-kernel` |
| `DEPENDS_ON` | 依赖方 → 被依赖方 | 子仓间依赖关系 | `SPDXRef-Package-cognition DEPENDS_ON SPDXRef-Package-memory` |
| `GENERATED_FROM` | 生成代码 → 契约源 | 自动生成代码溯源至契约文件 | `SPDXRef-File-syscall-table.c GENERATED_FROM SPDXRef-File-syscall.xml` |

#### 2.3.1 8 子仓依赖关系图

```mermaid
graph TD
    ROOT[agent-linux] --> KERNEL[kernel]
    ROOT --> SERVICES[services]
    ROOT --> SECURITY[security]
    ROOT --> MEMORY[memory]
    ROOT --> COGNITION[cognition]
    ROOT --> CLOUDNATIVE[cloudnative]
    ROOT --> SYSTEM[system]
    ROOT --> TESTS[tests-linux]

    SERVICES -->|DEPENDS_ON| KERNEL
    SECURITY -->|DEPENDS_ON| KERNEL
    MEMORY -->|DEPENDS_ON| KERNEL
    COGNITION -->|DEPENDS_ON| SERVICES
    COGNITION -->|DEPENDS_ON| MEMORY
    CLOUDNATIVE -->|DEPENDS_ON| SERVICES
    CLOUDNATIVE -->|DEPENDS_ON| SECURITY
    SYSTEM -->|DEPENDS_ON| SERVICES
    TESTS -->|DEPENDS_ON| KERNEL
    TESTS -->|DEPENDS_ON| SERVICES
    SECURITY -->|DEPENDS_ON| MEMORY

    style KERNEL fill:#f9f,stroke:#333,stroke-width:2px
    style COGNITION fill:#bbf,stroke:#333
```

#### 2.3.2 GENERATED_FROM 关系示例

agent-linux 中存在大量自动生成代码（syscall 表、ioctl 编号、错误码、capability 位），此类代码必须通过 `GENERATED_FROM` 关系溯源至其契约源文件：

| 生成代码 | 契约源 | 生成工具 |
|---------|--------|---------|
| `kernel/include/uapi/linux/airymax/syscall_table.h` | `50-engineering-standards/20-contracts/syscall.xml` | `tools/syscall-gen.py` |
| `kernel/include/uapi/linux/airymax/ioctl_numbers.h` | `20-contracts/ioctl.xml` | `tools/ioctl-gen.py` |
| `kernel/include/uapi/linux/airymax/error_codes.h` | `20-contracts/errors.xml` | `tools/error-gen.py` |
| `services/include/agentrt/capability_bits.h` | `20-contracts/capability.xml` | `tools/cap-gen.py` |

---

## 3. 组件清单

### 3.1 8 子仓组件

agent-linux 通过 git submodule 管理 8 个子仓。每个子仓作为 SPDX 包记录在 SBOM 的 `packages` 字段中，包含其 git commit hash、分支、源文件许可证扫描结果。

| 子仓 | SPDX 包名 | 主要构成 | 默认许可证 | IRON-9 v3 层次 |
|------|----------|---------|-----------|----------------|
| kernel | `airymaxos-kernel` | Linux 6.6 fork + Airymax 修改 + corekern/ + [SC] 头文件 | `GPL-2.0-only`（上游）+ `AGPL-3.0-or-later OR Apache-2.0`（修改） | [SC] + [IND] |
| services | `airymaxos-services` | 12 daemons + VFS 用户态化 + network 用户态化 | `AGPL-3.0-or-later OR Apache-2.0` | [SS] + [IND] |
| security | `airymaxos-security` | Cupolas LSM + capability + Landlock + 国密（SM2/SM3/SM4） | `AGPL-3.0-or-later OR Apache-2.0` | [SS] + [IND] |
| memory | `airymaxos-memory` | MemoryRovol + CXL + PMEM + MGLRU | `AGPL-3.0-or-later OR Apache-2.0` | [SS] + [IND] |
| cognition | `airymaxos-cognition` | CoreLoopThree + Wasm 3.0 + LLM 调度 | `AGPL-3.0-or-later OR Apache-2.0` | [SS] + [IND] |
| cloudnative | `airymaxos-cloudnative` | K8s CRD + containerd shim + OCI + CNI | `AGPL-3.0-or-later OR Apache-2.0` | [IND] |
| system | `airymaxos-system` | RPM + dnf + configuration + DevStation | `AGPL-3.0-or-later OR Apache-2.0` | [IND] |
| tests-linux | `airymaxos-tests-linux` | KUnit + kselftest + 形式化验证 | `AGPL-3.0-or-later OR Apache-2.0` | [IND] |

#### 3.1.1 kernel 子仓详细清单

kernel 子仓是 agent-linux 的内核基线，包含以下 3 类组件：

| 组件类别 | 路径 | 许可证 | 说明 |
|---------|------|--------|------|
| Linux 6.6 上游源码 | `kernel/`（Linux 6.6 基线根目录） | `GPL-2.0-only` | 完整 fork（Model A）保留上游许可证 |
| Airymax 修改源码（corekern） | `kernel/kernel/corekern/` | `AGPL-3.0-or-later OR Apache-2.0` | agent-linux 专属修改 + 微核心架构组件（sched_tac / A-IPC / [SC] 实现等） |
| [SC] 共享头文件 | `kernel/include/uapi/linux/airymax/` | `AGPL-3.0-or-later OR Apache-2.0` | IRON-9 v3 [SC] 共享契约层 |

#### 3.1.2 services 子仓详细清单

services 子仓包含 12 个 daemon 与 2 个用户态化子系统：

| 组件 | SPDX 子包名 | 功能 | 依赖 |
|------|------------|------|------|
| gateway_d | `airymaxos-services-gateway` | IPC 网关守护进程 | kernel |
| cogn_d | `airymaxos-services-cogn` | LLM 调度守护进程 | kernel, cognition |
| dev_d | `airymaxos-services-dev` | 工具调用守护进程 | kernel |
| sched_d | `airymaxos-services-sched` | 调度守护进程 | kernel |
| audit_d | `airymaxos-services-audit` | 监控守护进程 | kernel |
| net_d | `airymaxos-services-net` | 网络用户态化 | kernel |
| vfs_d | `airymaxos-services-vfs` | VFS 用户态化 | kernel |
| 其余 5 个 daemon | `airymaxos-services-*` | 各类系统服务 | kernel |
| VFS 用户态化 | `airymaxos-services-vfs` | 虚拟文件系统用户态化 | kernel |
| network 用户态化 | `airymaxos-services-net` | 网络栈用户态化 | kernel |

### 3.2 第三方依赖

agent-linux 依赖以下第三方组件，每个组件作为独立 SPDX 包记录，并通过 `DEPENDS_ON` 关系关联至依赖它的子仓：

| 第三方依赖 | SPDX 标识符 | 来源 | 许可证 | 关联子仓 |
|-----------|-------------|------|--------|---------|
| Linux 6.6 内核源码树 | `SPDXRef-Package-linux-upstream` | kernel.org | `GPL-2.0-only` | kernel（~60K 文件） |
| seL4 验证工具链 | `SPDXRef-Package-sel4-toolchain` | seL4 项目 | `BSD-2-Clause` | tests-linux（Isabelle/HOL） |
| Rust 工具链 | `SPDXRef-Package-rustc` | rust-lang.org | `Apache-2.0 OR MIT` | services, cloudnative |
| Rust 包管理器 | `SPDXRef-Package-cargo` | rust-lang.org | `Apache-2.0 OR MIT` | services, cloudnative |
| Python 运行时 | `SPDXRef-Package-python` | python.org | `Python-2.0` | system, cognition, tests-linux |
| Go 工具链 | `SPDXRef-Package-go` | go.dev | `BSD-3-Clause` | cloudnative, system |
| io_uring 库 | `SPDXRef-Package-liburing` | axboe/liburing | `MIT` | services, memory |
| systemd init 系统 | `SPDXRef-Package-systemd` | systemd.io | `LGPL-2.1-or-later` | system |

#### 3.2.1 第三方依赖 SBOM 引用

对于已有 SBOM 的第三方组件（如 Rust crate、Python wheel），采用 SPDX 3.0 ExternalDocumentRef 机制引用其上游 SBOM，不重复生成内容：

```json
{
  "externalDocumentRefs": [
    {
      "externalDocumentId": "DocumentRef-rustc-1.78.0",
      "checksum": {
        "algorithm": "SHA256",
        "checksumValue": "5c5e8e4ed4a3b7c1f9d2e8a0b6c4d2e9f1a3b5c7d8e0f2a4b6c8d0e2f4a6b8c"
      },
      "externalDocumentUri": "https://static.rust-lang.org/sbom/rustc-1.78.0.spdx.json"
    }
  ]
}
```

#### 3.2.2 国密算法库（本版未集成）

源码树内不存在 `security/gmssl/` 或 `security/gmssl-tls/`，本版 SBOM 因此不登记国密组件。物料清单只记录实际进入构建的代码：把规划中的依赖写进清单，下游漏洞扫描会对不存在的组件出报告，真正的供应链缺口反而被掩盖。国密库随某个子仓交付时，再按算法、来源、路径、许可证四列登记，并随该子仓的 SPDX 分片进入合并。

---

## 4. 生成工具链

### 4.1 SPDX 生成与合并

发布链的入口是 `ci/ci.sh release-sbom --ver VER`，实现为 `ci/gates/release-sbom.sh`，由 `release.yml` 的「Generate + merge SPDX SBOM」步调用。分仓扫描而不是整树扫描：发布页声明的范围是内核与七个用户态子仓，CI 脚本与文档不在其中，整树扫描会把构建机的临时产物也算进物料。

| 属性 | 值 |
|------|----|
| 入口 | `ci/ci.sh release-sbom --ver VER` |
| 实现 | `ci/gates/release-sbom.sh` + `tools/release-engineering/merge_sbom.py` |
| 扫描器 | `syft`（`spdx-json` 输出） |
| 扫描范围 | `kernel` + `memory` `security` `cognition` `services` `system` `cloudnative` `tests-linux` |
| 合并语义 | 按 SPDXID 去重，同 ID 不同内容判冲突并失败；关系按三元组去重 |
| 输出 | `sbom-agent-linux-<VER>.spdx.json`（仅 JSON） |
| 可重复性 | `created` 由 `SOURCE_DATE_EPOCH` 派生，包/文件按 SPDXID、关系按三元组排序 |

#### 4.1.1 扫描范围声明

范围不是配置文件，而是门禁里的一个数组；加仓必须同时改这里与发布页的物料范围：

```bash
REPOS=(memory security cognition services system cloudnative tests-linux)
syft kernel -o spdx-json=sbom-kernel.spdx.json
for repo in "${REPOS[@]}"; do
    syft "${repo}" -o spdx-json="sbom-${repo}.spdx.json"
done
```

§4.2 起的分步流程是字段级设计说明，代码片段用来表达每个字段从哪来；实际执行的是上面这一条门禁，不另维护第二套生成器，也不产出 RDF。

### 4.2 扫描流程

#### 4.2.1 分片来源

每个子仓单独扫描，分片之间不共享包 ID：内核与七个用户态仓各自携带自己的 SPDXID 命名空间（`SPDXRef-Package-<repo>-...`），合并器按 ID 去重。跨仓关系随分片里的 `externalDocumentRefs` 与包字段一起进入合并，文档不维护第二份依赖表。

#### 4.2.2 字段映射

| SPDX 字段 | 取值来源 |
|---|---|
| `licenseDeclared` / `licenseConcluded` | 各子仓 `LICENSE` 与源文件 `SPDX-License-Identifier`，由 syft 归一化为 SPDX 标识符 |
| `creationInfo.creators` | 合并器固定写入 `Tool: merge_sbom.py` 与 `Organization: SPHARX Ltd.` |
| `created` | `SOURCE_DATE_EPOCH` 派生，未设时取当前 UTC |
| `documentNamespace` | `https://airymaxos.com/spdx/agent-linux-<VER>`，可用 `--namespace` 覆盖 |
| `relationships` | DESCRIBES（文档→各子仓包）、CONTAINS（包→文件）、DEPENDS_ON（分片自带依赖） |

#### 4.2.3 合并与判负

`merge_sbom.py` 做字段级合并：同一 SPDXID 在两份分片里内容不同即判冲突并失败；关系按 `(spdxElementId, relationshipType, relatedSpdxElement)` 三元组去重；`packages` / `files` 按 SPDXID 排序、`sort_keys=True` 序列化，同一输入集产出逐字节一致的 JSON。缺分片、SPDX 版本非法或分片内 `SPDXRef-DOCUMENT` 不唯一时退出 1，不产出半份物料。

## 5. CI 集成

### 5.1 生成时机

SBOM 只在发布轮生成，没有独立的 SBOM 工作流：它是 `release.yml` 的一个步骤，与内核四腿、SDK 打包同处 `publish-release` 作业。

| 触发事件 | 工作流 / 作业 | 产物 |
|---------|--------------|------|
| tag 推送 `v*.*.*` | `release.yml` → `publish-release` | `sbom-agent-linux-<ver>.spdx.json` 与 `<ver>-rust.cdx.json` |

PR 与 nightly 不产出发布物料：PR 在 `tui-verify` 里跑 `ci/ci.sh rust-sbom policy` 与 `rust-sbom verify`，只判 Rust 依赖的许可证与条目数；nightly 不涉及 SBOM。

### 5.2 发布流水线中的步骤

```yaml
# .github/workflows/release.yml（节选）
- name: Install syft
  uses: anchore/sbom-action/download-syft@e22c389904149dbc22b58101806040fa8d37a610 # v0
- name: Compute SOURCE_DATE_EPOCH
  id: epoch
  run: echo "value=$(git log -1 --pretty=%ct)" >> "$GITHUB_OUTPUT"
- name: Generate + merge SPDX SBOM
  env:
    SOURCE_DATE_EPOCH: ${{ steps.epoch.outputs.value }}
  run: ci/ci.sh release-sbom --ver "${{ steps.ver.outputs.ver }}"
- name: Generate Rust dependency SBOM
  run: ci/ci.sh rust-sbom generate --ver "${{ steps.ver.outputs.ver }}" --out .
```

两份清单回答不同问题：SPDX 那份说「8 个源码仓里有哪些文件」，CycloneDX 那份说「镜像里的 Rust 依赖是哪些、凭什么被允许」——组件数与 `Cargo.lock` 条目一致，每条许可证都落在 `system/tui/deny.toml` 的允许集内。

### 5.3 产物清单

| 文件 | 说明 |
|------|------|
| `sbom-agent-linux-<ver>.spdx.json` | SPDX 2.3，8 个源码仓的合并物料 |
| `sbom-agent-linux-<ver>-rust.cdx.json` | CycloneDX，镜像内 Rust 依赖 |

两份文件随发布资产上传，由 `release-sign` 与其他物料一并签名。不产出 RDF，也不写入 dnf 仓库 metadata：RPM 包内不含 SBOM 文件，物料清单以发布资产为准。

---

## 6. 分发与消费

### 6.1 随发布产物分发

SBOM 只作为发布资产分发：每次发布，`sbom-agent-linux-<ver>.spdx.json` 与 `<ver>-rust.cdx.json` 与内核包、ISO、SDK 并列挂在三端发行页上，签名由 `release-sign` 一并完成。

物料不内嵌进 RPM、不写 OCI 镜像注解、也不打进 SDK tarball。内嵌意味着同一份 SBOM 在多处各存一份副本，包一重建就版本漂移；发布资产按 tag 唯一对应，是唯一的权威副本。

### 6.2 消费方式

```bash
# 取某个 tag 的物料（GitHub 镜像页示例）
gh release download v0.0.5 --pattern 'sbom-*.spdx.json'

# 列出组件与许可证
jq -r '.packages[] | [.name, .versionInfo, .licenseDeclared] | @tsv' \
    sbom-agent-linux-0.0.5.spdx.json | sort

# 按物料比对漏洞
grype sbom:sbom-agent-linux-0.0.5.spdx.json
```

下游按组件查询用本地 `jq`／`grype` 即可：不维护在线 API、`dnf sbom` 子命令与 Web UI，避免再多一套要跟着物料演进的读取端。

---

## 7. 漏洞关联与修复闭环

0.0.5 没有自动化的 NVD 每日扫描：SBOM 是发布资产，漏洞比对由维护者用本地 `grype sbom:...` 按物料执行。把「每日自动扫描 + 自动开安全公告」写成现状，等于把一条没人跑过的链路记在账上；这条能力随发布工程化补齐时再登记工作流与时效。

| 阶段 | 动作 | 时效 |
|------|------|------|
| 1. 识别 | 上游安全公告、用户报告、按物料本地比对 | 收到即确认 |
| 2. Issue | 记录 CVE 编号、受影响组件与版本区间、严重级别 | 确认后 2 日内 |
| 3. 修复 | 子仓内修根因，更新 submodule 指针；禁止只改物料 | Critical 7 日；High 30 日；Medium 90 日 |
| 4. 发布 | 新 tag 触发物料重出，发行页同步 | 修复合并后 1 日内 |
| 5. 复核 | 新物料中确认受影响版本区间已消失 | 发布后 1 日内 |

通知不设自动渠道：结论经维护者确认后落在 Issue 与发行说明里，避免把扫描器的原始命中直接推给用户。

---

## 8. 可重复构建验证

### 8.1 可重复性要求

SBOM 生成必须可重复（reproducible），即：相同输入 → 相同输出（byte-for-byte）。这是 agent-linux 可重现构建体系（详见 `190-distribution/05-reproducible-build.md`）在 SBOM 工具链上的延伸。

### 8.2 可重复性实现

为确保物料逐字节可重现，`merge_sbom.py` 消除以下非确定性来源：

| 非确定性来源 | 解决方案 | 实现位置 |
|-------------|---------|---------|
| 时间戳（`creationInfo.created`） | 只取 `SOURCE_DATE_EPOCH` 派生，不调 `datetime.now()` | 合并器 `main()` |
| 字段顺序 | `json.dumps(..., sort_keys=True)` | 序列化 |
| 包与文件顺序 | 按 SPDXID 字典序排序后再写出 | 合并器 `merge()` |
| 关系顺序 | 按 `(from, type, to)` 三元组去重并排序 | 合并器 `merge()` |
| 绝对路径 | 物料内只写相对子仓根的路径 | syft 扫描根与合并器路径处理 |
| 时区与 locale | 发布环境固定 `TZ=UTC`、`LC_ALL=C` | 发布作业环境 |

### 8.3 SOURCE_DATE_EPOCH 传播

`SOURCE_DATE_EPOCH` 由 `release.yml` 的 `Compute SOURCE_DATE_EPOCH` 步取 `git log -1 --pretty=%ct`，以环境变量传给 `release-sbom`；合并器只读环境变量，缺省时取当前 UTC。合并器不自行调 `git`：它按分片目录工作，不保证 cwd 是仓库根，在工具里猜仓库位置会把「在哪跑」变成隐藏输入。

### 8.4 产物摘要

`release-sign` 对发布资产逐一计算 sha256，写入 `.sha256sum` 清单；物料摘要因此与内核包、ISO 用同一份校验入口：

```bash
sha256sum -c airymaxos-0.0.5.sha256sum --ignore-missing
```

### 8.5 可重复性验证

门禁不设双跑步骤，确定性由合并器的构造保证：`packages` / `files` 按 SPDXID 排序、关系按三元组去重、`sort_keys=True` 序列化，时间戳只取 `SOURCE_DATE_EPOCH`。需要复核时，用同一 epoch 连跑两次并逐字节比较：

```bash
export SOURCE_DATE_EPOCH=$(git log -1 --pretty=%ct)
ci/ci.sh release-sbom --ver 1.0.1
mv sbom-agent-linux-1.0.1.spdx.json /tmp/run1.spdx.json
ci/ci.sh release-sbom --ver 1.0.1
cmp /tmp/run1.spdx.json sbom-agent-linux-1.0.1.spdx.json
```

`cmp` 静默即通过。若两次不一致，先查合并器的排序键与 `SOURCE_DATE_EPOCH` 是否被覆盖，不要用「重新生成一次」掩盖。

---

## 9. 五维原则映射

| 原则 | 在本模块的体现 |
|------|---------------|
| **S-4 涌现性管理** | SBOM 版本化追踪组件演化涌现性 |
| **C-2 增量演化** | 每次发布生成新版本 SBOM，支持版本间 diff |
| **E-6 错误可追溯** | CVE → SBOM 组件 → Issue → PR 全链路可追溯 |
| **E-7 文档即代码** | SBOM 生成配置 YAML 化，纳入版本控制 |
| **IRON-9 v3 同源且部分代码共享** | SBOM 工具链为 agent-linux [IND] 完全独立层；8 子仓跨 [SC]/[SS]/[IND] 三层均纳入 SBOM |

---

## 10. 相关文档

- `190-distribution/README.md`（发行版管理主索引，本文档父文档）
- `190-distribution/01-rpm-packaging.md`（RPM 打包设计，SBOM 内嵌至 RPM）
- `190-distribution/02-dnf-repo-design.md`（dnf 仓库设计，SBOM metadata 集成）
- `190-distribution/05-reproducible-build.md`（可重现构建，SBOM 可重复性依赖）
- `50-engineering-standards/09-ssot-registry.md`（SSoT 注册表，规则编号权威来源）
- `50-engineering-standards/20-contracts/syscall.xml`（syscall 契约源，GENERATED_FROM 关系目标）
- `110-security/README.md`（安全工程，CVE 漏洞响应）
- `120-development-process/README.md`（开发流程，CVE 修复时效）

---

## 11. 参考材料

- NTIA, *Minimum Elements for a Software Bill of Materials (SBOM)*, v1.0
- SPDX 2.3 规范（https://spdx.github.io/spdx-spec/v2.3/）
- SPDX 2.3 规范（https://spdx.github.io/spdx-spec/v2.3/）
- CycloneDX 工具链互操作性指南
- openEuler 24.03 LTS SBOM 工程实践
- sigstore/cosign 签名工具文档
- syft 与 grype 用户手册
- Reproducible Builds 项目 SOURCE_DATE_EPOCH 规范

---

> **文档结束** | agent-linux（AirymaxOS）SBOM 生成与分发方案 v1.0.2 | 父文档：`190-distribution/README.md`
