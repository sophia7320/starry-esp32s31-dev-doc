# ArceOS 运行时与测试套件

## 1. 驱动与设备

- RV32 禁用 ACPI/PCIe 探测，走 FDT；`rdrive` 在 riscv32 下使用 `acpi_stub`；
- ns16550 的 SPCR 查询在 RV32 由桩函数返回 0（无 ACPI 表）；
- QEMU 使用 virtio-mmio：`virtio-gpu-device`、`virtio-net-device`；
  不使用 `virtio-gpu-pci`（32 位 BAR 处理问题）；
- 测试 QEMU 配置同时提供 host HTTP fixture（`127.0.0.1:18184`）与 UDP echo fixture。

## 2. 测试配置

`test-suit/arceos/rust/build-riscv32imac-unknown-none-elf.toml`：

| 项 | 值 |
|---|---|
| `max_cpu_num` | `1` |
| `task_stack_size` | `0x40000` |
| `scheduler_tick_ms` | `10` |
| `log` | `Info` |
| `BACKTRACE`/`DWARF` | `y` |

`test-suit/arceos/rust/qemu-riscv32.toml`：

| 项 | 值 |
|---|---|
| 机器 | `-machine virt -cpu rv32 -m 256M -smp 1` |
| 串口 | `-nographic -serial mon:stdio` |
| 成功 | `ArceOS test suite run OK!` |
| 失败 | `panic`/`ARCEOS_TEST_FAIL` |
| 超时 | 120 s |

## 3. 单核跳过机制

跳过由用例自身在运行时按 CPU 数判断，打印原因后正常返回，因此批次记为 pass：

| 用例 | 条件 |
|---|---|
| `mem-stage1-transition` | CPU < 2 |
| `task-fair-idle-pull` | CPU < 2 |
| `task-fair-wake-idle-sibling` | CPU < 4 |
| `task-ipi` | CPU < 2 |
| `task-pi-mutex` | CPU < 3 |
| `task-rt-policy` | CPU < 3 |
| `task-scheduler-irq-window` | 非 SMP |
| `task-cpu-lifecycle` | CPU < 3 |
| `wait-queue-remote-wake` | CPU < 3 |

其他 32 位适配：`timespec` 使用 32 位安全构造；task-yield 的 raw-lock 竞争检查只在 SMP
配置执行（单核持有者关抢占后不可被抢占）。

## 4. QEMU 验收

```bash
cargo xtask arceos test qemu --arch riscv32 -g rust
cargo xtask arceos test qemu --arch riscv64 -g rust
```

RV32 batch 为 `6/6 case(s) passed`（含 `atomic64` 用例），RV64 batch 为 `8/8 case(s) passed`；
SMP-only 用例在单核下显式跳过并记为 pass。
