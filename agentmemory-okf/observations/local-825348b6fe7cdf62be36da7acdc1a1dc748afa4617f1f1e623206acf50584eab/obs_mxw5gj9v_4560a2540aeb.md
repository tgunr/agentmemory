---
type: Search
title: grep for "paus" across Swift sources
description: Survey of pause-related code in the freefall app
resource: agentmemory://observation/obs_mxw5gj9v_4560a2540aeb
tags: ["pause state", "draw_paused", "BuddyState", "setPaused", "search"]
timestamp: 2026-12-20T17:58:34.387526+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Searched the Swift codebase for "paus" to map all pause-related logic. The concept spans drawing pause (DrawOverlay, AppState), UI state (.paused BuddyState with hold palette), and protocol events (paused/resumed). Results truncated, so additional matches may exist beyond DrawOverlay.

## Facts
- AppState.swift:199 didSet on drawingOn calls overlay.drawing.store.setPaused(!drawingOn); line 535 calls setPaused(true) when drawing off.
- DrawOverlay.swift: has @Published paused flag; add throws draw_paused when paused; setPaused(_:) method at line 82.
- Theme.swift: BuddyState enum includes .paused case; label "Paused"; color Palette.hold.
- BuddyViews.swift: .paused renders pause bars; usesCanopy false for .paused.
- Protocol.swift: DrawEvent.Kind includes .paused and .resumed; StateLabel "Paused".
- BuddyModel.swift: tracks pausedFor duration for hover timing.
- Output was truncated after DrawOverlay.swift line 82.

## Concepts
- pause state
- draw_paused
- BuddyState
- setPaused

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallClient/UI/DrawOverlay.swift`
- `app/Sources/FreefallClient/UI/Theme.swift`
- `app/Sources/FreefallClient/UI/BuddyViews.swift`
- `app/Sources/FreefallCore/Protocol.swift`
- `app/Sources/FreefallClient/UI/BuddyModel.swift`

_Importance: 4 · Confidence: 1_
