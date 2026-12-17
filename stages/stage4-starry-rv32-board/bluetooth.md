# 蓝牙（ESP-Hosted HCI / BLE 外设）

板级蓝牙路径通过 ESP-Hosted 共享内存传输与 HCI 协议向用户态暴露 `/dev/hci0`；
用户态提供静态 RV32 的 BLE 外设应用，支持 legacy Just Works SMP 配对与一个自定义
GATT 读写/通知特征。经典蓝牙未实现。

## 1. 当前状态

| 项 | 状态 |
|---|---|
| ESP-Hosted HCI 传输与内核 worker | 已实现：单 worker 持有 SHM ring 与 CLIC 输入 35 handler，启动执行 HCI 自测 |
| `/dev/hci0` | 已实现：H4 字节流字符设备（主/次设备号 `10/224`），可 poll，流模式 |
| HCI 自测 | 已实现：Reset、Read Local Version、Read BD_ADDR、LE Read Buffer Size |
| BLE 外设应用 | 已实现：名 `StarryS31`，connectable advertising（ADV_IND）与 GATT 数据库 |
| SMP | 已实现 legacy Just Works 响应端（Pairing Request/Response、Confirm/Random、LTK reply/keys） |
| 实板启动与广播 | 已验证：HCI 自测、`/dev/hci0 ready`、`BLE_ADVERTISING_STARTED` 日志 |
| 手机侧配对与 GATT 读写 | 待验证（未收到实测确认） |

## 2. 硬件、DTS 与中断

- ESP-Hosted SHM 基址 `0x2f050000`，总大小 `0xd000`；doorbell 基址 `0x20586014`，
  长度 8 字节：`+0` 为 `FROM_CPU_1`（通知固件），`+4` 为 `FROM_CPU_2`（通知主机）；
- `platforms/somehal/src/arch/riscv/clic.rs` 将 interrupt matrix 源 67 路由到 CLIC 输入 35，
  配置为 S-mode 电平输入；USB/门铃来自 hart 0，板级运行在 hart 1；
- HCI worker 通过 `request_irq(CPU_LOCAL_IRQ_DOMAIN, HwIrq(35))` 注册门铃中断，中断处理
  清除 `FROM_CPU_2` 并记录中断计数；worker 循环每 1 ms 处理队列并每 30 s 打印统计。

## 3. 内核实现

### 3.1 传输与协议辅助

| 路径 | 职责 |
|---|---|
| `drivers/ax-driver/src/esp_hosted/shm.rs` | SHM 传输：`SHM_BASE=0x2f050000`、`SHM_SIZE=0xd000`、`DOORBELL_BASE=0x20586014`；双字节环（to_fw 数据 `0x1000`/16 KiB，to_host 数据 `0x5000`/32 KiB）、4 字节长度+4 字节对齐记录、magic `ESHM`/版本 2、boot TLV 解析与 checksum capability（bit 7） |
| `drivers/ax-driver/src/esp_hosted/hci.rs` | H4 包编解码与 HCI 命令/事件辅助：`0x01` Command、`0x02` ACL、`0x04` Event；`Reset`（`0x0c03`）、Read Local Version（`0x1001`）、Read BD_ADDR（`0x1009`）、LE Read Buffer Size（`0x2002`） |
| `os/StarryOS/kernel/src/pseudofs/dev/hci.rs` | `esp32s31-hci` 内核 worker 与 `/dev/hci0` 字符设备 |
| `os/StarryOS/kernel/src/pseudofs/dev/mod.rs`、`entry.rs` | 在 riscv32 上注册 `/dev/hci0` 并启动 HCI worker |

### 3.2 `/dev/hci0` 与 worker

- worker 启动流程：
  1. 映射 SHM 与 doorbell；等待固件发布 magic/version（最多约 1 s，每 5 ms 轮询）；
  2. 注册 CLIC 输入 35 门铃中断；
  3. 读取 boot 事件（等待 500 ms，必要时置 `REQ_READY_REPLAY` 请求重放）；解析内部 boot
     TLV，按 checksum capability 设置传输；缺少必需 TLV 或 BT capability 时输出告警；
  4. 执行 HCI 自测：`Reset`、`Read Local Version`、`Read BD_ADDR`、`LE Read Buffer Size`；
  5. 设备就绪，打印 `ESP32-S31 HCI /dev/hci0 ready (checksum=...)`。
- 设备行为：
  - 写支持 H4 包类型 `0x01`（Command）与 `0x02`（ACL），按 `packet_len` 切分完整包后入 TX
    队列；队列满返回 `WouldBlock`，非法包返回 `InvalidInput`；
  - 读返回一个完整 H4 包（含 H4 类型字节）；RX 为空返回 `WouldBlock`；
  - TX 队列容量 64 包、RX 队列容量 256 包；支持 `IN`/`OUT` poll 唤醒；
  - worker 将 TX 包封装为 `IF_HCI` 帧写入 SHM，并把 `IF_HCI` 接收帧解出 H4 载荷写入 RX 队列；
    `IF_INTERNAL` boot 事件在 worker 内处理，不暴露给用户态；
  - `NodeFlags::NON_CACHEABLE | NodeFlags::STREAM`，主/次设备号 `10/224`；仅在 FDT 根节点
    compatible 包含 `espressif,esp32s31` 时创建。

