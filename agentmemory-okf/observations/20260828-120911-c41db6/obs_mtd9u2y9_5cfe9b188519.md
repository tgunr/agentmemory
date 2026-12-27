---
type: CommandRun
title: Launched Hermes desktop app and confirmed running
description: macOS app process verified after launch
resource: agentmemory://observation/obs_mtd9u2y9_5cfe9b188519
tags: ["macOS app launch", "Hermes desktop", "commandrun"]
timestamp: 2026-08-28T18:14:38.190333+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Launched the Hermes desktop app via the open command and verified it was running by inspecting processes. The app process (PID 41865) started successfully from the mac-arm64 release build.

## Facts
- Command opened /Applications/Hermes.app then slept 7 seconds
- Process confirmed running with PID 41865
- Process start time: Fri Aug 28 13:14:31 2026
- Binary path: /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app/Contents/MacOS/Hermes

## Concepts
- macOS app launch
- Hermes desktop

_Importance: 3 · Confidence: 1_
