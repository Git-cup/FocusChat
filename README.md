<div align="center">

<img src="assets/focus-window.png" width="90" height="90" alt="Focus Window 图标" />

# Focus Window

把微信、QQ、飞书、钉钉和企业微信收进一个窗口 · Windows 11 正式版与 macOS 13+ 测试版

<p>
  <a href="https://github.com/Oct1AtJoe/FocusWindow/releases/latest"><img src="https://img.shields.io/github/v/release/Oct1AtJoe/FocusWindow?style=flat-square&label=Release&color=2563eb" alt="Latest Release" /></a>
  <a href="https://github.com/Oct1AtJoe/FocusWindow/releases"><img src="https://img.shields.io/github/downloads/Oct1AtJoe/FocusWindow/total?style=flat-square&label=Downloads&color=059669" alt="Total Downloads" /></a>
  <img src="https://img.shields.io/badge/Platform-Windows%2011%20x64-0078D4?style=flat-square" alt="Platform: Windows 11 x64" />
  <img src="https://img.shields.io/badge/macOS-13%2B-111827?style=flat-square" alt="macOS 13 or later" />
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Proprietary%20(v1.3.1%2B)-64748b?style=flat-square" alt="License: Proprietary (v1.3.1+)" /></a>
</p>

<p>
  <a href="https://oct1atjoe.github.io/FocusWindow/"><strong>官网</strong></a>
  &nbsp;·&nbsp;
  <a href="https://dl.jinribeiwang.icu/latest/FocusWindow.exe"><strong>直接下载 EXE</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Oct1AtJoe/FocusWindow/releases">更新日志</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Oct1AtJoe/FocusWindow/issues">问题反馈</a>
</p>

</div>

---

## 界面预览

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/preview-dark.png" />
    <source media="(prefers-color-scheme: light)" srcset="assets/preview-light.png" />
    <img src="assets/preview-light.png" alt="Focus Window 五端同框界面预览" width="900" />
  </picture>
  <br />
  <sub>五端同框（浅/深自动适配）：左侧栏可收展，支持拖入合并、拖出独立与一键置顶。</sub>
</div>

## Windows 版能做什么

- **五端合一**：支持微信、QQ（效率模式）、飞书（区分文档/会议窗）、钉钉 9.x、企业微信，点左边头像秒切。
- **拖入合并 / 拖出独立**：窗口拖进来松手合并；按住左侧头像往外一拖弹出独立。
- **一键置顶**：点图钉图标浮在最前，查资料不用来回切，再点取消。
- **老板键与单账号热键**：「设置 → 窗口与键位」可设老板键收至托盘或任务栏；右键账号可单独绑快捷键直达。
- **消息提醒与直达**：托盘闪烁、任务栏显示总数，悬停看各号未读数，点一下跳进未读聊天（在下方也会自动滚过去）；免打扰群只留小红点。
- **副屏高分屏兼容**：异分辨率/缩放屏间拖动不变形、不缩水、不闪；侧栏可收展，支持拖排、改备注和换头像。
- **免安装与自动更新**：单文件约 2 MB 出头；应用内优先走国内镜像更新，异常回退 GitHub，校验后自动重启并恢复窗口。

## 三步上手

1. **下载运行**：点击「直接下载 EXE」，把 `FocusWindow.exe` 放进可写文件夹双击打开，登录聊天账号。
2. **接入窗口**：点「一键接入」勾选，或直接把窗口拖进来（默认不自动抢窗，可在设置里开关）。
3. **日常与退出**：点头像切号，拖出头像弹出；点 `×` 收进托盘，彻底退出请右键托盘选「退出并恢复所有窗口」。

> **提醒**：QQ 需用「效率模式」；微信勿开「演示屏幕时隐藏微信主窗口」；请保持 Focus Window 与客户端权限一致；勿强杀进程，同时只开一个实例。

## 常用操作与快捷键

