# 版本记录

> 状态：**现行**
> 只追加，不改写旧条目。顶部是最新版本。

---
## v0.5.1-shennong.1（2026-12-05）

**主题：页内 WebRTC —— 云·原神在这个 recovery 的浏览器里可以直接玩。**

| 项 | 值 |
| --- | --- |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` |
| 大小 | 104,857,600 字节 |
| SHA-256 | `97b2145ac0e129c4c443765249e5b331d09ef683aebf3d2b0f7a2b006e31f46c` |
| ramdisk | 61,969,992 字节（LZ4） |
| 内含 skyward | 11,918,632 字节 |
| runtime | `runtime-v1.5.8`（首次打开浏览器时下载，约 61.9 MB） |

- **云·原神能进游戏**：TLS 信令、SDP、ICE、DTLS、H.264 全链路打通，真机进入游戏内蒙德场景（UID 263814585），连续操作两分钟以上不掉线。
- **三处必要修复**（都在重新编译的 `libWPEWebKit` 里）：① 强制 `bundle-policy=max-bundle`，否则 answer 不带 `a=group:BUNDLE`，ICE 聚合必然失败；② 运行时新增 `libforcectl2.so`，把 libnice 的 `controlling-mode` 钉在 TRUE（WebKit 不设置角色；不钉会与同样自认 controlling 的对端反复 487 冲突）；③ answer 的 `m=video` 按 offer 的 rtpmap/fmtp 自带 H.264 偏好（原来为空或只有 H.265，服务器因此不发流）。
- **runtime 1.5.8**：容器 240,725,909 字节 / sha256 `70c26a23…15be` / 464 条目；`zstd -19` 后 61,915,813 字节 / `36bb30c2…2a3a`。
- 构建与补丁：`crates/skyward/src/browser.rs` 的 runtime 常量换到 1.5.8；`crates/skyward-browser/src/sandbox.rs` 的 `LD_PRELOAD` 加 `libforcectl2.so`；补丁 0006/0007/0009/0010 按当前树重生成。

---


## v0.5.1-shennong.1（2026-12-03）

**主题：浏览器顶栏按参考图重做、自动隐藏、中文拼音输入法、网页内输入路由、Root 模块管理。**

| 项 | 值 |
| --- | --- |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` · 104,857,600 字节 |
| SHA-256 | `0d60a70edded17d727c7cd52f4433a1c8176d5e1ecb0cc99e219f79a0eeb332e` |
| ramdisk | 60,834,425 字节（LZ4） |
| 内含 skyward | 11,906,720 字节 · `8240e0aa57bd819649dd88bb811108fabddeb046f83ceb2a82925a4c85320b09` |
| 内含 system-init | 1,050,216 字节 · `b13d3e2d4e2ba0b065004a2ab76e313e9bef325a4c2f49e79fe8f88cfdfbd177` |
| 真机 | ⏳ 未上机：构建时 14 Pro 14:04 起离线，onyx 无设备 |

- **浏览器顶栏重做**（`pages.rs::web`、`widgets.rs::web_mark`）：浅灰通栏（状态栏同色）+ 六个白色圆角方块按钮（`×`、`‹`、`›`、刷新、下载、键盘）+ 中间浅灰地址栏；图标全部用 Canvas 向量绘制，不依赖图标字体；`‹`/`›` 方向此前画反，本次修正。
- **自动隐藏**：`input.rs` 在 `WebTouch` 按下时收栏并让地址栏失焦；点顶部 22 dp 热区（`Action::WebBar`）再出；收栏时页面不位移。
- **中文输入法**（新 `crates/skyward-ui/src/pinyin.rs`，46,914 B / 408 音节 / 12,988 字）：键盘上方候选条并列前 8 个，空格提交首选，底行 `中`/`abc` 切换（`Cap::Ime`），数字标点直通；`app/act.rs` 的 `ime_key`/`ime_took` 负责组串与提交。
- **网页内输入**：`WebOut::Key(char)`（`skyward-browser` 的 `Out::Key`）把按键送进引擎；`Event::Keyboard{show,purpose}` 命中时 `web_keyboard` 把焦点交给页面并弹出键盘，地址栏不再截走输入。
- **Root 模块管理**：新 `crates/skyward/src/root_modules.rs` 读 `/data/adb/modules`（`module.prop` 的 `name`/`version`、`disable`/`remove` 标记），新 `crates/skyward-ui/src/app/root_modules.rs` + `pages::root_modules` 出页面，入口在「高级」页；开关写入或删除 `disable` 文件。没有模块时给空状态而不是报错。
- **性能**：`App::web_frame_copied` 复用引擎帧缓冲（不再每帧 `to_vec()` 9 MB）；上屏节流 33 ms → 16 ms；`ui.rs` 每 2 s 打印 `frames … draw … ms, present … ms` 与 `web fps`。
- **补丁**：`0006-ui`（新增 `pinyin.rs`、`app/root_modules.rs`、`lib.rs`、`term.rs`）与 `0007-runtime`（新增 `skyward/src/root_modules.rs`）重新生成；干净 `43ec6da` worktree 按序应用 9 个补丁，与工作树 14,721 个文件逐个比哈希 `different 0`。

