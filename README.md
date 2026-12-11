<div align="center">

# WindowTint

**在 Mission Control 里，一眼认出哪个窗口是哪个应用。**
*Tell your windows apart at a glance in Mission Control.*

🌐 **简体中文** · [English](./README.en.md)

[![License: MIT](https://img.shields.io/badge/license-MIT-2ea44f?style=flat-square)](./LICENSE)
[![Platform](https://img.shields.io/badge/platform-macOS-1c1b18?style=flat-square)](#30-秒上手)
[![Permissions](https://img.shields.io/badge/permissions-none-2ea44f?style=flat-square)](#隐私与安全)
[![Mouse](https://img.shields.io/badge/mouse-through-d97757?style=flat-square)](#隐私与安全)
[![Objective-C](https://img.shields.io/badge/Objective--C-AppKit-1c1b18?style=flat-square)](#技术架构)
[![Version](https://img.shields.io/badge/version-0.3.0-6a9bcc?style=flat-square)](https://github.com/Melinda-Mel/windowtint/releases)
[![Stars](https://img.shields.io/github/stars/Melinda-Mel/windowtint?style=flat-square&color=d97757)](https://github.com/Melinda-Mel/windowtint/stargazers)

**原生 macOS 菜单栏应用 · 鼠标穿透 · 零权限 · 不读屏 · 不联网**

</div>

<div align="center">

```
┌──────────────────────────────────────────────────┐
│  Mission Control                                 │
│                                                  │
│  ╔═════════════════════╗  ╔════════════════════╗  │
│  ║ 飞书            🔵  ║  ║ GOOGLE CHROME   🔴 ║  │
│  ╚═════════════════════╝  ╚════════════════════╝  │
│                                                  │
│  ╔═════════════════════╗  ╔════════════════════╗  │
│  ║ 微信            🟢  ║  ║ CODEX / CHATGPT 🟩 ║  │
│  ╚═════════════════════╝  ╚════════════════════╝  │
└──────────────────────────────────────────────────┘
```

<sub>只在 Mission Control 里出现的彩色边框与名称；回到普通桌面就自动隐藏。</sub>

</div>

---

## 目录

- [为什么需要它](#为什么需要它)
- [30 秒上手](#30-秒上手)
- [功能亮点](#功能亮点)
- [预设颜色](#预设颜色)
- [隐私与安全](#隐私与安全)
- [技术架构](#技术架构)
- [构建与定制](#构建与定制)
- [下载包说明](#下载包说明)
- [发布状态](#发布状态)
- [常见问题](#常见问题)
- [开源协议](#开源协议)

## 为什么需要它

同时开着十几个窗口的 Mac 用户，几乎都经历过这一幕：

- 打开 **Mission Control** 想切到那个页面，结果所有缩略图长得一模一样——飞书、浏览器、微信、WPS 排在一起，只能靠猜；
- 想确认某个窗口是不是自己以为的那个，得先切过去，切错了再切回来；
- 装了窗口管理器的用户也一样：布局再整齐，**认不出谁是谁**的问题还在。

WindowTint 只解决这一件事：**在 Mission Control 里给每个窗口加一圈彩色边框和一个名字**。它不做分屏、不接管快捷键、不改变窗口布局——你原来怎么用，还是怎么用。

## 30 秒上手

1. 下载 [WindowTint-0.3.0-macos.zip](dist/WindowTint-0.3.0-macos.zip) 并解压。
2. 双击同一文件夹里的 **`install.command`**。它会把应用装到你的 `~/Applications`，并设为登录后自动启动——不需要管理员密码，也不需要任何辅助功能或屏幕录制权限。
3. 打开 Mission Control（触控板上推，或按你的快捷键），看彩色边框和名字。

菜单栏会出现一个小图标：可以临时**关闭 / 开启窗口边框**，或直接**退出** WindowTint。

> 如果 macOS 第一次阻止打开，请确认下载来源可信，然后在应用上右键选择「打开」。

## 功能亮点

| 能力 | 说明 |
| --- | --- |
| 🎨 **彩色边框** | 每个应用一种颜色，飞书、浏览器、微信、WPS、AI 应用各认各的。 |
| 🏷️ **窗口名称** | 边框上直接显示应用名，缩略图再小也能读出来。 |
| 👆 **鼠标穿透** | 叠加层完全不拦截点击，鼠标该点哪还点哪。 |
| 🪟 **不遮挡按钮** | 边框内缩绘制，红黄绿窗口按钮和内容都不被盖住。 |
| 🫥 **只在 Mission Control 出现** | 回到普通工作界面自动隐藏，不打扰日常办公。 |
| 🎛️ **菜单栏开关** | 随时关闭 / 开启边框，或退出应用。 |
| 🧠 **未知应用自动配色** | 没有预设的应用，会根据应用标识稳定生成一个颜色和名称。 |
| 🔒 **零权限** | 不需要辅助功能、不需要屏幕录制、不读取屏幕内容。 |

## 预设颜色

内置以下常用应用（来自 `WindowTint.m` 的 `styles`）：

| 应用 | 显示名称 | 颜色 |
| --- | --- | --- |
| Codex / ChatGPT（同一应用） | `CODEX / CHATGPT` | 绿色 |
| Claude | `CLAUDE` | 橙色 |
| WorkBuddy | `WORKBUDDY` | 蓝色 |
| 飞书 | `飞书` | 亮蓝 |
| 微信 | `微信` | 绿色 |
| 豆包 | `豆包` | 蓝色 |
| Google Chrome | `GOOGLE CHROME` | 红色 |
| 访达 | `访达` | 靛蓝 |
| WPS Office | `WPS OFFICE` | 红色 |

没有预设的应用会从一组配色里按应用标识稳定取色，名称使用系统给出的应用名。**Codex 与 ChatGPT 属于同一个应用（同一个应用标识）**，因此共用一个名称与颜色。

## 隐私与安全

- **零权限**：不需要辅助功能、屏幕录制或任何系统授权。
- **只看窗口的公开信息**：通过系统公开 API 读取窗口位置、尺寸和应用名称，用于绘制边框。
- **不读内容**：不读取屏幕内容、键盘输入、剪贴板、文件或账号信息。
- **不联网**：应用没有任何网络请求，也不保存或上传任何数据。
- **不拦截操作**：叠加层设置 `ignoresMouseEvents`，鼠标事件直接穿透到真实窗口。

## 技术架构

```
CGWindowListCopyWindowInfo（系统公开 API）
            │  窗口位置 / 尺寸 / 所属应用
            ▼
     判断是否进入 Mission Control（窗口缩小的瞬间）
            │
            ▼
  无边框、非激活、鼠标穿透的 NSPanel
            │  每个窗口一层，绘制彩色边框 + 名称
            ▼
   CVDisplayLink 驱动刷新，窗口展开时自动隐藏
```

- **纯 Objective-C + AppKit**，单文件 [`WindowTint.m`](./WindowTint.m)（约 400 行），`clang` 直接编译。
- **`CGWindowListCopyWindowInfo`** 获取屏幕上的窗口列表，只读取公开的位置与所属应用。
- **`CVDisplayLink`** 跟随显示器刷新节奏更新叠加层；退出 Mission Control 时立即隐藏。
- **`NSPanel`** 设为无边框、非激活、`ignoresMouseEvents`，不抢焦点、不挡点击。
- **LaunchAgent**（`com.ilenia.windowtint`）负责登录后自动启动与保活。

## 构建与定制

需要 macOS 与 Xcode Command Line Tools：

```sh
chmod +x build-app.sh package-release.sh install.command
./build-app.sh
open WindowTint.app
```

- 想增加应用名称和固定颜色：改 `WindowTint.m` 里的 `styles` 字典。
- 想重新生成两个分享包：`./package-release.sh`。
- 应用本身只是一个 `.app` 目录，`WindowTint.app` 已在 `.gitignore` 中，不会误提交。

## 下载包说明

| 文件 | 给谁用 | 内容 |
| --- | --- | --- |
| [`WindowTint-0.3.0-macos.zip`](dist/WindowTint-0.3.0-macos.zip) | 想直接使用的 Mac 用户 | 应用、安装命令、中文说明 |
| [`WindowTint-0.3.0-source.zip`](dist/WindowTint-0.3.0-source.zip) | 想改颜色或参与开发的人 | 完整源码、构建与打包脚本 |

## 发布状态

当前应用使用**本地临时签名**（ad-hoc），尚未经过 Apple Developer ID 签名和 Apple 公证。它适合从本仓库下载、自己构建或技术用户试用；面向更广泛的普通用户发布前，建议完成 Developer ID 签名和公证。

这不是一个 Codex Skill：它是一个需要持续运行的原生 macOS 应用，才能在 Mission Control 中创建窗口叠加层。

## 常见问题

<details>
<summary><b>为什么只在 Mission Control 里显示？</b></summary>

日常工作时窗口边框会显得吵。WindowTint 通过窗口缩放的时机判断你是否进入了 Mission Control，只在那几秒里绘制边框和名称，回到普通界面立即隐藏。
</details>

<details>
<summary><b>需要屏幕录制或辅助功能权限吗？</b></summary>

不需要。它只用系统公开 API 读取窗口的位置、尺寸和所属应用，不读取屏幕内容，也不监听输入。
</details>

<details>
<summary><b>会挡住鼠标点击或窗口按钮吗？</b></summary>

不会。叠加层鼠标穿透，边框内缩绘制，红黄绿按钮和窗口内容都不受影响。
</details>

<details>
<summary><b>和窗口管理器（如 Rectangle、Magnet）冲突吗？</b></summary>

不冲突。WindowTint 不接管快捷键、不移动窗口，只负责在 Mission Control 里给窗口加标识。
</details>

<details>
<summary><b>怎么卸载？</b></summary>

先在菜单栏图标里退出 WindowTint，然后删除：

```sh
rm -rf ~/Applications/WindowTint.app
rm -f ~/Library/LaunchAgents/com.ilenia.windowtint.plist
```

下次登录就不会再自动启动。
</details>

## 开源协议

[MIT](./LICENSE) © 2026 Melinda —— 随便用、随便改、随便分发，保留版权声明即可。
