---
type: CommandRun
title: Freefall process and readiness diagnostic check
description: Verified Freefall app, CLI server on port 8765, run files, and readiness state
resource: agentmemory://observation/obs_mxxbez18_a8e0b026d6eb
tags: ["Freefall macOS app", "freefall.cli serve", "readiness check", "process monitoring", "commandrun"]
timestamp: 2026-12-21T13:33:05.372971+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal command inspected the running Freefall macOS app and its Python CLI server on port 8765, listed run files, and read readiness.json. Both processes are healthy, the port is listening, and all readiness checks pass with no problems reported.

## Facts
- Freefall.app (PID 31767) and freefall.cli serve (PID 31770) started Mon Dec 21 07:27:59 2026
- Python CLI listens on TCP 127.0.0.1:8765 (PID 31770)
- Run file s_ada74707877d4f4a9283eafb87560d7f.jsonl exists in ~/Library/Application Support/Freefall/runs/
- readiness.json reports provider Kilo, accessibility true, microphone allowed, screen_recording true, screen_frames_seen true, model_key saved, no problems, checked_at 2026-12-21T13:30:13Z
- Command exited with code 0 and no error

## Concepts
- Freefall macOS app
- freefall.cli serve
- readiness check
- process monitoring

## Files
- `/Applications/Freefall.app`
- `/Users/davec/Work/freefall/.venv/bin/python`
- `$HOME/Library/Application Support/Freefall/runs/s_ada74707877d4f4a9283eafb87560d7f.jsonl`
- `$HOME/Library/Application Support/Freefall/readiness.json`

_Importance: 4 · Confidence: 1_
