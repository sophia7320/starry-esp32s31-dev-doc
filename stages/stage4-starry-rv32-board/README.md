# 阶段 4：Starry RV32 ESP32-S31 板级适配

阶段 4 让阶段 3 的 Starry RV32 内核在 ESP32-S31 实板上完成启动并运行用户态 init。
实板已验证 ext2 rootfs 启动路径、板级自动化验证流程与 32 位 tick 回绕后的运行稳定性；
板级还包含 ESP-Hosted Wi-Fi（STA/SoftAP 配置路径）与 BLE（HCI `/dev/hci0` + BLE 外设）。

## 当前状态

| 项 | 状态 |
|---|---|
| Starry 板级预设构建 | 通过；产出 `target/esp32s31-starry/{Image,linux.size}`（基础镜像 5,132,612 B，span `0x4e5144`；带 Wi-Fi 5,189,956 B；带 BLE 5,153,092 B，span `0x4ea144`） |
| 板级镜像内嵌用户态 init | 已实现（静态 ELF32 init，cpio，构建期校验） |
| 实板 Starry 启动 | 通过：ext2 rootfs 执行 `/init` 后启动交互 BusyBox `/bin/sh` |
| 板级自动化验证 | `scripts/esp32s31/board-test.py` 通过：banner、init 标记、ext2 root、tick 回绕、`uname`、稳定运行 |
| 板级内存预算 | 内核启动后堆 9.16 MiB；`AX_TASK_THREAD_CAPACITY=256` |
| 板级低内存 QEMU 回归 | `rv32-lowmem` 通过（32 MiB 内存，8.71 MiB 堆） |
| 板级控制台 | `ttyS0` 回退；输出走 HAL/SBI，输入来自 UART0 RX 中断 |
| ext2 rootfs | 实板验证：flash 窗口只读挂载 ext2，`/init` 输出 `STARRY_RV32_BOARD_INIT_PASSED` 后 `exec /bin/sh`（`~ #`） |
| 控制台输入 | CLIC 输入 32（矩阵源 9）触发 UART RX 中断；单键回显约 0.13 s |
| flash rootfs | 未实现 |
| 运行稳定性 | 64 位 tick 域与 riscv32 离线内核根已修复；uptime 跨 13.42 s tick 回绕后 `uname` 与 shell 正常 |
| Wi-Fi（ESP-Hosted） | 驱动、WPA2-PSK/CCMP、SoftAP 配置与 `wifi_setup` 已实现；实板 Wi-Fi 连接/DHCP/UDP/TCP 未验证 |
| 蓝牙（HCI / BLE 外设） | `/dev/hci0`、BLE 外设与 legacy Just Works SMP 已实现；实板 HCI 自测与广播日志通过，手机配对/GATT 待验证 |

阶段 3 的内核已在 QEMU 上运行用户态 init；板级差异集中在中断、内存预算、用户态镜像来源与
flash 布局。

## 文件

| 文件 | 内容 |
|---|---|
| [scaffold.md](scaffold.md) | 板级预设、产物、地址布局与复用行为 |
| [board-image-state.md](board-image-state.md) | 板级镜像现状与 init 查找失败路径 |
| [required-changes.md](required-changes.md) | 板级实现与当前状态 |
| [wifi.md](wifi.md) | ESP-Hosted Wi-Fi 传输、WPA2、wext/`wifi_setup` 与限制 |
| [bluetooth.md](bluetooth.md) | ESP-Hosted HCI、`/dev/hci0`、BLE 外设/SMP 与手机验证清单 |
| [acceptance.md](acceptance.md) | 板级验收条件 |
