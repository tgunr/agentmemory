---
type: CommandRun
title: Inspect audioWatch handling in AppState.swift
description: Grep of app/Sources/FreefallApp/AppState.swift for audioWatch context
resource: agentmemory://observation/obs_mxxgp18h_ab87322a84b4
tags: ["Swift", "macOS app", "microphone audio watch", "timer polling", "stale callback generation guard", "NSLock", "UserDefaults settings persistence", "dependency injection", "commandrun"]
timestamp: 2026-12-21T16:00:52.865164+00:00
source: agentmemory
session_id: local-78a149876bdf81bec4525d96a2e978a0849087cc3695c2d01052f3d4dfb8ec39
importance: 2
confidence: 1
---
# Summary

A grep was run to examine how audio watch and capture are implemented in the Freefall macOS app. The code shows a timer-based microphone audio watch with a generation counter that discards stale callbacks after each capture run, plus injectable dependencies for testability. This matters for understanding audio warning logic and callback safety when modifying the capture pipeline.

## Facts
- startAudioWatch defaults to Timer.scheduledTimer with 0.25s repeat interval and returns a closure that invalidates the timer (lines 431-434)
- audioWatch is a MicrophoneAudioWatch instance guarded by audioWatchLock (NSLock); stopAudioWatch is an optional closure and audioGeneration is an int counter (lines 435-439)
- static let noAudioWarning = "No microphone audio" and audioWarningShowing boolean flag defined at lines 439-440
- beginAudioCapture(requiresLive: Bool) at line 1195 increments audioGeneration under audioWatchLock, starts the watch via audioClock(), and unlocks; mic.onLevel callbacks dispatch to main and early-return unless audioGeneration matches the current generation, ignoring stale callbacks from prior runs
- AppState.init injects store: UserDefaults = AppState.store, memory: MemoryStore, loginItem: LaunchAtLogin, microphones: AudioInputListing = CoreAudioInputs, and mic: any MicrophoneStreaming = MicStreamer; loads CompanionSettings with symbolicHotKeys and keyboardSources

## Concepts
- Swift
- macOS app
- microphone audio watch
- timer polling
- stale callback generation guard
- NSLock
- UserDefaults settings persistence
- dependency injection

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/AppState.swift`

_Importance: 2 · Confidence: 1_
