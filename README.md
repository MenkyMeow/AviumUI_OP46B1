# AviumUI 16.2.2 for OPPO Reno 标准版 (`OP46B1` / `PCAM00`)

本仓库为 **OPPO Reno 标准版（2019 初代，高通骁龙 710 / `sdm710`，代号 `OP46B1` / `PCAM00`）** 的非官方 **AviumUI 16.2.2** 发布、OTA 更新源与开源补丁仓库。

> **重要提示**：本包仅适用于初代 **OPPO Reno 标准版（`PCAM00` / `OP46B1`，侧旋升降前摄，骁龙 710）**，**不适用于** Reno 10 倍变焦版、Reno Z 或 Reno10 系列。

## 核心亮点

- **现代化的 `Linux 4.9.337` 内核**：
  - 向后移植现代 **EROFS（LZ4HC）** 只读压缩文件系统用于 `/system`，随机读更快、包体更紧凑（含内嵌 Recovery 整包仅 **1.74 GiB**）
  - 内置 **ReSukiSU v4.2.0 + SUSFS v2.3.0**（非 GKI 4.9 适配）
  - 内置 **WireGuard** 内核模块、**TCP BBR** 拥塞控制、**`close_range()` / `F_SEAL_FUTURE_WRITE`** 接口补全
  - 纯内存 **50% `zstd` zRAM**（零磁盘 swapfile，保护老机闪存）
- **真硬件加密 + SELinux Enforcing**：
  - 补回 `fscrypt v1` session keyring 平台兼容，完整支持高通 **`fileencryption=ice`** 硬件 FBE 加密
  - 全程 **SELinux Enforcing**，后置主摄、侧旋升降前摄、后置闪光灯、屏下光学指纹、Wi-Fi、蓝牙、NFC 等均已实机验证
- **AviumUI 16.2 完整体验 + 老机流畅度优化**：
  - 包含「Avium 绝招」、文件夹大小（大文件夹）、万象时钟、音乐锁屏、Avium 小组件、Android 16 彩蛋等
  - 禁用高负载实时高斯模糊，改用 **84% 纯透明卡片**，Launcher3 / 设置页动画丝滑不降频；防误触默认关闭（避免亮屏延迟），可按需手动开启
  - 内置 **核心 GMS 动态开关**（`系统 → 谷歌服务 → 启用 GMS 服务`），**关闭 GMS 时 Google WebView 仍始终保持可用**
  - 预装 **Via 浏览器**、**Feelime** 离线中文拼音输入法、特权版 **InstallerX** 安装器，保留原生电话/信息/联系人/日历/Aperture 相机；默认国内 Captive Portal 检测源，已移除不安全的印度 eMudhra 根证书
- **内嵌定制 OrangeFox R12.0 (`fox_16.0`) Recovery**：
  - 刷机包内置适配新 4.9.337 EROFS 内核的 OrangeFox Recovery，全量刷机与 OTA 自动同步更新，无需担心被官方 Recovery 覆盖

## 下载与校验

请前往本仓库 [Releases 页面](https://github.com/MenkyMeow/AviumUI_OP46B1/releases) 下载最新版本：

| 文件名 | 大小 | SHA256 |
|---|---|---|
| `AviumUI-16.2.2-OP46B1-20261201-Unofficial.zip` | 1.74 GiB (`1,871,600,507 B`) | `067e3bde39d61e7fe82b59f346a9af7d6e696196d703c50d83586dd388353640` |
| `orangefox_OP46B1.img` | 64 MiB (`67,108,864 B`) | `985eb5d938300a125108015718a015b7a64fcd7fcd0f6453be35c8d183143cf3` |
| `AviumUI-16.2.2-OP46B1-20261201-patches.tar.gz` | 851 KB (`871,934 B`) | `9f2b85425eb47c7a7f0bce79eaa98935093f3265ecc5e5dca4cf2991d7ef66fe` |

## 刷机教程

### 底包要求
- 必须基于官方 **ColorOS 11.1 (`PCAM00_11.F.56_3560_202501091908`，Android 11)** 底包，且已解锁 Bootloader。

### 首次全新刷入步骤
1. 先在 Fastboot 刷入本发布提供的 `orangefox_OP46B1.img`（支持 EROFS 内核）：
   `fastboot flash recovery orangefox_OP46B1.img`
2. 重启进入 OrangeFox Recovery。
3. 执行 **Wipe → Format Data**（输入 `yes` 格式化 `/data` 分区，**请提前备份手机重要数据**）。
4. 通过 ADB Sideload 或推送到存储后，刷入 `AviumUI-16.2.2-OP46B1-20261201-Unofficial.zip`。
5. 刷完直接重启进入系统即可（首次开机约 1 分钟）。

## 已知限制与注意事项

1. **锁屏密码与 Recovery 解密**：设置锁屏 PIN/图案后，受高通旧版 Android 11 `keymaster@4.0` 与 Android 16 Recovery `keystore2` 兼容性限制，进入 OrangeFox 后无法直接解密浏览 `/data/media`。**ADB Sideload 刷包、OTA 更新、Format Data 均不受影响**；如需在 Recovery 浏览内置存储，进入前临时取消锁屏密码即可。
2. **系统内恢复出厂设置**：在系统设置点击“清除所有数据”重启进入 OrangeFox 后，因加密存储保护守卫不会自动执行清除，请在 Recovery 界面手动执行 **Wipe → Format Data** 后重启。
3. **非 A/B 单槽位机型**：OP46B1 为传统单槽位设备，OrangeFox 重启菜单中的槽位切换按钮忽略即可（误点不会变砖）。
4. **杜比音效**：未内置杜比全景声（原厂 `/vendor` 未提供兼容用户态库）；内核已内置 ReSukiSU，有需要可自行刷入兼容音效模块。

## 仓库目录说明

| 路径 | 说明 |
|---|---|
| `RELEASE_NOTES.md` | 详细版本发布说明 |
| `FINAL_REPORT.txt` | 真机全链路验收报告 |
| `repositories.txt` | 所有改动仓库清单与提交基线 |
| `patches/` | 全部脱敏后的纯文本系统/内核/Recovery 补丁（可直接用于复现构建） |
| `ota/ota.json` | 系统内置更新器（Updater）OTA 元数据 |

## 开源与致谢

- **特别致谢上游组织 [OP46B1-Dev](https://github.com/OP46B1-Dev)**（提供 OPPO Reno `OP46B1` 设备树、内核与 Recovery 基础维护，所有开源提交历史均完整保留）。
- 感谢 AviumUI、LineageOS、OrangeFox Recovery、ReSukiSU、SUSFS、Feelime、InstallerX-Revived 等开源项目与社区开发者。
- 完整内核源码仓库：https://github.com/MenkyMeow/kernel_oppo_sdm710 （基于 OP46B1-Dev，遵循 GPLv2）
- OrangeFox 设备树仓库：https://github.com/MenkyMeow/twrp_device_oppo_OP46B1 （基于 OP46B1-Dev）
- 本仓库代码与补丁遵循 [LICENSE](LICENSE)。
