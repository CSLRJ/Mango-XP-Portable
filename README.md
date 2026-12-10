# Mango Markdown 编辑器（XP 便携版）

[下载最新版 Download Latest Release](https://github.com/CSLRJ/Mango-XP-Portable/releases/latest)

[English](#english)

<a id="chinese"></a>

Markdown 是兼顾轻量与排版效果的文档格式。Windows XP 作为最经典的 Windows 系统之一，至今仍有一些忠实用户。然而，能够在 Windows XP 系统上运行的 Markdown 编辑器已经非常少见。我尝试过 CuteMarkEd，它支持 XP 系统，但对数学公式的支持能力不足。

幸运的是，我找到了公式渲染能力较强的项目 [Mango](https://github.com/egrcc/Mango)。我基于原作者的源代码进行了少量改造，增加了部分功能，并针对老旧硬件进行了优化，形成了一个完全便携的软件（不写入注册表、不在其他位置保存配置文件），帮助 Windows XP、Windows 7 等老旧操作系统的用户阅读和编辑包含数学公式的 Markdown 文档。

## 主要特点

- **支持 Windows XP**：已在 Windows XP SP3（32 位）实机验证通过，同时支持 Windows 11。
- **绿色便携**：无需安装，不写入注册表，不在程序目录以外创建软件配置文件，临时文件也可保存在程序目录内。
- **完全离线**：MathJax 公式引擎及所需资源全部本地部署，断网也能正常渲染数学公式。
- **多语言界面**：支持简体中文、繁體中文、English，菜单、工具栏提示与内置帮助文档均可切换。
- **Markdown 编辑与预览**：支持代码高亮、表格、图片；为降低老旧电脑的键入延迟，采用手动渲染，可按 F5 或点击菜单中的“预览”生成预览，打开文档时自动生成一次预览。
- **编辑区行号**：左侧显示浅蓝色行号，随代码字号缩放；长行自动换行时，行号仍与逻辑行对齐，代码整体悬挂缩进于行号右侧。
- **加粗 / 斜体快捷键**：选中文字后按 Ctrl+B / Ctrl+I 自动加粗或斜体；Ctrl+Shift+B / Ctrl+Shift+I 取消；未选中时在光标处插入标记并将光标置于中间。
- **查找**：Ctrl+F 打开轻量查找条，支持大小写不敏感、上下查找与方向键导航。
- **数学公式**：基于本地 MathJax，支持分数、根号、上下标、积分、求和、矩阵等 LaTeX 公式；使用 `$...$` 与 `$$...$$` 定界。
- **保存与另存为分离**：保存图标（Ctrl+S）直接覆盖当前文件；新建或只读文档自动转为另存为，另有“另存为”（Shift+Ctrl+S）。
- **未保存提示**：工具栏右侧显示“未保存”图标，保存后自动消失。
- **设置菜单**：可分别调整代码、预览、大纲字号，中文字体、西文字体、代码字体与行间距；可设置大纲默认展开层级，并可一键“清除配置”恢复首次运行状态。
- **左侧树状大纲**：依据 #～###### 标题自动生成，可折叠、可拖动宽度、可显示/隐藏、可设置展开层级；点击标题后，编辑区与预览区都会跳转到该标题并置顶显示。
- **深色 / 浅色主题**：可在“设置 → 主题”中切换。
- **最近文档与记忆**：自动记录最近 15 份文档及阅读位置；重启后恢复上次文档、阅读位置、显示模式（编辑+预览 / 仅编辑 / 仅预览）与窗口大小。

## 软件截图

![Mango Markdown 编辑器截图](%E6%88%AA%E5%9B%BE/11.png)

![Mango Markdown 编辑器截图](%E6%88%AA%E5%9B%BE/12.png)

## 仓库文件

| 文件 | 说明 |
| --- | --- |
| `Mango-XP-Portable-v1.1.2-Source-Code.zip` | 完整源码 |
| `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip` | 完整源码 |
| `LICENSE` | 原项目许可证 |

- `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip`：会先展示不带公式的预览，等组件加载完毕后再渲染数学公式，使预览打开时体感更快。其他功能和 `Mango-XP-Portable-v1.1.2` 完全一样。

## 使用方法

从 GitHub Releases 下载便携版压缩包，解压后运行 `Mango.exe` 即可，无需安装。

软件配置、缓存等数据保存在程序目录内。移动或备份时，请保留完整文件夹。

## 致谢与许可

感谢 Mango Markdown Editor 原作者及相关开源项目贡献者。

本项目基于原作者源代码修改和编译，遵循原项目 GPL-3.0 许可证。原项目版权及相关权利归原作者所有，详情请参阅仓库中的 `LICENSE` 文件。

---

<div align="right">

LRJ  
10 Dec, 2026  
Wuhan, Hubei, China

</div>

---

<a id="english"></a>

# Mango Markdown Editor (Windows XP Portable Edition)

[简体中文](#chinese)

Markdown is a document format that balances lightweight editing with good typesetting capabilities. Windows XP, one of the most iconic Windows operating systems, still has a group of loyal users. However, even today, there are very few Markdown editors capable of running on Windows XP. I tried CuteMarkEd; it works on Windows XP but lacks adequate support for mathematical formulas.

Fortunately, I discovered [Mango](https://github.com/egrcc/Mango), a project with powerful formula-rendering capabilities. I made minor modifications to the original author's source code, added several features, and optimized it for legacy hardware. The result is a fully portable application — it does not write to the Windows Registry or store configuration files outside its own directory. It helps users of legacy operating systems, including Windows XP and Windows 7, read and edit Markdown documents containing mathematical formulas.

## Features

- **Windows XP support**: Tested and verified on a real Windows XP SP3 (32-bit) system. Also supports Windows 11.
- **Portable**: No installation required. Does not write to the Windows Registry or create application configuration files outside its own directory. Temporary files can also be kept inside the program directory.
- **Fully offline**: MathJax and all required resources are stored locally. Mathematical formulas render without an Internet connection.
- **Multilingual interface**: Supports Simplified Chinese, Traditional Chinese and English. Menus, toolbar tooltips and built-in documentation can all be switched between languages.
- **Markdown editing & preview**: Supports syntax highlighting, tables and images. To reduce typing lag on legacy hardware, preview rendering is performed on demand — press F5 or click the Preview menu. A preview is also generated automatically once when a document is opened.
- **Editor line numbers**: Light-blue line numbers appear in the editor gutter and scale with the code font size. Wrapped lines retain correct logical line-number alignment, with code text hanging to the right of the gutter.
- **Bold / italic shortcuts**: Select text and press Ctrl+B / Ctrl+I to apply bold or italic formatting; press Ctrl+Shift+B / Ctrl+Shift+I to remove it. With no selection, formatting markers are inserted at the caret, with the caret positioned between them.
- **Find**: Ctrl+F opens a lightweight find bar with case-insensitive search, next/previous navigation and arrow-key support.
- **Mathematical formulas**: Based on local MathJax. Supports fractions, roots, subscripts and superscripts, integrals, sums, matrices and other LaTeX formulas using `$...$` and `$$...$$`.
- **Separate Save / Save As**: The Save button (Ctrl+S) directly overwrites the current file. New or read-only documents automatically use Save As. A dedicated Save As command is also available (Shift+Ctrl+S).
- **Unsaved indicator**: An unsaved indicator appears on the right side of the toolbar and disappears after saving.
- **Settings menu**: Adjust code, preview and outline font sizes, Chinese and Western fonts, code fonts and line spacing. Set the default outline expansion level, or restore the first-run state using "Clear Config".
- **Outline tree on the left**: Automatically generated from headings # through ######. Supports collapsing, resizing, showing/hiding and configurable expansion levels. Clicking a heading jumps both the editor and preview to that heading and positions it at the top.
- **Light / dark themes**: Switch between themes via "Settings → Theme".
- **Recent files & session memory**: Remembers up to 15 recent documents and their reading positions. On restart, the last document, reading position, display mode (split view / editor only / preview only) and window size are restored.

## Screenshots

![Mango Markdown Editor Screenshot](%E6%88%AA%E5%9B%BE/21.png)

![Mango Markdown Editor Screenshot](%E6%88%AA%E5%9B%BE/22.png)

## Repository Files

| File | Description |
| --- | --- |
| `Mango-XP-Portable-v1.1.2-Source-Code.zip` | Complete source code |
| `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip` | Complete source code |
| `LICENSE` | Original project license |

- `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip`: Displays the preview without formulas first. Mathematical formulas are rendered after the components finish loading, providing a faster-feeling preview experience. All other features are identical to `Mango-XP-Portable-v1.1.2`.

## Usage

Download the portable archive from GitHub Releases, extract it, and run `Mango.exe`. No installation is required.

Application settings and cache are stored inside the program directory. Keep the entire folder together when moving or backing up the application.

## Credits and License

Thanks to the original Mango Markdown Editor author and other open-source contributors.

This project is modified and compiled from the original source code and is distributed under the original project's GPL-3.0 license. Copyright and other rights to the original project remain with their respective owners. See the `LICENSE` file in this repository for details.

---

<div align="right">

LRJ  
10 Dec, 2026  
Wuhan, Hubei, China

</div>

---
