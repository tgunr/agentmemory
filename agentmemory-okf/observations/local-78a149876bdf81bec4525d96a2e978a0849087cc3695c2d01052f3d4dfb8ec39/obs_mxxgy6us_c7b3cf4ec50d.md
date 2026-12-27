---
type: CommandRun
title: Inspect AppState session wiring and say/showAnswer linkage
description: grep + sed on AppState.swift
resource: agentmemory://observation/obs_mxxgy6us_c7b3cf4ec50d
tags: ["SwiftUI app state", "ClientSession wiring", "speech answer display", "commandrun"]
timestamp: 2026-12-21T16:08:00.052299+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 5
confidence: 1
---
# Summary

Inspected AppState.swift to trace how session events route spoken answer text to `showAnswer`. The observed section confirms config wiring before session start and the `events.say` -> `showAnswer` callback linkage.

## Facts
- `s.events.say` is assigned at line 1007 and calls `self?.showAnswer(text)` at line 1009
- `showAnswer(_ text: String)` is defined at line 1388 in AppState.swift
- Lines 900-960 cover ClientSession config assembly, `wire(s)`, and `status = .connecting`
- Config includes brainURL/token, mode, driveConsent, captureMode, targetApp, confirmations, speech settings, and overlay visibility flags
- Brain reachability branches handle unreachable state with `failPending` and `endLiveWithoutSession`

## Concepts
- SwiftUI app state
- ClientSession wiring
- speech answer display

## Files
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 5 · Confidence: 1_
