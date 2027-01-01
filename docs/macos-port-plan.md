# Focus Window macOS 迁移方案

## 现状

当前仓库 `Git-cup/FocusChat` 已是 `Oct1AtJoe/FocusWindow` 的 fork。公开的 v1.3.0 标签包含 Rust Windows 应用和 Swift/AppKit macOS 工程、核心测试及 DMG 构建脚本。v1.3.1 之后的桌面源码不在公开仓库中。

## 技术方向

- 以 v1.3.0 已有的 Swift/AppKit 工程为 macOS 基线，保留独立的 macOS 平台实现。
- macOS 工程使用辅助功能 API 管理微信与 QQ 窗口。它不依赖 Windows `SetParent`，也不申请屏幕录制权限。
- 按客户端真机验证接入、切换、未读、拖拽和权限变化后，再把对应能力列为支持。
- macOS 工程适用随 v1.3.0 源码导入的历史 MIT 许可。Windows v1.3.1 及更新版本继续适用仓库根目录的专有软件许可。

## 实施阶段

1. 在 Xcode 环境运行核心测试并构建本机安装包。
2. 盘点 macOS 工程与 Windows v1.4.7 功能差异。
3. 在现有 Swift/AppKit 工程上补足可验证的功能。
4. 在目标 macOS 与客户端版本上验证窗口、显示器缩放、权限、重启恢复和更新。
5. 准备签名与公证流程，再发布 macOS 安装包和版本说明。

## 当前验证状态

- v1.3.0 的 Rust 与 macOS 源码已导入当前 fork，历史 MIT 许可保存在 `licenses/v1.3.0-MIT.txt`。
- 本机安装了 Xcode 27.3。通过 `DEVELOPER_DIR=/Applications/Xcode.app/Contents/Developer` 使用 Xcode 工具链，没有改动全局开发工具目录。
- `macos` 目录下 25 项核心测试全部通过。
- `macos/scripts/build-dmg.sh` 已修正应用版本为 1.3.0，并清理本机 File Provider 目录可能附加的 Finder 扩展属性，避免阻断代码签名。
- arm64 `.app`、`.zip` 和 `.dmg` 已从当前仓库构建并通过代码签名验证。归档位于被忽略的 `macos/dist/`。
- 测试应用已安装在 `/Users/stacks/Applications/Focus Window.app`。辅助功能权限已授权，应用检测到当前微信窗口。QQ 真机接入尚未验证。
- 用户下载目录中保留了 `FocusWindow-v1.3.0-macOS-arm64-test.dmg` 和 `FocusWindow-v1.3.0-macOS-arm64-test.app.zip`。

Swift 6.4.4 对 `coordRef` 捕获发出一条警告。DMG 工具提示 `hdiutil create` 已弃用。这两项没有阻止测试或安装包构建。

Windows v1.4.7 的完整桌面源码仍不在此 fork 中。README 已说明 macOS 当前以公开 v1.3.0 工程为基线，并附有本地构建步骤。
