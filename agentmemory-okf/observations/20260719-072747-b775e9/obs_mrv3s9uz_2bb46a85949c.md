---
type: file_edit
title: Update macos-app-diagnostics skill documentation
description: Added troubleshooting steps for specific action crashes on macOS
resource: agentmemory://observation/obs_mrv3s9uz_2bb46a85949c
tags: ["macOS crash forensics", "XPC service", "Chromium flags", "binary incompatibility", "macos-app-diagnostics", "file_edit"]
timestamp: 2026-07-21T20:25:42.630317+00:00
source: agentmemory
session_id: 20260719_072747_b775e9
importance: 5
confidence: 1
---
# Summary

The skill documentation for 'macos-app-diagnostics' was updated to include a new troubleshooting step. This step helps distinguish between GPU-related startup issues and native service crashes caused by OS incompatibilities during specific user actions.

## Facts
- Added distinction between GPU-related launch crashes and native code crashes triggered by specific actions (e.g., file dialogs).
- Identified specific crash indicators: libAnkerNet.dylib, eue_stream.cpp, MQTTClient_run, MallocNanoZone, and com.apple.appkit.xpc.openAndSavePanelService.
- Clarified that Chromium flags like --disable-gpu cannot fix these bundled-binary vs. OS incompatibilities.
- Referenced references/macos27-tahoe-crash-forensics.md for further vendor update info.

## Concepts
- macOS crash forensics
- XPC service
- Chromium flags
- binary incompatibility
- macos-app-diagnostics

## Files
- `SKILL.md`

_Importance: 5 · Confidence: 1_
