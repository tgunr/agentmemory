---
type: CommandRun
title: grep found interrupt input handling in Swift client source
description: Searched app/Sources for interruptsOnInput/interruptOnUserInput
resource: agentmemory://observation/obs_mxw5mkdf_e838049c151d
tags: ["Swift client interrupt handling", "interruptsOnInput", "interruptOnUserInput", "commandrun"]
timestamp: 2026-12-20T18:03:15.747448+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A grep search located interrupt-on-input handling across two Swift files in the Freefall client. Connect.swift reads the "interrupt-on-input" argument to set interruptOnUserInput, while ClientSession.swift defines both the stored optional property and a computed interruptsOnInput property that defaults true unless in background or guide mode, then consumes it in session control flow.

## Facts
- Command ran in /Users/davec/Work/freefall, exit code 0, no error
- Connect.swift:35 sets cfg.interruptOnUserInput from args.options["interrupt-on-input"] when value is "yes"
- ClientSession.swift:41 declares public var interruptOnUserInput: Bool? = nil
- ClientSession.swift:44 declares computed public var interruptsOnInput: Bool defaulting based on mode != .background and mode != .guide
- ClientSession.swift:137 uses config.interruptsOnInput in conditional logic
- ClientSession.swift:1366 uses config.interruptsOnInput for interrupt plan scope .userInput

## Concepts
- Swift client interrupt handling
- interruptsOnInput
- interruptOnUserInput

## Files
- `app/Sources/freefall-client/Connect.swift`
- `app/Sources/FreefallClient/ClientSession.swift`

_Importance: 5 · Confidence: 1_
