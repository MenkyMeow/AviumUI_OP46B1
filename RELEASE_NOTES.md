# AviumUI 16.2.2 · OPPO Reno10 5G（OP46B1 / PCAM00）

## 包体
- 文件名：AviumUI-16.2.2-OP46B1-20261201-Unofficial.zip
- 大小：1871600507 bytes
- SHA256：067e3bde39d61e7fe82b59f346a9af7d6e696196d703c50d83586dd388353640
- 分区方案：/system EROFS(lz4hc,9) + /vendor、/odm ext4 + /data f2fs（fileencryption=ice 硬件级加密）
- 更新方式：块式 OTA（非 A/B），OrangeFox R12.0 刷入或 fastboot 分区刷入
- 内置 recovery：orangefox_OP46B1.img（67,108,864 B，与包内 recovery.img 字节一致）

## 本版已验证项
- 开机闭环、SELinux Enforcing、EROFS/ext4/f2fs 挂载与 ICE 加密全部实测通过
- 修复后置相机黑屏：A17 平台 sepolicy 移除了 cameraserver 对 /dev/ion 的访问，
  导致 vendor qdgralloc 透传的 ION_IOC_IMPORT 全部 EBADF。补回一条规则后，
  预览/拍照/升降前摄/后置闪光灯全部实测出图，相关错误计数归零。
- 修复桌面 Dock 第 4 格空缺：Launcher3 默认工作表指向 mark.via.gp，
  实测 pm clear 后五格齐全且可正常拉起 Via。
- 出厂重置闭环（Wipe → Format Data）实测通过：首启与二次重启均干净开机，
  `enablefilecrypto` 返回 0，/data/media 与旧加密目录无残留。

## 已知限制（不影响日常使用，按现状发布）
1. 系统内「清除所有数据」会把重置请求正确交给 OrangeFox（recovery 日志已确认收到
   `wipe data` 并已写入 OpenRecovery 脚本），但 OrangeFox R12.0 在判定存储为加密状态时
   不会自动执行恢复脚本，因此该次重置需要在 recovery 中确认或由维护者执行。
   系统侧写入与交接逻辑已验证无误，限制在 recovery 侧的守卫条件。
2. 该脚本使用的 `wipe data` 对应 Factory_Reset()，会保留 /data/media（照片、下载不随
   出厂重置清除），也不满足"重置后不留隐私残留"的预期。彻底清除请使用 `format data`
   （Wipe → Format Data），本版推荐以它作为出厂重置方式。
3. 实测：仅做 `wipe data` 后，下一次开机会在 init 的 installkeys 阶段调用
   `vdc cryptfs enablefilecrypto` 失败，init 遂以
   `--prompt_and_wipe_data --reason=enablefilecrypto_failed` 写 misc 回 recovery，
   形成"进不去系统→再重启→回 rec"的循环（recovery 日志连续 8 次同因，pstore 为空，
   非内核崩溃）。改用 `format data` 彻底重建 /data 后，首启同一步骤
   `exited with status 0`，并打印 `fscrypt: AES-256-CTS-CBC using implementation
   cts(cbc-aes-ce)`；ro.crypto.type=file、filenames_mode=aes-256-cts 保持不变
   （内容加密仍是硬件 ICE，未退化为软件 FBE），第二次重启 45s 内 boot_completed=1
   且不再回落 recovery，/sdcard 仅保留全新默认目录，无隐私残留。
   若遇到该循环，按 OrangeFox 自身提示执行 Format Data 即可恢复，无需重刷 ROM。

## 安装
1. 进入 OrangeFox R12.0
2. 如需干净安装：先 Wipe → Format Data
3. 刷入本 ZIP（或 `fox flash <zip>`）
4. 完成后重启系统，等待首次开机向导
