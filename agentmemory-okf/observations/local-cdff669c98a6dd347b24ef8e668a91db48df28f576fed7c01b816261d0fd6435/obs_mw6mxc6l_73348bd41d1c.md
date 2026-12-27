---
type: CommandRun
title: QLManage DXF thumbnail spawns no DXFPreview.appex process
description: macOS QuickLook thumbnail generation diagnostic for /Users/davec/Desktop/1.dxf
resource: agentmemory://observation/obs_mw6mxc6l_73348bd41d1c
tags: ["macOS QuickLook", "qlmanage", "DXFPreview.appex", "process sampling", "pgrep", "commandrun"]
timestamp: 2026-11-07T16:45:48.904906+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 4
confidence: 1
---
# Summary

A diagnostic Python script launched qlmanage to generate a 512px thumbnail of a DXF file and monitored for the DXFPreview.appex extension process. No extension process appeared before or during the 15-second polling window, so no process sample was collected and /tmp/sample.txt remained empty. The command exited with code 1, indicating the expected QuickLook extension did not spawn for this DXF file.

## Facts
- Python script polled pgrep -f DXFPreview.appex every 0.25s for up to 15s after launching qlmanage
- before pids: set() — no DXFPreview.appex process existed before qlmanage started
- new ext pid: None — no extension process spawned during the qlmanage run
- qlmanage exited without leaving a DXFPreview.appex process behind
- /tmp/sample.txt was not created; head produced no output
- Command exit_code: 1

## Concepts
- macOS QuickLook
- qlmanage
- DXFPreview.appex
- process sampling
- pgrep

## Files
- `/tmp/sample.txt`
- `/tmp/qlt3`
- `/Users/davec/Desktop/1.dxf`

_Importance: 4 · Confidence: 1_
