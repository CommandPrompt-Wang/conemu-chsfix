# conemu-chsfix

基于 ConEmu **23.07.24（230724）** 的 Windows 7 x64 中文网格修复。用于 Cmder 或独立 ConEmu，配套项目是 [msedit-win7](https://github.com/CommandPrompt-Wang/msedit-win7)。

## 安装到 Cmder

1. 从 [Releases](https://github.com/CommandPrompt-Wang/conemu-chsfix/releases/latest) 下载 `conemu-chsfix-230724-x64.zip`。确认当前使用的是 **230724 64 位** ConEmu。
2. 保存打开的文件并退出使用这套 ConEmu 的窗口。在 Cmder 的 `vendor\conemu-maximus5` 目录下，备份这两个文件，然后保留覆盖包中的目录结构进行替换。

   - `ConEmu64.exe`
   - `ConEmu\ConEmuHk64.dll`

   回退时退出 Cmder，再将两个备份一起恢复到原路径。
3. 重新启动 Cmder。Win7 上的 UTF-8 终端应用会自动使用修复路径。二进制覆盖包只包含上面两个组件和许可证，请保留原安装的其余文件。

## Cmder / ConEmu 设置

重新启动后，检查以下两项：

- **通用 → 字体**：关闭 **Compress long strings to fit space**。这项设置会为长行重新压缩字符间距，中文双格和英文单格混排时容易破坏表格、边框和编辑网格的对齐。
- **按键和宏 → 鼠标**：开启 **发送鼠标消息到控制台（console）**，让 edit 收到点击、拖动和滚轮事件。

## 修复内容

- 在 Win7 上，把请求 UTF-8 的应用输出送进支持中文双格的控制台缓冲区，并保留 UTF-8 解码。
- 按屏幕格数计算行尾，避免整行重绘触发意外滚屏。
- 绘制高亮、边框以及转发 VT 鼠标事件时，按双格字符折叠前的列数换算。

发布包在 Windows 7 SP1 x64 的 Cmder 中验证了中文行尾光标、菜单命中、菜单高亮和下拉边框。

## 从源码构建

本分支基于上游标签 `v23.07.24`，适配差异也可见 [win7-cjk-output.patch](win7-cjk-output.patch)。克隆后在仓库根目录执行：

```powershell
git submodule update --init
msbuild src\ConEmu.vcxproj /m /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143
msbuild src\ConEmuHk.vcxproj /m /p:Configuration=Release /p:Platform=x64 /p:PlatformToolset=v143
```

发布包使用 Visual Studio 2022 的 MSVC 工具集。输出位于 `Release\ConEmu64.exe` 和 `Release\ConEmu\ConEmuHk64.dll`。

## 上游 ConEmu 文档

## About ConEmu

[![master build status](https://dev.azure.com/MaksimMoisiuk/conemu/_apis/build/status/Maximus5.ConEmu?branchName=master&label=master)](https://dev.azure.com/MaksimMoisiuk/conemu/_build/latest?definitionId=1&branchName=master&label=master)
[![daily build status](https://dev.azure.com/MaksimMoisiuk/conemu/_apis/build/status/Maximus5.ConEmu?branchName=daily&label=daily)](https://dev.azure.com/MaksimMoisiuk/conemu/_build/latest?definitionId=1&branchName=daily&label=daily)

[ConEmu-Maximus5](https://conemu.github.io) is a Windows console emulator with tabs, which represents
multiple consoles as one customizable GUI window with various features.

Initially, the program was created as a companion to
[Far Manager](http://en.wikipedia.org/wiki/FAR_Manager),
my favorite shell replacement - file and archive management,
command history and completion, powerful editor.

Today, ConEmu can be used with any other console application or simple GUI tools
(like PuTTY for example). ConEmu is an active project, open to
[suggestions](https://github.com/Maximus5/ConEmu/issues).

<a href="https://www.fosshub.com/ConEmu.html">![Fosshub.com ConEmu mirror](https://github.com/Maximus5/ConEmu/wiki/downloads-new.png)</a>
<a href="https://conemu.github.io/donate.html">![Donate](https://github.com/Maximus5/ConEmu/wiki/donate-new.png)</a>

Take a look at [screencast](http://dotnetsurfers.com/blog/2013/12/15/developer-tools-screencast-7-conemu/) about ConEmu.

This fork grew up from ConEmu by Zoin.


## License (BSD 3-clause)
    THIS SOFTWARE IS PROVIDED BY THE AUTHOR ''AS IS'' AND ANY EXPRESS OR
    IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES
    OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED.

See [Release/ConEmu/License.txt](https://github.com/Maximus5/ConEmu/blob/master/Release/ConEmu/License.txt) for the full license text.


## Some links
Wiki: https://conemu.github.io/en/TableOfContents.html
What's new: https://conemu.github.io/en/Whats_New.html
Release stages: https://conemu.github.io/en/StableVsPreview.html
Donate this project: <a ref="https://conemu.github.io/donate.html" rel="nofollow">https://conemu.github.io/donate.html</a>



## Description
ConEmu starts a console program in hidden console window and provides
an alternative customizable GUI window with various features:

  * smooth window resizing;
  * tabs and splits (panes);
  * easy run old DOS applications (games) in Windows 7 or 64bit OS (DosBox required);
  * quake-style, normal, maximized and full screen window graphic modes;
  * window font anti-aliasing: standard, clear type, disabled;
  * window fonts: family, height, width, bold, italic, etc.;
  * using normal/bold/italic fonts for different parts of console simultaneously;
  * cursor: standard console (horizontal) or GUI (vertical);
  * and more, and more...

### Far Manager related features
  * tabs for editors, viewers, panels and consoles;
  * thumbnails and tiles;
  * show full output (1K+ lines) of last command in editor/viewer;
  * customizable right click behaviour (long click opens context menu);
  * drag and drop (explorer style);
  * and more, and more...

All settings are read from the registry or ConEmu.xml file, after which the
[command line parameters](https://conemu.github.io/en/CommandLine.html)
are applied. You may easily use several named configurations (for different PCs for example).


## Requirements
  * Windows XP or later for 32-bit.
  * Windows Vista or later for 64-bit.


## Installation
In general, ConEmu installation is easy.
Just unpack or install to any folder and run `ConEmu.exe`.

Read [Installation wiki](https://conemu.github.io/en/Installation.html)
about release stages, distro packets, some warnings and much more...


## Building from sources
https://github.com/Maximus5/ConEmu/blob/master/src/HowToBuild.md

## Screenshots
![Splits and tabs in ConEmu](https://github.com/Maximus5/ConEmu/wiki/ConEmuSplits.png)

![ConEmu+Powershell inside Windows Explorer pane](https://github.com/Maximus5/ConEmu/wiki/ConEmuInside.png)

[More screenshots](https://conemu.github.io/en/Screenshots.html)
