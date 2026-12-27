---
type: CommandRun
title: Grep search for notVerified and Route references
description: Searched Tests and Sources directories, excluding KeyCheck.swift
resource: agentmemory://observation/obs_mxw0z3vh_3aaada006d3f
tags: ["grep code search", "Swift enum case", "notVerified", "commandrun"]
timestamp: 2026-12-20T15:53:02.813754+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched the Tests and Sources directories for references to "notVerified", "not verified", or "Route(", excluding KeyCheck.swift. The search returned matches in KeyCheckTests.swift and OnboardingAgentStep.swift, revealing test cases for unverified gateway states and onboarding UI logic that displays different status text based on key verification state. The command completed successfully with exit code 0 in 232ms.

## Facts
- Terminal command searched for "notVerified", "not verified", or "Route(" in Tests and Sources directories
- Excluded Sources/FreefallCore/KeyCheck.swift from results
- Found matches in Tests/FreefallCoreTests/KeyCheckTests.swift lines 59-63 and 77
- Found matches in Sources/FreefallApp/OnboardingAgentStep.swift lines 252 and 281
- Tests expect .notVerified for gateway statuses 404, 500, nil, and 400
- OnboardingAgentStep displays "Key saved, not verified" when keyCheck == .done(.notVerified)
- Command completed successfully with exit code 0 in 232ms

## Concepts
- grep code search
- Swift enum case
- notVerified

## Files
- `Tests/FreefallCoreTests/KeyCheckTests.swift`
- `Sources/FreefallApp/OnboardingAgentStep.swift`

_Importance: 4 · Confidence: 1_
