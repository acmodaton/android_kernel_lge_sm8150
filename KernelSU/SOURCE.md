# SukiSU 源码来源注解

本目录 `KernelSU/` 内置的 SukiSU 源码来自以下基准版本：

- **上游仓库**: https://github.com/SukiSU-Nova/SukiSU-Nova
- **分支**: `builtin`
- **基准 commit**: `4bec532dd447e2852aa8932afa768255350c103a` ("bump Version Number")
- **KERNEL_SU_VERSION**: 30007
- **uapi_version**: 6

## 目标环境

- 内核: Linux 4.14.355 OpenELA, non-GKI, SM8150, LG `flash` / LM-V500N
- 配置: `CONFIG_KSU=y`，纯 SukiSU，**不启用 SUSFS / KPM**
- Hook: 手动插桩（`CONFIG_KSU_TAMPER_SYSCALL_TABLE` 保持未定义）

## 在本 fork 基础上打的 4.14 兼容补丁（3 处）

1. `kernel_includes.h`: 移除无效的 `static_call.h` 引用（4.14 无此头文件）
2. `kernel_compat.h`: 为 < 5.1 内核补 `kvcalloc` 兼容层
3. KPM 门槛提到 5.10（策略上关闭 KPM）

## 更新准则

仅在以下情况跟进上游：

- **uapi 从 6 变更**（管理器会提示不匹配）
- **hook 函数签名变动**（插桩需同步修改）
- **root 权限相关安全修复**

单纯 bump 版本号、或新增 SUSFS/KPM 等本策略不用的特性，**可不更新**。

> 本文件用于标记内置源码的来源与基准 commit，便于日后 diff 时确定参照点。
