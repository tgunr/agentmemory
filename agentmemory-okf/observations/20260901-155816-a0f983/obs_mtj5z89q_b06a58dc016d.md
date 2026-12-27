---
type: FileRead
title: Read nightly consolidation log for consolidated-okf
description: ~/data/consolidated-okf/nightly.log
resource: agentmemory://observation/obs_mtj5z89q_b06a58dc016d
tags: ["nightly consolidation", "unified docs indexing", "hermes sessions", "kilo tasks", "fileread"]
timestamp: 2026-09-01T21:13:16.955094+00:00
source: agentmemory
session_id: 20260901_155816_a0f983
importance: 3
confidence: 1
---
# Summary

The nightly consolidation log shows two recent runs (2026-08-24 and 2026-08-30) combining unified docs, hermes sessions, and kilo tasks into a bundle. The 08-30 run grew to 1052 unified docs and 784 hermes sessions while kilo_tasks stayed at 268. Indexing typically skips most docs (only ~6-7% indexed) with zero failures.

## Facts
- Log contains 10 "===" separator entries
- 2026-08-24 run: 915 unified_docs, 647 hermes_sessions, 268 kilo_tasks; indexed 62, skipped 853, failed 0, total 915
- 2026-08-30 run: 1052 unified_docs, 784 hermes_sessions, 268 kilo_tasks
- Bundle output path: /Users/davec/data/consolidated-okf/bundle
- Latest observed run dated 2026-08-30; current date 2026-09-01

## Concepts
- nightly consolidation
- unified docs indexing
- hermes sessions
- kilo tasks

## Files
- `~/data/consolidated-okf/nightly.log`

_Importance: 3 · Confidence: 1_
