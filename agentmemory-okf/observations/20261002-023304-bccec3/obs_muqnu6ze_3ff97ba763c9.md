---
type: Search
title: File search failed due to invalid regex pattern
description: search_files with pattern "*.py" on /Users/davec/Desktop/DXF/imgtagplus-fork/tests
resource: agentmemory://observation/obs_muqnu6ze_3ff97ba763c9
tags: ["regex pattern escaping", "ripgrep search", "search"]
timestamp: 2026-10-02T07:47:20.663535+00:00
source: agentmemory
session_id: 20261002_023304_bccec3
importance: 3
confidence: 1
---
# Summary

A search for Python files in the tests directory failed because the pattern "*.py" was interpreted as a regex by ripgrep, where the asterisk is a repetition operator requiring a preceding expression. The search returned zero results and an error instead of matching files. The pattern needs to be escaped (e.g., ".*\.py") or a glob/search mode used instead.

## Facts
- Tool: search_files
- Path: /Users/davec/Desktop/DXF/imgtagplus-fork/tests
- Pattern: "*.py"
- Error: rg regex parse error - repetition operator missing expression on "*"
- Total count: 0, no files returned

## Concepts
- regex pattern escaping
- ripgrep search

## Files
- `/Users/davec/Desktop/DXF/imgtagplus-fork/tests`

_Importance: 3 · Confidence: 1_
