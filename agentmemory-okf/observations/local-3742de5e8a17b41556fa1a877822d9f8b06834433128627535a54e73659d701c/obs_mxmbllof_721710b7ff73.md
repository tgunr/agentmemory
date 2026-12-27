---
type: Error
title: DXF verification failed with KeyError '1' in verify.py
description: Validation script in /tmp/lp5 crashed at the stroke-width report step after passing geometric checks
resource: agentmemory://observation/obs_mxmbllof_721710b7ff73
tags: ["DXF verification", "ezdxf", "splines", "raster-vector IoU validation", "stroke width percentiles", "KeyError handling", "Python uv run", "error"]
timestamp: 2026-12-13T20:52:46.719875+00:00
source: agentmemory
session_id: local-3742de5e8a17b41556fa1a877822d9f8b06834433128627535a54e73659d701c
importance: 4
confidence: 1
---
# Summary

The verify.py script for the DXF/vector rendering in /tmp/lp5 passed core geometry checks (299 closed splines, correct layers and units, high IoU 0.99177 against the traced raster) but terminated with a KeyError at line 66 while printing stroke-width percentiles. The failure is in the reporting/percentile lookup logic rather than the drawing data, so validation needs the dict keys or formatting fixed to finish.

## Facts
- Command run: cd /tmp/lp5 && uv run -q --with ezdxf --with numpy --with pillow --with scipy python verify.py
- DXF loaded with 299 splines, all closed=True; layers ['0', 'Defpoints', 'layer 1']; insunits 4
- Grid size 4722x926 px derived from 400.00x78.43 mm at 11.805 px/mm
- IoU vs traced mask was 0.99177; vector black coverage 68.29% vs raster 68.28%
- Crash at verify.py line 66: KeyError: '1' when formatting stroke-width percentiles (keys '1', '5', '10', '50')
- Process exited with code 1, so full validation did not complete

## Concepts
- DXF verification
- ezdxf
- splines
- raster-vector IoU validation
- stroke width percentiles
- KeyError handling
- Python uv run

## Files
- `/tmp/lp5/verify.py`

_Importance: 4 · Confidence: 1_
