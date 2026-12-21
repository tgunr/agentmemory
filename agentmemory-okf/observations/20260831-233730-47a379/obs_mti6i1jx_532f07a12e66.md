---
type: CommandRun
title: Inspect Hermes profiles and session sources in state.db
description: Listed ~/.hermes/profiles/ and queried sessions table source distribution
resource: agentmemory://observation/obs_mti6i1jx_532f07a12e66
tags: ["SQLite state database", "Hermes profiles", "session source enumeration", "CLI inspection", "commandrun"]
timestamp: 2026-09-01T04:40:08.538403+00:00
source: agentmemory
session_id: 20260831_233730_47a379
importance: 4
confidence: 1
---
# Summary

Explored the Hermes local state layout, discovering nine named profiles and a large ~451 MB SQLite state database. The sessions table tracks 806 sessions originating from diverse interfaces including CLI, TUI, desktop, web UI, Telegram, BlueBubbles, ACP, cron, kanban, and an unknown source.

## Facts
- Profiles under ~/.hermes/profiles/: ai, cc, default, develop, ollama, personal, ranch, shop, systems
- ~/.hermes/state.db exists, size 473186304 bytes (~451 MB), owned by davec, modified Aug 31 23:39
- Distinct sessions.source values (max 20): acp, bluebubbles, cli, cron, desktop, kanban, telegram, tui, unknown, webui
- Total session count in sessions table: 806

## Concepts
- SQLite state database
- Hermes profiles
- session source enumeration
- CLI inspection

## Files
- `~/.hermes/state.db`
- `~/.hermes/profiles/`

_Importance: 4 · Confidence: 1_
