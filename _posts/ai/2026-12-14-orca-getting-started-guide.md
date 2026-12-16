---
layout: post
title: Orca 入门指南：从界面到多 Agent 并行开发
author: deathwhispers
date: 2026-12-14
slug: orca-getting-started-guide
categories:
  - AI
  - General
tags:
  - AI
  - Orca
  - Agent
  - Tools
status: published
---

Orca 是一个开源的「Agent IDE」：它本身不提供模型，而是把你已有的 Claude Code、Codex、Cursor CLI、Gemini CLI 等命令行编程代理装进一个桌面工作台里，让多个 Agent 在各自独立的 Git worktree 中并行干活，再用统一的界面完成对话、看 diff、跑终端、开浏览器、提交代码。

如果说 Claude Code、Codex 是「会写代码的终端程序」，Orca 更像是它们的「驾驶舱」：每个任务一个工作区、每个工作区一套标签页和分屏、每个 Agent 的进度和审批都汇总在侧边栏里。

本文基于 2026 年 12 月的 Orca 1.4.x 版本，从安装、界面、第一个工作区讲起，再覆盖 Chat/Terminal 双模式、代码审查、内置浏览器、快速导航和常用设置，最后简要介绍 Bots、编排、远程执行等进阶能力。

> 说明：Orca 迭代较快，按钮位置和文案可能随版本调整；遇到差异时以应用内界面和 [官方文档](https://orca.dev/docs) 为准。

## 目录

1. [Orca 是什么](#1-orca-是什么)
2. [安装与首次启动](#2-安装与首次启动)
3. [界面总览](#3-界面总览)
4. [第一个工作区：从仓库到 Agent](#4-第一个工作区从仓库到-agent)
5. [Chat 与 Terminal：两种使用方式](#5-chat-与-terminal两种使用方式)
6. [审查代码：Diff 视图与行内批注](#6-审查代码diff-视图与行内批注)
7. [内置浏览器与 Design Mode](#7-内置浏览器与-design-mode)
8. [快速导航：Quick Open 与 Jump Palette](#8-快速导航quick-open-与-jump-palette)
9. [编辑器、终端与文件](#9-编辑器终端与文件)
10. [设置与个性化](#10-设置与个性化)
11. [进阶能力一览](#11-进阶能力一览)
12. [常用快捷键](#12-常用快捷键)
13. [上手建议](#13-上手建议)

## 1. Orca 是什么

理解 Orca 只需要抓住三个关键词：**Agent、Worktree、工作台**。

- **Agent**：真正写代码的是 Claude Code、Codex 等 CLI 代理。Orca 负责启动它们、传递订阅凭据、收集状态和结果。
- **Worktree**：每个任务在独立的 Git worktree 中执行，拥有自己的分支、文件、终端和浏览器。多个 Agent 同时改代码也不会互相覆盖。
- **工作台**：侧边栏管理仓库和工作区，主区域用标签页和分屏摆放 Agent 对话、终端、diff、编辑器和浏览器。

它和常见工具的区别可以这样理解：

| 工具 | 定位 |
| --- | --- |
| GitHub Copilot | 编辑器里的补全插件，偏「辅助写代码」 |
| Claude Code / Codex CLI | 终端里的自主编程代理，一次处理一个任务 |
| Orca | 管理多个 CLI 代理的桌面工作台，强调并行、隔离和统一审查 |

Orca 采用 MIT 协议开源，桌面端支持 macOS、Windows、Linux，另有 iOS/Android 伴侣应用。它不绑定模型，也不替你购买算力——你用的是自己已有的 Agent 订阅和机器。

## 2. 安装与首次启动

### 2.1 安装

macOS 要求 13.4 及以上，推荐用 Homebrew：

```bash
brew install --cask stablyai/orca/orca
```

升级：

```bash
brew upgrade --cask stablyai/orca/orca
```

也可以从 [orca.dev/download](https://orca.dev/download) 或 [GitHub Releases](https://github.com/stablyai/orca/releases/latest) 下载对应平台的安装包：

- **macOS**：`orca-macos-arm64.dmg`（Apple Silicon）或 `orca-macos-x64.dmg`（Intel）
- **Windows**：`orca-windows-setup.exe` 或 ARM64 版本
- **Linux**：AppImage、`.deb` 或 `.rpm`

Linux 的注意点：

- AppImage 首次运行前需要 `chmod +x`，它支持原地自动更新；`.deb`/`.rpm` 不会自更新，需要按应用内提示复制安装命令手动升级。
- Linux 上的 CLI 名称是 `orca-ide`，不是 `orca`（GNOME 的屏幕阅读器占用了这个名字）。
- 使用 AppImage 时，在 **Settings → General → Orca CLI** 里注册命令行工具。

### 2.2 首次启动

第一次打开 Orca，会经历三个步骤：

1. 请求访问你的主目录，用于添加本地仓库。
2. 如果检测到 `~/.claude`、`~/.codex` 或 Ghostty 终端配置，会询问是否导入。导入后，已有的 Agent 配置和终端外观可以延续。
3. 进入空白的落地页，提示你添加第一个仓库。

如果界面是英文，可以在 **Settings → Appearance → Interface language** 切换为中文。Orca 的设置项支持搜索，按 `Cmd-,` 打开设置后直接输入关键词即可定位。

## 3. 界面总览

Orca 的主界面可以分成四个区域：

- **左侧边栏**：仓库、Worktree、Bots、通知入口。每个 Worktree 下方会显示它的 Agent 状态。
- **顶部标签栏**：当前 Worktree 打开的所有标签页，包括 Agent 对话、终端、编辑器、diff、浏览器、PR。
- **主编辑区**：可拆分为多个分屏，任意组合不同类型的标签页。
- **底部状态栏**：显示 Agent 运行状态、更新提示、资源占用等。

![Orca 主界面：左侧 Worktree 列表，中间 Agent 终端，右侧编辑器与文件树](../../assets/images/ai/orca-getting-started/01-workspace-overview.jpg)

几个重要的界面行为：

- **布局按 Worktree 隔离**。每个 Worktree 记住自己的标签页和分屏结构，切换 Worktree 时整个视图一起切换。一个工作区放 Agent，另一个放文档和浏览器，互不干扰。
- **分屏没有类型限制**。把标签页拖到窗格右边缘是左右分屏，拖到底部是上下分屏；分屏可以继续嵌套。常见的摆法是左边 Agent 终端、右上 diff、右下浏览器。
- **状态一眼可见**。Agent 标签会显示「运行中、等待输入、已完成、已完成未读」等状态；侧边栏也会用状态点提示哪个工作区需要你。
- **通知集中在顶部铃铛**。点击铃铛可以看到所有 Worktree 的未读通知，选中后直接跳到对应窗格。macOS 的 Dock 图标也会显示未读数。

![分屏可以任意组合：终端、浏览器、编辑器与 diff 并排](../../assets/images/ai/orca-getting-started/02-split-panes.webp)

## 4. 第一个工作区：从仓库到 Agent

Orca 的核心流程可以概括为：**添加仓库 → 创建 Worktree → 选择 Agent → 观察 → 审查 → 交付**。

### 4.1 添加仓库

在侧边栏点击 **Add Repo**，选择一个本地已克隆的仓库。Orca 会读取 Git 状态，并把默认分支作为 **base ref**（新工作区的起始点）。之后可以在仓库设置里修改。

### 4.2 创建 Worktree

点击仓库名旁的 **+**，进入新建工作区对话框。主要选项有：

- **Project**：选择仓库，也可以从这里新增项目。
- **Run on**：选择在哪台机器上运行。默认是本机，也可以选择已配置的 SSH 主机、远程 Orca Server 或按工作区创建的环境。
- **Branch from**：起始引用，默认是仓库的 base ref（如 `origin/main`），也可以选其他分支、提交 SHA 或远程分支。
- **Agent**：选择要启动的 Agent，或选 **Blank Terminal** 先开一个空终端。可以勾选「设为默认」。
- **Task links**：可选关联 GitHub PR、GitLab MR、Linear Issue 或 Jira Issue。
- **Advanced**：自定义分支名，或指定父工作区（只影响侧边栏层级，不改变 Git 历史）。

任务名可以自己填，例如 `fix-login-race`；留空时 Orca 会随机生成一个海洋生物名字。创建过程在后台进行，对话框会立即关闭，侧边栏出现进度行，你可以继续做别的事，也可以取消或失败重试。

![创建 Worktree 对话框：选择 Project、Run on 和 Agent](../../assets/images/ai/orca-getting-started/03-create-worktree.png)

Orca 在它管理的目录里创建真正的 Git worktree，检出独立分支，然后把工作区打开。你在里面执行普通 `git` 命令完全没问题——它就是标准 worktree，不是虚拟文件系统。关联了 GitHub、Linear 或 Jira 的 Issue 后，也可以在 Orca 的任务列表里直接点 **Start workspace from issue** 创建一个工作区。

![从 Issue 启动工作区：任务详情页里的 Start workspace from issue](../../assets/images/ai/orca-getting-started/04-tasks-from-issues.jpg)

### 4.3 选择 Agent

在工作区启动器里选一个 Agent，或者在终端顶部的 Agent 下拉框里切换。Orca 预置了约 40 种 CLI Agent，常见的有：

- Claude Code、Claude Agent Teams
- Codex
- Cursor CLI
- Gemini
- GitHub Copilot CLI
- OpenCode、Goose、Aider、Amp、Cline、Kimi、Qwen Code 等

Orca 会用正确的工作目录启动 Agent，并转发你的订阅凭据。如果某个 CLI 不在 `PATH` 里，可以在 **Settings → Agents → Command** 里填完整路径。

### 4.4 并行跑三个 Agent

理解 Orca 最好的方式是亲手跑一次「三个 Agent 竞赛」：

1. 用同一个任务创建三个 Worktree，分别选择 Claude Code、Codex、Cursor CLI。
2. 在三个工作区里粘贴同一段提示词。
3. 让它们同时跑，观察侧边栏的状态变化。
4. 结束后分别打开三个 diff，比较实现思路。
5. 留下最好的一份，提交并推送；另外两个一键删除，分支也会一并清理。

![侧边栏展示多个 Worktree 及其下属 Agent 的运行状态](../../assets/images/ai/orca-getting-started/05-agent-statuses.jpg)

这正是 Orca 与传统单 Agent 工具最大的体验差异：比较成本很低，选中哪个再深入。

## 5. Chat 与 Terminal：两种使用方式

同一个 Agent，Orca 提供两种操作界面：**结构化 Chat** 和 **原生 Terminal**。

### 5.1 Chat UI

支持结构化聊天的 Agent（Claude Code、Codex、Gemini、Cursor CLI、OpenCode 等）可以用 Chat 模式打开。界面由对话记录、输入框和 Agent 控制区组成：

- **对话记录**：消息、工具调用、文件链接、diff 卡片、审批卡片、提问卡片都在这里展示。
- **输入框**：支持文本、附件、`@` 引用文件、`/` 斜杠命令、模型与推理强度选择、Plan 模式开关。
- **后台任务条**：跟踪子 Agent、Shell、监控任务和工作流。
- **消息导航**：长对话可以通过右侧消息轨道快速跳转到某条提问。

几个高频操作：

- `/plan` 进入计划模式（Claude、Codex 支持），先出方案再动手。
- `/clear` 清空上下文重新开始，但历史仍保留；`/compact` 压缩上下文。
- `/fork` 从当前回复分叉；`/btw` 或 `/side` 开一个侧聊，不打断主线。
- `/mcp` 查看当前可用的 MCP Server。
- Agent 工作时按 `Enter` 把消息加入队列，`Cmd-Enter` 则直接插入当前回合或调整队列中的第一条。
- 空输入框按 `↑`/`↓` 可以召回之前发过的提示词。

### 5.2 权限与审批

Agent 能不能直接执行命令、改文件，由权限模式决定。在 **Settings → Agents → Agent permissions** 中可以为新会话选择：

- **Manual**：每个敏感操作都询问。
- **Auto**：常规操作由支持的 Agent 自行批准。
- **Yolo**：跳过大部分确认。

需要留意：Orca 默认会给新启动的 Claude、Codex 预填权限绕过参数，除非你选择 **Manual**。刚上手时建议用 Manual 或 Auto，确认 Agent 的行为符合预期后再放宽。

审批和提问会以卡片形式出现在对话里，选择后点 **Submit** 提交。权限变更只影响下一个回合，已经在跑的任务仍按原权限执行。

### 5.3 Terminal 模式

Terminal 模式就是 Agent 原生的命令行界面，适合熟悉 CLI 的用户，也方便执行 Agent 不擅长的交互式操作。

![在 Orca 终端中运行 Agent，标签上显示运行状态](../../assets/images/ai/orca-getting-started/06-terminal.jpg)

两种模式可以互相转换：

- 在 **Settings → Chat UI** 或 **Settings → Agents** 里设置每个 Agent 默认用 Chat 还是 CLI。
- 结构化 Chat 标签没有原地切换终端的入口，但可以在标签菜单里选 **Continue in terminal**，或从 Agent 会话历史里选 **Resume in New Terminal**。
- 终端模式的 Agent 可以在窗格标题栏选 **Show terminal**、**Continue in terminal**，或在支持的终端里选 **Continue in chat**。
- 快捷键 `Cmd-Shift-J` 可以在 Chat 和 Terminal 之间跳转。

## 6. 审查代码：Diff 视图与行内批注

Agent 干完活，最重要的动作是审查。每个 Worktree 都有内置 diff，默认对比它的起始引用（start-from ref），把暂存、未暂存和未跟踪的改动合在一起展示。

Diff 视图支持：

- 双侧行号、按文件折叠、长段未改动代码折叠（默认关闭）、空白字符显示、自动换行。
- 图片对比：并排、滑动、洋葱皮三种模式。
- HTML 文件的 **Open Preview to the Side**。
- 三方合并冲突的内联解决。
- 在 Source Control 面板里暂存文件。
- `F7` / `Shift-F7` 在改动之间跳转。

![Diff 视图与行内批注：在改动行上添加 Note 并批量发送给 Agent](../../assets/images/ai/orca-getting-started/07-annotate-ai-diff.jpg)

真正提升审查效率的是 **Annotate AI Diff**：

1. 把鼠标移到 diff 行上，行号旁出现 **+**。
2. 点击单行，或拖选一段连续行（按住 `Shift` 扩展），也可以把光标放在行上按 `c`。
3. 在评论框里写反馈，支持 Markdown；`Enter` 或 `Cmd-Enter` 保存，`Shift-Enter` 换行，`Esc` 取消。
4. 所有评论写完后，点顶部的 **Send to agent**（部分版本显示为 **Send N note**）。Orca 会把它们打包成一条提示词，并让你选择发给哪个 Agent，或新建一个 Agent。
5. Agent 修改后，评论仍固定在原行，方便逐条核对；解决后点 **Resolve** 折叠。

建议一次性把问题批注完再发送，而不是一条条发。批量反馈能让 Agent 做一次完整修订，避免来回改方向。

审查通过后，可以在 Source Control 或 diff 界面里暂存、提交、推送，并基于当前分支创建 PR。GitHub、GitLab、Linear、Jira 的任务和 PR 也能在 Orca 内关联和查看。

## 7. 内置浏览器与 Design Mode

每个 Worktree 都自带一个 Chromium 浏览器窗格，标签页、历史、Cookie 都按工作区隔离。这意味着你可以让一个 Agent 改前端，同时在同一个工作区里打开页面验证，而不会污染另一个任务的登录态。

基本用法：

- `Cmd-T` 新建浏览器标签，`Cmd-Shift-T` 恢复最近关闭的标签。
- `Cmd-Option-B` 在右侧分屏打开浏览器。
- 地址栏支持历史记录和模糊补全；非 URL 内容用默认搜索引擎。
- 支持 DevTools、页面内查找（`Cmd-F`）、缩放、适应宽度、视口尺寸切换。
- 浏览器 Profile 可以从 Chrome、Edge、Vivaldi 一键导入 Cookie；Google 账号需要在 Orca 内重新登录。
- Agent 也能通过 Orca CLI 操作同一个浏览器，页面上会显示 Agent 的 cursor 和活动标记。

![Worktree 内置浏览器，可与 Agent 终端等其他窗格并排分屏](../../assets/images/ai/orca-getting-started/08-browser-panes.jpg)

**Design Mode** 是把「看到哪里不对」直接变成「让 Agent 改哪里」的工具：

1. 在浏览器工具栏点 **Annotate**，或按 `A` 进入标注模式；`G` 是抓取页面元素，`D` 是在截图上画。
2. 鼠标悬停会高亮元素，点击选中。
3. Orca 会捕获元素的 HTML、附近的 DOM、计算后的 CSS（颜色、字体、间距）、裁剪截图，以及有 source map 时的源码文件和行号。
4. 在标注托盘里写下要改什么，可以收集多条笔记，最后点 **Send** 一起发给当前 Agent。
5. Agent 修改源码后页面热更新，再点一次即可验证效果。

对前端调试来说，这个闭环比「截图 + 口头描述」精确得多。

## 8. 快速导航：Quick Open 与 Jump Palette

Orca 有三个互补的导航入口：

| 入口 | 快捷键（macOS） | 作用 |
| --- | --- | --- |
| Quick Open | `Cmd-P` | 在当前 Worktree 内搜索文件 |
| Jump Palette | `Cmd-J` | 跳转到 Worktree、项目、标签、最近会话 |
| 新标签 omnibox | 点标签栏的 **+** | 搜索已打开标签、文件、URL、Agent |

**Quick Open** 只搜当前 Worktree 的文件，结果按最近使用和匹配质量排序；输入多段路径也能匹配，Git 忽略的文件排在后面。

**Jump Palette** 是跨工作区的「任意门」：

- 空输入时列出最近 6 个 Chat/Terminal，`Cmd-1` 到 `Cmd-6` 可直接打开。
- 输入内容后按仓库分组列出所有 Worktree，也支持按 PR/MR 标题或编号（`#123`、`!123`）查找。
- 按 `Tab` 打开主机/项目过滤菜单，结果可以限定在某个仓库。
- 搜不到现有 Worktree 时，会提供「创建 Worktree」的选项。

![Cmd-J 打开的 Jump Palette：输入名称快速跳转到 Worktree](../../assets/images/ai/orca-getting-started/09-jump-palette.jpg)

**新标签 omnibox** 把「打开什么」合并成一个输入框：输入文件名打开文件，输入网址打开网页，输入一句话走网页搜索。以 `?` 开头可以强制走搜索，跳过文件和标签匹配。旁边的齿轮可以调整动作顺序、隐藏动作或绑定快捷键。

## 9. 编辑器、终端与文件

### 9.1 编辑器

Orca 的编辑器基于 Monaco（VS Code 同款内核），定位是「编辑器优先，而不是完整 IDE」：

- 自动保存：焦点离开编辑器或短暂停顿后保存。
- 冲突保护：保存前检测磁盘上的文件是否被外部修改，冲突时暂停自动保存并给出对比、重载、保留本地、覆盖等选项。
- 标签内可以切换「改动模式」，对比 HEAD，也可以内联显示 Git blame。
- `Cmd-P` 打开文件，`Cmd-Shift-F` 在整个 Worktree 中搜索，`Alt-Z` 切换自动换行，`Cmd-D` 选中下一个相同内容，`Cmd-Click` 跳转定义。
- 类型检查和 lint 建议放在终端窗格里跑，而不是等编辑器内置。

![Orca 内置 Markdown 编辑器：左侧 Worktree 列表，编辑区带格式工具栏](../../assets/images/ai/orca-getting-started/10-markdown-editor.jpg)

### 9.2 终端

终端使用 xterm.js，和 VS Code 同源，但针对 Agent 工作流做了增强：

- Agent 标签显示身份和实时状态（运行中、等待输入、已完成、已完成未读）。
- `Cmd-T` 在当前 Worktree 新开终端，`Cmd-Alt-T`（macOS）用默认 Agent 新开标签。
- `Cmd-D` 向右分屏，`Cmd-Shift-D` 向下分屏，`Cmd-F` 在回滚缓冲区里搜索。
- `Cmd-Option-A` 打开/关闭浮动终端，适合临时执行命令。
- 默认使用系统 `$SHELL` 作为登录 Shell；可在 **Settings → Terminal** 修改 Shell、字体、主题、光标和剪贴板行为。
- 支持从 Ghostty、Warp 导入主题和外观配置。

### 9.3 文件与项目配置

文件树、Markdown 编辑器、图片/PDF 查看器都在 Orca 内。项目级配置主要涉及三个文件：

- `orca.yaml`：仓库级配置，例如 `worktree.sharedDirectories` 声明哪些被 Git 忽略的目录（如 `node_modules`、`.cache`）需要共享到新 Worktree。
- `.worktreeinclude`：列出需要复制到每个新 Worktree 的 Git 忽略文件，例如 `.env`、`.vscode/settings.json`。只支持字面路径。
- 仓库设置：base ref、setup 脚本、归档脚本、侧边栏图标、MCP Server 访问权限等。

新建的 Worktree 是一个干净的检出，没有 `node_modules`、缓存和本地密钥。上面这些机制就是用来解决「新工作区跑不起来」的问题：共享目录用克隆或软链接，敏感小文件用复制。初次使用可以先跳过，遇到依赖缺失再配置。

## 10. 设置与个性化

按 `Cmd-,` 打开设置，顶部搜索框可以直接跳到任意选项。新手最值得先看的几页：

![Settings 的 General 页面：工作区目录、浏览器、编辑器与 diff 默认选项](../../assets/images/ai/orca-getting-started/11-settings-general.jpg)

- **General**：更新策略（Check / Install / Off）、Orca CLI 注册、编辑器换行与行尾、默认主机。
- **Appearance**：主题、强调色、界面密度、字体、界面语言。
- **Chat**：Agent 默认用 Chat 还是 Terminal，可以按 Agent 单独覆盖；跟进消息排队、空闲行为、内联图表。
- **Terminal**：默认 Shell、字体、主题、光标、回滚行数。
- **Agents**：启用/禁用检测到的 CLI、默认 Agent、每个 Agent 的启动命令、权限模式、文件夹信任、保持电脑唤醒。
- **Notifications**：完成提醒、声音、PR 检查失败提醒、允许哪台机器弹通知。
- **Shortcuts**：查看和修改全部快捷键，覆盖项保存在 `~/.orca/keybindings.json`。
- **Browser**：Profile、密码库、默认搜索引擎、链接路由。
- **Integrations**：GitHub、Linear、Jira、Bitbucket、MiniMax。
- **Plugins**：主题、编辑器、面板、命令等扩展。

![Settings → Agents：Chat 与 Terminal 默认模式、默认 Agent 和权限模式](../../assets/images/ai/orca-getting-started/12-settings-agents.png)

还有一个容易被忽略的 **Floating Workspace**：一个与仓库无关的浮动空间，可以放终端、浏览器和 Markdown 标签，适合记笔记或临时查资料。

## 11. 进阶能力一览

下面这些功能不属于「第一天必须会」，但了解它们能帮你判断什么时候该用 Orca。

### 11.1 Bots

Bot 是常驻的助手，可以从 Slack、Linear、GitHub 或定时任务接收工作，用你本机的 Agent 执行，再把结果回报到原渠道。每个 Bot 有自己的身份、目标、记忆和自动化。

在侧边栏 **Bots** 区域点 **+ → New bot or group → New bot**，可以从零创建，也可以从 24 个模板起步。Bot 接到任务后会先做一小部分并展示结果；涉及代码修改时，会交给独立 Worktree 里的 worker 执行，产出的 PR 再回到 Bot。

默认只有所有者能使用 Bot；可以在 **Who can ask** 里授权其他人。由于请求会以你的权限在你的机器上执行，只应添加可信的人。

![Bot 的 Home 视图：按 Needs you、In progress、Planned、Closed 组织任务](../../assets/images/ai/orca-getting-started/13-bot-home.webp)

### 11.2 Agent 编排

编排（Orchestration）是实验性的多 Agent 协作层：一个 coordinator 把大任务拆成多个 Task，启动 worker 在各自的工作区执行，再通过消息和决策门汇总结果。

它通过 Orca CLI 使用，需要先在 **Settings → Experimental** 启用：

```bash
orca orchestration run-create --objective "拆分结算页 QA 并汇总阻塞项"
orca orchestration task-create --spec "检查移动端结算设置布局" --task-title "Billing audit"
orca orchestration worker-start --task <taskId> --worktree current --agent codex
orca orchestration check --run <runId>
```

worker 完成后必须发送 `worker_done`，带上 `taskId` 和 `dispatchId`。coordinator 会在 worker 汇报、提问或需要关注时被唤醒。文档提到当前编排面板暂时不可用，但 CLI 可以正常驱动运行中的 Orca。

### 11.3 Orca CLI

Orca 自带 `orca` 命令行工具，可以从任意 Shell 脚本化控制正在运行的 Orca。先在 **Settings → General → Orca CLI** 注册，然后用下面的命令验证：

```bash
command -v orca
orca status --json
```

常用命令组：

```bash
# 查看工作区
orca worktree ps --json

# 读写终端
orca terminal list --json
orca terminal send --text "npm test" --enter --json
orca terminal wait --for tui-idle --timeout-ms 30000 --json

# 打开文件和 diff
orca file open src/App.tsx
orca file diff src/App.tsx --staged

# 浏览器自动化
orca goto --url https://example.com --json
orca snapshot --json
orca click --element @e3 --json
orca screenshot --json
```

Agent 也可以通过 `orca-cli` 技能获得这套命令的使用知识。这意味着 Agent 能自己创建 Worktree、开终端、操作浏览器、跑定时任务，而不需要你手动点界面。

![通过 CLI 创建 Worktree 后，终端里显示 ready 信息和分支、路径](../../assets/images/ai/orca-getting-started/14-cli-worktree.jpg)

### 11.4 远程与 SSH

Orca 提供三种远程执行方式，全部使用你自己的机器或云账号：

- **SSH Worktree**：在 **Settings → SSH** 添加主机，创建 Worktree 时在 **Run on** 里选择它。Agent 和 Git 在远端运行，编辑器和 diff 留在本地。适合 Linux VPS、GPU 机器和常开开发机。
- **Remote Orca Server**：在一台常开的机器上运行 Orca 运行时，其他设备通过配对连接。会话不会因为笔记本合盖而中断。通常配合 Tailscale 使用；无头 Linux 可以运行 `orca-ide serve --bind <ip> --pairing-address <ip>`。
- **Cloud VM / 按工作区环境**：为每个 Worktree 创建干净、可丢弃的沙箱，通过 `orca.yaml` 和生命周期脚本定义创建、挂起、恢复、销毁。需要在 **Settings → Experimental** 启用，并自带云厂商账号。

![Settings → SSH：管理远程主机并测试连接](../../assets/images/ai/orca-getting-started/15-ssh-settings.jpg)

### 11.5 移动端

iOS/Android 应用可以配对桌面 Orca 或 Remote Orca Server，在手机上查看 Agent 状态、收发消息、浏览和编辑文件、审查改动、提交代码、运行 Quick Commands，甚至创建工作区。Agent 完成或需要输入时会推送通知。

配对码属于敏感信息，桌面端的配对邀请 10 分钟后过期。手机能读取工作区文件、向终端输入并控制 Agent，所以设备安全很重要。桌面应用关闭后，直连/LAN 会话会断开，Relay 连接则跟随桌面端的 Relay 状态。

![Orca 移动端：查看主机状态、恢复会话、账户用量与快捷操作](../../assets/images/ai/orca-getting-started/16-mobile.jpg)

### 11.6 插件与通知

插件可以为 Orca 增加主题、图标、编辑器、语言包、侧边栏面板和命令，插件市场在 [orca.dev/plugins](https://orca.dev/plugins)。也可以通过 `orca plugin create` 从模板创建自己的插件。

通知方面，顶部铃铛汇总所有未读；`Settings → Notifications` 可以控制哪些类别弹系统通知、播放声音、只显示工作区角标，以及哪些主机允许向这台电脑发通知。注意：结构化 Chat 的成功回合只标记未读，不弹系统通知；失败或取消的回合也不会产生未读标记。

## 12. 常用快捷键

下表是 macOS 键位。Windows/Linux 的大部分操作也有对应键位，可以在 **Settings → Shortcuts** 中查看和修改；文档明确给出的几个对应关系是：标签切换 `Ctrl-Shift-]` / `[`、同类型标签切换 `Ctrl-Alt-]` / `[`、终端向右分屏 `Ctrl-Shift-D`、向下分屏 `Alt-Shift-D`、浮动终端 `Ctrl-Alt-A`、Chat/Terminal 切换 `Ctrl-Shift-F11`。

| 操作 | macOS |
| --- | --- |
| 打开设置 | `Cmd-,` |
| Quick Open（文件） | `Cmd-P` |
| Jump Palette（工作区/标签） | `Cmd-J` |
| 工作区内搜索 | `Cmd-Shift-F` |
| 新建终端标签 | `Cmd-T` |
| 用默认 Agent 新建标签 | `Cmd-Alt-T` |
| 终端向右分屏 | `Cmd-D` |
| 终端向下分屏 | `Cmd-Shift-D` |
| 浮动终端 | `Cmd-Option-A` |
| Chat/Terminal 切换 | `Cmd-Shift-J` |
| 下一个/上一个标签 | `Cmd-Shift-]` / `[` |
| 同类型下一个/上一个标签 | `Cmd-Option-]` / `[` |
| 关闭当前标签 | `Cmd-W` |
| 关闭全部编辑器标签 | `Cmd-Option-W` |
| diff 上一个/下一个改动 | `Shift-F7` / `F7` |
| 浏览器新标签 | `Cmd-T` |
| 右侧分屏打开浏览器 | `Cmd-Option-B` |
| 页面内查找 | `Cmd-F` |
| 终端回滚搜索 | `Cmd-F` |
| 切换自动换行 | `Alt-Z` |

## 13. 上手建议

最后给几条实践建议，能少走一些弯路：

1. **先用单仓库、单 Agent 跑通闭环**。添加仓库、创建一个 Worktree、发一个任务、看 diff、提交，完整走一遍，再尝试并行。
2. **权限从 Manual/Auto 开始**。确认 Agent 的行为边界后再用 Yolo。注意 Orca 默认会给 Claude/Codex 预填权限绕过参数。
3. **每个任务一个 Worktree**。不要把多个不相关的改动塞进同一个工作区，否则 diff 会很难审。
4. **审查时用批注而不是逐条发消息**。一次收集完再 **Send to agent**，Agent 的修订质量会高很多。
5. **前端任务打开内置浏览器**。用 Design Mode 选中元素再描述，比截图加文字准确。
6. **记住 `Cmd-P` 和 `Cmd-J`**。文件和工作区导航用键盘完成，比在侧边栏里点快得多。
7. **依赖装不上的问题先看 `orca.yaml`**。新 Worktree 是干净检出，`node_modules`、`.env` 这类被忽略的内容需要共享或复制。
8. **常开的机器上跑 Remote Orca Server**。如果你的任务经常跑很久，把运行时放到常开机器上，笔记本合盖也不会中断。

Orca 的价值不在于「又一个 AI 编辑器」，而在于把多个 Agent 的并行工作变得可管理：隔离、可见、可审查。先用好一个 Worktree，再逐步把并行和远程能力加进来，体验会比一上来就铺开多个 Agent 稳定得多。

> 配图说明：文中截图来自 Orca 官方文档（[orca.dev/docs](https://orca.dev/docs)）及本机界面，版权归 Orca 项目所有，仅用于界面说明。
