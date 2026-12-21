---
type: CommandRun
title: Swift build tail shows onChange deprecation warning
description: terminal: sleep 45; tail -15 /tmp/freefall-build.log
resource: agentmemory://observation/obs_mxvzmqzp_93c12db7e0f4
tags: ["SwiftUI onChange deprecation", "macOS 14.0 API migration", "Swift build log", "commandrun"]
timestamp: 2026-12-20T15:15:26.629117+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command slept for 45 seconds then displayed the last 15 lines of the Freefall build log. The Swift build is underway at 124 of 129 targets and emitted a deprecation warning for onChange(of:perform:) in DrawLayer.swift, advising migration to the newer onChange closure signature for macOS 14.0.

## Facts
- Command: sleep 45; tail -15 /tmp/freefall-build.log, exit code 0, status ok
- Duration: 45178 ms (~45 seconds)
- Build progress: [124 / 129] FreefallApp-product
- Warning in DrawLayer.swift:211:26: 'onChange(of:perform:)' deprecated in macOS 14.0; use two- or zero-parameter action closure instead
- Diagnostic references: AddPreconcurrencyImport, DeprecatedDeclaration, SendableClosureCaptures

## Concepts
- SwiftUI onChange deprecation
- macOS 14.0 API migration
- Swift build log

## Files
- `/tmp/freefall-build.log`
- `/Users/davec/Work/freefall/app/Sources/FreefallClient/UI/DrawLayer.swift`

_Importance: 4 · Confidence: 1_
