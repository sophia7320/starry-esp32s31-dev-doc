# ax-atomic

`components/ax-atomic` 为无原生 64 位原子的目标提供统一原子后端，并在有原生 64 位原子的
目标上保持零成本。

## 1. 目标与后端选择

| 目标条件 | 8/16/32 位及指针宽度类型 | 64 位类型 | 实现 |
|---|---|---|---|
| `target_has_atomic = "64"` | `core::sync::atomic::*` | `core::sync::atomic::*` | 原样重导出 `core` |
| 无原生 64 位原子且非 Linux/Android（裸机） | `ax-atomic-bare` 重导出 | `ax-atomic-bare` 重导出 | `portable-atomic` 后端，按特性或 axbuild 注入的 cfgs 选择 `single-core`/`smp` |
| 无原生 64 位原子、Linux/Android（含未启用 `ax_atomic_riscv32_smode` 的 riscv32 musl Linux） | `portable-atomic` 重导出 | `portable-atomic` 重导出 | `portable-atomic` `fallback` |
| 无原生 64 位原子、`target_os = "linux"`、`target_env = "musl"`、`target_arch = "riscv32"` 且启用 `ax_atomic_riscv32_smode` | `core::sync::atomic::*` 中的 ≤32 位类型 | `riscv32_smode::AtomicU64` / `AtomicI64` | `components/ax-atomic/src/riscv32_smode.rs` |

### 1.1 ArceOS riscv32 std build 的 S-mode 后端

ArceOS 的 std 测试目标 `riscv32gc-unknown-linux-musl` 报告 `target_os = "linux"` 以使用
Rust `std` shim，但内核实际以 S-mode 在单 hart 上运行。`portable-atomic` 的 hosted seqlock
回退不能在 S-mode 下屏蔽中断：timer 或设备 IRQ 在持锁上下文被中断时可能重入同一 seqlock，
导致该 hart 死锁（表现为 QEMU 在 `general`、启动或任务测试中偶发 120 s 挂起）。

S-mode 后端由显式 cfg `ax_atomic_riscv32_smode` 选择：axbuild 在 riscv32 ArceOS std 构建中
注入该 cfg（并拒绝 `max_cpu_num > 1` 与 `smp`/`*/smp` 特性）；未注入该 cfg 的通用
riscv32 Linux/musl 目标继续使用 `portable-atomic` `fallback`。选择该后端时
`components/ax-atomic/src/riscv32_smode.rs` 提供 64 位原子：

| 项 | 实现 |
|---|---|
| 类型 | `AtomicU64`、`AtomicI64`，`#[repr(C, align(8))]`，内部为 `UnsafeCell<$value>` |
| 原子性边界 | 每次 load/store/swap/compare_exchange/更新操作在 `IrqGuard` 内完成；`IrqGuard` 用 `csrrci sstatus, 2` 清除并保存 SIE，Drop 时在原先使能时用 `csrsi sstatus, 2` 恢复 |
| 操作集合 | `load`、`store`、`swap`、`compare_exchange`（含 `_weak`）、`fetch_add/sub/and/or/xor/nand/max/min`、`fetch_update`；`is_lock_free()` 返回 `false` |
| 内存序 | `Relaxed` 无额外 fence；`Acquire`/`Release`/`AcqRel` 与 `SeqCst` 使用硬件 `fence(Ordering)`；未知序回退到 `SeqCst`；`compare_exchange` 与 `fetch_*` 在 volatile 写入前放置 release/order fence |
| 小位宽类型 | `AtomicBool`、`AtomicU8/16/32`、`AtomicI8/16/32`、`AtomicUsize/Isize`、`AtomicPtr`、`Ordering`、`fence`、`compiler_fence` 来自 `core` |

约束：该实现只在单 hart、S-mode 内核中成立；中断屏蔽不能提供跨 hart 互斥。
`ax_atomic_riscv32_smode` 如果出现在非「无原生 64 位原子 + Linux/musl/riscv32」目标上，
`compile_error!` 会拒绝编译。

