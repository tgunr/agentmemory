---
type: CommandRun
title: Removed duplicate BetterTouchTool F1 triggers
description: Terminal osascript cleanup of BTT shortcut triggers
resource: agentmemory://observation/obs_mwzb8h74_2f8aeb1b5059
tags: ["BetterTouchTool", "osascript", "macOS trigger management", "commandrun"]
timestamp: 2026-11-27T18:23:52.336331+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The agent ran a terminal command using osascript to delete two duplicate BetterTouchTool triggers matching shortcut key code 122 (F1). After deletion, verification confirmed exactly one F1 trigger remains with UUID 7FCCCA7C-2D6D-45C0-B3A6-78B31A8CE021. The command was auto-approved under a saved 'always' approval policy despite being flagged for script execution via -e/-c flags.

## Facts
- Deleted two duplicate triggers: AD17FB54-C312-494F-A429-5A126F079BFC and A982D37D-B6FE-4E35-8E98-E1D9DF6B6FA2
- One F1 trigger remains: UUID 7FCCCA7C-2D6D-45C0-B3A6-78B31A8CE021
- Command used osascript delete_trigger and get_triggers via terminal
- Exit code 0, status ok
- Auto-approved by saved 'always' approval after flag for -e/-c script execution

## Concepts
- BetterTouchTool
- osascript
- macOS trigger management

_Importance: 4 · Confidence: 1_
