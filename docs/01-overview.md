# 概览

> 状态：**现行**
> 读者：第一次接触本项目的人 / 新开的 AI 会话。

---

## 1. Skyward 是什么

[Skyward](https://github.com/kirklin/skyward) 是一个用 Rust 从零写的 Android recovery，不是 TWRP 的分支，也不是 AOSP recovery 的换皮。它有几个和传统 recovery 不同的地方：

- **不基于 AOSP 源码树**：它直接以设备原厂 recovery 镜像为底，替换 `system/bin/recovery` 和少量依赖，再按原分区大小重新打包；
- **复用原厂的安全世界服务**：qseecomd、keymint、gatekeeper、secure_element、weaver、boot 都由设备自己的分区提供；v0.3.1 起由 `skyward-programs` 从安装系统的 `system_ext` / `vendor` / `odm` 读 init 与 VINTF 描述，按手机自己的顺序拉起；
- **UI 是 HyperOS / miuix 风格**：触摸、深浅色、中文界面；
- **功能齐全**：解密 data、安装 zip / img、备份恢复、文件管理、终端、MTP、双系统、OTA（具体到某台设备是否可用，要看移植）。

上游目前的正式支持机型是小米 17 Ultra（`nezha`）和小米 13 Ultra（`ishtar`），其余机型标「施工中」。shennong（Xiaomi 14 Pro）不在上游支持列表里，本仓库就是把它补上。

## 2. 为什么要有这个仓库

Xiaomi 14 Pro（`shennong`）和上游示例机、以及同门的 onyx 都有不一样的点：

| 差异 | 影响 |
| --- | --- |
| 触摸是 Goodix（`goodix_ts`） | 不需要小米的 `touch_report_debug` 程序，但需要 `vendor_dlkm` 的 `goodix_core` / `xiaomi_touch` 模块，并关掉 raw 帧开关 |
| 密钥程序是 vendor 的 qseecomd | 它依赖 `libdmabufheap.so`，而这份库只躺在 VNDK apex 里；库搜索顺序错了整条密钥链就断 |
| 屏幕 1440 × 3200，6.67" | density 560，411 dp 宽；`shennong.toml` 的 `[display]` 按面板原生模式写 |
| WLAN 是 `qca_cld3_kiwi_v2` + `cnss2` | 与 onyx 的 `qcn7750` / `icnss` 不同，`fs_ready` 是 cnss 的开关；5 GHz 走 DFS 信道 52 |
| recovery 分区 104,857,600 字节 | `fastboot boot` 装不下（`Bad Buffer Size`），只能 `fastboot flash recovery_b` |
| A/B + 独立 init_boot | KernelSU 走 init_boot，不走 boot；回滚要分别备份 recovery 与 init_boot |

这些差异不是「换个 device tree」就能解决的，所以本仓库把设备配置、源码补丁、构建链和真机结论都固化下来。

## 3. 本仓库是什么 / 不是什么

**是**：

- shennong 的设备配置 `devices/shennong.toml`；
- 相对上游 v0.3.1 的八个补丁（Windows 构建、CE 回退、配置/WLAN/振动/库路径、下载与更新、UI、版本、安装期进度与回刷、库顺序与版本/文件管理入口）；
- 可复现的构建脚本（取上游、取原厂镜像、编译、打包、校验）；
- 真机验证记录、设计思路、踩坑、排错、版本记录；
- 一个可以直接刷的 Release 镜像。

**不是**：

- 上游 Skyward 的官方仓库（上游是 [kirklin/skyward](https://github.com/kirklin/skyward)）；
- 通用 recovery（只对 shennong + OS4.0.2.0.XNBCNXM 验证）；
- 完整 HyperOS 固件包的分发渠道；
- 数据恢复工具（它不会「找回」已删除的数据，只是让 recovery 能读已加密的 `/data`）；
- onyx（Redmi Turbo 4 Pro）的仓库：onyx 的分区、固件、服务路径都不同，两个仓库不要混用镜像。

## 4. 设备

| 项 | 值 |
| --- | --- |
| 机型 | Xiaomi 14 Pro |
| 代号 | `shennong` |
| SoC | 第二代骁龙 8（SM8550） |
| 屏幕 | 6.67"，1440 × 3200，density 560（411 dp 宽） |
| 触摸 | Goodix `goodix_ts`（`/dev/input/event7`）+ 小米触摸层；`goodix_core` / `xiaomi_touch` 来自 `vendor_dlkm` |
| 振动 | `qcom-hv-haptics`（`/sys/class/qcom-haptics/lra_frequency_hz`） |
| WLAN | `qca_cld3_kiwi_v2` + `cnss2`；`/sys/kernel/cnss/fs_ready` |
| 分区 | A/B；recovery 独立分区，104,857,600 字节；另有 `init_boot_a/b` |
| 底包 | HyperOS OS4.0.2.0.XNBCNXM（Android 16） |

## 5. 已验证到哪一步

见 [`00-status.md`](00-status.md) 第 2、3 节。一句话：**能进、能解密、能连 5 GHz、锁屏/文件管理/终端可用；安装、备份、MTP、双系统未逐项验证。**
