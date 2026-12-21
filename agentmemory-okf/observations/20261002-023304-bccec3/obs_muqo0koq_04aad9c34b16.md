---
type: Search
title: Searched tag vocabulary functions in tags.py
description: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
resource: agentmemory://observation/obs_muqo0koq_04aad9c34b16
tags: ["tag vocabulary", "taxonomy validation", "normalize_key", "UPPER_SNAKE_CASE", "Python", "search"]
timestamp: 2026-10-02T07:52:18.359799+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 4
confidence: 1
---
# Summary

Searched the imgtagplus fork's tags.py module for tag vocabulary and taxonomy validation definitions. The search returned matches for TAGS list declaration, normalize_key, label_for, TaxonomyError, and validate_value_key, confirming the module implements a controlled tag vocabulary with key normalization and axis-based validation. Results were truncated, indicating more matches exist beyond the displayed range.

## Facts
- File path: /Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py
- Pattern searched: ^TAGS|def normalize_key|def label_for|def validate_value_key|AXES =|VALUES_BY_AXIS|def hash_prefix_pattern
- TAGS list defined at line 24 with ~600 tags across common categories
- normalize_key(raw: Any) -> str at line 195 converts tag keys to UPPER_SNAKE_CASE
- label_for(key: str) -> str at line 260 returns human label from canonical key
- TaxonomyError class at line 256 raised for taxonomy contract violations
- validate_value_key(axis, value) at line 279 validates value against axis
- Results truncated at 65 total matches; output shows lines 18-283

## Concepts
- tag vocabulary
- taxonomy validation
- normalize_key
- UPPER_SNAKE_CASE
- Python

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/imgtagplus/tags.py`

_Importance: 4 · Confidence: 1_
