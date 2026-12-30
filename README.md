# GTA SA 移植汉化版（Android）更新发布

启动器会自动读取本仓库最新的 Release，向观众弹出更新弹窗，并可直接在应用内下载安装。

## 发布新版本（只需三步）

1. 进入 **Releases → Draft a new release** 创建新 Release。
2. **Tag** 填 `v<版本名>-c<versionCode>`，例如 `v1.4beta-c5`（当前版本为 `v1.3beta-c4`，`versionCode` 需大于 4）。
   也可以在 Release 说明中写一行 `versionCode: 5`，或仅提高 tag 中的数字版本号（如 `v1.4beta` > `1.3beta`）。
3. 上传新的 `.apk` 文件作为 Release 资产，点 **Publish release** 即可。

## 注意事项

- 新 APK 必须沿用原签名证书，观众才能直接覆盖安装，游戏文件、按键布局、RZL 设置全部保留。
- 版本号未变不会触发更新弹窗；同版本修复请递增 `-c` 后面的数字，或在更新说明里写明更大的 `versionCode`。
- Release 说明会直接显示在启动器的更新弹窗中，建议只写面向玩家的更新内容。
