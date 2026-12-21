---
type: CommandRun
title: Inspected DXF file type and Quick Look preview
description: Ran mdls and qlmanage on /Volumes/design/DXF/3.dxf
resource: agentmemory://observation/obs_muh3x4ig_7949bf0c0e64
tags: ["DXF file", "Quick Look preview", "mdls", "Uniform Type Identifier", "qlmanage", "commandrun"]
timestamp: 2026-09-25T15:19:49.525898+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

Ran mdls to check the Uniform Type Identifier and qlmanage to test Quick Look preview for the DXF file at /Volumes/design/DXF/3.dxf. The file is recognized as com.autodesk.mac.dxf under public.data/public.item, and the preview test executed without errors. This confirms the system can identify and preview DXF files.

## Facts
- kMDItemContentType = "com.autodesk.mac.dxf"
- kMDItemContentTypeTree = ("com.autodesk.mac.dxf", "public.data", "public.item")
- kMDItemDisplayName = "3.dxf"
- qlmanage Quick Look preview test completed successfully
- Command exit code was 0 with no error

## Concepts
- DXF file
- Quick Look preview
- mdls
- Uniform Type Identifier
- qlmanage

## Files
- `/Volumes/design/DXF/3.dxf`

_Importance: 3 · Confidence: 1_
