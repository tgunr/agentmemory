---
type: CommandRun
title: macOS Launch Services DXF UTI registration check
description: Queried lsregister for DXF/Autodesk/AtomicGeese type identifiers
resource: agentmemory://observation/obs_muh49mj0_8d5ae7184efc
tags: ["macOS Launch Services", "UTI (Uniform Type Identifier)", "lsregister", "DXF file association", "com.canva.affinity.dxf", "commandrun"]
timestamp: 2026-09-25T15:29:32.745238+00:00
source: agentmemory
session_id: 20260925_095139_830bf9
importance: 5
confidence: 1
---
# Summary

Ran a macOS Launch Services query to check which applications claim DXF and related file type UTIs. The system has com.canva.affinity.dxf registered (Affinity apps handle DXF) and com.autodesk.pattern, but no AtomicGeese or Autodesk Mac DXF UTIs were found. This matters for determining DXF file association handling on this machine.

## Facts
- Command ran lsregister -dump piped through rg for dxf|autodesk|makerlook|atomicgeese|qlgenerator|appex patterns
- com.canva.affinity.dxf UTI is registered at type id 0x28c78 (line 6033)
- com.autodesk.pattern UTI is registered at type id 0x28c70 (line 6015), described as "Autodesk Pattern file"
- No com.atomicgeese.dxf or com.autodesk.mac.dxf UTI found in output
- Extensive Canva Affinity UTIs present including .dxf, .dwg, .afdesign, .afphoto, .afpub, .afassets, .afbrushes
- Command timeout was 120 seconds; output truncated after showing claimed UTIs and type id sections

## Concepts
- macOS Launch Services
- UTI (Uniform Type Identifier)
- lsregister
- DXF file association
- com.canva.affinity.dxf

## Files
- `/System/Library/Frameworks/CoreServices.framework/Frameworks/LaunchServices.framework/Support/lsregister`

_Importance: 5 · Confidence: 1_
