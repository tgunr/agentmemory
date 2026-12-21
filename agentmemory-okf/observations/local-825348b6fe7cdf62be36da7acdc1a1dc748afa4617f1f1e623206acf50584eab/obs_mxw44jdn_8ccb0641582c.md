---
type: CommandRun
title: Inspected AppState.swift live/error handlers and liveRefused references
description: Ran sed and grep in /Users/davec/Work/freefall to review connection/live error handling
resource: agentmemory://observation/obs_mxw44jdn_8ccb0641582c
tags: ["Swift event handler closures", "Live mode error handling", "Connection state management (.connected, .unreachable)", "liveRefused / CompanionNotice", "commandrun"]
timestamp: 2026-12-20T17:21:15.035941+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command inspected Swift source in the Freefall project to understand live-session error handling. The AppState.swift disconnected handler manages reconnection logic and live termination, while grep confirmed liveRefused is a CompanionNotice error case used in AppState.swift:1308 and defined in CompanionNotice.swift:138.

## Facts
- Command: sed -n '988,1016p' app/Sources/FreefallApp/AppState.swift; grep -rn "live.*refused\|LiveRefused\|liveRefused\|no Gemini" app/Sources --include=*.swift | head -12
- Disconnected handler sets status to .unreachable(why), calls failPending(why), ends live if active, and recovers only if connection was up or a retry occurred
- liveState handler updates liveDetail with provider/fps info and ends live when l.on is false
- liveRefused(error) found at AppState.swift:1308: notify(.liveRefused(model:..., whisperServer:...), state: .error)
- liveRefused static factory defined at CompanionNotice.swift:138: public static func liveRefused(model: LocalSpeechModel?, whisperServer: Bool) -> CompanionNotice
- Exit code 0, no error; output captured via post_tool_call hook

## Concepts
- Swift event handler closures
- Live mode error handling
- Connection state management (.connected, .unreachable)
- liveRefused / CompanionNotice

## Files
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallCore/CompanionNotice.swift`

_Importance: 5 · Confidence: 1_
