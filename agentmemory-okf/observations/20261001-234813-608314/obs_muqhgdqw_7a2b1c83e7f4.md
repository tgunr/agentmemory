---
type: Search
title: Found tag taxonomy symbols across 3 files
description: Searched imgtagplus package for merge_tags, TaxonomyError, read_tag_sidecar, AXES, feedback_for_future_scans
resource: agentmemory://observation/obs_muqhgdqw_7a2b1c83e7f4
tags: ["tag taxonomy", "TaxonomyError", "merge_tags", "read_tag_sidecar", "feedback_for_future_scans", "AXES", "search"]
timestamp: 2026-10-02T04:48:38.550467+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 4
confidence: 1
---
# Summary

A code search across the imgtagplus package located 44 matches for tag taxonomy symbols (merge_tags, TaxonomyError, read_tag_sidecar, AXES, feedback_for_future_scans) spread across metadata.py, server.py, and tags.py. The results show TaxonomyError is a ValueError subclass in tags.py, merge_tags is defined in tags.py, read_tag_sidecar lives in metadata.py, and server.py wires these together for HTTP endpoints including axis lookup and error handling.

## Facts
- 44 total matches found across metadata.py, server.py, and tags.py
- TaxonomyError class defined at tags.py line 256 as a subclass of ValueError
- AXES tuple defined at tags.py lines 186 and 214
- merge_tags function defined at tags.py line 379
- read_tag_sidecar function defined at metadata.py line 202
- feedback_for_future_scans artifact referenced in metadata.py lines 9, 178, 258 and tags.py lines 10, 495
- server.py imports read_tag_sidecar, TaxonomyError, and merge_tags; uses them in endpoint logic around lines 345-478

## Concepts
- tag taxonomy
- TaxonomyError
- merge_tags
- read_tag_sidecar
- feedback_for_future_scans
- AXES

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/metadata.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/server.py`
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
