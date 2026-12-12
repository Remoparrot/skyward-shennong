# 踩过的坑

> 状态：**现行**
> 每条固定四段：**现象 → 根因 → 解法 → 如何避免**。新坑追加在末尾，不改旧条目。

---

## 1. `qseecomd` 每秒退出一次，`/data` 解不开

**现象**：能进 Skyward、能点按，但解密页一直解不开；`ps` 里没有 `qseecomd`，`dmesg` / `/skyward/run/recovery.log` 每秒一行：

```
/vendor/bin/qseecomd: pid 693 ended: exit status: 1
...
devices not brought up: /vendor/bin/qseecomd set no vendor.sys.listeners.registered in 20 seconds
```

**根因**：qseecomd 依赖 `libQSEEComAPI.so` → `libdmabufheap.so`。shennong 上这份库只在 `/apex/com.android.vndk.v33/lib64` 和安装系统的 `/mnt/system/system/lib64` 里；补丁 0003 把安装系统目录排在前面，于是链到系统版 `libxml2`，又缺 `libandroidicu.so`（recovery 没有），启动即失败。密钥链从第一环就断了。

**解法**：补丁 0008 把 VNDK bundle 插到 `/mnt/system/...` 之前（只对 vendor / odm 程序）。实测六个密钥程序全部起来，`vendor.sys.listeners.registered=true`，`/data` 打开。

**如何避免**：动库路径后先手动跑一次：

```sh
adb shell 'export LD_LIBRARY_PATH=...; /vendor/bin/qseecomd'
```

能常驻、能设 `vendor.sys.listeners.registered` 才算通过；不要只看「进程起来了」。

---

## 2. 刷完镜像，等 90 秒没有 adb，以为刷坏了

**现象**：`fastboot flash recovery_b` 成功、`fastboot reboot recovery` 成功，`adb devices` 90 秒没反应，屏幕看起来也没变化。

**根因**：首启要等密钥服务链就绪（qseecomd 的等待/重试 + UI 字体加载），本机实测从 `fastboot reboot` 到 `adb` 出现约 20 秒到数分钟不等；另外 `fastboot reboot recovery` 后 USB 会短暂重新枚举，可能在 2 秒时看到一次 `fastboot` 就误判为「回到 bootloader」。

**解法**：轮询时**只等 adb**，至少等 3 分钟，不要 2 秒看到 fastboot 就收工；同时看屏幕。真判断失败要看「是否一直停在 bootloader / Mi 标志」，而不是一次枚举。

**如何避免**：把「首启慢」写进流程；`fastboot reboot recovery` 后先 `sleep 10` 再开始轮询 adb。

---

## 3. `fastboot boot recovery.img` 报 `Bad Buffer Size`

**现象**：

```
Sending 'boot.img' (102400 KB)  OKAY
Booting  FAILED (remote: 'Failed to load/authenticate boot image: Bad Buffer Size')
```

**根因**：镜像填满整个 recovery 分区（100 MB），而 bootloader 的 `fastboot boot` 缓冲区按 boot 分区（96 MB）算，装不下。

**解法**：不要 `fastboot boot`；`fastboot flash recovery_b recovery.img` 再 `fastboot reboot recovery`。

**如何避免**：记死：**整分区镜像只能 flash，不能 boot**。

---

## 4. 以为要刷 `vbmeta` / 关校验

**现象**：刷完镜像进不去，怀疑是 AVB；于是 `fastboot --disable-verity --disable-verification flash vbmeta_b stock/vbmeta.img`，结果引入更多变量。

**根因**：本镜像带 packer 生成的**无签名 AVB footer**，在解锁 bootloader + 原厂 vbmeta 上可以启动；不需要也不应该改 vbmeta。改过 vbmeta 的 flags 后，启动行为反而不可预期。

**解法**：`fastboot flash vbmeta_b stock/shennong-OS4.0.2.0.XNBCNXM/vbmeta.img` 刷回原厂，recovery 照常刷。

**如何避免**：把「不刷 vbmeta」写进刷机流程；真怀疑 AVB 时，先用**同一条构建链**打一个「假 recovery」（stock 二进制 + 同样的 footer）验证，而不是先动 vbmeta。

---

## 5. `fastboot flash` 报 `Too many links`

**现象**：

```
Sending 'recovery_b' (102400 KB)  FAILED (Write to device failed in SendBuffer() (Too many links))
```

**根因**：USB 链路/线材/口的稳定性问题，与镜像无关；大文件（100 MB）发送时更容易触发。

