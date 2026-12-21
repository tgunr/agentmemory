---
type: CommandRun
title: Freefall processes running but missing accessibility and screen recording permissions
description: Terminal check after 45s sleep shows GUI app and CLI processes active
resource: agentmemory://observation/obs_mxw05eez_a1a09ffbb76e
tags: ["macOS permissions", "screen recording", "accessibility", "Freefall app", "process monitoring", "commandrun"]
timestamp: 2026-12-20T15:29:56.795478+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

A terminal command was executed to verify Freefall processes and system permissions readiness. The command found both the macOS GUI app and a Python CLI process running, but the readiness JSON indicates missing accessibility and screen recording permissions, which are required for full functionality.

## Facts
- Two Freefall processes running: GUI app PID 47020 at /Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall and Python CLI PID 47023 at /Users/davec/Work/freefall/.venv/bin/python -m freefall.cli
- Readiness JSON reports accessibility: false, screen_recording: false, screen_frames_seen: false
- Problems array lists screen-recording and accessibility
- Microphone status is not-asked, provider is Local, model_key is not-needed
- Readiness file at ~/Library/Application Support/Freefall/readiness.json, checked_at 2026-12-20T15:28:46Z
- Command completed successfully with exit code 0 after ~45s sleep

## Concepts
- macOS permissions
- screen recording
- accessibility
- Freefall app
- process monitoring

## Files
- `~/Library/Application Support/Freefall/readiness.json`
- `/Users/davec/Work/freefall/app/build/Freefall.app/Contents/MacOS/Freefall`

_Importance: 5 · Confidence: 1_
