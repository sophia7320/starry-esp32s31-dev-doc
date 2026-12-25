# feat(riscv32): bring up single-core ArceOS QEMU test path

- PR：https://github.com/rcore-os/tgoskits/pull/3318
- 目标分支：`dev`
- 来源分支：`feat/riscv32-qemu-bringup`
- 状态：`OPEN`、`MERGEABLE`
- 权威来源：GitHub PR 描述（本文件与其同步）

---


## 当前问题

ESP32-S31 是 32 位 RISC-V SoC。板级 StarryOS 移植前，需要先让通用 RV32 验证路径在 QEMU 单 hart 上稳定通过。

本 PR 解决 RV32 在 ArceOS 测试路径上的以下问题：

- RV32 缺少可用的浮点保存/恢复实现；
- TLS 段布局和 `pthread_attr_t` 大小按 64 位假设处理；
- 64 位原子操作在无原生 64 位原子的目标上无法编译，且 ArceOS riscv32 std target 的
  hosted seqlock 回退在 S-mode 中断重入下会死锁；
- lockdep class key 依赖指针对齐，RV32 上无法编码 subclass；
- RV32 不应启用 ACPI PCIe 路径；
- RV32 QEMU 需要 virtio-mmio GPU/net 和对应的 host fixture；
- 单核运行不能执行 SMP-only 用例。

## 修改方案

### 提交结构

| Commit | 说明 |
|---|---|
| `8140ede3b` | `feat(axbuild): add riscv32 target plumbing` |
| `17b45f1fd` | `feat(axcpu): add riscv32 backend` |
| `845977cf5` | `feat(someboot): add riscv32 backend` |
| `70e8715c2` | `feat(platform): add riscv32 somehal backend` |
| `0f7fa399d` | `feat(riscv32): boot ArceOS on QEMU virt` |
| `767c0f36e` | `feat(riscv32): bring up single-core QEMU test path` |
| `2f25cb268` | `fix: clear riscv compile warnings` |
| `0ea612e7a` | `refactor(axcpu): share RISC-V backend code` |
| `cb6ce2232` | `fix: resolve riscv clippy findings` |
| `2e2635d1e` | `fix(ax-task): use loom update API in rt-lock model test` |
| `eb4f1bc00` | `refactor(riscv): nest backends under arch/riscv` |
| `65b76300d` | `refactor(someboot): share RISC-V semantics under riscv` |
| `62e2f4fb6` | `merge: integrate upstream/dev into rv32 bring-up` |
| `cb35c7180` | `refactor(somehal): share RISC-V backend under riscv` |
| `f8e54d2f8` | `refactor(axbuild): run RV32 QEMU handoff through raw args` |
| `a28b886d4` | `fix: declare ax-atomic publish version` |
| `314a45eb7` | `fix(someboot): decode relocation types by ELF class` |
| `3c432656d` | `fix(axbuild): lower RV32 direct boot args at the QEMU handoff` |
| `65a95abd2` | `merge: integrate upstream/dev into rv32 bring-up` |
| `a652f8f3b` | `fix(axcpu): reset fcsr when clearing RV32 FP state` |
| `9a1ae3b85` | `fix(axbuild): upgrade ostool to 0.33.1` |
| `999769f08` | `fix(axbuild): harden local ostool service lifecycle` |
| `cbe16203a` | `docs(repo): update ostool 0.33.1 references` |
| `d8f1c168d` | `merge: integrate upstream/dev into rv32 bring-up` |
| `1751f02b5` | `fix(ax-task): use ax-atomic for 64-bit atomics` |
| `44befa460` | `fix(someboot): match relocation info by ELF class width` |
| `54ab5d1ea` | `style: format merged riscv32 integration files` |
| `9355a45d6` | `fix(ax-runtime): drop unused atomic import after merge` |
| `ce96aeaaf` | `fix(axbuild): run external-kernel QEMU cases through local service` |
| `ec2e7135f` | `test(axbuild): cover riscv32 ArceOS qemu preset` |
| `86c0f71cb` | `merge: integrate upstream/dev into rv32 bring-up` |
| `9b8c22e56` | `fix: align rv32 shared code with upstream stack and DMA contracts` |
| `36777664f` | `fix(axbuild): wire SMP atomic backend to kernel SMP capability` |
| `2e52be756` | `ci(arceos): add riscv32 rust QEMU suite coverage` |
| `d6d66ec4b` | `fix(axbuild): reuse board server resolver in board requests` |
| `76efcc7c3` | `style: fold remaining buddy import after formatting` |
| `e842d8a4d` | `fix(rv32): enable graphics atomics and virtio-net DMA on QEMU virt` |
| `3a1655093` | `merge: integrate upstream/dev into rv32 bring-up` |
| `2f29fc152` | `fix(axsync): restore ax-atomic dependency after sync refactor merge` |
| `e76f0716d` | `fix(ax-task): store lockdep subclasses separately from class keys` |
| `3bdb2e302` | `merge: integrate upstream/dev into rv32 bring-up` |
| `6dece2a3f` | `fix(rdif-cpufreq): use ax-atomic for 64-bit DVFS token on RV32` |
| `0b160bdf3` | `fix(rdif-cpufreq): use native ax-sync locks for host DVFS state` |
| `156d66d46` | `docs(ax-config): document qemu-riscv32 board identity` |
| `dcf791402` | `ci(qemu): bootstrap riscv32 OpenSBI firmware for apt QEMU` |
| `e768f45ee` | `fix(ax-atomic): use interrupt-safe 64-bit atomics on riscv32 musl std target` |
| `505976a3f` | `Merge remote-tracking branch 'upstream/dev' into feat/riscv32-qemu-bringup` |
| `76128e4a4` | `fix(ax-atomic): gate S-mode backend and cover atomic64` |

