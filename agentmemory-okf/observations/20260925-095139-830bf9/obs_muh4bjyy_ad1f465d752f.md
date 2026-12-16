---
type: CommandRun
title: Failed qlmanage command for DXF preview
description: Attempting to use QuickLook to preview a DXF file
resource: agentmemory://observation/obs_muh4bjyy_ad1f465d752f
tags: ["QuickLook generator", "macOS qlmanage", "DXF preview", "commandrun"]
timestamp: 2026-09-25T15:31:02.744098+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

An attempt was made to preview a DXF file using a specific QuickLook generator via qlmanage. The command failed because the -g flag requires the accompanying -c (contentType) flag to be specified.

## Facts
- Command used: qlmanage -g com.atomicgeese.makerlook.Preview -p "/Volumes/design/DXF/3.dxf"
- Error: qlmanage: -g option requires -c option
- The user intended to force a specific QuickLook generator for a DXF file

## Concepts
- QuickLook generator
- macOS qlmanage
- DXF preview

## Files
- `/Volumes/design/DXF/3.dxf`

_Importance: 3 · Confidence: 1_
