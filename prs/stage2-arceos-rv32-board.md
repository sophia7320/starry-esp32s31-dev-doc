# feat(esp32s31): bring up ArceOS on the ESP32-S31 board

- PR：https://github.com/rcore-os/tgoskits/pull/3368
- 目标分支：`dev`
- 来源分支：`feat/esp32s31-arceos-bringup`
- 状态：`OPEN`、`MERGEABLE`
- 权威来源：GitHub PR 描述（本文件与其同步）

---

> 基于 #3318（`feat/riscv32-qemu-bringup`）。合并顺序：先 #3318，再本 PR；#3318 合并后本 PR 的 diff 只包含阶段二改动。


## 背景

阶段 1 提供了板无关的 RV32 支持，并在 QEMU `virt` 上通过测试。ESP32-S31 板级需要：

- 板级身份与最小 DTB（单 hart、320 MHz、PSRAM 范围、CLIC 节点）；
- 固件不传 DTB 时的内置 DTB；
- 仅 CLIC 的中断路径（无 `sie/sip` 依赖、trap 向量 64 字节对齐、pending 由 CLIC ack）；
- SBI 控制台与 SBI timer；
- 按厂商 loader 契约生成的 Image 与清单。

## 方案

### 板级身份与预设

- `ax-config` 增加 `esp32s31` board 与 `esp32s31.dts/.dtb`。
- ArceOS 预设 `esp32s31`：`paddr = 0x50000000`、内置 DTB，恒等映射（非 uspace）。
- 板级恒等映射由 someboot 的非 uspace 分支给出：`vaddr = paddr`、`page_offset = 0`。

### 内置 DTB

- `someboot/build.rs` 读取 `SOMEBOOT_BUILTIN_DTB`，生成 `OUT_DIR/builtin_dtb.rs`。
- `select_boot_fdt`：`a1 != 0` 用固件 FDT，否则用内嵌 DTB 并按
  `VM_LOAD_ADDRESS`/`KERNEL_LOAD_ADDRESS` 换算物理地址。
- `fdt_compatible_reg` 提供启用节点的 `reg` 区间查询，供 CLIC 定位窗口。

### CLIC

- axcpu：`mark_clic_only`、`init_clic`（`stvec` mode 3、64 字节对齐）、
  `clic_ack`（pending 字节写 0）、输入 IE 影子状态。
- riscv32 陷阱解码 `scause & 0x0fff`，中断在 typed cause 转换前分发，`sret` 前清 `scause`。
- someboot 入口按 FDT compatible 标记 CLIC-only。
- somehal：CLIC 窗口 ioremap + `init_clic`；`begin_irq` 先 ack timer/软件输入，
  其他输入 ack 后忽略并告警；CLIC 激活时不写 `sie`、不清 SSIP。

### 控制台与定时器

- 无 UART0 驱动；控制台经 OpenSBI DBCN。
- `time`/`timeh` 组合读取 64 位计数；`set_timer` 经 SBI TIME 扩展。

### 镜像契约

- Image 头由 someboot 入口提供（`0x30` magic、`0x38` magic2、`0x10` 内存跨度）。
- 清单：`{magic 0x455A4953, image_size, crc32}`，位于 `linux` 分区末 12 字节。
- 烧写：内核 `0x210000`，清单 `0x60F000`（最后写入）。

## 验证

当前分支实际执行并通过的检查：

```bash
cargo fmt --all -- --check
cargo xtask arceos test qemu --arch riscv32 -g rust
cargo xtask arceos build --preset esp32s31
cargo xtask arceos build --preset qemu-riscv32
cargo xtask arceos build --preset qemu-riscv64
```

- ArceOS RV32 QEMU batch：`6/6 case(s) passed`；
- `esp32s31`、`qemu-riscv32`、`qemu-riscv64` 预设构建通过；
- `axbuild` 宿主测试 `600 tests passed`；
- 格式检查、Cargo metadata、`scripts/test` 单测与 `check_ci_routing.py` 通过（阶段 1/2
  共 229 个 Python 单测）。

预设构建产出 ELF32（入口 `0x50000000`）与打包后的 `Image`、`linux.size`；未显式配置
单 hart（如 `--smp 2`）时在配置校验阶段被拒绝。

实板启动需要 `espflash` 与串口，观察：SBI 早期日志、PSRAM 映射、`Enabling MMU`、
ArceOS banner、`Hello, world!`，无 `Unknown trap`。

## 范围与限制

- 无 UART0 驱动与 UART 中断路由。
- CLIC 只路由 timer（5）与软件中断（1）。
- `flush_icache_all` 仅为 `fence.i`，未实现 vendor I-cache 维护。
- 单 hart；SMP 不支持。RISC-V32 配置必须显式设置 `max_cpu_num = 1`，未设置或大于 1 均在配置校验阶段被拒绝（`--smp 2` 构建以 exit 1 退出）。


## 构建后打包

- `axbuild` 支持预设驱动的构建后钩子：预设环境 `AXBUILD_POST_BUILD` 指向 `scripts/esp32s31/pack.py`。
- `cargo xtask arceos build --preset esp32s31` 构建后自动生成 `target/esp32s31-arceos/Image` 与 `linux.size`：
  - 校验 RISC-V Image 头（`0x30`/`0x38`）与内存跨度；
  - 校验镜像不超过 `linux` 分区载荷；
  - 清单为 4096 字节，末 12 字节写 `{magic 0x455A4953, image_size, crc32}`；
- 写入顺序：内核 `0x210000`，清单 `0x60F000`（最后写入）。

