<div align="center">

# Blindspot

**看清 AI 改代码时留下的“视野盲区”。**

一款轻量、纯本地运行的代码改动影响可视化工具——把枯燥的红绿 `git diff` 变成一目了然的 **1-Hop（一步邻居）波及范围关系图**。

[English](README.md) | **简体中文**

[![Status](https://img.shields.io/badge/状态-早期架构设计_(Pre--Alpha)-f59e0b?style=flat-square)](#开发路线图-roadmap)
[![License: MIT](https://img.shields.io/badge/开源协议-MIT-10b981?style=flat-square)](LICENSE)
[![Local First](https://img.shields.io/badge/纯本地运行-零云端上传-38bdf8?style=flat-square)](#核心设计原则)

</div>

<p align="center">
  <img src="docs/assets/blindspot-hero.svg" width="100%" alt="Blindspot 交互式 1-hop 代码改动影响图与右侧代码对比抽屉预览" />
</p>

> [!NOTE]
> **当前项目状态 — 早期概念与架构规范阶段（`v0.1` 筹备中）**
> 本仓库目前处于产品定义与技术架构设计阶段，文中的命令行用法与界面示意图代表 `v0.1` MVP 的目标形态（`blindspot-cli` 尚未发布至 npm）。非常欢迎在 Issues 中交流想法与建议！

---

## 为什么要做 Blindspot？

在 AI 编程时代，Agent（Claude Code、Cursor、Codex、Windsurf 等）几秒钟就能连改十几个文件，留给你几百行扁平的红绿 `git diff` 文字。

传统的 `git diff` 有一个致命的**视野盲区（Blind Spot）**：
- 它只告诉你**“哪几行字变了”**；
- 它**绝不会提醒你“旁边有哪些没动过的文件正在调用刚刚被改掉的函数”**。一旦 AI 改了某个函数的返回值或参数，却漏改了上游调用方，项目就会悄悄报错。

而传统的“全项目代码地图”工具又走向了另一个极端：把整个仓库几百个文件全画出来，变成一团谁也看不清的**“毛线球（Hairball）”**。

**Blindspot 只做最克制的中间态**：**只画本次改动的文件/函数，加上与它直接相连的 1-Hop（一步）上下游调用邻居**，把剩下 90% 没动过、也不受牵连的代码全部隐藏，让你在提交存档前几秒钟看清“爆炸波及范围”。

| 对比维度 | 传统 `git diff` / Git 客户端 | 全项目代码架构地图 | 云端 AI PR 审查机器人 | **Blindspot** |
| :--- | :---: | :---: | :---: | :---: |
| 看清具体改了哪几行代码 | 支持 | 不支持 | 支持 | **支持（右侧滑出式抽屉）** |
| 揪出“没改但被波及”的上下游邻居 | 不支持 | 节点过多，难以分辨 | 仅输出长篇文字评论 | **支持（1-Hop 节点高亮）** |
| 拒绝“全仓毛线球”视觉噪音 | 支持 | 不支持（越画越乱） | 支持 | **支持（Diff-First 原则）** |
| 本地未提交前实时查看 | 支持 | 部分支持 | 不支持（需先推上云端 PR） | **支持（本地实时监听刷新）** |

---

## 核心设计原则

1. **Diff-First（反毛线球原则）**
   绝不渲染整个代码仓库。画布上永远只出现**“本次被改动的目标”**与**“一步之遥的直接调用方 / 被调方”**。
2. **纯本地优先 & 零使用门槛**
   目标形态为一行命令（`npx blindspot-cli`）本地即开即用：无需注册登录、不上传任何代码到云端、不依赖特定编辑器，可搭配任意 IDE 或终端 AI 工具同时使用。
3. **优雅降级（确定性解析保底，AI 摘要可选）**
   **零 API Key 开箱即用**：默认完全依靠语法树（AST）分析依赖并展示代码对比；如果你自备了大模型 Key（BYOK），则额外在变更节点上补充一句 15 字以内的“改动意图微摘要”。

---

## `v0.1` MVP 规划功能

- **Git 本地改动捕获**：自动读取工作区未提交的改动（暂存区与未暂存区），同时支持对比最近一次提交（如 `HEAD~1`，防止 AI 自动存档后画布变空）。
- **1-Hop 上下游波及提取**：基于 AST 语法树把改动行号映射到具体函数/模块，自动追踪一步以内的 `import/export` 与函数调用关系。
- **四色语义节点图**：
  - 🟢 **新增（`Emerald` 翠绿）**：本次新创建的文件或函数。
  - 🟡 **修改（`Amber` 琥珀黄）**：本次被改动逻辑或签名的现有函数/模块。
  - 🔴 **删除（`Rose` 玫红）**：本次被移除的函数/模块（直观警示上游是否仍有残留调用）。
  - 🔵 **一步受波及邻居（`Slate / Blue` 灰蓝）**：代码本身**一行未改**，但直接调用了变更目标（或被变更目标调用）的相邻模块。
- **调用链聚光灯 & 点击看 Diff 抽屉**：鼠标悬停任意节点自动高亮整条直接调用链并压暗无关节点；点击节点从右侧滑出高亮代码对比抽屉，并支持一键跳回编辑器对应行。
- **实时监听刷新（Watch Mode）**：后台监听本地文件保存事件，AI 一边改代码，浏览器里的波及范围图一边自动刷新。
- **可选 BYOK 意图微摘要**：当环境变量配置了 `GEMINI_API_KEY`（或兼容 OpenAI 接口的 Key）时，自动用轻量模型为改动节点生成一句话意图标签。

---

## 目标使用方式（规划中）

```bash
# 在任意本地 Git 项目目录下运行，查看当前未提交改动的波及范围
npx blindspot-cli

# 对比上一次提交（适合 AI Agent 已经自动 commit 的场景）
npx blindspot-cli --base HEAD~1

# 可选：自带 API Key 开启节点一句话改动意图摘要（BYOK）
GEMINI_API_KEY="your-key" npx blindspot-cli
```

---

## 技术架构与数据流

```mermaid
flowchart LR
    Git["Git 改动捕获 (git diff -U0 / status)"] --> Mapper["AST 符号定位 (Tree-sitter)"]
    Mapper --> Resolver["1-Hop 上下游解析 (oxc-resolver + git grep)"]
    Resolver --> Schema["GraphData JSON (nodes + edges + hunks)"]
    Schema --> Canvas["交互式影响图画布 (React Flow + ELK 自动布局)"]
    Schema --> Drawer["右侧代码对比抽屉 (Shiki 语法高亮)"]
    Env["可选 BYOK 大模型 Key"] -.->|"异步生成一句话摘要"| Schema
```

### 计划技术选型

| 层级 | 技术方案 | 作用说明 |
| :--- | :--- | :--- |
| **CLI 与本地服务** | Node.js, TypeScript, `commander`, `hono` | 命令行入口，托管预构建前端页面与本地数据接口 |
| **Git 与实时监听** | `simple-git`, `chokidar`, SSE / WebSocket | 提取代码变更行号，文件变动时实时推送前端重绘 |
| **语法树与路径解析** | `web-tree-sitter`, `oxc-resolver` | 函数级定位与 `@/` 等工程路径别名解析（优先打穿 TS/JS，随后扩展 Python） |
| **图渲染与自动排版** | React, Vite, Tailwind CSS, `@xyflow/react`, `elkjs` | 零重叠有向图自动布局、极简暗色画布与调用链高亮 |
| **代码 Diff 视图** | `shiki` / `@git-diff-view/react` | 高对比度暗色主题代码增删行高亮展示 |

---

## 开发路线图（Roadmap）

- [x] **Phase 0 — 概念打磨与架构规范**：明确 Diff-First 反毛线球边界、1-Hop 波及语义与极简暗色视觉规范。
- [ ] **Phase 1 — 工程初始化与解析管线**：搭建 CLI + Vite 前端工程，实现 Git Diff 解析器与 TS/JS 1-Hop AST 依赖提取，输出标准 `{ nodes, edges }` 数据结构。
- [ ] **Phase 2 — 交互式影响图画布**：完成 React Flow 自定义节点卡片、自动排版、四色状态编码与悬停调用链聚焦交互。
- [ ] **Phase 3 — Diff 抽屉与实时热更新**：接入右侧代码 Diff 抽屉、一键唤起编辑器跳转（`vscode://` / `cursor://`）及文件保存实时刷新。
- [ ] **Phase 4 — BYOK 微摘要与单包分发**：接入可选大模型一句话微摘要、补充 Python 语法支持，完成 `npx` 单包即开即用打包。

---

## 开源协议

本项目基于 [MIT License](LICENSE) 开源。
