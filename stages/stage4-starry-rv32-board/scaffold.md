# 现有板级脚手架

`scripts/axbuild/src/starry/config/presets/esp32s31.rs` 已提供 StarryOS 板级构建：

| 字段 | 值 |
|---|---|
| `name` | `esp32s31` |
| `common` | `ESP32S31`、`log = Info`、`max_cpu_num = 1` |
| `rustflags` | `-Copt-level=z` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_PADDR` | `0x5000_0000` |
| `SOMEBOOT_RISCV32_KERNEL_LOAD_VADDR` | `0xC000_0000` |
| `SOMEBOOT_RISCV32_PAGE_OFFSET` | `0x6000_0000` |
| `SOMEBOOT_BUILTIN_DTB` | `components/ax-config/src/boards/esp32s31.dtb` |
| `SOMEBOOT_BUILTIN_INITRAMFS` | `scripts/esp32s31/initramfs.cpio`（静态 ELF32 init） |
| cpio 校验 | 构建期检查 newc 头、name/data 补零与 TRAILER |
| `AX_TASK_THREAD_CAPACITY` | `256`（按板级 9 MiB 堆预算限制调度器容量） |
| `fit_its` | `None`（不使用 FIT 打包） |
| 构建后打包 | `AXBUILD_POST_BUILD=scripts/esp32s31/pack.py`，分区 `0x500000`，输出 `target/esp32s31-starry/` |

产物：`target/esp32s31-starry/Image` 与 `target/esp32s31-starry/linux.size`；
链接产物为 `target/riscv32imac-unknown-none-elf/release/starryos`，`Image` 由构建后打包脚本
从该 ELF 生成。

板级无线与外设扩展：

- Wi-Fi 构建在预设启用 `ax-driver/esp32s31-wifi`，DTS 增加 `wifi@2f050000` 节点、
  CLIC `#interrupt-cells = <3>` 与 `chosen/rng-seed`；详见 [wifi.md](wifi.md)；
- riscv32 Starry 内核包含 ESP-Hosted HCI worker 并导出 `/dev/hci0`；BLE 测试 rootfs 由
  `scripts/esp32s31/build-ble-rootfs.sh` 生成，详见 [bluetooth.md](bluetooth.md)。

## 地址布局

| 区域 | 虚拟地址 | 映射 |
|---|---|---|
| 直接映射 | `0xB000_0000..0xB0E7_8000` | `0x6000_0000 + PA`，RAM `0x5000_0000..0x50E7_8000` |
| 内核镜像 | `0xC000_0000` | `0x5000_0000` |
| 用户空间 | `0x0000_1000..0x6000_0000` | 1.5 GiB |
| 信号跳板 | `0x5F00_0000` | 映射自内核页 |

约束：`PAGE_OFFSET + RAM_end < VM_LOAD_ADDRESS`（`0xB0E7_8000 < 0xC000_0000`）。

## 复用的阶段 1/2 行为

- someboot：内置 DTB、SBI console、CLIC-only 标记、Image 头；
- axcpu：Sv32、CLIC trap mode、`scause` 低 12 位解码、浮点/陷阱上下文；
- somehal：CLIC 窗口映射与 ack、`begin_irq` 路由、`host_initramfs` 所有权；
- axbuild：RV32 直接启动参数交接、板级预设环境。

## 尺寸约束

`linux` 分区 5 MiB（`scripts/esp32s31/partition-table.csv`），可用载荷 = 5 MiB − 12 B。默认 `opt-level=3` 的 StarryOS 产物超出上限，
因此板级预设固定 `-Copt-level=z`。镜像仍须满足 Image 头的 span 约束
（`0x50000000 + span <= 0x50E80000`）。
