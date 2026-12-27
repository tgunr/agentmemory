---
type: CommandRun
title: QuickLook DXF preview generation failed
description: macOS terminal diagnostics for QuickLook and XPC logging
resource: agentmemory://observation/obs_mw6mmw7z_a68e60b7ac9c
tags: ["QuickLook preview", "qlmanage", "DXF file preview", "macOS log config", "QuickLook generator debugging", "commandrun"]
timestamp: 2026-11-07T16:37:41.658858+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Debug logging was enabled for QuickLook and XPC subsystems, then qlmanage was invoked to preview a DXF file. The file did not produce any preview output, indicating QuickLook preview generation for DXF files is not functioning or no generator is available. This was a diagnostic step to investigate missing preview generation.

## Facts
- Enabled debug-level logging for com.apple.quicklook and com.apple.xpc subsystems via sudo log config
- Ran qlmanage -p -o /tmp/qlout4 on /Users/davec/Desktop/1.dxf to generate a preview
- Output states /Users/davec/Desktop/1.dxf did not produce any preview
- Command exit code was 0 with no error reported
- Timestamps recorded: Sat Nov 7 10:37:41 CST 2026 before and after qlmanage execution

## Concepts
- QuickLook preview
- qlmanage
- DXF file preview
- macOS log config
- QuickLook generator debugging

## Files
- `/Users/davec/Desktop/1.dxf`
- `/tmp/qlout4`

_Importance: 5 · Confidence: 1_
