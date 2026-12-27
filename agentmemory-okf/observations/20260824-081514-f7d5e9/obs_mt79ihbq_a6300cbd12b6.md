---
type: discovery
title: Desktop Commander edit_block tool capability described
description: tool_describe output for mcp__desktop_commander__edit_block
resource: agentmemory://observation/obs_mt79ihbq_a6300cbd12b6
tags: ["file editing", "find and replace", "Excel range update", "DOCX XML editing", "Desktop Commander", "discovery"]
timestamp: 2026-08-24T13:18:59.889998+00:00
source: agentmemory
session_id: 20260824_081514_f7d5e9
importance: 5
confidence: 1
---
# Summary

The agent invoked tool_describe on mcp__desktop_commander__edit_block to learn its capabilities before making file edits. The response reveals surgical edit support across Excel, text, and DOCX files with mode-specific parameters, plus guidance on path handling, uniqueness requirements, and diff behavior. This knowledge directly shapes how future file modifications should be constructed.

## Facts
- Tool name: mcp__desktop_commander__edit_block
- Supports Excel (.xlsx/.xls/.xlsm) Range Update mode: file_path, range (SheetName!FROM:TO), content as 2D array
- Supports text files and DOCX Find/Replace mode: file_path, old_string, new_string, expected_replacements (default 1)
- DOCX editing operates on pretty-printed XML and searches headers/footers if not in body
- Absolute paths required for reliability; relative and tilde paths may fail
- Best practice: multiple small focused edits with 1-3 lines of context around change point
- Non-exact matches show character-level diff format common_prefix{-removed-}{+added+}common_suffix
- Output was truncated at the parameters schema definition

## Concepts
- file editing
- find and replace
- Excel range update
- DOCX XML editing
- Desktop Commander

## Files
- `mcp__desktop_commander__edit_block`

_Importance: 5 · Confidence: 1_