**解法**：换 USB 口（主板后置）、换线，重新 `fastboot flash`。fastboot 写入是幂等的，重刷不会更糟。

**如何避免**：刷机前确认线材；失败后先 `fastboot devices` 确认设备还在，再重来。

---

## 6. 二进制命名成 `recovery` 后子命令失效

**现象**：`adb push skyward /tmp/recovery; /tmp/recovery data --user 0`，结果整个 recovery 又起了一遍，和已有服务抢触摸 / 安全世界硬件，手机黑屏重启。

**根因**：skyward 用 `argv[0]` 判断自己是不是被 init 拉起的 recovery；名字是 `recovery` 时走主流程，忽略后面的子命令。

**解法**：用 `skyward` / `sw` 等任意非 `recovery` 的名字：

```sh
adb push build/phone/aarch64-linux-android/release/skyward /tmp/skyward
adb shell chmod 755 /tmp/skyward
adb shell '/tmp/skyward data --credential ...'
```

**如何避免**：调试只在 `/tmp` 里用非 `recovery` 名字跑。

---

## 7. data 备份在约 45% 处失败（`/data/extm`）

**现象**：备份 data 走到一半失败：

```
skyward: backup failed: back up the data partition's files:
  archive /data/extm/OuEEYQ...: Required key not available (os error 126)
```

**根因**：小米「内存扩展」的交换文件在 `/data/extm`，每次开机用当次启动的密钥封装（`ENOKEY`），既无法备份也无法恢复，还会让备份中断。

**解法**：`devices/shennong.toml` 的 `[backup] data_skipped = ["extm", "vendor/tzstorage", "vendor/qtee", "vendor/fingerprint", "vendor/fpc", "vendor/goodix"]`。

**如何避免**：换机型时先确认有没有同类「每次开机换密钥」的目录，再跑大备份。

---

## 8. 5 GHz 看得到连不上

**现象**：WLAN 列表里有 `CMCC-A9s7-5G`，点连接后失败或超时。

**根因（shennong 实测）**：一是没设国家码，信道规则不打开；二是芯片的卸载扫描覆盖不到 5 GHz；三是 DFS 信道（52）需要 SAE/PMF 与监管域配合。

**解法**：`country()` 从属性取国家码（默认 `CN`），supplicant 配置加 `disable_scan_offload=1`、`sae_pwe=2`，网络按 `psk_sae` 下发。真机连上 5260 MHz / 160 MHz。

**如何避免**：5 GHz 问题先看 `iw dev wlan0 scan` 能不能看到目标 BSS、看国家码；不要先怀疑驱动没加载。

---

## 9. 关于本机还是显示 onyx

**现象**：14 Pro 上「关于本机」显示 `0.3.1-onyx.3`。

**根因**：显示版本来自 `skyward_info::VERSION`，之前是编译期包版本（补丁 0006 写死 onyx）。镜像里二进制是同一份，和设备配置无关。

**解法**：`[device] version = "0.3.1-shennong.2"` + `build-phone.sh` 导出 `SKYWARD_VERSION` + `skyward-info` 用 `option_env!`。改完必须**重编 skyward 再重打镜像**。

**如何避免**：不要用改 `Cargo.toml` 的方式改显示版本；改完用 `dmesg | grep 'recovery up'` 核对。

---

## 10. `adb push /tmp/...` 被 MSYS 改成 Windows 路径

**现象**：`adb push skyward //tmp/skyward` 正常，`adb push skyward /tmp/skyward` 报 `remote secure_mkdirs failed: No such file or directory`，文件根本没上去。

**根因**：MSYS bash 把 `/tmp/...` 当成 Unix 路径转换成 `C:/Users/.../Temp/...`，adb 在手机上找这个 Windows 路径。

**解法**：在 MSYS 里对 adb 的参数写 `//tmp/...`（双斜杠），或在命令里用 `$(cygpath -m ...)` 处理。

**如何避免**：所有 `adb push/pull` 的目标路径统一写 `//` 开头。

---

## 11. 直接改 `vendor/skyward/` 后忘记写补丁

**现象**：本地能编、能刷，但下次 `scripts/bootstrap.sh` 重来一遍，改动全丢。

**根因**：`vendor/skyward/` 是生成目录（`git clone` + 补丁），不进 git。

**解法**：任何行为改动都落到 `patches/NNNN-*.patch`，并更新 `patches/README.md`；`git -C vendor/skyward diff` 只用来生成补丁，不用来交付。

**如何避免**：把「补丁有没有」作为 DoD 的一项；发版前在干净目录 `rm -rf vendor/skyward && scripts/bootstrap.sh` 再构建一次。
