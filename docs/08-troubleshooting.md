# 排错

> 状态：**现行**
> 症状 → 先检查什么 → 怎么处置。遇到新问题先补这里，再补会话记录。

---

## 1. 刷完镜像，recovery 起不来 / 一直停在 bootloader

| 检查 | 命令 | 说明 |
| --- | --- | --- |
| 设备是否在 fastboot | `fastboot devices` | 有回显说明 bootloader 正常，可以重刷 |
| 当前槽位 | `fastboot getvar current-slot` | 刷错槽可导致「看起来没生效」 |
| vbmeta是否被动过 | `fastboot getvar unlocked` | 解锁状态正常即可；若刷过 `--disable-verification` 的 vbmeta，先刷回原厂 vbmeta |
| USB 链路 | `fastboot flash recovery_b ...` 输出 | 出现 `Too many links` 就换口/换线重来 |

处置：

```sh
fastboot flash recovery_b stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img   # 先回到原厂
fastboot reboot recovery
```

确认原厂 recovery 能进之后，再重刷 Skyward。

---

## 2. 能进 Skyward，但 `/data` 解不开

| 检查 | 命令 | 期望 |
| --- | --- | --- |
| 密钥程序在不在 | `adb shell ps -A \| grep -E 'qseecomd\|keymint\|gatekeeper\|ssgtzd'` | 六个都在跑 |
| 监听注册 | `adb shell getprop vendor.sys.listeners.registered` | `true` |
| 日志 | `adb shell tail -40 /skyward/run/recovery.log` | 不应有连续 `qseecomd ... exit status: 1` |
| 手动跑 qseecomd | `adb shell 'export LD_LIBRARY_PATH=...; /vendor/bin/qseecomd'` | 不是立即退出；不是 `library ... not found` |

如果看到 `library "libdmabufheap.so" not found` 或 `libandroidicu.so not found`，是库顺序问题：确认补丁 0008 已应用、镜像里的二进制是新编的（`dmesg | grep 'recovery up'` 看版本）。

---

## 3. 锁屏不出现

- 解密前**按设计**不锁屏：先确认首页「数据分区」是「已解密」；
- 已解密后，息屏再点亮应出现滑动锁屏；如果还是没有，检查设置页「锁屏背景模糊」相关项是否可点、`/metadata/skyward/settings.json` 是否可写；
- 息屏可用电源键短按（不要长按，长按会关机/重启）。

---

## 4. WLAN 连不上 5 GHz

| 检查 | 命令 | 说明 |
| --- | --- | --- |
| 驱动/固件 | `adb shell dmesg \| grep -i wlan` | 应有 `wlan0` 与固件加载 |
| 扫描能否看到 | `adb shell 'export LD_LIBRARY_PATH=...; /vendor/bin/iw dev wlan0 scan'` | 能看到目标 SSID 说明射频和监管域没问题 |
| 国家码 | supplicant 配置 `/skyward/run/supplicant/wpa_supplicant.conf` | 应有 `country=CN`（或本机国家） |
| 频段 | `iw dev wlan0 link` | 连上后看 `freq` 是否 5xxx |

处置：

- 在 WLAN 页点「刷新」，重选目标网络并输密码；
- DFS 信道（52–64）首次关联要做 CAC，可能要等几十秒；
- 还不行就看 `recovery.log` 里 WLAN 相关行，必要时用 `/tmp` 里的 skyward 二进制跑 `data` / `capture` 辅助定位。

---

## 5. 备份 data 到一半失败

看错误里有没有 `/data/extm`：

```
Required key not available (os error 126)
```

有就确认 `devices/shennong.toml` 的 `[backup] data_skipped` 包含 `"extm"`；这份配置在镜像的 `/skyward/device.toml` 里，可用 `skyward-pack cat <img> skyward/device.toml | grep data_skipped` 核对。

---

## 6. 文件管理打不开 / 列表是空的

- 先解密（首页「数据分区」为「已解密」）；
- 文件管理器默认从 `/` 开始，`/data` 需要解密后才可读；
- 如果页面本身打不开，确认镜像里 `skyward-ui` 的补丁 0008 已应用（首页设备卡片里的那一行）。

---

## 7. 关于本机版本不对

```sh
adb shell dmesg | grep 'recovery up'
```

应为 `shennong 0.3.1-shennong.2 recovery up`。若还是 `onyx`，说明镜像里的 skyward 是旧二进制：重跑 `scripts/build-phone.sh`（带 `CONFIG=devices/shennong.toml`）再 `scripts/build-image.sh`。

---

## 8. 刷机后系统也起不来

本项目的操作只写 recovery 分区，理论上不会影响系统。若系统起不来：

1. 确认之前有没有刷过 `boot` / `init_boot` / `vbmeta`（KernelSU、magisk 等）；
2. 刷回原厂对应分区：

```sh
fastboot flash recovery_b stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img
fastboot flash init_boot_b stock/shennong-OS4.0.2.0.XNBCNXM/init_boot.img
fastboot flash vbmeta_b   stock/shennong-OS4.0.2.0.XNBCNXM/vbmeta.img
fastboot reboot
```

3. 仍不行就进 fastboot 后重新刷官方全量包（线刷），再重来。
