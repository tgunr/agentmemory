---
type: discovery
title: KiloUsageBar usage meter infrastructure discovered
description: Investigation of ~/.hermes/scripts/ for KiloUsageBar-related files and cron jobs
resource: agentmemory://observation/obs_muny9ydw_45fef6dd6949
tags: ["cron job", "usage meter", "Swift", "Python script", "Hermes scripts", "kilo-agentmemory-integration", "discovery"]
timestamp: 2026-09-30T10:16:13.650815+00:00
source: agentmemory
session_id: 20260930_051512_f7ea36
importance: 5
confidence: 1
---
# Summary

An investigation of ~/.hermes/scripts/ revealed the KiloUsageBar usage meter infrastructure: a Swift source project (KiloUsageBar.src/main.swift) with a compiled executable, a Python cron script (kilo_usage.py) running every 5 minutes via Hermes cron, and status cache files. The cron job last executed successfully and no process is currently active. This establishes how Kilo usage metering is scheduled and executed in the environment.

## Facts
- Directory ~/.hermes/scripts/ contains kilo_usage.py (12600 bytes), kilo_usage_status.json, kilo_usage_status.txt, and compiled KiloUsageBar executable (88480 bytes, Sep 12)
- KiloUsageBar.src/ contains main.swift (4671 bytes)
- Cron job "Kilo usage meter" runs kilo_usage.py every 5 minutes indefinitely, mode no-agent, last run 2026-09-30T05:11:49.753602-05:00 (ok)
- Skill "kilo-agentmemory-integration" last ran 2026-09-30T03:18:41.212764-05:00 (ok)
- No KiloUsageBar processes currently running; no *.app files; mdfind returned no results
- Owner: user davec, group staff

## Concepts
- cron job
- usage meter
- Swift
- Python script
- Hermes scripts
- kilo-agentmemory-integration

## Files
- `~/.hermes/scripts/kilo_usage.py`
- `~/.hermes/scripts/KiloUsageBar`
- `~/.hermes/scripts/KiloUsageBar.src/main.swift`
- `~/.hermes/scripts/kilo_usage_status.json`
- `~/.hermes/scripts/kilo_usage_status.txt`

_Importance: 5 · Confidence: 1_
