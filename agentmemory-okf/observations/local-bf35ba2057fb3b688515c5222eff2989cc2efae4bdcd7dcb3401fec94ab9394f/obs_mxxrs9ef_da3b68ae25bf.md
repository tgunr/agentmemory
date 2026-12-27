---
type: CommandRun
title: Search ControlPermission references in Swift sources
description: Located implementation and call sites across app and core modules
resource: agentmemory://observation/obs_mxxrs9ef_da3b68ae25bf
tags: ["ControlPermission", "accessibility permission", "Swift code search", "commandrun"]
timestamp: 2026-12-21T21:11:19.191442+00:00
source: agentmemory
session_id: local-bf35ba2057fb3b688515c5222eff2989cc2efae4bdcd7dcb3401fec94ab9394f
importance: 3
confidence: 1
---
# Summary

A repository search identified where ControlPermission is defined and referenced, including settings, onboarding, and input readiness code. This gives a map of permission-related call sites for further inspection.

## Facts
- grep found ControlPermission references in SettingsView.swift, OnboardingView.swift, and InputReadiness.swift
- ControlPermission implementation is at app/Sources/FreefallCore/ControlPermission.swift
- ls confirmed app/Sources/FreefallCore/ControlPermission.swift exists

## Concepts
- ControlPermission
- accessibility permission
- Swift code search

## Files
- `app/Sources/FreefallCore/ControlPermission.swift`
- `app/Sources/FreefallApp/SettingsView.swift`
- `app/Sources/FreefallApp/OnboardingView.swift`
- `app/Sources/FreefallCore/InputReadiness.swift`

_Importance: 3 · Confidence: 1_
