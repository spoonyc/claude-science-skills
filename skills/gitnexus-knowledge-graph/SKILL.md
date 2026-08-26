---
name: gitnexus-knowledge-graph
description: MCP-native knowledge graph engine for AI coding agents. Indexes entire repos into a structured graph (functions, classes, imports, call chains, execution flows) using Tree-sitter ASTs and exposes it via 7 MCP tools. Gives Claude Code, Cursor, and other agents full codebase structural awareness so they stop missing dependencies and breaking call chains. Use when vibe coding large projects, refactoring, understanding unfamiliar codebases, or before making changes that could have cascading effects.
---

# GitNexus — Knowledge Graph for AI Coding Agents

**The nervous system for agent context.** Indexes any codebase into a knowledge graph — every dependency, call chain, cluster, and execution flow — then exposes it through smart MCP tools so AI agents never miss code.

## Quick Access

**Source:** https://github.com/abhigyanpatwari/GitNexus
**Web UI:** https://gitnexus.vercel.app (no install needed)
**CLI install:** `npm install -g gitnexus`
**Discord:** https://discord.gg/MgJrmsqr62

## What It Solves

The quiet failure mode: you ask an AI agent to modify a function. It does it confidently and incorrectly — because it had no idea 47 other functions depended on the return type it changed. Breaking changes ship. Tests scream. You untangle what the agent should have known.

GitNexus pre-computes the entire dependency structure. When an agent asks "what depends on this function?", it gets a complete, confidence-scored answer in one query.

## Install

```bash
# CLI + MCP server
npm install -g gitnexus

# Or via npx (no install)
npx gitnexus analyze
```

## Quick Start

```bash
# 1. Index a repository
cd /path/to/your/repo
gitnexus analyze

# 2. Add to Claude Code
claude mcp add gitnexus -- npx gitnexus mcp

# 3. Start asking
# "What depends on this function before I change it?"
```

## MCP Tools (7 tools + 2 prompts)

| Tool | What it does |
|------|-------------|
| **impact** | Blast radius analysis — given a symbol, returns every upstream caller with confidence scores |
| **context** | 360° view of any symbol: callers, callees, processes it participates in |
| **query** | Process-grouped hybrid search across the codebase |
| **detect_changes** | Git-diff impact analysis — maps changed lines to processes, assigns risk level |
| **rename** | Coordinated multi-file symbol renames with dry-run mode |
| **cypher** | Raw Cypher graph queries for custom traversals |
| **list_repos** | Multi-repo support via global registry at `~/.gitnexus/` |

**Prompts:**
- **detect_impact** — pre-commit checklist: scope, affected processes, risk level
- **generate_map** — architecture documentation from the graph, with Mermaid diagrams

## The --skills Flag (Game Changer)

```bash
gitnexus analyze --skills
```

This auto-generates a custom `SKILL.md` for each functional area of the codebase under `.claude/skills/generated/`. Each skill describes that module's key files, entry points, execution flows, and cross-area connections — so an AI agent working in the auth module gets targeted context for that area, not a generic overview.

Skills regenerate on each run — stays current automatically.

## How It Works

1. **Structure phase** — walks file tree, maps folder/file relationships
2. **Parse phase** — Tree-sitter ASTs extract every function, class, method, interface
3. **Resolution phase** — cross-file: resolves imports, calls, class heritage, constructor inference
4. **Clustering** — Leiden community detection groups related symbols, assigns cohesion scores
5. **Process tracing** — traces execution flows from entry points through full call chains
6. **Indexing** — BM25 keyword + semantic vectors + RRF fusion, stored in LadybugDB

Everything runs **locally** — no code leaves your machine.

## Editor Support

| Editor | Support Level |
|--------|--------------|
| **Claude Code** | MCP + skills (deepest) |
| **Cursor** | MCP + skills |
| **Codex** | MCP + skills |
| **OpenCode** | MCP + skills |
| **Windsurf** | MCP only |

## For Casey's Workflow

**Before any significant change in a vibe coding session:**
```
gitnexus analyze --skills
```
Then ask: "What's the blast radius if I change this function?"

**Before committing:**
```
detect_impact on the changed files
```

This prevents the #1 vibe coding failure: shipping breaking changes because the agent didn't know what depended on what.

## Repo

`references/repo/` — cloned from `https://github.com/abhigyanpatwari/GitNexus`
