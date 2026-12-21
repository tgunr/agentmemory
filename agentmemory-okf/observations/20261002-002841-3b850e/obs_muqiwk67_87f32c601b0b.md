---
type: CommandRun
title: Fix tag CRUD and feedback persistence defects
description: Commit 44d8d12 repaired unreachable tag endpoints and added tests
resource: agentmemory://observation/obs_muqiwk67_87f32c601b0b
tags: ["tag CRUD", "feedback persistence", "sidecar merge", "XMP scanning", "RLock", "test suite", "commandrun"]
timestamp: 2026-10-02T05:29:12.989574+00:00
source: agentmemory
session_id: 20261002_002841_3b850e
importance: 8
confidence: 1
---
# Summary

A terminal git show exposed commit 44d8d12, which fixes multiple defects in tag CRUD and feedback persistence. The commit repairs an unreachable tag API, sidecar merge behavior, deletion suppression, feedback generation, and scan feedback application, and it adds the previously missing test suite.

## Facts
- Commit 44d8d125aca7f37e4a0053eb6fbe7e6439eb3a08 by Hermes dated Fri Oct 2 00:04:03 2026 -0500 has message fix(tags): repair tag CRUD + feedback persistence and add its test suite.
- The tag-CRUD API was unreachable because every endpoint returned 500 before any test exercised it, so the previous suite stayed green at 72.
- server.py imported nonexistent metadata._get_image_lock; a per-image RLock keyed on the resolved path was added.
- merge_tags(written) received the Path from write_tag_sidecar, and merge_tags(sidecar) passed the whole sidecar as positional kwargs; both now use a new merge_sidecar() adapter, and the save path re-reads the sidecar under the same lock.
- merge_tags(sidecar)["axes"] indexed a flat result, so overrides and deletions saw no current value; the adapter fix addresses this.
- Deletions were stored as dicts but merged as strings, so deletion never suppressed a re-derived tag; _deletion_axis() now accepts both shapes and canonicalizes to the lowercase axis name.
- build_feedback_artifact was called positionally despite being keyword-only, and its artifact was appended into user_deletions; delete now writes a proper make_deletion() record.
- feedback_for_future_scans was never generated and was always {}; _save_tag_state now regenerates it from human edits.
- apply_feedback_at_scan was dead code; app._refresh_scan_feedback() now honors it after each file's XMP write so a rescan cannot resurrect a deleted axis or clobber a confirmed one.

## Concepts
- tag CRUD
- feedback persistence
- sidecar merge
- XMP scanning
- RLock
- test suite

## Files
- `server.py`

_Importance: 8 · Confidence: 1_
