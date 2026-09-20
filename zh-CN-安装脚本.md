# 安装脚本

下载 AMAI 发布包，并选择与你的魔兽争霸 III 版本匹配的脚本。兼容性表格见 [[首页|zh-CN]]。

请始终在地图副本上操作。安装 AMAI 会修改地图归档文件，而 Windows 的受保护位置可能导致这些修改无法保存。

## 准备地图

大多数安装方式需要可写的 `.w3m` 或 `.w3x` 地图文件。一个实用的位置是：

```text
C:\Users\<username>\Documents\Warcraft III\Maps\AMAI\
```

对于魔兽争霸 III 1.30 及更高版本，先用 [CascView](https://www.zezula.net/en/casc/main.html) 从游戏存储中提取暴雪官方地图，再向提取出的副本安装 AMAI。

## Electron 安装器（Windows 推荐）

1. 下载并解压安装器发布 ZIP。
2. 将随附的 `Scripts` 文件夹保留在 `amai-installer.exe` 旁边。安装器启动时会校验该文件夹，并从中读取编译好的 AI。
3. 启动 `amai-installer.exe`。
4. 选择一张地图或一个文件夹、匹配的脚本版本以及控制台模式。
5. 除非确实需要可读的编译脚本，否则保持启用**优化脚本**。

语言覆盖项用于设置 AMAI/控制台的默认语言，并跳过开场的语言选择提示。

## 命令行安装模式：单张地图

在解压后的 AMAI 根目录中运行对应版本的安装器：

```powershell
.\InstallREFORGEDToMap.bat "C:\Users\<username>\Documents\Warcraft III\Maps\AMAI\Example.w3x" 1
```

适当时可将 `REFORGED` 替换为 `TFT` 或 `ROC`。最后一个参数为：

| 值 | 结果 |
| --- | --- |
| `0` | 不带控制台的 AMAI |
| `1` | 带控制台的 AMAI |
| `2` | 奇数队伍使用 AMAI，偶数队伍使用暴雪 AI |

## 命令行安装模式：整个文件夹

安装 Perl 后，可递归安装到某个文件夹下所有 `.w3m` 与 `.w3x` 文件：

```powershell
perl .\InstallToDir.pl REFORGED "C:\Users\<username>\Documents\Warcraft III\Maps\AMAI" 1
```

## 手动安装到地图

使用 `MPQEditor.exe` 或其他 MPQ 编辑器，将 `Scripts\<VERSION>` 的内容复制到地图内部的 `Scripts` 文件夹下。

- 控制台模式下，需将 `Scripts\<VERSION>\Blizzard.j` 一并复制到 `Scripts\Blizzard.j`。
- 对抗原版 AI 模式下，需在普通脚本之后叠加 `Scripts\<VERSION>\vsai\*.ai` 及其 `Blizzard.j`。

自带的脚本是生成文件。请修改源码表格与 `.eai` 文件，重新构建后再安装重新生成的输出；不要只在 `Scripts` 里维护改动。

## 加载本地资源

此方式让兼容的对战地图无需逐张修改即可使用 AMAI。

在 Windows 上启用本地文件：

```powershell
reg add "HKCU\Software\Blizzard Entertainment\Warcraft III" /v "Allow Local Files" /t REG_DWORD /d 1
```

在 macOS 上：

```bash
defaults write com.blizzard.Warcraft\ III "Allow Local Files" -int 1
```

将所选版本的 `.ai` 文件与 `Blizzard.j` 复制到 `Scripts` 目录：

- 魔兽争霸 III 1.32.6 及更早版本：游戏根目录。
- 魔兽争霸 III 1.32.7 及更高版本：游戏根目录下的 `_retail_\Scripts` 或 `_ptr_\Scripts`。

然后在标准对战地图上开始一局自定义游戏。

## 从地图卸载

```powershell
.\UninstallCommander.bat "C:\Users\<username>\Documents\Warcraft III\Maps\AMAI\Example.w3x"
.\Uninstall.bat "C:\Users\<username>\Documents\Warcraft III\Maps\AMAI\Example.w3x"
```

针对整个文件夹：

```powershell
perl .\UninstallDir.pl "C:\Users\<username>\Documents\Warcraft III\Maps\AMAI" 1
```


