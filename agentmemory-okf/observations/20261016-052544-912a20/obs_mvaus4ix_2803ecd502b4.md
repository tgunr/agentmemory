---
type: CommandRun
title: Kilo app startup performance measurement via terminal
description: Ran measure.py 3 times in /tmp/kilox to time Kilo launch phases
resource: agentmemory://observation/obs_mvaus4ix_2803ecd502b4
tags: ["app startup performance measurement", "macOS app launch timing", "log file parsing", "Kilo app startup", "commandrun"]
timestamp: 2026-10-16T10:57:04.996968+00:00
source: agentmemory
session_id: 20261016_052544_912a20
importance: 5
confidence: 1
---
# Summary

A Python script was written and executed to benchmark Kilo app startup by watching its main log for milestone messages. All three runs consistently showed 2.0s from protocol configuration to feature preparation and 0.0s from features to ready, indicating the feature-to-ready phase is near-instant or logged in the same second.

## Facts
- Created /tmp/kilox/measure.py to launch Kilo via `open -a Kilo` and parse ~/Library/Logs/Kilo/main.log
- Measured intervals: "Configuring protocols" → "Preparing features" → "[ready] Ready" with 300s timeout
- run0: protocols->features=2.0s features->ready=0.0s
- run1: protocols->features=2.0s features->ready=0.0s
- run2: protocols->features=2.0s features->ready=0.0s
- Command exit code 0, no errors; each run quits Kilo via osascript and waits 4s between runs

## Concepts
- app startup performance measurement
- macOS app launch timing
- log file parsing
- Kilo app startup

## Files
- `/tmp/kilox/measure.py`
- `~/Library/Logs/Kilo/main.log`

_Importance: 5 · Confidence: 1_
