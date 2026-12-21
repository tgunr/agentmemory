---
type: discovery
title: DXF file content type identified via mdls
description: Checking UTI hierarchy for /Volumes/design/DXF/3.dxf
resource: agentmemory://observation/obs_muh36vs0_8534fefe561d
tags: ["Uniform Type Identifier", "DXF file format", "mdls", "Quick Look", "qlmanage", "discovery"]
timestamp: 2026-09-25T14:59:25.148661+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

The terminal command inspected the Uniform Type Identifier hierarchy of a DXF file using mdls, confirming it is registered as com.autodesk.mac.dxf under public.data and public.item. A subsequent qlmanage Quick Look preview attempt exited with code 255, suggesting preview generation failed or produced no usable output.

## Facts
- kMDItemContentTypeTree for /Volumes/design/DXF/3.dxf: ("com.autodesk.mac.dxf", "public.data", "public.item")
- mdls command succeeded; fallback path ~/Desktop/test_dxf.dxf was not needed
- qlmanage Quick Look preview command returned exit code 255, output saved to /tmp/qlmanage.out

## Concepts
- Uniform Type Identifier
- DXF file format
- mdls
- Quick Look
- qlmanage

## Files
- `/Volumes/design/DXF/3.dxf`
- `/tmp/qlmanage.out`

_Importance: 3 · Confidence: 1_
