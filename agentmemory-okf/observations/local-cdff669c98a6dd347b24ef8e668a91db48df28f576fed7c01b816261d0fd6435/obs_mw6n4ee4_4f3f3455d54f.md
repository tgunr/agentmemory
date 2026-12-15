---
type: CommandRun
title: QuickLook preview test for JSON, MD, and DXF files
description: Testing file preview capabilities using qlmanage
resource: agentmemory://observation/obs_mw6n4ee4_4f3f3455d54f
tags: ["macOS QuickLook", "qlmanage", "file previewing", "DXF preview", "commandrun"]
timestamp: 2026-11-07T16:51:18.360149+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

The user attempted to verify if macOS QuickLook can generate previews for JSON, Markdown, and DXF files. All three file types failed to produce a valid preview output via qlmanage.

## Facts
- t.json failed to produce a QuickLook preview
- t.md failed to produce a QuickLook preview
- /Users/davec/Desktop/1.dxf failed to produce a QuickLook preview
- The command used qlmanage with -p and -o flags to attempt generating previews in /tmp

## Concepts
- macOS QuickLook
- qlmanage
- file previewing
- DXF preview

## Files
- `/tmp/t.json`
- `/tmp/t.md`
- `/Users/davec/Desktop/1.dxf`

_Importance: 3 · Confidence: 1_
