---
type: CommandRun
title: Verify DXF version bump and color preservation
description: Testing ezdxf compatibility and property persistence
resource: agentmemory://observation/obs_mumm8iji_3c025392fada
tags: ["ezdxf", "DXF versioning", "AC1018", "CAD file manipulation", "commandrun"]
timestamp: 2026-09-29T11:51:24.890357+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 5
confidence: 1
---
# Summary

A Python script used ezdxf to upgrade a DXF file from AC1015 to AC1018 and verify that color attributes are preserved. The test confirmed that the version bump is successful and that all 2570 entities load without corruption.

## Facts
- Original DXF version was AC1015
- Successfully upgraded version to AC1018
- Verified color property 'true_color' (0x00E6D2 / 59090) persists after roundtrip
- Roundtrip test confirmed 2570 entities load correctly after version bump

## Concepts
- ezdxf
- DXF versioning
- AC1018
- CAD file manipulation

## Files
- `/Volumes/davec/3cl/design/monsterypodkladki.dxf`
- `/tmp/dxf-colorize-test/probe4.dxf`
- `/tmp/dxf-colorize-test/probe5.dxf`

_Importance: 5 · Confidence: 1_
