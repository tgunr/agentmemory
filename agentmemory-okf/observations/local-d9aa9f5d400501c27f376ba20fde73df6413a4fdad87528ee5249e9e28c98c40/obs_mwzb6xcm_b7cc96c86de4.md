---
type: CommandRun
title: BetterTouchTool trigger query via AppleScript
description: Inspecting BTT keyboard-shortcut triggers on macOS
resource: agentmemory://observation/obs_mwzb6xcm_b7cc96c86de4
tags: ["BetterTouchTool", "AppleScript", "macOS keyboard shortcuts", "context menu action", "CLI missing executable", "commandrun"]
timestamp: 2026-11-27T18:22:39.958259+00:00
source: agentmemory
session_id: local-d9aa9f5d400501c27f376ba20fde73df6413a4fdad87528ee5249e9e28c98c40
importance: 4
confidence: 1
---
# Summary

The agent checked whether BetterTouchTool exposes triggers through AppleScript and its CLI. AppleScript revealed an F1 keyboard shortcut that triggers Xcode's Services menu Lookup In Dash action, while the expected BTT CLI executable was missing.

## Facts
- osascript querying BetterTouchTool get_triggers returned a JSON trigger list.
- The trigger has UUID 14FCB360-20C7-47DE-8F78-4EF62550B004, belongs to preset Default, and is a keyboard-shortcut trigger for F1 with keyCode 122 and modifier value 8388608.
- Its configured action is predefined action type 162 named Trigger Context Menu Item, with context menu path Xcode;Services;Lookup In Dash.
- The BetterTouchTool CLI path /Applications/Setapp/BetterTouchTool.app/Contents/SharedSupport/bin/btt did not exist, producing No such file or directory; the overall command still exited 0 because output was piped and handled.

## Concepts
- BetterTouchTool
- AppleScript
- macOS keyboard shortcuts
- context menu action
- CLI missing executable

_Importance: 4 · Confidence: 1_
