---
type: Error
title: AppleScript Notes search failed due to & backgrounding detection
description: Terminal tool rejected command containing & string concatenation
resource: agentmemory://observation/obs_mtkaq48v_042ec8537f7b
tags: ["AppleScript", "Apple Notes search", "terminal & backgrounding detection", "error"]
timestamp: 2026-09-02T16:13:56.092208+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

An osascript command to search Apple Notes for eufy/E1/UV-related notes was rejected because the terminal tool detected the & character (used for AppleScript string concatenation) as shell backgrounding. The command needs to be re-sent using background=true or rewritten to avoid &.

## Facts
- Command attempted to search Apple Notes for notes containing "eufy", "E1", "eufyMake", "eufymake", or "UV"
- AppleScript used & for string concatenation inside osascript heredoc
- Terminal tool interpreted & as shell backgrounding and rejected the foreground command
- Exit code -1 with error about foreground command uses & backgrounding

## Concepts
- AppleScript
- Apple Notes search
- terminal & backgrounding detection

_Importance: 3 · Confidence: 1_
