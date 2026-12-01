# AviumUI 16.2.2 for OPPO Reno (OP46B1 / PCAM00)

初代 **OPPO Reno 标准版**（骁龙 710，`PCAM00` / `OP46B1`，侧旋升降前摄）的非官方 AviumUI 16.2.2 发布页与补丁仓库。

> 注意：仅适配初代 OPPO Reno 标准版（`PCAM00` / `OP46B1`），**不要**给 Reno 10 倍变焦版、Reno Z 或 Reno10 系列刷入。

## 主要改动

- **内核（Linux 4.9.337）**：合入 EROFS（`/system` 改用 LZ4HC 压缩）、ReSukiSU v4.2.0、SUSFS v2.3.0、WireGuard、TCP BBR，补齐 `close_range()` / `F_SEAL_FUTURE_WRITE`，默认纯内存 50% `zstd` zRAM（无磁盘 swap）。
- **加密与安全**：补回 `fscrypt v1` keyring 兼容，正常启用高通 `fileencryption=ice` 硬件加密；SELinux Enforcing，后摄、升降前摄、闪光灯、屏下指纹、Wi-Fi/蓝牙/NFC 均已实机测通。
- **系统调整**：移植 AviumUI 16.2 特性（大文件夹、万象时钟、音乐锁屏、Avium 绝招等）；关闭实时高斯模糊改用纯透明背景以减少老机掉帧；默认关闭防误触；内置核心 GMS 动态开关（关闭时 Google WebView 仍保持可用）；默认国内网络连通性检测源；预装 Via、Feelime 拼音、InstallerX，保留原生电话/信息/联系人/日历/Aperture 相机；已移除 eMudhra 根证书。
- **Recovery**：ROM 包内直接集成适配新内核的 OrangeFox R12.0（`fox_16.0`），刷包和 OTA 会自动同步。

## 下载

前往 [Releases](https://github.com/MenkyMeow/AviumUI_OP46B1/releases) 获取最新版刷机包、独立 Recovery 镜像和完整源码补丁。

## 刷机方法

- **底包**：底层需为 ColorOS 11.1（Android 11，推荐 `PCAM00_11.F.56_3560_202501091908`）并已解 BL。如果当前已经在基于 Android 11 底包的 LineageOS 或其他第三方类原生上，**不用退回官方系统**，直接按下面步骤刷就行（停留在 ColorOS 6/7 的需要先升级底包）。
- **步骤**：
  1. Fastboot 刷入本次发布的 `orangefox_OP46B1.img`：`fastboot flash recovery orangefox_OP46B1.img`
  2. 进 OrangeFox，选 **Wipe → Format Data**（注意提前备份数据）
  3. 用 ADB Sideload 或本地存储刷入 `AviumUI-16.2.2-OP46B1-20261201-Unofficial.zip`
  4. 重启进系统

## 已知问题

- 设了锁屏密码后，进 OrangeFox 无法直接解密浏览 `/data/media`（老 `keymaster@4.0` 限制）。不影响 Sideload 刷包、OTA 和 Format Data；真要进 Rec 拷文件的话，进之前先临时取消锁屏密码就行。
- 系统设置里点「清除所有数据」重启进 OrangeFox 后不会自动开抹，需要手动在界面里点一下 **Wipe → Format Data**。
- 本机不是 A/B 分区，OrangeFox 重启菜单里的槽位切换按钮无视即可，误点不会变砖。
- 未内置杜比音效（原厂 `/vendor` 里没有对应的用户态库），有需要可以用自带的 ReSukiSU 刷模块。

## 源码与致谢

- 上游基础维护：**[OP46B1-Dev](https://github.com/OP46B1-Dev)**（设备树、内核与 Recovery 基础均来自 OP46B1-Dev，提交历史完整保留）
- 内核源码：[MenkyMeow/kernel_oppo_sdm710](https://github.com/MenkyMeow/kernel_oppo_sdm710)（GPLv2）
- Recovery 设备树：[MenkyMeow/twrp_device_oppo_OP46B1](https://github.com/MenkyMeow/twrp_device_oppo_OP46B1)
- 感谢 AviumUI、LineageOS、OrangeFox、ReSukiSU、SUSFS、Feelime、InstallerX-Revived 等开源项目。
