---
type: CommandRun
title: Listed imgtagplus/tags.py function definitions
description: Grep and sed inspection of tag-handling code in the imgtagplus-fork repository
resource: agentmemory://observation/obs_muqisd7q_cda73e2d8138
tags: ["Python function inventory", "tag normalization", "tag validation", "tag merging", "feedback artifacts", "DXF image tagging", "commandrun"]
timestamp: 2026-10-02T05:25:57.348320+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 2
confidence: 1
---
# Summary

Inspection of imgtagplus/tags.py revealed the main function inventory for key normalization, validation, tag creation, merging, feedback handling, and taxonomy helpers. This provides a quick map of tag-processing APIs without needing to read the full file.

## Facts
- Command ran from /Users/davec/Desktop/DXF/imgtagplus-fork and searched imgtagplus/tags.py for top-level and indented def definitions using grep patterns anchored at line starts, then displayed the first 80 matching lines with sed.
- Command exited with code 0 and returned 18 function definitions spanning lines 195 through 660.
- Found normalize_key at line 195, label_for at 260, validate_axis_key at 268, validate_value_key at 279, validate_confidence at 294, and _utc_now_iso at 307.
- Found tag construction helpers make_derived_tag at 311, make_user_tag at 326, make_deletion at 354, and make_override at 375.
- Found merge_tags at 419, merge_sidecar at 515, hash_prefix_pattern at 533, build_feedback_artifact at 546, apply_feedback_at_scan at 602, iter_axis_values at 655, and taxonomy_summary at 660.

## Concepts
- Python function inventory
- tag normalization
- tag validation
- tag merging
- feedback artifacts
- DXF image tagging

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 2 · Confidence: 1_
