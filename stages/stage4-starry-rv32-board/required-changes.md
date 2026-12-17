# 板级实现与当前状态

## 1. 板级用户态镜像

目标：板级镜像自带 rootfs 与 `/init`，内核启动后能选中并执行。

当前实现：

1. 内置 initramfs（回退根）
   - `someboot` 通过 `SOMEBOOT_BUILTIN_INITRAMFS` 内嵌 `scripts/esp32s31/initramfs.cpio`，
     区间位于 KImage 保留区内并在 MMU 切换前发布到 `boot_payload`；
   - `somehal::host_initramfs::initialize` 接管后，Starry 挂载层读取归档；
   - cpio 中 `init` 为静态 ELF32，打印标记后保持阻塞。
2. ext2 rootfs（flash 窗口）
   - 从 ESP-Hosted 共享块定位 flash 窗口，映射 cache 窗口并校验 ext2 superblock；
   - 只读块设备交给 ext4 后端挂载为 root；校验失败回退内置 initramfs；
   - `scripts/esp32s31/make-ext2-rootfs.sh` 生成 `/init` 脚本，输出
     `STARRY_RV32_BOARD_INIT_PASSED` 后 `exec /bin/sh`；
   - rootfs 位于 `rootfs` 分区（`0x710000`），`data` 分区写入与 UBIFS 未实现。

用户 ELF 约束：RV32 未实现重定位；用户镜像为静态 ELF32（`ET_EXEC`，或由静态 musl
加载器执行的动态可执行文件）；板级 rootfs 中的 `/init` 为脚本，由内核 shebang 路径
交给 `/bin/sh`。

## 2. 内存预算

- 板级可用 RAM 约 14.5 MiB（`0x50000000..0x50E78000` 扣除内核镜像与保留区），
  启动后可用堆 9.16 MiB（`0xB0550000`，`0x928000`）；
- `DEFAULT_THREAD_CAPACITY = 4096`；板级预设设置 `AX_TASK_THREAD_CAPACITY=256`，
  通过 `axruntime` 构建期常量传给 `TaskSystemConfig::with_thread_capacity`；
- `rv32-lowmem` QEMU 用例与实板 `board-test.py` 覆盖该内存预算；
- rv32 内核栈 128 KiB、用户栈 8 MiB 都是上限值，实际使用按需分配。

## 3. 中断与控制台

- 维持阶段 2 约束：SBI DBCN 控制台、CLIC timer（5）；软件自 IPI 使用外部输入 16
  （本地输入 1 在该版本不仲裁）；
- CLIC 外部输入路由已实现：矩阵源 9 → 输入 32（UART0 RX，S-mode level），
  矩阵源 67 → 输入 35（ESP-Hosted SHM 门铃，S-mode level）；
  UART runtime 驱动仍未注册，FDT `interrupts` 属性未接入通用 IRQ 路由；
- 控制台输出保持 HAL/SBI，避免 UART0 TX 与 hart0 冲突；输入走独立 RX 中断路径；
- 时钟域为 64 位；riscv32 离线内核根已记录并恢复；
- 可执行页与 ELF 加载后通过厂商 SBI 调用（`0x09000612, a6=4`）同步 I-cache。

## 4. Flash rootfs

- rootfs 读取：ESP-Hosted flash 窗口 + 只读 ext2（已实现）；
- `data`（UBIFS）与写/擦除仍需 hart0 flash 邮箱，MTD 层未实现；
- 首版板级启动不写 `rootfs`/`data` 分区。

## 5. 打包与烧写

- 按 `global-data.md` 的契约生成 Image 与清单：内核 `0x210000`，清单 `0x70F000`（最后写）；
- `linux` 分区 5 MiB（`scripts/esp32s31/partition-table.csv`），镜像必须满足大小与 span 约束；
- 预设已启用 `AXBUILD_POST_BUILD=scripts/esp32s31/pack.py`：构建后自动生成 `Image` 与 `linux.size`；
- 烧写使用 `espflash`（参数见 `global-data.md`）；
- 自动化板测入口 `scripts/esp32s31/board-test.py` 完成烧写、复位、串口抓取与验收检查。

## 6. Wi-Fi

- `drivers/net/esp32s31-hosted` 实现 ESP-Hosted SHM 传输、STA 扫描/认证/关联与
  WPA2-PSK/CCMP 四次握手；`drivers/net/wifi-wpa2` 提供共享 PMK 派生与握手算法；
- `drivers/ax-driver` 的 `esp32s31-wifi` feature 与 FDT 探测注册 `wlan0` 和
  `wifi_control`；Starry 板级预设在 Wi-Fi 构建启用该 feature；
- Starry wext ioctl 以 stage→commit 切换 STA/Software AP；ax-net 在 STA 成功后启用
  DHCP client，SoftAP 使用 `192.168.50.1/24` 与 DHCP server；
- `scripts/esp32s31/build-wifi-rootfs.sh` 生成包含 `/bin/wifi_setup` 的 rootfs overlay；
- WPA3-SAE 未启用；实板连接、DHCP、UDP/TCP 未验证；详见 [wifi.md](wifi.md)。

## 7. 蓝牙（HCI / BLE）

- `drivers/ax-driver/src/esp_hosted/{shm,hci}.rs` 提供 SHM 与 HCI H4 辅助；
  `os/StarryOS/kernel/src/pseudofs/dev/hci.rs` 的单 kernel worker 持有 SHM ring 与
  CLIC 输入 35 handler，执行 HCI 自测后导出 `/dev/hci0`；
- `scripts/esp32s31/build-ble-rootfs.sh` 生成包含静态 `ble-peripheral`（同时作为 `/init`）
  的 rootfs；BLE 外设提供 `0x1800`/`0x1801`/`0x180A`/`0xA000` 服务与 `0xA001`
  Read/Write/Notify 特征，并实现 legacy Just Works SMP；
- 实板已验证 HCI 自测、`/dev/hci0 ready` 与 `BLE_ADVERTISING_STARTED`；手机配对/GATT
  读写待验证；限制见 [bluetooth.md](bluetooth.md)。
