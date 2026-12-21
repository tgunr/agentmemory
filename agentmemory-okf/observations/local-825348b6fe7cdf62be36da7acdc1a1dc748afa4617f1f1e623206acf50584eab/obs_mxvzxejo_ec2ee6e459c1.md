---
type: CommandRun
title: Explored --self-test flag across Freefall codebase
description: Terminal grep for self-test references in app/Sources and app/scripts
resource: agentmemory://observation/obs_mxvzxejo_ec2ee6e459c1
tags: ["--self-test command line flag", "SelfTest.swift", "isolated test mode", "commandrun"]
timestamp: 2026-12-20T15:23:43.716906+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command listed the FreefallApp source directory and searched for self-test references across the codebase. The results reveal a --self-test CLI flag that launches an isolated dry run of the app using a separate settings suite, task memory folder, gray frames instead of real screen capture, and no keychain or history access, coordinated through SelfTest.swift, main.swift, AppState.swift, and ClientSession.swift.

## Facts
- Command ran in /Users/davec/Work/freefall: ls app/Sources/FreefallApp/ and grep -n "self-test\|selftest\|SelfTest" -r app/Sources app/scripts | head -20
- SelfTest.swift exists at app/Sources/FreefallApp/SelfTest.swift defining enum SelfTest with static suite = "ai.freefall.app.selftest"
- main.swift lines 540-541 handle --self-test flag by calling SelfTest.run(outDir: argv[i+1])
- AppState.swift references --self-test for isolated settings suite, task memory folder, keychain reads, screen capture (gray frames), and history isolation
- ClientSession.swift references self-test frames and scripted screen recording for proving Screen Recording works
- InputReadiness.swift references real screen frame vs gray self-test frame distinction

## Concepts
- --self-test command line flag
- SelfTest.swift
- isolated test mode

## Files
- `app/Sources/FreefallApp/SelfTest.swift`
- `app/Sources/FreefallApp/main.swift`
- `app/Sources/FreefallApp/AppState.swift`
- `app/Sources/FreefallClient/ClientSession.swift`
- `app/Sources/FreefallCore/InputReadiness.swift`

_Importance: 4 · Confidence: 1_
