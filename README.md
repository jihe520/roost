<div align="center">

# Roost · 小栖

**常驻你电脑的私人 AI 智能体。数据不出本机，微信 / 飞书随时召唤。**

[English](./README_EN.md) · [下载最新版](../../releases/latest) · [问题反馈](../../issues)

[![Release](https://img.shields.io/github/v/release/jihe520/roost?label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](../../releases/latest)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-blue)

</div>

---

Roost（小栖）是一个桌面 AI Agent 应用。和网页版 AI 助手不同，它**栖息在你自己的电脑上**：

- **数据私有** — 会话、设置全部存在本机 SQLite，不经过任何第三方服务器；
- **随叫随到** — 扫码接入你的微信 / 飞书，出门在外发条消息，就能让家里的电脑替你干活；
- **无人值守** — 定时自动化任务，让它在你睡觉时值班。

## ✨ 功能特性

- 🖥️ **本地优先**：所有会话与数据存储在本机（SQLite / WAL），隐私由你掌控
- 💬 **微信 / 飞书召唤**：个人微信扫码登录、飞书自建应用接入，聊天窗口就是入口；支持私聊与群聊、输入状态提示、长消息智能分割
- 🤖 **Agent 能力**：多轮会话、技能（Skills）与插件体系、MCP 工具、内置终端、会话检查点回滚
- ⏰ **定时自动化**：Cron 式任务调度，定时抓数据、刷新图表、生成报告
- 🔌 **模型自由**：官方 Anthropic 或任意兼容供应商（自定义 baseUrl + API Key），模型列表自动拉取
- 📊 **数据工作台**：数据集管理、图表画廊、一键复现论文级图表
- 🌗 **桌面体验**：深浅色主题、中英文界面、系统托盘常驻、应用内自动更新

## 📸 截图

|  |  |
| --- | --- |
| ![对话](assets/home.png) | ![图表画廊](assets/gallery.png) |
| ![机器人设置](assets/bots.png) | ![定时自动化](assets/automation.png) |

## 📦 下载安装

前往 [Releases](../../releases/latest) 下载对应平台的安装包：

| 平台 | 安装包 |
| --- | --- |
| macOS（Apple Silicon） | `*-arm64.dmg` |
| macOS（Intel） | `*-x64.dmg` |
| Windows（x64） | `*.exe`（NSIS 安装程序） |
| Linux（x64） | `*.AppImage` |

> macOS 首次打开如提示"无法验证开发者"，请在访达中右键应用 → 打开。

## ⚠️ 微信个人号使用须知

微信机器人基于个人号自动化实现。请遵守微信使用规范、控制消息频率，账号风控风险请自行评估。飞书接入使用官方自建应用长连接，无此类限制。

## 🔒 关于本仓库

Roost 为闭源产品，本仓库用于**发布安装包、文档与问题反馈**，不包含源代码。有任何问题或建议，欢迎提 [Issue](../../issues)。
