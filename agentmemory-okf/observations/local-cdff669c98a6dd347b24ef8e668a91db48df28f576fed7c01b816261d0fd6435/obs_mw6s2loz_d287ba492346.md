---
type: CommandRun
title: macOS log inspection for DXFPreview process startup
description: Ran log show filtering DXFPreview between 13:06:10 and 13:06:25
resource: agentmemory://observation/obs_mw6s2loz_d287ba492346
tags: ["macOS log show", "DXFPreview", "PlugInKit lifecycle", "AppSandbox", "commandrun"]
timestamp: 2026-11-07T19:09:52.591462+00:00
source: agentmemory
session_id: local-cdff669c98a6dd347b24ef8e668a91db48df28f576fed7c01b816261d0fd6435
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to inspect macOS unified logs for the DXFPreview process during a specific 15-second window. The captured output shows normal process initialization: AppSandbox setup, user ID retrieval, and PlugInKit lifecycle startup as user 501 with default persona, indicating the plug-in host launching successfully.

## Facts
- Command: log show --start "2026-11-07 13:06:10" --end "2026-11-07 13:06:25" --style compact --predicate 'process == "DXFPreview"'
- Output filtered with grep -viE to exclude BackBoard, EventDelivery, AutomaticTermination, idle-timer, xpc:connection
- Output limited to head -25 lines
- DXFPreview[21952:80e8b0] AppSandbox entry at 13:06:11.311
- Retrieve User by ID at 13:06:11.324
- PlugInKit lifecycle "Hello, I'm launching" at 13:06:11.326 with euid=501, uid=501, personaid=1001, type=DEFAULT

## Concepts
- macOS log show
- DXFPreview
- PlugInKit lifecycle
- AppSandbox

## Files
- `/var/db/diagnostics`

_Importance: 3 · Confidence: 1_
