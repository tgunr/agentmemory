---
type: Search
title: Search in bootstrap.py for -c or tempfile failed
description: rg misparsed pattern as flags
resource: agentmemory://observation/obs_muuuvwb3_ba9cfaffccbb
tags: ["ripgrep flag parsing", "search escaping", "search"]
timestamp: 2026-10-05T06:15:42.157112+00:00
source: agentmemory
session_id: 20261004_225025_0a04a6
importance: 2
confidence: 1
---
# Summary

A search for "-c|tempfile" in bootstrap.py failed because ripgrep interpreted the leading hyphen as an option flag. No results were returned; the pattern needs escaping or a different invocation.

## Facts
- Tool: search_files on /Users/davec/hermes-webui/bootstrap.py
- Pattern used: -c|tempfile
- Error: rg: unrecognized flag -|
- total_count: 0

## Concepts
- ripgrep flag parsing
- search escaping

## Files
- `/Users/davec/hermes-webui/bootstrap.py`

_Importance: 2 · Confidence: 1_
