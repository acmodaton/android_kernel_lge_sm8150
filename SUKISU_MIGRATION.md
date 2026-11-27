# SukiSU Ultra Migration (LM-V500N / flash variant)

This branch migrates the kernel from **KernelSU-Next + SUSFS + susfs4ksu** to
**SukiSU Ultra (builtin branch)** — a pure KernelSU permission system with
**no SUSFS and no KPM**.

Target device: **LG V50 (LM-V500N)** → `flash` variant.

## Why this migration

The previous KernelSU-Next was pinned to an intermediate commit
(`aa12c9b`, 2025-07, between v3.1 and v3.2) on the `next-susfs-experimental`
branch. No matching manager client exists for that in-between state. SukiSU
Ultra has a clean versioning scheme (`KSU_VERSION` derived from the latest
GitHub release), so the manager matches reliably.

## Commits (footprints)

1. `refactor(ksu): replace KernelSU-Next+SUSFS with SukiSU Ultra (builtin)`
   — vendor SukiSU, drop old submodules, keep hooks, update CI, add configs
2. `docs: add SukiSU migration notes` — this file

## What changed

| Item | Before | After |
|---|---|---|
| Root source | `sidex15/KernelSU-Next` (submodule) | `SukiSU-Ultra/SukiSU-Ultra` builtin (vendored in `KernelSU/`) |
| SUSFS | `susfs4ksu` submodule + `fs/susfs.c` + 23 files | disabled (`CONFIG_KSU_SUSFS=n`), source left inert |
| KPM | n/a | disabled (`CONFIG_KPM=n`) |
| Hook | `CONFIG_KSU_TAMPER_SYSCALL_TABLE=y` | manual hook (old syscall-table symbol removed) |
| Device optimizations | preserved | **preserved** (LMK, touch, LTS updates untouched) |

## Why the SUSFS source was NOT deleted

A naive "delete all SUSFS code" was evaluated and rejected:

- The 141 SUSFS references outside `fs/susfs.c` are **all** inside
  `#ifdef CONFIG_KSU_SUSFS` blocks (verified: 0 bare references).
- `fs/susfs.c` is gated solely by `obj-$(CONFIG_KSU_SUSFS) += susfs.o`
  in `fs/Makefile`.
- Therefore `CONFIG_KSU_SUSFS=n` excludes every SUSFS line at compile time —
  functionally identical to deletion, but without risking the embedded
  logic rewrites in `fs/namei.c` etc. and without dropping the 4.14.349→355
  LTS security updates mixed into those files.
- Attempting to `git revert` the 112 SUSFS/KSU commits produced 81 conflicts
  (version ping-pong v1.5.2→v2.3 and Revert pairs), confirming the config-gate
  approach is the correct one.

## Compatibility verified

SukiSU provides every function the existing in-tree hook stubs call, with
matching signatures:

`ksu_handle_execveat`, `ksu_handle_faccessat`, `ksu_handle_stat`,
`ksu_handle_sys_read`, `ksu_handle_input_handle_event`, `ksu_handle_sys_reboot`,
`ksu_handle_setresuid`.

So the existing stubs in `fs/exec.c`, `fs/open.c`, `fs/stat.c`,
`fs/read_write.c`, `drivers/input/input.c`, `kernel/reboot.c` are kept as-is
and now call SukiSU's implementation. `drivers/kernelsu` symlink and the
`drivers/Makefile` / `drivers/Kconfig` hooks are unchanged.

`make vendor/dragon_ksu_flash_docker_defconfig` was verified to parse cleanly
and yield: `CONFIG_KSU=y`, `CONFIG_KSU_FEATURE_ADBROOT=y`,
`# CONFIG_KPM is not set`, `# CONFIG_KSU_SUSFS is not set`.

## Droidspaces / Docker container config

Both `dragon_flash_defconfig` and `dragon_ksu_flash_docker_defconfig` were
topped up with the container options Droidspaces requires on top of the
existing Docker base:

- Enabled: `SYSVIPC`, `POSIX_MQUEUE`, `CGROUP_DEVICE`, `CGROUP_PIDS`,
  `USER_NS`, `PID_NS`, `IPC_NS`, `DEVTMPFS`, `NF_TABLES`, `IP6_NF_NAT`,
  `BTRFS_FS`(+POSIX_ACL), `NETFILTER_XT_MATCH_ADDRTYPE/IPVS`.
- `MEMCG` intentionally left off: 6GB RAM, no `--memory` limit needed; this
  also keeps Simple LMK valid (`requires MEMCG=n, PSI=n`), so the LMK was
  left unchanged.

Remaining (non-fatal) Droidspaces warning: `--memory`/`--cpus` limits need
`MEMCG`/`CFS_BANDWIDTH`, which are deliberately disabled here.

## Build

```bash
./build_kernel_docker_quick.sh --variant flash --ksu --jobs 24
```

- `--ksu` selects `vendor/dragon_ksu_flash_docker_defconfig` (the SukiSU build).
- CI workflow change (skip old KSU clone step when `KernelSU/` is vendored) is
  provided separately in `0003-workflow-optional.patch` — it requires the `workflow`
  scope to push, so apply it manually after pushing this commit.

## Manager / client matching

- Kernel provides `KSU_VERSION` from the SukiSU versioning scheme
  (builtin branch, currently v3.0.0 line).
- Use the **SukiSU Ultra manager** app matching that version. SukiSU-Ultra
  and SukiSU-Nova share the v3.0.0 (2026-11-15) release line.
- After flashing, verify in the manager that root is active and the reported
  KSU version matches; no more "manager not found" mismatch as with the old
  pinned KernelSU-Next commit.
