---
type: CommandRun
title: Inspect macOS QuickLook generator Info.plist metadata
description: Terminal command scanned the first three QuickLook generators for preview metadata.
resource: agentmemory://observation/obs_mucweyx3_385db45b119f
tags: ["macOS QuickLook", "QLGenerator", "plutil", "Info.plist", "preview content types", "commandrun"]
timestamp: 2026-09-22T16:38:40.442279+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

The command inspected macOS QuickLook generators to identify preview content-type metadata. It enumerated three generators and tried to extract relevant Info.plist keys, but the output showed only paths and no matching metadata.

## Facts
- The command searched /System/Library/QuickLook for *.qlgenerator files at maxdepth 1 and limited results to the first three.
- It found /System/Library/QuickLook/Web.qlgenerator, /System/Library/QuickLook/iWork.qlgenerator, and /System/Library/QuickLook/Clippings.qlgenerator.
- It attempted to read each generator's Contents/Info.plist with plutil and grep for QLPreviewContentType, QLIsDataBasedPreview, QLSupportsSearchableItems, and QLSupportedContentTypes.
- The captured output contained only the three generator path headers; no matching plist key values were shown. Exit code was 0, with stderr redirected and suppressed.

## Concepts
- macOS QuickLook
- QLGenerator
- plutil
- Info.plist
- preview content types

## Files
- `/System/Library/QuickLook/Web.qlgenerator`
- `/System/Library/QuickLook/iWork.qlgenerator`
- `/System/Library/QuickLook/Clippings.qlgenerator`

_Importance: 2 · Confidence: 1_
