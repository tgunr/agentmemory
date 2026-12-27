---
type: CommandRun
title: macOS TCC accessibility log inspection
description: Ran log show to inspect TCC subsystem events for Accessibility/freefall over last 30m
resource: agentmemory://observation/obs_mxxrzre7_7f48dfef0e49
tags: ["macOS TCC", "Accessibility permissions", "TCCAccessRequest", "com.apple.private.tcc.manager.check-by-audit-token entitlement", "commandrun"]
timestamp: 2026-12-21T21:17:09.103163+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 5
confidence: 1
---
# Summary

Queried macOS TCC logs to investigate accessibility permission checks. The output reveals WindowServer validating Wispr Flow's accessibility access and CuaDriver making a TCCAccessRequest lacking the recommended audit-token entitlement, indicating potential TCC permission configuration issues.

## Facts
- Tool: terminal; command: log show --last 30m --predicate 'subsystem == "com.apple.TCC"' --style compact 2>/dev/null | grep -i -E "freefall|Accessibility" | tail -30
- Duration: 8374ms; status: ok; no error
- WindowServer (pid 180) checked access for com.electron.wispr-flow.accessibility-mac-app (pid 2469, Wispr Flow Companion)
- com.trycua.driver / CuaDriver.app (pid 28927) attempted TCCAccessRequest for kTCCServiceAccessibility without com.apple.private.tcc.manager.check-by-audit-token entitlement
- Log timestamps observed: 2026-12-21 15:11:52 and 15:11:59

## Concepts
- macOS TCC
- Accessibility permissions
- TCCAccessRequest
- com.apple.private.tcc.manager.check-by-audit-token entitlement

## Files
- `/System/Library/PrivateFrameworks/SkyLight.framework/Versions/A/Resources/WindowServer`
- `/Applications/Wispr Flow.app/Contents/Resources/swift-helper-app-dist/Wispr Flow Companion.app/Contents/MacOS/Wispr Flow`
- `/Applications/CuaDriver.app/Contents/MacOS/cua-driver`

_Importance: 5 · Confidence: 1_
