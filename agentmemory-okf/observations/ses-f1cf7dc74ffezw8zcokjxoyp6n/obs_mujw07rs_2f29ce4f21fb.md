---
type: CommandRun
title: Compile and run Swift QuickLook thumbnail test with process spawn polling
description: Testing DXF thumbnail/preview handler for a Quick Look extension
resource: agentmemory://observation/obs_mujw07rs_2f29ce4f21fb
tags: ["Swift compilation with swiftc", "QuickLookUI framework", "AppKit", "Quick Look thumbnail extension", "DXF preview handler", "process spawn detection with pgrep", "shell polling loop", "commandrun"]
timestamp: 2026-09-27T14:01:35.317Z
source: agentmemory
session_id: ses_f1cf7dc74ffezw8zCokJXOYP6n
importance: 5
confidence: 1
---
# Summary

The agent compiled a small Swift probe against QuickLookUI/AppKit and executed it on a DXF file while polling for the DXFThumbnail or DXFPreview processes to determine which Quick Look handler macOS actually invokes. Logs were captured to /tmp/qlt3.log for inspection of the test output.

## Facts
- Compiled /tmp/qlthumbtest.swift to /tmp/qlthumbtest with swiftc, linking -framework AppKit and -framework QuickLookUI
- Build output was piped through head -5 and then echoed BUILT to confirm compilation
- Ran /tmp/qlthumbtest against /tmp/dxftest.dxf, redirecting stdout/stderr to /tmp/qlt3.log and backgrounding it (PID captured as P)
- Polled 12 times at 1.5s intervals with pgrep -fl "DXFThumbnail|DXFPreview" to detect whether the system spawned either handler process
- On match printed "SPAWNED: $out" and broke the loop; otherwise waited on the background process and printed /tmp/qlt3.log

## Concepts
- Swift compilation with swiftc
- QuickLookUI framework
- AppKit
- Quick Look thumbnail extension
- DXF preview handler
- process spawn detection with pgrep
- shell polling loop

## Files
- `/tmp/qlthumbtest.swift`
- `/tmp/qlthumbtest`
- `/tmp/dxftest.dxf`
- `/tmp/qlt3.log`

_Importance: 5 · Confidence: 1_
