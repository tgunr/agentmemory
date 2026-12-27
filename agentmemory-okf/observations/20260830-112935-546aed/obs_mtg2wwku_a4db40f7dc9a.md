---
type: file_edit
title: Make backfill_graph.py idempotent by stripping prior sentinel blocks
description: /tmp/backfill_graph.py patch
resource: agentmemory://observation/obs_mtg2wwku_a4db40f7dc9a
tags: ["idempotent re-apply", "sentinel block stripping", "graph backfill", "file_edit"]
timestamp: 2026-08-30T17:24:11.115059+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 5
confidence: 1
---
# Summary

The edit makes the backfill script safe to re-run: instead of skipping files that already contain a sentinel block, it strips the old block first, then re-applies the current plan. This prevents stale/duplicate linked-note sections and supports idempotent re-application.

## Facts
- Previously skipped any file where START sentinel was already present (`if START in txt or not plan[nid]: continue`)
- Now checks `if not plan[nid]` first and continues if no links planned
- If START present, partitions txt on START and END, removes the block between them, reconstructs clean text
- After stripping, if plan[nid] is still empty, writes cleaned file and continues
- Otherwise proceeds to append new "Linked Notes" sentinel block

## Concepts
- idempotent re-apply
- sentinel block stripping
- graph backfill

## Files
- `/tmp/backfill_graph.py`

_Importance: 5 · Confidence: 1_
