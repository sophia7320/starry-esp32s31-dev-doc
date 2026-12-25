# 阶段 1：ArceOS RV32 QEMU 适配

阶段 1 建立板无关的 RV32 支持，并在 `qemu-system-riscv32 virt` 上让 ArceOS 单 hart 通过测试。
本阶段代码同时是后续阶段的公共底座。

## 验收

| 项 | 状态 |
|---|---|
| RV32 单核 QEMU 测试 | `6/6` 通过（含 `atomic64`；SMP-only 用例显式跳过） |
| RV64 完整 QEMU 测试 | `8/8` 通过 |
| `axbuild` 宿主测试 | `600 tests passed` |
| `cargo fmt --all -- --check` | 通过 |
| Cargo metadata、`scripts/test` 单测与 `check_ci_routing.py` | 通过（229 个 Python 单测） |
| `cargo xtask clippy --package ax-atomic` | `4/4 checks passed` |

```bash
cargo fmt --all -- --check
cargo xtask arceos test qemu --arch riscv32 -g rust
cargo xtask arceos test qemu --arch riscv64 -g rust
cargo xtask clippy --package ax-atomic
```

阶段 1 最终分支的验证记录覆盖上述检查；全量 clippy 与 `cargo xtask test` 未在最终分支
记录结果。详见 `prs/stage1-arceos-rv32-qemu.md` 的“测试验证”。

## 文件

| 文件 | 内容 |
|---|---|
| [build-and-targets.md](build-and-targets.md) | axbuild 架构描述、裸机/std 构建、QEMU 直接启动参数交接 |
| [ax-atomic.md](ax-atomic.md) | 无原生 64 位原子目标的后端与特性约束 |
| [axcpu.md](axcpu.md) | RISC-V 共享层、Sv32、陷阱、浮点、TLS、lockdep |
| [someboot-somehal.md](someboot-somehal.md) | 启动镜像布局、SBI 控制台、串口/PLIC/CLINT |
| [arceos-runtime-tests.md](arceos-runtime-tests.md) | 驱动选择、测试配置、单核跳过清单 |
| [limitations.md](limitations.md) | 阶段范围与未验证项 |
