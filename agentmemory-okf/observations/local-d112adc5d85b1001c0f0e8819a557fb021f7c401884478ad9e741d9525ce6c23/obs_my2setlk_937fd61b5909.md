---
type: CommandRun
title: Nightly OKF cron log inspection (lines 400-428)
description: Log shows HTTP 500, missing ChatGPT export, zero bundle docs, idempotent skip of 10838 sessions
resource: agentmemory://observation/obs_my2setlk_937fd61b5909
tags: ["nightly cron job", "OKF knowledge bundle", "idempotent distillation", "HTTP 500 upstream error", "commandrun"]
timestamp: 2026-12-25T09:27:42.680527+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 4
confidence: 1
---
# Summary

The nightly OKF job completed with exit 0 but produced no new output: ChatGPT export directories were missing, bundle wrote 0 docs, indexer skipped 1502 of 1503 (only 1 indexed), and all 10838 distillable sessions were skipped as idempotent. An HTTP 500 error from urllib occurred during the run, likely from an external fetch. No data loss indicated; everything already up to date.

## Facts
- nightly.log has 428 lines; inspected tail from line 400
- Python urllib HTTPError 500 Internal Server Error occurred during run
- Unified docs count: 1503 (hermes_sessions 1502, kilo_tasks 1); bundle output /home/davec/data/okf/bundle
- ChatGPT export source dirs not found: /tmp/chatgpt-export/User Online Activity and /home/davec/data/okf/raw/chatgpt; converted 0
- Abacus incoming path /home/davec/data/okf/incoming/abacus; bundle docs written 0
- Indexer detached pid 3660041: indexed 1, skipped 1502, failed 0, total 1503
- Distillation: 11049 total sessions (23 pages), 10838 distillable; written 0, skipped (idempotent) 10838, no-content 0
- Notes dir: /home/davec/.startup/basic-memory/summary/agentmemory; final exit=0

## Concepts
- nightly cron job
- OKF knowledge bundle
- idempotent distillation
- HTTP 500 upstream error

## Files
- `/home/davec/data/okf/nightly.log`
- `/home/davec/data/okf/bundle`
- `/home/davec/.startup/basic-memory/summary/agentmemory`

_Importance: 4 · Confidence: 1_
