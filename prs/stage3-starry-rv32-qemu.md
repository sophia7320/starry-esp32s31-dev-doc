# feat(starry): bring up StarryOS RV32 on QEMU

- PR：https://github.com/rcore-os/tgoskits/pull/3375
- 目标分支：`dev`
- 来源分支：`feat/starry-rv32-qemu`
- 状态：`OPEN`、`MERGEABLE`
- 权威来源：GitHub PR 描述（本文件与其同步）

---

> 堆叠关系：基于 #3318（阶段一）与 #3368（阶段二）。合并顺序 #3318 → #3368 → 本 PR；前两者合并后本 PR 的 diff 只包含阶段三改动。

## 背景

阶段一提供板无关 RV32 支持，阶段二完成 ESP32-S31 板级 ArceOS 适配。StarryOS 需要：

- 32 位内核配置与用户空间布局；
- 32 位 syscall ABI（time64/`*64`、RISC-V32 syscall 表与未声明编号 `ENOSYS`、寄存器对参数）；
- ELF32 用户程序加载与 16 字节初始栈对齐；
- 可配置的高位内核布局（QEMU 与板级地址不同）；
- StarryOS 的 RV32 QEMU 预设与最小 initramfs 测试。

## 方案

### 内核 32 位适配

- `config/mod.rs` 选择 `config/riscv32.rs`：用户空间 1.5 GiB、用户栈 8 MiB、
  信号跳板 `0x5F000000`、内核栈 `0x40000`。
- `syscall/abi.rs` 按位宽选择 `AbiTimespec`；`syscall/mod.rs` 使用 `syscalls` 的
  RISC-V32 Linux syscall 表，未声明编号（`4/38/79/80/169/260`）经 `Sysno::new`
  返回 `ENOSYS`，不转换为其他系统调用；64 位参数使用寄存器对拼接。
- `ipc/permission.rs` 与 `ipc/shm.rs` 按 Linux `ipc64_perm`/`shmid64_ds` 定义 32 位布局：
  `IpcPerm` 36 字节、`ShmidDs` 84 字节（64 位 48/112 字节），32 位时间字段为 low/high 字；
  字段偏移与大小由编译期断言约束；`shm_atime`/`shm_dtime`/`shm_ctime` 使用
  wall-clock 秒（`wall_time().as_secs()`）。
- `mm/loader.rs`：ELF32 加载、静态 `ET_EXEC`、初始栈 16 字节对齐；RV32 不做重定位。
- 内核原子统一使用 `ax_atomic`，RV32 启用单核后端；
- `os/StarryOS/signal` 按 Linux RISC-V32 布局处理信号 ABI；syscall 语义按 RV32 返回
  offset/rlimit/seccomp 等 ABI 结果；
- `rv32-abi` 用例覆盖共享内存布局、wall-clock 时间戳、`ENOSYS` 以及 RV32 signal、offset、
  rlimit、seccomp 与 hwprobe ABI。

### 高位布局与 uspace 试验

- someboot 增加 `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` 与
  `SOMEBOOT_RISCV32_PAGE_OFFSET`，只在 uspace/hv 构建生效。
- ArceOS `esp32s31-uspace` 预设：`vaddr = 0xC0000000`、`PAGE_OFFSET = 0x60000000`、
  `ax-std/uspace`；只做构建验证。

### Starry QEMU

- 预设 `qemu-riscv32`：加载 `0x80400000`、镜像 `0xF0000000`、直接映射 `0x60000000`、
  `ax-driver/serial`、单 hart。
- `parse_test_target` 接受 `riscv32`；`QemuConfig` 的 initramfs/cmdline 由 ostool 0.33.1
  原生转换为 `-initrd`/`-append`。
- 用例 `rv32-initramfs`：静态 ELF32 init，成功输出 `STARRY_RV32_INIT_PASSED`。
- 用例 `rv32-dynamic-shell`：`#!/bin/sh` 脚本经动态 BusyBox 1.38.0（musl riscv32-sf）
  执行，成功输出 `STARRY_RV32_DYNAMIC_SH_PASSED`；解释器由 `PT_INTERP` 映射，
  auxv 提供 `AT_PHDR`/`AT_ENTRY`/`AT_BASE`。
- 用例 `rv32-abi`：静态 ELF32 探针验证 `shmctl(IPC_STAT/SHM_STAT)` 的 84 字节布局、
  attach/detach/change 的 wall-clock 时间戳、未声明原始 syscall 的 `ENOSYS`，以及 RV32
  signal、offset、rlimit、seccomp 与 hwprobe ABI；成功输出 `STARRY_RV32_ABI_PASSED`。
- `.github/ci/checks/starry.toml` 注册 `test-starry-riscv32-qemu`（`starry:riscv32`）执行
  `starry test qemu --arch riscv32`；容器 `Dockerfile` 构建 `riscv32-softmmu`，preflight 与
  `check-env.sh` 校验 `qemu-system-riscv32`，`check-env.sh` 校验 `rust-src`；RV32 使用自定义
  JSON target 与 `-Z build-std`，不新增 rustup target。
- `scripts/test/ci_impact.py::ARCH_TARGETS` 增加
  `riscv32 = "riscv32imac-unknown-none-elf"`；`CI_IMPACT_ARCHES` 按各 OS 实际检查声明划分
  （Starry 含 riscv32，ArceOS/AxVisor 不含），`scripts/test/ci_plan.py` 的
  `SUPPORTED_IMPACT_TARGETS` 由它派生；`ci_suite` 对未注册架构路径回退到该 OS 已注册 QEMU
  检查，并按路径架构过滤板级消费者。

## 验证

当前分支实际执行并通过的检查：

```bash
cargo fmt --all -- --check
cargo xtask starry test qemu --arch riscv32
cargo xtask starry test qemu --arch riscv64 -c pid1
```

| 检查 | 结果 |
|---|---|
| Starry RV32 QEMU batch | `3/3 case(s) passed` |
| Starry RV64 pid1 | `1/1 case(s) passed` |
| 格式检查 | 通过 |
| Cargo metadata、`scripts/test` 单测、`check_ci_routing.py` | 通过（236 个 Python 单测） |

QEMU 日志：内核完成虚拟内存、设备与中断、调度器、pseudofs 与 `ax-net` 初始化后进入用户态；
静态 init 输出成功标记；动态 shell 经 musl 重定位后输出成功标记；ABI 探针验证共享内存布局、wall-clock 时间戳与 `ENOSYS`。Python `scripts/test` 回归覆盖 ArceOS riscv32 未注册路径回退、影响目标集合与 Check 路由。

## 范围与限制

- 覆盖三个 RV32 QEMU 用例（静态 init、动态 shell、ABI 探针）；RV32 LTP 与 RV32 ktest 未覆盖。
- 阶段三的 QEMU 用例不包含板级低内存预算用例 `rv32-lowmem`（属于阶段四）。
- 容器镜像新增 `riscv32-softmmu` 与 `qemu-system-riscv32` 校验，需重新构建并发布；本地未执行镜像构建或发布。
- 单 hart；RV32 SMP 未启用。
- RV32 重定位未实现，用户程序必须是静态 `ET_EXEC`。
- 板级 Starry 启动（内嵌 initramfs、CLIC 时间线、flash rootfs）属于阶段四。

