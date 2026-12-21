---
type: Search
title: Searched tags.py for taxonomy definitions
description: post_tool_call hook, search_files tool in /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus
resource: agentmemory://observation/obs_muqifh1r_6a797aa47315
tags: ["tag taxonomy normalization", "UPPER_SNAKE_CASE key normalization", "axis validation", "TaxonomyError", "search"]
timestamp: 2026-10-02T05:15:55.788966+00:00
source: agentmemory
session_id: 20261002_001337_11a65b
importance: 5
confidence: 1
---
# Summary

A file content search was run against tags.py in the imgtagplus fork to locate taxonomy-related definitions. The results revealed the core tag normalization and validation infrastructure, including normalize_key, axis lookup structures, and validation functions that raise TaxonomyError on invalid input. The output was truncated, indicating more matches exist beyond what was displayed.

## Facts
- Searched tags.py with pattern matching function/class/axis definitions and confidence-related identifiers
- Found normalize_key (line 195) which normalizes tag keys to UPPER_SNAKE_CASE, returning empty string for non-string/empty input
- Found AXES tuple re-export (line 214), _AXIS_LOOKUP dict (line 217), and VALUE_LIST_BY_AXIS dict (line 220)
- Found TaxonomyError exception class (line 256), label_for function (line 260), validate_axis_key (line 268), and validate_value_key (line 279)
- Search returned 208 total matches but output was truncated; hint suggests using offset=50 or narrowing the pattern

## Concepts
- tag taxonomy normalization
- UPPER_SNAKE_CASE key normalization
- axis validation
- TaxonomyError

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
