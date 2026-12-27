---
type: FileRead
title: Read app.py lines 100-140: feedback restamp and tagger dispatch
description: imgtagplus/app.py in imgtagplus-fork
resource: agentmemory://observation/obs_muqk60pg_69c852897a4e
tags: ["feedback restamp", "user tags sidecar", "override reconciliation", "CLIP tagger", "Florence-2 VLM", "fileread"]
timestamp: 2026-10-02T06:04:33.937854+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 4
confidence: 1
---
# Summary

Inspected mid-section of imgtagplus/app.py covering feedback persistence/restamp logic and the start of tagger dispatch. The code restores user assertions from artifacts, reconciles overrides/deletions, persists sidecar state defensively, and begins defining _tag_with for running CLIP vs Florence-2 taggers with differing arg needs.

## Facts
- Lines show restamping user tags from artifact so human assertions survive lost on-disk records
- user_tags[canonical_axis] set with key, label, confirmed_by="user"; overrides.pop(canonical_axis) supersedes prior deletion
- source=="user_override" branch builds override via make_override(canonical_axis, old, key, reason="") catching TaxonomyError
- If no changes, returns early; otherwise calls write_tag_sidecar with user_tags, user_overrides, file_hash
- write_tag_sidecar failures logged as warning and never break a scan
- _tag_with runs active tagger against image_path; CLIP uses tags/threshold, Florence-2 VLMs ignore them

## Concepts
- feedback restamp
- user tags sidecar
- override reconciliation
- CLIP tagger
- Florence-2 VLM

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 4 · Confidence: 1_
