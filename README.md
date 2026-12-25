# StarryOS on ESP32-S31：开发文档

本目录按四个阶段描述 StarryOS 在 ESP32-S31（RV32、单 hart、S-mode）上的移植：
ArceOS RV32 QEMU → ArceOS RV32 ESP32-S31 板级 → Starry RV32 QEMU → Starry RV32 板级。
文档只陈述当前代码状态、平台约束和验证结果，不记录变更过程。

文档书写规范见 [DOCUMENTATION.md](DOCUMENTATION.md)。

## 当前阶段

阶段 3 已完成 A-6 验收（静态测试程序 + 动态 musl `/bin/sh`）；阶段 4 实板验证通过
（ext2 rootfs 启动、板级自动化板测、32 位 tick 回绕稳定性），flash rootfs 未实现。

| 阶段 | 文档 | 内容 | 状态 |
|---|---|---|---|
| 1 | [stage1-arceos-rv32-qemu/](stages/stage1-arceos-rv32-qemu/README.md) | 板无关 RV32：target、ax-atomic、axcpu、someboot/somehal、ArceOS QEMU | 完成并验证 |
| 2 | [stage2-arceos-rv32-board/](stages/stage2-arceos-rv32-board/README.md) | ESP32-S31 板级：内置 DTB、CLIC、SBI console、ArceOS 预设、打包契约 | 完成并验证（构建） |
| 3 | [stage3-starry-rv32-qemu/](stages/stage3-starry-rv32-qemu/README.md) | Starry RV32：32 位 ABI、QEMU 预设、静态/动态用户态 | 完成（A-6：静态 init + 动态 musl `/bin/sh`） |
| 4 | [stage4-starry-rv32-board/](stages/stage4-starry-rv32-board/README.md) | Starry 板级启动、用户态 init、flash rootfs | 实板验证通过：ext2 rootfs 启动、板级自动化板测；flash rootfs 未实现 |

