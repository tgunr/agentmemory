---
type: CommandRun
title: Checked hermes sessions list help
description: Discovered available CLI filters for listing sessions
resource: agentmemory://observation/obs_mxxxvfx2_8ee74530cbeb
tags: ["CLI session management", "hermes sessions", "commandrun"]
timestamp: 2026-12-22T00:01:45.302291+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 2
confidence: 1
---
# Summary

Ran the hermes sessions list help to discover filtering options. The command supports source filtering, showing all sources, limiting results, and workspace-based filtering by path or basename.

## Facts
- Command: hermes sessions list --help
- Options: --source SOURCE (filter by source like cli, telegram, discord), --all (show all sources incl. cron, webhook, push, kanban, tool, one-shot and empty sessions), --limit LIMIT (max sessions), --workspace NEEDLE (filter by git repo root or project dir via path substring or basename)
- Exit code: 0, no error

## Concepts
- CLI session management
- hermes sessions

_Importance: 2 · Confidence: 1_
