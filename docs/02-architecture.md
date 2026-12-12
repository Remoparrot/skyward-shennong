# 架构

> 状态：**现行**
> 这次移植的实际结构，不是上游文档的转述。

---

## 1. 镜像结构

`recovery.img` 是一整个 recovery 分区（104,857,600 字节），由 `skyward-pack recovery` 在原厂 recovery 镜像上重打：

```
偏移 0         Android boot header v4（kernel 0，ramdisk 48,634,892）
偏移 4096      LZ4 压缩的 ramdisk（cpio，905 条目，0.5.1）
...            未用空间填 0
末尾 ~64+512   AVB footer（无签名 vbmeta，packer 自己生成）
```

- **kernel 为 0**：内核由 boot 分区提供，recovery 只提供 ramdisk；
- **ramdisk 来自原厂 recovery**：`init`、`adbd`、SELinux 策略、`system/lib64` 都保留；
- **`system/bin/recovery`** 被替换成 skyward（8.9 MB，aarch64 PIE），并把安装脚本要用的命令链接到它；
- 额外加入 `skyward/system-init`（静态）、`skyward/device.toml`、两款字体、`skyward/wpa-aidl-shim.so`（本机 WLAN 未启用 preload，文件仍随镜像提供）；
- 修改 `prop.default`：去掉 `ro.build.version.*`（由解密后从安装系统补），写入 `ro.secure=0`、`ro.adb.secure=0`、`ro.debuggable=1`、`ro.ota.allow_downgrade=true`；
- 加入 `task_profiles.json` 与 `skyward-mtp.rc`。

## 2. 启动流程

1. bootloader 解锁状态下加载 recovery 分区；**不校验签名**（无签名 AVB footer 可启动，真机实测）；
2. 内核启动，ramdisk 的 `init` 按原厂 recovery 的 `init.rc` / `init.recovery.qcom.rc` 走；
3. `service recovery /system/bin/recovery` 由 `class_start default` 拉起（argv[0] 是 `/system/bin/recovery`）；
4. skyward 的 `recovery()`：
   - 建 `/skyward/run`，把日志接 `/skyward/run/recovery.log`；
   - 设 `sys.usb.config=adb` → init 起 adbd（root）；
   - 读 misc / BCB、设时钟、调 CPU；
   - 从 super 映射并挂载 `system` / `vendor` / `odm` / `system_ext` / `product` / `mi_ext`（只读，erofs）；
   - 从安装系统分区发现并启动密钥程序（qseecomd → ssgtzd → keymint → hwservicemanager → gatekeeper → boot）；
   - 把安装系统的 `ro.build.version.*` 写回；
   - 拉触摸 / WLAN 所需模块，进入 UI（解密页 → 主界面）。
5. 用户输密码 → gatekeeper 绑定的 protector → SP → CE key → 打开 user 0 的 CE 存储。

## 3. 密钥服务链（shennong 实测）

```
qseecomd（监听 secure world 回调，vendor.sys.listeners.registered=true）
  ├─ ssgtzd（安全世界 opener）
  ├─ keymint-service-qti（IKeyMintDevice/default）
  ├─ hwservicemanager（老式 HAL）
  └─ gatekeeper@1.0-service-qti（IGatekeeper/default）
boot@1.2-service（boot control）
```

这些程序都不是本仓库分发的，全部来自手机安装系统的 `/vendor`、`/system_ext` 分区；skyward 只负责按 VINTF / init 描述拉起、喂 socket / 环境 / 用户组，并在 `LD_LIBRARY_PATH` 里给出库目录。

**关键的库目录顺序**（补丁 0008）：

```
vendor/odm 程序：
  /system/lib64 : /vendor/lib64 : /vendor/lib64/hw
  : /apex/com.android.vndk.v33/lib64        ← VNDK bundle，必须在安装系统库之前
  : /mnt/system/system/lib64 : /mnt/system/system/lib64/bootstrap
system 程序：
  /mnt/system/system/lib64/bootstrap : /mnt/system/system/lib64 : /mnt/system_ext/lib64
```

顺序错了的后果：`qseecomd` 从安装系统拿 `libdmabufheap.so` → 链到系统版 `libxml2` → 缺 `libandroidicu.so` → 每秒退出一次，整条链断，`/data` 解不开。

## 4. 触摸

- 驱动：Goodix `goodix_ts`，上报 `/dev/input/event7`，`ABS_MT_POSITION_X/Y` 范围 0–143999 / 0–319999（像素 ×100）；
- 模块：`/vendor_dlkm/lib/modules/goodix_core.ko`、`xiaomi_touch.ko`、`panel_event_notifier.ko`，由 `devices/shennong.toml` 的 `[modules] load` 拉起；
- `[touch] writes`：`/sys/class/touch/touch_dev/enable_touch_raw = 0`，让驱动直接报坐标；
- 不需要小米的 userspace 触摸程序（onyx 需要），这是两台机器最大的差异之一。

