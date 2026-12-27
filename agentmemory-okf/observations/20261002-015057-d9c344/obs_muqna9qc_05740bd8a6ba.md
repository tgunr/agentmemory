---
type: CommandRun
title: Inspected tag persistence and feedback artifact code
description: imgtagplus-fork: app.py lines 96-133 and tags.py TAGS vocab + build_feedback_artifact
resource: agentmemory://observation/obs_muqna9qc_05740bd8a6ba
tags: ["tag persistence", "feedback artifact", "sidecar files", "user overrides", "taxidermy", "commandrun"]
timestamp: 2026-10-02T07:31:51.106385+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read the sidecar persistence logic in app.py and the TAGS vocabulary plus build_feedback_artifact in tags.py to understand how human tag confirmations, deletions, and overrides are captured and persisted for future scans.

## Facts
- app.py persists user_tags and user_overrides via write_tag_sidecar, keyed by file_hash
- user_confirmed records are restamped so human assertions survive even if on-disk record is lost; they supersede deletions of the same axis
- user_override records build overrides via make_override(canonical_axis, old, new, reason="")
- TAGS in tags.py is a list[str] of object vocabulary including people, animals, vehicles, buildings, plants, terrain, roads
- build_feedback_artifact builds feedback_for_future_scans with user_confirmed_axes, user_deleted_axes, user_overrides; empty artifact is {} when no human input

## Concepts
- tag persistence
- feedback artifact
- sidecar files
- user overrides
- taxidermy

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
