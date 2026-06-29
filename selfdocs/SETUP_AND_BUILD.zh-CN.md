# OpenCode 本地安装、运行与编译指南

本文档记录在当前仓库中安装依赖、运行开发环境、启动 Web/桌面端，以及编译本地可执行文件的常用步骤。以下命令默认在 Windows PowerShell 中执行。

## 1. 环境要求

- Windows 10 1809 或更高版本
- Git
- Bun 1.3 或更高版本

项目根目录的 `package.json` 指定包管理器为：

```text
bun@1.3.14
```

## 2. 安装 Bun

当前推荐使用 npm 安装 Bun。这样可以避开部分 Windows 环境中官方安装脚本下载 GitHub Release 时遇到的证书链问题。

```powershell
npm install -g bun
```

安装完成后，关闭当前终端并重新打开 PowerShell，然后检查版本：

```powershell
bun --version
bun --revision
```

如果需要安装指定版本，可以执行：

```powershell
npm install -g bun@1.3.14
```

备选安装方式如下。

使用官方 PowerShell 安装脚本：

```powershell
powershell -c "irm bun.sh/install.ps1|iex"
```

如果使用 Scoop：

```powershell
scoop install bun
```

如果使用 Chocolatey：

```powershell
choco install bun
```

升级 Bun：

```powershell
bun upgrade
```

## 3. 进入项目目录

进入本地仓库根目录。如果路径中包含空格，PowerShell 中需要加引号：

```powershell
cd "<项目目录>"
```

## 4. 安装项目依赖

在仓库根目录执行：

```powershell
bun install
```

该命令会读取根目录的 `package.json`、`bun.lock` 和 workspace 配置，安装整个 monorepo 的依赖。

## 5. 运行 OpenCode CLI/TUI 开发模式

查看可用命令：

```powershell
bun dev --help
```

在当前仓库中运行 TUI：

```powershell
bun dev .
```

在其他项目目录中运行 TUI：

```powershell
bun dev "<其他项目目录>"
```

不带目录运行时，根目录脚本等价于：

```powershell
bun run --cwd packages/opencode --conditions=browser src/index.ts
```

## 6. 运行 Headless API Server

启动默认 API Server：

```powershell
bun dev serve
```

默认端口是 `4096`。

指定端口：

```powershell
bun dev serve --port 8080
```

## 7. 运行 Web UI

Web UI 需要 OpenCode API Server 配合运行。

先打开第一个终端，在仓库根目录执行：

```powershell
bun dev serve
```

再打开第二个终端，在仓库根目录执行：

```powershell
bun run --cwd packages/app dev
```

启动后访问终端输出的本地地址，通常类似：

```text
http://localhost:5173
```

## 8. 编译 OpenCode standalone 可执行文件

在仓库根目录执行：

```powershell
bun run --cwd packages/opencode build --single
```

编译产物位于：

```text
packages/opencode/dist/opencode-<platform>/bin/opencode
```

Windows x64 上通常类似：

```text
packages/opencode/dist/opencode-windows-x64/bin/opencode.exe
```

如果只想运行 opencode 包内定义的构建脚本，也可以执行：

```powershell
bun run --cwd packages/opencode build
```

## 9. 运行桌面版开发模式

桌面端位于 `packages/desktop`，使用 Electron 包装 Web UI。

在仓库根目录执行：

```powershell
bun run --cwd packages/desktop dev
```

## 10. 编译并打包桌面版

本地开发优先生成可直接运行的目录版本，避免 Windows 下 NSIS 安装器可能出现的编码问题：

```powershell
bun run --cwd packages/desktop build
bun run --cwd packages/desktop package -- --dir
```

产物通常位于：

```text
packages/desktop/dist/win-unpacked/
```

进入该目录后，可以直接运行生成的 `.exe` 文件。

如果需要生成 Windows 安装包，可以执行：

```powershell
bun run --cwd packages/desktop build
bun run --cwd packages/desktop package
```

如果需要生成 portable 包，可以执行：

```powershell
bun run --cwd packages/desktop build
bun run --cwd packages/desktop package -- --win portable
```

## 11. 常用检查命令

类型检查整个 monorepo：

```powershell
bun turbo typecheck
```

检查 opencode 包：

```powershell
bun run --cwd packages/opencode typecheck
```

运行 lint：

```powershell
bun run lint
```

注意：根目录的 `test` 脚本会直接退出，并提示不要从根目录运行测试。需要测试具体包时，应进入对应 package 或使用对应 package 的脚本，例如：

```powershell
bun run --cwd packages/opencode test
```

## 12. 常见问题

### `bun` 命令找不到

关闭当前终端并重新打开 PowerShell 后再试：

```powershell
bun --version
```

如果仍然找不到，检查 Bun 的安装目录是否已经加入 `PATH`。Windows 上通常位于：

```text
%USERPROFILE%\.bun\bin
```

如果使用 npm 安装，也可以检查 npm 全局 bin 目录是否在 `PATH` 中：

```powershell
npm bin -g
```

### 官方安装脚本报证书错误

如果执行以下命令时出现 `SEC_E_UNTRUSTED_ROOT` 或 `curl: (60)`：

```powershell
powershell -c "irm bun.sh/install.ps1|iex"
```

说明当前 Windows 环境不信任下载链路中的 HTTPS 证书，常见于公司代理、安全软件 HTTPS 检查或系统根证书缺失。此时优先使用 npm 安装：

```powershell
npm install -g bun
```

不建议为了安装运行时工具而使用跳过证书校验的下载方式。

### 路径包含空格导致命令失败

在 PowerShell 中进入目录或传参时请使用双引号：

```powershell
cd "<项目目录>"
```

### Web UI 无法连接

确认 API Server 已经在另一个终端中启动：

```powershell
bun dev serve
```

默认服务地址是：

```text
http://localhost:4096
```

### 桌面版 NSIS 安装器编码错误

在 Windows 下执行桌面版安装包打包时，如果出现类似错误：

```text
Bad text encoding: ...\0-messages.nsh:1
```

说明应用本体通常已经构建成功，但 electron-builder 在生成 NSIS 安装器时遇到了编码兼容问题。优先改用目录产物：

```powershell
bun run --cwd packages/desktop build
bun run --cwd packages/desktop package -- --dir
```

产物位于：

```text
packages/desktop/dist/win-unpacked/
```

如果确实需要安装器，可以尝试清理 NSIS 缓存后重试：

```powershell
Remove-Item -Recurse -Force "$env:LOCALAPPDATA\electron-builder\Cache\nsis-3.0.4.1"
bun run --cwd packages/desktop package
```

### 修改 API 或 SDK 后

如果修改了 API、协议或 SDK 相关代码，可能需要重新生成相关文件：

```powershell
bun run ./script/generate.ts
```
