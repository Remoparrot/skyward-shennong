# 设计思路

> 状态：**现行**
> 记录「为什么这样做」，不记录 API。

---

## 1. user 0 的 CE：为什么要回退到 gatekeeper

shennong 的 user 0 有两份 protector：

- 一份绑在 **weaver**（NXP eSE 的插槽）上；
- 一份绑在 **gatekeeper** 上。

recovery 里没有 system_server，也就没有 OMAPI 通道去和 eSE 说话；weaver 这条走不通。但 gatekeeper 是普通 HAL，skyward 能把 `gatekeeper@1.0-service-qti` 拉起来，用同一个锁屏密码完成 verify，拿到合成密码（SP），再解开 CE。

所以补丁 0002 的取舍是：**weaver 可用就用，不可用就回退 gatekeeper 绑定的 protector**。user 999（第二空间 / 应用分身）只有 weaver 那一份，因此仍然解不开；这符合预期，不再把 user 999 作为解密页的等待项。

## 2. 密钥程序的库：为什么 VNDK 必须排在安装系统库前面

qseecomd 是 vendor 程序，依赖 `/vendor/lib64/libQSEEComAPI.so`，后者又需要 `libdmabufheap.so`。shennong 上这份库只出现在两个地方：

- `/apex/com.android.vndk.v33/lib64/`（VNDK bundle，为 vendor 程序编译）；
- `/mnt/system/system/lib64/`（安装系统自己的副本，为 system 程序编译）。

补丁 0003 当年给 onyx 加上了 `/mnt/system/system/lib64`，因为那时还没有 VNDK bundle 机制；0.3.1 的 `secure::libraries()` 会把 VNDK 目录追加在**最后**。结果 shennong 的 qseecomd 先从安装系统拿 `libdmabufheap.so`，这个副本又链到系统版 `libxml2`，再缺 `libandroidicu.so`（recovery 里根本没有）——qseecomd 每秒退出一次，keymint / gatekeeper 全起不来，`/data` 解不开。

补丁 0008 的做法不是删掉安装系统路径（onyx 可能还需要），而是**把 VNDK bundle 插到第一个 `/mnt/system/` 之前**，只对 `/vendor` 与 `/odm` 的程序生效：

```
/system/lib64 : /vendor/lib64 : /vendor/lib64/hw
: /apex/com.android.vndk.v33/lib64
: /mnt/system/system/lib64 : /mnt/system/system/lib64/bootstrap
```

这样：

- vendor / odm 程序优先拿到为它们编译的 VNDK 库；
- VNDK 没有的，才去安装系统里找；
- system 程序（如 hwservicemanager）的库顺序不动。

## 3. 显示版本：为什么放在设备配置里

一台机器的构建产物可以服务多个设备，二进制是同一份；「关于本机」显示的名字应该跟设备走，而不是跟 Cargo 包版本走。

- `[device] version = "0.3.1-shennong.2"` 写在 `devices/shennong.toml`；
- `build-phone.sh` 读出来 `export SKYWARD_VERSION`；
- `skyward_info::VERSION` 用 `option_env!` 取值，没有就用包版本；
- 构建时改版本只需改配置 + 重编，不碰 vendor 代码。

## 4. 文件管理的位置：为什么在设备卡片里

首页的信息层级是「这台手机是什么 → 它现在什么状态 → 能对它做什么」。文件管理读的是**这台手机的数据**，和读数条（槽位 / 数据分区 / 可用空间 / 电量）是同一类东西，所以放在设备卡片内部、读数条正下方，而不是和 WLAN / 双系统并列，也不是工具列表里的一项。

实现上用的是 `device_card` 的 `rows` 参数：卡片内、读数条之后，带图标和右箭头，和卡片里的提醒行同一套绘制。这样卡片高度自适应，滚动和搜索栏折叠都不受影响。

## 5. AVB：为什么不做签名

打包器 `skyward-pack recovery` 生成的是**无签名 AVB footer**（512 字节 vbmeta，`alg=0`），镜像大小填满整个分区。shennong 的 bootloader 在解锁状态下接受这种镜像（2026-11-19 实测）；onyx 也一样。

因此：

- **不要**为了「过校验」去刷 `--disable-verification` 的 vbmeta：这会改掉原厂 vbmeta 的 flags/签名，引入变量，而且本镜像不需要；
- 也不要去掉 footer：`partition_size()` 靠 footer 找分区大小，去掉后打包脚本会拒绝构建；
- 换底包时，footer 的 `original_image_size` 会随原厂 recovery 变，重新 `fetch-stock.sh` 即可。

## 6. 为什么只改 recovery 分区

- 系统 / vendor / boot / init_boot 都不动，风险最小；
- 刷坏 recovery 只会进不了 recovery，系统照常启动，回滚只需 `fastboot flash recovery_b` 原厂镜像；
- 安装整包时，补丁 0007 会在写完后把 Skyward 写回目标槽位的 recovery，避免「刷完系统就丢了 recovery」。
