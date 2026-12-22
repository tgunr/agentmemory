---
type: CommandRun
title: DXF Preview Extension build fails with missing QuickLook types
description: Install script output shows Swift compilation errors in DXFPreviewProvider.swift
resource: agentmemory://observation/obs_mua0cven_62b6002ccc27
tags: ["Swift build error", "QuickLook framework", "QLFilePreviewRequest", "QLPreviewReply", "commandrun"]
timestamp: 2026-09-20T16:05:42.525134+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 5
confidence: 1
---
# Summary

The install script was run with tail -15 showing build output. Swift compilation failed in DXFPreviewProvider.swift because QLFilePreviewRequest and QLPreviewReply types are not found in scope, suggesting the QuickLook framework is not imported or linked. Exit code was 0 but build explicitly failed.

## Facts
- Command: DEST="$HOME/Applications" bash scripts/install.sh 2&>1 | tail -15
- File: /Users/davec/Work/spotlights/DXF/PreviewExtension/DXFPreviewProvider.swift
- Error: cannot find type 'QLFilePreviewRequest' in scope at line 19
- Error: cannot find type 'QLPreviewReply' in scope at lines 20, 27, 43
- Build failed despite exit_code 0
- Missing types belong to QuickLook framework

## Concepts
- Swift build error
- QuickLook framework
- QLFilePreviewRequest
- QLPreviewReply

## Files
- `/Users/davec/Work/spotlights/DXF/PreviewExtension/DXFPreviewProvider.swift`
- `scripts/install.sh`

_Importance: 5 · Confidence: 1_
