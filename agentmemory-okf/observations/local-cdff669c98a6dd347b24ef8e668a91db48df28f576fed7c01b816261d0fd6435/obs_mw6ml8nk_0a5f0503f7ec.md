---
type: CommandRun
title: Quick Look DXF preview attempt failed
description: qlmanage could not generate preview for /Users/davec/Desktop/1.dxf
resource: agentmemory://observation/obs_mw6ml8nk_0a5f0503f7ec
tags: ["macOS Quick Look", "qlmanage", "DXF file preview", "commandrun"]
timestamp: 2026-11-07T16:36:24.461860+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

A terminal command attempted to generate a Quick Look preview for a DXF file using macOS qlmanage. The preview generation failed with "did not produce any preview," suggesting Quick Look lacks a native generator for .dxf files. The command's exit status was inconsistent between the tool wrapper (1) and the shell's echo (0).

## Facts
- Command executed: qlmanage -p -o /tmp/qlout "/Users/davec/Desktop/1.dxf" to test Quick Look preview
- Output: "/Users/davec/Desktop/1.dxf did not produce any preview"
- Tool exit_code: 1; shell echo showed EXIT=0
- Working directory: /private/tmp
- No directory listing for /tmp/qlout was returned

## Concepts
- macOS Quick Look
- qlmanage
- DXF file preview

## Files
- `/Users/davec/Desktop/1.dxf`
- `/tmp/qlout`

_Importance: 3 · Confidence: 1_
