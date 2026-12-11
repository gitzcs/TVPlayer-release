# TVPlayer 公共 APK 更新仓库

本仓库仅分发 TVPlayer 安装包、SHA-256 与版本清单；源代码保存在单独的私有仓库。

应用内更新地址：https://raw.githubusercontent.com/gitzcs/TVPlayer-release/main/update.json。每次更新应将签名 APK 放在 apk/，并使用 update.json 指向包文件。字段示例见 update.template.json。

## 首发状态

目前尚未发布可供设备安装的正式 APK 或 update.json。源工程尚未配置长期 Release 签名密钥；为避免公开不可续更的调试包，待专用密钥就绪后使用私有源仓库里的 tools/release/publish_update.py 生成清单并推送。后续每个 APK 必须使用相同签名证书。
