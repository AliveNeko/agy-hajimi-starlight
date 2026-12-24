<div align="center">

<img src="./assets/logo.svg" width="96" height="96" alt="星梦喵语 · Starlight Neko Logo" />

# 星梦喵语 · Starlight Neko

**Google Antigravity 深浅双模式哈基米（星辰猫娘）自定义主题插件**

A dual-mode (Dark & Light) anime starlight catgirl theme plugin for Google Antigravity Desktop App.

![Antigravity App](https://img.shields.io/badge/Antigravity%20App-v2.42.0%2B-6b52d6?style=flat-square)
![Mode](https://img.shields.io/badge/Mode-Dark%20%26%20Light-a48bff?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-6ee7c8?style=flat-square)

</div>

---

## ✨ 主题亮点

灵感来自中文社区里可爱的「哈基米」星辰猫娘形象，为 **Google Antigravity 桌面端** 打造兼具氛围感与可读性的深浅双模式视觉体验：

- **🌌 精致厚涂星辰猫娘壁纸**：暗色模式下呈现深邃银河星夜与蓝紫异色瞳猫娘，亮色模式下化作柔和粉紫云海，首页与聊天页均配专属构图。
- **🌙 聊天页弯月 Q 版小猫娘**：聊天背景右下角点缀捧着星星的弯月 Q 版猫娘，中央阅读区域保持干净通透，兼顾陪伴感与文字辨识度。
- **🎨 完整深浅双模式配色**：同一预设名 `星梦喵语` 同时注册 Dark 与 Light 两套精心调校的配色，无缝适配系统与手动明暗切换。
- **💻 定制代码语法高亮**：覆盖 Prism 全部常用语法 token，在深浅背景下都保持清晰的对比度与层次感。
- **🔗 姊妹版本**：喜欢更清爽的日漫平涂赛璐璐画风？欢迎搭配查看 👉 **[星梦喵语 · 赛璐璐（agy-hajimi-starlight-cel）](https://github.com/AliveNeko/agy-hajimi-starlight-cel)**。

---

## 🖼️ 效果预览

| 暗色模式（Dark） | 亮色模式（Light） |
| :---: | :---: |
| **首页 Home** | **首页 Home** |
| ![暗色首页](./previews/home-dark.png) | ![亮色首页](./previews/home-light.png) |
| **聊天页 Chat** | **聊天页 Chat** |
| ![暗色聊天页](./previews/chat-dark.png) | ![亮色聊天页](./previews/chat-light.png) |

---

## 📦 安装方式

> **兼容性说明**：自定义主题插件需要 **Google Antigravity 桌面端 App `v2.42.0+`**。目前 Antigravity 网页版暂不支持自定义主题插件。

### 方式一：直接让 Antigravity 自动安装（最省事，推荐）

直接复制下面这段话粘贴进 Antigravity 对话框发送，它会自动完成下载、安装到对应目录，并返回启用链接：

```text
请帮我安装这个 Antigravity 主题插件：https://github.com/AliveNeko/agy-hajimi-starlight
优先使用 `agy plugin install https://github.com/AliveNeko/agy-hajimi-starlight`；如果本机没有 `agy` 命令，请直接克隆（或下载解压）到 Antigravity 全局插件目录（Windows：`%USERPROFILE%\.gemini\config\plugins\agy-hajimi-starlight`，macOS/Linux：`~/.gemini/config/plugins/agy-hajimi-starlight`），确保 `plugin.json` 直接位于该目录根路径下。安装完成后请给出插件页面链接，方便我点击 Apply 启用主题。
```

### 方式二：使用 Antigravity CLI 一键安装

```bash
agy plugin install https://github.com/AliveNeko/agy-hajimi-starlight
```

安装完成后，CLI 会自动同步到桌面端 App 的 **Plugins > Installed**。

### 方式三：手动安装

1. 克隆本仓库或下载 ZIP 并解压到 Antigravity 全局插件目录：
   - **Windows**：`%USERPROFILE%\.gemini\config\plugins\agy-hajimi-starlight`
   - **macOS / Linux**：`~/.gemini/config/plugins/agy-hajimi-starlight`

   ```bash
   git clone https://github.com/AliveNeko/agy-hajimi-starlight.git ~/.gemini/config/plugins/agy-hajimi-starlight
   ```

2. 打开 **Antigravity 桌面端 App**，进入 **Plugins > Installed**，确保 **星梦喵语 · Starlight Neko** 已启用。
3. 在主题详情页的 **Themes** 卡片点击 **Apply**，或随时前往 **Settings > Appearance > Preset** 切换 **`星梦喵语`**（深色/浅色）。

---

## 🎨 核心配色一览

| Token | 暗色（Dark） | 亮色（Light） | 用途说明 |
| :--- | :---: | :---: | :--- |
| `background` | `#0e1022` | `#f6f3ff` | 主背景色 |
| `foreground` | `#ebe8ff` | `#221e42` | 主文本色 |
| `primary` | `#a48bff` | `#6b52d6` | 主题强调色 |
| `primaryForeground` | `#121029` | `#ffffff` | 强调按钮前景色 |
| `sidebar` | `#13152c` | `#eee9fc` | 侧边栏背景 |
| `card` | `#181b38` | `#ffffff` | 卡片与输入框背景 |
| `codeForeground` | `#8be4ff` | `#4f3ca8` | 行内代码前景色 |
| `link` | `#91b8ff` | `#3a5fd9` | 链接色 |
| `success` | `#6ee7c8` | `#0f7b6c` | 成功状态色 |
| `warning` | `#ffcb6b` | `#a85d00` | 警告状态色 |
| `error` | `#ff6b9e` | `#c42764` | 错误状态色 |

---

## 📁 目录结构

```text
agy-hajimi-starlight/
├── plugin.json                         # 插件清单
├── assets/
│   ├── logo.svg                        # 主题徽标
│   ├── home-dark.webp                  # 暗色首页壁纸
│   ├── home-light.webp                 # 亮色首页壁纸
│   ├── chat-dark.webp                  # 暗色聊天页壁纸
│   └── chat-light.webp                 # 亮色聊天页壁纸
├── themes/
│   ├── starlight-neko-dark.json        # 暗色主题配置
│   └── starlight-neko-light.json       # 亮色主题配置
├── previews/                           # README 预览截图
├── LICENSE                             # MIT 协议
└── README.md
```

---

## English Overview

**Starlight Neko (`agy-hajimi-starlight`)** is a dual-mode (Dark & Light) custom UI theme plugin for **Google Antigravity Desktop App (`v2.42.0+`)**, inspired by the heterochromia starlight catgirl ("Hajimi") loved in the Chinese community.

### Features
- **Rich painterly starlight catgirl wallpapers** for both Home and Chat views (deep galaxy night for Dark mode, soft pastel nebula for Light mode).
- **Chibi crescent-moon catgirl** accent in the bottom-right corner of the Chat pane while keeping the reading column clean and legible.
- **Paired Dark & Light palettes** registered under the same preset label (`星梦喵语`) with custom Prism syntax highlighting tokens.
- **Sibling theme**: Looking for a clean flat cel-shaded anime style? Check out **[agy-hajimi-starlight-cel](https://github.com/AliveNeko/agy-hajimi-starlight-cel)**.

### Installation

**Option 1: Ask Antigravity to install it (easiest)**

Paste this prompt into an Antigravity chat:

```text
Please install the Antigravity theme plugin from https://github.com/AliveNeko/agy-hajimi-starlight. Prefer `agy plugin install https://github.com/AliveNeko/agy-hajimi-starlight`; if `agy` is unavailable, clone (or download and extract) it into the global Antigravity plugins directory (`%USERPROFILE%\.gemini\config\plugins\agy-hajimi-starlight` on Windows, `~/.gemini/config/plugins/agy-hajimi-starlight` on macOS/Linux) with `plugin.json` directly at the root of that folder, then share the plugin link so I can click Apply.
```

**Option 2: CLI or manual install**

```bash
# Via Antigravity CLI
agy plugin install https://github.com/AliveNeko/agy-hajimi-starlight

# Or clone manually into the global plugins folder
git clone https://github.com/AliveNeko/agy-hajimi-starlight.git ~/.gemini/config/plugins/agy-hajimi-starlight
```
Then open **Antigravity App**, click **Apply** under **Plugins > Installed > 星梦喵语 · Starlight Neko**, or switch presets anytime in **Settings > Appearance > Preset**.

> Note: Custom theme plugins require **Antigravity Desktop App `v2.42.0+`**. Antigravity Web does not yet support custom theme plugins.

---

## 📄 License

Released under the [MIT License](./LICENSE) © 2026 [AliveNeko](https://github.com/AliveNeko).
