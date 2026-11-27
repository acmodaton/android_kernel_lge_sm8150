# SukiSU Nova 迁移分支报告

本分支把内核的 root 方案从 **KernelSU-Next + SUSFS** 换成内置的 **SukiSU Nova `builtin`** 源码，目标是一套纯权限系统：不启用 SUSFS、不启用 KPM。Ultra → Nova 是同一次改名（v3.0.0），源码同源。

## 提交记录

| # | 提交 | 要点 |
|---|---|---|
| 1 | `7c391827` 核心迁移 | 内置 SukiSU builtin 源码（176 文件）；移除 KernelSU / susfs4ksu 子模块引用；保留原有 hook 插桩；改 CI；调 defconfig |
| 2 | `68f342ce` CI 防覆盖 | 内置源码存在时跳过外部 clone，防止旧逻辑把内置源码覆盖掉 |
| 3 | `99ea1675` CI 仓库名 | fallback 地址指向 SukiSU-Nova |
| 4 | `203182f8` 回退 | 早前给两个 defconfig 试配过容器参数和 ADBROOT；为对全部变体采用统一口径，先把它们退回原始基线 |
| 5 | `ef033912` 统一口径 | 16 个 dragon defconfig 的 KernelSU 段统一写法 |

## 实现要点

- **源码来源**：`builtin` 分支，176 个文件；与上游逐文件比对，仅缺两个编辑器配置项。经 `drivers/kernelsu` 软链接入编译。
- **Hook**：内核原有的 12 处插桩一行未改；SukiSU 的处理函数签名与之匹配。LSM hook 由 builtin 源码自带，随 `CONFIG_KSU` 一并生效。
- **SUSFS**：源码保留，靠 `CONFIG_KSU_SUSFS` 条件编译排除。该符号在 Kconfig 里默认 `y`，defconfig 必须显式写 `not set` 才关得住——早期漏写就实测出过 `SUSFS=y`。逐个 revert 会大量冲突，故不删源码。
- **TAMPER 符号**：必须保持未定义——插桩用 `!defined(...)` 判断，定义它反而会关掉 manual hook。它与 `TRY_UMOUNT`、`SUS_MEMFD` 在当前 Kconfig 里都已无定义，写 `not set` 只是显式声明，无编译影响。
- **SUS_MEMFD**：上游 2026-07-03 的独立提交只给 4 个 docker 变体加过，原配置因此参差；本次统一补齐。

## 验证

- `make` 抽样：非 ksu 变体展开为 `# CONFIG_KSU is not set`；ksu 变体为 `CONFIG_KSU=y`、`# CONFIG_KSU_SUSFS is not set`、`# CONFIG_KPM is not set`。
- 删掉 TAMPER 行后的 `.config` 与原版逐字节一致。
- 插桩调用的函数签名已逐个核对，无需改动插桩。

## 构建入口

CI 的 `build_kernel_docker_quick.sh` 只调用 `*_docker_defconfig`；非 docker 变体走各自的 `build_*.sh`。

## 客户端

版本号由 SukiSU 的版本机制生成，release 发布在 `SukiSU-Nova/SukiSU-Nova`。管理器是否匹配未在本环境核实。