各阶段 PR 文案见 [prs/](prs/README.md)：阶段 1 [rcore-os#3318](https://github.com/rcore-os/tgoskits/pull/3318)，
阶段 2 [rcore-os#3368](https://github.com/rcore-os/tgoskits/pull/3368)，
阶段 3 [rcore-os#3375](https://github.com/rcore-os/tgoskits/pull/3375) 已提交，均按堆叠顺序合并；
阶段 4 为 DRAFT，尚未提交。

## 仓库与分支

| 项 | 值 |
|---|---|
| 仓库 | `tgoskits` |
| 上游基线 | `rcore-os/tgoskits` `dev` |
| 阶段 1 | 分支 `feat/riscv32-qemu-bringup`；PR [#3318](https://github.com/rcore-os/tgoskits/pull/3318)，`OPEN` / `MERGEABLE` |
| 阶段 2 | 分支 `feat/esp32s31-arceos-bringup`；PR [#3368](https://github.com/rcore-os/tgoskits/pull/3368)，`OPEN` / `MERGEABLE` |
| 阶段 3 | 分支 `feat/starry-rv32-qemu`；PR [#3375](https://github.com/rcore-os/tgoskits/pull/3375)，`OPEN` / `MERGEABLE` |
| 阶段 4 | 分支 `feat/starry-rv32-board`；PR 文案 DRAFT，未提交 |

## 平台约定

### 启动链

```mermaid
flowchart LR
  ROM[ESP ROM] --> IDF[ESP-IDF 二级引导]
  IDF --> L[factory: s31-linux-loader @0x50000]
  L -->|固定 192 KiB| O[OpenSBI fw_jump @0x50F00000]
  L -->|Image + 清单校验| K[内核 @0x50000000]
  O -->|S-mode, a0=hartid, FDT 或内嵌 DTB| K
```

### Loader 载荷契约

| 项 | 值 |
|---|---|
| 内核分区 | `linux`，flash `0x210000`，大小 5 MiB |
| 清单 | 分区末 12 字节：`{magic 0x455A4953, image_size, crc32}`；CRC32 覆盖 `image_size` 字节，初值 0 |
| 大小约束 | `image_size <= 分区大小 - 12`；清单必须最后写入 |
| 拷贝地址 | `0x50000000` |
| 头 magic | `0x30 = "RISCV\0\0\0"`，`0x38 = 0x05435352` |
| 内存跨度 | `u64 @ 0x10`；要求 `image_size <= span` 且 `0x50000000 + span <= 0x50E80000` |
| OpenSBI | `FW_TEXT_START=0x50F00000`，`FW_JUMP_ADDR=0x50000000`，RV32/ilp32 |

### 硬件

| 项 | 值 |
|---|---|
| CPU | 2×RV32IMAFC @320 MHz；内核只使用 hart1；Sv32；单 hart |
| RAM | PSRAM `0x50000000`，16 MiB |
| SRAM | `0x2F000000`；DMA pool `0x2F040000`、trap SRAM `0x2F04E000` |
| Flash | 16 MiB，分区见下表 |
| UART | `0x2038A000`（ESP32-C6 代寄存器组），115200 8N1 |
| CLIC | `compatible = "riscv,clic"`，S 窗口 `0x10A01000`，每输入 4 B（IP/IE/ATTR/CTL） |
| 中断输入 | timer = 5，S 软件 = 1；无 `sie`/`sip` 依赖 |
| 定时器 | `time`/`timeh` 320 MHz；`set_timer` 经 SBI 64 位参数对 |
| SBI | OpenSBI 1.9 / SBI 3.0；DBCN console；TIME 扩展 |
| 例外委托 | `MEDELEG=0xb100`：U-ecall、取指/load/store page fault |
| 其他 | F 无 D、软浮点；无 Zicbom；`fence.i` 不失效 I-cache |

### Flash 分区（当前板级分区表）

当前板级分区表在厂商表基础上把 `linux` 扩展为 5 MiB，`rootfs` 与 `data` 随之后移；
厂商表 `linux` 为 4 MiB（阶段 2 分支沿用，清单偏移 `0x60F000`）。

| 分区 | 偏移 | 大小 |
|---|---|---|
| nvs | `0x9000` | 24 KiB |
| phy_init | `0xF000` | 4 KiB |
| opensbi | `0x10000` | 256 KiB（loader 只拷贝前 192 KiB） |
| factory（loader） | `0x50000` | 1792 KiB |
| linux（payload） | `0x210000` | 5 MiB |
| linux manifest | `0x70F000` | 分区末 4 KiB |
| rootfs | `0x710000` | 8 MiB |
| data | `0xF10000` | 960 KiB |

### 物理内存保留

| 区域 | 地址 | 大小 |
|---|---|---|
| pstore | `0x50E78000` | 32 KiB |
| fw-heap | `0x50E80000` | 256 KiB |
| guard | `0x50EFF000` | 4 KiB |
| OpenSBI | `0x50F00000` | 192 KiB |
| 内核可用上限 | `0x50E78000` | — |

`components/ax-config/src/boards/esp32s31.dts` 的 memory 节点覆盖 `0x50000000..0x50E78000`；
pstore、fw-heap、OpenSBI 不进入内核内存图。

项目全局数据（硬件常量、分区表、社区 Linux 发布包、工具版本）见
[global-data.md](global-data.md)。

## 验证环境与矩阵

环境：`qemu-system-riscv32` 11.1.4、`dtc`、Rust nightly（`-Z build-std`）、`espflash`（板测用）。
实板验证需要硬件与串口；本目录记录的验证命令均在当前工作区执行。

| 命令/检查 | 结果 |
|---|---|
| `cargo fmt --all -- --check` | 通过 |
| Cargo metadata、`scripts/test` 单测、`check_ci_routing.py` | 阶段 1/2：229 个 Python 单测通过；阶段 3：236 个通过 |
| `cargo xtask arceos test qemu --arch riscv32 -g rust` | 阶段 1：6/6（含 `atomic64`）；阶段 2/4：6/6 |
| `cargo xtask arceos test qemu --arch riscv64 -g rust` | 阶段 1：8/8 用例通过；阶段 4：6/6 |
| `cargo xtask arceos build --preset esp32s31` / `qemu-riscv32` / `qemu-riscv64` | 阶段 2 预设构建通过；阶段 4 Image 1,294,584 B |
| `cargo xtask starry test qemu --arch riscv32` | 阶段 3：3/3；阶段 4：4/4（含 `rv32-lowmem`） |
| `cargo xtask starry test qemu --arch riscv64 -c pid1` | 阶段 3/4：1/1 用例通过 |
| `axbuild` 宿主测试 | 阶段 1/2：600 tests passed |
| `cargo xtask clippy --package ax-atomic` | 阶段 1：4/4 checks passed |
| `cargo xtask test --since dev` | 阶段 4：62 packages 通过 |
| 阶段 4 定向 clippy | 13 packages / 281 checks 全部通过 |
| `cargo xtask starry build --preset esp32s31` | 通过（`target/esp32s31-starry/{Image,linux.size}`，Image 5,132,612 B，span `0x4e5144`） |
| `python3 scripts/esp32s31/board-test.py --rootfs out/rootfs.ext2` | 实板 PASS（banner、initramfs、ext2、init 标记、`echo`、tick 回绕、`uname`、稳定运行） |

实板已验证 ext2 rootfs 启动、CLIC timer、UART RX 输入与 32 位 tick 回绕后的运行稳定性
（uptime `9.31 s` → `22.21 s`，日志 `target/esp32s31-starry/board-test.log` 21,583 B）。
未验证项：flash rootfs、`data` 分区写入与 UBIFS、ext2 窗口失败时回退内置 initramfs root、
`board-test.py --partition-table` 首次分区表烧写分支。
