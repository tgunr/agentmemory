---
type: discovery
title: Code Inspection: Tagging and Feedback Logic
description: Examining imgtagplus/app.py and imgtagplus/tags.py
resource: agentmemory://observation/obs_muqjimkf_289a66b4b23f
tags: ["feedback loop", "sidecar files", "tag reconciliation", "user confirmation", "unvetted tags", "discovery"]
timestamp: 2026-10-02T05:46:22.525459+00:00
source: agentmemory
session_id: 20261002_003846_0e64e1
importance: 6
confidence: 1
---
# Summary

The user inspected the core tagging logic and feedback loop. This revealed how the system reconciles automated AI tagger guesses with human-provided corrections and deletions during the scanning process.

## Facts
- _refresh_scan_feedback in app.py handles persisting human feedback from XMP sidecars to ensure scans don't overwrite user deletions or overrides.
- make_user_tag in tags.py creates validated user-tag records with 'confirmed_by' and 'set_at_utc', explicitly excluding 'confidence'.
- build_feedback_artifact in tags.py constructs the 'feedback_for_future_scans' artifact containing user deletions and overrides.
- The system uses a distinction between 'unvetted' derived tags and 'user' confirmed tags.

## Concepts
- feedback loop
- sidecar files
- tag reconciliation
- user confirmation
- unvetted tags

## Files
- `imgtagplus/app.py`
- `imgtagplus/tags.py`

_Importance: 6 · Confidence: 1_
