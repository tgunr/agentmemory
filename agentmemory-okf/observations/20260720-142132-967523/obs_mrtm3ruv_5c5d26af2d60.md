---
type: CommandRun
title: Explore agentmemory TypeScript source and session-related files
description: Terminal find and grep on /Volumes/AI/agentmemory/src
resource: agentmemory://observation/obs_mrtm3ruv_5c5d26af2d60
tags: ["TypeScript project structure", "session management", "agent memory", "commandrun"]
timestamp: 2026-07-20T19:22:59.908499+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 5
confidence: 1
---
# Summary

Explored the agentmemory TypeScript codebase structure and identified session management files. The command revealed the project's modular architecture across providers, CLI tools, MCP server, state layer, and hooks, with session logic concentrated in src/state and src/hooks.

## Facts
- Command ran from /Volumes/AI/agentmemory with exit code 0
- Listed ~52 TypeScript source files under src/ spanning triggers, providers, health, cli, mcp, state, hooks, prompts, and functions directories
- Grep found ~44 files containing "session"
- Key session files include src/state/hermes-sessions.ts, src/hooks/session-start.ts, src/hooks/session-end.ts, src/state/schema.ts, src/types.ts
- Session logic appears concentrated in src/state and src/hooks layers

## Concepts
- TypeScript project structure
- session management
- agent memory

## Files
- `/Volumes/AI/agentmemory/src`
- `src/state/hermes-sessions.ts`
- `src/hooks/session-start.ts`
- `src/hooks/session-end.ts`
- `src/state/schema.ts`
- `src/types.ts`

_Importance: 5 · Confidence: 1_
