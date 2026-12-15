---
type: file_write
title: Create C5 deep-dive reproduction script
description: Investigating tag clobbering and concurrency issues
resource: agentmemory://observation/obs_muqj6clk_52f05bf190f3
tags: ["tag clobbering", "sidecar metadata", "race conditions", "concurrency serialization", "feedback artifacts", "file_write"]
timestamp: 2026-10-02T05:36:49.732978+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 7
confidence: 1
---
# Summary

Created a specialized reproduction script to debug the C5 issue, specifically focusing on how user tags are protected (or not) during rescan cycles and whether sidecar writes are race-condition prone.

## Facts
- The script `probe_c5_deep.py` attempts to reproduce a confirmed tag clobbering bug.
- It tests if `_refresh_scan_feedback` writes `derived_tags` into the sidecar.
- It investigates if `_get_image_lock` provides adequate serialization for concurrent writers.
- The script uses `imgtagplus` modules: `app`, `metadata`, and `tags`.

## Concepts
- tag clobbering
- sidecar metadata
- race conditions
- concurrency serialization
- feedback artifacts

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c5_deep.py`

_Importance: 7 · Confidence: 1_
