---
type: CommandRun
title: Introspected imgtagplus.tags and imgtagplus.app public functions
description: Routine API surface discovery of the tags and app modules
resource: agentmemory://observation/obs_muq354go_c516668afbc2
tags: ["tag taxonomy", "feedback artifact", "merge tags", "commandrun"]
timestamp: 2026-10-01T22:07:58.674361+00:00
source: agentmemory
session_id: 20261001_161429_749c7a
importance: 2
confidence: 1
---
# Summary

Developer inspected the public function signatures of the tags and app modules to understand the available API. The tags module spans tag validation/normalization, derived/user/override tag factories, merge logic, feedback artifacts, and taxonomy helpers, while app provides the run orchestration entry point.

## Facts
- imgtagplus.tags exposes 15 functions: normalize_key, label_for, validate_axis_key, validate_value_key, validate_confidence, _utc_now_iso, make_derived_tag, make_user_tag, make_override, merge_tags, hash_prefix_pattern, build_feedback_artifact, apply_feedback_at_scan, iter_axis_values, taxonomy_summary
- imgtagplus.app exposes 4 functions: _tag_with, _format_runtime, _prompt_on_error, run
- tags module covers tag construction, validation, merging, feedback artifacts, and taxonomy helpers
- app module provides tagging orchestration (_tag_with), runtime formatting, error prompting, and the main run entry point

## Concepts
- tag taxonomy
- feedback artifact
- merge tags

## Files
- `imgtagplus/tags.py`
- `imgtagplus/app.py`

_Importance: 2 · Confidence: 1_
