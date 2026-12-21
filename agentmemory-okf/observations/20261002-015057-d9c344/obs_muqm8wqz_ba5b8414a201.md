---
type: Search
title: Search app.py for tag feedback and derived tags
description: Search pattern _tag_with|derived_tags in imgtagplus/app.py returned a truncated first chunk.
resource: agentmemory://observation/obs_muqm8wqz_ba5b8414a201
tags: ["tag taxonomy", "human feedback sidecar", "XMP sidecar", "derived tags", "user overrides", "scan feedback reconciliation", "Python", "search"]
timestamp: 2026-10-02T07:02:48.008606+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 3
confidence: 1
---
# Summary

A search of app.py surfaced the rescan feedback reconciliation logic around derived tags and persisted human input. The key behavior is to honor confirmed and override axes while dropping stale unvetted tags and never promoting pure derived guesses to user tags. The results were truncated, so later matches may reveal additional _tag_with helpers or related logic.

## Facts
- Searched /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py with pattern _tag_with|derived_tags, context 18, output_mode content.
- Search reported total_count 163 with truncated true and total_count_is_lower_bound true; output showed lines 33-82 and suggested offset=50 for more results.
- app.py imports AVAILABLE_MODELS from imgtagplus.profiler, scan from imgtagplus.scanner, and TAGS, TaxonomyError, apply_feedback_at_scan, make_override, and validate_axis_key from imgtagplus.tags.
- It defines a module logger and function _refresh_scan_feedback(image_path: Path) at line 46.
- The function docstring says a rescan must not resurrect an axis the human deleted or clobber a confirmed/overridden axis with a fresh analyzer guess; it re-evaluates stored derived_tags through a feedback artifact and persists only axes the artifact asserts as human input.
- user_confirmed is re-asserted as a user tag with confirmed_by: "user"; user_override is re-asserted as a user override record; pure derived axes are skipped so machine guesses are not promoted into user_tags.
- user_unvetted records are dropped because the only prior writer was an earlier bug in this function; stale unvetted user tags are purged even without a feedback artifact because they could outrank fresh analyzer output forever.
- Implementation reads the sidecar with read_tag_sidecar(image_path), copies sidecar["user_tags"] and sidecar["user_overrides"], and builds stale_unvetted as axes whose record is a dict with confirmed_by == "unvetted" (lines 66-82).
- Failures in this feedback reconciliation never abort a scan because the XMP sidecar is already written and is the primary artifact.

## Concepts
- tag taxonomy
- human feedback sidecar
- XMP sidecar
- derived tags
- user overrides
- scan feedback reconciliation
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/app.py`

_Importance: 3 · Confidence: 1_
