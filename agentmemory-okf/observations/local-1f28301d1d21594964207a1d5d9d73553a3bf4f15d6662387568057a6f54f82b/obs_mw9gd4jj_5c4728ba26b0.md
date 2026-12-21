---
type: CommandRun
title: Swift compilation failed due to top-level statements
description: Compile render_main.swift with DXF sources in /tmp/dwgtest
resource: agentmemory://observation/obs_mw9gd4jj_5c4728ba26b0
tags: ["Swift compilation", "top-level code restriction", "DXF rendering", "commandrun"]
timestamp: 2026-11-09T16:05:26.714803+00:00
source: agentmemory
session_id: local-1f28301d1d21594964207a1d5d9d73553a3bf4f15d6662387568057a6f54f82b
importance: 5
confidence: 1
---
# Summary

An attempt to compile a Swift DXF renderer failed because render_main.swift uses top-level statements and expressions, which Swift disallows in compiled executables. The errors prevent the render binary from being built, so the DXF rendering pipeline could not execute. The fix is to wrap the top-level code in a main() function or an @main struct.

## Facts
- Command ran: swiftc -O -o render render_main.swift DXFFile.swift DXFSceneRenderer.swift, then planned to run ./render on in.dxf and conv.dxf
- Compilation failed: statements are not allowed at the top level in render_main.swift lines 10, 20
- Compilation failed: expressions are not allowed at the top level in render_main.swift line 19
- Error occurs because Swift script-style top-level code is not permitted when building an executable with swiftc; code must be inside a function or @main type
- Output was piped through head -20, so only first 20 lines of errors captured
- No render binary was produced; subsequent ./render invocations did not run

## Concepts
- Swift compilation
- top-level code restriction
- DXF rendering

## Files
- `/tmp/dwgtest/render_main.swift`
- `~/Desktop/DXF/QuickLook/Shared/DXFFile.swift`
- `~/Desktop/DXF/QuickLook/Shared/DXFSceneRenderer.swift`

_Importance: 5 · Confidence: 1_