PR 保持单个内聚单元：RV32 功能链路需要这些改动一起才能进入 QEMU 测试；不在功能链路上继续拆分独立 PR。

### RV32 架构与 target

- RV32 bare/std target 增加 `+f`。
- 实现 RV32 FP 状态保存/恢复：
  - 32 位 `FpState` 和 `fcsr`；
  - `fsw`/`flw`、`fmv.w.x`；
  - 删除 `fp-simd is not implemented yet` 限制。
  - `FS::Initial` 切换清零 FP 寄存器并复位 `fcsr`。
- 增加 task-yield 使用的 RV32 浮点探针，覆盖寄存器保存与初始状态隔离。

### TLS

- `PTHREAD_ATTR_SIZE` 按 `libc::pthread_attr_t` 计算，不再固定为 64 位大小。
- someboot 链接模板将 RISC-V `.tdata`/`.tbss` 按 8 字节对齐，修复 RV32 TP 相对偏移不一致导致的 `std::thread` spawn hook TLS 读错字。

### 64 位原子操作

- 以下 crate 的 64 位原子统一改用 `ax-atomic`：
  - `ax-block`
  - `axfs-ng-vfs`
  - `ax-fs-ng`
  - `axfs-ramfs`
  - `axfs-backends`
  - `ax-net`
  - `ax-alloc`
  - `axlibc`
  - `virtio-gpu`
  - ArceOS 测试套件
- 原子类型和 `Ordering` 从 `ax_atomic` 导入；`AtomicExt` 仅在 `not(target_has_atomic = "64")` 时导入。
- 按 target 增加 `ax-atomic` 依赖：裸机无原生 64 位原子的目标使用 `ax-atomic-bare` 的
  `single-core`/`smp` 后端；ArceOS `riscv32gc-unknown-linux-musl` std 构建由 axbuild 注入
  显式 cfg `ax_atomic_riscv32_smode`，使用 `components/ax-atomic/src/riscv32_smode.rs`，
  保留 core 的 ≤32 位原生原子，`AtomicU64`/`AtomicI64` 在 S-mode 中断屏蔽区间内实现
  load/modify/store，避免 hosted seqlock 在中断重入下死锁；通用 riscv32 Linux/musl 目标
  继续使用 `portable-atomic` `fallback`。axbuild 在该 std 构建拒绝 `max_cpu_num > 1` 与
  `smp`/`*/smp` feature；S-mode 后端使用硬件 `fence`，在 volatile 写入前放置 release/order
  fence。新增 `atomic64` QEMU 用例覆盖 64 位原子操作与 timer tick 下的竞争计数。详见
  `stages/stage1-arceos-rv32-qemu/ax-atomic.md`。

