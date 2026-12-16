---
type: CommandRun
title: Quick Look preview generation test
description: Running qlmanage to test DXF preview generator
resource: agentmemory://observation/obs_muh4d0qs_0ac8611dd4e1
tags: ["Quick Look generator", "UTI (Uniform Type Identifier)", "macOS Quick Look", "com.autodesk.mac.dxf", "commandrun"]
timestamp: 2026-09-25T15:32:11.136736+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 5
confidence: 1
---
# Summary

The user attempted to validate a Quick Look preview generator for DXF files. The command failed to locate the specified generator com.atomicgeese.makerlook.Preview, suggesting a registration or installation issue with the preview provider.

## Facts
- Command used: qlmanage -c com.autodesk.mac.dxf -g com.atomicgeese.makerlook.Preview -p "/Volumes/design/DXF/3.dxf"
- The generator com.atomicgeese.makerlook.Preview could not be found/retrieved
- Attempted to force content type UTI: com.autodesk.mac.dxf

## Concepts
- Quick Look generator
- UTI (Uniform Type Identifier)
- macOS Quick Look
- com.autodesk.mac.dxf

## Files
- `/Volumes/design/DXF/3.dxf`

_Importance: 5 · Confidence: 1_
