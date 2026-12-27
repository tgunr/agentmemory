---
type: CommandRun
title: Inspect permission helpers and callers in AppState.swift
description: Read permission utility section and search for callers
resource: agentmemory://observation/obs_mxw35vqy_e39388acd377
tags: ["macOS permissions", "screen recording access", "accessibility access", "microphone authorization", "commandrun"]
timestamp: 2026-12-20T16:54:18.106932+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

The command inspected the permission utility code and searched the app sources for callers. It confirmed the current permission-state checks and System Settings navigation behavior, while showing no external caller references for the searched permission APIs.

## Facts
- Inspected lines 1596-1630 of app/Sources/FreefallApp/AppState.swift.
- InputReadiness.allGranted requires AXIsProcessTrusted(), CGPreflightScreenCaptureAccess(), and AVCaptureDevice authorizationStatus(for: .audio) == .authorized.
- InputReadiness.open(pane:) prompts microphone/screen/accessibility when needed before opening the corresponding System Settings privacy pane.
- grep for requestPermissions, askForPermissions, requestAccess(, grantScreen, and openScreenSettings found only the internal AVCaptureDevice.requestAccess(for: .audio) call in AppState.swift.

## Concepts
- macOS permissions
- screen recording access
- accessibility access
- microphone authorization

## Files
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 3 · Confidence: 1_
