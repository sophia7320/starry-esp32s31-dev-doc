# Wi-Fi（ESP-Hosted）

板级通过 ESP-Hosted 共享内存传输使用 ESP32-S31 的 Wi-Fi：hart 0 固件持有射频与 802.11 MAC，
hart 1 的 Starry 内核实现主机侧 SHM 传输、STA 扫描/认证/关联、WPA2-PSK 四次握手以及
RDIF/ax-net 网络设备。

## 1. 当前能力

| 项 | 状态 |
|---|---|
| ESP-Hosted SHM 传输与门铃中断 | 已实现：`0x2f050000`/`0xd000`、门铃 `0x20586014`/`0x20586018`、CLIC 输入 35 |
| STA 模式 | 已实现：扫描、认证、关联；支持开放网络与 WPA2-PSK/CCMP |
| WPA2 密钥 | 已实现：`wifi-wpa2` 提供 PBKDF2-HMAC-SHA1（4096 次）PMK 派生与四次握手算法，`wifi_setup` 在用户态派生 PMK 经 wext 提交；驱动执行 EAPOL 四次握手、`ADD_KEY`（PTK/GTK）与 `SET_AUTHORIZED` |
| WPA3-SAE | 未启用 |
| STA 成功后的 IP 配置 | ax-net 自动启用内置 DHCP client |
| SoftAP | 已实现开放 AP 配置路径：`SIOCSIWMODE`/`SIOCSIWESSID`/`SIOCSIWFREQ`/`SIOCSIWCOMMIT`，静态地址 `192.168.50.1/24` 与 DHCP server（客户端地址提示 `192.168.50.2`） |
| 用户态配置工具 | `tools/esp32s31-wifi/wifi_setup.c` + `scripts/esp32s31/build-wifi-rootfs.sh` |
| 实板 Wi-Fi 连接、DHCP、UDP/TCP | 未验证 |

## 2. 硬件、DTS 与中断

`components/ax-config/src/boards/esp32s31.dts` 增加：

| 项 | 值 |
|---|---|
| 节点 | `wifi@2f050000`，`compatible = "esp,esp32s31-hosted-shm"` |
| `reg` / `reg-names` | `<0x2f050000 0xd000>, <0x20586014 0x8>` / `"shm"`, `"doorbell"` |
| 中断 | `interrupt-parent = <&clic>`，`interrupts = <35 67 4>`：CLIC 输入 35，interrupt matrix 源 67，电平触发 |
| CLIC | `#interrupt-cells = <3>` |
| 启动熵 | `chosen/rng-seed` 为镜像内置 32 字节种子，经 someboot 启动熵接口供 WPA2 连接熵派生使用 |

- `platforms/somehal/src/arch/riscv/clic.rs` 将 interrupt matrix 源 67 路由到 CLIC 输入 35
  （S-mode 电平），与 UART0 的源 9 → 输入 32 并列配置；
- `somehal` 的 `irq_set_affinity` 对 CPU-local IRQ 接受 `Any` 或 `Fixed { cpu_id: 0 }`，
  其余亲和性返回 `Unsupported`；CLIC 外部输入按 hart 固定，网卡中断由 CPU 0 持有。

## 3. SHM 与帧协议

| 项 | 值 |
|---|---|
| SHM 基址/大小 | `0x2f050000` / `0xd000` |
| 控制区 | `SHM_CTRL = 0x0000`：magic `ESHM`（`0x4d485345`）在 `+0x00`，version `2` 在 `+0x04`，host request 在 `+0x08` |
| to_fw 环 | 控制 `0x0200`，数据 `0x1000`，大小 16 KiB（`0x4000`） |
| to_host 环 | 控制 `0x0100`，数据 `0x5000`，大小 32 KiB（`0x8000`） |
| 记录格式 | 小端 `u32` 长度 + 4 字节对齐的帧 |
| 门铃 | `0x20586014`（`+0`，`FROM_CPU_1`，通知固件）与 `0x20586018`（`+4`，`FROM_CPU_2`，通知主机） |
| 帧头 | 12 字节 payload header（接口类型、包类型、长度、偏移、checksum 等） |
| 接口/包类型 | `IF_STA=0`、`IF_AP=1`、`IF_INTERNAL=3`；数据、命令请求/响应、事件、EAPOL |
| 校验和 | boot capability 的 `CAPABILITY_CHECKSUM_ENABLED`（bit 7）决定是否启用；帧头 checksum 字段置 0 后对其余字节做 16 位字节和 |
| boot TLV | 必需 capability、firmware、chip id、base MAC；要求 WLAN capability（bit 9）、chip id `0x20`、接收缓冲不小于 1536 B |

传输初始化流程：

1. `ShmTransport` 校验 magic/version，读取 to_host 接收 tail，记录 checksum 开关状态；
2. `EspHostedDevice::new` 轮询共享环，必要时在 host request 置 `REQ_READY_REPLAY` 并敲
   `FROM_CPU_1` 请求固件重放 boot 事件；
3. 解析 boot TLV，校验失败返回 `EspError::Boot`；成功后将能力值、MAC 与固件版本写入状态；
4. 门铃中断路径写 `FROM_CPU_2 = 0` 清中断并唤醒队列处理。

## 4. 驱动与网络接线

### 4.1 内核与驱动 crate

