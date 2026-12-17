# 板级镜像现状

## 1. 启动路径

1. loader 校验 `Image` 与清单后把镜像拷贝到 `0x50000000`；
2. someboot 使用内嵌 DTB，初始化 SBI console，标记 CLIC-only，开启 MMU；
3. Starry 内核初始化虚拟内存、设备与中断、调度器；
4. `entry::init_candidates` 安装诊断、trap handler、cgroup、tracepoint；
5. 挂载 pseudofs（ramfs、proc、sysfs、debugfs、devtmpfs、mqueue 等）；
6. 启动 epoll worker、alarm task、ESP32-S31 HCI worker、reclaimer、usbfs pump；
7. 初始化 `ax-net` 与 `lo`；
8. 按顺序查找 init 候选。

## 2. init 查找

```text
/init, /sbin/init, /etc/init, /bin/init, /bin/sh
```

每个候选：解析路径 → 构建用户地址空间 → `load_user_app`；失败继续下一个。

## 3. 板级 initramfs

板级预设通过 `SOMEBOOT_BUILTIN_INITRAMFS` 内嵌 `scripts/esp32s31/initramfs.cpio`：

- `someboot/build.rs` 把 cpio 编入镜像，生成 `OUT_DIR/builtin_initramfs.rs`；
- riscv32 入口在固件未提供 initrd 时调用 `boot_payload::publish`，区间位于 KImage 保留区内；
- `somehal::host_initramfs` 接管后，内核从 cpio 挂载根并查找 `/init`；
- cpio 中的 `init` 为静态 ELF32，打印标记后保持阻塞。

构建产物已验证：镜像含 cpio、大小 5,132,612 B（span `0x4e5144`）、满足 5 MiB `linux`
分区与 loader 约束；cpio 的 name/data 补零由构建期校验强制。实板运行已验证到
`host initramfs unpacked: UnpackReport { archives: 1, entries: 1 }` 与
`host root selected: Memory`，`/init` 查找随即开始。此外，`fit_its = None`。

## 4. 内存预算与线程容量

板级 PSRAM 16 MiB，内核启动后可用于堆的空间为 9.16 MiB（`0xB0550000`，`0x928000`）。
默认调度器为 4096 个线程预留每线程调度存储，启动末期会耗尽该堆：

- 实板表现：`ax_net` 启动 `net-protocol` 执行器时线程资源分配失败，
  `RuntimeFailure(4)`；`RuntimeStatus::NoMemory = 4`。
- QEMU 复现：`rv32-lowmem` 用例固定 32 MiB 内存，启动后堆 8.71 MiB，复现 `NoMemory`。
- 修复：板级预设设置 `AX_TASK_THREAD_CAPACITY=256`，由 `TaskSystemConfig` 按值覆盖容量；
  默认（未设置）仍为 4096。

`rv32-lowmem` 作为该内存预算的回归用例保留在 `test-suit/starryos/qemu/rv32-lowmem/`。

## 5. UART0 与控制台 tty

板级 DTB 增加 `serial@2038a000`（`esp,esp32s3-uart`，XTAL 40 MHz，115200）：

- `some-serial` 实现该 UART 的寄存器语义：1/16 分数分频、`_SYNC` 影子寄存器与
  `REG_UPDATE`、FIFO 阈值、RX/TX 中断位；
- 板级 UART runtime 驱动未注册：UART0 TX 与 hart0 冲突，runtime 路径暂不接入；
- 接收使用 `ax-driver` 的 FIFO 轮询接口：首次访问时配置 8N1、RX FIFO 阈值 1，
  并使能 RX 采样时钟，分频沿用 loader；
- CLIC 外部输入已接通：ESP32-S31 interrupt matrix 源 9 路由到 CLIC 输入 32
  （S-mode level）；中断处理只屏蔽 UART RX 中断并唤醒 tty 输入工作线程，
  工作线程排空 FIFO 后重新使能中断；
- interrupt matrix 源 67 路由到 CLIC 输入 35（S-mode level）作为 ESP-Hosted 门铃，
  由 Wi-Fi 与 HCI 共用，详见 [wifi.md](wifi.md) 与 [bluetooth.md](bluetooth.md)；
- 软件自 IPI 使用无矩阵源的外部输入 16（S-mode edge），因为本地输入 1
  接受 IP 写入但在该版本上不参与仲裁；
