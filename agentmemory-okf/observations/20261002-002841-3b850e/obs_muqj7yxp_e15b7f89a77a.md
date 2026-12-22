---
type: task
title: Verification of task t_78016498 complete — C1-C4 pass, C5 partial-fail
description: Fresh HTTP-level probes and concurrency stress for commit 44d8d12 on origin/feature/classification
resource: agentmemory://observation/obs_muqj7yxp_e15b7f89a77a
tags: ["HTTP API testing (TestClient)", "_refresh_scan_feedback", "user_confirmed_axes", "derived tags", "precedence chain", "concurrency / file locking", "XMP dc:subject", "atomic write", "task"]
timestamp: 2026-10-02T05:38:05.337997+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 7
confidence: 1
---
# Summary

Independently verified all five criteria for commit 44d8d12 using fresh HTTP-level TestClient probes plus atomicity and concurrency stress testing. C1 through C4 all passed, but C5 revealed a real defect where _refresh_scan_feedback rewrites user-confirmed axes as unvetted, dropping set_at_utc and causing confirmed values to be lost on subsequent rescans. A follow-up card is recommended to fix the feedback rewrite logic.

## Facts
- Task ID: t_78016498, commit 44d8d12 verified on origin/feature/classification
- Baseline suite: 108 passed, 0 failed (pytest -o addopts= -q)
- C1 CRUD: PASS (26/27 probe assertions; 1 probe-own bug, re-verified)
- C2 persistence/atomic-write/XMP: PASS
- C3 validation matrix: PASS (400s on invalid inputs, 404 missing image, case/whitespace normalisation)
- C4 four-level precedence + sticky deletions: PASS
- C5 feedback: PARTIAL-FAIL — real defect in _refresh_scan_feedback at imgtagplus/app.py:70-82
- Bug minimal repro: user confirms process=PROFILE_CUT -> rescan demotes to confirmed_by=unvetted, drops set_at_utc -> next regeneration drops axis from user_confirmed_axes -> rescan resurrects analyzer guess
- Recommendation: _refresh_scan_feedback must not rewrite axes holding confirmed_by=user/override records and must not stamp untouched derived axes into user_tags
- Concurrency: PASS (24 concurrent writers, 0 lost updates, distinct locks per path)
- EOL check: numstat 555/23 as claimed
- 5 probe artifacts attached: probe_c1_crud.py, probe_c2_c3.py, probe_c4_c5.py, probe_c5_deep.py, probe_pollution.py

## Concepts
- HTTP API testing (TestClient)
- _refresh_scan_feedback
- user_confirmed_axes
- derived tags
- precedence chain
- concurrency / file locking
- XMP dc:subject
- atomic write

## Files
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c1_crud.py`
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c2_c3.py`
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c4_c5.py`
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_c5_deep.py`
- `/Users/davec/.hermes/profiles/systems/cache/scratch/verify_t78016498/probe_pollution.py`

_Importance: 7 · Confidence: 1_
