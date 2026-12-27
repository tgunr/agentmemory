---
type: CommandRun
title: Inspected cron job snapshot fields
description: Checked /Users/davec/.hermes/cron/jobs.json for provider and model metadata
resource: agentmemory://observation/obs_mt5jku9h_49262c794e4d
tags: ["cron job monitoring", "provider_snapshot", "model_snapshot", "JSON inspection", "commandrun"]
timestamp: 2026-08-23T08:25:13.591207+00:00
source: agentmemory
session_id: 20260823_032413_ed8968
importance: 2
confidence: 1
---
# Summary

The terminal command read the cron jobs configuration and printed each job's provider and model snapshots along with its last status. The only non-ok job is the agentmemory mirror, which may be worth investigating depending on the broader monitoring context.

## Facts
- Four cron jobs were present in the jobs JSON snapshot.
- Job 6be6f050b670 is Daily Unfinished-Session Audit with provider_snapshot=None, model_snapshot=None, and last_status=ok.
- Job 9dfd463ca7d0 is agentmemory-okf-mirror with provider_snapshot=nous, model_snapshot=tencent/hy3:free, and last_status=error.
- Job 4b310d35c4fd is hermes-conversations-okf-mirror with provider_snapshot=nous, model_snapshot=tencent/hy3:free, and last_status=ok.
- Job df2ba22a5941 is nightly-okf-index with provider_snapshot=nous, model_snapshot=tencent/hy3:free, and last_status=ok.

## Concepts
- cron job monitoring
- provider_snapshot
- model_snapshot
- JSON inspection

## Files
- `/Users/davec/.hermes/cron/jobs.json`

_Importance: 2 · Confidence: 1_
