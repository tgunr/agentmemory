---
type: CommandRun
title: Searched README for run logging and runs directory references
description: grep in /Users/davec/Work/freefall across README.md and docs/*.md
resource: agentmemory://observation/obs_mxxaxfgx_839948c2fc29
tags: ["JSONL run logging", "freefall replay", "local telemetry", "runs directory", "commandrun"]
timestamp: 2026-12-21T13:19:26.865938+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

A terminal grep was run in the freefall project to find documentation about run logging, the runs directory, and JSONL output. The search confirmed that freefall logs six timing clocks to local JSONL under runs/, exposes them via freefall replay runs/, and explicitly states no telemetry leaves the machine.

## Facts
- Command searched README.md and docs/*.md for log_sessions, runs_dir, run log, runs/, jsonl, --runs-dir
- README.md line 166: six clocks log observation, transport, inference, dispatch, app response and feedback time to local JSONL; freefall replay prints table; freefall bench measures capture and provider latency
- README.md line 208: freefall replay runs/ shows timing table of the last run
- README.md line 527: no telemetry; timing logs stay on machine under runs/; frames go only to chosen model providers
- Exit code 0, no error, duration 697ms

## Concepts
- JSONL run logging
- freefall replay
- local telemetry
- runs directory

## Files
- `/Users/davec/Work/freefall/README.md`

_Importance: 4 · Confidence: 1_
