---
type: CommandRun
title: Explored Hermes reminders-kanban plugin configuration
description: Terminal command inspected plugin-data, settings files, and desktop plugin state under /home/davec/.hermes
resource: agentmemory://observation/obs_mxu4bx1p_cd34345b6720
tags: ["Hermes plugin configuration", "reminders-kanban", "SQLite state database", "commandrun"]
timestamp: 2026-12-19T07:51:26.989148+00:00
source: agentmemory
session_id: local-8654eefcbdf9fa83c0a305106bc693eee5f4911b487360925c127405b8d8fa7e
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to discover Hermes reminders-kanban plugin configuration across plugin-data, settings files, and desktop plugins. The inspection revealed SQLite state for kanban-empowered, multiple reminders-kanban runtime config locations, but no PVE enablement flag or pickup desktop settings were found. This matters for understanding the current plugin activation state and configuration layout.

## Facts
- Command ran in /home/davec and listed ~/.hermes/plugin-data contents including kanban-empowered with SQLite state files (state.db, state.db-wal, state.db-shm, leader.lock)
- Reminders-kanban settings files found at ~/.hermes/reminders-kanban/runtime.json, ~/.hermes/reminders-kanban/link-setup.json, and profile-specific runtime.json files under ~/.hermes/profiles
- Desktop plugin directory ~/.hermes/desktop-plugins/reminders-kanban/ contains only plugin.js; no pickup settings found in JSON files
- Grep for reminders-kanban enabled/disabled status in ~/.hermes/config.yaml returned empty (no PVE enablement match found)

## Concepts
- Hermes plugin configuration
- reminders-kanban
- SQLite state database

## Files
- `/home/davec/.hermes/plugin-data/kanban-empowered/state.db`
- `/home/davec/.hermes/reminders-kanban/runtime.json`
- `/home/davec/.hermes/reminders-kanban/link-setup.json`
- `/home/davec/.hermes/desktop-plugins/reminders-kanban/plugin.js`
- `/home/davec/.hermes/config.yaml`

_Importance: 5 · Confidence: 1_
