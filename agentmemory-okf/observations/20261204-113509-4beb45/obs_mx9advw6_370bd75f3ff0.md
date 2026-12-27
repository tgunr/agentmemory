---
type: CommandRun
title: Inlay investigation synthetic tests executed successfully
description: Ran synthetic_tests.py to validate inlay detection behaviors
resource: agentmemory://observation/obs_mx9advw6_370bd75f3ff0
tags: ["inlay detection", "synthetic tests", "region analysis", "fallback handling", "gap loses inlay", "commandrun"]
timestamp: 2026-12-04T17:57:46.806590+00:00
source: agentmemory
session_id: 20261204_113509_4beb45
importance: 5
confidence: 1
---
# Summary

Ran the inlay investigation synthetic test suite; all expected pass/fallback cases behaved as documented, including nested parity, large inlay acceptance, split-background fallback, and nonmonochrome fallback. The run also confirmed a known limitation where a gap silently loses an inlay.

## Facts
- Command: python /Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py
- Exit code: 0, status ok, duration 1244 ms
- nesting: ok, 2 regions, depths {1:1, 3:2, 5:1}, selected_pct 28.948
- large_inlay: ok, 1 region, selected_pct 68.631
- split_background: fallback, reason "ambiguous multi-part or edge-touching outer region", dominant_share 0.501
- none_broken_inlay: ok, 1 region, selected_pct 4.145
- colored_input: fallback, reason "nonmonochrome"
- CONFIRMED LIMITATION: a gap silently loses an inlay

## Concepts
- inlay detection
- synthetic tests
- region analysis
- fallback handling
- gap loses inlay

## Files
- `/Users/davec/.hermes/cache/scratch/inlay_investigation/synthetic_tests.py`

_Importance: 5 · Confidence: 1_
