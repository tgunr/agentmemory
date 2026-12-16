---
type: Error
title: AppleScript Mail search command failed
description: Attempted to search macOS Mail app for 'eufy' via osascript
resource: agentmemory://observation/obs_mtk8ahcv_bdd833d99a92
tags: ["AppleScript", "macOS Mail automation", "osascript", "error"]
timestamp: 2026-09-02T15:05:47.356042+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 2
confidence: 1
---
# Summary

The agent attempted to run a complex AppleScript to search macOS Mail for specific terms. The command failed because it attempted to background a process using '&', which is disallowed in the current terminal configuration.

## Facts
- Command used osascript to iterate through Mail accounts and mailboxes
- Search criteria: subject or content containing 'eufy'
- Execution failed with exit code -1
- Error caused by use of '&' backgrounding in a foreground command

## Concepts
- AppleScript
- macOS Mail automation
- osascript

_Importance: 2 · Confidence: 1_
