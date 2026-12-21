---
type: Search
title: Grep for live provider and live detail references in Swift sources
description: Searched app/Sources for liveDetail, liveProvider, and live error patterns
resource: agentmemory://observation/obs_mxw43w55_57c21bcc037f
tags: ["live provider configuration", "Swift @Published properties", "UserDefaults persistence", "live session startup", "Disclosure recipients", "search"]
timestamp: 2026-12-20T17:20:44.921118+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A grep search located all references to live-related state and provider logic across the Freefall codebase. The results show liveDetail and liveProvider are managed in AppState.swift, consumed by PopoverView for UI display, and passed through to Disclosure and BrainLaunch for recipient and account handling. This establishes how live provider configuration flows through the app from persistence to startup and disclosure.

## Facts
- Command searched app/Sources recursively for liveDetail|liveFailed|live.error|Live startup|liveProvider in .swift files
- Found 18 matches across 6 Swift files with exit code 0 and no error
- AppState.swift contains @Published var liveDetail and @Published var liveProvider with UserDefaults persistence
- liveProvider is resolved via LiveProviders.forApp(liveProvider) and passed to session.startLive, Disclosure.recipients, and BrainLaunch.brainKeyAccounts
- liveDetail is set to "Starting" during live startup and cleared to nil afterward
- PopoverView.swift displays state.liveDetail or fallback text based on state.live
- Disclosure.swift firstRun and recipients functions accept liveProvider parameter and parse vendor from colon-separated string
- BrainLaunch.swift brainKeyAccounts extracts liveVendor from liveProvider by splitting on ":"

## Concepts
- live provider configuration
- Swift @Published properties
- UserDefaults persistence
- live session startup
- Disclosure recipients

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/PopoverView.swift`
- `app/Sources/FreefallApp/OnboardingAgentStep.swift`
- `app/Sources/FreefallCore/Disclosure.swift`
- `app/Sources/FreefallCore/BrainLaunch.swift`

_Importance: 5 · Confidence: 1_
