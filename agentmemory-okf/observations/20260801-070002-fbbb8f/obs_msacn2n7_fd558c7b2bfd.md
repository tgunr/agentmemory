---
type: FileRead
title: Read path utility functions in project_tree.py
description: Lines 80-159 of /Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py
resource: agentmemory://observation/obs_msacn2n7_fd558c7b2bfd
tags: ["path canonicalization", "Windows path handling", "lane key", "路径规范化", "fileread"]
timestamp: 2026-08-01T12:30:09.184499+00:00
source: agentmemory
session_id: 20260801_070002_fbbb8f
importance: 5
confidence: 1
---
# Summary

Read the middle section of project_tree.py containing path normalization and lane placement utilities. These functions handle cross-platform path comparison, Windows drive/UNC detection, case-insensitive canonicalization for Windows, and lane key construction that preserves branch labels. This matters for understanding how the system identifies and deduplicates lanes across platforms.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py
- File size: 30472 bytes, total lines: 768
- Read lines 80-159 (offset=80, limit=80)
- Functions include _segments, _is_windows_path, _comparison_segments, _path_key
- _lane_key canonicalizes path portion of lane ids while preserving branch labels like ::branch:: and ::kanban
- Windows paths use casefold for case-insensitive comparison; POSIX paths keep original spelling
- _is_path_under performs segment-wise parent/nesting checks
- _placement builds a lane placement dict with repo_key, lane_key, and other fields

## Concepts
- path canonicalization
- Windows path handling
- lane key
- 路径规范化

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/project_tree.py`

_Importance: 5 · Confidence: 1_
