---
type: CommandRun
title: Inspected macOS QuickLook plugin directories
description: Listed system and user QuickLook extension locations on the davec account
resource: agentmemory://observation/obs_mucw8hhi_8ad4abaf4e10
tags: ["macOS QuickLook", "QuickLook generator qlgenerator", "QuickLook plugin qlplugin", "user library extensions", "commandrun"]
timestamp: 2026-09-22T16:33:37.925304+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

The terminal listing showed that the system QuickLook directory is empty while the user directory contains many third-party QuickLook generators and a CorelDraw viewer plugin. This establishes which QuickLook preview extensions are installed for the current macOS user account.

## Facts
- /Library/QuickLook contains no QuickLook extensions; the directory only contains . and ..
- ~/Library/QuickLook is owned by davec:staff and contains user-installed QuickLook generators and a plugin
- Listed items include CADPreviewExtension.bundle, DropboxQL.qlgenerator, QLColorCode.qlgenerator, QLMarkdown.qlgenerator, QLPrettyPatch.qlgenerator, QLStephen.qlgenerator, QuickLook.Plugin.CorelDrawViewer.qlplugin, QuickLookASE.qlgenerator, QuickLookCSV.qlgenerator, QuickLookJSON.qlgenerator, and WebpQuickLook.qlgenerator, plus .DS_Store
- The terminal command exited with code 0

## Concepts
- macOS QuickLook
- QuickLook generator qlgenerator
- QuickLook plugin qlplugin
- user library extensions

## Files
- `/Library/QuickLook/`
- `~/Library/QuickLook/`

_Importance: 2 · Confidence: 1_
