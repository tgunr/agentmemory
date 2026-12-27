---
type: CommandRun
title: Explore kilocode task storage and settings
description: Terminal inspection of VS Code kilocode extension global storage
resource: agentmemory://observation/obs_muxu722l_fc9c3dfc806b
tags: ["VS Code extension storage", "kilocode task management", "mcp settings", "commandrun"]
timestamp: 2026-10-07T08:19:41.756074+00:00
source: agentmemory
session_id: 20261006_035053_a8bfca
importance: 3
confidence: 1
---
# Summary

The command inspected the kilocode extension's task and settings directories under VS Code global storage. It listed UUID-named task directories with modification times from late March to early April 2026, found settings files including custom_modes.yaml and mcp_settings.json, and confirmed no settings file references "imgtagplus".

## Facts
- Task directory path: ~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks
- Task directories are UUID-named; at least 10 exist
- Newest task modification time: 2026-04-01 17:44 for directory 019d498c-a781-7137-8e0c-bb2bc573b574
- Other recent task mtimes range from 2026-03-28 to 2026-04-01
- Settings directory contains: custom_modes.yaml, mcp_settings.json, mcp_settings.json.backup
- Grep for "imgtagplus" in settings JSON files found no matches (exit code 1)

## Concepts
- VS Code extension storage
- kilocode task management
- mcp settings

## Files
- `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/tasks`
- `~/Library/Application Support/Code/User/globalStorage/kilocode.kilo-code/settings`

_Importance: 3 · Confidence: 1_
