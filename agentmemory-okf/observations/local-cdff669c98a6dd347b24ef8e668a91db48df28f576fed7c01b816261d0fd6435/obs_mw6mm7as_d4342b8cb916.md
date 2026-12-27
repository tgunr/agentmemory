---
type: CommandRun
title: Quick Look preview failed for DXF file
description: qlmanage attempted to preview /Users/davec/Desktop/1.dxf on macOS
resource: agentmemory://observation/obs_mw6mm7as_d4342b8cb916
tags: ["Quick Look", "qlmanage", "DXF preview", "macOS QuickLook content type identifier", "プレビュー生成失敗", "commandrun"]
timestamp: 2026-11-07T16:37:09.360551+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

An attempt to generate a Quick Look preview for a DXF file using qlmanage failed. The file did not produce any preview, and the system logged an invalid content type identifier error from QuickLook's thumbnails extension. This indicates Quick Look does not natively support DXF preview generation without an appropriate plugin or generator.

## Facts
- Command ran qlmanage -p -o /tmp/qlout2 on /Users/davec/Desktop/1.dxf with 40s timeout
- Result: /Users/davec/Desktop/1.dxf did not produce any preview
- Error logged: com.apple.quicklook:thumbnails.extensions Invalid content type identifier [REDACTED]
- Log query checked last 90s for processes containing "dxf" or "QuickLook" and subsystems containing "quicklook"

## Concepts
- Quick Look
- qlmanage
- DXF preview
- macOS QuickLook content type identifier
- プレビュー生成失敗

## Files
- `/Users/davec/Desktop/1.dxf`
- `/tmp/qlout2`

_Importance: 4 · Confidence: 1_
