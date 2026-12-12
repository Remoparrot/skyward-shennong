# 安装

> 状态：**现行**
> 适用于 Xiaomi 14 Pro（shennong）+ OS4.0.2.0.XNBCNXM。别的底包不要照抄。

---

## 1. 前提

- bootloader 已解锁（`fastboot getvar unlocked` 返回 `yes`）；
- 电脑有可用的 `adb` / `fastboot`（Windows 上建议把 `adb`、`fastboot` 加进 PATH）；
- 手机电量 > 40%；
- **手上有一份原厂 recovery 可回滚**（见第 2 节）；
- 知道当前槽位：`fastboot getvar current-slot`（本机为 `b`）。

> 解锁 bootloader 会清数据，也会让设备处于 orange state；这是前提，不是本项目造成的。

## 2. 先拿到回滚镜像

原厂 recovery 是 100 MB 的整分区镜像，SHA-256 必须等于 `58e508fe…0c987`。

```sh
scripts/build-pack.sh
scripts/fetch-stock.sh
sha256sum stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img
```

或者从 Release 下载 `recovery-stock-OS4.0.2.0.XNBCNXM.img`，放到 `stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img`。

把回滚镜像复制到一个**不依赖本仓库**的地方，刷机时随时能拿到。

## 3. 刷入

```sh
adb reboot bootloader

# 只写 recovery 的当前槽位；本机 current-slot=b
fastboot flash recovery_b recovery.img

# 进 recovery（不是重启到系统）
fastboot reboot recovery
```

- 把 `recovery.img` 换成你的镜像路径（Release 资产或 `out/skyward-v0.3.1-shennong.2-OS4.0.2.0.XNBCNXM.img`）；
- 如果是 a 槽，把 `recovery_b` 换成 `recovery_a`；刷错槽不会影响当前系统，但 recovery 不会变；
- **不要**加 `--disable-verification`，**不要**刷 `vbmeta`：本镜像带自己的无签名 AVB footer，原厂 vbmeta + 解锁 bootloader 就能启动（真机实测）；
- **不要** `fastboot boot recovery.img`：整分区 100 MB，bootloader 的 boot 缓冲区装不下，会报 `Failed to load/authenticate boot image: Bad Buffer Size`。

## 4. 第一次进 recovery

1. 约 15–30 秒后出现 Skyward 界面（首屏是解密页）；
2. 输入锁屏密码（4–8 位数字或混合密码，取决于系统设置），点「解锁」；
3. 成功后 `/data` 挂载、user 0 的 CE 存储打开，出现主界面；首页「数据分区」显示「已解密」；
4. 想以后自动解密：解密页打开「记住密码，下次自动解密」——密码明文存 `/metadata/skyward/settings.json`（0600），共享镜像/换机前删掉。

如果 adb 可用（root）：

```sh
adb devices          # 应显示 shennong recovery
adb shell id         # uid=0(root)
adb shell head -3 /skyward/run/recovery.log   # shennong 0.3.1-shennong.2 recovery up
```

## 5. 回滚

```sh
fastboot flash recovery_b recovery-stock-OS4.0.2.0.XNBCNXM.img
fastboot reboot
```

如果刷完 recovery 后系统也起不来（极少见），先确认 `init_boot_b` / `boot_b` 没被动过；本项目的操作只写 recovery 分区。

## 6. 关于 init_boot / 内核与 Root

- shennong 是 A/B + **独立 init_boot** 机型，但**内核在 `boot`，不在 `init_boot`**：本机原厂 `init_boot` 的 boot header 里 `kernel_size=0`，ramdisk 只有 1.7–2.7 MB；
- 本项目的镜像**不碰** `boot` / `init_boot`；
- 0.5.1 起镜像内置「一键 Root」（SukiSU Nova + KernelPatch），在 recovery 里给当前槽的 `boot` 打补丁并写回，流程、备份与回滚见 [`08-root.md`](08-root.md)；
- 手动路线：任何要替换内核的方案（KernelSU LKM、KernelPatch）都 patch `boot`（`fastboot flash boot_b boot-patched.img`），**不是 `init_boot`**；动手前备份原厂 `boot`，出问题先刷回原厂 boot。

## 7. 风险与注意

| 风险 | 说明 |
| --- | --- |
| 数据丢失 | 正常刷 recovery 不动 userdata；误 `wipe` / `mkfs` 会。先备份 |
| 刷错槽位 | `recovery_a` / `recovery_b` 与 `current-slot` 对应；刷错只是 recovery 不变 |
| 刷 `vbmeta` | 不要做；会引入不必要的变量 |
| USB 掉线 | 刷入中报 `Too many links` 就换线/换口重来；重刷是幂等的 |
| `setprop ctl.stop recovery` | 禁止；实测会整机重启 |
| 共享镜像 | adb 是 root 且 `ro.adb.secure=0`，`/metadata` 里可能存着 WLAN 密码和锁屏密码；共享前清掉 `/metadata/skyward/settings.json` |

更多症状与处置见 [`08-troubleshooting.md`](08-troubleshooting.md)。
