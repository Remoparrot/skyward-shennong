# 构建

> 状态：**现行**
> 目标：从零在 Windows（MSYS2 bash）上构建出 `out/skyward-v0.3.1-shennong.2-OS4.0.2.0.XNBCNXM.img`。

---

## 1. 环境

| 组件 | 版本 / 路径 |
| --- | --- |
| 宿主 | Windows 10/11 + MSYS2 bash |
| Rust | 1.100.0 `1.100.0-x86_64-pc-windows-gnu`（`rust-toolchain.toml` 只钉 stable，`env.sh` 显式选 gnu 三元组） |
| Android NDK | r29（29.0.14206865），`export ANDROID_NDK=/path/to/android-ndk-r29` |
| MinGW-w64 | gcc 16.2.0 / binutils 2.47（`env.sh` 自动找 `/mingw64/bin`、`/d/msys2/mingw64/bin` 等） |
| lz4 | 1.10.0，必须在 `PATH` 上（打包器会调用） |
| 原厂包 | `shennong-ota_full-OS4.0.2.0.XNBCNXM-user-16.0-e8ac729fa5.zip`（7.56 GB） |

## 2. 命令

```sh
export ANDROID_NDK=/path/to/android-ndk-r29
export PATH="/path/to/lz4:$PATH"

scripts/bootstrap.sh          # 第一次：clone kirklin/skyward，检出 43ec6da，应用 patches/0001–0010（9 个）
scripts/build-pack.sh         # 宿主打包器
scripts/fetch-stock.sh        # 按 Range 从官方全量包取原厂 recovery（约 100 MB 分区，几分钟）
scripts/build-phone.sh        # 手机侧 skyward；读 [device] version → SKYWARD_VERSION
scripts/build-system-init.sh  # 手机侧 system-init（静态）
scripts/build-image.sh        # 打整分区镜像
scripts/verify-image.sh out/skyward-v0.3.1-shennong.2-OS4.0.2.0.XNBCNXM.img
```

`fetch-stock.sh` 默认写到 `stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img`，并核对 `devices/shennong.toml` 里 `[stock] recovery` 的 sha256。

## 3. 构建判定（缺一不可）

- 镜像 **正好 104,857,600 字节**；
- 头部 `header v4  kernel 0 bytes  ramdisk 48,634,892`（ramdisk 数字随代码变化，以实际为准）；
- ramdisk 里有 `system/bin/recovery`（8 MB 级 aarch64 PIE）、`skyward/system-init`、`skyward/device.toml`、`skyward/MiSansVF.ttf`；
- 镜像内 `system/bin/recovery` 的 sha256 与 `build/phone/aarch64-linux-android/release/skyward` 一致；
- `skyward/device.toml` 与 `devices/shennong.toml` 一致；
- `verify-image.sh` 四项条目检查全过。

## 4. 版本从哪来

`build-phone.sh` 从 `CONFIG`（默认 `devices/shennong.toml`）的 `[device] version` 取字符串，`export SKYWARD_VERSION=...`；`skyward-info` 用 `option_env!("SKYWARD_VERSION")` 读取，编进 `VERSION`。所以：

- 改显示版本只改 `devices/shennong.toml`；
- 不要用改 Cargo 包版本的方式改显示版本（`0006` 只负责包版本，显示版本另有来源）；
- 改了 `[device] version` 后要**重编 skyward 再重打镜像**，否则镜像里还是旧字符串。

## 5. 可复现性

- 上游固定由 `upstream.lock` 的 `commit=` 决定（当前 `43ec6da`，v0.5.1）；`bootstrap.sh` 默认读它；
- 补丁按 `patches/*.patch` 文件名序号应用，`bootstrap.sh` 会 `git apply --check` 再 apply；共 9 个，编号 `0001`–`0010`，`0005` 为空号；
- lock 与补丁必须成对更新：换 lock 时先 `rm -rf vendor/skyward`，否则旧工作树会把新补丁打歪；
- `vendor/skyward/` 不进 git；每次会话的重建都从补丁来，避免「直接改 vendor 后发版」；
- `build/`、`out/`、`stock/*.img` 都在 `.gitignore`。

## 6. Windows 坑

- `env.sh` 把 `TMPDIR` / `TEMP` / `TMP` 指到仓库 `tmp/`：这台机器 `%TEMP%` 不可写，`dlltool` 会莫名失败；
- 宿主必须用 `x86_64-pc-windows-gnu` 工具链（msvc 缺 `link.exe`）；
- `adb push` 的目标路径在 MSYS bash 里要写 `//tmp/...`，否则被转换成 Windows 路径（实测踩过）；
- `fastboot` / `adb` 走 USB；线材或口不稳时会报 `Too many links`，换口/重插即可，和镜像无关。

## 7. 清理重建

```sh
rm -rf vendor/skyward build out
scripts/bootstrap.sh
```

`stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img` 可以保留，不用每次重下。
