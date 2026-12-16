---
type: file_write
title: Create probe script for provenance pollution verification
description: Testing metadata integrity during tag refresh
resource: agentmemory://observation/obs_muqj7blo_0528cdd8c5df
tags: ["provenance pollution", "metadata integrity", "tagging schema", "derived vs user tags", "file_write"]
timestamp: 2026-10-02T05:37:35.098199+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 6
confidence: 1
---
# Summary

A diagnostic probe script was written to verify the integrity of the tagging system. It specifically tests for 'provenance pollution' where derived machine tags might overwrite or mix with human-confirmed user tags during a scan refresh.

## Facts
- Script `probe_pollution.py` checks if `_refresh_scan_feedback` incorrectly stamps derived axes into `user_tags`.
- Verifies if `set_at_utc` is preserved on user tags during demotion.
- Validates that machine-derived outputs remain distinguishable from human inputs in the effective metadata contract.

## Concepts
- provenance pollution
- metadata integrity
- tagging schema
- derived vs user tags

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_pollution.py`

_Importance: 6 · Confidence: 1_
