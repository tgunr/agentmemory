---
type: CommandRun
title: Inspect imgtagplus/tags.py and smoke test XMP
description: Analyzing tag merging logic and precedence rules
resource: agentmemory://observation/obs_muqihxe3_8724a8cdc702
tags: ["tag precedence", "data merging", "classification resolution", "Python type hinting", "commandrun"]
timestamp: 2026-10-02T05:17:50.280433+00:00
source: agentmemory
session_id: 20261002_001337_fe479f
importance: 6
confidence: 1
---
# Summary

The user searched for the definition of VALUE_LIST_BY_AXIS and the handling of derived_tags in imgtagplus/tags.py. This was done to understand the tag precedence and merging logic used to resolve classifications.

## Facts
- VALUE_LIST_BY_AXIS is a dictionary mapping axes to tuples of strings.
- merge_tags implements a specific precedence hierarchy for tag resolution: user_tags (confirmed_by: "user") > user_overrides > user_tags (unvetted/taxonomy_owner) > derived_tags.
- Human deletions (user_deletions) are sticky and prevent axes from being re-emitted from derived tags.
- The merge_tags function returns a dict[str, dict[str, Any]] representing effective classifications.

## Concepts
- tag precedence
- data merging
- classification resolution
- Python type hinting

## Files
- `imgtagplus/tags.py`
- `/tmp/imgtagplus-smoke/xmp/smoke_test.png.xmp`

_Importance: 6 · Confidence: 1_
