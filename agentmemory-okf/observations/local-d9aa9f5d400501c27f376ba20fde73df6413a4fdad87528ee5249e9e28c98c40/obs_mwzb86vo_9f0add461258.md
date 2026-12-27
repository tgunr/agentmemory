---
type: CommandRun
title: Added BTT keyboard shortcut trigger via AppleScript
description: Configured BetterTouchTool trigger for "Categorize Panel" action
resource: agentmemory://observation/obs_mwzb86vo_9f0add461258
tags: ["BetterTouchTool automation", "AppleScript", "macOS keyboard shortcut", "BTT trigger configuration", "commandrun"]
timestamp: 2026-11-27T18:23:38.964107+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

A terminal command used AppleScript to programmatically add a keyboard shortcut trigger (Cmd+F12) to BetterTouchTool. The trigger executes a shell script that runs an AppleScript file at $HOME/Applications/categorize-panel.scpt, successfully registering with a returned UUID.

## Facts
- Ran osascript AppleScript telling BetterTouchTool to add_new_trigger with JSON payload
- Trigger type: BTTTriggerTypeKeyboardShortcut, key code 122 (F12), modifier keys 8388608 (Command)
- Trigger description: "Categorize Panel"; action runs shell script invoking osascript "$HOME/Applications/categorize-panel.scpt"
- Command succeeded with exit_code 0, returned trigger UUID 7FCCCA7C-2D6D-45C0-B3A6-78B31A8CE021
- Command duration was 558ms, no error

## Concepts
- BetterTouchTool automation
- AppleScript
- macOS keyboard shortcut
- BTT trigger configuration

## Files
- `$HOME/Applications/categorize-panel.scpt`

_Importance: 5 · Confidence: 1_