---

## v0.5.1-shennong.1（2026-12-03 凌晨）

**主题：修「一键 Root 后 SukiSU Nova 管理器不出现」（`/data/app` 写入链路）。**

| 项 | 值 |
| --- | --- |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` · 104,857,600 字节 |
| SHA-256 | `374213ca509532e02bcc46ec19b9e29f9273c775187cf81332fa859f13ef73ad` |
| ramdisk | 60,776,939 字节（LZ4） |
| 内含 skyward | 11,807,232 字节 · `61fff2fa5170fc96f7ab3b81b4f995ff53e993495e0efc321a0628d8cae1a954` |
| 内含 system-init | 1,050,216 字节 · `b13d3e2d4e2ba0b065004a2ab76e313e9bef325a4c2f49e79fe8f88cfdfbd177` |
| 真机 | ⏳ 未上机：构建时两台设备都不在 |

- **管理器写进 `/data/app` 的三处修正**（`crates/skyward/src/root.rs`）：`security.selinux` 标签按 C 字符串带 `\0` 写入（`setfilecon` 的写法；此前不带终止符，部分内核直接拒绝）；`~~<stage>` 与 `<包名>-<code>` 两个目录补上 `system:system` 属主与 `apk_data_file` 标签（此前只有 `base.apk` 有）；写完 `fsync` `/data/app` 父目录并把三个条目读回校验。
- **Root 流程更稳**：装管理器前 `/data` 没打开时先用解密页同一套逻辑自动开；管理器装失败不再把整次 Root 判失败，结果页写明原因，之后可再点「安装 SukiSU Nova 管理器」重试。
- **键盘长按删除**：行为不变（按住 ≥500ms 松手清空当前输入框，短按删一个字符），补两个单测（`a_held_delete_key_empties_the_field_it_types_into` / `a_tapped_delete_key_still_takes_one_character`）。
- **浏览器**：与 `.4` 相同（AERA WPE；运行时首次打开下载 52,805,378 字节）。
- **补丁**：`0006-ui`（多 `entry.rs` 单测）与 `0008-root`（本轮修正）重新生成；干净 `43ec6da` worktree 按序应用 `apply_fail=0`，与工作树逐文件比对 `missing 0 / different 0`。

---

## v0.5.1-shennong.1（2026-12-02 深夜）

**主题：浏览器下载列表与日志、键盘长按删除清空输入。**

| 项 | 值 |
| --- | --- |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` · 104,857,600 字节 |
| SHA-256 | `f17efbb16a37231b191d23248729d5ca5def3ccb7378ed33705d0e44fe759293` |
| ramdisk | 60,776,132 字节（LZ4） |
| 内含 skyward | 11,806,304 字节 · `f214e60f9b7530a011aef8d659fb363773d4e9784166535675dc47626a80eba8` |
| 内含 system-init | 1,050,216 字节 · `b13d3e2d4e2ba0b065004a2ab76e313e9bef325a4c2f49e79fe8f88cfdfbd177` |
| 真机 | ⏳ 未上机：14 Pro 于 22:12 掉电离线，本版只做了构建与镜像结构校验 |

