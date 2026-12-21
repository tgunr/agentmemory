---
type: FileRead
title: Read merge_tags implementation in tags.py
description: Lines 419-508 in imgtagplus/tags.py
resource: agentmemory://observation/obs_muqisisc_5dfebc3e826d
tags: ["Python", "tag merge precedence", "confidence threshold", "sticky deletions", "taxonomy mapping", "image tagging", "fileread"]
timestamp: 2026-10-02T05:26:04.569730+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 3
confidence: 1
---
# Summary

The tool read lines 419-508 of tags.py and exposed merge_tags, which resolves effective per-axis image classifications from derived, user, override, and deletion inputs. It enforces a documented precedence where confirmed user tags outrank overrides, unvetted or taxonomy_owner tags, and confidence-filtered derived tags, while human deletions are sticky. This behavior matters for deterministic image tagging and avoids synthesizing an UNCATEGORIZED placeholder.

## Facts
- Read /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py with offset 419 and limit 130; output shown through line 508.
- Defines merge_tags(derived_tags, user_tags, user_overrides, user_deletions) returning dict[str, dict[str, Any]].
- Documented per-axis precedence: confirmed user_tags with confirmed_by "user", then user_overrides, then user_tags with confirmed_by "unvetted" or "taxonomy_owner", then derived_tags only when confidence meets DERIVED_CONFIDENCE_THRESHOLD.
- Any axis in user_deletions is dropped and is not re-emitted from derived tags, making human deletion sticky; deletion axes are normalized with _deletion_axis and None values are discarded.
- Returns an empty dict when nothing survives and the contract forbids synthesizing an UNCATEGORIZED placeholder.
- Implementation iterates AXES, copies input mappings, normalizes keys with normalize_key, looks up labels with label_for, and builds effective records with key, label, source, and optional old or confirmed_by fields.
- Derived records must be mappings with a key and a numeric confidence parsed as float, defaulting to 0.0 on TypeError or ValueError, before being accepted.

## Concepts
- Python
- tag merge precedence
- confidence threshold
- sticky deletions
- taxonomy mapping
- image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 3 · Confidence: 1_
