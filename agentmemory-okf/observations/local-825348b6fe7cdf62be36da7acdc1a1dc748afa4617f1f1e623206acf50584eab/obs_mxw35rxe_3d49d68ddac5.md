---
type: Search
title: Search for macOS permission request APIs in Swift sources
description: Located screen recording and accessibility permission checks across the app
resource: agentmemory://observation/obs_mxw35rxe_3d49d68ddac5
tags: ["macOS permissions", "screen recording permission", "accessibility permission", "CGPreflightScreenCaptureAccess", "AXIsProcessTrustedWithOptions", "search"]
timestamp: 2026-12-20T16:54:13.154947+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

The grep identified all current call sites for screen recording preflight/request and accessibility trust checks. These span app state, onboarding UI, client connectivity, capture, and input readiness code, giving the permission flow's main implementation points.

## Facts
- app/Sources/FreefallApp/AppState.swift uses CGPreflightScreenCaptureAccess, CGRequestScreenCaptureAccess, and AXIsProcessTrustedWithOptions around lines 1572-1618
- app/Sources/FreefallApp/OnboardingView.swift contains "Open System Settings for ..." button text around line 463
- app/Sources/freefall-client/Connect.swift reports Screen Recording permission status around line 133
- app/Sources/FreefallCore/InputReadiness.swift documents CGPreflightScreenCaptureAccess behavior around line 23
- app/Sources/FreefallClient/AX.swift calls AXIsProcessTrustedWithOptions around line 194
- app/Sources/FreefallClient/Capture.swift exposes hasPermission via CGPreflightScreenCaptureAccess around line 92
- app/Sources/FreefallClient/ClientSession.swift references CGPreflightScreenCaptureAccess around line 816

## Concepts
- macOS permissions
- screen recording permission
- accessibility permission
- CGPreflightScreenCaptureAccess
- AXIsProcessTrustedWithOptions

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallApp/OnboardingView.swift`
- `app/Sources/freefall-client/Connect.swift`
- `app/Sources/FreefallCore/InputReadiness.swift`
- `app/Sources/FreefallClient/AX.swift`
- `app/Sources/FreefallClient/Capture.swift`
- `app/Sources/FreefallClient/ClientSession.swift`

_Importance: 3 · Confidence: 1_