- **Wi-Fi shim 打包修复**：onyx 的 `[wlan] preload = "/skyward/wpa-aidl-shim.so"` 依赖的 shim 之前没被 `--extra` 打进镜像，wpa_supplicant 起不来、Wi-Fi 打不开；本版打包已带上（5,312 B，镜像内 `skyward/wpa-aidl-shim.so`）。
- **浏览器下载列表**：引擎上报的下载现在显示在浏览器页底部浮层（最新两条：文件名、进度、已下载/总大小），还在下载的可点「取消」，取消请求经 `Out::CancelDownload` 交给 worker。
- **浏览器日志**：runtime 解包、引擎启动与失败、每个下载的结束都写 `/sdcard/Skyward/browser.log`（同时写内核日志），对齐 fuxi 版行为，便于现场排障。
- **键盘长按删除**：删除键按住 ≥500ms 松手会清空当前输入框（短按仍只删一个字符），覆盖搜索、解密、锁屏、改名、WLAN、下载、浏览器地址、自定义源等所有输入页；实现在 `Touch::Up` 按 `Drag::Press.at` 计时，新增 `Action::ClearTyping`。
- **补丁**：9 个补丁重新生成（总 1,201,936 B），干净 `43ec6da` worktree 按序应用 `apply_fail=0`，与工作树逐文件比对 `missing 0 / different 0`。

---

## v0.5.1-shennong.1（2026-12-02）

**主题：版本号改由设备配置在运行时提供（修 .2 显示成 .1 的问题）。**

| 项 | 值 |
| --- | --- |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` · 104,857,600 字节 |
| SHA-256 | `442f1ebaf4802903871a3fccf34cba1955c1ef9cfb09a65af1c40a23d584ffa4` |
| ramdisk | 60,768,941 字节（LZ4） |
| 内含 skyward | 11,802,848 字节 · `43f11d8b266c2bff0c73414453c842ee1648612c1024be93c8c631463f6fcb15` |
| 内含 system-init | 1,050,216 字节 · `b13d3e2d4e2ba0b065004a2ab76e313e9bef325a4c2f49e79fe8f88cfdfbd177` |
| 真机 | ✅ 同源 .2 已在 14 Pro 验证浏览器 / Root / 系统更新；.3 只改版本号来源与配置读取 |

- **根因**：`crates/skyward-info` 的 `VERSION` 取自 `env!("CARGO_PKG_VERSION")`，而 `.2` 构建时 workspace 的 `Cargo.toml` 仍是 `0.5.1-shennong.1`，于是关于本机与 Skyward 更新页都把当前版本显示成 `.1`，并永远提示有 `.2` 新版本。
- **修法**：`[device] version` 改由运行时配置提供——`skyward-config` 新增 `Device::version`，`DeviceInfo` 增加 `skyward_version`，关于页 / Skyward 更新页 / 规格页改读它；GitHub 检查（`Task::CheckSkyward`）也把 `[device] version` 当作「本机版本」参与 semver 比较。这样同一份二进制放进 shennong 与 onyx 镜像会各自显示正确版本。
- **兼容**：`[device] version` 为空时回退到 crate 版本，旧配置不会编译或运行失败。

---

## v0.5.1-shennong.1（2026-12-02）

**主题：浏览器上真机（紧凑自隐顶栏 / 中文与字体 / fuxi 的 hook）；一键 Root 改为 init_boot 优先的 KernelSU LKM。**

| 项 | 值 |
| --- | --- |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` · 104,857,600 字节 |
| SHA-256 | `23c5f16d5a1b0a48aa464de40a37b97c1ce18b2077bdb9cd9e4772797ae847bf` |
| ramdisk | 60,767,304 字节（LZ4） |
| 内含 skyward | 11,801,552 字节 · `799a720f9b57bd5d40b48c780b140594e368939f8cc64f98f35291a701bfc934` |
| 内含配置 | `devices/shennong.toml`（`version = "0.5.1-shennong.1"`） |
| 底包 | OS4.0.2.0.XNBCNXM（Android 16） |
| 原厂 recovery | `0ddad0fac950690b28ca59cf35f9d4d3087c2236e015aa523073b2de9b7824f0` |

### 新增（用户可见）