- CLIC 窗口在 `init_boot_irq_cpu` 中通过 `init_clic` 发布，pending 位清除
  和外部输入使能均通过该窗口完成。

## 6. ext2 rootfs（flash 窗口）

板级 DTB 增加 `espressif,esp32s31-flash` 节点。`ax-driver` 在 FDT 探测时：

- 读取共享块 `0x2f050000` 的 `ESHM` magic、窗口地址（`+0x314`）与大小（`+0x300`）；
- 映射 flash cache 窗口，校验偏移 `0x438` 处的 ext2 superblock magic；
- 通过 `ax_block` 只读块设备直接交给 ext4 后端挂载（不经 RDIF IRQ 运行时）；
- `/chosen/bootargs = "ro"` 使 root 只读挂载；
- 任一校验失败返回 `NotMatch`，保留内置 initramfs root。

rootfs 镜像由 `scripts/esp32s31/` 的两个脚本生成：

```bash
./scripts/esp32s31/extract-userland.sh <squashfs-or-flash> [offset] out/userland
./scripts/esp32s31/make-ext2-rootfs.sh out/userland out/rootfs.ext2 0x200000
espflash write-bin -c esp32s31 -p PORT -B 921600 0x710000 out/rootfs.ext2
```

`make-ext2-rootfs.sh` 在镜像中生成 `/init` 脚本：导出 `HOME`、`PATH` 与
`PS1='~ # '`，输出 `STARRY_RV32_BOARD_INIT_PASSED`，然后 `exec /bin/sh`。
`EXTRA` 目录参数可追加或覆盖镜像文件。

实板验证：内核只读挂载 ext2 rootfs，执行 `/init` 后进入动态 BusyBox `/bin/sh`
（提示符 `~ #`）；`uname -a` 输出 `Linux starry 10.0.0 10.0.0 riscv32 GNU/Linux`。
自动化入口 `scripts/esp32s31/board-test.py` 完成烧写、复位、串口抓取与验收检查，实板运行通过。
为容纳 ext2 与动态加载器：

- rv32 内核栈降为 128 KiB；板级线程容量 256；
- 可执行页与 ELF 加载后调用厂商 SBI I-cache 同步（`0x09000612, a6=4`）；
- ESP32 UART runtime 保持关闭：UART0 TX 与 hart0 共享会卡死 FIFO，控制台输出保持
  HAL/SBI；输入走独立的 RX 中断路径；
- 系统时钟域统一为 64 位：`someboot::systimer_tick` 与转换接口返回/接收 `u64`，
  避免 riscv32 的 32 位截断在 13.4 s 处冻结时钟事件调度；
- riscv32 记录并在离线时恢复内核页表根（与 x86_64/riscv64 一致），
  避免地址空间惰性回收写回零根。

限制：只读；写/擦除仍需要 ESP-Hosted flash 邮箱；`/tmp` 依赖 tmpfs。

## 7. 控制台 tty

板级只有固件控制台（SBI DBCN），没有 runtime serial 设备；`serial` 注册表为空时，
`/dev/console` 没有可绑定的 tty，`entry::add_stdio` 会以 `Vfs(NoSuchDevice)` panic。

Starry 的回退路径：注册表为空时创建 `ttyS0`，写路径使用 `ax_runtime::console` 的
HAL 输出，输入源由 CLIC 输入 32 的 UART RX 中断驱动：

- 硬中断处理屏蔽 UART RX 中断并通知固定 worker；worker 唤醒 tty 的 poll 源，
  tty 读线程排空 FIFO 后重新使能 RX 中断；
- 接收器首次使用时配置 8N1、RX FIFO 阈值 1，并使能 RX 采样时钟，分频沿用 loader；
- 行规程只在读操作释放满环形缓冲空间时才唤醒输入泵；
- 效果：交互 shell 可回显并执行命令（`uname -a` 等）；实测单键回显约 0.13 s，
  `echo` 内置命令往返约 0.4 s；
- 限制：BusyBox 无 job control（`can't access tty`），其行编辑器每字符发起多个系统
  调用，整行输入仍非“零延迟”；外部命令启动/退出耗时秒级（`cat /proc/uptime` 约 7 s，
  `uname -a` 约 13 s）；
- 存在 runtime serial 的平台路径不变。
