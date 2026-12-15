---
type: task
title: Fix _refresh_scan_feedback demoting user-confirmed tags
description: Bug report for imgtagplus/app.py regarding tag persistence and provenance
resource: agentmemory://observation/obs_muqj92e3_454cbef76656
tags: ["tag provenance", "data pollution", "feedback loop", "classification taxonomy", "regression testing", "task"]
timestamp: 2026-10-02T05:38:56.470058+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 8
confidence: 1
---
# Summary

A bug in the scan feedback refresh logic is causing user-confirmed tags to revert to unvetted status upon rescanning, eventually losing the user's confirmation entirely. This also causes data pollution by injecting machine-derived guesses into the user-controlled tag store.

## Facts
- The `_refresh_scan_feedback` function (imgtagplus/app.py:70-82) incorrectly overwrites confirmed user tags with `confirmed_by: "unvetted"` during rescans.
- Confirmed provenance and `set_at_utc` timestamps are lost, violating CATEGORY_TAXONOMY.md.
- Undertouched derived tags are being incorrectly stamped into `user_tags`, polluting human-input data.
- The fix requires ensuring `confirmed_by: "user"` and `user_overrides` remain untouched during the refresh loop.

## Concepts
- tag provenance
- data pollution
- feedback loop
- classification taxonomy
- regression testing

## Files
- `imgtagplus/app.py`
- `CATEGORY_TAXONOMY.md`
- `probe_c4_c5.py`
- `probe_pollution.py`

_Importance: 8 · Confidence: 1_
