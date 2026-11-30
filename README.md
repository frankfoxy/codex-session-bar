# Codex Session Bar

**项目已迁移到 [AI Session Bar](https://github.com/frankfoxy/ai-session-bar)。** 本仓库保留 0.8.0 及更早版本。从 0.8.1 起，新版在 [AI Session Bar 发布页](https://github.com/frankfoxy/ai-session-bar/releases/latest) 提供。旧版用户请从新发布页手动升级一次。

**在 Windows 上统一查看和切换 Codex、Antigravity 和 Claude Desktop 的本地会话。**

每个桌面窗口都有自己的悬浮条。看一眼就知道当前会话在运行、已完成，还是需要你回答。点击会话名称，打开可以跨应用搜索和切换的会话列表。

**[源码版本 v0.8.0](https://github.com/frankfoxy/codex-session-bar/tree/v0.8.0)** · [已发布的 Windows 安装包](https://github.com/frankfoxy/codex-session-bar/releases/latest) · [v0.8.0 变更说明](CHANGELOG.md)

![Codex、Antigravity 和 Claude Desktop 的悬浮条示例](assets/images/preview-multi-provider-bars.png)

## 主要功能

- **三端会话切换**。从 Codex Desktop、Antigravity 或 Claude Desktop（Code）打开列表，默认只显示当前应用的会话。可通过来源图标切换到其他应用，点击会话后跳转到对应的桌面窗口。
- **实时状态与模型**。悬浮条和列表标记运行、等待输入、等待审批、停止、失败和新完成。悬停可查看最近活动与时间。支持的会话显示模型简称、推理强度、累计 Token，以及「实时速率 / 上一轮速率」。
- **搜索、标签与子 Agent**。支持会话名称、拼音、拼音首字母和正文搜索，并高亮命中内容。可按来源、项目、分组和自定义 Tag 筛选，展开父会话查看其子 Agent。
- **会话预览与快捷操作**。悬停查看最新提问和回复，支持 Markdown 预览。可固定常用会话、选择 Emoji、右键复制带来源前缀的会话 ID，或在应用支持时复制会话链接。
- **额度与重置公告**。在各自悬浮条查看可用的 5 小时和周额度，以及临近重置的倒计时。Antigravity 可悬停查看各模型的额度。公开重置跟踪默认使用 NextReset，Codex 和 Antigravity 各自显示公告，点击历史记录可查看详情。

## 扩展功能

| 功能 | 能做什么 |
| --- | --- |
| **消息提醒** | 在「设置 → 扩展 → 消息提醒」配置飞书群自定义机器人或微信 Server酱 Turbo，接收等待输入、失败、完成和额度重置提醒。飞书卡片优先显示会话标题和来源，可附上最近提问、格式化回复与可用的会话链接。 |
| **Codex Session Manager** | 筛选普通、归档、异常和孤立会话，查看磁盘占用、使用时长和记录构成，并批量分析、归档、修复或删除。 |
| **清理与无损压缩** | 分析可回收空间，清理会话记录中的生成文件差异和可选的命令输入输出，支持按大小阈值批量压缩及解压。 |
| **容量不足自动继续** | 经启用后，在符合条件的模型容量不足失败发生时，按设定延迟在原 Codex 会话中追加继续消息，并保留操作记录。 |
| **桌面集成与更新** | 支持快捷键、开机启动、紧凑列表、列宽和刷新设置，以及通过 GitHub Releases 检查更新。 |

## 界面截图

**会话列表、项目标签与最近提问**

![按项目和标签组织的详细会话列表](assets/images/readme-session-list-project-tags.png)

**公开重置历史与选中公告详情**

![可滚动的重置动态列表和选中公告](assets/images/preview-reset-details.png)

**Session Manager 磁盘分析与批量操作**

![Codex Session Manager](assets/images/preview-session-manager.png)

[消息提醒设置](assets/images/preview-message-notifications.png) · [会话图标选择器](assets/images/preview-icons.png) · [更多界面截图](assets/images)

## 快速开始

1. 在 Windows 10/11 x64 上，从 [GitHub Releases](https://github.com/frankfoxy/codex-session-bar/releases) 下载 Windows x64 压缩包，解压后运行 `Launch.cmd`。这里提供已上传的安装包，源码标签对应的版本见 [GitHub Tags](https://github.com/frankfoxy/codex-session-bar/tags)。
2. 打开任意已安装的受支持桌面应用。点击悬浮条的会话名称打开列表，或在设置中配置快捷键。Antigravity 与 Claude Desktop 集成可在扩展中分别开关，未安装时设置会显示检测状态。
3. 在会话列表右上角进入 Session Manager。Codex 关闭后，仍可独立浏览和分析本地 Codex 会话。部分修改操作要求可靠识别会话状态，删除前需要手动确认。

安装包无需 Rust、Python 或 Qt。Codex 的实时状态与桌面控制需要可用的 App Tools 和 Node.js 运行时，通常可使用 Codex 随附的运行时。模型、Token 速率、额度和链接按各应用可提供的数据展示。

从源码构建需要 Rust MSVC 和 Visual Studio C++ Build Tools。请在版本对应的源码目录中运行以下命令。

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\Build.ps1 -Check
```

[变更日志](CHANGELOG.md) · [开发与故障排查](DEVELOPMENT.md) · [参与贡献](CONTRIBUTING.md) · [打包与发布](RELEASING.md)

截图使用示例会话与数据。Emoji 数据来自 [Unicode](https://unicode.org/Public/emoji/latest/)，许可见 [UNICODE-LICENSE.txt](UNICODE-LICENSE.txt)。
