---
type: CommandRun
title: Failed macOS file inspection command for DXF file
description: qlmanage and mdls on /Volumes/design/DXF/3.dxf exited with code 255 and no output
resource: agentmemory://observation/obs_muh3q8ra_bebf3b288f77
tags: ["macOS Quick Look (qlmanage)", "macOS file metadata (mdls)", "DXF file inspection", "terminal command failure (exit code 255)", "commandrun"]
timestamp: 2026-09-25T15:14:28.434956+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 4
confidence: 1
---
# Summary

A terminal command to preview a DXF file via Quick Look (qlmanage) and retrieve its macOS metadata via mdls failed with exit code 255 and produced no output, preventing inspection of the file's type and Finder info.

## Facts
- Command attempted: qlmanage -p on /Volumes/design/DXF/3.dxf piped to tail -n 120, followed by mdls for kMDItemContentType, kMDItemContentTypeTree, kMDItemFinderInfo
- Exit code was 255 (command failure)
- Output was empty; error field was null
- Timeout set to 300 seconds
- Target file path: /Volumes/design/DXF/3.dxf

## Concepts
- macOS Quick Look (qlmanage)
- macOS file metadata (mdls)
- DXF file inspection
- terminal command failure (exit code 255)

## Files
- `/Volumes/design/DXF/3.dxf`

_Importance: 4 · Confidence: 1_
