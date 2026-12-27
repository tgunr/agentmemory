---
type: CommandRun
title: Read _refresh_scan_feedback in imgtagplus/app.py
description: Inspected lines 40-110 of imgtagplus/app.py in the imgtagplus-fork repo
resource: agentmemory://observation/obs_muqkso7q_17cf40f92845
tags: ["image tagging", "XMP sidecar", "tag taxonomy validation", "Python", "feedback artifact", "commandrun"]
timestamp: 2026-10-02T06:22:10.833875+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 2
confidence: 1
---
# Summary

Dave inspected the scan-time feedback refresh logic in the imgtagplus fork to understand how persisted human input survives rescans. The function purges stale unvetted tags and reapplies confirmed/override records from the sidecar while leaving pure derived axes alone. This is relevant to the bug-fix history around tag confirmation and override handling.

## Facts
- Function _refresh_scan_feedback(image_path: Path) re-evaluates stored derived_tags via the feedback artifact at scan time so rescans do not resurrect human-deleted axes or clobber confirmed/overridden axes with fresh analyzer guesses.
- Stale user tags with confirmed_by == "unvetted" are purged even without a feedback artifact, because an older buggy stamper was the only writer of unvetted tags and they would outrank fresh analyzer output forever.
- Uses read_tag_sidecar, apply_feedback_at_scan, and validate_axis_key; axes raising TaxonomyError are skipped.
- user_confirmed records are re-asserted as user tags with confirmed_by "user" and override records for that axis are removed; user_override records are re-asserted; user_unvetted records are dropped.
- Failures never abort a scan since the XMP sidecar is already written and is the primary artifact.

## Concepts
- image tagging
- XMP sidecar
- tag taxonomy validation
- Python
- feedback artifact

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
