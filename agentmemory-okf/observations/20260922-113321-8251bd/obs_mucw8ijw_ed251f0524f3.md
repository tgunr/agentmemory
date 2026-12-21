---
type: CommandRun
title: Located QuickLook Video app in Applications
description: Terminal search for QuickLook-related components in /Applications
resource: agentmemory://observation/obs_mucw8ijw_ed251f0524f3
tags: ["QuickLook", ".qlgenerator", "macOS", "app bundle discovery", "commandrun"]
timestamp: 2026-09-22T16:33:39.305883+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

The terminal command inspected installed applications for QuickLook-related components. It found only the QuickLook Video app bundle, indicating that a QuickLook-related app is present while no additional matching extensions or quicklook-named entries were returned in that search scope.

## Facts
- Command searched /Applications up to depth 3 for *.qlgenerator, *quicklook*, and *QuickLook* entries.
- Stderr was suppressed and the command exited with code 0.
- Only result returned was /Applications/QuickLook Video.app.

## Concepts
- QuickLook
- .qlgenerator
- macOS
- app bundle discovery

## Files
- `/Applications/QuickLook Video.app`

_Importance: 2 · Confidence: 1_
