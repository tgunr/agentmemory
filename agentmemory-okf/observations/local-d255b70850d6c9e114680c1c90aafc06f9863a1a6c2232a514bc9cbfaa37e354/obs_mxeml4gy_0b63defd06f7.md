---
type: CommandRun
title: Terminal command timed out searching for VOIPMS in Hermes config
description: grep search across ~/.hermes/ and ~/Library/Application Support/Hermes hit 180s limit
resource: agentmemory://observation/obs_mxeml4gy_0b63defd06f7
tags: ["terminal command timeout", "grep recursive search", "exit code 124", "commandrun"]
timestamp: 2026-12-08T11:38:10.786315+00:00
source: agentmemory
session_id: local-d255b70850d6c9e114680c1c90aafc06f9863a1a6c2232a514bc9cbfaa37e354
importance: 3
confidence: 1
---
# Summary

A terminal command attempting to find files containing "VOIPMS" in Hermes configuration directories timed out after 180 seconds (exit code 124). The recursive grep across ~/.hermes/ and ~/Library/Application Support/Hermes did not complete, returning no matches before being terminated by the timeout.

## Facts
- Tool: terminal, tool_call_id: call_7f4e9d1c3fd1be89ef610296
- Command searched recursively for "VOIPMS" in ~/.hermes/ and ~/Library/Application Support/Hermes
- Command timed out after 180 seconds with exit code 124 (duration_ms: 180398)
- is_error: true, status: error, error_message: "exit 124"
- No results were returned before the timeout killed the command

## Concepts
- terminal command timeout
- grep recursive search
- exit code 124

## Files
- `~/.hermes/`
- `~/Library/Application Support/Hermes`

_Importance: 3 · Confidence: 1_
