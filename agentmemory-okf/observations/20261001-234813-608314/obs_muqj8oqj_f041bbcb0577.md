---
type: file_write
title: Repro script for _refresh_scan_feedback provenance bug
description: Created /tmp/repro_provenance.py to test user-confirmed tag preservation during rescan
resource: agentmemory://observation/obs_muqj8oqj_f041bbcb0577
tags: ["_refresh_scan_feedback", "sidecar tag provenance", "user-confirmed axes", "imgtagplus metadata", "file_write"]
timestamp: 2026-10-02T05:38:38.776814+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

A reproduction script was written to independently verify the reported _refresh_scan_feedback provenance bug. The script sets up a sidecar with analyzer-derived axes and a user-confirmed override on the process axis, runs the refresh function, and checks whether user confirmation metadata (confirmed_by, set_at_utc) survives rescan and whether untouched derived axes incorrectly leak into user_tags.

## Facts
- Wrote 1764 bytes to /tmp/repro_provenance.py (resolved: /private/tmp/repro_provenance.py)
- Script imports _refresh_scan_feedback from imgtagplus.app and read/write_tag_sidecar from imgtagplus.metadata
- Test creates synthetic JPEG, writes derived tags (process=ENGRAVE, geometry_kind=TEXT_BLOCK), then user-confirms process=PROFILE_CUT via sidecar
- Script asserts confirmed_by=="user", set_at_utc presence, no leakage of untouched geometry_kind into user_tags, and prints effective process tag after rescan
- Write operation verified: bytes_written=1764, dirs_created=true, lint status ok

## Concepts
- _refresh_scan_feedback
- sidecar tag provenance
- user-confirmed axes
- imgtagplus metadata

## Files
- `/private/tmp/repro_provenance.py`

_Importance: 5 · Confidence: 1_
