---
type: CommandRun
title: BTT trigger updated to launch Categorize Panel Voice app bundle
description: terminal via osascript controlling BetterTouchTool
resource: agentmemory://observation/obs_mwzf3i5v_d90d47620bf5
tags: ["BetterTouchTool automation", "macOS keyboard shortcut", "osascript", "app bundle launch", "commandrun"]
timestamp: 2026-11-27T20:11:58.771142+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

An osascript command was executed through the terminal to reconfigure a BetterTouchTool trigger. The old trigger was deleted and replaced with a new keyboard shortcut that launches the Categorize Panel Voice app bundle from the user's Applications folder. The operation succeeded with exit code 0.

## Facts
- Deleted old BTT trigger UUID B32ABA0E-B254-4B57-9ACC-B4EA78B65A8E
- Created new keyboard shortcut trigger "Categorize Panel Voice" with UUID 9CB0BC56-A421-4EEF-88A7-E930FF65875E
- Shortcut: keyCode 122, modifier keys 8388608, trigger on down
- Action runs shell script: open -W "$HOME/Applications/Categorize Panel Voice.app"
- Command completed successfully, exit_code 0, no error

## Concepts
- BetterTouchTool automation
- macOS keyboard shortcut
- osascript
- app bundle launch

## Files
- `$HOME/Applications/Categorize Panel Voice.app`

_Importance: 5 · Confidence: 1_
