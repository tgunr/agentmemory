---
type: CommandRun
title: Git history investigation of AppState.swift InputMode
description: Ran git log -S and git log -L in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxbj1tl_5e009652c67f
tags: ["git history investigation", "Swift AppState", "InputMode", "Live voice feature", "commandrun"]
timestamp: 2026-12-21T13:36:15.609337+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command was run in the Freefall repository to investigate the git history of app/Sources/FreefallApp/AppState.swift. It searched for commits touching "mode != oldValue" and "if live { connect() }", plus used git log -L on the @Published var mode declaration. The results surface key commits from the 0.2.0 and 0.3.0 releases related to Live voice and connection behavior.

## Facts
- Command searched git history for "mode != oldValue" in app/Sources/FreefallApp/AppState.swift
- Found commit 83ce6ed "Fix: never capture outside the target app; first-run setup and CI"
- Found commit a6bd2ef "Freefall 0.2.0 release: downloaded-script gate, voice and Live fixes"
- Found commit 8fc22dd "Freefall 0.3.0: a faster default Live voice and a full-duplex option..."
- Used git log -L to trace evolution of @Published var mode property (first 12 lines)
- Command completed successfully in 622ms with no errors

## Concepts
- git history investigation
- Swift AppState
- InputMode
- Live voice feature

## Files
- `app/Sources/FreefallApp/AppState.swift`

_Importance: 5 · Confidence: 1_