- 浏览器页改为覆盖式紧凑顶栏（× / ‹ / › / 地址栏 / 刷新）：手指落到页面即收起，点顶部 26dp 条再出现；页面满宽，键盘不再把页面压成窄条；
- 画面更新限制在 30fps、只画最新一帧：空闲 CPU 从约 35% 降到 3.5%；
- 移植 fuxi（小米 13）浏览器内嵌的 `libskyward_wpe_hook.so`：移动 UA、导航转下载；镜像新增 `skyward/libskyward_wpe_hook.so`（5,200 B）；
- MiSans 字体绑进 jail，中文页面不再豆腐块；
- 一键 Root：有 `init_boot` 分区的机型默认走 KernelSU LKM（从管理器 APK 解出 ksud 3.0.0 → `ksud boot-patch` → 校验 `kernelsu.ko` → 写回并回读），无 init_boot 的机型保留 KernelPatch。

### 真机

- 14 Pro 已刷入本版：Bing 正常打开、触摸滚动、收/显顶栏、中文显示均通过；Root 的 LKM 写入与内核加载此前已在 14 Pro 跑通（SukiSU Nova 显示 LKM / 工作中），应用 su 授权仍在验证；
- onyx 未刷入（无设备）。

### 已知问题

- 浏览器下载事件能收到，但下载文件在浏览器关闭后会被 worker 清理，尚无下载列表页；
- hook 的 UA 固定为小米 13（2211133G），14 Pro 上机型串不真实；
- 真机只覆盖浏览器，其余功能未逐项复验。

---

## v0.5.1-shennong.1（2026-12-02）

**主题：整条线迁到上游 0.5.1（`43ec6da`），补丁换代；新增一键 Root、WPE 浏览器、系统更新与安装页改进。**

| 项 | 值 |
| --- | --- |
| 镜像 | `out/skyward-v0.5.1-shennong.1-OS4.0.2.0.XNBCNXM.img` · 104,857,600 字节 |
| SHA-256 | `6665f1a6c20aba3f16b3f3ddba46e3f3e33862bef2acf86256b3ec4a60f213ff` |
| ramdisk | 60,740,278 字节（LZ4） |
| 内含 skyward | 11,766,176 字节 · `033e472519add337d2a020d2a5bc377cc6871db7205d78eca465b77f9fd6a9ef` |
| 内含 system-init | 1,050,216 字节 · `23c857770ef035ebb6ccdd99ecd44cc2cb46f896035616dee1f2785b043bfe73` |
| 内含配置 | `devices/shennong.toml`（`version = "0.5.1-shennong.1"`） |
| 底包 | OS4.0.2.0.XNBCNXM（Android 16） |
| 原厂 recovery | `0ddad0fac950690b28ca59cf35f9d4d3087c2236e015aa523073b2de9b7824f0` |
| 上游 | `kirklin/skyward` @ `43ec6da`（v0.5.1）+ 9 个补丁（`0001`–`0010`，无 `0005`） |

### 新增（用户可见）

1. **一键 Root（SukiSU Nova + KernelPatch）**：安装页二级界面「Root」。recovery 内用 `kptools` 给当前槽位 boot 打 KernelPatch、备份原 boot、生成 superkey，并把 SukiSU Nova 管理器装到 `/data/app`。无损、可移除；用法与风险见 [`08-root.md`](08-root.md)；
2. **浏览器**：主界面「下载」下面新增「浏览器」页；WPE WebKit 运行时**首次使用时下载**（约 52.8 MB，`Remoparrot/skyward-shennong` 的 `runtime-v1.5.6` release，`runtime.zst` 52,805,378 字节 · `7ebfb25d16daf1c4fec38fb331e96698bf240f88753da81dd37b50b46eff6410`），跑在 uid 99090 的沙箱 worker 里；
3. **系统更新**：默认按机型读小米官方卡刷包（官方更新接口，失败回退 `mirom.ezbox.idv.tw` 索引）；支持自定义下载源（`/data/skyward/update-source.txt`，`/data` 未解密时 `/cache/skyward/update-source.txt`），下载完成直接进安装；
4. **安装页**：刷入中可以退出页面、后台继续；屏幕顶部常驻进度条（点击回到对应页面）；进度卡下面滚动显示日志（`update_engine` 日志优先）；刷入期间禁用关机 / 重启 / 切换系统；
5. **安装进度口径**：改用上游按块去重计数（`Followed`），Verifying / Finishing 阶段不再显示 100%，100% 只在结束时出现（这条在 onyx 上是「卡 100% 不真正刷入」的修复，shennong 同源）；
6. **CI**：`release.yml` 与 `sync-upstream.yml` 按新基线更新；本机没有 GitHub Actions 执行记录，两个工作流**从未端到端跑通**。

