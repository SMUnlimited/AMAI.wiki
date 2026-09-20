# 从源码构建

## 建议 AI 脚本

安装 Perl（Windows 上可选 Strawberry Perl 或 ActivePerl）。

在仓库根目录编译某个版本的AI脚本：

```powershell
.\MakeREFORGED.bat
.\MakeTFT.bat
.\MakeROC.bat
```

或编译全部：

```powershell
.\MakeAll.bat
```

生成的AI脚本存放于 `Scripts` 之下。
需要新增、改进、修复时，切勿修改输出的脚本；应修改相应的 `.eai`、版本表格与种族设置等文件，并重新编译。

### 编译优化脚本

编译AI脚本完成后，可运行对应优化器：

```powershell
.\MakeOptREFORGED.bat
.\MakeOptTFT.bat
.\MakeOptROC.bat
```

运行后在 `Scripts\OPTREFORGED`（或对应的 TFT/ROC 目录）创建优化脚本。
运行全部编译时会自动编译优化脚本，无需单独运行。

在命令行下使用通用安装器安装优化脚本：

```powershell
.\InstallVERToMap.bat OPTREFORGED "C:\path\to\Map.w3x" 0
```

版本专用安装器，参数顺序是先选择地图，再选模式；全版本通用安装器则是先选版本、后选地图、最后到模式。请留意区别。

## 策略管理器

可视化编辑器需要安装 Perl/Tk 模块。请从根目录启动以下程序，以便它能找到 `Versions.txt` 与各版本文件夹：

```powershell
perl .\AMAIStrategyManager.pl
```

其工作流程见 [[策略管理器|zh-CN-策略管理器]]。

## 生成 Electron 安装器

当前安装器使用 Angular 16、Electron 22、Node.js 14.15 或更高版本以及 npm。源码存放于 `Electron` 目录：

```powershell
npm install
npm start
```

创建 Windows 发布包：

```powershell
npm run electron:build
```

构建会编译 Angular 渲染进程与 Electron 主进程，打包可执行文件，然后创建一个发布 ZIP，其中包含便携版可执行文件、`MPQEditor.exe` 以及一个独立的、可自定义的 `Scripts` 目录。

常用检查命令：

```powershell
npm run lint
npm test
npm run test:installer
```

Electron 打包面向其运行所在的操作系统。项目有意停留在 Electron 22，以维持既有的操作系统兼容性。



