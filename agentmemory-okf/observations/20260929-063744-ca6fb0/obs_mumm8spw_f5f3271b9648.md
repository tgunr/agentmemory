---
type: CommandRun
title: Verify DXF true_color attribute persistence
description: Python script to test ezdxf color attribute retention after save
resource: agentmemory://observation/obs_mumm8spw_f5f3271b9648
tags: ["ezdxf", "DXF true_color", "AC1018", "attribute persistence", "commandrun"]
timestamp: 2026-09-29T11:51:38.081589+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 4
confidence: 1
---
# Summary

A Python script was executed to verify if setting the 'true_color' attribute on DXF entities persists after saving the file with ezdxf. The test confirmed that all entities successfully retained the color attribute in the saved file.

## Facts
- Input file: /Volumes/davec/3cl/design/monsterypodkladki.dxf
- DXF version set to AC1018
- Applied color 0x00E6D2 to all entities in modelspace
- Output file: /tmp/dxf-colorize-test/probe6.dxf
- Result: 0 entities missing true_color (all attributes persisted)

## Concepts
- ezdxf
- DXF true_color
- AC1018
- attribute persistence

## Files
- `/Volumes/davec/3cl/design/monsterypodkladki.dxf`
- `/tmp/dxf-colorize-test/probe6.dxf`

_Importance: 4 · Confidence: 1_
