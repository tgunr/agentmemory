---
type: CommandRun
title: Located _get_usage function in server.py
description: awk search for function definition range in tui_gateway/server.py
resource: agentmemory://observation/obs_mu9ib24j_bdadd0d8c7ba
tags: ["Python function extraction", "awk text processing", "commandrun"]
timestamp: 2026-09-20T07:40:24.832168+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 2
confidence: 1
---
# Summary

Ran an awk command to extract the _get_usage function definition from tui_gateway/server.py. The search confirmed the function exists at line 1912 with signature _get_usage(agent) -> dict, but only the def line was printed, suggesting the function body may not have been captured by the pattern or the output was limited.

## Facts
- Function _get_usage(agent) -> dict found at line 1912 of tui_gateway/server.py
- Working directory: /Users/davec/.hermes/hermes-agent
- Command used awk pattern matching between 'def _get_usage' and the next 'def [a-z_]('
- Only the definition line matched; awk range output was truncated to head -80

## Concepts
- Python function extraction
- awk text processing

## Files
- `tui_gateway/server.py`

_Importance: 2 · Confidence: 1_
