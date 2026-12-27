---
type: CommandRun
title: qlmanage and mdls command timed out on DXF file
description: Terminal command hit 180s timeout while inspecting /Volumes/design/DXF/3.dxf
resource: agentmemory://observation/obs_muh3jncm_88c263bec834
tags: ["command timeout", "macOS Quick Look qlmanage", "mdls file metadata", "DXF file inspection", "commandrun"]
timestamp: 2026-09-25T15:09:20.755898+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

A terminal command attempting to preview a DXF file with qlmanage and inspect its macOS metadata with mdls timed out after 180 seconds, preventing inspection of the file's content type and Finder info. The timeout prevented any diagnostic output from being captured.

## Facts
- Command attempted: qlmanage -p "/Volumes/design/DXF/3.dxf" | tail -n 80, followed by mdls -name kMDItemContentType -name kMDItemContentTypeTree -name kMDItemFinderInfo on the same file
- Exit code 124 indicates the command hit its 180-second timeout
- Target file path: /Volumes/design/DXF/3.dxf
- No output was produced from qlmanage or mdls due to the timeout

## Concepts
- command timeout
- macOS Quick Look qlmanage
- mdls file metadata
- DXF file inspection

## Files
- `/Volumes/design/DXF/3.dxf`

_Importance: 3 · Confidence: 1_
