---
type: file_write
title: Create /tmp/grok-projects.py to summarize Grok export projects
description: Utility script reporting per-project conversation and file counts
resource: agentmemory://observation/obs_mthi7qqu_f920749840bb
tags: ["Grok export analysis", "JSON data summarization", "Python CLI utility", "file_write"]
timestamp: 2026-08-31T17:20:17.187089+00:00
source: agentmemory
session_id: 20260831_121935_c32b2d
importance: 2
confidence: 1
---
# Summary

A small Python utility was created to summarize the Grok backend export. It aggregates conversation counts per project, shows associated file counts and creation dates, and reports how many conversations are unassigned to any project. This supports inspecting the structure of the exported Grok data.

## Facts
- Script reads /tmp/grok-export/prod-grok-backend.json
- Counts conversations per projectId and lists projects sorted by conversation count descending
- For each project prints name, conversation count, file count, and creation date (first 10 chars)
- Also prints count of conversations with no projectId
- Written to /tmp/grok-projects.py (703 bytes); lint status ok

## Concepts
- Grok export analysis
- JSON data summarization
- Python CLI utility

## Files
- `/tmp/grok-projects.py`

_Importance: 2 · Confidence: 1_
