# Mango Markdown 编辑器（XP 便携版）

## [下载最新版Download Latest Release](https://github.com/CSLRJ/Mango-XP-Portable/releases/latest)

## [English](#english)

Markdown 是兼顾轻量与排版效果的文档。Windows xp 作为最经典的 Windows 系统之一，仍然有一些忠实用户。时至今日，能够在 Windows xp 系统上运行的 md 编辑器非常少见。我尝试了 CuteMarkEd 软件，它支持 xp 系统，但对公式的支持能力不足。

幸运的是，我找到了公式渲染能力较强的项目 [https://github.com/egrcc/Mango](https://github.com/egrcc/Mango) ，我根据作者的源代码进行了少量改造，增加部分功能，针对老旧硬件进行优化，形成了一个完全便携的软件（不写注册表、不在其他地方保存配置文件） ，帮助 Windows xp 、Windows 7 等老旧操作系统的用户阅读和编辑带有公式的 md 文档。

## 主要特点

- **支持 Windows XP**：已在 Windows XP SP3（32 位）实机验证通过，同时支持 Windows 11。
- **绿色便携**：无需安装，不写入注册表，不在程序目录以外创建软件配置文件，临时文件也可留在程序目录内。
- **完全离线**：MathJax 公式引擎及所需资源全部本地部署，断网也能正常渲染数学公式。
- **多语言界面**：支持简体中文、繁體中文、English，菜单、工具栏提示与内置帮助文档均可切换。
- **Markdown 编辑与预览**：支持代码高亮、表格、图片；为降低老旧电脑键入延迟，采用手动渲染，可按 F5 或点击菜单“预览”生成预览，打开文档时自动生成一次预览。
- **编辑区行号**：左侧显示浅蓝色行号，随代码字号缩放；长行自动换行时行号仍与逻辑行对齐，代码整体悬挂缩进于行号右侧。
- **加粗 / 斜体快捷键**：选中文字后按 Ctrl+B / Ctrl+I 自动加粗或斜体；Ctrl+Shift+B / Ctrl+Shift+I 取消；未选中时在光标处插入标记并将光标置于中间。
- **查找**：Ctrl+F 打开轻量查找条，支持大小写不敏感、上下查找与方向键导航。
- **数学公式**：基于本地 MathJax，支持分数、根号、上下标、积分、求和、矩阵等 LaTeX 公式；使用 `$...$` 与 `$$...$$` 定界。
- **保存与另存为分离**：保存图标（Ctrl+S）直接覆盖当前文件；新建或只读文档自动转为另存为，另有“另存为”（Shift+Ctrl+S）。
- **未保存提示**：工具栏右侧显示“未保存”图标，保存后自动消失。
- **设置菜单**：可分别调整代码/预览/大纲字号、中文字体、西文字体、代码字体与行间距，可设置大纲默认展开层级，并可一键“清除配置”恢复首次运行状态。
- **左侧树状大纲**：依据 #~###### 标题自动生成，可折叠、可拖动宽度、可显示/隐藏、可设置展开层级；点击标题后编辑区与预览区都跳转到该标题并置顶显示。
- **深色/浅色主题**：可在“设置 → 主题”中切换。
- **最近文档与记忆**：自动记录最近 15 份文档及阅读位置；重启后恢复上次文档、阅读位置、显示模式（编辑+预览/仅编辑/仅预览）与窗口大小。

## 软件截图

![Mango Markdown 编辑器截图](%E6%88%AA%E5%9B%BE/11.png)  
![Mango Markdown 编辑器截图](%E6%88%AA%E5%9B%BE/12.png)

## 仓库文件

| 文件 | 说明 |
| --- | --- |
| `Mango-XP-Portable-v1.1.2-Source-Code.zip` | 完整源码 |
| `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip` | 完整源码 |
| `LICENSE` | 原项目许可证 |

- `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip`：会先展示不带公式的预览，等组件加载完毕后再渲染数学公式，预览打开体感更快。其他功能和 `Mango-XP-Portable-v1.1.2` 完全一样

## 使用方法

从 GitHub Releases 下载便携版压缩包，解压后运行 `Mango.exe` 即可，无需安装。

软件配置、缓存等数据保存在程序目录内。移动或备份时，请保留完整文件夹。

## 致谢与许可

感谢 Mango Markdown Editor 原作者及相关开源项目贡献者。

本项目基于原作者源代码修改和编译，遵循原项目 GPL-3.0 许可证。原项目版权及相关权利归原作者所有，详情请参阅仓库中的 `LICENSE` 文件。

---

LRJ  
10 Dec, 2026  
Wuhan, Hubei, China

---

# Mango Markdown Editor (Windows XP Portable Edition)

[简体中文](#mango-markdown-%E7%BC%96%E8%BE%91%E5%99%A8xp-%E4%BE%BF%E6%90%BA%E7%89%88)

Markdown is a document format that balances light‑weightedness and typesetting performance. As one of the most iconic Windows operating systems, Windows XP still retains a group of loyal users. Even today, there are very few Markdown editors capable of running on Windows XP. I tried CuteMarkEd; it works on Windows XP but lacks adequate support for mathematical formulas.

Fortunately, I discovered the project with robust formula‑rendering capabilities at [https://github.com/egrcc/Mango](https://github.com/egrcc/Mango). I made small modifications to the original author’s source code, added several features, and carried out optimizations for legacy hardware. This yielded a fully portable piece of software — it does not write to the Registry and never stores configuration files elsewhere. It helps users of legacy operating systems including Windows XP and Windows 7 read and edit Markdown documents with embedded formulas.

## Features

- **Windows XP support**: Tested and verified on a real Windows XP SP3 (32-bit) system. Also supports Windows 11.
- **Portable**: No installation required. Does not write to the Windows Registry or create application configuration files outside its own directory; temporary files also stay inside the program directory.
- **Fully offline**: MathJax and all required resources are stored locally. Mathematical formulas render without an Internet connection.
- **Multilingual interface**: Simplified Chinese, Traditional Chinese and English; menus, toolbar tooltips and built-in documentation can all be switched.
- **Markdown editing & preview**: Syntax highlighting, tables and images. To reduce typing lag on legacy hardware, the preview is rendered on demand — press F5 or click the Preview menu — and is generated automatically once when a document is opened.
- **Editor line numbers**: light-blue line numbers in the editor gutter scale with the code font size. Wrapped lines keep logical line numbers aligned, with code text hanging to the right of the gutter.
- **Bold / italic shortcuts**: select text and press Ctrl+B / Ctrl+I to wrap it; Ctrl+Shift+B / Ctrl+Shift+I to unwrap; with no selection, markers are inserted at the caret with the caret in the middle.
- **Find**: Ctrl+F opens a lightweight find bar with case-insensitive search, next/previous buttons and arrow-key navigation.
- **Math formulas**: Based on local MathJax, supports fractions, roots, subscripts/superscripts, integrals, sums, matrices and other LaTeX formulas using `$...$` and `$$...$$`.
- **Separate save / save as**: The save button (Ctrl+S) overwrites the current file directly; new or read-only documents switch to Save As, with a dedicated "Save As" (Shift+Ctrl+S).
- **Unsaved indicator**: A "not saved" icon appears on the right side of the toolbar and disappears after saving.
- **Settings menu**: Adjust code/preview/outline font sizes, Chinese/Western/code fonts and line spacing; set the default outline expand level; reset to first-run state with "Clear Config".
- **Outline tree on the left**: Auto-generated from #~###### headings, collapsible, resizable, hideable, with a configurable expand level; clicking a heading jumps both the editor and the preview to that heading, pinned to the top.
- **Light / dark theme**: Switch via "Settings → Appearance → Theme".
- **Recent files & memory**: Up to 15 recent documents (with reading positions) are remembered; on restart the last document, reading position, display mode (split/edit/view) and window size are restored.

## Screenshots

![Mango Markdown Editor Screenshot](%E6%88%AA%E5%9B%BE/21.png)  
![Mango Markdown Editor Screenshot](%E6%88%AA%E5%9B%BE/22.png)

## Repository Files

| File | Description |
| --- | --- |
| `Mango-XP-Portable-v1.1.2-Source-Code.zip` | Complete source code |
| `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip` | Complete source code |
| `LICENSE` | Original project license |

- `Mango-XP-Portable-v1.1.2（预览后渲染公式）-Source-Code.zip`：It shows the preview without formulas first. Mathematical formulas will render after components finish loading for a snappier preview experience. All other features are the same as `Mango-XP-Portable-v1.1.2` .

## Usage

Download the portable archive from GitHub Releases, extract it, and run `Mango.exe`. No installation is required.

Application settings and cache are stored inside the program directory. Keep the entire folder together when moving or backing up the application.

## Credits and License

Thanks to the original Mango Markdown Editor author and related open-source contributors.

This project is modified and compiled from the original source code and is distributed under the original project's GPL-3.0 license. Copyright and other rights to the original project remain with their respective owners. See the `LICENSE` file in this repository for details.

---

LRJ  
10 Dec, 2026  
Wuhan, Hubei, China

---
