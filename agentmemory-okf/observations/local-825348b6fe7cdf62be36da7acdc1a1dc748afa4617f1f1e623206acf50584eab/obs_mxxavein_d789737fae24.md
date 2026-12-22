---
type: FileRead
title: Read telemetry.py implementation (first 120 lines)
description: sed -n '1,120p' src/freefall/telemetry.py in /Users/davec/Work/freefall
resource: agentmemory://observation/obs_mxxavein_d789737fae24
tags: ["telemetry", "JSONL logging", "local-only logging", "file permissions 0o700 0o600", "iter_run", "RunRecordError", "fileread"]
timestamp: 2026-12-21T13:17:52.319371+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 5
confidence: 1
---
# Summary

Read the first 120 lines of src/freefall/telemetry.py to inspect the telemetry module. It implements a local-only JSONL event logger with owner-only directory and file permissions, session-scoped log files, and an iter_run function that safely handles BOM, encoding errors, and possibly interrupted final writes. This matters because typed text is persisted, making the runs/ directory private data that must not be leaked.

## Facts
- Telemetry class writes local-only JSONL logs; one file per session under runs/
- Each JSON line has t (session seconds), type, and fields; typed text is stored so runs/ is private
- Runs dir created with mode 0o700; log files opened with mode 0o600 (owner-only)
- iter_run reads events in order, strips leading BOM_UTF8 on line 1, handles invalid UTF-8 and interrupted final writes
- RunRecordError(ValueError) raised for unreadable records, carries line number and unterminated flag
- Telemetry.event writes round(clock.now(), 4) as t and flushes after each record

## Concepts
- telemetry
- JSONL logging
- local-only logging
- file permissions 0o700 0o600
- iter_run
- RunRecordError

## Files
- `src/freefall/telemetry.py`

_Importance: 5 · Confidence: 1_