## 4. 用户态 BLE 外设

### 4.1 GATT 数据库

`scripts/esp32s31/ble_peripheral.c` 实现 freestanding RV32 程序，`/dev/hci0` 打开成功后
打印 `BLE_HCI_DEVICE_OPENED`，初始化 LE 广播与 GATT；广播名 `StarryS31`，广播数据包含
flags、自定义服务 UUID `0xA000` 与完整设备名。GATT 数据库：

| 服务/特征 | UUID | 句柄 | 属性与值 |
|---|---|---|---|
| Generic Access 服务 | `0x1800` | `0x0001`–`0x0005` | Device Name 句柄 `0x0003` 值为 `StarryS31`；Appearance 句柄 `0x0005` 值为 0 |
| Generic Attribute 服务 | `0x1801` | `0x0006`–`0x0009` | Service Changed 句柄 `0x0008`；CCCD 句柄 `0x0009` |
| Device Information 服务 | `0x180A` | `0x000A`–`0x000E` | Manufacturer 句柄 `0x000C` 值为 `Starry`；Model Number 句柄 `0x000E` 值为 `ESP32-S31` |
| 自定义服务 | `0xA000` | `0x000F`–`0x0012` | 特征 `0xA001`：声明句柄 `0x0010`，值句柄 `0x0011`，属性 `0x1a`（Read/Write/Notify），初始值 `StarryS31 BLE`（14 B）；CCCD 句柄 `0x0012` |

- 支持 Exchange MTU（默认 23，服务端上限 128）、Find Information、Read/Read Blob、
  Write Request/Command、Prepare Write/Execute Write、Read By Type、Notify；
- 写 `0x0011` 更新特征值并记录 `BLE_ATT_WRITE handle=0x0011 ...`；CCCD `0x0012` 置
  notify 位后，写特征会发送 Handle Value Notification；使能日志为 `BLE_NOTIFY enabled=1`；
- ATT 写入只读值返回 `Write Not Permitted`；Prepare Write 缓冲在 Execute Write 时提交。

### 4.2 legacy Just Works SMP

`ble_peripheral.c` 中的 SMP 响应端使用 legacy pairing：

- 收到 Pairing Request 后以 `IO = NoInputNoOutput (0x03)`、`OOB = 0`、`Auth = Just Works + legacy bonding`（按对端 bonding 位）、最大密钥 16 字节应答；满足 7..=16 字节密钥长度约束；
- Confirm/Random 使用 `c1`（AES-128）与 `s1` 计算 STK，实现 `smp_e`/`smp_c1`/`smp_s1`；
- 加密开始后处理 `LE LTK Request`：配对阶段用 STK 回复（`source=stk`），之后匹配 RAM 中
  LTK/EDIV/RAND 时回复（`source=bond`），否则发送 negative reply；
- 若对端请求 EncKey 分发，发送 `Encryption Information`（LTK）与 `Master Identification`
  （EDIV/RAND），日志 `BLE_SMP_KEYS_SENT`；收到对端密钥 PDU 仅记录日志，不持久化；
- 日志事件包括 `BLE_SMP_PAIRING_REQ`、`BLE_SMP_PAIRING_RSP`、`BLE_SMP_CONFIRM_SENT`、
  `BLE_SMP_RANDOM_SENT`、`BLE_ENCRYPTED`、`BLE_PAIRED`、`BLE_SMP_KEYS_SENT`、
  `BLE_SMP_LTK_REPLY`、`BLE_SMP_FAILED`。

限制：

- 无 LE Secure Connections、MITM/Passkey/OOB 能力；仅 legacy Just Works；
- LTK/EDIV/RAND 只保存在 RAM，复位或进程重启后丢失；无持久化绑定存储；
- 无 BlueZ、`AF_BLUETOOTH`、完整 GAP/GATT 协议栈；ATT 数据库为最小静态实现；
- 无经典蓝牙（BR/EDR）支持。

### 4.3 构建与 rootfs 集成

- `scripts/esp32s31/ble_linker.ld` 为静态 RV32 程序提供链接脚本（含可写数据段）；
- `scripts/esp32s31/build-ble-rootfs.sh <userland-dir> <work-dir> [output-rootfs]` 使用
  clang 编译 `ble_peripheral.c` 到 overlay 的 `bin/ble-peripheral`，并将同一个静态 ELF
  安装为 overlay 的 `init`，再通过 `make-ext2-rootfs.sh` 的 `EXTRA` 参数生成 rootfs；
