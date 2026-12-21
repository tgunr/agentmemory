---
type: CommandRun
title: Grep provider references in AppState.swift
description: Ran terminal grep in /Users/davec/Work/freefall on app/Sources/FreefallApp/AppState.swift
resource: agentmemory://observation/obs_mxw1vytx_c350d85d1414
tags: ["Swift @Published property", "UserDefaults persistence", "provider/model selection", "BrainLaunch", "commandrun"]
timestamp: 2026-12-20T16:18:35.925302+00:00
source: agentmemory
session_id: local-8a11112dc285cc470846ba21763d715ff5fbd0babcca6a98c6a52ba34643e614
importance: 5
confidence: 1
---
# Summary

A terminal grep searched AppState.swift for "provider" references, revealing the app's provider selection and persistence logic. The provider is a @Published String backed by UserDefaults, with a providerPickedForMe flag distinguishing user-chosen vs auto-selected providers, defaulting to OpenAI or Demo in various code paths.

## Facts
- Command: cd /Users/davec/Work/freefall; grep -n "provider" app/Sources/FreefallApp/AppState.swift | sed -n 1,60p
- @Published var provider: String at line 155, persisted to UserDefaults key "provider"
- providerPickedForMe Bool at line 170 tracks whether user chose the provider, persisted to UserDefaults key "providerPickedForMe"
- Lines 467-492 load provider/model from saved defaults, fall back to "OpenAI" provider
- Line 547: providerSpec computed via BrainLaunch.spec(provider:model:)
- Lines 1057-1058 set provider to "Demo" with its default model
- Lines 858-869 handle provider/model change, resetting providerPickedForMe when user chooses

## Concepts
- Swift @Published property
- UserDefaults persistence
- provider/model selection
- BrainLaunch

## Files
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 5 · Confidence: 1_
