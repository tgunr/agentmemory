---
type: CommandRun
title: Checked BetterTouchTool defaults for menu bar icon settings
description: macOS defaults domain com.hnc.Bettertouchtool returned empty
resource: agentmemory://observation/obs_mtmyxpk0_9e5a58516a43
tags: ["macOS defaults", "BetterTouchTool", "menu bar icon configuration", "plist domain", "commandrun"]
timestamp: 2026-09-04T13:07:13.437111+00:00
source: agentmemory
session_id: 20260903_110008_3d3049
importance: 3
confidence: 1
---
# Summary

The agent inspected macOS user defaults for BetterTouchTool to locate menu bar icon configuration, but the com.hnc.Bettertouchtool domain contained no data (0 lines), so none of the targeted keys were present. This indicates BetterTouchTool settings are either not stored in this defaults domain or the app has not been configured yet.

## Facts
- Ran defaults read com.hnc.Bettertouchtool and redirected to /tmp/btt_defaults.txt
- wc -l reported 0 lines in /tmp/btt_defaults.txt
- grep for MenuBarIcon, StatusItem, ShowInMenu, IconInMenuBar returned no matches
- Command exit code was 0

## Concepts
- macOS defaults
- BetterTouchTool
- menu bar icon configuration
- plist domain

## Files
- `/tmp/btt_defaults.txt`

_Importance: 3 · Confidence: 1_