### 升级 / 破坏性变化

- **补丁系列换代**：旧的 8 个 0.3.1 补丁（0001–0008，WLAN / haptics / UI / 库顺序那套）全部作废，换成 9 个（编号 `0001`–`0010`，**跳过 0005**），说明见 [`patches/README.md`](../patches/README.md)；
- **`upstream.lock` 改为 `commit=43ec6da` / `version=v0.5.1`**：`vendor/skyward` 里的旧标记会对不上，升级时要 `rm -rf vendor/skyward` 重新 `bootstrap.sh`；
- **镜像变大**：ramdisk 48,634,892 → 60,740,278 字节（`assets/root/` 三个 root 资产、浏览器宿主与新的 UI 代码）；`scripts/build-image.sh` 增加了三个 root 资产的 extra 项；
- **旧镜像仍是唯一真机验证过的版本**：`v0.3.1-shennong.2`（镜像 `939ac159…`）保留在 Releases，本版未刷机。

### 未验证

- 真机刷入；触摸 / `/data` 自动解密 / user 0 CE / WLAN / 首页读数在 0.5.1 UI 重构后的表现；
- 一键 Root 的真机 boot 写入与重启（离线 `kptools -d/-p/-u` 已通过，见 [session](sessions/2026-12-02-upstream-0.5.1.md) §6；`init_boot.img` 只到 `State::Unsupported`，`kernel_size=0`）；
- 浏览器运行时首次下载、沙箱启动、`blit_argb` 上屏与触摸映射；
- 系统更新官方接口（含 mirom 回退索引）与自定义源的两种路径；
- 安装页后台刷入、顶部进度条、滚动日志、刷入期间按钮禁用；
- CI 首次真实运行。

### 已知问题

