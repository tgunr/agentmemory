---
type: task
title: Verification card t_78016498: independently verify tag CRUD, persistence, precedence, scan feedback
description: Falsify completion claim for commit 44d8d12 on feature/classification in /Users/davec/Desktop/DXF/imgtagplus-fork
resource: agentmemory://observation/obs_muqj89hr_74ee9d579bb6
tags: ["tag CRUD API", "sidecar persistence (imgtagplus.json)", "XMP dc:subject", "four-level tag precedence", "sticky deletions", "scan-time feedback regeneration", "pytest addopts suppression", "HTTP TestClient path bug", "task"]
timestamp: 2026-10-02T05:38:19.019621+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 7
confidence: 1
---
# Summary

A kanban card was fetched instructing an independent verification of a previously claimed-complete tag CRUD implementation in the imgtagplus-fork repo. The agent must run the full pytest suite and adversarially test five criteria (CRUD, persistence, validation, precedence, scan feedback) before issuing pass/fail/partial verdicts. This matters because the original implementation was completed in a recovery pass without independent checking, so the claim is unverified.

## Facts
- Card t_78016498 is a verification card, not an implementation card; implementation for t_5dcb6595 is claimed complete but was never independently verified (done in a recovery pass, not by a dispatched worker).
- Claimed implementation: commit 44d8d12 on branch feature/classification in /Users/davec/Desktop/DXF/imgtagplus-fork, pushed to origin (= tgunr/imgtagplus).
- Test command: cd /Users/davec/Desktop/DXF/imgtagplus-fork; .venv/bin/python -m pytest -o addopts="" -q; claimed result 108 passed, 0 failed.
- pyproject.toml has addopts=" -q" which suppresses the summary line, so default pytest prints no pass/fail count — must use -o addopts="" or read exit code to know pass/fail.
- Criterion 1 CRUD for derived AND user tags via GET /api/tags?path=, PUT /api/tags/user, PUT /api/tags/override, PUT /api/tags/delete, POST /api/tags/reset-deletion; derived tags only writable by writing sidecar directly — must judge whether that is acceptable or a gap.
- Criterion 2: sidecar is <image>.imgtagplus.json next to the image, XMP is separate <stem>.xmp; user edit must not drop derived_tags and unknown sidecar keys must survive read-modify-write rewrite.
- Criterion 3: expect 400 on unknown axis / unknown value key / empty key, 404 on missing image; axis spellings normalise (PROCESS, Process, geometry-kind, geometry kind to canonical).
- Criterion 4: four-level precedence user_confirmed > user_override > user_unvetted > derived; deletions sticky (suppress re-derived tag at rescan); source on each axis distinguishes them; below-threshold derived tags (confidence < 0.25) suppressed; empty classification must be {} not synthetic UNCATEGORIZED.
- Criterion 5: feedback_for_future_scans regenerated in _save_tag_state; app._refresh_scan_feedback() applies it post-XMP-write via apply_feedback_at_scan; verify artifact populated (not {}) after human edit and honoured on rescan. Scope boundary: similar-file hash-prefix influence belongs to t_f8d7ce26 — only same-file rescan path is claimed here.
- Adversarial checks: exercise endpoints over HTTP via TestClient (original bug was ImportError only on HTTP path while unit tests passed); confirm deletion written as bare axis string and as {"axis","key"} record both suppress; confirm sidecar atomic write (temp + os.replace) so crash mid-write cannot truncate; check _get_image_lock serialises concurrent writes to one image; confirm XMP dc:subject never clobbered by tag edit; line endings — repo has no .gitattributes and core.autocrlf=input, check git show 44d8d12 --numstat reports ~555/23 not ~1458 (EOL churn makes diff unreviewable).
- Deliverable: verdict per criterion (pass/fail/partial) with the command run and its output.

## Concepts
- tag CRUD API
- sidecar persistence (imgtagplus.json)
- XMP dc:subject
- four-level tag precedence
- sticky deletions
- scan-time feedback regeneration
- pytest addopts suppression
- HTTP TestClient path bug
- atomic file write (temp + os.replace)
- image lock serialization
- line-ending churn / .gitattributes

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/pyproject.toml`

_Importance: 7 · Confidence: 1_
