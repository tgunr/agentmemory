---
type: Search
title: Found tag-related function definitions across project
description: search_files for make_derived_tag, write_tag_sidecar, build_feedback_artifact, _tag_with in imgtagplus
resource: agentmemory://observation/obs_muqnzpie_fbd30b46e33b
tags: ["tag pipeline functions", "derived tag metadata", "sidecar file writing", "Python function definitions", "search"]
timestamp: 2026-10-02T07:51:37.956342+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

A code search located key tag-pipeline functions across app.py, metadata.py, and tags.py in the imgtagplus fork. The search returned 68 matches but was truncated, revealing _tag_with, write_tag_sidecar, and make_derived_tag definitions while build_feedback_artifact was not visible in the returned subset.

## Facts
- Pattern matched 68 total results (lower bound, truncated)
- _tag_with defined in app.py line 136, runs active tagger against image with run settings
- write_tag_sidecar defined in metadata.py line 257, persists tags/sidecar with derived_tags, user_tags, feedback params
- make_derived_tag defined in tags.py line 311, builds validated derived-tag record with confidence, no confirmed_by
- build_feedback_artifact did not appear in visible results
- Results truncated; hint suggests using offset=50 or narrower pattern

## Concepts
- tag pipeline functions
- derived tag metadata
- sidecar file writing
- Python function definitions

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
