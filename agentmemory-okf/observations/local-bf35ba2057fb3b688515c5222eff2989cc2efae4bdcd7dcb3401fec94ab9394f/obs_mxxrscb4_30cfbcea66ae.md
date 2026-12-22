---
type: FileRead
title: Read ControlPermission.swift macOS permission handling
description: /Users/davec/Work/freefall/app/Sources/FreefallCore/ControlPermission.swift
resource: agentmemory://observation/obs_mxxrscb4_30cfbcea66ae
tags: ["macOS permissions", "Accessibility", "System & App Protection Override", "Swift enum", "OS version checking", "fileread"]
timestamp: 2026-12-21T21:11:22.960822+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

Read ControlPermission.swift which encapsulates Freefall's macOS permission naming logic. The file handles the macOS 27.3 rename from Accessibility to "System & App Protection Override" and provides version-aware display names and explanatory notes for the user.

## Facts
- File defines Swift enum ControlPermission with 27 lines, 1373 bytes
- macOS 27.3 renamed Accessibility permission to "System & App Protection Override"
- movesToOverride() returns true when majorVersion > 27 or (majorVersion == 27 and minorVersion >= 3)
- name() returns "System & App Protection Override" on new macOS, "Accessibility" otherwise
- note() provides user-facing explanation of the permission rename and app-limited control

## Concepts
- macOS permissions
- Accessibility
- System & App Protection Override
- Swift enum
- OS version checking

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallCore/ControlPermission.swift`

_Importance: 4 · Confidence: 1_
