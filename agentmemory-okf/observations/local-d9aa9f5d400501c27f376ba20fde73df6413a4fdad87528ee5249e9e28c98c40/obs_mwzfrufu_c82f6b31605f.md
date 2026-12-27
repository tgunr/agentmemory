---
type: CommandRun
title: Replaced BetterTouchTool trigger with new keyboard shortcut
description: Deleted BTT trigger 9CB0BC56-A421-4EEF-88A7-E930FF65875E and created replacement trigger 5A206B71-7AC4-48FB-8B72-2F5BF5E34879
resource: agentmemory://observation/obs_mwzfrufu_c82f6b31605f
tags: ["BetterTouchTool", "macOS automation", "keyboard shortcut trigger", "osascript", "shell script execution", "commandrun"]
timestamp: 2026-11-27T20:30:54.426706+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 5
confidence: 1
---
# Summary

The terminal command replaced an existing BetterTouchTool keyboard-shortcut trigger with a new one that invokes the categorize-panel.scpt script. This preserves the intended automation while updating the trigger configuration.

## Facts
- Deleted BetterTouchTool trigger UUID 9CB0BC56-A421-4EEF-88A7-E930FF65875E via osascript.
- Created a new BetterTouchTool keyboard shortcut trigger with BTTTriggerType 0, BTTTriggerOnDown 1, key code 122, and modifier keys 8388608, described as "Categorize Panel".
- New trigger action uses BTTPredefinedActionType 206 to run osascript $HOME/Applications/categorize-panel.scpt as a shell task configured as /bin/bash:::-c:::-::: .
- Command succeeded with exit code 0; output was "deleted" followed by new trigger UUID 5A206B71-7AC4-48FB-8B72-2F5BF5E34879.

## Concepts
- BetterTouchTool
- macOS automation
- keyboard shortcut trigger
- osascript
- shell script execution

## Files
- `$HOME/Applications/categorize-panel.scpt`

_Importance: 5 · Confidence: 1_
