# 原厂 recovery

构建需要 shennong（Xiaomi 14 Pro）在 `OS4.0.2.0.XNBCNXM` 下的**原厂 recovery 整分区镜像**：

| 项 | 值 |
| --- | --- |
| 路径 | `stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img`（不进 git） |
| 大小 | 104,857,600 字节 |
| SHA-256 | `0ddad0fac950690b28ca59cf35f9d4d3087c2236e015aa523073b2de9b7824f0` |
| 来源 | `shennong-ota_full-OS4.0.2.0.XNBCNXM-user-16.0-e8ac729fa5.zip`（7.56 GB） |

## 方式 A：脚本按需取（推荐）

```sh
scripts/build-pack.sh    # 先有打包器
scripts/fetch-stock.sh
```

`skyward-pack stock` 读 `devices/shennong.toml` 的 `[stock]`，按 HTTP Range 只下载 recovery 分区那一段，核对 SHA-256 后写到 `stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img`。

官方全量包在这个底包上的可下载地址（阿里云 OSS 镜像，参考 `devices/shennong.toml` 的 `[stock] package`）：

```
https://bkt-sgp-miui-ota-update-alisgp.oss-ap-southeast-1.aliyuncs.com/OS4.0.2.0.XNBCNXM/shennong-ota_full-OS4.0.2.0.XNBCNXM-user-16.0-e8ac729fa5.zip
```

## 方式 B：从 Release 下载

从本仓库 Releases 下载 `recovery-stock-OS4.0.2.0.XNBCNXM.img`，重命名：

```sh
mv recovery-stock-OS4.0.2.0.XNBCNXM.img stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img
sha256sum stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img
```

## 方式 C：自己从官方全量包抽

不推荐——payload 的 extent 是块号，自己写脚本容易错。如果一定要做：

1. 下载官方全量包；
2. 解析 `payload.bin` 的 manifest，找到 `recovery` 分区；
3. 按 `offset = block * block_size`、`length = num_blocks * block_size` 读取；
4. 核对 SHA-256 必须等于上表。

## 注意

- 不要用别的底包（OS3.0.308 / OS4）的 recovery；服务路径、VINTF、AVB footer 都可能不同；
- 不要把 `stock/*.img` 提交到 git（`.gitignore` 已覆盖）；
- 回滚时刷的就是这个文件：

  ```sh
  fastboot flash recovery_b stock/shennong-OS4.0.2.0.XNBCNXM/recovery.img
  ```
