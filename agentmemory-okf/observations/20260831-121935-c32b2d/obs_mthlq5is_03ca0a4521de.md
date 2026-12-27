---
type: file_edit
title: Fix nested key access in projects_table comprehension
description: /tmp/grok-archive-build.py
resource: agentmemory://observation/obs_mthlq5is_03ca0a4521de
tags: ["dict key access bug", "list comprehension", "data structure mismatch", "file_edit"]
timestamp: 2026-08-31T18:58:34.993817+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 4
confidence: 1
---
# Summary

The comprehension that generates the projects table was indexing an extra "projects" key that doesn't exist in the data structure. Corrected to iterate directly over d["projects"], which is already a list of project dicts.

## Facts
- Changed iteration source from d["projects"]["projects"] to d["projects"]
- Fixes KeyError/TypeError when building projects table in README generation
- File path resolved to /private/tmp/grok-archive-build.py
- Lint passed with no errors

## Concepts
- dict key access bug
- list comprehension
- data structure mismatch

## Files
- `/tmp/grok-archive-build.py`

_Importance: 4 · Confidence: 1_
