---
type: CommandRun
title: Read _refresh_scan_feedback in imgtagplus/app.py
description: Terminal sed printed lines 40-100 of imgtagplus/app.py from imgtagplus-fork
resource: agentmemory://observation/obs_muqkf8ug_f045bba425e7
tags: ["scan-time feedback application", "XMP sidecar metadata", "user tags and overrides", "taxonomy validation", "stale unvetted tag cleanup", "commandrun"]
timestamp: 2026-10-02T06:11:44.388632+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

The terminal output exposed the beginning of a scan-time feedback helper in the imgtagplus fork. It shows that rescans must preserve human confirmations and overrides while avoiding resurrection of deleted axes or stale unvetted machine guesses. This matters for metadata consistency between the XMP sidecar and future analyzer scans.

## Facts
- Command changed to /Users/davec/Desktop/DXF/imgtagplus-fork and printed lines 40-100 of imgtagplus/app.py with CR characters removed.
- The snippet defines _refresh_scan_feedback(image_path: Path) -> None, which reads a tag sidecar via read_tag_sidecar and copies user_tags and user_overrides from the sidecar.
- It purges stale user tags whose record has confirmed_by equal to unvetted, including when no feedback artifact exists; this cleanup is intended to prevent stale machine-generated tags from outranking fresh analyzer output.
- When sidecar feedback_for_future_scans and derived_tags are present, it calls apply_feedback_at_scan(feedback, derived) and validates each resulting axis with validate_axis_key, skipping TaxonomyError.
- For resolved records with source user_confirmed, it re-asserts the axis as a user-confirmed tag with confirmed_by user; user_override records are intended to be re-asserted as override records.
- Pure derived axes are skipped and user_unvetted records are dropped; failures in this helper are non-fatal so the scan can continue and the XMP sidecar remains the primary artifact.

## Concepts
- scan-time feedback application
- XMP sidecar metadata
- user tags and overrides
- taxonomy validation
- stale unvetted tag cleanup

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
