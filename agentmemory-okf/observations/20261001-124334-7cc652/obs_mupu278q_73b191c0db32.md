---
type: CommandRun
title: List image-classifier project root and locate config/doc files
description: Directory listing of /Users/davec/Desktop/DXF/image-classifier plus find for *.md/*.py/*.yaml/*.toml at depth 2
resource: agentmemory://observation/obs_mupu278q_73b191c0db32
tags: ["project structure exploration", "Vite TypeScript project", "AGENTS.md documentation", "Vercel deployment", "Node.js server", "目录结构探索", "commandrun"]
timestamp: 2026-10-01T17:53:45.765536+00:00
source: agentmemory
session_id: 20261001_124334_7cc652
importance: 3
confidence: 1
---
# Summary

The agent explored the root of the image-classifier project to map its layout and find documentation or config files. The find only surfaced AGENTS.md, revealing the project is a Vite/TypeScript Node application with a server directory, scripts, migrations, and Vercel config rather than a Python codebase. AGENTS.md is the key documentation entry point for further reading.

## Facts
- Project root: /Users/davec/Desktop/DXF/image-classifier (26 entries, owned by davec:staff)
- Node/TypeScript + Vite stack: package.json, package-lock.json (264KB), tsconfig.json, vite.config.ts (6827 bytes), eslint.config.mjs, .prettierrc, .nvmrc (7 bytes), .node_modules.lock
- Directories present: src, server, scripts (28 entries), public, migrations, screenshots (11 entries), attachments, .output, .vercel, .grok (13 entries), .git, node_modules (264 entries)
- AGENTS.md exists at root and is 10,446 bytes (last modified Sep 30 10:44); it was the ONLY file matched by the find for *.md, *.py, *.yaml, *.toml at maxdepth 2
- No Python, YAML, or TOML files found within depth 2 — classifier logic is likely TypeScript/Node, not Python
- Other root files: .gitignore (60 b), startup.sh (executable, 169 b), vercel.json (70 b), package.json (3597 b)
- Repos includes .output and .vercel directories, suggesting a Vercel deployment workflow
- Command exit code 0, no errors

## Concepts
- project structure exploration
- Vite TypeScript project
- AGENTS.md documentation
- Vercel deployment
- Node.js server
- 目录结构探索

## Files
- `/Users/davec/Desktop/DXF/image-classifier/AGENTS.md`
- `/Users/davec/Desktop/DXF/image-classifier/package.json`
- `/Users/davec/Desktop/DXF/image-classifier/vite.config.ts`
- `/Users/davec/Desktop/DXF/image-classifier/tsconfig.json`
- `/Users/davec/Desktop/DXF/image-classifier/startup.sh`
- `/Users/davec/Desktop/DXF/image-classifier/vercel.json`

_Importance: 3 · Confidence: 1_
