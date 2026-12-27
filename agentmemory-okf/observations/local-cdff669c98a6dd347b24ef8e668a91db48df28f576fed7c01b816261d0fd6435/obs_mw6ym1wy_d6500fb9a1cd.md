---
type: Error
title: File reads fail with Resource deadlock avoided
description: Attempted to inspect DXF QuickLook source files in /Users/davec/Desktop/DXF/dxf-quicklook
resource: agentmemory://observation/obs_mw6ym1wy_d6500fb9a1cd
tags: ["macOS file system deadlock", "QuickLook extension", "file I/O error", "error"]
timestamp: 2026-11-07T22:12:57.775124+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Attempted to count lines and preview the header of three source files in the dxf-quicklook project, but every file read failed with macOS "Resource deadlock avoided" errors. This prevented any content inspection and suggests a filesystem-level contention issue, possibly related to QuickLook extension processes or concurrent file access on macOS.

## Facts
- Command: wc -l on modern/PreviewExtension/PreviewProvider.swift, src/render_dxf.py, src/DXFRenderSupport.m; then head -60 on PreviewProvider.swift
- All three reads failed with "Resource deadlock avoided"; wc reported 0 total lines
- head -60 on modern/PreviewExtension/PreviewProvider.swift also failed with the same error
- Exit code: 1; cwd: /Users/davec/Desktop/DXF/dxf-quicklook

## Concepts
- macOS file system deadlock
- QuickLook extension
- file I/O error

## Files
- `modern/PreviewExtension/PreviewProvider.swift`
- `src/render_dxf.py`
- `src/DXFRenderSupport.m`

_Importance: 5 · Confidence: 1_
