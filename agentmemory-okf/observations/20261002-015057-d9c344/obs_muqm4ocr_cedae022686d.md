---
type: Search
title: Search for make_derived_tag function
description: Locating tag creation logic in /tmp/tags_view.py
resource: agentmemory://observation/obs_muqm4ocr_cedae022686d
tags: ["tag validation", "taxonomy error handling", "data normalization", "derived tags", "search"]
timestamp: 2026-10-02T06:59:30.504251+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 4
confidence: 1
---
# Summary

The search identified the implementation of `make_derived_tag` within the tags view logic. This function is responsible for building validated derived-tag records, including key normalization and confidence validation.

## Facts
- Function `make_derived_tag` is defined in /tmp/tags_view.py at line 311.
- It takes `key: str` and `confidence: Any` and returns a `dict[str, Any]`.
- The function uses `normalize_key`, `label_for`, and `validate_confidence`.
- It enforces that derived tags must not carry `confirmed_by`.
- `validate_confidence` ensures the value is a float between 0.0 and 1.0.

## Concepts
- tag validation
- taxonomy error handling
- data normalization
- derived tags

## Files
- `/tmp/tags_view.py`

_Importance: 4 · Confidence: 1_