## 5. WLAN

- 驱动：`qca_cld3_kiwi_v2` + `cnss2`；写 `/sys/kernel/cnss/fs_ready=1` 让 cnss2 上电；
- 固件：`/vendor/etc/wifi/kiwi_v2/WCNSS_qcom_cfg.ini`（从 vendor 分区）、`persist/kiwi_v2/wlan_mac.bin`；
- supplicant：`/vendor/bin/hw/wpa_supplicant`，`LD_LIBRARY_PATH` 由 `[wlan] libraries` 给出；
- 国家码：`country()` 从 `ro.boot.ptcountrycode` / `ro.vendor.radio.build_region` / `ro.product.locale.region` 取，默认 `CN`；
- 配置：`disable_scan_offload=1`（芯片的卸载扫描覆盖不到 5 GHz）、`sae_pwe=2`；
- 5 GHz：5260 MHz（信道 52，DFS）实测可关联，160 MHz，2401.9 Mbit/s。

## 6. UI 与首页

- 首页（`pages::home`）：
  1. 搜索栏；
  2. **设备卡片**（`widgets::device_card`）：机型 / 代号 + 底包 / 读数条（槽位、数据分区、可用空间、电量）/ 卡片内附加行（**文件管理**、电量不足、待合并更新、备用槽位提醒等）；
  3. WLAN / 双系统卡片；
  4. 工具列表：安装 / 备份 / 恢复 / 挂载 / 下载 / 解密；
  5. 系统列表：清除数据 / 高级 / 设置 / 重启。
- 「文件管理」在**设备卡片内、读数条正下方**（补丁 0008 加的 `Row::new(FILES)`），点开是上游的文件管理器；
- 版本：`skyward_info::VERSION`，由构建时的 `SKYWARD_VERSION`（来自 `[device] version`）决定；
- 锁屏：息屏再点亮先显示滑动锁屏；解密前不锁屏（原设计）。

## 7. 补丁一览

| 补丁 | 内容 |
| --- | --- |
| 0001 | 构建链：Windows 宿主构建、产物解包工作流 |
| 0002 | 设备配置：机型表拆分、`device.toml` 字段 |
| 0003 | 网络与更新源：官方卡刷包接口、自定义下载源 |
| 0004 | 安装流程：后台刷入、顶部进度条、滚动日志 |
| 0006 | UI 打磨（页面与交互） |
| 0007 | 运行时安装器（浏览器运行时的下载与解包） |
| 0008 | 一键 Root（KernelPatch + SukiSU Nova） |
| 0009 | 浏览器（WPE 宿主与沙箱 worker） |
| 0010 | 文档与版本号 |

补丁内容以 `patches/` 为准（文件级说明见 [`patches/README.md`](../patches/README.md)）；上游源码由 `scripts/bootstrap.sh` 取 `43ec6da` 后按文件名序号应用，共 9 个（编号 `0001`–`0010`，`0005` 为空号）。

## 8. 构建产物

| 产物 | 路径 |
| --- | --- |
| 宿主打包器 | `build/host/release/skyward-pack[.exe]` |
| 手机侧 skyward | `build/phone/aarch64-linux-android/release/skyward` |
| 手机侧 system-init | `build/system-init/aarch64-linux-android/release/system-init` |
| WLAN shim | `build/phone/wpa-aidl-shim.so` |
| 原厂 recovery | `stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img` |
| 成品镜像 | `out/skyward-v0.3.1-shennong.2-OS4.0.2.0.XNBCNXM.img` |

## 9. 分区工具与 Root 模块

**分区工具**（安装页 →「分区」）：

- `skyward-pack` 之外的运行时能力：`/dev/block/by-name` 的每个条目读 `readlink` 与 `/sys/class/block/<node>/size` 得到设备与大小；
- 列表把 `*_a` / `*_b` 去掉后缀合成一项（`boot`、`recovery`、`abl`……），点进去是槽位页（A/B 或唯一），再点槽位是分区页；
- 分区页：提取（整段读到 `/sdcard/Download/<name>.img`）或刷入（把 `/sdcard/Download` 里的 `.img` 写回该分区，写入前检查文件不大于分区）；
- 长列表用 `Rows` 按需绘制（133 个条目不会撑爆画布），分区搜索复用搜索页（`state.partition_search`）。

**Root 模块管理**（首页「安装」下面）：

- 读 `/data/adb/modules` 下每个目录的 `module.prop`（`name=` / `version=`），`disable` 文件存在即关闭；
- 开关写/删 `disable`，重启后由 root 方案读取；
- `/data` 未解密时页面只显示提示。

两者都不写分区表、不改 `super` 元数据；刷入是直接写块设备，页面有红色警示，误操作不可撤销。
