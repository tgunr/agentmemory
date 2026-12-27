---
type: CommandRun
title: Launch Hermes desktop app and check process
description: Attempted to open built mac-arm64 Hermes.app and verify running process
resource: agentmemory://observation/obs_mtd9cc5l_1866b657dc69
tags: ["desktop app launch", "process verification", "commandrun"]
timestamp: 2026-08-28T18:00:50.311336+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 3
confidence: 1
---
# Summary

Attempted to launch the built Hermes desktop app on mac-arm64 and verify it was running. The process check did not find the expected Hermes binary, returning an unrelated environment export line instead, so the app launch status is ambiguous and may need rechecking.

## Facts
- Command opened /Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app
- After 6-second wait, pgrep for "Hermes.app/Contents/MacOS/Hermes" did not return the expected binary path
- pgrep output instead showed "export AI_AGENT=..." environment line, not a Hermes process PID
- Exit code was 0

## Concepts
- desktop app launch
- process verification

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/release/mac-arm64/Hermes.app`

_Importance: 3 · Confidence: 1_
