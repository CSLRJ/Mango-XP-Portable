# Mango Markdown 编辑器（XP 便携版）
## [下载最新版Download Latest Release](https://github.com/CSLRJ/Mango-XP-Portable/releases/latest)
## [English](#english)

Markdown 是兼顾轻量与排版效果的文档。Windows xp 作为最经典的 Windows 系统之一，仍然有一些忠实用户。时至今日，能够在 Windows xp 系统上运行的 md 编辑器非常少见。我尝试了 CuteMarkEd 软件，它支持 xp 系统，但对公式的支持能力不足。

幸运的是，我找到了公式渲染能力较强的项目 [https://github.com/egrcc/Mango](https://github.com/egrcc/Mango) ，我根据作者的源代码进行了少量改造，增加部分功能，针对老旧硬件进行优化，形成了一个完全便携的软件（不写注册表、不在其他地方保存配置文件） ，帮助 Windows xp 、Windows 7 等老旧操作系统的用户阅读和编辑带有公式的md文档。

## 主要特点

- **支持 Windows XP**：已在 Windows XP SP3（32 位）实机验证通过，同时支持 Windows 11。
- **绿色便携**：无需安装，不写入注册表，不在程序目录以外创建软件配置文件，临时文件也可留在程序目录内。
- **完全离线**：MathJax 公式引擎及所需资源全部本地部署，断网也能正常渲染数学公式。
- **多语言界面**：支持简体中文、繁體中文、English，菜单、工具栏提示与内置帮助文档均可切换。
- **Markdown 编辑与预览**：支持代码高亮、表格、图片；为降低老旧电脑键入延迟，采用手动渲染（点击“生成预览”才重新渲染）。
- **数学公式**：基于本地 MathJax，支持分数、根号、上下标、积分、求和、矩阵等 LaTeX 公式。
- **保存与另存为分离**：保存图标（Ctrl+S）直接覆盖当前文件；新建或只读文档自动转为另存为，另有“另存为”（Shift+Ctrl+S）。
- **未保存提示**：工具栏右侧显示“未保存”图标，保存后自动消失。
- **设置菜单**：可分别调整代码字号、预览字号、大纲字号；预览字号对正文、标题及代码块均生效。
- **左侧树状大纲**：依据 #~###### 标题自动生成，可折叠、可拖动宽度、可显示/隐藏；点击标题后编辑区与预览区都跳转到该标题并置顶显示。
- **编辑/预览分隔条**：可拖动调整两区占比并自动记住；两区按比例同步滚动。
- **深色/浅色主题**：可在“设置 → 主题”中切换。
- **记忆上次文档**：关闭后记住上次打开的文档（只缓存一个路径），下次启动自动打开。

## 软件截图

![Mango Markdown 编辑器截图](截图/1.png)
![Mango Markdown 编辑器截图](截图/2.png)

## 仓库文件

| 文件 | 说明 |
|---|---|
| `Mango-source-code-v1.0.4.7z` | 修改后的完整源码（v1.0.4） |
| `LICENSE` | 原项目许可证 |

## 使用方法

从 GitHub Releases 下载便携版压缩包，解压后运行 `Mango.exe` 即可，无需安装。

软件配置、缓存等数据保存在程序目录内。移动或备份时，请保留完整文件夹。

## 致谢与许可

感谢 Mango Markdown Editor 原作者及相关开源项目贡献者。

本项目基于原作者源代码修改和编译，遵循原项目 GPL-3.0 许可证。原项目版权及相关权利归原作者所有，详情请参阅仓库中的 `LICENSE` 文件。

---

<a id="english"></a>

# Mango Markdown Editor (Windows XP Portable Edition)

[简体中文](#mango-markdown-编辑器xp-便携版)

Markdown is a document format that balances light‑weightedness and typesetting performance. As one of the most iconic Windows operating systems, Windows XP still retains a group of loyal users. Even today, there are very few Markdown editors capable of running on Windows XP. I tried CuteMarkEd; it works on Windows XP but lacks adequate support for mathematical formulas.

Fortunately, I discovered the project with robust formula‑rendering capabilities at [https://github.com/egrcc/Mango](https://github.com/egrcc/Mango). I made small modifications to the original author’s source code, added several features, and carried out optimizations for legacy hardware. This yielded a fully portable piece of software — it does not write to the Registry and never stores configuration files elsewhere. It helps users of legacy operating systems including Windows XP and Windows 7 read and edit Markdown documents with embedded mathematical formulas.

## Features

- **Windows XP support**: Tested and verified on a real Windows XP SP3 (32-bit) system. Also supports Windows 11.
- **Portable**: No installation required. Does not write to the Windows Registry or create application configuration files outside its own directory; temporary files also stay inside the program directory.
- **Fully offline**: MathJax and all required resources are stored locally. Mathematical formulas render without an Internet connection.
- **Multilingual interface**: Simplified Chinese, Traditional Chinese and English; menus, toolbar tooltips and built-in documentation can all be switched.
- **Markdown editing & preview**: Syntax highlighting, tables and images. To reduce typing lag on legacy hardware, the preview is rendered manually (click "Render preview").
- **Math formulas**: Based on local MathJax, supports fractions, roots, subscripts/superscripts, integrals, sums, matrices and other LaTeX formulas.
- **Separate save / save as**: The save button (Ctrl+S) overwrites the current file directly; new or read-only documents switch to Save As, with a dedicated "Save As" (Shift+Ctrl+S).
- **Unsaved indicator**: A "not saved" icon appears on the right side of the toolbar and disappears after saving.
- **Settings menu**: Adjust code font size, preview font size and outline font size separately; the preview size applies to body text, headings and code blocks.
- **Outline tree on the left**: Auto-generated from #~###### headings, collapsible, resizable and hideable; clicking a heading jumps both the editor and the preview to that heading, pinned to the top.
- **Editor/preview splitter**: Drag to adjust the ratio and it is remembered; the two panes scroll in sync proportionally.
- **Light / dark theme**: Switch via "Settings → Theme".
- **Remember last document**: Remembers the last opened document (only one cached path) and reopens it on startup.

## Screenshots

![Mango Markdown Editor Screenshot](截图/1.png)
![Mango Markdown Editor Screenshot](截图/2.png)

## Repository Files

| File | Description |
|---|---|
| `Mango-source-code-v1.0.4.7z` | Modified complete source code (v1.0.4) |
| `LICENSE` | Original project license |

## Usage

Download the portable archive from GitHub Releases, extract it, and run `Mango.exe`. No installation is required.

Application settings and cache are stored inside the program directory. Keep the entire folder together when moving or backing up the application.

## Credits and License

Thanks to the original Mango Markdown Editor author and related open-source contributors.

This project is modified and compiled from the original source code and is distributed under the original project's GPL-3.0 license. Copyright and other rights to the original project remain with their respective owners. See the `LICENSE` file in this repository for details.
