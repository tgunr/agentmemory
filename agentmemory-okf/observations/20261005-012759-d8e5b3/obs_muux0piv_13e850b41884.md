---
type: CommandRun
title: Dry-run archive scan across three models and TUI dup-title clusters
description: hermes sessions archive --dry-run; nothing archived
resource: agentmemory://observation/obs_muux0piv_13e850b41884
tags: ["session archiving", "dry run", "hermes CLI", "commandrun"]
timestamp: 2026-10-05T07:15:25.876932+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 3
confidence: 1
---
# Summary

A dry-run scan identified candidate low-message sessions across three models: 6 total cron/oneshot sessions (2 msgs each) eligible for archiving, while no TUI interactive duplicate-title clusters matched the criteria. No data was changed.

## Facts
- Qwen3.5-0.8B-BF16: 2 cron sessions with 2 messages each would be archived (cron_4b310d35c4fd dates 2026-10-03 and 2026-10-04)
- nousresearch/hermes-3-llama-3.1-405b:free: 2 cron sessions with 2 messages each would be archived (cron_9dfd463ca7d0, cron_df2ba22a5941 on 2026-09-28)
- qwen3:0.6b-128k: 2 oneshot sessions with 2 messages each would be archived (20260930_113326_e1d831, 20260930_134943_3c1cb4)
- Combined interactive dup-title clusters (source tui, max 4 messages): no sessions match
- All runs were dry-run; nothing was actually archived
- Exit code 0, no errors

## Concepts
- session archiving
- dry run
- hermes CLI

_Importance: 3 · Confidence: 1_
