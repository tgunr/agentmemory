---
type: CommandRun
title: DWG-to-DXF conversion harness test
description: Compiled drv.c against dwg_to_dxf.c and libredwg, then converted out/in.dwg to conv.dxf.
resource: agentmemory://observation/obs_mw9gca5m_377dc6f22d31
tags: ["C driver harness", "libredwg", "DWG to DXF conversion", "DXF entity counts", "LWPOLYLINE", "SPLINE", "commandrun"]
timestamp: 2026-11-09T16:04:47.329733+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 4
confidence: 1
---
# Summary

The harness successfully converted out/in.dwg to conv.dxf via libredwg's cad_dwg_to_dxf_text and produced a 130123-byte DXF. Entity inspection showed one LWPOLYLINE and 114 SPLINEs, with no LINE, CIRCLE, ARC, or ELLIPSE entities. This validates the build and conversion path but may indicate a geometry or entity-type expectation worth checking.

## Facts
- Created /tmp/dwgtest/drv.c with a C driver calling cad_dwg_to_dxf_text(argv[1], err pointer) and writing returned text to argv[2].
- Compiled with clang -Wall -Wextra using include paths /Users/davec/Desktop/DXF/QuickLook/Shared and /opt/homebrew/opt/libredwg/include, linking /Users/davec/Desktop/DXF/QuickLook/Shared/dwg_to_dxf.c and /opt/homebrew/opt/libredwg/lib/libredwg.a.
- Build produced /tmp/dwgtest/drv; only warning was unused parameter argc in drv.c.
- Ran ./drv out/in.dwg conv.dxf from /tmp/dwgtest; conversion printed OK bytes=130123 and exited 0, and conv.dxf was 130123 bytes.
- DXF counts: LINE 0, LWPOLYLINE 1, CIRCLE 0, ARC 0, SPLINE 114, ELLIPSE 0.
- The final grep for ^ELLIPSE found no matches, so the tool command exit_code was 1 even though conversion itself succeeded.

## Concepts
- C driver harness
- libredwg
- DWG to DXF conversion
- DXF entity counts
- LWPOLYLINE
- SPLINE

## Files
- `/tmp/dwgtest/drv.c`
- `/tmp/dwgtest/drv`
- `/tmp/dwgtest/conv.dxf`
- `/tmp/dwgtest/out/in.dwg`
- `/Users/davec/Desktop/DXF/QuickLook/Shared/dwg_to_dxf.c`
- `/Users/davec/Desktop/DXF/QuickLook/Shared/dwg_to_dxf.h`
- `/opt/homebrew/opt/libredwg/lib/libredwg.a`

_Importance: 4 · Confidence: 1_