### Lockdep

- class key 与 subclass 分开存储，不再把 subclass 压入指针低位。
- RV32 的 `Location` 指针只有 4 字节对齐，原编码在 RV32 上无效。

### Drivers 与 QEMU

- RV32 禁用 ACPI PCIe 探测，使用 FDT 路径。
- RV32 QEMU 使用 virtio-mmio 设备：
  - `virtio-gpu-device`
  - `virtio-net-device`
- 增加 RV32 host HTTP/UDP echo fixture。
- PCIe `virtio-gpu-pci` 在 RV32 上会触发 64 位 BAR 处理问题，不使用。

### axcpu RISC-V 重构

- RV32/RV64 后端合并到 `components/axcpu/src/arch/riscv/`。
- 直接共用：
  - `asm.rs`
  - `barrier.rs`
  - `boot.rs`
  - `cache.rs`
  - `interrupt.rs`
  - `local_state.rs`
  - `registers.rs`
  - `macros.rs`
  - `kernel_copy.S`
  - `user_atomic.S`
  - `user_copy.S`
- 保留位宽专用：
  - `context.rs`
  - `mmu.rs`
  - `paging/`
  - `timer.rs`
  - `capability.rs`
  - `uspace.rs`
  - `trap.rs` / `trap.S` / `trap_tls.S`
  - `entry/`
  - `riscv64/virtualization/`
- `current` 别名和共享模块重导出统一放在 `arch/riscv/mod.rs`。

### someboot/somehal RISC-V 布局

- `someboot` 的 RV32/RV64 后端移动到 `platforms/someboot/src/arch/riscv/riscv32` 和 `riscv64`。
- `someboot` 的公共语义上移到 `platforms/someboot/src/arch/riscv/`：启动记录、SBI、trap、console、页表、重定位和 linker 模板。
- 位宽子目录只保留 `entry.rs` 的寄存器宽度差异；地址空间常量、PTE 层级、SATP 模式和 SBI 输出按目标位宽选择。
- `somehal` 的 RV32/RV64 实现完全相同，已合并到 `platforms/somehal/src/arch/riscv/`；不再保留位宽重复目录。
- 模块路径、linker 模板、重定位测试和文档引用同步更新。

### 上游 UART MMU 重映射适配

- 同步上游 `enable_mmu(early_mmio)`、`begin_mmu_switch(uart_mapping)` 和 `finish_relocation()` 流程。
- 启动页表从普通 RAM 映射中排除 early UART 页，建立设备映射并逐页校验。
- RV32 SBI console 使用上游 `BootConsole::SBI` 变体，通过 `ArchConsoleOps` 输出，不绕过 console 状态机。
- SBI console 在 MMU 切换前进入 `Relocating`，切换后完成重映射状态迁移。

### RV32 QEMU 直接启动参数

- PR 不包含 `vendor/ostool`，依赖 crates.io `ostool 0.33.1`，不 vendor、不 patch。
- `ostool 0.33.1` 原生支持 RV32 的 direct host initramfs/cmdline handoff。
- `axbuild` 将 `boot.initramfs` 和 `boot.cmdline` 保留在 `QemuConfig` 的 boot 字段中传给
  `ostool run_qemu`，由 ostool 转换为 QEMU 的 `-initrd`/`-append` 参数。
- `ostool 0.33.1` 的 runner 依赖每用户本机服务；`axbuild` 只在 QEMU、本地 U-Boot 和
  local board endpoint 前确保服务运行，远程 http(s) board endpoint 不启动本机服务。
