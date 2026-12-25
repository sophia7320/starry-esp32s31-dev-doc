# 限制

- RV32 SMP 未启用；本阶段只验证单 hart。
- SMP-only 用例在单核下跳过，未实际执行。
- 本阶段最终分支验证覆盖格式、Cargo metadata、`scripts/test` 单测与 routing、RV32/RV64
  QEMU batch 以及 `ax-atomic` clippy；未记录全量 clippy 与 `cargo xtask test` 结果。
- 本阶段不包含 StarryOS 内核、ESP32-S31 板级与 RV32 ktest。
- `ostool` 本机服务由独立子进程持有并在后续命令间复用，不随启动它的 `tg-xtask` 命令退出；仓库未提供单独的停止子命令。