| 操作 / 按键 | 作用 |
| :--- | :--- |
| 拖入窗口 / 拖出头像 | 拖入松手合并；拖出左侧头像弹出独立窗口 |
| 拖动 / 右键头像 | 调整顺序；改备注、头像、色块首字或绑单账号快捷键 |
| <kbd>Tab</kbd> / <kbd>Shift</kbd>+<kbd>Tab</kbd> | 侧栏焦点在按钮与账号间移动 |
| <kbd>↑</kbd> / <kbd>↓</kbd> | 移动账号焦点（不立即切换） |
| <kbd>Enter</kbd> / <kbd>Space</kbd> | 切换选中账号或点击按钮 |
| <kbd>Esc</kbd> | 取消焦点或关弹窗；输入中文选词时放行 |
| 老板键（设置里自定义） | 一键收进托盘或任务栏，再按唤回 |

## 隐私与安全边界

| 会做什么 | 绝不做什么 |
| :--- | :--- |
| 仅认左上角本人头像和公开昵称（头像只在内存、不落盘）。 | 不读聊天记录、会话名或输入框文字。 |
| 仅看消息按钮红点与数字用于提醒，主动点击时才切未读聊天。 | 不读聊天数据库，不修改或注入客户端。 |
| 检查更新仅带版本号，下载后校验大小与校验值。 | 不后台截屏、不存图，不收集上传账号或备注。 |

> **账号安全提示**：本工具不改客户端、不自动发消息。但多账号嵌入第三方窗口仍属非官方用法，平台限制风险请自行权衡，异常请先停用并查看官方说明。

## macOS 测试版

仓库包含公开 v1.3.0 标签中的 Swift/AppKit macOS 工程，目标系统为 macOS 13 或更新版本。内置识别微信、QQ 和 Telegram，也能在「添加账号 → 添加应用」里选取任意 `.app`，按 bundle identifier 发现该应用打开的标准独立窗口。自定义应用的未读数暂不解析。切换账号会最小化其他已接入窗口，客户端进程和 Dock 图标保持可见，切回时恢复窗口。首次运行需要在「系统设置 → 隐私与安全性 → 系统与 App 保护覆盖」中授权 Focus Window。应用不申请屏幕录制权限。

本机 Apple Silicon 测试包已在 Xcode 27.3 下构建并通过 29 项核心测试。当前仓库没有发布 macOS Release 资产，可在 Mac 上自行构建：

```bash
cd macos
swift test
bash scripts/build-dmg.sh --arch arm64
```

Intel Mac 使用 `--arch x86_64`，制作通用包使用 `--universal`。打包脚本生成包含 `.app` 的 `.zip` 和 `.dmg`，放在 `macos/dist/`。辅助功能接入仍需在目标 Mac 和客户端版本上逐项验证。

如已在钥匙串中导入本机代码签名证书，可用 `--sign-identity <codesign-身份>` 签名测试包，例如 `bash scripts/build-dmg.sh --arch arm64 --sign-identity "Developer ID Application: Example (TEAMID)"`。不带该参数时继续生成临时 ad-hoc 签名包。`macos/dist/` 已加入 Git 忽略规则，本机签名包不会进入源码提交。

macOS 工程基于 v1.3.0 源码，按 [历史 MIT 许可](licenses/v1.3.0-MIT.txt)使用。Windows v1.3.1 及更新版本继续适用仓库根目录的专有软件许可，macOS 工程不包含这些未公开版本的实现。

## 补充说明

<details>
<summary><strong>配置、开机自启与灵动岛接口</strong></summary>

- **配置路径**：`%APPDATA%\FocusWindow\FocusWindow.json`（旧版同目录配置自动迁移，不覆盖新配置）；只读目录（如 `Program Files`）无法自动更新。
- **开机自启**：默认关闭，移动或删除 EXE 前请先关闭。
- **灵动岛状态接口**：默认关闭，「设置 → 窗口与键位」开启后向 `%APPDATA%\FocusWindow\status.json` 写入平台、匿名序号、未读数和激活态（不含正文与昵称），关闭或退出即清理，便于 Fly Island 等工具读取。

</details>

<details>
<summary><strong>许可、反馈与 macOS</strong></summary>

- **许可**：v1.3.0 及更早曾按 MIT 发布；v1.3.1 起为专有软件，未经书面许可不得复制、修改或分发，见 [LICENSE](LICENSE)。
- **反馈**：有问题请提 [GitHub Issues](https://github.com/Oct1AtJoe/FocusWindow/issues)（附 Windows/客户端版本与步骤，勿发隐私）；Release 页均附 SHA-256。
- **macOS**：查看上方测试版构建说明。项目交流认可 [LINUX DO](https://linux.do) 社区。

</details>
