---
type: FileRead
title: Read ControlPermissionTests.swift test file
description: Swift test suite for ControlPermission macOS behavior
resource: agentmemory://observation/obs_mxxrs8wy_3a13170d38b2
tags: ["Swift Testing framework", "macOS version checking", "Accessibility permissions", "ControlPermission", "fileread"]
timestamp: 2026-12-21T21:11:18.562644+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 4
confidence: 1
---
# Summary

Read the ControlPermissionTests.swift file containing Swift Testing framework tests for ControlPermission behavior across macOS versions. The tests verify that older macOS versions report "Accessibility" with no note, while macOS 27.3 and later report "System & App Protection Override" with a note about limiting control to chosen apps instead of Bypass System Protections, related to issue #1508.

## Facts
- File path: /Users/davec/Work/freefall/app/Tests/FreefallCoreTests/ControlPermissionTests.swift
- Test suite: ControlPermissionTests with 29 lines and 1244 bytes
- References issue #1508 about macOS 27.3 Accessibility link naming change
- Older macOS (14.0-27.2): ControlPermission.name returns "Accessibility", note is nil
- macOS 27.3+: name returns "System & App Protection Override", note mentions choosing only apps Freefall may control instead of Bypass System Protections
- Test cases cover versions v(14,0), v(26,6), v(27,0), v(27,2), v(27,3), v(27,4), v(28,0)

## Concepts
- Swift Testing framework
- macOS version checking
- Accessibility permissions
- ControlPermission

## Files
- `/Users/davec/Work/freefall/app/Tests/FreefallCoreTests/ControlPermissionTests.swift`

_Importance: 4 · Confidence: 1_
