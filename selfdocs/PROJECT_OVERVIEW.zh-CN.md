# 当前项目结构与内容速览

这份文档用于帮助自己快速理解当前仓库。它不是官方架构文档，而是一份面向二次开发和智能体改造的阅读地图。

## 1. 项目定位

当前仓库是 OpenCode 的 fork。OpenCode 是一个开源 AI coding agent，核心能力包括：

- 命令行入口与 TUI 交互
- Headless API Server
- Web UI
- Electron 桌面端
- 模型 provider、工具调用、权限控制、插件、MCP、项目上下文、会话管理

从开发者视角看，它是一个 Bun monorepo，根目录通过 workspaces 管理 `packages/*`、`packages/console/*`、`packages/stats/*`、`packages/sdk/js` 和 `packages/slack`。

## 2. 根目录关键文件

- `package.json`：根工作区配置和常用脚本入口。
- `bun.lock`：Bun 锁文件。
- `bunfig.toml`：Bun 安装、测试相关配置。
- `turbo.json`：monorepo 任务编排配置。
- `AGENTS.md`：贡献和代码风格约束。
- `CONTRIBUTING.md`：上游贡献说明。
- `SETUP_AND_BUILD.zh-CN.md`：本地安装、运行、编译说明。
- `patches/`：依赖补丁。
- `script/`：仓库级脚本。
- `specs/`：规格或设计相关资料。
- `sdks/`：额外 SDK，例如 VSCode 相关代码。

## 3. 常用根脚本

根目录 `package.json` 中最常用的是：

```powershell
bun dev .
bun dev serve
bun run --cwd packages/app dev
bun run --cwd packages/desktop dev
bun run --cwd packages/desktop build
bun run --cwd packages/desktop package -- --dir
bun turbo typecheck
bun run lint
```

注意：根目录 `test` 脚本故意直接失败，测试应在具体 package 下运行。

## 4. 主要 packages 分组

### Agent 核心链路

- `packages/opencode`：OpenCode CLI 产品层。包含 CLI 命令、agent、provider、session、tool、permission、plugin、MCP、config、server 等高层业务逻辑。
- `packages/core`：核心运行能力包。包含会话 runner、工具、权限、项目上下文、数据库、PTY、文件系统、provider 集成、skill、plugin 等基础模块。
- `packages/server`：服务端 API 层，依赖 `@opencode-ai/core` 和 `@opencode-ai/protocol`。
- `packages/tui`：终端 UI，基于 SolidJS 和 OpenTUI。负责终端中的交互界面、上下文、主题、快捷键、插件槽位等。

### Web 与桌面 UI

- `packages/app`：Web 应用主体，基于 Vite + SolidJS。包含页面、组件、hooks、上下文、i18n、WSL 相关能力等。
- `packages/desktop`：Electron 桌面端。`src/main` 是主进程，`src/preload` 是预加载桥接，`src/renderer` 是渲染端。
- `packages/session-ui`：会话展示相关 UI 组件，例如消息、markdown、工具调用卡片等。
- `packages/ui`：通用 UI 组件、主题、样式 token。
- `packages/web`：官网或 Web 展示相关内容。
- `packages/storybook`：组件开发和预览环境。

### 协议、SDK 与代码生成

- `packages/protocol`：客户端与服务端之间共享的协议定义。
- `packages/schema`：共享 schema。
- `packages/sdk`：SDK 包目录，其中 `packages/sdk/js` 在根 workspace 中单独列出。
- `packages/sdk-next`：下一代 SDK 相关代码。
- `packages/client`：客户端封装。
- `packages/httpapi-codegen`：HTTP API 代码生成工具。

### 插件、模型与扩展

- `packages/plugin`：插件系统和插件 API。
- `packages/llm`：LLM 相关封装。
- `packages/slack`：Slack 集成。
- `packages/identity`：身份相关模块。

### 其他应用与基础设施

- `packages/console`：控制台相关应用、资源、函数、邮件、支持模块等。
- `packages/stats`：统计服务与统计应用。
- `packages/docs`：文档站相关代码。
- `packages/enterprise`：企业版相关内容。
- `packages/containers`：容器相关内容。
- `packages/function`：函数运行相关包。
- `packages/effect-drizzle-sqlite`、`packages/effect-sqlite-node`：Effect 与 SQLite/Drizzle 集成。

## 5. 关键源码入口

### CLI 和 agent 产品层

重点看：

```text
packages/opencode/src/index.ts
packages/opencode/src/cli/
packages/opencode/src/agent/
packages/opencode/src/session/
packages/opencode/src/tool/
packages/opencode/src/provider/
packages/opencode/src/permission/
packages/opencode/src/plugin/
packages/opencode/src/mcp/
packages/opencode/src/config/
```

