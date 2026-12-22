---
type: Search
title: Search found feedback and derived tag logic in imgtagplus source
description: Searched for derived_tags, apply_feedback_at_scan, feedback_for_future_scans patterns in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus
resource: agentmemory://observation/obs_muqnfeda_054263df42be
tags: ["feedback loop", "derived tags", "sidecar JSON schema", "image tagging", "user override", "rescan logic", "search"]
timestamp: 2026-10-02T07:35:50.396183+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 5
confidence: 1
---
# Summary

A code search across the imgtagplus fork located the feedback-loop logic governing how analyzer-derived tags interact with human overrides during image rescans. The results surfaced app.py's rescan safeguards (never promoting machine guesses to user tags, dropping stale unvetted records) and metadata.py's sidecar JSON schema storing derived_tags alongside user edits and feedback artifacts. The result set was truncated at 168 matches, indicating the pattern is widely used throughout the codebase.

## Facts
- Pattern searched: derived_tags|apply_feedback_at_scan|feedback_for_future_scans|similar_file_hash_pattern|make_derived_tag
- Total matches: 168 (truncated, lower bound; hint suggests offset=50 or narrower pattern)
- app.py imports apply_feedback_at_scan from imgtagplus.tags and uses it during rescan to resolve feedback_for_future_scans against derived_tags
- app.py rescan rules: user_confirmed → confirmed_by: "user" user tag; user_override → user override record; pure derived axes skipped (never promoted to user_tags); user_unvetted records dropped
- metadata.py defines sidecar JSON schema fields: schema_version, file_hash, filename, derived_tags, user_tags, user_deletions, user_overrides, feedback_for_future_scans
- Sidecar (.imgtagplus.json) is separate from XMP so DAM software never sees internal bookkeeping

## Concepts
- feedback loop
- derived tags
- sidecar JSON schema
- image tagging
- user override
- rescan logic

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`

_Importance: 5 · Confidence: 1_
