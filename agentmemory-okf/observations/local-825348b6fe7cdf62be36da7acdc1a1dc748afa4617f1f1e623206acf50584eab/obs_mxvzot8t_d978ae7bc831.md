---
type: CommandRun
title: Freefall app process and readiness check via terminal
description: Terminal command checked running Freefall process and macOS permissions readiness
resource: agentmemory://observation/obs_mxvzot8t_d978ae7bc831
tags: ["macOS permissions", "process inspection", "Freefall app readiness", "commandrun"]
timestamp: 2026-12-20T15:17:02.861734+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command waited 8 seconds, then checked for a running Freefall process and read the macOS readiness JSON. The Freefall app (PID 40167) was running from a local build, but readiness reported missing screen-recording and accessibility permissions, with microphone not yet asked.

## Facts
- Terminal command ran sleep 8 then inspected freefall process and readiness.json
- Process 40167 running /Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall
- readiness.json shows accessibility: false, screen_recording: false, microphone: not-asked
- Problems array contains screen-recording and accessibility
- Command completed successfully in 8449ms with exit code 0

## Concepts
- macOS permissions
- process inspection
- Freefall app readiness

## Files
- `~/Library/Application Support/Freefall/readiness.json`
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`

_Importance: 5 · Confidence: 1_
