---
type: CommandRun
title: Inspect imgtagplus/tags.py constants and function signatures
description: Enumerated taxonomy axes, validators, tag constructors, merge and feedback APIs
resource: agentmemory://observation/obs_muqme2a0_06ba1bd6da78
tags: ["taxonomy", "tag merging", "feedback artifact", "derived tags", "commandrun"]
timestamp: 2026-10-02T07:06:48.453762+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

The grep revealed the core taxonomy module structure in tags.py, including axis/value constants, validation helpers, tag constructors, precedence-based tag merging, and scan-time feedback application. This gives a map of the tag data model and its feedback-related APIs.

## Facts
- File inspected: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Defines TAGS, _AXES, AXES, VALUE_LIST_BY_AXIS, USER_CONFIRMED_BY, DERIVED_CONFIDENCE_THRESHOLD, and FEEDBACK_HASH_PREFIX_LEN
- Defines TaxonomyError and validators for axis, value, and confidence keys
- Defines tag record constructors make_derived_tag, make_user_tag, make_deletion, and make_override
- Defines merge_tags, merge_sidecar, hash_prefix_pattern, build_feedback_artifact, and apply_feedback_at_scan
- merge_tags resolves effective classification per axis with precedence: user, override, unvetted/taxonomy owner, derived
- build_feedback_artifact records only human actions such as user-confirmed axes and deleted axes

## Concepts
- taxonomy
- tag merging
- feedback artifact
- derived tags

## Files
- `imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
