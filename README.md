# Skyward-Recovery

自编译的 [Skyward Recovery](https://github.com/kirklin/skyward) 镜像，两个设备：魅族 20 Pro（m2391）与 REDMI K90（annibale）。

## 下载

到 Releases 页下载：https://github.com/LNP100623/Skyward-Recovery/releases

| 设备 | 代号 | Skyward 版本 | 文件 | 大小 | SHA-256 |
|---|---|---|---|---|---|
| 魅族 20 Pro | m2391 | 0.5.1 | `skyward-m2391.img` | 104857600（100 MiB） | `74abe72812daec4f4be711f77e29dad08fa4396b6849d9063eab0e9583033a02` |
| REDMI K90 | annibale | 0.6.1 | `skyward-v0.6.1-annibale-OS4.0.7.0.img` | 104857600（100 MiB） | `1b2b8f922accfd0541a6c572ab49d9504ffd69383da41ae9560241d56964b743` |

## 安全警告（魅族 20 系列）

- **严禁进入 userspace fastbootd**（`fastboot reboot fastboot` / `adb reboot fastboot` 等），可能导致不可逆硬件损坏；构建时已在配置里设置 `fastbootd = false`。
- 不要擦写 `xbl` / `abl` / `tz` / `hyp` / `devcfg` / `modem` / `dsp` 等底层分区。
- 刷前确认 BL 已解锁、当前活跃槽位为 Slot A，并备份原 recovery。

## 刷入

```bash
# bootloader fastboot 模式（不是 fastbootd）
fastboot set_active a
fastboot flash recovery_a skyward-m2391.img        # 魅族 20 Pro
fastboot reboot recovery
```

## 设备配置

本次构建用的设备配置在 `devices/`：

- `devices/m2391.toml` — 魅族 20 Pro（基于 lhf1a/skyward-m2392 的 m2392 适配改的 m2391）
- `devices/annibale-407.toml` — REDMI K90（Skyward 0.6.1，OS4.0.7.0 底包）

## 致谢与许可

- 上游：https://github.com/kirklin/skyward
- m2392/m2391 适配参考：https://github.com/lhf1a/skyward-m2392
- 许可证：GPL-3.0-or-later（与上游一致）
