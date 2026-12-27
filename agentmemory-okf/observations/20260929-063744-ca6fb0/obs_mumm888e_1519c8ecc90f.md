---
type: CommandRun
title: Explored ezdxf DXFGraphic true_color attribute handling
description: Searched ezdxf entities/dxfgfx.py for true_color and GfxAttribs references
resource: agentmemory://observation/obs_mumm888e_1519c8ecc90f
tags: ["ezdxf", "DXF true_color", "DXFGraphic", "dxfattribs", "commandrun"]
timestamp: 2026-09-29T11:51:11.532640+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

Ran grep on ezdxf's dxfgfx.py to locate true_color attribute definitions and the DXFGraphic class. Confirmed true_color is a DXF2004 optional group code 420 attribute handled within GfxAttribs, with RGB conversion helpers in DXFGraphic. This matters for understanding how ezdxf manages entity colors programmatically.

## Facts
- File path: /Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/ezdxf/entities/dxfgfx.py
- true_color is DXF group code 420, DXF2004 version, optional attribute (line 115)
- true_color appears in GfxAttribs around lines 58 and 115
- Class DXFGraphic(DXFEntity) is defined at line 178
- true_color get/set methods exist: returns RGB tuple via clr.int2rgb, sets via clr.rgb2int (lines 231-248)
- Command exit code 0, no errors

## Concepts
- ezdxf
- DXF true_color
- DXFGraphic
- dxfattribs

## Files
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/ezdxf/entities/dxfgfx.py`

_Importance: 3 · Confidence: 1_
