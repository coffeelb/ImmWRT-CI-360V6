# ImmWRT-CI-360V6

## 支持机型

调用共用核心 [`WRT-CORE.yml`](.github/workflows/WRT-CORE.yml)，基于 [`LiBwrt/LibWrt`](https://github.com/LiBwrt/LibWrt)（`25.12-nss` 分支）编译，产物自动发布至 Releases：

| Workflow | 配置文件 | 目标设备 | 硬件与上游说明 |
|---|---|---|---|
| `360V6` | `Config/360V6.txt` | QIHOO 360V6 | `qihoo_360v6`（`qualcommax/ipq60xx`），IPQ6000/6018、512MB RAM、`ipq-wifi-qihoo_360v6`，Linux 6.12 + NSS 硬件卸载（默认 `NSS 11.4`） |

> 上游 `target/linux/qualcommax/Makefile` 与 `target/linux/qualcommax/ipq60xx/target.mk` 的 `DEFAULT_PACKAGES` 会自动并入 NSS 相关内核模块、`ath11k-firmware-ipq6018`、`nss-firmware-ipq60xx` 与 `wpad-openssl`，设备定义自动并入 `ipq-wifi-qihoo_360v6`；`Config/360V6.txt` 默认关闭 `CONFIG_TARGET_ROOTFS_INITRAMFS` 与 `CONFIG_PACKAGE_luci-app-cpufreq`。

---

## 默认信息

| 项目 | 默认值 |
|---|---|
| 管理地址 | `192.168.6.1` |
| 主机名 | `ImmortalWrt` |
| 登录密码 | 无（空密码） |
| 界面主题 / 语言 | `bootstrap` / 简体中文（`zh_Hans`） |
| 时区 | `Asia/Shanghai` |
| CPU 默认调频 | `schedutil`（`Scripts/Handles.sh` 将 `pbuf.uci` 中的 `performance` 改为 `schedutil`） |

---

## 致谢

- [`VIKINGYFY/CloseWRT-CI`](https://github.com/VIKINGYFY/CloseWRT-CI) — 本仓库 CI 框架上游
- [`LiBwrt/LibWrt`](https://github.com/LiBwrt/LibWrt) — Qualcomm IPQ 系列 OpenWrt/ImmortalWrt NSS 上游源码（`25.12-nss`）
- [`laipeng668/nss-packages`](https://github.com/laipeng668/nss-packages) — NSS 硬件卸载相关软件包
- [`VIKINGYFY/packages`](https://github.com/VIKINGYFY/packages) — `luci-app-wolultra`

## License

[MIT](./LICENSE)
