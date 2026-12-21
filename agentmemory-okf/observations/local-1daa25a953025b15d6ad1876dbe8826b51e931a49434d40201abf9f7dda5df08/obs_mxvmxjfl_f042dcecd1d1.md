---
type: FileRead
title: Read OKF nightly log: zero conversion and connection-refused failures
description: Log read at 2026-12-20T09:19:55Z for cron job df2ba22a5941; excerpts from 2026-12-19 runs
resource: agentmemory://observation/obs_mxvmxjfl_f042dcecd1d1
tags: ["OKF pipeline", "cron job monitoring", "idempotent writes", "chunked processing with delays", "HTTP connection refused", "Hermes sessions", "basic-memory notes", "fileread"]
timestamp: 2026-12-20T09:19:55.041872+00:00
source: agentmemory
session_id: local-1daa25a953025b15d6ad1876dbe8826b51e931a49434d40201abf9f7dda5df08
importance: 4
confidence: 1
---
# Summary

A cron-driven OKF pipeline nightly log was inspected and shows mostly successful idempotent writes but zero conversions because the expected ChatGPT source directories are missing, plus export fetches failing with connection refused. The run still exits 0, so silent data loss or stalled bundle generation may need attention.

## Facts
- Log path: /home/davec/data/okf/nightly.log; tool call call_3ebe44c667834a838fce0847 completed in 360ms with status ok.
- Cron runs reported unified_docs about 1469-1473, hermes_sessions about 1468-1472, kilo_tasks 1, and output bundle at /home/davec/data/okf/bundle.
- Source dirs missing: /tmp/chatgpt-export/User Online Activity and /home/davec/data/okf/raw/chatgpt; converted=0 empty=0 errors=0 total=0, and bundle docs written 0 to /home/davec/data/okf/bundle.
- Several hermes__*.md exports failed with HTTP 0 and urlopen error [Errno 111] Connection refused, including hermes__180d00109d43.md and hermes__20260927_083354_93e77f.md.
- Stats: total sessions 10660, distillable 9998; one run wrote 590 and skipped 9408 as idempotent with notes at /home/davec/.startup/basic-memory/summary/agentmemory, and indexing was skipped via HERMES_OKF_NO_INDEX=1; final run wrote 0 and skipped 9998.
- Pipeline emitted repeated chunk of 50 reached with 30s pause messages and the log was truncated; exit=0.

## Concepts
- OKF pipeline
- cron job monitoring
- idempotent writes
- chunked processing with delays
- HTTP connection refused
- Hermes sessions
- basic-memory notes

## Files
- `/home/davec/data/okf/nightly.log`

_Importance: 4 · Confidence: 1_
