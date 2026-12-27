---
type: FileRead
title: Inspect _refresh_scan_feedback and _tag_with in app.py
description: grep output from imgtagplus/app.py
resource: agentmemory://observation/obs_muqna7md_340a9800ad20
tags: ["feedback artifact", "scan-time re-evaluation", "user_tags vs derived_tags", "CLIP vs Florence-2 tagging", "fileread"]
timestamp: 2026-10-02T07:31:48.370653+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

Read the definitions of _refresh_scan_feedback and _tag_with in imgtagplus/app.py. The feedback function re-applies persisted human decisions (confirmations and overrides) at scan time while purging stale unvetted tags, and never aborts a scan on failure. The tagger helper dispatches arguments differently for CLIP (tags/threshold) versus Florence-2 VLMs (max_tags only).

## Facts
- _refresh_scan_feedback(image_path) honors persisted human feedback at scan time
- A rescan must not resurrect deleted axes or clobber confirmed/overridden axes
- Re-evaluates stored derived_tags through the feedback artifact
- user_confirmed feedback is re-asserted as confirmed_by "user" user tag
- user_override feedback is re-asserted as a user override record
- Pure derived axes are skipped — machine guesses stay in derived_tags
- user_unvetted records are dropped; stale unvetted user-tags (confirmed_by "unvetted") purged
- Failures never abort a scan because XMP sidecar is the primary artifact
- _tag_with(tagger, image_path, args) runs the active tagger with run settings
- CLIP taggers take tags/threshold/max_tags; Florence-2 VLMs take only max_tags

## Concepts
- feedback artifact
- scan-time re-evaluation
- user_tags vs derived_tags
- CLIP vs Florence-2 tagging

## Files
- `imgtagplus/app.py`

_Importance: 5 · Confidence: 1_
