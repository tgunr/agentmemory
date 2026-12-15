---
type: CommandRun
title: System environment check for hotkey automation
description: Investigating available tools for binding F1 key
resource: agentmemory://observation/obs_mwzawdi1_ec75d4c4cf50
tags: ["macOS automation", "NSUserKeyEquivalents", "BetterTouchTool", "Hammerspoon", "AppleScript", "commandrun"]
timestamp: 2026-11-27T18:14:27.673156+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 3
confidence: 1
---
# Summary

The agent executed commands to identify automation tools (Hammerspoon, BetterTouchTool, Finder key bindings) to bind the F1 key. It discovered that while BTT data exists in Application Support, the main app is not in the standard Applications directory, and Hammerspoon is absent.

## Facts
- No existing Finder NSUserKeyEquivalents found
- Hammerspoon is not installed
- BetterTouchTool (BTT) directory found in Application Support, but app is not in /Applications

## Concepts
- macOS automation
- NSUserKeyEquivalents
- BetterTouchTool
- Hammerspoon
- AppleScript

## Files
- `~/Library/Application Support/BetterTouchTool/`

_Importance: 3 · Confidence: 1_
