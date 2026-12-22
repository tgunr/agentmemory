---
type: CommandRun
title: Searched disclosureAccepted usage in AppState and watch tests
description: Explored Freefall project codebase for disclosure consent state and overlay tests
resource: agentmemory://observation/obs_mxxbkfdm_03a1db8b1179
tags: ["disclosureAccepted consent state", "AppState computed property", "watch overlay error reset", "Swift Testing framework (#expect, @MainActor @Test)", "commandrun"]
timestamp: 2026-12-21T13:37:19.834582+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Ran a terminal command to grep for disclosureAccepted in AppState.swift and view test code in ListeningAudioWatchTests.swift. The search revealed disclosureAccepted is a computed property backed by consent coverage of shown recipients, with legacy UserDefaults migration, and is used across multiple live-session and capture-enablement code paths. The test file shows watch-state tests covering overlay warnings when live ends and overlay error reset timing.

## Facts
- Project path: /Users/davec/Work/freefall
- disclosureAccepted is a computed property at AppState.swift line 230: `var disclosureAccepted: Bool { consent.covers(shownRecipients) }`
- Legacy UserDefaults key "disclosureAccepted" handled at AppState.swift lines 526-530
- disclosureAccepted referenced at AppState.swift lines 752, 834, 920, 963, 1040, 1151
- ListeningAudioWatchTests.swift lines 195-235 contain tests for live state ending, microphone stops, overlay warning labels, and overlay error reset behavior
- Command completed successfully with exit code 0 and no errors

## Concepts
- disclosureAccepted consent state
- AppState computed property
- watch overlay error reset
- Swift Testing framework (#expect, @MainActor @Test)

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Tests/FreefallAppTests/ListeningAudioWatchTests.swift`

_Importance: 4 · Confidence: 1_
