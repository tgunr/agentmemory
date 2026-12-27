---
type: CommandRun
title: Inspect AppState live audio and LiveProviders
description: Read AppState.swift around live start and locate LiveProviders definition
resource: agentmemory://observation/obs_mxw43m5i_b4d81d0a6cba
tags: ["Swift", "AppState", "LiveProviders", "live audio capture", "commandrun"]
timestamp: 2026-12-20T17:20:31.974284+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

The command inspected AppState live-mode handling and the LiveProviders enum. It reveals separate live and push-to-talk audio capture paths, plus provider validation that falls back to the Gemini live default for unsupported vendors.

## Facts
- AppState live start path checks disclosure, sets mic.deviceID, calls beginAudioCapture(requiresLive: true), starts mic, then sets live=true and liveDetail="Starting".
- When the session is connected, AppState calls session.startLive(provider: LiveProviders.forApp(liveProvider)); otherwise it calls connect().
- endLive stops mic/audio capture, calls session.stopLive() when notify is true, and resets overlay to idle.
- startListening uses a separate push-to-talk path with beginAudioCapture(requiresLive: false).
- LiveProviders.appDefault is "gemini-live:gemini-live-1".
- LiveProviders.appVendors includes gemini-live, gemini, gemini-duplex, openai-realtime, realtime, and openai.
- LiveProviders.forApp returns the supplied spec when its vendor is in appVendors; otherwise it returns appDefault.

## Concepts
- Swift
- AppState
- LiveProviders
- live audio capture

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallCore/Protocol.swift`

_Importance: 4 · Confidence: 1_
