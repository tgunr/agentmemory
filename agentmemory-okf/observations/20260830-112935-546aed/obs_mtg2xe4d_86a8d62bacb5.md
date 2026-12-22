---
type: file_edit
title: Add skip for bare to_name relations in backfill_graph.py
description: Patch applied to handle real relations without paths
resource: agentmemory://observation/obs_mtg2xe4d_86a8d62bacb5
tags: ["graph backfill relation filtering", "basic-memory own relations skip", "file_edit"]
timestamp: 2026-08-30T17:24:33.848497+00:00
source: agentmemory
session_id: 20260830_112935_546aed
importance: 4
confidence: 1
---
# Summary

A patch was applied to backfill_graph.py to add handling for real relations that have only a bare to_name without a path. When tpath is empty, the code now skips adding a link with a comment explaining these are basic-memory's own relations. The edit added 3 lines and passed linting.

## Facts
- Added else branch with comment and pass statement when tpath is empty
- File: /private/tmp/backfill_graph.py
- Change adds 3 lines: else clause, comment about basic-memory's own relations, pass statement
- Patch succeeded, lint status ok

## Concepts
- graph backfill relation filtering
- basic-memory own relations skip

## Files
- `/private/tmp/backfill_graph.py`

_Importance: 4 · Confidence: 1_