- 已有可用服务时直接复用；否则派生独立的 `tg-xtask` 服务子进程，其生命周期独立于启动它的
  命令，并发命令共享同一服务；不要求宿主安装 `ostool` CLI。
- `tg-xtask` 入口统一监听 SIGINT，终止当前命令并以 130 退出；服务子进程在独立进程组运行。
- QEMU 通过 `/chosen` 把 initrd 和 bootargs 交给 someboot。

### 测试套件

- RV32 `task-yield` 浮点探针验证寄存器保存与 `FS::Initial` 的 `fcsr` 初始状态隔离。
- RV32 batch 使用 `-smp 1`、`max_cpu_num = 1`。
- 单核 RV32 显式跳过 SMP-only 用例，而不是 panic：
  - `mem-stage1-transition`
  - `task-fair-idle-pull`
  - `task-fair-wake-idle-sibling`
  - `task-ipi`
  - `task-pi-mutex`
  - `task-rt-policy`
  - `task-scheduler-irq-window`
  - `task-cpu-lifecycle`
- 测试中使用 32 位安全的 `timespec` 构造和分配大小。
- task-yield 的 raw-lock 竞争检查只在 SMP 配置执行；单核下持有者关闭抢占后无法被抢占，因此跳过。

## 测试验证

当前分支实际执行并通过的检查：

```bash
cargo fmt --all -- --check
cargo xtask arceos test qemu --arch riscv32 -g rust
cargo xtask arceos test qemu --arch riscv64 -g rust
cargo xtask clippy --package ax-atomic
```

| 检查 | 结果 |
|---|---|
| 格式检查 | 通过 |
| Cargo metadata、`scripts/test` 单测、`check_ci_routing.py` | 通过（229 个 Python 单测） |
| `axbuild` 宿主测试 | `600 tests passed` |
| RV32 单核 QEMU batch | `6/6 case(s) passed`（含 `atomic64`；SMP-only 用例在单核下显式跳过） |
| RV64 完整 QEMU batch | `8/8 case(s) passed` |
| `ax-atomic` clippy | `4/4 checks passed` |

## 已知限制

- RV32 SMP 不稳定。3 或 4 hart 时，完整 general batch 可能在启动、`eventfd-epoll` 或 `task-rt-policy` 阶段挂起。本 PR 目标是单 hart。
- SMP-only 用例在单核下跳过，未实际验证。
- 本 PR 不包含 StarryOS kernel RV32 和 ktest RV32。当前没有 Starry 包声明 RV32 axtest target，也没有 RV32 rootfs/initramfs 支持。
- RV32 不启用 PCI/ACPI；QEMU 使用 virtio-mmio 设备。
- 不包含 ESP32-S31 板级验证。

## 风险与影响

- 原子操作改动按 target 生效；有原生 64 位原子的目标上，`ax-atomic` 直接重导出 `core`。
  ArceOS riscv32 std target 的 `riscv32_smode` 64 位原子依赖单 hart、S-mode 中断屏蔽前提；
  裸机后端继续由 `single-core`/`smp` 选择。
- lockdep 每个 class 增加一个 `u32` 存储，并移除对指针对齐的依赖。
- TLS 段对齐改动同时作用于 RV32/RV64；RV64 完整 batch 通过。
- axcpu 目录重构保持 RV32/RV64 的公共 API 和 `current` 行为；两侧完整 batch 通过。
- 单核跳过项均打印原因。

## 检查清单

- [x] RV32 单核 general batch 通过（含 `atomic64`）。
- [x] RV64 完整 batch 通过。
- [x] `cargo fmt --all -- --check` 通过。
- [x] Cargo metadata、`scripts/test` 单测与 `check_ci_routing.py` 通过。
- [x] `ax-atomic` clippy 通过（4/4 checks）。
- [x] axcpu RISC-V 公用代码抽取。
- [ ] RV32 SMP 稳定性。
- [ ] StarryOS kernel RV32。
- [ ] ESP32-S31 板级验证。
- [ ] RV32 ktest。