`test-suit/arceos/rust/src/atomic64.rs` 提供 QEMU 用例 `atomic64`：覆盖 `AtomicU64`/
`AtomicI64` 的 `load`/`store`/`swap`/`compare_exchange`/`fetch_*`/`AtomicExt::try_update`，
并在两个线程各 100,000 次 `fetch_add`、主线程持续运行以接收 timer tick 的条件下检查无
丢更新。axbuild 单元测试 `std_riscv32_injects_smode_atomic_cfg_and_rejects_smp` 覆盖 cfg
注入与 SMP/多 hart 拒绝。

## 2. 特性与编译约束

| 特性/配置 | 接线 | 语义 |
|---|---|---|
| `single-core` | `ax-atomic-bare/single-core` → `portable-atomic/unsafe-assume-single-core` + `s-mode` | 裸机单 hart 原子后端 |
| `smp` | `ax-atomic-bare/smp` → `portable-atomic/unsafe-assume-privileged` + `s-mode` | 裸机多 hart 全局锁 + 关中断后端 |
| `fallback` | crate feature 与 hosted Linux/Android 的 `portable-atomic` target 依赖 `features = ["fallback"]` | hosted Linux/Android 无原生 64 位原子目标的后端选择检查 |
| `ax_atomic_riscv32_smode` | axbuild 注入的 `--cfg` | 在 Linux/musl/riscv32 无原生 64 位原子目标选择 `riscv32_smode` |

编译期约束：

- `single-core` 与 `smp` 始终互斥；
- 无原生 64 位原子的裸机目标必须通过以下方式之一选择后端：`single-core`、`smp`、
  `portable_atomic_unsafe_assume_single_core` 或 `portable_atomic_unsafe_assume_privileged`
  （后两者由 axbuild 注入），否则 `compile_error!`；
- hosted Linux/Android 无原生 64 位原子的目标必须启用 `fallback` feature，否则
  `compile_error!`；该检查对所有 hosted Linux/Android 目标生效；
- `ax_atomic_riscv32_smode` 只改变源码后端选择：满足 `not(target_has_atomic = "64")`、
  `target_os = "linux"`、`target_env = "musl"`、`target_arch = "riscv32"` 时使用
  `riscv32_smode`，不再重导出 `portable_atomic`；其他目标启用该 cfg 触发 `compile_error!`；
- axbuild 对 riscv32 std 构建拒绝 `max_cpu_num > 1` 与 `smp`/`*/smp` feature，并注入
  `--cfg ax_atomic_riscv32_smode`；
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
  - hosted Linux/Android 无原生 64 位原子目标：启用 `portable-atomic`（`fallback`）；
  - 裸机无原生 64 位原子目标：依赖 `ax-atomic-bare`，按 `single-core`/`smp` 或 axbuild
    注入的 cfgs 选择 `portable-atomic` 后端；
  - ArceOS riscv32 std 构建额外经 axbuild 注入 `ax_atomic_riscv32_smode`，源码选择
    `riscv32_smode`；
- 使用方：ax-block、axfs-ng-vfs、ax-fs-ng、axfs-ramfs、axfs-backends、ax-net、ax-alloc、
  axlibc、virtio-gpu、ArceOS 测试套件、StarryOS 内核。

## 5. 不变量

- 64 位目标上 `ax-atomic` 是纯重导出，不引入额外状态或间接层。
- RV32 的 64 位原子保持与原生类型相同的 API 形状；调用点不按位宽降级或拆分字段。
- `riscv32_smode` 的每次 64 位读改写都在屏蔽并恢复 S-mode 中断的区间内完成，不能观察到
  撕裂的 64 位值；release/order fence 位于 volatile 写入前，该保证依赖单 hart S-mode 前提。
- 该后端只由 `ax_atomic_riscv32_smode` 显式选择；通用 riscv32 Linux/musl 目标继续使用
  `portable-atomic` `fallback`。
- 单核与 SMP 的假设由 Cargo 特性或 axbuild 注入的 cfg 显式选择，不依赖运行期判断。
