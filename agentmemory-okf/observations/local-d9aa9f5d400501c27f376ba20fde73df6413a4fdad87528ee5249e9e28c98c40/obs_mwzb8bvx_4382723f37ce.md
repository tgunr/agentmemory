---
type: CommandRun
title: Verified BetterTouchTool F1 triggers via osascript
description: Terminal command queried BTT triggers for key code 122 (F1)
resource: agentmemory://observation/obs_mwzb8bvx_4382723f37ce
tags: ["BetterTouchTool triggers", "osascript", "macOS automation", "keyboard shortcut F1", "AppleScript execution", "commandrun"]
timestamp: 2026-11-27T18:23:45.453727+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

A terminal command verified that BetterTouchTool has F1 (key code 122) shortcuts configured. The osascript query returned three matching triggers, each executing the same AppleScript at ~/Applications/categorize-panel.scpt, confirming the F1 hotkey is wired to launch the categorize panel script.

## Facts
- Three F1 triggers found, all with action "Execute Shell Script or Task"
- All triggers run: osascript "$HOME/Applications/categorize-panel.scpt"
- Trigger UUIDs: AD17FB54-C312-494F-A429-5A126F079BFC, A982D37D-B6FE-4E35-8E98-E1D9DF6B6FA2, 7FCCCA7C-2D6D-45C0-B3A6-78B31A8CE021
- Command exited with code 0, status ok

## Concepts
- BetterTouchTool triggers
- osascript
- macOS automation
- keyboard shortcut F1
- AppleScript execution

## Files
- `$HOME/Applications/categorize-panel.scpt`

_Importance: 3 · Confidence: 1_
