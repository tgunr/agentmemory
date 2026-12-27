---
type: Error
title: File search failed due to invalid regex pattern
description: Searched /Volumes/AI/agentmemory/src/hooks with pattern "*"
resource: agentmemory://observation/obs_mrto1hav_4ac046641423
tags: ["file search", "regex pattern", "glob pattern", "error"]
timestamp: 2026-07-20T20:17:12.145807+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 2
confidence: 1
---
# Summary

A file search was attempted on /Volumes/AI/agentmemory/src/hooks using the pattern "*", but the search engine interpreted it as a regular expression rather than a glob. The asterisk alone is an invalid regex repetition operator, causing the search to fail with no results returned.

## Facts
- Tool: search_files
- Path: /Volumes/AI/agentmemory/src/hooks
- Pattern: *
- Error: rg: regex parse error: (?:*) repetition operator missing expression
- Result: total_count 0, search failed

## Concepts
- file search
- regex pattern
- glob pattern

## Files
- `/Volumes/AI/agentmemory/src/hooks`

_Importance: 2 · Confidence: 1_
