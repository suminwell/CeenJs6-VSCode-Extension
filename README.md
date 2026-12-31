<img src="assets/images/ceenjs6.png" alt="CeenJs6" width="64" height="64" align="right">

# CeenJs6

通过局域网或 ADB 连接运行 [CeenJs6](https://github.com/suminwell/CeenJs6) 的 Android 设备。在 VS Code 中按 `F6` 运行当前脚本，查看设备日志，或将整个项目同步到设备。

**yeceen** 独立维护和发布此扩展（`yeceen.ceenjs6`）。它基于 [AutoJs6 的 VS Code 扩展](https://github.com/SuperMonster003/AutoJs6-VSCode-Extension) 开发，与 AutoJs6 和 Auto.js 团队没有隶属关系。

> CeenJs6 is an independent fork maintained by yeceen for the CeenJs6 Android client. It is unaffiliated with the AutoJs6 and Auto.js teams.

[版本记录](CHANGELOG.md) · [反馈问题](https://github.com/suminwell/CeenJs6-VSCode-Extension/issues) · [来源与许可证](#来源与许可证)

## 安装

需要 VS Code 1.85.0 或更高版本，以及 CeenJs6 Android 客户端 6.7.0（内部版本号 3804）或更高版本。

此扩展目前已从 Visual Studio Marketplace 下架。[GitHub 历史版本](https://github.com/suminwell/CeenJs6-VSCode-Extension/releases)中的 `1.0.14.1` 仍使用旧图标。

如需测试当前源码，请按[开发步骤](#开发)生成 VSIX，再从 VS Code 扩展视图的“…”菜单选择“从 VSIX 安装”。

CeenJs6 与 AutoJs6 扩展使用相同的设备端口。如果两者都已安装，请在当前工作区禁用 AutoJs6 扩展，并只在一个 VS Code 窗口启用设备监听。

## 连接设备

打开命令面板，执行 **CeenJs6: 建立设备连接 (Connect)**，选择以下方式之一：

1. **CeenJs6 客户端 / 局域网**：在设备侧拉菜单开启“客户端模式”，输入扩展显示的电脑 IP。电脑监听 TCP 6347。
2. **CeenJs6 服务端 / 局域网**：在设备侧拉菜单开启“服务端模式”，在扩展中输入设备 IP。设备监听 TCP 7347。
3. **CeenJs6 服务端 / ADB**：电脑安装并配置 `adb`，通过 USB 连接设备并授权 USB 调试；在 CeenJs6 开启“服务端模式”后选择 ADB 设备。

连接成功后，设备日志显示在“输出”面板。支持多个设备同时运行、停止及保存脚本，也可使用“指定设备运行”和“保存到指定设备”。

## 常用操作

| 命令 | 快捷键 |
| --- | --- |
| 运行脚本 | F6 |
| 停止当前脚本 | Ctrl+F6 |
| 停止所有脚本 | Ctrl+Shift+F6 |
| 建立设备连接 | Ctrl+Alt+F6；macOS 为 Ctrl+Cmd+F6 |
| 运行项目 | Alt+F6；macOS 为 Cmd+F6 |
| 新建项目 | Ctrl+Alt+6 N；macOS 为 Ctrl+Cmd+6 N |
| 保存项目 | Ctrl+Alt+6 S；macOS 为 Ctrl+Cmd+6 S |

也可以从编辑器标题栏或资源管理器右键菜单执行命令。运行项目时，根目录需要包含 `project.json`。扩展暂不支持 VS Code 断点调试和“命令层级”功能。

## 新建项目与智能补全

执行“CeenJs6: 新建项目”，选择目录，然后在生成的目录运行：

```sh
npm install
```

模板使用 `app.ceenjs` 和 `org.ceenjs.ceenjs6`。项目依赖锁定到 [CeenJs6 声明文件仓库的指定提交](https://github.com/suminwell/CeenJs6-TypeScript-Declarations/tree/f0cf7b1b5ad493fe1bcb8d909d1abc9b3bb0d875)。`npm run dts` 安装项目依赖，`npm run dts-link` 可选择全局安装并创建声明目录软链接，已有的普通目录会保留。

声明文件包含较新的扩展 API，补全提示不代表当前 6.7.0 客户端已经支持该能力，详见声明仓库的 [兼容性说明](https://github.com/suminwell/CeenJs6-TypeScript-Declarations/blob/f0cf7b1b5ad493fe1bcb8d909d1abc9b3bb0d875/docs/COMPATIBILITY.md)。

## 本机 HTTP 控制（可选）

默认关闭。启用设置 `ceenjs6.enableHttpControl` 并重新加载窗口后，可从本机访问：

```sh
curl 'http://127.0.0.1:10347/exec?cmd=stopAll'
```

支持现有命令名称和可选 `path` 参数；接口只监听本机回环地址。设备连接仍通过上述 TCP 或 ADB 方式建立。

## 开发

在本仓库根目录使用 Node.js 22 或更高版本运行以下命令。

```sh
npm ci --ignore-scripts
npm test
npm run package
```

安装包生成在仓库根目录，文件名为 `ceenjs6-<发行号>.vsix`。发行号由上游三段版本和 CEEN 修订号组成。合并上游 `1.0.15` 后从 `1.0.15.1` 开始。VS Code 清单使用三段版本，第三段按 `上游补丁号 × 1000 + 修订号` 生成，例如 `1.0.15.1 → 1.0.15001`。

发布流程见 [PUBLISHING.md](PUBLISHING.md)，版本记录见 [CHANGELOG.md](CHANGELOG.md)。

## 来源与许可证

本项目 fork 自 [SuperMonster003/AutoJs6-VSCode-Extension](https://github.com/SuperMonster003/AutoJs6-VSCode-Extension)，上游源自 [hyb1996/Auto.js-VSCode-Extension](https://github.com/hyb1996/Auto.js-VSCode-Extension)。保留上游作者署名与[历史记录](assets/docs/CHANGELOG.md)，遵循 [GPL-3.0 许可证](LICENSE)。
