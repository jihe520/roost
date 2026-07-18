<div align="center">

# Roost

**A personal AI agent that lives on your own computer. Your data stays local; summon it anytime from WeChat or Feishu.**

[中文](./README.md) · [Download](../../releases/latest) · [Issues](../../issues)

[![Release](https://img.shields.io/github/v/release/jihe520/roost)](../../releases/latest)
![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-blue)

</div>

---

Roost is a desktop AI agent app. Unlike web-based assistants, it **roosts on your own machine**:

- **Private by design** — sessions and settings live in a local SQLite database; nothing passes through third-party servers.
- **Always within reach** — link your WeChat or Feishu account, and message your home computer from anywhere to get things done.
- **Works while you sleep** — scheduled automations keep it on duty around the clock.

## ✨ Features

- 🖥️ **Local-first**: all conversations and data stored on your machine (SQLite / WAL)
- 💬 **Summon via WeChat / Feishu**: scan-to-login for personal WeChat, self-built app integration for Feishu; direct & group chats, typing indicators, smart long-message splitting
- 🤖 **Agent capabilities**: multi-turn sessions, skills & plugins, MCP tools, built-in terminal, session checkpoints with rollback
- ⏰ **Scheduled automation**: cron-style tasks — crawl data, refresh charts, generate reports on schedule
- 🔌 **Bring your own model**: official Anthropic or any compatible provider (custom baseUrl + API key), with automatic model discovery
- 📊 **Data workbench**: dataset management, chart gallery, one-click reproduction of publication-grade figures
- 🌗 **Desktop-grade experience**: light/dark themes, English & Chinese UI, system tray, in-app auto-update

## 📸 Screenshots

|  |  |
| --- | --- |
| ![Chat](assets/home.png) | ![Gallery](assets/gallery.png) |
| ![Bots](assets/bots.png) | ![Automation](assets/automation.png) |

## 📦 Download

Grab the installer for your platform from [Releases](../../releases/latest):

| Platform | Artifact |
| --- | --- |
| macOS (Apple Silicon) | `*-arm64.dmg` |
| macOS (Intel) | `*-x64.dmg` |
| Windows (x64) | `*.exe` (NSIS installer) |
| Linux (x64) | `*.AppImage` |

> On macOS, if you see "cannot verify the developer" on first launch, right-click the app in Finder → Open.

## ⚠️ Note on WeChat personal accounts

The WeChat bot works through personal-account automation. Please follow WeChat's terms of use, keep message frequency reasonable, and assess account-risk at your own discretion. Feishu integration uses the official self-built app long connection and has no such caveats.

## 🔒 About this repository

Roost is closed-source. This repository hosts **releases, docs, and issue tracking** — it does not contain the source code. Questions and suggestions are welcome in [Issues](../../issues).
