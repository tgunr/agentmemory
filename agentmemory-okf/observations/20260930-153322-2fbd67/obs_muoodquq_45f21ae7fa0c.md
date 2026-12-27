---
type: Error
title: Regex search failed due to unescaped pattern passed to rg
description: Searching cli.py for server/sandbox argument definitions
resource: agentmemory://observation/obs_muoodquq_45f21ae7fa0c
tags: ["ripgrep flag parsing", "regex search escaping", "error"]
timestamp: 2026-09-30T22:27:00.528311+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 2
confidence: 1
---
# Summary

The search failed because the regex pattern containing --restart-server was interpreted by rg as a command-line flag. The alternation pattern needs proper escaping or -- separator to be treated as a search pattern. No results were returned.

## Facts
- Tool: search_files on /Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py
- Pattern attempted: --restart-server|--sandbox-dir|add_argument\("--start-server"
- Error: rg: unrecognized flag --restart-server|--sandbox-dir|add_argument\("--start-server"
- Total matches returned: 0

## Concepts
- ripgrep flag parsing
- regex search escaping

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/cli.py`

_Importance: 2 · Confidence: 1_
