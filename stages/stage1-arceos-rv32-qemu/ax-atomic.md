# ax-atomic

`components/ax-atomic` 为无原生 64 位原子的目标提供统一原子后端，并在有原生 64 位原子的
目标上保持零成本。

## 1. 目标与后端选择

| 目标条件 | 8/16/32 位及指针宽度类型 | 64 位类型 | 实现 |
|---|---|---|---|
| `target_has_atomic = "64"` | `core::sync::atomic::*` | `core::sync::atomic::*` | 原样重导出 `core` |
| 无原生 64 位原子且非 Linux/Android（裸机） | `ax-atomic-bare` 重导出 | `ax-atomic-bare` 重导出 | `portable-atomic` 后端，按特性或 axbuild 注入的 cfgs 选择 `single-core`/`smp` |
| 无原生 64 位原子、Linux/Android、且不是 riscv32 musl Linux | `portable-atomic` 重导出 | `portable-atomic` 重导出 | `portable-atomic` `fallback` |
| `target_os = "linux"`、`target_env = "musl"`、`target_arch = "riscv32"` 且无原生 64 位原子 | `core::sync::atomic::*` 中的 ≤32 位类型 | `riscv32_smode::AtomicU64` / `AtomicI64` | `components/ax-atomic/src/riscv32_smode.rs` |

### 1.1 ArceOS riscv32 musl std target

ArceOS 的 std 测试目标 `riscv32gc-unknown-linux-musl` 报告 `target_os = "linux"` 以使用
Rust `std` shim，但内核实际以 S-mode 在单 hart 上运行。`portable-atomic` 的 hosted seqlock
回退不能在 S-mode 下屏蔽中断：timer 或设备 IRQ 在持锁上下文被中断时可能重入同一 seqlock，
导致该 hart 死锁（表现为 QEMU 在 `general`、启动或任务测试中偶发 120 s 挂起）。

该目标由 `riscv32_smode` 模块提供 64 位原子：

| 项 | 实现 |
|---|---|
| 类型 | `AtomicU64`、`AtomicI64`，`#[repr(C, align(8))]`，内部为 `UnsafeCell<$value>` |
| 原子性边界 | 每次 load/store/swap/compare_exchange/更新操作在 `IrqGuard` 内完成；`IrqGuard` 用 `csrrci sstatus, 2` 清除并保存 SIE，Drop 时在原先使能时用 `csrsi sstatus, 2` 恢复 |
| 操作集合 | `load`、`store`、`swap`、`compare_exchange`（含 `_weak`）、`fetch_add/sub/and/or/xor/nand/max/min`、`fetch_update`；`is_lock_free()` 返回 `false` |
| 内存序 | `Relaxed` 无额外 fence；`Acquire`/`Release`/`AcqRel` 使用 `compiler_fence`；`SeqCst` 使用 `fence(SeqCst)` |
| 小位宽类型 | `AtomicBool`、`AtomicU8/16/32`、`AtomicI8/16/32`、`AtomicUsize/Isize`、`AtomicPtr`、`Ordering`、`fence`、`compiler_fence` 来自 `core` |

约束：该实现只在单 hart、S-mode 内核中成立；中断屏蔽不能提供跨 hart 互斥。

## 2. 特性与编译约束

| 特性/配置 | 接线 | 语义 |
|---|---|---|
| `single-core` | `ax-atomic-bare/single-core` → `portable-atomic/unsafe-assume-single-core` + `s-mode` | 裸机单 hart 原子后端 |
| `smp` | `ax-atomic-bare/smp` → `portable-atomic/unsafe-assume-privileged` + `s-mode` | 裸机多 hart 全局锁 + 关中断后端 |
| `fallback` | crate feature 与 hosted Linux/Android 的 `portable-atomic` target 依赖 `features = ["fallback"]` | hosted 非 riscv32 musl 目标的后端选择检查 |

编译期约束：

- `single-core` 与 `smp` 始终互斥；
- 无原生 64 位原子的裸机目标必须通过以下方式之一选择后端：`single-core`、`smp`、
  `portable_atomic_unsafe_assume_single_core` 或 `portable_atomic_unsafe_assume_privileged`
  （后两者由 axbuild 注入），否则 `compile_error!`；
- hosted Linux/Android 且未命中 riscv32 musl Linux 的目标必须启用 `fallback` feature，
  否则 `compile_error!`；
- riscv32 musl Linux（`target_os = "linux"`、`target_env = "musl"`、`target_arch = "riscv32"`）
  不依赖 `portable-atomic`（target 依赖条件排除该 cfg），也不要求 `fallback`；其
  `fallback` 检查同样排除该 cfg，使用 `riscv32_smode`；
- `ax-atomic-bare` 的 `single-core`/`smp` 都启用 `portable-atomic/s-mode`，禁止 M-mode 假设。

## 3. AtomicExt

原生 core 原子提供 `try_update`，`portable-atomic` 与 `riscv32_smode` 提供 `fetch_update`。
`AtomicExt` 统一为：

```rust
fn try_update<F>(&self, success: Ordering, failure: Ordering, f: F)
    -> Result<Self::Value, Self::Value>
```

- core 原子：直接调用固有 `try_update`；
- 非原生 64 位原子：映射到 `fetch_update`（包括 `portable-atomic` 与 `riscv32_smode`）。

调用方只从 `ax_atomic` 导入类型与 `Ordering`；需要 `try_update` 的文件按位宽导入
`AtomicExt`。同一文件不混用 `core::sync::atomic`、`std::sync::atomic` 与 `ax_atomic`。

## 4. 依赖接线

- workspace 依赖声明 `ax-atomic` 与 `ax-atomic-bare` 的 `version = "0.1.0"` 与 `path`，
  发布时保留版本要求；
- `components/ax-atomic/Cargo.toml` 按目标条件接线：
  - hosted Linux/Android 且非 riscv32 musl Linux：启用 `portable-atomic`（`fallback`）；
  - 裸机无原生 64 位原子目标：依赖 `ax-atomic-bare`，按 `single-core`/`smp` 或 axbuild
    注入的 cfgs 选择 `portable-atomic` 后端；
  - riscv32 musl Linux：不引入 `portable-atomic`，编译 `riscv32_smode`；
- 使用方：ax-block、axfs-ng-vfs、ax-fs-ng、axfs-ramfs、axfs-backends、ax-net、ax-alloc、
  axlibc、virtio-gpu、ArceOS 测试套件、StarryOS 内核。

## 5. 不变量

- 64 位目标上 `ax-atomic` 是纯重导出，不引入额外状态或间接层。
- RV32 的 64 位原子保持与原生类型相同的 API 形状；调用点不按位宽降级或拆分字段。
- `riscv32_smode` 的每次 64 位读改写都在屏蔽并恢复 S-mode 中断的区间内完成，不能观察到
  撕裂的 64 位值；该保证依赖单 hart S-mode 前提。
- 单核与 SMP 的假设由 Cargo 特性或 axbuild 注入的 cfg 显式选择，不依赖运行期判断。
