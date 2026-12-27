---
type: CommandRun
title: Grep app.py for derived_tags, tags, and write_xmp usage
description: Search in imgtagplus-fork for tag persistence and XMP export call sites
resource: agentmemory://observation/obs_muqkeo6p_c01f27af4657
tags: ["XMP metadata writing", "derived tags vs user tags separation", "sidecar metadata", "Python grep", "commandrun"]
timestamp: 2026-10-02T06:11:17.614817+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 3
confidence: 1
---
# Summary

A grep of imgtagplus/app.py located the code paths where derived tags are read from a sidecar, passed into user_tags handling, and written to XMP. The results clarify the separation between derived and user tags and point to line 352 as the XMP export entry point.

## Facts
- Command ran in /Users/davec/Desktop/DXF/imgtagplus-fork against imgtagplus/app.py, searching for derived_tags, tag_result, tags=, and write_xmp.
- Line 30 imports write_xmp; line 352 calls xmp_path = write_xmp( for XMP writing.
- Lines 51-58 document that derived_tags are stored via a feedback artifact and must never be promoted into user_tags.
- Line 88 reads derived = sidecar.get("derived_tags") or {}; line 128 passes user_tags=user_tags.
- Lines 145-151 reference tags=TAGS and max_tags=args.max_tags in CLI/arg handling.

## Concepts
- XMP metadata writing
- derived tags vs user tags separation
- sidecar metadata
- Python grep

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
