<div align="center">

# Blindspot

**See the blind spots in your AI diffs.**

A lightweight, local-first diff impact visualizer that turns flat `git diff` output into a focused **1-hop blast-radius graph**.

**English** | [简体中文](README.zh-CN.md)

[![Status](https://img.shields.io/badge/status-design_%26_spec_(pre--alpha)-f59e0b?style=flat-square)](#roadmap)
[![License: MIT](https://img.shields.io/badge/license-MIT-10b981?style=flat-square)](LICENSE)
[![Local First](https://img.shields.io/badge/local--first-zero_cloud-38bdf8?style=flat-square)](#core-design-principles)

</div>

<p align="center">
  <img src="docs/assets/blindspot-hero.svg" width="100%" alt="Blindspot interactive 1-hop diff impact graph and code diff drawer preview" />
</p>

> [!NOTE]
> **Project Status — Early Design & Specification (`v0.1` Planning)**
> Blindspot is currently in the architecture and specification stage. The CLI commands and UI shown here represent the target `v0.1` MVP design (`blindspot-cli` is not yet published to npm). Contributions, feedback, and architecture discussions are welcome via Issues!

---

## Why Blindspot?

In the AI coding era, agents (Claude Code, Cursor, Codex, Windsurf, etc.) modify a dozen files in seconds—leaving you with hundreds of lines of flat red/green `git diff` text.

Raw `git diff` has a fundamental **blind spot**:
- It only shows **lines that changed**.
- It **never shows untouched callers** that depend on the function, return shape, or signature that just changed.

Meanwhile, traditional full-codebase dependency visualizers fail in the opposite direction: rendering an entire repository produces an unreadable **"hairball"** of hundreds of nodes.

**Blindspot sits strictly in the middle:** it renders **only** what changed in your working tree plus its **immediate 1-hop upstream callers and downstream callees**—hiding the other 90%+ of untouched code so you can verify architectural impact in seconds.

| Approach | Shows Exact Code Diff? | Surfaces Untouched 1-Hop Callers? | Avoids Full-Repo Hairball? | Works Locally Before Commit/PR? |
| :--- | :---: | :---: | :---: | :---: |
| Raw `git diff` / Standard Git GUIs | Yes | No | Yes | Yes |
| Full-Repo Architecture Maps | No | Overwhelming | No | Varies |
| Cloud AI PR Review Bots | Yes | Text-only comments | Yes | No (waits for PR) |
| **Blindspot** | **Yes (Slide-over Drawer)** | **Yes (1-Hop Graph)** | **Yes (Diff-First)** | **Yes (Live Local Watch)** |

---

## Core Design Principles

1. **Diff-First (Anti-Hairball)**
   Never render the whole repository. Only display modified files/symbols and their direct 1-hop neighbors (callers & callees). Everything else stays hidden.
2. **Local-First & Zero-Friction**
   Designed to run locally via `npx blindspot-cli` with zero login, zero cloud uploads, and zero database setup—working alongside any IDE or terminal coding agent.
3. **Graceful Degradation (Deterministic First, BYOK AI Optional)**
   Works 100% out-of-the-box with pure AST analysis and syntax-highlighted diffs—no API key required. If you optionally provide an LLM key (BYOK), nodes are enriched with concise `<15-word` intent micro-summaries.

---

## Planned MVP Features (`v0.1`)

- **Git Working-Tree & Commit Diff Capture**: Inspect uncommitted changes (staged + unstaged via `git diff -U0`) or compare against recent commits (e.g., `HEAD~1`) when agents auto-commit.
- **1-Hop Blast-Radius Extraction**: Map changed line ranges to enclosing functions/classes/modules via AST parsing and resolve 1-hop `import/export` and call relationships.
- **Color-Coded Impact Graph**:
  - 🟢 **Added (`Emerald`)**: Newly introduced files or functions.
  - 🟡 **Modified (`Amber`)**: Existing functions/modules altered in the current diff.
  - 🔴 **Deleted (`Rose`)**: Removed functions/modules ( highlighting potentially broken callers).
  - 🔵 **1-Hop Impacted Neighbor (`Slate / Blue`)**: Untouched upstream callers or downstream callees directly connected to a changed symbol.
- **Call-Chain Focus & Click-to-Diff Drawer**: Hover any node to highlight its active call path and dim unrelated nodes; click any node to inspect its syntax-highlighted hunk diff in a slide-over drawer.
- **Live Watch Mode**: Auto-refresh the impact graph in real time via `chokidar` + SSE/WebSocket while your AI agent edits files.
- **Optional BYOK Micro-Summaries**: Set `GEMINI_API_KEY` (or an OpenAI-compatible key) to annotate modified nodes with lightweight one-line intent labels.

---

## Target CLI Experience (Planned)

```bash
# Run inside any local Git repository to inspect uncommitted changes
npx blindspot-cli

# Compare against the previous commit (useful when an AI agent auto-commits)
npx blindspot-cli --base HEAD~1

# Optional: enable <15-word intent micro-summaries on modified nodes (BYOK)
GEMINI_API_KEY="your-key" npx blindspot-cli
```

---

## Architecture Overview

```mermaid
flowchart LR
    Git["Git Diff Capture (git diff -U0 / status)"] --> Mapper["AST Symbol Mapper (Tree-sitter)"]
    Mapper --> Resolver["1-Hop Neighbor Resolver (oxc-resolver + git grep)"]
    Resolver --> Schema["GraphData JSON (nodes + edges + hunks)"]
    Schema --> Canvas["Interactive Graph UI (React Flow + ELK Layout)"]
    Schema --> Drawer["Slide-Over Code Diff Drawer (Shiki)"]
    Env["Optional BYOK LLM Key"] -.->|"Async <15w intent labels"| Schema
```

### Planned Tech Stack

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Runtime & CLI** | Node.js, TypeScript, `commander`, `hono` | Zero-config CLI entry point & local static/API server |
| **Git & File Watch** | `simple-git`, `chokidar`, SSE / WebSocket | Live diff capture and real-time browser refresh |
| **AST & Resolution** | `web-tree-sitter`, `oxc-resolver` | Fast symbol mapping & path alias (`@/`) resolution (TS/JS first, Python next) |
| **Graph Canvas** | React, Vite, Tailwind CSS, `@xyflow/react`, `elkjs` | Deterministic auto-layout with zero overlapping nodes |
| **Diff Inspector** | `shiki` / `@git-diff-view/react` | High-contrast dark-mode syntax-highlighted unified diffs |

---

## Roadmap

- [x] **Phase 0 — Concept & Architecture Specification**: Define Diff-First rules, blast-radius boundaries, and UI telemetry language.
- [ ] **Phase 1 — Project Setup & Data Pipeline**: Initialize CLI + Vite frontend workspace; build Git diff parser and TS/JS 1-hop AST analyzer outputting `{ nodes, edges }` JSON.
- [ ] **Phase 2 — Interactive Graph Canvas**: Implement React Flow custom node cards, automated layout, color states, and call-chain hover focus.
- [ ] **Phase 3 — Diff Drawer & Live Watch**: Add slide-over syntax-highlighted diff drawer, one-click IDE jump (`vscode://` / `cursor://`), and live file-watch updates.
- [ ] **Phase 4 — Optional BYOK Summaries & Packaging**: Add optional LLM micro-summaries, Python grammar support, and single-command `npx` packaging.

---

## License

Released under the [MIT License](LICENSE).
