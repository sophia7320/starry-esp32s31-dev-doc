# 验收

## 1. 通过条件

1. 串口出现 Starry 内核 banner 与初始化日志；
2. CLIC timer 中断持续工作；
3. 用户态 init 执行并输出约定标记；
4. 系统保持运行，不出现 init 查找 panic。

## 2. 失败签名

| 现象 | 原因方向 |
|---|---|
| 无 banner | Image 头/清单、DSB 或 someboot 入口 |
| `Unknown trap` | `scause` 未按 CLIC 低 12 位解码 |
| 重复 `unsupported RISC-V interrupt cause` | 中断分类未屏蔽 level 位 |
| banner 前停止 | 内置 DTB 未嵌入或 DTB 路径错误 |
| banner 后反复重入 | CLIC pending 未清除（窗口/偏移错误） |
| `No working init found` | 板级未提供 initramfs/rootfs |
| 启动期内存分配失败 | 线程容量或镜像体积超出 RAM 预算 |
| `[wifi]` probe failed 或未注册 `wlan0` | ESP-Hosted SHM magic/version、boot TLV、DTS `wifi@2f050000` 或 CLIC 输入 35 |
| `/dev/hci0` 缺失或 HCI Reset/Local Version 超时 | SHM 门铃/中断 35、ESP-Hosted 固件或 HCI worker |

## 3. 环境

- 实板验证需要硬件、`espflash` 与串口（115200 8N1）；
- 下载/写入地址、工具版本与镜像数据见 `global-data.md`；
- 自动化板测入口为 `scripts/esp32s31/board-test.py`；CI 覆盖构建与 QEMU 回归。

## 4. 自动化板测

完整流程（首次从厂商分区布局切换时烧写分区表）：

```bash
cargo xtask starry build --preset esp32s31
./scripts/esp32s31/extract-userland.sh <squashfs-or-flash> [offset] out/userland
./scripts/esp32s31/make-ext2-rootfs.sh out/userland out/rootfs.ext2 0x200000
python3 scripts/esp32s31/board-test.py \
    --partition-table scripts/esp32s31/partition-table.bin \
    --rootfs out/rootfs.ext2
```

也可先单独写入分区表：

```bash
espflash write-bin -c esp32s31 -p /dev/ttyUSB0 -B 921600 0x8000 \
    scripts/esp32s31/partition-table.bin
```

分区表已写入后的常用烧写命令：

```bash
python3 scripts/esp32s31/board-test.py --rootfs out/rootfs.ext2
```

脚本在任何烧写前校验串口可打开、波特率可解析、`espflash` 可执行、日志路径可写，
并校验 `Image` 的 RISC-V 头 magic/span/5 MiB 载荷上限与 `linux.size` 恰好 4096 字节及
magic/大小/CRC32。复位实板后校验 StarryOS RV32 banner、内核初始化日志、内置 initramfs、
ext2 只读根挂载、用户态 init 标记 `STARRY_RV32_BOARD_INIT_PASSED`，再通过串口 shell
执行 `echo`，循环采样 `cat /proc/uptime` 直到跨过 `13.42 s` 32 位 tick 回绕
（显式断言首采样 `< 13.42 s`、末采样 `> 13.42 s`，带超时），再执行 `uname -a` 与稳定标记；
日志中的 panic、未知 trap、未路由 CLIC 输入、init 查找失败与 `RuntimeFailure(4)` 判定失败。
完整串口日志写入 `target/esp32s31-starry/board-test.log`。

实板运行结果（`/dev/ttyUSB0`，115200 8N1）：

```text
boot: banner, initramfs, ext2 root, init marker OK
shell: builtin echo OK
timer: first uptime 9.31s
timer: uptime sample 22.21s
timer: uptime crossed the 13.42s tick wrap in 1 resample(s): 9.31s -> 22.21s
userspace: dynamic BusyBox uname OK after tick wrap
stability: shell responsive after userspace command
PASS: board validation log saved to target/esp32s31-starry/board-test.log
```

串口日志 `target/esp32s31-starry/board-test.log` 大小 21,583 B。
其中 `uname -a` 输出 `Linux starry 10.0.0 10.0.0 riscv32 GNU/Linux`，
`/proc/uptime` 跨 32 位 tick 回绕后继续递增；子进程退出后 shell 继续响应。

### 未实板验证项

- ext2 flash 窗口缺失或校验失败时回退内置 initramfs root 的分支已实现，但本次实板验证
  走的是有效 ext2 rootfs，未触发该回退；
- `board-test.py --partition-table` 烧写分区表分支未在本次实板验证中使用，本次沿用板上
  已写入的分区表；
- Wi-Fi 实板连接、DHCP、UDP/TCP 未验证（见 [wifi.md](wifi.md)）；
- BLE 手机侧配对/GATT 读写未验证，实板已验证 HCI 自测与广播日志（见 [bluetooth.md](bluetooth.md)）；
  `board-test.py` 的交互 shell 验收不适用于 BLE 测试 rootfs。