如果目标是尝试开发自己的智能体，优先阅读 `agent`、`session`、`tool`、`provider`、`permission`、`plugin` 和 `mcp` 这些目录。

### Core 层

重点看：

```text
packages/core/src/session/
packages/core/src/tool/
packages/core/src/permission/
packages/core/src/project/
packages/core/src/system-context/
packages/core/src/plugin/
packages/core/src/skill/
packages/core/src/pty/
packages/core/src/database/
```

`core` 更像可复用运行时基础设施。遇到产品层调用链看不懂时，通常会继续落到这里。

### TUI

重点看：

```text
packages/tui/src/index.tsx
packages/tui/src/component/
packages/tui/src/context/
packages/tui/src/config/
packages/tui/src/plugin/
packages/tui/src/routes/
packages/tui/src/ui/
```

TUI 负责终端交互体验，适合查消息如何展示、输入如何处理、快捷键与主题如何组织。

### Web UI

重点看：

```text
packages/app/src/pages/
packages/app/src/components/
packages/app/src/context/
packages/app/src/hooks/
packages/app/src/i18n/
packages/session-ui/src/components/
packages/ui/src/components/
```

`packages/app` 是 Web 应用主体，`session-ui` 更偏会话消息和工具卡片展示，`ui` 是基础 UI 库。

### Desktop

重点看：

```text
packages/desktop/src/main/
packages/desktop/src/preload/
packages/desktop/src/renderer/
packages/desktop/electron-builder.config.ts
packages/desktop/electron.vite.config.ts
```

桌面端主要负责把 Web UI 包进 Electron，并处理主进程、预加载桥接、打包配置、更新和本地系统能力。

## 6. 运行链路理解

### TUI 开发模式

```text
bun dev .
  -> 根 package.json scripts.dev
  -> packages/opencode/src/index.ts
  -> CLI 命令解析
  -> session / agent / tool / provider / permission
  -> TUI 展示与交互
```

### Headless API Server

```text
bun dev serve
  -> packages/opencode CLI
  -> server 相关命令
  -> packages/server 和 protocol
  -> 对外提供 API
```

### Web UI

```text
bun dev serve
bun run --cwd packages/app dev
  -> API Server 提供后端能力
  -> packages/app 运行 Vite 开发服务
  -> 浏览器访问本地 Web UI
```

### Desktop

```text
bun run --cwd packages/desktop dev
  -> predev 生成开发资源
  -> electron-vite dev
  -> Electron 主进程 + preload + renderer
```

打包本地可运行目录：

```text
bun run --cwd packages/desktop build
bun run --cwd packages/desktop package -- --dir
  -> packages/desktop/dist/win-unpacked/
```

## 7. 智能体改造优先阅读顺序

建议按这个顺序读：

1. `packages/opencode/src/index.ts`：确认 CLI 入口。
2. `packages/opencode/src/cli/`：看命令如何进入不同模式。
3. `packages/opencode/src/session/`：看一次用户输入如何形成会话与消息。
4. `packages/opencode/src/agent/`：看 agent 选择、执行和调度。
5. `packages/opencode/src/tool/` 与 `packages/core/src/tool/`：看工具如何定义、授权、执行和返回结果。
6. `packages/opencode/src/provider/` 与 `packages/llm/`：看模型 provider 如何接入。
7. `packages/opencode/src/permission/`：看文件、命令和工具权限如何控制。
8. `packages/opencode/src/plugin/` 与 `packages/plugin/`：看扩展机制。
9. `packages/opencode/src/mcp/`：看 MCP 工具和外部能力如何接入。
10. `packages/tui/src/` 或 `packages/app/src/`：按你要改 TUI 还是 Web/Desktop 选择 UI 阅读路线。

## 8. 修改前的判断方法

如果要改“智能体行为”，先从 `opencode/src/session`、`opencode/src/agent`、`core/src/session` 查起。

如果要改“工具能力”，先从 `opencode/src/tool`、`core/src/tool` 查起。

如果要改“模型接入”，先从 `opencode/src/provider`、`packages/llm` 查起。

如果要改“权限弹窗或授权规则”，先从 `opencode/src/permission` 和 TUI/Web 对应展示层查起。

如果要改“终端交互体验”，先看 `packages/tui/src`。

如果要改“浏览器或桌面 UI”，先看 `packages/app/src`、`packages/session-ui/src`、`packages/ui/src` 和 `packages/desktop/src`。

## 9. 自用文档约定

`selfdocs/` 用于保存自己的理解笔记、排查记录、设计草稿和本地实验说明。该目录已纳入 Git 跟踪，会随仓库一起提交和同步。

建议后续文档命名：

```text
selfdocs/YYYY-MM-DD-topic.zh-CN.md
selfdocs/agent-reading-notes.zh-CN.md
selfdocs/runtime-debug-notes.zh-CN.md
```
