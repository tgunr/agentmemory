---
type: task
title: Fixed scan-time stamping bug in _refresh_scan_feedback
description: imgtagplus/app.py — rescan no longer restamps resolved axes as confirmed_by:unvetted
resource: agentmemory://observation/obs_muqk10v4_fb6f7400ab89
tags: ["scan-time stamping / feedback refresh", "user_confirmed / user_override / derived tag provenance", "regression testing", "task"]
timestamp: 2026-10-02T06:00:40.861606+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 6
confidence: 1
---
# Summary

Fixed a bug where _refresh_scan_feedback restamped every resolved axis as confirmed_by:unvetted during rescan. Human records are now re-asserted from true provenance (user_confirmed → confirmed_by:user, user_override → override record), pure derived axes are never promoted into user_tags, and stale unvetted leftovers from the pre-fix stamper are purged. Added 5 regression tests; all 113 tests pass.

## Facts
- Fix location: imgtagplus/app.py:_refresh_scan_feedback (~lines 66-131)
- user_confirmed axes are restamped as confirmed_by:user from the artifact
- user_override axes are re-asserted via make_override
- derived/user_unvetted axes are skipped entirely; derived output served from derived_tags
- Unconditional purge of stale confirmed_by:unvetted user-tag leftovers runs even without feedback artifact
- Sidecar write short-circuits when nothing changed
- 5 regression tests added: test_rescan_preserves_user_confirmed_axis, test_rescan_does_not_stamp_derived_axes_into_user_tags, test_rescan_restamps_override_from_artifact, test_rescan_drops_stale_unvetted_tag, test_rescan_confirmed_axis_supersedes_stale_override
- Full test suite: 113 passed
- Changed files: imgtagplus/app.py, tests/test_tag_crud.py

## Concepts
- scan-time stamping / feedback refresh
- user_confirmed / user_override / derived tag provenance
- regression testing

## Files
- `imgtagplus/app.py`
- `tests/test_tag_crud.py`

_Importance: 6 · Confidence: 1_
