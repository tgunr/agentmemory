---
type: CommandRun
title: DXFPreview error logs and running process check
description: Terminal command run in /tmp checking DXFPreview logs and process status
resource: agentmemory://observation/obs_mw6ry506_bc738883bd0f
tags: ["DXFPreview Quick Look extension", "XPC connection invalidation", "macOS app intents framework registration error", "Quick Look plugin diagnostics", "commandrun"]
timestamp: 2026-11-07T19:06:24.334216+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 5
confidence: 1
---
# Summary

Ran a diagnostic terminal command checking DXFPreview Quick Look extension logs and running processes. The logs reveal intents framework registration failure, repeated XPC connection interruptions and invalidations, and an idle-timer invalidation. A DXFPreview process remains running at PID 21952, indicating the extension may not be shutting down cleanly.

## Facts
- DXFPreview logged Error registering app with intents framework: LNProcessInstanceRegistryClientErrorDomain Code=1 at 2026-11-07 13:06:11
- Multiple XPC connection invalidation errors occurred between 13:06:11 and 13:06:16, including cancellation by current process and client process (pid 94613) exiting
- LSExceptions idle-timer fired, invalidating shared instance at 13:06:22
- DXFPreview process PID 21952 running for 00:13 from /Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/MacOS/DXFPreview

## Concepts
- DXFPreview Quick Look extension
- XPC connection invalidation
- macOS app intents framework registration error
- Quick Look plugin diagnostics

## Files
- `/tmp/qlspace_test.applescript`
- `/tmp/shot_fix3.png`
- `/Users/davec/Applications/DXF Quick Look.app/Contents/PlugIns/DXFPreview.appex/Contents/MacOS/DXFPreview`

_Importance: 5 · Confidence: 1_