- 本版 `SHA256SUMS` 已是 0.5.1 条目，镜像已随 `v0.5.1-shennong.1` 发布；
- ramdisk 905 个 cpio 条目；内含 `system/bin/recovery` 11,766,176 字节（`033e4725…a9ef`）与 `skyward/system-init` 1,050,216 字节（`23c85777…e73`）；
- 14 Pro 的 `boot.img` 样本已在本机（`D:\dsh-workspace\stock\shennong-OS4.0.2.0.XNBCNXM\`），离线打过补丁并还原；差真机写入与重启；
- 宿主机无 GitHub 直连（源码走 gh-proxy），本机无 `npx`。

---

## v0.3.1-shennong.2（2026-11-20）

在线更新仓库改到本仓库：14 Pro 只从 `Remoparrot/skyward-shennong` 的 Release 取 `recovery.img`，不会再去上游或 onyx 的仓库拿别的设备镜像。

`v0.3.1-shennong.1` 的 `devices/shennong.toml` 没有 `[update] skyward`，按上游代码默认查询 `kirklin/skyward`（旧文档曾写作 onyx，实际不是）；本版显式写死本仓库。

| 项 | 值 |
| --- | --- |
| 镜像 | `recovery.img` · 104,857,600 字节 |
| SHA-256 | `939ac15919c39dc702f0c4a1ba9067375654adbd6f6280b77c4318ca499194c3` |
| ramdisk | 48,634,892 字节（LZ4）· 903 个 cpio 条目 |
| 内含 skyward | 9,021,808 字节 · `cb70f427b250a97fa4dca3519eebf34ccd083824a4c14b396d834b00b1268034` |
| 内含配置 | `devices/shennong.toml`（`version = "0.3.1-shennong.2"`；`[update] skyward = "Remoparrot/skyward-shennong"`） |
| 底包 | OS4.0.2.0.XNBCNXM |
| 原厂 recovery | `0ddad0fac950690b28ca59cf35f9d4d3087c2236e015aa523073b2de9b7824f0` |

### 变更

- `devices/shennong.toml`：新增 `[update] skyward = "Remoparrot/skyward-shennong"`；`[device] version` 升到 `0.3.1-shennong.2`；
- 其余代码与 v0.3.1-shennong.1 相同，只重编 skyward 让版本号和新配置进镜像；
- `SHA256SUMS` / README / 状态文档同步到 .2。

### 真机验证（14 Pro，2026-11-20）

- `fastboot flash recovery_a`、`fastboot flash recovery_b` + `fastboot reboot recovery`；
- `dmesg`：`shennong 0.3.1-shennong.2 recovery up`；
- 镜像内 `/skyward/device.toml`：`[update] skyward = "Remoparrot/skyward-shennong"`；
- 镜像 104,857,600 字节，`skyward-pack list` 903 条；镜像内 `system/bin/recovery` 的 sha256 与构建产物一致。

### 未验证

- 在线更新页面的实际点按、下载与回刷；
- 安装整包 / 双系统 / 备份恢复 / MTP 与 .1 相同，未修（A/B 整包装到另一槽仍会报错误 7）。

---

## v0.3.1-shennong.1（2026-11-19）

首个可刷的 Xiaomi 14 Pro（shennong）版本，基于上游 Skyward v0.3.1（`bd34c05`）。

| 项 | 值 |
| --- | --- |
| 镜像 | `recovery.img` · 104,857,600 字节 |
| SHA-256 | `e661d91741689cb10ed7f57df0a2771e3b3f6ca35c1ab38dcf02ef58f31fe2fd` |
| ramdisk | 48,632,517 字节（LZ4）· 903 个 cpio 条目 |
| 内含 skyward | 9,018,224 字节 · `17b4ea6243cc4215d6da2c177f0180bcaa1e2aa778ab7b5e1c6b07d3bd1b276a` |
| 底包 | OS4.0.2.0.XNBCNXM |
| 原厂 recovery | `0ddad0fac950690b28ca59cf35f9d4d3087c2236e015aa523073b2de9b7824f0` |

### 新增

- `devices/shennong.toml`：Goodix 触摸、`qca_cld3_kiwi_v2` + `cnss2`、`qcom-hv-haptics`、备份跳过 `/data/extm`；
- 补丁 0008：库顺序（VNDK 在安装系统库之前）、`[device] version`、`SKYWARD_VERSION`、文件管理放首页设备卡片；
- 构建脚本支持 `CONFIG` 与按设备版本号（`build-phone.sh` 读 `[device] version`）。
- 分区工具：安装页「分区」，A/B 分区合并成一项 + 槽位页 + 提取 / 刷入 + 分区搜索；长列表按需绘制；
- Root 模块管理：首页「安装」下面，读 `/data/adb/modules` 并开关模块；
- 文件管理入口移到首页设备卡片内、读数条正下方。

### 修复

- `qseecomd` 因 `libdmabufheap.so` 解析到安装系统副本、连带缺 `libandroidicu.so` 而每秒退出，导致密钥链断、`/data` 解不开；
- 关于本机显示 onyx 版本号（改为按设备配置显示）；
- 文件管理入口不在首页（改为设备卡片内、读数条正下方）。

### 真机验证（14 Pro，b 槽）

- 通过 `fastboot flash recovery_b` + `fastboot reboot recovery` 进入 Skyward；
- `/data` 自动解密，user 0 CE 打开，`/sdcard` 与 `/data/media/0` 可读；
- 密钥服务：qseecomd / ssgtzd / keymint / hwservicemanager / gatekeeper / boot 全部在跑；
- WLAN：2.4 GHz 自动连接；5 GHz `CMCC-A9s7-5G` 5260 MHz / 160 MHz 连接成功；
- 锁屏（电源键息屏再点亮，滑动解锁）、文件管理、首页读数、终端、版本号。

### 未验证 / 已知限制

- 安装整包 / 备份 / 恢复 / MTP / 双系统 / fastbootd / AVB 页 / 双击亮屏 / 振动听感 / 数字密码键盘 / user 999；
- 在线更新仍指向 onyx 仓库，14 Pro 上不要使用；
- KernelSU root 未做（init_boot 机型，需单独 patch）。

### 回滚

```sh
fastboot flash recovery_b recovery-stock-OS4.0.2.0.XNBCNXM.img
```
