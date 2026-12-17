---
type: Observation
title: Independent verification of commit 44d8d12
description: Verification report for Kanban task regarding tag management and persistence
resource: agentmemory://observation/obs_muqj7uoe_7db45cb43c02
tags: ["tag precedence", "sidecar persistence", "XMP metadata", "atomic file writes", "axis normalization", "rescan feedback loop", "observation"]
timestamp: 2026-10-02T05:37:59.820245+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 8
confidence: 1
---
# Summary

The user performed an independent audit of the changes in commit 44d8d12 using HTTP-level probes. While most criteria for tag management, persistence, and validation were met, a critical defect was identified where the rescan feedback mechanism incorrectly demotes confirmed user tags.

## Facts
- Commit 44d8d12 verified: 108 tests passed, 555/23 numstat, no EOL churn.
- Criterion 1 (CRUD) passed: Derived tags are shadowed/suppressed by user edits rather than rewritten.
- Criterion 2 (Persistence) passed: Custom plugin keys and XMP dc:subject survive tag edits; atomicity confirmed via crash simulation.
- Criterion 3 (Validation) passed: Correct 400/404 handling; axis normalization works via non-alphanumeric splitting.
- Criterion 4 (Precedence) passed: Precedence chain (derived < unvetted < override < confirmed) is correct.
- Criterion 5 (Rescan feedback) failed: A defect in imgtagplus/app.py (lines 70-82) causes _refresh_scan_feedback to demote confirmed user tags during rescans.

## Concepts
- tag precedence
- sidecar persistence
- XMP metadata
- atomic file writes
- axis normalization
- rescan feedback loop

## Files
- `imgtagplus/app.py`

_Importance: 8 · Confidence: 1_
