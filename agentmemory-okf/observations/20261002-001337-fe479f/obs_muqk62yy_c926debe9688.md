---
type: FileRead
title: Read _refresh_scan_feedback function in app.py
description: Inspecting scan-time feedback honoring logic in imgtagplus/app.py
resource: agentmemory://observation/obs_muqk62yy_c926debe9688
tags: ["scan feedback honoring", "derived tags", "XMP sidecar", "user tags", "user overrides", "fileread"]
timestamp: 2026-10-02T06:04:36.872085+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 5
confidence: 1
---
# Summary

Inspected the _refresh_scan_feedback function to understand how persisted human feedback is honored during rescans. The function re-evaluates stored derived_tags through the feedback artifact, persisting only axes asserted as human input (user_confirmed, user_override) while skipping machine guesses and purging stale user_unvetted leftovers.

## Facts
- Function _refresh_scan_feedback(image_path) defined in imgtagplus/app.py at line 46
- Honors persisted human feedback at scan time by re-evaluating derived_tags through feedback artifact
- user_confirmed axes re-asserted as confirmed_by "user" user tag
- user_override axes re-asserted as user override record
- Pure derived axes skipped; never promoted into user_tags
- user_unvetted records dropped as stale leftovers from earlier bug
- Failures never abort scan since XMP sidecar is primary artifact
- Reads sidecar via read_tag_sidecar, extracts user_tags and user_overrides

## Concepts
- scan feedback honoring
- derived tags
- XMP sidecar
- user tags
- user overrides

## Files
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
