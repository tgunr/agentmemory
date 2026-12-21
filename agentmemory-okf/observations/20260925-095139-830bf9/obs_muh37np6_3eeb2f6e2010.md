---
type: CommandRun
title: macOS LaunchServices DXF UTI investigation
description: Searched registered uniform type identifiers for DXF and Autodesk patterns
resource: agentmemory://observation/obs_muh37np6_3eeb2f6e2010
tags: ["LaunchServices", "UTI (Uniform Type Identifier)", "DXF file format", "macOS file associations", "commandrun"]
timestamp: 2026-09-25T15:00:01.333155+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 5
confidence: 1
---
# Summary

A terminal command was run to dump macOS LaunchServices UTI registrations and filter for DXF/Autodesk-related types. The search revealed several relevant UTIs including public standard tessellated geometry format bound to STL, Autodesk pattern type, and Canva Affinity's DXF UTI, suggesting investigation into file type associations or conflicts for DXF handling on macOS.

## Facts
- Command searched LaunchServices database dump for DXF/Autodesk related UTIs
- public.standard-tesselated-geometry-format UTI is registered with .stl binding
- com.autodesk.pattern UTI found with type id 0x28c70
- com.canva.affinity.dxf UTI found in Affinity application registrations
- Output was truncated after showing partial Autodesk entries

## Concepts
- LaunchServices
- UTI (Uniform Type Identifier)
- DXF file format
- macOS file associations

## Files
- `/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister`

_Importance: 5 · Confidence: 1_