- 该 BLE 测试 rootfs 启动后直接运行外设应用进入广告循环，不启动 `/bin/sh`，因此不适用
  `board-test.py` 的交互 shell 验收；
- `scripts/esp32s31/ble_peripheral_host_test.c` 提供纯 ATT/GATT 与 SMP 算法主机测试，
  覆盖服务发现、读写/通知、Prepare Write、MTU 及 AES-128 FIPS-197、`c1`、`s1` 测试向量。

## 5. 验证与限制

已执行验证：

```text
cargo fmt --all -- --check                                      # 通过
scripts/esp32s31/ble_peripheral_host_test.c 主机 ATT/SMP 向量    # 通过
cargo test -p ax-driver --features host-test esp_hosted         # 12 passed
ax-driver 主机 clippy                                           # 通过
RV32 starry-kernel clippy                                       # 通过
cargo xtask starry build --preset esp32s31                      # 通过；Image 5,153,092 B，span 0x4ea144
```

实板启动验证（日志 `target/esp32s31-starry/ble-smp-board.log`）：串口输出

```text
ESP32-S31 HCI worker started
ESP32-S31 HCI doorbell IRQ 35 enabled
ESP32-S31 HCI Reset complete
ESP32-S31 HCI local version: hci=0xe lmp=0xe manufacturer=0x02e5
ESP32-S31 HCI BD_ADDR=1c:29:04:d1:ff:79
ESP32-S31 HCI LE buffers: mtu=517 packets=8
ESP32-S31 HCI /dev/hci0 ready (checksum=false)
STARRY_RV32_BOARD_INIT_PASSED
BLE_HCI_DEVICE_OPENED
BLE_ADVERTISING_STARTED name=StarryS31 service=0xa000 char=0xa001 notify_cccd=0x0012
```

实板已烧写带 SMP 的 rootfs 并保持广播；**手机侧配对与 GATT 读写尚未收到实测确认，列为
待验证项**。

### 5.1 手机侧验证步骤（待执行）

在实板运行 BLE rootfs 并保持串口日志捕获的情况下，使用 Android 手机（目标设备
`Redmi K70`）与 nRF Connect 执行：

1. 复位实板，确认串口出现 `ESP32-S31 HCI /dev/hci0 ready` 与
   `BLE_ADVERTISING_STARTED name=StarryS31 service=0xa000 char=0xa001 notify_cccd=0x0012`；
2. 手机开启蓝牙，打开 nRF Connect 扫描，按名称 `StarryS31` 或服务 `0xA000` 找到设备；
3. 连接设备，检查 GATT 服务发现结果包含 `0x1800`、`0x1801`、`0x180A`、`0xA000`；
4. 读取 Device Name（`0x2A00`）为 `StarryS31`、Manufacturer Name（`0x2A29`）为 `Starry`、
   Model Number（`0x2A24`）为 `ESP32-S31`；
5. 读取特征 `0xA001`（句柄 `0x0011`），预期 ASCII 值 `StarryS31 BLE`；
6. 在 nRF Connect 中发起配对/绑定（Android 系统蓝牙配对页或无 PIN 的 Just Works 流程），
   预期串口出现 `BLE_SMP_PAIRING_REQ`、`BLE_SMP_PAIRING_RSP`、`BLE_SMP_CONFIRM_SENT`、
   `BLE_SMP_RANDOM_SENT`、`BLE_ENCRYPTED`、`BLE_SMP_KEYS_SENT`、`BLE_PAIRED`；记录
   手机是否提示配对成功及是否有错误；
7. 打开 `0xA001` 的 Notify（写 CCCD `0x0012` 为 `0x0001`），预期串口出现
   `BLE_NOTIFY enabled=1`；
8. 向 `0xA001` 写入测试字符串（如 `HELLO`），预期读取值变为 `HELLO`、客户端收到
   Notification，且串口出现 `BLE_ATT_WRITE handle=0x0011 len=... data=...`；
9. 断开并重连：记录是否直接恢复加密（`BLE_SMP_LTK_REPLY source=bond`）或需要重新配对；
10. 将串口日志与 nRF Connect 界面结果记录到验证记录；若失败，记录 `BLE_SMP_FAILED` 的
    `reason`、配对请求字段或连接失败状态。当前手机侧配对/GATT 读写状态均为待验证。

### 5.2 未完成与限制

- 手机侧（含 `Redmi K70`）配对、GATT 读写与通知尚未实测确认；
- 无 LE Secure Connections、MITM/Passkey/OOB、持久化绑定、BlueZ/`AF_BLUETOOTH`、完整
  GAP/GATT 与经典蓝牙；
- Wi-Fi 与 HCI 共用同一 ESP-Hosted SHM 窗口、门铃与 CLIC 输入 35；两者同时启用时的
  共享所有权与实际并发行为未验证。