| 路径 | 职责 |
|---|---|
| `drivers/net/esp32s31-hosted` | 板级 Wi-Fi 驱动 crate：SHM 传输（`shm.rs`）、ESP-Hosted 协议解析/构造（`protocol.rs`）、STA/AP 状态机（`state.rs`）、RDIF `NetDevice`/`WifiControl` 适配（`device.rs`） |
| `drivers/net/wifi-wpa2` | 通用 WPA2-PSK/CCMP crate：`derive_pmk`（PBKDF2-HMAC-SHA1，4096 次）、4 次握手状态机、PTK/GTK 派生、AES key unwrap、敏感材料清零 |
| `drivers/ax-driver/src/net/esp32s31_hosted.rs` | FDT 探测 `esp,esp32s31-hosted-shm` / `espressif,esp32s31-wifi`：映射 SHM 与门铃、解析 `interrupts`、绑定 CLIC 输入 35、注册 `wlan0` 与 `wifi_control` 端点 |
| `drivers/ax-driver` feature `esp32s31-wifi` | 拉起可选依赖 `esp32s31-hosted` 与 `net`；板级 Starry 预设启用 `ax-driver/esp32s31-wifi` |

### 4.2 状态机与 ax-net 行为

- STA 流程：`INIT_INTERFACE` → `SCAN_REQUEST`/扫描结果选择匹配 SSID 的最佳 AP →
  `STA_AUTH` → `STA_ASSOC`；开放网络在关联完成后直接进入已连接状态，WPA2 网络在关联后
  等待 EAPOL M1/M3，发送 M2/M4，分别通过 `ADD_KEY` 安装 PTK/GTK 并发送
  `STA_SET_AUTHORIZED` 后进入已连接状态；
- 扫描结果按 RSSI 选择，要求 WPA2 网络具备匹配的 WPA2-PSK/CCMP RSN IE；`Connect` 的
  SSID 为 1..=32 字节且不含 NUL，WPA2 连接需要 32 字节熵；`StartOpenAccessPoint` 的
  SSID 为 1..=32 字节、channel 为 1..=14；
- 成功提交 STA 配置后，`ax_net::reconfigure_wifi` 将接口切换为 STA 并启用内置 DHCP client；
  成功提交 SoftAP 配置后按 `WifiLinkPolicy` 启用静态 IPv4 与 DHCP server；
- `EspHostedDevice` 的 RDIF 队列使用 32 项队列、2048 字节帧缓冲与控制超时
  30 s；传输门铃注册为 `NetIrqSourceId(0)` 对应的 CLIC 输入 35。

### 4.3 用户态配置（wext 与 `wifi_setup`）

Starry 内核对 socket fd 的无线扩展 ioctl 采用“stage → commit”语义：

| ioctl | 作用 |
|---|---|
| `SIOCSIWMODE` | 暂存模式：`IW_MODE_INFRA`（STA）或 `IW_MODE_MASTER`（AP） |
| `SIOCSIWESSID` | 暂存 SSID |
| `SIOCSIWENCODEEXT` | 暂存 WPA2 PMK（`IW_ENCODE_ALG_PMK = 4`，32 字节） |
| `SIOCSIWFREQ` | 暂存 AP 信道（1..=14） |
| `SIOCSIWCOMMIT` | 按暂存配置调用 `ax_net::reconfigure_wifi` 原子切换 |

`tools/esp32s31-wifi/wifi_setup.c` 是 freestanding RV32 工具：

```bash
wifi_setup sta <ssid> [passphrase] [ifname]
wifi_setup ap  <ssid> [channel]    [ifname]
```

- `sta` 使用密码短语时以 PBKDF2-HMAC-SHA1（4096 次）派生 PMK，经
  `SIOCSIWENCODEEXT` 提交；省略密码短语配置开放网络；提交后提示等待 DHCP；
- `ap` 提交开放 AP 配置并输出 `192.168.50.1/24` 与信道；默认 `ifname = wlan0`；
- `scripts/esp32s31/build-wifi-rootfs.sh <userland-dir> <work-dir> [output-rootfs]`
  使用 clang 编译 `wifi_setup` 并通过 `make-ext2-rootfs.sh` 的第 4 参数 `EXTRA` 将其
  安装到 overlay 的 `/bin/wifi_setup`，保留原有 `/init` 与 shell 启动流程。

## 6. 验证与限制

已执行验证：

```text
cargo fmt --all -- --check                                      # 通过
esp32s31-hosted、wifi-wpa2 两个新 crate 的 clippy 检查          # 通过
cargo xtask starry build --preset esp32s31                      # 通过；Image 5,189,956 B
wifi_setup RV32 交叉编译                                        # 通过
PBKDF2-HMAC-SHA1 测试向量                                       # 通过
```

未验证与限制：

- **实板 Wi-Fi 连接、DHCP、UDP/TCP 均未验证**；`wlan0` 关联、四次握手与数据面需在实板
  网络环境和 AP 上确认；
- WPA3-SAE 未启用；驱动只支持开放网络与 WPA2-PSK/CCMP，SoftAP 只提供开放 AP 配置路径；
- `esp32s31-hosted` / `wifi-wpa2` 的 `cross-test` 未运行：`riscv32gc-unknown-linux-musl`
  预编译标准库 target 缺失；
- `cargo xtask test --since` 受既有/环境问题影响：`aic8800` 固件下载返回 EOF，部分
  host-test 编译失败；
- Wi-Fi 与 HCI 共用同一 ESP-Hosted SHM 窗口、门铃与 CLIC 输入 35；两者同时启用时的
  共享所有权与实际并发行为未验证。
