---
type: FileRead
title: Read SelfTest.swift source file
description: post_tool_call hook output for read_file on SelfTest.swift
resource: agentmemory://observation/obs_mxvzxgno_fa77eed866cb
tags: ["SelfTest", "macOS onboarding flow", "Demo model dry run", "UserDefaults suite", "fileread"]
timestamp: 2026-12-20T15:23:46.452600+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the Swift source file SelfTest.swift which implements the app's self-test feature. The test walks onboarding, selects the Demo model, runs a dry run with a bundled brain on a loopback port, and writes results to an output directory without capturing screen or reading Keychain. This matters because it validates first-launch behavior in isolation.

## Facts
- Tool: read_file, path: /Users/davec/Work/freefall/app/Sources/FreefallApp/SelfTest.swift
- Status: ok, duration 13 ms, no error
- File defines enum SelfTest with static func run(outDir:timeout:)
- Self-test proves app works on a Mac like a first launch without touching user setup
- Uses throwaway UserDefaults suite "ai.freefall.app.selftest", disables HistoryStore
- Picks Demo model via state.useDemoModel(), runs onboarding to disclosure page
- Starts bundled brain on loopback port, waits for scripted plan, writes result.json, brain.log, and onboarding PNGs
- Exits 0 when dry run finishes; gate holds (no brain, no session, no frame) before accepting

## Concepts
- SelfTest
- macOS onboarding flow
- Demo model dry run
- UserDefaults suite

## Files
- `/Users/davec/Work/freefall/app/Sources/FreefallApp/SelfTest.swift`

_Importance: 5 · Confidence: 1_
