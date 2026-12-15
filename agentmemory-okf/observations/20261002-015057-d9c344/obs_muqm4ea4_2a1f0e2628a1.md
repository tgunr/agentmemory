---
type: discovery
title: Examine taxonomy definitions in tags_view.py
description: Searching for tags, axes, and taxonomy-related logic
resource: agentmemory://observation/obs_muqm4ea4_2a1f0e2628a1
tags: ["taxonomy management", "key normalization", "UPPER_SNAKE_CASE", "data validation", "discovery"]
timestamp: 2026-10-02T06:59:17.446908+00:00
source: agentmemory
session_id: 20261002_015057_d9c344
importance: 5
confidence: 1
---
# Summary

The user searched for taxonomy-related patterns in /tmp/tags_view.py to understand how tags, axes, and categories are structured and validated. This revealed the existence of a normalization system and specific error handling for taxonomy violations.

## Facts
- File contains a list of ~600 tags including objects like person, man, woman, child.
- Includes a `normalize_key` function that converts various formats to UPPER_SNAKE_CASE.
- Defines `TaxonomyError` for violations of the taxonomy contract.
- Implements `AXES` and `_AXIS_LOOKUP` for axis name validation and normalization.
- Provides `validate_axis_key` and `validate_value_key` utility functions.

## Concepts
- taxonomy management
- key normalization
- UPPER_SNAKE_CASE
- data validation

## Files
- `/tmp/tags_view.py`

_Importance: 5 · Confidence: 1_
