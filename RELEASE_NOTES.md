# AviumUI 16.2.2 · OPPO Reno 标准版（OP46B1 / PCAM00）· 20261201

初代 OPPO Reno 标准版（骁龙 710，侧旋升降前摄）非官方构建，请勿刷入其他型号。

## 文件与校验

| 文件 | 大小 | SHA256 |
|---|---|---|
| `AviumUI-16.2.2-OP46B1-20261201-Unofficial.zip` | 1.74 GiB (`1,871,600,507 B`) | `067e3bde39d61e7fe82b59f346a9af7d6e696196d703c50d83586dd388353640` |
| `orangefox_OP46B1.img` | 64 MiB (`67,108,864 B`) | `985eb5d938300a125108015718a015b7a64fcd7fcd0f6453be35c8d183143cf3` |
| `AviumUI-16.2.2-OP46B1-20261201-patches.tar.gz` | 851 KB (`871,934 B`) | `9f2b85425eb47c7a7f0bce79eaa98935093f3265ecc5e5dca4cf2991d7ef66fe` |

## 本版说明

- **内核与分区**：Linux `4.9.337`，`/system` 采用 EROFS（LZ4HC），`/data` 为 F2FS + 高通 `fileencryption=ice` 硬件加密；内置 ReSukiSU v4.2.0、SUSFS v2.3.0、WireGuard、BBR 及纯内存 50% `zstd` zRAM。
- **核心功能**：SELinux Enforcing，后摄/升降前摄/后置闪光灯、指纹、Wi-Fi/蓝牙/NFC、GMS 动态开关（关闭时保留 Google WebView）、Feelime、InstallerX、Via 均已实机测试正常；内置对应新内核的 OrangeFox R12.0。
- **刷机提示**：底层需为 ColorOS 11.1（Android 11，推荐 `F.56`），已在 Android 11 底包第三方类原生上的机友无需退回官方系统；先刷 `orangefox_OP46B1.img` → **Wipe → Format Data** → 刷入主包即可。

## 已知限制

1. 设锁屏密码后，进 OrangeFox 无法直接解密浏览 `/data/media`（不影响 Sideload、OTA 和 Format Data，需要浏览存储时进 Rec 前临时取消锁屏密码即可）。
2. 系统设置内点「清除所有数据」进 OrangeFox 后不会自动抹机，请手动执行 **Wipe → Format Data**。
3. 本机为非 A/B 单槽位设备，OrangeFox 重启菜单里的槽位切换忽略即可。
4. 部分APP相机无法对焦。

## 开源与致谢

- 基于 **[OP46B1-Dev](https://github.com/OP46B1-Dev)** 的设备树与内核基础，感谢 AviumUI、LineageOS、OrangeFox、ReSukiSU、SUSFS 等开源项目。
- 完整内核源码：https://github.com/MenkyMeow/kernel_oppo_sdm710 （GPLv2）
- Recovery 设备树：https://github.com/MenkyMeow/twrp_device_oppo_OP46B1
