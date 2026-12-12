# 现在在哪（00-status）

> 更新日期：2026-12-03
> 当前版本：**v0.5.1-shennong.1**
> 上游基线：`kirklin/skyward` @ `43ec6da`（v0.5.1）

---

## 1. 当前版本

| 项 | 值 |
| --- | --- |
| 版本（显示） | `0.5.1-shennong.1`（`dmesg` / 关于本机；运行时读 `devices/shennong.toml` 的 `[device] version`，不再依赖 crate 版本） |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img`（本机构建产物现在 `tmp/synctest/out/`，仓库 `out/` 里没有） |
| 大小 | 104,857,600 字节 |
| SHA-256 | `97b2145ac0e129c4c443765249e5b331d09ef683aebf3d2b0f7a2b006e31f46c` |
| ramdisk | 61,969,992 字节（LZ4） |
| 内含 skyward | 11,918,632 字节 · `8240e0aa57bd819649dd88bb811108fabddeb046f83ceb2a82925a4c85320b09` |
| 内含 system-init | 1,050,216 字节 · `b13d3e2d4e2ba0b065004a2ab76e313e9bef325a4c2f49e79fe8f88cfdfbd177` |
| 内含配置 | `devices/shennong.toml`（`version = "0.5.1-shennong.1"`） |
| 底包 | HyperOS OS4.0.2.0.XNBCNXM（Android 17） |
| 原厂 recovery | 104,857,600 字节 · `0ddad0fac950690b28ca59cf35f9d4d3087c2236e015aa523073b2de9b7824f0` |
| 上游 | `kirklin/skyward` @ `43ec6da`（v0.5.1）+ 9 个补丁（编号 0001–0010，跳过 0005） |
| Root 资产 | `assets/root/`：`kptools` 248,616 B、`kpimg` 294,384 B、`sukisu-nova.apk` 12,016,450 B、`libskyward_wpe_hook.so` 5,200 B（`1202adb835a64d8b3df703da7884a2966f8728c131cffb29fb5f48d31d81ac85`） |

> **shennong 真机（2026-12-12）**：已刷入并启动；`/data` 开机自动解密、锁屏 PIN 解开 user 0、WLAN `CMCC-A9s7-5G` 连接并联网、recovery 锁屏点亮与滑动解锁均通过。浏览器只验证到运行时下载开始；Root、系统更新与安装页未验证。
>
> ⚠️ 文中带日期的旧记录继承自 vermeer 仓（同一套代码），不作为 shennong 的证据。

发布资产在 [Releases](https://github.com/Remoparrot/skyward-shennong/releases)；仓库里只有源码、补丁、配置和文档。

### .6 这一版做了什么

1. **浏览器顶栏按参考图重做**：状态栏与工具条同为浅灰，六个白色圆角方块按钮（`×`、`‹`、`›`、刷新、下载、键盘）分列两侧，中间浅灰地址栏；非编辑态显示站点名，编辑态显示完整地址；
2. **自动隐藏**：手指落到页面上就收栏（页面不位移），点顶部 22 dp 热区再出；地址栏只在点它时才进入编辑；
3. **中文输入法**：拼音字表 408 个音节、12,988 个字（词频排序），键盘上方候选条并列前 8 个，空格提交首选，底行 `中/abc` 切换；数字与标点直通；长按删除键清空整段；
4. **网页内输入**：引擎报告输入焦点时键盘自动弹出，按键直接发给页面（不再写进地址栏），地址栏只在点它时编辑；
5. **Root 模块管理**：「高级」页新增入口，读 `/data/adb/modules`，显示模块名、版本与开关；开关写入或删除 `disable` 文件，重启后生效；`/data` 未解密时给出提示；
6. **性能**：引擎帧缓冲复用（不再每帧分配 9 MB）、上屏节流 33 ms → 16 ms；日志每 2 s 输出一行 `frames <n> for <页面>: draw <x> ms, present <y> ms` 与 `web fps <n>` 便于现场判断卡在哪里。

### 这一版做了什么（.5 及以前）

1. **整条线迁到上游 0.5.1**：`upstream.lock` 改为 `commit=43ec6da` / `version=v0.5.1`，`patches/` 换成 9 个新补丁（`0001`–`0010`，无 `0005`），旧的 0.3.1 补丁系列作废；逐条说明见 [`patches/README.md`](../patches/README.md)；
2. **一键 Root（SukiSU Nova；init_boot 机型走 KernelSU LKM，旧机型走 KernelPatch）**：安装页二级界面新增「Root」。有 `init_boot` 分区时从 APK 解出 ksud 给 init_boot 打 KernelSU LKM 并备份原分区；否则用 `assets/root/kptools` 给 boot 打 KernelPatch、生成 superkey。两种情况都把 SukiSU Nova 管理器装到 `/data/app`；无损、可移除。用法与风险见 [`08-root.md`](08-root.md)；
3. **浏览器**：主界面「下载」下面新增「浏览器」页，WPE WebKit 运行时**首次使用时下载**（约 61.9 MB，来自 `Remoparrot/skyward-shennong` 的 `runtime-v1.5.8` release），跑在沙箱 worker 里（uid 99090）；实现说明见 [`browser.md`](browser.md)；
4. **系统更新**：默认按机型读小米官方卡刷包（小米更新服务器接口，失败回退 `mirom.ezbox.idv.tw` 索引），支持自定义下载源（`/data/skyward/update-source.txt`，`/data` 未解密时用 `/cache/skyward/update-source.txt`），下载完成直接进安装；
5. **安装页**：刷入中可以退出页面转到后台继续，屏幕顶部常驻进度条（点击回到对应页面），进度卡下面滚动显示日志（`update_engine` 日志优先），刷入期间禁用关机 / 重启 / 切换系统；
6. **CI**：`release.yml`（tag=`v<version>` 时从零构建并发布 `recovery.img` + 原厂 recovery + `SHA256SUMS`）与 `sync-upstream.yml`（跟随上游新 commit、重生成补丁并开 PR）已按新基线更新，说明见 [`09-ci.md`](09-ci.md)。

---

## 2. 已校验 / 未验证（本版）

### 已校验（都不是真机证据）

| 项 | 结果 | 证据 |
| --- | --- | --- |
| 编译 | ✅ 已校验 | 按 `aarch64-linux-android` 编出 `recovery`，`skyward-system-init` 用 `+crt-static` 静态链接编出 |
| 镜像结构 | ✅ 已校验 | 905 个 newc 条目可解析；`system/bin/recovery`、`skyward/system-init`、`skyward/device.toml`、字体、`skyward/kptools` / `kpimg` / `sukisu-nova.apk` 都在；大小 104,857,600 字节 |
| 镜像哈希 | ✅ 已校验 | 见上表；本机 `sha256sum` 与构建记录一致 |
| 压缩包 / 解包一致性 | ✅ 已校验 | 重新解包 ramdisk 后条目与源目录一致（60,740,278 字节） |
| 补丁与锁 | ✅ 已校验 | `upstream.lock` = `43ec6da` / `v0.5.1`，`patches/` 9 个文件与 `patches/README.md` 一一对应（**未在干净 clone 上重跑 `bootstrap.sh`**） |
| 版本号 | ✅ 已校验 | `devices/shennong.toml` 的 `[device] version` 在运行时读出并显示（`skyward-info` 的 `DeviceInfo::skyward_version`），不再由 `SKYWARD_VERSION` 编入；.2 显示 .1 的旧问题由 .3 修正 |

### 未验证

| 项 | 状态 | 说明 |
| --- | --- | --- |
| 真机刷入 | ✅ 部分 | 2026-12-02 已把 v0.5.1-shennong.1 刷进 14 Pro 的 recovery_a 并启动：恢复页、解密、触摸注入、浏览器页均正常；`/data` 解密与 user 0 CE 沿用、未逐项复验 |
| 一键 Root | ✅ 真机闭环（14 Pro） | 有 `init_boot` 的机型走 KernelSU LKM：14 Pro 上 recovery 已成功把 ksud 3.0.0 打的 init_boot 写回，重启后 SukiSU Nova 显示 LKM / 工作中；探针 APK 执行 `/system/bin/su` 得到 `uid=0(root) … context=u:r:ksu:s0`，应用授权链路已闭环。旧的 KernelPatch 离线校验（原厂 boot.img（`D:\dsh-workspace\stock\shennong-OS4.0.2.0.XNBCNXM\boot.img`，100,663,296 B，header v4，kernel 47,577,600 B raw ARM64）跑通 `kptools -d/-p/-u`（kpimg 0xe00）：`-d` 读出 kallsyms（Linux 5.15.194-android13），`-p` 得到 100,663,296 B 镜像（kernel 47,873,648 B，AVB footer 保留），`-u` 还原后仅 32 B 差异。**未验证**：写入真机 boot、重启后系统能否起来、管理器安装 |
| 浏览器 | ✅ 真机通过（.2） | 运行时下载/展开、jail（uid 99090）、Turnip/Adreno 渲染、上屏、触摸滚动、紧凑栏收/显、中文（MiSans）都已在 14 Pro 跑通；下载事件能收到，但文件生命周期尚无管理 |
| 浏览器新顶栏 / 中文输入法 / 网页输入 / Root 模块页 | ⏳ 未上机 | 代码与单测通过，镜像已构建；14 Pro 在刷入测试镜像后离线，没有截屏或日志证据 |
| 系统更新（官方源） | ✅ 真机通过 | 2026-12-02 深夜在 14 Pro recovery（WLAN 已联网）打开「高级 → 系统更新」：当前版本 `OS4.0.2.0.XNBCNXM`，在线新版本 `OS4.0.2.0.XNBCNXM`、完整更新包 7.57 GB；「官方卡刷包 → 下载并安装」与「自定义下载源 → 地址或模板（`{device}`/`{codename}`/`{version}` 占位）」入口可见；下载未实跑（7.57 GB） |
| 安装页后台刷入 | ⏳ 未验证 | 退出页面后台继续、顶部进度条、滚动日志、刷入期间禁用关机 / 重启 / 切系统，都只在代码层面存在 |
| CI | ❌ 未上线 | 工作流文件已写好但**没有推到 GitHub**（token 缺 `workflow` scope）；GitHub Actions 不会运行，发布靠本机构建 |
| GPU / 渲染质量 | ✅ 可用 | Adreno 740 + Turnip/Zink 正常出图；30fps 上限 + 只画最新帧后空闲 CPU 约 3.5%，滚动观感仍偏慢，未做定量帧率统计 |

---

## 3. 未验证 / 已知限制（沿用）

| 项 | 状态 | 说明 |
| --- | --- | --- |
| 安装系统整包 | ⚠️ | 0.3.1 时代 14 Pro 把 A/B 整包装到另一槽会报错误 7（`kInstallDeviceOpenError`）；0.5.1 上游重写了安装与镜像路径，本版**未复验**，不再断言必现 |
| 备份 / 恢复 | ⚠️ | `[backup] data_skipped = ["extm", "vendor/tzstorage", ...]` 已配；2026-11-20 真机完成一次 18 GB data 备份，恢复未验证 |
| MTP | ⚠️ | `skyward-mtp.rc` 已加，未连接验证 |
| 双系统 | ❌ | A/B 整包装到另一槽即报错误 7（同上）；`/data` 第二系统需要专用 `system.toml` 包，未实测 |
| user 999 | ❌ | 只有 weaver 绑定的 protector，recovery 无 eSE 通道 |
| 换底包 | ⚠️ | 只对 OS4.0.2.0.XNBCNXM 验证；换版本要重验服务路径 / VINTF / WLAN 固件 |
| `setprop ctl.stop recovery` | ❌ | 实测会重启整机，禁止使用 |
| 恢复模式 adb | ⚠️ | root + `ro.adb.secure=0`（打包器按上游设计写入），共享镜像前留意 |
| 发布资产 | ✅ | `v0.5.1-shennong.1` 已发布；`SHA256SUMS` 为新条目（`374213ca…73ad` / `58e508fe…c987`），资产名 `recovery.img` / `recovery-stock-OS4.0.2.0.XNBCNXM.img` |
| 文档数字 | ✅ | 本版 ramdisk 909 个 cpio 条目（`skyward-pack list`）；内含 `system/bin/recovery` 11,807,232 字节（`61fff2fa…a954`）、`skyward/system-init` 1,050,216 字节（`5d616d0b…918c`） |

---

## 4. 当前阻塞 / 下一步

0. **真机刷入复验（第一优先）**：`fastboot flash recovery_b out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` → `fastboot reboot recovery`；回滚仍是 `fastboot flash recovery_b recovery-stock-OS4.0.2.0.XNBCNXM.img`。重点看触摸、`/data` 自动解密、user 0 CE、WLAN、首页读数有没有被 0.5.1 的 UI 重构打坏。
1. **一键 Root 复核**：14 Pro 的 init_boot LKM 与应用 su 授权已闭环；剩余是重复刷入的回归测试（清空 `/data` 后再走一遍安装页）。
2. **浏览器**：真机首次下载运行时并核对 `runtime.zst` 的 52,805,378 字节 / `7ebfb25d…`；看沙箱启动、`blit_argb` 上屏、触摸映射与退出回收。
3. **系统更新**：官方接口已真机验证（见第 2 节）；剩余：真正下载一次完整包并进安装、自定义源两种路径（`/data` 已解密 / 未解密）各试一次。
4. **安装页**：整包刷入时退出页面，确认后台继续、顶部进度条可点回、日志滚动、刷入期间按钮被禁用。
5. **CI**：先在 GitHub 上手动 `workflow_dispatch`（`publish=false`）跑一次 `release.yml`，确认 NDK 下载、`lz4`、`fetch-stock`、`cargo build --workspace` 四步；`sync-upstream.yml` 观察第一次是否直接 no-op（lock 已等于 v0.5.1）。
6. **发布**：0.5.1 已发布三版（`v0.5.1-shennong.1`、`.2`、`.3`），发版流程见 `agent.md` §6；下个版本按同一流程走。
7. **上游继续演进**：0.5.1 之后的新提交走 `sync-upstream.yml`；补丁重生成后要重跑本机构建与镜像结构校验。

---

## 5. 构建环境（参考）

| 组件 | 版本 |
| --- | --- |
| 宿主 | Windows 10/11 + MSYS2 bash |
| Rust | 1.100.0 `1.100.0-x86_64-pc-windows-gnu`，target `aarch64-linux-android` |
| Android NDK | r29（29.0.14206865） |
| MinGW-w64 | gcc 16.2.0 + binutils 2.47 |
| lz4 | 1.10.0（PATH） |
| 原厂包 | `shennong-ota_full-OS4.0.2.0.XNBCNXM-user-16.0-e8ac729fa5.zip`（7.56 GB，阿里云 OSS 镜像） |

完整命令见 [`03-build.md`](03-build.md)；CI 的等价流程见 [`09-ci.md`](09-ci.md) 第 8 节。

---

## 6. 发布检查单

- [x] 镜像大小 104,857,600
- [x] 头部 v4 / kernel 0 / ramdisk 60,776,132
- [x] `system/bin/recovery`、`skyward/system-init`、`skyward/device.toml`、`skyward/MiSansVF.ttf` 存在
- [x] `skyward/kptools`、`skyward/kpimg`、`skyward/sukisu-nova.apk` 在 ramdisk 里（`assets/root/` 的三个资产）
- [x] 镜像 SHA-256 与构建记录一致（`f17efbb1…9293`）
- [x] 原厂 recovery 的 sha256 与配置 `[stock] recovery` 一致（`58e508fe…c987`）
- [x] `upstream.lock` = `43ec6da` / `v0.5.1`，`patches/` 9 个补丁与说明一致
- [x] `devices/shennong.toml` 的 `[device] version = "0.5.1-shennong.1"`
- [ ] 真机：刷入 / 触摸 / `/data` 解密 / user 0 CE / WLAN / 首页读数（未验证）
- [x] 一键 Root 镜像级离线校验（14 Pro 原厂 `boot.img` 上 `kptools -d/-p/-u` 通过）
- [ ] 一键 Root 真机写入 boot 并重启（未验证）
- [ ] 浏览器运行时下载与沙箱（未验证）
- [ ] 系统更新官方源联网（索引解析已离线核对，接口与设备端未验证）
- [ ] CI 首次真实运行（未验证）
- [x] `SHA256SUMS` 更新到 0.5.1
- [x] Release `v0.5.1-shennong.1`（已发布）
