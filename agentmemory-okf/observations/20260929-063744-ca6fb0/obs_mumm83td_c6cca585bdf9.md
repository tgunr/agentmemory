---
type: CommandRun
title: Inspect ezdxf gfxattribs.py for color handling
description: Searching for true_color and RGB conversion logic in ezdxf library
resource: agentmemory://observation/obs_mumm83td_c6cca585bdf9
tags: ["ezdxf", "true color", "RGB conversion", "DXF attributes", "commandrun"]
timestamp: 2026-09-29T11:51:05.806388+00:00
source: agentmemory
session_id: 20260929_063744_ca6fb0
importance: 3
confidence: 1
---
# Summary

Executed a grep command to investigate how the ezdxf library handles true color and RGB conversions. This helps understand the internal representation of colors for DXF attribute manipulation.

## Facts
- File location: /Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/ezdxf/gfxattribs.py
- The library uses `colors.rgb2int` to convert RGB objects to DXF integer values
- The `_true_color` attribute is of type `Optional[colors.RGB]`
- DXF "true_color" attribute is populated via `colors.int2rgb` from integer values

## Concepts
- ezdxf
- true color
- RGB conversion
- DXF attributes

## Files
- `/Users/davec/.pyenv/versions/3.13.2/lib/python3.13/site-packages/ezdxf/gfxattribs.py`

_Importance: 3 · Confidence: 1_
