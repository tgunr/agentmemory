---
type: CommandRun
title: Explored ~/.hermes/ directory structure
description: Listed home directory contents for Hermes AI agent
resource: agentmemory://observation/obs_mxxxa27r_52d3fe677a7c
tags: ["directory exploration", "Hermes agent configuration", "session management", "~/.hermes/", "commandrun"]
timestamp: 2026-12-21T23:45:07.767987+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

A terminal command explored the ~/.hermes/ directory to inspect its structure, revealing a Hermes AI agent home directory with configuration files (config.yaml with numerous backups), session data, databases, caches, logs, and plugin/skill directories. The command completed successfully with no errors.

## Facts
- Command: ls ~/.hermes/ ; ls ~/.hermes/sessions 2>/dev/null | head; find ~/.hermes -maxdepth 3 -type d -name '*session*' 2>/dev/null | head
- Tool: terminal, task_id local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
- Status: ok, duration 573ms, no error
- ~/.hermes/ contains config.yaml (many dated backups), auth.json, sessions/, sessions.db, memories/, skills/, plugins/, logs/, cache/, gateway/, projects.db, kanban.db

## Concepts
- directory exploration
- Hermes agent configuration
- session management
- ~/.hermes/

## Files
- `~/.hermes/`

_Importance: 2 · Confidence: 1_
