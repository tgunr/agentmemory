---
type: CommandRun
title: macOS LaunchServices UTI lookup for DXF and Autodesk types
description: lsregister -dump filtered for dxf|autodesk|makerlook|atomicgeese
resource: agentmemory://observation/obs_muh3ez0x_6002683da2ab
tags: ["macOS LaunchServices", "Uniform Type Identifier (UTI)", "DXF file format", "Autodesk", "commandrun"]
timestamp: 2026-09-25T15:05:42.605675+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 3
confidence: 1
---
# Summary

Queried macOS LaunchServices via lsregister to list registered Uniform Type Identifiers and filtered for DXF/Autodesk-related types. The search revealed com.autodesk.pattern for Autodesk Pattern files and com.canva.affinity.dxf for AutoCAD DXF files, indicating DXF handling is registered through Canva's Affinity suite. No UTI entries exist for makerlook or atomicgeese.

## Facts
- Command: lsregister -dump piped to rg -i "dxf|autodesk|makerlook|atomicgeese"
- lsregister path: /System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister
- Found UTI: com.autodesk.pattern (type id 0x28c70), description "Autodesk Pattern file"
- Found UTI: com.canva.affinity.dxf (type id 0x28c78), description "AutoCAD DXF"
- No matches found for makerlook or atomicgeese in the dumped UTI database

## Concepts
- macOS LaunchServices
- Uniform Type Identifier (UTI)
- DXF file format
- Autodesk

## Files
- `/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister`

_Importance: 3 · Confidence: 1_
