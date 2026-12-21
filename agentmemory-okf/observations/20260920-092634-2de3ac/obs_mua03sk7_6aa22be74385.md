---
type: CommandRun
title: DXF file type inventory via mdls on macOS
description: Searched home directory for *.dxf and checked kMDItemContentType UTI
resource: agentmemory://observation/obs_mua03sk7_6aa22be74385
tags: ["macOS UTI", "mdls metadata", "DXF file detection", "com.autodesk.mac.dxf", "commandrun"]
timestamp: 2026-09-20T15:58:38.932466+00:00
source: agentmemory
session_id: 20260920_092634_2de3ac
importance: 3
confidence: 1
---
# Summary

Ran a terminal command to inventory DXF files under the home directory and classify them by macOS content type UTI. Most DXF files (49 of 53) lack a recognized Uniform Type Identifier, while only 4 are tagged as com.autodesk.mac.dxf. This reveals that the majority of DXF files on the system are not associated with the Autodesk DXF type in the macOS metadata database.

## Facts
- Command searched ~ (max depth 5) for files matching *.dxf using find
- Used mdls -name kMDItemContentType to read macOS Uniform Type Identifier for each match
- 4 DXF files identified as com.autodesk.mac.dxf
- 49 DXF files had null (unidentified) content type
- Total of 53 DXF files found; command exit code 0

## Concepts
- macOS UTI
- mdls metadata
- DXF file detection
- com.autodesk.mac.dxf

## Files
- `~`

_Importance: 3 · Confidence: 1_
