---
type: CommandRun
title: qlmanage Quick Look generator query found no 3D format matches
description: macOS Quick Look 3D file format support check
resource: agentmemory://observation/obs_mucwaj0o_8a6cc4fcf249
tags: ["macOS Quick Look", "qlmanage", "Uniform Type Identifiers (UTI)", "3D file formats", "commandrun"]
timestamp: 2026-09-22T16:35:13.220012+00:00
source: agentmemory
session_id: 20260922_113321_8251bd
importance: 2
confidence: 1
---
# Summary

The agent queried macOS Quick Look generators via qlmanage -m and filtered for 3D/model file format identifiers. No matches were found, indicating the system has no registered Quick Look generators for makerlook, dxf, ply, stl, 3mf, asc, xcs, or xs formats. The command completed successfully with exit code 0.

## Facts
- Command: /usr/bin/qlmanage -m 2>&1 | grep -i -E "makerlook|dxf|ply|stl|3mf|asc|xcs|xs" | head -40
- qlmanage -m lists registered macOS Quick Look generators and their UTIs
- Output was empty: none of the searched 3D/model formats (makerlook, dxf, ply, stl, 3mf, asc, xcs, xs) had matching generators
- Command exited with code 0 and no error

## Concepts
- macOS Quick Look
- qlmanage
- Uniform Type Identifiers (UTI)
- 3D file formats

## Files
- `/usr/bin/qlmanage`

_Importance: 2 · Confidence: 1_
