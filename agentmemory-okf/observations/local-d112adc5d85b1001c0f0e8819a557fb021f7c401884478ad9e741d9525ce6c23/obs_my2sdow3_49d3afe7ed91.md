---
type: file_edit
title: Add bounded indexer wait to nightly_okf_index.sh
description: Cron task patch preventing AM worker heap overload during basic-memory distillation
resource: agentmemory://observation/obs_my2sdow3_49d3afe7ed91
tags: ["shell script patch", "bounded wait / process polling", "AM worker heap limit", "nightly indexer cron job", "file_edit"]
timestamp: 2026-12-25T09:26:49.923419+00:00
source: agentmemory
session_id: local-d112adc5d85b1001c0f0e8819a557fb021f7c401884478ad9e741d9525ce6c23
importance: 5
confidence: 1
---
# Summary

A bounded wait block was inserted into the nightly OKF index shell script. It polls for the detached okf_to_agentmemory.py indexer process for up to 40 minutes (160 iterations of 15 seconds) before invoking am_to_basic_memory.py to distill AM session summaries into basic-memory notes. This prevents concurrent indexer write traffic from exhausting the AM node worker's ~4GB heap and triggering HTTP 500 invocation_stopped errors.

## Facts
- Tool: patch applied to /home/davec/.hermes/scripts/nightly_okf_index.sh
- Added a pgrep-based wait loop (up to 160 × 15s) that waits for the detached okf_to_agentmemory.py indexer to exit before running am_to_basic_memory.py
- Reason: concurrent write traffic + paged sessions GET can push the AM node worker over its ~4GB heap limit, causing HTTP 500 invocation_stopped errors
- Patch succeeded; lint skipped (no linter for .sh files)
- Task ID: cron:df2ba22a5941:8175fa38d44e4fd293a6e6778f647e64; tool call ID: call_4e7a307e8646b9f56086eb88

## Concepts
- shell script patch
- bounded wait / process polling
- AM worker heap limit
- nightly indexer cron job

## Files
- `/home/davec/.hermes/scripts/nightly_okf_index.sh`

_Importance: 5 · Confidence: 1_
